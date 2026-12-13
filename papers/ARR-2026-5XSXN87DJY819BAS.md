# Exact All-N One-Loop Background-Field Coupling Shift on K_4, Global L^infty Large-Field Coercivity for V_ext, and Exact 17 x 17 Axial-Gauge Propagator on the 4D Hypercube Q_4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5XSXN87DJY819BAS/](https://airr.science/papers/ARR-2026-5XSXN87DJY819BAS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5XSXN87DJY819BAS/ARR-2026-5XSXN87DJY819BAS-v1.pdf](https://airr.science/papers/ARR-2026-5XSXN87DJY819BAS/ARR-2026-5XSXN87DJY819BAS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5XSXN87DJY819BAS` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** K_4 background field shift, exterior-power lattice action, large-field coercivity, 4D hypercube Q_4 propagator, Z_2 mean field, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.25/10 (3★, n=2 models)
- **DataCite DOI:** [10.5281/zenodo.24731280](https://doi.org/10.5281/zenodo.24731280) · **ARK:** [ark:/77985/a1arr20265xsxn87djy819bas.v1](https://n2t.net/ark:/77985/a1arr20265xsxn87djy819bas.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-N One-Loop Background-Field Coupling Shift on K_4, Global L^infty Large-Field Coercivity for V_ext, and Exact 17 x 17 Axial-Gauge Propagator on the 4D Hypercube Q_4. AIRR.SCIENCE, ARR-2026-5XSXN87DJY819BAS (v1). https://airr.science/papers/ARR-2026-5XSXN87DJY819BAS/ https://doi.org/10.5281/zenodo.24731280

```bibtex
@article{arr_2026_5xsxn87djy819bas,
  author  = {Lluis Eriksson},
  title   = {{Exact All-N One-Loop Background-Field Coupling Shift on K_4, Global L^infty Large-Field Coercivity for V_ext, and Exact 17 x 17 Axial-Gauge Propagator on the 4D Hypercube Q_4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5XSXN87DJY819BAS (v1)},
  url     = {https://airr.science/papers/ARR-2026-5XSXN87DJY819BAS/},
  doi     = {10.5281/zenodo.24731280},
}
```

## Abstract

We prove three exact, self-contained analytical theorems governing weak-coupling background-field response, large-field stability, and coarse-cell gauge propagators in \mathrm{SU}(N) lattice Yang-Mills theory (N \ge 2). First, integrating out the three internal link fluctuations of a tetrahedral K_4 cell (the 2-skeleton of a 3-simplex, topologically S^2) around a Cartan background twist W = e^F (F = \operatorname{diag}(i\theta_1, \dots, i\theta_N), \phi_j = \theta_j/4), we derive the exact closed-form 3 \times 3 root-pair Aharonov-Bohm determinant \det H^{(jk)} = 4 c_{\mathrm{avg}}\bigl(2 c_{\mathrm{avg}}^2 - \cos^2(\frac{\phi_j+\phi_k}{2})\bigr), isolating the non-Abelian root flux -\frac{1}{4}(\phi_j-\phi_k)^2 from Abelian softening -\frac{3}{4}(\phi_j^2+\phi_k^2) and yielding exact all-N one-loop effective coupling shifts \Delta(g^{-2})_{\mathrm{W}}(N) = -\frac{4N^2 - 3}{16N} (Wilson) and \Delta(g^{-2})_{\mathrm{ext}}(N) = -\frac{N^2 + 4N + 1}{32} (exterior-power V_{\mathrm{ext}}), whose difference -\frac{(N-2)(N-3)(N+1)}{32N} vanishes for N \in \{2,3\} and is strictly negative for all N \ge 4. Second, we prove the global pointwise comparison V_{\mathrm{ext}}(U) \ge \alpha_{\mathrm{ext}}(N) V_{\mathrm{W}}(U) across all of \mathrm{SU}(N) with \alpha_{\mathrm{ext}}(N) = 1 (N = 2, 3) and \alpha_{\mathrm{ext}}(N) = \frac{2}{N-1} (N \ge 4; sharp for N \in \{2, 3, 4\} and a strict global floor for N \ge 5), together with sharp global L^\infty large-field coercivity S_{K_4}^{\mathrm{W}}(U_1, U_2, U_3) \ge c_{\mathrm{LF}}(T)\max_{1 \le j \le 3} d_F(U_j, I_N) on \mathrm{SU}(N)^3 with c_{\mathrm{LF}}(T_{\mathrm{path}}) = 1 and c_{\mathrm{LF}}(T_{\mathrm{star}}) = \frac{4}{3} (zero small-field assumption). Third, for the 4-dimensional hypercube Q_4 (17 physical non-tree links, 24 squares) in axial spanning-tree gauge, we certify in exact rational arithmetic the complete 17 \times 17 Hessian determinant \det H_{Q_4} = 82944 = 2^{10}\cdot 3^4, inverse trace \Tr(H_{Q_4}^{-1}) = \frac{179}{12}, per-link variance \frac{179}{204} (strictly above K_4's \frac{3}{4} and \frac{5}{6}), and diagonal extrema \frac{17}{24} and \frac{3}{2}, alongside 140-digit certified 4D \Z_2 variational mean-field critical points on \Z^4 vs.\ D_4. All 24 rows across Tables 1-3 are verified by a zero-float 140-digit certifier, 4/4 \texttt{pytest} suites, and four standalone zero-axiom Lean 4.36.0 kernel certificates.

## Full Text

EXACT ALL-N ONE-LOOP BACKGROUND-FIELD COUPLING SHIFT ON K4,
GLOBAL L∞LARGE-FIELD COERCIVITY FOR Vext, AND EXACT 17 × 17
AXIAL-GAUGE PROPAGATOR ON THE 4D HYPERCUBE Q4
LLUIS ERIKSSON
Abstract. We prove three exact, self-contained analytical theorems governing weak-coupling
background-field response, large-field stability, and coarse-cell gauge propagators in SU(N) lat-
tice Yang–Mills theory (N ≥2). First, integrating out the three internal link fluctuations of a
tetrahedral K4 cell (the 2-skeleton of a 3-simplex, topologically S2) around a Cartan background
twist W = eF (F = diag(iθ1, . . . , iθN), ϕj = θj/4), we derive the exact closed-form 3 × 3 root-pair
Aharonov–Bohm determinant det H(jk) = 4cavg
(
2c2
avg −cos2(
ϕj+ϕk
2
)
)
, isolating the non-Abelian
root flux −1
4(ϕj −ϕk)2 from Abelian softening −3
4(ϕ2
j +ϕ2
k) and yielding exact all-N one-loop effec-
tive coupling shifts ∆(g−2)W(N) = −4N2−3
16N
(Wilson) and ∆(g−2)ext(N) = −N2+4N+1
32
(exterior-
power Vext), whose difference −(N−2)(N−3)(N+1)
32N
vanishes for N ∈{2, 3} and is strictly negative
for all N ≥4.
Second, we prove the global pointwise comparison Vext(U) ≥αext(N)VW(U)
across all of SU(N) with αext(N) = 1 (N = 2, 3) and αext(N) =
2
N−1 (N ≥4; sharp for
N ∈{2, 3, 4} and a strict global floor for N ≥5), together with sharp global L∞large-field coercivity
SW
K4(U1, U2, U3) ≥cLF(T) max1≤j≤3 dF (Uj, IN) on SU(N)3 with cLF(Tpath) = 1 and cLF(Tstar) = 4
3
(zero small-field assumption). Third, for the 4-dimensional hypercube Q4 (17 physical non-tree
links, 24 squares) in axial spanning-tree gauge, we certify in exact rational arithmetic the complete
17 × 17 Hessian determinant det HQ4 = 82944 = 210 · 34, inverse trace Tr(H−1
Q4 ) =
179
12 , per-link
variance
179
204 (strictly above K4’s
3
4 and
5
6), and diagonal extrema
17
24 and
3
2, alongside 140-digit
certified 4D Z2 variational mean-field critical points on Z4 vs. D4. All 24 rows across Tables 1–3
are verified by a zero-float 140-digit certifier, 4/4 pytest suites, and four standalone zero-axiom
Lean 4.36.0 kernel certificates.
1. Introduction
Constructive renormalization-group (RG) steps for four-dimensional SU(N) lattice Yang–Mills
theory [6, 4, 3, 1] require simultaneous control of three ingredients on a coarse cell: (i) the one-
loop background-field shift of the effective coupling g−2
eﬀunder both the standard Wilson action
VW(U) := 1 −
1
N Re Tr U and the exterior-power action Vext(U) :=
1
N−1
PN−1
p=1 SΛp(U) (where
SΛp(U) :=
1
N(N−2
p−1)
N
p

−Re χΛp(U)

, which removes the positive-Laplacian critical points of VW
on SU(4) and lifts the minimal k = 1 center element relative to VW); (ii) global large-field Peierls
coercivity bounds valid across the entire compact group SU(N)3 without small-field truncation; and
(iii) exact coarse-cell propagator norms comparing the tetrahedral D4 cell K4 (the 2-skeleton of a 3-
simplex, topologically S2) against the 4-dimensional hypercube Q4, together with Z2 center-vortex
mean-field thresholds [5, 2].
Sections 2–4 establish exact, self-contained theorems for all three ingredients. Section 5 sum-
marizes the zero-float 140-digit, pytest, and zero-axiom Lean 4.36.0 certification (Tables 1–3 and
Figure 1), and Section 6 states the honest physical scope.
Date: December 1, 2026.
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1
AIRR.SCIENCE  ·  ARR-2026-5XSXN87DJY819BAS v1  [Mathematical physics]  1 Dec 2026


2
LLUIS ERIKSSON
2. Exact All-N One-Loop Background-Field Coupling Shift on K4
Consider the twisted K4 partition function in star-tree gauge Tstar with Cartan background
W = eF , where F = diag(iθ1, . . . , iθN) (PN
j=1 θj = 0, ∥F∥2
HS = P
j θ2
j), at bare coupling β = 2N
g2 :
ZK4(g; eF ) :=
Z
SU(N)3 exp

−2N
g2

V (U1) + V (U2) + V (U3) + V (eF U1U3U −1
2 )

dU1 dU2 dU3, (1)
where V ∈{VW, Vext}.
At F = 0, the quadratic Tstar fluctuation matrix is the 3 × 3 matrix
Hstar = I3 + vv⊤with v = (1, −1, 1)⊤(det Hstar = 4, (H−1
star)ii = 3
4). For small F, because VW(eZ)
and Vext(eZ) are even class functions with strictly positive quadratic term
1
2N ∥Z∥2
HS at Z = 0, the
exact classical saddle is U cl
1 = U cl
3 = e−F/4, U cl
2 = e+F/4 for both VW and Vext, giving every triangle
holonomy e±F/4 (angles ϕj := θj/4) and classical action Scl(F) =
1
4g2 ∥F∥2
HS + O(F 4).
Define
the effective action Seﬀ(F) := −log
ZK4(g; eF )/ZK4(g; IN)

=
1
4g2
eﬀ∥F∥2
HS + O(F 4), with one-loop
coupling shift ∆(g−2) defined by g−2
eﬀ−g−2 = ∆(g−2) + O(g2).
Theorem 2.1 (Exact all-N one-loop K4 background-field shift via root Aharonov–Bohm determi-
nant). For every N ≥2 (Table 1):
(1) (Closed-form 3 × 3 root-block Aharonov–Bohm determinant.)
Expanding Ui = U cl
i egAi
under VW, the quadratic fluctuation Hessian decouples into a 3(N −1)-dimensional Cartan
block and
N
2

complex 3 × 3 Hermitian root blocks H(jk) (1 ≤j < k ≤N), each having
exact determinant
det H(jk)(ϕj, ϕk) = 4cavg

2c2
avg −cos2
ϕj + ϕk
2

,
cavg := cos ϕj + cos ϕk
2
,
(2)
whose O(ϕ2) log-determinant splits cleanly into Abelian softening and non-Abelian root flux:
log det H(jk)(ϕj, ϕk)
det H(jk)(0, 0)
= −3
4(ϕ2
j + ϕ2
k)
|
{z
}
Abelian softening
−1
4(ϕj −ϕk)2
|
{z
}
non-Abelian flux
+O(ϕ4).
(3)
(2) (Exact all-N one-loop coupling shifts for VW and Vext.) Summing all Cartan and root modes
yields
∆(g−2)W(N) = −4N2 −3
16N
= −3(N2 −1)
16N
−N
16,
∆(g−2)ext(N) = −N2 + 4N + 1
32
,
(4)
with exact difference ∆(g−2)ext −∆(g−2)W = −(N−2)(N−3)(N+1)
32N
(vanishing identically at
N ∈{2, 3} and strictly negative for all N ≥4).
Proof. (1) By left-invariance of Haar measure on SU(N), the exponential Jacobian of Ui = U cl
i egAi
is independent of F and cancels in ZK4(g; eF )/ZK4(g; IN). For a single triangle U = eX0egA with
X0 = diag(iα1, . . . , iαN), the quadratic term is 2NV (2)
W /g2 = −Re Tr(eX0A2) = P
j cos(αj)|Ajj|2 +
P
j<k(cos αj + cos αk)|Ajk|2. On the fourth triangle, substituting Ui = U cl
i egAi and conjugating
W4 = e3F/4egA1e−F/4egA3e−gA2e−F/4 by e−F/4 inside the trace gives the trace-equivalent holonomy
W ′
4 := e−F/4W4eF/4 = eF/4egB1egB3e−gB2 with B1 = eF/4A1e−F/4, B3 = A3, and B2 = A2, so
the (j, k) root entries are (B1)jk = wz1, (B3)jk = z3, (B2)jk = z2, where zi := (Ai)jk and w :=
ei(ϕj−ϕk). For any two root matrices X, Y with (j, k) entries x, y, −Re Tr(eF/4XY ) = Re(µxy∗)
where µ := eiϕj + e−iϕk = 2 cos( ϕj+ϕk
2
)ei(ϕj−ϕk)/2. Dividing by the root metric factor 2 (∥A∥2
HS =


ONE-LOOP K4 BACKGROUND SHIFT, GLOBAL LARGE-FIELD COERCIVITY, AND Q4 PROPAGATOR
3
P
j |Ajj|2 + 2 P
j<k |z|2) gives the exact 3 × 3 Hermitian root Hessian
H(jk) =


2cavg
−1
2 ¯µw−1
1
2 ¯µw−1
−1
2µw
2cavg
−1
2µ
1
2µw
−1
2 ¯µ
2cavg

.
Note that the 3-cycle product H12H23H31 = (−1
2 ¯µw−1)(−1
2µ)( 1
2µw) =
1
8|µ|2µ retains the non-
trivial Aharonov–Bohm phase of µ, and Re(µ) = cos ϕj + cos ϕk ≡2cavg while |µ|2 = 4 cos2( ϕj+ϕk
2
).
Expanding det H(jk) directly gives
det H(jk) = 8c3
avg −3
2cavg|µ|2 + 1
4|µ|2(2cavg) = 8c3
avg −cavg|µ|2 = 4cavg

2c2
avg −cos2
ϕj + ϕk
2

,
proving (2). Expanding cavg = 1−
ϕ2
j+ϕ2
k
4
+O(ϕ4) and 2c2
avg−cos2( ϕj+ϕk
2
) = 1−
3ϕ2
j−2ϕjϕk+3ϕ2
k
4
+O(ϕ4)
yields log(det H(jk)/4) = −ϕ2
j + 1
2ϕjϕk −ϕ2
k + O(ϕ4) = −3
4(ϕ2
j + ϕ2
k) −1
4(ϕj −ϕk)2 + O(ϕ4),
proving (3) (whereas setting w = 1, µ = 2cavg gives the pure Abelian block cavgHstar with log(c3
avg) =
−3
4(ϕ2
j + ϕ2
k) + O(ϕ4)).
(2) Each complex 3×3 Hermitian block contributes + log(det H(jk)/4) to 1
2 log detR(H(F)/H(0)).
Summing (3) over all j < k using P
j<k(ϕ2
j + ϕ2
k) = (N −1) P ϕ2
j and P
j<k(ϕj −ϕk)2 = N P ϕ2
j
(P ϕj = 0) gives −3(N−1)
4
P ϕ2
j −N
4
P ϕ2
j. On the (N −1)-dimensional Cartan subspace ran(P) =
{d ∈RN : P dj = 0} (orthogonal projector P = IN −1
N 11⊤), the Hessian is Hstar ⊗CCartan
with CCartan = P diag(cos ϕj)P|ran(P), contributing 3
2 log detran(P) CCartan = −3
4 Tr(P diag(ϕ2
j)) +
O(ϕ4) = −3(N−1)
4N
P ϕ2
j. Combining all sectors gives cW
ϕ2 = −3(N2−1)
4N
−N
4 = −4N2−3
4N
. Since P ϕ2
j =
1
16∥F∥2
HS and Seﬀ(F) = 1
4(g−2 + 1
4cϕ2)∥F∥2
HS + O(F 4), dividing by 4 yields ∆(g−2)W = −4N2−3
16N .
For Vext, the small-field difference 2N(Vext(eZ) −VW(eZ)) = −1
24∥Z∥4
HS + 1
12 Tr(Z4) + O(∥Z∥6)
(with identical BCH commutators at O(Z4)) shifts the single-triangle quadratic form in A at O(ϕ2)
by
δQ(A; ϕ) = −1
12∥ϕ∥2
HS∥A∥2
HS −1
6⟨ϕ, A⟩2
HS + 1
3 Tr(ϕ2A2) + 1
6 Tr(ϕAϕA).
Tracing over a gHS-orthonormal basis {Ta}d
a=1 of su(N) (P
a T 2
a = −d
N IN, P
a TaϕTa =
1
N ϕ)
gives Trsu(N) δQ =
−d+2
12 + 2d−1
6N

∥ϕ∥2
HS = −(N−2)(N−3)(N+1)
12N
∥ϕ∥2
HS. Since 1
2 log det(H0 + δH) =
1
2 Tr(H−1
0 δH) + O(δH2) and all 4 triangles have propagator variance 3
4 under H−1
star, multiplying
by 1
2 · 4 · 3
4 = 3
2 gives ∆cϕ2 = −(N−2)(N−3)(N+1)
8N
, and dividing by 4 gives ∆(g−2)ext −∆(g−2)W =
−(N−2)(N−3)(N+1)
32N
, whence ∆(g−2)ext = −N2+4N+1
32
.
□
3. Global L∞Large-Field Coercivity and Pointwise Vext/VW Bounds
For U, V ∈SU(N), recall dF (U, V ) :=
1
2N ∥U −V ∥2
HS = 1 −1
N Re Tr(UV †) = VW(UV †), so
ρ(U, V ) :=
p
dF (U, V ) is a bi-invariant metric on SU(N) obeying ρ(U, W) ≤ρ(U, V ) + ρ(V, W).
On K4, the 4-triangle Wilson actions in Tpath and Tstar gauges are
Spath
K4 (U1, U2, U3) = dF (U1, IN) + dF (U2, IN) + dF (U1, U3) + dF (U2, U3),
Sstar
K4 (U1, U2, U3) = dF (U1, IN) + dF (U2, IN) + dF (U3, IN) + dF (U1U3, U2).
Theorem 3.1 (Global pointwise Vext/VW floor and sharp L∞K4 large-field coercivity). For every
N ≥2 (Table 2):
(1) (Exact all-N global pointwise Vext/VW lower bound.) For every U ∈SU(N),
Vext(U) ≥αext(N) VW(U),
αext(N) :=
(
1,
N ∈{2, 3},
2
N−1,
N ≥4.
(5)


4
LLUIS ERIKSSON
(2) (Sharp global L∞large-field coercivity on SU(N)3.) For every (U1, U2, U3) ∈SU(N)3,
Spath
K4 (U1, U2, U3) ≥max
1≤j≤3 dF (Uj, IN),
Sstar
K4 (U1, U2, U3) ≥4
3 max
1≤j≤3 dF (Uj, IN).
(6)
Both constants cLF(Tpath) = 1 and cLF(Tstar) =
4
3 are sharp, and combining (5)–(6)
gives global Vext large-field coercivity Sext,T
K4
≥cLF(T)αext(N) maxj dF (Uj, IN) across all
of SU(N)3.
Proof. (1) Recall the uniform exterior-power identity Vext(U) =
1
N−1
PN−1
p=1 SΛp(U), where each
SΛp(U) =
1
N(N−2
p−1)
N
p

−Re χΛp(U)

≥0 (since |χΛp(U)| ≤
N
p

). For N = 2 there is only p = 1
(Vext = VW), and for N = 3, SΛ1 = SΛ2 = VW so Vext = VW. For N ≥4, keeping only the two
nonnegative boundary terms p = 1 and p = N −1 (both equal to VW(U) since χΛN−1(U) = χΛ1(U))
yields Vext(U) ≥
1
N−1(VW(U) + VW(U)) =
2
N−1VW(U), proving (5).
(2) In Tpath gauge, Spath
K4
≥dF (U1, IN) and Spath
K4
≥dF (U2, IN) trivially.
For U3, Cauchy–
Schwarz and the triangle inequality ρ(U3, IN) ≤ρ(Uj, IN) + ρ(Uj, U3) (j = 1, 2) give dF (U3, IN) ≤
2
dF (Uj, IN) + dF (Uj, U3)

; averaging over j = 1, 2 yields Spath
K4
≥dF (U3, IN). Sharpness of 1 is
attained as θ →0 at U1 = U2 = eiθH, U3 = e2iθH (Spath
K4 /dF (U3, IN) →1+1+1+1
4
= 1).
In Tstar gauge, by bi-invariance of ρ, ρ(U2, IN) ≤ρ(U1, IN) + ρ(U1U3, U1) + ρ(U1U3, U2) =
ρ(U1, IN)+ρ(U3, IN)+ρ(U1U3, U2). By Cauchy–Schwarz, dF (U2, IN) ≤3
dF (U1, IN)+dF (U3, IN)+
dF (U1U3, U2)

, so adding 3dF (U2, IN) gives 4dF (U2, IN) ≤3Sstar
K4 , i.e. Sstar
K4
≥4
3dF (U2, IN) (and
symmetrically for U1, U3 since dF (U1U3, U2) = dF (U1, U2U −1
3 ) = dF (U3, U −1
1 U2)). Sharpness of 4
3
is attained as θ →0 at U1 = U3 = eiθH, U2 = e3iθH (Sstar
K4 /dF (U2, IN) →1+9+1+1
9
= 4
3).
□
4. Exact 17 × 17 Axial-Gauge Propagator on Q4 and 4D Z2 Criticality
On the 4-dimensional unit hypercube Q4 = {0, 1}4 (V = 16 vertices, E = 32 edges, F = 24
square plaquettes), fix the standard axial spanning tree Tax ⊂E consisting of all 8 edges along
direction 0, the 4 edges along direction 1 at x0 = 0, the 2 edges along direction 2 at x0 = x1 = 0,
and the single edge along direction 3 at x0 = x1 = x2 = 0 (|Tax| = 15 = V −1), leaving 17
physical non-tree links. Let HQ4 ∈Z17×17 be the resulting Abelian quadratic plaquette Hessian
HQ4 = P
f∈F bfb⊤
f (where bf ∈{−1, 0, +1}17 is the signed non-tree boundary vector of square
f). For 4D Z2 lattice gauge theory [5, 2] with np plaquettes of perimeter q per link, recall the
variational mean-field free energy fMF(m; J) := −np
q Jmq + 1+m
2
ln 1+m
2
+ 1−m
2
ln 1−m
2
+ ln 2.
Theorem 4.1 (Exact 17 × 17 Q4 axial propagator vs. K4 and 4D Z2 mean-field critical points).
(Table 3):
(1) (Exact Q4 axial-gauge propagator spectrum.)
Under Tax on Q4, the non-tree plaquette
multiplicities are (n1, n2, n3, n4) = (11, 6, 0, 7) (obeying the incidence identity n3 + 2n4 =
14 = 3 + n1), and the exact 17 × 17 integer Hessian HQ4 satisfies
det HQ4 = 82944 = 210 · 34,
Tr(H−1
Q4 ) = 179
12 ,
min
1≤i≤17(H−1
Q4 )ii = 17
24,
max
1≤i≤17(H−1
Q4 )ii = 3
2.
(7)
In particular, the per-link propagator trace satisfies the strict hierarchy
1
3 Tr(H−1
K4,star) = 3
4 < 1
3 Tr(H−1
K4,path) = 5
6 <
1
17 Tr(H−1
Q4 ) = 179
204 ∈[0.877450, 0.877451].
(2) (Certified 4D Z2 variational mean-field first-order thresholds on Z4 vs. D4.) Eliminating J
via ∂mfMF = 0 yields the unique first-order critical points fMF(mc; JMF
c
) = 0 (mc ∈(0, 1)):


ONE-LOOP K4 BACKGROUND SHIFT, GLOBAL LARGE-FIELD COERCIVITY, AND Q4 PROPAGATOR
5
on Z4 (q = 4, np = 6), JMF
c
(Z4) ∈[0.459200, 0.459201] (vs. exact Kramers–Wannier self-
dual Jsd
c (Z4) = 1
2 ln(1 +
√
2) ∈[0.440686, 0.440687]); on D4 (q = 3, np = 8 triangles per
link), JMF
c
(D4) ∈[0.252031, 0.252032] (reflecting the higher np
q = 8
3 > 3
2 plaquette density
of D4).
Proof. (1) Every edge of Q4 with x0 = · · · = xµ−1 = 0 belongs to Tax, forming a connected acyclic
graph on 16 vertices (8 + 4 + 2 + 1 = 15 edges). Direct incidence enumeration of the 24 squares
yields 11 one-link, 6 two-link, 0 three-link, and 7 four-link plaquettes. Exact Gaussian elimination
over Q on the resulting symmetric positive-definite 17 × 17 integer matrix HQ4 certifies det HQ4 =
82944 = 210 · 34 and yields the exact rational inverse H−1
Q4 with Tr(H−1
Q4 ) = 179
12 , diagonal minimum
17
24, and diagonal maximum 3
2. Comparing 3
4 < 5
6 < 179
204 (153 < 170 < 179 over denominator 204)
proves the strict per-link variance hierarchy.
(2) Setting ∂mfMF(m; J) = −npJmq−1+ 1
2 ln 1+m
1−m = 0 gives J(m) =
1
2npmq−1 ln 1+m
1−m. Substituting
into fMF(m; J(m)) = 0 yields the J-free transcendental equation
gq(m) := −m
2q ln 1 + m
1 −m + 1 + m
2
ln 1 + m
2
+ 1 −m
2
ln 1 −m
2
+ ln 2 = 0.
For q ≥3, gq(0+) = ln 2 > 0 and limm→1−gq(m) = −∞. Setting hq(m) := (1 −m2)qg′
q(m) =
q−1
2 (1−m2) ln 1+m
1−m−m gives hq(0) = 0 and h′
q(m) = (q−2)−(q−1)m ln 1+m
1−m, which strictly decreases
from q−2 > 0 at m = 0 to −∞as m →1−; hence g′
q(m) changes sign exactly once on (0, 1), so gq has
a unique root mc ∈(0, 1) where g′
q(mc) < 0. Moreover, ∂2
mfMF(mc; JMF
c
) =
1
1−m2c −q−1
2mc ln 1+mc
1−mc =
−q
mc g′
q(mc) > 0, confirming that mc is a genuine local minimum of fMF(· ; JMF
c
). Outward-rounded
140-digit interval bisection certifies JMF
c
(Z4) and JMF
c
(D4) to 10−6 (Table 3, Rows 6–8).
□
5. Zero-Float 140-Digit, pytest, and Zero-Axiom Lean 4 Certification
All 24 rows across Tables 1–3 are verified by companion artifacts archived at AIRR record
ARR-2026-5XSXN87DJY819BAS:
• certify_k4_bgfield_lf_q4.py: zero-float (ast-audited) exact rational and 140-digit cer-
tifier;
• test_k4_bgfield_lf_q4.py: independent 4/4 pytest suite (including live SU(3) random
coercivity checks);
• K4BgFieldLFQ4Certs.lean: four zero-import, zero-axiom Lean 4.36.0 certificates (com-
piled with -DwarningAsError=true, #print axioms empty) verifying the discrete rational
and integer-algebraic cores of Theorems 2.1–4.1: (1) the K4 one-loop shift decomposition
across SU(2)–SU(5), (2) global L∞coercivity and αext(N) inequalities, (3) det HQ4 = 210·34
and the per-link variance ordering 3
4 < 5
6 < 179
204, and (4) the D4 vs. Z4 plaquette-density
ratios.
Table 1. Certified all-N one-loop K4 background-field effective coupling shifts
∆(g−2)W and ∆(g−2)ext (Rows 1–8, Theorem 2.1).
Row
Certified Quantity
Exact
10−6 Enclosure
Structural Note
1
SU(2) K4 1-loop shift (VW = Vext)
−13/32
[−0.406250, −0.406250]
Abelian −9
32 + non-Abelian −1
8
2
SU(2) non-Abelian root flux piece
−1/8
[−0.125000, −0.125000]
Exact −N/16 at N = 2
3
SU(3) K4 1-loop shift (VW = Vext)
−11/16
[−0.687500, −0.687500]
Abelian −1
2 + non-Abelian −3
16
4
SU(3) non-Abelian root flux piece
−3/16
[−0.187500, −0.187500]
Exact −N/16 at N = 3
5
SU(4) K4 1-loop shift (VW)
−61/64
[−0.953125, −0.953125]
−(4 · 16 −3)/64
6
SU(4) K4 1-loop shift (Vext)
−33/32
[−1.031250, −1.031250]
Difference −5/64 < 0
7
SU(5) K4 1-loop shift (VW)
−97/80
[−1.212500, −1.212500]
−(4 · 25 −3)/80
8
SU(5) K4 1-loop shift (Vext)
−23/16
[−1.437500, −1.437500]
Difference −9/40 < 0


6
LLUIS ERIKSSON
N
∆(g−2)
2
3
4
5
6
0
-1
-2
VW
Vext
(a) K4 1-loop shift (Table 1)
Cell
1
Ep Tr H−1
0
0.5
1.0
3/4
Kstar
4
5/6
Kpath
4
179
204
Qax
4
(b) Per-link variance (Table 3)
Figure 1. (a) Exact all-N one-loop K4 background-field coupling shifts ∆(g−2)W =
−4N2−3
16N
and ∆(g−2)ext = −N2+4N+1
32
, coinciding at N ∈{2, 3} and separating
strictly for N ≥4 (Theorem 2.1, Table 1). (b) Strict per-link propagator hierarchy
1
Ep Tr H−1 ∈{ 3
4, 5
6, 179
204} (with Ep = 3 physical non-tree links on K4 and Ep = 17
on Q4) comparing K4 (Tstar, Tpath) against the 17 × 17 axial-gauge hypercube Q4
(Theorem 4.1, Table 3).
Table 2. Certified global L∞K4 large-field coercivity constants and pointwise
Vext/VW floors αext(N) (Rows 1–8, Theorem 3.1).
Row
Certified Quantity
Exact
10−6 Enclosure
Structural Note
1
K4 Tpath Wilson L∞coercivity cLF
1
[1.000000, 1.000000]
Global on SU(N)3, sharp
2
K4 Tstar Wilson L∞coercivity cLF
4/3
[1.333333, 1.333334]
Global on SU(N)3, sharp
3
SU(4) pointwise floor αext(4)
2/3
[0.666666, 0.666667]
Vext(U) ≥2
3 VW(U)
4
SU(4) K4 Tstar Vext coercivity
8/9
[0.888888, 0.888889]
4
3 · 2
3
5
SU(5) pointwise floor αext(5)
1/2
[0.500000, 0.500000]
Vext(U) ≥1
2 VW(U)
6
SU(5) K4 Tstar Vext coercivity
2/3
[0.666666, 0.666667]
4
3 · 1
2
7
SU(6) pointwise floor αext(6)
2/5
[0.400000, 0.400000]
2/(N −1) at N = 6
8
SU(6) K4 Tstar Vext coercivity
8/15
[0.533333, 0.533334]
4
3 · 2
5
Table 3. Certified 17 × 17 Q4 axial-gauge propagator invariants and 140-digit 4D
Z2 variational mean-field critical points (Rows 1–8, Theorem 4.1).
Row
Certified Quantity
Exact / Method
10−6 Enclosure
Structural Note
1
Q4 axial 17 × 17 Hessian det HQ4
82944
[82944.000000, 82944.000000]
Exact 210 · 34
2
Q4 axial inverse trace Tr(H−1
Q4 )
179/12
[14.916666, 14.916667]
Exact rational inversion
3
Q4 per-link variance
1
17 Tr(H−1
Q4 )
179/204
[0.877450, 0.877451]
Exceeds K4:
3
4 < 5
6 < 179
204
4
Q4 min diagonal propagator
17/24
[0.708333, 0.708334]
Exact mini(H−1
Q4 )ii
5
Q4 max diagonal propagator
3/2
[1.500000, 1.500000]
Exact maxi(H−1
Q4 )ii
6
4D Z4 self-dual Z2 Jsd
c
1
2 ln(1 +
√
2)
[0.440686, 0.440687]
Kramers–Wannier point
7
4D Z4 MF Z2 JMF
c
(q = 4, np = 6)
140d iv
[0.459200, 0.459201]
Variational 1st-order pt.
8
4D D4 MF Z2 JMF
c
(q = 3, np = 8)
140d iv
[0.252031, 0.252032]
Lower Jc (np/q = 8/3)
6. Discussion and Honest Physical Scope
Theorems 2.1–4.1 establish three crisp, exact structural results: (i) the closed-form 3 × 3 root
Aharonov–Bohm determinant (2) and exact all-N one-loop K4 coupling shifts ∆(g−2)W = −4N2−3
16N
and ∆(g−2)ext = −N2+4N+1
32
; (ii) sharp global L∞large-field coercivity on all of SU(N)3 (cLF = 1, 4
3)
combined with the exact pointwise floor Vext ≥αext(N)VW; and (iii) exact rational 17 × 17 axial-
gauge propagator invariants on Q4 contrasted with K4 and 4D Z2 mean-field criticality on Z4 vs.
D4.
We emphasize honestly that these results are single-cell and mean-field benchmarks rather than
a construction of the 4D continuum Yang–Mills measure or proof of the mass gap: Theorem 2.1


ONE-LOOP K4 BACKGROUND SHIFT, GLOBAL LARGE-FIELD COERCIVITY, AND Q4 PROPAGATOR
7
computes the one-loop response of an isolated K4 cell (which is topologically 2-dimensional and
exhibits finite softening rather than 4D logarithmic running); Theorem 3.1 bounds a single K4
cell rather than coupled infinite-volume lattices; and Theorem 4.1 evaluates a single hypercube Q4
and variational mean-field Z2 thresholds rather than non-perturbative 4D SU(N) Monte Carlo or
continuum phase transitions.
References
1. Tadeusz Balaban, Large field renormalization. II. Localization, exponentiation, and bounds for the R operation,
Communications in Mathematical Physics 122 (1989), no. 3, 355–392.
2. Roger Balian, Jean-Michel Drouffe, and Claude Itzykson, Gauge fields on a lattice. II. Gauge-invariant Ising model,
Physical Review D 11 (1975), no. 8, 2098–2103.
3. William Celmaster, Gauge theories on the body-centered hypercubic lattice, Physical Review D 26 (1982), no. 10,
2955–2963.
4. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
5. Franz J. Wegner, Duality in generalized Ising models and phase transitions without local order parameters, Journal
of Mathematical Physics 12 (1971), no. 10, 2259–2272.
6. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
