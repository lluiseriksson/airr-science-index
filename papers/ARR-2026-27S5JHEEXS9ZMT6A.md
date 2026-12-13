# Exact Non-Abelian Lattice Stokes--Bianchi Signed-Bundling Theorem, D_4-Root-Diagonal vs. Four-Triangle Pyramid Obstruction Dichotomy, and Skew-Matrix Singular-Value Cancellation on Four-Dimensional D_4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-27S5JHEEXS9ZMT6A/](https://airr.science/papers/ARR-2026-27S5JHEEXS9ZMT6A/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-27S5JHEEXS9ZMT6A/ARR-2026-27S5JHEEXS9ZMT6A-v1.pdf](https://airr.science/papers/ARR-2026-27S5JHEEXS9ZMT6A/ARR-2026-27S5JHEEXS9ZMT6A-v1.pdf)
- **AIRR Identifier:** `ARR-2026-27S5JHEEXS9ZMT6A` (`v1`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Yang-Mills, D4 lattice, Symanzik improvement, Stokes-Bianchi identity, Balaban renormalization group, Frobenius orthogonality, interval arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 3.97/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202627s5jheexs9zmt6a.v1](https://n2t.net/ark:/77985/a1arr202627s5jheexs9zmt6a.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Abelian Lattice Stokes--Bianchi Signed-Bundling Theorem, D_4-Root-Diagonal vs. Four-Triangle Pyramid Obstruction Dichotomy, and Skew-Matrix Singular-Value Cancellation on Four-Dimensional D_4. AIRR.SCIENCE, ARR-2026-27S5JHEEXS9ZMT6A (v1). https://airr.science/papers/ARR-2026-27S5JHEEXS9ZMT6A/

```bibtex
@article{arr_2026_27s5jheexs9zmt6a,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Abelian Lattice Stokes--Bianchi Signed-Bundling Theorem, D_4-Root-Diagonal vs. Four-Triangle Pyramid Obstruction Dichotomy, and Skew-Matrix Singular-Value Cancellation on Four-Dimensional D_4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-27S5JHEEXS9ZMT6A (v1)},
  url     = {https://airr.science/papers/ARR-2026-27S5JHEEXS9ZMT6A/},
}
```

## Abstract

We establish an exact geometric-algebraic signed-bundling theorem and obstruction dichotomy over Q across all eight 3-, 4-, and planar 6-link W(F_4) loop orbits (458 cycles/site) on the four-dimensional D_4 root lattice. Every loop admits an exact 1-chain Stokes-Bianchi triangulation (0/1 boundary residual) with a sharp 4-link area dichotomy: root-diagonal orbits (Planar_Rhombus_60_120, Bent_Chair_2_4, Bent_Tetra_Cycle_2_2) achieve Lambda_1 = 2, whereas Planar_Square_90 has zero root diagonals and forces a 4-apex 16-triangle pyramid with Lambda_1 = 4. Bundling signed Zeeman matrices onto an elementary triangle T_0 produces exact Frobenius orthogonality (0.00% cancellation, +24.34% trace-norm obstruction) on D4_Sym_Square, versus 16.00%-24.77% Frobenius cancellation and 10.61%-16.39% net trace-norm wins on D4_Sym_Rhombus, D4_Sym_Oa4, and D4_Sym_Zero2Loop, alongside outward-rounded mpmath.iv non-Abelian SU(2) quaternion O(theta^2) Stokes certification and five zero-axiom Lean 4.36.0 theorems.

## Full Text

EXACT NON-ABELIAN LATTICE STOKES–BIANCHI SIGNED-BUNDLING
THEOREM, D4-ROOT-DIAGONAL VS. FOUR-TRIANGLE PYRAMID
OBSTRUCTION DICHOTOMY, AND SKEW-MATRIX SINGULAR-VALUE
CANCELLATION ON FOUR-DIMENSIONAL D4
LLUÍS ERIKSSON
Abstract. In Balaban-type small-field renormalization-group bounds for Symanzik-improved lat-
tice gauge actions on the four-dimensional D4 root lattice, the intrinsic Zeeman curvature op-
erator ∆Hintr
0
(U) =
1
4
∑
P wP ad(FP ) ⊗ZP suffers severe triangle-inequality inflation whenever
higher loops carry negative weights wP < 0. We establish an exact geometric-algebraic bundling
theorem and a sharp obstruction dichotomy over Q across all eight 3-, 4-, and planar 6-link
W(F4) loop orbits (458 cycles/site). First, we prove the Exact Rational Lattice Stokes–Bianchi
Triangulation Theorem: every loop P in all eight orbits admits an exact 1-chain boundary de-
composition ∂P = ∑
T ⊂P cP,T ∂T (0/1 residual in Fraction) with exact double-counting law
32 ∑
P ⊃T0 |cP,T0| = mult(P) Λ1(P), revealing a sharp 4-link area-factor dichotomy: the rhombus,
bent-chair, and bent-tetrahedron orbits each possess at least one D4 root diagonal (∥d∥2 = 2) and
attain Λ1(P) = 2, whereas the planar 90◦square has zero root diagonals (∥d∥2 = 4) and requires
a 4-apex pyramid of 16 triangles with weights
1
4, doubling the area norm to Λ1(Sq) = 4. Sec-
ond, bundling overlapping signed loops onto a single elementary triangle T0 via AT0 := wTriZT0 +
∑
P ⊃T0 wP cP,T0ZP ∈Qdb×db and certifying its singular-value half-trace norm S1(AT0) = 1
2∥AT0∥∗
via outward-rounded mpmath.iv Hoffman–Wielandt enclosures yields an exact Bundling Dichotomy:
on D4_Sym_Rhombus, D4_Sym_Oa4, and D4_Sym_Zero2Loop, squared Frobenius norms drop
by 16.00%, 23.19%, and 24.77% (23.52%, 32.91%, 35.12% in cyclic gauge) and trace norms drop
strictly below the unsplit original per-triangle baseline by 10.61%, 13.26%, and 16.39% (net win);
by contrast, on D4_Sym_Square, exact Frobenius orthogonality holds (∥AT0∥2
F = 99
4 identically,
0.00% reduction in both gauges!) and pyramid inflation drives S1(AT0) 24.34% (30.60% cyclic)
above the unsplit baseline (net obstruction).
Third, live non-Abelian SU(2) quaternion holo-
nomy certification in mpmath.iv confirms O(θ2) BCH convergence of ∥FP −∑
T cP,T FT ∥2/θ2 with
zero O(θ) residual. All 24 rows across Tables 1–3 pass 4/4 pytest checks (0.30 s) and five zero-axiom
Lean 4.36.0 theorems.
1. Introduction, Intrinsic Zeeman Operator, and Epistemic Scope
On the four-dimensional D4 root lattice ΛD4 = {x ∈Z4 : P3
µ=0 xµ ∈2Z} [3], each site has
24 nearest neighbors along the D4 roots Φ = {±r0, . . . , ±r11} (∥r∥2 = 2). Tree-level O(a2) and
O(a4) Symanzik-improved lattice gauge actions [5, 4] combine elementary triangles Tri (32/site)
with higher W(F4) loop orbits P carrying negative weights wP < 0:
D4_Sym_Rhombus :
wTri = 2, wRh = −1
6,
D4_Sym_Oa4 :
wTri = 44
15, wRh = −2
5, w2×2 =
7
240,
D4_Sym_Zero2Loop :
wTri = 2 + λ2, wSq = −1−λ2
3
, wChair = −λ2
6
(λ2 = 74859302
108
),
D4_Sym_Square :
wTri = 2, wSq = −1
3.
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1
AIRR.SCIENCE  ·  ARR-2026-27S5JHEEXS9ZMT6A v1  [Mathematical Physics]  4 Dec 2026


2
LLUÍS ERIKSSON
In Balaban’s small-field renormalization group [1], expanding the covariant Hessian around a curved
non-Abelian background Ue = eθAe ∈SU(N) produces the intrinsic Zeeman operator
∆Hintr
0
(U) = 1
4
X
P
wP ad(FP ) ⊗ZP ,
FP := log(UP ) ∈su(N),
(1)
where for an oriented m-link loop P = (e0, . . . , em−1), the exact rational m × m skew-symmetric
Zeeman matrix Zm ∈Qm×m is defined in fixed-basepoint gauge (base_aligned) and cyclically
averaged gauge (cyclic_sym) by
Zbase
m

j,k := sgn(k −j),
Zcyc
m

j,k := 1
m
m−1
X
s=0
Zbase
m

(j−s) mod m, (k−s) mod m.
(2)
Bounding (1) loop-by-loop via the triangle inequality ignores destructive interference between
wTri > 0 and wP < 0. Instead, substituting the exact non-Abelian lattice Stokes–Bianchi identity
FP = P
T⊂P cP,T FT + O(θ2) into (1) groups all loops whose triangulation contains an elemen-
tary triangle T into a single signed rational skew-symmetric matrix AT ∈Qdb×db acting on the db
canonically ordered undirected edges (u, w) (u < w lexicographically) in the bundle of T:
(AT )i,j := wTri sT,isT,j(ZT )pT (i),pT (j) +
X
P⊃T
wP cP,T sP,isP,j(ZP )pP (i),pP (j),
(3)
where sP,i ∈{+1, −1} is the orientation sign of loop P along undirected edge i (and pP (i) its
position in P, with terms omitted if i /∈P).
Because nonzero singular values of a real skew-
symmetric matrix occur in equal symplectic pairs σk(uk ⊗vk −vk ⊗uk), each pair contributes σk to
the Schur-projected operator bound in Balaban’s R-operation [1], motivating the half-trace norm
S1(AT ) := 1
2∥AT ∥∗= 1
2
P
σk>0 σk(AT ) (summing over all positive singular values with multiplicity,
matching 1
2
P
k |λk(iAT )| below; with the O(θ2) BCH commutator remainder absorbed into the
quadratic curvature remainder).
Remark 1.1 (Epistemic Scope and OS-RP Caveat). All theorems in this work are exact finite-
dimensional algebraic, combinatorial, and discrete-differential-geometric results on the 4D D4
lattice, certified in exact rational arithmetic over Q and outward-rounded mpmath.iv. All four
improved actions above carry negative 4-link weights and therefore violate lattice Osterwalder–
Schrader reflection positivity (while D4_Wilson_Tri with wTri = 1 serves as the OS-positive bench-
mark). Moreover, cyclic_sym averaging is reported alongside base_aligned strictly for spectral
comparison (since cyclic averaging—and likewise varying the basepoint among the three vertices
of T0 when pyramid squares do not all share a single vertex—shifts basepoint transport terms at
O(θ2) in higher Balaban operators). No claim is made regarding non-perturbative continuum limits
or the Clay Millennium Yang–Mills Problem.
2. Exact Lattice Stokes–Bianchi Triangulation and Bundling Dichotomy
Theorem 2.1 (Exact Rational Lattice Stokes–Bianchi Triangulation and 4-Link Area Dichotomy).
Let O be any of the eight 3-, 4-, and planar 6-link W(F4) loop orbits in Table 1 (458 cycles/site
total; representative cycles in Appendix A). Then:
(1) (Exact 1-chain boundary identity.)
Every cycle P ∈O admits an exact rational trian-
gulation {(T, cP,T )} into oriented elementary D4 triangles T such that the signed 1-chain
boundary satisfies
X
T⊂P
cP,T ∂T = ∂P
(4)


NON-ABELIAN LATTICE STOKES BUNDLING AND PYRAMID OBSTRUCTION ON 4D D4
3
identically over Q (0/1 residual on every cycle in all eight orbits), and every elementary
triangle T0 obeys the exact double-counting identity
32
X
P∈O, P⊃T0
|cP,T0| = mult(O) Λ1(O),
Λ1(O) :=
X
T⊂P
|cP,T |.
(5)
(2) (Sharp 4-link root-diagonal vs. 4-apex pyramid dichotomy.) Among all four simple 4-link
W(F4) orbits on D4:
• Planar_Rhombus_60_120 and Bent_Chair_2_4 each have exactly 1 D4-root diagonal
(norm2 = 2, i.e., ∥v2 −v0∥2 = 2 after a 1-step cyclic relabeling, or ∥v3 −v1∥2 = 2
for the Appendix A rhombus representative), splitting into 2 elementary triangles with
weights (+1, +1) and Λ1 = 2.
• Bent_Tetra_Cycle_2_2 has 2 root diagonals, averaging both 2-triangle splittings into
4 triangles with weights 1
2 and Λ1 = 2.
• Planar_Square_90 has zero root diagonals (both diagonals have ∥d∥2 = 4 /∈{2}) and
admits exactly 4 pyramid apexes a ∈ΛD4 simultaneously root-adjacent to all four square
vertices, yielding a 16-triangle W(F4)-symmetric pyramid with weights 1
4 and doubled
area factor Λ1(Sq) = 16 · 1
4 = 4.
(3) (Non-Abelian SU(2) Stokes O(θ2) remainder.) On curved non-Abelian gauge fields Ue =
exp(θAe) ∈SU(2), (4) implies ∥FP −P
T cP,T FT ∥2 = O(θ2) with zero O(θ) term, certified
across all four active higher orbits in Table 3 (Rows 1–4), where the ratio between θ = 10−4
and θ = 10−3 lies inside [0.99987, 1.00033].
Proof. (1)–(2) Direct integer enumeration of all D4 roots (∥r∥2 = 2) classifies all 3-, 4-, and planar
6-link W(F4) orbits. For any 4-cycle (v0, v1, v2, v3) with a root diagonal v2 −v0 ∈Φ, the two
oriented triangles (v0, v1, v2) and (v0, v2, v3) share the interior edge (v0, v2) with opposite orienta-
tions, canceling it identically in ∂T1 + ∂T2 = ∂P with Λ1 = 2 (and averaging the two diagonals
of Bent_Tetra_Cycle_2_2 preserves Λ1 = 4 · 1
2 = 2). For Planar_Square_90, without loss of
generality take v0 = (0, 0, 0, 0), v1 = (1, 1, 0, 0), v2 = (2, 0, 0, 0), v3 = (1, −1, 0, 0); both diagonals
(2, 0, 0, 0) and (0, 2, 0, 0) have squared norm 4 > 2. A site a = (a0, a1, a2, a3) ∈ΛD4 is root-adjacent
to all four vertices iff ∥a∥2 = ∥a −v1∥2 = ∥a −v2∥2 = ∥a −v3∥2 = 2, forcing a0 = 1, a1 = 0,
and a2
2 + a2
3 = 1, which has exactly four integer solutions a ∈{(1, 0, ±1, 0), (1, 0, 0, ±1)}. For each
apex a, the four lateral triangles (vk, vk+1, a) cancel all four interior apex edges (vk, a) identically,
so averaging over all 4 apexes gives 16 triangles with coeﬀicient 1
4 and Λ1 = 4. For 6-link orbits:
Planar_2x2_Triangle_6 splits along its 3 root chords joining collinear midpoints into 3 corner
triangles plus 1 inverted central triangle (Λ1 = 4); Planar_Hexagon_6 fans into 6 triangles around
its unique D4 center (Λ1 = 6); and Planar_2x1_Rhombus_6 splits into two rhombi and hence 4
triangles (Λ1 = 4). Since W(F4) acts transitively on the 32 triangles per site, summing |cP,T | over
all site-anchored loops P ∈O and triangles T proves (5).
(3) By the Baker–Campbell–Hausdorff (BCH) expansion log(Q
e∈P eθAe) = θ P
e∈P sP,eAe +
O(θ2), (4) annihilates the O(θ) linear sum P
e((∂P)e −P
T cP,T (∂T)e)Ae ≡0, leaving strictly an
O(θ2) Lie-bracket commutator remainder.
Outward-rounded mpmath.iv quaternion holonomies
confirm exact O(θ2) convergence in Table 3, Rows 1–4.
□
To compare bundled skew matrices AT0 fairly against the unsplit loop-by-loop baseline before
triangulation, note that each loop P distributes its weight |wP |S1(ZmP ) across its triangles with
exact partition-of-unity shares |cP,T |/Λ1(P) (summing to 1 over T ⊂P). This defines the unsplit
per-triangle baseline
S1,orig(T0) := |wTri|S1(Z3) +
X
P⊃T0
|wP | |cP,T0|
Λ1(P) S1(ZmP ),
alongside the post-split unbundled sum S1,unb(T0) := |wTri|S1(Z3) + P
P⊃T0 |wP cP,T0| S1(ZmP ).


4
LLUÍS ERIKSSON
Theorem 2.2 (Skew-Matrix Signed Bundling Spectrum, Exact Square Frobenius Orthogonality,
and Net Dichotomy). For the canonical elementary triangle T0 = (v0, v1, v2), where v0 = (0, 0, 0, 0),
v1 = (1, 1, 0, 0), and v2 = (1, 0, 1, 0), form the exact rational skew-symmetric bundled matrix
AT0 ∈Qdb×db in (3): after reversing P whenever cP,T0 < 0 so that cP,T0 > 0, rotate each cycle
P ⊃T0 in base_aligned gauge to start at the earliest vertex of T0 contained in P (v0 if v0 ∈P,
else v1, else v2).
Certifying the eigenvalues of the Hermitian matrix H = iAT0 via the exact
Hoffman–Wielandt perturbation bound [2] in outward-rounded mpmath.iv (mp.dps=35, iv.dps=26,
half-trace residual < 10−20) establishes:
(1) (Exact Frobenius orthogonality of D4_Sym_Square.)
On D4_Sym_Square (wTri = 2,
wSq = −1
3), the nine 4-apex pyramid squares containing T0 (three per edge of T0, each with
cP,T0 = 1
4) satisfy the exact rational Frobenius orthogonality identity
∥AT0(Sq)∥2
F =
X
terms
∥weﬀZ∥2
F =
(
99
4 = 24.75
(base_aligned),
67
24 ≈2.79167
(cyclic_sym),
(6)
with literally 0/1 (0.00%) Frobenius cancellation in both gauges. Since Λ1(Sq) = 4 inflates
S1,unb by 39.8% over S1,orig while singular-value cancellation reaches only 11.08% (7.97%
cyclic), bundling strictly worsens D4_Sym_Square by +24.34% (+30.60% cyclic), yielding
S1(AT0) = 4.96649 > 3.99444 = S1,orig (obstruction).
(2) (Root-diagonal cancellation wins on Rhombus, Oa4, and mixed Zero2Loop.)
By con-
trast, whenever negative 4-link weight is carried predominantly by root-diagonal-splitting
orbits (Λ1 = 2, including the mixed Chair/Square action D4_Sym_Zero2Loop where
Bent_Chair_2_4 cancellation outweighs the weaker Planar_Square_90 pyramid inflation),
shared-edge cross-terms cancel strongly in Frobenius norm—by exact 16.00% (25 →21) on
D4_Sym_Rhombus, 23.19% on D4_Sym_Oa4, and 24.77% on D4_Sym_Zero2Loop (and
23.52%, 32.91%, 35.12% in cyclic_sym)—while singular-value cancellation reaches 23.56%,
33.70%, and 36.01%, driving S1(AT0) strictly below the unsplit baseline S1,orig in every case:
D4_Sym_Rhombus :
S1(AT0) ≤3.72856 < 4.17121 = S1,orig
(≥10.61% net win),
D4_Sym_Oa4 :
S1(AT0) ≤6.00531 < 6.92358 = S1,orig
(≥13.26% net win),
D4_Sym_Zero2Loop :
S1(AT0) ≤5.41950 < 6.48204 = S1,orig
(≥16.39% net win).
Proof. For any rational skew-symmetric matrix A ∈Qdb×db, H = iA is Hermitian with exact
Frobenius norm ∥H∥2
F = ∥A∥2
F ∈Q.
Given numerical eigenpairs (V, D) computed at 35-digit
precision with interval residuals εres ≥∥HV −V D∥F and εorth ≥∥V †V −I∥F < 10−3, the polar
unitary U := V (V †V )−1/2 satisfies ∥U −V ∥F ≤2εorth and ∥U †V −I∥F ≤εorth, hence ∥U †HU −
D∥F ≤εres+2∥H∥F εorth+εorth∥D∥2 =: εHW. By the Hoffman–Wielandt theorem [2],


P
k |λk(H)|−
P
k |Dk|


 ≤√db εHW, certifying S1(A) = 1
2
P
k |λk(H)| to accuracy < 10−20.
Why does exact Frobenius orthogonality (6) hold for D4_Sym_Square? For a pyramid square
P having T0 = (v0, v1, a) as one lateral face (with apex a), P shares only a single edge (v0, v1)
with T0 (the remaining two edges of T0 go to the apex a /∈P!).
Since every skew-symmetric
matrix has zero diagonal, two skew-symmetric matrices whose supports intersect in at most one
edge have zero Frobenius inner product: ⟨ZT0, ZP ⟩F = 0 identically! Likewise, any two distinct
pyramid squares P1, P2 containing T0 share at most one edge (either one shared edge of T0 or one
common lateral edge), forcing ⟨ZP1, ZP2⟩F = 0 identically! Hence all pairwise Frobenius cross-
terms vanish over Q, yielding ∥AT0(Sq)∥2
F = 22 · 6 + 9 · ( 1
12)2 · 12 = 24 + 3
4 = 99
4 (base_aligned)
and 22 · 2
3 + 9 · ( 1
12)2 · 2 = 8
3 + 1
8 = 67
24 (cyclic_sym). By contrast, a 2-triangle rhombus P ⊃T0
shares two consecutive edges with T0 (forming a 2 × 2 overlapping subblock), producing strictly
negative Frobenius cross-terms with wTriwRh < 0: on D4_Sym_Rhombus, ∥AT0∥2
F drops from


NON-ABELIAN LATTICE STOKES BUNDLING AND PYRAMID OBSTRUCTION ON 4D D4
5
22 · 6 + 3 · ( 1
6)2 · 12 = 25 to 21 (exact 16% =
4
25 reduction in base_aligned, and 17
6 →13
6 in
cyclic_sym). Evaluating all eight action-gauge pairs yields Table 2 and Table 3 (Rows 5–8).
□
3. Certified Zero-Float Tables and Zero-Axiom Lean 4.36.0 Verification
The standalone certifier code/certify_ym207.py (archived at airr.science/papers/ARR-2026-
27S5JHEEXS9ZMT6A) is AST-audited to contain zero float literals, zero float() calls, and zero
imports of numpy, scipy, or math. All 24 rows across Tables 1–3 pass 4/4 pytest checks (0.30 s).
Independently, lean/Core.lean compiles cleanly under Lean 4.36.0 (-DwarningAsError=true,
zero sorrys) with five zero-axiom (rfl) theorems verifying the exact double-counting identities,
4-link area dichotomy, exact Frobenius bundling and square orthogonality ( 99
4 , 67
24), net dichotomy
witnesses, and symplectic ranks (Appendix A).
Table 1. Exact rational lattice Stokes–Bianchi triangulation and 1-chain boundary
audit across all eight 3-, 4-, and planar 6-link W(F4) loop orbits on 4D D4 (8/8 rows
verbatim from certified_ym207.json).
Row W(F4) Loop Orbit
Len Mult Chords Tris Λ1 Ninc(T0) ∑|cP,T0| Geometry (all bdy err = 0/1)
1
Triangles
3
32
0
1
1
1
1
Elementary 2-simplex
2
Planar_Rhombus_60_120
4
48
1
2
2
3
3
1 root diag →2 tris
3
Bent_Chair_2_4
4
144
1
2
2
9
9
1 root diag →2 tris
4
Bent_Tetra_Cycle_2_2
4
72
2
4
2
9
9/2
2 root diags →avg 4× 1
2
5
Planar_Square_90
4
18
0
16
4
9
9/4
0 root diags →4-apex pyr!
6
Planar_2x2_Triangle_6
6
32
3
4
4
4
4
3 chords →4 tris
7
Planar_Hexagon_6
6
16
6
6
6
3
3
1 center →6 tris
8
Planar_2x1_Rhombus_6
6
96
3
4
4
12
12
3 chords →4 tris
Table
2. Exact
rational
Frobenius
norms
∥AT0∥2
F
and
outward-rounded
mpmath.iv Hoffman–Wielandt singular-value trace norms S1(AT0) across all four
Symanzik/O(a4) actions in both base_aligned and cyclic_sym gauges (8/8 rows
verbatim from certified_ym207.json; percentages strictly outward-floored).
Row Action
Gauge db Rk ∥A∥2
F unb ∥A∥2
F bun FrobRed S1,unb
S1,orig
S1,bun
Net vs. Orig
1
Sym_Rhombus
base
9
8
25.0000
21.0000
16.00% 4.87832 4.17121 3.72856 +10.61% (W)
2
Sym_Rhombus
cyc
9
8
2.8334
2.1667
23.52% 1.65471 1.40471 1.34493
+4.25% (W)
3
Sym_Oa4
base
21 20
57.4888
44.1555
23.19% 9.05813 6.92358 6.00531 +13.26% (W)
4
Sym_Oa4
cyc
21 20
6.7190
4.5072
32.91% 3.16300 2.36092 2.30533
+2.35% (W)
5
Sym_Zero2Loop base
30 28
47.0572
35.3976
24.77% 8.47003 6.48204 5.41950 +16.39% (W)
6
Sym_Zero2Loop cyc
30 26
5.3247
3.4542
35.12% 2.89835 2.19549 2.01676
+8.14% (W)
7
Sym_Square
base
30 24
24.7500
24.7500
0.00%
5.58543 3.99444 4.96649 −24.34% (L)
8
Sym_Square
cyc
30 20
2.7917
2.7917
0.00%
1.90471 1.34221 1.75282
−30.60% (L)
Appendix A. Representative Cycles and Zero-Axiom Lean 4.36.0 Theorem Summary
Anchored at O = (0, 0, 0, 0) with e12 = (1, 1, 0, 0), e1¯2 = (1, −1, 0, 0), e13 = (1, 0, 1, 0), e23 =
(0, 1, 1, 0), e14 = (1, 0, 0, 1), e34 = (0, 0, 1, 1), the eight orbits of Table 1 are generated under
W(F4) by:
(1) [O, e12, e13] (Tri); (2) [O, e12, e12 + e13, e13] (Rh); (3) [O, e12, e23, e34] (Chair);
(4) [O, e12, e13, e14] (Tetra); (5) [O, e12, e12 + e1¯2, e1¯2] (Sq); (6) [O, e12, 2e12, e12 + e13, 2e13, e13]
(2×2-Tri); (7) [O, e12, e12+e13, 2e13, 2e13−e12, e13−e12] (Hex); and (8) [O, e12, 2e12, 2e12+e13, e12+
e13, e13] (2×1-Rh).


6
LLUÍS ERIKSSON
Table 3. Outward-rounded mpmath.iv live non-Abelian SU(2) quaternion Stokes
O(θ2) remainder audit (Rows 1–4: ∥FP −P
T cP,T FT ∥2/θ2 at θ = 10−3, 10−4 and
their ratio) and four-action net bundling dichotomy relative to unsplit S1,orig and
D4_Wilson_Tri
(S1(Z3)
=
√
3
≤
1.73206,
Rows
5–8;
verbatim
from
certified_ym207.json).
Row Target Orbit / Action
θ=10−3/Sorig θ=10−4/Sbun Ratio lo/ Sbun
Sorig Ratio hi/ Sbun
STri
Verdict
1
Planar_Rhombus_60_120
0.577871
0.577844
0.99995
0.99996
Exact O(θ2) BCH
2
Bent_Chair_2_4
0.616202
0.616126
0.99987
0.99988
Exact O(θ2) BCH
3
Planar_Square_90
0.518457
0.518625
1.00032
1.00033
Exact O(θ2) BCH
4
Planar_2x2_Triangle_6
2.172148
2.172148
1.00000
1.00001
Exact O(θ2) BCH
5
D4_Sym_Rhombus
4.17121
3.72856
0.89388
2.15269
2-Tri Root Diag. WIN
6
D4_Sym_Oa4
6.92358
6.00531
0.86738
3.46717
2-Tri Root Diag. WIN
7
D4_Sym_Zero2Loop
6.48204
5.41950
0.83608
3.12895
Mixed Chair/Sq WIN
8
D4_Sym_Square
3.99444
4.96649
1.24336
2.86741
4-Tri Pyr. OBSTRUCTION
Action
Cancel. (%)
0
15
30
40
Rhomb
Oa4
Z2L
Square
0.00%
Frobenius ∆∥A∥2
F (%)
Trace-norm ∆S1 (%)
Action
S1,bun/S1,orig
0.6
0.8
1.0
1.2
Break-even = 1.0
Rhomb
0.894
Oa4
0.867
Z2L
0.836
Square
1.243
Teal: Root-Diag. WIN (< 1)
Red: Pyramid OBSTR. (> 1)
Figure
1. Left:
Exact rational squared-Frobenius cancellation (blue) and
mpmath.iv singular-value trace-norm cancellation (teal) across all four improved ac-
tions in base_aligned gauge (Table 2); D4_Sym_Square obeys exact 0.00% Frobe-
nius orthogonality. Right: Net bundling ratio S1,bun/S1,orig (Table 3, Rows 5–8),
separating the three root-diagonal winners (0.836–0.894 < 1) from the 4-triangle
pyramid obstruction on D4_Sym_Square (1.243 > 1).
For Table 3 (Rows 1–4), the live non-Abelian SU(2) test configuration assigns to each canon-
ically ordered undirected edge e = (u, w) (u < w) the deterministic exact rational vector Ae =
(a1, a2, a3) ∈Q3 defined from h := 131u0 + 257u1 + 521u2 + 1031u3 + 2053w0 + 4099w1 + 8209w2 +
16411w3 by ak := (((hmk + bk) mod 19) −9)/10 with (mk, bk) ∈{(37, 11), (73, 23), (109, 41)}
(setting a1 = 1/5 if Ae = 0), with link quaternion Ue = exp( i
2θAe · σ), Lie-algebra holonomy
FP = log(UP ) ∈R3 (UP = exp( i
2FP · σ)), and Euclidean norm ∥v∥2 = (v2
1 + v2
2 + v2
3)1/2.
The five zero-axiom (rfl) theorems in lean/Core.lean formally verify:
• thm1_exact_d4_stokes_double_counting: 32 P |cP,T0| = mult(P)Λ1(P) across all 8 or-
bits;
• thm2_4link_area_obstruction_dichotomy: Λ1 = 2 vs. 4-apex pyramid Λ1 = 4;
• thm3_exact_frobenius_bundling_and_square_orthogonality:
∥A∥2
F drops 25 →21
(exact 16%) and 17
6 →13
6 , while D4_Sym_Square obeys exact invariance ( 99
4 , 67
24);
• thm4_net_bundling_dichotomy_witnesses: 105-scaled rational inequalities on the certi-
fied Hoffman–Wielandt witnesses across all 4 actions;
• thm5_skew_ranks_and_orbit_totals: even symplectic ranks 8, 20, 28, 26, 24 and total 458
cycles/site.


NON-ABELIAN LATTICE STOKES BUNDLING AND PYRAMID OBSTRUCTION ON 4D D4
7
References
1. Tadeusz Balaban, Large field renormalization II. Localization, exponentiation, and bounds for the R operation,
Communications in Mathematical Physics 122 (1989), no. 3, 355–392.
2. Rajendra Bhatia, Matrix analysis, Graduate Texts in Mathematics 169 (1997), 1–347.
3. William Celmaster, Gauge theories on the body-centered hypercubic lattice, Physical Review D 26 (1982), no. 10,
2955–2958.
4. Martin Lüscher and Peter Weisz, On-shell improved lattice gauge theories, Communications in Mathematical
Physics 97 (1985), no. 1–2, 59–77.
5. Kurt Symanzik, Continuum limit and improved action in lattice theories, Nuclear Physics B 226 (1983), no. 1,
187–204.
