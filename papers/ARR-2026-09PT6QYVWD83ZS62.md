# Shattering the Two-Dimensional Douglas-Kazakov Barrier on Four-Dimensional D_4 SU(14) Heat-Kernel Lattice Yang-Mills Theory and Reaching 99.21% of Douglas-Kazakov on SU(15)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-09PT6QYVWD83ZS62/](https://airr.science/papers/ARR-2026-09PT6QYVWD83ZS62/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-09PT6QYVWD83ZS62/ARR-2026-09PT6QYVWD83ZS62-v1.pdf](https://airr.science/papers/ARR-2026-09PT6QYVWD83ZS62/ARR-2026-09PT6QYVWD83ZS62-v1.pdf)
- **AIRR Identifier:** `ARR-2026-09PT6QYVWD83ZS62` (`v1`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Yang-Mills, mass gap, SU(14), SU(15), Douglas-Kazakov, heat-kernel, Pieri moments, subfactorial, W_v16, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.23/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202609pt6qyvwd83zs62.v1](https://n2t.net/ark:/77985/a1arr202609pt6qyvwd83zs62.v1)

## How to Cite

> Lluis Eriksson (2026). Shattering the Two-Dimensional Douglas-Kazakov Barrier on Four-Dimensional D_4 SU(14) Heat-Kernel Lattice Yang-Mills Theory and Reaching 99.21% of Douglas-Kazakov on SU(15). AIRR.SCIENCE, ARR-2026-09PT6QYVWD83ZS62 (v1). https://airr.science/papers/ARR-2026-09PT6QYVWD83ZS62/

```bibtex
@article{arr_2026_09pt6qyvwd83zs62,
  author  = {Lluis Eriksson},
  title   = {{Shattering the Two-Dimensional Douglas-Kazakov Barrier on Four-Dimensional D_4 SU(14) Heat-Kernel Lattice Yang-Mills Theory and Reaching 99.21% of Douglas-Kazakov on SU(15)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-09PT6QYVWD83ZS62 (v1)},
  url     = {https://airr.science/papers/ARR-2026-09PT6QYVWD83ZS62/},
}
```

## Abstract

We establish a zero-seed, outward-rounded computer-assisted proof of infinite-volume Gibbs uniqueness, exponential correlation decay, and a strictly positive Dobrushin-Shlosman mass gap m_DS > 0 for four-dimensional D_4 SU(14) heat-kernel lattice Yang-Mills theory strictly shattering the two-dimensional Douglas-Kazakov barrier gamma_DK = 1/pi^2, reaching gamma = 2543/25000 = 0.10172 (1.003936x gamma_DK, alpha_{W_v16} <= 0.8831527 < 1, m_DS >= 0.062128, and alpha_{W_v16} <= 0.5498011 directly at gamma = 2027/20000 = 0.10135 > gamma_DK), together with a 99.21% DK frontier on SU(15) at gamma = 2513/25000 = 0.10052 (alpha_{W_v16} <= 0.9584834 < 1, m_DS >= 0.021201), using exclusively the chord-slope Holley-Stroock 3-block spectral gap and elementary block Dobrushin-Shlosman contraction on W_v16. All 24 rows are certified in standalone zero-float Fraction/mpmath.iv arithmetic (4/4 pytest) and backed by five zero-axiom Lean 4.36.0 theorems.

## Full Text

SHATTERING THE TWO-DIMENSIONAL DOUGLAS–KAZAKOV BARRIER
ON FOUR-DIMENSIONAL D4 SU(14) HEAT-KERNEL LATTICE YANG–MILLS
THEORY AND REACHING 99.21% OF DOUGLAS–KAZAKOV ON SU(15)
LLUÍS ERIKSSON
Abstract. We establish rigorous infinite-volume Gibbs uniqueness and exponential decay of con-
nected correlations (mass gap mDS > 0) for four-dimensional D4 Color-0-decimated heat-kernel lat-
tice Yang–Mills theory strictly past the two-dimensional large-N Douglas–Kazakov phase-transition
barrier γDK = 1/π2 ≈0.10132118 at N = 14 and to 99.21% of γDK at N = 15. Equipping SU(N)
with the bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = Tr(X†Y ) (Casimir C2(F) = N2−1
N
, Haar
spectral gap λ1(Haar) =
N2−1
N
), we combine exact integer Pieri-rule fundamental tensor mo-
ments (Sym2 and Λ2 to degree 16, Λ3 to 12, Λ4/Λ5 to 10, Λ6/Λ7 to 8) and exact subfactorial
adjoint moments (!4 = 9, !6 = 265, !8 = 14833, !10 = 1334961) with an exact Dynkin-label cutoff
∑N−1
i=1 ai ≤4 enumeration (
(N+3
4
)
−1 = 2379 nontrivial irreps on SU(14) and 3059 on SU(15),
plus 20 extra tensor buckets), a pure chord-slope Holley–Stroock 3-block spectral-gap lower bound
(c ∈{ 102
100, 105
100, 108
100}), one-sided Jensen tilt compression Hrem,eﬀ= min(Hrem,osc, 8xrem + JHaar)
(2.58×–3.06× reduction), and the elementary block Dobrushin–Shlosman contraction on the 16-
link vertex star Wv16, αWv16 ≤(4cs +84cd)/(1 −4cs −28cd). All 24 rows of Tables 1–3 are certified
in outward-rounded mpmath.iv (mp.dps=30, iv.dps=24) with zero floating-point operations. On
SU(14), we certify γ =
2027
20000 = 0.10135 (1.000284 × γDK, αWv16 ≤0.5498011, mDS ≥0.299099)
and push the frontier to γ =
2543
25000 = 0.10172 (1.003936 × γDK, αWv16 ≤0.8831527 < αub
1lk =
0.9135679 < 1, mDS ≥0.062128). On SU(15), we certify γ =
2513
25000 = 0.10052 (0.992092 × γDK,
αWv16 ≤0.9584834 < αub
1lk = 0.9699766 < 1, mDS ≥0.021201). All 24 rows pass 4/4 pytest checks,
and five zero-axiom Lean 4.36.0 theorems formally verify the headline rational and combinatorial
inequalities.
1. Color-0-Decimated D4 Heat-Kernel Model, Metric Normalization, and Scope
On the four-dimensional Celmaster D4 (body-centered hypercubic) root lattice [1], with vertex
set
√
2(Z4 ∪(Z4 + ( 1
2)4)) (equivalently {(x0, . . . , x3) ∈Z4 : P xi ∈2Z}, nearest-neighbor squared
length 2), each site v0 has 24 incident links partitioning into 8 axis-aligned Color-0 links (connecting
√
2Z4 to
√
2Z4, or shifted to shifted) and 16 half-integer Color-{1, 2} links E1,2 (connecting
√
2Z4 to
√
2(Z4 + ( 1
2)4)). These 16 links E1,2 incident to v0 form the canonical 16-link vertex star Wv16(v0).
Every Color-0 link s belongs to exactly 8 equilateral triangular plaquettes, each consisting of s and
a pair (a, b) ∈E2
1,2 forming a staple Vj = U ±1
a U ±1
b
.
Equip su(N) with the bi-invariant Hilbert–Schmidt inner product ⟨X, Y ⟩HS := Tr(X†Y ) (giving
Ricci curvature RicSU(N) = N
2 and Casimir Laplacian −∆χR = C2(R)χR with C2(F) = N2−1
N
,
C2(Adj) = 2N, and Haar spectral gap λ1(Haar) = C2(F) = N2−1
N
, equal to 195
14 ≈13.9286 on
SU(14) and
224
15
≈14.9333 on SU(15)).
At heat-kernel time t =
1
2Nγ > 0 (’t Hooft coupling
γ =
1
2Nt), the normalized Menotti–Onofri heat kernel [6] is
Kt(U) := 1 +
X
R̸=1
dR e−tC2(R) χR(U) = 1 + NcF
χF (U) + χ ¯F (U)

+ δrem(U),
(1)
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1
AIRR.SCIENCE  ·  ARR-2026-09PT6QYVWD83ZS62 v1  [Mathematical Physics]  4 Dec 2026


2
LLUÍS ERIKSSON
where cF := e−tC2(F) (at N = 14, γ = 2027/20000, t ≈0.352385, tC2(F) ≈4.9082, so cF ≈
0.007386 and 2NcF ≈0.2068 ≪1, placing Kt strictly in the perturbative character regime with
xF ≈0.214). Integrating out all Color-0 links Us exactly (Color-0 decimation) produces an exact
reflection-positive effective Gibbs measure on the E1,2 links:
dµΛ(UΛ | UΛc) =
1
ZΛ
Y
s
Z(s)
⋆(U)
Y
e∈Λ∩E1,2
dUe,
Z(s)
⋆(U) :=
Z
SU(N)
8
Y
j=1
Kt(UsV (s)
j
) dUs > 0, (2)
with star interaction potential Hs(U) := ln Z(s)
⋆(U). Every link a ∈E1,2 participates in exactly 8
Color-0 stars s ∋a. Inside each star s ∋a, a shares its staple with 1 same-staple partner bs and
interacts through the integral Z(s)
⋆
with the 7 other staples (14 different-staple links y ∈s\{a, bs}).
Summing over all 8 stars s ∋a yields exact 1-link neighbor counts:
8 same-staple neighbors (cs) + 8×14 = 112 different-staple neighbors (cd) = 120 neighbors total.
Inside the 16-link vertex star Wv16(v0), each link a = (v0, ua) ∈Wv16(v0) has 4 stars attached at
v0 and 4 stars attached at ua. In each of the 4 stars at v0, a’s staple partner is external (4 external
same-staple neighbors), while each of the other 7 staples has 1 internal link incident to v0 (28
internal different-staple neighbors) and 1 external link (28 external different-staple neighbors). In
each of the 4 stars at ua, a’s staple partner meets a at v0 and thus lies in Wv16(v0) (4 internal same-
staple neighbors), while the other 7 staples consist of 14 external links (56 external different-staple
neighbors):
4 + 28
| {z }
= 32 internal
+ 4 + 28 + 56
|
{z
}
= 88 external
= 120 = 8 + 112.
In 2D continuum SU(N) Yang–Mills theory on the sphere of area A = 1/γ, Douglas and Kazakov [3]
proved the large-N transition at γDK = 1/π2 ≈0.1013211836. Prior 4D D4 certifications shattered
γDK up to SU(13) [4], stopping at γ = 0.10069 (99.38% DK) on SU(14). Here we shatter γDK on
SU(14) (1.003936 × γDK) and certify SU(15) to 99.21% of γDK using strictly verified chord-only
spectral-gap bounds and textbook block Dobrushin–Shlosman contraction.
Remark 1.1 (Epistemic Scope). All theorems establish rigorous infinite-volume Gibbs uniqueness
and strictly positive exponential decay rate mDS > 0 (mass gap) for the 4D D4 Color-0-decimated
heat-kernel lattice gauge theory (2) at fixed unit lattice spacing a = 1 and the explicit rational
couplings γ in Table 2.
No claim is made regarding the continuum limit a →0 or the Clay
Millennium Yang–Mills Problem.
2. Exact Pieri Moments, Dynkin-Shell Character Tails, Chord Gap, and Wv16
Contraction
2.1. Exact Pieri-Rule Tensor Moments and Adjoint Subfactorials. For Haar-random U ∈
SU(N), exact integer moments Mp(ρ) :=
R
SU(N) |χρ(U)|p dU equal the multiplicity of the trivial
representation in (ρ⊗¯ρ)⊗(p/2). For the adjoint representation, Diaconis–Shahshahani derangements
give Mq(Adj) = !q exactly for all q ≤N (!4 = 9, !6 = 265, !8 = 14833, !10 = 1334961 for N = 14, 15;
Table 1, Row 1). For higher fundamental and symmetric irreps ρ ∈{Sym2, Λ2, Λ3, Λ4, Λ5, Λ6, Λ7},
exact integer Pieri-rule branching over SU(N) Young diagrams yields Table 1, Rows 2–6: on SU(14),
M16(Sym2) = 545007960 and M16(Λ2) = 545007910 (differing by 50 = 12 + 72 because the Young
diagrams (116) and (2, 114) exceed row-height limit ℓ(λ) ≤14 and vanish identically on SU(14)),
M12(Λ3) = 20930564, M10(Λ4) = 18639926, and on SU(15), M8(Λ6) = 110566 and M8(Λ7) =
193534.


SHATTERING THE 2D DOUGLAS–KAZAKOV BARRIER ON 4D D4 SU(14) AND 99.21% ON SU(15)
3
2.2. Exact Dynkin-Label Shell (P ai ≤4) Character-Tail Decomposition. We enumerate
all nontrivial SU(N) irreps with Dynkin-label sum PN−1
i=1 ai ≤4, totaling
N+3
4

−1 = 2379 irreps
on SU(14) and 3059 irreps on SU(15) (including the fundamental pair F = {F, ¯F}; Table 1,
Rows 7–8, column ‘enum‘).
Excluding F, we split the non-fundamental heat-kernel remainder
δrem(U) = P
R/∈{1,F, ¯F} dRe−tC2(R)χR(U) into: (i) the retained enumerated channels (‘keep‘ = 1211
on SU(14), 2965 on SU(15), grouped into the exact Pieri channels plus 20 extra tensor buckets
‘bkt‘), and (ii) the analytic high-Dynkin remainder P∑ai≥5 dRe−tC2(R)χR(U) bounded in L2(Haar)
and Lq(Haar) via Gross–Lichnerowicz hypercontractivity (ρLS ≥
N
2 , t0 =
ln(q−1)
N
) and Cartan-
inverse Casimir superadditivity C2(a) ≥P arC2(Λr) (Appendix A). At γ = 2027/20000, this yields
outward-rounded L8(Haar) remainder and gradient envelopes B(8)
0
≤0.309268, B(8)
1
≤0.409313 on
SU(14) and B(8)
0
≤0.393165, B(8)
1
≤0.477761 on SU(15) (Table 1, Rows 7–8).
2.3. Chord-Slope Holley–Stroock 3-Block Spectral Gap and One-Sided Jensen Tilt.
Conditioning on all links except a single E1,2 link Ua, each star partition function splits as Z(s)
⋆(Ua) =
Z(s)
bg + Z(s)
1F (Ua) + Z(s)
1,rem(Ua), where Z(s)
bg > 0 is Ua-independent, Z(s)
1F (Ua) = 2 Re Tr(UaB(s)
F ) is
the exact fundamental linear term, and |Z(s)
1F |/Z(s)
bg ≤xF , |Z(s)
1,rem|/Z(s)
bg ≤xrem, xtot := xF +
xrem <
23
25 uniformly across M-box interval subdivision of the background staple norm (Ap-
pendix A). Writing He(Ua) = −P
s∋a ln(1 + xF,s(Ua) + xrem,s(Ua)) =: H1(Ua) + Hrem(Ua) with
H1(Ua) = −P
s∋a xF,s(Ua), the exact Hilbert–Schmidt single-link conditional density is dµe(Ua) ∝
e−He(Ua)dUa.
Lemma 2.1 (Chord-Slope 3-Block Spectral Gap and One-Sided Jensen Tilt Compression). Equip
SU(N) with the Hilbert–Schmidt metric (λ1(Haar) = λ1,free = N2−1
N
). Then:
(1) (Chord-slope Holley–Stroock 3-block spectral gap.) For any rational slope c ≥1 (specifically
c ∈{1, 102
100, 105
100, 108
100, 112
100}), split He(Ua) = cH1(Ua)+H(c)
rem(Ua). Let λpure(c) > 0 be the exact
3-block Schur-complement lower bound on the Witten–Schrödinger spectral gap of the pure
fundamental measure dν(c)
e
∝e−cH1dUa on H1 ⊕H2 ⊕H≥3 (Appendix A, eq. (8)). By the
Holley–Stroock perturbation theorem [5],
λ1(µe) ≥max
c
λpure(c) e−H(c)
rem,osc =: λ1,lo > 0,
(3)
where
H(c)
rem,osc := 8 max
box
h
−ln c + c(1 + xrem) −1 −min
ln(1 −xF −xrem) + cxF , ln(1 + xF −xrem) −cxF
i
bounds osc(H(c)
rem) strictly from above.
(2) (One-sided Haar Jensen tilt compression.)
For u ∈(0, 1), define ψln(u) :=
−u−ln(1−u)
u2
,
and set JHaar := 8ψln(xtot)(x2
F,L2 + x2
rem,L2). By Peter–Weyl orthogonality, EHaar[xF,s] =
EHaar[xrem,s] = 0 and EHaar[xF,sxrem,s] = 0, so the one-sided Haar-to-µe tilt exponent obeys
sup
Ua
(−Hrem(Ua)) −ln EHaar

e−Hrem
≤min
Hrem,osc, 8xrem + JHaar

=: Hrem,eﬀ,
(4)
compressing Hrem,osc →Hrem,eﬀby 2.58×–3.06× across all eight rows of Table 3.
Proof. (1) On each star s, set fc(xF , xrem) := ln(1 + xF + xrem) −cxF on the box |xF | ≤xF,max,
|xrem| ≤xrem,max (where xF,max + xrem,max <
23
25 < 1).
Since fc is strictly increasing in xrem
and concave in xF with ∂xF fc = (1 + xF + xrem)−1 −c, its global maximum over the box
is bounded above by the unconstrained stationary value at 1 + xF + xrem,max = 1/c, namely
−ln c + c(1 + xrem,max) −1. Its minimum over the box is attained at xrem = −xrem,max and one
of the two endpoints xF = ±xF,max. Summing the resulting star oscillation over all 8 stars yields


4
LLUÍS ERIKSSON
osc(H(c)
rem) ≤H(c)
rem,osc. Because dµe/dν(c)
e
∝e−H(c)
rem, the Holley–Stroock theorem [5] immediately
gives λ1(µe) ≥λ1(ν(c)
e )e−osc(H(c)
rem) ≥λpure(c)e−H(c)
rem,osc for every c; maximizing over the finite ratio-
nal grid yields (3).
(2) For each star s, ln(1+xF +xrem)−xF ≤xrem pointwise (since ln(1+u) ≤u), so −Hrem(Ua) =
P8
s=1[ln(1 + xF,s + xrem,s) −xF,s] ≤8xrem pointwise. For the lower bound on ln EHaar[e−Hrem],
consider g(u) := (u −ln(1 + u))/u2 = P∞
k=0
(−u)k
k+2
on (−1, 1). Because every odd-indexed term is
positive for u < 0 and bounded in absolute value by its value at −|u|, termwise comparison of the
convergent Taylor series yields
g(u) ≤
∞
X
k=0
|u|k
k + 2 = g(−|u|) = ψln(|u|) ≤ψln(xtot)
for all |u| ≤xtot < 1.
Hence −(ln(1 + xF,s + xrem,s) −xF,s) ≤−xrem,s + ψln(xtot)(xF,s + xrem,s)2 pointwise. Applying
Jensen’s inequality ln EHaar[e−Hrem] ≥EHaar[−Hrem] and Peter–Weyl orthogonality (EHaar[xrem,s] =
EHaar[xF,sxrem,s] = 0) gives −ln EHaar[e−Hrem] ≤8ψln(xtot)(x2
F,L2 + x2
rem,L2) = JHaar. Combining
with the oscillation ceiling Hrem,osc proves (4).
□
2.4. Direct L2(µa) Variance, Riesz Duality, and Elementary Wv16 Block Contraction.
Theorem 2.2 (Wv16 Block Contraction via Direct L2(µa) Variance and Riesz Duality). In the
Color-0-decimated D4 Gibbs measure (2) equipped with the Hilbert–Schmidt metric on each link
SU(N):
(1) (Direct L2(µa) variance and Riesz duality.) For any link a ∈E1,2, any neighbor b in a shared
star s ∋a, any smooth observable g, and any unit Hilbert–Schmidt tangent v ∈su(N)
(∥v∥HS = 1), differentiating Pag = Eµa[g] along X(b)
v
yields X(b)
v (Pag) = Pa(X(b)
v g) −
Covµa(g, X(b)
v Hs). Applying Cauchy–Schwarz and the single-link Poincaré inequality once
(to g) and taking sup∥v∥HS=1 via Riesz duality ∥∇b(Pag)∥HS = sup∥v∥HS=1 |X(b)
v (Pag)| (zero
√
N2 −1 loss and zero metric conversion factor since both λ1(µa) and ∥·∥HS use ⟨X, Y ⟩HS =
Tr(X†Y )) yields the 1-link Dobrushin matrix entries
Ca,b ≤
sup
∥v∥HS=1
Varµa(X(b)
v Hs)1/2
p
λ1(µa)
≤
(
cs
if b is in the same staple as a (8 neighbors),
cd
if b is in a distinct staple of s (112 neighbors),
(5)
giving the 1-link Dobrushin upper bound αub
1lk := 8cs + 112cd.
(2) (Elementary Wv16 block Dobrushin–Shlosman contraction.)
On the 16-link vertex star
Wv16(v0), partitioning the 120 neighbors of each link a ∈Wv16(v0) into 32 internal neighbors
(4 same-staple, 28 different-staple) and 88 external neighbors (4 same-staple, 84 different-
staple) gives internal row sum αint := 4cs + 28cd and external row sum αext := 4cs +
84cd. Whenever αint < 1, inverting the internal block matrix (I −Cint)−1 yields the exact
elementary Wv16 block contraction coeﬀicient
αWv16 ≤
αext
1 −αint
=
4cs + 84cd
1 −4cs −28cd
.
(6)
Whenever αint < 1 and αWv16 < 1, Dobrushin–Shlosman [2] implies infinite-volume Gibbs
uniqueness and exponential decay of connected correlations with certified mass gap mDS ≥
−1
2 ln(αWv16) > 0 per D4-vertex / block-center step (since every external link coupled to
Wv16(v0) lies within D4-vertex distance 2 of v0; measured in E1,2 link-interaction hops,
where maxa∈Wv16,y∈ext dlink(a, y) = 3, the decay rate is at least −1
3 ln(αWv16) > 0).


SHATTERING THE 2D DOUGLAS–KAZAKOV BARRIER ON 4D D4 SU(14) AND 99.21% ON SU(15)
5
Proof. (1) Applying Cauchy–Schwarz together with the Hilbert–Schmidt single-link Poincaré bound
Varµa(g) ≤λ1(µa)−1∥∇ag∥2
L2(µa) once gives


Covµa(g, X(b)
v Hs)


 ≤Varµa(X(b)
v Hs)1/2
p
λ1(µa)
∥∇ag∥L2(µa).
For a different-staple link b = y, subtracting the Ua-independent ratio Y⋆,−a/Zbg inside Varµa
yields (ZbgY⋆,1 −Y⋆,−aZ⋆,1)/(ZbgZ⋆), whose L2(µa) norm is transferred directly to Haar measure
via Hrem,eﬀand the Taylor–Bennett / Z2 quotient tilt factors (Appendix A). Taking sup∥v∥HS=1 via
Riesz duality on (su(N), ⟨·, ·⟩HS) yields (5).
(2) Fix the finite block B := Wv16(v0) and let C be the 1-link Dobrushin interdependence
matrix on E1,2 with entries bounded by (5). Let DB = (Da,y)a∈B,y∈Bc denote the block sensitivity
(interdependence) matrix of the conditional block specification µB(· | UBc), where Da,y bounds the
Lipschitz sensitivity of the a-marginal of µB to a unit variation of Uy. Iterating the single-link
Dobrushin sweep inside B yields the standard entrywise coupling inequality
DB ≤CBB DB + CB,Bc
⇐⇒
(I −CBB) DB ≤CB,Bc.
Because every row of the nonnegative matrix CBB has ℓ1-norm at most αint = 4cs + 28cd < 1,
the Neumann series (I −CBB)−1 = P∞
k=0 Ck
BB converges entrywise with nonnegative entries and
∥(I −CBB)−1∥∞→∞≤(1−αint)−1. Since every row of CB,Bc has ℓ1-norm at most αext = 4cs +84cd
(from the 4 external same-staple neighbors and 28 + 56 = 84 external different-staple neighbors of
each a ∈Wv16(v0)), multiplying by (I −CBB)−1 gives ∥DB∥∞→∞≤
αext
1−αint , proving (6). Note that
αWv16 < 1 holds if and only if αub
1lk = αint + αext = 8cs + 112cd < 1, while for every αub
1lk < 1 we
gain a strict contraction sharpening αWv16 =
αext
1−αint < αub
1lk. Because every external link coupled
to Wv16(v0) lies within D4-vertex distance 2 of v0, each block step contracts correlations by αWv16
over D4-vertex distance 2, giving mDS ≥−1
2 ln(αWv16) > 0 in D4-vertex distance (and at least
−1
3 ln(αWv16) > 0 per E1,2 link-interaction hop).
□
3. Main Frontier Theorem, Certified Tables, and Lean 4.36.0 Verification
Theorem 3.1 (SU(14) Douglas–Kazakov Barrier Shattering and SU(15) 99.21% Frontier). For
four-dimensional D4 Color-0-decimated heat-kernel lattice Yang–Mills theory (2):
(1) (SU(14) shatters the 2D Douglas–Kazakov barrier.) At γ = 2027
20000 = 0.10135 (t ≈0.352385,
γ/γDK ≥1.000284), the chord-slope Holley–Stroock bound (c = 105/100) gives λ1 ≥
4.9636959, certifying αub
1lk ≤0.6311560 < 1, αWv16 ≤0.5498011 < 1, and mDS ≥0.299099.
Pushing further to γ =
2543
25000 = 0.10172 (t ≈0.351103, γ/γDK ≥1.003936), we certify
λ1 ≥4.1517002 (c = 105/100), αub
1lk ≤0.9135679 < 1, αWv16 ≤0.8831527 < 1, and
mDS ≥0.062128 > 0.
(2) (SU(15) reaches 99.21% of Douglas–Kazakov.)
At γ =
2513
25000 = 0.10052 (t ≈0.331608,
γ/γDK ≥0.992092), the chord-slope Holley–Stroock bound (c = 108/100) gives λ1 ≥
3.6728908, certifying
αWv16 ≤0.9584834 < αub
1lk ≤0.9699766 < 1
(verified directly from Table 3, Row 8 via (6): (4·0.017169+84·0.007435)/(1−0.276832) ≈
0.9586 < 1) and infinite-volume Gibbs uniqueness with certified exponential decay mass gap
mDS ≥0.021201 > 0.
Proof. All 24 rows across Tables 1–3 are computed verbatim by the standalone zero-float certifier
certify_ym204.py (record ARR-2026-09PT6QYVWD83ZS62; AST-audited for zero float literals, zero
float() calls, and zero numpy/scipy/math imports) in outward-rounded mpmath.iv (mp.dps=30,
iv.dps=24), passing 4/4 pytest checks. Independently, Core.lean compiles under Lean 4.36.0


6
LLUÍS ERIKSSON
with warnings as errors and zero sorrys, certifying five literally zero-axiom headline rational and
combinatorial theorems (thm1:
2543
25000 > ( 100
314)2 >
1
π2 ; thm2: 5499, 8832, 9585, 9700 < 10000; thm3:
exact subfactorials !4 = 9, !6 = 265, !8 = 14833 and irrep/bucket counts 2379, 3059, 20; thm4: exact
Wv16 combinatorics 32 + 88 = 120; thm5: SU(14)/SU(15) Casimir separation and > 99.20% DK
ratio), while the continuous Lie-group, spectral-gap, and Dobrushin–Shlosman steps are proved
analytically in Lemma 2.1 and Theorem 2.2 and certified numerically in certify_ym204.py.
□
Table 1. Exact integer Pieri-rule fundamental tensor moments, exact subfactorial
adjoint moments !q, and Dynkin-label cutoff (P ai ≤4) character-tail audits on
SU(14) and SU(15) (8/8 rows verbatim from certified_ym204.json).
Row Channel / Audit
M4/keep M6/enum M8/bkt
High Moment / Tail Envelope
Scope
1
Adjoint !q (SU(14), SU(15))
9
265
14833
M10 = 1334961
Exact !q (q≤N)
2
SU(14) Sym2 Pieri
3
21
282
M16 = 545007960
p≤16 exact
3
SU(14) Λ2 Pieri
3
21
282
M16 = 545007910
p≤16 exact
4
SU(14) Λ3 Pieri
4
55
2008
M12 = 20930564
p≤12 exact
5
SU(14) Λ4/Λ5
5
120
10137
M10 = 18639926
p≤10 exact
6
SU(15) Λ6/Λ7
7
391
110566
M8(Λ7) = 193534
p≤8 exact
7
SU(14) @ DK (2027/20000)
1211
2379
20
B(8)
0
≤0.309268, B(8)
1
≤0.409313 ∑ai≤4 even-N
8
SU(15) @ DK (2027/20000)
2965
3059
20
B(8)
0
≤0.393165, B(8)
1
≤0.477761 ∑ai≤4 odd-N
Table 2. Certified outward-rounded mpmath.iv mass-gap frontiers on 4D D4 Color-
0-decimated SU(14) and SU(15) heat-kernel Yang–Mills theory using chord-only
Holley–Stroock λ1 and elementary block contraction (6) (8/8 rows verbatim from
certified_ym204.json). Bold rows highlight the SU(14) Douglas–Kazakov shatter
(1.003936 × γDK) and the SU(15) 99.21% DK frontier.
Row Group
γ ∈Q
t
γ/γDK≥
DK?
λ1≥
αub
1lk≤
αWv16≤
mDS≥
1
SU(14)
49/500
0.364431
0.967221
No
9.5781875 0.0735457
0.0527377
1.471212
2
SU(14) 10069/100000 0.354695
0.993770
No
6.1319610 0.3665540
0.2916337
0.616128
3
SU(14) 2027/20000 0.352385 1.000284 Yes 4.9636959 0.6311560 0.5498011 0.299099
4
SU(14) 2543/25000 0.351103 1.003936 Yes 4.1517002 0.9135679 0.8831527 0.062128
5
SU(15)
49/500
0.340136
0.967221
No
8.4816915 0.1216237
0.0889645
1.209759
6
SU(15)
99/1000
0.336700
0.977090
No
6.8354138 0.2391191
0.1822844
0.851093
7
SU(15)
1/10
0.333333
0.986960
No
4.8288700 0.5526967
0.4682486
0.379377
8
SU(15) 2513/25000 0.331608 0.992092
No
3.6728908 0.9699766 0.9584834 0.021201
Appendix A. Self-Contained Analytical Formulas for Star Envelopes, 3-Block
Gap, and Tilt Transfer
A.1. Star Decomposition, Background Lower Bound, and Character-Tail Envelopes.
In the Color-0-decimated star integral Z(s)
⋆(Ua) =
R
SU(N) Kt(UsUaUb) Q8
j=2 Kt(UsVj) dUs, splitting
Kt(U) = 1 + δF (U) + δrem(U) with δF (U) = NcF (χF (U) + χ ¯F (U)) decomposes Z(s)
⋆
as Z(s)
bg +
Z(s)
1F (Ua) + Z(s)
1,rem(Ua), where
Z(s)
bg :=
Z
8
Y
j=2
Kt(UsVj) dUs,
Z(s)
1F (Ua) :=
Z
δF (UsUaUb)
8
Y
j=2
Kt(UsVj) dUs,
Z(s)
1,rem(Ua) :=
Z
δrem(UsUaUb)
8
Y
j=2
Kt(UsVj) dUs.


SHATTERING THE 2D DOUGLAS–KAZAKOV BARRIER ON 4D D4 SU(14) AND 99.21% ON SU(15)
7
Table 3. Internal diagnostic decomposition across all eight SU(14) and SU(15)
points: one-sided Jensen tilt compression (Hrem,osc →Hrem,eﬀ≤8xrem + JHaar),
direct L2(µa) coeﬀicients (cs, cd), internal contraction αint = 4cs + 28cd, envelopes
(xF , xrem), and active chord-slope Holley–Stroock λ1 branch (8/8 rows verbatim
from certified_ym204.json).
Row Group (γ)
Hrem,osc≤Hrem,eﬀ≤
Red.
cs≤
cd≤
αint≤
xF ≤
xrem≤
λ1 Mode
1
SU(14) (0.09800)
0.398524
0.130092
3.06× 0.001791 0.000529 0.021967 0.134756 0.016235 chord(1.02)
2
SU(14) (0.10069)
0.854539
0.316858
2.70× 0.007064 0.002769 0.105765 0.196902 0.039536 chord(1.05)
3
SU(14) (0.10135)
1.051538
0.403718
2.60× 0.011460 0.004817 0.180709 0.214041 0.050367 chord(1.05)
4
SU(14) (0.10172)
1.219050
0.465609
2.62× 0.015954 0.007018 0.260299 0.226578 0.058077 chord(1.05)
5
SU(15) (0.09800)
0.579550
0.209569
2.77× 0.002722 0.000892 0.035849 0.161499 0.026161 chord(1.02)
6
SU(15) (0.09900)
0.809215
0.304449
2.66× 0.004863 0.001788 0.069505 0.187982 0.038005 chord(1.05)
7
SU(15) (0.10000)
1.151461
0.447104
2.58× 0.010319 0.004198 0.158812 0.216729 0.055807 chord(1.05)
8
SU(15) (0.10052)
1.442912
0.553475
2.61× 0.017169 0.007435 0.276832 0.236137 0.069073 chord(1.08)
γ/γDK
α
0.96
0.98
1.00
1.01
0.0
0.5
1.0
Threshold α = 1
2D DK wall
SU(14) Wv16
(1.00394× DK)
SU(15) Wv16
SU(15) 1-lk
Point
Hrem
0.0
0.5
1.0
1.5
SU(14)
DK
SU(14)
Max
SU(15)
98.7%
SU(15)
99.2%
Hrem,osc (raw)
Hrem,eff (Jensen, 2.6× lower)
Figure 1. Left: Certified Dobrushin contraction coeﬀicients αWv16 (solid) and αub
1lk
(dotted) versus γ/γDK on 4D D4 SU(14) and SU(15) (Table 2). SU(14) shatters the
2D Douglas–Kazakov barrier (γ/γDK = 1.003936, αWv16 ≤0.8831527 < 1), while
SU(15) certifies αWv16 ≤0.9584834 < 1 at 99.21% of DK. Right: One-sided Haar
Jensen tilt compression Hrem,osc →Hrem,eﬀ(2.58×–2.62× reduction at the frontier
points, Table 3).
Let S := P8
j=2 Vj and m := ∥S∥HS/
√
N ∈[0, 7], so Tr(S†S) = Nm2 and P
2≤i̸=j≤8 Re Tr(V †
i Vj) =
N(m2 −7). Partitioning m ∈[0, 7] into Mboxes = 24 subintervals [m−, m+], expanding Q8
j=2(1 +
δF,j + δrem,j) to fourth order gives the certified interval lower bound
Zbg,min(m−, m+) := 1 + N2c2
F (m2
−−7) + Zbg,4,lo(m2
−, m2
+) −7
2B2
0,rem −Zbg,rest > 0,
(7)
where Zbg,4,lo(m2
−, m2
+) := 4N6c4
F
N2−1 minu∈[m2
−,m2
+]
 11
84(u−7)2−5u+7
2

bounds the leading 2-cycle Wein-
garten fourth-order distinct-tuple contraction, and Zbg,rest explicitly includes both the exact worst-
case subleading −1/N Weingarten 4-cycle envelope 420N4c4
F
N2−1
and the Hölder bounds on all remaining
terms of degree ≥3. On each box, the fundamental matrix norm CF := ∥B(s)
F ∥HS/Zbg,min gives the
star envelopes
xF := 2
√
N CF ,
xF,L2 :=
q
2
N CF ,
xrem := Z1,rem,∞
Zbg,min
,
xrem,L2 := Z1,rem,L2
Zbg,min
.
To bound Z1,rem,∞and Z1,rem,L2, we telescope the background product via the exact identity
Q8
j=2 Kt,j = 1 + P8
j=2 ∆j + P
2≤i<j≤8 ∆i∆j + P7
k=3
k−1
2

-indexed terms (writing Kt,j = 1 + ∆j,


8
LLUÍS ERIKSSON
∆j = δF,j + δrem,j), applying generalized Hölder’s inequality over rational exponent tuples
1
p0 +
r
p1 + 7−k
pK ≤1 against the exact Lq(Haar) Pieri moments (Table 1, Rows 1–6) and the shifted-time
Gross–Lichnerowicz remainder envelopes B(q)
0 , B(q)
1
(Rows 7–8). For the unenumerated high-Dynkin
shell PN−1
r=1 ar ≥5, Cartan-inverse positivity yields superadditivity C2(a) ≥PN−1
r=1 arC2(Λr) to-
gether with the polynomial Weyl-dimension envelope da ≤QN−1
r=1
N
r
ar, so the L2(Haar) tail
P∑ar≥5 d2
ae−2teﬀC2(a) is rigorously dominated by the degree-≥5 truncation of the convergent
factorized product QN−1
r=1
P∞
k=0
N
r
2ke−2teﬀkC2(Λr) evaluated at teﬀ= t −
N2−2
N(N2−1) ln(q −1) (Gross–
Lichnerowicz hypercontractivity on SU(N)). On each star, Hrem,osc = 8 maxbox(−xtot −ln(1 −
xtot) + 2xrem).
A.2. 3-Block Schur-Complement Spectral Gap λpure(c). Let Ctot,HS := 8 maxbox CF , CV :=
λ1,free
2
Ctot,HS, V1,∞:= min(λ1,free
√
N Ctot,HS, 4λ1,freexF,max), and βoﬀ:=
q
4N2+2
N(N2−1) CV . On the
Peter–Weyl decomposition 1⊥= H1 ⊕H2 ⊕H≥3 (with minimal Casimirs λ1,free = N2−1
N
, λ2,free =
C2(Λ2) = 2(N−2)(N+1)
N
, λ3,free = C2(Λ3) = 3(N−3)(N+1)
N
and hypercontractive H2 ↔H≥3 coupling
β23 := min(V1,∞, 31/4p
2/N CV e
N2−2
N(N2−1) ln 3·C2(Sym2))), the chord-scaled potential cH1 has 3-block
Schur-complement lower bound
a2,eﬀ(c) := λ2,free −
(c β23)2
λ3,free −cV1,∞−λ1,free
,
λpure(c) := λ1,free + a2,eﬀ(c) −
p
(a2,eﬀ(c) −λ1,free)2 + 4(c βoﬀ)2
2
,
(8)
taking the maximum with the 2-block reduction (replacing a2,eﬀ(c) by λ2,free −cV1,∞) whenever
a2,eﬀ(c) > 0.
A.3. Direct L2(µa) Tilt Transfer and Z2 Parity. Define
H1,∞:= 8 max
box xF ,
H1,L2 :=
q
2
N Ctot,HS,
ψ2(b) := eb −1 −b
b2
(b > 0).
By the one-sided Jensen bound Hrem,eﬀfrom (4) and the fourth-moment inequality EHaar[H4
1] ≤
3H4
1,L2 on SU(N), the Haar-to-µa L2 tilt factor for any linear fundamental observable g1 satisfies
T 2
g1 := min

eHrem,eﬀ1 + 3 ψ2(H1,∞)H2
1,L2

, eH1,∞+Hrem,eﬀ

.
(9)
On even N = 14, since −I ∈SU(14), decomposing He = Heven + Hodd under the central Z2
involution Ua 7→−Ua gives Hodd ≤Hodd,∞:= 4 maxbox ln 1+xtot
1−xtot , osc(Heven) ≤Heven,osc :=
4 maxbox ln 1+2xrem+2x2
rem
(1−xrem)2−x2
F , and symmetrized weight Msym := Heven,osc + ln cosh(Hodd,∞); because
g1(−Ua)2 = g1(Ua)2 is Z2-even, symmetrizing over {Ua, −Ua} sharpens (9) by min(T 2
g1, eMsym, 1 +
√
2 sinh(Msym/2)). Remainder terms transfer via Trem := e
1
2 (H1,∞+Hrem,eﬀ) and Hölder interpolation
against L2r moments of eH1 (r ∈{2, 3, 4, 5, 6, 8}). Evaluating Varµa(X(b)
v Hs)1/2/pλ1,lo across the
box grid yields cs, cd in Table 3, which combine via (6) to certify every row of Table 2.
References
1. William Celmaster, Gauge theories on the body-centered hypercubic lattice, Physical Review D 26 (1982), no. 10,
2955–2958.
2. Roland L. Dobrushin and Senya B. Shlosman, Constructive criterion for the uniqueness of Gibbs field, Statistical
Physics and Dynamical Systems (1985), 347–370.
3. Michael R. Douglas and Vladimir A. Kazakov, Large N phase transition in continuum QCD2, Physics Letters B
319 (1993), no. 1–3, 219–230.


SHATTERING THE 2D DOUGLAS–KAZAKOV BARRIER ON 4D D4 SU(14) AND 99.21% ON SU(15)
9
4. Lluís Eriksson, Shattering the two-dimensional Douglas–Kazakov barrier on four-dimensional D4 SU(11),
SU(12), and SU(13) heat-kernel lattice Yang–Mills theory, AI Research Repository (airr.science), ARR-2026-
4E04V5A4S0450N8D, 2026.
5. Richard Holley and Daniel Stroock, Logarithmic Sobolev inequalities and stochastic Ising models, Journal of Sta-
tistical Physics 46 (1987), no. 5–6, 1159–1194.
6. Pietro Menotti and Enrico Onofri, The action of SU(N) lattice gauge theory in terms of the heat kernel on the
group manifold, Nuclear Physics B 190 (1981), no. 2, 288–300.
