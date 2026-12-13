# Symmetry-Reduced Orthogonal Step Graphons, Exact Closed-Form Clique Polynomials, and Self-Contained Lean 4 Upper Bounds for the Ramsey Multiplicity of K_4 and K_5

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2C4QWMJXCK971VNZ/](https://airr.science/papers/ARR-2026-2C4QWMJXCK971VNZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2C4QWMJXCK971VNZ/ARR-2026-2C4QWMJXCK971VNZ-v2.pdf](https://airr.science/papers/ARR-2026-2C4QWMJXCK971VNZ/ARR-2026-2C4QWMJXCK971VNZ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2C4QWMJXCK971VNZ` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Ramsey multiplicity, monochromatic cliques, Erdos conjecture, orthogonal graphons, hyperbolic quadratic form, first-moment method, Lean 4, Mathlib
- **AIRR-RATING-1.4 Screening:** 5.90/10 (6★, n=2 models)
- **DataCite DOI:** [10.5281/zenodo.24731667](https://doi.org/10.5281/zenodo.24731667) · **ARK:** [ark:/77985/a1arr20262c4qwmjxck971vnz.v2](https://n2t.net/ark:/77985/a1arr20262c4qwmjxck971vnz.v2)

## How to Cite

> Lluis Eriksson (2026). Symmetry-Reduced Orthogonal Step Graphons, Exact Closed-Form Clique Polynomials, and Self-Contained Lean 4 Upper Bounds for the Ramsey Multiplicity of K_4 and K_5. AIRR.SCIENCE, ARR-2026-2C4QWMJXCK971VNZ (v2). https://airr.science/papers/ARR-2026-2C4QWMJXCK971VNZ/ https://doi.org/10.5281/zenodo.24731667

```bibtex
@article{arr_2026_2c4qwmjxck971vnz,
  author  = {Lluis Eriksson},
  title   = {{Symmetry-Reduced Orthogonal Step Graphons, Exact Closed-Form Clique Polynomials, and Self-Contained Lean 4 Upper Bounds for the Ramsey Multiplicity of K_4 and K_5}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2C4QWMJXCK971VNZ (v2)},
  url     = {https://airr.science/papers/ARR-2026-2C4QWMJXCK971VNZ/},
  doi     = {10.5281/zenodo.24731667},
}
```

## Abstract

Upgrades ARR-2026-2C4QWMJXCK971VNZ v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/RamseyMultiplicityOrthoGraphons.lean, 22/22 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_ramsey_ortho_graphons.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-2C4QWMJXCK971VNZ v2 · arr:version:cb735c5b-87d2-4569-b01c-955713c5b70b

Symmetry-Reduced Orthogonal Step Graphons, Exact
Closed-Form Clique Polynomials, and Self-Contained
Lean 4 Upper Bounds for the Ramsey Multiplicity of K4
and K5
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

09 December 2026

Abstract
For a finite simple graph G on N vertices, let kt (G) denote the number of t-cliques in G,

and define the Ramsey multiplicity constant ct := limN →∞ min|V (G)|=N (kt (G) + kt (Gc ))/ Nt .
In 2026, continuous [0, 1]-valued step graphons surpassed all discrete {0, 1} blow-up upper
bounds for c4 and c5 , with the strongest published and community-verified continuous bounds
reaching c4 ≤ 0.0301388365 and c5 ≤ 0.0016487794 (Feinstein, Van Seters–Jothimani, teorth/
optimizationproblems, Pinho–İnan–Uyar, and Uyar). Within this landscape, the present paper establishes a complete, deposit-embedded, algebraically transparent theory and zero-import
Lean 4.36.0 formalization of O+ (6, 2)-invariant hyperbolic orthogonal step graphons on Zr × F62
governed by Q(x) = x0 x1 + x2 x3 + x4 x5 .
We make three primary contributions. First, we develop a three-tier lossless algebraic compression architecture: (i) explicit orbit reduction under the hyperbolic orthogonal group O+ (6, 2)
(|O+ (6, 2)| = 40,320 = 8!) via 1,216 composed reflection words of length at most 4, collapsing
643 = 262,144 spatial triples to 15 Level-2 orbits, 135 ordered O+ (6, 2)-orbits, and 45 unordered
S3 × O+ (6, 2)-orbits (5,825.4× spatial compression, printed in full); (ii) color-orbit reduction of
43 = 64 triples to 15 S3 -orbits on Z34 ; and (iii) a v4 -incidence signature factorization collapsing
45 × 64 = 2,880 fourth-vertex states to 635 distinct 8-bit keys (1.15 × 108 × total lossless compression from 2565 ≈ 1.10 × 1012 tuples to 9,525 weighted signature evaluations). Second, using
Kronecker base-B uniqueness over Z, we extract and formally prove universal exact closed-form
clique-multiplicity polynomials: for K4 on 192 blocks (r = 3), the exact separated red/blue
7
degree-6 polynomials exhibiting exact cancellation of ± 4096
p5 and strict convexity Φ′′4 (p) > 0 on
[0, ∞), yielding c4 ≤ 388048538463899272265489/12874603271484375000000000 ≈ 0.030140621057
at p = 343/3125, together with an exact 6-variable KKT boundary-pinning theorem in the full
O+ (6, 2) × S3 -invariant polytope [0, 1]6 revealing a sign-flip phase transition in (∂qd , ∂q0 ) between
p = 0 and p = 343/3125; and for K5 on 256 blocks (r = 4), the exact universal degree-9 bivariate
polynomial Φ5 (x, y) over Z[x, y, D] (with a Pigeonhole degree drop from 10 to 9, a complete
47-term red table, and a 9-term factored blue polynomial with common factor 105/226 ), yielding
c5 ≤ 97723856789653747/59096234310355648512 ≈ 0.001653639321 at (7/24, 1/24), certified exact
2 × 2 Hessian positive definiteness, and exact-Q 6-variable KKT boundary pinning on the four
frozen coordinates. Third, all 19 headline theorems—from finite simple graphs and the constructive
first-moment bridge through the 1,216-word orbit reduction, universal polynomials Φ4 (p) and
Φ5 (x, y), W4 KKT and W5 Hessian certificates, and exact c4 , c5 upper bounds—are formally
verified in a single self-contained, zero-import Lean 4.36.0 file embedded in this deposit (8,725
lines, -DwarningAsError=true, zero sorry, zero native_decide, standard axioms only), paired
with an AST-audited zero-float Python suite (5/5 pytest).

1


Revision Note from Version 1 (Full Retraction of Priority Claims & Substantive v2 Upgrades).
Version 1 of this record (30 November 2026) erroneously claimed “new all-time upper bounds,” “first”
relaxation of {0, 1} blow-ups to continuous step graphons, and “First Lean 4 Formalization” for c4 and c5 ,
omitted concurrent 2026 continuous step-graphon and Lean 4 works, relied on an external repository rather
than deposit-embedded artifacts, and contained several notational and formalization imprecisions. Version 2
explicitly retracts all priority and “world record” claims, provides a complete comparative literature
table crediting all 2026 advances (Table 1), embeds the entire zero-import Lean 4.36.0 proof, exact-Z/Q
Python verifier, test suite, and orbit certificate directly inside the deposit, corrects every v1 mathematical and
notational defect (including the Z-codomain and composed-reflection wording of Proposition 3.2, the N > t
domain and symmetry hypotheses of Proposition 2.2, graphon vs. finite-graph terminology, GQ edge-set
notation, removal of the imprecise Thomason improvement ratio and unsubstantiated c6 remark), and adds
major new results proved in both prose and Lean 4: the 45-orbit S3 × O+ (6, 2) reduction, the 635-key
v4 -incidence signature factorization, the universal bivariate degree-9 polynomial Φ5 (x, y) over Z[x, y, D],
exact 6-variable KKT boundary-pinning and sign-flip theorems in [0, 1]6 , and exact 2 × 2 Hessian positive
definiteness at (7/24, 1/24).

1

Introduction and Comparative Literature

For an integer t ≥ 2 and a finite simple (loopless, undirected) graph G = (V, E) on N = |V | vertices,
let kt (G) denote the number of t-element cliques in G and kt (Gc ) the number of t-element independent
sets (cliques in the complement Gc ). For N ≥ t, define the minimal monochromatic Kt -density
ct (N ) :=

min

|V (G)|=N

kt (G) + kt (Gc )
N
t

,

ct := lim ct (N ).
N →∞

(1)

By a standard averaging argument over induced (N − 1)-vertex subgraphs, the sequence ct (N ) is
non-decreasing in N ≥ t and bounded above by 1, so the limit ct ∈ [0, 1] exists.
3
Goodman [5] determined c3 = 1/4 = 21−(2) , prompting Erdős [1] to conjecture that the uniform
t
random graph G(N, 1/2) is asymptotically optimal for every t ≥ 3, i.e., ct = 21−(2) (1/32 = 0.03125
for t = 4 and 1/512 ≈ 0.001953125 for t = 5). Thomason [14] disproved Erdős’s conjecture for every
t ≥ 4 using finite orthogonal graphs over F2 , obtaining c4 < 1/33 = 0.030303 . . . and later refining his
product constructions [15] to c4 < 0.030175 and c5 < 0.001720. Subsequent discrete {0, 1} blow-up
improvements were obtained by Franek and Rödl [4], Even-Zohar and Linial [2], Parczyk, Pokutta,
Spiegel, and Szabó [10] via automated Cayley-graph search (c4 ≤ 4551721 · 2−24 · 3−2 ≈ 0.030144857
on 768 blocks and c5 ≤ 2320651 · 2−24 · 3−4 ≈ 0.001707674 on 192 blocks), and McKay [8] via
asymmetric local search on 768 blocks (c4 ≤ 10486266368/7684 ≈ 0.030142273). On the lower-bound
side, flag-algebra semidefinite programming has progressed from Sperfeld [11] (c4 > 0.0287) and
Nieß [9] (c4 > 0.0294) to Grzesik, Lee, Lidický, and Volec [6] (c4 ≥ 1/33.77 ≈ 0.029612) for K4 , and
Parczyk et al. [10] (c5 > 0.001524) for K5 .
In 2026, a major wave of continuous [0, 1]-valued step-graphon constructions and Lean 4
formalizations superseded all discrete {0, 1} blow-up records. Feinstein [3] (Technion combinatorics seminar, January 2026) introduced continuous step graphons achieving c4 < 0.030139 and
c5 < 0.001652. Van Seters and Jothimani [17] (lukevs/k4-ramsey) proved c4 ≤ 0.0301388876
with a Lean 4 formalization. Community contributions to teorth/optimizationproblems [12]
further sharpened these bounds via PR #255 (c4 ≤ 0.0301388794), Pinho–İnan–Uyar (c4 ≤
0.0301388365), PR #277 (c5 ≤ 0.0016870052), and PR #307 (c5 ≤ 0.001648970526), while
Uyar [16] (verified-combinatorics/49-ramsey-multiplicity) verified c4 ≤ 0.0301389941 and
c5 ≤ 0.0016487794 in pure-stdlib Lean 4 without native_decide. Table 1 places our O+ (6, 2)invariant orthogonal step-graphon bounds accurately within this complete literature.
Distinctive Scientific Scope of This Paper. Rather than competing for the lowest multiparameter numerical record, this paper provides an algebraically closed, completely human-auditable,
and zero-import Lean 4.36.0 formalized structural analysis of the canonical 1- and 2-parameter
O+ (6, 2)-invariant hyperbolic step-graphon families W4 (p) on 192 blocks and W5 (x, y) on 256 blocks:
2


Table 1: Comparative literature on upper and lower bounds for c4 and c5 . Our bounds improve
upon all classical {0, 1} blow-up bounds (including Parczyk et al. [10] and McKay [8]) using compact,
closed-form 1- and 2-parameter O+ (6, 2)-invariant orthogonal step graphons, while remaining strictly
weaker than the tighter multi-parameter continuous step graphons of 2026 [3, 17, 12, 16].
Reference

Year

Type

c4 bound

c5 bound

Verification

Erdős random G(N, 21 ) [1]

Thomason [14, 15]
Parczyk et al. [10]
McKay [8]

1962
1989/97
2025
2024

Upper
Upper ({0, 1})
Upper ({0, 1})
Upper ({0, 1})

0.0312500000
< 0.030175
≤ 0.030144857
≤ 0.030142273

0.0019531250
< 0.001720
≤ 0.001707674
—

Analytic
Algebraic/comp.
Cayley (768/192)
Local search (768)

This paper (v2)

2026

Upper ([0, 1]) ≤ 0.0301406211

Feinstein [3]
teorth/opt PR #277 [12]
Uyar [16]
teorth/opt PR #307 [12]
Van Seters–Jothimani [17]
teorth/opt PR #255 [12]
Pinho–İnan–Uyar [12]

Jan 2026
2026
2026
2026
2026
2026
2026

Upper ([0, 1])
Upper ([0, 1])
Upper ([0, 1])
Upper ([0, 1])
Upper ([0, 1])
Upper ([0, 1])
Upper ([0, 1])

< 0.030139
—
≤ 0.0301389941
—
≤ 0.0301388876
≤ 0.0301388794
≤ 0.0301388365

Sperfeld [11] / Nieß [9]
2011/12
Grzesik–Lee–Lidický–Volec [6] 2022
Parczyk et al. [10]
2025

Lower (SDP)
Lower (SDP)
Lower (SDP)

> 0.0287 / > 0.0294
—
≥ 1/33.77 ≈ 0.029612 —
—
> 0.001524

≤ 0.0016536394 Zero-import Lean 4
< 0.001652
≤ 0.0016870052
≤ 0.0016487794
≤ 0.0016489706
—
—
—

Step graphon
Step graphon
Pure-stdlib Lean 4
Step graphon
Lean 4
Step graphon
Step graphon
Flag algebras
Flag algebras
Flag algebras

(1) Three-Tier Exact Lossless Compression: Explicit O+ (6, 2) (40,320) reflection-word orbit
reduction (643 → 15 → 135 → 45 unordered orbits), color-orbit reduction (43 → 15), and
v4 -incidence signature factorization (45 × 64 → 635 keys), yielding a 1.15 × 108 × exact reduction
of 2565 tuples that enables kernel-verified symbolic polynomial extraction over Z.
(2) Universal Closed-Form Polynomials & Full 6-Parameter KKT Rigidity: Exact symbolic
7
formulas over Z[p, D] for Φ4 (p) (with exact ± 4096
p5 cancellation and strict convexity) and over
Z[x, y, D] for Φ5 (x, y) (degree 9 via Pigeonhole collapse, 47 red terms + 9 factored blue terms),
together with exact 6-variable KKT boundary-pinning theorems in the full O+ (6, 2) × Sr -invariant
polytope [0, 1]6 explaining why W4 (343/3125) and W5 (7/24, 1/24) are locked against the cube
boundary along every frozen coordinate (and exposing the sign-flip transition in (∂qd , ∂q0 ) for
K4 ).
(3) Deposit-Embedded Zero-Import Lean 4.36.0 Formalization: Every theorem from finite
simple graphs through the final rational bounds is proved in a single standalone 8,725-line
Lean 4.36.0 file with zero external imports (no Mathlib, no external GitHub dependency), zero
sorry, zero native_decide, and an AST-audited zero-float Python suite (5/5 pytest).

2

Finite Step Graphons and the Constructive First-Moment Bridge

We work strictly with finite symmetric [0, 1]-valued matrices (finite step graphons) and avoid all
measure-theoretic graph-limit machinery [7]. Crucially, we maintain a sharp distinction between an
m-block step graphon W (which defines an asymptotic probabilistic ensemble of graphs on arbitrarily
large vertex sets N > t) and a finite loopless simple graph G on N vertices.
Definition 2.1 (Finite Step Graphon and Scaled Monochromatic Density). An m-block step graphon
(m ≥ 1) is a symmetric function W : {0, . . . , m − 1}2 → [0, 1], with complementary graphon
B(u, v) := 1 − W (u, v). Its asymptotic edge density (including diagonal blocks W (u, u)) is d(W ) :=
P
m−2 m−1
u,v=0 W (u, v). For t ≥ 2, its monochromatic Kt -density is




X
Y
Y

1

W
(u
,
u
)
+
1 − W (ui , uj )  .
Φt (W ) :=
i
j
t
m (u ,...,u )∈{0,...,m−1}t 1≤i<j≤t
1≤i<j≤t
1

(2)

t

When W (u, v) = Wnat (u, v)/D for integer numerator 0 ≤ Wnat (u, v) ≤ D with D ≥ 1, the cleared3


denominator integer sum is


St (Wnat , D) :=



X

Wnat (ui , uj ) +

Y


(u1 ,...,ut )∈{0,...,m−1}t

1≤i<j≤t

Y

D − Wnat (ui , uj ) 


1≤i<j≤t

(3)

= mt D( ) Φt (W ).
t
2

Proposition 2.2 (Finite First-Moment Existence Bridge). Let m ≥ 1, D ≥ 1, t ≥ 2, and let
Wnat : {0, . . . , m − 1}2 → {0, . . . , D} be symmetric (Wnat (u, v) = Wnat (v, u) for all u, v < m). For
every integer N > t, there exists a finite loopless simple graph G on {0, . . . , N − 1} satisfying
kt (G) + kt (Gc )
N
t

≤

St (Wnat , D)
= Φt (W ).
t
mt D(2)

(4)

Proof. Construct a random simple graph G on V = {0, . . . , N − 1} in two stages. First, assign
each vertex i ∈ V independently and uniformly to a block gi ∈ {0, . . . , m − 1}. Second, conditioned
on g = (g0 , . . . , gN −1 ), independently include each unordered pair {i, j} with 0 ≤ i < j < N as
an edge with probability P (gi , gj ) = Wnat (gi , gj )/D (well-defined because Wnat is symmetric and
0 ≤ Wnat ≤ D). For any fixed t-element subset T = {i1 < · · · < it } ⊂ V , the 2t pairs inside T are
distinct and hence conditionally independent given g, so
P(T is monochromatic in G | g) =

Y D − Wnat (gia , gi )
Wnat (gia , gib )
b
+
.
D
D
1≤a<b≤t
1≤a<b≤t
Y

Averagingover the mN uniform block assignments g gives P(T monochromatic)
= Φt (W ) identically

for all Nt subsets T . By linearity of expectation, E[kt (G) + kt (Gc )] = Nt Φt (W ). Since N > t


implies Nt > 0, some realization G achieves kt (G) + kt (Gc ) ≤ Nt Φt (W ).
Corollary 2.3 (Asymptotic Ramsey Multiplicity Upper Bound). Under the hypotheses of Proposit
tion 2.2, if p/q ∈ Q≥0 satisfies St (Wnat , D) · q ≤ p · mt D(2) , then ct (N ) ≤ p/q for every N > t, and
consequently ct = limN →∞ ct (N ) ≤ p/q.
Remark 2.4 (Constructive Cyclic-Partition Bridge in Lean 4). In our standalone zero-import
Lean 4 formalization, Corollary 2.3 is proved completely constructively without probability libraries
or summing over mN block assignments. Specifically, exists_graph_monoClique_le fixes the
deterministic cyclic block assignment i 7→ i mod m (each block containing at most ⌈N/m⌉ vertices),
N
averages integer edge-coloring weights over all 2( 2 ) labeled simple graphs on {0, . . . , N − 1}, and
proves by discrete double counting and pigeonhole that there exists a simple graph G on N vertices
satisfying

t
t! D(2) kt (G) + kt (Gc ) ≤ ⌈N/m⌉t St (Wnat , D).
Since ⌈N/m⌉t /(t! Nt ) → m−t as N → ∞, graphon_isRamseyMultUpperBoundQ derives the exact
ε–N0 asymptotic upper-bound predicate IsRamseyMultUpperBoundQ (Listing 1), from which limit_
le_of_isRamseyMultUpperBoundQ yields ct ≤ p/q.


Remark 2.5 (Graphon Block Count vs. Simple Graph Order). Proposition 2.2 does not produce an
explicit 192-vertex or 256-vertex simple graph achieving (4): diagonal blocks W (u, u) = 1 contribute
positive weight to pairs of vertices mapped to the same block, and the bound holds for the probabilistic
existence of loopless simple graphs on every N > t (and hence for the limit ct ). Similarly, d(W ) is
the asymptotic edge density of the random graph ensemble G(N, W ) as N → ∞.

3

Hyperbolic Orthogonal Space (F62 , Q) and Three-Tier Algebraic
Compression

Identify F62 with {0, . . . , 63} via binary expansion x = 5j=0 xj 2j (xj ∈ F2 ), with addition given by
bitwise XOR x ⊕ y. Equip F62 with the non-degenerate hyperbolic (plus-type, Witt index 3) quadratic
P

4


form

Q(x) := x0 x1 + x2 x3 + x4 x5

(mod 2),

(5)

encoded compactly by the 64-bit truth mask q6Mask = 0x8777788878887888 (bit x equals Q(x)),
and its associated alternating non-degenerate symplectic bilinear form
B(x, y) := Q(x ⊕ y) ⊕ Q(x) ⊕ Q(y) = x0 y1 + x1 y0 + x2 y3 + x3 y2 + x4 y5 + x5 y4

(mod 2). (6)

The anisotropic set A1 := {x ∈ F62 : Q(x) = 1} has size |A1 | = 28, and the nonzero isotropic set
I0 := {x ∈ F62 \ {0} : Q(x) = 0} has size |I0 | = 35. The hyperbolic orthogonal graph GQ on vertex set
F62 has edge set

E(GQ ) := {u, v} ⊂ F62 : u ̸= v, Q(u ⊕ v) = 1 .
It is a classical strongly regular graph with parameters SRG(64, 28, 12, 12), and its complement
GcQ has parameters SRG(64, 35, 18, 20) [13]. Note that we use the hyperbolic orthogonal group
O+ (6, 2) = O(6, F2 , Q) of order |O+ (6, 2)| = 40,320 = 8! (isomorphic to S8 ), which is distinct from
the elliptic group O− (6, 2) of order 51,840.
Lemma 3.1 (Transvection / Orthogonal Reflection Properties). For every anisotropic vector w ∈ A1
(Q(w) = 1), the orthogonal reflection Rw : F62 → F62 defined by
(

Rw (x) := x ⊕ B(x, w) w =

x⊕w
x

if B(x, w) = 1,
if B(x, w) = 0

(7)

satisfies: (i) Rw (0) = 0; (ii) Rw (x ⊕ y) = Rw (x) ⊕ Rw (y) (linearity); (iii) Rw (Rw (x)) = x (involution,
hence bijection); and (iv) Q(Rw (x)) = Q(x) for all x ∈ F62 . By the Cartan–Dieudonné theorem over
F2 [13], the 28 reflections {Rw : w ∈ A1 } generate the entire orthogonal group O+ (6, 2) of order
40,320.

3.1

Tier 1: Spatial Compression (643 → 15 → 135 → 45)

Proposition 3.2 (O+ (6, 2) and S3 × O+ (6, 2) Triple-Orbit Compression). Let (M, +) be any commutative monoid (in particular M = Z or Z[p, D] or Z[x, y, D]), and let F : (F62 )3 → M be
O+ (6, 2)-invariant in the sense that F (Rw (v1 ), Rw (v2 ), Rw (v3 )) = F (v1 , v2 , v3 ) for every w ∈ A1 and
all v1 , v2 , v3 ∈ F62 . Then:
(i) Level-1 (3 orbits): F62 splits into 3 orbits under O+ (6, 2) with representatives r1 ∈ {0, 1, 3} and
sizes (1, 35, 28).
(ii) Level-2 (15 orbits): (F62 )2 splits into 15 orbits under O+ (6, 2) with representatives (r1 , r2 ) and
(2)
weights µj summing to 642 = 4,096 (Table 2). For each r1 ∈ {0, 1, 3} and each u ∈ F62 , there
exists a composed reflection word w = [u1 , . . . , uℓ ] of length ℓ ≤ 4 (ui ∈ A1 ) whose composed
orthogonal isometry Tw = Ruℓ ◦ · · · ◦ Ru1 ∈ O+ (6, 2) fixes r1 (Tw (r1 ) = r1 ) and maps u to its
canonical Level-2 representative r2 .
(iii) Level-3 (135 ordered orbits): (F62 )3 splits into 135 ordered orbits under O+ (6, 2), with integer
P
3
multiplicities µk ≥ 1 satisfying 135
k=1 µk = 64 = 262,144, certified by 1,216 = 64 + 3 · 64 + 15 · 64
composed reflection words of length ≤ 4 whose composed isometries fix r1 (at Level 2) and both
r1 , r2 (at Level 3), such that
X

F (v1 , v2 , v3 ) =

v1 ,v2 ,v3 ∈F62

135
X

µk F (rk,1 , rk,2 , rk,3 ).

(8)

k=1

(iv) Unordered S3 × O+ (6, 2) (45 orbits): If F is additionally invariant under swapping coordinates
(v1 , v2 , v3 ) 7→ (v2 , v1 , v3 ) and (v1 , v2 , v3 ) 7→ (v1 , v3 , v2 ), then the 135 ordered orbits collapse further
to exactly 45 unordered S3 × O+ (6, 2)-orbits (Table 3, a 5,825.4× lossless compression):
X
v1 ,v2 ,v3 ∈F62

F (v1 , v2 , v3 ) =

45
X

µ̃j F (r̃j,1 , r̃j,2 , r̃j,3 ),

j=1

45
X
j=1

5

µ̃j = 262,144.

(9)


Table 2: Complete table of all 15 Level-2 orbits of O+ (6, 2) on (F62 )2 , with local stabilizer orbit size,
P
global weight ( = 4,096), maximum composed reflection word length ℓmax , and quadratic/bilinear
invariants.
#

(r1 , r2 )

Local size

Weight

ℓmax

Q(r1 )

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15

(0, 0)
(0, 1)
(0, 3)
(1, 0)
(1, 1)
(1, 2)
(1, 3)
(1, 4)
(1, 12)
(3, 0)
(3, 1)
(3, 3)
(3, 4)
(3, 7)
(3, 13)

1
35
28
1
1
16
16
18
12
1
20
1
15
15
12

1
35
28
35
35
560
560
630
420
28
560
28
420
420
336

0
2
2
0
0
2
2
2
4
0
2
0
2
2
2

0
0
0
0
0
0
0
0
0
1
1
1
1
1
1

Q(r2 )

Q(r1 ⊕ r2 )

B(r1 , r2 )

0
0
1
0
0
0
1
0
1
0
0
1
0
1
1

0
0
1
0
0
1
0
0
1
1
0
0
1
0
1

0
0
0
0
0
1
1
0
0
0
1
0
0
0
1

Table 3: Complete table of all 45 unordered S3 × O+ (6, 2)-orbits on (F62 )3 , listing canonical repreP
sentative (r̃1 , r̃2 , r̃3 ), number m of constituent ordered Level-3 orbits ( m = 135), and exact total
P
weight µ̃j ( µ̃j = 262,144 = 643 ).
# (r̃1 , r̃2 , r̃3 ) m
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15

(0, 0, 0)
(0, 0, 1)
(0, 0, 3)
(0, 1, 1)
(0, 1, 2)
(0, 1, 3)
(0, 1, 4)
(0, 1, 12)
(0, 3, 3)
(0, 3, 7)
(0, 3, 13)
(1, 1, 1)
(1, 1, 2)
(1, 1, 3)
(1, 1, 4)

1
3
3
3
3
6
3
6
3
3
3
1
3
3
3

µ̃j
1
105
84
105
1 680
3 360
1 890
2 520
84
1 260
1 008
35
1 680
1 680
1 890

# (r̃1 , r̃2 , r̃3 ) m
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30

(1, 1, 12)
(1, 2, 3)
(1, 2, 4)
(1, 2, 5)
(1, 2, 7)
(1, 2, 12)
(1, 2, 13)
(1, 2, 15)
(1, 3, 3)
(1, 3, 4)
(1, 3, 5)
(1, 3, 7)
(1, 3, 12)
(1, 3, 13)
(1, 3, 14)

3
3
3
3
3
3
6
1
3
6
3
3
6
6
3

µ̃j
1 260
1 680
15 120
15 120
15 120
10 080
20 160
3 360
1 680
30 240
15 120
15 120
20 160
20 160
10 080

# (r̃1 , r̃2 , r̃3 ) m
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45

(1, 4, 5)
(1, 4, 16)
(1, 4, 48)
(1, 12, 12)
(1, 12, 13)
(1, 12, 28)
(1, 12, 52)
(3, 3, 3)
(3, 3, 7)
(3, 3, 13)
(3, 7, 11)
(3, 7, 19)
(3, 7, 49)
(3, 13, 14)
(3, 13, 30)

µ̃j

1
630
1 5 040
3 7 560
3 1 260
3 1 260
3 7 560
3 5 040
1
28
3 1 260
3 1 008
3 10 080
1 2 520
3 5 040
1
336
1 1 680

Remark 3.3 (Why Composed Words Are Essential). Restricting stabilizers to subgroups generated
only by single reflections Rw fixing r1 (resp. r1 , r2 ) strictly fails to generate the full point/pair
stabilizers in O+ (6, 2): our exact Python audit (verification_report.json) confirms that singlereflection stabilizers yield 16 Level-2 orbits (splitting (1, 12)) and 159 Level-3 orbits (rather than 15 and
135). Using composed words Tw = Ruℓ ◦ · · · ◦ Ru1 of length ≤ 4 recovers the exact full stabilizer action
in O+ (6, 2) while preserving F -invariance by induction on word length ℓ. All 15 Level-2 orbits, all
135 ordered Level-3 orbits, and all 1,216 explicit reflection words (length ≤ 4) are embedded in data/
ortho6_orbits.json and checked by kernel rfl in lean/RamseyMultiplicityOrthoGraphons.lean
(where the auxiliary merge certificate cert135to45 collapsing the 135 ordered orbits into 45 unordered
S3 × O+ (6, 2)-orbits uses valid O+ (6, 2) words of length up to 8, also checked by rfl).

3.2

Tier 2 (Color Orbits) and Tier 3 (v4 -Incidence Signature Factorization)

For K5 on Z4 × F62 , fixing the first vertex to (0, 0) by translation invariance over Z4 × F62 still
leaves 2564 = 4,294,967,296 quadruples (a1 , v1 ; . . . ; a4 , v4 ). Beyond the 45-orbit spatial reduction of
(v1 , v2 , v3 ), two additional exact compressions make formal kernel verification of the full bivariate
polynomial Φ5 (x, y) tractable in Lean 4:
6


Raw K5 Sum÷1.5 × 10Tier
κ
Kronecker B = 1010
6
1: Z4 ×F62 ÷4.3 Tier 2: S3 Color ÷4.5 Tier 3: v4 -Key 100%
exact
rfl
3
+
2565 ≈ 1.10 × 1012
4
→
15
orbits
45
×
64
→
635
9,525 evals −−→
& S3 × O (6, 2)
3
+ a4 symm.
8-bit signatures
quintuples
exact Φ5 (x, y) ∈ Z[x, y]
64 → 135 → 45

Figure 1: Three-tier exact lossless algebraic compression pipeline for K5 on Z4 × F62 , reducing
2565 ≈ 1.10 × 1012 tuples by a factor of 1.15 × 108 to 9,525 weighted signature evaluations for kernelchecked Kronecker extraction of the universal degree-9 bivariate polynomial Φ5 (x, y) in zero-import
Lean 4.36.0.
• Tier 2 (Color-Orbit Reduction, 43 → 15): Because W5 (x, y) depends on colors only through
equality ai = aj , the stabilizer S3 ⊂ S4 fixing color 0 partitions the 64 triples (a1 , a2 , a3 ) ∈ Z34
into 15 orbits (e.g. (0, 0, 0) of size 1; (0, 0, 1), (0, 1, 0), (1, 0, 0), (0, 1, 1), (1, 0, 1), (1, 1, 0), (1, 1, 1) of
size 3; and 7 orbits of size 6, summing to 64), while the fourth color a4 ∈ {0, 1, 2, 3} collapses by
the residual stabilizer to 2, 3, or 4 distinct evaluations.
• Tier 3 (v4 -Incidence Signature Factorization, 45 × 64 → 635): For any fixed spatial triple (v1 , v2 , v3 ) and any fourth vector v4 ∈ F62 , the four edges connecting (a4 , v4 ) to
(0, 0), (a1 , v1 ), (a2 , v2 ), (a3 , v3 ) depend on v4 solely through the 8-bit signature
κ(v1 , v2 , v3 ; v4 ) :=

3
X

2j 1[v4 = vj ] + 16

j=0

3
X

2j Q(vj ⊕ v4 ) ∈ {0, . . . , 255}

(v0 := 0). (10)

j=0

Grouping v4 ∈ F62 by κ compresses the 45 × 64 = 2,880 fourth-vertex states to exactly 635 distinct
weighted keys (average 14.11 per orbit, a 4.54× inner reduction). Combined across all three tiers,
the raw 2565 = 1,099,511,627,776 quintuples collapse losslessly to 635 × 15 = 9,525 weighted
signature evaluations—a 1.15 × 108 × exact compression (Figure 1).

4

The 192-Block Orthogonal Step Graphon W4 (p): Exact ClosedForm Φ4 (p) and 6-Variable KKT Rigidity

Consider the full 6-parameter O+ (6, 2) × S3 -invariant step-graphon polytope on 192 blocks indexed
by Z3 × F62 , parameterized by (d0 , p0 , p1 , qd , q0 , q1 ) ∈ [0, 1]6 :

(6)

W4

(a, u), (b, v) :=




d0





p0






if a = b and u = v,
if a = b, u ̸= v, Q(u ⊕ v) = 0,
if a = b, Q(u ⊕ v) = 1,
if a ̸= b and u = v,
if a ̸= b, u ̸= v, Q(u ⊕ v) = 0,
if a ̸= b, Q(u ⊕ v) = 1.

p1


qd






q0





q1

(11)

Our canonical 1-parameter family W4 (p) is the slice (d0 , p0 , p1 , qd , q0 , q1 ) = (1, 1, p, 0, 0, 1), i.e.

W4 (p) (a, u), (b, v) =




p




1

if a = b and Q(u ⊕ v) = 1,
if a = b and Q(u ⊕ v) = 0,
if a ̸= b and Q(u ⊕ v) = 1,
if a ̸= b and Q(u ⊕ v) = 0.


1






0

(12)

At p = 0, the binary baseline W4 (0) is the complement of the categorical (XOR-type) indicator
(a = b ∧ Q(u ⊕ v) = 1) ∨ (a ̸= b ∧ Q(u ⊕ v) = 0), with diagonal blocks set to 1. Relaxing p from 0 to
p ∈ (0, 1) continuously re-weights the intra-color anisotropic pairs without breaking O+ (6, 2) × S3
symmetry. Its asymptotic graphon edge density is d(W4 (p)) = (92 + 28p)/192 = (23 + 7p)/48, giving
d(W4 (343/3125)) = 18569/37500 ≈ 0.495173.
7


Table 4: Independent 7-point exact Lagrange verification of Φ4 (p) (degree 6) by direct evaluation on
the 192-block graphon W4 (p), matching (15) identically at every node.
p=0

p = 1/6

p = 1/3

p = 1/2

p = 2/3

p = 5/6

p=1

3389
110592

17359675
573308928

36257
1119744

264307
7077888

410281
8957952

33619891
573308928

355
4608

0.03064417

0.03027979

0.03237972

0.03734264

0.04580076

0.05864184

0.07703993

Theorem 4.1 (Universal Degree-6 Polynomial Φ4 (p), Strict Convexity, and Exact c4 Bound). For
all p ∈ [0, 1], the red, blue, and total monochromatic K4 -densities of W4 (p) are given identically by
the exact degree-6 polynomials
2725
847
1505 2
665 3
539 4
7 5
7
+
p+
p +
p +
p +
p +
p6 ,
221184 36864
73728
55296
73728
4096
24576
1351
1183
1505 2
175 3
35 4
7 5
7
Φblue
−
p+
p −
p +
p −
p +
p6 ,
4 (p) =
73728 36864
73728
18432
8192
4096
24576
7
1505 2
35 3
427 4
7
3389
−
p+
p +
p +
p +
p6 .
Φ4 (p) =
110592 768
36864
13824
36864
12288
Φred
4 (p) =

(13)
(14)
(15)

In particular:
7
7
blue
5
(i) Exact p5 Cancellation: The degree-5 terms + 4096
p5 in Φred
4 (p) and − 4096 p in Φ4 (p) cancel
identically.

(ii) Universal Integer Identity: For all integers p, D ∈ Z,
1924 D6 Φ4 (p/D) = 12288 3389D6 − 1008pD5 + 4515p2 D4 + 280p3 D3 + 1281p4 D2 + 63p6 .


1
(iii) Strict Convexity: For all p ≥ 0, Φ′′4 (p) = 110592
(9030 + 1680p + 15372p2 + 1890p4 ) > 0, so Φ4
has a unique global minimum p∗ ≈ 0.10975638 on [0, 1].

(iv) Exact Rational Upper Bound: Evaluating at p = 343/3125 = 0.10976 (where Φ′4 (343/3125) ≈
+3.076 × 10−7 ) yields
c4 ≤ Φ4


343
3125


388048538463899272265489
12874603271484375000000000
= 0.030140621056912714 . . . < 0.030140622.
=

(16)

≈ 0.015104853 and
At p = 343/3125, the red and blue densities are nearly balanced: Φred
4
Φblue
≈
0.015035768.
4
Proof. By translation invariance over Z3 × F62 and Proposition 3.2(iv), S4 (W4 (p/D), D) reduces to 192
times a weighted sum over the 45 unordered S3 ×O+ (6, 2)-orbits and 33 = 27 color triples. Each 4-tuple
contributes pk D6−k to red (if no edge has weight 0) and (D − p)k D6−k to blue (if no edge has weight
D), where k ∈ {0, . . . , 6} counts intra-color anisotropic edges. Evaluating the single-pass base-107
Kronecker sums on the 45 orbits yields the exact red histogram (87200, 162624, 144480, 85120, 51744,
12096, 2016) and exact blue histogram (0, 67200, 33600, 26880, 0, 0, 2016) (uniquely determined since
P
P
every bucket is ≤ 262,144·27 = 7,077,888 < 107 ). Expanding 6k=0 rk pk D6−k + 6k=0 bk (D −p)k D6−k
and dividing by 1923 = 7,077,888 gives (13)–(15), and Corollary 2.3 at (p, D) = (343, 3125) gives (16).
Table 4 independently verifies (15) at all 7 Lagrange interpolation nodes p ∈ {0, 16 , 13 , 12 , 23 , 56 , 1}
directly from the 192-block graphon without using the histogram formula.
Theorem 4.2 (6-Variable KKT Boundary Pinning and Sign-Flip Phase Transition for W4 ). Along
the ray (1, 1, p, 0, 0, 1) inside the full 6-parameter O+ (6, 2) × S3 -invariant polytope [0, 1]6 of (11),

8


Density

KKT partial
both > 0 at p0

+0.02
0.040
343
p0 = 3125
(Φ4 ≈
Φ40.0301406)
(p)

(6)

+0.01

∂q0 Φ4
(6)
10 ∂qd Φ4

0.030
0.020

Φred
4 (p)

0.010

Φblue
(p)
4

0

0.04

0.08

p0

p

0.14

-0.01

p
0

0.05

0.10

0.15

0.20

-0.02

0.25

(b) KKT sign-flip transition in [0, 1]6

(a) Exact Φ4 (p) decomposition on [0, 0.25]

blue
Figure 2: (a) Exact red, blue, and total K4 -multiplicity polynomials Φred
4 (p), Φ4 (p), and Φ4 (p)
on [0, 0.25], showing strict convexity and near-equal red/blue balance at the certified rational point
(6)
(6)
p0 = 343/3125. (b) Exact KKT partials ∂q0 Φ4 and 10 ∂qd Φ4 flipping from negative at the binary
baseline p = 0 to strictly positive before p0 , locking all five frozen coordinates on the cube boundary
of [0, 1]6 .
(6)

the exact directional derivatives of Φ4
degree-5 polynomials

with respect to all five frozen boundary coordinates are the

(6)

67
133
49
133 3
77
7
∂d0 Φ4 = − 73728
+ 18432
p − 18432
p2 + 36864
p − 73728
p4 + 12288
p5 ,
(6)

1085
455
385 2
175 3
175 4
35
∂p0 Φ4 = − 73728
+ 4608
p + 18432
p + 4096
p + 24576
p + 12288
p5 ,
(6)

35
49
7
7
∂qd Φ4 = − 36864
+ 9216
p + 18432
p2 + 6144
p3 ,
(6)

665
875
245 2
35 3
∂q0 Φ4 = − 36864
+ 4608
p − 18432
p + 2048
p ,
(6)

7 2
7 3
7
∂q1 Φ4 = − 256
+ 1561
9216 p − 384 p + 384 p .

Consequently:
(i) Strict KKT Boundary Pinning at p = 343/3125: All five boundary KKT multipliers are
strictly non-degenerate with the exact signs pinning d0 = p0 = q1 = 1 and qd = q0 = 0:
∂d0 ≈ −1.441 × 10−4 < 0,

∂p0 ≈ −3.569 × 10−3 < 0,

∂qd ≈ +2.605 × 10−4 > 0,

∂q1 ≈ −8.948 × 10−3 < 0,

∂q0 ≈ +2.665 × 10−3 > 0.

Thus no first-order perturbation of any of the five frozen coordinates inside [0, 1]6 can improve
upon W4 (p∗ ): the 1-parameter optimum W4 (p∗ ) is a strict local KKT minimizer in the entire
6-dimensional O+ (6, 2) × S3 -invariant polytope [0, 1]6 !
(ii) Sign-Flip Phase Transition from p = 0: At the binary baseline p = 0, both ∂qd (0) =
−7/36864 < 0 and ∂q0 (0) = −665/36864 < 0 are strictly negative (so qd , q0 want to leave 0 when
p1 = 0), and both flip sign to strictly positive (p ≈ 0.04833 for qd and p ≈ 0.09556 for q0 ) before
p reaches 343/3125 = 0.10976 (Figure 2).

5

The 256-Block Orthogonal Step Graphon W5 (x, y): Universal Bivariate Degree-9 Polynomial Φ5 (x, y), Hessian, and KKT Pinning

To unlock the K5 -free 4-class Turán base, we pass to 256 = 4 × 64 blocks indexed by Z4 × F62 and
consider the 6-parameter O+ (6, 2) × S4 -invariant polytope [0, 1]6 with parameters (d0 , p0 , p1 , qd , q0 , q1 )

9


defined by the same 6 edge classes as (11) (now with a, b ∈ Z4 ). Our two-parameter family W5 (x, y)
is the slice (d0 , p0 , p1 , qd , q0 , q1 ) = (1, 1, 0, x, y, 1):

W5 (x, y) (a, u), (b, v) =




0





1

x





1




y

if a = b and Q(u ⊕ v) = 1,
if a = b and Q(u ⊕ v) = 0,
if a ̸= b and u = v,
if a ̸= b and Q(u ⊕ v) = 1,
if a ̸= b, u ̸= v, Q(u ⊕ v) = 0.

(17)

At (x, y) = (0, 0), the binary baseline W5 (0, 0) is the complement of the 4-color categorical indicator
(a = b ∧ Q(u ⊕ v) = 1) ∨ (a ̸= b ∧ Q(u ⊕ v) = 0) with diagonal blocks set to 1, giving Φ5 (0, 0) =
7459/222 ≈ 0.001778364. Its asymptotic edge density is d(W5 (x, y)) = (120 + 3x + 105y)/256, which
equals 501/1024 ≈ 0.489258 at (x, y) = (7/24, 1/24).
Lemma 5.1 (Pigeonhole Degree Collapse 10 → 9). For every 5-tuple of colors (a0 , . . . , a4 ) ∈ Z54 , at
least two vertices share a color (ai = aj for some i < j). Since every intra-color edge carries constant
weight 0 or 1 (independent of x and y), the total count i + j of x-weighted and y-weighted edges in
blue
any K5 -tuple satisfies i + j ≤ 9 identically.
Consequently, Φred
5 (x, y), Φ5 (x, y), and Φ5 (x, y) have
5
total degree at most 9 (rather than 2 = 10).
Theorem 5.2 (Universal Bivariate Degree-9 Polynomial Φ5 (x, y), Hessian PD, and Exact c5 Bound).
For all x, y ∈ [0, 1], the monochromatic K5 -density of W5 (x, y) is given identically by Φ5 (x, y) =
blue
Φred
5 (x, y) + Φ5 (x, y), where:
1
red i j
(i) Exact 47-Term Red Polynomial: Φred
(i,j) ci,j x y consists of the exact 47
5 (x, y) = 232
nonzero integer monomials listed in Table 5 (normalized by 2564 = 232 ).

P

(ii) Exact 9-Term Factored Blue Polynomial: Φblue
5 (x, y) collapses to only 9 nonzero terms in
32
(1 − x, 1 − y) with exact common factor 6720/2 = 105/226 :
Φblue
5 (x, y) =

105 
1 + 15(1 − y)4 + 90(1 − y)6 + 90(1 − y)7 + 270(1 − y)8 + 180(1 − y)9
226
(18)

+ 30(1 − x)(1 − y)6 + 135(1 − x)(1 − y)8 + 5(1 − x)3 (1 − y)6 .

(iii) Exact Rational Upper Bound at (7/24, 1/24): Evaluating at (x, y) = (7/24, 1/24) yields
c5 ≤ Φ5


7 1
,
24 24


97723856789653747
59096234310355648512
= 0.001653639321186481 . . . < 0.00165364,
=

(19)

blue ≈ 0.000861885.
with near-balanced components Φred
5 ≈ 0.000791754 and Φ5

(iv) Exact Local Strict Convexity (Positive-Definite Hessian) at (7/24, 1/24): The exact
rational gradient and strictly positive-definite 2 × 2 Hessian at (7/24, 1/24) are
3911344045
≈ −1.906 × 10−8 ,
205195258022068224
2877656822425
∂y Φ5 = +
≈ +3.506 × 10−6 ,
820781032088272896
1965627109565
Hxx =
≈ 1.1495 × 10−4 > 0,
17099604835172352
4854582483625
Hxy =
≈ 2.5551 × 10−3 ,
1899956092796928
1724876150643625
Hyy =
≈ 1.0087 × 10−1 > 0,
17099604835172352
370384666007854894574845625
det(H) =
≈ 5.0669 × 10−6 > 0.
73099121379762419852518386302976
∂x Φ5 = −

10


i j
red
−32
i j
Table 5: Complete table of all 47 nonzero red monomials cred
cred
i,j x y of Φ5 (x, y) = 2
i,j x y
(total degree i + j ≤ 9 by Lemma 5.1). Paired with the 9-term blue polynomial (18), this completely
specifies Φ5 (x, y) in closed form.

P

(i, j)
(0, 0)
(0, 1)
(0, 2)
(0, 3)
(0, 4)
(0, 5)
(0, 6)
(0, 7)
(0, 8)
(0, 9)
(1, 0)
(1, 1)
(1, 2)
(1, 3)
(1, 4)
(1, 5)
(1, 6)
(1, 7)
(1, 8)
(2, 0)
(2, 1)
(2, 2)
(2, 3)
(2, 4)

cred
i,j

Reduced fraction

(i, j)

cred
i,j

Reduced fraction

2 154 496
20 697 600
80 539 200
180 423 600
279 343 575
289 900 800
188 530 650
71 517 600
15 138 900
1 852 200
591 360
3 024 000
11 516 400
22 530 900
34 398 000
35 809 200
24 698 100
11 566 800
3 175 200
141 120
378 000
488 250
1 008 000
1 294 650

263/219

(2, 5)
(2, 6)
(2, 7)
(3, 0)
(3, 1)
(3, 2)
(3, 3)
(3, 4)
(3, 5)
(3, 6)
(4, 0)
(4, 2)
(4, 4)
(4, 5)
(5, 0)
(5, 2)
(5, 3)
(5, 4)
(6, 0)
(6, 3)
(7, 0)
(8, 0)
(9, 0)

1 260 000
1 014 300
567 000
35 280
2 100
151 200
277 200
338 100
441 000
273 000
2 535
3 150
15 750
12 600
5 040
6 300
12 600
6 300
30
4 200
60
90
60

39375/227
253575/230
70875/229
2205/228
525/230
4725/227
17325/228
84525/230
55125/229
34125/229
2535/232
1575/231
7875/231
1575/229
315/228
1575/230
1575/229
1575/230
15/231
525/229
15/230
45/231
15/230

40425/223
1258425/226
11276475/228
279343575/232
1132425/224
94265325/231
2234925/227
3784725/230
231525/229
1155/223
23625/225
719775/228
5632725/230
2149875/228
2238075/228
6174525/230
722925/228
99225/227
2205/226
23625/228
244125/231
7875/225
647325/231

7 1
(v) Exact 6-Variable KKT Boundary Pinning in [0, 1]6 : At (1, 1, 0, 24
, 24 , 1) inside the full
+
6
6-parameter O (6, 2) × S4 -invariant polytope [0, 1] , all four frozen boundary coordinates satisfy
strict KKT pinning:
(6)

(pins d0 = 1),

4005521897539925
∂p0 Φ5 = − 3693514644397228032
≈ −1.084 × 10−3 < 0

(6)

(pins p0 = 1),

(6)
130784339849765
∂p1 Φ5 = + 3693514644397228032
≈ +3.541 × 10−5 > 0
(6)
155552911491635
∂q1 Φ5 = − 51298814505517056
≈ −3.032 × 10−3 < 0

(pins p1 = 0),

1075778986974235
∂d0 Φ5 = − 9849372385059274752
≈ −1.092 × 10−4 < 0

(pins q1 = 1).

Proof. By translation invariance over Z4 × F62 , Proposition 3.2(iv), Tier-2 color-orbit reduction
(43 → 15), and Tier-3 v4 -signature factorization (45 × 64 → 635), the cleared-denominator sum
S5 (W5 (x/D, y/D), D) = 256 · (R(x, y, D) + B(x, y, D)) reduces to a 9,525-term weighted sum. By
Lemma 5.1, every (i, j) satisfies i+j ≤ 9, so 10i+j ∈ {0, . . . , 99} injects all monomials into 100 buckets.
Moreover, every red or blue histogram bucket is bounded above by 2564 = 4,294,967,296 < B := 1010 .
Evaluating R(B 10 , B, 1) and B(1 − B 10 , 1 − B, 1) via the 635-key factorization (by kernel rfl in
Lean 4!) and invoking base-B Kronecker uniqueness (kronecker_unique) recovers all 100 red and
100 blue integer coefficients identically, proving the universal identity over Z[x, y, D]. Evaluating
at (7, 1, 24) yields S5 = 256 · 450311532086724466176, and Corollary 2.3 yields (19). The exact
2 × 2 Hessian at (7/24, 1/24) is proved directly in Lean 4 (phi5_hessian_pos_def), and both the
6-variable KKT partials and three independent direct evaluations at (7/24, 1/24), (0, 0), and (1/4, 1/8)
are certified in exact rational arithmetic in src/verify_ramsey_ortho_graphons.py.

6

Self-Contained Zero-Import Lean 4.36.0 Formalization and Audit

All 19 headline theorems across Sections 2–5—covering the cyclic-partition finite-graph bridge and
asymptotic ε–N0 limit, hyperbolic space (F62 , Q), 135- and 45-orbit reductions, universal polynomials Φ4 (p) and Φ5 (x, y), algebraic second-derivative positivity of Φ′′4 (p), the 7 sign inequalities of
11


the 45-orbit KKT directional-derivative evaluator k4KktPartialScaled at (343, 3125) and (0, 1),
algebraic 2 × 2 Hessian positive definiteness of Φ5 at (7/24, 1/24), and the exact and decimal c4 , c5
upper bounds—are formally verified in a single standalone file embedded directly in this deposit:
lean/RamseyMultiplicityOrthoGraphons.lean (8,725 lines, Lean 4.36.0, zero import statements,
compiled with lean -DwarningAsError=true, zero sorry, zero admit, zero native_decide, zero
Lean.ofReduceBool). Meanwhile, the explicit five closed-form degree-5 KKT polynomials of The(6)
orem 4.2 and their exact agreement with the 6-variable graphon W4 on 192 blocks, the formal
symbolic differentiation links for Φ′′4 and the Φ5 Hessian, and the four 6-variable KKT partials of
(6)
W5 in Theorem 5.2(v) are independently certified in exact rational arithmetic by the AST-audited
zero-float Python suite. To make the mathematical faithfulness of the formalization directly auditable
from this manuscript alone, Listings 1 and 2 reproduce the exact core definitions and headline theorem
statements verbatim (with Unicode Lean operators rendered in ASCII for LATEX listings).
Listing 1: Verbatim core definitions from lean/RamseyMultiplicityOrthoGraphons.lean (lines 60–
63, 305–311, 1797–1808, 5458–5460, and 6671–6674; Unicode Lean operators rendered in ASCII).
structure SimpleGraph (N : Nat) where
adj : Fin N -> Fin N -> Bool
symm : forall x y : Fin N, adj x y = adj y x
irrefl : forall x : Fin N, adj x x = false
def IsRamseyMultUpperBoundQ (t num den : Nat) : Prop :=
0 < den /\
forall epsNum epsDen : Nat, 0 < epsNum -> 0 < epsDen ->
exists N0 : Nat, forall N : Nat, N0 <= N -> t < N ->
exists G : SimpleGraph N,
monoCliqueCount t G * den * epsDen <=
natChoose N t * (num * epsDen + den * epsNum)
def q6Mask : Nat := 0x8777788878887888
def Q6 (x : Fin 64) : Bool := ((q6Mask >>> x.1) &&& 1) == 1
def xor6 (x y : Fin 64) : Fin 64 := <(x.1 ^^^ y.1) % 64, Nat.mod_lt _ (by decide)>
def B6 (x y : Fin 64) : Bool := xor (xor (Q6 (xor6 x y)) (Q6 x)) (Q6 y)
def refl6 (w x : Fin 64) : Fin 64 := if B6 x w then xor6 x w else x
def W4Nat (p D u v : Nat) : Nat :=
if u / 64 = v / 64 then (if ((q6Mask >>> ((u % 64) ^^^ (v % 64))) &&& 1) = 1 then p else D)
else (if ((q6Mask >>> ((u % 64) ^^^ (v % 64))) &&& 1) = 1 then D else 0)
def W5Nat (x y D u v : Nat) : Nat :=
if u / 64 = v / 64 then (if ((q6Mask >>> ((u % 64) ^^^ (v % 64))) &&& 1) = 1 then 0 else D)
else if u % 64 = v % 64 then x
else if ((q6Mask >>> ((u % 64) ^^^ (v % 64))) &&& 1) = 1 then D else y

Listing
2:
Verbatim
headline
theorem
signatures
verified
in
lean/RamseyMultiplicityOrthoGraphons.lean (Unicode Lean operators rendered in ASCII).
theorem sum_f2_6_cube_eq_orbs45 (f : Fin 64 -> Fin 64 -> Fin 64 -> Int)
(hf : forall w, Q6 w = true -> forall x y z, f (refl6 w x) (refl6 w y) (refl6 w z) = f x y z)
(hs12 : forall x y z, f x y z = f y x z) (hs23 : forall x y z, f x y z = f x z y) :
sumFinInt 64 (fun v1 => sumFinInt 64 (fun v2 => sumFinInt 64 (fun v3 => f v1 v2 v3))) =
listSumInt (orbs45.map fun o => (o.2.2.2 : Int) * f o.1 o.2.1 o.2.2.1)
theorem phi4_universal_poly (p D : Int) :
graphonSum4Int p D =
12288 * (3389 * D ^ 6 - 1008 * p * D ^ 5 + 4515 * p ^ 2 * D ^ 4 +
280 * p ^ 3 * D ^ 3 + 1281 * p ^ 4 * D ^ 2 + 63 * p ^ 6)
theorem phi4_kkt_boundary_pinning :
k4KktPartialScaled 0 343 3125 < 0 /\ k4KktPartialScaled 1 343 3125 < 0 /\
0 < k4KktPartialScaled 3 343 3125 /\ 0 < k4KktPartialScaled 4 343 3125 /\
k4KktPartialScaled 5 343 3125 < 0 /\ k4KktPartialScaled 3 0 1 < 0 /\
k4KktPartialScaled 4 0 1 < 0
theorem ramsey_multiplicity_k4_exact :
IsRamseyMultUpperBoundQ 4 388048538463899272265489 12874603271484375000000000
theorem phi5_universal_bivariate_poly (x y D : Int) :
graphonSum5Int x y D = 256 * (phi5RedPolyInt x y D + phi5BluePolyInt x y D)

12


Table 6:
Complete verbatim #print axioms audit of all 19 headline theorems in lean/RamseyMultiplicityOrthoGraphons.lean (Lean 4.36.0,
zero import,
-DwarningAsError=true, exit code 0, 193.6 s CPU time on OVH Limburgo).
Theorem

Role

Axioms reported by #print axioms

monoCliqueCount_eq_clique_add_indep
exists_graph_monoClique_le
graphon_isRamseyMultUpperBoundQ
limit_le_of_isRamseyMultUpperBoundQ
Q6_aniso_count / Q6_iso_nz_count
Q6_refl6
sum_f2_6_cube_eq_orbs3
sum_f2_6_cube_eq_orbs45
phi4_universal_poly
phi4_strict_convex
phi4_kkt_boundary_pinning
ramsey_multiplicity_k4_exact
ramsey_multiplicity_k4_decimal
phi5_universal_bivariate_poly
phi5_binary_baseline
phi5_hessian_pos_def
ramsey_multiplicity_k5_exact
ramsey_multiplicity_k5_decimal

Clique + indep. decomposition
Rem. 2.4 cyclic-partition bound
Cor. 2.3 asymptotic ε–N0 bridge
Asymptotic lim ct (N ) ≤ p/q
|A1 | = 28, |I0 | = 35
Lemma 3.1 isometry
Prop. 3.2(iii) 135-orbit sum
Prop. 3.2(iv) 45-orbit sum
Thm. 4.1(ii) universal Φ4 (p)
Thm. 4.1(iii) algebraic Φ′′
4 (p) > 0
Thm. 4.2 7 KKT evaluator signs
Thm. 4.1(iv) exact c4 bound
Decimal c4 ≤ 0.030140622
Thm. 5.2(i–ii) universal Φ5 (x, y)
Exact Φ5 (0, 0) = 7459/222
Thm. 5.2(iv) algebraic Hessian PD
Thm. 5.2(iii) exact c5 bound
Decimal c5 ≤ 0.00165364

[propext, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Quot.sound]
[propext]
[propext]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]

theorem phi5_hessian_pos_def :
0 < phi5HessianXXNat /\ phi5HessianXYNat * phi5HessianXYNat < phi5HessianXXNat * phi5HessianYYNat
theorem ramsey_multiplicity_k5_exact :
IsRamseyMultUpperBoundQ 5 97723856789653747 59096234310355648512

Table 6 lists the exact verbatim #print axioms audit for all 19 headline theorems (archived
in data/lean_axioms_audit.txt). Five theorems depend solely on [propext], two depend on
[propext, Quot.sound], and twelve depend on [propext, Classical.choice, Quot.sound];
none use sorryAx, Lean.ofReduceBool, or any custom axiom. Independently, src/verify_ramsey_
ortho_graphons.py (audited with Python’s ast module to have AST = (0, 0, 0) floating-point
literals, calls, or imports) and tests/test_ramsey_ortho_graphons.py (5/5 pytest passing in
37.01 s on Linux) verify all 1,216 reflection words, the 7-point K4 brute-force check, the 3-point K5
independent direct check, and all exact 6-variable KKT and Hessian identities.

7

Limitations and Open Structural Questions

Because our 6-variable KKT pinning and second-order convexity theorems (Theorems 4.1(iii),
4.2, and 5.2(iv–v)) show that all frozen boundary multipliers are strictly non-degenerate at the
certified rational points p0 = 343/3125 and (x0 , y0 ) = (7/24, 1/24)—and hence remain strictly nondegenerate at the nearby interior stationary points p∗ ≈ 0.10975638 (which lowers Φ4 by < 10−12 )
and (x∗ , y∗ ) ≈ (0.293814, 0.041578) (which lowers Φ5 by ≈ 1.77 × 10−10 within the same O+ (6, 2) × S4
slice)—the stationary graphons W4 (p∗ ) and W5 (x∗ , y∗ ) are strict local boundary minimizers inside their
respective O+ (6, 2) × Sr -invariant 6-parameter polytopes [0, 1]6 . Consequently, any local improvement
beyond Φ4 (p∗ ) ≈ 0.030140621 for c4 or Φ5 (x∗ , y∗ ) ≈ 0.001653639 for c5 requires breaking O+ (6, 2)
symmetry, Sr color-block symmetry, or the block size m ∈ {192, 256}—explaining why the tighter
2026 step-graphon bounds [3, 17, 12, 16] employ larger or less symmetric block architectures. Three
natural open questions emerge:
(1) Global Optimality in [0, 1]6 : While Theorems 4.2 and 5.2(iv–v) certify local strict optimality
in the O+ (6, 2) × Sr -invariant polytopes [0, 1]6 , certifying global optimality across the entire nonconvex 6-cube [0, 1]6 (e.g. via rational sum-of-squares or branch-and-bound in Lean 4) remains
open.
(2) Higher-Dimensional Orthogonal Spaces O± (2k, 2): Our three-tier compression architecture
13


(reflection-word orbits + color orbits + vt -incidence signature keys) generalizes directly to O− (6, 2)
(|O− (6, 2)| = 51,840) and O± (8, 2) for K6 and off-diagonal Ramsey multiplicities cs,t .
(3) Symmetry-Breaking Thresholds: Determining the minimal symmetry breaking of O+ (6, 2) ×
Sr needed to cross the 0.030139 (K4 ) and 0.001649 (K5 ) barriers remains an intriguing structural
benchmark.

Reproducibility and Deposit Inventory
All verification artifacts are embedded directly in this AIRR deposit under MIT licenses (manuscript
CC-BY-4.0, metadata CC0-1.0):
• lean/RamseyMultiplicityOrthoGraphons.lean (8,725 lines, zero imports, lean-toolchain:
leanprover/lean4:v4.36.0) and data/lean_axioms_audit.txt;
• src/verify_ramsey_ortho_graphons.py (pure exact Z/Q, AST = (0, 0, 0));
• tests/test_ramsey_ortho_graphons.py (5/5 pytest passing);
• data/ortho6_orbits.json (all 15 Level-2 orbits, 135 ordered Level-3 orbits, and 1,216 reflection
words) and data/verification_report.json.

References
[1] P. Erdős. On the number of complete subgraphs contained in certain graphs. Magyar Tud. Akad.
Mat. Kutató Int. Közl., 7:459–464, 1962.
[2] C. Even-Zohar and N. Linial. A note on the inducibility of 4-vertex graphs. Graphs and
Combinatorics, 31(5):1367–1380, 2015.
[3] N. Feinstein. Continuous step-graphon upper bounds for the Ramsey multiplicity of K4 and K5 .
Technion Combinatorics Seminar (January 2026); c4 < 0.030139, c5 < 0.001652, 2026.
[4] F. Franek and V. Rödl. 2-colorings of complete graphs with a small number of monochromatic
K4 subgraphs. Discrete Mathematics, 114(1–3):199–203, 1993.
[5] A. W. Goodman. On sets of acquaintances and strangers at any party. American Mathematical
Monthly, 66(9):778–783, 1959.
[6] A. Grzesik, J. Lee, B. Lidický, and J. Volec. On tripartite common graphs. Combinatorics,
Probability and Computing, 31(5):907–923, 2022.
[7] L. Lovász. Large Networks and Graph Limits, volume 60 of Colloquium Publications. American
Mathematical Society, 2012.
[8] B. D. McKay. Improved upper bound on the Ramsey multiplicity of K4 . Private communication
/ asymmetric 768-vertex Cayley refinement reported in optimization benchmark tables (c4 ≤
10486266368/7684 ≈ 0.030142273), 2024.
[9] S. Nieß. Counting monochromatic copies of K4 : a new lower bound for the Ramsey multiplicity
problem. arXiv:1207.4714, 2012.
[10] O. Parczyk, S. Pokutta, C. Spiegel, and T. Szabó. New Ramsey multiplicity bounds and search
heuristics. Foundations of Computational Mathematics, 25:1777–1814, 2025.
[11] K. Sperfeld. On the minimal monochromatic K4 -density. arXiv:1106.1030, 2011.
[12] T. Tao and contributors. Optimization problems repository (teorth/optimizationproblems):
Ramsey multiplicity entries (PR #255, PR #277, PR #307) and Pinho–İnan–Uyar updates.
https://github.com/teorth/optimizationproblems, 2026.
14


[13] D. E. Taylor. The Geometry of the Classical Groups, volume 9 of Sigma Series in Pure
Mathematics. Heldermann Verlag, 1992.
[14] A. Thomason. A disproof of a conjecture of Erdős in Ramsey theory. Journal of the London
Mathematical Society, s2-39(2):246–255, 1989.
[15] A. Thomason. Graph products and monochromatic multiplicities. Combinatorica, 17(1):125–134,
1997.
Pure-stdlib Lean 4 verification of Ramsey multiplicity upper bounds
[16] A. Uyar.
for K4 and K5 .
https://aliuyar.dev/math/ramsey-multiplicity-lean4/ and
verified-combinatorics/49-ramsey-multiplicity; c4 ≤ 0.0301389941, c5 ≤ 0.0016487794,
2026.
[17] L. Van Seters and S. Jothimani. Formalized continuous graphon upper bound for the Ramsey
multiplicity of K4 . GitHub repository lukevs/k4-ramsey (Lean 4); c4 ≤ 0.0301388876, 2026.

15
