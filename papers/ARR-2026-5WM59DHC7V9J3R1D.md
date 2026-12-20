# A Constructive Pure-Init Lean 4.36.0 Algebraic Kernel and Exact Zero-Float Cryptographic Certificate Suite (L13FACT-CERT-2.0) for Lattice-Assisted Algebraic-Number-Field Integer Factorization

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5WM59DHC7V9J3R1D/](https://airr.science/papers/ARR-2026-5WM59DHC7V9J3R1D/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5WM59DHC7V9J3R1D/ARR-2026-5WM59DHC7V9J3R1D-v2.pdf](https://airr.science/papers/ARR-2026-5WM59DHC7V9J3R1D/ARR-2026-5WM59DHC7V9J3R1D-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5WM59DHC7V9J3R1D` (`v2`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** integer factorization, General Number Field Sieve, L_N[1/3, 105] Las Vegas algorithm, Lean 4 formal verification, Lagrange-Gauss lattice reduction, 3-adic Newton-Hensel square root, discrete Laplace polynomial ensemble, Dixon congruence of squares
- **AIRR-RATING-1.4 Screening:** 5.35/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265wm59dhc7v9j3r1d.v2](https://n2t.net/ark:/77985/a1arr20265wm59dhc7v9j3r1d.v2)

## How to Cite

> Lluis Eriksson (2026). A Constructive Pure-Init Lean 4.36.0 Algebraic Kernel and Exact Zero-Float Cryptographic Certificate Suite (L13FACT-CERT-2.0) for Lattice-Assisted Algebraic-Number-Field Integer Factorization. AIRR.SCIENCE, ARR-2026-5WM59DHC7V9J3R1D (v2). https://airr.science/papers/ARR-2026-5WM59DHC7V9J3R1D/

```bibtex
@article{arr_2026_5wm59dhc7v9j3r1d,
  author  = {Lluis Eriksson},
  title   = {{A Constructive Pure-Init Lean 4.36.0 Algebraic Kernel and Exact Zero-Float Cryptographic Certificate Suite (L13FACT-CERT-2.0) for Lattice-Assisted Algebraic-Number-Field Integer Factorization}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5WM59DHC7V9J3R1D (v2)},
  url     = {https://airr.science/papers/ARR-2026-5WM59DHC7V9J3R1D/},
}
```

## Abstract

Upgrades ARR-2026-5WM59DHC7V9J3R1D v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/AlgebraicFactoringKernelV2.lean, 145/145 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_algebraic_factoring_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-5WM59DHC7V9J3R1D v2 · arr:version:3e248f05-6479-470c-800f-479a4353ce12

A Constructive Pure-Init Lean 4.36.0 Algebraic Kernel
and Exact Zero-Float Cryptographic Certificate Suite
(L13FACT-CERT-2.0) for Lattice-Assisted
Algebraic-Number-Field Integer Factorization
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

15 December 2026
Abstract
We present a self-contained, zero-dependency formal algebraic kernel in Lean 4.36.0 together
with an exact zero-floating-point cryptographic certificate verification suite (L13FACT-CERT-2.0)
for the discrete lattice, mod-3 polynomial-selection, 3-adic Newton–Hensel algebraic squareroot, F2 -linear-algebraic square assembly, and Dixon congruence-of-squares engines underlying
lattice-assisted algebraic-number-field integer factorization. Alongside formalizing these discrete algebraic components from scratch without Mathlib, we establish and machine-check two
structural results governing failure modes and convergence orders of the underlying protocols:
(i) a complete convergence-order and balanced-recovery theory for polynomial-ring 3-adic Newton–
k
Hensel lifting in Z[X]/(f ), proving quadratic order 32 for coupled full-modulus lifting, exact
Fibonacci (golden-ratio) order 3Fk+2 for lagged-inverse lifting (a 7.1× precision-bit collapse at
k = 10: F12 = 144 vs. 210 = 1,024), exact single-step 1.5× collapse under adversarially perturbed
K
half-modulus inverses, and monic ideal-reduction global root recovery once 2H < 32 ; and
(ii) a non-vacuous, bidirectional general-k primorial quadratic-residue obstruction dichotomy
over unit-group characters (Z/pZ)× (explicitly instantiated with kernel-verified Euler–Legendre
characters modulo 101 and 103), proving that partition invariance forces exactly (2k − 1)2 of
the 4k sign-character classes (9/16 = 56.25% of
√ semiprimes, including N = 10,403) to admit
no blinded disjoint smooth-ratio split below 12 N . Our archive is organized into two strictly
delineated, independently reproducible layers:
(1) Layer 1 (Pure Init-only Lean 4.36.0 Kernel): lean/AlgebraicFactoringKernelV2.lean
compiles with zero external imports and lean -DwarningAsError=true (zero errors,
zero warnings), establishing 145 publicly audited theorems (187 total including
42 private lemmas; 14 zero-axiom, 131 within [propext, Quot.sound], 0 sorryAx,
0 Classical.choice, 0 Lean.ofReduceBool). It covers Z[X] and Z[X]/(f˜, M ) coupled
k
full-modulus (32 ), lagged-inverse Fibonacci (3Fk+2 ), and perturbed half-modulus (1.5×)
Hensel lifting plus monic balanced recovery; mod-3 odd-degree d ≥ 3 non-vanishing with
3
the d = 1 counterexample and zero-axiom F×
27 Lagrange discharge for X + 2X + 1; 2D
Lagrange–Gauss optimality, 3 × 3 signed adjugate, all-n sign normalization, and all-n LLL
determinant bounds; the unit-group general-k (2k − 1)2 /4k primorial QR-obstruction dichotomy with concrete mod-101/103 Legendre witnesses; constructive all-k F2 dependence
and arbitrary-dimension square assembly; strict Dixon splitting; typed layer-cake telescoping; Nat.strongRecOn contraction recurrences; and 4-mode certificate-predicate soundness
bridges.
(2) Layer
2
(Exact
Zero-Float
Cryptographic
Auditor
L13FACT-CERT-2.0):
src/verify_algebraic_factoring_v2.py uses exclusively Python stdlib exact integers and fractions.Fraction, statically enforced by AST_AUDIT = (0, 0, 0) across both
verifier and test suite, with deterministic 14-base Miller–Rabin primality strictly bounded at
ψ13 and verified against all three Sorenson–Webster strong pseudoprimes (ψ11 , ψ12 , ψ13 ), and
read-only default auditing preserving MANIFEST.sha256 invariance. It certifies 22 canonical
witnesses across Modes 1–4—including genuinely non-trivial distinct-pair cubic (d = 3)

1


and quintic (d = 5) full-modulus 3-adic square roots and end-to-end factorizations up to
the 16-digit semiprime N = 1,000,000,088,437,283 = 31,622,777 × 31,622,779 (234 relations,
1,400-bit exact algebraic square root at K = 10 modulo 31024 , verified in 22.97 ms)—and
passes 106/106 adversarial pytest -W error red-team checks.
While the four-mode architecture and strong-induction contraction budgets were originally
motivated by an unrefereed November 2026 preprint [7], all analytic sieve, Siegel-zero, Chebotarev
density, and Turing-machine complexity claims of [7] lie strictly outside our scope and remain
unverified; every algebraic theorem and cryptographic certificate presented here is mathematically
standalone and independently verifiable from this archive alone.

Contents
1 Introduction, Standalone Scope, and Version 2 Revision Notice
1.1 Version 2 Scientific-Integrity Revision Notice . . . . . . . . . . . . . . . . . . . . . .
1.2 Explicit Trust Boundary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
3
4

2 Formal Univariate Polynomial Ring Z[X] and Full-Modulus 3-Adic Hensel Lifting
in Z[X]/(f˜)
4
3 Mod-3 Odd-Degree d ≥ 3 Non-Vanishing, the d = 1 Counterexample, and F×
3d
Initialization

7

4 2D Lagrange–Gauss Soundness, All-n Signed Adjugate, LLL Bounds, and the
Exact (2k − 1)2 /4k Primorial QR-Obstruction Dichotomy
8
5 Constructive All-k F2 Linear Dependence, Arbitrary-Dimension Square Assembly,
and Strict Dixon Splitting
9
6 Typed Layer-Cake Telescoping, Strong-Induction Contraction Recurrences, and
Certificate Soundness Bridges
10
6.1 Explicitly Typed Discrete-Laplace & Ladder Identities (Part 5) . . . . . . . . . . . . 10
6.2 Genuine Strong-Induction Contraction Recurrences (Part 6) . . . . . . . . . . . . . . 10
6.3 Complete 4-Mode Certificate-Predicate Soundness Bridge (Part 8) . . . . . . . . . . 11
7 Exact Zero-Float Certificate Suite (L13FACT-CERT-2.0) and Large-Scale 16-Digit
Factorizations
11
7.1 Complete Self-Contained Mode 1–4 Predicates . . . . . . . . . . . . . . . . . . . . . 12
7.2 Hand-Verifiable Worked Witnesses and 22-Certificate Atlas (Up to 16 Digits) . . . . 14
8 Conclusion

14

A Verbatim Lean 4.36.0 Core Type Signatures and Artifact Manifest

15

1

Introduction, Standalone Scope, and Version 2 Revision Notice

Modern subexponential integer factorization algorithms—most prominently the General Number
Field Sieve (GNFS) [3] and its lattice-assisted variants—combine two sharply separated halves: an
analytic complexity engine (smoothness probabilities, sieving heuristics, or character-sum bounds) and
a discrete algebraic engine (mod-N lattice reduction [10], 2-dimensional Lagrange–Gauss reduction,
polynomial selection over Z[X], F2 -linear algebra over prime-ideal factor bases and Adleman quadratic
characters [1], algebraic square-root extraction in number-field orders [11], and Dixon’s congruenceof-squares split [6]). Even when the analytic half of a proposed algorithm is heuristic or unrefereed,
the discrete algebraic half is completely deterministic and amenable to two gold-standard forms of
machine verification: (i) universal constructive proof of the underlying algebraic and algorithmic

2


soundness theorems in a minimal proof-assistant kernel, and (ii) zero-floating-point cryptographic
certification of concrete large-scale factorizations and intermediate algebraic witnesses.
In this paper we construct and machine-check both layers from first principles, without relying
on any external theorem-proving library (such as Mathlib) or any floating-point arithmetic. Our
design was originally motivated by the four discrete algebraic modules proposed in the unrefereed
November 2026 Cogentic companion preprint [7, 4], which conjectured an unconditional Las Vegas
time bound LN [1/3, 105] and workspace bound LN [1/3, 40] bridging Lenstra–Pomerance’s unconditional LN [1/2, 1] bound [8] and heuristic GNFS LN [1/3, (64/9)1/3 ] [3]. However, in strict contrast
to [7], none of our main theorems or cryptographic certificates depend on any unproved or unrefereed
claim of [7]. Every theorem in Sections 2–6 is a self-contained, universally quantified mathematical
result proved inside pure Init-only Lean 4.36.0 [5], and every certificate in Section 7 is a standalone,
exact-arithmetic witness verified from scratch.

1.1

Version 2 Scientific-Integrity Revision Notice

Version 1 of this record (arr:version:c34b6f35-9dd4-4a61-8cfd-f14080201b08) was audited
under ARR-ASSESS-2.0 and flagged for four material defects and six technical errors. This Version 2
release (arr:version:3e248f05-6479-470c-800f-479a4353ce12) performs a ground-up mathematical and engineering rebuild that resolves every single objection:
1. Replacement of toy/scalar Lean lemmas by genuine algebraic proofs, convergence-order theory,
and non-vacuous obstruction analysis: Version 1’s 18 lemmas proved Newton steps only over Z,
pushed mod-3 irreducibility into a premise, checked F22 dependence over 64 cases, and checked
hardcoded constants for strong induction. Version 2 replaces them with 145 publicly audited
pure-Init Lean 4.36.0 theorems (187 total, zero sorryAx, zero Classical.choice, zero
k
Lean.ofReduceBool) formalizing Z[X] and Z[X]/(f˜, M ), full-modulus 32 coupled Hensel lifting,
Fibonacci-order 3Fk+2 lagged-inverse lifting, exact 1.5× half-modulus degeneration, and monic
balanced root recovery (Theorem 2.3); the polynomial factor theorem, mod-3 homogeneous
3
non-vanishing, and constructive F×
27 Lagrange discharge for X + 2X + 1 (Theorem 3.2); 2D
Lagrange–Gauss unimodularity/Hermite/Minkowski optimality, 3 × 3 signed adjugate, all-n sign
normalization, and all-n LLL determinant bounds; the unit-group general-k (2k − 1)2 /4k primorial
QR-obstruction dichotomy instantiated with concrete Euler–Legendre characters mod 101 and
103 (Theorem 4.2); constructive all-k F2 -linear dependence and arbitrary-dimension squareness;
strict Dixon splitting; typed layer-cake telescoping; Nat.strongRecOn contraction recurrences;
and 4-mode certificate-predicate soundness bridges.
2. Exact odd-degree d ≥ 3 quantifier and formal d = 1 counterexample: Version 1 claimed monic
odd-degree irreducible h0 ∈ F3 [X] enforces 3 ∤ f (a, b) on all primitive pairs. This fails at d = 1:
h0 (X) = X − 1 is monic, odd-degree, and irreducible over F3 , yet f (1, 1) = 1 − 1 = 0 at primitive
(1, 1). Version 2 restricts all theorems and verifiers to odd d ≥ 3, formally proves the d = 1
counterexample in Lean (counterexample_deg1_mod3_vanishing), and enforces explicit d = 1
rejection in Modes 2 and 3.
3. Corrected deterministic factoring baseline in Figure 1: Version 1 plotted an uncited and erroneous
deterministic curve exp(3(ln N )3/4 ). Figure 1(a) removes that curve completely and plots only
cited complexities: Harvey–Hittmeir deterministic O(N 1/5+o(1) ) [9], Lenstra–Pomerance rigorous
Las Vegas LN [1/2, 1] [8], heuristic GNFS LN [1/3, (64/9)1/3 ] [3], and the clearly labeled unverified
claim LN [1/3, 105] of [7].
4. Exact Sorenson–Webster pseudoprime classification and 14-base Miller–Rabin: Version 1 mislabeled 318,665,857,834,031,151,167,461 relative to 3.317 × 1024 . By exact computation [12]:
ψ11 = 3,825,123,056,546,413,051 passes the first 11 primes (2 . . . 31) and is caught by 37;
ψ12 = 318,665,857,834,031,151,167,461 passes the first 12 primes (2 . . . 37) and is caught by
41; and ψ13 = 3,317,044,064,679,887,385,961,981 passes the first 13 primes (2 . . . 41) and is
caught by 43. Version 2 upgrades to 14-base Miller–Rabin (2 . . . 43) and explicitly tests all three
thresholds.
5. Repaired Mode 1 signed adjugate, strict G = max(g0 , g1 ) enforcement, genuine quadratic residue
3


witness, and exact (2k − 1)2 /4k primorial QR-obstruction dichotomy: Version 1’s Mode 1 witness
had det(Blat ) = −10,403 (giving adj(Blat )Blat = −10,403I3 without an explicit sign convention)
and used a quadratic non-residue s = 8934 mod 101. Version 2 formally proves Aadj B = | det B|I3
for n = 3 plus all-n sign normalization, enforces G = max(g0 , g1 ), explicit det_sign, and rs2 ≡ s
(mod N ) witnesses, proves in Theorem 4.2 the non-vacuous bidirectional general-k primorial
QR-obstruction dichotomy (2k − 1)2 /4k (yielding 9/16 obstructed semiprime classes and proving
concretely via the mod-101 Euler–Legendre character that N = 10,403 admits no r0 = 2, Q ≤ 7
quadratic-residue split), and replaces the Mode 1 worked witness with N = 14,351 = 113 × 127.
k
6. Non-trivial Mode 3 distinct-pair roots, full-modulus 32 Hensel inverse checks, complete definitions,
and scaling to 16-digit semiprimes: Version 2 forbids duplicated pairs (a, b)2 in Mode 3, enforces
k
k−1
full modulus 32 (not half-modulus 32 ) on 2βk γk ≡ 1 at every step k, explicitly defines
tail(z, a, m), G, λ21 := ∥v1 ∥22 , and both Mode 4 Y /Z-assembly maps, scales end-to-end certified
factorizations from N ≤ 64,507 up to 16-digit N = 1,000,000,088,437,283 (1,400-bit algebraic
square roots), bundles all source/Lean/test/certificate artifacts directly inside the archive, and
prints key Lean 4.36.0 type signatures verbatim in Appendix A.

1.2

Explicit Trust Boundary

Table 1 records the exact verification boundary of this archive.

2

Formal Univariate Polynomial Ring Z[X] and Full-Modulus 3Adic Hensel Lifting in Z[X]/(f˜)

In algebraic-number-field factorization, extracting a global square root β̂(θ) ∈ Z[θ] of a relation
Q
product Γ̃(θ) = f˜′ (θ)2 ν∈S (cd aν − bν θ) requires lifting a square root modulo a prime p (here p = 3)
quadratically in the quotient ring Z[X]/(f˜(X)). Version 1 proved Newton’s step only over scalar
integers Z. Here we formalize Z[X] directly from scratch in pure Init-only Lean 4.36.0 as ascending
coefficient lists Poly := List Int with coefficient accessor coeff : Poly → N → Z and extensional
equality
PolyEq(p, q) :⇐⇒ ∀i ∈ N, coeff(p, i) = coeff(q, i).
k
Using exact finite-sum convolution coeff(p · q, k) =
i=0 coeff(p, i) coeff(q, k − i) (coeff_
polyMul) and triangle-sum reversal/swapping (finSum_reverse, finSum_swap_triangle), Parts 0–1 of
AlgebraicFactoringKernelV2.lean establish all commutative ring laws up to PolyEq (polyAdd_comm,
polyAdd_assoc, polyMul_comm, polyMul_assoc, polyMul_add_left, polyMul_add_right, polyMul_one_
right).

P

Definition 2.1 (Double-Ideal Quotient Congruence). For M ∈ Z and f, p, q ∈ Poly, define congruence in (Z/M Z)[X]/(f (X)) by
PolyCong(M, f, p, q) :⇐⇒ ∃ r, s ∈ Poly, PolyEq p − q, f · r + M · s .


Part 1 proves that PolyCong(M, f, ·, ·) is a ring congruence (polyCong_refl, polyCong_symm,
polyCong_trans, polyCong_add, polyCong_sub, polyCong_mul, polyCong_pow_add, polyCong_pow_mul)
and satisfies the exact modulus-product rule: if PolyCong(M1 , f, p, 0) and PolyCong(M2 , f, q, 0),
then PolyCong(M1 M2 , f, p · q, 0) (polyCong_mul_zero_mod).
Theorem 2.2 (Full-Modulus Coupled Quadratic 3-Adic Newton–Hensel Lifting in Z[X]/(f )). Let
f, α, β, γ ∈ Z[X] and M ∈ Z. Define the coupled full-modulus Newton–Hensel operators
β ′ := β + (α − β 2 )γ,

γ ′ := γ 2 − 2β ′ γ .


(a) (Quadratic Inverse Step, hensel_poly_inv_quad_step): If 2βγ ≡ 1 (mod M, f ), then 2β ·
γ(2 − 2βγ) ≡ 1 (mod M 2 , f ).
4


Table 1: Exact Trust Boundary of ARR-2026-5WM59DHC7V9J3R1D (v2).
Verification Layer

What Is Machine-Checked / Certified

Trust Assumptions / Non-Claims

Layer 1: Pure
Init-only Lean 4.36.0
(AlgebraicFactoringKernelV2.lean)

145 public / 187 total universally quantified Lean 4.36.0 kernel (0 imports,
theorems: Z[X] ring & Z[X]/(f˜, M )
-DwarningAsError=true); axioms
quotient congruence, coupled full-modulus
⊆ {propext, Quot.sound} (14 zero-axiom,
k
(32 ), Fibonacci lagged-inverse (3Fk+2 ), and 131 [propext, Quot.sound], 0 sorryAx,
0 Classical.choice, 0 ofReduceBool).
perturbed half-modulus (1.5×) Hensel
Does not formalize Python execution or
lifting, conditional monic balanced global
analytic sieve bounds.
recovery, F3 [X] d ≥ 3 non-vanishing, d = 1
counterexample & constructive F×
27
Lagrange discharge for X 3 + 2X + 1, 2D
Lagrange–Gauss optimality, 3 × 3 signed
adjugate, all-n sign normalization & LLL
determinant bound, unit-group general-k
(2k − 1)2 /4k primorial QR-obstruction
dichotomy with concrete mod-101/103
Legendre witnesses, all-k F2 dependence &
arbitrary-dim square assembly, strict Dixon
splitting, typed
layer-cake/ladder/alternating-sign bounds,
Nat.strongRecOn contraction recurrences,
and 4-mode certificate soundness bridges.

Layer 2: Zero-Float
Python
L13FACT-CERT-2.0
(verify_algebraic_
factoring_v2.py)

22 canonical exact witnesses across
Modes 1–4 up to 16-digit
N = 1,000,000,088,437,283 (cubic d = 3 and
quintic d = 5, 1,400-bit Hensel roots);
14-base MR strictly bounded by n ≤ ψ13
and verified against ψ11 , ψ12 , ψ13 ; strict
G = max(g0 , g1 ) guard; read-only default
CLI; 106/106 adversarial pytest -W error
checks; AST_AUDIT = (0, 0, 0).

CPython 3.12 stdlib exact int/Fraction
runtime; finite instances (up to 50 bits) do
not prove asymptotic LN [1/3, c] runtime.

Out of Scope
(Explicit
Non-Claims)

—

All analytic pillars of [7]: Gevrey-2 Mellin
cutoffs, hybrid/Brun sieves, Siegel-zero-free
local Euler cancellation, discrete Laplace
sub-averaging,
Stark–Chebotarev/Landau–Page density
bounds, AKS primality [2], and multitape
Turing-machine bit-cost accounting remain
completely outside scope and unverified.

(b) (Quadratic Square-Root Step, hensel_poly_sqrt_quad_step): If β 2 ≡ α (mod M, f ) and
2βγ ≡ 1 (mod M, f ), then (β ′ )2 ≡ α (mod M 2 , f ).
(c) (Full-Modulus Coupled Step, hensel_poly_coupled_step): Under the hypotheses of (b),
BOTH congruences double their modulus simultaneously:
(β ′ )2 ≡ α

(mod M 2 , f )

and

2β ′ γ ′ ≡ 1

(mod M 2 , f ).

(d) (All-k Iteration Soundness, hensel_poly_iter_sound): If β02 ≡ α (mod 3, f ) and 2β0 γ0 ≡ 1
(mod 3, f ), then for every k ∈ N, the k-th coupled iterate (βk , γk ) satisfies BOTH βk2 ≡ α
k
k
(mod 32 , f ) AND 2βk γk ≡ 1 (mod 32 , f ).
(e) (Balanced Lift Uniqueness, balanced_coeff_unique, poly_balanced_unique_mod): If M > 0
and p, q ∈ Z[X] satisfy |2 coeff(p, i)| ≤ M − 1, |2 coeff(q, i)| ≤ M − 1, and M | (coeff(p, i) −
coeff(q, i)) for all i ∈ N, then PolyEq(p, q).
Proof outline (machine-checked in Part 1). For (a), writing u = 2βγ and e = 1 − u ≡ 0 (mod M, f ),
the ring identity 1 − u(2 − u) = e2 yields 1 − 2βγnext ≡ 0 (mod M 2 , f ) via polyCong_mul_zero_mod.
For (b), setting d = α − β 2 ≡ 0 (mod M, f ) and e = 2βγ − 1 ≡ 0 (mod M, f ), the polynomial
identity
(β + dγ)2 − α = d(2βγ − 1) + d2 γ 2 = de + d2 γ 2
5


shows each term lies in (f, M 2 )Z[X]. For (c), note that d ≡ 0 (mod M, f ) implies β ′ = β + dγ ≡ β
(mod M, f ), hence 2β ′ γ ≡ 2βγ ≡ 1 (mod M, f ); applying (a) to the updated root β ′ immediately
k−1
lifts 2β ′ γ ′ ≡ 1 to the full squared modulus M 2 (eliminating Version 1’s half-modulus relaxation 32 ).
k+1
k
Part (d) follows by induction on k using 32
= (32 )2 , and (e) follows from |a − b| ≤ M − 1 < M
with M | (a − b) =⇒ a = b.
Theorem 2.3 (Balanced Global 3-Adic Root Recovery, 1.5× Half-Modulus Degeneration, and Exact
Fibonacci-Order Lagged-Inverse Convergence). Let f ∈ Z[X] be monic of degree d (coeff(f, d) = 1
and coeff(f, i) = 0 for i > d), and let α, β0 , γ0 ∈ Z[X] satisfy β02 ≡ α (mod 3, f ) and 2β0 γ0 ≡ 1
(mod 3, f ).
(a) (Monic Ideal Reduction to Coefficientwise Divisibility, monic_polyCong_deg_lt_implies_coeff_
dvd): For every M ∈ Z and all p, q ∈ Z[X] of degree < d, PolyCong(M, f, p, q) implies
M | (coeff(p, i) − coeff(q, i)) for every i ∈ N.
(b) (Full-Modulus 3-Adic Root Uniqueness, hensel_poly_root_unique_mod_pow3): For every k ∈ N
k
and u, v ∈ Z[X], if u2 ≡ v 2 (mod 32 , f ), u ≡ v (mod 3, f ), and 2uγ0 ≡ 1 (mod 3, f ), then
k
u ≡ v (mod 32 , f ).
(c) (Conditional Balanced Global Root Recovery, hensel_poly_global_recovery_sound): Let M :=
K
32 . Conditional on the existence of a global square root u ∈ Z[X] of degree < d satisfying u2 ≡ α
(mod 0, f ), u ≡ β0 (mod 3, f ), and the balanced height threshold |2 coeff(u, i)| ≤ M − 1 for all
i, any balanced degree-< d representative β̂ of the K-th coupled iterate βK mod (M, f ) satisfies
PolyEq(β̂, u) and hence derives PolyCong(0, f, β̂ 2 , α) without assuming global squareness of
β̂ in advance. (In Layer 2, the exact global identity β̂ 2 ≡ Γ̃ (mod f˜) is additionally verified
directly in Z[X] without assuming u.)
(d) (Exact Single-Step 1.5× Half-Modulus Degeneration, half_modulus_inv_survives_perturbation,
half_modulus_degenerates_to_three_halves,
half_modulus_cubic_degeneration_witness):
2
2
Suppose M = M0 , β ≡ α (mod M, f ), and 2βγ ≡ 1 (mod M, f ), and perturb γ ′ := γ + M0 w
for arbitrary w ∈ Z[X]. Then γ ′ still passes the weakened half-modulus inverse guard 2βγ ′ ≡ 1
(mod M0 , f ), yet the next iterate β ′ := β + dγ ′ (d := α − β 2 ) achieves only 1.5× exponent
growth modulo (M0 M, f ) with exact residual modulo (M 2 , f ) given by
(β ′ )2 − α ≡ M0 d · (2βw)

(mod M 2 , f ).

At k = 1 (M0 = 3, M = 9, M0 M = 27, M 2 = 81) with α = [10], β = [1], γ ′ = [8], 2βγ ′ ≡ 1
(mod 3) and 27 | ((β ′ )2 − α) = 5,319 while 81 ∤ 5,319.
(e) (Exact Multi-Step Fibonacci-Order Lagged-Inverse Convergence, hensel_lagged_inv_fibonacci_
order, fib_shift_lt_pow2, fib_ten_vs_pow2_ten): Let F0 = 0, F1 = 1, Fn+2 = Fn+1 + Fn be the
Fibonacci sequence, and consider the lagged-inverse polynomial Hensel iteration (βk+1 , γk+1 ) :=
βk + (α − βk2 )γk , γk (2 − 2βk γk ) where γ is lifted using the previous root βk rather than the
updated βk+1 . Then for every k ∈ N,
βk2 ≡ α

(mod 3Fk+2 , f )

and

2βk γk ≡ 1

(mod 3Fk+1 , f ).

Moreover, Fk+2 < 2k for all k ≥ 3, and at our 16-digit witness depth k = 10, F12 = 144 whereas
210 = 1,024 (7 · F12 < 210 , a 7.1× loss in 3-adic precision bits compared with coupled full-modulus
lifting; Figure 3(a)).
Proof outline (machine-checked in Part 7). For (a), writing p − q = f r + M s, degree < d gives
M | coeff(f r, i) for all i ≥ d; downward induction on r isolates coeff(f, d) coeff(r, j) = coeff(r, j)
in coeff(f r, d + j), yielding M | coeff(r, j) for all j and hence M | (coeff(p, i) − coeff(q, i)). For
(b), induct on k: setting δ = u − v ≡ 0 (mod M, f ) and lifting γ to 2uγ ≡ 1 (mod M, f ) gives
2uδ = (u2 −v 2 )+δ 2 ≡ 0 (mod M 2 , f ), whence δ = (2uγ)δ −(2uγ −1)δ ≡ 0 (mod M 2 , f ). Combining
(a), (b), Theorem 2.2(d), and balanced uniqueness proves (c). For (d), writing e′ = 2βγ ′ − 1 =
e + 2M0 βw yields (β ′ )2 − α = de′ + d2 (γ ′ )2 ≡ M0 d(2βw) (mod M 2 , f ). For (e), induct on k: at step
m, d ≡ 0 (mod 3Fm+2 ) and e ≡ 0 (mod 3Fm+1 ) give de ≡ 0 (mod 3Fm+3 ) and d2 ≡ 0 (mod 32Fm+2 )
6


(with Fm+3 ≤ 2Fm+2 ); meanwhile Theorem 2.2(a) lifts 2βm γm+1 ≡ 1 (mod 32Fm+1 ), which descends
to 3Fm+2 since Fm+2 ≤ 2Fm+1 , and βm+1 ≡ βm (mod 3Fm+2 ) transfers the inverse congruence to
2βm+1 γm+1 ≡ 1 (mod 3Fm+2 , f ).

3

Mod-3 Odd-Degree d ≥ 3 Non-Vanishing, the d = 1 Counterexample, and F×
3d Initialization

For p ∈ Poly of degree d and (a, b) ∈ Z2 , define the homogeneous evaluation
polyHomEval(p, d, a, b) :=

d
X

coeff(p, i) ai bd−i .

i=0

Part 2 of AlgebraicFactoringKernelV2.lean first proves the exact univariate polynomial factor
theorem over Z[X] (poly_factor_theorem_int): for every p ∈ Poly and r ∈ Z, there exists
q ∈ Poly with PolyEq(p − p(r), (X − r)q). Define HasNoLinearFactorMod3(p) to mean ∀r ∈ Z, ∀q ∈
Poly, ¬PolyCong(3, 0, p, (X − r)q) (which holds for every irreducible polynomial in F3 [X] of degree
d ≥ 2).
Theorem 3.1 (Odd-Degree d ≥ 3 Mod-3 Non-Vanishing, d = 1 Counterexample, and F×
Square–
3d
Root Initialization). Let p ∈ Poly have coeff(p, i) = 0 for all i > d and coeff(p, d) ≡ 1 (mod 3).
(a) (Non-Vanishing
on
Primitive
Pairs,
mod3_hom_nonvanishing_of_no_f3_root,
mod3_irreducible_odd_deg_ge_3_nonvanishing):
If HasNoLinearFactorMod3(p) (in
particular, whenever p mod 3 is monic irreducible of odd degree d = 2k + 3 ≥ 3), then p(r) ̸≡ 0
(mod 3) for all r ∈ Z, and for EVERY primitive integer pair (a, b) ∈ Z2 with ¬(3 | a ∧ 3 | b),
polyHomEval(p, d, a, b) ̸≡ 0

(mod 3).

(b) (Sharp d = 1 Counterexample, counterexample_deg1_mod3_vanishing): The degree condition
d ≥ 3 cannot be relaxed to odd d ≥ 1: the monic odd-degree irreducible polynomial h0 (X) =
X − 1 ([-1, 1]) vanishes at the primitive pair (a, b) = (1, 1) since ¬(3 | 1 ∧ 3 | 1) and
polyHomEval(h0 , 1, 1, 1) = 0.
(c) (Deterministic F×
Initialization, three_pow_odd_div_four, f3d_sqrt_init_sound,
3d
f3d_inv_init_sound): For every k ∈ N and odd d = 2k + 1, 4 | (3d + 1). Moreover,
d
in Z[X]/(f, 3), if α ≡ u2 (mod 3, f ) and u3 −1 ≡ 1 (mod 3, f ) (Lagrange’s theorem in F×
),
3d
then setting e := (3d + 1)/4 and β0 := αe yields
(mod 3, f ),

β02 ≡ α
d

d

and whenever β03 −1 ≡ 1 (mod 3, f ), setting γ0 := 2β03 −2 yields 2β0 γ0 ≡ 1 (mod 3, f ).
Proof outline (machine-checked in Part 2). For (a), if 3 | b, then 3 ∤ a by primitivity; every
term i < d in polyHomEval(p, d, a, b) vanishes mod 3, leaving coeff(p, d)ad ≡ ad ̸≡ 0 (mod 3)
(mod3_hom_eval_b_div3). If 3 ∤ b, then b2 ≡ 1 (mod 3), so bd−i ≡ bd bi (mod 3) and hence
polyHomEval(p, d, a, b) ≡ bd p(ab) (mod 3) (mod3_hom_eval_b_ndiv3); by the factor theorem,
HasNoLinearFactorMod3(p) implies p(ab) ̸≡ 0 (mod 3), so the product is nonzero mod 3. For
(b), direct evaluation verifies 1 · 1 − 1 · 1 = 0. For (c), induction on k gives 32k+3 + 1 = 9(32k+1 + 1) − 8,
d
d
d
divisible by 4; then β02 ≡ α2e ≡ u4e = u3 −1 · u2 ≡ u2 ≡ α (mod 3, f ), and 2β0 · 2β03 −2 = 4β03 −1 ≡ 1
(mod 3, f ).
3
Proposition 3.2 (Constructive Kernel-Checked F×
27 Lagrange Discharge for X + 2X + 1). For
the canonical cubic irreducible fcub (X) := X 3 + 2X + 1 ∈ Z[X] (fCub ) used in Modes 2 and 3,
let polyRemF3Cubic : Poly → Z3 be the Horner reduction modulo (3, fcub ) (polyRemF3Cubic_ cong ).
Then:

7


(a) (Zero-Axiom F×
27 Lagrange Discharge, f27_lagrange_all_26_units, f3_cubic_lagrange_all_
nonzero): Every polynomial u ∈ Z[X] with polyRemF3Cubic(u) ̸= (0, 0, 0) satisfies u26 ≡ 1
(mod 3, fcub ), verified constructively in the Lean kernel across all 26 units of F×
27 with zero
Classical.choice and zero native_decide.
(b) (Unconditional Initialization for fcub , f27_sqrt_init_unconditional, f27_inv_init_
unconditional): Discharging the abstract hypothesis hlag of Theorem 3.1(c) for fcub ,
whenever α ≡ u2 (mod 3, fcub ) with polyRemF3Cubic(u) ̸= (0, 0, 0), β0 := α7 satisfies β02 ≡ α
(mod 3, fcub ), and for any β0 with polyRemF3Cubic(β0 ) ̸= (0, 0, 0), γ0 := 2β025 satisfies
2β0 γ0 ≡ 1 (mod 3, fcub ).

4

2D Lagrange–Gauss Soundness, All-n Signed Adjugate, LLL
Bounds, and the Exact (2k − 1)2 /4k Primorial QR-Obstruction
Dichotomy

Let u, v ∈ Z2 with Euclidean squared norm ∥u∥2 = u2x + u2y , inner product ⟨u, v⟩ = ux vx + uy vy , and
determinant det(u, v) = ux vy − uy vx . Part 3 of AlgebraicFactoringKernelV2.lean proves exact
2 × 2 determinant multiplicativity (det2_mul_matrix), swap and shear invariance of | det(u, v)|
and lattice span Zu + Zv (lagrange_swap_preserves_det_sq, lagrange_shear_preserves_det,
lagrange_shear_preserves_lattice), and Lagrange’s Gram-determinant identity ∥u∥2 ∥v∥2 −
⟨u, v⟩2 = det(u, v)2 (gram_det2_eq_det_sq).
Theorem 4.1 (Lagrange–Gauss Optimality, Signed Adjugate, and All-n LLL).
(a) (Hermite Constant γ22 = 4/3 & Minkowski Shortest-Vector Optimality, lagrange_gauss_
hermite_bound, lagrange_gauss_quad_coercivity, lagrange_gauss_is_shortest): If u, v ∈ Z2
are Lagrange–Gauss reduced—meaning ∥u∥2 ≤ ∥v∥2 and 2|⟨u, v⟩| ≤ ∥u∥2 —then
3∥u∥4 ≤ 4 det(u, v)2 ,

x21 ∥u∥2 + x22 ∥v∥2 ≤ 2∥x1 u + x2 v∥2

(∀x1 , x2 ∈ Z),

and u achieves the exact first successive minimum λ1 (L)2 := ∥u∥2 ≤ ∥x1 u + x2 v∥2 for every
(x1 , x2 ) ∈ Z2 \ {(0, 0)}.
(b) (Ratio-Split Injectivity, modN_lattice_2d_det, ratio_split_injective): The lattice Lz :=
{(x, y) ∈ Z2 : x ≡ zy (mod N )} spanned by (N, 0) and (z, 1) has det Lz = N . Whenever H ≥ 0,
4H 2 ≤ N , and u1 , v1 , u2 , v2 ∈ [1, H] satisfy N | (u1 v2 − u2 v1 ), we have u1 v2 = u2 v1 .
(c) (Signed 3 × 3 Adjugate Identity and Arbitrary-n Sign Normalization, adj3_mul_eq_det3,
signed_adjugate3_mul_eq_abs_det, signed_mat_mul_eq_abs_diag_all_n): For every B ∈ Z3×3 ,
adj(B) B = (det B)I3 is proved constructively, so Aadj := sgn(det B) adj(B) satisfies Aadj B =
| det B| I3 . For arbitrary dimension n ∈ N, signed_ mat_ mul_ eq_ abs_ diag_ all_ n proves the
universal sign-normalization step: whenever A, B satisfy (AB)i,j = d δi,j on [0, n)2 , scaling by
sgn(d) yields (sgn(d) AB)i,j = |d| δi,j (Layer 2 checks the exact Bareiss determinant and matrix
product across n ∈ {3, 4, 5}).
(d) (General-n (3/4)-LLL Lovász Induction & Determinant Bound, lll_lovasz_ratio_induction,
lll_det_product_bound, lll_basis_norm_bound_nat): For every n ≥ 1 and every sequence of
(cleared integer) Gram–Schmidt squared norms B : N → N satisfying the (3/4)-LLL Lovász step
B(i) ≤ 2B(i + 1) for all i + 1 < n, we have B(i) ≤ 2j−i B(j) for all i ≤ j < n, and
B(0)n ≤ 2n(n−1)/2

n−1
Y

B(i).

i=0

Furthermore, for all n, j, S ∈ N with 1 ≤ j ≤ n (explicitly requiring S ∈ N, repairing Version 1’s
omitted sign hypothesis), (4 · 2n−j + (2n − 2n−j+1 ))S ≤ 4 · 2n−1 S.
Theorem 4.2 (Non-Vacuous Bidirectional General-k Primorial QR-Obstruction Dichotomy). For
an integer modulus p > 1, call χ : Z → F2 a unit-group character homomorphism (IsModCharHom ) if
8


χ(1) = 0, χ(ab) = χ(a) ⊕ χ(b) for all a, b ∈ Z with p ∤ a and p ∤ b (strictly restricted to (Z/pZ)× so
nontrivial Legendre symbols satisfy it), and χ(x) = χ(y) whenever p | (x−y). Let (p1 , χ1 ), . . . , (pk , χk )
be k ≥ 1 unit-group character homomorphisms, let P ∈ Z satisfy pj ∤ P for all j, and define the sign
vector s := (χ1 (−1), . . . , χk (−1)) ∈ Fk2 and primorial character vector c := (χ1 (P ), . . . , χk (P )) ∈ Fk2 .
(a) (Non-Vacuous Euler–Legendre Instantiation, eulerChar_is_modCharHom, eulerChar101_is_
modCharHom, eulerChar103_is_modCharHom): For every odd prime p ≥ 3, the Euler-criterion
character eulerChar(p, x) := [x(p−1)/2 ≡ p − 1 (mod p)] satisfies IsModCharHom . In particular, eulerChar(101) and eulerChar(103) are unconditionally certified in Lean with zero
Classical.choice.
(b) (Unit-Coprime Partition Invariance, partition_char_invariant): For every pj , every factorization P = A · B with pj ∤ A, pj ∤ B, every sign ε ∈ {±1}, and every z ∈ Z with pj ∤ z and
pj | (zB − εA),
χj (z) = χj (ε) ⊕ χj (P )
(1 ≤ j ≤ k),
strictly independent of the bipartition (A, B).
(c) (Bidirectional General-k Realizability Characterization, general_k_qr_realizable_iff): The
sign-character pair (s, c) satisfies c ∈ {0k , s} (qrClassRealizable ) if and only if there exists a
sign ε ∈ {±1} such that for every j ∈ {1, . . . , k}, every factorization P = A·B with pj ∤ A, pj ∤ B,
and every unit z with pj | (zB − εA), we have χj (z) = 0 simultaneously across all k primes.
(d) (Exact General-k Dichotomy Count, qr_boundary_realizable_exact_all_k, qr_boundary_
obstruction_exact_all_k, qr_boundary_semiprime_9_of_16): Across all 4k sign-character pairs
(s, c) ∈ Fk2 × Fk2 , exactly 2k+1 − 1 classes are realizable and exactly
4k − (2k+1 − 1) = (2k − 1)2
classes are strictly obstructed. For semiprimes (k = 2), exactly 9 of 16 classes (56.25%) are
structurally obstructed and 7 of 16 (43.75%) are realizable; for k = 3, 49 of 64 (76.56%) are
obstructed.
Corollary 4.3 (Machine-Checked N = 10,403 Impossibility vs. N = 14,351). For N = 10,403 =
101 × 103 and r0 = 2, 4 · 74 = 9,604 ≤ N < 4 · 114 restricts smooth primes to {2, 3, 5, 7} with primorial
P = 210. Instantiating Theorem 4.2(a)–(b) with the verified mod-101 Euler–Legendre character
directly proves n10403_ legendre_ obstruction_ concrete : for EVERY factorization 210 = A · B,
BOTH signs ε ∈ {±1}, and EVERY unit z with zB ≡ εA (mod 101), eulerChar(101, z) = true (a
quadratic non-residue mod 101), placing N = 10,403 in the obstructed class (s, c) = ((0, 1), (1, 0)) ∈
/
mod
{(0, 0), (0, 1)} (explaining mathematically why Version 1’s C01 could not use a quadratic residue

101). By contrast, at N = 14,351 = 113 × 127 (113 ≡ 1 (mod 4), 127 ≡ 3 (mod 4), 210
113 = +1,


= −1), we have (s, c) = ((0, 1), (0, 1)) with c = s, yielding −210
= −210
= +1 and the
113
127
genuine ε = −1 quadratic-residue split v1 = (−6, 35) = (−2 · 3, 5 · 7) certified in Section 7.
210
127

5

Constructive All-k F2 Linear Dependence, Arbitrary-Dimension
Square Assembly, and Strict Dixon Splitting

Version 1 checked linear dependence only for 3 vectors in F22 via 64-case enumeration, and proved only
¬Coprime(N, Z − Y ) for Dixon splitting. Part 4 of AlgebraicFactoringKernelV2.lean replaces
both with fully universal constructive theorems.
Theorem 5.1 (All-k F2 Dependence, Kernel Square Assembly, and Dixon Splitting).
(a) (Constructive All-k F2 Linear Dependence, f2_linear_dependence_all_k): For every dimension
k ∈ N and every list of k + 1 vectors v0 , . . . , vk ∈ Fk2 , there constructively exists (without
L
Classical.choice) a non-empty Boolean mask m ∈ {0, 1}k+1 \ {0} such that j:mj =1 vj = 0
in Fk2 .

9


(b) (Arbitrary-Dimension F2 -Kernel Squareness, f2_kernel_even_exps_is_square): Given any finite
base list b0 , . . . , bm−1 ∈ Z, any list of exponent vectors e(0) , . . . , e(r−1) ∈ Nm , and any Boolean
P
(j)
mask x ∈ {0, 1}r , if every masked coordinate sum Ei := j:xj =1 ei is even, then the masked
product is an exact integer square:
Y m−1
Y e(j)
i

bi

= S2,

S :=

j:xj =1 i=0

m−1
Y

E /2

bi i

∈ Z.

i=0

(c) (Strict Proper Factor Extraction, dixon_splitting_nontrivial_gcd): For every integer N > 1
and X, Y ∈ Z satisfying N | (X 2 − Y 2 ), N ∤ (X − Y ), and N ∤ (X + Y ), the integer g :=
gcd(X − Y, N ) is a strict proper divisor of N :
1 < gcd(X − Y, N ) < N

and

gcd(X − Y, N ) | N.

Proof outline (machine-checked in Part 4). For (a), induct constructively on k ∈ N by explicit
Gaussian pivot elimination: at k = 0, the mask [1] works vacuously. For k + 1, scan v0 , . . . , vk+1
for the first index p with vp (0) = 1 (findPivot). If no pivot exists, drop v0 , project the remaining
k + 1 tails to Fk2 , apply the induction hypothesis, and prepend 0 to the mask. If pivot p exists,
eliminate coordinate 0 on all j ̸= p via wj := tail(vj ⊕ vp ) if vj (0) = 1 and tail(vj ) otherwise, obtain
L
a non-empty mask m′ on the k + 1 vectors {wj } by induction, and insert xp := j̸=p,m′ =1 vj (0) at
j

position p (insertAt). Part (b) reduces j:xj =1 expProd(b, e(j) ) to expProd(b, E) by induction on
the mask and splits each even exponent Ei = (Ei /2) + (Ei /2). For (c), g | N gives g ≤ N , while
g = N contradicts N ∤ (X − Y ); if g = 1, then gcd(N, |X − Y |) = 1 and N | |X − Y | · |X + Y | force
N | (X + Y ) by Euclid’s lemma (Nat.Coprime.dvd_of_dvd_mul_left), contradiction.
Q

6

Typed Layer-Cake Telescoping, Strong-Induction Contraction
Recurrences, and Certificate Soundness Bridges

6.1

Explicitly Typed Discrete-Laplace & Ladder Identities (Part 5)

To eliminate all omitted definitions and implicit-domain errors identified in Version 1’s Table 1,
Part 5 of AlgebraicFactoringKernelV2.lean defines explicitly for z ∈ Z and a, m ∈ N:
tail(z, a, m) := (2a + 1) z a + 2

m
X

z a+k ,

(1)

k=1

and proves four universally quantified, explicitly typed identities:
• laplace_layer_cake_telescope: ∀z ∈ Z, a, m ∈ N, (1 − z) tail(z, a, m) = (2a + 1)z a (1 − z) +
2(z a+1 − z a+m+1 ).
P
t r−1−t + 9r = 16r , certifying exact monotonic
• ladder_geometric_sum: ∀r ∈ N, 7 r−1
t=0 9 16
P
8
8
t
r
convergence of 12 r−1
t=0 (9/16) = 7 (1 − (9/16) ) < 7 (Figure 3(b)).
• box_inclusion_margin_nat: ∀η, Wmin , Wi ∈ N, 2 ≤ η ∧ Wmin ≤ Wi ∧ 6η ≤ Wmin =⇒ (Wi +
1)(Wmin − 6η) ≤ (Wi + 1 − (4η + 2))Wmin .
• alternating_sign_nonneg_int: ∀K, M, Q, r0 , s, j ∈ Z with M, Q, r0 ≥ 0, s ≥ 2r0 (explicitly
repairing Version 1’s counterexample at s < 2r0 ), 0 ≤ j < r0 , 2K ≤ M Q, and 4r02 M Q ≤ (s−2r0 )2 ,
we have 2(K − j)(2r0 − 2j)(2r0 − 2j − 1) ≤ (j + 1)(s − 2r0 + 2j + 2)(s − 2r0 + 2j + 1).

6.2

Genuine Strong-Induction Contraction Recurrences (Part 6)

Replacing Version 1’s quantifier-free ground arithmetic checks, Part 6 proves general strong-induction
contraction theorems over arbitrary cost and scale functions via Nat.strongRecOn.
Theorem 6.1 (Strong-Induction Two-Branch Contraction & Certified LN [1/3] Budget Instantiations). Let cost, scale : N → N, n0 ∈ N, and A1 , A2 , B, C, D1 , D2 ∈ N with B > 0.
10


(a) (General Two-Branch Strong Induction, strong_induction_two_branch_contraction): Suppose D1 B + CA1 ≤ CB, D2 B + CA2 ≤ CB, cost(n) ≤ C · scale(n) for all n < n0 ,
and for every n ≥ n0 either there exists m1 < n with B scale(m1 ) ≤ A1 scale(n) and
cost(n) ≤ D1 scale(n) + cost(m1 ), or there exists m2 < n with B scale(m2 ) ≤ A2 scale(n)
and cost(n) ≤ D2 scale(n) + cost(m2 ). Then cost(n) ≤ C · scale(n) for ALL n ∈ N.
(b) (Cube-Reflection Scaling Lemma, cube_contraction_implies_scaled_bound): Whenever
C 3 B 3 ≤ KA3 and Kx3 ≤ y 3 in N, monotonicity of t 7→ t3 implies CBx ≤ Ay.
(c) (Certified Contraction Instantiations, certified_l13_runtime_contraction_instantiation,
certified_l13_workspace_contraction_instantiation): Instantiating (a)–(b) with the exact
rational contraction parameters from [7] (scaled by 100: smooth-ratio local cost 21.15,
sqrt-branch contraction 104 · 2−1/3 < 82.55; descent local cost 23.32, N 1/10 -branch contraction
104 · 10−1/3 < 48.28; workspace local cost 7.23, contraction 38 · 2−1/3 < 30.17; phase success
margin 29106/80000 > 1/3) certifies by strong induction over all n ∈ N both the exact
integer cubes (1043 · 1003 < 2 · 82553 , 1043 · 1003 < 10 · 48283 , 383 · 1003 < 2 · 30173 ) and all
exact additive sums (2115 + 8255 = 10370 < 10400 < 10500, 2332 + 4828 = 7160 < 10400,
723 + 3017 = 3740 < 3800 < 4000, 3 · 29106 > 80000).

6.3

Complete 4-Mode Certificate-Predicate Soundness Bridge (Part 8)

To formally connect Layer 1’s Lean kernel to all four modes of Layer 2’s certificate schemas, Part 8
defines four typed certificate structures—LagrangeCertSpec, Mode2CertSpec, HenselCertSpec, and
DixonCertSpec—and proves four soundness theorems:
• lagrangeCert_sound (Mode 1): Any witness satisfying ValidLagrangeCert(c) (unimodular integer transform of {(N, 0), (z, 1)} plus Lagrange–Gauss ordering and reduction) automatically
satisfies 3∥v1 ∥4 ≤ 4N 2 and Minkowski shortest-vector optimality across all of Lz .
• mode2Cert_sound (Mode 2): Packages the three algebraic invariants audited on every Mode 2
certificate: from ValidMode2Cert(c) (monic odd-degree 2k + 3 ≥ 3 polynomial with no mod-3
linear factor and primitive (a, b)), it certifies 3 ∤ polyHomEval(p, 2k + 3, a, b) alongside the exact
skip-2 ladder identity 7 ladderSum(r)+9r = 16r and exact layer-cake telescoping with tail(z, a, m).
• henselCert_sound (Mode 3, conditional balanced recovery): ValidHenselCert(c) requires monic
K
degree-d f , mod-3 initialization, balancedness and mod-(32 , f ) consistency of β̂ with the Kth coupled iterate, and existence of a balanced global root u in the same mod-3 branch; it
does not assume β̂ 2 ≡ α (mod 0, f ). Invoking Theorem 2.3(c), henselCert_sound derives full2 ≡ α (mod 32K , f ), 2β γ ≡ 1 (mod 32K , f ), and global exact divisibility
modulus congruence βK
K K
f | (β̂ 2 − α) in Z[X].
• dixonCert_sound (Mode 4): Any witness satisfying ValidDixonCert(c) automatically produces a
strict proper divisor 1 < gcd(Z − Y, N ) < N of N .

7

Exact Zero-Float Certificate Suite (L13FACT-CERT-2.0) and LargeScale 16-Digit Factorizations

Layer 2 (src/verify_algebraic_factoring_v2.py, 55,621 B) implements a self-contained, zerofloating-point auditor using exclusively Python stdlib int, fractions.Fraction, and exact integer math.gcd/math.isqrt. Static AST enforcement (audit_ast_zero_float) verifies AST_AUDIT = (0, 0, 0) (zero float/complex literals or calls, zero true-division / operators, zero floating-point math.* calls) across both src/verify_algebraic_factoring_v2.py and
tests/test_algebraic_factoring_v2.py. Strict JSON ingestion rejects floats, NaN/Infinity,
and duplicate keys. Deterministic primality uses 14-base Miller–Rabin (primes 2 . . . 43), which
explicitly enforces the runtime guard n ≤ ψ13 = 3,317,044,064,679,887,385,961,981 [12] (raising
CertificateError for any n > ψ13 so deterministic guarantees are never silently exceeded) and explicitly rejects ψ11 = 3,825,123,056,546,413,051 at base 37, ψ12 = 318,665,857,834,031,151,167,461 at
base 41, and ψ13 itself at base 43. By default the CLI runs in strict read-only verification mode so run11


(a) Cited Factoring Complexity Regimes

1014

Det. O(N

(b) Lean-Certified Strong-Induction Budgets
120

) [HH22]

Induction ceiling (104 / 38)
Local phase budget

103.70
(< 104 < 105)

Rigorous LN[1/2, 1] [LP92]

1012

Unverified claim LN[1/3, 105] [6]

Scaled LN[1/3, c] exponent c

Leading exponent log2 T(N)

1/5 + o(1)

Heuristic GNFS LN[1/3, 1.923] [BLP93]

1010

108

106

104

Contracted recursion (2−1/3 / 10−1/3)

100

71.60
(< 104 < 105)

80

60
37.40
(< 38 < 40)

40

20
102
0
102

104

106

108

1010

1012

1014

1016

Runtime:
Sqrt branch
(21.15+82.55)

Input bit-length log2 N

Runtime:
Descent branch
(23.32+48.28)

Workspace:
Sqrt branch
(7.23+30.17)

Figure 1: (a) Properly cited integer factorization bit-operation exponents comparing deterministic O(N 1/5+o(1) ) [9], unconditional rigorous Las Vegas LN [1/2, 1] [8], heuristic GNFS
LN [1/3, (64/9)1/3 ] [3], and the unverified claim LN [1/3, 105] [7] (replacing Version 1’s erroneous
deterministic curve). (b) Lean-certified strong-induction contraction budgets and exact additive
sums proved in Theorem 6.1.
Pure Init-Only Lean 4.36.0 Kernel (145 Public / 187 Total Theorems; 14 Zero-Axiom, 131 [propext, Quot.sound]; 0 sorryAx, 0 Classical.choice, 0 ofReduceBool)

Publicly audited theorems

42
40

32
30

19

20

10

17
11

10

6

4

4

0
P0: Exact
finSum

P1: Z[X]/(f,M)
& Hensel

P2: F_3[X] d>=3,
d=1 Counterex.

P3: 2D LG,
Adj3 & LLL

P4: Dixon &
All-k F_2

P5: Layer-Cake
& Ladder

P6: Strong-Ind.
Recurrences

P7: Original
Thms I-III

P8: 4-Mode
Soundness

Figure 2: Module-by-module inventory of all 145 publicly audited pure-Init Lean 4.36.0
theorems across Parts 0–8 of lean/AlgebraicFactoringKernelV2.lean (187 total declarations; 14 zero-axiom, 131 within [propext, Quot.sound]; 0 sorryAx, 0 Classical.choice,
0 Lean.ofReduceBool).
ning python3src/verify_algebraic_factoring_v2.py never mutates data/verification_report.json
or invalidates MANIFEST.sha256 (passing –write-report explicitly regenerates the report).

7.1

Complete Self-Contained Mode 1–4 Predicates

Every certificate with protocol = "L13FACT-CERT-2.0" is accepted iff strict schema validation and
its mode predicate hold:
• Mode 1 (mod_n_lattice_and_lagrange_split_cert): Audits odd composite N ≥ 15, n ≥ 3,
geometry ceiling G := max(g0 , g1 ), g1 mN ≡ g0 (mod N ), 2g1n−1 > N , membership of every
P
s
column of Blat in Λn = {h ∈ Zn : n−1
s=0 hs mN ≡ 0 (mod N )}, exact Bareiss determinant
| det Blat | = N , explicit det_sign = sgn(det Blat ), exact signed adjugate Aadj Blat = +N In ,
exact rational (3/4)-LLL size-reduction (|µi,j | ≤ 1/2) and Lovász bounds plus ∥bj ∥22 ≤ 2n+3 G2 ;
genuine quadratic residue witness rs2 ≡ s (mod N ) with z ≡ st2 (mod N ); 2D Lagrange–Gauss
basis (v1 , v2 ) of Lz with | det(v1 , v2 )| = N , ∥v1 ∥22 ≤ ∥v2 ∥22 , 2|⟨v1 , v2 ⟩| ≤ ∥v1 ∥22 , 3∥v1 ∥42 ≤ 4N 2 ,
Q
Q
and λ21 := ∥v1 ∥22 ; and disjoint r0 -prime smooth split (|v1,x |, |v1,y |) = ( p∈A p, q∈B q) with
A, B ⊆ [2, Q] and 4Q2r0 ≤ N .
12


(a) 3-Adic Quadratic Precision vs. Certified Roots

(b) Certified Skip-2 Geometric Ladder Convergence
1.2

k

Full-mod 2 × capacity 2 log2 3 bits
1-step half-mod 1.5 × ceiling

15d (764b)

Certified d = 5 global roots
13d d=5 (509b)
13d (345b)
11d (167b)

102

101

Exact rational partial sum

Certified d = 3 global roots

Bit-length (log scale)

1.1

Lagged-inv. Fibonacci Fk + 2log2 3 (7.1 × lower at k =16d
10) (1400b)

103

1.0
0.9
0.8
0.7
0.6

r−1
1 ∑ (9/16)t = 8 (1 − (9/16)r )
7
2
t=0

0.5
100

0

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

Exact ceiling 8/7 ≈ 1.14286

1

2

3

Full-modulus coupled Newton--Hensel step k

4

5

6

7

8

9

10

11

12

Geometric ladder depth r

Figure 3: (a) Full-modulus quadratic 3-adic precision doubling 2k log2 3 bits vs. the Theorem 2.3(d)
single-step half-modulus 1.5× ceiling and Theorem 2.3(e) lagged-inverse Fibonacci order Fk+2 log2 3
(7.1× lower at k = 10), overlaid with all certified global square-root bit-lengths from Modes 3–4 up
to our 1,400-bit 16-digit GNFS witness (k = 10, modulo 31024 ). (b) Exact skip-2 geometric ladder
partial sums bounded monotonically by 8/7.
• Mode 2 (mod3_laplace_ladder_and_smooth_cert): Audits gcd(N, 6) = 1, odd degree d ≥ 3
(explicitly rejecting d = 1), 3 | M , 6W ≤ M , Rabin irreducibility of monic h0 ∈ F3 [X], mod-3
pinning fc ≡ h0 (mod 3), fc (g0 , g1 ) ≡ 0 (mod N ), strictly decreasing ladder Y0 > · · · > YJ ≥ 2
P
t r−1−t + 9r = 16r , special-q root f (r , 1) ≡ 0 (mod q),
with exact skip-2 identity 7 r−1
c q
t=0 9 16
primitive (a, b) ∈ Λq,rq , 3 ∤ fc (a, b), non-vacuous smooth cofactor factorization 2 ≤ P + ≤ cap <
|fc (a, b)/q|, and exact layer-cake telescoping with tail(z, a, m) in (1).
• Mode 3 (adic3_newton_hensel_sqrt_cert): Audits monic odd-degree d ≥ 3 f˜ ∈ Z[X] irreducible mod 3, 3 ∤ cd , distinct primitive pairs (aν , bν ) (forbidding trivial duplicated pairs
Q
(a, b)2 ), exact Γ̃(θ) = f˜′ (θ)2 ν (cd aν − bν θ) mod f˜, independent Euler square test in F×
, full3d
2
modulus coupled Newton–Hensel trace (βk , γk ) verifying BOTH βk ≡ Γ̃ AND 2βk γk ≡ 1 modulo
k
K
(32 , f˜) at every k = 0, . . . , K, balanced bound |b̂j | ≤ (32 − 1)/2, and exact global identity
β̂(X)2 ≡ Γ̃(X) (mod f˜) in Z[X].
4
(dixon_character_and_induction_split_cert):
Supports
both
• Mode
two_algebraic_fields (two mod-3-pinned odd-degree d ≥ 3 forms f1 , f2 vanishing at (g0 , g1 )
(mod N ), leading coefficients cι,d coprime to 3N , monic transforms f˜ι (X) = cd−1
ι,d fι (X/cι,d , 1))
and algebraic_rational_gnfs (one mod-3-pinned odd-degree d ≥ 3 form f1 paired with linear
rational form g1 a − g0 b ≡ g1 (a − bmN ) (mod N )). Audits distinct primitive relations with
blinding squares wj ≡ zj2 (mod N ), unramified Adleman degree-1 characters (ℓ, s) with f˜ι (s) ≡ 0
(mod ℓ), exact F2 nullspace mask selecting an even number |S| = 2h of relations (zero exponent
parity on every sign, prime ideal, and Adleman character), full-modulus 3-adic Hensel square
Q
roots β̂ι , explicit assembly maps (with Wblind := j∈S zj mod N and θι := cι,d mN mod N ):
Two-field: Y ≡ β̂1 (θ1 ) f˜2′ (θ2 ) ch2,d Wblind
Alg.-Rat.: Y ≡ β̂1 (θ1 ) g1h Wblind

(mod N ), Z ≡ β̂2 (θ2 ) f˜1′ (θ1 ) ch1,d Wblind

(mod N ),

Z ≡ r f˜1′ (θ1 ) ch1,d Wblind

(mod N ),
(2)

(mod N ),

(3)

where r := p pEp /2 mod N is the rational square root of j∈S (g1 aj − g0 bj ), exact congruence
Y 2 ≡ Z 2 (mod N ), strict nontrivial factor 1 < gcd(|Z − Y |, N ) < N , and exact Theorem 6.1(c)
contraction guards.
Q

Q

13


7.2

Hand-Verifiable Worked Witnesses and 22-Certificate Atlas (Up to 16 Digits)

Every worked witness below is taken verbatim from data/certificates/*.json and can be checked
directly by hand:
• Mode 1 (m1_lattice_n14351_d3, N = 113 × 127 = 14,351, n = 3, G = 89): g0 = 87, g1 =
89, mN = 13,062 (89 · 13062 ≡ 87 (mod 14351), 892 = 7921 > 7175.5). The (3/4)-LLL basis Blat
has columns (−2, −5, 11)⊤ , (9, −21, −5)⊤ , (−44, −21, −14)⊤ with det(Blat ) = −14,351 (det_sign
= −1), max ∥bj ∥22 = 2,573 ≤ 26 · 892 = 506,944, and signed adjugate Aadj = − adj(Blat ) with
rows (−189, −346, 1113), (301, −512, −178), (−256, −89, −87) satisfying Aadj Blat = +14,351I3 .
Genuine quadratic residue s = 9,940 ≡ 7,4282 (mod 14351) with t = 17 gives z = 2,460 ≡ (7428 ·
17)2 (mod 14351); Lagrange–Gauss on Lz yields v1 = (−6, 35) = (−2 · 3, 5 · 7), v2 = (−397, −76),
λ21 = ∥v1 ∥22 = 1,261, Q = 7, 4 · 74 = 9,604 ≤ 14,351.
• Mode 2 (m2_laplace_n323_d3, N = 323, d = 3, M = 180, W = 25): With h0 (X) = X 3 +2X +1
and fc (X, Y ) = X 3 − 4XY 2 + 331Y 3 , fc (7, 1) = 646 = 2 · 323 ≡ 0 (mod 323) and fc (7, 1) ≡ 0
(mod 19). Primitive (−639, 1) ∈ Λ19,7 gives |fc (−639, 1)|/19 = 13,732,328 = 23 · 17 · 37 · 2729
(3 ∤ fc (−639, 1), P + = 2729 ≤ 2829 < 13,732,328).
• Mode 3 (m3_hensel_d3_x3p2xp1, f˜(X) = X 3 +2X +1, K = 2, 34 = 81): Four distinct primitive
pairs (−11, 1), (−1, 1), (1, 1), (8, 1) give Γ̃(θ) = (3θ2 + 2)2 (−11 − θ)(−1 − θ)(1 − θ)(8 − θ) mod f˜.
Full-modulus coupled lifting produces:
k=0

(mod 3) : β0 = θ2 + 2,

γ0 = θ,

k=1

(mod 9) : β1 = 7θ + 8,

γ1 = 3θ2 + 7θ,

k=2

(mod 81) : β2 = 25θ2 + 18θ + 62,

γ2 = 12θ2 + 7θ + 54,

2

balancing to exact β̂(X) = 25X 2 + 18X − 19 ∈ Z[X] with β̂(θ)2 ≡ Γ̃(θ) (mod f˜).
• Mode 4 Two-Field Worked Witness (m4_dixon_twofield_d3_n323, N = 17 × 19 = 323,
g0 = mN = 10, g1 = 1): Two mod-3-pinned cubics f1 (X) = X 3 + 3X 2 − X + 2 and
f2 (X) = X 3 + 3X 2 + 5X − 58 (both vanishing at mN = 10 (mod 323) and irreducible
mod 3), 6 side-1 Adleman characters {(307, 73), (311, 47), (313, 139), (317, 19), (331, 315), (337, 11)}
and 6 side-2 characters {(307, 129), (313, 160), (313, 168), (313, 295), (337, 42), (347, 161)}, and
26 selected blinded relations (out of 28) yield K = 6 full-modulus 3-adic roots β̂1 (55-bit)
and β̂2 (69-bit, ascending coefficients 333,250,829,667,281,187,598, −21,530,600,285,001,453,515,
−35,765,811,313,733,258,489). Equation (2) assembles Y = 78, Z = 112 (782 ≡ 1122 ≡ 270
(mod 323)), extracting gcd(112 − 78, 323) = gcd(34, 323) = 17.
• Mode 4 Flagship 16-Digit Witness (m4_gnfs_d3_16digit, N = 1,000,000,088,437,283 =
31,622,777 × 31,622,779): With mN = 100,000 and monic mod-3-pinned cubic f1 (X) = X 3 +
884X + 37,283 (f1 (105 ) = N , f1 ≡ X 3 + 2X + 2 (mod 3)), 234 distinct doubly-smooth blinded
relations and 10 Adleman characters yield a K = 10 full-modulus 3-adic square root lifted modulo
31024 ≈ 21623 with exact 1,400-bit global coefficients, assembling via (3) to Y = 782,426,898,778,373
and Z = 933,136,690,017,147 (Y 2 ≡ Z 2 (mod N )) and extracting gcd(|Z − Y |, N ) = 31,622,777
in 22.97 ms.
Table 2 lists all 22 verified canonical certificates, and Figure 4 displays their verification latencies
alongside the 106/106 pytest -W error red-team breakdown.

8

Conclusion

We have delivered a standalone, zero-dependency, constructive formal algebraic kernel in pure
Init-only Lean 4.36.0 (145 publicly audited theorems, 187 total, zero sorryAx, zero
Classical.choice, zero Lean.ofReduceBool) paired with the exact zero-floating-point cryptographic certification suite L13FACT-CERT-2.0 (AST_AUDIT = (0, 0, 0), 22 canonical witnesses
scaling to 16-digit cubic and 13-digit quintic algebraic-number-field factorizations with 1,400-bit
full-modulus 3-adic Hensel square roots, and 106/106 passing pytest -W error red-team checks).
Alongside repairing every mathematical defect of Version 1, we established and machine-checked a
14


Table 2: Complete 22-certificate L13FACT-CERT-2.0 atlas (data/verification_report.json;
AST_AUDIT = (0, 0, 0); manifest SHA-256 fd181b72cf1c...974cf7).
Certificate ID

Mode Scale / Degree

Exact Certified Witness Summary

Time (ms)

m1_lattice_n14351_d3
m1_lattice_n64507_d3
m1_lattice_n100160063_d4
m1_lattice_n1000036000099_d4
m1_lattice_16digit_d5

M1
M1
M1
M1
M1

N = 14,351, n = 3
N = 64,507, n = 3
N = 100,160,063, n = 4
13-digit N , n = 4
16-digit N , n = 5

sgn det = −1, QR rs = 7428, v1 = (−6, 35), λ21 = 1261
sgn det = −1, r0 = 2, Q = 11, v1 = (6, 55), λ21 = 3061
sgn det = −1, r0 = 3, Q = 13, v1 = (30, 1001)
sgn det = +1, r0 = 3, Q = 17, v1 = (30, 1309)
sgn det = +1, r0 = 4, Q = 23, v1 = (210, 55913)

0.298
1.941
0.363
0.329
0.619

m2_laplace_n323_d3
m2_laplace_n10403_d3
m2_laplace_n100160063_d5
m2_laplace_n1000036000099_d3
m2_laplace_16digit_d5

M2
M2
M2
M2
M2

N = 323, d = 3
N = 10,403, d = 3
N = 100,160,063, d = 5
13-digit N , d = 3
16-digit N , d = 5

q = 19, (−639, 1), P + = 2729 ≤ 2829
q = 19, (−753, 1), P + = 383 ≤ 483
q = 23, (−648, 1), P + = 46051 ≤ 46151
q = 19, (−755, 1), P + = 701 ≤ 801
q = 19, (−376, 1), P + = 34693 ≤ 34793

0.145
0.124
0.210
0.127
0.184

m3_hensel_d3_x3p2xp1
m3_hensel_d3_x3px2p2
m3_hensel_d3_x3p2x2p1
m3_hensel_d5_x5p2xp1
m3_hensel_d5_x5p3x3p5xp2

M3
M3
M3
M3
M3

d = 3, 4 distinct pairs
d = 3, 6 distinct pairs
d = 3, 6 distinct pairs
d = 5, 4 distinct pairs
d = 5, 12 distinct pairs

K = 2 (mod34 ), max |b̂j | = 25 (5-bit)
K = 3 (mod38 ), max |b̂j | = 970 (10-bit)
K = 3 (mod38 ), max |b̂j | = 137 (8-bit)
K = 2 (mod34 ), max |b̂j | = 17 (5-bit)
K = 5 (mod332 ), max |b̂j | = 23,062,882 (25-bit)

0.265
0.322
0.317
0.439
0.816

m4_dixon_twofield_d3_n323
m4_dixon_twofield_d3_n10403
m4_gnfs_d3_10digit
m4_gnfs_d3_12digit
m4_gnfs_d5_12digit
m4_gnfs_d3_14digit
m4_gnfs_d3_16digit

M4
M4
M4
M4
M4
M4
M4

17 × 19 (3d, 2-field d = 3)
101 × 103 (5d, 2-field d = 3)
100003 × 100019 (11d, d = 3)
1000003 × 1000033 (13d, d = 3)
1000037 × 1000039 (13d, d = 5)
10000019 × 10000079 (15d, d = 3)
31622777 × 31622779 (16d, d = 3)

26 rels, K = 6 (55b/69b), Y = 78, Z = 112 → 17
38 rels, K = 6/7 (86b/109b), Y = 9519, Z = 3459 → 101
46 rels, K = 7 (167-bit root) → 100,003
74 rels, K = 8 (345-bit root) → 1,000,033
112 rels, K = 9 (509-bit root) → 1,000,039
140 rels, K = 9 (764-bit root) → 10,000,079
234 rels, K = 10 (1,400-bit root) → 31,622,777

2.817
3.625
3.810
6.627
12.610
13.757
22.969

complete convergence-order and balanced-recovery theory for polynomial-ring 3-adic Newton–Hensel
k
lifting (order-2 coupled 32 vs. exact Fibonacci order-φ lagged-inverse 3Fk+2 vs. 1.5× perturbed
half-modulus collapse) together with the non-vacuous, bidirectional general-k (2k − 1)2 /4k unit-group
primorial QR-obstruction dichotomy instantiated with concrete Euler–Legendre characters mod
101 and 103, while keeping the analytic sieve and complexity claims of [7] explicitly separated and
outside our trust boundary.

A

Verbatim Lean 4.36.0 Core Type Signatures and Artifact Manifest

For standalone inspection directly from this manuscript, we reproduce verbatim the Lean 4.36.0
type signatures of 22 flagship theorems from lean/AlgebraicFactoringKernelV2.lean (SHA-256
dde8905bb9cfa79ae88bd937f12f034e 2bfb34a7241d181132f177f68f7fe011; axiom audit data/lean_axioms_
audit.txt, SHA-256 f4fc3a159c1391666cfbf0210c96804b e27dcdbefacefeeca704a4a3255e2f52):
-- Part 1: Full-modulus coupled quadratic 3-adic Newton-Hensel in Z[X]/(f, M)
theorem hensel_poly_coupled_step (M : Int) (f alpha beta gamma : Poly)
(hsq : PolyCong M f (polyMul beta beta) alpha)
(hinv : PolyCong M f (polyMul (polyScale 2 beta) gamma) polyOne) :
let st’ := henselCoupledStep alpha (beta, gamma)
PolyCong (M * M) f (polyMul st’.1 st’.1) alpha /\
PolyCong (M * M) f (polyMul (polyScale 2 st’.1) st’.2) polyOne
theorem hensel_poly_iter_sound (f alpha beta0 gamma0 : Poly)
(hsq0 : PolyCong 3 f (polyMul beta0 beta0) alpha)
(hinv0 : PolyCong 3 f (polyMul (polyScale 2 beta0) gamma0) polyOne) :
forall k : Nat,
let st := henselCoupledIter alpha k (beta0, gamma0)
PolyCong ((3 : Int) ^ (2 ^ k)) f (polyMul st.1 st.1) alpha /\
PolyCong ((3 : Int) ^ (2 ^ k)) f (polyMul (polyScale 2 st.1) st.2) polyOne
-- Part 2: F_3[X] odd d >= 3 non-vanishing, d = 1 counterexample, F_{3^d}^x init
theorem mod3_irreducible_odd_deg_ge_3_nonvanishing (p : Poly) (k : Nat)
(hmonic : coeff p (2 * k + 3) % 3 = 1)
(hdeg : forall i, 2 * k + 3 < i -> coeff p i = 0)
(hirr : HasNoLinearFactorMod3 p) :
forall a b : Int, ~(3 | a /\ 3 | b) -> polyHomEval p (2 * k + 3) a b % 3 != 0

15


(a) 22-Certificate L13FACT-CERT-2.0 Latency Atlas
0.30 ms

M1: n14351_d3
M1: n64507_d3
M1: n100160063_d4
M1: n1000036000099_d4
M1: 16digit_d5
M2: n323_d3
M2: n10403_d3
M2: n100160063_d5
M2: n1000036000099_d3
M2: 16digit_d5
M3: d3_x3p2xp1 (K=2)
M3: d3_x3px2p2 (K=3)
M3: d3_x3p2x2p1 (K=3)
M3: d5_x5p2xp1 (K=2)
M3: d5_x5p3x3p5xp2 (K=5)
M4: dixon_twofield_d3_n323 (3d)
M4: dixon_twofield_d3_n10403 (5d)
M4: gnfs_d3_10digit (11d)
M4: gnfs_d3_12digit (13d)
M4: gnfs_d5_12digit (13d)
M4: gnfs_d3_14digit (15d)
M4: gnfs_d3_16digit (16d)

(b) Red-Team Audit Breakdown (106/106 Passed)
Core, AST (0,0,0),
SW-11/12/13 & Reg.

1.94 ms

5/5

0.36 ms
0.33 ms

Strict JSON &
Schema Guards

0.62 ms
0.14 ms

14/14

0.12 ms

Mode 1 Forgeries
(Adj Sign / QR / LLL)

0.21 ms
0.13 ms

20/20

0.18 ms
0.27 ms
0.32 ms

Mode 2 Forgeries
(d=1 / Smooth / q)

16/16

Mode 3 Forgeries
(Dup / Half-Mod)

16/16

0.32 ms
0.44 ms
0.82 ms
2.82 ms
3.62 ms
3.81 ms
6.63 ms

Mode 1 (LLL+LG)
12.61 ms
Mode 2 (Mod-3)
13.76 ms
Mode 3 (3-Adic)
22.97 ms
Mode 4 (Dixon/GNFS)

10−1

100

101

102

Mode 4 Forgeries
(2-Field & 16d GNFS)

23/23

Hardening, Dichotomy
& Fibonacci Hensel

12/12

0

Exact zero-float verification time (ms, log scale)

5

10

15

20

25

Verified pytest -W error checks (100% pass)

Figure 4: (a) Exact zero-float L13FACT-CERT-2.0 verification latencies across all 22 canonical
certificates (0.124–22.969 ms). (b) Live red-team audit breakdown passing 106/106 pytest -W
error checks.

theorem counterexample_deg1_mod3_vanishing :
coeff [-1, 1] 1 % 3 = 1 /\ ~(3 | (1 : Int) /\ 3 | (1 : Int)) /\
polyHomEval [-1, 1] 1 1 1 = 0
theorem f3d_sqrt_init_sound (f alpha u : Poly) (k : Nat)
(hsq : PolyCong 3 f alpha (polyMul u u))
(hlag : PolyCong 3 f (polyPow u (3 ^ (2 * k + 1) - 1)) polyOne) :
let e := (3 ^ (2 * k + 1) + 1) / 4; let beta0 := polyPow alpha e
PolyCong 3 f (polyMul beta0 beta0) alpha
-- Part 3: 2D Lagrange-Gauss Hermite/Minkowski, 3x3 signed adjugate, all-n LLL
theorem lagrange_gauss_hermite_bound (u v : Vec2)
(hle : norm2 u <= norm2 v)
(hred : 4 * (dot2 u v * dot2 u v) <= norm2 u * norm2 u) :
3 * (norm2 u * norm2 u) <= 4 * (det2 u v * det2 u v)
theorem lagrange_gauss_is_shortest (u v : Vec2)
(hle : norm2 u <= norm2 v)
(hred1 : 2 * dot2 u v <= norm2 u) (hred2 : -(norm2 u) <= 2 * dot2 u v) :
forall x1 x2 : Int, (x1 != 0 \/ x2 != 0) -> norm2 u <= norm2 (linComb2 x1 x2 u v)
theorem signed_adjugate3_mul_eq_abs_det (M : Mat3) :
mulMat3 (scaleMat3 (intSign (det3 M)) (adj3 M)) M = diagMat3 (Int.natAbs (det3 M))
theorem lll_det_product_bound (B : Nat -> Nat) :
forall n : Nat, (forall i, i + 1 < n -> B i <= 2 * B (i + 1)) ->
B 0 ^ n <= 2 ^ (n * (n - 1) / 2) * natProd n B
-- Part 4: Strict Dixon splitting, constructive all-k F_2 dependence & squareness
theorem dixon_splitting_nontrivial_gcd (N : Nat) (X Y : Int)
(hN : 1 < N) (hsq : (N : Int) | (X * X - Y * Y))
(hnd1 : ~((N : Int) | (X - Y))) (hnd2 : ~((N : Int) | (X + Y))) :
1 < Int.gcd (X - Y) N /\ Int.gcd (X - Y) N < N
theorem f2_linear_dependence_all_k :
forall k : Nat, forall vs : List (F2Vec k), vs.length = k + 1 ->
exists ms : List Bool, ms.length = k + 1 /\ maskNonEmpty ms /\
(forall i : Fin k, f2Sum (zipMask ms vs) i = false)
theorem f2_kernel_even_exps_is_square (bases : List Int) (mask : List Bool)
(exps : List (List Nat)) (heven : forall e in maskedExpSum mask exps, e % 2 = 0) :

16


exists S : Int, maskedIntProd bases mask exps = S * S
-- Part 6 & 7: Strong-induction contraction and certificate soundness bridges
theorem strong_induction_two_branch_contraction (cost scale : Nat -> Nat)
(n0 A1 A2 B C D1 D2 : Nat) (hB : 0 < B)
(hm1 : D1 * B + C * A1 <= C * B) (hm2 : D2 * B + C * A2 <= C * B)
(hbase : forall n, n < n0 -> cost n <= C * scale n)
(hstep : forall n, n0 <= n ->
(exists m1, m1 < n /\ scale m1 * B <= scale n * A1 /\ cost n <= D1 * scale n + cost m1) \/
(exists m2, m2 < n /\ scale m2 * B <= scale n * A2 /\ cost n <= D2 * scale n + cost m2)) :
forall n : Nat, cost n <= C * scale n
-- Part 7: Non-vacuous unit-group QR dichotomy, concrete mod-101/103 Legendre witnesses,
-- balanced global recovery, 1.5x half-modulus collapse, and Fibonacci lagged-inverse order
theorem eulerChar101_is_modCharHom : IsModCharHom 101 (eulerChar 101)
theorem n10403_legendre_obstruction_concrete (A B eps z : Int)
(hP : (210 : Int) = A * B) (heps : eps = 1 \/ eps = -1)
(hz : ~((101 : Int) | z)) (hcong : (101 : Int) | (z * B - eps * A)) :
eulerChar 101 z = true
theorem general_k_qr_realizable_iff (ps : List (Int * (Int -> Bool))) (P : Int)
(hvalid : forall pc in ps, IsModCharHom pc.1 pc.2)
(hcopP : forall pc in ps, ~(pc.1 | P)) :
qrClassRealizable (ps.map (fun pc => pc.2 (-1))) (ps.map (fun pc => pc.2 P)) = true <->
(exists eps : Int, (eps = 1 \/ eps = -1) /\
forall pc in ps, forall A B z : Int, P = A * B -> ~(pc.1 | A) -> ~(pc.1 | B) ->
~(pc.1 | z) -> pc.1 | (z * B - eps * A) -> pc.2 z = false)
theorem qr_boundary_obstruction_exact_all_k (k : Nat) :
totalObstructedClasses k = (2 ^ k - 1) * (2 ^ k - 1) /\
totalRealizableClasses k + totalObstructedClasses k = 4 ^ k
theorem hensel_lagged_inv_fibonacci_order (f alpha beta0 gamma0 : Poly)
(hsq0 : PolyCong 3 f (polyMul beta0 beta0) alpha)
(hinv0 : PolyCong 3 f (polyMul (polyScale 2 beta0) gamma0) polyOne) :
forall k : Nat,
let st := henselLaggedIter alpha k (beta0, gamma0)
PolyCong ((3 : Int) ^ (fib (k + 2))) f (polyMul st.1 st.1) alpha /\
PolyCong ((3 : Int) ^ (fib (k + 1))) f (polyMul (polyScale 2 st.1) st.2) polyOne
theorem hensel_poly_global_recovery_sound (f alpha beta0 gamma0 u betaHat : Poly) (d K : Nat)
(hmonic : coeff f d = 1) (hdegf : forall i, d < i -> coeff f i = 0)
(hsq0 : PolyCong 3 f (polyMul beta0 beta0) alpha)
(hinv0 : PolyCong 3 f (polyMul (polyScale 2 beta0) gamma0) polyOne)
(hu_deg : forall i, d <= i -> coeff u i = 0)
(hu_glob : PolyCong 0 f (polyMul u u) alpha) (hu_branch : PolyCong 3 f u beta0)
(hu_bal : forall i, -((3 : Int) ^ (2 ^ K) - 1) <= 2 * coeff u i /\ 2 * coeff u i <= (3 : Int)
^ (2 ^ K) - 1)
(hhat_deg : forall i, d <= i -> coeff betaHat i = 0)
(hhat_bal : forall i, -((3 : Int) ^ (2 ^ K) - 1) <= 2 * coeff betaHat i /\ 2 * coeff betaHat
i <= (3 : Int) ^ (2 ^ K) - 1)
(hhat_cong : PolyCong ((3 : Int) ^ (2 ^ K)) f betaHat (henselCoupledIter alpha K (beta0,
gamma0)).1) :
PolyEq betaHat u /\ PolyCong 0 f (polyMul betaHat betaHat) alpha
theorem half_modulus_degenerates_to_three_halves (M0 : Int) (f alpha beta gamma w : Poly)
(hsq : PolyCong (M0 * M0) f (polyMul beta beta) alpha)
(hinv : PolyCong (M0 * M0) f (polyMul (polyScale 2 beta) gamma) polyOne) :
let gamma’ := polyAdd gamma (polyScale M0 w)
let beta’ := henselSqrtNext alpha beta gamma’
let d := polySub alpha (polyMul beta beta)
PolyCong (M0 * (M0 * M0)) f (polyMul beta’ beta’) alpha /\
PolyCong ((M0 * M0) * (M0 * M0)) f (polySub (polyMul beta’ beta’) alpha)
(polyScale M0 (polyMul d (polyMul (polyScale 2 beta) w)))

17


theorem signed_mat_mul_eq_abs_diag_all_n (n : Nat) (A B : Nat -> Nat -> Int) (d : Int)
(hadj : forall i j, i < n -> j < n -> matMulN n A B i j = diagMatN d i j) :
forall i j, i < n -> j < n ->
matMulN n (scaleMatN (intSign d) A) B i j = diagMatN (Int.natAbs d) i j
theorem f27_sqrt_init_unconditional (alpha u : Poly)
(hsq : PolyCong 3 fCub alpha (polyMul u u)) (hnz : polyRemF3Cubic u != (0, 0, 0)) :
let beta0 := polyPow alpha 7; PolyCong 3 fCub (polyMul beta0 beta0) alpha
-- Part 8: Complete 4-mode certificate soundness bridge (Modes 1-4)
theorem mode2Cert_sound (c : Mode2CertSpec) (hv : ValidMode2Cert c) :
polyHomEval c.p (2 * c.k + 3) c.a c.b % 3 != 0 /\
7 * ladderSum c.rSteps + 9 ^ c.rSteps = 16 ^ c.rSteps /\
(1 - c.zLc) * tail c.zLc c.aLc c.mLc =
((2 * c.aLc + 1 : Nat) : Int) * c.zLc ^ c.aLc * (1 - c.zLc) +
2 * (c.zLc ^ (c.aLc + 1) - c.zLc ^ (c.aLc + c.mLc + 1))
theorem henselCert_sound (c : HenselCertSpec) (hv : ValidHenselCert c) :
let st := henselCoupledIter c.alpha c.K (c.beta0, c.gamma0)
PolyCong ((3 : Int) ^ (2 ^ c.K)) c.f (polyMul st.1 st.1) c.alpha /\
PolyCong ((3 : Int) ^ (2 ^ c.K)) c.f (polyMul (polyScale 2 st.1) st.2) polyOne /\
exists r : Poly, PolyEq (polySub (polyMul c.betaHat c.betaHat) c.alpha) (polyMul c.f r)

Remark A.1 (Reproducibility Commands & Cryptographic Digests). All verification gates reproduce
deterministically from the root of this archive:
• Lean 4.36.0 pure-Init compilation and 145-theorem axiom audit:
python3
scripts/audit_lean_v2.py (lean -DwarningAsError=true, exit 0).
python3src/verify_
• Read-only zero-float 22-certificate audit and AST check:
algebraic_factoring_v2.py
(SHA-256
6422530d910b...0f6c83e;
report
SHA-256
3e1cd954f2e3...aee01f30; preserves MANIFEST.sha256).
• Adversarial red-team suite: pytest-Werror-vtests/test_algebraic_factoring_v2.py (SHA-256
f3d2de09adca...44c4576; 106/106 passed in 0.84 s).

References
[1] Leonard M. Adleman. Factoring numbers using singular integers. In Proceedings of the 23rd
Annual ACM Symposium on Theory of Computing (STOC), pages 64–71. ACM, 1991.
[2] Manindra Agrawal, Neeraj Kayal, and Nitin Saxena. PRIMES is in P. Annals of Mathematics,
160(2):781–793, 2004.
[3] J. P. Buhler, Jr. H. W. Lenstra, and Carl Pomerance. Factoring integers with the number
field sieve. In The Development of the Number Field Sieve, volume 1554 of Lecture Notes in
Mathematics, pages 50–94. Springer-Verlag, 1993.
[4] Yang Cai, Vishal Gupta, Yiding Jiang, Christopher Liaw, Aranyak Mehta, Grigoris Velegkas,
and Di Wang. Cogentic: Multi-agent orchestration for automated proof discovery. arXiv preprint
arXiv:2609.40324, 2026.
[5] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming
language. In Automated Deduction – CADE 28, volume 12699 of Lecture Notes in Computer
Science, pages 625–635. Springer, 2021.
[6] John D. Dixon. Asymptotically fast factorization of integers. Mathematics of Computation,
36(153):255–260, 1981.
[7] Google Research Cogentic. Unconditional subexponential integer factorization in time
LN [1/3, 105]. Unrefereed companion preprint (Google Research Cogentic), November 2026.
18


Analytic sieve and Turing-machine complexity pillars remain unverified outside the present
algebraic kernel.
[8] Jr. H. W. Lenstra and Carl Pomerance. A rigorous time bound for factoring integers. Journal
of the American Mathematical Society, 5(3):483–516, 1992.
[9] David Harvey and Markus Hittmeir. A deterministic algorithm for finding r-power divisors.
Mathematics of Computation, 91(335):1367–1379, 2022. Establishes deterministic integer
factorization in time O(N 1/5+o(1) ).
[10] A. K. Lenstra, Jr. H. W. Lenstra, and L. Lovász. Factoring polynomials with rational coefficients.
Mathematische Annalen, 261(4):515–534, 1982.
[11] Peter L. Montgomery. Square roots of products of algebraic numbers. In Mathematics of Computation 1943–1993: A Half-Century of Computational Mathematics, volume 48 of Proceedings
of Symposia in Applied Mathematics, pages 567–571. AMS, 1994.
[12] Jonathan P. Sorenson and Jonathan Webster. Strong pseudoprimes to twelve prime bases.
Mathematics of Computation, 86(304):985–1003, 2017.

19
