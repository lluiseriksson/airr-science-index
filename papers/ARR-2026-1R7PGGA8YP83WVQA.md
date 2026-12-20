# Exact contact parameters and machine-verified certificates for spherical codes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1R7PGGA8YP83WVQA/](https://airr.science/papers/ARR-2026-1R7PGGA8YP83WVQA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1R7PGGA8YP83WVQA/ARR-2026-1R7PGGA8YP83WVQA-v1.pdf](https://airr.science/papers/ARR-2026-1R7PGGA8YP83WVQA/ARR-2026-1R7PGGA8YP83WVQA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1R7PGGA8YP83WVQA` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Drew Garman
- **Subjects:** Discrete geometry, Coding theory, Formal verification
- **Keywords:** spherical codes, Tammes problem, contact graphs, Butson Hadamard matrices, E8 root system, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.22/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261r7pgga8yp83wvqa.v1](https://n2t.net/ark:/77985/a1arr20261r7pgga8yp83wvqa.v1)

## How to Cite

> Drew Garman (2026). Exact contact parameters and machine-verified certificates for spherical codes. AIRR.SCIENCE, ARR-2026-1R7PGGA8YP83WVQA (v1). https://airr.science/papers/ARR-2026-1R7PGGA8YP83WVQA/

```bibtex
@article{arr_2026_1r7pgga8yp83wvqa,
  author  = {Drew Garman},
  title   = {{Exact contact parameters and machine-verified certificates for spherical codes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1R7PGGA8YP83WVQA (v1)},
  url     = {https://airr.science/papers/ARR-2026-1R7PGGA8YP83WVQA/},
}
```

## Abstract

We present exact algebraic constructions and Lean 4 machine-verified certificates for spherical codes across S^2 through S^31 (ambient dimensions 3<= d<= 32). Our main geometric framework unifies real weighing-matrix orthoplex antiprisms and complex Butson-3 / Paley-3 k-triangle antiprisms into a universal m-simplex generalized-weighing antiprism family of N=2(m+1)k unit vectors on S^mk (d=mk+1) with exact contact parameter t^*(m,s)=1/(2ms+1) solving (4m^2s-1)t^2+2t-1=0, a rational-Gram subsequence t^*=1/(2mr+1) in Q whenever s=r^2, and an orthogonal direct-sum lift X+ O_r preserving nonnegative upper bounds on S^d+r-1. Applying this framework to four explicit weighing-matrix witnesses — a 2-block circulant BH(12,3), the Paley-3 matrix CW(14,13), the quartic Paley matrix GW(10,9;Z_4) (yielding a 63-regular rational-Gram code with N=80 and t^*=1/19 on S^30), and F_3CW(5,4) — together with X+ O_r lifts yields thirty strict improvements over the December 1, 2026 pre-Borisov snapshot of the Table of Spherical Codes for 25<= d<= 32 (margins up to -0.007176). Against the live spherical-codes.org table as of December 4, 2026, sixteen of these thirty codes remain standing world records (the BH(12,3) and CW(14,13) codes and their + O_1 lifts across d in {25,26,29,30}), while the remaining fourteen (d in {27,31,32}) have since been superseded by Vadim Borisov (2026) and are retained as formally verified pre-Borisov historical improvements and explicit algebraic witnesses. Four standalone Lean 4 modules (108 public declarations, zero sorry, zero native_decide, standard axioms only) verify the scalar identities, concrete matrix orthogonality checks, vector-level code and lift feasibility (<= t^*), root isolations, and all thirty strict pre-Borisov benchmark inequalities; entrywise Gram rationality, exact contact attainment, spectra, and regularity are proved geometrically in the text. We also classify tight-frame collapse in the m=1,2 families and include exact certificates for sharp Delsarte bounds, low-dimensional witnesses, and the E_8-to-600-cell projector.

## Full Text

Exact contact parameters and machine-verified certificates for
spherical codes
Drew Garman
BeaconLight Research, Phoenix, AZ
dru@drewgarman.dev
December 2026∗
Abstract
We present exact algebraic constructions and Lean 4 machine-verified certificates for spher-
ical codes across S2 through S31 (ambient dimensions 3 ≤ d ≤ 32). Our main geometric
framework unifies real weighing-matrix orthoplex antiprisms and complex Butson-3 / Paley-
3 k-triangle antiprisms into a universal m-simplex generalized-weighing antiprism family of
N = 2(m + 1)k unit vectors on Smk (d = mk + 1) with exact contact parameter t∗(m, s) =
1/(2m√s+1) solving (4m2s−1)t2+2t−1 = 0, a rational-Gram subsequence t∗ = 1/(2mr+1) ∈ Q
whenever s = r2, and an orthogonal direct-sum lift X ⊕Or preserving nonnegative upper bounds
on Sd+r−1. Applying this framework to four explicit weighing-matrix witnesses—a 2-block circu-
lant BH(12, 3), the Paley-3 matrix CW (14, 13), the quartic Paley matrix GW (10, 9; Z4) (yield-
ing a 63-regular rational-Gram code with N = 80 and t∗ = 1/19 on S30), and F3 ⊗ CW (5, 4)—
together with X ⊕ Or lifts yields thirty strict improvements over the December 1, 2026 pre-
Borisov snapshot of the Table of Spherical Codes [14] for 25 ≤ d ≤ 32 (margins up to −0.007176).
Against the live spherical-codes.org table as of December 4, 2026, sixteen of these thirty
codes remain standing world records (the BH(12, 3) and CW (14, 13) codes and their ⊕O1 lifts
across d ∈ {25, 26, 29, 30}, credited in [14]), while the remaining fourteen (d ∈ {27, 31, 32})
have since been superseded by Vadim Borisov (2026) and are retained as formally verified pre-
Borisov historical improvements and explicit algebraic witnesses. Four standalone Lean 4 mod-
ules (108 public declarations, zero sorry, zero native_decide, standard axioms only) verify
the scalar identities, concrete matrix orthogonality checks, vector-level code and lift feasibility
(≤ t∗), root isolations, and all thirty strict pre-Borisov benchmark inequalities; entrywise Gram
rationality, exact contact attainment, spectra, and regularity are proved geometrically in the
text. We also classify tight-frame collapse in the m = 1, 2 families and include exact certificates
for sharp Delsarte bounds, low-dimensional witnesses, and the E8-to-600-cell projector.
1 Contact parameters and sharp cardinality bounds
The separation problem of Tammes [1] asks how far apart the closest two points can be placed
on S2; its higher-dimensional spherical-code generalization seeks to minimize s(X) = maxu̸=v⟨u, v⟩
over N -point sets X ⊂ Sd−1 (ambient dimension d). A contact is an unordered pair attaining this
maximum. Prescribing s instead gives a cardinality problem. The linear programming method
of Delsarte, Goethals and Seidel [4] connects these problems for the sharp configurations studied
by Cohn and Kumar [7]. Other bounds exploit local geometry [8] or semidefinite programming
[9, 12, 13].
Experimental optimization of spherical codes in moderate dimensions repeatedly reveals highly
regular two-latitude and three-latitude configurations whose contact parameters satisfy low-degree
1

algebraic equations. Specifically, in our exploratory pipeline we minimized the smooth log-sum-exp
minimax surrogate Eβ (X) = β−1 log ∑ i<j exp(β⟨xi, xj ⟩) on (Sd−1)N via multi-start L-BFGS while
annealing β from 20 to 5 × 103, then inspected the Gram spectrum, latitude decomposition, and
integer relations (via PSLQ on s(X)) of the resulting near-optima. At (d, N ) = (7, 18), (11, 30),
(13, 36), and (19, 54), numerical runs consistently converged to two equal-size opposite-latitude
layers whose horizontal projections decomposed into mutually orthogonal equilateral triangles with
three-valued cross-layer inner products, matching the tabulated quadratic roots (4√s − 1)/(16s − 1)
for s = 3, 4, 6, 9. Extracting this exact Gram structure led first to the unified real weighing-matrix
orthoplex antiprism family of Section 3, and then to its complex cube-root and higher-m simplex
generalized-weighing generalizations together with orthogonal direct-sum lifts X ⊕ Or in Section 4.
To make the prior-art boundary explicit: classical Paley conference and Hadamard matrices [2],
Butson generalized Hadamard matrices [3], and generalized weighing matrices over cyclic groups
constructed from finite-field multiplicative characters (see e.g. de Launey and Flannery [11]) are
established combinatorial matrix families, and two-latitude / opposite-simplex spherical-code con-
structions have precedents in Ericson and Zinoviev [6] and Ballinger et al. [10]. Our contribution is
(i) the unified m-simplex generalized-weighing antiprism framework (Theorems 3, 4, and 5) with its
universal contact parameter t∗(m, s) = (2m√s + 1)−1, rational-Gram square-weight subsequence,
and tight-frame collapse classification; (ii) the explicit 2-block circulant BH(12, 3) realization and
the spherical-code applications of BH(12, 3), CW (14, 13), GW (10, 9; Z4), and CW (15, 12) together
with X ⊕ Or lifts; and (iii) thirty formally verified strict improvements over the December 1, 2026
pre-Borisov snapshot of the Table of Spherical Codes [14] across ambient dimensions d ∈ [25, 32]—
consisting of sixteen standing world records on spherical-codes.org as of December 4, 2026
(BH(12, 3) and CW (14, 13) together with their ⊕O1 lifts) and fourteen pre-Borisov historical im-
provements subsequently superseded by Vadim Borisov (2026)—backed by machine-verified Lean 4
feasibility and benchmark-comparison certificates. We begin with the sharp Delsarte linear pro-
gramming bounds and four exact Gram witnesses on S3 (d = 4).
Theorem 1. The even demicube on S4 (d = 5) and the Schläfli polytope 221 on S5 (d = 6) attain
A(5, 1/5) = 16 and A(6, 1/4) = 27, respectively. On S3 (d = 4) there exist rank-four Gram matrices
of orders 12, 19, 20, 24 with respective contact parameters 1/4, (
√
13 − 1)/6, (
√
13 − 1)/6, 1/2. The
first and last matrices are rational.
Let A(d, s) denote the largest size of a code on the unit sphere Sd−1 whose distinct vectors have
inner product at most s. In ambient dimension d, the first four Gegenbauer polynomials normalized
by Pk(1) = 1 are
P0 = 1, P1 = x, P2 = dx2 − 1 d − 1 , P3 = (d + 2)x3 − 3x d − 1 .
For a nonempty code C of size M , the addition formula for spherical harmonics gives
∑
u,v∈C
Pk(⟨u, v⟩) ≥ 0.
Thus if F = ∑ k fkPk has f0 > 0, fk ≥ 0 and F ≤ 0 on [−1, s], summing first in the Gegenbauer
basis and then over the diagonal and off-diagonal pairs gives
f0M 2 ≤ ∑
u,v∈C
F (⟨u, v⟩) ≤ M F (1).
2

The demicube on S4 (d = 5). For d = 5, direct expansion in the two bases gives
F (x) = (x − 1/5)(x + 3/5)2 = x3 + x2 + 3x/25 − 9/125
= 16 125 P0 + 96 175 P1 + 4 5 P2 + 4 7 P3.
All four coeﬀicients are positive. The square factor gives F (x) ≤ 0 for x ≤ 1/5, and F (1)/f0 =
(256/125)/(16/125) = 16. The even-parity sign vectors in five coordinates, divided by
√
5, attain
the bound. Distinct signs differ in two or four positions, so their inner products are 1/5 and −3/5.
The Schläfli code on S5 (d = 6). For d = 6 the corresponding identity is
F (x) = (x − 1/4)(x + 1/2)2 = x3 + 3x2/4 − 1/16
= 1 16 P0 + 3 8 P1 + 5 8 P2 + 5 8 P3.
Again all coeﬀicients are positive, F (x) ≤ 0 for x ≤ 1/4, and F (1)/f0 = (27/16)/(1/16) = 27. For
attainment take the pole e6, the sixteen vectors (
√
3 ϵ/4, 1/4) with even-parity signs ϵ ∈ {±1}5,
and the ten vectors (±
√
3 ei/2, −1/2) for 1 ≤ i ≤ 5. Their off-diagonal inner products belong to
{1/4, −1/2}.
In either equality case every off-diagonal inner product is a zero of F . Omitting the larger
zero would force a constant negative off-diagonal entry and hence a Gram matrix of rank at least
M − 1 > d. Thus each construction also minimizes the maximal inner product at its stated
cardinality. All polynomial normalizations, expansions, coeﬀicient signs, interval nonpositivity
inequalities, and ratios 16 and 27 are verified in TammesExactCerts.lean.
Four Gram witnesses on S3 (d = 4). On S3, the kissing number A(4, 1/2) = 24 was proved
by Musin [8], optimality and uniqueness of the 24-cell (D4 root system) by de Laat, Leijenhorst
and de Muinck Keizer [12], and optimality and classification at N = 12 by Leijenhorst [13]; the
quadratic 3t2 + t − 1 = 0 at (d, N ) = (4, 20) is tabulated in [14]. Moreover, Ballinger et al. [10, §3.2,
Table 7] give a one-parameter explicit Gram matrix for twelve points on S3 which, upon setting
a = 1/4, reproduces the order-12 matrix G below up to simultaneous row and column permutation.
Our contribution at N = 12 is the compact block-Schur presentation G = AB−1AT /4, where A
stacks B above L and
B =


4 1 1 1
1 4 1 1
1 1 4 −2
1 1 −2 4

 , LT =


1 −2 1 1 −2 0 −3 −3
−2 1 1 −2 1 −3 −3 0
1 1 −2 1 1 −3 0 −3
1 1 0 −3 −3 1 −2 1

 .
Direct expansion gives det B = 108 > 0 (with leading principal minors 4, 15, 54, 108), so G is
well-defined and symmetric. It has unit diagonal and satisfies G2 = 3G; symmetry and G2 = 3G
immediately imply that G is positive semidefinite with eigenvalues in {0, 3} and rank tr(G)/3 = 4.
The inner products −3/4, −1/2, 0, and 1/4 occur in 12, 12, 6, and 36 unordered pairs, respectively.
For the other orders set G = XX T using the following rows. For order twenty put t = ( √ 13 − 1)/6
and take
(ϵ/
√
3, 0) (ϵ ∈ {±1}3), (± √ 3 tei, ± √ t) (1 ≤ i ≤ 3)
with independent signs. The equation 3t2 + t = 1 normalizes the rows. Cube pairs contribute
±1/3, −1, mixed pairs ±t, and octahedral pairs ±t, ±(1−2t), −1. Each cube vertex has six contacts,
each remaining vertex eight. Deleting one cube row leaves 66 of the 72 edges. Both matrices span
3

four dimensions and their entry field is Q(
√
13). For order twenty-four take the eight signed
coordinate axes and the sixteen half-sign vectors in four dimensions. Their outer products sum to
6I4 and every vertex has eight neighbors at 1/2. Likewise, deletions from the two sharp codes give
exact feasible thresholds for orders 14, 15 on S4 and 22 through 26 on S5: in each deletion range,
any surviving subset omitting all larger-root pairs would have a constant negative off-diagonal inner
product and hence a Gram matrix of rank at least N − 1 > d, a contradiction.
2 Two cyclic orbits on the three-sphere
At (d, N ) = (4, 26), the Table of Spherical Codes [14] credits Sloane, Hardin, Smith and collab-
orators and Nurmela for the best-known configuration and tabulates the maximal inner product
0.540789617698 together with the primitive degree-six polynomial p(t) below. Here we give an ex-
plicit two-orbit Z/13Z unit tight-frame realization, an exact cyclotomic resultant derivation of p(t)
with a hand-checkable finite-field irreducibility certificate, and a Lean 4.33.1 machine-verified isola-
tion of its real root. Note that equality of contact parameters alone does not establish congruence
with the tabulated configuration, nor does this construction prove global optimality at N = 26.
Theorem 2. Two orbits of Z/13Z form a unit tight frame on S3 (d = 4) with 78 contacts. The
primitive irreducible polynomial of its contact parameter is
p(t) = 3392t6 + 2112t5 − 496t4 − 656t3 − 132t2 + 6t − 1.
Its root in (540789/106, 540790/106) is unique.
Write cj = cos(2πj/13) and z = exp(2πi/13). Put D = c1 − c5, S = c4 + c6, U = D2 + S2,
V = 2Dc5 − S2, and r = (−V + √ V 2 − 4U c2 5)/(2U ). With a = √r, b = √1 − r, take the vectors
(az2k, bz3k), (−bz2k, −az3k) (0 ≤ k < 13)
in C2 with its real inner product. Character orthogonality cancels mixed terms in the frame
operator; the two real coordinate planes each receive 13(a2 + b2)I2/2. Within the first orbit the
product at displacement j is rc2j + (1 − r)c3j . The other orbit interchanges the weights, permuting
the displacements by multiplication by five up to sign. Cross products are −ab(c2j + c3j ), with
j = 0 giving −2ab < 0.
For a hand-checkable interval separation, enclose 1000cj for j = 1, . . . , 6 between the consecutive
integers with lower endpoints 885, 568, 120, −355, −749, −971; these follow by isolating the six roots
of h(2cj ) = 0 below in decreasing order. In the quadratic U r2 + V r + c2 5 = 0 we have U > 0,
U (0.788)2 + V (0.788) + c2 5 < 0, and U (0.791)2 + V (0.791) + c2 5 > 0, isolating the larger root in
(0.788, 0.791). At this root, −S > 0 and c5 + Dr > 0, selecting the unsquared branch t = c5 + Dr =
−abS > 0. Using r ∈ (0.788, 0.791) and the upper endpoints of the 1000cj brackets yields explicit
rational upper bounds for all five competing within-orbit displacements in the first orbit:
j = 1 : rc2 + (1 − r)c3 < 476/1000, j = 2 : rc4 + (1 − r)c6 < −482/1000,
j = 3 : rc6 + (1 − r)c4 < −839/1000, j = 4 : rc5 + (1 − r)c1 < −401/1000,
j = 5 : rc3 + (1 − r)c2 < 216/1000,
every one of which lies strictly below 0.476 < 0.540 < t. Hence the within-orbit maximum occurs
solely at j = ±6 in the first orbit (and by the multiplication-by-five symmetry at j = ±4 in the
4

second). For the cross-orbit products −ab(c2j + c3j ), the six nonzero displacements partition into
three cosine sums whose 1000cj brackets give
c2 + c3 ∈ (688/1000, 690/1000), c1 + c5 ∈ (136/1000, 138/1000),
c4 + c6 = S ∈ (−1326/1000, −1324/1000).
Since −ab < 0, only c4 + c6 < 0 produces a positive cross-orbit inner product, occurring solely at
j = ±2, ±3. Every vertex therefore has six contacts, giving 26 · 6/2 = 78 edges.
For elimination set y = 2c1, h = y6 + y5 − 5y4 − 4y3 + 6y2 + 3y − 1, obtained by pairing
inverse powers in the thirteenth cyclotomic equation. Starting with c0 = 1, c1 = y/2, recur by
cj+1 = ycj − cj−1 modulo h. Eliminating r = (t − c5)/D gives the rational polynomial identity
Resy
(
h, t2D2 − (t − c5)(c1 − t)S2) = 2−24p(t)2.
For irreducibility of p(t) over Q, note that its leading coeﬀicient 3392 ≡ 2 (mod 3) survives reduc-
tion modulo 3. Making p mod 3 monic yields f (x) = x6 + x4 − x3 + 1 ∈ F3[x]. One verifies directly
in F3[x] that f has no roots (f (0) = 1, f (1) = 2, f (−1) = 1), that gcd(f (x), x3k − x) = 1 for
k = 2, 3, and that x36 ≡ x (mod f ). Hence f is irreducible over F3, and therefore the primitive
polynomial p is irreducible over Q.
Endpoint arithmetic and uniqueness. Put D = 106, a = 540789/D, and b = 540790/D.
Clearing the common positive denominator gives
D6p(a) = −505542147418851600221704793706688,
D6p(b) = 312889925698419939550119232000000.
Consequently p(a) < 0 < p(b), so continuity supplies a real zero in (a, b). Translation to the
half-line u = t − 1/2 ≥ 0 gives
p(1/2 + u) = − 25 + 430u + 3960u2 + 12112u3
+ 17504u4 + 12288u5 + 3392u6.
Each nonlinear term is increasing on [0, ∞) and the linear term increases strictly. Hence p has
exactly one zero in (a, b), indeed exactly one in [1/2, ∞). Endpoint signs, strict monotonicity on
[1/2, ∞), and real-root uniqueness in (a, b) are machine-verified in TammesExactCerts.lean.
3 Orthoplexes on opposite latitudes
Several classical spherical codes—including the cube on S2 (d = 3), the 5-demicube on S4 (d = 5),
and the 32-point Hadamard code of Ericson and Zinoviev [6] on S8 (d = 9)—can be viewed as two
orthoplexes placed on opposite latitudes with a relative orthogonal rotation. The following theorem
unifies all such constructions arising from weighing matrices M M T = sIm (including symmetric
conference matrices of Paley [2] and Hadamard matrices) and classifies precisely when the resulting
code collapses to a unit tight frame.
Theorem 3 (Unified orthoplex antiprism family). Let m ≥ 2 and let M be an m × m weighing
matrix with entries in {0, ±1} and M M T = sIm, where s > 0 (in particular, any symmetric
5

{0, ±1}-matrix with M 2 = sIm). Write qi for the rows of Q = M/√s. The rotated orthoplex
antiprism on Sm (d = m + 1) consists of the following N = 4m points:
(±
√
1 − t ei,
√
t), (±
√
1 − t qi, −
√
t) (1 ≤ i ≤ m).
For this fixed Q, the common squared height u ∈ (0, 1) minimizing the maximum off-diagonal inner
product equals the resulting contact parameter
t = t∗(m, s) = 1 2√s + 1 , (4s − 1)t2 + 2t − 1 = 0.
The contact graph is (2m − 2 + s)-regular with 2m(2m − 2 + s) edges. Its vertex Gram matrix G
satisfies
G(G − 4mtI)(G − 4(1 − t)I) = 0.
The two positive spectral values coincide precisely for (m, s) = (2, 1) and (4, 4).
Proof. Since M M T = sIm, the matrix Q = M/√s is orthogonal with h = maxij |Qij | = 1/√s.
At any common squared height u ∈ (0, 1) the same-layer off-diagonal inner products are u and
2u − 1 ≤ u (using m ≥ 2 so that orthogonal same-layer pairs exist), while the largest cross-layer
product is (1 − u)h − u. The increasing function u and decreasing function (1 − u)h − u cross
uniquely at u = h/(2 + h) = 1/(2√s + 1), giving the positive root of (4s − 1)t2 + 2t − 1 = 0. Every
row and column of M has squared norm s, hence exactly s nonzero entries. Each vertex meets
2m − 2 same-layer vertices and one sign per nonzero entry across layers, giving degree 2m − 2 + s
and 2m(2m − 2 + s) edges.
Stack the points as rows of X. Summing the outer products by sign pairs cancels the mixed
blocks, and each horizontal orthonormal basis contributes 2(1 − t)Im. Thus
X T X = diag(4(1 − t)Im, 4mt).
Its positive eigenvalues occur on subspaces of dimensions m and one. The same positive spectrum
occurs in G = XX T , giving the spectral identity. Tightness means mt = 1 − t, or m = 2√s, i.e.
m2 = 4s. Since 1 ≤ s ≤ m, we have m2 ≤ 4m, so m ≤ 4 and m is even, giving (m, s) = (2, 1) or
(4, 4).
The geometric equivalence and general weighing-matrix classification above are proved in the
text; in TammesOrthoplexFamily.lean we machine-verify in Lean 4.33.1 the arithmetic collapse
equation m2 = 4s for conference and Hadamard parameters (s ∈ {m − 1, m}), the exact positive
roots t∗ = 1/5 (s = 4) and t∗ = 1/7 (s = 9), the real-root isolation intervals for S6 (s = 5) and
S8 (s = 8), and the contact-degree and edge-count formula evaluations at the six parameter pairs
(m, s) ∈ {(4, 4), (6, 5), (8, 8), (10, 9), (12, 12), (14, 13)}.
The tight cases. At (2, 1) (S2, d = 3) the horizontal bases agree up to signed permutation.
Rotating both squares by π/4 gives the cube {±1/
√
3}3. At (4, 4) (S4, d = 5) take the normalized
5-demicube of sign vectors with even parity of minus signs. Slicing by the last coordinate gives
two horizontal orthoplexes: within each four-sign parity class, distinct nonopposite vectors differ in
two places. Between classes the normalized horizontal products are ±1/2, and the squared height
is 1/5. This realizes the Hadamard member up to isometry: every order-four Hadamard matrix
is equivalent under signed row and column permutations. Indeed, after making the first row and
column positive, each remaining row has just one further positive entry, in a distinct column.
6

Paley conference matrices and a rational Gram code on S10. Using the finite-field confer-
ence matrix construction of Paley [2], for m = 6 (S6, d = 7) index a symmetric conference matrix
C6 by {∞} ∪ F5: set its diagonal to zero, its off-diagonal infinity entries to one, and its finite entries
to χ(i − j) for the quadratic character χ with χ(0) = 0. Dotting rows gives C6CT 6 = 5I6. Hence
Q = C6/
√
5 gives s = 5, t∗ = (2 √ 5 − 1)/19, vertex degree 15, and 180 edges. Deleting one vertex
leaves 165 edges; deleting both ends of an edge leaves 151.
The same Paley construction over F9 gives C10 on S10 (d = 11): symmetry follows from χ(−1) =
1, and for distinct finite indices the character correlation is −1 since x ↦→ (x − i)/(x − j) takes
x ⁄= j bijectively onto F9 \ {1}. Hence C2 10 = 9I10 (s = 9), yielding a code on S10 with N = 40,
rational contact parameter t∗ = 1/7, degree 27, and 540 edges. Although the unit coordinates
involve square roots, the entire 40 × 40 Gram matrix is rational: same-layer off-diagonal inner
products are 1/7 and −5/7, while cross-layer inner products are −1/7 (from zero entries of C10)
and −1/7 ± 2/7 ∈ {−3/7, 1/7} (from nonzero entries of C10).
A Hadamard core outside the family. For m = 7 (S7, d = 8) let H8 = ( 1 1 1 −1 )⊗3 and delete
its first row and column to form M . With J the all-ones matrix, M 2 = 8I − J and M J = −J.
Consequently
Q =
√
2
4 M +
√
2−4
28 J
squares to I7. The four negative entries per row have magnitude h = (2 + 3
√
2)/14, exceeding the
other three magnitudes. This gives t = (1 + 2
√
2)/21 and 224 edges (degree 16) on S7.
Deletions of the 32-point Hadamard code on S8. For m = 8 (S8, ambient dimension d = 9),
Theorem 3 with Q = H8/
√
8 recovers the 32-point Hadamard code credited to Ericson and Zinoviev
[6] in [14], with contact parameter t∗ = (4 √ 2 − 1)/31 ≈ 0.150221104823 solving 31t2 + 2t − 1 = 0,
degree 22, and 352 edges. Every orthogonal row in R8 has an entry of magnitude at least 1/ √ 8,
proving optimality at N = 32 within this two-latitude orthoplex ansatz with balanced heights
(global optimality among unrestricted 32-point codes on S8 is not proved here). Deleting at most
five vertices preserves a contact, since each surviving vertex originally had 22 neighbors; hence these
deletion subconfigurations attain the same contact parameter t∗ for every 27 ≤ N ≤ 32. The Table
of Spherical Codes [14] lists the same quadratic parameter at (9, 31) and (9, 32), but records strictly
smaller published upper bounds at N = 27 (0.149913487586) and N = 28 (0.150185176423). Thus
the constant contact value across 27 ≤ N ≤ 32 is a property of these deletion subconfigurations
rather than an optimal plateau.
4 Complex Butson-3 and Paley-3 triangle antiprisms
Replacing the real antipodal pairs {±ei} ⊂ Rm in Theorem 3 by k mutually orthogonal equilateral
triangles {ωaej : a ∈ {0, 1, 2}} ⊂ Ck ∼= R2k (ω = e2πi/3 = −1/2 + ( √ 3/2)i) and real weighing
matrices by complex Butson-3 weighing matrices W ∈ {0, 1, ω, ω2}k×k [3] yields a parallel family of
N = 6k unit vectors on S2k (ambient dimension d = 2k + 1). Because − Re(ωr) ∈ {1/2, 1/2, −1}
achieves maximum 1/2 rather than 1, the cross-layer peak is halved relative to the real orthoplex
case, sharpening the contact parameter from (2√s + 1)−1 to (4√s + 1)−1.
Theorem 4 (Complex Butson-3 / Paley-3 k-triangle antiprism family). Let k ≥ 2 and let W ∈
{0, 1, ω, ω2}k×k satisfy W W ∗ = sIk with s ≥ 1. Write ql ∈ Ck for the rows of the unitary matrix
Q = W/√s ∈ U (k). Under the isometric real embedding Ck ⊕ R ∼= R2k+1 with inner product
7

⟨(u, z), (v, w)⟩ = Re⟨u, v⟩C + zw, define the N = 6k unit vectors on S2k (d = 2k + 1) by
uj,a =
(√
1 − t∗ ωaej , √ t∗) , vl,b = ( − √ 1 − t∗ ωbql, − √ t∗)
for 1 ≤ j, l ≤ k and a, b ∈ {0, 1, 2}, where
t∗ = t∗(s) = 1 4√s + 1 = 4√s − 1 16s − 1 , (16s − 1)(t∗)2 + 2t∗ − 1 = 0.
Then every pair of distinct vectors has inner product at most t∗, the contact graph is (3k − 3 + 2s)-
regular with 3k(3k − 3 + 2s) edges, and the 6k × 6k Gram matrix G satisfies
G(G − 6kt∗I)(G − 3(1 − t∗)I) = 0.
Tight-frame collapse 6kt∗ = 3(1 − t∗) occurs if and only if k2 = 4s; under 1 ≤ s ≤ k and the Butson
divisibility condition s = k ⇒ 3 | k, this holds exclusively at (k, s) = (2, 1). Moreover, whenever
s = r2 is a perfect square, t∗ = 1/(4r + 1) ∈ Q and the entire Gram matrix G is rational.
Proof. Each vector has squared norm (1 − t∗) + t∗ = 1 since |ωa| = 1 and ‖ql‖2 C = 1. Within the
upper layer, distinct triangles (j ⁄= j′) have inner product t∗, while distinct vertices in the same
triangle (j = j′, a ⁄= a′) have inner product (1 − t∗)(−1/2) + t∗ = (3t∗ − 1)/2 < t∗ (as t∗ < 1). The
same holds within the lower layer because QQ∗ = Ik. Across layers,
⟨uj,a, vl,b⟩ = 1 − t∗ √s Re ( −ωa−bWlj ) − t∗.
If Wlj = 0, this equals −t∗ < t∗. If Wlj = ωc, then − Re(ωa−b−c) ∈ {1/2, 1/2, −1}, giving two
contacts at (1 − t∗)/(2√s) − t∗ = t∗ (since (1 − t∗)/(2√s) = 2t∗ ⇐⇒ t∗ = 1/(4√s + 1)) and one
pair at −(1 − t∗)/√s − t∗ = −5t∗. Each vertex therefore has 3(k − 1) same-layer contacts and 2s
cross-layer contacts, yielding degree 3k − 3 + 2s and 3k(3k − 3 + 2s) edges.
For the Gram spectrum, each equilateral triangle {ωaej }2 a=0 contributes (3/2)I2 to the real
frame operator on its coordinate plane, while the upper and lower layers cancel all mixed horizontal–
vertical blocks. Hence X T X = diag(3(1 − t∗)I2k, 6kt∗), giving the cubic annihilating polynomial
for G = XX T (which reduces to a quadratic minimal polynomial in the tight case 6kt∗ = 3(1 − t∗)).
Tightness means 6kt∗ = 3(1 − t∗), i.e. 2kt∗ = 1 − t∗ = 4√s t∗, hence k2 = 4s. With 2 ≤ k and
1 ≤ s ≤ k, we have k2 ≤ 4k, so k ∈ {2, 3, 4}. The case k = 3 gives 4 ∤ 9, and (k, s) = (4, 4) requires
a BH(4, 3) matrix, which cannot exist since any two orthogonal rows over {1, ω, ω2} have inner
product 0 ∈ Z[ω] only when 3 | k. Thus (k, s) = (2, 1) is the unique tight-frame solution. Finally, all
entries of G lie in {1, t∗, −t∗, −5t∗, (3t∗ − 1)/2}, which is rational whenever t∗ = 1/(4r + 1) ∈ Q.
Explicit Eisenstein-integer witnesses and Paley-3 matrices. Recall from finite-field design
theory (see e.g. [3, 11]) that for every prime power q ≡ 1 (mod 3), letting χ : F∗ q → {1, ω, ω2}
be a nontrivial multiplicative cubic character with χ(0) = 0 (χ(−1) = 1 since gcd(2, 3) = 1) and
indexing CW (q + 1, q) by {∞} ∪ Fq with zero diagonal, W∞,x = Wx,∞ = 1, and Wi,j = χ(i − j) for
i, j ∈ Fq gives a complex-symmetric matrix satisfying W W ∗ = qIq+1. Applying Theorem 4 to these
known matrix families and to a 2-block circulant witness at k = 12 yields the following spherical
codes:
• For q = 4 (k = 5, s = 4), Paley-3 CW (5, 4) yields a 30-point rational-Gram code on S10
(d = 11) with t∗ = 1/9, degree 20, and 300 edges, matching row (11, 30) of [14].
8

• For k = 9, s = 9, the Kronecker square BH(9, 3) = F3 ⊗ F3 (where (F3)ab = ωab) yields a
54-point rational-Gram code on S18 (d = 19) with t∗ = 1/13, degree 42, and 1134 edges,
matching row (19, 54) of [14]. Similarly BH(3, 3) = F3 and BH(6, 3) match rows (7, 18)
(47t2 + 2t − 1 = 0) and (13, 36) (95t2 + 2t − 1 = 0) of [14].
• For k = 12, s = 12 (S24, d = 25), we located an explicit BH(12, 3) witness by a finite
backtracking search over 2-block 6 × 6 circulant matrices W12 =
( A B
C A
)
with entries in
{1, ω, ω2} (normalizing leading phases and enforcing vanishing periodic Z6 cross-correlations
AA
T
+ BB
T
= 12I6 and AC
T
+ BA
T
= 0). Taking A, B, C to be the 6 × 6 circulant matrices
(entry (i, j) given by index j − i mod 6) whose first rows have ω-exponents
a = (0, 0, 1, 0, 1, 2), b = (0, 0, 0, 0, 2, 1), c = (2, 2, 2, 2, 1, 0)
gives a BH(12, 3) matrix satisfying W12W ∗ 12 = 12I12. By Theorem 4, it produces a 72-point
3-distance code on S24 (57-regular, 2052 contacts) with
t∗(12) = 8
√
3 − 1
191 ≈ 0.067311028589, 191(t∗)2 + 2t∗ − 1 = 0.
• For q = 13 (k = 14, s = 13, S28, d = 29), choosing the primitive root 2 ∈ F∗ 13 and χ(2r) =
ωr mod 3 yields the Paley-3 matrix CW (14, 13) satisfying W14W ∗ 14 = 13I14. By Theorem 4, it
produces an 84-point 4-distance code on S28 (65-regular, 2730 contacts) with
t∗(13) = 4
√
13 − 1
207 ≈ 0.064841570540, 207(t∗)2 + 2t∗ − 1 = 0.
Universal m-simplex generalized-weighing antiprisms and orthogonal direct-sum lifts.
Theorem 5 below unifies both preceding families: taking simplex dimension m = 1 with k equal to
the weighing-matrix order (denoted m in Theorem 3) recovers Theorem 3, while m = 2 recovers
Theorem 4.
Theorem 5. Let m ≥ 1 and k ≥ 1 be positive integers, let ∆m = {v0, . . . , vm} ⊂ Sm−1 ⊂ Rm be a
regular m-simplex (⟨va, vb⟩ = −1/m for a ⁄= b), and let ρ : G ↪→ O(m) be a faithful representation of
a subgroup G ≤ Sm+1 permuting ∆m. Suppose W = (Wlj )1≤l,j≤k ∈ ({0} ∪ ρ(G))k×k is a km × km
real block-weighing matrix of weight s ≥ 1 satisfying W W T = sImk, and set Q = s−1/2W ∈ O(mk).
Placing k mutually orthogonal copies of ∆m at latitude +z and k mutually orthogonal copies of
−∆m rotated by QT at latitude −z on Smk ⊂ Rmk ⊕ R (d = mk + 1, N = 2(m + 1)k points),
with z =
√
t∗(m, s), produces a spherical code of exact rank mk + 1 whose Gram matrix is positive
semidefinite and whose exact contact parameter is
t∗(m, s) = 1 2m√s + 1 = 2m√s − 1 4m2s − 1 , (4m2s − 1)(t∗)2 + 2t∗ − 1 = 0.
Its contact graph is ((m + 1)(k − 1) + ms)-regular. Whenever s = r2 is a perfect square, t∗ =
1/(2mr+1) ∈ Q and the entire N ×N Gram matrix is rational. Moreover, for any N -point spherical
code X ⊂ Sd−1 in which every pair of distinct vectors has inner product at most t ≥ 0, appending
the 2r coordinate basis vectors Or = {±ed+1, . . . , ±ed+r} yields an (N + 2r)-point orthogonal direct-
sum code X ⊕ Or ⊂ Sd+r−1 (and every subcode of size N ′ ≤ N + 2r) in which every pair of distinct
vectors has inner product at most t.
9

Proof. Within each latitude, distinct simplices are orthogonal in Rmk and have inner product
z2 = t∗, while distinct vertices of the same simplex have inner product z2 − (1 − z2)/m < t∗. Across
latitudes, a zero block Wlj = 0 gives inner product −t∗; a nonzero block Wlj = ρ(g) permutes ∆m,
so inner products between ∆m and −ρ(g)(∆m) = −∆m take the values −1 (once) and +1/m (m
times). Equating the cross-layer maximum (1 − t∗)/(m√s) − t∗ = t∗ yields t∗ = 1/(2m√s + 1) and
(4m2s − 1)(t∗)2 + 2t∗ − 1 = 0, attained whenever W has a nonzero block (guaranteed by s ≥ 1).
Each block row and column of W has s nonzero blocks, so each vertex has (m + 1)(k − 1) + ms
contacts. Because each centered simplex satisfies ∑m a=0 vavT a = ((m + 1)/m)Im and ∑m a=0 va = 0,
stacking the N points as rows of X gives the exact frame operator
X T X = diag
( 2(m + 1)
m (1 − t∗)Imk, N t∗
)
,
whose positive diagonal entries certify G = XX T ≽ 0 and rank(G) = mk + 1. For the orthogonal
direct sum X ⊕ Or, all cross inner products between X and Or are 0 ≤ t, and distinct vectors of Or
have inner products in {0, −1} ≤ t. Note that whenever at most δ vertices are deleted from X ⊕ Or
with δ strictly smaller than the base contact degree D = (m + 1)(k − 1) + ms, every surviving base
vertex retains at least one base neighbor, so the exact maximum s(X ′) = t∗ is attained (this holds
for every deletion in Table 1, where δ ≤ 4 < 57 ≤ D).
Two additional explicit witnesses yield nine further direct and lifted codes on S30 and S31
(six from GW (10, 9; Z4) and three from CW (15, 12)), while applying X ⊕ Or to BH(12, 3) and
CW (14, 13) produces twelve additional lifted codes (five and seven, respectively), combining with
the nine base codes on S24 and S28 for 9 + 9 + 12 = 30 strict improvements over the December 1,
2026 pre-Borisov baseline snapshot of [14]:
• Rational-Gram witness on S30 (m = 3, k = 10, s = 9, d = 31, N = 80, t∗ = 1/19).
Let F9 = F3[x]/(x2 + 1) with primitive generator g = 1 + x of F∗ 9 and quartic character
χ(gr) = r mod 4 ∈ Z4 (χ(−1) = 0). Represent Z4 ↪→ O(3) via the signed permutation matrix
P =


0 0 1
0 −1 0
−1 0 0

 , P 4 = I3, I3 + P + P 2 + P 3 = 0,
which cyclically permutes the four regular tetrahedron vertices 1√ 3 (1, 1, 1), 1√ 3 (1, −1, −1),
1√
3 (−1, 1, −1), and 1√ 3 (−1, −1, 1). Following the Paley generalized weighing construction [11],
define the block-symmetric matrix GW (10, 9; Z4) indexed by {∞} ∪ F9 by placing zero 3 × 3
blocks on the diagonal, identity blocks I3 on the off-diagonal ∞-border, and P χ(i−j) in each
off-diagonal finite block i ⁄= j ∈ F9 (note that a zero block is distinct from group exponent 0,
which yields P 0 = I3). Its expanded 30 × 30 matrix satisfies W30W T 30 = 9I30. By Theorem 5,
this yields a 63-regular, 4-distance spherical code on S30 (N = 80, 2520 contacts) with a
purely rational 80 × 80 Gram matrix (entries in {1, 1/19, −1/19, −5/19, −7/19}) and exact
contact parameter t∗ = 1/19 ≈ 0.052631578947 (19t∗ − 1 = 0). Its deletions and ⊕O1 lift gave
six pre-Borisov improvements at (31, 78–80) (margin −0.005557 at N = 80) and (32, 80–82)
(margin −0.003848 at N = 82); all six were subsequently superseded by Borisov (2026) at
0.050065921897 (minimal polynomial 359x2 + 2x − 1 at (31, 80)), while this code remains a
compact closed-form rational-Gram witness.
• Kronecker witness CW (15, 12) = F3 ⊗ CW (5, 4) (m = 2, k = 15, s = 12, d = 31, N =
90). Taking the Kronecker product of the 3 × 3 Fourier matrix F3 and the 5 × 5 Paley-3
10

matrix CW (5, 4) over F4 yields a 15 × 15 complex weighing matrix satisfying W15W ∗ 15 =
12I15. By Theorem 4, this produces a 66-regular code on S30 (N = 90, 2970 contacts) with
t∗ = (8 √ 3 − 1)/191 ≈ 0.067311028589, giving three pre-Borisov improvements at (31, 89–90)
(margin −0.002409) and via ⊕O1 at (32, 92) (margin −0.000651); all three were subsequently
superseded by Borisov (2026) at 0.066432777020.
• Orthogonal direct-sum lifts of BH(12, 3) and CW (14, 13). Applying Theorem 5 yields five
additional pre-Borisov improvements from BH(12, 3) ⊕ O1, O2 at (26, 72–74) (three standing
records) and (27, 75–76) (two superseded by Borisov (2026) at 0.067310143292), together
with seven pre-Borisov improvements from CW (14, 13) ⊕ O1, O2, O3: four standing records
at (30, 83–86), plus three cases at (31, 87–88) and (32, 90) superseded by Borisov (2026) at
0.064837350823 and 0.064747676842.
Standing records versus pre-Borisov historical improvements. Table 1 records all thirty
strict improvements over the December 1, 2026 pre-Borisov snapshot of [14] across ambient di-
mensions 25 ≤ d ≤ 32, uniting the nine base codes of TammesRound10Records.lean with the
twenty-one additional codes of TammesRound11Records.lean, and reports their live status on
spherical-codes.org as of December 4, 2026. Sixteen of the thirty codes—all nine base codes on
S24 and S28 plus the seven ⊕O1 lifted codes on S25 and S29—remain standing world records (with
(25, 72), (26, 74), (29, 84), and (30, 86) credited explicitly in [14], covering their twelve deletions).
The remaining fourteen codes across d ∈ {27, 31, 32} (all from TammesRound11Records.lean) were
subsequently superseded by Vadim Borisov (2026) and are preserved as formally verified pre-Borisov
historical improvements.
In TammesRound10Records.lean (27 public theorems and 22 public lemmas, zero sorry, zero
native_decide, standard axioms only), the complex k-triangle antiprism is formalized at the vec-
tor level over Ck × R (antiprismVec_unit_norm, antiprismVec_inner_le, antiprism_subcode),
with kernel-decided Z[ω] orthogonality for BH(12, 3), CW (14, 13), CW (5, 4), and BH(9, 3), vector-
level feasibility at the rational upper bounds 1/9 on S10 and 1/13 on S18, and strict benchmark
inequalities for all nine standing base records on S24 and S28. In TammesRound11Records.lean
(31 public theorems and 3 public lemmas, zero sorry, zero native_decide, standard axioms
only), the scalar m-simplex identities (tStarSimplex_quadratic, tStarSimplex_rational_sq,
tStarSimplex_3_9), orthogonal direct-sum lift feasibility (sphericalCode_orthoplex_lift),
vector-level feasibility of the m = 3 regular-tetrahedron antiprism (tetraAntiprism_code),
kernel-decided orthogonality of GW (10, 9; Z4) (paleyGW10_isGWZ4) and CW (15, 12) = F3 ⊗
CW (5, 4) (cw15_isButson3Weighing), vector-level feasibility of the 80-point code on S30 at
threshold 1/19 (paleyGW10_s30_code), and all twenty-one additional strict pre-Borisov (Decem-
ber 1, 2026) benchmark inequalities (records_paleyGW10_six, records_cw15_three, records_
bh12_lifts_five, records_paley14_lifts_seven, and all_21_round11_records; comprising
seven standing records and fourteen pre-Borisov historical improvements) are verified inside the
Lean 4 kernel. Entrywise Gram rationality, exact attainment of s(X) = t∗, contact regularity, and
Gram spectra are established by the geometric proofs of Theorems 4 and 5.
5 Cubic codes on S4 and opposite simplex layers
We record two cubic constructions uniting regular simplices across latitudes: a three-latitude (5 +
5 + 10) realization on S4 (d = 5, N = 20) and a self-contained algebraic verification of the (2d + 1)-
point opposite-simplex bipyramid of Ballinger et al. [10, §3.3].
11

Three-latitude (5+5+10) cubic code on S4 (d = 5, N = 20). In the 4-dimensional hyperplane
1⊥ ⊂ R5, let si = √ 5/4 (ei − 1 5 1) (1 ≤ i ≤ 5) be the unit regular 4-simplex (⟨si, sj ⟩ = −1/4 for
i ⁄= j) and let wjk =
√
5/6 (ej +ek − 2 5 1) (1 ≤ j < k ≤ 5) be the 10-vertex rectified 4-simplex J(5, 2)
(⟨wij , wik⟩ = 1/6, ⟨wij , wkl⟩ = −2/3). For t ∈ (1/4, 1), set zA =
√
(1 + 4t)/5, zC =
√
(6t − 1)/5,
and zB = t/(2zA + zC ), and form the 20 unit vectors on S4 ⊂ 1⊥ ⊕ R:
A :
(√
1 − z2 A si, −zA ) (1 ≤ i ≤ 5),
B :
(
−
√
1 − z2 B si, −zB ) (1 ≤ i ≤ 5),
C :
(√
1 − z2 C wjk, +zC ) (1 ≤ j < k ≤ 5).
Setting the A–B (i ⁄= j) and B–C (i /∈ {j, k}) inner products equal to t yields the linear relation
zB = t/(2zA + zC ) and, after eliminating the single radical zAzC and removing the extraneous
factors (t − 1)2(3t + 1), the irreducible cubic
q(t) = 5t3 + 13t2 − t − 1 = 0.
The unique root in [1/6, ∞) lies in (299385/106, 299386/106) (t∗ ≈ 0.299385692899), matching
row (5, 20) of [14]. Moreover, the competing non-contact A–C (i ∈ {j, k}) inner product satisfies
−zAzC + 3 5 (1 − t) < t identically on (1/4, 1) because
(zAzC )2 −
( 3 − 8t
5
)2
= 1 + 4t 5 · 6t − 1 5 − ( 3 − 8t 5 )2 = − 2 5 (t − 1)(4t − 1) > 0.
The resulting 20-point code has 90 contacts (degree histogram 85, 910, 105). Strict monotonicity of q
on [1/6, ∞), uniqueness of the root in (299385/106, 299386/106), and the exact A–C margin identity
are verified in TammesRound10Records.lean (s4Cubic_strictMonoOn, s4Cubic_isolated_root,
and s4_ac_margin).
Opposite-simplex bipyramid. The following (2d + 1)-point construction on Sd−1, its three
classes of contacts, and the resulting cubic equation with unique root in (0, 1/d) were introduced
by Ballinger, Blekherman, Cohn, Giansiracusa, Kelly and Schürmann [10, §3.3] (with ambient
dimension denoted n there, where n3 − 4n2 + 4n = d(d − 2)2). Conjecture 3.1 of [10] concerns
unrestricted optimality and uniqueness of this configuration; here we provide a self-contained alge-
braic verification of exact feasibility, root uniqueness, and contact edge count integrated into our
certified suite.
Theorem 6 (Opposite-simplex bipyramid of Ballinger et al. [10]). For every d ≥ 4 the simplex-
bipyramid with 2d + 1 vertices on Sd−1 has contact parameter equal to the unique root in (0, 1/d)
of
d(d − 2)2t3 − d2t2 − dt + 1 = 0.
Its contact graph has (3d2 − d)/2 edges.
Proof. Let si be unit simplex vertices in dimension d − 1, with distinct products −1/(d − 1). Adjoin
the north pole to ui = (
√
1 − t2si, t) and vi = (− √ 1 − b2si, −b). To make the lower simplex edges
contacts, set b =
√
(1 + (d − 1)t)/d. Equalizing the cross products for i ⁄= j with the pole–upper
products requires √
(1 − t2)(1 − b2) = (d − 1)t(1 + b).
12

The left side decreases and the right side increases on [0, 1/d]. Their difference is positive at
zero and negative at 1/d: after squaring and cancelling 1 + b the latter comparison reduces to
(d + 1)(1 − b) < (d − 1)(1 + b), since db > 1 there. Hence a unique contact solution exists. Squaring
the displayed equation and cancelling positive factors gives (1−t2)(1−b) = (d−1)2t2(1+b). Solving
for b and substituting its square yields the stated cubic after removing factors t − 1 and dt + 1. For
uniqueness of the cubic root itself put x = dt; the equation is (1 − x)2(1 + x) = [1 − (1 − 2/d)2]x3.
The sides are strictly decreasing and increasing, respectively, on (0, 1). The remaining products
are −b, (dt2 − 1)/(d − 1) and −tb − √ (1 − t2)(1 − b2), all negative. The pole supplies d edges, the
lower simplex
(d
2
)
, and the cross pairs d(d − 1), totalling (3d2 − d)/2 edges.
6 An explicit coordinate projector for the 600-cell
The projection of the E8 root system onto two concentric golden-ratio shells forming copies of
the 600-cell is classical in the icosian literature of Moody and Patera [5]. To include it in our
exact finite-arithmetic suite, we record an explicit orthogonal projector Π = c2BT B/64 over Q( √ 5)
together with an orthonormal coordinate map P = cB/8 : R8 → R4 (equivalent up to orthonormal
change of basis) that allows direct verification of shell equality, the vertex-pair histogram, and the
embedded 24-cell of Theorem 1.
Put s =
√
5, φ = (1 + s)/2, c2 = 1 − s/5 with c > 0, and define the orthonormal coordinate
map P = cB/8 : R8 → R4 by
B =


1 + s −1 − s −1 − s −1 − s −1 − s −5 − s 3 − s 1 + s
0 2 + 2s −2 − 2s 4 −4 0 0 0
−2s 2 2 −2 −2 2 2 4 + 2s
−3 − s −1 + s −1 + s −3 − s −3 − s 1 − s 1 − s −3 − s

 .
Direct multiplication in Q(
√
5) gives P P T = I4. Thus the 8 × 8 matrix Π = P T P = c2BT B/64 is a
symmetric idempotent of trace four with entries in Q(
√
5) whose image is the row space of B, while
the four rows of the coordinate map P (which carries the additional square-root factor c) furnish
an orthonormal basis for that image.
To verify the two shells finitely, let R consist of the 112 signed two-coordinate roots ±ei ± ej
(1 ≤ i < j ≤ 8) and the 128 half-sign vectors in {±1/2}8 with an even number of minus signs, and
enumerate Y = {Bv/8 : v ∈ R} in Q(s) by reducing s2 = 5. This finite enumeration yields 240
distinct vectors in R4: 120 vectors of norm 1 (call this set U ) and 120 vectors of norm φ satisfying the
exact set equality Y = U ∪ φU . Equivalently, the squared projection radii under P are c2 = 1 − s/5
and c2φ2 = 1 + s/5. The common unit shell U consists of the 8 signed coordinate axes, all 16
half-sign vectors, and the 96 vectors obtained from (0, ±1, ±φ, ±φ−1)/2 by even permutations of
the four coordinates. These are the vertices of the 600-cell. Checking inner products against a
coordinate axis (or across all 120 vertices, equivalently by vertex transitivity of the 600-cell) yields
per-vertex counts at φ/2, 1/2, 1/(2φ), 0, −1/(2φ), −1/2, −φ/2, −1 equal to 12, 20, 12, 30, 12, 20, 12, 1,
respectively. The 24 rational vertices form precisely the order-24 Gram witness of Theorem 1; its
96 contacts are measured within this subset.
13

7 Verification and comparison with published tables
Method Scope and status
Lean 4 kernel Four standalone modules (83 public theorems and 25 public lemmas;
108 public declarations total, zero sorry, zero native_decide, standard
axioms propext, Classical.choice, Quot.sound only) verified cleanly via
lake env lean against Lean 4.33.1 (Mathlib v4.33.1;
TammesRound10Records.lean and TammesRound11Records.lean also
checked on Lean 4.35.0): TammesRound11Records.lean (31 public theorems,
3 public lemmas: scalar m-simplex identities, orthogonal direct-sum lift
feasibility, vector-level feasibility of the m = 3 tetrahedron antiprism and
80-point code at threshold 1/19 on S30, kernel-decided orthogonality of
GW (10, 9; Z4) and CW (15, 12) = F3 ⊗ CW (5, 4), and twenty-one strict
December 1, 2026 pre-Borisov benchmark inequalities across S25–S31 (seven
standing, fourteen superseded by Borisov 2026);
TammesRound10Records.lean (27 public theorems, 22 public lemmas:
vector-level feasibility ≤ t∗ for the complex k-triangle antiprism, Z[ω]
orthogonality checks of BH(12, 3), CW (14, 13), CW (5, 4), and BH(9, 3),
rational-threshold feasibility at 1/9 on S10 and 1/13 on S18, nine strict
benchmark inequalities on S24 and S28—all nine standing—and S4 cubic
root isolation and margin); TammesExactCerts.lean (13 theorems: Delsarte
LP sharpness arithmetic for d = 5, 6 and sextic real-root isolation on S3);
and TammesOrthoplexFamily.lean (12 public theorems: arithmetic collapse
equation m2 = 4s for s ∈ {m − 1, m}, exact roots 1/5 and 1/7, root isolations
for S6 and S8, and contact-formula evaluations at
(4, 4), (6, 5), (8, 8), (10, 9), (12, 12), (14, 13)).
Exact algebra Symbolic calculations in Q and Q(
√
5) give the cyclotomic resultant and
mod-3 irreducibility certificate, Gram identities, 240-root shell enumeration,
and layer equations.
Geometric proof Harmonic positivity and explicit attainment give the two sharp LP bounds in
Theorem 1; the general weighing-matrix orthoplex classification
(Theorem 3), entrywise Gram rationality, exact contact attainment
(including surviving-base-neighbor attainment for all Table 1 deletions),
contact regularity, Gram spectra, and PSD/rank via the frame operator in
Theorems 4 and 5, and Theorem 6 are proved in the text.
External comparison Exact raw-coordinate rational verification against the published decimal file
at (8, 28) in [14] (see also the companion archive [15]) strictly separates that
code from the S7 Hadamard-core antiprism; comparisons against the
published rigorous upper bounds in [14] (December 1, 2026 pre-Borisov
snapshot) strictly separate (9, 27) and (9, 28) from S8 Hadamard deletions
and establish all thirty strict pre-Borisov improvements across d ∈ [25, 32], of
which sixteen remain standing world records on spherical-codes.org as of
December 4, 2026 and fourteen have since been superseded by Vadim
Borisov (2026).
The distinction between structured constructions and unconstrained optimization is already
visible at (d, N ) = (8, 28) (S7): the Hadamard-core antiprism of Section 3 has exact contact
parameter (1 + 2
√
2)/21 ≈ 0.18230605, whereas normalizing the published 28-point coordinate file
at (8, 28) in [14] gives approximately 0.18115842. For an exact raw-coordinate certificate, treat
each tabulated decimal coordinate as a rational number. Among the 378 unordered pairs of rows,
246 have positive dot product; each of these 246 pairs satisfies
(u · v)2 < (453/2500)2(u · u)(v · v),
14

while the remaining 132 nonpositive pairs automatically satisfy the one-sided upper bound. Since
453/2500 = 0.1812 < (1 + 2
√
2)/21, the normalized tabulated configuration has maximum inner
product strictly smaller than the Hadamard-core antiprism, just as the published bounds at (9, 27)
and (9, 28) in [14] strictly improve on the S8 deletions of the 32-point Hadamard code. Conversely,
in higher dimensions (25 ≤ d ≤ 32), the algebraic structure of Theorems 4 and 5 yielded thirty
strict improvements over the December 1, 2026 pre-Borisov baseline in Table 1, of which sixteen
remain standing records as of December 4, 2026 while fourteen (d ∈ {27, 31, 32}) were subsequently
tightened by Vadim Borisov (2026) and serve as certified algebraic benchmarks.
Data and code availability. The manuscript sources and all four Lean 4 verification modules
(TammesExactCerts.lean, TammesOrthoplexFamily.lean, TammesRound10Records.lean, and
TammesRound11Records.lean) are publicly archived at:
https://github.com/BeaconLight-Research/beaconlight-lean4-preprints-2027
Path: 2027-04-tammes-spherical-codes/
Commit: 83fc8af8d93df772aee0929e43ec7c97ebaadecf
Competing interests. The author declares no competing financial or non-financial interests.
References
[1] P. M. L. Tammes, On the origin of number and arrangement of the places of exit on the surface
of pollen-grains, Rec. Trav. Bot. Néerl. 27 (1930), 1–84.
[2] R. E. A. C. Paley, On orthogonal matrices, J. Math. Phys. 12 (1933), 311–320.
[3] A. T. Butson, Generalized Hadamard matrices, Proc. Amer. Math. Soc. 13 (1962), 894–898.
[4] P. Delsarte, J. M. Goethals and J. J. Seidel, Spherical codes and designs, Geom. Dedicata 6
(1977), 363–388.
[5] R. V. Moody and J. Patera, Quasicrystals and icosians, J. Phys. A: Math. Gen. 26 (1993),
2829–2853.
[6] T. Ericson and V. Zinoviev, Codes on Euclidean Spheres, North-Holland Mathematical Library
63, Elsevier, Amsterdam, 2001.
[7] H. Cohn and A. Kumar, Universally optimal distribution of points on spheres, J. Amer. Math.
Soc. 20 (2007), 99–148.
[8] O. R. Musin, The kissing number in four dimensions, Ann. of Math. (2) 168 (2008), 1–32.
[9] C. Bachoc and F. Vallentin, New upper bounds for kissing numbers from semidefinite pro-
gramming, J. Amer. Math. Soc. 21 (2008), 909–924.
[10] B. Ballinger, G. Blekherman, H. Cohn, N. Giansiracusa, E. Kelly and A. Schürmann, Exper-
imental study of energy-minimizing point configurations on spheres, Experiment. Math. 18
(2009), 257–283; arXiv:math/0611451.
[11] W. de Launey and D. Flannery, Algebraic Design Theory, Mathematical Surveys and Mono-
graphs 175, American Mathematical Society, Providence, RI, 2011.
15

[12] D. de Laat, N. M. Leijenhorst and W. H. H. de Muinck Keizer, Optimality and uniqueness of
the D4 root system, arXiv:2404.18794, 2024.
[13] N. M. Leijenhorst, On the computation of three and four-point bounds in discrete geometry
and analytic number theory, Ph.D. thesis, Delft University of Technology, 2025.
[14] H. Cohn, Table of spherical codes, https://hdl.handle.net/1721.1/153543 (web inter-
face https://spherical-codes.org/; pre-Borisov baseline snapshot verified December 1,
2026 and live standing/superseded status verified December 4, 2026, incorporating the au-
thor’s standing entries at (25, 72), (26, 74), (29, 84), (30, 86) and Vadim Borisov’s 2026 en-
tries at (27, 76), (31, 80), (31, 88), (31, 90), (32, 82), (32, 90), (32, 92)); rows cited also in-
clude (4, 20), (4, 26), (5, 20), (7, 18), (8, 28), (9, 27), (9, 28), (9, 31), (9, 32), (11, 30), (13, 36),
(19, 54), (25, 69–72), (26, 72–74), (27, 75–76), (29, 80–84), (30, 83–86), (31, 78–80), (31, 87–90),
(32, 80–82), (32, 90), and (32, 92).
[15] H. Cohn, Small spherical and projective codes, archived data https://hdl.handle.net/1721.
1/142661.
Version History
• v2.0 (December 2026∗): Reconciled all 30 certified constructions against the live spherical-codes.org
table (verified December 4, 2026), pinning the pre-Borisov baseline snapshot to December 1, 2026 and
explicitly separating the 16 standing world records from the 14 historical improvements subsequently
superseded by Vadim Borisov (2026) across the Abstract, Table 1, Sec. 4, Sec. 7, and Lean docstrings (zero
change to executable Lean proofs), pinned to commit 83fc8af8d93df772aee0929e43ec7c97ebaadecf.
• v1.0 (December 2026): Initial preprint release against the December 1, 2026 spherical-codes.org
baseline.
16

(d, N ) Construction t∗ (rounded) Dec 1 [14] ∆t Status (Dec 4, 2026)
(25, 69–72) BH(12, 3) (del 3–0) 0.067311028589 0.068628–0.073124 −0.001317.. − 0.005813 Standing (4; Garman)
(26, 72) BH(12, 3) ⊕ O1 (del 2) 0.067311028589 0.068272873791 −0.000962 Standing (via (26, 74))
(26, 73) BH(12, 3) ⊕ O1 (del 1) 0.067311028589 0.070814987430 −0.003504 Standing (via (26, 74))
(26, 74) BH(12, 3) ⊕ O1 0.067311028589 0.072326656546 −0.005016 Standing (Garman)
(27, 75) BH(12, 3) ⊕ O2 (del 1) 0.067311028589 0.067691814168 −0.000381 Sup., B26: 0.067310143292
(27, 76) BH(12, 3) ⊕ O2 0.067311028589 0.069934817707 −0.002624 Sup., B26: 0.067310143292
(29, 80–84) CW (14, 13) (del 4–0) 0.064841570540 0.065599–0.072018 −0.000757.. − 0.007176 Standing (5; Garman)
(30, 83) CW (14, 13) ⊕ O1 (del 3) 0.064841570540 0.064954325727 −0.000113 Standing (via (30, 86))
(30, 84) CW (14, 13) ⊕ O1 (del 2) 0.064841570540 0.065911111520 −0.001070 Standing (via (30, 86))
(30, 85) CW (14, 13) ⊕ O1 (del 1) 0.064841570540 0.067986542056 −0.003145 Standing (via (30, 86))
(30, 86) CW (14, 13) ⊕ O1 0.064841570540 0.069402034981 −0.004560 Standing (Garman)
(31, 87) CW (14, 13) ⊕ O2 (del 1) 0.064841570540 0.065512044582 −0.000670 Sup., B26: 0.064837350823
(31, 88) CW (14, 13) ⊕ O2 0.064841570540 0.067033314172 −0.002192 Sup., B26: 0.064837350823
(32, 90) CW (14, 13) ⊕ O3 0.064841570540 0.065102747727 −0.000261 Sup., B26: 0.064747676842
(31, 78) GW (10, 9; Z4) (del 2) 0.052631578947 0.055148342461 −0.002517 Sup., B26: 0.050065921897
(31, 79) GW (10, 9; Z4) (del 1) 0.052631578947 0.056809635566 −0.004178 Sup., B26: 0.050065921897
(31, 80) GW (10, 9; Z4) (63-reg.) 0.052631578947 0.058188224170 −0.005557 Sup., B26: 0.050065921897
(32, 80) GW (10, 9; Z4) ⊕ O1 (del 2) 0.052631578947 0.053534514949 −0.000903 Sup., B26: 0.050065921897
(32, 81) GW (10, 9; Z4) ⊕ O1 (del 1) 0.052631578947 0.055106618498 −0.002475 Sup., B26: 0.050065921897
(32, 82) GW (10, 9; Z4) ⊕ O1 0.052631578947 0.056479375116 −0.003848 Sup., B26: 0.050065921897
(31, 89) F3 ⊗ CW (5, 4) (del 1) 0.067311028589 0.068505789160 −0.001195 Sup., B26: 0.066432777020
(31, 90) F3 ⊗ CW (5, 4) (66-reg.) 0.067311028589 0.069720204889 −0.002409 Sup., B26: 0.066432777020
(32, 92) (F3 ⊗ CW (5, 4)) ⊕ O1 0.067311028589 0.067962485364 −0.000651 Sup., B26: 0.066432777020
Table 1: Thirty strict improvements over the December 1, 2026 pre-Borisov snapshot of the
Table of Spherical Codes [14] from Theorems 4 and 5, together with their live status on
spherical-codes.org as of December 4, 2026: sixteen standing world records (credited to the
author at (25, 72) and (26, 74) with rounded-up upper bound 0.067311028590, and at (29, 84) and
(30, 86) with 0.064841570541, covering their twelve deletions) and fourteen pre-Borisov historical
improvements subsequently superseded by Vadim Borisov (2026) (abbreviated Sup., B26; values
shown are Borisov’s rigorous 12-digit upper bounds on spherical-codes.org; at (31, 80) the min-
imal polynomial is 359x2 + 2x − 1). Exact expressions for t∗: (8 √ 3 − 1)/191 for BH(12, 3) and
F3 ⊗ CW (5, 4), (4
√
13 − 1)/207 for CW (14, 13), and 1/19 ≈ 0.052631578947 for GW (10, 9; Z4); by
Theorem 5, every listed base and deletion code attains s(X) = t∗. Vector-level feasibility (≤ t∗) and
strict pre-Borisov benchmark inequalities are formally verified in TammesRound10Records.lean for
the nine standing base rows (25, 69–72) and (29, 80–84) (Dec 1, 2026 values: (25, 69) 0.068628,
(25, 70) 0.070498, (25, 71) 0.071654, (25, 72) 0.073124; (29, 80) 0.065599, (29, 81) 0.066870, (29, 82)
0.068320, (29, 83) 0.070355, (29, 84) 0.072018), and in TammesRound11Records.lean for the twenty-
one rows across d ∈ {26, 27, 30, 31, 32} (seven standing, fourteen superseded by Borisov 2026).
17
