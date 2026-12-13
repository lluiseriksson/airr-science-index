# Shattering the Two-Dimensional Douglas-Kazakov Barrier Across SU(4)--SU(10) Four-Dimensional D_4 Heat-Kernel Lattice Yang-Mills Theory via Vertex-Star W_{v16} Contraction

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-60H3H37B2G8ZASFJ/](https://airr.science/papers/ARR-2026-60H3H37B2G8ZASFJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-60H3H37B2G8ZASFJ/ARR-2026-60H3H37B2G8ZASFJ-v1.pdf](https://airr.science/papers/ARR-2026-60H3H37B2G8ZASFJ/ARR-2026-60H3H37B2G8ZASFJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-60H3H37B2G8ZASFJ` (`v1`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills theory, SU(4) to SU(11) heat-kernel action, Douglas-Kazakov barrier, D_4 root lattice, Pieri character moments, Dobrushin-Shlosman mass gap, zero-seed certification, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.28/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202660h3h37b2g8zasfj.v1](https://n2t.net/ark:/77985/a1arr202660h3h37b2g8zasfj.v1)

## How to Cite

> Lluis Eriksson (2026). Shattering the Two-Dimensional Douglas-Kazakov Barrier Across SU(4)--SU(10) Four-Dimensional D_4 Heat-Kernel Lattice Yang-Mills Theory via Vertex-Star W_{v16} Contraction. AIRR.SCIENCE, ARR-2026-60H3H37B2G8ZASFJ (v1). https://airr.science/papers/ARR-2026-60H3H37B2G8ZASFJ/

```bibtex
@article{arr_2026_60h3h37b2g8zasfj,
  author  = {Lluis Eriksson},
  title   = {{Shattering the Two-Dimensional Douglas-Kazakov Barrier Across SU(4)--SU(10) Four-Dimensional D_4 Heat-Kernel Lattice Yang-Mills Theory via Vertex-Star W_{v16} Contraction}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-60H3H37B2G8ZASFJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-60H3H37B2G8ZASFJ/},
}
```

## Abstract

We establish a zero-seed, outward-rounded computer-assisted proof of infinite-volume Gibbs uniqueness, exponential correlation decay, and a strictly positive Dobrushin-Shlosman mass gap m_DS > 0 for four-dimensional reflection-positive D_4 SU(N) heat-kernel lattice Yang-Mills theory simultaneously shattering the two-dimensional large-N Douglas-Kazakov threshold gamma_DK:= 1/pi^2 = 0.10132118 across all seven gauge groups SU(4) through SU(10), together with a sharp near-DK frontier on SU(11) (gamma = 312/3125 = 0.09984, 0.98538x gamma_DK). At the certified discrete rational couplings of Table 2, gamma = (2Nt)^{-1} reaches 0.11604 (1.1453x DK) on SU(4), 0.11174 (1.1028x) on SU(5), 0.11003 (1.0860x) on SU(6), 0.10685 (1.0546x) on SU(7), 0.10520 (1.0383x) on SU(8), 0.10275 (1.0141x) on SU(9), and 0.10175 (1.0042x DK) on SU(10), with 16-link vertex-star contractions alpha_{W_{v16}} in [0.6847, 0.9273] < 1 (whereas single-link Dobrushin fails above unity on SU(4)-SU(8) and SU(10), reaching 1.1589) and strictly positive mass gaps m_DS in [0.03775, 0.18939] > 0. All 24 rows across Tables 1-3 are certified by a standalone zero-float fractions.Fraction and outward-rounded mpmath.iv script (4/4 pytest), and five zero-axiom Lean 4.36.0 theorems formally check the arithmetic and combinatorial summary inequalities on the certified outputs.

## Full Text

SHATTERING THE TWO-DIMENSIONAL DOUGLAS–KAZAKOV BARRIER
ACROSS SU(4)–SU(10) FOUR-DIMENSIONAL D4 HEAT-KERNEL LATTICE
YANG–MILLS THEORY VIA VERTEX-STAR Wv16 CONTRACTION
LLUÍS ERIKSSON
Abstract. We establish a zero-seed, outward-rounded computer-assisted proof of infinite-volume
Gibbs uniqueness, exponential correlation decay, and a strictly positive Dobrushin–Shlosman mass
gap mDS > 0 for four-dimensional reflection-positive D4 SU(N) heat-kernel lattice Yang–Mills
theory simultaneously shattering the two-dimensional large-N Douglas–Kazakov threshold γDK :=
1/π2 ≈0.10132118 across all seven gauge groups SU(4) through SU(10), together with a sharp
near-DK frontier on SU(11) (γ = 312/3125 = 0.09984, 0.98538 × γDK). At the certified discrete
rational couplings of Table 2, the scaled coupling γ = (2Nt)−1 reaches 0.11604 (1.1453 × γDK)
on SU(4), 0.11174 (1.1028×) on SU(5), 0.11003 (1.0860×) on SU(6), 0.10685 (1.0546×) on SU(7),
0.10520 (1.0383×) on SU(8), 0.10275 (1.0141×) on SU(9), and 0.10175 (1.0042 × γDK) on SU(10),
with 16-link vertex-star contractions αWv16 ∈[0.6847, 0.9419] < 1 (whereas single-link Dobrushin
fails above unity on SU(4)–SU(8) and SU(10), reaching 1.1704) and strictly positive mass gaps
mDS ∈[0.02996, 0.18938] > 0. The proof combines four self-contained ingredients: (i) a three-line
factorized Cartan-inverse infinite-irrep heat-kernel tail enclosure; (ii) exact third-sector Casimir
floors λfree
3
(N) audited against all enumerated irrep buckets up to Lcut plus exact fundamental-
weight Pieri L2k character moments and mode-split Bakry–Émery hypercontractivity; (iii) a seven-
line one-sided Direct Haar Jensen Hrem tilt theorem cutting the tilt exponent by 2.36×–2.72×,
paired with an exact 2-block Witten-Laplacian spectral gap (including the 1
4 SU(4) determinant-
polarization correction) and self-contained SU(4) Levi-Civita determinant bounds; and (iv) the
16-link Wv16 vertex-star Dobrushin–Shlosman criterion with a self-contained Haar-invariance proof
of the (1 + 6cs) internal-staple cancellation factor. All 24 rows across Tables 1–3 are certified by
a standalone zero-float fractions.Fraction and outward-rounded mpmath.iv script (4/4 pytest),
and five zero-axiom Lean 4.36.0 theorems formally check the arithmetic and combinatorial summary
inequalities on the certified outputs.
1. Introduction and Scope
In two-dimensional continuum large-N SU(N) Yang–Mills theory on the sphere, Douglas and
Kazakov [3] discovered a third-order large-N phase transition at critical area Ac = π2, corresponding
in heat-kernel lattice normalization [6] to the benchmark coupling γDK :=
1
π2 ≈0.1013211836. For
four-dimensional reflection-positive SU(N) heat-kernel lattice Yang–Mills theory on the D4 root
lattice [1], the normalized single-plaquette heat kernel at diffusion time t =
1
2Nγ > 0 is
Kt(U) := 1 +
X
R̸=1
dR e−tC2(R) χR(U) = 1 + 2NcF Re Tr U + δrem(U),
(1)
where R runs over all nontrivial irreducible representations of SU(N), dR = χR(IN) is the di-
mension, C2(R) is the quadratic Casimir eigenvalue normalized so that −∆χR = C2(R)χR with
C2(F) = N2−1
N
, and cF := e−tC2(F). While single-link Dobrushin conditions stall near or below
γDK as N increases—and high-rank heat-kernel analyses [4] recently crossed γDK at SU(13) us-
ing Weingarten-free Hook-Content bounds—bridging the intermediate-rank ladder SU(4) through
SU(10) uniformly past γDK requires simultaneous control of: (a) infinite-irrep heat-kernel tails at
t ≈0.49–1.08, (b) exact fundamental-weight Pieri L2k moments for exterior representations Λr
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1
AIRR.SCIENCE  ·  ARR-2026-60H3H37B2G8ZASFJ v1  [Mathematical Physics]  4 Dec 2026


2
LLUÍS ERIKSSON
(2 ≤r ≤⌊N/2⌋), (c) audited SU(4) determinant anomalies (Λ4F ∼= 1), and (d) multi-link 16-link
vertex-star Wv16 contraction beyond the 1-link Dobrushin wall.
In this paper we shatter γDK = 1/π2 simultaneously across all seven intermediate gauge groups
SU(4)–SU(10) (and reach 98.54% of γDK on SU(11)) on 4D D4 heat-kernel lattice Yang–Mills
theory, beating prior 1-link heat-kernel frontiers on every single group while keeping every proof
self-contained inside Section 2.
Remark 1.1 (Scope and Physical Boundaries). All theorems and outward-rounded numerical bounds
in this work apply at fixed unit lattice spacing a = 1 at the eight exact discrete rational couplings
γ(N) of Table 2 for four-dimensional D4 SU(4)–SU(11) heat-kernel lattice Yang–Mills theory. While
they establish rigorous infinite-volume Gibbs uniqueness and strictly positive exponential mass gaps
mDS > 0 strictly past the 2D Douglas–Kazakov benchmark γDK = 1/π2 for all seven groups SU(4)–
SU(10) (and past the 1-link Dobrushin barrier α1-link > 1 for six of them), they do not construct
a non-perturbative continuum limit (a →0, γ →∞) or resolve the Clay Millennium Yang–Mills
Existence and Mass Gap Problem.
2. Factorized Irrep Tails, Exact Pieri/Casimir Audits, and Wv16 Contraction
2.1. Three-Line Factorized Cartan-Inverse Infinite-Irrep Tail Enclosure. Parameterize
every irreducible representation R = R(a) of SU(N) by its Dynkin label a = (a1, . . . , aN−1) ∈ZN−1
≥0
(highest weight λ = PN−1
r=1 arωr, total Dynkin level |a| := PN−1
r=1 ar). In our Casimir normalization,
the inverse Cartan matrix Grs := 1
N min(r, s)(N −max(r, s)) > 0 gives
C2(a) =
N−1
X
r,s=1
Grs aras +
N−1
X
r=1
r(N −r) ar,
(2)
and for a single fundamental-weight ray kωr, C2(kωr) = r(N −r)
k + k2
N

.
Theorem 2.1 (Factorized Cartan-Inverse Infinite-Irrep Heat-Kernel Tail). Let N ≥4, Lcut ≥4,
Kex := max(Lcut + 2, 7), and r > 0. For each 1 ≤j ≤N −1, set wj := j(N −j) and define the
univariate degree-tracked generating function
Φj(z; r) := 1 +
Kex
X
k=1
d(kωj)2e−rC2(kωj)zk +
N
j
2(Kex+1)e−rC2((Kex+1)ωj)
1 −qj(r)
zKex+1,
whenever qj(r) :=
N
j
2 exp
−rwj(1 + 2Kex+3
N
)

< 1. Then the infinite tail over all irreps with
|a| > Lcut satisfies
X
|a|>Lcut
d(a)2 e−rC2(a) ≤
hN−1
Y
j=1
Φj(z; r)
i
deg(z)>Lcut


z=1 =: Tfact(N, r, Lcut).
(3)
Moreover, for any p > 0 and any 0 < ε < r, using xpe−εx ≤
 p
εe
p for x ≥0,
X
|a|>Lcut
d(a)2C2(a)p e−rC2(a) ≤
 p
εe
p
Tfact(N, r −ε, Lcut).
(4)
Proof. First, because every entry of the inverse Cartan matrix satisfies Grs > 0 and ar ≥0,
dropping all cross terms r̸ = s in (2) yields superadditivity C2(a) ≥PN−1
j=1 C2(ajωj). Second, the
highest weight P ajωj occurs as the Cartan-product summand inside NN−1
j=1 R(ajωj), so d(a) ≤
QN−1
j=1 d(ajωj), and similarly R(kωj) ⊂(ΛjF)⊗k gives d(kωj) ≤
N
j
k for k > Kex. Third, since
C2((k + 1)ωj) −C2(kωj) = wj(1 + 2k+1
N ) is strictly increasing in k, the k ≥Kex + 1 tail of each
univariate factor is bounded by the geometric series with ratio qj(r) < 1. Multiplying the N −1


SHATTERING 2D DOUGLAS–KAZAKOV ACROSS 4D D4 SU(4)–SU(10) HEAT-KERNEL YM
3
univariate series and retaining all monomials with total degree |a| > Lcut proves (3); multiplying
termwise by C2(a)pe−εC2(a) ≤(p/(εe))p proves (4).
□
Applying Theorem 2.1 explicitly encloses all six infinite-irrep remainder tails (|a| > Lcut) in
outward-rounded mpmath.iv: the L∞tails TA0 := Tfact(N, t, Lcut) (value, p = 0), TA1 (gradi-
ent, p = 1
2, rate r = t, using the universal bound ∥∇χR∥L∞≤dR
p
C2(R) since |∇χR(U)|2 =
P
α | Tr(ρR(eα)ρR(U))|2 ≤dR
P
α Tr(−ρR(eα)2) = d2
RC2(R)), and TAlap (Laplacian, p = 1, r = t);
and the squared L2 tails T 2
B0 := Tfact(N, 2t, Lcut) (p = 0), T 2
B1 (p = 1, divided by dim SU(N) =
N2 −1 via Ad-invariance E[(XvχR)2] = C2(R)
N2−1), and T 2
Blap (p = 2, r = 2t), with ε/r ∈{ 1
20, 7
50}.
Every irrep with 1 ≤|a| ≤Lcut is enumerated exactly in integer arithmetic and grouped into equiv-
alence buckets keyed by (dR, NC2(R), n-ality mod 2, N∥λproj∥2
2) (where n-ality = P pi mod N and
N∥λproj∥2
2 = N P p2
i −(P pi)2); for even N, conjugate pairs share n-ality mod 2 and collapse
into one bucket, whereas for odd N conjugate pairs with nonzero n-ality sit in distinct parity
buckets (Table 1, column Buckets, 49–961).
Adding the enumerated buckets and T 2
B0 certifies
Brem
0
:= ∥δrem∥L2 =
P
R̸=1,F, ¯F d2
Re−2tC2(R)1/2.
2.2. Exact Third-Sector Casimir Floor λfree
3
and Pieri L2k Moments. Let H1 := HF⊕¯F
(Casimir λfree
1
= N2−1
N
) and let H2 := HAdj⊕Sym2⊕Sym2⊕Λ2⊕Λ2 (lowest Casimir λfree
2
= C2(Λ2) =
2(N+1)(N−2)
N
). We establish the exact floor of C2(R) on the third sector H≥3 := (C ⊕H1 ⊕H2)⊥
(independently audited against all enumerated buckets in audit_lam3_free) together with exact
Pieri L2k moments:
Proposition 2.2 (Exact Third-Sector Casimir Floor and Fundamental-Weight Pieri Moments).
For every N ≥4:
(1) (Exact third-sector Casimir floor.) Every irreducible representation R of SU(N) outside the
8-irrep set {1, F, ¯F, Adj, Sym2, Sym2, Λ2, Λ2} satisfies C2(R) ≥λfree
3
(N), where
λfree
3
(N) =





39
4 ,
N = 4 (attained at (1, 1, 0) and (0, 1, 1)),
64
5 ,
N = 5 (attained at (1, 0, 1, 0) and (0, 1, 0, 1)),
3(N+1)(N−3)
N
,
N ≥6 (attained at Λ3F = ω3 and Λ3F).
(5)
(2) (Exact fundamental-weight Pieri L2k norms.)
For every exterior power ΛrF (2 ≤r ≤
⌊N/2⌋) and every integer k ≥2, the exact Haar 2k-th character moment ∥χΛr∥2k
L2k =
R
SU(N) |χΛr(U)|2k dU equals P
µ mµ(r, k)2, where mµ(r, k) is the multiplicity of the Young
diagram µ in (ΛrF)⊗k computed by k-fold column-strict Pieri addition (Table 1, column p8
for the middle exterior power Λ⌊N/2⌋).
Proof. (1) By (2), C2(a) is strictly increasing in every coordinate aj ≥0, and C2(ωr) = r(N−r)(N+1)
N
is strictly increasing for 1 ≤r ≤⌊N/2⌋.
Every irrep with |a| = 1 outside {F, ¯F, Λ2, Λ2} has
3 ≤r ≤N −3, which is vacuous for N = 4, 5 and gives C2(ωr) ≥C2(ω3) = 3(N+1)(N−3)
N
for N ≥6.
For |a| = 2 (a = ωr +ωs, 1 ≤r ≤s ≤N −1) outside {Adj, Sym2, Sym2}, by r ↔N −r conjugation
symmetry every candidate has min(r, N −r) + min(s, N −s) ≥3, so by (2) the minimum occurs
at (ω1, ωN−2) (and its conjugate ω2 + ωN−1), where G1,N−2 = 2
N gives
C2(ω1 + ωN−2) = 3N2 −2N −1
N
,
C2(ω1 + ω2) = 3N2 −9
N
≥C2(ω1 + ωN−2)
(N ≥4),
with equality at N = 4 (39/4, while C2(2ω2) = 12 > 39/4) and strict minimum 64/5 at N = 5
(attained at (1, 0, 1, 0) = ω1 + ω3 and (0, 1, 0, 1), below C2(ω1 + ω2) = 66/5 and C2(ω2 + ω3) = 16),


4
LLUÍS ERIKSSON
while for N ≥6, C2(ω1 + ωN−2) −C2(ω3) = 4N+8
N
> 0. Finally, for every |a| ≥3, since Grs ≥
1
N
and r(N −r) ≥N −1 for all 1 ≤r, s ≤N −1, Eq. (2) directly yields
C2(a) ≥
1
N
X
r
ar
2
+ (N −1)
X
r
ar ≥3(N −1) + 9
N = 3N2 −3N + 9
N
> λfree
3
(N)
for every N ≥4 (checking 45/4 > 39/4, 69/5 > 64/5, and (3N2 −3N +9)−(3N2 −6N −9) = 3N +
18 > 0 for N ≥6). (2) By Peter–Weyl orthogonality of irreducible characters
R
SU(N) χµχν dU = δµν,
writing χk
Λr = P
µ mµ(r, k)χµ gives
R
|χΛr|2k dU = P
µ mµ(r, k)2, where each tensor step ⊗ΛrF
adds r boxes in distinct rows with total height ≤N by Pieri’s rule.
□
To bound Lq(Haar) norms (q ∈{4, 6, 8, 10, 12, 14}) of Kt, δrem, ∇δrem, and ∆δrem, we combine
exact Pieri p2k = ∥χR∥2k
L2k for Sym2 and all Λr (2 ≤r ≤⌊N/2⌋) with Bakry–Émery–Gross hy-
percontractivity on the remaining irreps: on SU(N) with ⟨X, Y ⟩HS = Tr(X†Y ), Ric = N
2 gives
log-Sobolev constant ρLS ≥N
2 , so ∥et0∆f∥Lq ≤∥f∥L2 whenever t0 := ln(q−1)
N
< t, shifting the effec-
tive heat-kernel time from t to t −t0 on the finite buckets and factorized tail (taking the minimum
with L2/L∞interpolation ∥f∥Lq ≤∥f∥2/q
L2 ∥f∥1−2/q
L∞
).
2.3. Direct Haar Jensen Tilt, Spectral Gap Modes, SU(4) Moments, and Wv16 Con-
traction. Integrating out the independent Color-0 links on 4D D4 yields a decimated single-
link effective Hamiltonian Heﬀ(U) := P8
j=1 ln Z(j)
⋆(U, S(j)) and conditional measure dµe(U) =
Z−1 exp(H1(U) + Hrem(U)) dU, where each of the 8 Color-0 stars contributes
Z(j)
⋆(U) :=
Z
SU(N)
Kt(U †V )
7
Y
r=1
Kt(S(j)†
r
V ) dV = Z(j)
bg
1 + xF,j(U) + xrem,j(U)

,
with background Z(j)
bg :=
R Q7
r=1 Kt(S(j)†
r
V ) dV , fundamental harmonic and remainder
xF,j(U) := 2 Re Tr
(B(j)
F /Z(j)
bg )†U

∈H1,
xrem,j(U) :=
Z(j)
1,rem(U)
Z(j)
bg
∈(C ⊕H1)⊥,
H1 := P8
j=1 xF,j, hrem,j := ln(1 + xF,j + xrem,j) −xF,j, Hrem := P8
j=1 hrem,j, and oscillation
Hrem,osc := 8 max
j
−xtot,j −ln(1 −xtot,j) + 2∥xrem,j∥L∞
.
At N = 4, the unique degree-4 determinant channel Λ4F ∼= 1 (unit antisymmetric tensor |Ω⟩=
1
√
24
P εi1...i4ei1 ⊗· · · ⊗ei4 = 1
2
P4
k=1 ek ⊗|Ωk⟩) adds four explicit corrections (all identically zero
for N ≥5): (i) m4 =
R
(2 Re Tr U)4 dU = 14 (12 for N ≥5) and m6 = 168 (120 at N = 5, 122 at
N = 6); (ii) exact U(N) Weingarten plus
R
SU(4)(Tr A†U)4 dU = det A gives
R
(2 Re Tr(A†U))4 dU =
12
N2−1(∥A∥4
F −1
N Tr((A†A)2)) + 21N=4 Re det A, yielding C4
4 = 7
2 at ∥A∥2
F = N/2 (3 for N ≥5)
and tangent bound w4,re = 37
40 at ∥X∥F = 1 (
12
N2−1 for N ≥5); and (iii) by Bessel compression on
|Ω⟩(partial-contraction norm ∥K∥HS ≤1
2 for three unitaries and ∥Kpair∥HS ≤1
4 for two unitaries
and a unit tangent X), summing the two conjugate channels across 7 (resp. 6) staples bounds
the four rank-1 Levi-Civita terms uniformly by |Z(4,det)
bg
| ≤70(4cF )4, ∥B(4,det)
F
∥HS ≤35(4cF )4,
|y(4,det)
bg
| ≤20(4cF )4, and ∥y(4,det)
1,F
∥L2 ≤
15
2
√
2(4cF )4.
Theorem 2.3 (One-Sided Direct Haar Jensen Tilt, 2-Block Spectral Gap, and Wv16 Mass Gap).
For each N ∈{4, . . . , 11} at coupling γ = (2Nt)−1:


SHATTERING 2D DOUGLAS–KAZAKOV ACROSS 4D D4 SU(4)–SU(10) HEAT-KERNEL YM
5
(1) (One-sided Direct Haar Jensen tilt.)
Set xtot := maxj(∥xF,j∥L∞+ ∥xrem,j∥L∞) < 1,
ψln(x) := (−x −ln(1 −x))/x2, Hrem,max := 8 maxj ∥xrem,j∥L∞, and
JHaar := 8ψln(xtot)

max
j
∥xF,j∥2
L2 + max
j
∥xrem,j∥2
L2

.
Then for every U ∈SU(N),
eHrem(U)
Z
≤exp
Hrem,eﬀ

,
Hrem,eﬀ:= min
Hrem,osc, Hrem,max + JHaar

,
(6)
so every nonnegative observable g ≥0 obeys Eµe[g] =
R
g eHrem
Z
eH1 dU ≤eHrem,eﬀR
g eH1 dU
relative to unnormalized eH1 dU.
(2) (2-block Witten-Laplacian spectral gap modes.) Set Ctot := 8 maxj ∥B(j)
F /Z(j)
bg ∥HS, CV :=
1
2λfree
1
Ctot, V1,∞:= min(λfree
1
√
NCtot, 4λfree
1
xF,max), and
βoﬀ:=
s
4N2 + 2
N(N2 −1) + 1
41N=4 CV ,
λ2blk :=
am + dm −
q
(dm −am)2 + 4β2
oﬀ
2
,
where am := λfree
1
and dm := λfree
2
−V1,∞> 0. Setting dlo := 1 −xtot and
Λrem,j := λfree
1
xF,maxxrem,max + ∥∆xrem,j∥∞
dlo
+ ∥∇(xF,j + xrem,j)∥2
∞
d2
lo
,
the conditional single-link spectral gap satisfies
λ1(µe) ≥max

λ2blk −4 max
j
Λrem,j
|
{z
}
classic_lap
, e−Hrem,osc λ2blk
|
{z
}
holley_stroock

.
(7)
(3) (Wasserstein-1 Dobrushin influences and Wv16 contraction.) Integrating the infinitesimal
Poincaré–Kantorovich covariance bound along unit-speed geodesics of boundary links yields
same-staple and different-staple influences cs ≤sdsame/√λ1 and cd ≤sddiﬀ/√λ1 (enclosed
over the 36-box m-sweep and 24 × 16 (m6, α) grid using (6) and the SU(4) terms above),
with α1-link = 8cs + 112cd, internal 16-link vertex-star contraction αint = 4cs + 28cd < 1,
and internal-staple cancellation factor f21 := min(2, 1 + 6cs). Whenever
αWv16 := 4cs + 28cd + 28 f21 cd
1 −αint
< 1,
(8)
the infinite-volume 4D D4 SU(N) heat-kernel Gibbs measure is unique and possesses a
strictly positive exponential mass gap mDS(γ) ≥−1
2 ln αWv16 > 0 per D4 lattice graph-hop
step.
Proof. (1) Since ln(1 + t) ≤t for t > −1, Hrem ≤Hrem,max. By Haar Jensen and
R
H1 dU = 0,
Z =
R
eH1+Hrem dU ≥exp(
R
Hrem dU). On |t| ≤xtot < 1, ln(1 + t) −t ≥−ψln(xtot)t2; applying
this to tj = xF,j + xrem,j and using Haar orthogonality
R
xF,jxrem,j dU =
R
xrem,j dU = 0 yields
R
Hrem dU ≥−JHaar, so eHrem/Z ≤eHrem,max+JHaar.
Simultaneously, Z ≥einf Hrem R
eH1 dU ≥
einf Hrem gives eHrem/Z ≤eHrem,osc, proving (6).
(2) On 1⊥= H1 ⊕H≥2, let V1 :=
1
2∆H1 = −2 Re Tr(C†
V U).
Since P1(V1u1) = 0 for all
N ≥4, the (1, 1) block of −∆+ V1 is ≥λfree
1
= am, and the (2, 2) block is ≥λfree
2
−V1,∞= dm.
For the off-diagonal block P≥2V1P1, taking any normalized u1 = 2 Re Tr(X†U) ∈H1 (∥X∥2
F =
N/2) and ∥C∥F = 1, subtracting |⟨1, V1u1⟩|2 =
4
N2 (Re⟨C, X⟩)2 from the exact U(N) 2-Weingarten


6
LLUÍS ERIKSSON
expectation of (2 Re Tr(C†U))2u2
1 leaves
2N
N2 −1 + 4(N2 + 1)
N2(N2 −1)(Re⟨C, X⟩)2
−
4
N(N2 −1)

Tr(C†CX†X) + 1
2∥C†X + X†C∥2
F

≤
4N2 + 2
N(N2 −1),
plus at N = 4 the degree-4 determinant polarization 1
3 Re(coeﬀt2 det(C† + tX†)) ≤1
3
q
3
8 · 3
2 = 1
4
via Cauchy–Schwarz on 2 × 2 minors, proving ∥P≥2V1P1∥op ≤βoﬀand hence −∆+ 1
2∆H1 ≥λ2blk
on 1⊥by Courant–Fischer. Crucially, the full Witten Laplacian of H = H1 + Hrem satisfies
W(H1 + Hrem) = −∆+ 1
4|∇(H1 + Hrem)|2
|
{z
}
≥0
+1
2∆H1 + 1
2∆Hrem ≥

−∆+ 1
2∆H1

+ 1
2∆Hrem,
dropping the complete nonnegative square 1
4|∇(H1+Hrem)|2 ≥0 identically with zero ∇H1·∇Hrem
cross-term! By the exact logarithmic Laplacian chain rule (∆xF,j = −λfree
1
xF,j),
∆hrem,j =
λfree
1
x2
F,j + λfree
1
xF,jxrem,j + ∆xrem,j
1 + xF,j + xrem,j
−|∇(xF,j + xrem,j)|2
(1 + xF,j + xrem,j)2 ≥−Λrem,j,
dropping the nonnegative term λfree
1
x2
F,j/(1 + xF,j + xrem,j) ≥0. Thus 1
2∆Hrem ≥−4 maxj Λrem,j
proves classic_lap, while Holley–Stroock comparison with e−Hrem,osc proves holley_stroock,
establishing (7).
(3) Fix a vertex v0 ∈D4 and let V := Wv16(v0) = {e ∈E1,2(D4) : v0 ∈e} be the 16-link vertex
star (2-covering of D4 [5]). By D4 root geometry, V intersects exclusively 40 Color-0 stars: 8 stars
of type (8, 0) (8 internal half-staples and 8 external partner links) and 32 stars of type (2, 1) (one
internal full staple (a, b) ∈V 2 and 7 external full staples = 14 external links). Thus each internal
link has αint = 4cs + 28cd, and the 64 external (8, 0) links contribute (64/16)(cs + 7cd)/(1 −αint) =
(4cs + 28cd)/(1 −αint) to αWv16 :=
1
|V |
P
y /∈V CV,y.
Now perturb a single external link y /∈V in one of the 32 stars s of type (2, 1) along unit w ∈
su(N): then g(Ua, Ub) := X(y)
w Hs depends on UV exclusively through the single internal staple prod-
uct W := U −1
a Ub ∈SU(N). By the Dobrushin–Shlosman Glauber telescoping identity on V (inter-
nal influence matrix C, conditional expectation Pah = Eµa[h | U−a]), any smooth F with Lipschitz
vector L(0) and smooth H satisfy | CovµV (F, H)| ≤P
i∈V ((I −CT )−1L(0))i EµV [SDµi(H)/√λ1] ≤
P
i∈V ((I −CT )−1L(0))i sup ∥∇iH∥HS/λ1. Directly setting F = f (L(0) = 1) and H = g gives
≤
2
1−αint cd. Alternatively, decomposing CovµV (f, g) = EµV [Covµa(f, g)] + CovµV (Paf, Pag):
• First term: |EµV [Covµa(f, g)]| ≤cd = 1−4cs−28cd
1−αint
cd.
• Second term: F := Paf obeys L(0) ≤1 −(I −CT )ea, so ((I −CT )−1L(0))i ≤(1 −αint)−1
for i̸ = a and = 0 at i = a.
• For i ∈V \ {a, b}, X(i)
v (Pag) = Covµa(g, P
s′∋a,i X(i)
v Hs′) yields ∥∇i(Pag)∥HS ≤λ1cdCa,i,
summing over i̸ = a, b to αint −Ca,b = (4cs + 28cd) −(cs + 3cd) = 3cs + 25cd.
• For i = b, substituting W = U −1
a Ub (Ua = UbW −1, dUa = dW) inside (Pag)(U−a) leaves
both g(W) and Hs(W) identically invariant under Ub 7→etvUb while shifting Ua 7→etvUa,
so star s cancels identically:
X(b)
v (Pag) = Covµa

g,
X
s′∋a,b, s′̸=s
X(b)
v Hs′ +
X
s′∋a, s′̸=s
X(a)
v Hs′

,
giving ∥∇b(Pag)∥HS ≤λ1cd(7cs+3cd) (3 stars s′ ∋a, b with diff-staple cd, plus 7 stars s′ ∋a
with same-link cs).


SHATTERING 2D DOUGLAS–KAZAKOV ACROSS 4D D4 SU(4)–SU(10) HEAT-KERNEL YM
7
Summing all three pieces cancels 28cd identically:
| CovµV (f, g)| ≤(1 −4cs −28cd) + (3cs + 25cd) + (7cs + 3cd)
1 −αint
cd = 1 + 6cs
1 −αint
cd.
Taking min(2, 1 + 6cs) =: f21 and summing the 32 × 14 = 448 external (2, 1) terms (448/16 = 28)
with the (8, 0) boundary sum proves (8). By Dobrushin–Shlosman [2], αWv16 < 1 implies unique
infinite-volume Gibbs measure and exponential decay of truncated correlations in D4 graph-hop
distance at rate mDS ≥−1
2 ln αWv16 > 0 (since every boundary link of Wv16(v0) lies within 2 D4
graph hops of v0).
□
3. Certified Zero-Float Tables and Zero-Axiom Lean 4.36.0 Verification
The standalone certifier code/certify_ym202.py is AST-audited to contain zero floating-point
literals, zero float() calls, and no imports of numpy, scipy, or math, using pure Fraction arith-
metic and outward-rounded mpmath.iv (iv.dps=24, mp.dps=30). It certifies all 24 rows across
Tables 1–3 into certified_ym202.json, verified by 4/4 pytest checks in 1.21 s. Independently,
lean/Core.lean compiles cleanly under Lean 4.36.0 (-DwarningAsError=true, zero sorrys) with
all five theorems printing zero axiom dependence; these five Lean theorems formally verify the
integer/rational arithmetic and combinatorial summary inequalities on the certified outputs (thm1:
all seven γ(N) > γDK for N = 4 . . . 10; thm2: αWv16 < 1 across all eight groups; thm3: α1-link > 1
wall-breaking on SU(4)–SU(8) and SU(10); thm4: exact λfree
3
(N) numerators; and thm5: D4 Wv16
combinatorics 4 + 28 = 32, 8 + 112 = 120).
Table 1. Exact irrep enumeration, audited third-sector Casimir floor λfree
3
(N), mid-
dle exterior Pieri L8 moment p8, factorized tail TA0, fundamental coeﬀicient cF , and
remainder
norm
Brem
0
across
SU(4)–SU(11)
(8/8
rows
verbatim
from
certified_ym202.json).
Row Group
Lcut
Buckets λfree
3
(N) Mid Irrep Pieri p8
TA0 ≤
cF ≤
Brem
0
≤
Audit
1
SU(4)
6
49
39/4
Λ2
126
2.92×10−10
0.0176054 0.0276379 PASS
2
SU(5)
5
115
64/5
Λ2
227
5.48×10−6
0.0136273 0.0227453 PASS
3
SU(6)
5
135
63/6
Λ3
790
1.61×10−4
0.0120585 0.0198371 PASS
4
SU(7)
4
199
96/7
Λ3
1397
1.34×10−2
0.0102144 0.0158130 PASS
5
SU(8)
4
174
135/8
Λ4
3731
5.51×10−2
0.0092922 0.0144643 PASS
6
SU(9)
4
467
180/9
Λ4
6318
1.26×10−1
0.0081797 0.0126832 PASS
7
SU(10)
4
370
231/10
Λ5
14196
4.00×10−1
0.0077129 0.0127224 PASS
8
SU(11)
4
961
288/11
Λ5
22978
7.26×10−1
0.0069667 0.0118211 PASS
Table 2. Certified zero-seed Wv16 mass-gap frontiers for 4D D4 SU(4)–SU(11) heat-
kernel Yang–Mills theory against γDK = 1/π2 = 0.10132118 (8/8 rows verbatim from
certified_ym202.json; all seven groups SU(4)–SU(10) shatter γDK).
Row Group
γ (exact)
γ
t =
1
2Nγ
γ/γDK
Beats DK
λ1≥
α
1-lk≤
αWv16≤
mDS≥
1
SU(4)
2901/25000
0.11604 1.077215 1.14527×
YES
2.2170298 1.1703999 0.9418241 0.029968
2
SU(5)
5587/50000
0.11174 0.894935 1.10283×
YES
2.4930309 1.1587121 0.9149972 0.044417
3
SU(6)
11003/100000 0.11003 0.757369 1.08595×
YES
2.8869726 1.0600891 0.8037893 0.109209
4
SU(7)
2137/20000
0.10685 0.668494 1.05457×
YES
2.9509603 1.1477881 0.8940586 0.055991
5
SU(8)
263/2500
0.10520 0.594106 1.03828×
YES
2.9299790 1.1001192 0.8397484 0.087326
6
SU(9)
411/4000
0.10275 0.540687 1.01410×
YES
3.2369167 0.9897497 0.7182839 0.165445
7
SU(10)
407/4000
0.10175 0.491400 1.00423×
YES
3.4467766 1.0815283 0.8154207 0.102025
8
SU(11)
312/3125
0.09984 0.455274 0.98538×
98.54%
3.3785269 0.9558927 0.6847026 0.189385


8
LLUÍS ERIKSSON
Table 3. Direct Haar Jensen Hrem tilt reduction, Wasserstein-1 Dobrushin influ-
ences (cs, cd), IBP–Bessel factor f21, internal contraction αint, and active spectral-
gap mode across SU(4)–SU(11) (8/8 rows verbatim from certified_ym202.json).
Row Group
γ
Hrem,osc Hrem,eﬀ
Red.
cs≤
cd≤
f21
αint≤
xF,max
λ1 Mode
1
SU(4)
0.11604 0.450940 0.190843 2.3629× 0.024202 0.008722 1.1453 0.341003 0.119169 classic_lap
2
SU(5)
0.11174 0.714943 0.295524 2.4192× 0.021311 0.008824 1.1279 0.332299 0.141029 classic_lap
3
SU(6)
0.11003 0.761100 0.317217 2.3993× 0.020579 0.007996 1.1235 0.306180 0.151470 classic_lap
4
SU(7)
0.10685 0.849425 0.331616 2.5615× 0.019415 0.008862 1.1165 0.325776 0.172653 classic_lap
5
SU(8)
0.10520 0.898584 0.347580 2.5853× 0.018931 0.008471 1.1136 0.312892 0.176883 holley_stroock
6
SU(9)
0.10275 0.922797 0.348290 2.6495× 0.016796 0.007638 1.1008 0.281030 0.187322 holley_stroock
7
SU(10) 0.10175 0.970796 0.368112 2.6372× 0.017828 0.008384 1.1070 0.306038 0.195466 holley_stroock
8
SU(11) 0.09984 1.068960 0.393128 2.7191× 0.016560 0.007352 1.0994 0.272093 0.209527 holley_stroock
Gauge group SU(N)
Certified frontier γ = (2Nt)−1
0.095
0.100
0.105
0.110
0.115
2D DK barrier γDK = 1/π2 ≈0.10132
0.1160
SU(4)
0.1117
SU(5)
0.1100
SU(6)
0.1069
SU(7)
0.1052
SU(8)
0.1028
SU(9)
0.1018
SU(10)
0.0998
SU(11)
Shatters γDK (SU(4)–SU(10))
Near-DK (98.54% γDK, SU(11))
Figure 1. Certified zero-seed Wv16 mass-gap frontiers γ = (2Nt)−1 across four-
dimensional D4 SU(4)–SU(11) heat-kernel lattice Yang–Mills theory (Table 2). All
seven groups SU(4) through SU(10) (teal) strictly shatter the 2D large-N Douglas–
Kazakov barrier γDK = 1/π2 = 0.10132118 (dashed red), while SU(11) (orange)
reaches 98.54% of γDK with αWv16 ≤0.684703.
References
1. William Celmaster, Gauge theories on the body-centered hypercubic lattice, Physical Review D 26 (1982), no. 10,
2955–2958.
2. Roland L. Dobrushin and Senya B. Shlosman, Constructive criterion for the uniqueness of Gibbs field, Statistical
Physics and Dynamical Systems (1985), 347–370.
3. Michael R. Douglas and Vladimir A. Kazakov, Large N phase transition in continuum QCD2, Physics Letters B
319 (1993), no. 1–3, 219–230.
4. Lluís Eriksson, Shattering the Douglas–Kazakov barrier for four-dimensional D4 SU(13) heat-kernel lattice Yang–
Mills theory and hook-content classification of SU(14) 21-irrep spectral buckets, AIRR Science, ARR-2026-
3XH6E98J2W9HGR3M, 2026.
5.
, Vertex-star Wv16 Dobrushin–Shlosman contraction and exact 2-covering mass gaps on four-dimensional
D4 lattice Yang–Mills theory, AIRR Science, ARR-2026-W16, 2026.
6. Pietro Menotti and Enrico Onofri, The action of SU(N) lattice gauge theory in terms of the heat kernel on the
group manifold, Nuclear Physics B 190 (1981), no. 2, 288–300.
