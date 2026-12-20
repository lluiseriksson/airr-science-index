# Breaking the Pure-Shannon Barrier for the Katz-Tao Sum-Difference Exponent C_3b via Two Matus Cuts on the Seven-Vertex Coupling

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-475Q9MVKSK8HXS82/](https://airr.science/papers/ARR-2026-475Q9MVKSK8HXS82/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-475Q9MVKSK8HXS82/ARR-2026-475Q9MVKSK8HXS82-v1.pdf](https://airr.science/papers/ARR-2026-475Q9MVKSK8HXS82/ARR-2026-475Q9MVKSK8HXS82-v1.pdf)
- **AIRR Identifier:** `ARR-2026-475Q9MVKSK8HXS82` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Information theory, Number theory
- **Keywords:** Katz-Tao sum-difference, C_3b, additive combinatorics, Shannon entropy, non-Shannon information inequalities, Matus inequalities, Lean 4, zero-float certificate
- **AIRR-RATING-1.4 Screening:** 4.45/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026475q9mvksk8hxs82.v1](https://n2t.net/ark:/77985/a1arr2026475q9mvksk8hxs82.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the Pure-Shannon Barrier for the Katz-Tao Sum-Difference Exponent C_3b via Two Matus Cuts on the Seven-Vertex Coupling. AIRR.SCIENCE, ARR-2026-475Q9MVKSK8HXS82 (v1). https://airr.science/papers/ARR-2026-475Q9MVKSK8HXS82/

```bibtex
@article{arr_2026_475q9mvksk8hxs82,
  author  = {Lluis Eriksson},
  title   = {{Breaking the Pure-Shannon Barrier for the Katz-Tao Sum-Difference Exponent C_3b via Two Matus Cuts on the Seven-Vertex Coupling}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-475Q9MVKSK8HXS82 (v1)},
  url     = {https://airr.science/papers/ARR-2026-475Q9MVKSK8HXS82/},
}
```

## Abstract

We establish a new upper bound for the Katz-Tao sum-difference exponent C_3b = SD({0,1,infinity}; -1) and its universal abelian-group counterpart C_all, valid in every discrete abelian group G without any 2-torsion hypothesis. Specifically, for every finitely supported pair (X, Y) in G^2, 550576 H(X - Y) <= 377990 H(X) + 377990 H(Y) + 246559 H(X + Y), yielding C_3b <= C_all <= 1002539/550576 = 1.820891212112406... < 122/67 = 1.820895522388060..., strictly improving Iqbal's seven-vertex pure-Shannon bound 122/67 (PR #663, Dec. 10, 2026) by the exact rational gap 159/36888592 (~4.3103e-6) and improving Farnamfar's 2-torsion-free and universal bounds by more than 0.00545. Our proof uses the same compact seven-vertex, three-step conditional-copy coupling Q_{7A} (five group variables) and requires only 38 integer-weighted rows in total: 1 monotonicity, 29 submodularities, 3 conditional-independence equalities, 3 support bounds, and only two standard four-variable Matus non-Shannon inequalities (M_3 and M_47, Matus 2007 Theorem 1), with exact zero-residual cancellation of every intermediate non-empty orbit. We also report computational observations on Q_{7A}, noting that pure-Shannon LP relaxations remain at 122/67 across full closure and 30 tested four-step extensions, while linear-rank Ingleton relaxations reach 2416/1329 (~1.8179) on the 16-form core and 9/5 = 1.8000 on the 50-form lattice. Every flat closure, bijective equal-law orbit witness, row validity check, exact zero-residual integer cancellation, symmetrization, and rational comparison is independently verified with zero floating-point arithmetic by an AST-audited pure-stdlib Python verifier (AST=(0,0,0,0), 12/12 adversarial negative controls rejected) and a standalone pure-Init Lean 4.36.0 formalization (-DwarningAsError=true, 0 sorryAx, 0 native_decide).

## Full Text

AIRR.SCIENCE · ARR-2026-475Q9MVKSK8HXS82 v1 [Combinatorics] 12 Dec 2026

Breaking the Pure-Shannon Barrier for the Katz–Tao
Sum–Difference Exponent C3b via Two Matúš Cuts on
the Seven-Vertex Coupling
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 12, 2026
Abstract
We establish a new upper bound for the Katz–Tao sum–difference exponent C3b =
SD({0, 1, ∞}; −1) and its universal abelian-group counterpart Call , valid in every discrete
abelian group G without any 2-torsion hypothesis. Specifically, for every finitely supported pair
of random variables (X, Y ) taking values in an arbitrary abelian group G,
550576 H(X − Y ) ≤ 377990 H(X) + 377990 H(Y ) + 246559 H(X + Y ),
yielding the strict improvement
C3b ≤ Call ≤

1002539
122
= 1.820891212112406 . . . <
= 1.820895522388060 . . . ,
550576
67

strictly improving Iqbal’s seven-vertex pure-Shannon bound 122/67 (PR #663, Dec. 10, 2026)
by the exact rational gap 159/36888592 ≈ 4.3103 × 10−6 , and improving Farnamfar’s 2-torsionfree and universal bounds by more than 0.00545. Our proof operates on the same compact
seven-vertex, three-step conditional-copy configuration Q7A (five group variables) and requires
only 38 integer-weighted rows in total: 1 elemental monotonicity, 29 elemental submodularities,
3 conditional-independence equalities, 3 support bounds, and only two standard four-variable
Matúš non-Shannon inequalities (M3 and M47 , Matúš 2007 Theorem 1), with exact zeroresidual cancellation of every intermediate non-empty orbit. We also report computational
observations on the structural regimes of Q7A , noting that pure-Shannon LP relaxations remain
at 122/67 across full closure and 30 tested four-step extensions, whereas imposing Ingleton’s
linear-rank inequality lowers the Q7A LP optimum to 2416/1329 ≈ 1.8179 on the 16-form
core and to 9/5 = 1.8000 on the 50-form lattice. Every flat closure, bijective equal-law orbit
witness, row validity check, exact zero-residual integer cancellation, symmetrization, and rational
comparison is independently verified with zero floating-point arithmetic by an AST-audited
pure-stdlib Python verifier (AST=(0,0,0,0), 12/12 adversarial negative controls rejected) and a
standalone pure-Init Lean 4.36.0 formalization (-DwarningAsError=true, zero sorryAx, zero
native_decide).

1

Introduction and Main Results

Let G be a discrete abelian group and let E ⊂ G2 be a finite nonempty set of pairs. Denote the
coordinate and sum/difference projections by πx (E) = {x : (x, y) ∈ E}, πy (E) = {y : (x, y) ∈ E},
π+ (E) = {x + y : (x, y) ∈ E}, and π− (E) = {x − y : (x, y) ∈ E}. The Katz–Tao sum–difference
problem [1] asks for the least exponent C such that
|π− (E)| ≤ max |πx (E)|, |πy (E)|, |π+ (E)|


C

(1)

for all finite nonempty E ⊂ G2 . Over G = R, the optimal exponent is the constant C3b =
SD({0, 1, ∞}; −1) tracked as Problem 3b in the Tao–optimization catalogue [9] and featured as
1


Table 1: Exact comparison of Theorem 1.1 against prior upper-bound records for C3b and Call . All
rational gaps are verified in exact Q arithmetic and kernel-checked in Lean 4.36.0.
Work

Group class

Vert./Rows Non-Sh. Exact Bound

Decimal

Katz–Tao [1]
Tomar [6]
Farnamfar [7] (Thm. 2)
Farnamfar [7] (Thm. 1)
Iqbal [8] (PR #663)
This work (Thm. 1.1)

All abelian
All abelian
All abelian
No 2-tor.
All abelian
All abelian

4 / classic
6/—
42 / 540
42 / 540
7 / 24
7 / 38

1.8333333333
1.8294281176
1.8264161855
1.8263483657
1.8208955224
1.8208912121

0
>0
77 lib.
72 lib.
0
2

11/6
9213/5036
10304335425987192362
5641833174538280329
209357544569848128
114631769327023765

122/67
1002539/550576

Problem 6.30 in the AlphaEvolve study [5]. Over all discrete abelian groups G, the corresponding
universal exponent is denoted Call , so trivially C3b ≤ Call .
By standard tensorization and entropic equivalence [1, 6, 7], any universal Shannon entropy
inequality of the form
H(X − Y ) ≤ a H(X) + b H(Y ) + c H(X + Y )

(a, b, c ≥ 0)

(2)

holding for every finitely supported random pair (X, Y ) in G2 immediately implies (1) with
C ≤ a + b + c. On the lower-bound side, explicit extremal constructions give C3b ≳ 1.779 [4, 5].
On the upper-bound side, Katz and Tao’s classical 2 × 2 grid argument [1] yielded Call ≤ 11/6 =
1.833333 . . ., which stood for over a quarter century until a rapid sequence of 2026 improvements:
Tomar [6] lowered the universal bound to 9213/5036 ≈ 1.829428 (and 1.827296 without 2-torsion);
Farnamfar [7] introduced stacked page couplings with 42 vertices, 540 rows, and a 72-lemma
(Theorem 1) / 77-lemma (Theorem 2) non-Shannon library to reach 1.826416 universally and
1.826348 without 2-torsion; and Iqbal [8] discovered a compact seven-vertex, three-step pureShannon proof on the configuration Q7A achieving Call ≤ 122/67 = 1.820895522388 . . . with zero
non-Shannon inequalities.
Theorem 1.1 (Main Result: Improved Universal Abelian-Group Bound). Let G be an arbitrary
discrete abelian group (allowing arbitrary torsion) and let (X, Y ) be any finitely supported G2 -valued
random pair. Then
550576 H(X − Y ) ≤ 377994 H(X) + 377986 H(Y ) + 246559 H(X + Y ),

(3)

and, by (X, Y ) ↔ (Y, X) symmetrization without doubling the denominator,
550576 H(X − Y ) ≤ 377990 H(X) + 377990 H(Y ) + 246559 H(X + Y ).

(4)

Consequently, for every discrete abelian group G and every finite nonempty E ⊂ G2 , (1) holds with
C3b ≤ Call ≤

1002539
122
= 1.820891212112406 . . . <
.
550576
67

(5)

Our work makes three distinct mathematical and computational contributions:
1. Breaking the pure-Shannon barrier on Q7A : We prove that 122/67 is not the entropic limit
of Iqbal’s seven-vertex coupling Q7A . Adding just two standard four-variable Matúš inequalities
(M3 and M47 ) breaks 122/67 cleanly by the exact rational gap 159/36888592 while preserving
full universality over arbitrary abelian groups (no 2-torsion restriction) and compactness (38
total rows, 67 active flats, 41 orbits).
2. Computational observations on the Q7A Ingleton gap: Using analytic-center interiorpoint cutting planes (highs-ipm), we observe numerically why standard simplex cutting planes
stall on the high-dimensional 122/67 optimal face, and find a −0.0209 gap between pure Shannon
(122/67) and linear-rank Ingleton (9/5 = 1.8000) on Q7A with 50 Z-cross-forms. Numerically,
pure-Shannon LP optima also remain at 122/67 under full closure over Z and Q as well as
across 30 tested rank-balanced four-step (6-variable) extensions of Q7A .
2


(a) Progression of upper bounds on C3b

Upper bound on C3b / Call

1.834

(b) Entropic vs. linear regimes on Q7A

1.833333

Pure Shannon (Q7A)

1.8208955

This Work (M3, M47)

1.8208912

1.832
1.830

1.829428

1.828
1.826416

1.826

Ingleton (Q7A, 16 cf)

1.826348

1.824

Ingleton (Q7A, 50 cf)

1.822

1.820896

1.8000

1.820891

1.820
1.818

1.8179

Lower bound (AE 2025)
Katz-Tao
Tomar Farnamfar Farnamfar
Iqbal
This Work
(1999) (2026, all G)(2026, all G)
(2026, no 2-tor)
(2026, PR #663)
(Q7_A + M3, M47)

1.77

1.7790

1.78

1.79

1.80

1.81

Exponent value

1.82

Figure 1: (a) Historical progression of upper bounds on C3b and Call . (b) Structural regimes on the
seven-vertex coupling Q7A : pure Shannon plateaus at 122/67, two Matúš cuts break through to
1002539/550576, while the linear-rank Ingleton relaxation drops to 2416/1329 on 16 cross-forms
and to 9/5 = 1.8000 on 50 cross-forms.
3. Zero-float dual certification and pure-Init Lean 4.36.0 kernel verification: We
ship a self-contained pure-integer JSON certificate (cert_c3b_1002539_550576.json) verified
independently by an AST-audited pure-stdlib Python verifier (AST=(0,0,0,0), 12/12 adversarial negative controls rejected) and a standalone zero-Mathlib Lean 4.36.0 formalization
(C3bWorldRecord.lean, 16/16 theorems audited with zero sorryAx, zero native_decide, and
zero warnings).

2

Preliminaries: Difference-Injectivity and Matúš’s Family

All random variables below have finite support in a fixed discrete abelian group G, and Shannon
entropy H(·) is taken in any fixed base > 1. For any finite tuples of random variables U, V, W ,
we write I(U ; V | W ) = H(U, W ) + H(V, W ) − H(U, V, W ) − H(W ) ≥ 0 for conditional mutual
information and
Ing(A, B; C, D) := I(A; B | C) + I(A; B | D) + I(C; D) − I(A; B)
for the Ingleton functional.
Definition 2.1 (Difference-injective pair). A finitely supported G2 -valued random pair (X, Y ) is
difference-injective if the map (x, y) 7→ x − y is injective on supp(X, Y ). Equivalently, X − Y
determines (X, Y ) almost surely, so H(X, Y ) = H(X − Y ) and H(X, Y | X − Y ) = 0.
Lemma 2.2 (Random-selector reduction [7, 8]). Let a, b, c ≥ 0 be real constants. If
H(X, Y ) ≤ a H(X) + b H(Y ) + c H(X + Y )
holds for every difference-injective finitely supported pair (X, Y ) in G2 , then H(X − Y ) ≤ a H(X) +
b H(Y ) + c H(X + Y ) holds for every finitely supported pair (X, Y ) in G2 .
Proof. Set D := X − Y . Independently of D, let Φ = (Φd )d∈supp(D) be a random selector whose
coordinates Φd are sampled independently from the conditional law of (X, Y ) given D = d, and
d

e Ye ) := ΦD . Then (X,
e Ye ) = (X, Y ) with X
e − Ye = D, and for every realization ϕ of Φ
put (X,
e
e
e Ye | Φ = ϕ) = H(D |
the conditional law of (X, Y ) given Φ = ϕ is difference-injective with H(X,
Φ = ϕ) = H(D). Applying the hypothesis conditionally on Φ = ϕ, averaging over Φ, and using
H(U | Φ) ≤ H(U ) with a, b, c ≥ 0 gives H(D) ≤ a H(X) + b H(Y ) + c H(X + Y ).

3


Theorem 2.3 (Matúš [3], Theorem 1). For every integer k ≥ 1 and every four finitely supported
discrete random variables (A, B, C, D) on a common probability space,
Mk (A, B; C, D) := I(B; C | A) + k Ing(A, B; C, D) +


k(k + 1) 
I(A; C | B) + I(A; B | C) ≥ 0.
2
(6)

Theorem 2.3 holds universally in every discrete probability space (via iterated conditional
copying [3]), hence in every abelian group G regardless of torsion. Setting k = 1 recovers the
classical Zhang–Yeung inequality [2]. In our proof of Theorem 1.1, we invoke Theorem 2.3 only
twice: at k = 3 and at k = 47.

3

The Seven-Vertex Coupling Q7A and Exact Equal-Law Symmetries

Fix a difference-injective finitely supported pair Z = (X, Y ) in G2 . Following Iqbal [8], construct
five G-valued random variables (a, b, c, d, t) in three conditional-copy steps (Lemma 4 of [7]):
d

1. Step 1: Initialize (a, b) = Z. Copy (a, b) conditionally independently over a to obtain (a, c),
giving I(b; c | a) = 0.
2. Step 2: Copy (a, b, c) conditionally independently over (b, c) to obtain (d, b, c), giving I(a; d |
b, c) = 0.
3. Step 3: Copy (a, b, c, d) conditionally independently over (a + b, c, d) to obtain (a′ , b′ , c, d) with
a′ + b′ = a + b. Setting t := a′ − a ∈ G gives a′ = a + t, b′ = b − t, and I(a, b; a + t, b − t |
a + b, c, d) = 0.
The resulting coupling carries seven pairs with the law of Z, displayed in Figure 2:
v0 = (a, b),

v1 = (a, c),

v4 = (a + t, b − t),

v2 = (d, b),

v5 = (a + t, c),

v3 = (d, c),

v6 = (d, b − t).

Each vi = (xi , yi ) inherits difference-injectivity from Z: whenever a linear form xi − yi lies in the
Z-span of a tuple of linear forms L, both xi and yi are determined almost surely by L. Formally,
a closed flat is a sublattice F ⊂ Z5 in row-Hermite normal form (HNF) closed under the rule
(xi − yi ∈ F ) ⇒ (xi , yi ∈ F ) for all i = 0, . . . , 6. Since all operations are purely integral over Z5 ,
this closure holds verbatim in every abelian group G without torsion assumptions.
Proposition 3.1 (Equal-law symmetries of Q7A ). The three-step coupling (a, b, c, d, t) satisfies the
following exact distributional equalities in every abelian group G:
d

(i) (a, b, c) = (a, c, b) (Step 1 exchangeability over a);
d

(ii) (a, b, c, d) = (d, b, c, a) (Step 2 exchangeability over (b, c));
d

(iii) (a, b, c, d) = (a, c, b, d) (lifting (i) through Step 2 over the symmetric conditioning (b, c));
d

(iv) (a, b, c, d, t) = (a + t, b − t, c, d, −t) (Step 3 exchangeability over (a + b, c, d));
d

(v) (a + t, b − t, c, d) = (a + t, c, b − t, d) (combining (iii) and (iv));
d

(vi) (xi , yi ) = (a, b) for each vertex vi , i = 1, . . . , 6.
Proof. Properties (i), (ii), and (iv) are immediate consequences of conditional-copy exchangeability
at Steps 1, 2, and 3, respectively. For (iii), the joint law of (a, b, c, d) is P (a, b, c)P (d | b, c); since
P (a, b, c) is invariant under b ↔ c by (i), its conditional law P (d | b, c) = P (a | b, c) is also invariant
d

under b ↔ c, proving (a, b, c, d) = (a, c, b, d). Property (v) follows immediately by transporting
d

(iii) via the distributional equality (a + t, b − t, c, d) = (a, b, c, d) from (iv). Finally, (vi) follows by
reading off marginals of (i)–(v).
4


Q7A 7-vertex 3-step coupling and the two active Matúš non-Shannon cuts

v3 = (d, c)

v1 = (a, c)

v5 = (a + t, c)

Two Matúš Non-Shannon Bridges
1. M ((c, d), (a, d); (a + t, d), c + t) ≥ 0
weight w = 23/550576
3

v2 = (d, b)

v0 = (a, b)

2. M (d, a; c + t, a + t) ≥ 0
weight w = 7/550576

Step 3 copy over (a + b, c, d)

47

σ : (a, b, c, d, t) ↔ (a + t, b − t, c, d, − t)

⇒ 550576 H(X − Y) ≤

377990(H(X) + H(Y)) + 246559 H(X + Y)

v6 = (d, b

− t)

shared x-coordinate

v4 = (a + t, b

shared y-coordinate

− t)

shared sum a + b

Figure 2: The seven-vertex three-step coupling Q7A (left) and the two four-variable Matúš nonShannon bridges M3 and M47 (right) that break 122/67.

4

Computational Observations on the Ingleton Gap and the 38Row Certificate

In preliminary numerical experiments on Q7A (reported here as uncertified LP observations that
guided the discovery of the certified dual), we reproduced Iqbal’s pure-Shannon optimum 122/67
across both the 16-form active core (MIN_CROSS5, 1241 closed flats in full BFS) and the 50-form
lattice (ALL50, 2969 flats, 1211 orbits), and observed that replacing Z-HNF closure by torsion-free
Q-span closure left the numerical pure-Shannon optimum at 122/67. Across 30 tested rank-balanced
four-step (6-variable) extensions of Q7A —including S3 triple-copying, dual sum-copying over d + c,
global four-sum shifting, and Farnamfar’s ..BCCA glue-word shift—every numerical pure-Shannon
LP relaxation also returned 122/67.
To test whether 122/67 was limited by representability or by Shannon’s cone, we solved the LP
using an interior-point analytic-center solver (highs-ipm) coupled with Ingleton cutting planes.
Whereas simplex cutting planes moved between vertices of the high-dimensional 122/67 optimal face
without lowering the objective, analytic-center cutting planes immediately decreased the numerical
LP value:
• On MIN_CROSS5 (1241 flats), numerical Ingleton cutting planes converged to 2416/1329 ≈
1.8179082 (with leading dual weight on Ing(a, (c, d); a + t, c + t)).
• On ALL50 (2969 flats), numerical Ingleton cutting planes descended through 20/11 → 38/21 →
9/5 = 1.8000000.
Lifting the active Ingleton quadruples on ALL50 to Matúš’s family Mk (k ∈ N+ )
and extracting the exact dual solution over Q via symbolic Gauss–Jordan elimination
(SymPy.Matrix.gauss_jordan_solve) yields our compact, fully certified 38-row exact integer
certificate with common denominator D = 550576.
Proof of Theorem 1.1. By Lemma 2.2, it suffices to prove (3) for every difference-injective
pair (X, Y ) in G2 .
Construct the Q7A coupling (a, b, c, d, t) on G5 .
Our certificate
(cert_c3b_1002539_550576.json, SHA-256 108875b95baae756...) specifies 67 closed flats partitioned into 41 equal-law orbits, connected by 26 explicit bijective witness edges (all of path length
≤ 2) built solely from the symmetries of Proposition 3.1.
Sum the following 38 integer-weighted identities and inequalities:
5


540

Submodularity (29 rows)
Monotonicity (1 row)
Matúš M , M (2 rows)

10−1

3

[F2026] (1.826416)
[Iqb2026f] (1.820896)
This Work (1.820891)

47

Count (symlog scale)

Normalized dual weight wi/550576 (log scale)

(b) Certificate complexity vs. prior records

(a) Dual weight spectrum of the 32 active inequalities

10−2
10−3
10−4

102

101

72

42

24
7

38

7
2

100
10−5

0

5

10

15

20

25

0

30

Active non-bound inequality index (sorted by weight)

0

Vertices

Total rows

Non-Shannon
lemmas

Figure 3: (a) Normalized dual weight spectrum wi /550576 of the 32 active non-bound inequalities
(29 submodularities, 1 monotonicity, and the two Matúš cuts M3 , M47 ). (b) Proof complexity
compared with Farnamfar [7] and Iqbal [8].
• 1 elemental monotonicity inequality (w = 329) and 29 elemental submodularity inequalities
(positive integer weights ranging from 8 to 115024, Figure 3);
• 3 conditional-independence equalities from Steps 1–3 of Q7A , with integer weights 254723,
115024, and 49647;
• 2 standard four-variable Matúš inequalities from Theorem 2.3:


≤ 0,

(7)


≤ 0;

(8)

23 · − M3 (c, d), (a, d); (a + t, d), c + t


7 · − M47 d, a; c + t, a + t

• 3 boundary terms +377994 H(a) + 377986 H(b) + 246559 H(a + b).
After identifying flats along the 26 verified equal-law orbits, every intermediate non-empty orbit
cancels identically to 0 over Z, leaving only the objective orbit H(a, b) = H(X, Y ) with exact
coefficient +550576 and the empty-flat orbit H(∅) with coefficient +451963 (which vanishes
identically since H(∅) = 0). This yields (3) with zero slack:
550576 H(X, Y ) ≤ 377994 H(X) + 377986 H(Y ) + 246559 H(X + Y ).
Applying (3) also to (Y, X) (using H(Y −X) = H(X −Y ) and H(Y +X) = H(X +Y )) and averaging
the two inequalities preserves the exact denominator 550576 because (377994+377986)/2 = 377990 ∈
Z, giving (4). Finally, 377990+377990+246559 = 1002539 and 122·550576−1002539·67 = 159 > 0,
proving (5).

5

Independent Zero-Float and Lean 4.36.0 Verification

All computational artifacts are archived in the open-source MIT companion repository (https:
//github.com/lluiseriksson/c3b-katz-tao-world-record) and independently verified across
three audit layers (Table 2):
1. AST-Audited Pure-Stdlib Zero-Float Verifier (verify_c3b_zero_float.py): Uses
strictly arbitrary-precision integers and fractions.Fraction (zero floating-point literals,
zero float/complex calls, zero math/numpy/scipy imports, zero true-division operators:
AST=(0,0,0,0)). It independently recomputes pure-Z HNF and difference-injective closure of
6


Table 2: Artifact manifest and bit-exact SHA-256 checksums for full reproducibility.
Artifact

Audit Status

SHA-256 (prefix)

cert_c3b_1002539_550576.json
verify_c3b_zero_float.py
C3bWorldRecord.lean
AuditAxioms.lean

67 flats, 41 orbits, 38 rows, pure Z
AST=(0,0,0,0), 12/12 neg. controls
Pure-Init Lean 4.36.0, 16 thms, 0 warn
0 sorryAx, 0 native_decide

108875b95baae756...
57e34e470b0a58b9...
828c956216d20784...
493b548239b73c67...

all 67 flats, checks all 26 bijective equal-law witness edges both forward and backward, validates
all 38 rows and exact zero-residual cancellation, and passes 12/12 adversarial negative controls
(corrupted weights, unclosed flats, unauthorized symmetry maps, dropped witnesses, invalid
k = 0, swapped Matúš arguments, and dropped cuts).
2. Standalone Pure-Init Lean 4.36.0 Formalization (C3bWorldRecord.lean): Compiles
under -DwarningAsError=true with zero Mathlib dependencies, zero sorryAx, and zero
native_decide or Lean.ofReduceBool. Sixteen declarations audited by AuditAxioms.lean
kernel-verify every flat closure, all 26 exact-integer bijective witness certificates, orbit connectedness, all 38 row definitions, exact zero-residual cancellation (cert_exact_cancellation) and
basis-by-basis symbolic identity across all 41 orbits (cert_symbolic_identity), the arithmetic
symmetrization step (katz_tao_symmetrization_arith), an auxiliary arithmetic combination
lemma (katz_tao_soundness_from_identity), and strict rational comparisons against [8, 7, 1].
3. Pytest + SymPy Cross-Verification (test_c3b_world_record.py): Executes pytest
-q -W error (5/5 passing, 0 warnings) independently checking all rational gaps via
SymPy.Rational.
Remark 5.1 (Transparent scope of formalization). In C3bWorldRecord.lean, the finite combinatorial and algebraic certificate on Q7A —pure-Z HNF and difference-injective closure of all 67
flats, all 26 bijective integer-combination witness checks, orbit connectedness, the exact expansion
of all 38 rows including M3 and M47 , exact zero-residual cancellation (cert_exact_cancellation,
cert_symbolic_identity), exact symmetrization arithmetic, and strict rational comparisons—is
kernel-verified from pure Init. The semantic probability-theoretic steps remain proved on paper: the
existence and equal-law symmetries of the Q7A coupling (Proposition 3.1), the fact that a verified
bijective linear law-map preserves Shannon entropy and that a closed flat’s entropy depends only
on its Z-span, the random-selector reduction (Lemma 2.2), the universal validity of Matúš’s fourvariable inequality Mk (A, B; C, D) ≥ 0 (Theorem 2.3 of [3], additionally spot-checked numerically
across 4,000 discrete distributions including Ingleton-violating distributions with Ing ≈ −0.114, with
zero violations), and the standard tensorization passage from (2) to (1).

References
[1] N. H. Katz and T. Tao, Bounds on arithmetic projections, and applications to the Kakeya
conjecture, Math. Res. Lett. 6 (1999), 625–630.
[2] Z. Zhang and R. W. Yeung, On characterization of entropy function via information inequalities,
IEEE Trans. Inform. Theory 44 (1998), 1440–1452.
[3] F. Matúš, Infinitely many information inequalities, Proc. IEEE Int. Symp. Inform. Theory
(ISIT 2007), 41–44.
[4] M. Lemm, New counterexamples for sums-differences, Proc. Amer. Math. Soc. 143 (2015),
3863–3868.
[5] B. Georgiev, J. Gómez-Serrano, T. Tao, and A. Z. Wagner, Mathematical exploration and
discovery at scale, arXiv:2511.02864 (2025).
7


[6] A. Tomar, Improved bounds for the Katz–Tao sum–difference exponent, preprint (2026).
[7] K. Farnamfar, New upper bounds for the Katz–Tao sum–difference exponent via stacked entropy
certificates, arXiv:2611.19594 (2026).
[8] R. Iqbal, 3b: improved upper bound C3b ≤ Call ≤ 122/67 (7-vertex pure-Shannon proof, Lean 4),
teorth/optimizationproblems PR #663 (Dec. 10, 2026).
[9] T. Tao et al., Optimization problems repository,
optimizationproblems (accessed Dec. 12, 2026).

8

https://github.com/teorth/
