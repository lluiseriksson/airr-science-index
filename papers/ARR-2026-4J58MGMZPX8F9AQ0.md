# Frobenius-Schur RP^2 Selection Rules, Calibration-Dual Wilson Area Laws, Z_2-Parity Glueball Splitting, and Two-Species Kotecky-Preiss Convergence for 4D D_4 Lattice Yang-Mills

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4J58MGMZPX8F9AQ0/](https://airr.science/papers/ARR-2026-4J58MGMZPX8F9AQ0/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4J58MGMZPX8F9AQ0/ARR-2026-4J58MGMZPX8F9AQ0-v1.pdf](https://airr.science/papers/ARR-2026-4J58MGMZPX8F9AQ0/ARR-2026-4J58MGMZPX8F9AQ0-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4J58MGMZPX8F9AQ0` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, D4 root lattice, Frobenius-Schur indicator, RP2 polymer, K24 hosohedron, Wilson area law, Stokes calibration, Kotecky-Preiss cluster expansion, Osterwalder-Schrader mass gap, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 5.31/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264j58mgmzpx8f9aq0.v1](https://n2t.net/ark:/77985/a1arr20264j58mgmzpx8f9aq0.v1)

## How to Cite

> Lluis Eriksson (2026). Frobenius-Schur RP^2 Selection Rules, Calibration-Dual Wilson Area Laws, Z_2-Parity Glueball Splitting, and Two-Species Kotecky-Preiss Convergence for 4D D_4 Lattice Yang-Mills. AIRR.SCIENCE, ARR-2026-4J58MGMZPX8F9AQ0 (v1). https://airr.science/papers/ARR-2026-4J58MGMZPX8F9AQ0/

```bibtex
@article{arr_2026_4j58mgmzpx8f9aq0,
  author  = {Lluis Eriksson},
  title   = {{Frobenius-Schur RP^2 Selection Rules, Calibration-Dual Wilson Area Laws, Z_2-Parity Glueball Splitting, and Two-Species Kotecky-Preiss Convergence for 4D D_4 Lattice Yang-Mills}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4J58MGMZPX8F9AQ0 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4J58MGMZPX8F9AQ0/},
}
```

## Abstract

We establish the exact strong-coupling polymer topology, Wilson area-law geometry, transfer-matrix mass-gap spectrum, and Kotecky-Preiss cluster-expansion convergence domains for all reflection-positive four-dimensional D_4 lattice Yang-Mills actions (pure triangular K_3, pure tetrahedral Petrie P_tet, and Symanzik O(a^2)-improved two-coupling Cure II K_3+P_tet), benchmarked against hypercubic Z^4 Wilson gauge theory. First, the three Petrie 4-cycles on a regular D_4 tetrahedron K_4 form a closed non-orientable discrete real projective plane RP^2 (V=4, E=6, F=3, chi=1) whose exact Haar integral for any compact Lie group G and irrep R equals I_{RP^2}(G,R) = nu_2(R)/d_R^2, where nu_2(R) in {-1,0,+1} is the Frobenius-Schur indicator. Consequently, the leading O(u_tet^3) strong-coupling free-energy coefficient per D_4 site is strictly negative (-48 u_{1/2}^3) for pseudoreal SU(2) fundamental, vanishes identically for all complex SU(N>=3) fundamentals across all R/Rbar orientation mixtures, and is strictly positive (+72 u_3^3, +192 u_8^3) for real representations (SO(3) fundamental, SU(3) adjoint). Second, an exhaustive infinite-D_4 search over the complete radius-2 conflict pool (993 Petrie cycles) allowing arbitrary edge multiplicities >= 2 proves that through any fixed Petrie cycle P_0 there is uniquely 1 closed F=3 surface (RP^2, 24/site, 37 conflicting per P_0) and uniquely 4 closed F=4 surfaces, all 4 being Z-orientable K_{2,4} hosohedral 2-spheres S^2 (72/site, Haar weight +d_R^{-2}); in Cure II, diagonal splitting creates 144/site orientable mixed 3-cell 2-spheres (1 P_tet + 2 K_3, Haar weight +d_R^{-1}). Third, exact oriented and mod-2 unsigned Stokes calibrations combined with a universal (m,n) checkerboard Petrie sheet on (x_0,x_1), explicit 4-side and 4-corner perimeter caps, and a zero-overhead 3-Petrie unit cell on A_2 prove F_min^{(P_tet)}(R x T in A_2) = 3RT identically for all R,T >= 1 and 2RT <= F_min^{(P_tet)}(R x T sq) <= 2RT + 5(R+T) (with finite-size cap F_min(1x1) = 4, 24 caps). Pure K_3 and pure P_tet exhibit exact reciprocal square-vs-A_2 anisotropies (sqrt(3) vs 1/sqrt(3)), and LP calibration duality proves exact leading-order two-plane crystallographic isotropy along ln(1/u_tet) = (2/sqrt(3)) ln(1/u_K). Fourth, first-principles D_4 slab edge budgets yield an even-N vs odd-N mass-gap dichotomy in pure P_tet: for SU(2k), global Z_2 link-flip symmetry superselects odd (L=3) and even (L=4) spatial loops with exact ratio m_odd/m_even -> 3/4, whereas for SU(3) (and odd N, SO(3)) a non-vanishing baryon-vertex amplitude (-1/9) mixes even loops into odd (3,3) tubes, collapsing the ratio to 1. Fifth, a canonical-BFS subtree-generating-function lemma applied to the exact 2x2 Cure II conflict matrix M_conf = [[22,63],[28,83]] yields strict rational Kotecky-Preiss domains certifying unique reflection-positive infinite-volume Gibbs states, strictly positive OS transfer-matrix mass gaps (m_gap >= 2*delta/Delta_t > 0), and strong-coupling Wilson area laws. Verified across 12 standalone Lean 4.36.0 theorems (0 sorry, 0 warnings, standard axioms only), an AST-audited zero-float Python/SymPy suite (10/10 certs, 11/11 pytest), and Mezzadri QR Haar MC. All results hold strictly in the strong-coupling convergent regime; the 4D continuum limit a -> 0 remains open. Code: https://github.com/lluiseriksson/d4-ym-rp2-kotecky-preiss (v1.0.0).

## Full Text

Lluis Eriksson
Independent Researcher, AIRR.SCIENCE
https://airr.science/papers/ARR-2026-4J58MGMZPX8F9AQ0/

December 6, 2026

Abstract
We establish the exact strong-coupling polymer topology, Wilson area-law geometry,
transfer-matrix mass-gap spectrum, and Kotecký–Preiss cluster-expansion convergence domains for all reflection-positive four-dimensional D4 lattice Yang–Mills actions—pure triangular
(K3 ), pure tetrahedral Petrie (Ptet ), and the Symanzik O(a2 )-improved two-coupling Cure II
action (K3 + Ptet )—and benchmark them directly against hypercubic Z4 Wilson gauge theory.
Five exact structural results emerge. First, the three Petrie 4-cycles on a regular D4 tetrahedron
K4 form a closed non-orientable discrete real projective plane RP 2 (V = 4, E = 6, F = 3, χ = 1)
whose exact Haar integral for any compact Lie group G and irreducible representation R
equals IRP 2 (G, R) = ν2 (R)/d2R , where ν2 (R) ∈ {−1, 0, +1} is the Frobenius–Schur indicator.
Consequently, the leading O(u3tet ) strong-coupling free-energy coefficient per D4 site is strictly
negative (−48 u31/2 ) for pseudoreal SU(2) fundamental, vanishes identically for all complex
SU(N ≥ 3) fundamentals (across all R/R̄ orientation mixtures), and is strictly positive (+72 u33 ,
+192 u38 ) for real representations such as SO(3) fundamental and SU(3) adjoint. Second, an exhaustive infinite-D4 search over the complete radius-2 conflict pool (993 Petrie cycles), allowing
arbitrary edge multiplicities ≥ 2, proves that through any fixed Petrie cycle there is uniquely
1 closed F = 3 surface (RP 2 , 24/site, 37 conflicting per P0 ) and uniquely 4 closed F = 4
surfaces, all 4 being Z-orientable K2,4 hosohedral 2-spheres S 2 (72/site, Haar weight +d−2
R );
in Cure II, diagonal splitting creates 144/site orientable mixed 3-cell 2-spheres (1 Ptet + 2 K3 ,
Haar weight +d−1
R ). Third, exact oriented and mod-2 unsigned Stokes calibrations combined
with a universal checkerboard Petrie sheet on (x0 , x1 ), explicit 4-side and 4-corner perimeter
(P )
caps, and a zero-overhead 3-Petrie unit cell on A2 prove Fmintet (R × T in A2 ) = 3RT identi(Ptet )
cally for all R, T ≥ 1 and 2RT ≤ Fmin (R × T sq) ≤ 2RT + 5(R + T ) (with finite-size cap
Fmin (1 × 1)√
= 4). Pure K
√3 and pure Ptet exhibit exact reciprocal square-vs-A2 anisotropies
(σsq /σA2 = 3 versus 1/ 3), and calibration LP duality proves that along the leading-order
ray ln(1/utet ) = √23 ln(1/u△ ), Cure II attains exact leading-order two-plane crystallographic
Cure II
Cure II
isotropy σsq
= σA
= √34a2 ln(1/u△ ) + O(1). Fourth, first-principles D4 slab edge
2
budgets yield a sharp even-N versus odd-N mass-gap dichotomy in pure Ptet : for G = SU(2k),
global Z2 link-flip symmetry Ue 7→ −Ue superselects odd (L = 3) and even (L = 4) spatial
(odd)
(even)
loops, enforcing the exact ratio mgap /mgap → 3/4; for G = SU(3) (and odd N , SO(3)),
a non-vanishing baryon-vertex amplitude (−1/9) mixes even loops into odd (3, 3) tubes,
collapsing the ratio to 1. Fifth, a canonical-BFS subtree-generating-function lemma applied to
63
the exact 2 × 2 Cure II conflict matrix Mconf = ( 22
28 83 ) yields strict rational Kotecký–Preiss
domains certifying unique reflection-positive infinite-volume Gibbs states, exponential correlation decay, strictly positive Osterwalder–Schrader mass gaps, and strong-coupling Wilson
area laws. Verification is cleanly partitioned across 12 standalone Lean 4.36.0 theorems (0
sorry, 0 warnings, standard axioms only), an AST-audited zero-float Python/SymPy suite

1

AIRR.SCIENCE | ARR-2026-4J58MGMZPX8F9AQ0 v1 | 2026-12-06 | CC BY 4.0

Frobenius–Schur RP 2 Selection Rules,
Calibration-Dual Wilson Area Laws, Z2-Parity
Glueball Splitting, and Two-Species Kotecký–Preiss
Convergence for 4D D4 Lattice Yang–Mills


(10/10 certificates, 11/11 pytest), and analytical proofs. All results pertain strictly to the
strong-coupling convergent regime; the 4D continuum limit a → 0 remains open.

Keywords: 4D D4 lattice Yang–Mills; Frobenius–Schur indicator; RP 2 polymer; K2,4 hosohedron;
Wilson area law; Stokes calibration; Kotecký–Preiss cluster expansion; Osterwalder–Schrader
mass gap; Lean 4 formal verification.

1

Introduction

The root lattice D4 = {x ∈ Z4 : 3µ=0 xµ ≡ 0 (mod 2)} is the densest lattice sphere packing in four
dimensions and carries a 1152-element
automorphism group W (F4 ) whose 24 nearest-neighbor root
√
vectors (of Euclidean norm a = 2 in integer coordinates) form an exact fourth-order spherical
design [5]. Because fourth-order isotropy suppresses hypercubic rotational breaking at tree level,
D4 lattice Yang–Mills theory [1, 6] has attracted renewed constructive interest [13, 14, 15].
In a preceding three-paper series on 4D D4 Yang–Mills, we established:
P

1. A Symanzik O(a2 ) dichotomy showing that the single-plaquette triangular action K3 (32
equilateral triangles per site) retains an O(a2 ) Lorentz-violating operator despite W (F4 )
symmetry, whereas non-planar tetrahedral Petrie 4-cycles Ptet (72 per site) shift the Symanzik
anisotropy with opposite sign [13];
2. The Cure II reflection-positive Symanzik-improved action combining K3 and Ptet , together
with exact link-reflection Osterwalder–Schrader positivity (OS-RP) across hyperplanes x0 ∈
Z + 12 [14];
3. Vacuum obstruction and rigidity for negative-weight Petrie couplings, proving exact classical
ground-state stability windows and Coleman–Weinberg one-loop shifts on D4 [15].
While those works govern the classical continuum expansion, weak-coupling Symanzik improvement, and reflection positivity, a complete constructive analysis of D4 lattice Yang–Mills
requires rigorous non-perturbative control of the strong-coupling regime: exact classification of
minimal closed gauge polymers, Wilson loop area laws and crystallographic anisotropy of string
tensions, transfer-matrix glueball mass gaps, and explicit cluster-expansion convergence domains
in the sense of Osterwalder–Seiler [3], Seiler [4], and Kotecký–Preiss [7]. At the same time, recent
Lean 4 formalizations of strong-coupling lattice Yang–Mills on hypercubic Z4 lattices [16, 17, 18]
highlight the value of self-contained, axiom-audited machine-checked certificates for polymer
combinatorics, area laws, and cluster-expansion thresholds.
Main contributions. In this work we solve the strong-coupling constructive geometry of all
three reflection-positive 4D D4 Yang–Mills actions (K3 , Ptet , and two-coupling Cure II) and
benchmark them directly against hypercubic Z4 Wilson theory [1, 6]:
• Frobenius–Schur RP 2 selection rule (Theorem 3.1). On every regular D4 tetrahedron
K4 , the three Petrie 4-cycles form a closed non-orientable discrete real projective plane
RP 2 (χ = 1). By a three-line maximal-tree Haar integration, its exact polymer weight is
IRP 2 (G, R) = ν2 (R)/d2R for every compact group G and irrep R, yielding a representationtheoretic trichotomy: a strictly negative O(u3tet ) free-energy term (−48 u31/2 per site) for SU(2)
fundamental, exact vanishing for all SU(N ≥ 3) fundamentals across every R/R̄ orientation
assignment, and strictly positive O(u3tet ) terms for real representations (SO(3) fundamental,
SU(N ) adjoint).
• Infinite-D4 classification of minimal closed Petrie polymers and Cure II 3-cell
spheres (Theorems 3.3–3.4). Exhausting the complete radius-2 conflict pool (993 Petries)
of a fixed Petrie cycle P0 in infinite D4 over all connected sets with edge multiplicity ≥ 2 (not
2


only Z2 -even sets), we prove that RP 2 is the unique F = 3 polymer through P0 (24/site; 37
conflicting RP 2 tetrahedra per P0 ) and that at F = 4 there are uniquely 4 closed surfaces
through P0 , all 4 being Z-orientable K2,4 hosohedral 2-spheres S 2 (72/site, Haar weight
2
+d−2
R ). In Cure II, 1 Ptet + 2 K3 forms 144/site orientable 3-cell 2-spheres S (Haar weight
−1
22
63
+dR ), and the exact closed link-conflict
matrix is Mconf = ( 28 83 ) with detailed balance
√
105+ 10777
32 · 63 = 72 · 28 = 2016 and λPF =
≈ 104.4062.
2
• Calibration-dual Wilson area laws and two-plane strong-coupling isotropy of
Cure II (Theorems 4.1–4.2). Exact oriented and mod-2 unsigned Stokes calibrations on
the (x0 , x1 ) square plane and A2 hexagonal plane are saturated by two explicit constructions:
(i) a universal checkerboard corrugated Petrie sheet x3 (m, n) = (m + n) mod 2 achieving
bulk density 2/a2 (half the 1 × 1 cap Fmin (1 × 1) = 4) with complete explicit 4-side and
(P )
4-corner perimeter caps proving 2RT ≤ Fmintet (Wsq (R, T )) ≤ 2RT + 5(R + T ) for all R, T ≥ 1,
and (ii) a zero-overhead 3-Petrie A2 unit cell with distinct mod-4 centroids tiling WA2 (R, T )
√
(P )
identically with Fmintet (W
√A2 (R, T )) = 3RT for all R, T ≥ 1. Pure K3 (σsq /σA2 = 3) and
pure Ptet (σsq /σA2 = 1/ 3) have reciprocal square-vs-A2 anisotropies, and LP calibration
duality proves that along ln(1/utet ) = √23 ln(1/u△ ), Cure II achieves exact leading-order
Cure II = σ Cure II = √ 4 ln(1/u ) + O(1).
two-plane crystallographic isotropy σsq
△
A2
3 a2

• Infinite-slab mass gaps and the SU(2k) versus SU(3) parity-splitting dichotomy
(Theorem 5.1). First-principles D4 slab edge budgets (proved directly from the 24 roots in
Lean 4.36.0) establish 2FP ≥ L0 + L1 and FK ≥ L0 + L1 . For G = SU(2k), the exact global
Z2 link-flip symmetry Ue 7→ −Ue ∈ Z(SU(2k)) of pure Ptet splits the physical Hilbert space
(odd)
(even)
H = Heven ⊕ Hodd and enforces the exact mass-gap ratio mgap (Ptet )/mgap (Ptet ) → 3/4.
Conversely, for G = SU(3) (and all odd-N SU(N ) and SO(3)), −1 ∈
/ G and an explicit
baryon-vertex transition amplitude (−1/9) mixes even 4-loops into odd (3, 3) tubes at finite
boundary cost O(u3tet ), collapsing the ratio to 1.
• Canonical-BFS multi-species subtree Kotecký–Preiss theorem (Lemma 6.1 and
Theorem 6.2). We prove a self-contained subtree-generating-function bound over finite
connected vertex subsets with strict rational polynomial certificates (< via ea ≤ (1 − a)−1 ),
establishing strictly positive decay margins δ > 0, unique reflection-positive infinite-volume
Gibbs states, strictly positive OS mass gaps, and strong-coupling Wilson area laws across all
single-coupling actions (including both the uniform nmin = 3 bound valid for all SU(N ) and
an RP 2 -separated SU(N ≥ 3) sharpening) and the two-species Cure II domain.
Scope and boundary of claims. Every analytical, combinatorial, and cluster-expansion result
proved in this paper applies strictly within the strong-coupling convergent regime on the fourdimensional D4 lattice at fixed lattice spacing a > 0. Constructing the interacting four-dimensional
continuum Yang–Mills theory as a → 0 (requiring weak-coupling renormalization-group control of Balaban’s large-field/small-field remainders [8] and Osterwalder–Schrader/Wightman
reconstruction) remains completely open and is not claimed here.

2

Lattice Geometry and Reflection-Positive D4 Actions

Let D4 = {x = (x0 , x1 , x2 , x3 ) ∈ Z4 : x0 + x1 + x2 + x3 ≡ 0 (mod 2)}. The 24 nearest-neighbor
root vectors ΦD4 = {±eµ ± eν : 0 ≤√µ < ν ≤ 3} satisfy ∥r∥22 = 2, so we identify the physical
nearest-neighbor bond length as a = 2 in integer coordinates. The fundamental unit cell of D4
has index 2 in Z4 , hence physical 4-volume Vcell (D4 ) = 2 = 12 a4 (twice the site density of Z4 at
equal bond length a).
Two minimal classes of closed edge loops play central roles on D4 :

3


• Equilateral triangles (K3 ): Unoriented 3-cycles (v0 , v1 , v2 ) whose pairwise differences lie in
ΦD4 . There are 96 triangles incident to the origin, hence 96/3 = 32 triangles per D4 site.
• Tetrahedral Petrie 4-cycles (Ptet ): Non-planar Hamiltonian 4-cycles (v0 , v1 , v2 , v3 ) of
regular D4 tetrahedra K4 (all 42 = 6 pairwise differences lie in ΦD4 , so both perimeter edges
and both diagonals have length a). Each K4 supports exactly 3 distinct Petrie 4-cycles obtained
by omitting one of the 3 pairs of opposite edges. There are 96 regular tetrahedra incident to
the origin (24 per site), supporting 288 Petrie cycles incident to the origin (288/4 = 72 per
site).
For a compact gauge group G (e.g., SU(N ) or SO(3)) with normalized Haar measure dU and
−1 ), the two-coupling Cure II
link variables Ue ∈ G on oriented D4 edges e = (u, v) (Uvu = Uuv
lattice gauge action on a finite volume Λ ⊂ D4 is
SΛ (U ) =

X

s△ (UT ) +

T ∈PK3 (Λ)

stet (UP ),

X

(1)

P ∈PPtet (Λ)

where for Wilson-type real class functions si (U ) = dβFi Re TrF (U ) (i ∈ {△, tet}), the character
expansion of each plaquette Boltzmann weight reads [6]


esi (U ) = c0 (βi ) 1 +


X

dR uR (βi ) χR (U ) ,

uR (βi ) =

R̸=1

1
dR c0 (βi )

Z
G

esi (U ) χR (U ) dU,

(2)

with c0 (βi ) = G esi (U ) dU > 0, dR = χR (1), and uR (βi ) → 0 as βi → 0. As established
in Cycles 2–3 [14, 15], the D4 K3 , Ptet , and Cure II actions all satisfy Osterwalder–Schrader
√
reflection positivity for β△ , βtet ≥ 0 across hyperplanes x0 = 12 + Z with slab thickness ∆t = a/ 2.
R

3

Frobenius–Schur RP 2 Selection Rules and Minimal Closed
Polymers

3.1

The Tetrahedral RP 2 Polymer and Exact Haar Integral

A remarkable topological feature distinguishes the non-planar Ptet action from planar plaquette
actions such as Z4 Wilson and D4 K3 : the minimal closed polymer on Ptet is non-orientable.
Theorem 3.1 (Tetrahedral RP 2 Polymer and Frobenius–Schur Selection Rule). Let ∆ =
{v0 , v1 , v2 , v3 } be any regular tetrahedron K4 in D4 , and let P1 = (v0 , v1 , v2 , v3 ), P2 = (v0 , v1 , v3 , v2 ),
and P3 = (v0 , v2 , v1 , v3 ) be its three Petrie 4-cycles.
(a) Discrete RP 2 topology: The 2-complex ΣRP 2 = {P1 , P2 , P3 } has V = 4 vertices, E = 6
edges, F = 3 faces, Euler characteristic χ = 4 − 6 + 3 = 1, and covers every edge of K4
with unoriented multiplicity exactly 2. Moreover, for all eight sign assignments (s1 , s2 , s3 ) ∈
{−1, +1}3 , ∂(s1 P1 + s2 P2 + s3 P3 ) ̸= 0 in C1 (D4 ; Z); hence ΣRP 2 is Z2 -closed but strictly
non-orientable.
(b) Exact Haar integral: For every compact Lie group G and every irreducible Rrepresentation
R with character χR , dimension dR , and Frobenius–Schur indicator ν2 (R) := G χR (g 2 ) dg ∈
{−1, 0, +1},
IRP 2 (G, R) :=

Z
G6

χR (UP1 ) χR (UP2 ) χR (UP3 )

Y

dUe =

e∈E(K4 )

ν2 (R)
.
d2R

(3)

Furthermore, if R is complex (ν2 (R) = 0, i.e. R ∼
̸ R̄), then for every mixed orientation
=
assignment (R1 , R2 , R3 ) ∈ {R, R̄}3 ,
Z
G6

χR1 (UP1 ) χR2 (UP2 ) χR3 (UP3 )

Y
e∈E(K4 )

4

dUe = 0.


(c) Free-energy trichotomy: Since D4 contains 24 regular tetrahedra per site, the O(u3R )
strong-coupling free-energy contribution per D4 site in pure Ptet is f3 (G, R) = 24 ν2 (R) dR u3R .
In particular:
3
• SU(2) fundamental (ν2 = −1, dR = 2): IRP 2 = −1/4 < 0 and f3 = −48 u1/2
< 0;

• SU(N ≥ 3) fundamental (ν2 = 0, dR = N ): IRP 2 = 0 and f3 ≡ 0 identically;
• SO(3) fundamental (ν2 = +1, dR = 3): IRP 2 = +1/9 and f3 = +72 u33 ;
• SU(3) adjoint (ν2 = +1, dR = 8): IRP 2 = +1/64 and f3 = +192 u38 (which in the
6 ), subleading in β
4
fundamental Wilson action is O(βtet
tet to the O(βtet ) fundamental K2,4
term of Theorem 3.3).
Proof. Part (a) follows from inspecting the three 4-cycles: each edge of K4 is omitted by the
unique Petrie cycle pairing it with its opposite edge, hence appears in the other two. Exhaustive
evaluation over all 23 = 8 sign tuples proves strict non-orientability (verified in Lean 4.36.0 as
rp2_k4_double_cover_and_euler and rp2_k4_non_orientable).
For Part (b), fix a maximal spanning tree of K4 consisting of the three star edges incident to
v0 : by gauge invariance at v1 , v2 , v3 , set U01 = U02 = U03 = 1. Denoting the three remaining link
variables by a = U12 , b = U23 , and c = U31 , the three Petrie holonomies collapse to
UP1 = ab,

UP2 = c−1 b−1 ,

UP3 = a−1 c−1 .

Applying Schur orthogonality G χR (Xg)χR (g −1 Y ) dg = d−1
R χR (XY ) first to a (using χR (ab) =
χR (ba)) and then to b (using χR (c−1 b−1 ) = χR (b−1 c−1 )) yields
R

IRP 2 (G, R) =
=

Z
G3

1
dR

χR (ba) χR (a−1 c−1 ) χR (b−1 c−1 ) da db dc
Z
G2

χR (c−1 b) χR (b−1 c−1 ) db dc =

1
d2R

Z
G

χR (c−2 ) dc =

ν2 (R)
,
d2R

where the last step substitutes g = c−1 (Haar invariance under inversion) and invokes the
Frobenius–Schur theorem [10], matching the general Migdal–Witten non-orientable surface formula
ν2 (R)2−χ dχ−F
[2, 9].
R
For any mixed orientation assignment (R1 , R2 , R3 ) ∈ {R, R̄}3 when R ̸∼
= R̄, encode Rk = R by
−1
sk = +1 and Rk = R̄ by sk = −1 (using χR̄ (U ) = χR (U )). By Part (a), ∂(s1 P1 +s2 P2 +s3 P3 ) ̸=
0, so there exists at least one edge e ∈ E(K4 ) traversed twice with the same orientation (i.e.
contributing Ue ⊗ Ue in R ⊗ R or Ue−1 ⊗ Ue−1 in R̄ ⊗ R̄). Because R ∼
̸ R̄, the trivial representation
=
does not occur in R ⊗R or R̄ ⊗ R̄, so integrating over Ue yields 0 identically by Schur orthogonality.
In Part (c), each self-conjugate irrep (ν2 ̸= 0) appears once in (2) with weight dR uR , so 24
tetrahedra per site contribute 24 d3R u3R · (ν2 (R)/d2R ) = 24 ν2 (R) dR u3R to the free energy per site.
β
For the SU(3) Wilson action, u3 (β) = 18
+ O(β 2 ) while u8 (β) = O(β 2 ), so 192 u38 = O(β 6 ) is
subleading to the O(β 4 ) fundamental K2,4 term below.
Remark 3.2 (Physical significance and independent Monte Carlo cross-check). In planar Wilson
actions (Z4 and D4 K3 ), every minimal closed surface is an orientable 2-sphere (χ = 2), so
leading strong-coupling free-energy coefficients are universally positive. The strictly negative
leading O(u31/2 ) contribution −48 u31/2 for SU(2) in D4 Ptet is a direct non-perturbative signature
of the pseudoreal Frobenius–Schur sign ν2 ( 12 ) = −1 on discrete RP 2 polymers. Independent
Haar Monte Carlo evaluation using exact QR sampling [12] (1.2 × 105 samples, archived in
src/verify_haar_mc.py) confirms IRP 2 = −0.2481(30) for SU(2) fundamental, −0.0010(29) for
SU(3) fundamental, and +0.0162(31) for SU(3) adjoint (exact: −0.25, 0, +0.015625).

5


3.2

Infinite-D4 Classification of F = 3, 4 Closed Petrie Surfaces and Cure II
Mixed Spheres

To determine the next-to-leading SU(2) polymer and the leading fundamental SU(N ≥ 3) polymer
in pure Ptet , we classify all gauge-invariant closed Petrie sets (every edge covered with multiplicity
≥ 2) of size F ≤ 4 on the entire infinite 4D D4 lattice.
Theorem 3.3 (Infinite-D4 Classification of Minimal Closed Petrie Polymers). Fix any Petrie
4-cycle P0 in the infinite lattice D4 . Let Σ be any connected set of F ≤ 4 distinct Petrie 4-cycles
containing P0 in which every edge has multiplicity ≥ 2 (allowing odd multiplicities such as 3 in
SU(3)). Then every face of Σ lies inside the edge-conflict radius-2 pool of P0 (of size 993, with
closed radius-1 neighborhood of size 83), and exhaustive enumeration proves:
(a) At F = 3, there is uniquely 1 such set containing P0 (the tetrahedral RP 2 of Theorem 3.1,
density 24/site) and 0 Z-orientable surfaces. Moreover, exactly 37 distinct RP 2 tetrahedra
share at least one edge with P0 .
(b) At F = 4, there are uniquely 4 such sets containing P0 . All 4 are edge-simple (every edge has
multiplicity exactly 2), Z-orientable K2,4 hosohedral 2-spheres S 2 with V = 6, E = 8, F = 4,
χ = 2, vertex degree profile {4 : 2, 2 : 4}, and density 72 · 4/4 = 72 per D4 site.
(c) An explicit K2,4 hosohedron in D4 has poles N = (0, 0, 0, 0), S = (1, 1, 0, 0) (a D4 root
diagonal) and equator q0 = (1, 0, 1, 0), q1 = (0, 1, 1, 0), q2 = (0, 1, 0, 1), q3 = (1, 0, 0, 1), with
four oriented Petrie faces (N, qk , S, qk+1 ) (k ∈ Z4 ). Its exact Haar integral is IK2,4 (G, R) =
4
+d−2
R for every compact G and irrep R, contributing +288 u1/2 per site for SU(2) and
+144 N 2 u4F per site (+1296 u43 for SU(3), including the factor 2 for F ⊕ F̄ ) as the leading
fundamental strong-coupling free-energy term for SU(N ≥ 3).
Proof. Two distinct Petrie 4-cycles on D4 share at most 2 edges (exact overlap profile {4 : 1, 2 :
10, 1 : 72} certified in CERT-03). Therefore, in the edge-conflict graph of Σ, no face P ∈ Σ can have
degree 1: a leaf sharing edges with only one neighbor Q ∈ Σ would leave at least 2 of its 4 edges
at multiplicity 1, contradicting edge multiplicity ≥ 2. Every connected graph on F ≤ 4 vertices
with minimum degree ≥ 2 is 2-edge-connected (a cycle C3 , C4 , or supergraph thereof), hence has
diameter at most ⌊F/2⌋ ≤ 2, so every face of Σ lies in the edge-conflict radius-2 pool of P0 (size
993). Exact depth-first search over all edge-multiplicity-≥ 2 sets in CERT-02 establishes uniqueness
at F = 3 (1 surface; 37 conflicting RP 2 tetrahedra) and F = 4 (4 surfaces, all isomorphic to
K2,4 ). The explicit coordinates, D4 -root validity, Z-boundary cancellation on all 8 edges, and
χ = 6 − 8 + 4 = 2 are machine-verified in Lean 4.36.0 (hosohedron_k24_orientable_sphere).
Fixing a 5-edge spanning tree on K2,4 leaves 3 independent loops (g1 , g2 , g3 ) with holonomies
−2
g1 , g1−1 g2 , g2−1 g3 , g3−1 ; three Schur convolutions yield d−3
R χR (1) = dR .
Theorem 3.4 (Cure II Mixed 3-Cell 2-Spheres and Exact 2 × 2 Conflict Geometry). In the
two-coupling Cure II action (K3 + Ptet ) on infinite D4 :
(a) Every Petrie 4-cycle P = (v0 , v1 , v2 , v3 ) admits exactly 2 diagonal decompositions into two
K3 triangles (across (v0 , v2 ) or (v1 , v3 )), forming 2 orientable 3-cell 2-spheres S 2 (V =
4, E = 5, F = 3, χ = 2, density 72 × 2 = 144 per D4 site). Its exact Haar integral is
2
I1P +2K (G, R) = +d−1
R , contributing +576 utet u△ per site for self-conjugate SU(2) fundamental
2
2
and +288 N utet u△ per site for complex SU(N ≥ 3) fundamentals (+2592 utet u2△ for SU(3),
including the factor 2 for F ⊕ F̄ ).
(b) The exact closed link-conflict matrix Mconf (counting plaquettes sharing at least one edge,
including self) between species 1 = K3 (32/site) and 2 = Ptet (72/site) is
!

Mconf =
6

22 63
,
28 83

(4)


(b) Frobenius–Schur ℝP 2 Trichotomy in Ptet

Exact Haar integral I(Σ, R) = ν2(R) 2 − χ dR

χ−F

SU(2) fund (ν2 = −1)

1
2

SU(3) fund (ν2 = 0)
SO(3) fund (ν2 = +1)

0.4
1
4

1
4

0.2

0
0.0

−0.2
− 14
ℝP 2 (3 Ptet)
χ = 1, non-orient.

K2, 4 S 2 (4 Ptet)
χ = 2, orient.

3
O(utet
) free-energy coeff. per D4 site (24 ν2dR)

(a) Exact Minimal-Polymer Haar Weights on D4
0.6

+192

200

150

100

+72

50
0 (exact
selection rule)

0

−50

-48
SU(2) fund
(ν2 = −1, d = 2)

K4 S 2 (4 K3) Cure II S 2 (1P + 2K)
χ = 2, orient.
χ = 2, orient.

SU(N ≥ 3) fund
(ν2 = 0)

SO(3) fund
(ν2 = +1, d = 3)

SU(3) adj
(ν2 = +1, d = 8)

Figure 1: (a) Exact minimal-polymer Haar integrals I(Σ, R) = ν2 (R)2−χ dχ−F
across the four
R
minimal D4 closed surfaces for SU(2) fundamental (ν2 = −1), SU(3) fundamental (ν2 = 0), and
SO(3) fundamental (ν2 = +1). (b) Exact O(u3tet ) strong-coupling free-energy coefficients per D4
site (24 ν2 dR ), illustrating the Frobenius–Schur RP 2 trichotomy.
Table 1: Exact leading strong-coupling free-energy contributions per lattice site (Vcell (Z4 ) = a4 ,
Vcell (D4 ) = 12 a4 ) across all four reflection-positive 4D actions for SU(2) and SU(3) fundamental
representations.
Action

Minimal polymer Σ

(V, E, F, χ)

Density/site

Z Wilson
D4 K3
D4 Ptet
D4 Ptet
D4 Cure II

3-cube S
K4 tet S 2
K4 RP 2 (non-orient.)
K2,4 hosohedron S 2
Mixed 1 Ptet + 2 K3 S 2

(8, 12, 6, 2)
(4, 6, 4, 2)
(4, 6, 3, 1)
(6, 8, 4, 2)
(4, 5, 3, 2)

4
24
24
72
144

4

2

Order

SU(2) coeff.

SU(3) coeff.

6

+16
+96
−48
+288
+576

+72
+432
0 (exact)
+1296
+2592

u
u4△
u3tet
u4tet
utet u2△

with exact edge-overlap profiles K3 –K3 : {3 : 1, 1 : 21}, K3 –Ptet : {2 : 9, 1 : 54}, Ptet –K3 :
{2 : 4, 1 : 24}, and Ptet –Ptet : {4 : 1, 2 : 10, 1 : 72}. It satisfies exact detailed balance 32 ·
63 = 72 · 28√ = 2016, tr(Mconf ) = 105, det(Mconf ) = 62, and Perron–Frobenius eigenvalue
λPF = 105+ 2 10777 ∈ (104, 105) (≈ 104.4062).
Proof. The explicit mixed 2-sphere P = (v0 , v1 , v2 , v3 ) plus T1 = (v0 , v2 , v1 ) and T2 = (v0 , v3 , v2 )
is verified in Lean 4.36.0 (cureII_mixed_s2_orientable_sphere), and fixing a 3-edge spanning
−1
tree leaves 2 independent loops with holonomies g1 g2 , g1−1 , g2−1 , giving d−2
R χR (1) = dR . The
exact overlap counts and detailed balance are certified in CERT-03, and the algebraic spectral
invariants are verified in Lean 4.36.0 (d4_cureII_conflict_matrix_spectral_bounds).
Table 1 summarizes the exact leading strong-coupling free-energy terms across all four
reflection-positive 4D actions as certified in CERT-10.

4

Calibration-Dual Area Laws and Two-Plane Isotropy

Consider two canonical planar families of Wilson loops in D4 :
1. Square (x0 , x1 ) loops Wsq (R, T ): √
Generated by the orthogonal D4 root vectors u = (1, 1, 0, 0)
and v = (1, −1, 0, 0) of length a = 2, enclosing physical area RT a2 .
2. Hexagonal A2 rhombus loops WA2 (R, T ): Generated by e1 = (1, 1, 0, 0) and e2√= (0, 1, 1, 0)
(e1 · e2 = 1, angle 60◦ ), enclosing 2RT equilateral K3 triangles of physical area 23 RT a2 .
7


Theorem 4.1 (Oriented and Mod-2 Stokes Calibrations, Checkerboard Sheet, and Zero-Overhead
A2 Tiling). For any spanning surface Σ of FK triangles and FP Petrie 4-cycles—whether an
oriented integral 2-chain (relevant to SU(N ≥ 3)) or a non-orientable Z2 2-chain (relevant to
SU(2)):
(a) Exact oriented and mod-2 Stokes calibrations: Projecting all 96 K3 and 288 Ptet
plaquettes at the origin onto the (x0 , x1 ) plane yields exact signed area values {0, 14 }a2 for
K3 and {0, 41 , 12 }a2 for Ptet ; projecting onto the A2 plane (in units of one K3 triangle of area
√

3 2
1
2
4 a ) yields { 3 , 1} for K3 and {0, 3 } for Ptet .

Moreover, for every one of the 288 Petrie
4-cycles, the minimum unsigned projected area across its two diagonal K3 triangulations obeys
the exact same maxima (≤ 12 a2 on (x0 , x1 ) and ≤ 23 on A2 ). Consequently, both oriented
Z-chains and non-orientable Z2 -chains spanning Wsq (R, T ) or WA2 (R, T ) obey
1
1
FK + FP ≥ RT
4
2

on Wsq (R, T ),

2
FK + FP ≥ 2RT
3

on WA2 (R, T ).

(5)

(K )

(b) Pure K3 saturation: Fmin3 (Wsq (R, T )) = 4RT (saturated by 4 orthogonal square pyramids
(K )
per unit square) and Fmin3 (WA2 (R, T )) = 2RT (flat triangular tiling) identically for all
R, T ≥ 1.
(c) Universal checkerboard Ptet sheet and complete perimeter capping on (x0 , x1 ):
Lifting every integer unit square [m, m + 1] × [n, n + 1] ⊂ Z2 to the 3D slice x2 = 0 with
checkerboard height x3 (m, n) = (m + n) mod 2 ∈ {0, 1} defines a valid D4 Petrie 4-cycle for
every (m, n) ∈ Z2 , with exact (0, 1)-bivector 2B01 = 2 (physical area 12 a2 ). For every R, T ≥ 1,
the 2RT bulk checkerboard Petries filling the R × T diamond leave a boundary difference
∂Wsq (R, T ) − ∂Sbulk (R, T ) that decomposes identically into a cyclic chain of 2(R + T ) valid
K3 sawtooth triangles along the four sides (T on +v, R on +u, T on −v, R on −u). Pairing
this even-length cycle consecutively into R + T adjacent pairs yields only eight translation
classes (four straight pairs AA,BB,CC,DD capped by 5 Petries each, and four corner pairs
AB,BC,CD,DA capped by 2, 3, 4, 3 Petries respectively), proving
(P

)

2RT ≤ Fmintet (Wsq (R, T )) ≤ 2RT + 5(R + T )
(P

(∀ R, T ≥ 1),

(6)

)

and hence limR,T →∞ Fmintet (Wsq (R, T ))/(RT ) = 2 despite the finite-size 1 × 1 cap obstruction
(P )
Fmintet (Wsq (1, 1)) = 4 (24 distinct orientable caps; 0 at sizes 2, 3).
(d) Zero-overhead 3-Petrie A2 tiling: Define the three explicit D4 Petrie 4-cycles using a1 =
(0, 1, 1, 0), a2 = (0, 2, 0, 0), a3 = (1, 1, 0, 0), a4 = (1, 2, 1, 0), a5 = (0, 0, 0, 0), a6 = (0, 1, 0, 1):
Pa1 = (a1 , a2 , a3 , a4 ),

Pa2 = (a3 , a6 , a1 , a5 ),

Pa3 = (a3 , a2 , a1 , a6 ).

(7)

Their vertex-sum centroids modulo 4 are pairwise distinct ((2, 2, 2, 0), (1, 3, 1, 1), (1, 1, 1, 1)
(mod 4)), ensuring all 3RT translates by r e1 + t e2 are pairwise distinct. Their signed
boundary cancels all 4 internal edges identically and equals the canonical planar 60◦ A2
rhombus loop (a5 , a3 , a4 , a1 ) with zero leftover edges, proving
(P

)

Fmintet (WA2 (R, T )) = 3RT

identically for all R, T ≥ 1.

(8)

Proof. Part (a): For oriented Z-chains, (5) follows from discrete Stokes’ theorem applied to
the maximum signed projections verified in CERT-04. For non-orientable Z2 -chains (where a
non-planar Petrie can project as a self-intersecting bowtie with B = 0), replace each Petrie in
Σ by whichever of its two diagonal K3 triangulations minimizes the sum of unsigned projected
areas; the resulting Z2 2-cycle of triangles projects onto the planar domain bounded by W with
mod-2 degree 1 at almost every interior point, so the sum of unsigned projected areas is at least
8


Area(W ). Because CERT-04 certifies that every one of the 288 Petries has minimal unsigned
triangulation area ≤ 12 a2 on (x0 , x1 ) and ≤ 23 on A2 , (5) holds identically for Z2 -chains as well.
In Part (c), the universal validity and exact area 2B01 = 2 of the checkerboard cell for
all (m, n) ∈ Z2 is proved algebraically in Lean 4.36.0 (checkerboard_petrie_cell_valid_and_
calibrating), all four corner caps (AB, BC, CD, DA) are verified in Lean 4.36.0 (square_boundary_
corner_caps_verified), and the exact 4-side triangle decomposition, all eight explicit Z-oriented
perimeter caps (≤ 5 Petries each), and the 1 × 1 cap counts (0, 0, 24 at F = 2, 3, 4) are certified
in CERT-05. Part (d) (including distinct mod-4 centroids) is verified identically in Lean 4.36.0
(a2_three_petrie_exact_rhombus_tiling) and across R×T patches up to 4×4 in CERT-06.
Theorem 4.2 (Reciprocal Anisotropy and Cure II Two-Plane Strong-Coupling Isotropy). Let
cK := ln(1/u△ ) > 0 and cP := ln(1/utet ) > 0 denote the leading strong-coupling plaquette
log-weights in Cure II as β△ , βtet → 0. For every mixed spanning surface (Z- or Z2 -chain) of FK
triangles and FP Petries, linear-programming duality of (5) proves
cK FK + cP FP ≥ min(4cK , 2cP ) RT

on Wsq ,

cK FK + cP FP ≥ min(2cK , 3cP ) RT

on WA2 .

(9)

Consequently, no mixed surface improves upon the pure extremes, and the exact asymptotic
(β△ , βtet → 0) strong-coupling string tensions are
Cure II
σsq
=

1
min(4cK , 2cP ) + O(1),
a2

Cure II
σA
=√
2


3 
4
min
c
,
cP + O(1).
K
2
3 a2

(10)

In particular:
√
(K )
(K )
(a) Pure K3 (cP → ∞) has square-vs-A2 anisotropy σsq 3 /σA2 3 = 3, whereas pure Ptet
√
(P )
(P )
(cK → ∞) has the exact reciprocal anisotropy σsq tet /σA2tet = 1/ 3.
√
2/ 3

(b) Along the leading-order duality ray cP = √23 cK (equivalently utet = u△ ), the opposite anisotropies cancel identically, yielding exact leading-order two-plane crystallographic
isotropy:
4
Cure II
Cure II
(11)
σsq
= σA
= √ 2 ln(1/u△ ) + O(1).
2
3a
Proof. Multiplying the cleared integer forms 4A ≤ FK + 2FP and 3B ≤ 3FK + 2FP by the minimizing dual variable immediately yields (9) (formalized over N in Lean 4.36.0 as stokes_cureII_
calibration_duality; by homogeneity it extends immediately to R≥0 ). Combining (9) with
the constructive upper bounds of Theorem 4.1(b)–(d) yields (10); substituting cP = √23 cK gives
√
√
√
√
min(4, 4/ 3) = 4/ 3 on (x0 , x1 ) and √43 min(1, 3) = 4/ 3 on A2 (CERT-07).
Remark 4.3 (Two-plane vs. full SO(4) isotropy and finite-β entropy shift). Theorem 4.2(b)
establishes exact leading-order equality between the two principal crystallographic 2-planes
((x0 , x1 ) and A2 ), not full SO(4) rotational isotropy across all planes in the Grassmannian Gr(2, 4)
(which is impossible at leading strong-coupling order for any finite-range piecewise-linear lattice
Wulff norm). Moreover, at finite β△ , βtet > 0, the subleading O(1) surface-entropy terms differ
between the rigid flat K3 sheet on A2 and the corrugated checkerboard Ptet sheet on (x0 , x1 ),
shifting the exact finite-β two-plane isotropy locus at O(1) in cP − √23 cK . Nevertheless, Cure II
2
simultaneously
√ eliminates the O(a ) rotational Symanzik operator at weak coupling [14] and
cancels the 3 square-vs-A2 anisotropy at strong coupling via reciprocal Stokes duality.

9


(b) Infinite-Slab Glueball Gaps & ℤ2-Parity Splitting

(a) Calibration Duality & Cure II Strong-Coupling Isotropy
Pure K3 on (x0, x1): 4

6√ 2 ≈ 8.49

Pure K3 on A2: 4/√ 3

Asymptotic mass gap a mgap/ln(1/u)

Normalized string tension a 2σ/ln(1/u △ )

5

Pure Ptet on (x0, x1): 2r
Pure Ptet on A2: 2√ 3 r

4

Cure II σsqa 2/cK = min(4, 2r)
Cure II σA2 a 2/cK = min(4/√ 3 , 2√ 3 r)

3

2
Exact isotropy point
r * = 2/√ 3 ≈ 1.155
σsq = σA2 = 4 2 cK

1

√

3a

8

Universal ratio
modd/meven = 3/4
4√ 2 ≈ 5.66

6

4

3√ 2 ≈ 4.24

4

2

0
0.25

0.50

0.75

1.00

1.25

1.50

1.75

2.00

2.25

2.50

Strong-coupling log-ratio r = ln(1/utet)/ln(1/u △ )

ℤ 4 Wilson
(F = 4, Δt = a)

D4 K3
(F = 6, Δt = a )
√

2

D4 Ptet even
(F = 4, (4, 4))

D4 Ptet odd
(F = 3, (3, 3))

Figure 2: (a) Exact strong-coupling string tensions a2 σ/ ln(1/u△ ) on the (x0 , x1 ) square and A2
hexagonal planes versus
√ r = ln(1/utet )/ ln(1/u△ ), highlighting the Cure II two-plane isotropy
∗
intersection at r = 2/ 3. (b) Exact infinite-slab glueball mass-gap coefficients a mgap / ln(1/u)
across 4D OS-RP actions, showing the SU(2k) 3/4 parity splitting versus SU(3) baryon-vertex
mixing (ratio 1).

5

Infinite-Slab Mass Gaps and the SU(2k) vs. SU(3) Dichotomy

∼ A3 (the 3D
In Euclidean time x0 ∈ Z, consecutive spatial slices Σt = {x ∈ D4 : x0 =√t} =
face-centered cubic lattice) are separated by physical thickness ∆t = 1 = a/ 2. Because every
D4 root vector satisfies |∆x0 | ≤ 1, every K3 and Ptet plaquette lies entirely inside a single unit
slab St = {t ≤ x0 ≤ t + 1}. Consequently, any connected strong-coupling diagram contributing
to the connected two-point function ⟨O0 (Σ0 ) OT (ΣT )⟩c of spatial Wilson-loop operators must
intersect every intermediate slab S0 , . . . , ST −1 in a gauge-invariant bridging sub-configuration
whose spatial boundary loops Ct ⊂ Σt and Ct+1 ⊂ Σt+1 are non-empty (no single link can carry
a non-trivial irrep across a slab by gauge invariance).
Theorem 5.1 (Infinite-Slab Mass Gaps and SU(2k) vs. SU(3) Parity-Splitting Dichotomy).
Consider the infinite 4D D4 unit time slab S0 = {x ∈ D4 : 0 ≤ x0 ≤ 1}.
(a) Exact bridging-plaquette edge budgets: Among all 288 Petrie cycles incident to the
origin, exactly 156 lie in the upper slab S0 and 132 lie strictly in the lower slab S−1 =
{−1 ≤ x0 ≤ 0} (excluding the 24 purely spatial x0 = 0 Petries shared by both slabs). Writing
(sorted x0 , nbot , ntop , ntime ), the exact origin-incident S0 distribution (and per-site S0
density obtained by dividing by the number of x0 = 0 vertices, totaling 72/site) is:
((0, 0, 0, 0), 4, 0, 0) : 24 (6/site),

((0, 0, 0, 1), 2, 0, 2) : 72 (24/site),

((0, 0, 1, 1), 0, 0, 4) : 12 (6/site),

((0, 0, 1, 1), 1, 1, 2) : 24 (12/site),

((0, 1, 1, 1), 0, 2, 2) : 24 (24/site).
Hence every bridging Petrie (ntime > 0) obeys nbot + ntop ≤ 2, while every bridging K3
triangle obeys nbot + ntop = 1.
(b) Universal infinite-slab lower bounds: Any slab tube of FK bridging triangles (or FP
∼ A3
bridging Petries) covering spatial boundary loops of total lengths L0 , L1 in Σ0 , Σ1 =
satisfies
FK ≥ L0 + L1 ,
2FP ≥ L0 + L1 .
(12)
Since A3 has girth 3 (shortest odd simple loop = K3 ) and minimal even simple loop length
4, we obtain across every slab on infinite D4 : FK ≥ 6 for K3 (saturated by the 6-triangle
10


octahedron belt), FP ≥ 3 for (3, 3) tubes (saturated by 24 orientable tubes per 16-cell; 0 at
FP = 2), and FP ≥ 4 for (4, 4) tubes (saturated by 9 orientable tubes per 16-cell, alongside 72
(3, 3) tubes).
(c) Even-N vs. odd-N mass-gap splitting dichotomy in pure Ptet :
• Case 1 (G = SU(2k), e.g. SU(2)): Because −1 ∈ Z(SU(2k)) and every Petrie cycle has 4
(even) edges, the global link-flip transformation Ue 7→ −Ue is an exact non-perturbative
Z2 symmetry of pure Ptet at all βtet . It assigns charge (−1)|C| to any fundamental
Wilson loop C, splitting the physical Hilbert space into orthogonal superselection sectors
H = Heven ⊕ Hodd . Consequently, odd-length and even-length fundamental loops cannot
mix, giving
√
6 2
(K3 )
mgap =
ln(1/u△ ) + O(1),
a
√
√
4 2
3 2
(even)
(odd)
ln(1/utet ) + O(1),
mgap (Ptet ) =
ln(1/utet ) + O(1), (13)
mgap (Ptet ) =
a
a
and the exact strong-coupling Z2 -parity glueball ratio for all even N = 2k:
(odd)

lim

mgap (Ptet )

βtet →0 m(even) (P )
gap
tet

=

3
4

(G = SU(2k) fundamental).

(14)

/ G, so link-flip parity is absent
• Case 2 (G = SU(3), odd-N SU(N ), and SO(3)): Here −1 ∈
and multiplicity-3 baryon vertices (3⊗3 ⊃ 1) mix even and odd spatial loops. Explicitly, on
a regular tetrahedron K4 = {v0 , v1 , v2 , v3 } with spatial triangle T0 = (v0 , v1 , v2 ), the exact
Haar integral
Z
SU(3)6

=

χ3 (UT0 ) χ3 (UP1 ) χ3 (UP2 ) χ3̄ (UP3 )

Y

dUe

e∈E(K4 )

1
9

Z
SU(3)

χ3 (a) χ3 (a2 ) da = −

1
̸= 0
9

(15)

converts any spatial 4-loop C0 possessing a root-length diagonal (such as a spatial A2
rhombus or spatial Petrie cycle, split diagonally into T0 + T0′ ; planar 1 × 1 square loops mix
after an additional O(1) Petrie capping step) into the odd triangle T0 at T -independent
boundary cost O(u3tet ), which then propagates across T slabs via the minimal (3, 3) tube
at cost u3T
tet . Hence for SU(3) (and similarly for odd-N√ SU(N ) and SO(3)), even and odd
fundamental loops share the same leading mass gap 3 a 2 ln(1/utet ) + O(1) (ratio = 1).
Proof. Part (a) is derived directly from the 24 D4 root vectors inside Lean 4.36.0 (d4_slab_
bridging_edge_budgets_from_roots) and cross-checked in CERT-08. Part (b) follows from (12)
(d4_slab_universal_mass_gap_bounds) together with the exact 16-cell tube counts in CERT-08.
In Part (c), for Case 1, Ue 7→ −Ue leaves UP invariant on every 4-edge Petrie while multiplying
TrF (UC ) by (−1)|C| , strictly forbidding odd–even mixing at any order in βtet ; combining this
with (12) across each of the T slabs proves (13)–(14). For Case 2, in the maximal-tree gauge
U01 = U02 = U03 = 1 of Theorem 3.1(b), UT0 = a, UP1 = ab, UP2 = c−1 b−1 , and UP−1
= ca;
3
R
integrating b and c via Schur orthogonality yields 19 SU(3) χ3 (a)χ3 (a2 ) da. Since χ3 (a2 ) =
χ6 (a)−χ3̄ (a) on SU(3), orthogonality of characters gives − 91 (confirmed numerically at −0.1125(26)
in src/verify_haar_mc.py).
For general odd N = 2k+1 ≥ 5, the exact integer boundary identity

∂ k(P1 +P2 −P3 ) = 2k ∂T0 = (N −1) ∂T0 ≡ −∂T0 (mod N ) couples T0 to a multiplicity-N baryon
3(N −1)/2

vertex at T -independent boundary cost O(utet
yields the identical non-vanishing integral −1/9.

11

); for SO(3), χ3 (a2 ) = χ5 (a) − χ3 (a) + χ1 (a)


6

Two-Species Kotecký–Preiss Convergence and Certified OS
Mass Gap

sp (Up ) dU via (2) and decomposing each non-trivial plaquette set into
Expanding ZΛ =
pe
link-connected polymers γ yields the standard polymer gas representation

RQ

m
Y
X
ZΛ
Q
z(γa ),
=
p c0 (βp )
Γ={γ ,...,γ } a=1
m

1

γa ̸∼γb

where γa ∼ γb iff they share at least one lattice link. By gauge invariance and Theorems 3.1–
3.4, the minimum polymer size nmin is 6 (Z4 Wilson), 4 (D4 K3 ), 3 (D4 Ptet uniformly for all
SU(N ≥ 2), because the real adjoint representation ν2 (adj) = +1 gives z(RP 2 ) ̸= 0 even for
N ≥ 3!), and 3 (D4 Cure II for all SU(N ≥ 2) via 1 Ptet + 2 K3 ). Since |χR (U )| ≤ dR pointwise on
G, every polymer γ containing nK triangles and nP Petries obeys the rigorous pointwise bound
|z(γ)| ≤ ρnKK ρnPP ,

ρi (βi ) :=

X

d2R |uR (βi )|

(i ∈ {K, P }).

(16)

R̸=1

For SU(N ≥ 3) in pure Ptet , Theorem 3.1(b) additionally shows that the unique F = 3 polymer
RP 2 receives contributions only from self-conjugate irreps (ν2 (R) ̸= 0): indeed, integrating over
the four perimeter edges (0, 1), (2, 3), (1, 2), (3, 0) of K4 (each shared by exactly two of {P1 , P2 , P3 })
forces any non-vanishing representation triple (R1 , R2 , R3 ) on RP 2 to satisfy R1 ∼
= R2 ∼
= R3 ∼
= R̄1 .
P
2
3
2
2
Hence |z(RP )| ≤ ρreal , where ρreal (βtet ) := R̸=1, ν2 (R)̸=0 dR |uR (βtet )| = O(βtet ) ≪ ρP (βtet ).
Lemma 6.1 (Canonical-BFS Multi-Species Subtree Bound). Let G be a two-species conflict
graph with open-neighborhood degree matrix dij (excluding self) and closed-neighborhood matrix
Mij = dij + δij , equipped with a fixed total ordering of vertices and neighbor slots at each vertex.
Suppose wK , wP ≥ 0, R ≥ 1, and tK , tP > 0 satisfy
Y

R wi

(1 + tj )dij ≤ ti

(i ∈ {K, P }).

(17)

j∈{K,P }

Then for any fixed plaquette p0 of species i, the weighted sum over all finite connected vertex
subsets (induced connected subgraphs) H ∋ p0 of cardinality |H| ≥ nmin obeys
|H |

X

|H |

wK K wP P ≤

H∋p0 conn.
|H|≥nmin

ti
.
Rnmin

(18)

Proof. Every finite connected vertex subset H ∋ p0 determines a unique canonical breadthfirst-search (BFS) spanning tree τ (H) rooted at p0 (breaking ties by the fixed vertex ordering).
Recording, at each node u ∈ τ (H) of species i, the subset of its diK + diP ordered neighbor slots
in G occupied by its BFS children embeds τ (H) into a finite rooted subtree of the universal
cover tree Ti whose species-i nodes have dij ordered children of species j. Because the vertex
subset H is uniquely recovered from the labeled slot-choices of τ (H) by walking down from p0 ,
(L)
the map H 7→ τ (H) is injective. Defining Ti as the generating function of subtrees of Ti of
(0)
(L+1)
depth ≤ L with vertex weights w̃j := R wj , we have Ti = w̃i ≤ ti and inductively Ti
=
Q
Q
P
(L) dij
d
|H
|
|H
|
w̃i j (1 + Tj ) ≤ w̃i j (1 + tj ) ij ≤ ti . Taking L → ∞ gives H∋p0 (RwK ) K (RwP ) P ≤ ti .
Since R|H| ≥ Rnmin for all |H| ≥ nmin , dividing by Rnmin yields (18).
Theorem 6.2 (Strict Kotecký–Preiss Convergence, Positive OS Mass Gap, and Area Law).
P
Assign Kotecký–Preiss weights a(γ) = aK nK (γ) + aP nP (γ) with ai := R−nmin j Mij tj > 0. If
(ρK , ρP , tK , tP , R) satisfies the strict inequality
R ρi eai

Y

(1 + tj )dij < ti

j∈{K,P }

12

(i ∈ {K, P }),

(19)


or, strictly stronger and purely rational for 0 < ai < 1 (via eai ≤ (1 − ai )−1 ),
R ρi

Y

(1 + tj )dij < ti (1 − ai )

(i ∈ {K, P }),

(20)

j∈{K,P }

then there exists an explicit positive decay constant δ > 0 such that the Kotecký–Preiss criterion
with decay margin holds uniformly in Λ ⊂ D4 :
X

|z(γ)| ea(γ)+δ|γ| ≤ atype(p0 ) .

(21)

γ∼p0

Consequently:
(a) Single-coupling strict certificates: Table 2 lists both the uniform single-coupling thresholds
(nmin = 3 for D4 Ptet across all SU(N ≥ 2)) and the sharpened RP 2 -separated SU(N ≥ 3)
certificate obtained by separating the 37 conflicting F = 3 RP 2 tetrahedra:
83 t
37 ρ3real
+
< acap < 1,
R4
(1 − acap )3

R ρP (1 + t)82 < t (1 − acap ).

(22)

(b) Two-species Cure II downward-closed open domain (nmin = 3, all SU(N ≥ 2)):
63
With Mconf = ( 22
28 83 ), condition (20) certifies a downward-closed open 2D domain containing
the Lean-verified diagonal point (ρK , ρP ) = (0.0016, 0.0016) as well as (0.0055, 0.0006),
(0.0028, 0.0014), (0.0009, 0.0018),√and (0.0003, 0.0019) (Figure 3b), intersecting the strong2/ 3

coupling isotropy curve utet = u△

over a non-empty open interval.

(c) Constructive consequences: Throughout every strict domain in (a)–(b), by Kotecký–
Preiss [7] (with positive decay factor δ|γ|), Osterwalder–Seiler [3], Seiler [4], and D4 reflection
positivity [14, 15]: (i) the infinite-volume Gibbs state exists uniquely and is D4 -translation
invariant and reflection positive; (ii) truncated correlation functions of local gauge-invariant
observables separated by T time slabs decay exponentially at rate at least 2δ/∆t, establishing
a strictly positive Osterwalder–Schrader transfer-matrix mass gap mgap ≥ 2δ/∆t > 0; and
(iii) for β△ , βtet sufficiently small inside the convergent regime (specifically whenever the
dressed polymer activity ρ̃i := ρi eai satisfies the spanning-surface entropy bound of Osterwalder–
Seiler [3]), fundamental Wilson loops obey a strict area law with asymptotic string tensions (10)
as β△ , βtet → 0.
Proof. Because (19) is a strict inequality, there exists δ > 0 such that replacing ρi by ρi eδ still
satisfies (19) with ≤. Setting wj := ρj eaj +δ and applying Lemma 6.1 to each p′ ∈ N [p0 ] via
union bound over the Mij neighbors of species j yields (21). For (22), Theorem 3.3(a) guarantees
that the only F = 3 polymers conflicting with P0 are the 37 RP 2 tetrahedra, each bounded by
ρ3real e3acap ≤ ρ3real (1 − acap )−3 , while all polymers of size |γ| ≥ 4 are bounded via Lemma 6.1 with
nmin = 4 by 83 t/R4 ; their sum is strictly less than acap , again yielding (21) for some δ > 0.
By Kotecký–Preiss [7], (21) bounds the connected two-point function between Σ0 and ΣT by
a convergent sum over link-connected polymer clusters X = {γ1 , . . . , γk } spanning Σ0 to ΣT ,
P
each weighted by e−δ|X| with |X| = a |γa |. Any such link-connected cluster must traverse every
disjoint intermediate time slab St (0 ≤ t ≤ T − 1) via at least one timelike edge; since gauge
invariance requires every edge of a non-vanishing polymer to carry multiplicity ≥ 2, each slab St
contains at least 2 distinct bridging plaquettes of X, forcing |X| ≥ 2T universally and therefore
mgap ≥ 2δ/∆t > 0 via the OS transfer matrix. All five strict rational certificates (including (22)
at ρP = 23/10000, ρreal = 5/10000, acap = 24/100) are verified with zero axioms in Lean 4.36.0
(kotecky_preiss_strict_rational_certificates) and CERT-09.

13


Table 2: Strict Kotecký–Preiss activity thresholds ρKP (analytic subtree bound (19) and
Lean 4.36.0 strict rational witness (20)–(22)) across all four reflection-positive 4D actions and
Cure II.
Action / Sector

dexcl

D

nmin

Analytic ρKP

Lean 4 strict ρ

Z4 Wilson (all N )

20
21
82
82

21
22
83
83

6
4
3
4 + RP 2
3

0.011833
0.010002
0.002371
0.002558∗
0.001855

11/1000
9/1000
2/1000
23/10000
16/10000

D4 K3 (all N )
D4 Ptet uniform (all N )
D4 Ptet RP 2 -sep. (N ≥ 3)
D4 Cure II diag. (all N )

21 63
28 82


22 63
28 83


Rational witness
4
(t = 100
, R = 34 )
35
(t = 1000
, R = 34 )
8
(t = 1000
, R = 45 )
5
24
(ρreal ≤ 10000
, acap = 100
)
6
5
, tP = 1000
, R = 54 )
(tK = 1000

∗ Asymptotic ρ
2
real → 0 limit of the RP -separated bound (22); Lean 4 verifies the strict finite-ρreal witness at

ρP = 23/10000, ρreal = 5/10000.
(a) Single-Coupling Kotecký–Preiss Thresholds

12

10

11.83

Analytic 2-species KP domain

2.5

Rational e a ≤ (1 − a)−1 KP domain
CERT-09 rational witnesses

11.0
10.00
9.0

8

6

4
2.56

2

(b) Cure II Two-Species KP & Positive OS Mass-Gap Region

Analytic subtree KP bound
Lean 4.36 rational certificate

2.3

2.37

2.0

0

Ptet plaquette activity 103 ρP

Certified activity threshold 103 ρKP

14

Lean 4.36 diagonal (1.6, 1.6) × 10−3
2/√ 3

SU(2) isotropy ray uP = uK

2.0

1.5

1.0

0.5

0.0
D4 K3
D4 Ptet SU(N≥3)
D4 Ptet SU(2)
ℤ 4 Wilson
(D = 21, nmin = 6) (D = 22, nmin = 4) (D = 83, nmin = 4) (D = 83, nmin = 3)

0

2

4

6

8

K3 plaquette activity 103 ρK

Figure 3: (a) Single-coupling analytic subtree Kotecký–Preiss thresholds versus Lean 4.36.0 strict
rational certificates across the four reflection-positive 4D actions. (b) Certified two-species Cure II
(ρK , ρP ) downward-closed open Kotecký–Preiss domain (nmin = 3, valid for all SU(N ≥ 2)),
showing the analytic envelope, rational (1 − a)−1 subregion, CERT-09
witnesses, Lean 4.36.0
√
2/ 3

diagonal point, and SU(2) strong-coupling isotropy ray uP = uK

7

.

Three-Tier Verification Architecture and Reproducibility Audit

To avoid any ambiguity between machine-checked and pen-and-paper arguments, every claim in
this paper is partitioned transparently across three complementary verification tiers executed on
x86_64 Linux (Ubuntu 24.04):
1. Tier 1 — Standalone Lean 4.36.0 formalization (D4StrongCouplingRP2AndKotecky
Preiss.lean): Compiles under lean -DwarningAsError=true with 12/12 theorems proved,
0 sorry, 0 warnings, 0 native_decide, and standard axioms only (propext, Classical.choice,
Quot.sound; Theorems 10 and 12 use zero axioms). Lean 4 directly certifies: the discrete RP 2
double cover and non-orientability; the K2,4 hosohedron and Cure II 1 Ptet + 2 K3 2-spheres;
the exact 3-Petrie A2 unit cell and its mod-4 distinct centroids; the universal (m, n) ∈ Z2
checkerboard Petrie cell; N-valued LP calibration duality; first-principles D4 slab bridging
edge budgets and exact 156/132 counts directly from the 24 roots; all four explicit square-loop
corner caps (AB, BC, CD, DA); conflict-matrix spectral invariants; and all five strict rational
Kotecký–Preiss polynomial inequalities.
2. Tier 2 — AST-audited zero-float Python/SymPy suite (src/verify_zero_float.py):
Self-audits its own AST for zero float literals, zero float() calls, zero true divisions (/), and
zero floating-point imports, certifying CERT-01–CERT-10 (11/11 pytest passing): exhaustive
radius-2 infinite-D4 classification over arbitrary multiplicity ≥ 2, exact 2 × 2 conflict matrix
14


Table 3: Exact audit map of the 12 Lean 4.36.0 theorems, zero-float certificates, and paper
counterparts.
Lean 4.36.0 theorem name

Cert

Paper ref.

Axioms used

rp2_k4_double_cover_and_euler
rp2_k4_non_orientable
hosohedron_k24_orientable_sphere
cureII_mixed_s2_orientable_sphere
a2_three_petrie_exact_rhombus_tiling
checkerboard_petrie_cell_valid_and_calibrating
stokes_cureII_calibration_duality
d4_slab_bridging_edge_budgets_from_roots
d4_slab_universal_mass_gap_bounds
d4_cureII_conflict_matrix_spectral_bounds
square_boundary_corner_caps_verified
kotecky_preiss_strict_rational_certificates

CERT-01
CERT-01
CERT-02
CERT-03
CERT-06
CERT-05
CERT-07
CERT-08
CERT-08
CERT-03
CERT-05
CERT-09

Thm. 3.1(a)
Thm. 3.1(a)
Thm. 3.3(c)
Thm. 3.4(a)
Thm. 4.1(d)
Thm. 4.1(c)
Thm. 4.2
Thm. 5.1(a)
Thm. 5.1(b)
Thm. 3.4(b)
Thm. 4.1(c)
Thm. 6.2(a)–(b)

Standard
Standard
Standard
Standard
Standard
propext, Quot.sound
propext, Quot.sound
Standard
Standard
None (0 axioms)
Standard
None (0 axioms)

Mconf and overlap profiles, oriented and mod-2 unsigned Stokes calibrations across all 288
Petries, the complete 4-side triangle identity and all eight perimeter caps plus the 1 × 1 cap
count (24), 16-cell tube counts, and all strict rational KP witnesses.
3. Tier 3 — Analytical proofs in Sections 3–6 (plus Monte Carlo cross-check
src/verify_haar_mc.py): Haar/Frobenius–Schur integration (Theorem 3.1(b)), SU(2k)
link-flip superselection and SU(3) baryon-vertex mixing (Theorem 5.1(c)), canonical-BFS
subtree injection (Lemma 6.1), and Kotecký–Preiss / Osterwalder–Seiler thermodynamic limit
and OS mass-gap bounds (Theorem 6.2(c)).

8

Discussion and Open Problems

Our results complete the strong-coupling constructive baseline for the four-dimensional D4
Yang–Mills programme [13, 14, 15]:
• Representation-theoretic sensitivity of Ptet : Both the Frobenius–Schur RP 2 selection rule (Theorem 3.1) and the SU(2k) versus SU(3) glueball parity-splitting dichotomy
(Theorem 5.1(c)) reveal that non-planar Ptet strong-coupling dynamics depends sharply on
center/representation structure—producing a negative O(u3 ) free energy and exact 3/4 parity
splitting for SU(2), versus an O(u4 ) K2,4 fundamental onset and baryon-vertex parity mixing
(ratio 1) for SU(3).
• Strong-to-weak Cure II synergy: Cure II simultaneously√eliminates the O(a2 ) rotational
Symanzik operator at weak coupling [14] and cancels the 3 square-vs-A2 string-tension
anisotropy at strong coupling (Theorem 4.2) along a ray intersecting the certified two-species
Kotecký–Preiss domain (Figure 3b).
• Open frontier toward a → 0: The certified Kotecký–Preiss thresholds in Table 2 remain
deep in the strong-coupling regime (ρKP ∼ 10−3 –10−2 ). Sharpening these thresholds via
Fernández–Procacci tree-graph bounds [11], extending Lean 4 formalization to full clusterexpansion and OS-reconstruction proofs within THE-ERIKSSON-PROGRAMME [16], and bridging
strong-coupling mass-gap control to the weak-coupling continuum limit a → 0 remain the
central open problems of constructive 4D Yang–Mills theory.
Artifact availability. The Lean 4.36.0 module, AST-audited zero-float verifier, pytest suite,
Haar Monte Carlo cross-check, figure scripts, and certificate report are publicly archived under
the MIT license at https://github.com/lluiseriksson/d4-ym-rp2-kotecky-preiss (tag
v1.0.0) and indexed on AIRR.SCIENCE under ARR-2026-4J58MGMZPX8F9AQ0.
15


References
[1] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
[2] A. A. Migdal, Recursion equations in gauge field theories, Sov. Phys. JETP 42 (1975),
413–418.
[3] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978),
440–471.
[4] E. Seiler, Gauge Theories as a Problem of Constructive Quantum Field Theory and Statistical
Mechanics, Lecture Notes in Physics 159, Springer-Verlag, Berlin (1982).
[5] W. Celmaster, Gauge theories on the body-centered hypercubic lattice, Phys. Rev. D 26
(1982), 2955–2963.
[6] M. Creutz, Quarks, Gluons and Lattices, Cambridge University Press, Cambridge (1983).
[7] R. Kotecký and D. Preiss, Cluster expansion for abstract polymer models, Commun. Math.
Phys. 103 (1986), 491–498.
[8] T. Balaban, Large field renormalization II. Localization, exponentiation, and bounds for the
R operation, Commun. Math. Phys. 122 (1989), 355–392.
[9] E. Witten, On quantum gauge theories in two dimensions, Commun. Math. Phys. 141 (1991),
153–209.
[10] F. G. Frobenius and I. Schur, Über die reellen Darstellungen der endlichen Gruppen, Sitzungsber. Preuss. Akad. Wiss. Berlin (1906), 186–208.
[11] R. Fernández and A. Procacci, Cluster expansion for abstract polymer models. New bounds
from an old approach, Commun. Math. Phys. 274 (2007), 123–140.
[12] F. Mezzadri, How to generate random matrices from the classical compact groups, Notices
Amer. Math. Soc. 54 (2007), 592–604.
[13] L. Eriksson, Triality-Protected Symanzik Dichotomy on the Four-Dimensional D4 Lattice,
AIRR.SCIENCE ARR-2026-4QXBFER5338X7V5N (2026), https://airr.science/papers/
ARR-2026-4QXBFER5338X7V5N/.
[14] L. Eriksson, Reflection-Positive Symanzik O(a2 )-Improved Petrie–Triangle Yang–Mills Action
on the 4D D4 Lattice, AIRR.SCIENCE ARR-2026-58SZXJ9RTC8KW88Z (2026), https://ai
rr.science/papers/ARR-2026-58SZXJ9RTC8KW88Z/.
[15] L. Eriksson, Vacuum Obstruction, Classical Rigidity, and One-Loop Coleman–
Weinberg Stability of the 4D D4 Petrie–Triangle Yang–Mills Action, AIRR.SCIENCE
ARR-2026-4E0Z96CF2294DSQJ (2026), https://airr.science/papers/ARR-2026-4E0
Z96CF2294DSQJ/.
[16] L. Eriksson, THE ERIKSSON PROGRAMME: Constructive 4D Yang–Mills Formalization
in Lean 4, GitHub repository (2026), https://github.com/lluiseriksson/THE-ERIKSSO
N-PROGRAMME.
[17] rn9801, strong-coupling-lattice-yang-mills: Lean 4 formalization of infinite-volume Gibbs
measures, Wilson area law, and reflection positivity, GitHub repository (2026), https:
//github.com/rn9801/strong-coupling-lattice-yang-mills.
[18] M. R. Douglas, lgt: Lean 4 formalization of lattice gauge theory and strong-coupling mass
gap via Dobrushin uniqueness, GitHub repository (2026), https://github.com/mrdouglas
ny/lgt.
16
