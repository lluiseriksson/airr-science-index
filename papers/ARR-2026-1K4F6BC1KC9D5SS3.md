# Signed W(F_4) Positivstellensatz Coercivity of H_ord, Zero-Quadrature Proof of the 4D D_4 Coleman-Weinberg Antiparadox, and Wrap-Free L=8 SU(3) Lattice Yang-Mills QMC

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1K4F6BC1KC9D5SS3/](https://airr.science/papers/ARR-2026-1K4F6BC1KC9D5SS3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1K4F6BC1KC9D5SS3/ARR-2026-1K4F6BC1KC9D5SS3-v1.pdf](https://airr.science/papers/ARR-2026-1K4F6BC1KC9D5SS3/ARR-2026-1K4F6BC1KC9D5SS3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1K4F6BC1KC9D5SS3` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, D4 root lattice, signed W(F4) commutant, Positivstellensatz, acoustic coercivity, Coleman-Weinberg antiparadox, Hermite-Rolle bounds, Bernstein polynomials, Cabibbo-Marinari heatbath, SU(3) lattice QCD, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.10/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261k4f6bc1kc9d5ss3.v1](https://n2t.net/ark:/77985/a1arr20261k4f6bc1kc9d5ss3.v1)

## How to Cite

> Lluis Eriksson (2026). Signed W(F_4) Positivstellensatz Coercivity of H_ord, Zero-Quadrature Proof of the 4D D_4 Coleman-Weinberg Antiparadox, and Wrap-Free L=8 SU(3) Lattice Yang-Mills QMC. AIRR.SCIENCE, ARR-2026-1K4F6BC1KC9D5SS3 (v1). https://airr.science/papers/ARR-2026-1K4F6BC1KC9D5SS3/

```bibtex
@article{arr_2026_1k4f6bc1kc9d5ss3,
  author  = {Lluis Eriksson},
  title   = {{Signed W(F_4) Positivstellensatz Coercivity of H_ord, Zero-Quadrature Proof of the 4D D_4 Coleman-Weinberg Antiparadox, and Wrap-Free L=8 SU(3) Lattice Yang-Mills QMC}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1K4F6BC1KC9D5SS3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1K4F6BC1KC9D5SS3/},
}
```

## Abstract

We resolve the three open analytical and numerical problems left by our unsigned W(F_4) coset-gap Positivstellensatz for 4D D_4 lattice Yang-Mills theory (ARR-2026-3CR3AT82KJ841821). First, switching from the unsigned (twisted-coset) W(F_4) action on the 120-dimensional link-shift module B_120 to the signed gauge-potential representation (A_i -> -A_i whenever g e_i = -e_j) yields a 25-dimensional symmetric commutant (1,152 signed-antisymmetric vanishing pairs) with 12 exact rational central idempotents (glcm=576, dimensions 1+1+4+4+6+8+8+12+16+18+18+24=120, all 300 centrality commutators E_a B_j = B_j E_a verified) completely classified without collisions across all 14,400 pairs by four even and three odd bilinear O(4) polynomials (the three odd invariants vanish simultaneously if and only if the pair lies in the 1,152-pair vanishing subspace). Second, inside this signed commutant we construct two exact small-integer Sum-of-Squares Laurent Gram identities for H_ord(p) = 3 H_{K_3}(p): (i) on the 24-dimensional inner shell B_24, 48 I_12 - H_ord(p) = 3 Z_24(p)^dag (4 I_24 + A_signed) Z_24(p) with spectrum {0^2, 2^8, 4^9, 8^4, 12^1}, proving the global sharp upper bound lambda_12(H_ord(p)) <= 48 and its unique attainment on the 3-point triality X-orbit {(pi,pi,0,0), (pi,0,pi,0), (pi,0,0,pi)} mod 2 pi D_4*; and (ii) on B_120, 12 H_ord(p) + 18 v_0(p) v_0(p)^dag - 4 Delta_{D_4}(p) I_12 = Z(p)^dag G_coerc Z(p) (12/25 nonzero entries, max|v|=46, rank 87, nullity 33), proving the global sharp infrared acoustic coercivity bound lambda_2(H_ord(p)) >= (1/3) Delta_{D_4}(p) for all p in R^4. Third, combining these exact spectral envelopes with exact integer Brillouin-zone trace moments k=1..6 of H_alt (up to 31,121,411,328) and H_ord (up to 12,250,559,232), exact degree-6 Hermite-Rolle rational weight systems, a kernel-verified 7x7 rational Bernstein nonpositivity certificate B M_ord = T_Bern on [0,1] (b_0..b_5 <= 0, b_6 = 0), the D_4 spherical 4-design identity sum (p.e_j)^4 = 6||p||^4, and a continuous 16-corner 24-cell lower bound Delta_{D_4}(p) >= 12, we give the first zero-quadrature analytic proof of the 4D D_4 Coleman-Weinberg antiparadox: delta_CW^{D_4} = <ln det' H_alt>_BZ - <ln det' H_ord>_BZ <= -0.017446 < -17/1000 < 0. All 11 algebraic, spectral, geometric, and rational-interval theorems are formally machine-checked in standalone, zero-import Lean 4.36.0 (2,395 lines, zero sorry, zero native_decide, -DwarningAsError=true, standard core axioms only) with the elementary real/complex analytic bridge delineated explicitly, corroborated by a 10/10 AST-audited zero-float SymPy suite and 16/16 pytest suite. Finally, we eliminate the L=6 3x3 coordinate-plane wrap artifact on the wrap-free L=8 D_4 torus (2,048 sites, 24,576 SU(3) links, 0 wraps vs. 6 on L=6), confirming exact tree-level positivity chi_perp^{tree}(3,3) = +0.004792 (R_tree^{L=8}(3,3) = 1.4416) and executing a 21-chain Cabibbo-Marinari (1 HB + 2 OR) 4D SU(3) QMC campaign across L=6 (beta in [0.6, 1.4]) and L=8 (beta in {1.5, 1.9, 2.4} with hot/cold controls), yielding strictly positive chi_perp(3,3) > 0 (+5.1 sigma to +16.9 sigma) across all 9 L=8 chains and exposing a -4.9 sigma trapped hot-start sector at L=8, beta=1.9 alongside ~3 sigma extended-loop slow modes at beta=1.5. Code: https://github.com/lluiseriksson/d4-ym-hord-coercivity-cw-proof-and-l8-qmc (v1.0.0).

## Full Text

Signed W (F4) Positivstellensatz Coercivity of Hord,
Zero-Quadrature Proof of the 4D D4
Coleman–Weinberg Antiparadox, and Wrap-Free
L = 8 SU(3) Lattice Yang–Mills QMC
Lluis Eriksson
Independent Mathematical Physics Researcher
AIRR.SCIENCE Record ARR-2026-1K4F6BC1KC9D5SS3

December 7, 2026

Abstract
We resolve the three open analytical and numerical problems left by our unsigned
W (F4 ) coset-gap Positivstellensatz for 4D D4 lattice Yang–Mills theory (ARR-20263CR3AT82KJ841821). First, switching from the unsigned (twisted-coset) W (F4 ) action
on the 120-dimensional link-shift module B120 to the signed gauge-potential representation (Ai 7→ −Ai whenever gei = −ej ) yields a 25-dimensional symmetric commutant
(1,152 signed-antisymmetric vanishing pairs) with 12 exact rational central idempotents
(glcm = 576, dimensions 1 + 1 + 4 + 4 + 6 + 8 + 8 + 12 + 16 + 18 + 18 + 24 = 120)
completely classified without collisions across all 14,400 pairs by four even and three odd
bilinear O(4) polynomials (the three odd invariants vanish simultaneously if and only if the
pair lies in the 1,152-pair vanishing subspace). Second, inside this signed commutant we
construct two exact small-integer Sum-of-Squares Laurent Gram identities: (i) on the 24dimensional inner shell B24 , 48I12 − Hord (p) = 3Z24 (p)† (4I24 + Asigned )Z24 (p) with spectrum
{02 , 28 , 49 , 84 , 121 }, proving the global sharp upper bound λ12 (Hord (p)) ≤ 48 and its unique
attainment on the 3-point triality X-orbit {(π, π, 0, 0), (π, 0, π, 0), (π, 0, 0, π)} mod 2πD4∗ ;
and (ii) on B120 , 12Hord (p) + 18v0 (p)v0 (p)† − 4∆D4 (p)I12 = Z(p)† Gcoerc Z(p) (only 12/25
nonzero entries, max |v| = 46, rank 87, nullity 33), proving the global sharp infrared
acoustic coercivity bound λ2 (Hord (p)) ≥ 13 ∆D4 (p) for all p ∈ R4 . Third, combining
these exact spectral envelopes with the exact integer Brillouin-zone trace moments
k = 1, . . . , 6 of Halt and Hord , exact degree-6 Hermite–Rolle rational weight systems, a
zero-float Bernstein nonpositivity certificate on [0, 1], the D4 spherical 4-design identity
P11
4
4
j=0 (p · ej ) = 6∥p∥ , and a continuous 16-corner 24-cell lower bound ∆D4 (p) ≥ 12, we
give the first zero-quadrature analytic proof of the 4D D4 Coleman–Weinberg antiparaD4
dox: δCW
= ⟨ln det′ Halt ⟩BZ − ⟨ln det′ Hord ⟩BZ ≤ −0.017446 < −17/1000 < 0. All 11
algebraic, spectral, geometric, and rational-interval theorems are formally machine-checked
in standalone, zero-import Lean 4.36.0 (D4HordCoercivityAndZeroQuadCW.lean, 2,395
lines, zero sorry, zero native decide, -DwarningAsError=true)—with the elementary
real/complex analytic bridge delineated explicitly in Section 5—and cross-checked by a
10/10 AST-audited zero-float SymPy suite and 16/16 pytest suite. Finally, we eliminate
the L = 6 3 × 3 coordinate-plane wrap artifact completely on the wrap-free L = 8 D4
torus (V = 2,048 sites, 24,576 SU(3) links, 0 wrap pairs vs. 6 on L = 6), confirming exact
L=8
tree-level positivity χtree
⊥ (3, 3) = +0.004792 (Rtree (3, 3) = 1.4416) and executing a 21-chain
Cabibbo–Marinari (1 HB + 2 OR) 4D SU(3) QMC campaign across L = 6 (β ∈ [0.6, 1.4]) and
L = 8 (β ∈ {1.5, 1.9, 2.4} with hot/cold controls). All 9 L = 8 chains yield strictly positive
χ⊥ (3, 3) > 0 (+5.1σ to +16.9σ), our hot-vs-cold control exposes both a −4.9σ finite-volume
metastable sector trapping at L = 8, β = 1.9 and ∼ 3σ slow-mode autocorrelation in
extended 2 × 2 loops at β = 1.5, and the L =
√ 6 confining scan bends Riso (2, 2) downward
toward continuum SO(4) rotational isotropy 3/2 = 0.8660.

1


1

Introduction

In four-dimensional lattice Yang–Mills theory [1] on the D4 root lattice [3, 4, 12], the Petrie-cycle
plaquette family Ptet (72 four-edge non-planar loops per site arising as three Hamiltonian cycles
in each of the 24 regular K4 cells) admits two natural discrete quadratic fluctuation operators
on the 12-component link-potential bundle C12 over the Brillouin zone BZ = R4 /2πD4∗ :
 the alternating (twisted-coset) operator Halt (p), whose sign pattern (+1, −1, +1, −1) along
each Petrie cycle vanishes identically on the 1-dimensional twisted gauge orbit valt (p)i =
1 + eip·ei and has its 11 transverse eigenvalues strictly enclosed in [8, 72] globally across
the entire Brillouin zone, as certified in our previous work [17] via the 27-dimensional
unsigned W (F4 ) commutant on the 120-element link-shift module B120 (a finite-dimensional
symmetry-reduced Positivstellensatz [13]); and
 the ordinary gauge-invariant operator Hord (p), whose sign pattern (s0 , s1 , s2 , s3 ) ∈ {±1}4
follows the oriented edge incidence of each Petrie cycle, vanishes identically on the 1dimensional longitudinal gauge orbit v0 (p)i = eip·ei −1, satisfies the exact identity Hord (p) ≡
3HK3 (p) across all 144 entries and shifts relative to the 32-triangle K3 Hessian (verified
in cert 03, explaining why the tree-level quadratic propagator of the matched action
3wSK3 + (1 − w)SPtet is strictly w-independent), and governs the perturbative vacuum
polarization and one-loop Coleman–Weinberg effective potential [10, 15, 16] of the magic
isotropic D4 action w∗ = 2/3.

Three fundamental problems remained open after [17]:
1. Global spectral bounds for Hord (p): Because Hord (p) transforms with a sign flip
Ai 7→ −Ai whenever a W (F4 ) symmetry reverses a positive root gei = −ej , it does
not lie in the unsigned W (F4 ) commutant of [17]. Moreover, since λ2 (Hord (p)) → 0
quadratically as p → 0 (massless transverse gluons), any global lower bound must be a
sharp infrared acoustic P
coercivity inequality λ2 (Hord (p)) ≥ c ∆D4 (p) against the D4 scalar
Laplacian ∆D4 (p) = 2 11
j=0 (1 − cos(p · ej )), together with a global sharp upper bound
λ12 (Hord (p)) ≤ Λmax .
2. Zero-quadrature proof of the 4D D4 Coleman–Weinberg antiparadox: In [15, 17],
we observed numerically that although Halt and Hord have the exact same first BZ
2 ) − Tr (H 2 ) = 9,216 − 8,640 =
trace moment m1 = 288, the variance surplus Tr0 (Halt
0
ord
2
576 = 24 > 0 drives a strictly negative Coleman–Weinberg log-determinant difference
D4
δCW
= ⟨ln det′ Halt ⟩BZ − ⟨ln det′ Hord ⟩BZ ≈ −0.04087 < 0 (selecting the twisted coset
over the trivial vacuum at one loop). Because ln λ diverges as λ → 0+ , turning this
observation into a completely rigorous, zero-quadrature proof requires controlling the
infrared logarithmic tail of the 11 physical modes of Hord (p) without any optical gap.
3. Wrap-free L = 8 non-Abelian SU(3) QMC and confining crossover: On the L = 6
D4 torus of [17], 6 of the 18 orthogonal root pairs (ei , ej ) satisfy 3(ei + ej ) ∈ 6Z4 , producing
a purely geometric 3 × 3 coordinate-plane wrap artifact that drives χ⊥ (3, 3) negative
at weak coupling. Simultaneously, probing the crossover of the 2 × 2 Creutz anisotropy
ratio [2] Riso (2,√2) = χ60 /χ⊥ from the tree-level value 1.2587 toward the continuum SO(4)
area-law limit 3/2 ≈ 0.8660 requires extending the L = 6 scan down into the confining
regime β ∈ [0.6, 1.4] and moving 3 × 3 measurements onto the wrap-free L = 8 D4 torus
(V = 2,048 sites, 24,576 SU(3) links).
In this paper we solve all three problems completely, with every algebraic, spectral, geometric,
and rational-interval proof independently verified in standalone Lean 4.36.0 [14] (zero external
imports, zero sorry, zero native decide, -DwarningAsError=true) and a 10/10 AST-audited
zero-float SymPy verification suite.
2


2

The Signed W (F4 ) Commutant on B120 and Exact Pure O(4)
Classification

Let Φ+ (D4 ) = {e0 , . . . , e11 } ⊂ Z4 be the 12 positive D4 roots ordered into the three triality blocks {(1, ±1, 0, 0), (0, 0, 1, ±1)}, {(1, 0, ±1, 0), (0, 1, 0, ±1)}, and {(1, 0, 0, ±1), (0, 1, ±1, 0)},
with Φ(D4 ) = Φ+ ∪ (−Φ+ ). For each i ∈ {0, . . . , 11}, the 10 shifts of the B120 link-shift module
consist of 2 inner shifts s ∈ {0, −ei } (forming the 24-element inner shell B24 ) and 8 outer shifts
s ∈ Φ(D4 ) with s · ei = −1. Each a = (i, s) ∈ B120 carries its root ea = ei and doubled link
midpoint ma = 2s + ei , satisfying ∥ma ∥2 = 2 on B24 and ∥ma ∥2 = 6 on B120 \ B24 .
The symmetry group W (F4 ) (order 1,152) is generated by the four orthogonal reflections/rotations g0 : (x0 , x1 , x2 , x3 ) 7→ (x1 , x0 , x2 , x3 ), g1 : (x0 , x1 , x2 , x3 ) 7→ (x1 , x2 , x3 , x0 ),
g2 : (x0 , x1 , x2 , x3 ) 7→ (−x0 , x1 , x2 , x3 ), and the half-integer Hadamard reflection

g3 (x) = 12 x0 + x1 + x2 + x3 , x0 + x1 − x2 − x3 , x0 − x1 + x2 − x3 , x0 − x1 − x2 + x3 .
On an oriented link potential Ai (x) associated with the directed edge x → x + ei , the signed
representation ρsgn (g) acts on B120 by
(
g · (i, s) =


(j, gs), +1 ,

if gei = +ej ∈ Φ+ ,


(j, gs + gei ), −1 ,

if gei = −ej ∈ −Φ+ .

(1)

Denoting the resulting permutation and sign by (πg (a), σg (a)) ∈ B120 × {±1}, a crucial geometric
simplification occurs for the doubled midpoint ma = 2sa + ea :
mπg (a) = g(ma ),

eπg (a) = σg (a) g(ea )

(∀g ∈ W (F4 ), a ∈ B120 ).

(2)

That is, the doubled midpoint transforms without a sign flip while the positive root absorbs the
exact gauge-potential sign σg (a).
A symmetric matrix M ∈ R120×120 belongs to the signed symmetric commutant Csgn if and
only if M = M T and Mπg (a),πg (b) = σg (a)σg (b)Mab for all g ∈ W (F4 ).
Theorem 2.1 (Signed W (F4 ) Commutant and 12 Central Idempotents; Lean thm01,02,05).
1. Under the signed action (1), the 27 unsigned symmetric W (F4 )-orbits on B120 × B120 split
into exactly 25 signed symmetric basis matrices (13,248 pairs) and 2 signed-antisymmetric
vanishing orbits (1,152 pairs, where every M ∈ Csgn must vanish identically because each
pair admits an explicit direct anti-stabilizer w ∈ W (F4 ) fixing (a, b) with σw (a)σw (b) = −1).
Thus dim Csgn = 25.
2. Across all 14,400 pairs (a, b) ∈ B120 ×B120 , define the four even O(4)-invariant polynomials

Keven (a, b) = ∥ma ∥2 + ∥mb ∥2 , ma · mb , (ea · eb )2 , (ma · eb )2 + (mb · ea )2
and the three symmetric odd bilinear O(4)-invariants
x1 = ea · eb ,

x2 = (ma · eb )(mb · ea ),

x3 = (ma · ea )(mb · eb ).

Then (x1 , x2 , x3 ) = (0, 0, 0) if and only if (a, b) lies in the 1,152-pair vanishing subspace (the
two Keven classes (8, ±2, 0, 4)). On all 13,248 non-vanishing pairs, Keven (a, b) separates
the 25 signed orbits with zero collisions, and the sign of the first nonzero invariant among
(x1 , x2 , x3 ) (up to a single fixed orbit-level sign ϵo ∈ {±1}) reproduces the exact signed
basis entry Sab ∈ {±1} for all 14,400 pairs. By (2), both symmetry and signed W (F4 )equivariance follow purely algebraically from O(4) orthogonality.

3


3. The center ofPCsgn is spanned by 12 mutually orthogonal rational central idempotents
E0 , . . . , E11 ( 11
a=0 Ea = I120 , Ea Eb = δab Ea ) with common denominator glcm = 576 and
exact isotypic dimensions

Tr(E0 ), . . . , Tr(E11 ) = (1, 1, 4, 4, 6, 8, 8, 12, 16, 18, 18, 24),

11
X

Tr(Ea ) = 120.

a=0

Remark 2.2. In Lean 4.36.0 (thm02 signed wf4 commutant full 120x120 bridge), the full
120×120 matrix product identity (AB)rc = sCrc is lifted from the 25-component sparse structureconstant product mul25V via a 2-stage explicit 360-word W (F4 ) transitivity certificate (120
Stage-1 words mapping r → {0, 2}, plus 240 Stage-2 words comprising 210 orbit-representative
maps and 30 direct vanishing anti-stabilizers satisfying σw (b)σw (c) = −1 while fixing (b, c)).

3

Exact Signed Sum-of-Squares Spectral Bounds for Hord (p)

Let Z(p) ∈ C120×12 be the link-shift Fourier evaluation map (Z(p))(i,s),j = δij eip·s , and let
Z24 (p) ∈ C24×12 denote its restriction to the inner shell B24 (s ∈ {0, −ei }). For any G ∈ Csgn , the
Hermitian 12 × 12 Laurent matrix Z(p)† GZ(p) is positive semidefinite for all p ∈ R4 whenever
G ⪰ 0 on R120 .

3.1

24-Dimensional Inner-Shell Global Upper Bound λ12 (Hord (p)) ≤ 48 and
Unique 3-Point X-Orbit

Theorem 3.1 (Sharp Upper Bound λ12 (Hord (p)) ≤ 48 and 3-Point X-Orbit Uniqueness; Lean
thm04, thm06). Let G24 = 4I24 +Asigned ∈ Csgn be the sparse 2-orbit signed Gram matrix supported
solely on the inner shell B24 with integer orbit vector vupp24 = (4, 0, 0, 0, 1, 0, . . . , 0) ∈ Z25 (only
2/25 nonzero entries). Then:
1. Exact Laurent Gram identity: Across all 8,124 distinct (i, j, shift) Laurent triples,
48I12 − Hord (p) = 3 Z24 (p)† G24 Z24 (p)

(∀p ∈ R4 ).

(3)

2. Exact spectrum and universal PSD: G24 is supported on only 4 of the 12 isotypic blocks,
with exact diagonal block eigenvalues
E0 (1) : 12,

E6 (8) : 8 (rk 4),

E10 (18) : 4 (rk 9),

E11 (24) : 2 (rk 8),

yielding the exact 24 × 24 spectrum {02 , 28 , 49 , 84 , 121 } (rank 22, nullity 2 on B24 , nullity
98 on B120 ). Consequently G24 ⪰ 0 universally and λ12 (Hord (p)) ≤ 48 for every p ∈ R4 .
3. Exact rank-2 kernel projector and 3-point triality X-orbit uniqueness: The orthogonal projector Pker,24 = Pin − Qupp24 G24 onto ker(G24 ) ⊂ R24 satisfies 24 Pker,24 =
(2, −2, 0, 2, −1, 1, 0, . . . , 0) ∈ Z25 and forces every z ∈ ker(G24 ) to satisfy:
z(i, −ei ) = −z(i, 0)

(∀i),

2
X

z(4b, 0) = 0,

b=0

z(4b + t, 0) = z(4b, 0)

(∀b ∈ {0, 1, 2}, t ∈ {0, 1, 2, 3}).

Hence any nonzero u ∈ C12 with Z24 (p)u ∈ ker(G24 ) is nonzero on all 4 roots of at least
two triality blocks, forcing e−ip·ei = −1 (i.e., p · ei ≡ π (mod 2π)) on those 8 roots. Adding
and subtracting root pairs (e4b , e4b+1 ) within each active block gives 2pµ ≡ 0 (mod 2π) for
all four coordinates µ ∈ {0, 1, 2, 3}, forcing p ∈ (πZ)4 . Exhausting all 8 half-period classes
4


in (πZ)4 /2πD4∗ shows that λ12 (Hord (p)) = 48 is attained if and only if p belongs to the
exact 3-point triality X-orbit

OX = (π, π, 0, 0), (π, 0, π, 0), (π, 0, 0, π) mod 2πD4∗ ,
with exact multiplicity 1 at each X-point (where the two active triality blocks carry opposite
amplitudes +1, −1 and the third vanishes).

Global Sharp Infrared Acoustic Coercivity λ2 (Hord (p)) ≥ 31 ∆D4 (p)

3.2

Near the infrared origin p → 0, expanding Hord (p) on the 11-dimensional transverse subspace
v0 (p)⊥ yields the exact continuum Yang–Mills acousticP
dispersion λ2 (Hord (p)) = 2∥p∥2 +O(∥p∥4 ),
2
4
while the D4 scalar Laplacian satisfies ∆D4 (p) = 2 11
j=0 (1 − cos(p · ej )) = 6∥p∥ + O(∥p∥ )
P11
1
2
2
(by the D4 2-design identity j=0 (p · ej ) = 6∥p∥ ). Thus 3 is the exact sharp infrared ratio
limp→0 λ2 (Hord (p))/∆D4 (p) = 2/6 = 1/3. Remarkably, this infrared ratio holds globally across
the entire 4D Brillouin zone without any constant loss, certified by a 12-entry small-integer
signed Gram matrix!
Theorem 3.2 (Global Sharp Infrared Acoustic Coercivity; Lean thm04, thm07). Let Gcoerc ∈
Csgn be the signed Gram matrix defined by the sparse 12-nonzero small-integer orbit vector
(max |v| = 46)

vcoerc = 46, −14, 2, 14, 8, −16, −4, 0, 0, 0, 17, 0, 1, 0, 0, 0, −1, −2, 0, 0, 0, 0, −6, 0, 0 ∈ Z25 . (4)
Then:
1. Exact Laurent Gram identity: Across all 8,124 distinct (i, j, shift) Laurent triples,
12 Hord (p) + 18 v0 (p)v0 (p)† − 4 ∆D4 (p) I12 = Z(p)† Gcoerc Z(p)

(∀p ∈ R4 ),

(5)

where v0 (p)i = eip·ei − 1 spans ker Hord (p) for p ̸≡ 0 (mod 2πD4∗ ).
2. Exact 12-block rational Sum-of-Squares PSD certification: Every isotypic projection
Ha = Gcoerc Ea (a = 0, . . . , 11) satisfies an exact rational minimal polynomial of degree
≤ 3 with strictly nonnegative roots (Table 1) and admits an exact integer 1-square or
2-square Sum-of-Squares decomposition in Csgn (zero full degree-3 cubics occur, since E11
has e3 = 0). Hence Gcoerc ⪰ 0 on R120 with exact rank 87 and exact nullity 33 (certified by
its exact Moore–Penrose pseudoinverse Qcoerc and rank-33 nullspace projector Pker,coerc ).
3. Global sharp coercivity: Restricting (5) to any transverse vector u ⊥ v0 (p) eliminates
18 v0 (p)v0 (p)† identically and yields
 1
λ2 Hord (p) ≥ ∆D4 (p)
3

∀p ∈ R4 ,

(6)

with equality attained asymptotically as p → 0.

4

First Zero-Quadrature Analytic Proof of the 4D D4 Coleman–
Weinberg Antiparadox

We now combine Theorems 3.1 and 3.2 with exact integer BZ trace moments, degree-6 Hermite–
Rolle envelopes, a rational Bernstein certificate, and exact D4 4-design / 24-cell geometry to
D4
prove δCW
< 0 with zero numerical quadrature and zero floating-point arithmetic.

5


Table 1: Exact 12-isotypic signed W (F4 ) spectral decomposition of G24 (Theorem 3.1) and
Gcoerc (Theorem 3.2) on B120 . All 24 isotypic blocks are certified exact rational sums of ≤ 2
squares in Lean 4.36.0 (thm06, thm07).

Block Ea

dim

Denom.

E0
E1
E2
E3
E4
E5
E6
E7
E8
E9
E10
E11

1
1
4
4
6
8
8
12
16
18
18
24

24
96
96
144
48
36
48
48
36
64
64
72

Total

120

glcm = 576

4.1

G24 spectrum (rk / dim)

Gcoerc spectrum / minpoly (rk / dim)

12 (1/1)
0 (0/1)
0 (0/4)
0 (0/4)
0 (0/6)
0 (0/8)
{0, 8} (4/8)
0 (0/12)
0 (0/16)
0 (0/18)
{0, 4} (9/18)
{0, 2} (8/24)

336 (1/1)
52 (1/1)
{0, 52} (2/4)
48 (4/4)
0 (0/6)
30 (8/8)
0 (0/8)
24 (12/12)
6 (16/16)
√
H 2 − 48H + 304E9 = 0 (18/18; 24 ± 4 17)
{0, 36} (9/18)
√
H 3 − 84H 2 + 1584H = 0 (16/24; 0, 42 ± 6 5)

rk 22, null 98 (2 on B24 )

rk 87, null 33 (all 12 PSD)

Exact Integer Brillouin-Zone Trace Moments k = 1, . . . , 6

For any Hermitian 12 × 12 trigonometric polynomial H(p), the Brillouin-zone average
⟨Tr(H(p)k )⟩BZ equals the constant-term (zero-shift) integer trace Tr0 (H k ). Direct exact
symbolic multiplication in verify zero float.py (cert 07) and full 12-row kernel reduction
in Lean 4.36.0 (thm09 bz trace moments k1 to k6) establish:
mk (Halt ) = (11, 288, 9,216, 342,144, 14,189,760, 641,772,288, 31,121,411,328)6k=0 ,

(7)

mk (Hord ) = (11, 288, 8,640, 279,936, 9,533,376, 336,763,008, 12,250,559,232)6k=0 ,

(8)

where m0 = 11 counts the 11 physical transverse modes of each operator (since λ1 (Halt (p)) ≡ 0
identically on the twisted gauge orbit valt (p)i = 1 + eip·ei , just as λ1 (Hord (p)) ≡ 0 identically on
the ordinary gauge orbit v0 (p)i = eip·ei P
− 1). Thus both Halt (p) and Hord (p) have exact rank 11
k
almost everywhere on BZ, and mk = ⟨ 12
a=2 λa (H(p)) ⟩BZ for all k ≥ 0.

4.2

Degree-6 Hermite–Rolle Envelopes and Bernstein Nonpositivity on [0, 1]
7

d
−7 > 0 on (0, ∞), classical Hermite–
Because the 7-th derivative of ln λ satisfies dλ
7 ln λ = 6! λ
Rolle error theory guarantees:

 The unique degree-6 polynomial Phi (λ) interpolating (ln λ, 1/λ) at double nodes
{122 , 302 , 502 } and ln λ at the upper endpoint 72 has remainder ln λ − Phi (λ) =
6!
(λ − 12)2 (λ − 30)2 (λ − 50)2 (λ − 72) ≤ 0 for all λ ∈ (0, 72], so Phi (λ) ≥ ln λ
7! ξ 7
everywhere on the physical spectrum [8, 72] of Halt (p) [17].
 The unique degree-6 polynomial Plo (λ) interpolating ln λ at the lower cutoff 1 (where
ln 1 = 0) and (ln λ, 1/λ) at double nodes {122 , 262 , 422 } has remainder ln λ − Plo (λ) =
6!
(λ − 1)(λ − 12)2 (λ − 26)2 (λ − 42)2 ≥ 0 for all λ ∈ [1, ∞), so Plo (λ) ≤ ln λ everywhere
7! ξ 7
on [1, 48]!

Crucially, for the infrared modes of Hord (p) that dip into (0, 1), we must bound the shortfall
Plo (λ) − ln λ:
6


(a) Sharp global IR coercivity along 4D D4 BZ path
0.8

Certified global floor 1/3 (Thm. 3.2)
40

0.7

Eigenvalues of Hord(p)

Acoustic coercivity ratio λ2/ΔD4

(b) Exact upper envelope λ12 ≤ 48 & X-orbit saturation
50

λ2(Hord(p))/ΔD4 (p)

0.6

0.5

0.4

30

20

λ12(Hord(p)) (top mode)

10

λ2(Hord(p)) (lowest physical)
Certified global ceiling 48 (Thm. 3.1)

0.3

Unique 3-pt triality X-orbit

0
Γ

X

M

W

K

Γ

Γ

X

M

W

K

Γ

Figure 1: Global spectral geometry of Hord (p) along the high-symmetry 4D D4 Brillouin-zone
path Γ → X → M → W → K → Γ. (a) The acoustic coercivity ratio λ2 (Hord (p))/∆D4 (p) never
drops below the certified global floor 1/3 (Theorem 3.2), attained sharply at Γ. (b) Top and
lowest physical eigenvalues λ12 (Hord (p)) and λ2 (Hord (p)) showing the certified global ceiling 48
(Theorem 3.1), uniquely saturated at the 3-point triality X-orbit.
Lemma
4.1
Bernstein Nonpositivity on [0, 1]; Lean thm10). Expressing Plo (λ) =
 (Zero-Float
P6
6 j
6−j in the degree-6 Bernstein basis on [0, 1], all 6 lower control points
b
λ
(1
−
λ)
j=0 j j
are strictly negative (b0 , . . . , b5 < 0) and b6 = Plo (1) = 0 identically (certified in exact rational
interval arithmetic via 18-term arctanh bounds for ln 2, ln 3, ln 5, ln 7, ln 13). Therefore Plo (λ) ≤ 0
for every λ ∈ [0, 1], and hence for every λ ∈ (0, 48]:
ln λ ≥ Plo (λ) + 1{λ<1} ln λ.

4.3

(9)

Exact D4 4-Design, 24-Cell Bound, and Infrared Tail Control

P
To bound the negative infrared term 12
a=2 ⟨1{λa (Hord (p))<1} ln λa (Hord (p))⟩BZ without any numerical integral, we apply Theorem 3.2 (λa (Hord (p)) ≥ 13 ∆D4 (p)) together with two exact geometric
theorems for the D4 scalar Laplacian ∆D4 (p):
Lemma 4.2 (D4 4-Design and Continuous 24-Cell Bound; Lean thm08).
1. For all p = (p0 , p1 , p2 , p3 ) ∈ R4 , the 12 positive D4 roots form an exact spherical 4-design:
11
X
(p · ej )2 = 6∥p∥2 ,

11
X
(p · ej )4 = 6∥p∥4 .

j=0

j=0

(10)

P
2. On the fundamental Voronoi 24-cell VD4∗ = {p ∈ R4 : |pµ | ≤ π,
µ |pµ | ≤ 2π} (volume
4
4
|VD4∗ | = (2π) /2 = 8π since det(D4 ) = 2), whenever maxµ |pµ | ≥ π/2 we have ∆D4 (p) ≥
12. Proof: Using 1 − cos(pµ ± pν ) = 1 − cosPpµ cos pν ± sin pµ sin pν , summing over
the 6 coordinate pairs yields ∆D4 (p) = 24 − 4 µ<ν cos pµ cos pν . By W (F4 ) sign-andpermutation symmetry on VD4∗ with maxµ |pµ | ≥ π/2, we may order π ≥ p0 ≥ π/2
(so x0 = cos p0 ∈ [−1, 0]) and 0 ≤ p3 ≤ π/2 (since p0 + p1 + p2 + p3 ≤ 2π forces
minµ |pµ | ≤ π/2, so x3 =P
cos p3 ∈ [0, 1]), while x1 = cos p1 , x2 = cos p2 ∈ [−1, 1]. Because
f (x0 , x1 , x2 , x3 ) = 24 − 4 µ<ν xµ xν is multilinear (affine in each xµ separately), its global
minimum over [−1, 0] × [−1, 1]2 × [0, 1] is attained at one of the 16 corners, where every
value lies in {12, 20, 28, 36} ≥ 12. (In Lean thm08, this is proved continuously for all ratios
xµ /s via 4-step affine convexity.)
7


3. Consequently, the infrared region ΩIR = {p ∈ VD4∗ : ∆D4 (p) ≤ 3} lies strictly inside
[−π/2, π/2]4 . For every p ∈ [−π/2, π/2]4 and every D4 root ej , we have |θ| = |p · ej | ≤ π,
on which Jordan’s inequality 1 − cos θ = 2 sin2 (θ/2) ≥ π22 θ2 gives ∆D4 (p) ≥ π242 ∥p∥2 and
2
2
θ4
hence ∥p∥2 ≤ π8 on ΩIR . Applying 1 − cos θ ≥ θ2 − 24
together with (10) yields
1
∆D4 (p) ≥ 6∥p∥ − ∥p∥4 ≥
2
2


21
π2
∥p∥2 > ∥p∥2
6−
16
4

(∀p ∈ ΩIR ),

(11)

2

2

1029
21
where 6 − π16 > 6 − (22/7)
= 1055
16
196 > 196 = 4 .

By Theorem 3.2 and (11), whenever λa (Hord (p)) < 1 we have ∆D4 (p)√< 3, hence p ∈ ΩIR
7
2
2
and λa (Hord (p)) ≥ 13 · 21
4 ∥p∥ = 4 ∥p∥ , which implies ∥p∥ < RIR = 2/ 7. Integrating the
4-dimensional radial ball bound over S 3 (Area(S 3 ) = 2π 2 ) against |VD4∗ | = 8π 4 gives an exact
elementary integral for each of the 11 physical modes:
Z
Z
 4
11
11 · 2π 2 16 1 3
2
7
·
u (−2 ln u) du
IIR := 4
ln 4 ∥p∥ d p =
8π ∥p∥≤2/√7
8π 4
49 0
(12)
11
11
=
<
≈ 0.011385,
98π 2
98 (314/100)2
using

R1

1
3
0 u (−2 ln u) du = 8 and π > 314/100.

Theorem 4.3 (Zero-Quadrature Proof of the 4D D4 Coleman–Weinberg Antiparadox; Lean
thm08–thm10). Combining the exact moments (7)–(8), the degree-6 Hermite–Rolle weights,
Lemma 4.1, and the exact IR tail bound (12), exact 18-term arctanh rational interval arithmetic
certifies:
′

⟨ln det Halt ⟩BZ ≤
′

⟨ln det Hord ⟩BZ ≥

12
DX
a=2
12
DX
a=2

Phi λa (Halt )

E
BZ

E
Plo λa (Hord )

BZ

< 34.637066,

(13)

− IIR > 34.665897 − 0.011385 = 34.654512,

(14)

and therefore
′

′

D4
δCW
= ⟨ln det Halt ⟩BZ − ⟨ln det Hord ⟩BZ ≤ −0.017446 < −

5

17
< 0.
1000

(15)

Standalone Lean 4.36.0 Formalization and Zero-Float Symbolic
Audit

Every discrete algebraic, spectral-Gram, finite-geometric, and rational-interval core theorem
in Sections 2–4 and Section 6 is formalized in the 100% standalone, zero-import Lean 4.36.0
module lean/D4HordCoercivityAndZeroQuadCW.lean (2,395 lines; SHA-256 bd2c7e672ac45699
51a47cf7a783c66016e61b8268efcf171344f9cf5fc7773f), compiled cleanly on OVH Limburgo under
lean -DwarningAsError=true with zero sorry, zero axiom, zero native decide, and standard
core axioms [propext, Classical.choice, Quot.sound] only (verified by #print axioms
on all 11 theorems; Table 2). Independently, src/verify zero float.py executes 10/10
AST-audited zero-float SymPy certificates (confirming 0 float literals, 0 float/Float/evalf/n
calls, and 0 floating-point imports), and pytest -v tests/test verify.py passes 16/16
regression and numerical cross-check tests.

8


34.68

4
(b) Zero-quadrature rational proof of δCW
<0

Phi(λ) − ln λ ≥ 0 on [8, 72] (Halt)
Plo(λ) − ln λ ≤ 0 on [1, 48] (Hord)

0.06

34.67

34.66669

δCW ≤ − 0.017446
(0 quadrature!)

0.04
34.66
0.02

⟨ln det 0H⟩BZ

Hermite–Rolle remainder P(λ) − ln λ

D

(a) Exact degree-6 Hermite–Rolle envelopes

0.08

[0, 1] Bernstein cert.

0.00

0.0

−0.02

−0.2

−0.04

−0.4

Plo(λ)

34.65451

34.65

34.64

34.63

Bernstein bj ≤ 0

−0.06

0.0

0.2

0.4

0.6

0.8

1.0

34.63707

34.62582

34.62

−0.08
0

10

20

30

40

50

60

70

⟨ln det 0Halt⟩
(Cycle #9 BZ)

Eigenvalue λ

Deg-6 Phi
upper bound

Deg-6 Plo − IIR
lower bound

⟨ln det 0Hord⟩
(Cycle #9 BZ)

Figure 2: Zero-quadrature analytic proof of the 4D D4 Coleman–Weinberg antiparadox (Theorem 4.3). (a) Exact degree-6 Hermite–Rolle remainders Phi (λ) − ln λ ≥ 0 on [8, 72] and
Plo (λ) − ln λ ≤ 0 on [1, 48]; inset shows the Bernstein control polygon b0 , . . . , b5 < 0, b6 = 0
certifying Plo (λ) ≤ 0 on [0, 1]. (b) Exact rational budget proving ⟨ln det′ Hord ⟩BZ > 34.654512 >
D4
34.637066 > ⟨ln det′ Halt ⟩BZ (δCW
≤ −0.017446) without any numerical quadrature; numerical
BZ reference integrals from [16] are shown solely for context.
Scope of Lean Formalization and Trusted Analytic Bridge. Because D4HordCoercivity
AndZeroQuadCW.lean uses zero external imports (pure Lean 4 core without Mathlib’s R, C, ln, π,
or measure-theory libraries), we delineate explicitly what is kernel-checked versus what rests on
elementary paper analysis:
 Kernel-checked inside Lean 4.36.0 (thm01–thm11): exact D4 complex and signed W (F4 )
action, pure O(4) 4-even+3-odd classification with universal iff characterization and
count of all 1,152 vanishing pairs (thm01); full 120 × 120 signed commutant product
bridge (thm02); universal quadratic/cubic SoS ring identities and xT X 2 x ≥ 0 (thm03);
first-principles Laurent Gram identities for both G24 and Gcoerc (thm04); all 12 central
idempotents including all 144 mutual products and all 300 full 120 × 120 commutators
Ea Bj = Bj Ea (thm05); universal integer quadratic-form PSD on Z120 , Moore–Penrose
kernel projectors, and 3-point X-orbit uniqueness (thm06, thm07, publicly exporting all
12 projections and nonzero minimal polynomials of Gcoerc ); universal D4 2- and 4-design
identities over Z, 4-step affine 16-corner 24-cell bound, and c0 = 21/4 (thm08); full 12-row
Hermiticity and integer BZ trace moments k = 1, . . . , 6 (thm09); exact Hermite–Rolle
weight systems, kernel-verified 7 × 7 rational matrix identity BMord = TBern , Bernstein
D4
bounds b0 , . . . , b5 ≤ 0 and b6 = 0, 18-term arctanh rational intervals, and δCW
< −17/1000
(thm10); and L = 8 wrap-free geometry (thm11).
 Elementary analytic bridge on paper (not imported into zero-import Lean): (i) lifting
symmetric integer quadratic-form PSD xT Gx ≥ 0 (∀x ∈ Z120 ) to Hermitian PSD
z † Gz ≥ 0 (∀z ∈ C120 ) via Q-homogeneity, density in R120 , and real symmetry z † Gz =
(Re z)T G(Re z) + (Im z)T G(Im z); (ii) the longitudinal null vectors Hord (p)v0 (p) = 0 and
Halt (p)valt (p) = 0 (giving m0 = 11 physical modes a.e.) together with Cycle #10’s
certified global envelope λa (Halt ) ∈ [8, 72] [17]; (iii) classical Hermite–Rolle remainder
d7
−7 > 0; (iv) the monotonic arctanh geometric-tail bracket and
sign from dλ
7 ln λ = 6!λ
π ∈ (314/100, 22/7); and (v) Jordan’s inequality 1 − cos θ ≥ π22 θ2 , the Taylor bound
2
θ4
1 − cos θ ≥ θ2 − 24
, and the elementary 4D radial integral (12).

9


Table

2:

Summary

of

the

D4HordCoercivityAndZeroQuadCW.lean

11 standalone Lean 4.36.0
(zero imports, zero sorry,

theorems in lean/
zero native decide,

-DwarningAsError=true).
Lean Theorem

Certified Mathematical Content

thm01 d4 complex and signed wf4 classifier

D4 complex (12 roots, 24 K4 , 72 Ptet ), B120 , signed W (F4 )
action, pure O(4) 4-even+3-odd classifier, universal iff &
count of 1,152 vanishing pairs, symmetry & equivariance
Full 120 × 120 signed commutant product bridge via
360-word 2-stage transitivity + 30 direct vanishing antistabilizers
Universal quadratic & e3 = 0 cubic ring SoS + universal
∀X = X T , xT X 2 x ≥ 0
First-principles 1-pass Laurent Gram identities for both
†
48I12 − Hord = 3Z24
G24 Z24 and 12Hord + 18v0 v0† −
†
4∆D4 I12 = Z Gcoerc Z
All 12 rational central idempotents E0 , . . . , E11 (glcm =
576, all 144 mutual products, all 300
P full 120 × 120 centrality commutators Ea Bj = Bj Ea ,
Ea = I120 , dims sum
to 120)
Universal 120×120 PSD of G24 , rank-2 B24 kernel projector
Pker,24 , universal reverse kernel characterization, & exact
3-point X-orbit uniqueness
Universal 120 × 120 PSD of Gcoerc (λ2 (Hord ) ≥ 31 ∆D4 ),
rank-33 kernel projector Pker,coerc , & all 12 public isotypic
projections and nonzero minpolys
Universal D4 2-design & 4-design identities over Z, continuous 4-step affine 16-corner 24-cell bound ∆D4 ≥ 12, &
c0 = 21/4 < 6 − (22/7)2 /16
Exact Hermiticity & full 12-row integer BZ trace moments
k = 1, . . . , 6 of Halt (up to 31,121,411,328) and Hord (up
to 12,250,559,232)
Exact degree-6 Hermite–Rolle weights, kernel-verified 7 × 7
BMord = TBern , 18-term arctanh rational intervals, BernD4
stein b0 , . . . , b5 ≤ 0 & b6 = 0, & δCW
< −17/1000 < 0
Exact wrap-free L = 8 3 × 3 geometry (0 wraps vs. 6 on
L = 6; 2,048 sites, 24,576 links, 65,536 K3 , 147,456 Ptet )

thm02 signed wf4 commutant full 120x120 bridge

thm03 universal ring psd sos identities
thm04 exact laurent gram identities hord

thm05 twelve signed central idempotents

thm06 upp24 universal psd and x orbit uniqueness

thm07 coercivity universal psd and all 12 blocks

thm08 d4 spherical 4design and 24cell bound

thm09 bz trace moments k1 to k6

thm10 zero quad hermite rolle bernstein cw proof

thm11 l8 wrap free geometry and counts

6

Wrap-Free L = 8 Tree Propagator and 21-Chain 4D SU(3)
QMC Campaign

6.1

Wrap-Free L = 8 3 × 3 Geometry and Exact Tree-Level Benchmark

In [17] we proved that on the L = 6 D4 torus (Z4even /6Z4 ), 6 of the 18 orthogonal root pairs (ei , ej )
satisfy 3(ei + ej ) ∈ 6Z4 , creating 3 × 3 coordinate-plane loops that wrap halfway around the
L = 6 torus and drive χ⊥ (3, 3) negative even at tree level. Passing to L = 8 (V = 84 /2 = 2,048
sites, 24,576 links, 65,536 K3 triangles, 147,456 Ptet Petrie cycles) completely eliminates all 3 × 3
wraps: 3(ei + ej ) ̸∈ 8Z4 for all 18 orthogonal root pairs (thm11, cert 09).
Evaluating the exact momentum-space tree-level D4 gluon propagator on all 2,047 nonzero
dual momenta of the L = 8 torus (src/verify l8 tree propagator.py, gauge-invariance
residual 4.70 × 10−16 ) yields:
χtree
60 (2, 2) = 0.025314,

χtree
⊥ (2, 2) = 0.020112 (disj 0.020234, cp 0.019868),

L=8
Rtree
(2, 2) = 1.258659,

χtree
60 (3, 3) = 0.006909,

L=8
Rtree
(3, 3) = 1.441583,

χtree
⊥ (3, 3) = +0.004792 (disj 0.005875, cp 0.002628).

Crucially, both orthogonal 3 × 3 sub-families (disjoint-support and coordinate-plane) are now
10


Table 3: Selected equilibrium and control results from the 21-chain 4D SU(3) Cabibbo–
Marinari QMC campaign (artifacts/cycle11 qmc results.json; jackknife errors in parentheses; † denotes the trapped hot-start finite-volume sector diagnosed by the cold-start control).
Chain (L, w, β, start)

⟨PK3 ⟩

⟨PPtet ⟩

χ⊥ (2, 2)

χ60 (2, 2)

Riso (2, 2)

χ⊥ (3, 3)

χ60 (3, 3)

Drift

L = 6, w∗ , 0.60, hot
L = 6, w∗ , 1.00, hot
L = 6, w∗ , 1.20, hot
L = 6, w∗ , 1.25, hot
L = 6, w∗ , 1.32, hot
L = 6, w∗ , 1.40, hot
L = 6, K3 , 1.20, hot
L = 6, K3 , 1.40, hot

0.08541(18)
0.19060(26)
0.36467(105)
0.50549(46)
0.55207(40)
0.59207(24)
0.51631(84)
0.61535(31)

0.02563(11)
0.08602(17)
0.24092(109)
0.39382(52)
0.44611(43)
0.49175(27)
0.39935(97)
0.51499(37)

noise wall
noise wall
1.238(432)
0.2754(75)
0.1861(58)
0.1541(50)
0.2770(118)
0.1397(38)

noise wall
noise wall
1.269(80)
0.3148(53)
0.2331(28)
0.1865(28)
0.3169(61)
0.1689(22)

—
—
1.025(356)
1.143(40)
1.253(36)
1.210(48)
1.144(38)
1.209(25)

—
—
noise wall
+0.009(114)
−0.011(25)
+0.000(21)
+0.048(107)
+0.035(13)

—
—
—
0.099(46)
0.071(16)
0.060(9)
0.137(22)
0.064(7)

0.11σ
1.77σ
1.52σ
0.83σ
2.77σ
0.11σ
0.16σ
0.96σ

L = 8, w∗ , 1.50, cold
L = 8, w∗ , 1.90, cold
L = 8, w∗ , 2.40, cold
L = 8, w∗ , 1.50, hot
L = 8, w∗ , 1.90, hot†
L = 8, w∗ , 2.40, hot
L = 8, K3 , 1.50, hot
L = 8, K3 , 1.90, hot
L = 8, K3 , 2.40, hot

0.62943(13)
0.72518(15)
0.79024(11)
0.62949(18)
0.72414(15)
0.79017(9)
0.64801(14)
0.73382(12)
0.79489(13)

0.53518(14)
0.64936(18)
0.72940(13)
0.53519(22)
0.64806(19)
0.72933(11)
0.55397(17)
0.65821(16)
0.73425(16)

0.1274(15)
0.0760(7)
0.0516(5)
0.1401(40)
0.1099(24)
0.0498(7)
0.1195(18)
0.0741(17)
0.0515(14)

0.1504(16)
0.0930(4)
0.0626(5)
0.1600(29)
0.1185(16)
0.0620(7)
0.1408(15)
0.0905(11)
0.0628(9)

1.180(13)
1.223(13)
1.213(10)
1.142(17)
1.078(16)
1.245(13)
1.178(22)
1.220(18)
1.219(16)

+0.0327(64)
+0.0252(16)
+0.0168(13)
+0.0531(98)
+0.0879(63)
+0.0189(14)
+0.0362(54)
+0.0270(26)
+0.0199(12)

0.0544(51)
0.0329(24)
0.0206(11)
0.0646(70)
0.0803(44)
0.0204(9)
0.0441(19)
0.0344(19)
0.0232(13)

0.53σ
0.85σ
0.81σ
0.41σ
1.56σ
0.77σ
0.21σ
0.13σ
0.11σ

strictly positive, confirming total elimination of the L = 6 wrap artifact.

6.2

21-Chain 4D SU(3) Cabibbo–Marinari QMC: Confining Crossover and
Hot-vs-Cold L = 8 Control

Using our exact Cabibbo–Marinari 3-SU(2) Kennedy–Pendleton heatbath + Brown–Woch
overrelaxation (1 HB + 2 OR) algorithm [5, 6, 7] with zero-copy staple gathering and periodic
SU(3) reunitarization (worst unitarity residual 1.11 × 10−15 , worst | det U − 1| = 1.34 × 10−15 ),
we executed a 21-chain 4D SU(3) QMC campaign on OVH Limburgo comparing the tree-levelmatched magic isotropic action w∗ = 2/3 against pure triangular K3 (w = 1):
 12 L = 6 confining-crossover chains (β ∈ {0.6, 0.8, 1.0, 1.2, 1.25, 1.32, 1.4} for w∗ = 2/3
and β ∈ {0.6, 0.8, 1.0, 1.2, 1.4} for w = 1; 80 thermalization + 160–200 measurement
sweeps; all drifts ≤ 2.77σ).
 9 wrap-free L = 8 chains (24,576 SU(3) links each; β ∈ {1.5, 1.9, 2.4} for hot w∗ = 2/3,
hot w = 1, and cold-start control w∗ = 2/3; 50–60 thermalization + 100 measurement
sweeps; all drifts ≤ 1.56σ).

Three physical conclusions—together with explicit finite-size and autocorrelation diagnostics—emerge from Table 3 and Figure 3:
1. Complete elimination of the L = 6 3 × 3 wrap artifact and finite-volume L = 8
sub-family hierarchy: Whereas on L = 6 the w∗ = 2/3 chains gave χ⊥ (3, 3) =
−0.011(25) at β = 1.32 and +0.0004(208) (statistically zero) at β = 1.40, all 9 wrapfree L = 8 chains exhibit strictly positive χ⊥ (3, 3) > 0 at +5.1σ to +16.9σ. Moreover,
consistent with the exact L = 8 tree-level hierarchy χtree
disj (3, 3) = 0.005875 > 0.002628 =
tree
χcp (3, 3) (2.24× larger because 3(ei + ej ) still spans 6/8 of the L = 8 torus), the
measured sub-families exhibit χdisj (3, 3) > χcp (3, 3) on 4 of the 6 equilibrated chains—with
2.1σ–2.9σ separation on three chains (L8 pureK3 b1.5: 0.0470(85) vs. 0.0145(72), 2.91σ;
L8 magic b2.4 cold: 0.0187(14) vs. 0.0129(23), 2.15σ; L8 magic b1.5 cold: 0.0402(81)
vs. 0.0180(67), 2.11σ)—and statistically compatible point estimates within 0.7σ at β = 1.9.
2. Hot-vs-cold L = 8 diagnostics: −4.9σ trapped sector at β = 1.9 and extendedloop slow modes: At β = 1.5 and β = 2.4, hot-start and cold-start L = 8 w∗ = 2/3 chains
11


(b) Wrap-free L = 8 χ ⟂ (3, 3) > 0 & hot/cold control
L = 8 magic w * = 2/3 (cold eq.)

1.3
1.2
1.1
1.0
Tree L = 8 (1.2587)

0.9

Area-law SO(4) (√ 3 /2 = 0.8660)
L = 6 magic w * = 2/3

0.8

L = 6 pure K3
L = 8 magic w * = 2/3 (cold)

0.7

Wrap-free 3 × 3 Creutz ratio χ ⟂ (3, 3)

Creutz anisotropy ratio Riso(2, 2) = χ60/χ ⟂

(a) Confining-to-weak-coupling crossover of Riso(2, 2)
1.4

L = 8 pure K3 (hot)

0.4

0.5

0.6

0.7

L = 8 pure K3 (hot eq.)

0.10

L = 8 magic w * = 2/3 (hot; trapped at β = 1.9)

0.08

Trapped hot sector
(ΔPK3 = −4.9σ)

0.06

0.04

0.02

0.00
0.8

1.6

Mean triangular plaquette ⟨PK3 ⟩

1.8

2.0

2.2

2.4

Gauge coupling β (L = 8, V = 2,048, 24,576 SU(3) links)

Figure 3: Non-perturbative 4D SU(3) Cabibbo–Marinari QMC results (21 chains, Table 3). (a)
Confining-to-weak-coupling crossover of Riso (2, 2) = χ60 /χ⊥ vs. mean triangular plaquette ⟨PK3 ⟩,
bending
downward from the tree-level value 1.2587 toward continuum SO(4) area-law isotropy
√
3/2 = 0.8660. (b) Wrap-free L = 8 3 × 3 Creutz ratios χ⊥ (3, 3) > 0 (+5.1σ to +16.9σ),
highlighting the monotonic cold-start equilibrium branch and the −4.9σ trapped hot-start sector
caught at β = 1.9.
agree closely in local plaquette ⟨PK3 ⟩ (0.28σ and 0.52σ). At β = 1.9, however, the hot-start
chain exhibits a −4.9σ plaquette depression (0.72414(15) vs. cold 0.72518(15)) paired
with a 3.5× inflation of χ⊥ (3, 3) (0.0879(63) vs. cold 0.0252(16))—the classic diagnostic
of a frozen Z3 center-vortex / Polyakov-sector twist when quenching a Haar-random
configuration into the deconfined/weak-coupling window on a finite L = 8 torus. Even
where ⟨PK3 ⟩ agrees, extended Creutz ratios reveal residual hot-vs-cold autocorrelation
over 50–60 thermalization sweeps: at β = 1.5, χ⊥ (2, 2) differs by 2.97σ (0.1401(40)
vs. 0.1274(15)), χ60 (2, 2) by 2.90σ (0.1600(29) vs. 0.1504(16)), and χcp (3, 3) by 2.78σ
(0.0655(157) vs. 0.0180(67)), while χ⊥ (2, 2) at β = 2.4 differs by 2.13σ (0.0498(7) vs.
0.0516(5)). On the cold-start w∗ = 2/3 branch and the hot-start K3 branch, χ⊥ (3, 3)
decreases strictly monotonically with β: 0.0327(64) → 0.0252(16) → 0.0168(13) (w∗ = 2/3)
and 0.0362(54) → 0.0270(26) → 0.0199(12) (K3 ).
3. Confining crossover and honest noise-wall boundary: Across the L = 6 scan,
Riso (2, 2) remains near the tree-level plateau through β = 1.32 (1.253(36)) before bending downward at β ≤ 1.25 through 1.143(40) (w∗ = 2/3, β = 1.25, ⟨PK3 ⟩ = 0.5055)
and 1.144(38) (K3 , β = 1.20, ⟨PK3 ⟩ = 0.5163) to 1.025(356) (w∗ = 2/3, β = 1.20,
⟨PK3 ⟩ = 0.3647). On L = 8 across β ∈ {1.5, 1.9, 2.4}, Riso (3, 3) takes values
1.66(46), 1.31(13), 1.23(9) (w∗ , cold—with β = 1.9 at 1.0σ and β = 2.4 at 2.3σ
L=8 (3, 3) = 1.4416, while β = 1.5 carries large statistical uncertainty) and
below Rtree
1.22(21), 1.28(10), 1.16(3) (K3 , hot—reaching 8.9σ below 1.4416 at β = 2.4). For
β ≤ 1.0 (⟨PK3 ⟩ ≤ 0.26), W (2 × 2) drops below the 10−3 bare-QMC noise floor, identifying
APE smearing [8] and Lüscher–Weisz multilevel integration [9] (combined with longer
≥ 500-sweep thermalization) as the natural next step for deep strong-coupling Riso
extraction.

7

Discussion and Outlook

We have established a complete signed W (F4 ) Positivstellensatz framework for the physical
gauge-invariant Petrie-action Hessian Hord (p) on the 4D D4 lattice: exact global upper bound
12


λ12 ≤ 48 (uniquely saturated on the 3-point triality X-orbit), exact global sharp infrared acoustic
coercivity λ2 (Hord (p)) ≥ 13 ∆D4 (p), and the first zero-quadrature analytic proof of the one-loop
D4
4D D4 Coleman–Weinberg antiparadox δCW
< −17/1000 < 0—all formally verified in standalone
Lean 4.36.0.
We emphasize clear epistemic boundaries: (i) Theorems 2.1–4.3 are rigorous finite-lattice
and continuum-BZ spectral/one-loop theorems, not a non-perturbative proof of the continuum
4D Yang–Mills mass gap (which requires full multiscale renormalization-group control of largefield fluctuations [11]); and (ii) our L = 8 QMC results demonstrate wrap-free positive 3 × 3
Creutz ratios and hot/cold sector diagnostics at finite lattice spacing, while extraction of
continuum string tensions deep in the confining phase (β ≤ 1.1) requires longer thermalization
and smeared/multilevel Wilson-loop estimators. Because Hord (p) ≡ 3HK3 (p) identically across
all 144 entries, Theorems 3.1 and 3.2 already establish sharp global upper and infrared acoustic
coercivity bounds for the entire tree-level-matched quadratic action family 3wSK3 + (1 − w)SPtet
at every w ∈ [0, 1]. Natural next steps (Cycle #12) therefore target genuinely w-dependent
and multiscale objects: (a) signed W (F4 ) Positivstellensatz bounds for Balaban-style block-spin
gauge covariance kernels and non-Abelian background-field / quartic Symanzik O(a2 ) vertices
(where w∗ = 2/3 strictly differs from w = 1), (b) formalizing the elementary real/complex
analytic bridge of Section 5 inside Mathlib, and (c) APE-smeared, Lüscher–Weisz multilevel
L = 8–10 SU(3) QMC with extended (≥ 500-sweep) thermalization to resolve deep confining
rotational isotropy.

Reproducibility and Artifacts
All code, Lean 4.36.0 proofs, JSON artifacts, and reproduction scripts are openly archived
under MIT license at https://github.com/lluiseriksson/d4-ym-hord-coercivity-c
w-proof-and-l8-qmc (v1.0.0) and sovereign record ARR-2026-1K4F6BC1KC9D5SS3 on https:
//airr.science.

References
[1] K. G. Wilson, “Confinement of quarks,” Phys. Rev. D 10 (1974), 2445–2459.
[2] M. Creutz, “Monte Carlo study of quantized SU(2) gauge theory,” Phys. Rev. D 21 (1980),
2308–2315.
[3] W. Celmaster, “Gauge theories on the body-centered hypercubic lattice,” Phys. Rev. D 26
(1982), 2955–2963.
[4] K. Symanzik, “Continuum limit and improved action in lattice theories,” Nucl. Phys. B
226 (1983), 187–204.
[5] N. Cabibbo and E. Marinari, “A new method for updating SU(N ) matrices in computer
simulations of gauge theories,” Phys. Lett. B 119 (1982), 387–390.
[6] A. D. Kennedy and B. J. Pendleton, “Improved heatbath method for Monte Carlo calculations in lattice gauge theories,” Phys. Lett. B 156 (1985), 393–399.
[7] F. R. Brown and T. J. Woch, “Overrelaxed heat-bath and Metropolis algorithms for
accelerating pure gauge Monte Carlo calculations,” Phys. Rev. Lett. 58 (1987), 2394–2396.
[8] M. Albanese et al. (APE Collaboration), “Glueball masses and string tension in lattice
QCD,” Phys. Lett. B 192 (1987), 163–169.

13


[9] M. Lüscher and P. Weisz, “Locality and exponential error reduction in numerical lattice
gauge theory,” JHEP 09 (2001), 010.
[10] S. Coleman and E. Weinberg, “Radiative corrections as the origin of spontaneous symmetry
breaking,” Phys. Rev. D 7 (1973), 1888–1910.
[11] T. Balaban, “Propagators and renormalization transformations for lattice gauge theories
I–II,” Commun. Math. Phys. 95 (1984), 17–40; 96 (1984), 223–250.
[12] J. H. Conway and N. J. A. Sloane, Sphere Packings, Lattices and Groups, 3rd ed., Springer,
1999.
[13] M. Putinar, “Positive polynomials on compact semi-algebraic sets,” Indiana Univ. Math. J.
42 (1993), 969–984.
[14] L. de Moura and S. Ullrich, “The Lean 4 theorem prover and programming language,”
CADE-28, LNAI 12699 (2021), 625–635.
[15] L. Eriksson, “Quantum Coleman–Weinberg selection and plaquette duality in 4D D4 SU(N )
lattice Yang–Mills,” AIRR.SCIENCE ARR-2026-376DG2KD309J4SMZ (2026).
[16] L. Eriksson, “Magic isotropic w∗ = 2/3 Symanzik cure and Λ-parameter ratio on the 4D
D4 lattice,” AIRR.SCIENCE ARR-2026-7NN1GPAPAZ9TVB4H (2026).
[17] L. Eriksson, “Global coset-gap Positivstellensatz for 4D D4 lattice Yang–Mills and L = 6
SU(3) isotropy,” AIRR.SCIENCE ARR-2026-3CR3AT82KJ841821 (2026).

14
