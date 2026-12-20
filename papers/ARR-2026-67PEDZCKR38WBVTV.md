# Partial sums of upper Laplacian eigenvalues in simplicial complexes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-67PEDZCKR38WBVTV/](https://airr.science/papers/ARR-2026-67PEDZCKR38WBVTV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-67PEDZCKR38WBVTV/ARR-2026-67PEDZCKR38WBVTV-v1.pdf](https://airr.science/papers/ARR-2026-67PEDZCKR38WBVTV/ARR-2026-67PEDZCKR38WBVTV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-67PEDZCKR38WBVTV` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Drew Garman
- **Subjects:** Combinatorics, Spectral graph theory, Formal verification
- **Keywords:** simplicial complexes, upper Laplacian, Brouwer conjecture, Alan Lew conjecture, Petersen graph, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.90/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202667pedzckr38wbvtv.v1](https://n2t.net/ark:/77985/a1arr202667pedzckr38wbvtv.v1)

## How to Cite

> Drew Garman (2026). Partial sums of upper Laplacian eigenvalues in simplicial complexes. AIRR.SCIENCE, ARR-2026-67PEDZCKR38WBVTV (v1). https://airr.science/papers/ARR-2026-67PEDZCKR38WBVTV/

```bibtex
@article{arr_2026_67pedzckr38wbvtv,
  author  = {Drew Garman},
  title   = {{Partial sums of upper Laplacian eigenvalues in simplicial complexes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-67PEDZCKR38WBVTV (v1)},
  url     = {https://airr.science/papers/ARR-2026-67PEDZCKR38WBVTV/},
}
```

## Abstract

Lew's Conjecture 1.5 bounds the sum of the k largest eigenvalues of the (r-1)-dimensional upper Laplacian of a simplicial complex by m+rk+k2, where m is the number of r-faces. From the centered second moment we derive an explicit integer face cutoff: in every dimension the conjecture holds for k2 whenever m<= N(k):=k+kk-1/2, recovering Lew's unconditional k=1 bound as well. At index k=5, the universal signed-matrix relaxation is sharp at m=N(5)=10 via a symmetric conference matrix and fails for every m11; however, we prove via cliques in the Johnson graph that no simplicial boundary can realize a complete ridge-adjacency family with the conference signing. We also record the bounded ridge-degree corollary and a vertex-count moment comparison. A companion Lean 4.33.1 module (AlanLewConj15.lean) formally verifies the k=5 face-cutoff and conference-matrix arithmetic checks, the general bounded ridge-degree scalar inequalities, and a conditional ledger-start ratio, while the general-k analytical cutoff, spectral bounds, and Johnson-graph non-realizability are proved in the text.

## Full Text

PARTIAL SUMS OF UPPER LAPLACIAN EIGENVALUES
IN SIMPLICIAL COMPLEXES
DREW GARMAN
Abstract. Lew’s Conjecture 1.5 bounds the sum of the k largest eigen-
values of the (r −1)-dimensional upper Laplacian of a simplicial complex
by m+rk+
(k
2
)
, where m is the number of r-faces. From the centered sec-
ond moment we derive an explicit integer face cutoff: in every dimension
the conjecture holds for k ≥ 2 whenever m ≤ N (k) := k + ⌊k
√
k − 1/2⌋,
recovering Lew’s unconditional k = 1 bound as well. At index k = 5, the
universal signed-matrix relaxation is sharp at m = N (5) = 10 via a sym-
metric conference matrix and fails for every m ≥ 11; however, we prove
via cliques in the Johnson graph that no simplicial boundary can realize
a complete ridge-adjacency family with the conference signing. We also
record the bounded ridge-degree corollary and a vertex-count moment
comparison. A companion Lean 4.33.1 module (AlanLewConj15.lean)
formally verifies the k = 5 face-cutoff and conference-matrix arithmetic
checks, the general bounded ridge-degree scalar inequalities, and a con-
ditional ledger-start ratio, while the general-k analytical cutoff, spectral
bounds, and Johnson-graph non-realizability are proved in the text.
1. The inequality
Fix a finite simplicial complex X, a dimension 1 ≤ r ≤ dim X, and an
orientation on each r-face. Let F = X(r), m = |F |, and B = ∂r. Write
Sk for the sum of the k largest eigenvalues, where k is the eigenvalue index.
For 1 ≤ k ≤ fr−1(X), Lew [8, Conjecture 1.5] conjectures that the (r − 1)-
dimensional upper Laplacian BB⊤ satisfies
(1) Sk(BB⊤) ≤ m + rk +
(k
2
)
.
The graph case r = 1 is Brouwer’s Laplacian eigenvalue conjecture, which
was recently resolved in full (for every simple graph and all 1 ≤ k ≤ n)
by Kothari and Tudose [7]. Higher-dimensional Brouwer-type inequalities
for simplicial Laplacians were earlier proposed and studied by Abebe and
Pfeffer [2] and Abebe [1], who established an analogous conjecture for shifted
complexes, simplicial trees, and small or large indices. In [8], Lew formulated
(1) with the explicit term rk +
(k
2
)
, proved the k = 1 case unconditionally [8,
Proposition 7.4], and showed how extremal graph examples lift to higher-
dimensional complexes achieving equality [8, Proposition 7.3].
Date: December 2026∗.
2020 Mathematics Subject Classification. 05C50, 05E45.
1

2 DREW GARMAN
Let A = B⊤B − (r + 1)I. Its diagonal vanishes, and two distinct faces
contribute a nonzero entry precisely when they share an (r − 1)-face (a
ridge); that entry is the product of their two oriented incidences on the
shared ridge. Reversing a face orientation conjugates A by a diagonal ±1
signature matrix. In the alternative sign convention H = (r + 1)I − B⊤B
one sums the bottom eigenvalues of H and negates their sum; passing to
unsigned incidences changes the problem.
For k ≤ m, equality of the nonzero spectra of BB⊤ and B⊤B makes (1)
equivalent to
(2) Sk(A) ≤ m − k + b, b =
(k
2
)
.
For k > m the trace tr(BB⊤) = (r + 1)m already satisfies (r + 1)m ≤
m + rk +
(k
2
)
, since rm ≤ rk +
(k
2
)
holds for m < k.
2. A bound from the number of faces
The centered-projector estimate below, its average-density criterion, and
the ridge-degree-two specialization appear in [6, lines 36–41]. Here we ex-
tract the explicit integer face cutoff N (k), prove that the abstract signed-
matrix bound (2) is sharp at index k = 5 and violated at every m ≥ 11, and
show that simplicial incidence compatibility rules out this complete-graph
obstruction.
Lemma 1. For every traceless real symmetric matrix A of order m and
1 ≤ k ≤ m,
Sk(A)2 ≤ k(m − k) tr(A2) m .
Proof. Let P be the orthogonal projector onto the span of k orthonormal
top eigenvectors of A. Since tr A = 0, we have Sk(A) = tr((P − (k/m)I)A).
Cauchy–Schwarz for the trace inner product gives the result because tr((P −
(k/m)I)2) = k − k2/m. □
Theorem 1 (Small families). In every dimension r ≥ 1, (1) holds for k ≥ 2
whenever
m ≤ N (k) := k +
⌊ k √ k − 1
2
⌋
.
The case k = 1 holds for all family sizes (cf. [8, Proposition 7.4]).
Proof. Assume m ≥ k and put x = m − k. Each row of A has at most m − 1
nonzero entries of unit magnitude, so tr(A2) ≤ m(m − 1) and Lemma 1
gives Sk(A)2 ≤ kx(x + k − 1). Subtracting this upper bound from (x +
b)2 yields b2 − (k − 1)x2. For k = 1 this difference is identically zero,
recovering [8, Proposition 7.4]. For k ≥ 2 it is nonnegative precisely when
x ≤ k
√
k − 1/2. □

PARTIAL SUMS OF UPPER LAPLACIAN EIGENVALUES 3
Theorem 2 (Abstract sharpness at index five). At index k = 5 and m =
N (5) = 10, equality in (2) occurs for a symmetric conference matrix. For
every m ≥ 11, some signed complete graph of order m violates (2) at index
k = 5.
Proof. Index the rows by the ten pairs from a five-element set. Let D be
the adjacency matrix for disjoint pairs and J the all-ones matrix. Each pair
has three disjoint neighbors; two distinct pairs have zero common neighbors
if disjoint and one otherwise. Thus D2 = 2I − D + J. With C = J − I − 2D
we have C2 = 9I and C1 = 31. Zero trace forces multiplicity five for each
of 3 and −3, so S5(C) = 15 = 10 − 5 + 10.
Adjoin t = m − 10 ≥ 1 vertices with positive signs on every new edge.
Four orthogonal eigenvectors of eigenvalue 3 perpendicular to 1 survive. On
the two normalized block indicators the matrix acts as(
3
√
10t√
10t t − 1
)
.
Its characteristic polynomial at 3 + t is 4t − 10t < 0, so its largest eigenvalue
exceeds 3 + t. Hence S5 > 12 + 3 + t = m − 5 + 10. □
Theorem 2 shows that the universal signed-matrix estimate (2) cannot
be improved beyond N (5) = 10 once simplicial incidence compatibility is
discarded.
Remark 1 (Scope of the Lean 4.33.1 formal checks for Theorems 1 and 2).
The general-k face cutoff of Theorem 1 is proved analytically above. The
accompanying Lean 4.33.1 module AlanLewConj15.lean formally verifies
the k = 5 cutoff instance (ten_faces: N (5) = 10 and 11 > N (5)) to-
gether with the finite 10 × 10 symmetric conference-matrix identities and
extension-barrier inequality of Theorem 2 (conference, trace_and_row,
equality_five, extension_barrier); spectral eigenvalue deductions and
general-k real-radical estimates remain in the paper text.
For actual simplicial boundaries, however, a complete ridge-adjacency
graph forces a rigid signing.
Proposition 1 (Simplicial non-realizability). Let F be a family of m ≥ 1
r-faces whose ridge-adjacency graph is complete. Then its signed adjacency
matrix A = B⊤B − (r + 1)I is switching-equivalent to either J − I or
−(J − I). In particular, no simplicial boundary realizes the conference
matrix of Theorem 2, and every complete ridge-adjacency family satisfies
(1) for all admissible k.
Proof. Viewing r-faces as (r + 1)-subsets of the vertex set, a complete ridge-
adjacency family F is a clique in the Johnson graph J(v, r + 1). If m ≤ 2 the
claim is immediate. For m ≥ 3, fix two distinct faces F1, F2 ∈ F with shared
ridge R = F1 ∩ F2 (|R| = r) and union U = F1 ∪ F2 (|U | = r + 2). Any third
face F3 ∈ F sharing r elements with both F1 and F2 must either contain

4 DREW GARMAN
R or be contained in U ; moreover, a face containing R outside U shares at
most r − 1 elements with any face inside U not containing R. Hence either
every face in F contains the common ridge R (a star) or every face in F lies
inside the (r + 2)-set U .
In the star case, orient each face in F so that R appears with incidence
+1; then every off-diagonal entry of A is +1, giving A = J − I (spectrum
(m − 1)1, (−1)m−1). In the (r + 2)-set case, orient each face in F as an
oriented boundary face of the (r + 1)-simplex on U ; since ∂r∂r+1 = 0, every
shared ridge receives opposite incidences from its two containing faces, giving
A = −(J − I) (spectrum 1m−1, (−(m − 1))1). Neither spectrum matches
35, (−3)5. Finally, for 1 ≤ k ≤ m we have Sk(J − I) = m − k ≤ m − k + (k 2 ) ,
while Sk(−(J − I)) ≤ k (and 0 when k = m), which is at most m − k +
(k
2
)
for all 1 ≤ k ≤ m. □
3. Bounded ridge degree
The average-density criterion of [6] gives the following corollary by bound-
ing twice the number of ridge-adjacent face pairs by m times the maximum
row degree.
Corollary 1 (Bounded ridge degree). Let ∆ be the maximum number of
r-faces containing a common (r − 1)-face. For every family size, (1) holds
whenever (r + 1)(∆ − 1) ≤ 2(k − 1).
Proof. Each of the r + 1 ridges of a face meets at most ∆ − 1 other faces,
so tr(A2) ≤ m(r + 1)(∆ − 1). For k ≤ m, Lemma 1 gives Sk(A)2 ≤ 2k(k −
1)(m − k) = 4bx with x = m − k. Since (x + b)2 − 4bx = (x − b)2 ≥ 0, (2)
follows. The case k > m follows from the trace bound. □
The same argument uses the average row degree 2e/m in place of the max-
imum, where e counts unordered ridge-adjacent pairs, proving (1) whenever
k ≥ 1 + e/m. For ridge degree ∆ ≤ 2, Corollary 1 covers all 2k ≥ r + 3;
separate pseudomanifold certificates extend this to all indices for 2 ≤ r ≤ 15
[4].
4. Vertex-count comparison and companion work
An independent bound in terms of the vertex count v = |V (X)| uses
R =
(v−1
r
)
, the rank of the r-th boundary map of the full (v − 1)-simplex.
For r ≥ 2 and 1 ≤ k ≤ R, the moment estimate of [5] gives
Sk(BB⊤) − m ≤ vk((r − 1)R + k) rR + k .
For k > 0, comparison with rk +
(k
2
)
is equivalent to
(2r + k − 1)(rR + k) ≥ 2v((r − 1)R + k).

PARTIAL SUMS OF UPPER LAPLACIAN EIGENVALUES 5
At r = 2 the difference factors as (k − v + 2)(k + (v − 1)(v − 3)), yielding
the threshold k ≥ v − 2. For every admissible k ≥ R, all nonzero eigenval-
ues of BB⊤ are already summed in the top R eigenvalues, so Sk(BB⊤) =
tr(BB⊤) = (r+1)m; once (1) holds at k = R, its right-hand side m+rk+ (k 2 )
strictly increases with k, so (1) holds for all admissible k ≥ R.
Finally, we briefly note the relationship to companion computational
work. Coning a uniform family F with a fresh apex vertex (oriented last)
extends each old ridge row by the apex and adds one private ridge row per
old face, transforming B⊤B into B⊤B + I and preserving the excess in (1)
for k ≤ m (a mechanism complementary to Lew’s extremal lifting in [8,
Proposition 7.3]). Define the uniform index threshold
K(r) := inf
{
q ≥ 1 : (1) holds for all X with dim X ≥ r and k ≥ q
}
,
over all admissible indices k ≤ fr−1(X), with the convention K(r) = +∞
when the defining set is empty. A companion archive [3] studies cone-free
reductions, finite count-cell sweeps, and a ledger of reported start indices
whose maximum ratio to s = r + 1 is 24/14 = 12/7 (with 103/64 < 12/7 for
s ≥ 256). Because the spectral coverage inputs and cell-exhaustion drivers
for those sweeps are external to the present note, we do not claim a self-
contained proof of K(r) ≤ 12(r + 1)/7 here.
Lean 4.33.1 verification and data availability. The standalone
Lean 4.33.1 module AlanLewConj15.lean (importing Std only, zero
Mathlib dependencies, pinned via lean-toolchain to
leanprover/lean4:v4.33.1; 12 public theorems, 0 sorry, 0
native_decide, with #print axioms audited on all 12 declarations
confirming standard kernel axioms only) formally verifies: (i) the k = 5
face-cutoff check of Theorem 1 (ten_faces) and the k = 5
conference-matrix and extension-barrier arithmetic of Theorem 2
(conference, trace_and_row, equality_five, extension_barrier);
(ii) the general (r, ∆, k, x, b) scalar arithmetic of Corollary 1
(ridge_charge, ridge_square, theoremC); and (iii) the conditional
ledger-start ratio (finite_ratios, uniform_ratio, cutoff_bound:
K ≤ certifiedStart(r + 1) =⇒ 7K ≤ 12(r + 1), and maximal_row).
The general-k analytical proof of Theorem 1, spectral interpretations, and
Johnson-graph simplicial non-realizability (Proposition 1) are proved in
the text above. The manuscript and Lean module are archived at
https://github.com/BeaconLight-Research/beaconlight-lean4-
preprints-2027 at path
2027-03-alan-lew-conjecture-1-5/AlanLewConj15.lean (commit
83fc8af8d93df772aee0929e43ec7c97ebaadecf) [3].
References
[1] R. Abebe, A conjectural Brouwer inequality for higher-dimensional Laplacian
spectra, arXiv:1907.07541 (2019).

6 DREW GARMAN
[2] R. Abebe and J. Pfeffer, On the partial sum of the Laplacian eigenvalues of abstract
simplicial complexes, unpublished report, University of Minnesota REU (2012).
[3] D. Garman, AlanLewConj15.lean and preprint archive,
https://github.com/BeaconLight-Research/beaconlight-lean4-preprints-2027,
path 2027-03-alan-lew-conjecture-1-5/AlanLewConj15.lean, commit
83fc8af8d93df772aee0929e43ec7c97ebaadecf; companion external sweep archive,
https://github.com/BeaconLight-Research/alan-lew-conjecture-1-5, revision
375e313d94c7 (2026).
[4] D. Garman, Sums of Laplacian eigenvalues on simplicial pseudomanifolds through
dimension fifteen (2026). GitHub,
https://github.com/BeaconLight-Research/solved-conjectures, revision
9c718e503bd1, solves/lew-pseudomanifolds-through-fifteen/Proof.lean,
line 2429.
[5] D. Garman, Universal moment bounds and high-index resolution of Lew’s
higher-dimensional Brouwer conjecture (2026). Same repository and revision as [4],
solves/lew-simplicial-high-indices/paper.tex, lines 117–124.
[6] D. Garman, Sums of simplicial Laplacian eigenvalues for triple junctions and
equal-link suspensions (2026). Same repository and revision as [4],
solves/lew-triple-junctions-and-suspensions/paper.tex, lines 36–41.
[7] P. K. Kothari and S. Tudose, On Brouwer’s Laplacian conjecture, arXiv:2606.12197
(2026).
[8] A. Lew, Sums of Laplacian eigenvalues and sums of degrees, arXiv:2508.04209 (2025).
Version History
• v2.0 (December 2026∗): Corrected the Kothari–Tudose statement to reflect
resolution of Brouwer’s conjecture for all 1 ≤ k ≤ n, explicitly bounded the
scope of AlanLewConj15.lean to the k = 5 instance alongside general scalar
arithmetic lemmas, verified 12/12 #print axioms transcripts under
Lean 4.33.1, and pinned canonical BeaconLight-Research paths to commit
83fc8af8d93df772aee0929e43ec7c97ebaadecf.
• v1.0 (December 2026): Initial preprint release.
BeaconLight Research, Phoenix, AZ
Email address: dru@drewgarman.dev
