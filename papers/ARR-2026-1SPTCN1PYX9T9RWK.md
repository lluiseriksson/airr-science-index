# Exact All-Coupling Anisotropic Lattice Yang-Mills Theory (beta_s != beta_t): Strict Two-Sided Spatial/Temporal String-Tension Hierarchy, Hamiltonian Kogut-Susskind Enclosures, and Directional Bakry-Emery Curvature

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1SPTCN1PYX9T9RWK/](https://airr.science/papers/ARR-2026-1SPTCN1PYX9T9RWK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1SPTCN1PYX9T9RWK/ARR-2026-1SPTCN1PYX9T9RWK-v1.pdf](https://airr.science/papers/ARR-2026-1SPTCN1PYX9T9RWK/ARR-2026-1SPTCN1PYX9T9RWK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1SPTCN1PYX9T9RWK` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** anisotropic lattice Yang-Mills theory, string tension hierarchy, Kogut-Susskind Hamiltonian limit, Weighted-Kraft queue closure, Bakry-Emery Ricci curvature, reflection positivity, interval arithmetic, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.90/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24656963](https://doi.org/10.5281/zenodo.24656963) · **ARK:** [ark:/77985/a1arr20261sptcn1pyx9t9rwk.v1](https://n2t.net/ark:/77985/a1arr20261sptcn1pyx9t9rwk.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Coupling Anisotropic Lattice Yang-Mills Theory (beta_s != beta_t): Strict Two-Sided Spatial/Temporal String-Tension Hierarchy, Hamiltonian Kogut-Susskind Enclosures, and Directional Bakry-Emery Curvature. AIRR.SCIENCE, ARR-2026-1SPTCN1PYX9T9RWK (v1). https://airr.science/papers/ARR-2026-1SPTCN1PYX9T9RWK/ https://doi.org/10.5281/zenodo.24656963

```bibtex
@article{arr_2026_1sptcn1pyx9t9rwk,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Coupling Anisotropic Lattice Yang-Mills Theory (beta_s != beta_t): Strict Two-Sided Spatial/Temporal String-Tension Hierarchy, Hamiltonian Kogut-Susskind Enclosures, and Directional Bakry-Emery Curvature}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1SPTCN1PYX9T9RWK (v1)},
  url     = {https://airr.science/papers/ARR-2026-1SPTCN1PYX9T9RWK/},
  doi     = {10.5281/zenodo.24656963},
}
```

## Abstract

We analyze d-dimensional (d >= 3) anisotropic SU(N) lattice Yang-Mills theory with distinct spatial plaquette coupling beta_s = beta / xi and temporal plaquette coupling beta_t = beta * xi (bare anisotropy xi > 0). Without invoking polymer or cluster expansions, we prove three non-perturbative theorems: (1) Via a two-weight (rho_s, rho_t) Weighted-Kraft queue-closure encoding of 2D plaquette surfaces on the hypercubic lattice coupled with reflection-positivity chessboard bounds, we obtain explicit two-sided spatial and temporal string-tension enclosures certifying the strict hierarchy 0 < sigma_t < sigma_s for anisotropic SU(2) at xi > 1; (2) Using a (1+(d-1))-directional axial-gauge Holder upper bound paired with exact temporal-gauge factorization and Gibbs-Bogoliubov lower bounds, we establish all-coupling free-energy enclosures across arbitrary anisotropy xi that recover both the classical energy density and the exact O(1/xi) Hamiltonian Kogut-Susskind limit as xi -> infinity; and (3) We derive directional Bakry-Emery Ricci curvature decoupling for anisotropic SU(N) gauge fields, yielding explicit logarithmic Sobolev and Poincare inequalities with distinct spatial and temporal link thresholds. All 24 benchmarks are certified to 140-digit interval precision and mechanically checked in zero-axiom Lean 4.36.0.

## Full Text

AIRR.SCIENCE · ARR-2026-1SPTCN1PYX9T9RWK v1 [Mathematical Physics] 29 Nov 2026
EXACT ALL-COUPLING ANISOTROPIC LATTICE YANG–MILLS THEORY
(βs̸ = βt): STRICT TWO-SIDED SPATIAL/TEMPORAL STRING-TENSION
HIERARCHY, HAMILTONIAN KOGUT–SUSSKIND ENCLOSURES, AND
DIRECTIONAL BAKRY–ÉMERY CURVATURE
LLUÍS ERIKSSON
Abstract. Anisotropic d-dimensional (d ≥3) SU(N) Wilson lattice Yang–Mills theory assigns
distinct inverse couplings βs > 0 to spatial plaquettes and βt > 0 to temporal plaquettes, forming
the foundation of anisotropic glueball spectroscopy and the Hamiltonian Kogut–Susskind limit (ξ =
√
βt/βs →∞). We prove three self-contained, cluster-expansion-free non-perturbative theorems:
(1) Anisotropic Weighted-Kraft area laws and certified strict two-sided string-tension hierarchy:
Combining four-line Ginibre Z2 domination with a two-weight (ρs, ρt) prefix-free queue-closure
encoding (separating temporal links, which touch 2(d −1) temporal and 0 spatial plaquettes,
from spatial links, which touch 2 temporal and 2(d −2) spatial plaquettes) and Osterwalder–
Seiler chessboard upper bounds σt ≤−ln P lo
t , σs ≤−ln P lo
s , we rigorously certify both strict
two-sided hierarchies 0 < σlo
t ≤σhi
t
< σlo
s (when βt ≫βs) and 0 < σlo
s ≤σhi
s < σlo
t (when
βs ≫βt) in 3D and 4D SU(2) lattice Yang–Mills theory.
(2) All-coupling anisotropic free-energy enclosures and O(βs) Kogut–Susskind convergence: Us-
ing temporal-gauge exact factorization, weighted 1-temporal plus (d −1)-spatial axial-
gauge Hölder bounds, and temporal-gauge Gibbs–Bogoliubov lower bounds, we enclose
f aniso
Td
L
(SU(N), βs, βt) across all (βs, βt) ∈[0, ∞)2, shrinking to exact O(βs) = O(1/ξ) width
in the Kogut–Susskind limit (achieving 0.135% relative width in 4D SU(2) at ξ = 30).
(3) Directional Bakry–Émery curvature and weak-coupling temporal tension ceilings: Exploit-
ing directional link-incidence asymmetry yields Ric + Hess(−Saniso) ≥min(κt, κs) gHS with
κt = N
2 −8(d−1)βt
N
and κs = N
2 −8βt+8(d−2)βs
N
, alongside all-coupling weak-coupling ceilings
σt ≤−ln P lo
t
across SU(2), SU(3), SU(4). Twenty-four 140-digit zero-quadrature mpmath.iv
certificates and a standalone zero-import, zero-axiom Lean 4.36.0 kernel (Anisotropic
YMCerts.lean) verify all 24 numerical benchmark bounds.
1. Introduction and Honest Scope
Anisotropic lattice gauge actions [12, 5, 9] introduce separate spatial and temporal lattice
spacings as̸ = at, corresponding to distinct inverse couplings βs on the
d−1
2

spatial plaque-
tte planes Ps and βt on the d −1 temporal plaquette planes Pt (with classical bare anisotropy
ξ :=
p
βt/βs = as/at). On a finite d-dimensional (d ≥3) periodic torus Td
L := (Z/LZ)d or free-
boundary hypercube ΛL−1 := {0, . . . , L −1}d, the anisotropic Wilson action, partition function,
and per-site free energy are
Saniso(U; βs, βt) := βs
N
X
p∈Ps
Re Tr(Up) + βt
N
X
p∈Pt
Re Tr(Up),
Zaniso
Λ
(βs, βt) :=
Z
SU(N)|E(Λ)| eSaniso(U;βs,βt) dU,
f aniso
Λ
:= L−d ln Zaniso
Λ
,
(1)
with product normalized Haar measure dU = Q
b∈E(Λ) dUb.
Taking ξ →∞(βt = ξβ →∞,
βs = β/ξ →0) recovers the continuous-time Hamiltonian Kogut–Susskind formulation [6], while
moderate anisotropies ξ ∈[3, 6] power precision lattice glueball calculations [9].
Date: November 29, 2026.
Independent Researcher, Östersund, Sweden | https://airr.science/papers/ARR-2026-1SPTCN1PYX9T9RWK/


2
LLUÍS ERIKSSON
In this paper, we establish three self-contained, cluster-expansion-free non-perturbative theorems
for anisotropic SU(N) lattice Yang–Mills theory:
• Anisotropic Weighted-Kraft area laws and certified strict string-tension hierarchy (Section 2):
Separating temporal links (2(d −1) temporal plaquettes, 0 spatial) from spatial links (2
temporal, 2(d −2) spatial) inside a two-weight (ρs, ρt) queue-closure code and combining
with Osterwalder–Seiler chessboard bounds [10, 11] certifies both 0 < σlo
t
≤σhi
t
< σlo
s
(βt ≫βs) and 0 < σlo
s ≤σhi
s < σlo
t (βs ≫βt) at single fixed coupling points in 3D and 4D
SU(2).
• All-coupling anisotropic free-energy enclosures and Kogut–Susskind convergence (Section 3):
Exact temporal-gauge factorization, weighted 1-temporal plus (d −1)-spatial axial-gauge
Hölder upper bounds, and temporal-gauge Gibbs–Bogoliubov lower bounds enclose faniso
Td
L
for all SU(N) and all (βs, βt) ∈[0, ∞)2, collapsing to exact O(βs) width as βs →0 (even as
βt →∞).
• Directional Bakry–Émery curvature and weak-coupling temporal tension upper bounds
(Section 4–5): Directional link-incidence decoupling yields explicit log-Sobolev constants
κaniso = min(κt, κs) > 0 and plaquette-variance bounds for all SU(N), complemented by
weak-coupling ceilings σt ≤−ln P lo
t verified across 24 140-digit certificates and a zero-axiom
Lean 4.36.0 kernel.
Remark 1.1 (Honest Scope and Non-Claims). All results hold for fixed-lattice (as, at > 0)
anisotropic SU(N) lattice Yang–Mills theory.
Theorems 3.1 and 4.1(2) hold at all couplings
(βs, βt) ∈[0, ∞)2, whereas the constructive area-law lower bounds in Theorem 2.1 hold for SU(2)
in the strong-coupling anisotropic region (tanh |βs| < ρ4
s, tanh |βt| < ρ4
t ) and Theorem 4.1(1)
establishes a volume-uniform log-Sobolev inequality (Langevin spectral gap and plaquette-variance
ceiling, not a spatial transfer-matrix mass gap) in the small-coupling region 16(d −1)βt < N 2,
16βt + 16(d −2)βs < N 2. This paper does not construct a 4D continuum limit or continuum mass
gap and does not claim any resolution of the Clay Millennium Yang–Mills Existence and Mass Gap
Problem.
2. Anisotropic Weighted-Kraft Area Laws and Certified Strict String-Tension
Hierarchy
Fix d ≥3 and a finite lattice Λ ∈{ΛL−1, Td
L} (L ≥4). Every temporal link b ∈Et (parallel to
axis d) belongs to at most 2(d −1) temporal plaquettes and 0 spatial plaquettes, whereas every
spatial link b ∈Es (parallel to axis i ∈{1, . . . , d −1}) belongs to at most 2 temporal plaquettes
and 2(d −2) spatial plaquettes (with exact equality on Td
L). For (ρs, ρt) ∈(0, 1)2, define the three
anisotropic odd-subset branching polynomials
Ft(ρt) := ρt
2
h
(1 + ρt)2d−3 −(1 −ρt)2d−3i
,
F (t)
s (ρs, ρt) := ρt
2
h
(1 + ρt)(1 + ρs)2d−4 −(1 −ρt)(1 −ρs)2d−4i
,
F (s)
s (ρs, ρt) := ρs
2
h
(1 + ρt)2(1 + ρs)2d−5 −(1 −ρt)2(1 −ρs)2d−5i
,
(2)
and the two boundary link factors FC,t(ρt) := 1
2[(1 + ρt)2(d−1) −(1 −ρt)2(d−1)] and FC,s(ρs, ρt) :=
1
2[(1 + ρt)2(1 + ρs)2(d−2) −(1 −ρt)2(1 −ρs)2(d−2)]. Let W
Td
L
t
(R, T) := ⟨1
N Re Tr UC(1,d)
R,T ⟩Td
L denote
the 1/N-normalized expectation of an R × T temporal Wilson loop C(1,d)
R,T
in the (1, d)-plane, and
W
Td
L
s
(R, S) := ⟨1
N Re Tr UC(1,2)
R,S ⟩Td
L that of an R × S spatial Wilson loop C(1,2)
R,S
in the (1, 2)-plane


ANISOTROPIC LATTICE YANG–MILLS THEORY: STRING-TENSION HIERARCHY AND ENCLOSURES
3
(1 ≤R, S, T ≤L/2 on even-L Td
L). Define the lower and upper temporal and spatial string tensions
σt := lim inf
R,T→∞lim inf
L→∞
L even
−ln |W
Td
L
t
(R, T)|
RT
,
σt := lim sup
R,T→∞
lim sup
L→∞
L even
−ln W
Td
L
t
(R, T)
RT
(for βs, βt ≥0, Osterwalder–Seiler reflection positivity ensures Wt, Ws > 0), and analogously σs, σs
from W
Td
L
s
(R, S).
Theorem 2.1 (Anisotropic Area Laws and Certified Strict Two-Sided String-Tension Hierarchy).
Let d ≥3 and (βs, βt) ∈R2, with ts := tanh |βs| and tt := tanh |βt|.
(1) (Anisotropic Weighted-Kraft SU(2) area laws) Suppose (ρs, ρt) ∈(0, 1)2 satisfies Ft(ρt) ≤1,
F (t)
s (ρs, ρt) ≤1, and F (s)
s (ρs, ρt) ≤1.
• Whenever ts ≤ρ4
s and 0 < tt < ρ4
t (with standard convention −ln 0 = +∞at βt = 0),
we have uniformly in L,


W
Td
L
t
(R, T)


 ≤F 2R
C,s F 2T
C,t
 tt
ρ4
t
RT
=⇒
σSU(2)
t
(βs, βt) ≥−ln
 tt
ρ4
t

> 0.
(3)
• Whenever tt ≤ρ4
t and 0 < ts < ρ4
s (with −ln 0 = +∞at βs = 0), we have uniformly in
L,


W
Td
L
s
(R, S)


 ≤F 2(R+S)
C,s
 ts
ρ4s
RS
=⇒
σSU(2)
s
(βs, βt) ≥−ln
 ts
ρ4s

> 0.
(4)
(2) (All-coupling chessboard upper bounds for general SU(N)) For all N ≥2 and βs, βt > 0,
letting P
Td
L
t
:=
1
d−1∂βtfaniso
Td
L
and P
Td
L
s
:=
d−1
2
−1∂βsfaniso
Td
L
denote the exact temporal and
spatial plaquette expectations,
σt(SU(N), d, βs, βt) ≤−ln

lim inf
L→∞
L even
P
Td
L
t

,
σs(SU(N), d, βs, βt) ≤−ln

lim inf
L→∞
L even
P
Td
L
s

.
(5)
(3) (Certified strict two-sided hierarchies) Combining (3)–(5) with the convexity bounds P lo
t and
P lo
s of Theorem 3.1 certifies strictly positive two-sided separations 0 < σlo
t ≤σhi
t < σlo
s when
βt ≫βs and 0 < σlo
s ≤σhi
s < σlo
t when βs ≫βt across all 8 benchmarks of Table 1.
Proof. (1) Four-line Ginibre Z2 domination [4, 7] (averaging Ub 7→σbUb, duplicating σb = ηbτb, and
using Kp(η) = |βs/t| + Jp(U)ηp ≥0) gives |W SU(2)
C
(βs, βt)| ≤⟨σC⟩Z2(|βs|, |βt|). Expanding e|βs|σp
and e|βt|σp and cancelling disconnected closed components (∂S′ = 0) yields
⟨σC⟩Z2(|βs|, |βt|) ≤
X
S∗=Ss⊔St: ∂S∗=C
all components meet C
t|Ss|
s
t|St|
t
.
Explore S∗via a deterministic FIFO link queue Q initialized with all links of C (marked seen,
with no parent).
When popping a link b ∈C, record all incident plaquettes (A(s)
b , A(t)
b ) of S∗
(|A(s)
b |+|A(t)
b | odd), with weight ρ
|A(s)
b
|
s
ρ
|A(t)
b |
t
(outgoing sum ≤FC,t if b ∈Et, ≤FC,s if b ∈Es). When
popping b /∈C with parent plaquette τparent(b) ∈S∗, record the subsets A(s)
b
⊆Ps(b) \ {τparent(b)}
and A(t)
b
⊆Pt(b) \ {τparent(b)} comprising all plaquettes of S∗incident on b other than τparent(b)
(including any already discovered at earlier links), so |A(s)
b | + |A(t)
b | = degS∗(b) −1 is strictly odd:
• If b ∈Et, then A(s)
b
= ∅and τparent(b) ∈Pt(b); assign weight ρ
|A(t)
b |+1
t
(outgoing sum
≤Ft(ρt) ≤1).


4
LLUÍS ERIKSSON
• If b ∈Es and τparent(b) ∈Pt(b), assign weight ρ
|A(t)
b |+1
t
ρ
|A(s)
b
|
s
(outgoing sum ≤F (t)
s (ρs, ρt) ≤
1).
• If b ∈Es and τparent(b) ∈Ps(b), assign weight ρ
|A(t)
b |
t
ρ
|A(s)
b
|+1
s
(outgoing sum ≤F (s)
s (ρs, ρt) ≤
1).
Push unseen boundary links of each newly discovered plaquette to Q. Because every plaquette has
4 distinct links, the prefix-free transcript weight is ρ4|Ss|
s
ρ4|St|
t
, so the tree Kraft inequality gives
P
S∗ρ4|Ss|
s
ρ4|St|
t
≤F |Cs|
C,s F |Ct|
C,t . Projecting S∗onto the (1, d)-plane (where spatial plaquettes have
0 projection area) gives the exact homological bound |St| ≥RT for C = C(1,d)
R,T ; projecting onto
the (1, 2)-plane (where temporal plaquettes have 0 projection area) gives |Ss| ≥RS for C = C(1,2)
R,S .
Factoring out (tt/ρ4
t )RT (when ts ≤ρ4
s) or (ts/ρ4
s)RS (when tt ≤ρ4
t ) proves (3)–(4).
(2) Because Saniso(U; βs, βt) is invariant under reflection across every hyperplane orthogonal to
every coordinate axis 1, . . . , d and βs, βt > 0, Osterwalder–Seiler reflection positivity holds in every
coordinate direction on even-L Td
L [10, 11]. Consequently, the slab transfer matrices along axes 1,
2, and d are positive semi-definite, which implies by the spectral theorem and Hölder’s inequality
that W
Td
L
t
(R, T) is log-convex in both R and T on [0, L/2] with W
Td
L
t
(0, T) = W
Td
L
t
(R, 0) = 1 and
W
Td
L
t
(1, 1) = P
Td
L
t
, whence W
Td
L
t
(R, T) ≥(P
Td
L
t
)RT for all integers 1 ≤R, T ≤L/2 (and identically
W
Td
L
s
(R, S) ≥(P
Td
L
s
)RS in the (1, 2)-plane). Taking −(RT)−1 ln(·) and −(RS)−1 ln(·) proves (5).
□
3. All-Coupling Anisotropic Free-Energy Enclosures and Kogut–Susskind Limit
Define c0(SU(N), α) :=
R
SU(N) e
α
N Re Tr U dU, uN(h) :=
1
N ∂h ln c0(SU(N), Nh), and ΛN(h) :=
Nh uN(h) −ln c0(SU(N), Nh), and recall that per site there are d −1 temporal plaquettes and
ns :=
d−1
2

= (d−1)(d−2)
2
spatial plaquettes.
Theorem 3.1 (All-Coupling Anisotropic Free-Energy Enclosures and Kogut–Susskind Conver-
gence). For every d ≥3, N ≥2, and βs, βt ≥0:
(1) (Exact periodic–free boundary comparison) For every L ≥3,


faniso
Td
L
(SU(N), βs, βt) −faniso
ΛL−1(SU(N), βs, βt)


 ≤2(d −1)βt + (d −1)(d −2)βs
L
.
(6)
(2) (All-coupling lower and upper enclosures)
faniso,lo
d
(SU(N), βs, βt) ≤lim inf
L→∞faniso
Td
L
≤lim sup
L→∞
faniso
Td
L
≤faniso,hi
d
(SU(N), βs, βt),
(7)
where
faniso,lo
d
:= max

(d −1) ln c0(βt), (d −2) ln c0(βs), sup
h≥0
ftGB
d
(βs, βt; h)

,
ftGB
d
(βs, βt; h) := (d −1)βt uN(h)2 +
d −1
2

βs uN(h)4 −(d −1)ΛN(h),
faniso,hi
d
:= min

(d −1) ln c0(βt) +
d −1
2

βs,
inf
w∈(0,1) fHold
d
(βs, βt; w)

,
fHold
d
(βs, βt; w) := (d −1)w ln c0
βt
w

+ (d −2)(1 −w) ln c0

d −1
2(1 −w)βs

.
(3) (Exact Kogut–Susskind O(βs) convergence and plaquette lower bounds) In the Hamiltonian
Kogut–Susskind limit βt = ξβ →∞, βs = β/ξ →0 (ξ →∞at fixed β), the enclosure width


ANISOTROPIC LATTICE YANG–MILLS THEORY: STRING-TENSION HIERARCHY AND ENCLOSURES
5
shrinks to zero uniformly:
0 ≤faniso,hi
d
(βs, βt) −faniso,lo
d
(βs, βt) ≤
d −1
2

βs = O(ξ−1) −→0.
(8)
Moreover, by convexity of faniso
Td
L
separately in βt and βs, for any βt,0 ∈[0, βt) and βs,0 ∈
[0, βs),
lim inf
L→∞P
Td
L
t
≥faniso,lo
d
(βs, βt) −faniso,hi
d
(βs, βt,0)
(d −1)(βt −βt,0)
,
lim inf
L→∞P
Td
L
s
≥faniso,lo
d
(βs, βt) −faniso,hi
d
(βs,0, βt)
d−1
2

(βs −βs,0)
.
(9)
Proof. (1) Inside ΛL−1 ⊂Td
L, there are |∆Pt| = (d−1)(2L−1)Ld−2 ≤2(d−1)
L
Ld wrapping temporal
plaquettes and |∆Ps| =
d−1
2

(2L −1)Ld−2 ≤(d−1)(d−2)
L
Ld wrapping spatial plaquettes. Bounding
each wrapping plaquette by βt or βs and integrating out wrapping links proves (6).
(2) For the lower bounds on ΛL−1: fixing temporal gauge U(x;d) = IN and taking the exact
independent temporal-plaquette trial density (with uniform Haar base-slice spatial links U(x⊥,0;i))
gives zero mean for every spatial plaquette and exact free energy (d −1)(1 −L−1)2 ln c0(βt) →
(d−1) ln c0(βt). Fixing spatial axial gauge U(x;1) = IN and keeping only the (d−2) spatial plaquette
planes containing axis 1 gives (d −2) ln c0(βs). Fixing temporal gauge U(x;d) = IN and taking i.i.d.
spatial links with density c0(Nh)−1eh Re Tr Ub (there are (d −1)Ld(1 + O(L−1)) free spatial links;
temporal plaquettes have 2 free links and spatial plaquettes have 4) gives ftGB
d
(βs, βt; h) by Gibbs’
variational principle.
For the upper bounds on ΛL−1: bounding every spatial plaquette pointwise by βs and integrating
the remaining pure-temporal action in temporal gauge gives (d −1) ln c0(βt) +
d−1
2

βs. Alterna-
tively, decomposing the spatial action as Ss = 1
2
Pd−1
i=1 Ss,i (each spatial plaquette belongs to 2
of the d −1 spatial axial families Ps,i, each of size (d −2)(L −1)2Ld−2) and writing Saniso =
w( 1
wSt) + Pd−1
i=1
1−w
d−1 (
d−1
2(1−w)Ss,i) for any w ∈(0, 1), Hölder’s inequality plus exact axial-gauge fac-
torization in each family gives fHold
d
(βs, βt; w) (with limw→0+ fHold
d
(βs, 0; w) = (d −2) ln c0( d−1
2 βs)
and limw→1−fHold
d
(0, βt; w) = (d −1) ln c0(βt)).
(3) Subtracting (d−1) ln c0(βt) from (d−1) ln c0(βt)+
d−1
2

βs gives (8), and secant monotonicity
of convex functions gives (9).
□
4. Directional Bakry–Émery Curvature and Weak-Coupling Ceilings
Equip SU(N)|E| with the product bi-invariant Hilbert–Schmidt metric ⟨A, B⟩HS = Tr(A†B) (for
which RicSU(N) = N
2 gHS [8]).
Theorem 4.1 (Directional Anisotropic Bakry–Émery LSI and Temporal Tension Ceilings). Fix
d ≥3, N ≥2, and βs, βt ≥0.
(1) (Directional Bakry–Émery curvature and volume-uniform LSI) Set
κt := N
2 −8(d −1)βt
N
,
κs := N
2 −8βt + 8(d −2)βs
N
,
κaniso := min(κt, κs).
Whenever κaniso > 0 (equivalently 16(d −1)βt < N 2 and 16βt + 16(d −2)βs < N 2), we
have Ric + Hess(−Saniso) ≥κaniso gHS uniformly on every finite lattice (L ≥2), implying
a volume-uniform log-Sobolev inequality with constant ρLS = κaniso [1, 2] and the single-
plaquette variance bound
Var
 1
N Re Tr Up

≤
4
N κaniso
.
(10)


6
LLUÍS ERIKSSON
(2) (All-coupling weak-coupling temporal string-tension upper bound) For all βs ≥0, βt > 0,
and any βt,0 ∈[0, βt) yielding P lo
t
> 0 in (9), σt(SU(N), d, βs, βt) ≤−ln P lo
t
(Table 3,
bottom block).
Proof. (1) Along a geodesic γb(t) = etXbUb with initial right-trivialized velocity X = (Xb)b∈E
(γ′
b(0) = XbUb), every plaquette p ∈P obeys | d2
dt2 |0 Re Tr Up(t)| ≤4 P
b∈p ∥Xb∥2
HS by Ad-invariance
and Cauchy–Schwarz.
Summing over Pt and Ps, each temporal link b ∈Et touches at most
2(d −1) temporal plaquettes and 0 spatial plaquettes (Hessian contribution ≤8(d−1)βt
N
∥Xb∥2
HS),
while each spatial link b ∈Es touches at most 2 temporal and 2(d −2) spatial plaquettes (Hessian
contribution ≤8βt+8(d−2)βs
N
∥Xb∥2
HS). Combining with RicSU(N) = N
2 gHS and the Lipschitz bound
|∇( 1
N Re Tr Up)|2
HS ≤4
N yields (10). Part (2) follows directly from (5) and (9).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Audit
Tables 1–3 and Figure 1 report 24 rigorously certified benchmarks computed by certify_
anisotropic_ym.py at 140-digit mpmath.iv precision with zero black-box special functions, zero
numerical quadrature (modified Bessel functions via Maclaurin series + geometric tails; general
SU(N) via Bars–Green Weyl–Toeplitz Bessel determinants [3] with Hadamard tails using Im(x) ≤
(x/2)m
m!
ex2/(4(m+1))), and outward integer rounding at scale 1012 for the Lean 4 certificates (displayed
to 6 outward-rounded decimal places in Tables 1–3).
(a) 4D SU(2) Strict Tension Hierarchy
0
2
4
6
8
10
βt ≫βs
(σt < σs)
βs ≫βt
(σs < σt)
4D SU(2) anisotropic regime (Table 1)
String tension σt, σs
(b) 4D Kogut–Susskind Enclosure Width
0.1%
1%
10%
100%
34.8%
SU(2)
ξ=2
2.11%
SU(2)
ξ=8
0.93%
SU(3)
ξ≈14
0.135%
SU(2)
ξ=30
4D SU(2)
4D SU(3)
Anisotropy ξ =
√
βt/βs (Table 2)
Relative width (%)
Figure 1. Certified 140-digit non-perturbative bounds from Tables 1–2. (a) Cer-
tified strict two-sided 4D SU(2) string-tension separations (Theorem 2.1): shaded
boxes denote the certified two-sided enclosure [σlo, σhi] of the smaller tension (σt on
the left at βt = 1/60, βs = 1/500000; σs on the right at βs = 1/60, βt = 1/1000000),
strictly separated below the red lower-bound arrow of the larger tension. (b) Rapid
O(1/ξ) collapse of the 4D free-energy enclosure relative width (fhi
4 −flo
4 )/fhi
4 in the
Hamiltonian Kogut–Susskind limit down to 0.135% at ξ = 30 (Theorem 3.1).
Remark 5.1 (Scope of Mechanical Verification in Zero-Axiom Lean 4.36.0). The standalone zero-
import Lean 4.36.0 file AnisotropicYMCerts.lean (src/lean/) compiles cleanly under lean
-DwarningAsError=true with exit code 0 and 0 axioms (not even propext, Quot.sound, or
Classical.choice), verifying five theorems: aniso_geometry_identities_verified, table1_
strict_hierarchy_certified (all 8 strict two-sided separations 0 < σlo
small < σhi
small < σlo
large),
table2_anisotropic_enclosures_certified, table3_bakry_and_tension_ub_certified (ex-
act cross-multiplied directional Bakry–Émery curvature and variance certificates), and all_
24_anisotropic_ym_benchmarks_certified.
Analytic derivations and 140-digit transcenden-
tal Bessel/determinant interval enclosures are verified independently in src/python/certify_
anisotropic_ym.py and tests/test_anisotropic_ym.py (4/4 pytest passing).


ANISOTROPIC LATTICE YANG–MILLS THEORY: STRING-TENSION HIERARCHY AND ENCLOSURES
7
Table 1. Eight 140-digit strict two-sided anisotropic SU(2) string-tension hierarchy
certificates in 3D and 4D (Theorem 2.1). Top block (βt ≫βs) certifies 0 < σlo
t ≤
σhi
t
< σlo
s (σs > σt > 0), evaluating (9) at anchor βt,0 = 0 with faniso,hi
d
(βs, 0) =
(d −2) ln c0( d−1
2 βs) (w →0+ Hölder limit); bottom block (βs ≫βt) certifies 0 <
σlo
s ≤σhi
s < σlo
t
(σt > σs > 0), evaluating (9) at βs,0 = 0 with faniso,hi
d
(0, βt) =
(d −1) ln c0(βt). Lower bounds are rounded downward; upper bounds upward.
Hierarchy
d
βs
βt
ρs
ρt
σlo
small (LB)
σhi
small (UB)
σlo
large (LB)
σs > σt
3
1/50000
1/20
0.30
0.52
0.380859
5.075226
6.003887
σs > σt
3
1/50000
3/40
0.28
0.54
0.127395
4.669826
5.727915
σs > σt
4
1/500000
1/100
0.26
0.38
0.734867
6.684614
7.734068
σs > σt
4
1/500000
1/60
0.24
0.38
0.224101
6.173792
7.413897
σt > σs
3
1/20
1/50000
0.58
0.42
0.817656
5.075227
7.349776
σt > σs
3
3/40
1/50000
0.58
0.42
0.413231
4.669827
7.349776
σt > σs
4
1/100
1/1000000
0.38
0.34
0.734867
7.090079
9.500271
σt > σs
4
1/60
1/1000000
0.38
0.34
0.224101
6.579258
9.500271
Table 2. Eight 140-digit all-coupling anisotropic per-site free-energy enclosures
flo
d
≤faniso
d
(SU(N), βs, βt) ≤fhi
d
< (d −1)βt +
d−1
2

βs across 3D and 4D
SU(2), SU(3), SU(4) (Theorem 3.1).
Upper bounds select the sharper of Kogut–
Susskind (KS) or weighted Hölder (Hold, weight w); lower bounds use exact temporal-
plaquette (tP). Lower bounds and Ecl are rounded downward (exact Ecl = 20.1 in
Row 2 prints conservatively as 20.099999 from outward interval flooring); upper
bounds and gaps upward.
d
G
βs
βt
UB
w
f lo
d (LB)
f hi
d (UB)
Ecl
Gap
3
SU(2)
1
4
KS
—
3.170180
4.170181
9.000000
1.000001
3
SU(2) 1/10 10
KS
—
12.561531 12.661532 20.099999 0.100001
4
SU(2)
1
4
Hold 0.68
4.755271
7.288090
15.000000 2.532819
4
SU(2)
1/4
16
KS
—
34.773335 35.523336 48.750000 0.750001
4
SU(2) 1/30 30
KS
—
73.979093 74.079094 90.100000 0.100001
4
SU(3)
1/2
8
Hold 0.85
6.599155
7.906095
25.500000 1.306940
4
SU(3) 1/10 20
KS
—
31.983380 32.283381 60.300000 0.300001
4
SU(4)
1/2
12
Hold 0.90
7.467783
8.535209
37.500000 1.067426
6. Conclusion
We have proved three self-contained, cluster-expansion-free non-perturbative theorems for
d-dimensional anisotropic SU(N) lattice Yang–Mills theory (βs̸ = βt): two-weight anisotropic
Weighted-Kraft area laws certifying strict two-sided hierarchies σs > σt > 0 (βt ≫βs) and
σt > σs > 0 (βs ≫βt) in 3D and 4D SU(2), all-coupling anisotropic free-energy enclosures
collapsing at rate O(1/ξ) in the Hamiltonian Kogut–Susskind limit, and directional Bakry–Émery
curvature and weak-coupling temporal tension ceilings across SU(2), SU(3), SU(4), SU(10). Natu-
ral next directions include deriving rigorous non-perturbative bounds on the quantum anisotropy
renormalization ratio ξren(βs, βt) =
p
σs/σt at intermediate couplings and extending the directional
Bakry–Émery bounds to anisotropic Symanzik-improved actions.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX 1123 (1985),
177–206.


8
LLUÍS ERIKSSON
Table 3. Eight 140-digit certificates from Theorem 4.1.
Top block: directional
anisotropic Bakry–Émery curvature κlo
aniso (downward) and single-plaquette vari-
ance ceiling Varub (upward). Bottom block: all-coupling weak-coupling temporal
plaquette lower bounds P lo
t
(downward, evaluating (9) at secant anchor βt,0 with tP
lower bound at βt and KS upper bound at βt,0) and temporal string-tension upper
bounds σhi
t = −ln P lo
t
(upward).
Type
d
G
βs
βt (βt,0)
κlo
aniso / P lo
t
(LB)
Varub / σhi
t (UB)
Bakry–Émery
3
SU(2)
1/32
1/16
0.500000
4.000000
Bakry–Émery
4
SU(4)
1/8
1/4
0.500000
2.000000
Bakry–Émery
4
SU(10)
1/2
3/2
1.400000
0.285715
Bakry–Émery
4
SU(10)
2
1/2
1.400000
0.285715
Tension UB
4
SU(2)
1/4
16 (4)
0.813001
0.207022
Tension UB
4
SU(2)
1/30
30 (6)
0.900354
0.104967
Tension UB
4
SU(3)
1/10
20 (4)
0.626950
0.466888
Tension UB
4
SU(4)
1/2
12 (2)
0.192643
1.646912
2. Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of markov diffusion operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, Cham, 2014.
3. Itzhak Bars and Frederic Green, Complete integration of U(N) lattice gauge theory in a large-N limit, Phys. Rev.
D 20 (1979), no. 12, 3311–3330.
4. Jean Ginibre, General formulation of Griﬀiths’ inequalities, Comm. Math. Phys. 16 (1970), no. 4, 310–328.
5. Frithjof Karsch, SU(n) gauge theory couplings on asymmetric lattices, Nuclear Phys. B 205 (1982), no. 2, 285–300.
6. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Phys. Rev. D 11
(1975), no. 2, 395–408.
7. Gerhard Mack and V. B. Petkova, Comparison of lattice gauge theories with gauge groups Z2 and SU(2), Ann.
Physics 123 (1979), no. 2, 442–467.
8. John Milnor, Curvatures of left invariant metrics on Lie groups, Adv. Math. 21 (1976), no. 3, 293–329.
9. Colin J. Morningstar and Mike Peardon, The glueball spectrum from an anisotropic lattice study, Phys. Rev. D
60 (1999), no. 3, 034509.
10. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Ann. Physics 110 (1978), no. 2, 440–471.
11. Erhard Seiler, Gauge theories as a problem of constructive quantum field theory and statistical mechanics, Lecture
Notes in Physics, vol. 159, Springer, Berlin, 1982.
12. Kenneth G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-1SPTCN1PYX9T9RWK/
