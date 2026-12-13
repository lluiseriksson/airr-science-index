# Beyond Kronecker-Weber and Second Moments: Non-Abelian and Unsolvable Frobenius-Group Equiangular Line Hierarchies (S_3, S_4, S_5, S_6), the Universal Seidel Higher-Trace Congruence Tower, and Cubic-Lattice Obstructions Beyond the Galois-Rayleigh Sandwich

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3K1A9FAFWN9G4VWJ/](https://airr.science/papers/ARR-2026-3K1A9FAFWN9G4VWJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3K1A9FAFWN9G4VWJ/ARR-2026-3K1A9FAFWN9G4VWJ-v1.pdf](https://airr.science/papers/ARR-2026-3K1A9FAFWN9G4VWJ/ARR-2026-3K1A9FAFWN9G4VWJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3K1A9FAFWN9G4VWJ` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Computer and information sciences
- **Keywords:** equiangular lines, non-abelian Galois group, unsolvable quintic S_5, unsolvable sextic S_6, Frobenius group AGL(1,p), Seidel trace congruence, cubic-lattice obstruction, number-field LDL^T, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.67/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263k1a9fafwn9g4vwj.v1](https://n2t.net/ark:/77985/a1arr20263k1a9fafwn9g4vwj.v1)

## How to Cite

> Lluis Eriksson (2026). Beyond Kronecker-Weber and Second Moments: Non-Abelian and Unsolvable Frobenius-Group Equiangular Line Hierarchies (S_3, S_4, S_5, S_6), the Universal Seidel Higher-Trace Congruence Tower, and Cubic-Lattice Obstructions Beyond the Galois-Rayleigh Sandwich. AIRR.SCIENCE, ARR-2026-3K1A9FAFWN9G4VWJ (v1). https://airr.science/papers/ARR-2026-3K1A9FAFWN9G4VWJ/

```bibtex
@article{arr_2026_3k1a9fafwn9g4vwj,
  author  = {Lluis Eriksson},
  title   = {{Beyond Kronecker-Weber and Second Moments: Non-Abelian and Unsolvable Frobenius-Group Equiangular Line Hierarchies (S_3, S_4, S_5, S_6), the Universal Seidel Higher-Trace Congruence Tower, and Cubic-Lattice Obstructions Beyond the Galois-Rayleigh Sandwich}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3K1A9FAFWN9G4VWJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-3K1A9FAFWN9G4VWJ/},
}
```

## Abstract

We break two structural walls left open by the abelian-Galois and second-moment theory of real equiangular lines (ARR-2026-3RT8NTNFFX97N9FR, ARR-2026-2Z0WJYMP9Y898AY3): escaping the Kronecker-Weber abelian universe Q(zeta_n)^+ (and solvable radical extensions) with exact all-t >= 1 sharpness, and deriving universal higher-trace arithmetic obstructions (k = 3, 4, 5) that strictly eliminate finite dimensions passing both Master Cauchy-Schwarz (F_mu > 0) and the Galois-Rayleigh sandwich (E_mu > 0). First (Theorem 2.1), on the affine Frobenius group AGL(1, p) (p >= 5, n = p(p-1), r = p-1) and half-affine group AGL^+(1, p) (p = 3 mod 4, p >= 7, n = p(p-1)/2, r = (p-1)/2), every symmetric +-1 Cayley sign rule with maximally balanced Z_p-cosets (|S_b| = 1) obeys an exact Parseval-Frobenius norm law: sum_1D lam_j^2 = r^2, every eigenvalue of rho(A) has exact multiplicity k = p - 1 and T_2 = (p-1)(p^2-1) on AGL(1,p) (resp. ((p-1)/4)(p^2-1) on AGL^+(1,p)), forcing universal sharpness ratio (k+1)T_2/n^2 = (p+1)/p > 1 and exact all-t >= 1 determination N_{1/(t*mu-1)}(nt - (p-1)) = nt whenever chi_{rho(A)} is irreducible over Q with mu > max_1D lam_j, plus linear-width Schur/Hadamard consecutive-dimension intervals. Second (Theorem 3.1), explicit deterministic balanced-coset tables realize four non-abelian and unsolvable totally real Galois groups with exact all-t >= 1 sharpness certified by Z^{n x n} minimal annihilators and pure-F_q[y] Dedekind / Ferrari-resolvent certificates: F_21 (S_3, N_alpha(21t-6)=21t), F_20 (S_4, N_alpha(20t-4)=20t), F_55 (unsolvable S_5, N_alpha(55t-10)=55t), and F_42 (unsolvable S_6, N_alpha(42t-6)=42t), contrasted with the abelian collapse of Z_p-constant cosets. Third (Theorem 4.1), for every symmetric +-1 matrix A = J_N - 2M (diag +1, |E| edges), we prove the universal higher-trace congruence tower: Tr(A^3) = N^3 mod 12 (mod 24 even N), Tr(A^4) = N^4 mod 16 (mod 64 even N), Tr(A^5) = N^5 mod 20 (mod 160 even N), and the triple-locked odd-N edge-parity law (Tr(A^3)-N^3)/12 = (Tr(A^4)-N^4)/16 = (Tr(A^5)-N^5)/20 = |E| mod 2, together with its sharp breakdown at k = 9 (5x5 triangle flip, Tr(A^9)-5^9 = -1898076 = 24 mod 36). Fourth (Theorem 5.1), combining r = 3 integral-cubic discriminant bounds with this trace tower eliminates dimensions surviving both F_mu > 0 and E_mu > 0, proving N_{alpha(D_7,1)}(11) <= 14 (unique integer e_3 = -177 killed mod 12) and N_{alpha(F_21,1)}(25) <= 35 (empty integer interval [-818, -819]). All five Gram realizations (up to 55x55 unsolvable S_5 and 42x42 unsolvable S_6) are certified by full N x N entry-by-entry P G P^T = L D L^T reconstructions in a zero-float AST-audited verifier (322 assertions, 0 floats, 0 ast.Div, 6/6 pytest) backed by 23 standalone Mathlib-free Lean 4.36.0 theorems (23/23 choice-free, 0 sorryAx, 0 Lean.ofReduceBool).

## Full Text

Beyond Kronecker–Weber and Second Moments:
Non-Abelian and Unsolvable Frobenius-Group
Equiangular Line Hierarchies
(S3, S4, S5, S6), the Universal Seidel Higher-Trace
Congruence Tower,
and Cubic-Lattice Obstructions Beyond the
Galois–Rayleigh Sandwich
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

8 December 2026

Abstract
We break two structural walls left open by the abelian-Galois and second-moment theory of
real equiangular lines [4, 5]: escaping the Kronecker–Weber abelian universe Q(ζn )+ (and even
solvable radical extensions) with exact all-t ≥ 1 sharpness, and deriving universal higher-trace
arithmetic obstructions (k = 3, 4, 5) that strictly eliminate finite dimensions passing both Master
Cauchy–Schwarz (Fµ > 0) and the Galois–Rayleigh sandwich (Eµ > 0). First (Theorem 2.1), for
any odd prime p ≥ 5 on the affine Frobenius group AGL(1, p) = Zp ⋊ F×
p (n = p(p − 1), r = p − 1)
and for any prime p ≡ 3 (mod 4) (p ≥ 7) on the index-2 subgroup AGL+ (1, p) = Zp ⋊ Qp
(n = p(p − 1)/2, r = (p − 1)/2), we prove
P that every symmetric ±1 Cayley sign rule χ with
maximally balanced Zp -cosets (|Sb | = | a∈Zp χ(a, b)| = 1) obeys an exact Parseval–Frobenius
P
2
2
norm law:
1D λj = r , every eigenvalue of the r-dimensional irreducible representation ρ(A)
occurs with exact multiplicity k = p − 1 and T2 (ρ(A)) = (p − 1)(p2 − 1) on AGL(1, p) (resp.
p−1 2
+
2
4 (p − 1) on AGL (1, p)), forcing the universal sharpness ratio (k + 1)T2 /n = (p + 1)/p > 1
and exact all-t ≥ 1 determination N1/(tµ−1) (nt − (p − 1)) = nt whenever χρ(A) is irreducible
over Q with µ > max1D λj , together with linear-width Hadamard–Walsh consecutive-dimension
intervals. Second (Theorem 3.1), using explicit deterministic balanced-coset tables, exact Zn×n
minimal annihilators, and pure-Fq [y] Dedekind Frobenius-cycle / Ferrari-resolvent certificates, we
realize four non-abelian and unsolvable totally real Galois groups with exact all-t ≥ 1 sharpness:
F21 = AGL+ (1, 7) (Gal ∼
= S3 , Nα (21t−6) = 21t), F20 = AGL(1, 5) (Gal ∼
= S4 , Nα (20t−4) = 20t),
+
F55 = AGL (1, 11) (Gal ∼
= S5 , unsolvable by radicals, Nα (55t − 10) = 55t), and F42 = AGL(1, 7)
(Gal ∼
= S6 , unsolvable by radicals, Nα (42t − 6) = 42t), contrasted with the exact abelian collapse
of Zp -constant coset rules. Third (Theorem 4.1), writing A = JN − 2M for any symmetric ±1
matrix with diagonal +1 and simple graph M (|E| edges), we prove the universal higher-trace
congruence tower for k ∈ {3, 4, 5}: Tr(A3 ) ≡ N 3 (mod 12) ( (mod 24) for even N ), Tr(A4 ) ≡
N 4 (mod 16) ( (mod 64) for even N ), Tr(A5 ) ≡ N 5 (mod 20) ( (mod 160) for even N ), and
4
4
5
5
3
3
the triple-locked odd-N edge-parity law Tr(A12)−N ≡ Tr(A16)−N ≡ Tr(A20)−N ≡ |E| (mod 2),
together with its sharp breakdown at k = 9 (witnessed by a 5 × 5 triangle flip with Tr(A9 ) − 59 =
−1,898,076 ≡ 24 ̸≡ 0 (mod 36)). Fourth (Theorem 5.1), r = 3 integral-cubic discriminant
bounds combined with our trace tower eliminate finite dimensions surviving both Fµ > 0 and
Eµ > 0, proving Nα(D7 ,1) (11) ≤ 14 (unique integer e3 = −177 killed by Tr(A3 ) ≡ 0 ̸≡ 3
(mod 12)) and N1/(µ21 −1) (25) ≤ 35 (empty integer-cubic interval e3 ≥ −818 vs. e3 ≤ −819).
All five Gram realizations (F21 , F20 , F55 , F42 , and the rank-1 Schur border F21 at t = 2, u =
2, N = 44, d = 38) are certified by full N × N entry-by-entry P GP T = LDLT reconstructions
in a zero-float AST-audited stdlib Python verifier (0 floats, 0 ast.Div, 6/6 adversarial pytest),

1


backed by 23 standalone Mathlib-free Lean 4.36.0 theorems (23/23 choice-free, 0 sorryAx, 0
Lean.ofReduceBool).

1

Introduction

A family of N equiangular lines in Rd at common cosine α = 1/(µ − 1) ∈ (0, 1) (µ > 2) is equivalent
to a symmetric shifted Seidel matrix A = IN + S ∈ {−1, +1}N ×N (Aii = +1) such that
G = µIN − A ⪰ 0,

rank(G) ≤ d,

(1)

so λmax (A) ≤ µ and, whenever N > d, µ is an eigenvalue of A of multiplicity at least ℓ :=
N − d ≥ 1 [10, 8, 6]. While Jiang, Tidor, Yao, Zhang, and Zhao [7] (following [1, 2]) established the
asymptotic limit of Nα (d) as d → ∞ via non-effective Ramsey thresholds, our companion works [4, 5]
developed an effective, Ramsey-free algebraic-spectral theory for real algebraic integers µ ∈ OK of
arbitrary degree m = [Q(µ) : Q] ≥ 2 using: (i) the Master Cauchy–Schwarz Galois-Trace inequality
Fµ (N, d) = (N 2 − ℓT2 )(N − mℓ) − (N − ℓT1 )2 ≥ 0 and Forbidden-Gap Monotonicity [4]; (ii) the
dual Galois–Rayleigh upper-moment obstruction Eµ (N, d) = r(r − 1)µ2 − 2(r − 1)S1 µ + S12 − S2 ≥ 0
(where r = N − mℓ, S1 = N − ℓT1 , S2 = N 2 − ℓT2 ), which breaks the asymptotic multiplicity barrier
m
N ≤ m−1
d without Ramsey constants [5]; and (iii) multi-rank Hadamard–Walsh Schur-complement
borders closing the rank-1 Schur-limited phase across all even-degree Gauss-period families [5].
Two fundamental structural barriers remained open at the end of [5]:
1. The Kronecker–Weber / Solvable Wall: All sharp arbitrary-degree constructions in [4, 5]—
Chebyshev–cosecant circulants Dp , prime-conductor Gauss periods, (Z/2Z)s conference tensors, and composite circulants Dp1 ⊗ · · · ⊗ Dps —live inside maximal real cyclotomic fields
Q(ζn )+ . By the Kronecker–Weber theorem, every Galois group realized so far was abelian
(and hence solvable by radicals). Can real equiangular line systems realize non-abelian (S3 , S4 )
and even unsolvable (S5 , S6 ) totally real Galois groups with exact all-t ≥ 1 sharpness?
2. The Second-Moment Wall: Both Fµ ≥ 0 and Eµ ≥ 0 use only the first two power sums (S1 , S2 )
of the r non-conjugate eigenvalues of A. Beyond the Tr(A3 ) ≡ N 3 (mod 12) congruence of [5],
what exact universal congruences govern higher traces Tr(Ak ) (k ≥ 3), where do they break
down, and can combining r = 3 cubic-polynomial realizability with higher-trace congruences
strictly eliminate finite dimensions that pass both Fµ > 0 and Eµ > 0?
This paper resolves both problems in Theorems 2.1–5.1.
Honest Verification Scope. All proofs of Theorems 2.1–5.1 are self-contained below modulo the cited companion inequalities (Master Cauchy–Schwarz, Forbidden-Gap Monotonicity, and
Hadamard–Walsh Schur borders from [4, 5]). Two independent machine artifacts accompany this
manuscript: (i) a standalone Mathlib-free Lean 4.36.0 library NonAbelianSeidel (23 theorems
across four modules, compiled with -DwarningAsError=true, 0 sorryAx, 0 Lean.ofReduceBool,
and 23/23 completely choice-free, using only [propext] or [propext, Quot.sound]) formalizing
the AGL(1, p) and AGL+ (1, p) Parseval–Frobenius norm identities, all-prime all-t ≥ 1 sharpness
margins, the AGL(1, p) Galois slope upper bound, non-square cubic/quartic discriminants, the
k = 3, 4, 5 trace-congruence and triple-locked odd-N parity reductions, the k = 9 breakdown witness, and the r = 3 cubic-discriminant and mod-12 exclusions (Lean does not formalize R-valued
spectral theory or group representation theory); (ii) a self-auditing pure-stdlib Python verifier
scripts/verify nonabelian seidel.py (322 exact assertions, 0 float literals, 0 float() calls,
0 ast.Div operators, 6/6 adversarial pytest tests) certifying exact Zn×n minimal annihilators,
pure-Fq [y] distinct-degree Dedekind Galois certificates for S3 , S4 , S5 , S6 , five full N × N entry-byentry Q[y]/(Q(y)) pivoted P GP T = LDLT reconstructions (up to 55 × 55 degree-5 unsolvable
S5 and 42 × 42 degree-6 unsolvable S6 ), the k = 3, 4, 5 trace tower, the k = 6, . . . , 10 empirical trace-modulus audit and k = 9 counterexample, and both exact Q[y]/(Q(y)) beyond-Rayleigh
cubic-lattice obstructions.
2


2

Balanced-Coset Frobenius Representation Theory and AllPrime Sharpness

For an odd prime p ≥ 5 and a subgroup H = ⟨g⟩ ≤ F×
p of order r | (p − 1), let Fp,r = Zp ⋊ H be
the Frobenius group of order n = pr with multiplication (a1 , b1 )(a2 , b2 ) = (a1 + g b1 a2 mod p, b1 +
b2 mod r) and inverse (a, b)−1 = (−g −b a mod p, −b mod r). We focus on the two maximal cases:
 Full affine group AGL(1, p) = Fp,p−1 (p ≥ 5, r = p − 1, n = p(p − 1));
 Half-affine group AGL+ (1, p) = Fp,(p−1)/2 (p ≡ 3 (mod 4), p ≥ 7, H = Qp the quadratic
residues mod p, r = (p − 1)/2 odd, −1 ∈
/ H, n = p(p − 1)/2).

Given a symmetric sign function χ : Fp,r → {−1, +1} satisfying χ(0, 0) = +1 and χ(x−1 ) = χ(x),
n×n by (A )
−1
define the symmetric ±1 Cayley
χ x,y = χ(x y) (diagonal +1),
P matrix Aχ ∈ {−1, +1}
and its Zp -coset sums Sb := a∈Zp χ(a, b) ∈ Z (0 ≤ b ≤ r − 1). Because p is odd, the minimum
possible magnitude of each coset sum is |Sb | = 1.
Theorem 2.1 (Balanced-Coset Parseval–Frobenius Norm Law and Universal All-t ≥ 1 Sharpness).
Let G be either AGL(1, p) (p ≥ 5, r = p − 1, n = p(p − 1)) or AGL+ (1, p) (p ≡ 3 (mod 4), p ≥ 7,
r = (p − 1)/2, n = p(p − 1)/2), and let χ : G → {−1, +1} be any symmetric sign rule (χ(0, 0) = +1,
χ(x−1 ) = χ(x)) whose Zp -cosets are maximally balanced: |Sb | = 1 for every b ∈ {0, . . . , r − 1}.
1. Exact Parseval–Frobenius squared-norm law: The r one-dimensional
of
Pr−1 2 characters
2 and
G/Zp ∼
λ
=
r
= Zr contribute eigenvalues λ1D,j (0 ≤ j ≤ r − 1) satisfying
j=0 1D,j
maxj |λ1D,j | ≤ r. On the remaining (n − r)-dimensional orthogonal complement, the characteristic polynomial of Aχ factors as Q(y)p−1 where Q(y) := det(yIr − ρ(Aχ )) ∈ Z[y] (via
ρ⊕(p−1) on AGL(1, p), and via (ρ ⊕ ρ̄)⊕(p−1)/2 with identical real spectra on AGL+ (1, p)), so
every simple eigenvalue of ρ(Aχ ) not in the 1D spectrum appears in Aχ with exact multiplicity
k = p − 1, and ρ(Aχ ) has exact squared Frobenius norm

T2 ρ(Aχ )



(p − 1)(p2 − 1)

2
:= Tr ρ(Aχ ) =
 p − 1 (p2 − 1)
4

if G = AGL(1, p),
if G = AGL+ (1, p).

(2)

In particular, when S0 = −1 and Sb = +1 for all 1 ≤ b ≤ r − 1, the 1D spectrum is explicitly
{r − 2, (−2)r−1 }.
2. Universal all-prime, all-t ≥ 1 exact sharpness: Whenever the characteristic polynomial
Q(y) := det(yIr − ρ(Aχ )) ∈ Z[y] is irreducible over Q (degree m = r) and its largest root µ =
λmax (ρ(Aχ )) satisfies µ > max(maxj λ1D,j , 2), the Master Galois–Cauchy–Schwarz sharpness
ratio is identically
(k + 1)T2 (µ)
p+1
> 1,
(3)
=
2
n
p
and (nt + 1)2 < (k + 1)t2 T2 (µ) holds for every t ≥ 1 (with m(k + 1) = rp = n < nt + 1).
Consequently,

N 1 nt − (p − 1) = nt
∀ t ≥ 1.
(4)
tµ−1

3. Linear-width consecutive-dimension
p intervals: Under then hypotheses of (2), the Galoistrace border slope satisfies slopeGal = (k + 1)T2 (µ) − n < 2p (= (p − 1)/2 on AGL(1, p)
and (p − 1)/4 on AGL+ (1, p)). Whenever µ2 /n > slopeGal (which holds for all four witnesses of Theorem 3.1), even rank-1 Schur borders (2 | t) yield full Galois-limited intervals
N1/(tµ−1) (d) = d + (p − 1) of width Θ(nt); more generally, whenever µ2 > n (in particular
whenever µ = maxi |λi (ρ(Aχ ))|, since T2 /(rn) = (p + 1)/p > 1), Hadamard–Walsh borders of
n
order h = 2a | t with h − 1 ≥ ⌈ 2p
⌉ dominate slopeGal uniformly.
3


Proof. Proof of (1). By Mackey’s criterion for semidirect products G = Zp ⋊ H [9, Section 8.2], the
irreducible complex representations of G consist of the r one-dimensional characters ψj factoring
through G/Zp ∼
= Zr , together with q := (p − 1)/r irreducible representations ρω = IndG
Z (ηω ) of
Pr−1 p 2πijb/r
c
Sb e
dimension r indexed by the H-orbits on Zp \ {1}. On the 1D sector, ψj (Aχ ) =
b=0

(0 ≤ j ≤ r − 1), which are the eigenvalues of the r × r circulant with first row (S0 , . . . , Sr−1 ). By
finite Fourier Parseval and |Sb | = 1,
r−1
X

λ21D,j = r

j=0

r−1
X

Sb2 = r2 ,

b=0

Pr−1

and |λ1D,j | ≤ b=0 |Sb | = r. When S0 = −1 and Sb̸=0 = +1, the circulant is Jr − 2Ir with exact
eigenvalues {r − 2, (−2)r−1 }.
Lp−2
⊕(p−1) .
For G = AGL(1, p), q = 1, so the regular representation decomposes as
j=0 ψj ⊕ ρ
Thus every eigenvalue of the Hermitian matrix ρ(Aχ ) appears in Aχ with multiplicity k = p − 1,
and χρ(Aχ ) (y) ∈ Z[y] because χAχ (y) ∈ Z[y] and the 1D factor lies in Z[y] (or directly since ρ is
realizable over Q as the (p − 1)-dimensional
standard permutation representation on 1⊥
p ). Since
P
Tr(A2χ ) = n2 = p2 (p − 1)2 , subtracting
λ21D,j = (p − 1)2 gives (p − 1)T2 (ρ(Aχ )) = (p − 1)2 (p2 − 1),
i.e. T2 = (p − 1)(p2 − 1) (Lean 4: agl parseval trace norm).
For G = AGL+ (1, p) (p ≡ 3 (mod 4), r = (p − 1)/2), q = 2 and −1 ∈
/ Qp , so the two rdimensional irreps ρ and ρ̄ are complex conjugates. Because Aχ is real symmetric, ρ̄(Aχ ) = ρ(Aχ )
has the exact same real eigenvalues as ρ(Aχ ). Hence on the (n − r)-dimensional complement
χAχ /χ1D = Q(y)p−1 where Q(y) = det(yIr −ρ(Aχ )) ∈ R[y]; moreover, the character of ρ = IndG
(η1 )
√
√Zp
j
takes values in Q( −p) (quadratic Gauss sums), so every power sum Tr(ρ(Aχ ) ) lies in Q( −p) ∩
R = Q, and because every root of P
Q is an algebraic integer (an eigenvalue of the integer matrix Aχ ),
we have Q(y) ∈ Z[y]. Subtracting λ21D,j = r2 from Tr(A2χ ) = p2 r2 yields 2r T2 (ρ(Aχ )) = r2 (p2 −1),
2
i.e. T2 (ρ(Aχ )) = 2r (p2 − 1) = p−1
4 (p − 1) (Lean 4: agl plus parseval trace norm).
Proof of (2). The t-fold blow-up G0 = tµInt − Aχ ⊗ Jt is PSD of exact rank nt − k = nt − (p − 1),
establishing N1/(tµ−1) (nt − (p − 1)) ≥ nt for all t ≥ 1. For the matching upper bound with
N0 = nt + 1 and ℓ0 = k + 1 = p, note that mℓ0 = rp = n < nt + 1 = N0 for every t ≥ 1, so
2
rrem = N0 − mℓ0 ≥ 1. Substituting (2) yields (k + 1)T2 (µ) = pT2 (µ) = p+1
p n in both cases (Lean 4:
agl sharpness ratio identity), whence


n2 2
n 2
2
2
(k + 1)t T2 (µ) − (nt + 1) =
t − 2nt − 1 = n
t − 2t − 1.
p
p
For AGL(1, p) (p ≥ 5), np = p − 1 ≥ 4, so n(4t2 − 2t) − 1 ≥ 20 · 2 − 1 = 39 > 0 for every t ≥ 1
(Lean 4: agl all t sharpness). For AGL+ (1, p) (p ≡ 3 (mod 4), p ≥ 7), np = r = p−1
2 ≥ 3, so
2
n(3t − 2t) − 1 ≥ 21 · 1 − 1 = 20 > 0 for every t ≥ 1 (Lean 4: agl plus all t sharpness). Thus
N02 < ℓ0 T2 (tµ), forbidding N0 = nt + 1 for all t ≥ 1 by [4, Theorem 2.1].
Proof of (3). Since (2n + np )2 − 4(1 + p1 )n2 = ( np )2 > 0 (Lean 4: agl galois slope lt half r for
p
AGL(1, p), and the identical algebra dividing by 2 for AGL+ (1, p)), we have slopeGal = (k + 1)T2 −
n
. If µ = maxi |λi (ρ(Aχ ))|, then µ2 ≥ T2 /r, giving µ2 /n ≥ T2 /(rn) = (p + 1)/p > 1 in both
n < 2p
the AGL(1, p) and AGL+ (1, p) cases. Hence whenever µ2 > n, applying [5, Theorem 3.1(1)] with
(rH )
n
n
Hadamard order h = 2a | t and rH = h − 1 ≥ ⌈ 2p
⌉ gives slopeSchur
= rH µ2 /n > rH ≥ 2p
> slopeGal
uniformly.
Remark 2.2 (Converse Dichotomy: Why Intra-Coset Variation Is Necessary to Escape Kronecker–Weber). If χ(a, b) = cb is constant across each Zp -coset b, then Aχ = C ⊗ Jp where C is an r × r
circulant, so every non-zero eigenvalue of Aχ lies in Q(ζr )+ (abelian). For example, on F21 with constant cosets (+1, −1, −1), Aconst = (2I3 −J3 )⊗J7 is annihilated in Z21×21 by y(y +7)(y −14) (purely
rational, degree 1, verified in our adversarial pytest suite). Varying χ(a, b) across a ∈ Zp couples
the r coset blocks via non-commuting shift-multiplication matrices, breaking abelian commutativity
and generically achieving the full symmetric group Gal(Q/Q) ∼
= Sr .
4


Table 1: Explicit deterministic balanced-coset sign tables χ(a, b) ∈ {+, −} (a = 0, . . . , p−1) defining
the four non-abelian and unsolvable Frobenius-group Cayley matrices Aχ of Theorem 3.1.
n

Gal(Q/Q)

Coset Sign Vectors χ(·, b) (b = 0, . . . , r − 1)

+

F21 = AGL (1, 7) (7, 3, 2)
F20 = AGL(1, 5) (5, 4, 2)
F55 = AGL+ (1, 11) (11, 5, 4)

21
20
55

S3
S4
S5 (unsolv.)

F42 = AGL(1, 7) (7, 6, 3)

42

S6 (unsolv.)

b = 0: +-+--+-; b = 1: +--+++-; b = 2: +++--+b = 0: +-++-; b = 1: +-+--; b = 2: +-++-; b = 3: +---+
b = 0: +--+-++-+-- b = 1: +-+++++---b = 2: +++-++---+- b = 3: +-+-+--++-+ b = 4: +-+-++-+--+
b = 0: +--++-- b = 1: --+-+++ b = 2: ++-+-+b = 3: -++--++ b = 4: ++++--- b = 5: -+-+++-

Group (p, r, g)

3

Explicit Non-Abelian and Unsolvable Realizations (S3 , S4 , S5 , S6 )

Table 1 specifies four completely explicit, deterministic balanced-coset sign rules χ(a, b) ∈ {±1} on
F21 = AGL+ (1, 7), F20 = AGL(1, 5), F55 = AGL+ (1, 11), and F42 = AGL(1, 7).
Theorem 3.1 (Explicit Non-Abelian S3 , S4 and Unsolvable S5 , S6 All-t ≥ 1 Equiangular Hierarchies). The four balanced-coset Frobenius Cayley matrices Aχ defined by Table 1 satisfy the exact
Zn×n characteristic-polynomial factorizations, Dedekind Galois certifications, all-t ≥ 1 exact determinations, and rank-1 Schur-border consecutive-dimension intervals listed in Table 2. In particular:
1. Non-abelian S3 (F21 ): Q21 (y) = y 3 − 4y 2 − 28y + 80 is irreducible over F3 with non-square
discriminant ∆ = 109,312 ∈ (3302 , 3312 ), certifying Gal(Q21 /Q) ∼
= S3 , N1/(tµ21 −1) (21t − 6) =
21t for all t ≥ 1, and exact rank-1 Schur-border realizations (including N = 44, d = 38 at
t = 2, u = 2).
2. Non-abelian S4 (F20 ): Q20 (y) = y 4 − 4y 3 − 40y 2 + 80y + 160 is irreducible over F11
with Ferrari resolvent cubic R(x) = x3 + 40x2 − 960x − 34560 irreducible over F7 and nonsquare discriminant ∆ = 5,500,108,800 ∈ (741622 , 741632 ), certifying Gal(Q20 /Q) ∼
= S4 and
N1/(tµ20 −1) (20t − 4) = 20t for all t ≥ 1.
3. Unsolvable S5 (F55 ): Q55 (y) = y 5 −6y 4 −132y 3 +224y 2 +2560y −928 has squarefree distinctdegree factorization patterns [5] over F5 and [2, 3] over F7 , certifying Gal(Q55 /Q) ∼
= S5 ( not
solvable by radicals) and N1/(tµ55 −1) (55t − 10) = 55t for all t ≥ 1.
4. Unsolvable S6 (F42 ): Q42 (y) = y 6 − 8y 5 − 112y 4 + 368y 3 + 3680y 2 + 4864y − 1024 has
squarefree distinct-degree factorization patterns [6] over F11 , [1, 2, 3] over F29 , and [1, 5] over
F37 , certifying Gal(Q42 /Q) ∼
= S6 ( not solvable by radicals) and N1/(tµ42 −1) (42t − 6) = 42t for
all t ≥ 1.
Proof.
Symmetry χ(x−1 ) = χ(x), maximal coset balance |Sb | = 1, exact Zn×n minimal annihilation
Q
( λ∈1Ddist (y − λ))Q(y) = 0, exact trace moments Tr(Aj ) (j = 1, 2, 3, 4), exact Sturm isolation
of µ = λmax (Q) > max1D λj , and full N × N entry-by-entry P GP T = LDLT reconstructions
over Q[y]/(Q(y)) of exact rank n − k are certified unconditionally by our zero-float stdlib verifier
(Section 6). Since G = µIn − A ⪰ 0 has exact rank n − k, every root of Q is real, µ has exact multiplicity k = p − 1, and Theorem 2.1(2) immediately yields all-t ≥ 1 sharpness (Lean 4:
f21 s3 all t sharpness through f42 s6 all t sharpness).
For the Galois group certifications via Dedekind’s Frobenius-cycle theorem [3, Theorem 13.4.5]:
 S3 on Q21 : Irreducibility mod 3 implies irreducibility over Q; non-square ∆ = 109,312 (Lean 4:
f21 s3 discriminant nonsquare) rules out A3 , forcing Gal(Q21 /Q) ∼
= S3 .
 S4 on Q20 : Irreducibility of both Q20 and its Ferrari resolvent cubic R(x) = x3 + 40x2 −
960x − 34560 over Q (each certified irreducible mod a good prime by pure-Fq [y] distinctdegree factorization) forces Gal(Q20 /Q) ∈ {A4 , S4 }; non-square ∆ = 5,500,108,800 (Lean 4:
f20 s4 discriminant nonsquare) forces Gal(Q20 /Q) ∼
= S4 .

5


Table 2: Certified non-abelian (S3 , S4 ) and unsolvable (S5 , S6 ) Frobenius-group equiangular line
realizations, exact Zn×n minimal annihilators, Dedekind Galois certificates, Schur-vs.-Galois border
slopes, and full N × N zero-float Q[y]/(Q(y)) LDLT reconstructions.
Certificate ID

Group

m

Gal(Q/Q)

N

d

k

T2

µ2 /n
slopeGal

Dedekind / Galois Cert. & Minimal Poly. Q(y)

F21 S3
F20 S4
F55 S5 UNSOLV
F42 S6 UNSOLV
F21 S3 t2 u2

+

3
4
5
6
3

S3
S4
S5 (unsolv.)
S6 (unsolv.)
S3

21
20
55
42
44

15
16
45
36
38

6
4
10
6
6

72
96
300
288
288

1.35×
1.48×
1.36×
1.29×
—

F3 : [3], ∆ ̸= □; y 3 −4y 2 −28y+80
F11 : [4], R/F7 : [3], ∆ ̸= □; y 4 −4y 3 −40y 2 +80y+160
F5 : [5], F7 : [2, 3]; y 5 −6y 4 −132y 3 +224y 2 +2560y−928
F11 : [6], F29 : [1, 2, 3], F37 : [1, 5]; Q42 (y)
Rank-1 Schur border (t = 2, u = 2), 44 × 44 LDLT

AGL (1, 7)
AGL(1, 5)
AGL+ (1, 11)
AGL(1, 7)
F21 Schur

 Unsolvable S5 on Q55 : Pattern [5] mod 5 proves irreducibility over Q and supplies a 53 is a
cycle σ5 ∈ Gal(Q55 /Q); pattern [2, 3] mod 7 supplies an element τ2,3 whose cube τ2,3
transposition. Because 5 is prime, a subgroup of S5 containing a 5-cycle and a transposition
is all of S5 .
 Unsolvable S6 on Q42 : Pattern [6] mod 11 proves irreducibility over Q (hence Gal(Q42 /Q) ≤ S6
is transitive); pattern [1, 5] mod 37 supplies a 5-cycle, which together with transitivity implies
2-transitivity (hence primitivity); pattern [1, 2, 3] mod 29 supplies an element whose cube is a
transposition. The normal subgroup generated by all transpositions in a primitive subgroup
of S6 is transitive and hence has a single orbit of size 6, forcing Gal(Q42 /Q) ∼
= S6 .

Finally, for all four seeds we have µ2 /n > slopeGal (Table 2), so rank-1 Schur borders (2 | t) already
generate full Galois-limited consecutive-dimension intervals.

4

The Universal Seidel Higher-Trace Congruence Tower (k =
3, 4, 5) and Sharp k = 9 Breakdown

Write any symmetric ±1 matrix A ∈ {−1, +1}N ×N with Aii = +1 as A = JN − 2M , where
×N is the adjacency matrix of a simple graph G
M ∈ {0, 1}NP
M = (V, E) with |E| edges, vertex
P
degrees di = j Mij ( di = 2|E|), and T = 61 Tr(M 3 ) triangles.
Theorem 4.1 (Universal Seidel Higher-Trace Congruence Tower for k ∈ {3, 4, 5}). For every N ≥ 1
and every symmetric matrix A = JN − 2M ∈ {−1, +1}N ×N with Aii = +1:
P
2
3
3
1. Exact k = 3 law: Tr(A3 ) = N 3 −12N |E|+12 N
i=1 di −48T , whence Tr(A ) ≡ N (mod 12)
3
3
for all N , and Tr(A ) ≡ N (mod 24) for every even N .
2. Exact k = 4 law: Tr(A4 ) ≡ N 4 (mod 16) for all N , and Tr(A4 ) ≡ N 4 (mod 64) for every
even N .
3. Exact k = 5 law: Tr(A5 ) ≡ N 5 (mod 20) for all N , and Tr(A5 ) ≡ N 5 (mod 160) for every
even N .
4. Triple-locked odd-N edge-parity law: For every odd N , all three normalized trace residues
lock identically to the edge parity of GM :
Tr(A3 ) − N 3
Tr(A4 ) − N 4
Tr(A5 ) − N 5
≡
≡
≡ |E| (mod 2).
12
16
20

(5)

P
P
2
2
Proof. Set S2deg := N
di = 2|E|, we have 2 | S2deg unconditioni=1 di . Since di ≡ di (mod 2) and
a = N a−1 J (a ≥ 1),
ally (Lean 4: even sum sq of even sum). We expand Tr((JN − 2M )k ) using JN
N
P
P
deg
2
3
3
Tr(JN M ) = 2|E|, Tr(JN M ) = S2 , and Tr(JN M ) = u,v (M )uv = 2 {b,c}∈E db dc =: 2W .
2 M )+12 Tr(J M 2 )−8 Tr(M 3 ) = N 3 −12N |E|+12S deg −48T .
Case k = 3: Tr(A3 ) = N 3 −6 Tr(JN
N
2
Since 2 | S2deg , 12S2deg ≡ 0 (mod 24) and 48T ≡ 0 (mod 24); hence 12 | (Tr(A3 ) − N 3 ) always,

6


24 | (Tr(A3 ) − N 3 ) for even N , and (Tr(A3 ) − N 3 )/12 ≡ −N |E| ≡ |E| (mod 2) for odd N (Lean 4:
tr3 universal congruence).
Case k = 4: Collecting cyclic words in (JN − 2M )4 gives
Tr(A4 ) = N 4 − 16N 2 |E| + 16N S2deg + 32|E|2 − 64W + 16 Tr(M 4 ).
P
P
Now Tr(M 4 ) = i,j (M 2 )2ij = S2deg + 2 i<j (M 2 )2ij . Because x2 ≡ x (mod 2) for every integer x,
P
P
P
we write i<j (M 2 )2ij = P + 2R where P := i<j (M 2 )ij satisfies 2P = i̸=j (M 2 )ij = S2deg − 2|E|,
and R ∈ Z. Substituting 16 Tr(M 4 ) = 16S2deg + 32P + 64R triggers the exact cancellation
32|E|2 + 16S2deg + 32P = 32|E|2 + 32S2deg − 32|E| = 32S2deg + 32|E|(|E| − 1) ≡ 0

(mod 64),

since 2 | S2deg and 2 | |E|(|E| − 1). Thus Tr(A4 ) − N 4 ≡ −16N 2 |E| + 16N S2deg (mod 64), which
is divisible by 16 always, by 64 whenever 2 | N , and satisfies (Tr(A4 ) − N 4 )/16 ≡ −N 2 |E| ≡ |E|
(mod 2) for odd N (Lean 4: tr4 universal congruence).
Case k = 5: Grouping cyclic words in (JN − 2M )5 by number of M -factors (j = 1, . . . , 5) yields
Tr(A5 ) = N 5 − 20N 3 |E| + 20N 2 S2deg + 80N |E|2 − 80N W − 80|E|S2deg + 80 Tr(JN M 4 ) − 32 Tr(M 5 ).
P
P
P
P
P
Observe that Tr(JN M 4 ) = i (M 4 )ii +2 i<j (M 4 )ij , and i (M 4 )ii = i,v (M 2 )2iv ≡ i,v (M 2 )iv =
S2deg ≡ 0 (mod 2); hence Tr(JN M 4 ) = 2U is even, so 80 Tr(JN M 4 ) = 160U . Moreover, every closed
walk of length 5 in a loopless graph is primitive (as 5 is prime) and distinct from its reversal (as 5 is
odd, forbidding palindromic closed 5-walks), so cyclic shift and reversal partition all closed 5-walks
into orbits of size 10; thus Tr(M 5 ) = 10V and −32 Tr(M 5 ) = −320V . Therefore Tr(A5 ) − N 5 is
divisible by 20 always, by 160 whenever 2 | N , and satisfies (Tr(A5 ) − N 5 )/20 ≡ −N 3 |E| ≡ |E|
(mod 2) for odd N (Lean 4: tr5 universal congruence). Combining the three odd-N congruences
proves (5) (Lean 4: odd n triple locked parity).
Proposition 4.2 (Universal Mod-12 Law and Sharp Breakdown of 4k at k = 9). Every symmetric
matrix A = JN − 2M ∈ {−1, +1}N ×N (Aii = +1) satisfies Tr(A9 ) ≡ N 9 (mod 12), yet the linear
modulus 4k = 36 fails sharply at k = 9 (the first odd prime-square 32 , where 4 radodd (9) = 12).
Proof. Expanding (JN −2M )9 gives Tr(A9 ) ≡ N 9 −18N 7 Tr(JN M ) = N 9 −36N 7 |E| ≡ N 9 (mod 4),
while Zarelua’s Euler–Fermat matrix congruence [11] gives Tr(A9 ) ≡ Tr(A3 ) (mod 9). Combined
with Theorem 4.1(1) (Tr(A3 ) ≡ N 3 ≡ N 9 (mod 3)), this proves Tr(A9 ) ≡ N 9 (mod 12) unconditionally. Conversely, since Tr(A9 ) ≡ Tr(A3 ) (mod 9) and N 9 ≡ N 3 (mod 9) (as N 9 − N 3 =
N 3 (N 3 − 1)(N 3 + 1) is always divisible by 9), any matrix with Tr(A3 ) ̸≡ N 3 (mod 9) violates
Tr(A9 ) ≡ N 9 (mod 36). Explicitly, for the 5 × 5 matrix AK3 obtained from J5 by flipping the three
edges of a triangle (|E| = 3, T = 1), Theorem 4.1(1) yields Tr(A3K3 ) − 53 = −84 ≡ 6 ̸≡ 0 (mod 9),
and direct computation gives Tr(A9K3 ) = 55,049, whence Tr(A9K3 ) − 59 = −1,898,076 ≡ 0 (mod 12)
yet ≡ 24 ̸≡ 0 (mod 36) (Lean 4: k9 breakdown exact witness).

5

Third-Moment Cubic-Lattice Obstructions Beyond Both Fµ > 0
and Eµ > 0

When N0 = mℓ + 3 (r = 3), the three non-conjugate eigenvalues λ1 , λ2 , λ3 ≤ µ of A are the real
roots of the monic integer cubic f (x) = x3 − e1 x2 + e2 x − e3 ∈ Z[x], where e1 = S1 = N0 − ℓT1
S 2 −S
and e2 = 1 2 2 ∈ Z are uniquely determined by (N0 , d), leaving a single integer parameter e3 ∈ Z.
Real-rootedness requires non-negative cubic discriminant
∆(e1 , e2 , e3 ) = −27e23 + (18e1 e2 − 4e31 )e3 + (e21 e22 − 4e32 ) ≥ 0,
(6)
√2
e + e −3e
while λmax ≤ µ requires µ ≥ 1 31 2 and f (µ) ≥ 0, i.e., e3 ≤ µ3 − e1 µ2 + e2 µ. Moreover, by
Newton’s identities (Lean 4: cubic newton s3), S3 (e3 ) = e31 − 3e1 e2 + 3e3 , S4 (e3 ) = e1 S3 − e2 S2 +
e3 S1 , and S5 (e3 ) = e1 S4 − e2 S3 + e3 S2 must satisfy all congruences of Theorem 4.1.
7


Theorem 5.1 (Strict Finite-Dimensional Exclusions Beyond Both Fµ > 0 and Eµ > 0). Combining (6), e3 ≤ µ3 − e1 µ2 + e2 µ, Theorem 4.1, and Forbidden-Gap Monotonicity [4] strictly improves
both the Master Cauchy–Schwarz (Fµ ≥ 0) and Galois–Rayleigh (Eµ ≥ 0) bounds:
1. Mod-12 singleton kill on cubic D7 at d = 11: For α = α(D7 , 1) = 1/(csc(π/14) − 1)
at d = 11, N0 = 15 (ℓ = 4, m = 3, r = 3, S1 = −1, S2 = 129, e1 = −1, e2 = −64), both
Fµ = +386 > 0 and Eµ > 0 pass. However, (6) forces e3 ≥ −177 while µ37 + µ27 − 64µ7 < −176
forces e3 ≤ −177, isolating the unique integer e3 = −177. At e3 = −177, Tr(A3 ) = 4 · 88 +
(−1 − 192 − 531) = −372 ≡ 0 ̸≡ 3 ≡ 153 (mod 12), contradicting Theorem 4.1(1) and proving
Nα(D7 ,1) (11) ≤ 14

(vs. Master CS ≤ 16, Galois–Rayleigh ≤ 15).

2. Empty integer-cubic interval on non-abelian F21 (S3 ) at d = 25: For α = 1/(µ21 − 1)
at d = 25, N0 = 36 (ℓ = 11, m = 3, r = 3, S1 = −8, S2 = 504, e1 = −8, e2 = −220), both Fµ =
+1448 > 0 and Eµ > 0 pass. However, (6) forces e3 ≥ −818 while µ321 + 8µ221 − 220µ21 < −818
forces e3 ≤ −819 (empty integer interval), proving
N

1
µ21 −1

(25) ≤ 35

(vs. Galois–Rayleigh ≤ 36).

Proof. First rule out strictly larger multiplicities ℓ ≥ N0 − d + 1 in both cases: on D7
(N0 = 15, d = 11, m = 3), ℓ ≥ 6 gives r = 15 − 3ℓ < 0 (forbidden by multiplicity), while ℓ = 5 gives
r = 0, requiring S2 = 152 − 5(24) = 105 = 0, impossible; similarly, on F21 (N0 = 36, d = 25, m = 3),
ℓ ≥ 13 gives r < 0, while ℓ = 12 gives r = 0 and S2 = 362 − 12(72) = 432 ̸= 0, impossible.
Thus in both cases any realization at N0 must have exact multiplicity ℓ = N0 − d and remainder r = 3. Both inequalities ∆(−1, −64, e3 ) < 0 for all e3 ≤ −178 and ∆(−8, −220, e3 ) < 0
for all e3 ≤ −819, as well as the mod-12 contradiction −372 ̸≡ 153 (mod 12) at e3 = −177
and the emptiness of e3 ≥ −818 ∧ e3 ≤ −819, are elementary quadratic/integer facts formally
verified in Lean 4 (d7 d11 N15 disc forces e3 ge neg177, d7 d11 N15 singleton fails mod12,
The exact
f21 d25 N36 disc forces e3 ge neg818, f21 d25 N36 empty integer interval).
strict sign checks Eµ > 0, µ37 + µ27 − 64µ7 + 176 < 0 in Q[y]/(Q7 ), and µ321 + 8µ221 − 220µ21 + 818 < 0
in Q[y]/(Q21 ) are certified with zero floats via adaptive Sturm interval arithmetic in Section 6.
Applying Forbidden-Gap Monotonicity [4, Theorem 2.1(4)] yields both upper bounds unconditionally.

6

Exact Zero-Float Verification, Figure, and Open Problems

Our companion stdlib verifier scripts/verify nonabelian seidel.py audits its own AST (0 float
literals, 0 float() calls, 0 ast.Div nodes) and certifies 322 exact assertions: all four Frobenius
Cayley matrices of Table 1, their Zn×n minimal annihilators, pure-Fq [y] distinct-degree Dedekind
Galois certificates (S3 , S4 , S5 , S6 ), five full N × N entry-by-entry Q[y]/(Q(y)) pivoted P GP T =
LDLT reconstructions (Table 2), the abelian collapse of Zp -constant F21 , the k = 3, 4, 5 Seidel trace
tower across 16 even and odd matrices plus exact empirical k = 6, . . . , 10 trace-gcd checks and the
k = 9 counterexample AK3 , and both exact Q[y]/(Q(y)) beyond-Rayleigh cubic-lattice exclusions.
Figure 1 summarizes all three main results.
Open Problems.
1. Deterministic all-prime irreducibility and full Sr Galois realization: Theorem 2.1
proves the exact sharpness ratio (p + 1)/p > 1 for every prime p ≥ 5 once χρ(Aχ ) is irreducible.
Can one construct an explicit closed-form balanced-coset sign rule χp (analogous to Legendre
characters or Chebyshev intervals) provably yielding Gal(χρ(Aχp ) /Q) ∼
= Sr for infinitely many
primes p?

8


= 16)

1.20
F21 (S3) & F42 (S6)

1.15
F55 (S5 unsolv., d

= 45)

1.10
1.05
Universal ratio (k+1)T2/n2 = (p+1)/p
All-t sharpness threshold (1.0)

1.00
5

10

15

20

Prime p

25

30

(c) r

(b) Seidel Higher-Trace Congruence Tower

Linear law 4k (fails at k = 9)
Odd N: gcd(Tr(A k) − N k)
Even N: gcd(Tr(A k) − N k)

104

Exact trace modulus (log scale)

Sharpness ratio (k + 1)T2/n2

F20 (S4, d

AGL(1, p) / AGL + (1, p) Margin

5120

1536

103
192

160

102

64

24

101

1024

896

12

16

20

28

24

40

32
12

= 9: 12 < 36
radodd(9) = 3)

k
(

3

4

5

6

7

Moment order k

20

Cubic discriminant Δ(e3)/103

(a) Frobenius

1.25

= 3 Cubic-Lattice Kill Beyond Eμ > 0

= −177
Tr( ) ≡ 0 ≠ 3 (mod 12)

Unique e3
killed:
A3

10
0

−10
Δ(e3)/103 on D7 (d = 11, N0 = 15)
f(μ7) ≈ − 176.66 (λmax ≤ μ7)
Real-root ≤ μ7 window

−20
8

9

10

−180

−179

−178

−177

−176

Integer cubic constant term e3 ∈ ℤ

−175

Figure 1: Three-panel summary of Theorems 2.1–5.1. (a) Universal balanced-coset Frobenius
sharpness ratio (k + 1)T2 /n2 = (p + 1)/p > 1 across primes p, highlighting our four certified
non-abelian and unsolvable realizations (F20 S4 , F21 S3 , F42 S6 , F55 S5 ). (b) Seidel higher-trace
congruence tower moduli for odd and even N (proved universal laws for k ∈ {3, 4, 5} and sharp
k = 9 breakdown 12 < 36; empirical gcds audited by our verifier for k ∈ {6, 7, 8, 10}). (c) Thirdmoment r = 3 cubic-lattice obstruction on D7 (d = 11, N0 = 15), where ∆(e3 ) ≥ 0 and λmax ≤ µ7
isolate the unique integer e3 = −177, which is annihilated by Tr(A3 ) ≡ 0 ̸≡ 3 (mod 12) despite
Fµ = +386 > 0 and Eµ > 0.
2. Alternating (A5 , A6 ) and simple-group (PSL2 (Fq )) realizations: Can symmetric ±1
Cayley matrices on non-solvable simple groups such as A5 or PSL2 (Fq ) realize totally real
alternating Galois groups A5 or A6 with all-t ≥ 1 sharpness?
3. Exact 2-adic formula for Tr(Ak ) − N k on even N : Theorem 4.1 proves universal moduli
{24, 64, 160} for k ∈ {3, 4, 5} on even N , and our verifier’s deterministic matrix audit observes
{192, 896, 1024, 1536, 5120} for k = 6, . . . , 10 (and {24, 28, 32, 12, 40} on odd N ). What is the
closed-form 2-adic valuation v2 (gcd(Tr(Ak ) − N k )) for arbitrary composite k?

References
[1] I. Balla, F. Dräxler, P. Keevash, and B. Sudakov. Equiangular lines and spherical codes in Euclidean
space. Inventiones Mathematicae, 211(1):179–212, 2018.
[2] B. Bukh and C. Cox. Nearly orthogonal vectors and small antipodal spherical codes. Israel Journal of
Mathematics, 238:359–388, 2020.
[3] D. A. Cox. Galois Theory. John Wiley & Sons, 2nd edition, 2012.
[4] L. Eriksson. Cauchy–Schwarz Galois-trace obstructions, Chebyshev–Cosecant cyclotomic circulants,
arbitrary-degree Gauss-period hierarchies, and exact ordered number-field LDLT realizations for real
equiangular lines. AIRR.SCIENCE Record ARR-2026-3RT8NTNFFX97N9FR, 2026.
[5] L. Eriksson. The Galois–Rayleigh moment sandwich, Hadamard–Walsh multi-rank Schur borders, noncyclic Kronecker–Weber abelian hierarchies, and exact multi-quadratic / composite-cyclotomic LDLT
realizations for real equiangular lines. AIRR.SCIENCE Record ARR-2026-2Z0WJYMP9Y898AY3, 2026.
[6] G. Greaves, J. H. Koolen, A. Munemasa, and F. Szöllősi. Equiangular lines in Euclidean spaces. Journal
of Combinatorial Theory, Series A, 138:208–235, 2016.
[7] Z. Jiang, J. Tidor, Y. Yao, S. Zhang, and Y. Zhao. Equiangular lines with a fixed angle. Annals of
Mathematics, 194(3):729–743, 2021.
[8] P. W. H. Lemmens and J. J. Seidel. Equiangular lines. Journal of Algebra, 24(3):494–512, 1973.
[9] J.-P. Serre. Linear Representations of Finite Groups, volume 42 of Graduate Texts in Mathematics.
Springer-Verlag, 1977.
[10] J. H. van Lint and J. J. Seidel. Equilateral point sets in elliptic geometry. Indagationes Mathematicae,
28:335–348, 1966.

9


[11] A. V. Zarelua. On congruences for the traces of powers of some matrices. Proceedings of the Steklov
Institute of Mathematics, 263:78–98, 2008.

10
