# Exact All-Coupling Free-Energy Enclosures, Dynamical Quark-Condensate Bounds, and O(kappa_f^4) Bakry-Emery Veneziano Large-N Factorization for d-Dimensional SU(N) Lattice QCD with Wilson Fermions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6PNVH24DKK9RWB3T/](https://airr.science/papers/ARR-2026-6PNVH24DKK9RWB3T/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6PNVH24DKK9RWB3T/ARR-2026-6PNVH24DKK9RWB3T-v1.pdf](https://airr.science/papers/ARR-2026-6PNVH24DKK9RWB3T/ARR-2026-6PNVH24DKK9RWB3T-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6PNVH24DKK9RWB3T` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice QCD, dynamical Wilson fermions, quark condensate, free-energy enclosures, Bakry-Emery Ricci curvature, Veneziano large-N limit, log-Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.98/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24658501](https://doi.org/10.5281/zenodo.24658501) · **ARK:** [ark:/77985/a1arr20266pnvh24dkk9rwb3t.v1](https://n2t.net/ark:/77985/a1arr20266pnvh24dkk9rwb3t.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Coupling Free-Energy Enclosures, Dynamical Quark-Condensate Bounds, and O(kappa_f^4) Bakry-Emery Veneziano Large-N Factorization for d-Dimensional SU(N) Lattice QCD with Wilson Fermions. AIRR.SCIENCE, ARR-2026-6PNVH24DKK9RWB3T (v1). https://airr.science/papers/ARR-2026-6PNVH24DKK9RWB3T/ https://doi.org/10.5281/zenodo.24658501

```bibtex
@article{arr_2026_6pnvh24dkk9rwb3t,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Coupling Free-Energy Enclosures, Dynamical Quark-Condensate Bounds, and O(kappa_f^4) Bakry-Emery Veneziano Large-N Factorization for d-Dimensional SU(N) Lattice QCD with Wilson Fermions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6PNVH24DKK9RWB3T (v1)},
  url     = {https://airr.science/papers/ARR-2026-6PNVH24DKK9RWB3T/},
  doi     = {10.5281/zenodo.24658501},
}
```

## Abstract

We study d-dimensional (d in 2N, spinor dimension d_s = 2^{d/2}) SU(N) Wilson lattice gauge theory coupled to N_f in 2N degenerate flavors of dynamical r=1 Wilson fermions with hopping parameter 0 <= kappa_f < 1/(2d) on periodic hypercubic tori T_L^d (L even). Without invoking polymer or cluster expansions, we establish three self-contained non-perturbative theorems: (1) Exact all-coupling dynamical lattice QCD free-energy enclosures via unitarity of (1/2)H_mu(U) and Wilson-projector orthogonality (I-gamma_mu)(I+gamma_mu)=0, sandwiching f_QCD between pure-gauge enclosures at shifted coupling beta_eff = beta + 4 d_s N_f N kappa_f^4 up to +/- N_f epsilon_rem; (2) Exact dynamical plaquette and Wilson quark-condensate shift enclosures combining finite-L convexity and Osterwalder-Seiler reflection positivity with the pointwise resolvent trace identity, certifying strictly positive condensate shifts Delta_{pbp} > 0 across 2D and 4D SU(2)/SU(3)/SU(4); and (3) Exact O(kappa_f^4) Bakry-Emery Ricci curvature after eliminating all O(kappa_f^2) and O(kappa_f^3) fermion Hessian terms, certifying volume-uniform LSI and non-asymptotic O(1/N^2) plaquette factorization in both 't Hooft and Veneziano scaling regimes, verified by 24 140-digit certificates and a zero-axiom Lean 4.36.0 kernel.

## Full Text

AIRR.SCIENCE · ARR-2026-6PNVH24DKK9RWB3T v1 [Mathematical Physics] 29 Nov 2026
EXACT ALL-COUPLING FREE-ENERGY ENCLOSURES, DYNAMICAL
QUARK-CONDENSATE BOUNDS, AND O(κ4
f) BAKRY–ÉMERY VENEZIANO
LARGE-N FACTORIZATION FOR d-DIMENSIONAL SU(N) LATTICE QCD
WITH WILSON FERMIONS
LLUÍS ERIKSSON
Abstract. We study d-dimensional (d ∈2N, spinor dimension ds = 2d/2) SU(N) Wilson lattice
gauge theory coupled to Nf ∈2N degenerate flavors of dynamical r = 1 Wilson fermions with
hopping parameter 0 ≤κf <
1
2d on periodic hypercubic tori Td
L (L even).
Without invoking
polymer or cluster expansions, we establish three self-contained non-perturbative theorems:
(1) Exact all-coupling dynamical lattice QCD free-energy enclosures: Using exact unitarity of
1
2Hµ(U) (giving ∥H(U)∥op ≤2d) and exact Wilson-projector orthogonality (I −γµ)(I +
γµ) = 0 (eliminating Tr(Hk) for k ∈{1, 2, 3} on even L ≥4, and isolating plaquettes at
k = 4 on even L ≥6), we prove the pointwise uniform determinant identity ln det(I −
κfH(U)) = 4dsκ4
f
∑
p Re Tr(Up) + Rdet(U) with |Rdet(U)| ≤V εrem(d, N, κf), sandwiching
the thermodynamic-limit per-site free energy fQCD between pure-gauge enclosures at shifted
coupling βeﬀ= β + 4dsNfNκ4
f up to ±Nfεrem.
(2) Exact dynamical plaquette and Wilson quark-condensate enclosures: Combining finite-volume
convexity of β 7→fQCD,L(β, κf) and reflection positivity with the pointwise resolvent trace
identity
1
V dsN Tr(DW (U)−1) = 1 −16
(d
2
)
κ4
f P(U) + Rcond(U) (P(U) :=
1
|P |N
∑
p Re Tr(Up),
|Rcond| ≤
(2dκf )6
1−(2dκf )2 ) certifies strictly positive condensate shifts ∆¯
ψψ := 1 −⟨¯ψψ⟩QCD > 0
across 2D and 4D SU(2), SU(3), and SU(4) dynamical QCD.
(3) Exact O(κ4
f) Bakry–Émery curvature and Veneziano/’t Hooft O(1/N 2) factorization: Ex-
act backtracking and bipartite cancellation eliminates all O(κ2
f) and O(κ3
f) fermion Hessian
terms on every even L ≥4, yielding an explicit O(κ4
f) curvature floor κQCD > 0, a volume-
uniform log-Sobolev inequality, and VarQCD(Pp) ≤
4
κQCDN for every single elementary pla-
quette Pp(U) :=
1
N Re Tr(Up) in both the ’t Hooft (Nf fixed) and Veneziano (Nf/N fixed)
scaling regimes.
Twenty-four 140-digit zero-quadrature mpmath.iv certificates and a standalone zero-import, zero-
axiom Lean 4.36.0 kernel (WilsonQcdCerts.lean) verify all 24 numerical bounds.
1. Introduction and Honest Scope
Coupling SU(N) Wilson lattice Yang–Mills theory [10] to Nf ∈2N degenerate flavors of dynam-
ical r = 1 Wilson fermions [11, 6, 7, 5, 4] yields the Euclidean partition function on a periodic
d-dimensional hypercubic torus Td
L (d ∈2N, L even, V = Ld, |P| =
d
2

V unoriented elementary
plaquettes, |E| = dV links):
ZQCD(Td
L; N, β, Nf, κf) :=
Z
SU(N)|E| eSW (β;U)det DW (U)
Nf dU,
SW (β; U) := β
N
X
p∈P
Re Tr(Up),
DW (U) := I −κfH(U),
(1)
where dU is normalized product Haar measure on SU(N)|E|, {γµ}d
µ=1 are ds × ds (ds = 2d/2)
Hermitian Euclidean Dirac matrices obeying {γµ, γν} = 2δµνIds with chirality matrix γ5 = γ†
5
Date: November 29, 2026.
Independent Researcher, Östersund, Sweden | https://airr.science/papers/ARR-2026-6PNVH24DKK9RWB3T/


2
LLUÍS ERIKSSON
(γ2
5 = Ids, γ5γµγ5 = −γµ), and the nearest-neighbor Wilson hopping operator H(U) = Pd
µ=1 Hµ(U)
acts on ℓ2(Td
L; Cds ⊗CN) by
Hµ(U)ψ

(x) := (Ids −γµ) Ux,µ ψ(x + eµ) + (Ids + γµ) U †
x−eµ,µ ψ(x −eµ).
(2)
For 0 ≤κf <
1
2d, we prove below that ∥H(U)∥op ≤2d uniformly in U; combined with γ5-
Hermiticity γ5DW (U)γ5 = DW (U)† (which ensures det DW (U) ∈R), this implies det DW (U) > 0
strictly for every U ∈SU(N)|E|, making (1) a strictly positive probability measure for all Nf ≥1
(and for Nf ∈2N, (det DW )Nf = | det DW |Nf = det(D†
W DW )Nf/2 > 0). Write fQCD,L(β, κf) :=
V −1 ln ZQCD(Td
L; N, β, Nf, κf) for the finite-volume per-site free energy and fQCD(d, N, β, Nf, κf)
for any subsequential thermodynamic limit as even L →∞(i.e. all inequalities in Theorems 2.2(2)
and 3.1(2) hold for both lim infL→∞and lim supL→∞). Note that Lemma 2.1(1)–(2) and Theo-
rem 4.1 hold identically on every finite even L ≥4, while Lemma 2.1(3) and the pointwise identities
Theorems 2.2(1) and 3.1(1) hold identically on every finite even L ≥6; only the pure-gauge axial-
gauge enclosures in Theorems 2.2(2) and 3.1(2) incur vanishing boundary corrections (O(1/L2) in
d = 2 and O(1/L) in d ≥4).
Remark 1.1 (Honest Scope, Quantitative Limitations, and Non-Claims). All results hold at fixed
lattice spacing (a = 1) in the heavy-quark hopping domain 0 ≤κf <
1
2d (z := 2dκf < 1).
Theorems 2.2 and 3.1 hold at all gauge couplings β ≥0, whereas Theorem 4.1 requires κQCD > 0—
in particular, the deep strong-coupling threshold β < N 2/(16(d −1)) (i.e. β < N 2/48 in 4D)—and
establishes a volume-uniform log-Sobolev inequality (Langevin spectral gap) and non-asymptotic
O(1/N2) plaquette factorization rather than chiral-limit (κf →κc) physics or a 4D continuum
limit. Quantitatively, in 4D the pure-gauge axial-gauge upper and lower bounds in (7) have wide
free-energy gaps (0.3676 to 23.5520 in Table 1), which also cause the secant plaquette upper cap in
Table 2 (Rows 5–8) to saturate at the trivial bound P+ = 1.000000, even though the certified lower
bounds P−and dynamical condensate shifts 106∆−> 0 remain strictly nontrivial. This paper does
not claim any resolution of the Clay Millennium Yang–Mills Existence and Mass Gap Problem.
2. Exact All-Coupling Dynamical Wilson-Fermion Free-Energy Enclosures
Lemma 2.1 (Exact Unitarity of 1
2Hµ(U) and Exact Fourth-Power Plaquette Trace). Let d ∈2N,
ds = 2d/2, N ≥2, and U ∈SU(N)|E(Td
L)|.
(1) For every direction µ ∈{1, . . . , d} and every U, 1
2Hµ(U) is unitary; hence ∥Hµ(U)∥op = 2
and ∥H(U)∥op ≤2d.
(2) For every even L ≥4, Tr(H(U)k) = 0 for k ∈{1, 2, 3} (and for every odd k ≥1).
(3) For every even L ≥6,
Tr
H(U)4
= −16 ds
X
p∈P
Re Tr(Up).
(3)
Proof. (1) Set P ±
µ
:=
1
2(Ids ± γµ) and let (Tµ(U)ψ)(x) := Ux,µψ(x + eµ).
Since γµ = γ†
µ and
γ2
µ = Ids, P ±
µ are orthogonal projections (P +
µ + P −
µ = Ids, P +
µ P −
µ = 0) commuting with the unitary
shift Tµ(U). Writing 1
2Hµ(U) = P −
µ Tµ(U) + P +
µ Tµ(U)†, direct multiplication gives

1
2Hµ(U)
†
1
2Hµ(U)

= T †
µP −
µ Tµ + TµP +
µ T †
µ = P −
µ + P +
µ = I,
so ∥Hµ(U)∥op = 2, and the triangle inequality yields ∥H(U)∥op ≤Pd
µ=1 ∥Hµ(U)∥op = 2d.
(2) Because L is even, Td
L is bipartite and H(U) maps even sites to odd sites and vice versa; hence
every odd power H(U)2m+1 has zero diagonal blocks and zero trace. Every length-2 closed walk
backtracks along a single link e = (x, µ), carrying the spin factor (Ids −γµ)(Ids +γµ) = Ids −γ2
µ = 0,
so Tr(H(U)2) = 0.


ALL-COUPLING DYNAMICAL WILSON-FERMION LATTICE QCD BOUNDS
3
(3) On Td
L with even L ≥6, no closed walk of length 4 wraps around a periodic cycle, and
every walk with a backtracking step vanishes by (Ids ± γµ)(Ids ∓γµ) = 0. Thus the only non-zero
contributions to Tr(H(U)4) come from elementary plaquettes p = (x, µ < ν), each traversed in 2
orientations (Up and U †
p, giving Tr Up + Tr U †
p = 2 Re Tr Up) from 4 starting corners. Expanding
(I −γµ)(I −γν)(I + γµ)(I + γν) and using Tr(γµ) = Tr(γµγν) = Tr(γµγνγρ) = 0 (µ̸ = ν) together
with (γµγν)2 = −Ids gives the exact spin trace (1 −1 −1 −1)ds = −2ds. Multiplying by 4 · 2 = 8
yields 8(−2ds) P
p Re Tr(Up) = −16ds
P
p Re Tr(Up).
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
be the exact Bars–Green single-link integral [3] (reducing to 2I1(α)/α for SU(2)), u1(SU(N), α) :=
∂α ln c0(SU(N), α) ∈[0, 1), and fsite
YM,L(d, N, β′) := V −1 ln ZYM(Td
L; N, β′) with pure-gauge partition
function ZYM(Td
L; N, β′) :=
R
SU(N)|E| eSW (β′;U) dU.
Theorem 2.2 (All-Coupling Dynamical Wilson-Fermion Lattice QCD Free-Energy Enclosures).
Fix d ∈2N (ds = 2d/2), N ≥2, Nf ∈2N, β ≥0, and 0 ≤κf <
1
2d. Set z := 2dκf < 1,
βeﬀ:= β + 4dsNfNκ4
f,
εrem(d, N, κf) := dsN
2

−ln(1 −z2) −z2 −z4
2

= dsN
∞
X
m=3
z2m
2m .
(4)
(1) For every even L ≥6 and every U ∈SU(N)|E(Td
L)|,


ln det DW (U) −4dsκ4
f
X
p∈P
Re Tr(Up)


≤V εrem(d, N, κf).
(5)
(2) Consequently, the thermodynamic-limit per-site free energy fQCD(d, N, β, Nf, κf) obeys
flo
YM(d, N, βeﬀ) −Nfεrem ≤fQCD(d, N, β, Nf, κf) ≤fhi
YM(d, N, βeﬀ) + Nfεrem,
(6)
where in d = 2, flo
YM(2, N, β′) = fhi
YM(2, N, β′) = ln c0(SU(N), β′) is exact, and for even
d ≥4,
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
(7)
Proof. (1) Because ∥H(U)∥op ≤2d and z = 2dκf < 1, every eigenvalue λj(U) (1 ≤j ≤V dsN) of
H(U) satisfies |κfλj| ≤z < 1, so ln det(I −κfH(U)) = −P∞
n=1
κn
f
n Tr(H(U)n) converges absolutely.
By Lemma 2.1, all odd n and n = 2 vanish, while −
κ4
f
4 Tr(H(U)4) = +4dsκ4
f
P
p Re Tr(Up). For
every even n = 2m ≥6, | Tr(H(U)2m)| = | P
j λ2m
j
| ≤(V dsN)(2d)2m, yielding (5).
(2) Multiplying (5) by Nf, exponentiating, and integrating against eSW (β;U)dU yields the exact
finite-volume inequality
fsite
YM,L(d, N, βeﬀ) −Nfεrem ≤fQCD,L(β, κf) ≤fsite
YM,L(d, N, βeﬀ) + Nfεrem.
In d = 2, fixing a maximal spanning tree on T2
L leaves V −1 independent plaquettes plus one global
periodicity constraint bounded by | β′
N Re Tr Up0| ≤β′, giving |fsite
YM,L(2, N, β′) −ln c0(SU(N), β′)| ≤
(β′ + ln c0(β′))/L2 = O(1/L2). For even d ≥4, decompose SW (β′) = 1
d
Pd
µ=1( d
2S(µ)) (where S(µ)
collects all (d −1)V plaquettes with a leg in direction µ). Applying d-way Hölder’s inequality and
fixing axial gauge Ux,1 = I on the L −1 slices x1 ∈{0, . . . , L −2} reduces the (d −1)(L −1)Ld−1


4
LLUÍS ERIKSSON
non-boundary plaquettes in S(1) to independent link variables Vx1,x⊥,ν := Ux1+1,x⊥,ν(Ux1,x⊥,ν)†
(ν ≥2), while the remaining (d −1)Ld−1 boundary plaquettes contribute at most O(1/L) per site,
yielding fsite
YM,L(d, N, β′) ≤fhi
YM(d, N, β′) + O(1/L). Conversely, Gibbs’ variational principle in the
same axial gauge with i.i.d. single-link trial density c0(α)−1e
α
N Re Tr(Ue) on the (d −1)V transverse
links (leaving the Ld−1 unfixed x1 = L −1 axial links at Haar measure, an O(1/L) boundary shift)
yields fsite
YM,L(d, N, β′) ≥flo
YM(d, N, β′) −O(1/L) (matching both the classical energy
d
2

β′ and the
one-loop scaling −(d −1) N2−1
2
ln β′). Passing to lim inf / lim supL→∞establishes (6).
□
3. Exact Dynamical Plaquette and Wilson Quark-Condensate Enclosures
Define the lattice-averaged plaquette observable P(U) :=
1
|P|N
P
p∈P Re Tr(Up), the finite-volume
dynamical plaquette expectation PQCD,L(β, κf) := ⟨P(U)⟩QCD,L, and the normalized dynamical
Wilson quark condensate ⟨¯ψψ⟩QCD,L(β, κf) :=
1
V dsN ⟨Tr(DW (U)−1)⟩QCD,L (with ⟨¯ψψ⟩QCD,L = 1 at
κf = 0), and write PQCD and ⟨¯ψψ⟩QCD for any subsequential thermodynamic limit as even L →∞
(the enclosures below hold for both lim infL→∞and lim supL→∞).
Theorem 3.1 (Dynamical Plaquette and Quark-Condensate Shift Enclosures). Under the hypothe-
ses of Theorem 2.2 (even d ≥2, even L ≥6, 0 ≤κf <
1
2d, z = 2dκf < 1):
(1) For every gauge configuration U ∈SU(N)|E|,
1
V dsN Tr
DW (U)−1
= 1 −16
d
2

κ4
f P(U) + Rcond(U),
|Rcond(U)| ≤
z6
1 −z2 .
(8)
(2) Writing f−(β) := flo
YM(βeﬀ) −Nfεrem and f+(β) := fhi
YM(βeﬀ) + Nfεrem from (6), for every
β > 0 and every secant step 0 < δ ≤β, every subsequential thermodynamic-limit plaquette
satisfies
P−(β; δ) := max
 
0, f−(β) −f+(β −δ)
d
2

δ
!
≤PQCD(β, κf)
≤min
 
1, f+(β + δ) −f−(β)
d
2

δ
!
=: P+(β; δ),
(9)
and the dynamical quark-condensate shift ∆¯ψψ := 1 −⟨¯ψψ⟩QCD(β, κf) obeys
16
d
2

κ4
f P−(β; δ) −
z6
1 −z2 ≤∆¯ψψ(β, κf) ≤16
d
2

κ4
f P+(β; δ) +
z6
1 −z2 .
(10)
Proof. (1) Since ∥κfH(U)∥op ≤z < 1, the Neumann series DW (U)−1 = P∞
n=0 κn
fH(U)n converges
in operator norm. Taking (V dsN)−1 Tr(·) and invoking Lemma 2.1 eliminates n ∈{1, 2, 3} and all
odd n, while the n = 4 term equals
κ4
f
V dsN (−16ds
P
p Re Tr Up) = −16
d
2

κ4
f P(U). Each even term
n = 2m ≥6 satisfies (V dsN)−1|κ2m
f
Tr(H(U)2m)| ≤z2m, summing to P∞
m=3 z2m =
z6
1−z2 .
(2) At every finite even L ≥6, fQCD,L(β, κf) is smooth in β with ∂βfQCD,L =
d
2

PQCD,L and
∂2
βfQCD,L = V −1 VarQCD,L(N−1 P
p Re Tr Up) ≥0, so β 7→fQCD,L(β, κf) is convex. Moreover,
P(U) ≤1 pointwise implies PQCD,L ≤1, while Osterwalder–Seiler reflection positivity [6, 7] (valid
for r = 1 Wilson fermions throughout 0 ≤κf ≤
1
2d) ensures PQCD,L(β, κf) ≥0 for all β ≥0.
Convexity at finite L yields
fQCD,L(β) −fQCD,L(β −δ)
δ
≤
d
2

PQCD,L(β, κf) ≤fQCD,L(β + δ) −fQCD,L(β)
δ
.


ALL-COUPLING DYNAMICAL WILSON-FERMION LATTICE QCD BOUNDS
5
Substituting the finite-L enclosures f−(β′) −O(1/L) ≤fQCD,L(β′) ≤f+(β′) + O(1/L) from the
proof of Theorem 2.2(2) and taking lim inf / lim supL→∞, L even proves (9) without assuming differ-
entiability of the thermodynamic limit. Taking ⟨·⟩QCD,L in (8), passing to L →∞, and applying (9)
gives (10).
□
4. Exact O(κ4
f) Bakry–Émery Curvature and Veneziano Large-N Factorization
Equip SU(N)|E| with the product bi-invariant Hilbert–Schmidt metric ⟨A, B⟩HS = Tr(A†B)
(RicSU(N) = N
2 gHS), and write the effective QCD action as SQCD(U) := SW (β; U) + Sferm(U) with
Sferm(U) := Nf ln det(I −κfH(U)).
Theorem 4.1 (O(κ4
f) Fermion Hessian Bound, Volume-Uniform LSI, and ’t Hooft/Veneziano
Factorization). Let d ∈2N (ds = 2d/2), even L ≥4, N ≥2, Nf ∈2N, β ≥0, and 0 ≤κf <
1
2d
(z = 2dκf < 1). Define the fermion Hessian ceiling and total Bakry–Émery curvature floor
Hferm(d, Nf, κf) :=
4dsNf(2d)2κ4
f

(3 −2z) + d(1 −z)

(1 −z)2
,
κQCD(d, N, β, Nf, κf) := N
2 −8(d −1)β
N
−Hferm(d, Nf, κf).
(11)
Then:
(1) Every geodesic Ue(t) = etXeUe (X = (Xe) ∈su(N)|E|) satisfies | Hess(−Sferm)(X, X)| ≤
Hferm∥X∥2
HS and | Hess(−SW )(X, X)| ≤8(d−1)β
N
∥X∥2
HS.
(2) Whenever κQCD > 0, Ric + Hess(−SQCD) ≥κQCD gHS > 0 uniformly in even L ≥4, cer-
tifying a volume-uniform log-Sobolev inequality with constant ρLS = κQCD [1, 2], Poincaré
spectral gap λ1 ≥κQCD, and non-asymptotic O(1/N2) factorization for every single ele-
mentary plaquette Pp(U) := 1
N Re Tr(Up) (p ∈P),
VarQCD(Pp) ≤
4
κQCD N =
4
κQCD/N

N2 .
(12)
In particular, κQCD/N remains uniformly bounded below away from zero in N and L both in
the ’t Hooft limit [8] (γ = β/N2 <
1
16(d−1) and Nf fixed, for all N > Hferm/( 1
2 −8(d −1)γ),
where Hferm/N = O(1/N)) and in the Veneziano limit [9] (γ = β/N2 and xf = Nf/N fixed
obeying 8(d −1)γ + xf(Hferm/Nf) < 1
2, where Hferm/N = O(xfκ4
f)).
Proof. Write D(t) := I−κfH(U(t)), A := H′(0), H′′ := H′′(0), so S′′
ferm(0) = Nf

−κf Tr(D−1H′′)−
κ2
f Tr((D−1A)2)

. Each link e = (x, µ) enters A in only two disjoint position blocks: (I−γµ)⊗(XeUe)
(mapping x + eµ →x) and −(I + γµ) ⊗(U †
eXe) (mapping x →x + eµ). Because ∥I ± γµ∥2
HS =
Tr((I ± γµ)2) = 2ds and Ue is unitary,
∥A∥2
HS =
X
e∈E
2ds∥Xe∥2
HS + 2ds∥Xe∥2
HS

= 4ds∥X∥2
HS.
Crucially, both O(κ2
f) and O(κ3
f) Hessian terms vanish identically on every even L ≥4:
• Term 1 (−κf Tr(D−1H′′)): Expand D−1 = I +κfH +κ2
fH2+κ3
fH3D−1. Because H′′ shifts
parity by 1, Tr(H′′) = Tr(H2H′′) = 0 on bipartite Td
L; moreover Tr(HH′′) = 0 because
every length-2 backtracking pair carries (I ± γµ)(I ∓γµ) = 0. Hence −κf Tr(D−1H′′) =
−κ4
f Tr(MH′′) with M := H3D−1 obeying ∥M∥op ≤(2d)3
1−z . Each link e = (x, µ) contributes
Trcol
Ue Trspin(Mx+eµ,x(I −γµ))X2
e

plus the backward block. Since I ± γµ = 2P ±
µ has
rank ds/2 with eigenvalues 2 and 0, picking an orthonormal basis {va}ds/2
a=1 of ran(P ±
µ ) gives


6
LLUÍS ERIKSSON
∥Trspin(M·,·(I ± γµ))∥op ≤2 · ds
2 ∥M∥op = ds∥M∥op. Since Xe ∈su(N) is skew-Hermitian,
−X2
e = X†
eXe ≥0 has trace norm ∥X2
e ∥tr = ∥Xe∥2
HS. Summing both blocks over all e ∈E
yields


κf Tr(D−1H′′)


 ≤2dsκ4
f∥M∥op∥X∥2
HS ≤
2ds(2d)3κ4
f
1 −z
∥X∥2
HS =
4ds(2d)2d(1 −z)κ4
f
(1 −z)2
∥X∥2
HS.
• Term 2 (−κ2
f Tr((D−1A)2)): Write D−1 = I + B with B := κfHD−1 = κfH + R and
R := κ2
fH2D−1, so ∥B∥op ≤
z
1−z and ∥R∥op ≤
z2
1−z. Expanding (I + B)A(I + B)A and
using cyclicity gives Tr((D−1A)2) = Tr(A2) + 2κf Tr(HA2) + 2 Tr(RA2) + Tr((BA)2). Here
Tr(A2) = 0 by Wilson backtracking (I −γµ)(I + γµ) = 0 and Tr(HA2) = 0 by bipartiteness
(odd length 3). Applying Cauchy–Schwarz | Tr(RA2)| = |⟨(RA)†, A⟩HS| ≤∥R∥op∥A∥2
HS and
| Tr((BA)2)| ≤∥BA∥2
HS ≤∥B∥2
op∥A∥2
HS gives


κ2
f Tr
(D−1A)2


 ≤4dsκ2
f
 2z2
1 −z +
z2
(1 −z)2

∥X∥2
HS =
4ds(2d)2(3 −2z)κ4
f
(1 −z)2
∥X∥2
HS.
Multiplying the sum of both bounds by Nf proves | Hess(−Sferm)(X, X)| ≤Hferm∥X∥2
HS.
The
Wilson plaquette Hessian | Hess(−SW )(X, X)| ≤8(d−1)β
N
∥X∥2
HS and plaquette gradient |∇Pp|2
HS ≤
4
N follow from standard geodesic Cauchy–Schwarz (each link lies in 2(d−1) plaquettes of 4 distinct
links); applying the Bakry–Émery Poincaré inequality VarQCD(Pp) ≤κ−1
QCDE|∇Pp|2
HS yields (12).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Audit
Tables 1–3 and Figure 1 report 24 certified benchmarks computed by certify_wilson_qcd.py at
140-digit mpmath.iv precision with zero black-box special functions and zero numerical quadrature
(Bessel functions via Maclaurin series + geometric tails; SU(3) and SU(4) Bars–Green determinants
via exact q-series + verified Hadamard tails; remainder εrem via exact series P
m≥3 z2m/(2m) +
geometric tail). Lean 4 integer bounds use direct outward flooring/ceiling at scale 1012 (displayed
to 6 outward-rounded decimal places in Tables 1–3); because exact binary-inexact rationals are
first enclosed in 140-digit mpmath.iv intervals before outward flooring/ceiling, exact terminating
quantities such as ∆βeﬀ= 0.0002 (Table 1, Rows 1–2) or Hferm = 0.0105 (Table 3, Row 1) conser-
vatively round by 1 ulp at 10−12 to 0.000199 and 0.010501, preserving strict inequality validity. As
noted in Remark 1.1, the 4D pure-gauge axial-gauge gap widens at intermediate and weak coupling
(0.3676–23.5520 in Table 1, capping P+ = 1.000000 in Table 2 Rows 5–8), whereas 2D enclosures
are tight to 10−4 and all eight 2D/4D dynamical condensate shifts satisfy 106∆−> 0 strictly.
Remark 5.1 (Scope of Mechanical Verification in Zero-Axiom Lean 4.36.0). The standalone
zero-import Lean 4.36.0 file WilsonQcdCerts.lean (src/lean/) compiles cleanly under lean
-DwarningAsError=true with exit code 0 and 0 axioms (not even propext, Quot.sound, or
Classical.choice), mechanically verifying the exact discrete combinatorics and all 24 1012-
scaled outward integer certificate inequalities (while the continuous Haar-measure, operator-
theoretic, and Riemannian Bakry–Émery derivations are proved analytically in Sections 2–
4):
wilson_qcd_combinatorics_verified,
table1_qcd_free_energy_certified,
table2_
plaquette_condensate_certified (strict positivity ∆¯ψψ
> 0 across all 8 rows), table3_
bakry_emery_veneziano_certified (exact cross-multiplied curvature/variance bounds and strict
O(1/N2) decay across both ’t Hooft and Veneziano families),
and all_24_wilson_qcd_
benchmarks_certified. Direct L = 6 SU(3) finite-lattice matrix tests of Lemma 2.1 and The-
orems 2.2–4.1, 80-digit cross-checks, and JSON/Lean/LATEX parity are verified in tests/test_
wilson_qcd.py (4/4 pytest passing).


ALL-COUPLING DYNAMICAL WILSON-FERMION LATTICE QCD BOUNDS
7
(a) Dynamical Condensate Shift 106∆¯
ψψ
0
2
4
6
R1
β = 2
R2
β = 10
R4
β = 15
R5
β = 10
2D SU(2)
2D SU(3)
4D SU(2)
Certified 106∆¯
ψψ
(b) 4D Dynamical QCD O(1/N 2) Ceiling
0.04
0.1
0.3
1.0
3.0
3
6
10
15
20
’t Hooft (Nf = 2)
Veneziano (Nf = N)
Number of colors N
Plaquette variance UB
Figure 1. Certified 140-digit non-perturbative bounds for dynamical Wilson-
fermion lattice QCD (Tables 2 and 3).
(a) Strictly positive dynamical quark-
condensate shift enclosures 106∆¯ψψ
= 106(1 −⟨¯ψψ⟩QCD) across 2D and 4D
SU(2)/SU(3) (Theorem 3.1).
(b) Log-scale 4D Bakry–Émery plaquette-variance
ceilings Varub
QCD(Pp) across both ’t Hooft (Nf = 2 fixed, γ = 1/96, κf = 0.025) and
Veneziano (Nf = N fixed, γ = 1/96, κf = 0.02) large-N scaling (Theorem 4.1).
Table 1. Eight 140-digit all-coupling per-site free-energy enclosures flo
QCD
≤
fQCD(d, N, β, Nf, κf) ≤fhi
QCD (Theorem 2.2).
In d = 2, pure-gauge free energy
is exact so the gap equals 2Nfεrem; in d = 4, lower bounds use axial-gauge Gibbs–
Bogoliubov witnesses α ∈{0.0000, 24.0347, 110.1690, 173.3558} (Rows 5–8). Lower
bounds and ∆βeﬀare rounded downward; Nfεrem, upper bounds, and gaps upward.
d
G
Nf
β
κf
∆βeﬀ
Nfεrem
f lo
QCD
f hi
QCD
Gap
2
SU(2)
2
1
0.05
0.000199
0.000088
0.122459
0.122636
0.000176
2
SU(2)
2
10
0.05
0.000199
0.000088
6.280848
6.281025
0.000176
2
SU(3)
2
2
0.04
0.000122
0.000035
0.123045
0.123114
0.000069
2
SU(3)
4
12
0.04
0.000245
0.000069
4.657266
4.657404
0.000137
4
SU(2)
2
0.5
0.02
0.000010
0.000046
−0.000046
0.367558
0.367604
4
SU(3)
2
6
0.025
0.000037
0.000264
3.006880
13.971922
10.965042
4
SU(3)
4
20
0.02
0.000030
0.000137
71.120756
83.755610
12.634854
4
SU(4)
2
32
0.02
0.000020
0.000092
103.075062
126.627032
23.551970
Table 2. Eight 140-digit dynamical plaquette enclosures P−≤PQCD ≤P+
and strictly positive Wilson quark-condensate shift enclosures 106∆¯ψψ = 106(1 −
⟨¯ψψ⟩QCD) ∈[106∆−, 106∆+] (Theorem 3.1) with secant step δ and exact remain-
der ceiling 106Rub
cond = 106z6/(1 −z2).
In d = 4 (Rows 5–8), lower bounds use
axial-gauge Gibbs–Bogoliubov witnesses α ∈{56.3741, 98.0998, 134.2526, 124.8811}
at βeﬀ(the secant upper bound saturates at the trivial cap P+ = 1.000000). Lower
bounds are rounded downward; upper bounds upward.
d
G
Nf
β
κf
δ
P−
P+
106Rub
cond
106∆−
106∆+
2
SU(2)
2
2
0.025
0.1
0.424866
0.441192
1.010102
1.645314
3.767551
2
SU(2)
2
10
0.025
0.2
0.852742
0.855593
1.010102
4.319539
6.357553
2
SU(3)
2
4
0.02
0.2
0.271987
0.287222
0.263833
0.432455
0.999120
2
SU(3)
4
15
0.02
0.2
0.737904
0.741279
0.263833
1.625203
2.161506
4
SU(2)
2
10
0.01
3
0.647333
1.000000
0.263833
0.357607
1.223833
4
SU(3)
2
18
0.01
5
0.452106
1.000000
0.263833
0.170189
1.223833
4
SU(3)
4
24
0.008
6
0.551117
1.000000
0.069003
0.147705
0.462219
4
SU(4)
2
24
0.008
6
0.179404
1.000000
0.069003
0.001542
0.462219


8
LLUÍS ERIKSSON
Table 3. Eight 140-digit O(κ4
f) Bakry–Émery curvature and O(1/N2) plaquette-
factorization certificates (Theorem 4.1) across physical 2D/4D SU(3) QCD, ’t Hooft
scaling (Nf = 2 fixed, γ = 1/96), and Veneziano scaling (xf = Nf/N = 1 fixed,
γ = 1/96, κf = 0.02). Curvatures κlo
QCD and κlo
QCD/N are rounded downward; Hub
ferm
and Varub
QCD upward.
Regime
β
Nf
κf
Hub
ferm
κlo
QCD
κlo
QCD/N
Varub
QCD
2D SU(3) (Nf = 2)
1/2
2
0.05
0.010501
0.156166
0.052055
8.537887
4D SU(3) (Nf = 2)
1/8
2
0.025
0.007251
0.492749
0.164249
2.705903
4D SU(3) (Nf = 4)
1/10
4
0.02
0.005610
0.694390
0.231463
1.920151
4D ’t Hooft (N = 6)
3/8
2
0.025
0.007251
1.492750
0.248791
0.446604
4D ’t Hooft (N = 10)
25/24
2
0.025
0.007251
2.492749
0.249274
0.160466
4D Veneziano (N = 4)
1/6
4
0.02
0.005610
0.994390
0.248597
1.005642
4D Veneziano (N = 8)
2/3
8
0.02
0.011220
1.988780
0.248597
0.251411
4D Veneziano (N = 20)
25/6
20
0.02
0.028050
4.971950
0.248597
0.040226
6. Conclusion
We have established three self-contained, cluster-expansion-free non-perturbative theorems for
d-dimensional SU(N) lattice QCD with Nf flavors of dynamical Wilson fermions: all-coupling free-
energy enclosures via exact 1
2Hµ unitarity and fourth-power plaquette-trace extraction, strictly
positive dynamical quark-condensate shift bounds ∆¯ψψ > 0, and an exact O(κ4
f) Bakry–Émery
curvature theorem certifying volume-uniform LSI and non-asymptotic O(1/N2) factorization in
both the ’t Hooft and Veneziano scaling limits. Natural next directions include extending these
operator-theoretic Hessian bounds to clover-improved Wilson and staggered (Kogut–Susskind) lat-
tice Dirac operators and deriving constructive heavy-quark meson-pair screening bounds.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Mathematics, vol. 1123, Springer, 1985, pp. 177–206.
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diffusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
3. Itzhak Bars and Frederic Green, Complete integration of U(n) lattice gauge theory in a large-n limit, Physical
Review D 20 (1979), no. 12, 3311–3330.
4. Christof Gattringer and Christian B. Lang, Quantum chromodynamics on the lattice: An introductory presenta-
tion, Lecture Notes in Physics, vol. 788, Springer, Berlin, 2010.
5. Istvan Montvay and Gernot Münster, Quantum fields on a lattice, Cambridge University Press, Cambridge, 1994.
6. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
7. Erhard Seiler, Gauge theories as a problem of constructive quantum field theory and statistical mechanics, Lecture
Notes in Physics, vol. 159, Springer, Berlin, 1982.
8. Gerard ’t Hooft, A planar diagram theory for strong interactions, Nuclear Physics B 72 (1974), no. 3, 461–473.
9. Gabriele Veneziano, Some aspects of a unified approach to gauge, dual and Gribov theories, Nuclear Physics B
117 (1976), no. 2, 519–545.
10. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
11.
, Quarks and strings on a lattice, New Phenomena in Subnuclear Physics (A. Zichichi, ed.), Plenum Press,
New York, 1977, pp. 69–142.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-6PNVH24DKK9RWB3T/
