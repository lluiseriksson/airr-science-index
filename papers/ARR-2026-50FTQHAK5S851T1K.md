# Exact All-SU(N) Balaban Block-Dirichlet Faddeev-Popov Determinant Stability, Curved-Background Axial Wilson Hessian Coercivity, and Non-Gaussian Remainder Bounds on 4D D4 vs. Z^4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-50FTQHAK5S851T1K/](https://airr.science/papers/ARR-2026-50FTQHAK5S851T1K/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-50FTQHAK5S851T1K/ARR-2026-50FTQHAK5S851T1K-v1.pdf](https://airr.science/papers/ARR-2026-50FTQHAK5S851T1K/ARR-2026-50FTQHAK5S851T1K-v1.pdf)
- **AIRR Identifier:** `ARR-2026-50FTQHAK5S851T1K` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Yang-Mills, SU(N) lattice gauge theory, Faddeev-Popov determinant, curved-background Hessian, Balaban renormalization group, non-Gaussian remainder, D4 root lattice, Gribov horizon, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202650ftqhak5s851t1k.v1](https://n2t.net/ark:/77985/a1arr202650ftqhak5s851t1k.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-SU(N) Balaban Block-Dirichlet Faddeev-Popov Determinant Stability, Curved-Background Axial Wilson Hessian Coercivity, and Non-Gaussian Remainder Bounds on 4D D4 vs. Z^4. AIRR.SCIENCE, ARR-2026-50FTQHAK5S851T1K (v1). https://airr.science/papers/ARR-2026-50FTQHAK5S851T1K/

```bibtex
@article{arr_2026_50ftqhak5s851t1k,
  author  = {Lluis Eriksson},
  title   = {{Exact All-SU(N) Balaban Block-Dirichlet Faddeev-Popov Determinant Stability, Curved-Background Axial Wilson Hessian Coercivity, and Non-Gaussian Remainder Bounds on 4D D4 vs. Z^4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-50FTQHAK5S851T1K (v1)},
  url     = {https://airr.science/papers/ARR-2026-50FTQHAK5S851T1K/},
}
```

## Abstract

We prove three self-contained, all-SU(N) (N >= 2) theorems governing the gauge-fixing and small-field fluctuation stability inside a scale-b = 2 (16-site) Balaban renormalization-group block on the four-dimensional root lattice D4 versus hypercubic Z^4. First, constructing the exact 16-site tiling blocks B_{Z4} = {0,1}^4 (the 4-cube Q4, |E|=32, 24 squares, axial-tree depth R_T = 4) and the minimal-norm root-star coset block B_{D4} of D4/2D4 (|E|=62, 92 triangles, R_T = 2), together with the 12-regular quotient D4/2D4 (|E|=96), we derive closed-form algebraic characteristic polynomials for -Delta_{Q4,Dir} (lambda_min = 4 - sqrt(8 + 2*sqrt(10)), det = 2^19 * 3^4) and -Delta_{D4/2D4,Dir} (lambda_min = 8 - 2*sqrt(13), det = 2^32 * 3^12), proving a 2.1082x tighter scale-invariant condition number on B_{D4} (kappa <= 17.1573 vs. 36.1712) and constructive non-Abelian Van Kampen tree-cycle area bounds on every free edge. Second, establishing the sharp SU(N) adjoint perturbation bound ||Ad_U - I||_{HS->HS} <= eta(eps) = eps*sqrt(4 - eps^2) (eps <= sqrt(2), attained for all N >= 2), we prove an exact N-independent Loewner operator-order sandwich (1 - sigma_B^Lambda(rho))_+^2 (-Delta_{B,Dir}^Lambda(I)) <= -Delta_{B,Dir}^Lambda(U) <= (1 + sigma_B^Lambda(rho))^2 (-Delta_{B,Dir}^Lambda(I)), certifying local Gribov-free thresholds rho_FP^{D4} >= 0.15290 vs. rho_FP^{Z4} >= 0.13410 (1.1401x in rho, and 1.8618x in continuum-matched physical field strength F_phys = rho / A_p^Lambda) and a two-sided Faddeev-Popov ghost log-determinant sandwich across all N >= 2. Third, decomposing the curved-background axial Wilson Hessian into a parallel-transported quadratic term and a non-Abelian Zeeman commutator term for rho <= sqrt(2), we certify curved-background coercivity up to F_H^{D4} >= 0.02196 vs. 0.01256 (1.7478x wider physical field on D4) together with an exact order->=3 non-Gaussian remainder envelope R_{>=3} via third-order Leibniz-Schatten bounds, yielding 1.288x-1.346x larger Balaban small-field Gaussian-dominance couplings g_{0,nG} on D4 at equal curved background F_phys = 0.005 (under the canonical lexicographic BFS block tree). All 24 certified table rows pass zero-float 65-digit interval Cholesky certification, 8/8 tests (including direct SU(2)/SU(3) matrix and plaquette-reversal checks), and five literally zero-axiom Lean 4.36.0 Nat theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-50FTQHAK5S851T1K v1 [Mathematical Physics] 5 Dec 2026

Exact All-SU(N ) Balaban Block-Dirichlet
Faddeev–Popov Determinant Stability,
Curved-Background Axial Wilson Hessian Coercivity,
and Non-Gaussian Remainder Bounds on 4D D4 vs. Z4
Lluı́s Eriksson*
December 5, 2026

Abstract
We prove three self-contained, all-SU(N ) (N ≥ 2) theorems governing the gauge-fixing
and small-field fluctuation stability inside a scale-b = 2 (16-site) Balaban renormalizationgroup block on the four-dimensional root lattice D4 versus hypercubic Z4 . First, constructing
the exact 16-site tiling blocks BZ4 = {0, 1}4 (the 4-cube Q4 , |E| = 32, 24 squares, axial-tree
depth RT = 4) and the minimal-norm root-star coset block BD4 of D4 /2D4 (|E| = 62, 92
triangles, RT = 2), together with the 12-regular quotient D4 /2D4 (|E| = 96),
pwe derive
√
closed-form algebraic characteristic polynomials√for −∆Q4 ,Dir (λmin = 4 − 8 + 2 10,
det = 219 · 34 ) and −∆D4 /2D4 ,Dir (λmin = 8 − 2 13, det = 232 · 312 ), proving a 2.1082×
tighter scale-invariant condition number on BD4 (κ ≤ 17.1573 vs. 36.1712) and constructive
non-Abelian Van Kampen tree-cycle area bounds on every free edge. Second,
√ establishing
√
the sharp SU(N ) adjoint perturbation bound ∥AdU − I∥HS→HS ≤ η(ε) = ε 4 − ε2 (ε ≤ 2,
attained for all N ≥ 2), we prove an exact N -independent Loewner operator-order sandwich
Λ
Λ
Λ
2
Λ
(1 − σB
(ρ))2+ (−∆Λ
B,Dir (I)) ⪯ −∆B,Dir (U ) ⪯ (1 + σB (ρ)) (−∆B,Dir (I)), certifying local
4
Z
4
Gribov-free thresholds ρD
FP ≥ 0.15290 vs. ρFP ≥ 0.13410 (1.1401× in ρ, and 1.8618× in
continuum-matched physical field strength Fphys = ρ/AΛ
p ) and a two-sided Faddeev–Popov
ghost log-determinant sandwich across all N ≥ 2. Third, decomposing the curved-background
axial Wilson Hessian into √
a parallel-transported quadratic term and a non-Abelian Zeeman
D4
commutator term for ρ ≤ 2, we certify curved-background coercivity up to FH
≥ 0.02196
vs. 0.01256 (1.7478× wider physical field on D4 ) together with an exact order-≥ 3 nonGaussian remainder envelope R≥3 via third-order Leibniz–Schatten bounds, yielding 1.288×–
1.346× larger Balaban small-field Gaussian-dominance couplings g0,NG on D4 at equal curved
background Fphys = 0.005 (under the canonical lexicographic BFS block tree). All 24 certified
table rows pass zero-float 65-digit interval Cholesky certification, 8/8 tests (including direct
SU(2)/SU(3) matrix and plaquette-reversal checks), and five literally zero-axiom Lean 4.36.0
Nat theorems.

1

Introduction

In Balaban’s constructive renormalization-group (RG) program for four-dimensional pure SU(N )
lattice Yang–Mills theory [1, 2, 3, 4, 11, 6], integrating out fine-scale fluctuations inside each
scale-b = 2 block B(y) (|B(y)| = 24 = 16 sites) requires three tightly coupled local estimates:
(i) strict positivity and determinant control of the block-Dirichlet Faddeev–Popov operator
−∆B,Dir (U ) anchored at the block origin y to rule out local Gribov copies [12, 14]; (ii) strict
coercivity of the axial-gauge Wilson Hessian HU∗ around a curved small-field background U∗ ; and
(iii) explicit domination of the non-Gaussian order-≥ 3 Wilson action remainder R≥3 (U∗ , g0 A)
*

Independent Researcher, Östersund, Sweden. Correspondence: lluis@airr.science.

1


by the quadratic Gaussian form 12 ⟨A, HU∗ A⟩ inside the Balaban small-field fluctuation cutoff
∥A∥op ≤ | ln g0 |.
Building on our companion analyses of 4D root-lattice D4 [5] versus hypercubic Z4 axial
blocking, covariant Green’s functions, scale-matched b = 2 polar blocking, and large-field Peierls
suppression [7, 9, 10, 8], this paper isolates and solves the exact 16-site block Faddeev–Popov
and curved-background fluctuation-stability problem for every SU(N ) (N ≥ 2). Our three main
results are:
1. Exact b = 2 Block-Dirichlet Spectra and Constructive Van Kampen Areas
(Theorem 2.1): We prove exact closed-form characteristic polynomials and determinants
for −∆Q4 ,Dir on BZ4 = {0, 1}4 and −∆D4 /2D4 ,Dir on the 12-regular quotient, certify the
open 16-site minimal-norm root-star tiling block BD4 (axial-tree depth RT = 2 vs. 4,
condition number κD4 ≤ 17.1573 vs. 36.1712, a 2.1082× gain), and derive constructive
non-Abelian Van Kampen area bounds a(e) on all free cycle edges E(B) \ TB .
2. All-SU(N ) Loewner Faddeev–Popov Operator-Order Sandwich and Gribov-Free
Thresholds (Theorem
3.1): Using
the sharp adjoint perturbation bound ∥AdU −
√
√
2
I∥HS→HS ≤ η(ε) = ε 4 − ε (ε ≤ 2), we prove a simultaneous N -independent Loewner
sandwich for all 15(N 2 − 1) eigenvalues of −∆Λ
B,Dir (U ), certifying a 1.1401× wider dimensionless Gribov-free radius ρFP and a 1.8618× wider continuum-matched physical
4
field strength FFP = ρFP /AΛ
p on D4 than Z , alongside an exact ghost log-determinant
sandwich.
3. Curved-Background Axial Wilson Hessian Coercivity and Non-Gaussian Remainder Dominance (Theorem 4.1): Separating s′′p (0) into a parallel-transported curva√
P
ture term and a Zeeman commutator term j<k [X̃j , X̃k ] for ρ ≤ 2, and bounding |s′′′
p (t)|
by a third-order Leibniz–Schatten estimate, we certify both curved-background coercivity
D4
(FH
≥ 0.02196 vs. 0.01256, a 1.7478× gain) and explicit small-field Gaussian-dominance
Λ
thresholds g0,NG
under both fixed (Mop = 1) and Balaban logarithmic (Mop = | ln g0 |) fluctuation cutoffs, achieving 1.288×–1.346× wider couplings on D4 at equal curved physical
background Fphys = 0.005.
Remark 1.1 (Epistemic Scope). Theorems 2.1–4.1 are rigorous, single-block (b = 2, 16-site)
deterministic all-SU(N ) stability theorems controlling the block-Dirichlet Faddeev–Popov determinant, curved-background axial Wilson Hessian coercivity, and order-≥ 3 non-Gaussian Wilson
action remainder on 4D Z4 and D4 . They supply explicit local inputs for a single Balaban
fluctuation-integration step; they do not by themselves assemble multi-block global cluster
expansions, control multi-scale RG flow as k → ∞, or solve the continuum Clay Millennium
Yang–Mills Mass Gap problem.

2

Exact b = 2 Block-Dirichlet Spectra and Van Kampen TreeCycle Bounds

To compare Z4 and D4 at equal physical four-volume per site (and hence identical block fourvolume
VB = 16), we normalize the rescaled root lattice D̃4 := 2−1/4 D4 , where D4 := {x ∈
P
4
Z4 : µ=1 xµ ≡ 0 (mod 2)} has unit-cell covolume 2 and 24 nearest-neighbor root vectors
Φ(D4 ) = {±eµ ± eν : 1 ≤ µ < ν ≤ 4} of squared integer length 2. Thus vol(R4 /D̃4 ) =
vol(R4 /Z4 ) =
1, while√an equilateral triangle plaquette of D̃4 has edge length 21/4 and physical
√ √
4
3
4
area AD̃
2 = 46 ≈ 0.612372, compared with AZp = 1 for a unit square of Z4 . Accordingly,
p = 4
the continuum-matched bare Wilson couplings satisfy βZ4 = 2N
and βD4 = gN2 (ratio cZ4 = 2 vs.
g2
0

0

cD4 = 1 in βΛ = cΛg2N , where the 32 triangles per site of D̃4 match the isotropic bivector tensor
0

2


2I6 ); for an O(4)-isotropic continuum field strength ∥F ∥op = Fphys across arbitrary 2-planes, a
Λ
plaquette of area AΛ
p sees dimensionless curvature ρΛ = Ap Fphys . Note that the single-block
action (9) retains only internal block plaquettes (24 on Q4 , 92 on BD4 ), isolating free-boundary
single-block stability (Remark 1.1).
Both lattices have exact index-16 coarse sublattices 2Z4 ⊂ Z4 and 2D4 ⊂ D4 . Any complete
set of 16Fcoset representatives BΛ ⊂ Λ containing the origin 0 tiles the infinite lattice disjointly
via Λ = y∈2Λ (y + BΛ ). We consider:
 Hypercubic block BZ4 = {0, 1}4 (4-cube Q4 ): |V | = 16, |E| = 32 (4-regular), 24
internal square plaquettes.
 Root-star D4 block BD4 : Let Φ+ (D4 ) be the 12 positive roots (first nonzero coordinate
+1), which lie in 12 distinct cosets of D4 /2D4 because ±v differ by 2v ∈ 2D4 whereas
(eµ + eν ) − (eµ − eν ) = 2eν ∈
/ 2D4 . Together with 0 and the three minimal normsquared-4 coset representatives S2 := {(2, 0, 0, 0), (1, 1, 1, 1), (1, 1, 1, −1)}, the set BD4 :=
{0} ∪ Φ+ (D4 ) ∪ S2 forms a complete system of 16 coset representatives of D4 /2D4 . Its
induced nearest-neighbor subgraph in D4 has |V | = 16, |E| = 62, and 92 internal equilateral
triangles.
 Periodic quotient D4 /2D4 : Identifying antipodal roots ±v mod 2D4 yields the 12-regular
Cayley graph on Z42 with |V | = 16, |E| = 96, and 256 triangles.

For each graph G = (V, E) with 0 ∈ V and V ◦ := V \ {0} (|V ◦ | = 15), let L0,G :=
(−∆G,Dir ) ∈ Z15×15 denote the principal minor of the graph Laplacian obtained by deleting
row and column 0 (Dirichlet gauge fixing g(0) = IN at the block origin). Let TG ⊂ E be
the canonical breadth-first-search (BFS) spanning tree rooted at 0 (|TG | = 15), uniquely fixed
by iterating neighbors in ascending vertex-index order under the explicit vertex enumerations
itertools.product([0,1], repeat=4) for BZ4 and [(0, 0, 0, 0)] + Φ+ (D4 ) + S2 (with Φ+ (D4 )
ordered lexicographically by (i, j, s1 , s2 )) for BD4 . (While spectral invariants of L0,G depend
Λ , cΛ , and ΓΛ depend on this
only on the graph G, tree-dependent quantities such as a(e), σB
τ
NG
canonical choice of TG ; we report all bounds for this fixed canonical tree.) Denote vertex depths
by dT (x), tree radius by RT := maxx∈V dT (x), and free cycle edges by Efree := E \ TG .
Theorem 2.1 (Exact b = 2 Block-Dirichlet Spectra and Constructive Van Kampen Areas). Let
L0,Z4 , L0,D4 , and L0,D4 /2D4 be the 15 × 15 block-Dirichlet Laplacians defined above.
1. Exact closed-form spectra and determinants: The characteristic polynomials of
L0,Z4 and L0,D4 /2D4 factor explicitly over Z[λ] as

det(λI15 − L0,Z4 ) = (λ − 2)3 (λ − 4)5 (λ − 6)3 (λ − 4)4 − 16(λ − 4)2 + 24 , (1)
det(λI15 − L0,D4 /2D4 ) = (λ − 12)11 (λ − 16)2 (λ2 − 16λ + 12),

(2)

with exact integer determinants det(L0,Z4 ) = 219 · 34 = 42,467,328, det(L0,D4 /2D4 ) =
232 · 312 = 2,282,521,714,753,536, and det(L0,D4 ) = 1,150,528,288,448. In particular,
q
q
√
√
λmin (L0,Z4 ) = 4 − 8 + 2 10, λmax (L0,Z4 ) = 4 + 8 + 2 10,
κZ4 ∈ (36.1711, 36.1712],
√
λmin (L0,D4 /2D4 ) = 8 − 2 13, λmax (L0,D4 /2D4 ) = 16,
√
8(4 + 13)
κD4 /2D4 =
≤ 20.2815,
3
while the open root-star block BD4 obeys λmin (L0,D4 ) ≥ 0.774964, λmax (L0,D4 ) ≤ 13.296273,
and κD4 ≤ 17.1573, yielding a certified 2.1082× tighter scale-invariant condition number
than Q4 (κZ4 /κD4 ∈ [2.1082, 2.1083]) and a 2× shallower axial tree (RT = 2 with layer
profile (1, 12, 3) vs. RT = 4 with profile (1, 4, 6, 4, 1)).
3


2. Constructive non-Abelian Van Kampen tree-cycle bounds: For any gauge configuration U ∈ SU(N )E(B) fixed to axial block gauge Ue = IN for all e ∈ TB (via the unique
internal gauge transform with g(0) = IN ) and satisfying maxp⊂B ∥Up − IN ∥op ≤ ρ, every
free edge e ∈ Efree satisfies
∥Ue − IN ∥op ≤ a(e) ρ,
(3)
where a(e) is the constructive recursive
Pplaquette-peeling area inside B (initialized at a(e) =
0 on TB and relaxed via a(e) ≤ 1 + e′ ∈p\{e} a(e′ ) over internal plaquettes p ⊂ B), with
exact histograms {111 , 25 , 31 } on BZ4 (max a = 3) and {132 , 212 , 43 } on BD4 (max a = 4).
Proof. Part (1). On Q4 = {0, 1}4 , coordinate permutations S4 decompose R15 into the
4-dimensional radial subspace spanned by the normalized Hamming-layer indicators vk :=

4 −1/2
1{|x|1 =k} (k = 1, 2, 3, 4, layer sizes 4, 6, 4, 1) and its 11-dimensional orthogonal complek
ment W⊥ . Every vector in W⊥ sums to zero on every Hamming layer and therefore vanishes at 0
and (1, 1, 1, 1); hence L0,Z4 |W⊥ coincides with the full Q4 Laplacian restricted to W⊥ . Since the

full Q4 Laplacian has spectrum {2r with mult. 4r }4r=0 and the 5-dimensional radial subspace
(including v0 ) accounts for one eigenvalue at each r ∈ {0, 1, 2, 3, 4}, L0,Z4 |W⊥ has eigenvalues
2(3) , 4(5) , 6(3) . On {v1 , v2 , v3 , v4 }, counting interlayer edges (12, 12, 4) yields the exact symmetric
tridiagonal matrix
√


4
− 6
0
0
√
√
− 6
4
− 6 0
.
√
TQ4 = 
 0
− 6
4
−2
0
0
−2
4
Setting u = λ − 4, cofactor expansion along the last row gives det(uI4 − (TQ4 − 4I4 ))p
= u(u(u2 −
√
6) − 6u) − 4(u2 − 6) = u4 − 16u2 + 24 = (u2 − 8)2 − 40, proving (1) and λ±,± = 4 ± 8 ± 2 10,
as well as det(L0,Z4 ) = 23 · 45 · 63 · 24 = 219 · 34 .
On D4 /2D4 , the 15 nonzero cosets split into two W (D4 )-orbits: S1 (12 root cosets, each
adjacent to 0) and S2 (3 norm-squared-4 cosets, pairwise non-adjacent because differences in
S2 have squared norm 4 ∈
/ {2}). Hence every vertex in S2 sends all 12 edges to S1 , while every
vertex in S1 sends 1 edge to 0, 3 edges to S2 , and 8 edges inside S1 . On the normalized layer
basis {w1 = 12−1/2 1S1 , w2 = 3−1/2 1S2 }, L0,D4 /2D4 restricts to

TD4 /2D4 =

√  

4 −6
12 −√8
−36/ 36
=
,
−6 12
−36/ 36
12

√
with characteristic polynomial λ2 − 16λ + 12 = (λ − 8)2 − 52 and roots 8 ± 2 13. On the
13-dimensional orthogonal complement
(where vectors vanish at 0), the characters χα of Z42
P
give full-graph eigenvalues 12 − r∈S1 χα (r) ∈ {0(1) , 12(12) , 16(3) }; removing the 3-dimensional
layer span leaves 12(11) and 16(2) , proving (2) and det = 1211 · 162 · 12 = 232 · 312 . For BD4 , the
exact integer determinant is computed by fraction-free Bareiss elimination, and the spectral
bounds λmin , λmax are certified by interval Cholesky factorization of L0,D4 − λlo
min I15 ≻ 0 and
λhi
I
−
L
≻
0
[13].
0,D4
max 15
Part (2). Fixing Ue = IN on TB gives ∥Ue − IN ∥op = 0 = a(e)ρ for e ∈ TB . Inductively along
Q
the peeling order, whenever a plaquette p = (e, e2 , . . . , eℓ ) ⊂ B expresses Ue = Up±1 ℓr=2 Ue±1
r
(up to cyclic conjugation), unitary invariance and the telescoping inequality ∥AB − IN ∥op ≤
P
P
∥A−IN ∥op +∥B−IN ∥op give ∥Ue −IN ∥op ≤ ∥Up −IN ∥op + ℓr=2 ∥Uer −IN ∥op ≤ (1+ ℓr=2 a(er ))ρ,
proving (3).

4


Table 1: Certified 65-digit zero-float invariants of b = 2 (16-site) Balaban blocks (Theorem 2.1,
rows 1–5) and Loewner block Faddeev–Popov stability thresholds (Theorem 3.1, rows 6–8) on
4D Z4 (Q4 ) vs. D4 (open root-star BD4 and periodic quotient D4 /2D4 ). Every bound is strictly
outward-rounded from interval Cholesky Sylvester certificates.
Block / Metric

|E| |Efree | |P | RT

BZ4 (Q4 )
BD4 (root-star)
D4 /2D4 (12-reg.)

32
62
96

17
47
81

24
92
256

max a

4
2
2

3
4
4

κZ4 /κD4 ∈ [2.1082, 2.1083]

Condition-number gains

λlo
min

λhi
max

κhi

ln dethi

0.215220 7.784780 36.1712 17.5643
0.774964 13.296273 17.1573 27.7713
0.788897 16.000000 20.2815 35.3641
κZ4 /κD4 /2D4 ∈ [1.7834, 1.7835]

FP Stability Metric

BZ4 (Q4 )

BD4 (root-star)

D4 /2D4

BD4 /BZ4 Gain

Linearized chi
FP
Gribov-free ρlo
FP
lo
Physical FFP
= ρFP /Ap

7.5423
0.13410
0.13410

6.7050
0.15290
0.24969

9.9635
0.10170
0.16608

1.1248× smaller
1.1401× wider
1.8618× wider

3

All-SU(N ) Loewner Faddeev–Popov Sandwich and Ghost LogDeterminant Stability

L
L
Equip HV :=
x∈V ◦ su(N ) and HE :=
e∈E(B) su(N ) with the Frobenius inner product
†
⟨X, Y ⟩F = Tr(X Y ) (with ω0 := 0 fixed at the Dirichlet root 0). Orient each edge e = (u, v) ∈
E(B) so that its BFS-shallower endpoint p(e) ∈ {u, v} (dT (p(e)) ≤ dT (q(e))) carries the parallel
transport:
(DU ω)e := AdŨe (ωp(e) ) − ωq(e) ,

∗
−∆Λ
B,Dir (U ) := DU DU : HV → HV ,

(4)

where Ũe = Ue or Ue† according to orientation (note DU∗ DU is invariant under reversing edge
orientations by unitarity of AdUe , and gauge-covariant under internal gauge transformations
g : V ◦ → SU(N ) fixing g(0) = IN , which conjugate −∆Λ
B,Dir (U ) unitarily without changing its
spectrum or determinant). In particular, all spectral and determinant bounds below depend
only on the gauge-invariant plaquette curvature ρ := maxp⊂B ∥Up − IN ∥op .
Theorem 3.1 (Sharp Adjoint Perturbation, Loewner Operator-Order Sandwich, and Ghost
Log-Determinant Stability). Let N ≥ 2 and Λ ∈ {Z4 , D4 }.
1. Sharp SU(N ) adjoint Hilbert–Schmidt perturbation bound: For every U ∈ SU(N )
with ∥U − IN ∥op ≤ ε ∈ [0, 2],
( √
√
ε 4 − ε2 , ε ≤ 2,
√
∥AdU − I∥HS→HS ≤ η(ε) :=
(5)
2,
ε > 2,
√
with exact equality attained for every N ≥ 2 and ε ∈ [0, 2] at U = diag(eiθε , e−iθε , 1, . . . , 1)
where θε = 2 arcsin(ε/2).
2. Exact N -independent Loewner operator-order sandwich: Define the diagonal vertex
weight matrix WρΛ ∈ R15×15 on V ◦ by
q
X
2
−1/2
−1/2 
Λ
(WρΛ )vv :=
η min(a(e)ρ, 2) ,
σB
(ρ) := λmax L0,Λ WρΛ L0,Λ .
(6)
e∈Efree
p(e)=v

Then for every gauge configuration U ∈ SU(N )E(B) with maxp⊂B ∥Up − IN ∥op ≤ ρ, the
block-Dirichlet Faddeev–Popov operator obeys the exact operator-order sandwich on HV :
2

2

Λ
Λ
1 − σB
(ρ) + L0,Λ ⊗ IN 2 −1 ⪯ −∆Λ
L0,Λ ⊗ IN 2 −1 . (7)
B,Dir (U ) ⪯ 1 + σB (ρ)
5


3. Local Gribov-free thresholds and Faddeev–Popov ghost log-determinant sandD4
Λ (ρ) < 1—certified up to ρZ4 ≥ 0.13410 on B
wich: Whenever σB
Z4 and ρFP ≥ 0.15290
FP
D4
on BD4 (a 1.1401× gain in ρ, and 1.8618× in physical field strength FFP
≥ 0.24969 vs.
Λ
0.13410)—the operator −∆B,Dir (U ) is strictly positive definite (zero local Gribov copies)
and its ghost log-determinant satisfies, for every N ≥ 2,


Λ
Λ
30(N 2 − 1) ln 1 − σB
(ρ) ≤ ln det −∆Λ
B,Dir (U ) − ln det −∆B,Dir (I)
(8)

Λ
≤ 30(N 2 − 1) ln 1 + σB
(ρ) .
Proof. Part (1). Diagonalize U = V diag(eiθ1 , . . . , eiθN )V † with θj ∈ (−π, π]. Since ∥U −IN ∥op =
maxj 2 sin(|θj |/2) ≤ ε, every |θj | ≤ θε = 2 arcsin(ε/2). In the orthonormal Frobenius basis
V Ejk V † of MN (C), the superoperator AdU − I is diagonal with eigenvalues ei(θj −θk ) − 1, whose
modulus is 2 sin(|θj − θk |/2). Because su(N ) (and its Hermitian convention isu(N )) is an
AdU -invariant subspace of MN (C), the restricted
operator norm ∥AdU − I∥HS→HS is bounded
√
above by maxj,k 2 sin(|θj − θk |/2). For ε ≤ 2 we have θε√≤ π/2, so |θj − θ√
k |/2 ≤ θε ≤ π/2
and 2 sin(|θj − θk |/2) ≤ 2 sin θε = 4 sin(θε /2) cos(θε /2) = ε 4 − ε2 . For ε > 2, |eiϕ − 1| ≤ 2
trivially. Equality holds for every N ≥ 2 at U = diag(eiθε , e−iθε , 1, . . . , 1) ∈ SU(N ) acting on the
traceless Hermitian generator E12 + E21 ∈ isu(N ) (equivalently i(E12 + E21 ) ∈ su(N )), which
mixes the eigenvalues e±iθε .
Part (2). Pass to the axial tree gauge Ue = IN for e ∈ TB (which conjugates −∆Λ
B,Dir (U )
unitarily). Then δD := DU − DI vanishes identically on all 15 tree edges e ∈ TB , while on every
free edge e ∈ Efree , ∥(δD ω)e ∥F = ∥(AdŨe − I)ωp(e) ∥F ≤ η(min(a(e)ρ, 2))∥ωp(e) ∥F by (3) and (5).
Summing over e ∈ Efree gives
X
∥δD ω∥22 ≤
(WρΛ )vv ∥ωv ∥2F = ⟨ω, (WρΛ ⊗ IN 2 −1 )ω⟩
≤

v∈V ◦
Λ
Λ
σB
(ρ)2 ⟨ω, (L0,Λ ⊗ IN 2 −1 )ω⟩ = σB
(ρ)2 ∥DI ω∥22 ,

Λ (ρ)2 (certified rigorously via interval Cholesky factorization).
because µL0,Λ − WρΛ ⪰ 0 for µ = σB
Λ (ρ)) ∥D ω∥ ≤ ∥(D +δD)ω∥ ≤ (1+σ Λ (ρ))∥D ω∥ ; squaring
By the triangle inequality, (1−σB
+
2
2
2
I
I
I
B
yields (7).
Part (3). By the Courant–Fischer min-max theorem [13], (7) traps each of the 15(N 2 − 1)
Λ
2
Λ
2
eigenvalues λm (−∆Λ
B,Dir (U )) between (1 − σB (ρ)) λm (L0,Λ ⊗ IN 2 −1 ) and (1 + σB (ρ)) λm (L0,Λ ⊗
2
2
IN 2 −1 ). Taking logarithms and summing over all m = 1, . . . , 15(N − 1) gives 2 · 15(N − 1) ln(1 ±
Λ (ρ)), proving (8).
σB

4

Curved-Background Axial Wilson Hessian Coercivity and
Non-Gaussian Remainder Bounds

Fix a curved background U∗ ∈ SU(N )E(B) in axial block gauge (U∗,e = IN on TB ) with plaquette
curvature maxp⊂B ∥U∗,p − IN ∥op ≤ ρ, and perturb the free links via Ue (t) = U∗,e eitg0 Ae for
Hermitian traceless fluctuations Ae ∈ su(N ) (Ae ≡ 0 on TB , t ∈ [0, 1]). The continuum-matched
block Wilson action is
Λ
SB
(U∗ eitg0 A ) :=

cΛ N
g02

X

sp (t),

sp (t) :=

p∈P (B)


1
Re Tr IN − Up (t) ,
N

where cZ4 = 2 and cD4 = 1. Expanding at t = 0 gives
1
Λ
Λ
Λ
Λ
Λ
SB
(U∗ eig0 A ) = SB
(U∗ ) + g0 ⟨∇SB
(U∗ ), A⟩ + ⟨A, HU
A⟩ + R≥3
(U∗ , g0 A),
∗
2
6

(9)


Λ , coercivity
Table 2: Certified 65-digit Loewner Faddeev–Popov perturbation constants σB
Λ )2 , and ghost log-determinant bands |∆ ln det(−∆Λ
2
Λ
floors (1 − σB
B,Dir )| ≤ 30(N − 1)| ln(1 − σB )|
(Theorem 3.1) across N ∈ {2, 3, 4, 6} at ρ ∈ {1/100, 1/20}. Columns marked√“phys” evaluate
BD4 at equal continuum-matched physical field strength Fphys = ρZ4 (ρD4 = 46 ρZ4 ), achieving
> 2× tighter ghost log-determinant control on D4 .

ρ

N

σZhi4

1/100
1/100
1/100
1/100
1/20
1/20
1/20
1/20

2
3
4
6
2
3
4
6

0.07542
0.07542
0.07542
0.07542
0.37653
0.37653
0.37653
0.37653

lo
hi
hi
hi
hi
hi
σD
σD
Coerlo
Z4 CoerD4 ,phys |∆ ln det |Z4 |∆ ln det |D4 |∆ ln det |D4 ,phys
4
4 ,phys

0.06705
0.06705
0.06705
0.06705
0.33438
0.33438
0.33438
0.33438

0.04106
0.04106
0.04106
0.04106
0.20510
0.20510
0.20510
0.20510

0.8548
0.8548
0.8548
0.8548
0.3887
0.3887
0.3887
0.3887

0.9195
0.9195
0.9195
0.9195
0.6318
0.6318
0.6318
0.6318

7.058
18.820
35.287
82.335
42.520
113.386
212.599
496.063

6.246
16.655
31.229
72.866
36.633
97.686
183.162
427.376

3.774
10.062
18.866
44.021
20.658
55.088
103.290
241.010

where H0Λ = cΛ (BΛ⊤ BΛ ) ⊗ IN 2 −1 is the flat-background axial Hessian (BΛ ∈ {−1, 0, 1}|P |×|Efree | is
the plaquette-to-free-edge incidence matrix, which has full column rank because TB is a spanning
tree and every fundamental cycle of BΛ is spanned by internal plaquettes).
For each plaquette p ∈ P (B) of length ℓp (ℓp = 4 on Z4 , ℓp = 3 on D4 ), cyclic invariance
Re Tr(Up ) = Re Tr(Up† ) allows choosing both the starting vertex and traversal orientation
P
(p or p−1 ) of p = (e0 , . . . , eℓp −1 ) to minimize the weighted parallel-transport cost mp r s2r
Qℓp −1 itg0 Ãr
±1 to the left writes U (t) = U
entering (10). Pulling all background matrices U∗,q
p
∗,p
r=0 e
itg
A
r
0
with Ãr = ±AdWr (Aer ) (Ãr = 0 if er ∈ TB ): a forward factor U∗,r e
passes through the
Pℓp −1
±1
±1
suffix product U∗,r+1 · · · U∗,ℓp −1 (transport area sr = q=r+1 a(eq )), whereas a reversed factor
Pℓp −1
†
†
±1
±1
e−itg0 Ar U∗,r
passes through U∗,r
U∗,r+1
· · · U∗,ℓ
(transport area sr = a(er ) + q=r+1
a(eq )).
p −1
Let kp ≤ ℓp be the number of free edges in p and mp ≤ kp the number of free edges in p with
sr > 0. Define the exact diagonal matrices on Efree :
(DτΛ )ee :=

X

4cΛ mp s2r ,

(DZΛ )ee :=

X

cΛ (kp − 1),

p∋e

p∋e, sr >0

Λ
(DNG
)ee :=

X cΛ kp2
p∋e

6

,

(10)

and the generalized Loewner constants (written with H0Λ := cΛ BΛ⊤ BΛ on R|Efree | )
q


Λ −1/2 Λ
cΛ
:=
λmax (H0Λ )−1/2 DτΛ (H0Λ )−1/2 ,
cΛ
DZ (H0Λ )−1/2 ,
τ
Z := λmax (H0 )

Λ −1/2 Λ
ΓΛ
DNG (H0Λ )−1/2 .
NG (0) := 2λmax (H0 )
Theorem 4.1 (Curved-Background Axial Hessian Coercivity and Non-Gaussian Remainder
Dominance). Let N ≥ 2, Λ ∈ {Z4 , √
D4 }, and let U∗ ∈ SU(N )E(B) be any axial-gauge background
with maxp⊂B ∥U∗,p − IN ∥op ≤ ρ ≤ 2.
1. Exact curved-background Loewner Hessian coercivity: Define


p
2
cΛ
ρ2
Λ
Z
µH (ρ) := 1 −
1 − cΛ
ρ 4 − ρ2 .
(11)
τρ +−
2
2
L
Then on Hfree := e∈Efree su(N ), the curved-background axial Wilson Hessian obeys
Λ
Λ
HU
⪰ µΛ
H (ρ) H0 ,
∗

(12)
4

Z
remaining strictly positive definite throughout ρ < ρΛ
H with certified thresholds ρH ≥ 0.01256
D4
D4
and ρH ≥ 0.01344 (1.0703× in ρ, and 1.7478× in physical field strength FH ≥ 0.02196
vs. 0.01256).

7


2. Exact order-≥ 3 non-Gaussian Wilson remainder envelope: For every fluctuation
A ∈ Hfree with Mop (A) := maxe∈Efree ∥Ae ∥op ,
Λ
R≥3
(U∗ , g0 A) ≤ g0 Mop (A)

X cΛ kp2
6

p∈P (B)

X

∥Ae ∥2F

e∈p∩Efree

(13)

1
≤ ΓΛ
(0) g0 Mop (A) ⟨A, H0Λ A⟩.
2 NG
3. Curved-background Balaban small-field Gaussian dominance: Whenever µΛ
H (ρ) >
Λ (0)/µΛ (ρ), every fluctuation A satisfying ΓΛ (ρ) g M (A) ≤ 1
0, setting ΓΛ
(ρ)
:=
Γ
0 op
H
NG
NG
NG
2
obeys
1
Λ
Λ
R≥3
(U∗ , g0 A) ≤ ⟨A, HU
A⟩,
4  ∗

(14)

1
Λ
ig0 A
Λ
Λ
Λ
exp −SB (U∗ e
) + SB (U∗ ) + g0 ⟨∇SB , A⟩ ≤ exp − ⟨A, HU∗ A⟩ .
4
In particular, at equal curved physical background Fphys = 0.005, D4 achieves a 1.354×
higher coercivity factor (µH ≥ 0.7448 vs. 0.5502) and 1.288×–1.346× wider Balaban
D4
coupling thresholds (g0,NG
≥ 9.186 × 10−3 vs. 7.134 × 10−3 for Mop = 1, and 1.397 × 10−3
vs. 1.038 × 10−3 for the Balaban logarithmic cutoff Mop = | ln g0 |).
Qℓp −1 itg0 Ãr
Proof. Part (1). Differentiating Up (t) = U∗,p r=0
e
twice at t = 0 yields Up′′ (0) =
P
P
ℓp −1
−g02 U∗,p (Fp2 + j<k [Ãj , Ãk ]), where Fp := r=0
Ãr is Hermitian and every [Ãj , Ãk ] is skewHermitian. Hence


X
cΛ N ′′
s (0) = cΛ Re Tr(U∗,p Fp2 ) + cΛ Re TrU∗,p
[Ãj , Ãk ] .
g02 p
j<k

√
For the first term, write U∗,p = V diag(eiθm )V † : since |eiθm − 1| ≤ ρ ≤ 2, we have |θm | ≤ π2
and cos θm = 1 − 21 |eiθm − 1|2 ≥ 1 − 12 ρ2 ≥ 0, so Re Tr(U∗,p Fp2 ) ≥ (1 − 12 ρ2 )∥Fp ∥2F with a
P
(0)
non-negative prefactor. Let Fp := r ±Aer be the flat-background curvature; by (3) and (5)
(with η(sr ρ) ≤ 2sr ρ) and Cauchy–Schwarz over the mp nonzero-transport free edges,
!2
∥Fp − Fp(0) ∥2F ≤

X

2sr ρ∥Aer ∥F

≤ 4mp ρ2

sr >0

X

s2r ∥Aer ∥2F .

sr >0

Summing over p with weight cΛ gives
X
2
Λ
cΛ ∥Fp − Fp(0) ∥2F ≤ ρ2 ⟨A, (DτΛ ⊗ IN 2 −1 )A⟩ ≤ (cΛ
τ ρ) ⟨A, H0 A⟩,
p
2
Λ 2
Λ
p cΛ ∥Fp ∥F ≥ (1 − cτ ρ)+ ⟨A, H0 A⟩. For the Zeeman com†
mutator term, only the skew-Hermitian part Sp := 12 (U∗,p − U∗,p
) contributes, with ∥Sp ∥op =
p
1
2
maxm | sin θm | ≤ 2 ρ 4 − ρ . Combining |Tr(Sp [Ãj , Ãk ])| ≤ 2∥Sp ∥op ∥Ãj ∥F ∥Ãk ∥F with the uniP
Pkp 2
versal off-diagonal bound 2 1≤j<k≤kp xj xk ≤ (kp − 1) j=1
xj (machine-verified with zero

whence by the triangle inequality

P

axioms in Core.lean) bounds the Zeeman magnitude by
p
1 p
1
ρ 4 − ρ2 ⟨A, (DZΛ ⊗ IN 2 −1 )A⟩ ≤ cΛ
ρ
4 − ρ2 ⟨A, H0Λ A⟩,
2
2 Z
proving (12).

8


Table 3: Certified 65-digit curved-background axial Wilson Hessian coercivity invariants and
Λ
Balaban small-field Gaussian-dominance thresholds g0,NG
(Theorem 4.1, rows 1–8) on 4D Z4 (Q4 )
vs. D4 (BD4 ). Curved-background
evaluations (rows 5–8) are taken at benchmark Fphys = 0.005
√
6
(ρZ4 = 0.005, ρD4 ,phys = 4 · 0.005).
Quantity (Theorem 4.1)

BD4 (same ρ) BD4 (same Fphys )

BZ4 (Q4 )

hi
Flat Hessian [λlo
min , λmax ]
hi
Transport / Zeeman (chi
τ , cZ )
lo
Curved threshold ρH
lo
Physical threshold FH
lo
Coercivity µH at 0.005
Ratio Γhi
NG (flat / curved)
lo
g0,NG
(Mop = 1, flat / curv.)
lo
g0,NG
(| ln g0 |, flat / curv.)

BD4 /BZ4

[0.51788, 14.95444] [0.27320, 10.39279]
— cZ4 = 2, cD4 = 1
(37.0338, 22.7461) (29.3905, 27.1880)
—
1.260× (cτ )
0.01256
0.01344
—
1.0703×
0.01256
—
0.02196
1.7478×
0.5502
0.5917
0.7448
1.354×
38.5607 / 70.0833 40.5410 / 68.5113 40.5410 / 54.4270
1.288× (curv.)
1.296e−2 / 7.134e−3
1.233e−2 / —
— / 9.186e−3
1.288× (curv.)
2.103e−3 / 1.038e−3
1.981e−3 / —
— / 1.397e−3
1.346× (curv.)

R1
Part (2). By Taylor’s theorem with integral remainder, Rp,≥3 = 12 0 (1 − t)2 s′′′
p (t) dt.
Qkp itg0 Ãr
Differentiating Up (t) = U∗,p r=1 e
(dropping tree edges where Ãr = 0) three times
by the Leibniz rule generates kp3 ordered triples (a, b, c) ∈ {1, . . . , kp }3 , each a product of
three factors g0 Ãa , g0 Ãb , g0 Ãc interleaved with unitary matrices. By the Schatten Hölder
1
inequality (1 = ∞
+ 12 + 12 ) and unitary invariance of ∥ · ∥op , ∥ · ∥F , each triple’s trace has
3
modulus at most g0 ∥Aa ∥op ∥Ab ∥F ∥Ac ∥F . Summing over all (a, b, c) and applying Cauchy–Schwarz
Pkp
Pkp
( b=1
∥Ab ∥F )2 ≤ kp b=1
∥Ab ∥2F yields


|s′′′
p (t)| ≤

kp
g03 X

N

a=1


2
kp
X
g03 kp2
∥Aa ∥op  
∥Ab ∥F  ≤
Mop (A)
N
b=1

X

∥Ae ∥2F .

e∈p∩Efree

R1

2 dt = 1 , multiplying by β = cΛ N (cancelling N identically), and applying
Λ
6
g02
Λ
the Loewner definition of ΓNG (0) proves (13).
Λ | ≤ 1 ΓΛ (ρ) g M (A)⟨A, HΛ A⟩, which is at
Part (3). Combining (12) and (13) gives |R≥3
0 op
U∗
2 NG
Λ A⟩ under the stated hypothesis, proving (14).
most 14 ⟨A, HU
∗

Integrating 12

5

0 (1 − t)

Discussion and Machine-Verified Reproducibility

Theorems 2.1–4.1 demonstrate that the compact b = 2 root-star tiling geometry of 4D D4
(12 of 15 free block sites at graph distance 1 from the Dirichlet root 0, versus only 4 on Q4 )
yields simultaneous, uniform-in-N quantitative advantages across both gauge-fixing (Faddeev–
Popov conditioning and Gribov-free radius) and curved-background fluctuation stability (axial
Hessian coercivity and small-field Gaussian dominance). Notably, while tree-dependent flatbackground constants such as ΓNG (0) vary with the choice of BFS spanning tree TB (giving a
5% flat-background margin in favor of Q4 under the canonical lexicographic tree), the shorter
4
parallel-transport
paths (cD
τ = 29.3905 vs. 37.0338, 1.260× smaller) and smaller triangle area
√
6
4
(AD̃
p = 4 ) preserve much higher Hessian coercivity once background curvature is switched on,
yielding a 1.29×–1.35× curved-background coupling gain at Fphys = 0.005 (and outperforming
Q4 even at equal dimensionless ρ = 0.005).
All 24 rows of Tables 1–3 are certified by the standalone zero-float 65-digit mpmath.iv
script src/certify ym227.py (AST-audited for zero floating-point literals, float() calls, or
numpy imports), which proves every eigenvalue and generalized Loewner upper/lower bound
via rigorous interval Cholesky (Sylvester) SPD certification (with explicit opposite-sign bracket
assertions) and computes exact integer determinants by fraction-free Bareiss elimination. Eight
9


1
|∆ ln det |hi (Fphys = 20
)

BD4 /BZ4 gain

Dashed line: parity (1.0×); all 5 metrics ≥ 1.35×

2.5×
2.11×
1.86×

2.0×

BZ4 (Q4 )

500
1.75×

375
1.35×

1.5×

BD4 (2.06× tighter)
496

1.35×

250

1.0×

113

125

κFP

FFP

FH

µH

241

213
103

42.5
20.7

55

SU(2)

SU(3)

SU(N )

Metric
log

g0,NG

SU(4)

SU(6)

1
(b) Ghost |∆ ln det | at Fphys = 20

(a) Certified BD4 over BZ4 gains

Figure 1: Visual summary of Tables 1–3. (a) Certified BD4 over BZ4 gains across all five
scale-matched stability invariants (under the canonical lexicographic BFS tree): Faddeev–Popov
condition number (2.11×), physical Gribov-free threshold FFP (1.86×), curved-background
Hessian threshold FH (1.75×), coercivity factor µH at Fphys = 0.005 (1.35×), and Balaban
log
logarithmic Gaussian-dominance coupling g0,NG
(1.35×). (b) Ghost log-determinant perturbation
bands across SU(2)–SU(6) at Fphys = 1/20: BD4 tightens the band by 2.06× uniformly in N .
independent pytest checks (tests/test ym227.py) verify the zero-float AST audit, exact
D4 /2D4 coset tiling and closed-form eigenvalues, direct SU(2) and SU(3) 15(N 2 − 1) × 15(N 2 − 1)
covariant Faddeev–Popov matrix checks of (7)–(8), direct SU(2) and SU(3) curved-background
axial Hessian coercivity and non-Gaussian remainder checks of (12)–(13), exact plaquettereversal transport Up−1 (t) = Up (t)† in SU(3), and full 24-row artifact integrity. Five standalone
Nat theorems in lean/Core.lean compile under Lean 4.36.0 (-DwarningAsError=true) with
literally zero axioms: Theorems 1–2 prove the universal List Nat Cauchy–Schwarz and Zeeman
off-diagonal sum bounds, while Theorems 3–5 verify supporting Nat algebraic and integerdeterminant identities (23 45 63 · 24 = 219 34 , 1212 162 = 232 312 , (M − s)(M + s) + s2 = M 2 , and
local non-Gaussian ratio brackets); the matrix-analytic, Lie-group, and Loewner arguments
themselves are proved in the text and verified directly in tests/test ym227.py.

References
[1] Tadeusz Balaban. Propagators and renormalization transformations for lattice gauge
theories. I. Communications in Mathematical Physics, 95(1):17–40, 1984.
[2] Tadeusz Balaban. Averaging operations for lattice gauge theories. Communications in
Mathematical Physics, 98(1):17–51, 1985.
[3] Tadeusz Balaban. Renormalization group approach to lattice gauge field theories. I. generation of effective actions in a small field approximation and a coupling constant renormalization in four dimensions. Communications in Mathematical Physics, 109(2):249–301,
1987.
[4] Tadeusz Balaban. Large field renormalization. II. localization, exponentiation, and bounds
for the R operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
[5] John H. Conway and Neil J. A. Sloane. Sphere Packings, Lattices and Groups. Springer,
New York, 3rd edition, 1999.
[6] Jonathan Dimock. The renormalization group according to Balaban – II. large fields.
Journal of Mathematical Physics, 54(9):092301, 2013.
10


[7] Lluı́s Eriksson. Exact all-SU(N ) axial-gauge blocking and Balaban small-field stability on
four-dimensional D4 vs. Z4 , 2026. AIRR Preprint ARR-2026-6YFZ1AP9SR8HAB2F.
[8] Lluı́s Eriksson. Exact all-SU(N ) Balaban large-field Peierls suppression and four-dimensional
reflection-positivity Chessboard polymer convergence on D4 vs. Z4 , 2026. AIRR Preprint
ARR-2026-65SSZVF5X69H3VM3.
[9] Lluı́s Eriksson. Exact all-SU(N ) Balaban saddle-point covariant Green’s function decay
and block-gauge coercivity on four-dimensional D4 vs. Z4 , 2026. AIRR Preprint ARR-20260BA895MCWC8Y0B2W.
[10] Lluı́s Eriksson. Exact all-SU(N ) scale-matched (b = 2) Balaban polar blocking on fourdimensional D4 vs. Z4 , 2026. AIRR Preprint ARR-2026-4HYBT2R9SQ9AJRYP.
[11] Paul Federbush. A phase cell approach to Yang–Mills theory. III. local stability, modified renormalization group transformation. Communications in Mathematical Physics,
110(2):293–309, 1987.
[12] Vladimir N. Gribov. Quantization of non-Abelian gauge theories. Nuclear Physics B,
139(1–2):1–19, 1978.
[13] Roger A. Horn and Charles R. Johnson. Matrix Analysis. Cambridge University Press,
Cambridge, 2nd edition, 2013.
[14] Daniel Zwanziger. Non-perturbative modification of the Faddeev–Popov formula and
banishment of the naive vacuum. Nuclear Physics B, 209(2):336–348, 1982.

11
