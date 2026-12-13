# Machine-Checked CMP116 Fluctuation Reduction: Exact Block-Constraint Elimination, Corrected Rank-Localized Gaussian Bounds, and the Interacting-Hessian Frontier

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-151JHERTA88SSBWJ/](https://airr.science/papers/ARR-2026-151JHERTA88SSBWJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-151JHERTA88SSBWJ/ARR-2026-151JHERTA88SSBWJ-v2.pdf](https://airr.science/papers/ARR-2026-151JHERTA88SSBWJ/ARR-2026-151JHERTA88SSBWJ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-151JHERTA88SSBWJ` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, lattice gauge theory, Balaban renormalization group, CMP116 fluctuation reduction, block constraint elimination, discrete Hodge identity, Sylvester determinant identity, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.70/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026151jherta88ssbwj.v2](https://n2t.net/ark:/77985/a1arr2026151jherta88ssbwj.v2)

## How to Cite

> Lluis Eriksson (2026). Machine-Checked CMP116 Fluctuation Reduction: Exact Block-Constraint Elimination, Corrected Rank-Localized Gaussian Bounds, and the Interacting-Hessian Frontier. AIRR.SCIENCE, ARR-2026-151JHERTA88SSBWJ (v2). https://airr.science/papers/ARR-2026-151JHERTA88SSBWJ/

```bibtex
@article{arr_2026_151jherta88ssbwj,
  author  = {Lluis Eriksson},
  title   = {{Machine-Checked CMP116 Fluctuation Reduction: Exact Block-Constraint Elimination, Corrected Rank-Localized Gaussian Bounds, and the Interacting-Hessian Frontier}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-151JHERTA88SSBWJ (v2)},
  url     = {https://airr.science/papers/ARR-2026-151JHERTA88SSBWJ/},
}
```

## Abstract

We present a self-contained, formally verified upgrade (Version 2) of ARR-2026-151JHERTA88SSBWJ analyzing the finite-dimensional constraint-elimination, localization-projector, and two-stage Gaussian-integration layers of Balaban's CMP116 large-field fluctuation reduction. Addressing every mathematical, notational, and reproducibility defect identified in Version 1, we establish six main results: (1) complete definitions and proofs for the two-endpoint physical interior Int_bond(Z_0), universal minimality of the least localization core LocalizationCore(D_seed, P), volume-independent carrier bound |I(Z_0)| <= |Z_0| M^d d N_g, and exact l^2-isometric transport between physical and scalar coordinates; (2) explicit construction of Balaban's overlapping flat block-averaging operator Q and sparse pivot right inverse E on periodic tori (Z/(MN'Z))^d for all d >= 1, M >= 2, N' >= 1, proving QE = I, Q Pi = 0, Pi^2 = Pi for Pi:= I - EQ, exact norms ||E||_{2->2} = M^{d-1} and ||Q||_{2->2} = M^{1-d/2}, and the sharp exact norm ||Pi||_{2->2} = ||Pi^T||_{2->2} = M^{d/2} (attained at 1_non, eliminating Version 1's d >= 3 restriction and strictly sharpening its 1 + M^{d-1} bound); (3) the exact discrete Hodge identity ||dA||_2^2 + ||d*A||_2^2 = <A, Delta_1 A>, sharp flat Hessian bound ||K_0(xi)||_{2->2} <= 4d (xi in [0,1]), exact annihilation Pi^T(a Q* Q)Pi = 0, and a-independent, non-vanishing physical cross-coupling Gamma_flat = P_{Z_0} Pi^T K_0(xi) Pi P_{Z_0^c} R_x with ||Gamma_flat||_{2->2} <= 4d M^d ||R_x||_{2->2} (a 1.28e7-fold sharpening over Version 1 at d = 4, M = 2, while resolving Version 1's local-limit vanishing defect); (4) corrected complex pushforward Gaussian evaluation and modulus majorant M_{2.24}(R, A, c) = det(I_n + R^T A R)^{-1/2} exp((1/2) Re((R^T c)^T (I_n + R^T A R)^{-1} (R^T c))) restoring the omitted R, R^T factors and positivity hypothesis I_n + R^T A R > 0 (with explicit counterexamples to Version 1's printed Eqs. (9)-(11)); (5) rank-localized rectangular Sylvester determinant bounds for A = -alpha_5 P_{Z_0} (alpha_5 >= 0, q = alpha_5 ||R||_{2->2}^2 < 1) and unified outer Gaussian moments for left- or right-localized cross-couplings of rank <= |I(Z_0)|; and (6) a fully explicit flat-sector two-stage Cauchy contour reduction theorem with exact satisfiability thresholds and parameter tables. All 47 algebraic, combinatorial, and exact-rational theorems (4 rational-core lemmas and 43 domain theorems) are machine-checked in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]) and cross-checked by an AST-audited zero-float Python/SymPy suite (5 suites, 7/7 pytest -W error), archived at https://github.com/lluiseriksson/cmp116-fluctuation-reduction-v2 (release v1.0.0). Explicit non-claims: we do not construct the interacting Wilson Hessian D^2 S_Wilson(U-bar), the random-walk decay estimate (2.16), Eq. (2.26), h_raw, h_Rpoly, a continuum limit, or a mass gap.

## Full Text

AIRR.SCIENCE · ARR-2026-151JHERTA88SSBWJ v2 [Mathematical Physics] 2026-12-08

Machine-Checked CMP116 Fluctuation Reduction:
Exact Block-Constraint Elimination, Corrected
Rank-Localized Gaussian Bounds, and the
Interacting-Hessian Frontier
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

(Version 2 of ARR-2026-151JHERTA88SSBWJ)

Abstract
We present a self-contained, formally verified upgrade (Version 2) of ARR-2026-151JHERTA88SSBWJ
analyzing the finite-dimensional constraint-elimination, localization-projector, and two-stage
Gaussian-integration layers of Balaban’s CMP116 large-field fluctuation reduction [4].
Addressing every mathematical, notational, and reproducibility defect identified in Version 1 [10], we establish six main results: (1) complete definitions and proofs for the
two-endpoint physical interior Intbond (Z0 ), universal minimality of the least localization core
LocalizationCore(Dseed , P ), volume-independent carrier bound |I(Z0 )| ≤ |Z0 |M d dNg , and
exact ℓ2 -isometric transport between physical and scalar coordinates; (2) explicit construction
of Balaban’s overlapping flat block-averaging operator Q and sparse pivot right inverse E
on periodic tori Λ = (Z/(M N ′ Z))d for all d ≥ 1, M ≥ 2, N ′ ≥ 1, proving QE = I, QΠ = 0,
Π2 = Π for Π := I − EQ, exact norms ∥E∥2→2 = M d−1 and ∥Q∥2→2 = M 1−d/2 , and the
sharp exact norm ∥Π∥2→2 = ΠT 2→2 = M d/2 (attained at 1non , eliminating Version 1’s
d ≥ 3 restriction and strictly sharpening its 1 + M d−1 bound); (3) the exact discrete
2
2
Hodge identity ∥dA∥2 + ∥d∗ A∥2 = ⟨A, ∆1 A⟩, sharp flat Hessian bound ∥K0 (ξ)∥2→2 ≤ 4d
(ξ ∈ [0, 1]), exact annihilation ΠT (aQ∗ Q)Π = 0, and a-independent, non-vanishing physical
cross-coupling Γflat = PZ0 ΠT K0 (ξ)ΠPZ0c Rx with ∥Γflat ∥2→2 ≤ 4dM d ∥Rx ∥2→2 (a 1.28 × 107 -fold
sharpening over Version 1 at d = 4, M = 2, while resolving Version 1’s local-limit vanishing
defect); (4) corrected complex pushforward Gaussian evaluation and modulus majorant
M2.24 (R, A, c) = det(In + RT AR)−1/2 exp( 12 Re((RT c)T (In + RT AR)−1 (RT c))) restoring
the omitted R, RT factors and positivity hypothesis In + RT AR ≻ 0 (with explicit counterexamples to Version 1’s printed Eqs. (9)–(11)); (5) rank-localized rectangular Sylvester
2
determinant bounds for A = −α5 PZ0 (α5 ≥ 0, q = α5 ∥R∥2→2 < 1) and unified outer
Gaussian moments for left- or right-localized cross-couplings of rank ≤ |I(Z0 )|; and (6) a
fully explicit flat-sector two-stage Cauchy contour reduction theorem with exact satisfiability
thresholds and parameter tables. All 47 algebraic, combinatorial, and exact-rational theorems
(4 rational-core lemmas and 43 domain theorems) are machine-checked in standalone
zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 native_decide, axioms
strictly within [propext, Classical.choice, Quot.sound]) and cross-checked by an
AST-audited zero-float Python/SymPy suite (5 suites, 7/7 pytest -W error), archived at
https://github.com/lluiseriksson/cmp116-fluctuation-reduction-v2. Explicit
non-claims: we do not construct the interacting Wilson Hessian D2 SWilson (Ū ), the random-walk
decay estimate (2.16), Eq. (2.26), hraw , hRpoly , a continuum limit, or a mass gap.

1

Introduction, Scope, and Resolution of Version 1 Objections

Rigorous renormalization-group (RG) constructions of four-dimensional lattice Yang–Mills theory
in the Balaban programme [1, 2, 4, 3, 5] and Dimock’s modern exposition [6, 7, 8] partition
the lattice into small-field and large-field regions, eliminate linear block-averaging constraints,
integrate finite-dimensional fluctuation fields against conditioned Gaussian measures, and extract
1


Table 1: Complete point-by-point resolution of Version 1 [10] audit objections in Version 2.
Version 1 Issue /
Objection

Version 2 Mathematical Resolution Verification Artifact

False Eqs. (9)–(10):
Restored exact
omitted R, RT in M2.24
(RT c)T (In + RT AR)−1 (RT c) and
and omitted I + RT AR ≻ 0 In + RT AR ≻ 0 for rectangular R;
explicit R = 2, A = 0, r = 1
counterexample (Thm. 5.1).
Misplaced PZ0 on x and
Corrected physical cross-coupling
unbound x in Eq. (23)
Γflat = PZ0 ΠT K0 ΠPZ0c Rx (non-zero at
(vanishes as R → I)
Rx = I); rank-localized outer moment
for rank(Γ) ≤ |I(Z0 )| (Thms. 4.3, 5.3).
Missing α5 ≥ 0 in Eq. (11) Explicit α5 ≥ 0, 0 ≤ q < 1, 0 ≤ 2β < 1
and β ≥ 0 in Eq. (12)/(14) hypotheses throughout; α5 = −1
counterexample 4 > 2 (Thm. 5.2).
Overloaded C (I − EQ vs. Disjoint notation: Π := I − EQ,
C (k) ), inconsistent
covariance Σ = RRT (or symmetric PSD
coordEquiv, comma typo
root R = Σ1/2 ), bijection
∼
in Eq. (15)
ι:I−
→ EΛ × {1, . . . , Ng }.
Undefined
Explicit Balaban Q, E, Π and Hodge
Q, E, K0 , M, d, N ′ , Ng , CauchyRate,
K0 = d∗ d + ξdd∗ ; exact ∥Π∥2 = M d/2
7
9
and 10 –10 blowup in
(∀d ≥ 1), ∥K0 ∥2 ≤ 4d, ΠT (aQ∗ Q)Π = 0,
Eq. (22)
sharpening prefactor by 1.28 × 107 × at
d = 4, M = 2.
External unprinted Mathlib Standalone zero-Mathlib Lean 4.36.0
repo; unclear formalization project (47 audited theorems, printed
boundary
signatures in Sec. 7) + AST zero-float
Python/SymPy suite (7/7 pytest).

Lean: complete_the_square_rect,
v1_eq9_counterexample; Py Suite 3.

Lean: gammaFlat_a_independent,
outer_quad_form_bound; Py Suite 2
(Γv2 (I) ̸= 0 vs. Γv1 (I) = 0).
Lean: v1_eq11_negative_alpha5_
counterexample, negative_sign_
shifted_coercivity; Py Suite 3.
Notation list (Sec. 1); Thm. 2.4; Lean:
isometry_transport_preserves_
normSq.
Lean: Pi_normSq_le_exact, Pi_
normSq_sharp_witness, hodge_
identity_exact, gammaFlat_normSq_
le; Py Suites 1, 2, 4.
Public MIT repo + green CI; Table 3
separates Lean, Python, and analytic
layers.

polymer activities by multivariable Cauchy contour integration. In particular, equations (2.14) and
(2.20)–(2.26) of Balaban’s second paper [4] (CMP116) combine a finite geometric localization region
Z0 , a block-constraint elimination operator, a localized quadratic shift, and a two-stage Gaussian
integral into an explicit polymer-volume bound exp(ctot |Z0 |) free of ambient-volume factors.
Version 1 of this record [10] reported an initial Lean 4 formalization of these finite-dimensional
layers inside a large external repository, but hostile exact-PDF review revealed three material
objections and several severe clarity gaps: (i) the printed pushforward Gaussian majorant M2.24
omitted R and RT from the quadratic source term and omitted the positivity hypothesis I +RT AR ≻
0, making Eqs. (9)–(10) mathematically false; (ii) the sole functional domination premise Eq. (23)
left the outer variable x unquantified and placed PZ0 on x inside ⟨Γflat PZ0 x, b⟩ while Γflat already
contained PZ0c R on the right, causing the cross-term to vanish identically in the local limit R → I;
and (iii) almost all core objects (Q, E, K0 , M, d, N ′ , Ng , CauchyRate, ctot ), operator norms, and
Lean theorem signatures were omitted from the PDF, while C was severely overloaded for both
I − EQ and the covariance C (k) and Eq. (22) inflated the source prefactor beyond 3 × 109 .
Explicit epistemic scope and non-claims. This paper establishes a self-contained, formally
verified reduction of the finite-dimensional geometric, constraint-elimination, flat-Hessian, and
two-stage Gaussian layers of CMP116. It does not construct the second variation D2 SWilson (Ū ) of
the non-Abelian Wilson action at a nontrivial small background Ū , does not prove the random-walk
exponential decay estimate (2.16) of [4], and therefore does not prove the physical domination
premise (Dom), equation (2.26), hraw , hRpoly , a continuum limit, or a Yang–Mills mass gap. Related
finite-volume formalization studies in this programme appear in [12, 11, 9].
Canonical notation (disjoint symbols throughout). Fix integers d ≥ 1 (spatial dimension;
d ≥ 2 where indicated), M ≥ 2 (blocking factor), N ′ ≥ 1 (coarse torus side length), and Ng ≥ 1
(Lie algebra dimension, e.g., Ng = Nc2 − 1 for su(Nc )). Put L := M N ′ . The fine and coarse periodic
tori are Λ := (Z/LZ)d and Λ′ := (Z/N ′ Z)d , with oriented bond sets EΛ := Λ × {1, . . . , d} and
2


EΛ′ := Λ′ × {1, . . . , d}. Fine and coarse RNg -valued 1-cochains are Ω1 (Λ; RNg ) ∼
= REΛ ×{1,...,Ng }
1
′
E
×{1,...,N
}
d
N
′
′
∼
g
g
(dimension N := dL Ng ) and Ω (Λ ; R ) = R Λ
(dimension Nc := d(N )d Ng ), equipped
P
with the unweighted Euclidean ℓ2 inner product ⟨u, v⟩ = i ui vi and norm ∥u∥2 = ⟨u, u⟩1/2 ; all
matrix operator norms ∥T ∥2→2 := sup∥u∥2 =1 ∥T u∥2 are induced by ℓ2 . Throughout:
• Q : Ω1 (Λ; RNg ) → Ω1 (Λ′ ; RNg ) is Balaban’s overlapping linearized block-averaging constraint, E
is its sparse pivot right inverse, and Π := I − EQ is the oblique constraint-elimination projector
(never denoted C);
• Σ ∈ RN ×N is a symmetric positive semidefinite physical covariance operator, and R ∈ RN ×n is
a real covariance-root factor satisfying RRT = Σ (specializing to the unique symmetric PSD
square root R = Σ1/2 when n = N );
∼
• ι:I−
→ EΛ × {1, . . . , Ng } (I = {1, . . . , N }) is the fixed physical-to-scalar coordinate bijection;
2
• γn denotes the standard Gaussian probability measure (2π)−n/2 e−∥u∥2 /2 du on Rn .

2

Finite Physical Localization, Universal Core, and Isometric
Transport

Definition 2.1 (Coarse blocks and two-endpoint physical interior). For each coarse site y ∈ Λ′ ,
define the coarse block B(y) := {M y + r mod L : r ∈ {0, . . . , M − 1}d } ⊆ Λ, of cardinality |B(y)| =
M d . Each fine site x ∈ Λ belongs to a unique coarse block blk(x) ∈ Λ′ given coordinatewise by
S
blk(x)µ = ⌊xµ /M ⌋ ∈ Z/N ′ Z. For any subset of coarse blocks Z0 ⊆ Λ′ , let U (Z0 ) := y∈Z0 B(y) ⊆ Λ.
(i) A fine site x ∈ Λ is interior to Z0 , written x ∈ Intsite (Z0 ), if x ∈ U (Z0 ) and x ± eµ ∈ U (Z0 )
(mod L) for every µ ∈ {1, . . . , d}.
(ii) An oriented fine bond e = (x, µ) ∈ EΛ is two-endpoint interior to Z0 , written e ∈ Intbond (Z0 ),
if both endpoints x and x + eµ belong to Intsite (Z0 ).
For each fine site x ∈ Λ, define its closed neighborhood block hull NbBlk(x) := {blk(x)} ∪
{blk(x ± eµ ) : 1 ≤ µ ≤ d} ⊆ Λ′ , and for each bond e = (x, µ) ∈ EΛ , define BondBlk(e) :=
NbBlk(x) ∪ NbBlk(x + eµ ). Given a coarse block seed Dseed ⊆ Λ′ and a selected bond set P ⊆ EΛ ,
define
[
LocalizationCore(Dseed , P ) := Dseed ∪
BondBlk(e) ⊆ Λ′ .
(1)
e∈P

Remark 2.2 (Two-endpoint vs. one-endpoint interior). The two-endpoint convention
e ∈ Intbond (Z0 ) strictly strengthens the one-endpoint condition x ∈ Intsite (Z0 ): if x sits at distance
1 from the boundary of U (Z0 ), then x ∈ Intsite (Z0 ) while x + eµ may lie on the outer layer of U (Z0 )
with a neighbor outside U (Z0 ), so plaquettes incident to e would exit U (Z0 ). Requiring both
endpoints in Intsite (Z0 ) guarantees that every nearest-neighbor stencil of both endpoints remains
inside U (Z0 ) (Figure 2(a)).
Theorem 2.3 (Monotonicity, universal minimality, and volume-independent carrier cardinality).
For every coarse seed Dseed ⊆ Λ′ and bond set P ⊆ EΛ :
(a) Monotonicity: If Z1 ⊆ Z2 ⊆ Λ′ , then Intsite (Z1 ) ⊆ Intsite (Z2 ) and Intbond (Z1 ) ⊆ Intbond (Z2 ).
(b) Admissibility and universal minimality: For every subset W ⊆ Λ′ ,
LocalizationCore(Dseed , P ) ⊆ W ⇐⇒ Dseed ⊆ W and ∀e ∈ P, e ∈ Intbond (W ) .


(2)

In particular, Z0 = LocalizationCore(Dseed , P ) is the unique inclusion-least admissible coarse
region.
(c) Volume-independent carrier cardinality: Defining the physical scalar carrier I(Z0 ) := {i ∈ I :
bond(ι(i)) ∈ Intbond (Z0 )}, we have
|I(Z0 )| ≤ |Z0 | M d d Ng ,

(3)

independently of the ambient torus size N ′ . Moreover, since M ≥ 2 implies each fine site’s
±eν neighbors can cross at most one block face per direction ν, |NbBlk(x)| ≤ d + 1 and
| LocalizationCore(Dseed , P )| ≤ |Dseed | + (2d + 1)|P |.
3


Proof. (a) Follows directly from U (Z1 ) ⊆ U (Z2 ). (b) By (1), Dseed ⊆ LocalizationCore(Dseed , P ),
and for every e = (x, µ) ∈ P , every block in NbBlk(x) ∪ NbBlk(x + eµ ) belongs to
LocalizationCore(Dseed , P ), so x, x + eµ ∈ Intsite (LocalizationCore(Dseed , P )) and thus
e ∈ Intbond (LocalizationCore(Dseed , P )). Hence LocalizationCore(Dseed , P ) ⊆ W implies
the right-hand side of (2) by (a). Conversely, if Dseed ⊆ W and e = (x, µ) ∈ Intbond (W ) for
all e ∈ P , then x, x ± eν , x + eµ , x + eµ ± eν ∈ U (W ) for all ν, so BondBlk(e) ⊆ W for every
e ∈ P , giving LocalizationCore(Dseed , P ) ⊆ W . (c) Every x ∈ Intsite (Z0 ) lies in U (Z0 ), whose
size is |Z0 |M d . Each interior bond (x, µ) has x ∈ Intsite (Z0 ) and µ ∈ {1, . . . , d}, giving at most
|Z0 |M d d interior bonds and at most |Z0 |M d dNg bond-Lie pairs. For the block hull bound, write
xν = M yν + rν with rν ∈ {0, . . . , M − 1}; since M ≥ 2, at most one of rν = 0 or rν = M − 1
holds, so at most one of blk(x ± eν ) differs from blk(x). Thus |NbBlk(x)| ≤ d + 1, and since
blk(x) ∈ NbBlk(x + eµ ) (or blk(x + eµ ) ∈ NbBlk(x)), |BondBlk(e)| ≤ 2(d + 1) − 1 = 2d + 1.
Theorem 2.4 (Localization projector PZ0 and exact ℓ2 -isometric coordinate transport). Let S :=
I(Z0 ) ⊆ I, let PZ0 ∈ RN ×N be the diagonal matrix with (PZ0 )ii = 1i∈S , and put PZ0c := IN − PZ0 .
Let Uι : Ω1 (Λ; RNg ) → RI be the coordinate-reindexing linear map (Uι A)i := A(ι(i)). Then:
(a) PZT0 = PZ0 , PZ20 = PZ0 , PZ0 PZ0c = 0, v T PZ0 v =

2
2
2
i∈S vi = ∥PZ0 v∥2 , and ∥PZ0 v∥2 +

P

PZ0c v

2
2

=

∥v∥22 for all v ∈ RN (in particular ∥PZ0 ∥2→2 ≤ 1 and PZ0c
≤ 1).
2→2
(b) If Z0 is admissible for (Dseed , P ) (in particular Z0 = LocalizationCore(Dseed , P )), then
ι−1 (e, a) ∈ I(Z0 ) for every e ∈ P and every a ∈ {1, . . . , Ng }.
(c) UιT Uι = I, so Uι preserves Euclidean inner products, ℓ2 norms, operator norms, symmetry,
and positive definiteness identically: for any linear operator T on Ω1 (Λ; RNg ), its scalar
matrix Tmat := Uι T Uι−1 satisfies ∥Tmat ∥2→2 = ∥T ∥2→2 .
Proof. Parts (a) and (b) are immediate from the diagonal definition of PZ0 and Theorem 2.3(b).
For (c), Uι is a permutation matrix (represented in Lean 4 by permMatrix), hence orthogonal:
UιT Uι = I, which preserves inner products and induced ℓ2 operator norms without any dimensiondependent condition number.

3

Exact Balaban Block-Constraint Elimination and Sharp Norm
∥Π∥2→2 = M d/2

We now define Balaban’s overlapping flat block-averaging constraint Q and its sparse pivot right
inverse E explicitly, resolving the missing definitions of Version 1 [10] and establishing a strictly
sharper exact norm for Π = I − EQ valid in every dimension d ≥ 1.
Definition 3.1 (Balaban overlapping block-averaging Q, sparse pivot inverse E, and projector
Π). Let d ≥ 1, M ≥ 2, N ′ ≥ 1, L = M N ′ , and Ng ≥ 1. Acting identically on each Lie component
a ∈ {1, . . . , Ng }:
(i) The flat block-averaging constraint Q : Ω1 (Λ; RNg ) → Ω1 (Λ′ ; RNg ) is
−1
1 X MX
(QA)(y, µ, a) := d
A(x + seµ , µ, a)
M x∈B(y) s=0

(y ∈ Λ′ , µ ∈ {1, . . . , d}).

(4)

(ii) For each coarse bond (y, µ) ∈ EΛ′ , define its distinguished pivot fine bond
p(y, µ) := M y + (M − 1)eµ mod L, µ ∈ EΛ .


(5)

The sparse pivot right inverse E : Ω1 (Λ′ ; RNg ) → Ω1 (Λ; RNg ) is defined by
(

(EB)(z, µ, a) :=

M d−1 B(y, µ, a)
0

if (z, µ) = p(y, µ) for (the unique) y ∈ Λ′ ,
otherwise.
4

(6)


(iii) The constraint-elimination operator is Π := I − EQ : Ω1 (Λ; RNg ) → Ω1 (Λ; RNg ).
Lemma 3.2 (Exact kernel weights, row sums, column sums, and pivot isolation of Q). Writing
each fine site uniquely as z = M y0 + r mod L with y0 ∈ Λ′ and r ∈ {0, . . . , M − 1}d , the matrix
entry Q(y,µ),(z,µ) (identical across Lie components) satisfies:
(a) Nonnegativity and exact overlapping weights: Q(y,µ),(z,µ) ≥ 0, and for fixed z = M y0 + r,
the pairs (x, s) ∈ B(y) × {0, . . . , M − 1} with x + seµ ≡ z (mod L) consist of rµ + 1 pairs
when y = y0 (corresponding to 0 ≤ s ≤ rµ ) and M − 1 − rµ pairs when y = y0 − eµ (mod N ′ )
(corresponding to rµ + 1 ≤ s ≤ M − 1); if N ′ = 1, both cases coincide on y = 0 and sum to
M.
P
(b) Exact row sum: b∈EΛ Q(y,µ),b = M for every (y, µ) ∈ EΛ′ .
P
(c) Exact column sum: (y,µ)∈EΛ′ Q(y,µ),b = M −(d−1) for every b ∈ EΛ .
(d) Exact pivot isolation: For every (y, µ), (y ′ , µ′ ) ∈ EΛ′ ,
Q(y,µ), p(y′ ,µ′ ) = δ(y,µ),(y′ ,µ′ ) M −(d−1) .

(7)

Proof. (a) Given z = M y0 + r and s ∈ {0, . . . , M − 1}, the site x = z − seµ mod L has longitudinal
remainder rµ − s if s ≤ rµ (lying in B(y0 )) and M + rµ − s if s > rµ (lying in B(y0 − eµ )), while
all transverse coordinates remain unchanged in B(y0 ). Summing over all s yields exact counts
rµ + 1 (for y = y0 ) and M − 1 − rµ (for y = y0 − eµ ). (b) In (4), there are |B(y)| = M d sites x and
M steps s, each contributing M −d , so the row sum is M d · M · M −d = M . (c) Summing the two
contributions in (a) over y ∈ Λ′ gives ((rµ + 1) + (M − 1 − rµ ))/M d = M/M d = M −(d−1) (including
N ′ = 1). (d) At the pivot p(y ′ , µ′ ), rµ′ = M − 1, so M − 1 − rµ′ = 0 and rµ′ + 1 = M . Thus p(y ′ , µ′ )
appears with zero weight in every row (y, µ) ̸= (y ′ , µ′ ) and with weight M/M d = M −(d−1) in row
(y ′ , µ′ ).
Theorem 3.3 (Algebraic identities and block-pivot decomposition of (Q, E, Π)). For all d ≥
1, M ≥ 2, N ′ ≥ 1, Ng ≥ 1:
(a) QE = I, QΠ = 0, Π2 = Π, (EQ)2 = EQ, and ΠA = A ⇐⇒ QA = 0 (so ran(Π) = ker(Q)).
(b) Every non-pivot coordinate is preserved identically ((ΠA)(b) = A(b) for b ∈
/ Piv), and each
pivot coordinate changes by (ΠA)(p(y, µ), a) = A(p(y, µ), a) − M d−1 (QA)(y, µ, a).
(c) Ordering fine coordinates as RPiv ⊕RNonPiv (where Piv = {p(y, µ)}×{1, . . . , Ng }), the matrices
of EQ and Π take the exact block form
!

EQ =

I B
,
0 0

!

Π=

0 −B
,
0 I

(8)

where B ∈ RNc ×(N −Nc ) has nonnegative entries, every row sum of B equals M d − 1, and
every column sum of B equals 1.
Proof. (a) By (6) and (7), (QEB)(y, µ, a) = M −(d−1) · M d−1 B(y, µ, a) = B(y, µ, a), so QE = I.
Then QΠ = Q(I − EQ) = Q − (QE)Q = 0, Π2 = Π − EQΠ = Π, and ΠA = A ⇐⇒ EQA =
0 ⇐⇒ Q(EQA) = QA = 0. (b) Immediate from E being supported exclusively on Piv. (c) On
pivot columns, (EQ)p(y,µ),p(y′ ,µ′ ) = M d−1 Q(y,µ),p(y′ ,µ′ ) = δ(y,µ),(y′ ,µ′ ) . On non-pivot columns b ∈
/ Piv,
B(y,µ),b := M d−1 Q(y,µ),b ≥ 0, with row sum M d−1 M − 1 = M d − 1 (by Lemma 3.2(b),(d)) and
column sum M d−1 M −(d−1) = 1 (by Lemma 3.2(c)).
Theorem 3.4 (Exact volume-independent ℓ2 operator norms of E, Q, EQ, and Π). For all
d ≥ 1, M ≥ 2, N ′ ≥ 1, Ng ≥ 1 (with no d ≥ 3 restriction and no dependence on N ′ ):
(a) ∥EB∥2 = M d−1 ∥B∥2 for every B, hence ∥E∥2→2 = M d−1 .
(b) ∥QA∥22 ≤ M 2−d ∥A∥22 for every A, with equality at the constant cochain 1, hence ∥Q∥2→2 =
M 1−d/2 (contraction for all d ≥ 2, strict contraction iff d ≥ 3).
(c) ∥EQ∥2→2 = M d/2 exactly.

5


(d) Sharp exact norm of Π and ΠT : For every A, y ∈ Ω1 (Λ; RNg ),
∥ΠA∥22 ≤ M d ∥Anon ∥22 ≤ M d ∥A∥22 ,

ΠT y

2
2

≤ M d ∥y∥22 ,

(9)

with exact equality ∥ΠA∗ ∥22 = M d ∥A∗ ∥22 attained at the explicit non-pivot indicator A∗ := 1non
(A∗ |Piv = 0, A∗ |NonPiv = 1). Therefore,
∥Π∥2→2 = ΠT

2→2

= ∥EQ∥2→2 = M d/2 .

(10)

In particular, for every d ≥ 2 and M ≥ 2, M d/2 < 1 + M d−1 , strictly sharpening Version 1’s
bound ∥Π∥2→2 ≤ 1 + M d−1 (from 9 to 4 at d = 4, M = 2, and from 65 to 16 at d = 4, M = 4).
Proof. (a) Since pivot bonds are pairwise distinct, E T E = M 2(d−1) I. (b) By the Schur test (proved
over Q via weighted Cauchy–Schwarz in Lemma schur_normSq_bound) and Lemma 3.2(b)–(c),
∥QA∥22 ≤ (M · M −(d−1) ) ∥A∥22 = M 2−d ∥A∥22 . For A = 1, (Q1)(y, µ, a) = M , giving ∥Q1∥22 / ∥1∥22 =
(Nc M 2 )/(Nc M d ) = M 2−d . (c) Follows immediately from (a) and (b): ∥EQA∥2 = M d−1 ∥QA∥2 .
(d) Writing A = (Apiv , Anon ), Theorem 3.3(c) gives ΠA = (−BAnon , Anon ), so ∥ΠA∥22 = ∥BAnon ∥22 +
∥Anon ∥22 . Applying the Schur test to B (row sums M d − 1, column sums 1) yields ∥BAnon ∥22 ≤
(M d − 1) ∥Anon ∥22 , hence ∥ΠA∥22 ≤ M d ∥Anon ∥22 ≤ M d ∥A∥22 . For the witness A∗ = (0, 1non ),
B1non = (M d − 1)1piv , so
∥ΠA∗ ∥22 = Nc (M d − 1)2 + Nc (M d − 1) = M d · Nc (M d − 1) = M d ∥A∗ ∥22 .
For the transpose ΠT =
ΠT y

2
2

=


(yb − (B
b∈Piv
/

P

0 0
−B T I


(and directly over Q without invoking adjoint duality!), we have

Ty
2
d
piv )b ) . Setting α := M − 1 ≥ 1 and using the exact Young identity

(u − v)2 + α(u + α−1 v)2 = (1 + α)u2 + (1 + α−1 )v 2 = M d u2 + (M d /α)v 2 ,
2

together with the Schur bound on B T (row sums 1, column sums α) giving B T ypiv ≤ α ∥ypiv ∥22 ,
2
yields
2
Md
ΠT y ≤ M d ∥ynon ∥22 +
· α ∥ypiv ∥22 = M d ∥y∥22 .
2
α
Finally, d ≤ 2(d − 1) for d ≥ 2 implies M d ≤ M 2(d−1) < (1 + M d−1 )2 .
Remark 3.5 (Relation to Kato’s oblique-projection norm identity). The equality ∥I − EQ∥2→2 =
∥EQ∥2→2 is a concrete instance of Kato’s identity ∥I − P ∥2→2 = ∥P ∥2→2 for nontrivial oblique
projections P 2 = P on Hilbert space [13]. In our pivot basis (8), both norms equal (1+∥B∥22→2 )1/2 =
M d/2 explicitly, avoiding any spectral decomposition.

4

Discrete Hodge Identity, Sharp Flat Hessian, and Physical CrossCoupling Γflat

Definition 4.1 (Flat lattice exterior derivative, co-differential, and flat Hessian). On the periodic
torus Λ = (Z/LZ)d (L = M N ′ ≥ 2, acting componentwise on RNg ):
(i) For each oriented plaquette p = (x; µ, ν) (1 ≤ µ < ν ≤ d), the discrete exterior derivative is
(dA)(x; µ, ν) := A(x, µ) + A(x + eµ , ν) − A(x + eν , µ) − A(x, ν).
(ii) For each site x ∈ Λ, the discrete co-differential (divergence) is (d∗ A)(x) :=

A(x − eµ , µ) .

6

Pd

µ=1 A(x, µ) −


(iii) The flat Wilson + gauge-fixing + block-penalty Hessian for gauge parameter ξ ∈ [0, 1] and
penalty a ∈ R is
∆flat (ξ, a) := K0 (ξ) + aQ∗ Q,

K0 (ξ) := d∗ d + ξ dd∗ .

(11)

Pure flat Wilson corresponds to ξ = 0 (K0 (0) = d∗ d), while Feynman-gauge flat Wilson
corresponds to ξ = 1 (K0 (1) = ∆1 , the componentwise scalar lattice Laplacian).
Theorem 4.2 (Discrete Hodge identity and sharp flat Hessian norm). For every d ≥ 1, L =
M N ′ ≥ 1, and A ∈ Ω1 (Λ; RNg ):
(a) Exact discrete Hodge identity:
∥dA∥22 + ∥d∗ A∥22 =

d X
d
XX

∥A(x + eν , µ) − A(x, µ)∥22 = ⟨A, ∆1 A⟩ .

(12)

x∈Λ µ=1 ν=1

(b) Sharp bound on K0 (ξ): For every ξ ∈ [0, 1], K0 (ξ) is symmetric positive semidefinite and
satisfies
0 ≤ ⟨A, K0 (ξ)A⟩ ≤ 4d ∥A∥22 ,
∥K0 (ξ)∥2→2 ≤ 4d.
(13)
∗
When d ≥ 2 and L is even,
P ∥d d∥2→2 = 4d is exact, attained on the divergence-free checkerboard
mode A(x, µ) = (−1) ν xν vµ with v1 = 1, v2 = −1, and vµ = 0 (µ ≥ 3).
(c) Sharp flat Hessian bound: Combining (b) with ∥Q∗ Q∥2→2 = ∥Q∥22→2 = M 2−d yields

∥∆flat (ξ, a)∥2→2 ≤ 4d + |a| M 2−d .

(14)

Proof. (a) Summing over all ordered pairs (µ, ν) ∈ {1, . . . , d}2 gives
2 ∥dA∥22 =

X

∥(A(x + eν , µ) − A(x, µ)) − (A(x + eµ , ν) − A(x, ν))∥22

x,µ,ν

= 2 ⟨A, ∆1 A⟩ − 2

X

Cµ,ν ,

µ,ν

where Cµ,ν := x ⟨A(x + eν , µ) − A(x, µ), A(x + eµ , ν) − A(x, ν)⟩. Expanding the squared diverP P
gence ∥d∗ A∥22 = µ,ν x ⟨A(x, µ) − A(x − eµ , µ), A(x, ν) − A(x − eν , ν)⟩ into four bilinear sums
and applying periodic translation invariance x 7→ x + eν , x 7→ x + eµ , and x 7→ x + eµ + eν
P
shows term-by-term that ∥d∗ A∥22 = µ,ν Cµ,ν , establishing (12). (b) Since ξ ≤ 1 and ∥d∗ A∥22 ≥ 0,
⟨A, K0 (ξ)A⟩ = ∥dA∥22 + ξ ∥d∗ A∥22 ≤ ⟨A, ∆1 A⟩. Applying (u − v)2 ≤ 2u2 + 2v 2 to each term of (12)
and using translation invariance gives ⟨A, ∆1 A⟩ ≤ 4d ∥A∥22 . Since K0 (ξ) is symmetric positive
semidefinite, its ℓ2 operator norm equals sup∥A∥2 =1 ⟨A, K0 (ξ)A⟩ ≤ 4d. For the checkerboard mode
P

P

with d ≥ 2 and even L, A(x ± eν , µ) = −A(x, µ) for every ν, so (d∗ A)(x) = 2(−1) xν µ vµ = 0
P
and ∥dA∥22 = ⟨A, ∆1 A⟩ = x,µ,ν (2A(x, µ))2 = 4d ∥A∥22 . (c) Follows by the triangle inequality and
Theorem 3.4(b).
P

Theorem 4.3 (Exact annihilation of aQ∗ Q and corrected physical cross-coupling Γflat ). Let Z0 ⊆ Λ′
be any coarse region, PZ0 and PZ0c = IN − PZ0 its scalar localization projectors, and Rx ∈ RN ×Nout
an outer covariance-root matrix. Define the physical flat cross-coupling operator
Γflat (Z0 ; ξ, Rx ) := PZ0 ΠT ∆flat (ξ, a)ΠPZ0c Rx .

(15)

Then:
(a) Exact annihilation of the block penalty: Because QΠ = 0, we have ΠT (aQ∗ Q)Π =
a(QΠ)T (QΠ) = 0 identically for all a ∈ R, hence Γflat (Z0 ; ξ, Rx ) = PZ0 ΠT K0 (ξ)ΠPZ0c Rx is
completely independent of a.
(b) Exact rank localization: ran(Γflat (Z0 ; ξ, Rx )) ⊆ ran(PZ0 ), hence rank(Γflat (Z0 ; ξ, Rx )) ≤
|I(Z0 )| ≤ |Z0 |M d dNg .
7


(b) Flat Cross-Coupling Prefactor (104–108 × Sharpening)

(a) Exact Constraint-Elimination Norm ‖Π‖2 → 2
v1 bound 1 + M d − 1 (d = 4)

1013

v2 exact M d/2 (d = 4)
v1 bound 1 + M d − 1 (d = 3)

Cross-coupling prefactor (log scale)

Operator norm ‖Π‖2 → 2 (log scale)

102

v2 exact M d/2 (d = 3)

101

d = 4, M = 2: 9 → 4
3

2

4

v1 prefactor (1 + M d − 1)2‖Δflat‖v1 (a = 1)

5.2e8×

v2 exact 4dM d (a-independent)

1011
3.3e6×

1.3e7×

d=3
M=4

d=4
M=2

109
3.3e5×

107
7.9e3×

105

103

101

5

d=2
M=2

Blocking factor M

d=3
M=2

d=4
M=4

Figure 1: Quantitative sharpening from Version 1 [10] to Version 2. (a) Exact constraint-elimination
norm ∥Π∥2→2 = M d/2 (Theorem 3.4) versus Version 1’s bound 1 + M d−1 . (b) Combined flat
cross-coupling prefactor 4dM d (Theorem 4.3, a-independent) versus Version 1’s (1 + M d−1 )2 ((4d)2 +
4 + |a|M 2 )(2(3M + 1))d d at a = 1, achieving a 1.28 × 107 -fold reduction at d = 4, M = 2 and a
5.20 × 108 -fold reduction at d = 4, M = 4.
Table 2: Exact rational comparison of Version 1 [10] vs. Version 2 operator bounds (a = 1; verified
in src/exact_verify.py Suite 4).
d

M

v1 ∥Π∥

v2 ∥Π∥

2

v1 ∥∆flat ∥

v2 ∥∆flat ∥

v1 Γ prefactor

v2 4dM d (gain)

2
2
2
3
3
3
4
4
4

2
3
4
2
3
4
2
3
4

3
4
5
5
10
17
9
28
65

4
9
16
8
27
64
16
81
256

28,224
61,600
113,568
1,251,264
3,768,000
8,647,392
40,567,296
172,160,000
504,501,504

9
9
9
25/2
37/3
49/4
65/4
145/9
257/16

254,016
985,600
2,839,200
31,281,600
376,800,000
2,499,096,288
3,285,950,976
134,973,440,000
2,131,518,854,400

32 (7,938×)
72 (13,688×)
128 (22,181×)
96 (325,850×)
324 (1.16 × 106 ×)
768 (3.25 × 106 ×)
256 (1.28 × 107 ×)
1,296 (1.04 × 108 ×)
4,096 (5.20 × 108 ×)

(c) Sharp volume-independent operator norm: For all d ≥ 1, M ≥ 2, N ′ ≥ 1, ξ ∈ [0, 1],
∥Γflat (Z0 ; ξ, Rx )∥2→2 ≤ 4dM d ∥Rx ∥2→2 .

(16)

(d) Resolution of the Version 1 local-limit defect: At Rx = IN , Γflat (Z0 ; ξ, IN ) =
PZ0 ΠT K0 (ξ)ΠPZ0c is generically non-zero (representing the boundary coupling across
∂Z0 ), whereas Version 1’s operator ΠT ∆flat ΠPZ0c RPZ0 vanishes identically at R = IN because
PZ0c PZ0 = 0.
Proof. (a) Immediate from Theorem 3.3(a). (b) Immediate since PZ0 sits on the left. (c) By
Theorems 2.4(a), 3.4(d), and 4.2(b):
∥Γflat ∥2→2 ≤ ∥PZ0 ∥2→2 ΠT

2→2
d/2

≤ 1 · M d/2 · 4d · M

∥K0 (ξ)∥2→2 ∥Π∥2→2 PZ0c

2→2

∥Rx ∥2→2

· 1 · ∥Rx ∥2→2 = 4dM d ∥Rx ∥2→2 .

(d) Verified explicitly by exact rational arithmetic in Suite 2 on (d, M, N ′ ) = (2, 2, 3) with Z0 =
{0, 1}2 , where PZ0 ΠT K0 (0)ΠPZ0c ̸= 0 while ΠT K0 (0)ΠPZ0c IPZ0 = 0.

8


5

Corrected Complex Gaussian Calculus and Rank-Localized
Sylvester Bounds

We now correct Eqs. (9)–(12) of Version 1 [10], state all positivity and sign hypotheses explicitly,
and prove the unified rank-localized Sylvester determinant and outer Gaussian moment bounds.
Theorem 5.1 (Exact complex pushforward Gaussian integral and corrected majorant M2.24 ).
Let R ∈ Rm×n be any real (possibly rectangular) matrix, let A ∈ Rm×m be real symmetric such
that H := In + RT AR ≻ 0 (strictly positive definite), and let c ∈ Cm with bilinear pairing
P
cT b = m
j=1 cj bj .
(a) Exact algebraic completion of the square: For every u ∈ Rn and r ∈ Rm , setting v ∗ :=
H −1 RT r,
1
1
1
− ∥u∥22 − (Ru)T A(Ru) + rT (Ru) = − (u − v ∗ )T H(u − v ∗ )
2
2
2
(17)
1
+ (RT r)T H −1 (RT r).
2
(b) Exact complex pushforward evaluation: With respect to the pushforward measure R∗ γn on
Rm ,
1
exp − bT Ab + cT b d(R∗ γn )(b) = det(In + RT AR)−1/2
m
2
R


1
× exp (RT c)T (In + RT AR)−1 (RT c) .
2


Z


(18)

(c) Corrected modulus majorant M2.24 and domination principle: Define


M2.24 (R, A, c) := det(In + RT AR)−1/2 exp


1
Re (RT c)T (In + RT AR)−1 (RT c) .
2


(19)

Then the modulus of (18) equals M2.24 (R, A, c). Moreover, for any measurable f : Rm → C
and real vector r ∈ Rm satisfying |f (b)| ≤ exp(− 12 bT Ab + rT b) for (R∗ γn )-almost every
b ∈ Rm ,
Z
Rm


f (b) d(R∗ γn )(b) ≤ M2.24 (R, A, r) = det(H)−1/2 exp

1 T T −1 T
(R r) H (R r) .
2


(20)

(d) Disproof of Version 1 Eqs. (9)–(10): Version 1 omitted RT and R in (19). For m = n = 1,
R = 2, A = 0, r = 1, and f (b) = eb , the true integral equals e2 , whereas Version 1’s printed
formula returns e1/2 < e2 . Equation (19) evaluates to exp( 12 (2 · 1)2 ) = e2 identically.
Proof. (a) Expanding (u − v ∗ )T H(u − v ∗ ) = uT Hu − 2uT (Hv ∗ ) + (v ∗ )T Hv ∗ with Hv ∗ =
RT r and uT Hu = ∥u∥22 + (Ru)T A(Ru) gives (17) identically (formalized over Q in
complete_the_square_rect).
(b) By definition of pushforward, the left-hand side of (18)
R
1 T T
equals Rn exp(− 2 u R ARu + (RT c)T u) dγn (u). Diagonalize the real symmetric positive definite
matrix H = In + RT AR = OT diag(λ1 , . . . , λn )O with O ∈ O(n) and λj > 0. Setting y = Ou and
w = ORT c ∈ Cn , the integral factors into n one-dimensional Gaussian integrals:
2

n Z
Y
e−λj yj /2+wj yj

√

j=1 R

2π

dyj =

n
Y
−1/2 wj2 /(2λj )

λj

e

= det(H)

j=1
2

2

−1/2

1
exp wT Λ−1 w ,
2


where the 1D identity R (2π)−1/2 e−λy /2+wy dy = λ−1/2 ew /(2λ) holds for real w by completing
the square and extends to all w ∈ C by analytic continuation (both sides are entire functions
of w). Substituting wT Λ−1 w = (RT c)T H −1 (RT c) yields (18). (c) Taking moduli
in (18) gives
R
M
(R,
A,
c)
directly
since
det(H)
>
0.
Under
the
real
domination
bound,
|
f
d(R∗ γn )| ≤
R 2.24
R
1 T
T
|f | d(R∗ γn ) ≤ exp(− 2 b Ab + r b) d(R∗ γn )(b) = M2.24 (R, A, r). (d) Direct substitution.
R

9


5.1

Two formalization-exposed structural pitfalls

Formalization confirms two structural pitfalls already highlighted in Version 1 and now proved
cleanly:
(i) Integrate before taking the norm: For any non-zero source vector w = RT Γx ̸= 0,
supu∈Rn exp(⟨w, u⟩) = +∞ along the ray u = tw (t → +∞). Thus no uniform pointwise-in-b
bound on the bilinear source factor exists before inner integration; one must apply (20) after
integrating against R∗ γn , preserving Gaussian damping.
(ii) Negative localized quadratic sign A = −α5 PZ0 : The localized small-field factor
exp(+ α25 ∥PZ0 b∥22 ) corresponds in (18) to the negative semidefinite matrix A = −α5 PZ0
(α5 ≥ 0), not a positive semidefinite matrix.
Thus the positivity obligation is
In −α5 RT PZ0 R ≻ 0. Whenever Σ = RRT (in particular, when R = Σ1/2 is the symmetric PSD
square root, so RT = R and R2 = Σ), the C ∗ -norm identity ∥R∥22→2 = RRT
= ∥Σ∥2→2
2→2
yields the explicit coercivity criterion below.
Theorem 5.2 (Negative-sign coercivity and rank-localized rectangular Sylvester determinant
bound). Let S := I(Z0 ) ⊆ {1, . . . , N } with canonical coordinate inclusion ιS : RS ,→ RN (PS =
ιS ιTS , ιTS ιS = I|S| ). Let R ∈ RN ×n , α5 ≥ 0, and q := α5 ∥R∥22→2 < 1. Then:
(a) Coercivity and inverse quadratic bound: Putting H := In − α5 RT PS R, for every u, w ∈ Rn ,
uT Hu ≥ (1 − q) ∥u∥22 ,

wT H −1 w ≤

1
∥w∥22 .
1−q

(21)

(b) Rectangular Sylvester determinant localization:
det(In − α5 RT PS R) = det(I|S| − α5 ιTS RRT ιS ),

(22)

and since 0 ≤ α5 implies 0 ⪯ α5 ιTS RRT ιS ⪯ qI|S| ,
(1 − q)|S| ≤ det(In − α5 RT PS R) ≤ 1,
det(In − α5 RT PS R)−1/2 ≤ (1 − q)−|S|/2 ≤ exp(cdet |Z0 |),
M d dN


(23)


g
1
where cdet :=
ln 1−q
≥ 0.
2
(c) Necessity of α5 ≥ 0: If α5 < 0, (23) fails even when q < 1: for |S| = 2, R = diag(1, 0), and
α5 = −1, we have q = −1 < 1, yet (1 − q)|S| = 4 > 2 = det(I2 − α5 RT PS R).

Proof. (a) Since α5 ≥ 0 and ∥PS Ru∥22 ≤ ∥Ru∥22 ≤ ∥R∥22→2 ∥u∥22 , we obtain uT Hu = ∥u∥22 −
α5 ∥PS Ru∥22 ≥ (1 − q) ∥u∥22 . For the inverse bound (proved without square roots in Lean 4
as inverse_coercivity_quad_bound), set c := 1 − q > 0 and v := H −1 w, so Hv = w and
c ∥v∥22 ≤ v T Hv = wT v; then
0 ≤ ∥cv − w∥22 = c2 ∥v∥22 − 2c(wT v) + ∥w∥22
≤ c(wT v) − 2c(wT v) + ∥w∥22 = ∥w∥22 − c(wT v),
giving wT H −1 w = wT v ≤ c−1 ∥w∥22 . (b) Let U := α5 RT ιS ∈ Rn×|S| and V := ιTS R ∈ R|S|×n .
I U
Comparing the two Schur-complement factorizations of Vn I|S| gives det(In −U V ) = det(I|S| −V U ),
which is (22). Because α5 ≥ 0, the |S|×|S| symmetric matrix KS := α5 ιTS RRT ιS satisfies 0 ⪯ KS ⪯
Q|S|
α5 ∥R∥22→2 I|S| = qI|S| , so every eigenvalue µj of KS lies in [0, q], giving (1−q)|S| ≤ j=1 (1−µj ) ≤ 1.
d

Since 0 ≤ q < 1, (1 − q)−1/2 ≥ 1, so (3) yields (1 − q)−|S|/2 ≤ (1 − q)−|Z0 |M dNg /2 = exp(cdet |Z0 |).
(c) Direct evaluation.
Theorem 5.3 (Unified rank-localized outer Gaussian moment). Under the hypotheses of Theorem 5.2, let Γ ∈ RN ×Nout satisfy rank(Γ) ≤ r (in particular r = |S| = |I(Z0 )| whenever Γ = PS Γ0
10


is left-localized, as in (15), or whenever Γ = Γ0 PS is right-localized). Define the symmetric positive
semidefinite matrix
Qout := ΓT R(In − α5 RT PS R)−1 RT Γ ∈ RNout ×Nout .
Suppose β ≥ 0 satisfies ∥Qout ∥2→2 ≤ 2β < 1 (for which
rank(Qout ) ≤ r and

(24)

∥R∥22→2 ∥Γ∥22→2
≤ 2β < 1 suffices).
1−q

1
exp xT Qout x dγNout (x) = det(INout − Qout )−1/2 ≤ (1 − 2β)−r/2 .
N
2
R out


Z


When r = |I(Z0 )|, (3) implies (1 − 2β)−|I(Z0 )|/2 ≤ exp(cG |Z0 |) with cG :=

M d dNg
1
ln 1−2β
2


Then

(25)


≥ 0.

Proof. Since Qout = ΓT RH −1 RT Γ with H −1 ≻ 0, Qout is real symmetric positive semidefinite of
rank k := rank(Qout ) ≤ rank(Γ) ≤ r. By (21), for every x ∈ RNout ,
xT Qout x = (RT Γx)T H −1 (RT Γx) ≤

2
∥R∥22→2 ∥Γ∥22→2
1
RT Γx ≤
∥x∥22 .
2
1−q
1−q

Orthogonally diagonalizing Qout = OT diag(λ1 , . . . , λk , 0, . . . , 0)O with 0 < λj ≤ ∥Qout ∥2→2 ≤ 2β <
1 and applying Theorem 5.1(b) with R = INout , A = −Qout , and c = 0 gives


Z
RNout

exp

k
Y
1 T
(1 − λj )−1/2 ≤ (1 − 2β)−k/2 ≤ (1 − 2β)−r/2 ,
x Qout x dγNout (x) =
2
j=1


where the final inequality uses 0 ≤ 2β < 1 =⇒ (1 − 2β)−1/2 ≥ 1 and k ≤ r.

6

Self-Contained Flat-Sector Reduction Theorem and Satisfiability
Analysis

We now assemble Sections 2–5 into a fully quantified, self-contained terminal reduction theorem for
the finite CMP116 contour term.
Definition 6.1 (Explicit CMP116 two-stage contour functional). Fix finite lattice parameters
(d, M, N ′ , Ng ) with d ≥ 1, M ≥ 2, N ′ ≥ 1, Ng ≥ 1, localization data (Dseed , P ) with canonical
core Z0 := LocalizationCore(Dseed , P ), inner covariance-root R ∈ RN ×n , outer covariance-root
Rx ∈ RN ×Nout , gauge parameter ξ ∈ [0, 1], block-penalty parameter a ∈ R, coupling/decay scale
κ ≥ 0, Cauchy radii ρ∆ , ρY > 0, and integer extraction orders m∆ , mY ≥ 0. Let T (ρ∆ , ρY ) :=
{(ζ∆ , ζY ) ∈ C2 : |ζ∆ | = ρ∆ , |ζY | = ρY }, and let F : Ω → C be holomorphic on an open neighborhood
Ω ⊂ C2 of the closed bidisc D(0, ρ∆ ) × D(0, ρY ) such that for every (ζ∆ , ζY ) ∈ T (ρ∆ , ρY ),
F (ζ∆ , ζY ) =

Z
RNout

Wout (ζ∆ , ζY ; x)

Z


RN

fin (ζ∆ , ζY ; x, b) d(R∗ γn )(b) dγNout (x),

with measurable integrands Wout (ζ∆ , ζY ; ·) and fin (ζ∆ , ζY ; ·, ·).
extracted term is
1
termm∆ ,mY (F ) :=
(2πi)2

I

The finite CMP116 contour-

F (ζ∆ , ζY )
m∆ +1 mY +1 dζ∆ dζY .
|ζY |=ρY ζ∆
ζY

I

|ζ∆ |=ρ∆

(26)

(27)

Theorem 6.2 (Physical-constraint Gaussian reduction in the flat sector). Under Definition 6.1, set
Γ := κ Γflat (Z0 ; ξ, Rx ) = κPZ0 ΠT K0 (ξ)ΠPZ0c Rx (which equals κPZ0 ΠT ∆flat (ξ, a)ΠPZ0c Rx for every
a ∈ R by Theorem 4.3(a)), and assume:
(i) Inner and outer smallness: α5 ≥ 0, q := α5 ∥R∥22→2 < 1, and
2β :=

κ2 (4dM d )2 ∥R∥22→2 ∥Rx ∥22→2
< 1.
1−q
11

(28)


(ii) Uniform outer weight bound: There exists Mout ≥ 0 such that |Wout (ζ∆ , ζY ; x)| ≤ Mout for
all (ζ∆ , ζY ) ∈ T (ρ∆ , ρY ) and γNout -a.e. x ∈ RNout .
(iii) Physical Gaussian domination premise (Dom): For every (ζ∆ , ζY ) ∈ T (ρ∆ , ρY ), γNout -a.e.
x ∈ RNout , and (R∗ γn )-a.e. b ∈ RN ,


|fin (ζ∆ , ζY ; x, b)| ≤ exp

α5
∥PZ0 b∥22 + ⟨Γx, b⟩ .
2


(29)

Then the finite contour term (27) satisfies the explicit volume-independent and a-independent bound
∆ −mY
| termm∆ ,mY (F )| ≤ ρ−m
ρY
Mout exp(ctot |Z0 |),
∆

where
ctot := cdet + cG =

M d dNg
1
ln
2
1−q
 


+ ln


1
1 − 2β


(30)

≥ 0.

(31)

Proof. Fix (ζ∆ , ζY ) ∈ T (ρ∆ , ρY ). For γNout -a.e. x ∈ RNout , apply Theorem 5.1(c) with A = −α5 PZ0
and r = Γx ∈ RN (valid since In − α5 RT PZ0 R ⪰ (1 − q)In ≻ 0 by Theorem 5.2(a)):


Z
RN

fin (ζ∆ , ζY ; x, b) d(R∗ γn )(b) ≤ det(In − α5 RT PZ0 R)−1/2 exp

1 T
x Qout x ,
2


where Qout = ΓT R(In − α5 RT PZ0 R)−1 RT Γ. By Theorem 4.3(b)–(c), rank(Γ) ≤ |I(Z0 )| and
∥Γ∥2→2 ≤ κ · 4dM d ∥Rx ∥2→2 , so ∥Qout ∥2→2 ≤ 2β < 1. Integrating against γNout (x) with hypothesis (ii) and applying Theorems 5.2(b) and 5.3 gives
|F (ζ∆ , ζY )| ≤ Mout (1 − q)−|I(Z0 )|/2 (1 − 2β)−|I(Z0 )|/2 ≤ Mout exp(ctot |Z0 |).
Finally, parametrizing ζ∆ = ρ∆ eiθ1 and ζY = ρY eiθ2 (θ1 , θ2 ∈ [0, 2π]) in (27) gives
| termm∆ ,mY (F )| ≤

1
(2π)2

Z 2πZ 2π
0

0

|F (ρ∆ eiθ1 , ρY eiθ2 )|
∆ −mY
dθ1 dθ2 ≤ ρ−m
ρY Mout exp(ctot |Z0 |).
∆
∆ mY
ρm
ρ
Y
∆

Explicit satisfiability threshold and quantitative interpretation. Condition (28) holds if
and only if
√
1−q
κ < κmax :=
.
(32)
d
4dM ∥R∥2→2 ∥Rx ∥2→2
Table 4 records four exact rational scenarios (verified in src/exact_verify.py Suite 5) where
0 ≤ q < 1, 0 ≤ 2β < 1, and exact rational upper bounds on cdet , cG , ctot (using ln(1/(1 − x)) ≤
x/(1 − x) for x ∈ [0, 1)) hold unconditionally. Crucially, even after our 1.28 × 107 -fold sharpening
at d = 4, M = 2, setting κ = 1 with O(1) covariances (∥R∥ = ∥Rx ∥ = 1) still violates (32)
because 4dM d = 256 > 1. This quantitatively isolates why Balaban’s spatial exponential decay
estimate (2.16) across the buffer collar between Z0 and Z0c (supplying κ ∼ c0 e−δ0 M/3 +c1 (α0 +α1 ) ≪
1/256) is analytically indispensable for O(1) physical covariances.

7

Standalone Lean 4.36.0 Formalization, Zero-Float Verification,
and Formalization Boundary

Unlike Version 1 (which referenced an external Mathlib repository without printing theorem signatures), Version 2 ships a completely self-contained, zero-Mathlib Lean 4.36.0 project (lean/CMP116
FluctuationReduction.lean and lean/AuditAxioms.lean) paired with an AST-audited zerofloating-point Python/SymPy verification suite (src/ast_zero_float_audit.py, src/exact_
verify.py, tests/test_exact_verify.py) under the MIT license at https://github.com
/lluiseriksson/cmp116-fluctuation-reduction-v2.
12


(b) Admissible Domain [0, 1)2 & Normalized Rate

(a) Two-Endpoint Interior Intbond(Z0) & Collar

1.00

Boundary collar (Γflat coupling)

0.75

Collar sites in U(Z0) ∖ Intsite(Z0)

Outer quadratic parameter 2β

7

Fine coordinate x2 (M = 2)

1.
50

0.8

6
5
4
3
2

2.00

0.7
1.50
0.5
0

0.6

1.00
0.5
0.75

0.4
0.
25

0.50

0.3

0.25

0.2

1

0.
10

0.1

Verified rational
scenarios (Table 4)

0

0.10

0.0
0

1

2

3

4

5

6

7

3.00

ctot/(M ddNg)

Two-endpoint interior Intbond(Z0)

0.00
0.0

0.1

Fine coordinate x1 (M = 2)

0.2

0.3

0.4

0.5

0.6

0.7

0.8

Inner shift parameter q = α5‖R‖22 → 2

Figure 2: (a) Two-dimensional slice (M = 2, N ′ = 4) of coarse region Z0 (shaded blue), two-endpoint
interior bonds Intbond (Z0 ) (thick navy), boundary collar bonds carrying the non-vanishing flat crosscoupling Γflat (dashed orange), and exterior Z0c . (b) Admissible smallness domain (q, 2β) ∈ [0, 1)2
1
and contour lines of the normalized per-coordinate rate ctot /(M d dNg ) = 12 ln (1−q)(1−2β)
, with the
four exact rational verified scenarios from Table 4 marked in red.
• Lean 4.36.0 audit: All 47 audited theorems (4 exact-rational core lemmas and 43 domain theorems) build with lake build under -DwarningAsError=true with 0 errors, 0 warnings, 0 sorry, and 0 native_decide. Running lake env lean -DwarningAsError=true
lean/AuditAxioms.lean confirms every endpoint depends strictly on standard axioms within
[propext, Classical.choice, Quot.sound].
• AST zero-float Python/SymPy audit: src/ast_zero_float_audit.py statically verifies
zero floating-point literals, calls, or numeric libraries in src/exact_verify.py and tests/test_
exact_verify.py. All 5 exact suites (7/7 pytest -W error) pass, confirming: (i) exact
matrices Q, E, Π and exact SymPy eigenvalues ∥Q∥22 = M 2−d and ∥Π∥22 = M d on concrete
periodic tori; (ii) exact discrete Hodge identity d∗ d + dd∗ = ∆1 , checkerboard eigenvalue 4d,
ΠT (aQ∗ Q)Π = 0, and Γv2 (I) ̸= 0 vs. Γv1 (I) = 0 on (d, M, N ′ ) = (2, 2, 3); (iii) exact rectangular
Sylvester determinants (detin = 17129/20736, detout = 4742333166743/4834488960000) and
both Version 1 counterexamples; (iv) all entries of Tables 2 and 4; and (v) exhaustive subset
verification of universal minimality (2) over all 24 subsets on (d, M, N ′ ) = (2, 2, 2).
Selected Lean 4.36.0 theorem signatures. For direct auditability from this manuscript, the
principal Lean 4.36.0 endpoints in CMP116FluctuationReduction have the exact signatures:
localizationCore_subset_iff_admissible :
(forall b, L.localizationCore D_seed P b -> W b) <->
((forall b, D_seed b -> W b) /\ forall e, P e -> L.bondInterior W e)
Pi_normSq_le_exact : normSq (matVec D.Pi A) <= D.Md * normSq A
Pi_normSq_sharp_witness : normSq (matVec D.Pi xStar) = D.Md * normSq xStar
PiT_normSq_le_exact : normSq (matVec (matT D.Pi) y) <= D.Md * normSq y
hodge_identity_exact :
T.twoCurlNormSq A + 2 * T.divNormSq A = 2 * T.dirichletEnergy A
constraint_annihilates_penalty :
matMul (matT D.Pi) (matMul (matScale a (matMul (matT D.Q) D.Q)) D.Pi)
= matZero D.nf D.nf
complete_the_square_rect :
-(normSq u) - dot (matVec R u) (matVec A (matVec R u)) + 2 * dot r (matVec R u)

13


Table 3: Formalization boundary and traceability map separating standalone zero-Mathlib
Lean 4.36.0 proofs, exact zero-float Python/SymPy checks, and real-analytic proofs in this
manuscript.
Paper Result

Lean 4.36.0 Theorem Name(s)
(Zero-Mathlib)

Zero-Float Python

Boundary / Scope

Core algebra &
Schur test

RatQ.weighted_cauchy_schwarz, schur_
normSq_bound, opbound_comp, pow_
monotone_unit_interval
siteInterior_mono, bondInterior_mono,
two_endpoint_implies_one_endpoint,
localizationCore_seed_subset,
localizationCore_bonds_interior,
localizationCore_subset_iff_admissible,
carrier_card_le_block_bound
proj_symm, proj_vec, proj_idem, proj_
comp_ortho, proj_quad_eq_subset_sum,
proj_pythagoras, proj_normSq_le,
isometry_transport_preserves_dot/
normSq
Q_mul_E_eq_I, Q_mul_Pi_eq_zero, Pi_idem,
Pi_fixed_iff_kerQ, Pi_preserves_
nonpivot, E_normSq_exact, Q_normSq_le/
sharp_witness, Pi_normSq_le_exact/
sharp_witness, PiT_normSq_le_exact, Pi_
normSq_improves_v1, oblique_proj_block_
norm_bound
hodge_identity_exact, dirichletEnergy_
le_4d, hodge_K0_le_4d, constraint_
annihilates_penalty, gammaFlat_a_
independent, gammaFlat_normSq_le

Implicit in Suites 1–5

100% Lean (Q, all m, n).

Exhaustive 24 check
(test_localization_
core)

100% Lean (arbitrary finite
incidence).

Suite 2 (PZ0 , PZ c )

100% Lean (Q, all N ).

Suite 1 (exact SymPy
matrices &
eigenvalues for 4 tori)

Lean proves all identities &
exact norms from
row/col/pivot axioms; Python
checks concrete tori.

Thm. 2.3 (Core &
|I(Z0 )|)

Thm. 2.4 (PZ0 &
ι)

Thms. 3.3–3.4
(Q, E, Π)

Thms. 4.2–4.3
(Hodge & Γflat )

Thms. 5.1–5.3
(Gaussian &
Sylvester)

Thm. 6.2
(Terminal bound)

complete_the_square_rect, v1_eq9_
counterexample, v1_eq11_negative_
alpha5_counterexample, negative_sign_
shifted_coercivity, inverse_coercivity_
quad_bound, outer_quad_form_bound,
sylvester_rank1_det2
terminal_product_rate_bound

0

Lean proves Hodge, quadratic
bound, annihilation, Γ norm;
symmetric PSD spectral norm
= numerical radius is
real-analytic.
Suite 3 (rectangular
Algebraic completion,
Sylvester detin , detout , coercivity, 2 × 2 Sylvester,
counterexamples)
and counterexamples in Lean;
Lebesgue Gaussian integrals
& real spectral theorem
proved analytically in Sec. 5.
Suite 5 (Table 4)
Product rate assembly in
Lean; multivariable Cauchy
contour integral proved
analytically in Sec. 6.

Suites 2, 4 (Hodge, 4d
witness, Γv2 (I) ̸= 0)

= -(dot (u - vStar) (matVec H (u - vStar))) + dot w (matVec Hinv w)
negative_sign_shifted_coercivity :
(1 - alpha5 * sigma) * normSq u
<= dot u (matVec (matSub (matI n) (matScale alpha5 (R^T * P_S * R))) u)
inverse_coercivity_quad_bound :
dot w (matVec Hinv w) <= inv c * normSq w
terminal_product_rate_bound :
pow (1 - q) (nZ0 * blockCap) * pow (1 - twoBeta) (nZ0 * blockCap)
<= pow (1 - q) cardS * pow (1 - twoBeta) cardS

8

Remaining Interacting-Hessian Frontier and Conclusion

The present Version 2 upgrade closes every algebraic, geometric, notational, and Gaussian-integration
defect identified in Version 1: it supplies complete definitions of (Q, E, Π, K0 , ∆flat , Γflat ), establishes
the sharp exact norm ∥Π∥2→2 = M d/2 across all d ≥ 1 and the a-independent cross-coupling bound
∥Γflat ∥2→2 ≤ 4dM d ∥Rx ∥2→2 (a > 1.28 × 107 -fold sharpening at d = 4, M = 2), restores the missing
R, RT factors and positivity/sign conditions in M2.24 and the rectangular Sylvester bound, resolves
the Version 1 local-limit vanishing defect of Γflat , and packages 47 audited standalone zero-Mathlib
Lean 4.36.0 theorems together with an AST-audited zero-float exact Python/SymPy verification
14


Table 4: Exact rational satisfiability scenarios for Theorem 6.2 (Ng = Nc2 − 1, verified in
up up
src/exact_verify.py Suite 5; cup
det , cG , ctot denote exact rational upper bounds via ln(1/(1−x)) ≤
x/(1 − x)).
Scenario

(d, M, Nc )

α5

∥R∥2

4D SU (2) M =2
4D SU (3) M =2
3D SU (2) M =2
4D SU (2) M =4

(4, 2, 2)
(4, 2, 3)
(3, 2, 2)
(4, 4, 2)

1/10
1/8
1/4
1/16

1/2
1/2
1/2
1/4

κ

q

2β

cup
det

κ2max

cup
G

cup
tot

1/256 1/20
5/19
19/327680
96/19
240/7
5232/133
1/300 1/16 16384/84375 15/262144 256/15 4194304/67991 80320256/1019865
1/128 1/8
9/56
7/18432
36/7
324/47
3960/329
1/2048 1/64
16/63
63/67108864 512/21
24576/47
540160/987

suite.
Crucially, this sharpening exposes the exact remaining analytic frontier of Balaban’s CMP116
large-field step without hiding any analytic estimate behind wrapper axioms. In the interacting
theory, the base point is a generally nontrivial small background gauge field Ū rather than the trivial
flat configuration U = 1. The differences between the interacting quadratic form, covariance, and
mixed source and their local counterparts generate remainders R1 , R2 , R3 requiring the random-walk
exponential decay estimate (Eq. (2.16) of [4]):
′

|Ri (b, b′ )| ≤ c0 e−δ0 M/3 + c1 (α0 + α1 ) e−δ0 d(b,b )/2 .


As our satisfiability threshold (32) shows quantitatively, deriving this exponential decay from
the non-Abelian Wilson Hessian D2 SWilson (Ū )—and thereby establishing the physical domination
premise (Dom) at O(1) covariances, Eq. (2.26), hraw , and hRpoly —remains the genuine open analytic
problem.
Reproducibility. All Lean 4.36.0 proofs, AST zero-float verification scripts, figure generators,
and exact rational data tables are publicly archived under the MIT license at https://github.c
om/lluiseriksson/cmp116-fluctuation-reduction-v2 (release v1.0.0):
lake build
lake env lean -DwarningAsError=true lean/AuditAxioms.lean
python src/ast_zero_float_audit.py && python src/exact_verify.py
pytest -W error -v

References
[1] Tadeusz Balaban. Averaging operations for lattice gauge theories. Communications in
Mathematical Physics, 98:17–51, 1985.
[2] Tadeusz Balaban. Renormalization group approach to lattice gauge field theories. I. generation
of effective actions in a small field approximation and a coupling constant renormalization in
four dimensions. Communications in Mathematical Physics, 109:249–301, 1987.
[3] Tadeusz Balaban. Convergent renormalization expansions for lattice gauge theories. Communications in Mathematical Physics, 119:243–285, 1988.
[4] Tadeusz Balaban. Renormalization group approach to lattice gauge field theories. II. cluster
expansions. Communications in Mathematical Physics, 116:1–22, 1988.
[5] Tadeusz Balaban. Large field renormalization. II. localization, exponentiation, and bounds for
the R operation. Communications in Mathematical Physics, 122:355–392, 1989.
[6] Jonathan Dimock. The renormalization group according to Balaban. I. small fields. Reviews
in Mathematical Physics, 25:1330010, 2013.
[7] Jonathan Dimock. The renormalization group according to Balaban. II. large fields. Journal
of Mathematical Physics, 54:092301, 2013.
15


[8] Jonathan Dimock. The renormalization group according to Balaban. III. convergence. Annales
Henri Poincaré, 15:2133–2175, 2014.
[9] Lluis Eriksson. The collapse: Machine-checked bond and site reflection positivity, coupling
sharpness, and Osterwalder–Schrader reconstruction for the coupled ZL
2 slice. AIRR.SCIENCE
record ARR-2026-223XBWQ8PQ8Z2RDS, 2026.
[10] Lluis Eriksson. Machine-checked CMP116 fluctuation reduction: Physical constraint coordinates and the interacting-Hessian frontier (version 1). AIRR.SCIENCE record ARR-2026151JHERTA88SSBWJ, 2026.
[11] Lluis Eriksson. A mechanized, non-circular renormalization-group interface for Wilson lattice
gauge correlators. AIRR.SCIENCE record ARR-2026-0WG9YDY5BA9S3RF4, 2026.
[12] Lluis Eriksson. The volume-uniform Poincaré walls: Machine-checked obstructions for flat and
fluctuation-sector block-Poincaré routes to Combes–Thomas coercivity in lattice Yang–Mills.
AIRR.SCIENCE record ARR-2026-3Q0VH7PMNV8C9VQE, 2026.
[13] Daniel B. Szyld. The many proofs of an identity on the norm of oblique projections. Numerical
Algorithms, 42:309–323, 2006.

16
