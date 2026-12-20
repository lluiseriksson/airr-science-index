# Exact Finite-Field Overbeck Frobenius-Shift Distinguishers, Skew-Polynomial Norm Identities, and Structure-Recovery Certificates for Linearized Reed-Solomon Codes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4YX2XNQ4V782EB3N/](https://airr.science/papers/ARR-2026-4YX2XNQ4V782EB3N/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4YX2XNQ4V782EB3N/ARR-2026-4YX2XNQ4V782EB3N-v2.pdf](https://airr.science/papers/ARR-2026-4YX2XNQ4V782EB3N/ARR-2026-4YX2XNQ4V782EB3N-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4YX2XNQ4V782EB3N` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Linearized Reed-Solomon codes, sum-rank metric, Overbeck attack, Frobenius shift, code-based cryptography, finite fields, Lean 4, zero-float certificates
- **AIRR-RATING-1.4 Screening:** 4.85/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264yx2xnq4v782eb3n.v2](https://n2t.net/ark:/77985/a1arr20264yx2xnq4v782eb3n.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Finite-Field Overbeck Frobenius-Shift Distinguishers, Skew-Polynomial Norm Identities, and Structure-Recovery Certificates for Linearized Reed-Solomon Codes. AIRR.SCIENCE, ARR-2026-4YX2XNQ4V782EB3N (v2). https://airr.science/papers/ARR-2026-4YX2XNQ4V782EB3N/

```bibtex
@article{arr_2026_4yx2xnq4v782eb3n,
  author  = {Lluis Eriksson},
  title   = {{Exact Finite-Field Overbeck Frobenius-Shift Distinguishers, Skew-Polynomial Norm Identities, and Structure-Recovery Certificates for Linearized Reed-Solomon Codes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4YX2XNQ4V782EB3N (v2)},
  url     = {https://airr.science/papers/ARR-2026-4YX2XNQ4V782EB3N/},
}
```

## Abstract

Upgrades ARR-2026-4YX2XNQ4V782EB3N v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/LRSOverbeckCert.lean, 55/55 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_lrs_overbeck_exact.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-4YX2XNQ4V782EB3N v2 · arr:version:a6ea1c37-5ce8-4e7d-a34c-0a47c533c7b2

Exact Finite-Field Overbeck Frobenius-Shift
Distinguishers, Skew-Polynomial Norm Identities, and
Structure-Recovery Certificates for Linearized
Reed-Solomon Codes
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

10 December 2026
Abstract
Linearized Reed–Solomon (LRS) codes over a finite-field extension Fqm /Fq unify classical
Reed–Solomon and Gabidulin codes as optimal Maximum Sum-Rank Distance (MSRD) codes [5],
and have recently been subjected to structural Overbeck-type distinguishers and polynomial-time
full structure recovery from an arbitrary generator matrix by Hörmann, Bartz, and Horlemann [3]
and Astore, Borello, and Couvreur [1]. We establish an exact, self-contained algebraic theory
and machine-checked verification
suite (LRS-STRUCT-RECOV-CERT-2.0) governing Frobenius-shift
Pt
[s]
distinguishers Λt (C) :=
across arbitrary block partitions n = (n1 , . . . , nℓ ) and all
s=0 C
code rates R = k/n ∈ (0, 1). Specifically, we prove six main results: (1) Universal SkewOperator Intertwining and Single-Block Gabidulin Equality (Theorem 2.1, Remark 2.3): over
any commutative ring with multiplicative endomorphism σ, Ni+j (a) = Ni (a)σ i (Nj (a)), Dai (u) =
Ni (a)σ i (u), and Ns (a)σ s (Dai (u)) = Dai+s (u); over any field, Ni (a1 )−1 Dai 1 (u) = σ i (u), proving
that every single-block (ℓ = 1) LRS code is literally identical as an Fqm -linear subspace to
the classical Gabidulin code Gab(β (1) , k) regardless of Nm (a1 ), while Hilbert’s Theorem 90
governs the skew-polynomial evaluation gauge (at ℓ = 1) and relative inter-block conjugacy (at
ℓ ≥ 2); (2) Master Subset-Projection and Periodic Wrap-Around Overbeck Bounds (Theorem 2.4):
Pk+t−1
min(u, cj (k, t)) =
proving by induction the exact piecewise identity Bdeg (u, k, t) :=
j=0
(t + 1)k − max(0, t + 1 − u) max(0, k − u), we establish dim Λt (C) ≤ Φper (n, k, t; m) ≤ Φ(n, k, t) :=

Pℓ
min0≤u≤ℓ Bdeg (u, k, t) + r=u+1 min(n(r) , k + t) , unifying degree-grouped bounds (u = ℓ),
blockwise sums (u = 0), mod-m Frobenius folding (σ m = id), and early unbalanced onset
at t < ℓ, and strictly beating both classical bounds on unbalanced 3-block codes (e.g. C17:
Φ = 11 < 12 = Bdeg < 13 at t = 2); (3) Unconditional Exact Dimension and Strict t = ℓ Onset
Theorem (Theorem 2.7): via a self-contained inductive proof of the Lam–Leroy conjugacy-class
root bound over any field endomorphism, we prove that every contiguous skew-Vandermonde
block W (a; Sj ) = (Ns (ar )−1 ) has unconditional full rank min(ℓ, |Sj |), yielding the exact equality
dim Λt (C) = Bdeg (ℓ, k, t) whenever minr nr ≥ k + t; in particular, for every ℓ ≥ 2 with minr nr ≥
k + ℓ and k > ℓ, dim Λt = (t + 1)k for t < ℓ and dim Λℓ = ℓ(k + 1) < min(n, (ℓ + 1)k) with exact
strict defect min(n − ℓ(k + 1), k − ℓ) > 0 (whereas ℓ = 1 requires n1 ≥ k + 2); (4) Non-Periodic
t = 1 Obstruction and Frobenius Periodicity t = 1 Parity Dichotomy (Theorems 3.2 and 3.4):
we prove that the entire non-periodic Master bound satisfies Φ(n′ , k ′ , 1) < min(n′ , 2k ′ ) ⇐⇒
(δ + 1 < k ′ ∧ k ′ + 1 < n′1 ), confining non-periodic t = 1 pure shortening on balanced blocks to
R > 1−1/ℓ+1/n (exact in the sub-extension regime k ′ +1 ≤ m); complementarily, when k ′ ≥ m+1,
σ m = id creates an exact parity dichotomy for full-length balanced codes (nr = m): for even ℓ = 2r,
Bper (2r, k, 1; m) = min(2rm, 2k) everywhere (complete t = 1 rigidity, e.g. C24), whereas for odd
ℓ = 2r + 1 and k = rm + d (2 ≤ d ≤ m − 2), Frobenius wrap-around forces immediate t = 1, s = 0
collapse dim Λ1 (C) ≤ rm + k + 1 < min(ℓm, 2k) inside [1/ℓ, 1 − 1/ℓ] (explaining C20 [24, 12]
over F58 with dim Λ1 = 21 < 24 and C21 [18, 9] over F56 with dim Λ1 = 16 < 18, contrasted
with the sub-extension balanced witness C27 over F514 where dim Λ1 = 24); (5) PartitionBlind Mid-Rate Elimination and All-Rate Shorten-and-Puncture (Theorems 3.5–3.6): arbitrary
partition-blind shortening of s = k − ℓ − 1 coordinates plus Λℓ paired with its dual covers every

1


ℓ + 1 ≤ k ≤ n − ℓ − 1 whenever n ≥ 2ℓ2 + 2ℓ − 1, while block-aligned shorten-and-puncture resolves
the residual finite-length gap for every 2 ≤ k ≤ n − 2 whenever n1 ≥ 4; and (6) Constructive
Kernel-Ratio Structure Recovery (Theorem 3.7): recovering ℓ, the unordered block partition,
normalized anchors, and aligned evaluation points directly from column-permuted public keys
Gpub = SGLRS Pπ in the exact-onset regime under the generic anchor condition w1 =
̸ 0 in
kerR W (a; {0, . . . , ℓ}) (equivalently det W (a; {0, 2, . . . , ℓ}) ̸= 0; certified in C25–C26). All 55
core algebraic, combinatorial, periodicity, matrix-rank, and concrete finite-field theorems are
formalized in a standalone zero-import Lean 4.36.0 file (lean/LRSOverbeckCert.lean, 3153
lines, -DwarningAsError=true, zero sorry, zero Classical.choice, zero Lean.ofReduceBool:
3 zero-axiom, 10 [propext], 42 [propext, Quot.sound]), backed by an AST-audited zero-float
Python engine (AST=(0,0,0), 27 SHA-256 certificates C01–C27, 27/27 pytest).

1

Introduction, Literature Context, and Summary of Advances

Let Fqm /Fq be a degree-m extension of a finite field Fq of prime-power order q, equipped with the
Frobenius automorphism σ(u) = uq of order m. Linearized Reed–Solomon (LRS) codes, introduced
by Martínez-Peñas [5], are optimal Maximum Sum-Rank Distance (MSRD) codes attaining the
sum-rank Singleton bound dsr (C) = n−k +1, interpolating smoothly between classical Reed–Solomon
codes (ℓ = n, m = 1) and Gabidulin rank-metric codes (ℓ = 1, m ≥ n) [2].
Because multi-block LRS codes (ℓ ≥ 2) initially resisted the classical single-step (t = 1) Overbeck
structural distinguisher for Gabidulin codes [6], they were investigated as McEliece-type postquantum cryptosystems. Hörmann, Bartz, and Horlemann [3] analyzed generalized LRS codes
under square-code and Overbeck-type Frobenius-shift distinguishers and established parameter
recovery in the zero-derivation regime, while Astore, Borello, and Couvreur [1] subsequently achieved
polynomial-time full structure recovery from an arbitrary generator matrix using Frobenius-shift
spaces Λt (C), matrix manipulations, and shortening.
Scope, Attribution, and What Is New Here. This paper does not claim priority over the
existence of Overbeck-type attacks on LRS codes [3] or over the end-to-end polynomial-time parameterrecovery algorithm [1]. Instead, we resolve five structural, quantitative, and formal-verification gaps
in the algebraic theory of LRS Frobenius-shift distinguishers:
(i) Arbitrary block-size and periodic upper bounds: Rather than assuming balanced blocks or ignoring
σ m = id, Theorem 2.4 establishes both the Master Subset-Projection Bound Φ(n, k, t) and its
Frobenius-periodic refinement Φper (n, k, t; m), explaining early onset at t < ℓ for unbalanced
P
partitions and strictly dominating both Bdeg (ℓ, k, t) and r min(nr , k + t).
(ii) Unconditional lower bound and exact dimension formula: Using a self-contained proof of the
Lam–Leroy conjugacy-class root bound [4] (mechanized in Lean 4), Theorem 2.7 proves the
exact equality dim Λt (C) = Bdeg (ℓ, k, t) unconditionally whenever minr nr ≥ k + t, yielding both
the full-rank lower bound for t < ℓ and strict onset at t = ℓ for all ℓ ≥ 2 with minr nr ≥ k + ℓ
and k > ℓ, with exact defect min(n − ℓ(k + 1), k − ℓ) > 0.
(iii) Non-periodic t = 1 obstruction, Frobenius periodicity parity dichotomy, and partition-blind midrate theorem: We prove in Theorem 3.2 that the non-periodic bound Φ(n′ , k ′ , 1) is algebraically
confined to R > 1 − 1/ℓ + 1/n for balanced blocks (exact whenever k ′ + 1 ≤ m, requiring
the non-saturation guard k ′ + 1 < n′1 ). Complementarily, Theorem 3.4 proves an exact parity
dichotomy when k ≥ m + 1 on full-length balanced codes (nr = m): even ℓ exhibits complete
t = 1 periodic rigidity (C24), whereas odd ℓ = 2r + 1 forces automatic t = 1, s = 0 collapse
inside [1/ℓ, 1 − 1/ℓ] (C20, C21, C23). Theorem 3.5 then proves that partition-blind shortening of
arbitrary coordinates followed by Λℓ (paired with its dual) eliminates the entire mid-rate gap
whenever n ≥ 2ℓ2 + 2ℓ − 1 (certified on sub-extension C27 and even-ℓ C24).
(iv) All-rate block-aligned resolution and constructive column-permuted structure recovery: Theorem 3.6 resolves the finite-length blind zone n < 2ℓ2 + 2ℓ − 1 for every 2 ≤ k ≤ n − 2 whenever
n1 ≥ 4 (including C09 [15, 4] over F55 ), with explicit proof of Fq -linear independence of shifted
2


evaluation points and of literal single-block Gabidulin subspace equality (Remark 2.3); Theorem 3.7 further gives a self-contained polynomial-time kernel-ratio recovery algorithm for
column-permuted public keys Gpub = SGLRS Pπ under w1 ̸= 0 (C25–C26).
(v) Substantive zero-import Lean 4.36.0 formalization and zero-float certification: We formalize
55 theorems in standalone Lean 4.36.0 (lean/LRSOverbeckCert.lean, 3153 lines, 0 sorry,
0 Classical.choice, 0 Lean.ofReduceBool)—mechanizing universal skew-operator algebra,
single-block Gabidulin equality, the Lam–Leroy root bound over arbitrary FieldEndo, inductive piecewise counting, the Frobenius periodicity parity dichotomy, universal matrix-rank
upper/lower bounds, scrambling invariance, and 5 kernel-checked finite-field LRS matrix rank
certificates—backed by an AST-audited zero-float Python engine (AST=(0,0,0), 27 SHA-256
certificates C01–C27, 27/27 pytest).
Transparent v1-to-v2 Revisions. Version 1 of this record (ARR-2026-4YX2XNQ4V782EB3N v1)
contained overclaimed statements and omitted proof steps that are explicitly corrected here: (a) v1’s
abstract claimed Overbeck onset “strictly at t = ℓ whenever k > ℓ and ℓ(k + 1) < n” without a
balanced-block hypothesis or a lower bound for t < ℓ; certificate C16 (ℓ = 2, blocks (8, 1), k = 3)
demonstrates early separation at t = 1 < ℓ, now fully governed by Theorems 2.4–2.7; (b) v1 claimed
t = 1 shortening collapse covers the mid-rate gap [1/ℓ, 1 − 1/ℓ] and omitted the non-saturation
guard k ′ + 1 < n′1 in its abstract; Theorems 3.2 and 3.4 together with counterexample C18 and
witnesses C23–C24, C27 establish the exact non-periodic t = 1 obstruction and complementary
Frobenius-periodicity parity dichotomy, while Theorems 3.5–3.6 provide the true mid-rate resolution
across both sub-extension and full-length regimes; (c) all previously omitted proofs (piecewise
(1)
counting, surjectivity of σ s , Fq -independence of β̃ , literal single-block Gabidulin subspace equality
in Remark 2.3, and citation of [3, 4]) are now proved in full alongside constructive kernel-ratio
recovery (Theorem 3.7); and (d) notation is unified to Fqm /Fq throughout, Gi is defined for all i ≥ 0,
Figure 2 aligns 1:1 with Table 2 (including C13, C24, C27), and all formal and verification artifacts
are archived inside the release bundle with printed SHA-256 digests.

2

Skew-Norm Cocycle, Subset-Projection Bound, and Exact Dimension Formula

2.1

Definitions, Skew-Operator Intertwining, and Hilbert-90 Gauge Structure

Let R be a commutative ring with identity and multiplicative ring endomorphism σ : R → R
(σ(0) = 0, σ(1) = 1, σ(x + y) = σ(x) + σ(y), σ(xy) = σ(x)σ(y)). For a ∈ R and i ∈ Z≥0 , define the
Q
j
truncated skew norm Ni (a) recursively by N0 (a) := 1 and Ni+1 (a) := Ni (a) σ i (a) = i−1
j=0 σ (a), and
define the skew evaluation operator Da : R → R by Da (u) := a σ(u) with iterates Da0 (u) := u and
Dai+1 (u) := Da (Dai (u)).
Theorem 2.1 (Skew-Norm Cocycle, Operator Intertwining, Gauge Trivialization, and Single-Block
Rescaling; Lean T01–T09, T51). Let (R, σ) be any commutative ring with ring endomorphism σ,
and let a, u, x, c ∈ R and i, j, s ∈ Z≥0 . Then:
(1) Cocycle and shift laws: Ni+j (a) = Ni (a)σ i (Nj (a)), aσ(Ni (a)) = Ni+1 (a), and Ns (a)σ s (Ni (a)) =
Ni+s (a).
(2) Operator-to-LRS bridge and intertwining: Dai (u) = Ni (a) σ i (u) and Ns (a) σ s (Dai (u)) = Dai+s (u).
(3) Base-field linearity: If σ(c) = c, then Dai (cu) = c Dai (u).
(4) Hilbert-90 coboundary gauge: If au = σ(u), then u Ni (a) = σ i (u) and u Dai (x) = σ i (ux) for all
i, x.
(5) Single-block row-rescaling identity (Lean T51): If (R, σ) is a field with injective endomorphism
σ and a ̸= 0, then Ni (a) ̸= 0 and Ni (a)−1 Dai (u) = σ i (u) for every i ∈ Z≥0 and u ∈ R.
3


Proof. (1) Induction on j: for j = 0, Ni (a)σ i (1) = Ni (a); for j 7→ j + 1, since σ i is a ring
endomorphism,
Ni+j+1 (a) = Ni+j (a)σ i+j (a) = Ni (a)σ i (Nj (a))σ i (σ j (a)) = Ni (a)σ i (Nj+1 (a)).
Setting i = 1 yields aσ(Nj (a)) = Nj+1 (a), and swapping (i, j) 7→ (s, i) gives Ns (a)σ s (Ni (a)) =
Ni+s (a). (2) Induction on i gives Da0 (u) = u = N0 (a)σ 0 (u) and
Dai+1 (u) = a σ Ni (a)σ i (u) = a σ(Ni (a)) σ i+1 (u) = Ni+1 (a)σ i+1 (u).


Consequently Ns (a)σ s (Dai (u)) = Ns (a)σ s (Ni (a))σ i+s (u) = Ni+s (a)σ i+s (u) = Dai+s (u). (3) By
induction, σ(c) = c implies σ i (c) = c, so Dai (cu) = Ni (a)c σ i (u) = c Dai (u). (4) Induction on i: for
i = 0, u · 1 = u; for i 7→ i + 1, uNi+1 (a) = (uNi (a))σ i (a) = σ i (u)σ i (a) = σ i (au) = σ i+1 (u), whence
uDai (x) = uNi (a)σ i (x) = σ i (u)σ i (x) = σ i (ux). (5) Since σ is an injective field endomorphism and
a=
̸ 0, σ j (a) ̸= 0 for all j, so Ni (a) ̸= 0 by induction; multiplying Dai (u) = Ni (a)σ i (u) on the left by
Ni (a)−1 yields Ni (a)−1 Dai (u) = σ i (u).
Now specialize to R = Fqm with σ(u) = uq . Two nonzero elements a, b ∈ F×
q m are σ-conjugate
−1 . By Hilbert’s Theorem 90 for the cyclic extension
(a ∼σ b) if there exists c ∈ F×
with
a
=
σ(c)
b
c
qm
Fqm /Fq , a ∼σ b holds if and only if their full norms Nm (a), Nm (b) ∈ F×
q coincide; thus there are at
×
most q − 1 distinct σ-conjugacy classes in Fqm (the resulting arithmetic ceiling ℓ ≤ q − 1 is combined
with the sum-rank Singleton bound in Lean T27).
Definition 2.2 (Linearized Reed–Solomon Code and All-Degree Generators). Let ℓ ∈ {1, . . . , q −
ℓ
×
1}, let a = (a1 , . . . , aℓ ) ∈ (F×
q m ) have pairwise distinct full norms Nm (ar ) ∈ Fq , let n =
P
ℓ
(n1 , . . . , nℓ ) ∈ {1, . . . , m}ℓ with total length n = r=1 nr , and for each block r ∈ {1, . . . , ℓ} let
r
β (r) = (βr,1 , . . . , βr,nr ) ∈ Fnqm
be Fq -linearly independent. For every i ∈ Z≥0 , define the evaluation
n
row vector Gi ∈ Fqm by
Gi,(r,j) := Dai r (βr,j ) = Ni (ar ) σ i (βr,j ),

i ∈ Z≥0 , 1 ≤ r ≤ ℓ, 1 ≤ j ≤ nr .

(1)

For 1 ≤ k ≤ n, the [n, k] ℓ-block Linearized Reed–Solomon code C = LRSa,β (n, k) ⊆ Fnqm is the
Fqm -rowspace of GLRS ∈ Fqk×n
with rows G0 , G1 , . . . , Gk−1 . Equivalently, C = {eva,β (f ) : f ∈
m
Pk−1
Fqm [x; σ]<k }, where for f = i=0 fi xi in the skew polynomial ring Fqm [x; σ] (x · u = σ(u)x), the
P
i
evaluation at (r, j) is f (Dar )(βr,j ) = k−1
i=0 fi Dar (βr,j ).
Remark 2.3 (Single-Block Anchor a1 : Exact Subspace Identity with Classical Gabidulin Codes).
When ℓ = 1, every row i ∈ {0, . . . , k − 1} of GLRS has entries Gi,(1,j) = Ni (a1 ) σ i (β1,j ), where
the nonzero scalar Ni (a1 ) ∈ F×
q m depends only on the row index i and is completely independent of the column index j. Left-multiplying GLRS by the invertible diagonal row scrambler
diag N0 (a
)−1 , . . . , Nk−1 (a1 )−1 ∈ GLk (Fqm ) yields the exact classical Gabidulin generator matrix
1
i
σ (β1,j ) on the nose (Theorem 2.1(5), Lean T51). Consequently, every single-block (ℓ = 1) LRS
code is literally identical as an Fqm -linear subspace to the classical Gabidulin code Gab(β (1) , k),
regardless of Nm (a1 ) (verified by exact subspace equality across F26 , F36 , F54 in certificate C15). More
generally, for any ℓ ≥ 1, the same left multiplication by diag(Ni (a1 )−1 ) normalizes the first anchor to
ã1 = 1 and replaces ar by ãr = ar a−1
1 without changing the code C. The full norm Nm (a1 ) therefore
governs only: (a) the skew-polynomial evaluation/encoding map f 7→ ev(a1 ),(β(1) ) (f ) at ℓ = 1 (which
is gauge-equivalent via Theorem 2.1(4) and Hilbert’s Theorem 90 to standard linearized evaluation
on uβ (1) iff Nm (a1 ) = 1), and (b) the nontrivial relative σ-conjugacy classes Nm (ar ) ̸= Nm (ar′ )
between distinct blocks at ℓ ≥ 2.

2.2

Master Subset-Projection Overbeck Bound and Public-Key Invariance

For any linear code C ⊆ Fnqm and t ∈ Z≥0 , define the t-th Frobenius-shift sum space Λt (C) := ts=0 C [s] ,
where C [s] := {σ s (v) : v ∈ C} with σ s acting coordinatewise. Because σ is a field homomorphism on
P

4


the finite field Fqm , it is injective and hence surjective; therefore every σ s is bijective, so C [s] is an
Fqm -linear subspace spanned by {σ s (G0 ), . . . , σ s (Gk−1 )}:
σ

s

k−1
X

!

=

λi Gi

i=0

k−1
X

σ s (λi ) σ s (Gi ),

i=0

and as λi ranges over Fqm , σ s (λi ) ranges over all of Fqm .

By Theorem 2.1(2), since ar ̸= 0 implies Ns (ar ) ̸= 0, applying σ s to the all-degree row Gi in (1)
yields

σ s (Gi ) = Gi+s Ds ,
Ds := diag Ns (a1 )−1 In1 , . . . , Ns (aℓ )−1 Inℓ ∈ Aℓ ,
(2)
where Aℓ ∼
= Fℓ m is the ℓ-dimensional commutative algebra of block-constant diagonal n × n matrices.
q

For each total degree index j ∈ {0, . . . , k + t − 1}, let

Sj (k, t) := {s ∈ {0, . . . , t} : 0 ≤ j − s < k} = [max(0, j − k + 1), min(j, t)] ∩ Z,

cj (k, t) := |Sj (k, t)|.

Theorem 2.4 (Master Subset-Projection Bound, Periodic Folding Bound, and Scrambling Invariance;
Lean T17–T28, T41, T43, T53). Let C = LRSa,β (n, k) ⊆ Fnqm be an ℓ-block LRS code with sorted
P
block sizes n(1) ≥ n(2) ≥ · · · ≥ n(ℓ) ≥ 1 (n = ℓr=1 nr ), k ≥ 1, and t ∈ Z≥0 .
(1) Exact Piecewise Counting Identity (Lean T17–T19): For all u, t ∈ Z≥0 and k ≥ 1,
Bdeg (u, k, t) :=

k+t−1
X

min u, cj (k, t) = (t + 1)k − max(0, t + 1 − u) max(0, k − u).

(3)


j=0

In particular, the degree-grouped defect (t + 1)k − Bdeg (ℓ, k, t) = max(0, t + 1 − ℓ) max(0, k − ℓ)
is strictly positive if and only if t ≥ ℓ and k > ℓ, specializes at ℓ = 1 to Overbeck’s Gabidulin
defect t(k − 1), and vanishes identically when k ≤ ℓ or t < ℓ.
(2) Master Subset-Projection and Periodic Wrap-Around Bounds (Lean T24–T25, T53): Define the
P
mod-m periodic residue multiplicity Cρ (k, t; m) := 0≤j<k+t, j≡ρ (mod m) cj (k, t) and the periodic

P
degree bound Bper (u, k, t; m) := m−1
ρ=0 min u, Cρ (k, t; m) ≤ Bdeg (u, k, t). For every t ≥ 0,
dimFqm Λt (C) ≤ Φper (n, k, t; m) ≤ Φ(n, k, t) := min

0≤u≤ℓ

Bdeg (u, k, t) +

ℓ
X

!

min n(r) , k + t


,

r=u+1

(4)

P
where Φper (n, k, t; m) := min0≤u≤ℓ Bper (u, k, t; m) + ℓr=u+1 min(n(r) , k + t, m) . In the subextension regime k + t ≤ m, Bper (u, k, t; m) = Bdeg (u, k, t) and Φper (n, k, t; m) = Φ(n, k, t)
identically. Moreover, Φ(n, k, t) simultaneously dominates both Bdeg (ℓ, k, t) (u = ℓ) and the
P
blockwise sum ℓr=1 min(nr , k + t) ≤ n (u = 0), and hence min(n, Bdeg (ℓ, k, t)). Whenever ℓ ≥ 2,
P
k + 1 < n(1) , and ℓr=2 n(r) + 1 < k, early separation dim Λ1 (C) ≤ Φ(n, k, 1) < min(n, 2k) occurs
already at t = 1 < ℓ.
(3) Public-Key Scrambling Invariance (Lean T41, T43): For any scrambler S ∈ GLk (Fqm ) and
any base-field invertible matrix P ∈ GLn (Fq ) (in particular, any blockwise sum-rank isometry
Q
Q
P ∈ ℓr=1 GLnr (Fq ), any coordinate permutation Pπ , or any P ∈ ( ℓr=1 GLnr (Fq )) ⋊ Sℓ when
all block sizes are equal n1 = · · · = nℓ ), σ(P ) = P entrywise, so Λt (CP ) = Λt (C)P and
dim Λt (SGLRS P ) = dim Λt (GLRS ) for every t ≥ 0.
Proof. (1) We prove (3) by induction on u ≥ 0 (exactly as mechanized in Lean T17). For u = 0, both
sides vanish. For the inductive step u 7→ u + 1, note that min(u + 1, cj ) − min(u, cj ) = 1cj >u . From
cj (k, t) = min(j, t) + 1 − max(0, j + 1 − k) = min(j + 1, k, t + 1, k + t − j)
for 0 ≤ j < k + t, we have cj (k, t) > u if and only if u < k, u < t + 1, and u ≤ j < k + t − u. If
u ≥ k or u ≥ t + 1, no j satisfies this, so both sides remain unchanged. If u < k and u < t + 1, there
are exactly (k + t − u) − u = (k − u) + (t − u) such indices j, and
(t + 1 − u)(k − u) − (t − u)(k − u − 1) = (k − u) + (t − u),
5


closing the induction.
(2) First observe the periodic and non-periodic degree-grouped upper bounds on any u-block
restriction C|BI (I ⊆ {1, . . . , ℓ}, |I| = u): by surjectivity of σ s and (2), Λt (C|BI ) is spanned by
{Gi+s |BI Ds |BI : 0 ≤ i < k, 0 ≤ s ≤ t}. Because σ m = id on Fqm and Nm (ar ) ∈ F×
q is fixed by σ,
Theorem 2.1(1) gives
Gj+m,(r,i) = Nj+m (ar )σ j+m (βr,i ) = Nm (ar ) Nj (ar )σ j (βr,i ) = Nm (ar ) Gj,(r,i) ,
so Gj+m = Gj ∆norm with ∆norm := diag(Nm (a1 )In1 , . . . , Nm (aℓ )Inℓ ) ∈ Aℓ . By induction, every generator with degree j = νm + ρ (ν ∈ Z≥0 , ρ ∈ {0, . . . , m − 1}) satisfies σ s (Gj−s )|BI =
Gρ |BI (∆νnorm Ds )|BI ∈ Gρ |BI · Au , an at-most-u-dimensional space containing Cρ (k, t; m) generators. Summing over ρ = 0, . . . , m − 1 gives dim Λt (C|BI ) ≤ Bper (u, k, t; m) ≤ Bdeg (u, k, t) (using
P
P
min(u, ν cνm+ρ ) ≤ ν min(u, cνm+ρ ), with equality whenever k + t ≤ m since each residue class
contains at most one j < k + t).
Now fix any u ∈ {0, . . . , ℓ} and let I ⊆ {1, . . . , ℓ} be the u blocks of largest sizes n(1) , . . . , n(u) ,
L
r
with complement I c of sizes n(u+1) , . . . , n(ℓ) . Let πI : Fnqm → r∈I Fnqm
be the coordinate projection
onto BI . Because πI commutes with componentwise σ, πI (Λt (C)) = Λt (C|BI ), so dim πI (Λt (C)) ≤
Bper (u, k, t; m) ≤ Bdeg (u, k, t). Meanwhile, any vector v ∈ Λt (C) ∩ ker πI is supported strictly on BI c ,
and its restriction to each block r ∈ I c lies in Λt (C|Br ) = spanFqm {Gj |Br : 0 ≤ j < min(k + t, m)},
whose dimension is at most min(nr , k + t, m) ≤ min(nr , k + t). By rank–nullity and minimizing over
u ∈ {0, . . . , ℓ}, we obtain (4). The early-onset criterion follows from u = 0 since ℓ ≥ 2 implies 1 < ℓ
(Lean T25).
(3) Left multiplication by S ∈ GLk (Fqm ) preserves the rowspace C = rowspace(GLRS ), so
rowspace(SGLRS P ) = CP . Because every entry of P lies in Fq , σ(P ) = P entrywise; hence
σ s (vP ) = σ s (v)P for all v ∈ C and s ≥ 0 (Lean T43). Thus (CP )[s] = C [s] P , Λt (CP ) = Λt (C)P , and
invertibility of P preserves dimension.
Remark 2.5 (Strict Dominance of Φ Over Both Classical Bounds). Certificate C17 (F57 , ℓ = 3,
blocks (7, 7, 1), k = 4) demonstrates that Theorem 2.4(2) is strictly sharper than both classical
bounds simultaneously: at t = 2 < ℓ = 3, the degree bound gives Bdeg (3, 4, 2) = 12 and the
P
blockwise sum gives r min(nr , 6) = 6 + 6 + 1 = 13, both failing to beat the random dimension
min(15, 12) = 12; yet u = 2 in (4) yields Φ = Bdeg (2, 4, 2) + 1 = 10 + 1 = 11 < 12, matching the
exact F57 Gaussian-elimination dimension dim Λ2 = 11 (and at t = 3, Φ = 12 + 1 = 13 < 15, again
matching dim Λ3 = 13 while both classical bounds saturate at 15; see Figure 1(b)).

2.3

Exact Dimension Formula via Lam–Leroy Skew-Vandermonde Rank

Theorem 2.4 gives an exact upper bound for all parameters. To establish when onset occurs strictly
at t = ℓ (resolving the missing lower bound for t < ℓ), we now prove an unconditional exact equality
whenever every block satisfies nr ≥ k + t. The key algebraic ingredient is a self-contained proof of
the Lam–Leroy conjugacy-class root bound [4] (fully mechanized in Lean T10–T16 over an arbitrary
field endomorphism).
Lemma 2.6 (Lam–Leroy Conjugacy-Class Root Bound and Skew-Vandermonde Full Rank; Lean
T10–T16). Let (F, σ) be a field with injective ring endomorphism σ.
(1) Telescoping conjugate-norm identity (T10): For all b ∈ F , c ∈ F × , and u ∈ Z≥0 , setting
b̃ := σ(c) b c−1 ,
Nu (b̃) c = σ u (c) Nu (b).
(2) Product evaluation and root bound (T11–T15): Define the remainder evaluation of P =
Pd
Pd
u
u=0 pu x ∈ F [x; σ] at b ∈ F by P (b) :=
u=0 pu Nu (b). If P has degree d ≥ 0 (pd ̸= 0),
then P vanishes on at most d pairwise non-σ-conjugate elements of F .
(3) Unconditional skew-Vandermonde full rank (T16): If a1 , . . . , aℓ ∈ F × are pairwise non-σconjugate and S = {s0 , s0 + 1, . . . , s0 + c − 1}
⊆ Z≥0 is any contiguous index block of size c ≥ 1,

then the ℓ × c matrix W (a; S) := Ns (ar )−1 1≤r≤ℓ, s∈S has exact rank min(ℓ, c).
6


Proof. (1) For u = 0, 1 · c = c · 1. Assuming Nu (b̃)c = σ u (c)Nu (b), since σ u (b̃) = σ u+1 (c)σ u (b)σ u (c)−1 ,
Nu+1 (b̃) c = Nu (b̃) σ u (b̃) c = Nu (b̃)c σ u (c)−1 σ u+1 (c)σ u (b)


= σ u+1 (c) Nu (b)σ u (b) = σ u+1 (c) Nu+1 (b).
(2) We induct on d ≥ 0. For d = 0, P (b) = p0 ̸= 0 has no roots. For d ≥ 1, suppose P vanishes on
d + 1 pairwise non-σ-conjugate points b1 , . . . , bd+1 . By right Euclidean division in F [x; σ] (explicit
Horner recursion, Lean T13), P (b1 ) = 0 implies P (x) = Q(x) ·σ (x − b1 ) for a skew polynomial
P
u
Q = d−1
̸ b1 , setting c := b − b1 ̸= 0 and
u=0 qu x with leading coefficient qd−1 = pd ̸= 0. For any b =
−1
b̃ := σ(c)bc , each monomial satisfies
xu ·σ (x − b1 ) (b) = Nu+1 (b) − σ u (b1 )Nu (b) = σ u (b − b1 )Nu (b) = Nu (b̃) c


by part (1), whence P (b) = Q(b̃) c by linearity (Lean T12). For r ∈ {2, . . . , d + 1}, since br ̸∼σ b1
we have cr := br − b1 ̸= 0, so Q(b̃r ) = 0 where b̃r := σ(cr )br c−1
r ∼σ br . Since σ-conjugacy is an
equivalence relation, b̃2 , . . . , b̃d+1 remain d pairwise non-σ-conjugate roots of Q of degree d − 1 (Lean
T14), contradicting the induction hypothesis.
×
(3) Put br := a−1
r ∈ F ; because ar ∼σ ar′ ⇐⇒ br ∼σ br′ , b1 , . . . , bℓ are pairwise non-σ-conjugate,
and Ns (ar )−1 = Ns (br ). Let d := min(ℓ, c) and consider the first d columns s0 , s0 + 1, . . . , s0 + d − 1.
P
Suppose d−1
identity (Theorem 2.1(1)),
u=0 γu Ns0 +u (br ) = 0 for all r = 1, . . . , ℓ. By the cocycle
P
s0
Ns0 +u (br ) = Ns0 (br ) σ s0 (Nu (br )). Dividing by Ns0 (br ) ̸= 0 gives d−1
u=0 γu Nu (σ (br )) = 0 for all
r = 1, . . . , ℓ. Moreover, any injective endomorphism σ reflects σ-conjugacy on F × : if σ(b1 ) =
×
σ(c) σ(b2 ) c−1 with c ∈ F × , then c = σ(b1 )−1 σ(c)σ(b2 ) = σ(b−1
1 cb2 ) ∈ σ(F ), so writing c = σ(e)
−1
yields σ(b1 e) = σ(σ(e)b2 ) and injectivity gives b1 = σ(e)b2 e . By induction on s0 , σ s0 (b1 ), . . . , σ s0 (bℓ )
remain pairwise non-σ-conjugate. Since d ≤ ℓ, part (2) forces γ0 = · · · = γd−1 = 0. Hence
rank W (a; S) = d = min(ℓ, c).
Theorem 2.7 (Unconditional Exact Dimension and Strict t = ℓ Onset Formula; Lean T52).
Let C = LRSa,β (n, k) ⊆ Fnqm be any ℓ-block LRS code. Whenever min1≤r≤ℓ nr ≥ k + t (which
automatically forces the sub-extension condition k + t ≤ minr nr ≤ m), we have the exact equality
dimFqm Λt (C) =

k+t−1
X

rankFqm W a; Sj (k, t)


(5)

j=0

= Bdeg (ℓ, k, t) = (t + 1)k − max(0, t + 1 − ℓ) max(0, k − ℓ).
In particular, whenever ℓ ≥ 2, min1≤r≤ℓ nr ≥ k + ℓ, and k > ℓ, for every choice of pairwise
non-σ-conjugate anchors a and Fq -independent tuples β:
• dimFqm Λt (C) = (t + 1)k (zero Overbeck defect) for every 0 ≤ t ≤ ℓ − 1; and
• dimFqm Λℓ (C) = ℓ(k + 1) < min n, (ℓ + 1)k , with exact strict Overbeck defect


∆ℓ = min n − ℓ(k + 1), k − ℓ > 0.


Thus for ℓ ≥ 2, Overbeck separation occurs strictly at t = ℓ (note that when k > ℓ2 and nr = k + ℓ,
e.g. ℓ = 2, n = (7, 7), k = 5, we have (ℓ + 1)k = 15 > 14 = n and the true defect is n − ℓ(k + 1) =
2 < k − ℓ = 3, whereas for ℓ = 1 strict separation at t = ℓ = 1 requires n1 ≥ k + 2 because n1 = k + 1
saturates at dim Λ1 = n1 = min(n1 , 2k)). Conversely, if minr nr < k + t, unbalanced blocks can force
early separation at t < ℓ (Theorem 2.4(2), certificates C16–C17).
Proof. Consider the Fqm -linear map Ψ :

Lk+t−1 ℓ
L
F m → Fnm = ℓ

Ψ(α0 , . . . , αk+t−1 )|Br :=

j=0

k+t−1
X

q

q

nr
r=1 Fq m defined by

αj,r Nj (ar ) σ j (β (r) ),

j=0

7

1 ≤ r ≤ ℓ.


(a) Balanced Blocks: Exact Theorem 2.7 Onset at t = ℓ

(b) Unbalanced Early Onset (C16) & Hybrid Φ (C17)
16

12

dim Λt()

dim Λt() / Upper Bound

Onset t = ℓ = 2
Δ2 = 1 (C05), 2 (C06)

10
8
6

Random [12, 3]: min(12, 3(t + 1))
C05: 36, ℓ = 2, (6, 6), k = 3
Random [12, 4]: min(12, 4(t + 1))
C06: 36, ℓ = 2, (6, 6), k = 4

4
2

Φ = 11 < 12

14

0

1

2

Frobenius shift order t

(beats both!)

12
10
8

5 < 6 at t = 1
Classical Bdeg(3, 4, t) (blind!)
Blockwise ∑min(nr, k + t) (blind!)
C17 actual = Master Φ((7, 7, 1), 4, t)
C16 random [9, 3]
C16 (8, 1), k = 3: early onset t = 1 < ℓ

6
4
2

3

0

1

2

Frobenius shift order t

3

Figure 1: Exact finite-field Frobenius-shift rank profiles dim Λt (C) verified invariant under Gpub =
SGLRS P . (a) Balanced 2-block LRS codes (C05–C06, F36 ) match random dimension at t = 0, 1
and separate strictly at t = ℓ = 2 in exact agreement with Theorem 2.7. (b) Unbalanced C16
((8, 1), k = 3) separates early at t = 1 < ℓ, while hybrid C17 ((7, 7, 1), k = 4) matches our Master
Subset-Projection Bound Φ = [4, 8, 11, 13], strictly beating both classical Bdeg (3, 4, t) and blockwise
P
min(nr , k + t) at t = 2, 3.
Suppose Ψ(α0 , . . . , αk+t−1 ) = 0. On each block r, the linearized polynomial
Lr (X) :=

k+t−1
X

αj,r Nj (ar ) X q


j

j=0

has q-degree at most k + t − 1 and vanishes on the nr -dimensional Fq -subspace spanFq (βr,1 , . . . , βr,nr ).
A nonzero linearized polynomial of q-degree ≤ k + t − 1 has at most q k+t−1 roots in Fqm ; since
nr ≥ k + t, we have q nr > q k+t−1 , forcing Lr ≡ 0. Because Nj (ar ) ̸= 0, this gives αj,r = 0 for all j
and r. Thus Ψ is injective.
By (2) and surjectivity of σ s , a vector v ∈ Fnqm lies in Λt (C) if and only if
v=

t k−1
X
X

λs,i Gi+s Ds = Ψ(α0 , . . . , αk+t−1 ),

αj,r =

s=0 i=0

Therefore Λt (C) = Ψ
rem 2.4(1),

X

λs,j−s Ns (ar )−1 .

s∈Sj (k,t)

Lk+t−1

dimFqm Λt (C) =

j=0

k+t−1
X

col W (a; Sj (k, t)) . By injectivity of Ψ, Lemma 2.6(3), and Theo

rankFqm W a; Sj (k, t) =


j=0

k+t−1
X

min ℓ, cj (k, t) = Bdeg (ℓ, k, t).


j=0

For ℓ ≥ 2 and 0 ≤ t ≤ ℓ − 1, minr nr ≥ k + ℓ > k + t and Bdeg (ℓ, k, t) = (t + 1)k; at t = ℓ,
P
Bdeg (ℓ, k, ℓ) = ℓ(k + 1) < (ℓ + 1)k since k > ℓ, and ℓ(k + 1) < ℓ(k + ℓ) ≤ ℓr=1 nr = n since ℓ ≥ 2,
yielding exact defect min(n, (ℓ + 1)k) − ℓ(k + 1) = min(n − ℓ(k + 1), k − ℓ) > 0 (Lean T52).

3

Complete Rate-Region Theory:
Shortening Obstruction,
Partition-Blind Mid-Rate Coverage, and Shorten-and-Puncture

When R = k/n ≥ 1/ℓ − 1/n, direct primal Overbeck saturates the ambient space (ℓ(k + 1) ≥ n, as
in C09: ℓ = 3, n = (5, 5, 5), k = 4, where 3(4 + 1) = 15 = n). For R > 1 − 1/ℓ + 1/n, the dual code
C ⊥ —which is again an [n, n − k] ℓ-block LRS code [5]—falls into the direct primal Overbeck regime.
For ℓ ≥ 3, this leaves the mid-rate gap R ∈ [1/ℓ, 1 − 1/ℓ]. We now derive the exact algebraic theory
of shortening and puncturing across the entire rate interval (0, 1).
8


3.1

Algebraic Closure of Arbitrary Shortening and Fq -Independence

For any subset S ⊆ {1, . . . , n} of s = |S| coordinates, the shortened code CS ⊆ Fn−s
q m is the restriction
n−|P |

to S c of all codewords c ∈ C vanishing on S, and the punctured code C P ⊆ Fqm
coordinates in P .

deletes the

Theorem 3.1 (Algebraic Closure of Arbitrary Shortening and Fq -Linear Independence). Let
C = LRSa,β (n, k) ⊆ Fnqm and let S ⊆ {1, . . . , n} be any subset of s < k coordinates (arbitrarily
distributed across blocks), leaving residual block sizes n′ = (n′1 , . . . , n′ℓ ) with n′ = n − s and k ′ = k − s.
Then:
(1) dimFqm CS = k ′ = k − s, and there exists a unique monic skew polynomial MS ∈ Fqm [x; σ] of
exact degree s such that
CS =


eva,β̃ (h) : h ∈ Fqm [x; σ]<k′ ,

β̃r,j := MS (Dar )(βr,j )

((r, j) ∈
/ S).
n′

(r)

r
(2) For every surviving block r with n′r ≥ 1, the shifted evaluation tuple β̃ = (β̃r,j )(r,j)∈S
/ ∈ Fq m is
′
′
′
Fq -linearly independent; hence CS is itself an [n , k ] LRS code on the active blocks {r : nr > 0}
with the same anchors a.

(3) For every t ≥ 0, dimFqm Λt (CS ) ≤ Φper (n′ , k ′ , t; m) ≤ Φ(n′ , k ′ , t) ≤ Bdeg (ℓ, k ′ , t).
Proof. (1) Since C is MSRD, its dual C ⊥ is an [n, n − k] MSRD code with minimum sum-rank
distance dsr (C ⊥ ) = k + 1 [5]. Because Hamming weight bounds sum-rank weight from above,
dH (C ⊥ ) ≥ k + 1, so every s ≤ k columns of GLRS are Fqm -linearly independent. Hence the evaluation
map eva,β |S : Fqm [x; σ]<k → Fsqm is surjective, and its kernel VS := {f ∈ Fqm [x; σ]<k : ev(f )|S = 0}
has dimension k − s = k ′ .
Consider the full vanishing set IS := {f ∈ Fqm [x; σ] : ev(f )|S = 0}. Because skew multiplication
acts by operator composition, (g ·σ f )(Dar )(u) = g(Dar ) f (Dar )(u) for all g, f ∈ Fqm [x; σ], so
IS is a left ideal of the left Euclidean domain Fqm [x; σ]. Thus IS = Fqm [x; σ] ·σ MS for a unique
monic MS ∈ Fqm [x; σ]. Intersecting with Fqm [x; σ]<k gives VS = {h ·σ MS : deg h < k − deg MS },
so k − deg MS = dim VS = k − s, forcing deg MS = s and VS = {h ·σ MS : deg h < k ′ }. On every
remaining coordinate (r, j) ∈
/ S, (h ·σ MS )(Dar )(βr,j ) = h(Dar )(β̃r,j ).
P
(2) Fix any surviving block r and suppose (r,j)∈S
/ cj β̃r,j = 0 with cj ∈ Fq not all zero. By TheoP
(r)
i
rem 2.1(3), each Dar is Fq -linear, so MS (Dar ) is Fq -linear. Put v := (r,j)∈S
/ cj βr,j ∈ spanFq (β ).
Since the original block evaluation points β (r) are Fq -linearly independent, v ̸= 0 and v ∈
/ spanFq {βr,j :
(r, j) ∈ S ∩ Br }. Yet MS (Dar )(v) = 0, while MS already vanishes on the s-dimensional sum-rank
root space spanned by {βr′ ,j ′ : (r′ , j ′ ) ∈ S}. Adjoining v yields a sum-rank root space for the nonzero
degree-s skew polynomial MS of total Fq -dimension at least s + 1 > deg MS , contradicting the
skew-polynomial sum-rank root bound [5, Thm. 1] (equivalently, the MSRD distance of LRS codes
(r)
of dimension s + 1). Hence β̃ is Fq -linearly independent.
(3) Immediate from part (2) and Theorem 2.4(2).

3.2

Non-Periodic t = 1 Obstruction and Frobenius Periodicity Parity Dichotomy

Let n′1 := n′(1) be the largest residual block size of CS and δ := ℓr=2 n′(r) = n′ − n′1 the off-primary
coordinate count. Applying (4) at u = 0, t = 1 yields the single-step non-periodic collapse bound
P

dimFqm Λ1 (CS ) ≤ Φ(n′ , k ′ , 1) ≤ min(n′1 , k ′ + 1) + δ ≤ k ′ + 1 + δ.

(6)

Theorem 3.2 (Exact Non-Periodic t = 1 Pure-Shortening Obstruction; Lean T29–T31, T54). For
any residual block partition n′ with largest block n′1 = n′(1) , off-primary mass δ = n′ − n′1 , and
k ′ ≥ 1, the entire non-periodic Master Subset-Projection bound Φ(n′ , k ′ , 1) strictly separates CS from
a generic random [n′ , k ′ ] code (dim Λ1 = min(n′ , 2k ′ )) if and only if both
Φ(n′ , k ′ , 1) < min(n′ , 2k ′ ) ⇐⇒ min(n′1 , k ′ + 1) + δ < min(n′ , 2k ′ )
⇐⇒ δ + 1 < k ′ AND k ′ + 1 < n′1 .


9

(7)


Moreover, substituting δ = n − s − n′1 and k ′ = k − s cancels s identically from the first inequality:
δ + 1 < k ′ ⇐⇒ k > n − n′1 + 1,

k ′ + 1 < n′1 ⇐⇒ s > k − n′1 + 1.

Consequently, for any balanced ℓ-block LRS code (ℓn′1 ≤ ℓn1 = n), non-periodic t = 1 pure shortening
via Φ(n′ , k ′ , 1) forces
ℓk > (ℓ − 1)n + ℓ

⇐⇒

R=

k
1 1
>1− + .
n
ℓ n

In particular, in the sub-extension regime k ′ + 1 ≤ m (where σ m = id causes zero degree wrap-around,
so Φper (n′ , k ′ , 1; m) = Φ(n′ , k ′ , 1) by Theorem 3.4(1)), the periodic-and-projection bound Φper (·, 1; m)
cannot separate any balanced LRS code anywhere in [1/ℓ, 1 − 1/ℓ] (and whenever minr n′r ≥ k ′ + 1
with ℓ ≥ 2, Theorem 2.7 guarantees the exact equality dimFqm Λ1 (CS ) = 2k ′ ).
Proof. At t = 1, Bdeg (u, k ′ , 1) = 2k ′ for all u ≥ 2, so every u ≥ 2 term in (4) is ≥ 2k ′ ≥ min(n′ , 2k ′ );
at u = 1, Bdeg (1, k ′ , 1) = k ′ + 1 ≥ min(n′1 , k ′ + 1), so the u = 1 term is ≥ the u = 0 blockwise sum
Pℓ
Pℓ
′ ′
′
′
′
′
′
′
′
′
r=1 min(n(r) , k + 1). Thus Φ(n , k , 1) < min(n , 2k ) iff
r=1 min(n(r) , k + 1) < min(n , 2k ). If
n′1 ≤ k ′ + 1, every n′(r) ≤ n′1 ≤ k ′ + 1 and the sum equals n′ ≥ min(n′ , 2k ′ ); if n′(2) ≥ k ′ + 1, the sum
is ≥ 2(k ′ + 1) > 2k ′ ≥ min(n′ , 2k ′ ). Hence strict separation occurs iff k ′ + 1 < n′1 and all n′(r) < k ′ + 1
(r ≥ 2), in which case the sum equals k ′ + 1 + δ < min(n′ , 2k ′ ) ⇐⇒ δ + 1 < k ′ (Lean T30, T54).
Writing δ + 1 < k ′ as (n − s − n′1 ) + 1 < k − s and adding s yields n − n′1 + 1 < k; multiplying by
ℓ ≥ 1 and using ℓn′1 ≤ n gives ℓk > (ℓ − 1)n + ℓ (Lean T29).
Remark 3.3 (Necessity of the Non-Saturation Guard k ′ + 1 < n′1 ). Omitting the second guard
in (7) fails immediately: certificate C18 (F35 , ℓ = 2, balanced blocks (5, 5), [10, 9] shortened by s = 5
to [5, 4] with n′1 = 5, δ = 0) satisfies δ + 1 = 1 < 4 = k ′ , yet violates k ′ + 1 < n′1 (5 = 5), yielding
dim Λ1 (CS ) = 5 = min(5, 8) (zero defect; Lean T30, Figure 2(a)).
Crucially, Theorem 3.2 characterizes the non-periodic bound Φ(n′ , k ′ , 1) (exact when k ′ + 1 ≤ m).
When k ′ ≥ m + 1—which occurs automatically for full-length balanced codes (nr = m) at R > 1/ℓ—
Frobenius periodicity σ m = id folds degrees modulo m and produces a sharp parity dichotomy in
ℓ:
Theorem 3.4 (Frobenius Periodicity Wrap-Around and Exact t = 1 Parity Dichotomy; Lean T53).
Let C = LRSa,β (n, k) ⊆ Fnqm with m ≥ 2 and ℓ ≥ 1.
(1) Sub-extension invariance: Whenever k + t ≤ m, Bper (u, k, t; m) = Bdeg (u, k, t) for all u ≥ 0,
and Φper (n, k, t; m) = Φ(n, k, t).
(2) Exact t = 1 Parity Dichotomy for full-length balanced codes (nr = m, n = ℓm):
• Even-ℓ rigidity (ℓ = 2r): For every r ≥ 1, m ≥ 2, and 1 ≤ k ≤ 2rm,
Bper (2r, k, 1; m) = min(2rm, 2k)

(zero periodic t = 1 defect everywhere).

In particular, for ℓ = 2 at R = 1/2 ([2m, m]), every shortening s ≥ 1 enters k ′ = m − s ≤
m − 1, so by Theorems 3.2 and 3.4(1) neither unshortened wrap-around nor any t = 1
shortening produces a Φper -defect (certified at s = 0 in C24 and across single-block and
balanced drop patterns for s ∈ {1, . . . , 7} in pytest).
• Odd-ℓ automatic mid-rate collapse (ℓ = 2r + 1, r ≥ 1): For every r ≥ 1 and m ≥ 2, write
k = νm + d (ν = ⌊k/m⌋, 0 ≤ d < m). Then Bper (2r + 1, k, 1; m) < min(ℓm, 2k) holds if and
only if ν = r and 2 ≤ d ≤ m − 2, in which case Frobenius wrap-around forces immediate
t = 1, s = 0 separation without shortening:
dimFqm Λ1 (C) ≤ Bper (2r + 1, k, 1; m) = rm + k + 1 < min(ℓm, 2k),
with guaranteed defect ∆1 ≥ min(d − 1, m − 1 − d) ≥ 1 strictly inside the mid-rate strip
[1/ℓ, 1 − 1/ℓ] for every m ≥ 4. (At r = 0, ℓ = 1 is the classical Gabidulin case where
[1/ℓ, 1 − 1/ℓ] is empty and Bper (1, d, 1; m) = d + 1 is non-periodic.)
10


(3) Higher-shift and unbalanced wrap-around: Even-ℓ rigidity is strictly a t = 1 phenomenon: at
t = 2 < ℓ = 4 (e.g. C23: F56 , (6, 6, 6, 6), [24, 9] gives dim Λ1 = 18 = 2k yet dim Λ2 = 23 < 24)
and under unbalanced shortening with k ′ > m (e.g. C23: F55 , (5, 5, 5, 5), [20, 12] shortened s = 4
on block 4 to (5, 5, 5, 1), [16, 8] gives dim Λ1 = 15 = Φper < 16), Φper captures exact periodic
collapse.
Proof. (1) When k + t ≤ m, each j ∈ {0, . . . , k + t − 1} reduces to a distinct residue j mod m = j, so
P
min(u, cj (k, t)) =
Cρ (k, t; m) = cρ (k, t) for ρ < k + t and 0 otherwise; hence Bper (u, k, t; m) = k+t−1
j=0
Bdeg (u, k, t) by Theorem 2.4(1).
(2) At t = 1, cj (k, 1) = 10≤j<k + 11≤j≤k for 0 ≤ j ≤ k. Writing k = νm + d (ν = ⌊k/m⌋,
0 ≤ d < m) and folding modulo m: if d = 0, every residue ρ ∈ {0, . . . , m − 1} has Cρ (k, 1; m) = 2ν,
giving Bper (ℓ, νm, 1; m) = m min(ℓ, 2ν) = min(ℓm, 2k) (zero defect). If 1 ≤ d ≤ m − 1, direct
counting gives C0 = Cd = 2ν + 1, Cρ = 2ν + 2 for the d − 1 residues 1 ≤ ρ ≤ d − 1, and Cρ = 2ν for
the m − 1 − d residues d < ρ < m. Thus:
• If ℓ ≤ 2ν, every Cρ ≥ ℓ, so Bper = ℓm = min(ℓm, 2k) (zero defect).
• If ℓ ≥ 2ν + 2, every Cρ ≤ ℓ, so Bper =

ρ Cρ = 2k = min(ℓm, 2k) (zero defect).

P

• Therefore Bper (ℓ, k, 1; m) < min(ℓm, 2k) is possible only when ℓ = 2ν + 1 is odd (so ν = r). In
that case, min(2r + 1, Cρ ) equals 2r + 1 on the d + 1 residues 0 ≤ ρ ≤ d and 2r on the remaining
m − 1 − d residues, yielding
Bper (2r + 1, rm + d, 1; m) = (d + 1)(2r + 1) + (m − 1 − d)(2r) = 2rm + d + 1 = rm + k + 1,
and min((2r + 1)m, 2(rm + d)) − (2rm + d + 1) = min(m − 1 − d, d − 1), which is strictly positive
iff 2 ≤ d ≤ m − 2 (Lean T53).
(3) Directly certified over F56 and F55 in C23.
Theorem 3.4 completely clarifies the behavior of full-length vs. sub-extension mid-rate codes:
the full-length odd-ℓ codes C20 (F58 , (8, 8, 8), [24, 12], r = 1, d = 4) and C21 (F56 , (6, 6, 6), [18, 9],
r = 1, d = 3) already separate at t = 1, s = 0 without shortening via Frobenius wrap-around
(dim Λ1 = 21 < 24, defect 3, and dim Λ1 = 16 < 18, defect 2; verified in C23). By contrast, both
the even-ℓ full-length R = 1/2 witness C24 (F58 , (8, 8), [16, 8]) and the sub-extension odd-ℓ R = 1/2
witness C27 (F514 , m = 14 = k + 2, identical (8, 8, 8), [24, 12] parameters!) saturate completely
at dim Λ1 = n unshortened and resist every tested t = 1 shortening (∆1 = 0), demonstrating the
genuine need for the multi-step mid-rate distinguishers below.

3.3

Breakthrough: Complete Partition-Blind Mid-Rate Elimination via Arbitrary Shortening + Λℓ

To bridge the genuine mid-rate gap (for sub-extension codes k + 1 ≤ m, even-ℓ codes, and odd-ℓ
boundary dimensions d ∈ {0, 1, m − 1}) with zero knowledge of the block partition, Theorem 3.1
reveals a clean mechanism: shorten any s coordinates and apply the ℓ-step shift Λℓ (CS ) rather than
Λ1 (CS ).
Theorem 3.5 (Complete Partition-Blind Mid-Rate Coverage; Lean T32–T33, T55). Let C =
LRSa,β (n, k) ⊆ Fnqm be any [n, k] ℓ-block LRS code with arbitrary (even unknown) block partition n.
(1) Primal partition-blind shortening (T32, T55): Whenever ℓ + 1 ≤ k ≤ n − (ℓ2 + ℓ), shortening
any subset S ⊆ {1, . . . , n} of s := k − ℓ − 1 coordinates yields an [n′ , k ′ ] = [n − k + ℓ + 1, ℓ + 1]
code satisfying
dimFqm Λℓ (CS ) ≤ Bdeg (ℓ, ℓ + 1, ℓ) = ℓ2 + 2ℓ < min n′ , (ℓ + 1)2 ,


strictly distinguishing C from a random code with zero knowledge of the block partition. (More
generally, for ℓ ≥ 2, any s ≥ 0 satisfying ℓ(k+1)−n
< s ≤ k − ℓ − 1 achieves Bdeg (ℓ, k ′ , ℓ) =
ℓ−1

ℓ(k ′ + 1) < min(n′ , (ℓ + 1)k ′ ) with guaranteed strict defect min n′ − ℓ(k ′ + 1), k ′ − ℓ > 0 at t = ℓ;
Lean T55.)
11


(2) Dual partition-blind shortening (primal puncturing + dual Λℓ ): Applying part (1) to the
[n, n − k] LRS dual code C ⊥ strictly distinguishes C with zero partition knowledge whenever
ℓ2 + ℓ ≤ k ≤ n − (ℓ + 1).
(3) Complete asymptotic elimination of the mid-rate gap (T33): Whenever
n ≥ nmin (ℓ) := 2ℓ2 + 2ℓ − 1,

(8)

the primal interval [ℓ + 1, n − ℓ2 − ℓ] and dual interval [ℓ2 + ℓ, n − ℓ − 1] overlap, covering every
single dimension ℓ + 1 ≤ k ≤ n − ℓ − 1 without knowing the block partition (leaving only the
extreme dimensions k ≤ ℓ and k ≥ n − ℓ where Bdeg defect vanishes identically).
(4) Exact residual finite-length blind zone: When n < 2ℓ2 + 2ℓ − 1, dimensions k in the finite-length
strip n − ℓ2 − ℓ < k < ℓ2 + ℓ (e.g. C09: ℓ = 3, n = 15 < 23, k = 4) cannot be reached by
partition-blind Λℓ -shortening alone.
Proof. (1) By Theorem 3.1(3) with s = k−ℓ−1 ≥ 0, dim Λℓ (CS ) ≤ Bdeg (ℓ, k ′ , ℓ) = ℓ(k ′ +1) = ℓ(ℓ+2) =
ℓ2 + 2ℓ, whereas random expectation is min(n′ , (ℓ + 1)k ′ ) = min(n − k + ℓ + 1, ℓ2 + 2ℓ + 1). Clearly
ℓ2 +2ℓ < ℓ2 +2ℓ+1, and k ≤ n−ℓ2 −ℓ rearranges identically to ℓ2 +2ℓ < n−k +ℓ+1 = n′ . For general
s ≥ 0 with ℓ ≥ 2, ℓ(k ′ + 1) = ℓ(k − s + 1) < n − s iff ℓ(k + 1) − n < (ℓ − 1)s, while ℓ(k ′ + 1) < (ℓ + 1)k ′
iff k ′ > ℓ ⇐⇒ s ≤ k − ℓ − 1, yielding guaranteed defect min(n′ , (ℓ + 1)k ′ ) − ℓ(k ′ + 1) =
min(n′ − ℓ(k ′ + 1), k ′ − ℓ) > 0 (Lean T55). (2) Immediate by replacing k with n − k in C ⊥ . (3) The
two integer intervals [ℓ + 1, n − ℓ2 − ℓ] and [ℓ2 + ℓ, n − ℓ − 1] cover all integers in [ℓ + 1, n − ℓ − 1]
iff (n − ℓ2 − ℓ) + 1 ≥ ℓ2 + ℓ, i.e. n ≥ 2ℓ2 + 2ℓ − 1. (4) Conversely, for n < 2ℓ2 + 2ℓ − 1, any k with
n − ℓ2 − ℓ < k < ℓ2 + ℓ fails both conditions.
Exact finite-field certificates confirm Theorem 3.5 across both sub-extension and full-length
settings: C19 (F56 , (6, 6, 6), [18, 6] at R = 1/3, d = 0 so unshortened dim Λ1 = 12 = 2k, shortened
on mixed blocks {0, 7} to [16, 4]: Λ0..3 = [4, 8, 12, 15] vs. [4, 8, 12, 16]), C24 (F58 , even ℓ = 2, (8, 8),
[16, 8] at R = 1/2, zero unshortened defect and zero t = 1 defect across tested single-block and
balanced shortenings for s ∈ {1, . . . , 7}, mixed-shortened s = 5 → [11, 3]: Λ0..2 = [3, 6, 8] vs. [3, 6, 9]),
and C27 (F514 , m = 14 = k + 2, (8, 8, 8), [24, 12] at R = 1/2, zero unshortened defect at t = 0..3
and zero t = 1 defect across tested single-block shortenings for s ∈ {1, . . . , 8}, mixed-shortened
s = 8 → [16, 4]: Λ0..3 = [4, 8, 12, 15] vs. [4, 8, 12, 16]). Certificate C20 (F58 , (8, 8, 8), [24, 12]) likewise
achieves Λ0..3 = [4, 8, 12, 15] after s = 8 shortening into the sub-extension regime k ′ = 4 < m = 8,
while unshortened C20 already collapses at t = 1 (dim Λ1 = 21 < 24) by Theorem 3.4(2) (Figures 2(b)
and 3(b)).

3.4

Block-Aligned Multi-Step Shortening and All-Rate Shorten-and-Puncture

When the block partition (B1 , . . . , Bℓ ) is known (which is public in standard sum-rank McEliece
Q
instantiations where P ∈ ℓr=1 GLnr (Fq ) preserves blocks), we can both (a) reduce the required shift
order strictly below ℓ, and (b) resolve the entire finite-length blind zone n < 2ℓ2 + 2ℓ − 1, including
C09 ([15, 4] over F55 ).
Theorem 3.6 (Block-Aligned Multi-Step Shortening and All-Rate Shorten-and-Puncture; Lean
T34–T38). Let C = LRSa,β (n, k) ⊆ Fnqm be an ℓ-block LRS code with known block partition (B1 , . . . , Bℓ )
Q
(invariant under any blockwise P ∈ ℓr=1 GLnr (Fq )).
(1) Block-aligned multi-step pure shortening (T34–T35): Suppose blocks are balanced (nr = b,
n = ℓb). Fix u ∈ {1, . . . , ℓ − 1} and d ≥ 0 with t := u + d ≤ ℓ. Whenever
(ℓ − t)b + d2 + (u + 2)d + u < k ≤ (ℓ − u + 1)b − d − 2

and

b ≤ k + d + 2,

shortening s := k + d + 2 − b ∈ [0, (ℓ − u)b] coordinates strictly from the ℓ − u off-primary
blocks

yields dim Λt (CS ) ≤ Bdeg (u, k − s, t) + (ℓ − u)b − s < min n − s, (t + 1)(k − s) . In particular,

1
at d = 0 (t = u < ℓ), u = 1, . . . , ℓ − 1 tile the sub-intervals 1 − uℓ + nu , 1 − u−1
ℓ − n at shift
order t = u < ℓ, while d ≥ 1 bridges the rate boundaries R = j/ℓ for b > d2 + (u + 2)d + u + 1.
12


(2) All-rate shorten-and-puncture block isolation (T36–T37): For arbitrary block sizes with largest
block n1 ≥ 4 and every dimension 2 ≤ k ≤ n − 2 (covering all of (0, 1), including the finite-length
blind zone n < 2ℓ2 + 2ℓ − 1), set s := max(0, k − n1 + 2) and p := (n − n1 ) − s. Shortening s
S
coordinates inside Boff := ℓr=2 Br and puncturing the remaining p coordinates of Boff yields a
single-block [n1 , k ′ ] LRS code CS |B1 of exact dimension k ′ = k − s ∈ [2, n1 − 2] satisfying
dimFqm Λ1 (CS |B1 ) = k ′ + 1 < min(n1 , 2k ′ ),

∆1 = min(n1 − k ′ − 1, k ′ − 1) ≥ 1.

Proof. (1) Set k ′ = k − s = b − d − 2 and δu′ = (ℓ − u)b − s. From the hypothesis, (d + 1)(d + u + 2) =
d2 + (u + 2)d + u + d + 2 < (d + 1)b, so b > d + u + 2, giving k ′ > u and 0 ≤ s ≤ (ℓ − u)b. By
Theorems 3.1(3) and 2.4(2),
dim Λt (CS ) ≤ Bdeg (u, k ′ , t) + δu′ = u(k ′ + d + 1) + δu′ = u(b − 1) + δu′ .
Non-saturation holds immediately since u(b − 1) + δu′ < ub + δu′ = n − s, while strict defect
u(b − 1) + δu′ < (u + d + 1)(b − d − 2) rearranges identically to k > (ℓ − t)b + d2 + (u + 2)d + u
(verified completely in Lean T34–T35).
(2) From n1 ≥ 4 and 2 ≤ k ≤ n − 2, one verifies directly (Lean T36) that 0 ≤ s ≤ n − n1 , s ≤ k − 2,
2 ≤ k ′ ≤ n1 − 2, and p = n − n1 − s ≤ n − k − 2 < dsr (C) = n − k + 1. By Theorem 3.1(1)–(2),
(1)
CS is an [n − s, k ′ ] LRS code with Fq -independent shifted evaluation points β̃ on B1 . Because
dsr (CS ) ≥ dsr (C) = n − k + 1 > p, puncturing the p remaining coordinates of Boff is injective on
CS , so CS |B1 is a genuine single-block [n1 , k ′ ] LRS code (exact dimension k ′ ). By Remark 2.3 and
Theorem 2.7 (since n1 ≥ k ′ + 2 > k ′ + 1), dim Λ1 (CS |B1 ) = k ′ + 1 < min(n1 , 2k ′ ).
Certificates C21 (F56 , ℓ = 3, (6, 6, 6), [18, 9] at R = 1/2; while unshortened C21 already exhibits
odd-ℓ wrap-around at t = 1, block-3 shortening s = 5 → [13, 4] enters the sub-extension regime
k ′ = 4 < m = 6 and confirms aligned t = 2 < ℓ = 3 separation with dim Λ2 = 11 < 12) and C22
(resolving C09 [15, 4] over F55 via both u = 1 [5, 3] with dim Λ1 = 4 < 5 and u = 2 [10, 3] with
dim Λ2 = 8 < 9) confirm Theorem 3.6 over exact finite fields (Figure 2(b)).

3.5

Constructive Polynomial-Time Kernel-Ratio Structure Recovery

While full recovery under arbitrary GLn (Fq ) column mixing is due to [1], in the column-permuted
setting Gpub = SGLRS Pπ (unknown row scrambler S ∈ GLk (Fqm ) and arbitrary coordinate permutation Pπ ) our exact-onset theory immediately yields a self-contained, exact polynomial-time
structure-recovery algorithm, implemented and certified in src/verify_lrs_overbeck_exact.py
(C25–C26).
Theorem 3.7 (Constructive Kernel-Ratio Structure Recovery for Column-Permuted Public Keys).
Let C = LRSa,β (n, k) ⊆ Fnqm satisfy ℓ ≥ 2, minr nr ≥ k + ℓ, and k > ℓ, and let Gpub = SGLRS Pπ ∈
Fk×n
q m for arbitrary S ∈ GLk (Fq m ) and coordinate permutation Pπ . Suppose the unique (up to scaling)
nonzero vector w = (w0 , . . . , wℓ ) ∈ kerR W (a; {0, . . . , ℓ}) satisfies the generic non-vanishing condition
w1 ̸= 0 (equivalently det W (a; {0, 2, . . . , ℓ}) ̸= 0; for ℓ = 2, N2 (a1 ) ̸= N2 (a2 ), excluding degenerate
pairs such as a = (1, −1) in odd characteristic where w1 = 0). Then the following four polynomialtime Fqm -linear-algebra steps recover an exact equivalent LRS representation (ℓ, {I1 , . . . , Iℓ }, ã, β̃)
directly from Gpub :
(1) Block count: ℓ is the smallest integer t ≥ 1 with dim Λt (Gpub ) < (t + 1)k.
(2) Block partition and normalized anchors: For every u = (u(0) , . . . , u(ℓ) ) ∈ kerL Λℓ (Gpub ) with
[s]
blockwise projections x(s) := u(s) Gpub ∈ Fnqm , every public coordinate p belonging to secret block
(0)

(1)

(0)

r with xp =
̸ 0 satisfies the constant ratio xp /xp = (w1 /w0 )a−1
=: µr . Since a1 , . . . , aℓ
r
are pairwise distinct and w1 ̸= 0, the ℓ distinct ratio classes recover the exact unordered block
−1
partition {I1 , . . . , Iℓ } and normalized anchors ãr := µ1 µ−1
r = ar a1 (ã1 = 1).
13


(3) Per-block Gabidulin evaluation points: On each block Ir , C|Ir = Gab(β (r) , k) (Remark 2.3) with
T
[s] = span
k−1 (β (r) )} is 1-dimensional; applying σ −(k−1) yields
nr ≥ k + 2, so k−1
Fqm {σ
s=0 (C|Ir )
β̂

(r)

= δr−1 β (r) up to one unknown nonzero scalar δr ∈ F×
q m per block.
(n−k)×n

(4) Inter-block scalar alignment: Given a parity-check matrix Hpub ∈ Fqm
of Gpub , let
v(δ1 , . . . , δℓ ) ∈ Fnqm denote the vector placed in public coordinate order with restriction v|Ir :=
(r)

δr β̂ (1 ≤ r ≤ ℓ). The resulting (n − k) × ℓ homogeneous linear system Hpub v(δ1 , . . . , δℓ )T = 0
has 1-dimensional kernel (by minr nr ≥ k + 2 and Moore injectivity), recovering (δ1 , . . . , δℓ ) up
to a single global scalar and reconstructing Grec (placed back into public coordinate order) with
rowspace(Grec ) = rowspace(Gpub ).
Proof. Step (1) follows from Theorems
2.4(3) and 2.7. For Step (2), by Theorem 2.7 and (2),

L
col
W
Λℓ (C) = Ψ k+ℓ−1
(a;
S
(k,
ℓ))
with
Ψ injective. For j ∈
/ {ℓ, . . . , k − 1}, |Sj | ≤ ℓ, so W (a; Sj )
j
j=0
has full column rank; for each j ∈ {ℓ, . . . , k − 1}, W (a; {0, . . . , ℓ}) has rank ℓ and 1-dimensional right
kernel spanned by w = (w0 , . . . , wℓ ) with w0 ̸= 0 (since W (a; {1, . . . , ℓ}) has rank ℓ by Lemma 2.6(3)).
By Cramer’s rule, w1 ̸= 0 holds iff det W (a; {0, 2, . . . , ℓ}) ̸= 0. Every left-kernel vector of Λℓ (Gpub )
P
Pℓ
(0) = w vP and x(1) =
corresponds to a linear combination k−1
0
π
s=0 ws Gj Ds Pπ = 0, giving x
j=ℓ γj
(0)

−1 on block r, whenever x
w1 vD1 Pπ for v = k−1
p ̸= 0 (which
j=ℓ γj Gj ∈ C. Since (D1 )(r,i) = ar
holds for at least one basis vector u at every coordinate p because Gℓ , . . . , Gk−1 include a nonzero
(1)
(0)
entry at every coordinate, as βr,i =
̸ 0), we get xp /xp = (w1 /w0 )a−1
r = µr . Pairwise distinct full
−1
norms imply pairwise distinct ar , hence pairwise distinct µr since w1 ̸= 0, and µ1 µ−1
r = ar a1 = ãr .
Step (3) follows from Remark 2.3 and the classical Gabidulin intersection identity for nr ≥ k + 1.
For Step (4), since G0 Pπ = v(δ1 , . . . , δℓ ) ∈ CPπ , (δ1 , . . . , δℓ ) lies in the right kernel of Malign (whose

P

(r)

r-th column is Hpub |Ir (β̂ )T ); conversely, any vector (γ1 , . . . , γℓ ) ∈ kerR Malign defines a codeword
c = v(γ1 , . . . , γℓ ) ∈ CPπ whose restriction to each block Ir is a scalar multiple of β (r) . Because
P
cPπ−1 = k−1
i=0 fi Gi and Ψ is injective on j ∈ {0, . . . , k − 1} (minr nr ≥ k + ℓ > k), the linearized
P
(r)
qi
−1
polynomial k−1
i=0 fi Ni (ar )X − (γr δr )X vanishes on spanFq (β ), forcing f1 = · · · = fk−1 = 0
and γr = f0 δr for all r. Thus dim kerR Malign = 1, and Remark 2.3 guarantees rowspace(Grec ) =
rowspace(Gpub ).
Certificates C25 (F35 , ℓ = 2, (5, 5), [10, 3], interleaved permutation) and C26 (F57 , ℓ = 3,
(7, 7, 7), [21, 4], 3-way interleaved permutation) execute Theorem 3.7 end-to-end strictly from Gpub ,
recovering the exact block partition, normalized anchors, aligned evaluation points, and verified
subspace equality, while pytest confirms explicit rejection of the degenerate w1 = 0 anchor pair
a = (1, −1) over F37 .

4

Standalone Lean 4.36.0 Formalization, Zero-Float Certificates,
and Trust Boundary

4.1

Zero-Import Lean 4.36.0 Formalization (55 Theorems, 0 Classical.choice)

The standalone zero-import Lean 4.36.0 file lean/LRSOverbeckCert.lean (3153 lines, compiled with
lean -DwarningAsError=true, zero sorry, zero Classical.choice, zero Lean.ofReduceBool)
formalizes 55 theorems across seven mathematical modules, summarized with verbatim axiom
footprints (archived in data/lean_axioms_audit.txt) in Table 1. In particular:
• Modules 1–2 (T01–T16): Universal algebraic theorems over abstract CommRingEndo and
FieldEndo structures—not specialized to Z—culminating in the complete constructive proof of
the Lam–Leroy conjugacy-class root bound (T15) and unconditional full column rank of the
skew-Vandermonde matrix (T16).
• Modules 3–4 (T17–T38): Complete inductive proof of the piecewise counting identity
P
j min(u, cj ) = Bdeg (u, k, t) (T17–T18), Master Subset-Projection dominance (T24–T25),
14


(a) High-Rate t = 1 Collapse (C10--C14) & Guard Fail (C18)
0

Δ1 = 1

6
4

0

17.5

Random min(n , (t + 1)k )
Certified dim Λt
0

Δ=1

Δ=1

0

15.0
Δ1 = 1

Δ1 = 1

Δ1 = 1
Δ1 = 0

Δ1 = 1

Distinguishing dim Λt

Single-step dim Λ1(S)

8

(b) Certified Mid-Rate & C09 Resolution (C19, C21--C27)

Random min(n , 2k )
Certified dim Λ1(S)

2

Δ=1

12.5
10.0

Δ=1

Δ=1

7.5
5.0

Δ=1

2.5
0

0.0

lind)3
ven ℓ)2 7 (Sub-ex=t)3 1 (Aligne=d)2
C191(B
t=
C24 (E
1/2, t = C2R = 1/2, t C2R = 1/2, t
= /3,
R=

rd)
C10]
C11]
C12]
C13]
C14]
8 (gua ]
→ [6, 3 0, 7] → [5, 2 2, 8] → [8, 4 2, 8] → [7, 3 5, 12] → [6, 3 C01, 9] → [5, 4
[10, 7]
[1
[1
[1
[1
[1

R

(C09)
C22=a1, t = 1
u

(C09)
C22=b2, t = 2
u

Figure 2: Exact finite-field shortening and mid-rate certificates. (a) High-rate single-step (t = 1)
collapse across C10–C14 (including C13, F36 s = 5, matching Table 2 1:1) contrasted with the
non-saturation counterexample C18 ([10, 9] → [5, 4], δ + 1 < k ′ holds yet k ′ + 1 = n′1 forces ∆1 = 0).
(b) Mid-rate and finite-length resolutions: partition-blind mixed shortening on C19 (R = 1/3, t = 3),
even-ℓ parity-rigid C24 (R = 1/2, t = 2), and sub-extension C27 (F514 , R = 1/2, t = 3); block-aligned
C21 (t = 2); and C22a/b resolving C09 [15, 4].
the non-periodic t = 1 mid-rate obstruction (T29–T30), partition-blind mid-rate coverage (T32–T33), multi-step aligned shortening (T34–T35), and all-rate shorten-and-puncture
(T36–T37).
• Modules 5–6 (T39–T50): A universal matrix-rank certification framework over any CommRingEndo:
proving that a factorization M = AB bounds rowspace span by d (T39–T40), that scrambling
preserves factorizations (T41), that an invertible d × d minor MR,C U = Id implies linear
independence of those d rows (T42), and that Frobenius commutes with base-field isometries
σ(M P ) = σ(M )P (T43). Module 6 instantiates standalone constructive quotient structures
F35 , F55 , F26 , F54 (with arbitrary-t recursive iterFrobMat/frobStack) and certifies directly in
Lean’s kernel by rfl (zero native_decide) exact matrix factorizations and minor inverses for five
key LRS instances (T46–T50): unbalanced early onset (rank Λ1 = 5 < 6 on (5, 1), k = 3), balanced
C04 full generic rank at t = 1 (rank Λ1 = 6) and exact onset at t = 2 (rank Λ2 = 8 < 9), shortening
collapse C10 (rank Λ1 = 5 < 6), and C09 shorten-and-puncture C22a (rank Λ1 = 4 < 5).
• Module 7 (T51–T55): Mechanizes single-block Gabidulin row-rescaling over arbitrary FieldEndo
(T51), the corrected strict t = ℓ onset defect min(n − ℓ(k + 1), k − ℓ) > 0 for ℓ ≥ 2 plus both
boundary witnesses (T52), the full sub-extension invariance and Frobenius periodicity t = 1
parity dichotomy for all even and odd ℓ (T53), the exact if-and-only-if characterization of
Φ(n′ , k ′ , 1) < min(n′ , 2k ′ ) (T54), and the corrected general-s partition-blind defect formula (T55).

4.2

Exact Zero-Float Certificate Suite (C01–C27) and Archived Artifact Digests

Table 2 lists all 27 exact Fpm certificates produced by the pure-integer verifier src/verify_lrs_
overbeck_exact.py (AST=(0,0,0), audited by 27/27 tests in tests/test_lrs_overbeck_exact.
py) across F26 , F35 , F36 , F38 , F54 , F55 , F56 , F57 , F58 , and F514 , together with their archived SHA-256
prefixes and matching Lean 4 theorems.
Reproducibility and Archived SHA-256 Digests. All source code, formal proofs, axiom audits,
and JSON certificates are archived directly inside this AIRR v2 record under MIT (manuscript
under CC-BY-4.0):

15


(a) Asymptotic Rate Coverage (n ≥ 2ℓ 2 + 2ℓ − 1)
=5

[1/5, 4/5]

ℓ

=4

[1/4, 3/4]

ℓ

=3

[1/3, 2/3]

ℓ

=2
0.0

0.2

0.4

1.0

Code rate R = k/n

ℓ

0.6

Asymptotic code rate R = k/n

0.8

1.0

(b) Finite-Length Threshold for ℓ = 3 (Thm. 3.5 vs. Thm. 3.6)
nmin

0.8

= 2ℓ 2 + 2ℓ − 1 = 23

0.6

C27/C20 [24,12]
(R = 1/2, blind!)

0.4
0.2
0.0

C09 [15,4]
(C22 resolves)

10

15

C19 [18,6]

20

25

Code length n

30

35

Primal Blind Shortening (4 ≤ k ≤ n − 12, Thm. 3.5)
Dual Blind Shortening (12 ≤ k ≤ n − 4, Thm. 3.5)
Finite-length blind gap (n < 23): Thm. 3.6(2)

Direct Primal Overbeck (R < 1/ℓ, blind)
Direct Dual & Non-Periodic t = 1 Shortening (R > 1 − 1/ℓ, Thm. 3.2)
Mid-Rate [1/ℓ, 1 − 1/ℓ]: Partition-Blind Thm. 3.5 (+ Odd-ℓ Thm. 3.4)

Figure 3: Theorem-matched rate-regime phase diagram for balanced ℓ-block LRS codes. (a)
Asymptotic coverage (n ≥ 2ℓ2 + 2ℓ − 1): Direct Primal Overbeck (R < 1/ℓ), Direct Dual Overbeck
and Non-Periodic t = 1 Pure Shortening (R > 1 − 1/ℓ, Theorem 3.2), and Partition-Blind Shortening
+ Λℓ (Theorem 3.5), closing the entire mid-rate interval [1/ℓ, 1 − 1/ℓ] without block-partition
knowledge (complemented by odd-ℓ full-length periodic collapse in Theorem 3.4). (b) Exact finitelength transition at nmin (3) = 23 showing C19 and C27/C20 inside the partition-blind region and
C09 (n = 15) inside the finite-length gap resolved by Theorem 3.6(2) (C22).
• lean/LRSOverbeckCert.lean (55 theorems, 3153 lines, Lean 4.36.0 -DwarningAsError=true):
SHA-256: b70511c14f52dbe9f77a0f7bed2af679db53ad848429017b25ee77da9bce87ab
• data/lean_axioms_audit.txt (verbatim #print axioms for T01–T55):
SHA-256: c0ba5125a18430106c3c20b8bc82f3692f9c197736fc2e442c61b41770e677b4
• src/verify_lrs_overbeck_exact.py (exact Fpm engine, AST=(0,0,0)):
SHA-256: 137ae00a32899a14dc91c49f73ce7c7542db71407876ef3c35bdae0a433e5ff7
• tests/test_lrs_overbeck_exact.py (27/27 pytest passing, AST=(0,0,0)):
SHA-256: 6e4b392c5a86257cb963cf7cf5df516cf7901ca104c1bbd90d68be4ea64e7096
• data/verification_report.json (master ledger indexing all 27 certificates C01–C27):
SHA-256: 7ad0f463be41bf9458c976fdb031dde0fea88659b8f0703a694302060ee9a98d
AI Assistance Disclosure. Authored by Lluis Eriksson with AI-assisted mathematical drafting,
standalone Lean 4.36.0 proof engineering, zero-float finite-field verification, and vector figure generation via Google Antigravity; every formal theorem and computational certificate is independently
checked by the Lean 4.36.0 kernel and the zero-float pytest suite.

References
[1] Valentina Astore, Martino Borello, and Alain Couvreur. Full structure recovery of linearized
Reed–Solomon codes. arXiv:2611.34835v1 [math.CO / cs.IT / cs.CR], 2026.
[2] Ernst M. Gabidulin. Theory of codes with maximum rank distance. Problems of Information
Transmission, 21(1):1–12, 1985.
[3] Felicitas Hörmann, Hannes Bartz, and Anna-Lena Horlemann. Distinguishing and recovering
generalized linearized Reed–Solomon codes. In Code-Based Cryptography (CBCrypto 2022),
Lecture Notes in Computer Science. Springer, 2023. Preprint arXiv:2304.00627 [cs.IT / cs.CR].
[4] Tsit Yuen Lam and André Leroy. Vandermonde and Wronskian matrices over division rings.
Journal of Algebra, 119(2):308–336, 1988.

16


Table 1: Exact Verification and Trust Boundary for LRS-STRUCT-RECOV-CERT-2.0 (55 Lean 4.36.0
theorems; 0 sorry, 0 Classical.choice, 0 Lean.ofReduceBool).
Verification Layer

Scope Covered

Axioms / Audit Status

Lean 4.36.0 Modules 1–2
(T01–T16)

Abstract CommRingEndo cocycle, Dai

3 [propext], 13 [propext,
Quot.sound]; 0 Classical.choice

intertwining, Hilbert-90 gauge; FieldEndo
Lam–Leroy root bound & skew-Vandermonde
full rank P
Lean 4.36.0 Modules 3–4 Inductive
min(u, cj ) = Bdeg ; Master Φ
j
(T17–T38)
dominance; t = 1 obstruction; partition-blind,
multi-step & shorten-puncture theorems
Lean 4.36.0 Modules 5–6 Universal matrix rank factorization (M = AB),
(T39–T50)
minor-inverse independence (MRC U = Id ),
σ(M P ) = σ(M )P ; 5 kernel-checked LRS rank
certificates in standalone F35 , F55 structs
(ring/irreducibility & C10/C22a matrix
derivation checked in Python, not bridged into
CommRingEndo in Lean)
Lean 4.36.0 Module 7
Single-block Gabidulin rescaling (FieldEndo);
(T51–T55)
corrected strict onset defect (ℓ ≥ 2); full t = 1
Frobenius periodicity parity dichotomy; exact
Φ(·, 1) iff; general-s defect
Zero-float Python Engine Exact Fpm = Fp [x]/(f ) arithmetic, Rabin
(C01–C27, 27 pytest)
irreducibility checks [7], exact RREF ranks,
Φper checks, parity dichotomy, end-to-end
structure recovery (C25–C26) & w1 = 0 guard,
scrambling invariance
Prose Proofs
Abstract finite-field Moore injectivity
(Sections 2–3)
(minr nr ≥ k + t) in Thm. 2.7; left-ideal
shortening & Fq -independence in Thm. 3.1;
kernel-ratio recovery in Thm. 3.7
Imported Literature
Full arbitrary-GLn (Fq ) column-isometry
parameter-recovery algorithms [3, 1]; MSRD
duality of LRS codes [5]

1 zero-axiom (T37), 21 [propext,
Quot.sound]; 0 Classical.choice
2 zero-axiom (T44–T45), 7
[propext], 3 [propext,
Quot.sound]; 0 ofReduceBool

5 [propext, Quot.sound]; 0
Classical.choice

AST=(0,0,0) (0 floats, 0 / or **, 0
numeric libs); 27/27 pytest pass

Self-contained prose proofs
citing [5, 4]

Explicitly imported; not re-proved in
Lean

[5] Umberto Martínez-Peñas. Skew and linearized Reed–Solomon codes and maximum sum rank
distance codes over any division ring. Journal of Algebra, 504:587–612, 2018.
[6] Raphael Overbeck. Structural attacks for public key cryptosystems based on Gabidulin codes.
Journal of Cryptology, 21(2):280–301, 2008.
[7] Michael O. Rabin. Probabilistic algorithms in finite fields. SIAM Journal on Computing,
9(2):273–280, 1980.

17


Table 2: Complete ledger of all 27 exact zero-float finite-field certificates (C01–C27) archived in
data/certs/, with SHA-256 prefixes and matching Lean 4.36.0 theorems. Every code profile is
verified invariant under Gpub = SGLRS P .
ID Field / Parameters

Certified Exact Output (Zero Float)

SHA-256 (12) Lean Ref.

Λ0..3 = [2, 3, 4, 5] vs. [2, 4, 6, 6]; defects [0, 1, 2, 1]
Λ0..3 = [3, 4, 5, 6] vs. [3, 6, 6, 6]; defects [0, 2, 1, 0]
Λ0..2 = [3, 4, 5] vs. [3, 6, 6]; defects [0, 2, 1]
Λ0..2 = [3, 6, 8] vs. [3, 6, 9]; exact onset t = 2
(∆2 = 1)
Λ0..3 = [3, 6, 8, 10] vs. [3, 6, 9, 12]; defects [0, 0, 1, 2]
Λ0..3 = [4, 8, 10, 12] vs. [4, 8, 12, 12]; ∆2 = 2
Λ0..3 = [3, 6, 8, 10] vs. [3, 6, 9, 10]; ∆2 = 1
k = ℓ = 2: Λ0..3 = [2, 4, 6, 8] = rand (∆ ≡ 0)
Saturation barrier 3(4 + 1) = 15 = n:
Λ0..3 = [4, 8, 12, 15]

42b514666749
ced9ad23a1b2
78f79ad82569
ec6a448a7b71

T21,T51
T21,T51
T21,T51
T47–T48

c92c40ae7d2c
4ca393ac259e
0a00ffcdb10c
aa469366398b
842dcd70d607

T19,T52
T19,T52
T19,T52
T22
T37

Blocks (5, 1), δ = 1: Λ1 = 5 < 6 (∆1 = 1)

2b792d44c9f0

T30,T49

Pure 1-block (5, 0), δ = 0: Λ1 = 3 < 4 (∆1 = 1)

1a19fadf2c7c

T38

Blocks (6, 2), δ = 2: Λ1 = 7 < 8 (∆1 = 1)

5c76dc529f2a

T30,T54

Blocks (6, 1), δ = 1: Λ1 = 5 < 6 (∆1 = 1; Fig. 2)

95c9919857e8

T30,T54

Blocks (5, 0, 1), δ = 1: Λ1 = 5 < 6 (∆1 = 1)
Cocycle, shift, σ m = id, Lam–Leroy rank, 1-blk =
Gabidulin
Unbalanced early onset at t = 1 < ℓ:
Λ0..2 = [3, 5, 6] vs. [3, 6, 9]
Hybrid Φ = [4, 8, 11, 13] beats Bdeg = [4, 8, 12, 15]
& blk [9, 11, 13, 15]

83ce8da17d2b
14905913be66

T30,T54
T03–T16,T51

4070182223b7

T25,T46

e90e6b490dc9

T24

C18 F35 , [10, 9] −−−→ [5, 4]

ac270f39724b

T30,T54

C19

Guard counterex.: δ + 1 = 1 < 4 = k′ yet
k′ + 1 = 5 = n′1 , Λ1 = 5
F56 , (6, 6, 6), [18, 6] (R = 1/3)
Unsh. Λ1 = 12; blind S = {0, 7} → [16, 4]:
Λ0..3 = [4, 8, 12, 15]
F58 , (8, 8, 8), [24, 12] (R = 1/2)
Odd-ℓ wrap-around Λ1 = 21 < 24; blind
s = 8 → [16, 4]: Λ3 = 15
F56 , (6, 6, 6), [18, 9] (R = 1/2)
Odd-ℓ wrap-around Λ1 = 16 < 18; aligned
s = 5 → [13, 4]: Λ2 = 11
F55 , C09 [15, 4] resolve
u = 1 (s = 1, p = 9 → [5, 3]): Λ1 = 4 < 5; u = 2:
Λ2 = 8 < 9
F55 , F56 , F58 parity
Odd-ℓ Λ1 = [21, 16, 14]; even ℓ = 2: [8, 16, 16];
ℓ = 4: [9, 18, 23]
F58 , ℓ = 2, (8, 8), [16, 8] (R = 1/2) Even-ℓ rigid (Λ1 = 16; tested t = 1 sh. ∆1 = 0);
blind s = 5: Λ2 = 8 < 9
F35 , ℓ = 2, (5, 5), [10, 3] rec.
End-to-end recovery from scrambled interleaved
Gpub (exact match)
F57 , ℓ = 3, (7, 7, 7), [21, 4] rec.
End-to-end recovery from 3-way interleaved Gpub
(exact match)
F514 , (8, 8, 8), [24, 12] (m = 14)
Sub-ext. (k + 1 < m): unsh. Λ1..3 = 24, tested
t = 1 sh. ∆1 = 0; blind Λ3 = 15

b418999b98d8

T32,T55

12e00c6ca6af

T32,T53

90522a3e318e

T34,T53

e3bbfa6a1d48

T36–T37,T50

057fecb91085

T53

2ccb7a0d568e

T32,T53

77a3eab8fdaa

T16,T43

cb03377a506a

T16,T43

b9f23b87447d

T32,T53–T54

C01
C02
C03
C04

F26 , ℓ = 1, [6, 2]
F26 , ℓ = 1, [6, 3]
F36 , ℓ = 1, [6, 3]
F35 , ℓ = 2, (5, 5), [10, 3]

C05
C06
C07
C08
C09

F36 , ℓ = 2, (6, 6), [12, 3]
F36 , ℓ = 2, (6, 6), [12, 4]
F55 , ℓ = 2, (5, 5), [10, 3]
F36 , ℓ = 2, (6, 6), [12, 2]
F55 , ℓ = 3, (5, 5, 5), [15, 4]
s=4

C10 F35 , [10, 7] −−−→ [6, 3]
s=5

C11 F35 , [10, 7] −−−→ [5, 2]
s=4

C12 F36 , [12, 8] −−−→ [8, 4]
s=5

C13 F36 , [12, 8] −−−→ [7, 3]
s=9

C14 F55 , ℓ = 3, [15, 12] −−−→ [6, 3]
C15 F26 , F36 , F54 identities
C16 F38 , ℓ = 2, (8, 1), [9, 3]
C17 F57 , ℓ = 3, (7, 7, 1), [15, 4]
s=5

C20
C21
C22
C23
C24
C25
C26
C27

18
