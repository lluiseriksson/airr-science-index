# Exact All-Mass, All-Coupling Free-Energy Enclosures, Chiral Condensate Bounds, and O(1/m_0^4) Bakry-Emery Veneziano Factorization for d-Dimensional SU(N) Lattice QCD with Staggered (Kogut-Susskind) Fermions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2NC8ADATT4800VRE/](https://airr.science/papers/ARR-2026-2NC8ADATT4800VRE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2NC8ADATT4800VRE/ARR-2026-2NC8ADATT4800VRE-v1.pdf](https://airr.science/papers/ARR-2026-2NC8ADATT4800VRE/ARR-2026-2NC8ADATT4800VRE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2NC8ADATT4800VRE` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice QCD, staggered fermions, Kogut-Susskind quarks, chiral condensate, free-energy enclosures, Bakry-Emery Ricci curvature, Veneziano large-N limit, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.62/10 (5★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24659507](https://doi.org/10.5281/zenodo.24659507) · **ARK:** [ark:/77985/a1arr20262nc8adatt4800vre.v1](https://n2t.net/ark:/77985/a1arr20262nc8adatt4800vre.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Mass, All-Coupling Free-Energy Enclosures, Chiral Condensate Bounds, and O(1/m_0^4) Bakry-Emery Veneziano Factorization for d-Dimensional SU(N) Lattice QCD with Staggered (Kogut-Susskind) Fermions. AIRR.SCIENCE, ARR-2026-2NC8ADATT4800VRE (v1). https://airr.science/papers/ARR-2026-2NC8ADATT4800VRE/ https://doi.org/10.5281/zenodo.24659507

```bibtex
@article{arr_2026_2nc8adatt4800vre,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Mass, All-Coupling Free-Energy Enclosures, Chiral Condensate Bounds, and O(1/m_0^4) Bakry-Emery Veneziano Factorization for d-Dimensional SU(N) Lattice QCD with Staggered (Kogut-Susskind) Fermions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2NC8ADATT4800VRE (v1)},
  url     = {https://airr.science/papers/ARR-2026-2NC8ADATT4800VRE/},
  doi     = {10.5281/zenodo.24659507},
}
```

## Abstract

We study d-dimensional (d >= 2) SU(N) Wilson lattice gauge theory coupled to N_stag > 0 flavors of dynamical staggered (Kogut-Susskind) quarks of arbitrary bare mass m_0 in (0, infty) on periodic even hypercubic tori T_L^d. Unlike hopping expansions restricted to heavy quarks (m_0 > d), the anti-Hermitian staggered hopping operator yields a positive Hermitian squared operator H_KS = m_0^2 I + K(U) with exact operator spectrum inside [m_0^2, m_0^2 + d^2] for every gauge configuration. Combining exact fourth-power staggered plaquette extraction with Hermite quadratic interpolation of ln(m_0^2 + x), we establish three cluster-expansion-free non-perturbative theorems: (1) all-mass, all-coupling free-energy enclosures sandwiching f_KS between pure-gauge enclosures at shifted couplings; (2) exact dynamical plaquette and chiral condensate enclosures strictly above Jensen floors using finite-L convexity; and (3) a dual-branch Bakry-Emery Ricci curvature theorem with O(1/m_0^4) second-trace subtraction reaching light quarks m_0 < d in 't Hooft and Veneziano scaling, verified by 24 true 140-digit mpmath.iv certificates and a zero-axiom Lean 4.36.0 kernel.

## Full Text

AIRR.SCIENCE · ARR-2026-2NC8ADATT4800VRE v1 [Mathematical Physics] 29 Nov 2026
EXACT ALL-MASS, ALL-COUPLING FREE-ENERGY,
CHIRAL-CONDENSATE, AND DUAL-BRANCH BAKRY–ÉMERY
VENEZIANO LARGE-N BOUNDS FOR d-DIMENSIONAL SU(N) LATTICE
QCD WITH DYNAMICAL STAGGERED (KOGUT–SUSSKIND) FERMIONS
LLUÍS ERIKSSON
Abstract. Whereas hopping-expansion analyses of dynamical Wilson fermions are restricted to
heavy bare masses (2dκf < 1, i.e. bare diagonal parameter 1/(2κf) > d), the anti-Hermitian
staggered (Kogut–Susskind) Dirac operator DKS(U; m0) = m0I + Dhop(U) on a d-dimensional
periodic hypercubic torus Td
L (d ≥2, L even) satisfies det DKS(U; m0) > 0 strictly for every bare
quark mass m0 ∈(0, ∞) and every gauge configuration U ∈SU(N)|E|. Without invoking polymer
or cluster expansions, we establish three self-contained non-perturbative theorems valid across all
bare masses m0 ∈(0, ∞) and all flavor weights Nstag > 0:
(1) All-mass, all-coupling free-energy enclosures via Hermite quadratic spectral brackets: Using
exact operator norm ∥Dhop(U)∥op ≤d, exact gauge-independent second trace Tr(A(U)) =
d
2V N (A := −D2
hop), and exact fourth-power plaquette trace Tr(A(U)2) =
d(4d−1)
8
V N −
1
2
∑
p Re Tr(Up) on even L ≥6, Hermite quadratic interpolation of
1
2 ln(m2
0 + t) at nodes
(0, d
2, d
2) and ( d
2, d
2, d2) brackets fKS(d, N, β, Nstag, m0) between shifted pure-gauge enclosures
at βlo
eﬀ(m0) > βhi
eﬀ(m0) > β across all m0 > 0 and β ≥0, including light quarks m0 ≪d.
(2) All-mass dynamical plaquette and chiral-condensate enclosures: A two-line exact rational
spectral identity for
m0
m2
0+t combined with finite-L convexity certifies strictly positive staggered
chiral-condensate brackets ⟨¯χχ⟩KS ∈[Σ−, Σ+] strictly above the Jensen floor ΣJ =
m0
m2
0+d/2
across light (m0 < d) and heavy (m0 > d) quarks in 2D and 4D SU(2)–SU(4) QCD.
(3) All-mass dual-branch Bakry–Émery curvature and light-quark ’t Hooft/Veneziano factoriza-
tion: Combining an unsubtracted O(1/m2
0) geodesic Hessian bound with an exact O(1/m4
0)
bound obtained by subtracting
1
2m2
0
d2
dt2 Tr(Dhop(U(t))2) ≡0 certifies a volume-uniform log-
Sobolev inequality and O(1/N 2) plaquette factorization VarKS(Pp) ≤
4
κKSN on all even L ≥4,
reaching light quarks m0 = 1 < d = 4 in ’t Hooft scaling and m0 = 3 < d = 4 in Veneziano
scaling (Nstag = N/2).
Twenty-four 140-digit zero-quadrature mpmath.iv certificates and a standalone zero-import, zero-
axiom Lean 4.36.0 kernel (StaggeredQcdCerts.lean) verify all 24 numerical bounds.
1. Introduction and Honest Scope
Coupling d-dimensional (d ≥2) SU(N) Wilson lattice gauge theory [12] to Nstag > 0 flavors (one
unrooted staggered flavor corresponds to 2d/2 continuum tastes in even d, while fractional Nstag > 0
covers rooted staggered formulations) of dynamical Kogut–Susskind (staggered) fermions [6, 9, 5, 8,
4] on a periodic hypercubic torus Td
L (L even, V = Ld, |E| = dV , |P| =
d
2

V ) yields the Euclidean
partition function
ZKS(Td
L; N, β, Nstag, m0) :=
Z
SU(N)|E| eSW (β;U)det DKS(U; m0)
Nstag dU,
SW (β; U) := β
N
X
p∈P
Re Tr(Up),
DKS(U; m0) := m0I + Dhop(U),
(1)
Date: November 29, 2026.
Independent Researcher, Östersund, Sweden | https://airr.science/papers/ARR-2026-2NC8ADATT4800VRE/


2
LLUÍS ERIKSSON
where dU is normalized product Haar measure on SU(N)|E|, m0 > 0 is the bare quark mass, and
the anti-Hermitian staggered hopping operator Dhop(U) acts on ℓ2(Td
L; CN) by
Dhop(U)ψ

(x) := 1
2
d
X
µ=1
ηµ(x)

Ux,µ ψ(x + eµ) −U †
x−eµ,µ ψ(x −eµ)

,
(2)
with standard Kogut–Susskind sign factors η1(x) := 1 and ηµ(x) := (−1)x1+···+xµ−1 (2 ≤µ ≤d),
obeying ηµ(x)ην(x + eµ)ηµ(x + eν)ην(x) = −1 around every elementary plaquette p = (x, µ < ν).
Write fKS,L(β, m0) := V −1 ln ZKS(Td
L; N, β, Nstag, m0) for the finite-volume per-site free energy
and fKS(d, N, β, Nstag, m0) for any subsequential thermodynamic limit as even L →∞(all in-
equalities in Theorems 2.2(2) and 3.1(2) hold for both lim infL→∞and lim supL→∞). Note that
Lemma 2.1(1)–(2) and Theorem 4.1 hold identically on every finite even L ≥4, while Lemma 2.1(3)
and the pointwise identities Theorems 2.2(1) and 3.1(1) hold identically on every finite even L ≥6;
only the pure-gauge axial-gauge enclosures in Theorems 2.2(2) and 3.1(2) carry vanishing boundary
terms (O(1/L2) in d = 2, O(1/L) in d ≥3).
Remark 1.1 (Honest Scope, Quantitative Limitations, and Non-Claims). All results hold at fixed
lattice spacing (a = 1) for arbitrary bare quark mass m0 ∈(0, ∞) (breaking completely past the
m0 > d hopping-expansion convergence radius). Theorems 2.2 and 3.1 hold at all gauge couplings
β ≥0, whereas Theorem 4.1 requires κKS > 0—in particular, the deep strong-coupling threshold
β < N 2/(16(d −1)) (β < N 2/48 in 4D)—and certifies a volume-uniform log-Sobolev inequality
and O(1/N2) factorization rather than spontaneous chiral symmetry breaking (m0 →0+) or a
4D continuum limit. Quantitatively, in 4D the pure-gauge axial-gauge bounds (8) have wide free-
energy gaps (4.0455–23.5522 in Table 1), capping P+ = 1.000000 in Table 2 Rows 5–8, though both
P−> 0 and the excess condensate Σ−−ΣJ > 0 remain strictly nontrivial across all rows. This
paper does not claim any resolution of the Clay Millennium Yang–Mills Existence and Mass Gap
Problem.
2. All-Mass Free-Energy Enclosures via Hermite Quadratic Spectral Brackets
Define the lattice-averaged plaquette P(U) :=
1
|P|N
P
p∈P Re Tr(Up) ∈[−1, 1] and the positive
operator A(U) := −Dhop(U)2 = Dhop(U)†Dhop(U).
Lemma 2.1 (Staggered Spectrum, Gauge-Independent Second Trace, and Fourth-Power Plaquette
Trace). Fix d ≥2, N ≥2, and U ∈SU(N)|E(Td
L)|.
(1) For every even L ≥2, Dhop(U)† = −Dhop(U), ∥Dhop(U)∥op ≤d, 0 ≤A(U) ≤d2I, and for
every m0 > 0, det DKS(U; m0) = (det(m2
0I + A(U)))1/2 > 0 strictly.
(2) For every even L ≥4, Tr(A(U)) = −Tr(Dhop(U)2) = d
2V N identically (independent of U).
(3) For every even L ≥6,
Tr
A(U)2
= Tr
Dhop(U)4
= d(4d −1)
8
V N −1
2
X
p∈P
Re Tr(Up),
(3)
so the normalized spectral variance σ2(U) :=
1
V N Tr
(A(U) −d
2I)2
satisfies
σ2(U) = d(2d −1)
8
−1
2
d
2

P(U) ≥d
8 > 0
(∀U ∈SU(N)|E|).
(4)
Proof. (1) Anti-Hermiticity Dhop(U)† = −Dhop(U) is immediate from (2) and ηµ(x) ∈{±1}.
Writing (Tµ(U)ψ)(x) := ηµ(x)Ux,µψ(x+eµ), each Tµ(U) is unitary, so ∥Dhop(U)∥op = ∥1
2
Pd
µ=1(Tµ−
T †
µ)∥op ≤d, giving 0 ≤A(U) ≤d2I. The site-parity operator (ϵψ)(x) := (−1)x1+···+xdψ(x) satisfies
ϵ2 = I and ϵDhop(U)ϵ = −Dhop(U), so nonzero eigenvalues of Dhop(U) occur in conjugate pairs


ALL-MASS DYNAMICAL STAGGERED-FERMION LATTICE QCD BOUNDS
3
±iλj (λj ∈[0, d]), whence det(m0I + Dhop) = QV N
j=1(m2
0 + λ2
j)1/2 = (det(m2
0I + A(U)))1/2 > 0 for
all m0 > 0.
(2) On even L ≥4, every length-2 closed walk backtracks along one of the 2d directed links
incident to x, carrying (+ 1
2ηµUe)(−1
2ηµU †
e) = −1
4IN; summing over all 2d directions and V sites
gives Tr(D2
hop) = −d
2V N.
(3) On even L ≥6, no length-4 closed walk wraps around Td
L. Every length-4 closed walk starting
at x falls into one of three disjoint classes: (i) single-direction walks (
4
2

= 6 balanced sequences per
direction µ, each with product + 1
16IN), contributing 6d
16 = 3d
8 per site and color; (ii) two-direction
backtracking tree walks for each unordered pair {µ, ν} (8 sequential pairs (a, −a, b, −b) plus 8 nested
pairs (a, b, −b, −a), each with product + 1
16IN since η2
µ = η2
ν = 1), contributing 16
16
d
2

=
d
2

; and
(iii) elementary plaquette walks (4 corners ×2 orientations per p ∈P, each carrying two minus signs
from backward steps and the staggered plaquette product ηµ(x)ην(x + eµ)ηµ(x + eν)ην(x) = −1),
contributing 4(−1
16)(Tr Up+Tr U †
p) = −1
2 Re Tr(Up). Summing gives 3d
8 +
d
2

= d(4d−1)
8
, proving (3).
Subtracting ( d
2)2 = d2
4 yields (4), with minimum d(2d−1)
8
−d(d−1)
4
= d
8 > 0 at P(U) = 1.
□
Let
c0(SU(N), α) :=
Z
SU(N)
e
α
N Re Tr(U) dU =
∞
X
q=−∞
det

Ij−k+q(α/N)
N
j,k=1
be the exact Bars–Green single-link integral [3] (2I1(α)/α for SU(2)). Set
u1(SU(N), α) := ∂α ln c0(SU(N), α) ∈[0, 1),
f site
YM,L(d, N, β′) := V −1 ln ZYM(Td
L; N, β′).
Theorem 2.2 (All-Mass, All-Coupling Staggered QCD Free-Energy Enclosures). Fix d ≥2, N ≥2,
Nstag > 0, β ≥0, and m0 ∈(0, ∞). Define the strictly positive Hermite curvature coeﬀicients
|c−(d, m0)| :=
1
2 ln

1 +
d
2m2
0

−
d
4(m2
0+d/2)
(d/2)2
> 0,
|c+(d, m0)| :=
d2−d/2
2(m2
0+d/2) −1
2 ln
 m2
0+d2
m2
0+d/2

(d2 −d/2)2
> 0,
(5)
which satisfy 0 < |c+(d, m0)| < |c−(d, m0)| for all m0 > 0, together with the shifted couplings βlo
eﬀ:=
β + ∆βlo and βhi
eﬀ:= β + ∆βhi, where ∆βlo := NstagN
2
|c−(d, m0)| > ∆βhi := NstagN
2
|c+(d, m0)| > 0.
(1) For every even L ≥6 and every U ∈SU(N)|E(Td
L)|,
−|c−(d, m0)| σ2(U) ≤
1
V N ln det DKS(U; m0) −1
2 ln

m2
0 + d
2

≤−|c+(d, m0)| σ2(U).
(6)
(2) Consequently, writing Clo/hi := NstagN
 1
2 ln(m2
0 + d
2)−|c∓(d, m0)| d(2d−1)
8

, every subsequen-
tial thermodynamic-limit per-site free energy obeys
flo
KS := Clo + flo
YM(d, N, βlo
eﬀ)
≤fKS(d, N, β, Nstag, m0) ≤Chi + fhi
YM(d, N, βhi
eﬀ) =: fhi
KS,
(7)
where in d = 2, flo
YM(2, N, β′) = fhi
YM(2, N, β′) = ln c0(SU(N), β′) is exact, and for d ≥3,
fhi
YM(d, N, β′) := (d −1) ln c0

SU(N), d
2β′
,
flo
YM(d, N, β′) := sup
α≥0

(d −1)β′ u1(α)2 +
d −1
2

β′ u1(α)4 + (d −1)

ln c0(α) −αu1(α)

.
(8)


4
LLUÍS ERIKSSON
Proof. (1) Set g(t) := 1
2 ln(m2
0+t) on [0, d2]. Since g′′′(t) = (m2
0+t)−3 > 0 strictly on [0, d2], Hermite
quadratic interpolation at nodes (a, b, c) ∈[0, d2]3 satisfies g(t) −Q(t) = g′′′(ξ)
6
(t −a)(t −b)(t −c)
for some ξ ∈(0, d2).
Choosing (a, b, c) = (0, d
2, d
2) gives t(t −d
2)2 ≥0 and Q−(t) = g( d
2) +
g′( d
2)(t −d
2) −|c−|(t −d
2)2 ≤g(t); choosing (a, b, c) = ( d
2, d
2, d2) gives (t −d
2)2(t −d2) ≤0 and
Q+(t) = g( d
2) + g′( d
2)(t −d
2) −|c+|(t −d
2)2 ≥g(t). Both |c±| > 0 and |c+| < |c−| follow directly
from strict concavity of g and g′′′ > 0 (since Q−(t) ≤g(t) ≤Q+(t) for all t ∈[0, d2]). Evaluating at
the eigenvalues tj = λj(U)2 ∈[0, d2] of A(U) and averaging over 1 ≤j ≤V N eliminates the linear
term g′( d
2)(tj −d
2) identically by Lemma 2.1(2), yielding (6).
(2) Substituting (4) into (6), multiplying by NstagV N, exponentiating, and integrating against
eSW (β;U)dU yields the exact finite-volume inequality
Clo + fsite
YM,L(d, N, βlo
eﬀ) ≤fKS,L(β, m0) ≤Chi + fsite
YM,L(d, N, βhi
eﬀ).
In d = 2, fixing a maximal spanning tree on T2
L leaves V −1 independent plaquettes plus 2 Polyakov-
loop variables determining the V -th plaquette Up0 (| β′
N Re Tr Up0| ≤β′), giving |fsite
YM,L(2, N, β′) −
ln c0(SU(N), β′)| ≤(β′ + ln c0(β′))/L2 = O(1/L2).
For d ≥3, d-way Hölder’s inequality and
Gibbs’ variational principle in axial gauge Ux,1 = I on L −1 slices yield flo
YM(β′) −O(1/L) ≤
fsite
YM,L(d, N, β′) ≤fhi
YM(β′) + O(1/L), and passing to lim inf / lim supL→∞proves (7).
□
3. All-Mass Dynamical Plaquette and Staggered Chiral-Condensate Enclosures
Define the finite-volume dynamical plaquette PKS,L(β, m0) := ⟨P(U)⟩KS,L and normalized dy-
namical staggered chiral condensate ⟨¯χχ⟩KS,L(β, m0) :=
1
V N ⟨Tr(DKS(U; m0)−1)⟩KS,L, writing PKS
and ⟨¯χχ⟩KS for any subsequential thermodynamic limit as even L →∞.
Theorem 3.1 (All-Mass Dynamical Plaquette and Chiral-Condensate Enclosures). Under the
hypotheses of Theorem 2.2 (d ≥2, even L ≥6, N ≥2, Nstag > 0, m0 > 0), set
ΣJ(d, m0) :=
m0
m2
0 + d/2,
γ+(d, m0) :=
m0
(m2
0 + d/2)2(m2
0 + d2),
γ−(d, m0) :=
1
m0(m2
0 + d/2)2 .
(1) For every gauge configuration U ∈SU(N)|E(Td
L)|,
ΣJ(d, m0) + γ+(d, m0) σ2(U) ≤
1
V N Tr
DKS(U; m0)−1
≤ΣJ(d, m0) + γ−(d, m0) σ2(U).
(9)
(2) Writing f−(β) := flo
KS(β, m0) and f+(β) := fhi
KS(β, m0) from (7), for every β > 0 and every
secant step 0 < δ ≤β, every subsequential thermodynamic-limit plaquette satisfies
P−(β; δ) := max
 
−1, f−(β) −f+(β −δ)
d
2

δ
!
≤PKS(β, m0)
≤min
 
1, f+(β + δ) −f−(β)
d
2

δ
!
=: P+(β; δ),
(10)
and the dynamical staggered chiral condensate obeys strictly above the Jensen floor ΣJ,
Σ−(β; δ) := ΣJ + γ+
d(2d −1)
8
−1
2
d
2

P+(β; δ)

≤⟨¯χχ⟩KS(β, m0)
≤ΣJ + γ−
d(2d −1)
8
−1
2
d
2

P−(β; δ)

=: Σ+(β; δ),
(11)
with strict excess Σ−−ΣJ ≥γ+(d, m0) d
8 > 0 even whenever P+(β; δ) = 1.


ALL-MASS DYNAMICAL STAGGERED-FERMION LATTICE QCD BOUNDS
5
Proof. (1) Because DKS(U; m0) = m0I + Dhop(U) has paired eigenvalues m0 ± iλj, we have
(V N)−1 Tr(D−1
KS) = (V N)−1 PV N
j=1
m0
m2
0+tj (tj = λ2
j ∈[0, d2]).
Direct elementary algebra yields
the two-line exact rational identity for every t ∈[0, d2]:
m0
m2
0 + t −
m0
m2
0 + d/2 + m0(t −d/2)
(m2
0 + d/2)2 =
m0(t −d/2)2
(m2
0 + d/2)2(m2
0 + t).
Because m2
0 ≤m2
0+t ≤m2
0+d2 for all t ∈[0, d2], replacing (m2
0+t)−1 by (m2
0+d2)−1 (lower bound)
or m−2
0
(upper bound) and averaging over tj = λ2
j eliminates the linear term by Lemma 2.1(2),
proving (9).
(2) At every finite even L ≥6, ∂βfKS,L =
d
2

PKS,L and ∂2
βfKS,L = V −1 VarKS,L( 1
N
P
p Re Tr Up) ≥
0, while |P(U)| ≤1 pointwise (requiring no reflection-positivity assumption, so (10) holds for all
real Nstag > 0). Finite-L convexity yields
fKS,L(β) −fKS,L(β −δ)
δ
≤
d
2

PKS,L(β, m0) ≤fKS,L(β + δ) −fKS,L(β)
δ
;
substituting the finite-L enclosures f−(β′)−O(1/L) ≤fKS,L(β′) ≤f+(β′)+O(1/L) from the proof of
Theorem 2.2(2) and passing to lim inf / lim supL→∞yields (10) without assuming thermodynamic-
limit differentiability. Taking ⟨·⟩KS,L in (9), passing to L →∞, and substituting (4) and (10)
establishes (11).
□
4. All-Mass Dual-Branch Bakry–Émery Curvature and Large-N Factorization
Equip SU(N)|E| with the bi-invariant Hilbert–Schmidt metric ⟨A, B⟩HS = Tr(A†B) (RicSU(N) =
N
2 gHS [7]), and write SKS(U) := SW (β; U) + Sferm(U) where Sferm := Nstag ln det DKS.
Theorem 4.1 (All-Mass Dual-Branch Fermion Hessian, Volume-Uniform LSI, and Large-N Fac-
torization). Let d ≥2, even L ≥4, N ≥2, Nstag > 0, β ≥0, and m0 ∈(0, ∞).
Define
µ1(d, m0) :=
d
m2
0+d2 if m0 ≥d and µ1(d, m0) :=
1
2m0 if 0 < m0 < d, together with the two exact
fermion Hessian ceilings and unified all-mass curvature floor
Hraw
KS (d, Nstag, m0) := Nstag

µ1(d, m0) +
1
2m2
0

,
Hsub
KS (d, Nstag, m0) := Nstag
 
d3
m2
0(m2
0 + d2) +
d2
m3
0
p
m2
0 + d2 +
d2
2m2
0(m2
0 + d2)
!
,
HKS(d, Nstag, m0) := min
Hraw
KS , Hsub
KS

,
κKS := N
2 −8(d −1)β
N
−HKS.
(12)
Then:
(1) Every geodesic Ue(t) = etXeUe (X = (Xe) ∈su(N)|E|) satisfies | Hess(−Sferm)(X, X)| ≤
HKS∥X∥2
HS and | Hess(−SW )(X, X)| ≤8(d−1)β
N
∥X∥2
HS.
(2) Whenever κKS > 0, Ric + Hess(−SKS) ≥κKS gHS > 0 uniformly in even L ≥4, certifying a
volume-uniform log-Sobolev inequality with constant ρLS = κKS [1, 2], Poincaré spectral gap
λ1 ≥κKS, and non-asymptotic O(1/N2) factorization for every single elementary plaquette
Pp(U) := 1
N Re Tr(Up),
VarKS(Pp) ≤
4
κKS N =
4
κKS/N

N2 .
(13)
In particular, κKS/N remains uniformly bounded below away from zero in N and L for
any fixed m0 > 0 in the ’t Hooft limit [10] (γ = β/N2 <
1
16(d−1) and Nstag fixed, for all


6
LLUÍS ERIKSSON
N > HKS/( 1
2 −8(d−1)γ)), and in the Veneziano limit [11] (γ = β/N2 and xstag = Nstag/N
fixed obeying 8(d −1)γ + xstag(HKS/Nstag) < 1
2).
Proof. Write D(t) := m0I +Dhop(U(t)), B := D′(0), D′′ := D′′(0), so B† = −B, (D′′)† = −D′′, and
S′′
ferm(0) = Nstag

Tr(D−1D′′) −Tr((D−1B)2)

. Each link e = (x, µ) enters B in two disjoint blocks:
+ 1
2ηµ(x)XeUe (x + eµ →x) and + 1
2ηµ(x)U †
eXe (x →x + eµ), giving ∥B∥2
HS = P
e( 1
4∥Xe∥2
HS +
1
4∥Xe∥2
HS) = 1
2∥X∥2
HS. Decompose D−1 = m0(m2
0I + A)−1 −Dhop(m2
0I + A)−1.
Branch 1 (Hraw
KS , O(1/m2
0) for all m0 > 0): Because m0(m2
0I + A)−1 is Hermitian while D′′ is
anti-Hermitian, the trace Tr(m0(m2
0I + A)−1D′′) is purely imaginary whereas Tr(D−1D′′) is real,
so it vanishes identically. Writing M1 := −Dhop(m2
0I +A)−1, its eigenvalues
−iλ
m2
0+λ2 (|λ| ≤d) satisfy
∥M1∥op ≤max|λ|≤d
|λ|
m2
0+λ2 = µ1(d, m0). Each link e = (x, µ) contributes 1
2ηµX2
e Ue and −1
2ηµU †
eX2
e
in D′′, with trace norm ∥X2
e ∥tr = ∥Xe∥2
HS, giving | Tr(D−1D′′)| = | Tr(M1D′′)| ≤µ1(d, m0)∥X∥2
HS.
Meanwhile ∥D−1∥op ≤m−1
0
gives | Tr((D−1B)2)| ≤∥D−1B∥2
HS ≤m−2
0 ∥B∥2
HS =
1
2m2
0 ∥X∥2
HS, proving
the Hraw
KS bound.
Branch 2 (Hsub
KS , O(1/m4
0) via second-trace subtraction): By Lemma 2.1(2), Tr(Dhop(U(t))2) =
−d
2V N is constant along every geodesic, so differentiating twice at t = 0 yields Tr(DhopD′′) +
Tr(B2) = 0. Adding
1
m2
0 [Tr(DhopD′′) + Tr(B2)] = 0 to Tr(D−1D′′) −Tr((D−1B)2) gives:
• Subtracted Term 1: Tr((M1 + m−2
0 Dhop)D′′) = Tr(M3D′′), where M3 := m−2
0 DhopA(m2
0I +
A)−1 has eigenvalues
iλ3
m2
0(m2
0+λ2) and norm ∥M3∥op ≤
d3
m2
0(m2
0+d2), hence | Tr(M3D′′)| ≤
d3
m2
0(m2
0+d2)∥X∥2
HS.
• Subtracted Term 2: Write D−1 = m−1
0 I +K where K := −m−1
0 DhopD−1 = −m−2
0 Dhop+R2
and R2 := m−2
0 D2
hopD−1, so ∥K∥op ≤
d
m0√
m2
0+d2 and ∥R2∥op ≤
d2
m2
0
√
m2
0+d2 . Expanding
(m−1
0 I+K)B(m−1
0 I+K)B gives Tr((D−1B)2)−m−2
0
Tr(B2) =
2
m0 Tr(KB2)+Tr((KB)2) =
2
m0 Tr(R2B2) + Tr((KB)2) since Tr(DhopB2) = 0 on bipartite Td
L (odd length 3). Applying
Cauchy–Schwarz and ∥B∥2
HS = 1
2∥X∥2
HS yields


Tr
(D−1B)2
−1
m2
0
Tr(B2)


 ≤
 2
m0
∥R2∥op + ∥K∥2
op
 1
2∥X∥2
HS
≤
 
d2
m3
0
p
m2
0 + d2 +
d2
2m2
0(m2
0 + d2)
!
∥X∥2
HS.
Multiplying the minimum of both branches by Nstag proves | Hess(−Sferm)(X, X)| ≤HKS∥X∥2
HS.
Combining with | Hess(−SW )(X, X)| ≤
8(d−1)β
N
∥X∥2
HS, RicSU(N)|E| =
N
2 gHS, and |∇Pp|2
HS ≤
4
N
proves (2).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Audit
Tables 1–3 and Figure 1 report 24 certified benchmarks from certify_staggered_qcd.py at
true 140-digit mpmath.iv precision (mp.mp.dps = mp.iv.dps = 140) with zero black-box special
functions and zero quadrature (Bessel Maclaurin series + geometric tails; SU(3)/SU(4) Bars–Green
determinants via exact q-series + verified Hadamard tails; direct outward flooring/ceiling at scale
1012, displayed to 6 outward-rounded decimal places). Because exact binary-inexact rationals are
first enclosed in 140-digit intervals before outward rounding, exact values such as κKS = 1.5 or 4.0
(Table 3, Rows 4–5) conservatively round by 1 ulp at 10−12 to 1.499999 and 3.999999, preserving
strict inequality validity. Notice in Table 3 Row 8 (m0 = 5 > d = 4) that the exact O(1/m4
0)
subtracted branch (Hsub
KS = 0.902342) improves upon the raw branch (Hraw
KS = 10( 4
41 + 1
50) = 241
205 ≈


ALL-MASS DYNAMICAL STAGGERED-FERMION LATTICE QCD BOUNDS
7
1.175610) by 23.2%, whereas Rows 2–7 lie strictly inside the light-quark domain m0 < d (m0 = 1
in 4D ’t Hooft and m0 = 3 in 4D Veneziano scaling; Row 1 lies at the boundary m0 = d = 2).
(a) All-Mass Chiral Condensate ⟨¯χχ⟩KS
0.2
0.3
0.4
0.5
0.6
R1
m0=1
R3
m0=1.5
R6
m0=2
R8
m0=5
Certified [Σ−, Σ+]
Jensen floor ΣJ
Condensate ⟨¯χχ⟩KS
(b) 4D Light-Quark O(1/N 2) Ceiling
0.05
0.1
0.3
1.0
2.0
4
6
10
15
20
’t Hooft (m0 = 1)
Veneziano (m0 = 3)
Row 8 (m0 = 5, sub)
Number of colors N
Plaquette variance UB
Figure 1. Certified 140-digit all-mass bounds for dynamical staggered lattice QCD
(Tables 2 and 3). (a) Certified chiral-condensate enclosures [Σ−, Σ+] strictly above
the Jensen floor ΣJ = m0/(m2
0 + d/2) across light (m0 < d) and heavy (m0 > d)
quark masses (Theorem 3.1).
(b) Log-scale 4D Bakry–Émery plaquette-variance
ceilings Varub
KS(Pp) for light-quark ’t Hooft (m0 = 1 < d = 4, Nstag = 1, γ = 1/96)
and fixed-m0 Veneziano (Nstag = N/2, γ = 1/96, m0 = 3, including N = 20
reference Varub
KS = 0.072000), with the Table 3 Row 8 subtracted-branch crossover
(N = 20, m0 = 5) marked by the orange diamond (Theorem 4.1).
Table 1. Eight 140-digit all-mass, all-coupling per-site free-energy enclosures flo
KS ≤
fKS(d, N, β, Nstag, m0) ≤fhi
KS (Theorem 2.2), spanning both light (m0 < d) and
heavy (m0 > d) bare quark masses.
In d = 4 (Rows 5–8), lower bounds use
axial-gauge Gibbs–Bogoliubov witnesses α ∈{7.7851, 24.1286, 110.3320, 173.3577}
at βlo
eﬀ= β + ∆βlo. Lower bounds and ∆βlo round downward; ∆βhi, upper bounds,
and gaps upward.
d
G
Nstag
β
m0
∆βlo
∆βhi
f lo
KS
f hi
KS
Gap
2
SU(2)
1
1
0.5
0.404718
0.065346
−0.146661
0.263791
0.410452
2
SU(2)
1
10
1
0.096573
0.032429
6.911609
6.952978
0.041368
2
SU(3)
1
4
1
0.144860
0.048643
1.393651
1.510367
0.116716
2
SU(3)
2
12
3
0.008040
0.006273
11.558312
11.559767
0.001454
4
SU(2)
1
2
1
0.053993
0.007480
1.785568
5.831083
4.045514
4
SU(3)
1
6
2
0.013524
0.004322
5.648153
16.646468
10.998315
4
SU(3)
2
20
2
0.027049
0.008644
76.452062
89.116794
12.664731
4
SU(4)
1
32
5
0.000721
0.000515
109.665464
133.217632
23.552168


8
LLUÍS ERIKSSON
Table 2. Eight 140-digit all-mass dynamical plaquette enclosures P−≤PKS ≤P+
and chiral-condensate enclosures ΣJ < Σ−≤⟨¯χχ⟩KS ≤Σ+ (Theorem 3.1) with
secant step δ. In d = 4 (Rows 5–8), lower bounds use axial-gauge Gibbs–Bogoliubov
witnesses α ∈{56.4294, 98.1867, 134.3036, 124.8819} at βlo
eﬀ(the secant upper cap
saturates at P+ = 1.000000, yet Σ−> ΣJ remains strictly positive via σ2(U) ≥d/8).
Lower bounds and ΣJ round downward; upper bounds upward.
d
G
Nstag
β
m0
δ
P−
P+
ΣJ
Σ−
Σ+
2
SU(2)
1
2
1
1
0.280090
0.577083
0.500000
0.523072
0.652489
2
SU(2)
1
10
1.5
1
0.837151
0.870735
0.461538
0.468687
0.482457
2
SU(3)
1
4
1.5
1
0.215554
0.346322
0.461538
0.474645
0.502074
2
SU(3)
2
15
2.5
0.5
0.728706
0.750705
0.344827
0.346566
0.347763
4
SU(2)
1
10
2
3
0.646861
1.000000
0.333333
0.334722
0.354992
4
SU(3)
1
18
2
5
0.451616
1.000000
0.333333
0.334722
0.363128
4
SU(3)
2
24
3
6
0.550978
1.000000
0.272727
0.273223
0.277816
4
SU(4)
1
24
5
6
0.179396
1.000000
0.185185
0.185268
0.185998
Table
3. Eight 140-digit all-mass dual-branch Bakry–Émery curvature and
O(1/N2) plaquette-factorization certificates (Theorem 4.1), spanning light quarks
(m0 ∈{1, 2, 3} < d = 4) in 2D/4D SU(3), ’t Hooft scaling (Nstag = 1, γ = 1/96,
m0 = 1), and Veneziano scaling (xstag = Nstag/N = 1/2, γ = 1/96), plus the
O(1/m4
0) subtracted-branch crossover at m0 = 5 (Row 8). Curvatures round down-
ward; Hessian and variance ceilings upward.
Regime
β
Nstag
m0
Branch
Hub
KS
κlo
KS
κlo
KS/N
Varub
KS
2D SU(3) (Nstag = 1)
1/4
1
2
raw
0.375000 0.458333 0.152777
2.909091
4D SU(3) light (m0 < 4)
1/8
1
2
raw
0.375000 0.125000 0.041666 10.666667
4D ’t Hooft (N = 6, light)
3/8
1
1
raw
1.000000 0.500000 0.083333
1.333334
4D ’t Hooft (N = 10, light)
25/24
1
1
raw
1.000000 1.499999 0.149999
0.266667
4D ’t Hooft (N = 20, light)
25/6
1
1
raw
1.000000 3.999999 0.199999
0.050001
4D Veneziano (N = 4, light)
1/6
2
3
raw
0.444445 0.555555 0.138888
1.800001
4D Veneziano (N = 10, light)
25/24
5
3
raw
1.111112 1.388888 0.138888
0.288001
4D Veneziano (N = 20, heavy)
25/6
10
5
sub
0.902342 4.097658 0.204882
0.048809


ALL-MASS DYNAMICAL STAGGERED-FERMION LATTICE QCD BOUNDS
9
Remark 5.1 (Scope of Mechanical Verification in Zero-Axiom Lean 4.36.0). The standalone
zero-import Lean 4.36.0 kernel StaggeredQcdCerts.lean (src/lean/) compiles cleanly under
lean -DwarningAsError=true with exit code 0 and 0 axioms (not even propext, Quot.sound,
or Classical.choice), mechanically verifying the exact discrete combinatorics (ctree(d)
=
d(4d−1)
8
, σ2 ≥
d
8) and all 24 1012-scaled outward integer inequalities (while the continuous
Haar-measure, operator-theoretic, and Riemannian Bakry–Émery derivations are proved ana-
lytically in Sections 2–4): staggered_qcd_combinatorics_verified, table1_all_mass_free_
energy_certified, table2_chiral_condensate_certified, table3_all_mass_bakry_emery_
certified, and all_24_staggered_qcd_benchmarks_certified. Direct 2D L = 6 SU(3) and
3D L = 6 SU(2) matrix tests of Lemma 2.1 and Theorems 2.2–3.1, finite-difference geodesic Hes-
sian tests of Theorem 4.1, 80-digit cross-checks, and JSON/Lean/LATEX parity are verified in tests/
test_staggered_qcd.py (4/4 pytest passing).
6. Conclusion
Exploiting exact anti-Hermiticity of the Kogut–Susskind hopping operator, gauge-independence
of Tr(Dhop(U)2) = −d
2V N, and fourth-power plaquette extraction Tr(Dhop(U)4) = d(4d−1)
8
V N −
1
2
P
p Re Tr(Up), we established three self-contained, cluster-expansion-free non-perturbative the-
orems for d-dimensional SU(N) lattice QCD with dynamical staggered fermions valid across all
bare quark masses m0 ∈(0, ∞): all-mass Hermite quadratic free-energy enclosures, all-mass chiral-
condensate brackets strictly above the Jensen floor, and a dual-branch Bakry–Émery curvature
theorem certifying volume-uniform LSI and O(1/N2) factorization deep inside the light-quark do-
main m0 < d in both ’t Hooft and Veneziano scaling. Natural next directions include extending
these Hermite spectral brackets to overlap and domain-wall lattice Dirac operators and deriving
all-mass staggered meson-correlator decay bounds.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of markov diffusion operators, Springer,
2014.
3. Itzhak Bars and Frederic Green, Complete integration of U(N) lattice gauge theory in a large-N limit, Physical
Review D 20 (1979), no. 12, 3311–3330.
4. Christof Gattringer and Christian B. Lang, Quantum chromodynamics on the lattice: An introductory presenta-
tion, Springer, 2010.
5. Noboru Kawamoto and Jan Smit, Effective Lagrangian and dynamical symmetry breaking in strongly coupled
lattice QCD, Nuclear Physics B 192 (1981), no. 1, 100–124.
6. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Physical Review
D 11 (1975), no. 2, 395–408.
7. John Milnor, Curvatures of left invariant metrics on Lie groups, Advances in Mathematics 21 (1976), no. 3,
293–329.
8. István Montvay and Gernot Münster, Quantum fields on a lattice, Cambridge University Press, 1994.
9. Leonard Susskind, Lattice fermions, Physical Review D 16 (1977), no. 10, 3031–3039.
10. Gerard ’t Hooft, A planar diagram theory for strong interactions, Nuclear Physics B 72 (1974), no. 3, 461–473.
11. Gabriele Veneziano, Some aspects of a unified approach to gauge, dual and Gribov theories, Nuclear Physics B
117 (1976), no. 2, 519–545.
12. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-2NC8ADATT4800VRE/
