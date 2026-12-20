# Complete Resolution of Murray's Conjecture on Homothety of Associative Bilinear Forms on Frobenius and Hopf Algebras

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0QNYJBAM9Q9509B5/](https://airr.science/papers/ARR-2026-0QNYJBAM9Q9509B5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0QNYJBAM9Q9509B5/ARR-2026-0QNYJBAM9Q9509B5-v1.pdf](https://airr.science/papers/ARR-2026-0QNYJBAM9Q9509B5/ARR-2026-0QNYJBAM9Q9509B5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0QNYJBAM9Q9509B5` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Frobenius algebras, Nakayama automorphism, associative bilinear forms, homothety of bilinear forms, Murray conjecture, Maschke intertwiner, Catalan numbers, pointed Hopf algebras, local algebras, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.78/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260qnyjbam9q9509b5.v1](https://n2t.net/ark:/77985/a1arr20260qnyjbam9q9509b5.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of Murray's Conjecture on Homothety of Associative Bilinear Forms on Frobenius and Hopf Algebras. AIRR.SCIENCE, ARR-2026-0QNYJBAM9Q9509B5 (v1). https://airr.science/papers/ARR-2026-0QNYJBAM9Q9509B5/

```bibtex
@article{arr_2026_0qnyjbam9q9509b5,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of Murray's Conjecture on Homothety of Associative Bilinear Forms on Frobenius and Hopf Algebras}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0QNYJBAM9Q9509B5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0QNYJBAM9Q9509B5/},
}
```

## Abstract

Let R be a finite-dimensional Frobenius algebra over a field k admitting a two-sided ideal m with R/m isomorphic to k, let B be a nondegenerate associative bilinear form on R whose Nakayama automorphism sigma satisfies sigma^n = Id_R for some integer n >= 1, and let B'(r, s) = B(r, su) for a unit u in U(R). Murray (J. Algebra 293 (2005), 89-101; Theorem 15) proved that if B and B' are homothetic over k, then the Nakayama norm N_sigma(u) = u sigma(u)... sigma^{n-1}(u) lies in the center Z(R), and conjectured the converse (Conjecture 16). We determine completely and unconditionally the universal validity of Murray's Conjecture 16 across all pairs (k, n) of fields k and Nakayama orders n >= 1 (allowing arbitrary finite dimensions) and all characteristics. First, for every finite-dimensional local Frobenius k-algebra (R, m) with R/m isomorphic to k, sigma^n = Id_R, and char(k) not dividing 2n, we prove Conjecture 16 in full generality with no algebraic-closure assumption on k (Theorem 3.3). Writing u = alpha * u_tilde with alpha in k^x and u_tilde in 1 + m, the Maschke intertwiner W = (1/n) sum_{j=0}^{n-1} (sigma')^j sigma^{-j} and its B-transpose W^t both act as Id on every graded quotient m^i/m^{i+1}, rendering T = W^t rho_{u_tilde} W both B-self-adjoint and unipotent; its Catalan-binomial square root S = sum_{r=0}^{L-1} c_r (T - Id)^r with c_r in Z[1/2] produces an explicit unipotent operator V = S W^{-1} in GL_k(R) satisfying B'(r, s) = alpha B(Vr, Vs). This reduces isometry to the similarity multiplier group Sim(B), generalizes Murray's Theorem 10 to arbitrary finite Nakayama order, and supplies the explicit closed-form unipotent homothety for all central-norm units in Murray's Example 17. Second, we prove that the characteristic condition char(k) not dividing 2n is exact for local Frobenius algebras (Theorem 4.4): for every field k and every n >= 1 with char(k) | 2n, there exists a finite-dimensional local Frobenius k-algebra with R/m isomorphic to k, ord(sigma) = n, and u in 1 + m with N_sigma(u) in Z(R) for which B and B' fail to be homothetic over every field extension K/k. When char(k) = 2, k[x]/(x^2) (for n = 1) and k[x]/(x^2) otimes R_cyc(n) (for n >= 2) exhibit an alternating-form obstruction on ker(sigma - Id); when char(k) = p >= 3 divides n, Lambda(k^3) otimes R_cyc(n) (and a constant-dimension 40-dimensional family Lambda(k^3) otimes R(M_3) for n = p) satisfies rank_k(sigma' - Id) = rank_k(sigma - Id) + 4. Third, we disprove Murray's literal non-local Conjecture 16 completely (Theorem 5.1). For every field k and every n >= 2, an explicit (4n + 2)-dimensional indecomposable Frobenius algebra Q_n(k) with codimension-one ideal Q_n(k)/m isomorphic to k has ord(sigma) = n and N_sigma(u) = 1 in Z(Q_n(k)) while B' is symmetric (sigma' = Id). Whenever k contains a primitive n-th root of unity omega (in particular k = C for all n >= 2, and k = Q, R for n = 2), the same failure occurs in the n^3-dimensional indecomposable unimodular pointed Hopf algebra H_n(omega) (a book Hopf algebra family) and in a constant-dimension 6-dimensional indecomposable quiver algebra A_6(omega). For n = 1 and char(k) = 2, A_6(1) supplies an indecomposable strictly non-local counterexample over every field extension; for n = 1 and char(k) != 2, the non-local conjecture holds universally over k if and only if k is quadratically closed (k^x = (k^x)^2), failing otherwise on k[C_2] via the even-dimensional discriminant invariant. Core algebraic identities (Catalan-binomial square root, Maschke intertwining, B-self-adjointness, filtration closure, and Murray's transpose lemmas) and finite-algebra certificates are independently verified in pure-Init Lean 4.36.0 (46 audited theorems, standard axioms subset of {propext, Quot.sound}), alongside zero-float exact symbolic and modular arithmetic, 50-digit mpmath checks, and adversarial pytest suites.

## Full Text

AIRR.SCIENCE · ARR-2026-0QNYJBAM9Q9509B5 v1 [Mathematics] 18 Dec 2026

Complete Resolution of Murray’s Conjecture on
Homothety of Associative Bilinear Forms on Frobenius
and Hopf Algebras
Lluis Eriksson
December 2026

Abstract
Let R be a finite-dimensional Frobenius algebra over a field k admitting a two-sided ideal
∼ k, let B be a nondegenerate associative bilinear form on R whose Nakayama
m with R/m =
automorphism σ satisfies σ n = IdR for some integer n ≥ 1, and let B ′ (r, s) = B(r, su) for a
unit u ∈ U (R). Murray (J. Algebra 293 (2005), 89-101; Theorem 15) proved that if B and
B ′ are homothetic over k, then the Nakayama norm Nσ (u) = uσ(u) · · · σ n−1 (u) lies in the
center Z(R), and conjectured the converse (Conjecture 16). We determine completely and
unconditionally the universal validity of Murray’s Conjecture 16 across all pairs (k, n) of fields
k and Nakayama orders n ≥ 1 (allowing arbitrary finite dimensions) and all characteristics.
First, for every finite-dimensional local Frobenius k-algebra (R, m) with R/m ∼
= k, σ n = IdR ,
and char(k) ∤ 2n, we prove Conjecture 16 in full generality with no algebraic-closure assumption
on k (Theorem 3.3). Writing u = αũ with α ∈ k × and ũ ∈ 1 + m, the Maschke intertwiner
Pn−1
W = n1 j=0 (σ ′ )j σ −j and its B-transpose W t both act as Id on every graded quotient
mi /mi+1 , rendering T = W t ρũ W both B-self-adjoint and unipotent; its Catalan-binomial
PL−1
square root S = r=0 cr (T − Id)r with cr ∈ Z[1/2] produces an explicit unipotent operator
V = SW −1 ∈ GLk (R) satisfying B ′ (r, s) = αB(V r, V s). This reduces isometry to the similarity
multiplier group Sim(B), generalizes Murray’s Theorem 10 to arbitrary finite Nakayama order,
and supplies the explicit closed-form unipotent homothety for all central-norm units in Murray’s
Example 17.
Second, we prove that the characteristic condition char(k) ∤ 2n is exact for local Frobenius
algebras (Theorem 4.4): for every field k and every n ≥ 1 with char(k) | 2n, there exists a
finite-dimensional local Frobenius k-algebra with R/m ∼
= k, ord(σ) = n, and u ∈ 1 + m with
Nσ (u) ∈ Z(R) for which B and B ′ fail to be homothetic over every field extension K/k. When
char(k) = 2, k[x]/(x2 ) (for n = 1) and k[x]/(x2 ) ⊗k Rcyc (n) (for n ≥ 2) exhibit an alternatingform obstruction on ker(σ − Id); when char(k) = p ≥ 3 divides n, Λ(k 3 ) ⊗k Rcyc (n) (and a
constant-dimension 40-dimensional family Λ(k 3 ) ⊗k R(M3 ) for n = p) satisfies rankk (σ ′ − Id) =
rankk (σ − Id) + 4.
Third, we disprove Murray’s literal non-local Conjecture 16 completely (Theorem 5.1). For
every field k and every n ≥ 2, an explicit (4n+2)-dimensional indecomposable Frobenius algebra
Qn (k) with codimension-one ideal Qn (k)/m ∼
= k has ord(σ) = n and Nσ (u) = 1 ∈ Z(Qn (k))
while B ′ is symmetric (σ ′ = Id). Whenever k contains a primitive n-th root of unity ω (in
particular k = C for all n ≥ 2, and k = Q, R for n = 2), the same failure occurs in the
n3 -dimensional indecomposable unimodular pointed Hopf algebra Hn (ω) (a book Hopf algebra
family) and in a constant-dimension 6-dimensional indecomposable quiver algebra A6 (ω). For
n = 1 and char(k) = 2, A6 (1) supplies an indecomposable strictly non-local counterexample
over every field extension; for n = 1 and char(k) ̸= 2, the non-local conjecture holds universally
over k if and only if k is quadratically closed (k × = (k × )2 ), failing otherwise on k[C2 ] via the
even-dimensional discriminant invariant. Core algebraic identities (Catalan-binomial square
root, Maschke intertwining, B-self-adjointness, filtration closure, and Murray’s transpose
lemmas) and finite-algebra certificates are independently verified in pure-Init Lean 4.36.0
(46 audited theorems, standard axioms ⊆ {propext, Quot.sound}), alongside zero-float exact
symbolic and modular arithmetic, 50-digit mpmath checks, and adversarial pytest suites.

1


1

Introduction

A finite-dimensional algebra R over a field k is called a Frobenius algebra if it admits a nondegenerate
bilinear form B : R × R → k that is associative, meaning B(rs, t) = B(r, st) for all r, s, t ∈ R.
Equivalently, R is isomorphic to its linear dual Homk (R, k) as a left (or right) R-module. Every
nondegenerate associative bilinear form B determines a unique k-algebra automorphism σ : R → R,
the Nakayama automorphism of (R, B), characterized by
B(r, s) = B(s, σ(r))

for all r, s ∈ R.

(1)

Thus B is symmetric if and only if σ = IdR , and R is a symmetric algebra if it admits a symmetric
nondegenerate associative bilinear form. Following [5], throughout this paper a form on R means
a nondegenerate associative bilinear form. Given a fixed form B, every other nondegenerate
associative bilinear form B ′ on R has the form
B ′ (r, s) = B(r, su)

for all r, s ∈ R,

(2)

for a unique unit u ∈ U (R). Its Nakayama automorphism is σ ′ = Iu ◦ σ, where Iu (r) = uru−1 is
the inner automorphism induced by u. Two bilinear forms B and B ′ on R are homothetic over k
(written B ∼k B ′ ) if there exist α ∈ k × and V ∈ GLk (R) such that B ′ (r, s) = αB(V r, V s) for all
r, s ∈ R; they are isometric (written B ∼
=k B ′ ) if this holds with α = 1.
In his 2005 paper Bilinear Forms on Frobenius Algebras [5], Will Murray analyzed the
homothety classes of nondegenerate associative bilinear forms on local Frobenius algebras and
finite-dimensional Hopf algebras, building on Nakayama’s theory [6, 7], Watanabe’s study of
symmetric algebras [9], and his earlier work on Nakayama automorphisms [4]. For a local symmetric
algebra (R, m) with R/m ∼
= k, char(k) ̸= 2, and a symmetric reference form B, Murray proved that
B ∼k B ′ if and only if u ∈ Z(R) (Lemma 8 of [5]), and deduced that R has a unique homothety
class of nondegenerate associative bilinear forms if and only if R is commutative (Theorem 10 of
[5]).
To extend this characterization beyond symmetric algebras, Murray introduced the Nakayama
norm
Nσ (u) := uσ(u)σ 2 (u) · · · σ n−1 (u) ∈ U (R)
(3)
whenever σ n = IdR (after first introducing the norm via the order of σ in the outer automorphism
group Outk (R) and proving in Theorem 14 of [5] that on a local Frobenius algebra with char(k) ∤ n,
finite outer order already yields a form with σ n = IdR ). In our results below, we distinguish the
three order notions explicitly: our positive local theorem (Theorem 3.3) holds for any integer
exponent n ≥ 1 with σ n = IdR and char(k) ∤ 2n, whereas all our negative constructions exhibit
exact ordinary order ord(σ) = n in Autk (R). Dropping the locality assumption to assume only
an ideal m with R/m ∼
= k (explicitly noting that this holds for all finite group algebras and all
finite-dimensional Hopf algebras), Murray proved Theorem 15 and posed Conjecture 16 of [5]:
Murray’s Theorem 15 [5]. Suppose R is Frobenius with an ideal m such that
R/m ∼
= k, and suppose σ n = IdR . If B and B ′ are homothetic, then Nσ (u) ∈ Z(R).
Murray’s Conjecture 16 [5]. The converse is true, too, i.e., if R is Frobenius with
an ideal m such that R/m ∼
= k and σ n = IdR , then Nσ (u) ∈ Z(R) implies that B and
B ′ are homothetic.
Murray remarked immediately after Conjecture 16 that experimental evidence supported the
conjecture at least in the local case, and noted in Example 17 (for the six-dimensional extended
Nakayama-Nesbitt algebra C⟨x, y⟩/(x2 = y 2 = 0, xyx = yxy)) that the nontrivial central-norm
unit u = 1 + ϵx − ϵy indeed produces a homothetic form, suppressing the explicit construction as
laborious.
2


1.1

Main Results

In this paper we determine completely and unconditionally the universal validity of Murray’s
Conjecture 16 across all pairs (k, n) of fields k and exact Nakayama orders n ≥ 1 (allowing
arbitrary finite dimensions) and all characteristics. Here TRUE means Conjecture 16 holds for
every finite-dimensional algebra in the class over k with ord(σ) = n and every unit u ∈ U (R),
whereas FALSE means there exists a finite-dimensional counterexample (R, B, u) in that class
for (k, n). The truth of Conjecture 16 is governed by an exact dichotomy combining locality, the
divisibility condition char(k) ∤ 2n, and (in the non-local symmetric case n = 1) quadratic closure
of k, as summarized in Table 1 and Figure 1.
Table 1: Universal validity of Murray’s Conjecture 16 across all pairs (k, n) of fields k and exact
Nakayama orders n = ord(σ) for finite-dimensional Frobenius k-algebras with a two-sided ideal m
∼ k (allowing arbitrary finite dimensions).
satisfying R/m =
Algebra class

Order n

Local (R, m)
Local (R, m)
Local (R, m)
Strictly non-local
Non-local Hopf / A6
Strictly non-local
Strictly non-local
Strictly non-local

Any n ≥ 1
char(k) ∤ 2n (any k)
Any n ≥ 1
char(k) = 2
p|n
char(k) = p ≥ 3
Any n ≥ 2
Any field k
Any n ≥ 2
Prim. n-th root ω ∈ k
n = 1 (sym.) char(k) = 2
n = 1 (sym.) char(k) ̸= 2, k× = (k× )2
n = 1 (sym.) char(k) ̸= 2, k× ̸= (k× )2

Verdict & Mechanism

char = 11

T

T

T

T

T

T

T

T

T

T

char = 7

T

T

T

T

T

T

Fp

T

T

T

char = 5

T

T

T

T

Fp

T

T

T

T

Fp

char = 3

T

T

Fp

T

T

Fp

T

T

Fp

T

char = 2

F2

F2

F2

F2

F2

F2

F2

F2

F2

F2

char = 0

T

T

T

T

T

T

T

T

T

T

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

Exact Nakayama order n = ord(σ)
T: True (Thm. 3.3, V = SW −1)
F2: False, char 2 alt. obst. (Thm. 4.4a)
Fp: False, rank jump +4 (Thm. 4.4b)

0

(a) Local Frobenius algebras (R/𝔪 ≅ k): holds iff char(k) ∤ 2n

TRUE (Thm. 3.3): explicit V = SW −1
FALSE (Thm. 4.4a): alt. obst. on ker(σ − Id)
FALSE (Thm. 4.4b): rank jump +4
FALSE (Thm. 5.1i): Qn (k), σ ′ = Id
FALSE (Thm. 5.1ii,iii): Hn (ω), A6 (ω)
FALSE (Thm. 5.1iv): A6 (1), alt. obst.
TRUE (Thm. 5.1iv): sym. diagonalization
FALSE (Thm. 5.1iv): k[C2 ], det obst.

Normalized trace gap over ℂ: |Tr(σ ) − Tr(σ)|/dim R

Field / Char.

(b) Non-local counterexamples over ℂ (Thm. 5.1): Nσ(u) = 1, σ = Id
0

1.0
0.8
0.6
0.4
0.2
0.0
2

3
4
5
Exact Nakayama order n = ord(σ)

6

( ) Hopf over ℂ (dim = n3): gap = 1
( ) (dim = 4n+2): 2nn+ 1
π/n)
A6(ω) over ℂ (dim = 6): 1 − cos(2
3
Hn ω
Qn ℂ

Figure 1: Complete validity landscape of Murray’s Conjecture 16. Panel (a) shows the exact
local dichotomy of Theorems 3.3 and 4.4: local Conjecture 16 holds universally for (k, n) if and
only if char(k) ∤ 2n. Panel (b) shows the normalized Nakayama trace gap | Tr(σ ′ ) − Tr(σ)|/ dim R
evaluated over C (characteristic 0) for the three non-local counterexample families of Theorem 5.1,
all satisfying Nσ (u) = 1 ∈ Z(R) and σ ′ = Id.
Our three main theorems are summarized below and proved in full in Sections 3, 4, and 5.
1. Positive local theorem (Theorem 3.3): If (R, m) is a finite-dimensional local Frobenius
k-algebra with R/m ∼
= k, σ n = IdR , and char(k) ∤ 2n, then B ∼k B ′ if and only if
Nσ (u) ∈ Z(R). While the broad strategy of matching asymmetries and extracting a
polynomial square root has classical precedents in bilinear-form theory (notably Riehm’s
equivalence theory over general fields [8] and Horn and Sergeichuk’s Lemma 4 over C [3]), our
3


proof is completely constructive and avoids canonical-form classification: it works verbatim
over every field k with char(k) ∤ 2n, including Q, R, and finite fields Fq even when the
nilpotency index L of m exceeds char(k). The key mechanism is that the Maschke intertwiner
P
′ j −j and its B-transpose W t both preserve the m-adic filtration and act as
W = n1 n−1
j=0 (σ ) σ
the identity on every graded piece mi /mi+1 . Consequently T = W t ρũ W is simultaneously
B-self-adjoint (T t = T ) and unipotent (N = T −IdR satisfies N L = 0), allowing a square root
P
r
r−1 C
2r−1 (r ≥ 1, where C is
S = L−1
m
r−1 /2
r=0 cr N whose coefficients c0 = 1 and cr = (−1)
−1
the m-th Catalan number) lie in Z[1/2]. Setting V = SW yields a unipotent operator with
B ′ (r, s) = αB(V r, V s) (Figure 2), which also reduces isometry to the similarity multiplier
group Sim(B) (Corollary 3.4).
2. Exact local characteristic dichotomy (Theorem 4.4 and Corollary 4.5): Both
divisibility conditions in char(k) ∤ 2n are necessary. Whenever char(k) = 2 (for any n ≥ 1)
or char(k) = p ≥ 3 divides n, there exists a finite-dimensional local Frobenius k-algebra with
R/m ∼
= k, ord(σ) = n, and a unit u ∈ 1 + m with Nσ (u) ∈ Z(R) whose forms B and B ′ are
not homothetic over k or over any field extension K/k. In characteristic 2 the obstruction
is that B|ker(σ−Id) is alternating while B ′ |ker(σ−Id) is non-alternating. In odd characteristic
p | n the obstruction is a rank jump rankk (σ ′ − Id) = rankk (σ − Id) + 4, established uniformly
for all n divisible by p via a direct block-matrix kernel calculation and achieved in constant
dimension 40 for all prime orders n = p ≥ 3.
3. Complete non-local disproof (Theorem 5.1): Without locality, Conjecture 16 fails in
every order n ≥ 2 over every field k (via the (4n + 2)-dimensional indecomposable algebra
Qn (k)), and in particular fails over C (and over Q and R for n = 2) for the n3 -dimensional
indecomposable unimodular pointed Hopf algebras Hn (ω) (a family of book Hopf algebras
in the quantum-linear-space theory of Andruskiewitsch and Schneider [1] and Helbig [2])
and the constant-dimension 6-dimensional indecomposable Nakayama quiver algebras A6 (ω).
In all three families, Nσ (u) = 1 ∈ Z(R) while B is non-symmetric of exact order n and B ′
is symmetric (σ ′ = Id). Finally, for n = 1, strictly non-local Conjecture 16 fails over every
field of characteristic 2 (via A6 (1)), and for char(k) ̸= 2 holds universally over k if and only
if k is quadratically closed.

2

Preliminaries and Transpose Identities

Throughout this paper, k is an arbitrary field and R is a finite-dimensional associative unital kalgebra. We recall the B-transpose formalism from [5]. Given a nondegenerate associative bilinear
form B : R × R → k with Nakayama automorphism σ satisfying (1), each k-linear endomorphism
φ ∈ Endk (R) has a unique B-transpose φt ∈ Endk (R) defined by
B(φ(r), s) = B(r, φt (s))

for all r, s ∈ R.

(4)

The map φ 7→ φt is a k-linear anti-automorphism of Endk (R): (φ + ψ)t = φt + ψ t , (φψ)t = ψ t φt ,
IdtR = IdR , and (φ−1 )t = (φt )−1 whenever φ ∈ GLk (R). For x ∈ R, let ℓx (r) = xr and ρx (r) = rx
denote left and right multiplication by x.
Lemma 2.1 (Murray [5], Lemmas 2, 4, 6, 12). Let R be a finite-dimensional Frobenius k-algebra
with form B, Nakayama automorphism σ, unit u ∈ U (R), and B ′ (r, s) = B(r, su) with Nakayama
automorphism σ ′ = Iu ◦ σ.
2

(i) For every φ ∈ Endk (R), φt = σ ◦ φ ◦ σ −1 .
(ii) For every x ∈ R, ρtx = ℓx and ℓtx = ρσ(x) . Consequently, for all a, b ∈ R,
(ℓa ρb )t = ρtb ℓta = ℓb ρσ(a) .
4

(5)


(iii) For α ∈ k × and V ∈ GLk (R), B ′ (r, s) = αB(V r, V s) for all r, s ∈ R if and only if
ρu = αV t V .
(iv) Defining the partial Nakayama norms Nσ,0 (u) := 1 and Nσ,j (u) := uσ(u) · · · σ j−1 (u) for
j ≥ 1, we have for all j ≥ 0 and all r ∈ R:
(σ ′ )j (r) = Nσ,j (u) σ j (r) Nσ,j (u)−1 .

(6)

In particular, if σ n = IdR , then (σ ′ )n = INσ (u) , so Nσ (u) ∈ Z(R) if and only if (σ ′ )n = IdR .
Proof. Items (i), (iii), and (iv) are Lemmas 2, 6, and 12 of [5]; for completeness we verify (5)
directly: for all r, s ∈ R,
B(ℓa ρb (r), s) = B(arb, s) = B(a, rbs) = B(rbs, σ(a)) = B(r, bsσ(a)) = B(r, ℓb ρσ(a) (s)),
where the second and fourth equalities use associativity of B and the third uses (1). By nondegeneracy of B, (ℓa ρb )t = ℓb ρσ(a) .
We also record the elementary similarity invariant of homothetic forms used throughout
Sections 4 and 5.
Lemma 2.2 (Similarity and fixed-subspace invariance under homothety). Suppose B ′ (r, s) =
αB(V r, V s) for some α ∈ k × and V ∈ GLk (R) (or over any field extension K/k after base change
to RK = R ⊗k K). Then:
(i) V ◦ σ ′ = σ ◦ V , so σ ′ and σ are similar in GLK (RK ). In particular, Tr(σ ′ ) = Tr(σ) and
rankK ((σ ′ − λ Id)m ) = rankK ((σ − λ Id)m ) for every λ ∈ K and m ≥ 1.
(ii) If σ ′ = σ, then V restricts to a K-linear automorphism of ker(σ − Id). Consequently,
B|ker(σ−Id) is alternating (B(v, v) = 0 for all v ∈ ker(σ − Id)) if and only if B ′ |ker(σ−Id) is
alternating.
Proof. For all r, s ∈ RK ,
αB(V s, V σ ′ (r)) = B ′ (s, σ ′ (r)) = B ′ (r, s) = αB(V r, V s) = αB(V s, σ(V r)).
Canceling α ̸= 0 and using nondegeneracy of B together with surjectivity of V gives V σ ′ (r) = σ(V r)
for all r ∈ RK , proving (i). If σ ′ = σ, then v ∈ ker(σ − Id) implies σ(V v) = V σ(v) = V v, so
V (ker(σ−Id)) = ker(σ−Id); since B ′ (v, v) = αB(V v, V v) with α ̸= 0, (ii) follows immediately.

3

Positive Proof for Local Frobenius Algebras in Good Characteristic

We first isolate the Z[1/2] Catalan-binomial square root lemma, which ensures that our unipotent
square root works over every field of characteristic ̸= 2, with no restriction relating char(k) to the
nilpotency index L of m.
2m
1
Lemma 3.1 (Catalan-binomial square root in characteristic ̸= 2). Let Cm = m+1
mP ∈ Z denote
the m-th Catalan number, which satisfies Segner’s recurrence C0 = 1 and Cm+1 = m
i=0 Ci Cm−i
for all m ≥ 0. Define dyadic rational numbers cr ∈ Z[1/2] by


(−1)r−1 Cr−1
(r ≥ 1).
(7)
22r−1
Let E be any unital associative algebra over a field k with char(k) ̸= 2, equipped with a k-linear
anti-automorphism X 7→ X t . If N ∈ E satisfies N L = 0 for some integer L ≥ 1 and N t = N ,
then
c0 := 1,

cr :=

S :=

L−1
X

cr N r ∈ E

r=0
t
is well-defined over k and satisfies S = S and S 2 = 1 + N .

5


Proof. Since 2 ∈ k × , every cr ∈ Z[1/2] maps canonically into k, so S ∈ E is well-defined. Because
N t = N and (·)t is a k-linear anti-automorphism, (N r )t = (N t )r = N r for all r ≥ 0, whence
PL−1
S t = r=0
cr (N r )t = S.
To compute S 2 , expand the product modulo N L = 0:
S2 =

L−1
X



k
X


k=0



cj ck−j  N k .

j=0

For k = 0, c20 = 1. For k = 1, 2c0 c1 = 2 · 1 · 21 = 1. For any k = m + 2 ≥ 2, separating the
endpoints j = 0 and j = m + 2 gives
m+2
X

cj cm+2−j = 2c0 cm+2 +

j=0

m
X

ci+1 cm+1−i

i=0
m
(−1)m+1 Cm+1 X
(−1)i Ci (−1)m−i Cm−i
+
·
22m+3
22i+1
22(m−i)+1
i=0

=2·

(−1)m
= 2m+2
2

−Cm+1 +

m
X

!

Ci Cm−i

= 0,

i=0

by Segner’s recurrence. Thus S 2 = 1 + N (noting that for L = 1, N = 0 and S = 1 gives
S 2 = 1 = 1 + N ).
Remark 3.2. Writing cr = 1/2
in the naive factorial form (1/2)(1/2−1)···(3/2−r)
obscures the fact
r
r!
that all odd primes cancel from the denominator. Expressing cr in terms of Catalan numbers
exhibits cr ∈ Z[1/2] directly, which is essential in positive characteristic p > 2 whenever the
nilpotency index L satisfies L > p (so that p | r! for r ≥ p). Our zero-float verification suite
explicitly tests this phenomenon on the 24-dimensional noncommutative local Frobenius F3 -algebra
F3 [t]/(t4 ) ⊗F3 REx17 where L = 7 > p = 3 and N 3 ̸= 0.


We now prove our first main theorem, whose constructive pipeline is illustrated in Figure 2.

Constructive Unipotent Homothety Pipeline over Arbitrary Fields k with char(k) ∤ 2n (Theorem 3.3)
Input
= αu ̃
( ) ∈ Z(R)
char(k) ∤ 2n

u
Nσ u

Stage n1:− Maschke
1
W = 1n ∑ (σ )jσ −j
σ Wj ==0 Wσ
W, W t ∈ 
0

0

Stage 2: Pullback
T = W tρũ W
T t = T (self-adj.)
N = T − Id, N L = 0

√T
Stage 3:LCatalan
−1
S = ∑ crN r
cr ∈r =
ℤ0[1/2]
S t = S, S 2 = T

Output
= SW −1 ∈ 
ρu = αV tV
B (r, s) = αB(Vr, Vs)
V

0

Uses char(k) ∤ n in Stage 1 (fails at odd p ∣ n, Thm. 4.4b) and char(k) ≠ 2 in Stage 3 (fails at char 2, Thm. 4.4a); locality supplies R = k ⋅ 1 ⊕ 𝔪 and nilpotent 𝔪-filtration (Thm. 5.1).

Figure 2: The three-stage constructive unipotent homothety pipeline of Theorem 3.3 (combining
Steps 1-4 of the proof), highlighting where locality (providing both the nilpotent radical filtration
and the decomposition R = k · 1 ⊕ m), char(k) ∤ n, and char(k) ̸= 2 enter.
Theorem 3.3 (Positive Resolution of Local Murray Conjecture 16 in Good Characteristic). Let k
be an arbitrary field, let (R, m) be a finite-dimensional local Frobenius k-algebra with R/m ∼
= k, and
let B be a nondegenerate associative bilinear form on R whose Nakayama automorphism σ satisfies
σ n = IdR for some integer n ≥ 1. Assume char(k) ∤ 2n. Let u ∈ U (R) and B ′ (r, s) = B(r, su).
(i) B and B ′ are homothetic over k if and only if Nσ (u) ∈ Z(R).

6


(ii) More explicitly, suppose Nσ (u) ∈ Z(R), and write u = αũ with α ∈ k × and ũ ∈ 1 + m. Let
L ≥ 1 be the smallest integer with mL = 0, set uj := Nσ,j (ũ) ∈ 1 + m for 0 ≤ j ≤ n − 1, and
define
W :=

X
X
1 n−1
1 n−1
(σ ′ )j σ −j =
ℓu ρ −1 ,
n j=0
n j=0 j uj

T := W t ρũ W,

N := T − IdR .

(8)

r
Then W ∈ GLk (R) is unipotent, T t = T , and N L = 0. Setting S := L−1
r=0 cr N with cr as
in (7) and V := SW −1 , the operator V ∈ GLk (R) is unipotent (in particular det V = 1) and
satisfies

P

ρu = αV t V,

equivalently

B ′ (r, s) = αB(V r, V s)

for all r, s ∈ R.

(9)

Proof. The forward implication of (i) is Murray’s Theorem 15 [5]. For the converse, assume
Nσ (u) ∈ Z(R). We establish (ii), which directly implies (i).
Step 1: Reduction to 1 + m and the Maschke intertwiner. Since (R, m) is finite-dimensional
and local with R/m ∼
= k, its unique maximal ideal m = rad(R) is nilpotent (mL = 0 for some
L ≥ 1) and R = k · 1 ⊕ m. Every unit u ∈ U (R) has a nonzero image α ∈ (R/m)× = k × , giving
a unique decomposition u = αũ with ũ ∈ 1 + m. Because α ∈ k × is central and fixed by σ,
we have Nσ (u) = αn Nσ (ũ), so Nσ (ũ) ∈ Z(R), and σ ′ = Iu ◦ σ = Iũ ◦ σ. By Lemma 2.1(iv),
(σ ′ )n = INσ (ũ) = IdR .
Since m = rad(R) is the unique maximal ideal of R, every ring automorphism preserves
m, so σ(m) = m and σ(1 + m) = 1 + m. Because 1 + m is a subgroup of U (R), each partial
norm uj = Nσ,j (ũ) and its inverse u−1
lie in 1 + m. Substituting r 7→ σ −j (r) in (6) yields
j
(σ ′ )j σ −j = ℓuj ρu−1 . Since char(k) ∤ n, the Maschke average W in (8) is well-defined over k and
j
satisfies


n−1
n−1
X
X
1
1
(σ ′ )j+1 σ −j = 
(σ ′ )j+1 σ −(j+1)  σ = W σ,
(10)
σ′W =
n j=0
n j=0
because the index shift j 7→ j + 1 permutes the summands cyclically: (σ ′ )n σ −n = IdR = (σ ′ )0 σ 0 .
Step 2: Unipotence of W , W t , and T on the m-adic filtration. Define the filtration-unipotent
monoid

U := Φ ∈ Endk (R) : (Φ − IdR )(mi ) ⊆ mi+1 for all i ≥ 0 ,
where m0 := R. Observe that U is closed under composition: if Φ, Ψ ∈ U, then Ψ(mi ) ⊆ mi and
for every x ∈ mi ,
(ΦΨ − IdR )(x) = (Φ − IdR )(Ψ(x)) + (Ψ − IdR )(x) ∈ mi+1 + mi+1 = mi+1 .
Furthermore, for any Φ ∈ U, induction on k gives (Φ − IdR )k (R) ⊆ mk , so (Φ − IdR )L = 0. Hence
P
r
every Φ ∈ U is unipotent and invertible in GLk (R) with inverse Φ−1 = L−1
r=0 (IdR −Φ) ∈ U and
det(Φ) = 1.
Now for any a = 1 + m1 ∈ 1 + m, b = 1 + m2 ∈ 1 + m, and x ∈ mi ,
(ℓa ρb − IdR )(x) = m1 x + xm2 + m1 xm2 ∈ mi+1 ,
so ℓa ρb ∈ U. Taking the average over 0 ≤ j ≤ n − 1 immediately shows W ∈ U (and hence
W ∈ GLk (R) with W −1 ∈ U). Crucially, by Lemma 2.1(ii) ((5)), the B-transpose of W is
X
X
1 n−1
1 n−1
t
W =
(ℓuj ρu−1 ) =
ℓ −1 ρ
.
j
n j=0
n j=0 uj σ(uj )
t

7

(11)


t
Because u−1
j ∈ 1 + m and σ(uj ) ∈ 1 + m, every summand ℓu−1 ρσ(uj ) also lies in U, so W ∈ U.
j

Since ρũ = ℓ1 ρũ ∈ U as well, the closure of U under composition implies T = W t ρũ W ∈ U. Setting
N := T − IdR , we therefore have N L = 0.
Step 3: Exact B-self-adjointness of T . Let B̃(r, s) := B(r, sũ) = B(r, ρũ (s)), whose Nakayama
automorphism is σ ′ . For all r, s ∈ R, using (1), (4), and (10):
B(T r, σ(s)) = B(s, T r) = B(s, W t ρũ W r) = B(W s, ρũ W r) = B̃(W s, W r)
= B̃(W r, σ ′ W s) = B̃(W r, W σ(s)) = B(W r, ρũ W σ(s)) = B(r, T σ(s)).
Replacing s by σ −1 (s) yields B(T r, s) = B(r, T s) for all r, s ∈ R, which means T t = T .
Step 4: Catalan-binomial square root and unipotent factorization. Since char(k) ̸= 2,
N t = (T − IdR )t = T t − IdR = N , and N L = 0, Lemma 3.1 applies to E = Endk (R) and yields
P
r
t
2
−1 ∈ U ⊆ GL (R).
S = L−1
k
r=0 cr N ∈ U satisfying S = S and S = IdR +N = T . Define V := SW
Then det V = 1 and
V t V = (SW −1 )t (SW −1 ) = (W −1 )t S t SW −1 = (W −1 )t T W −1 = (W −1 )t (W t ρũ W )W −1 = ρũ .
Multiplying by α gives ρu = αρũ = αV t V , and Lemma 2.1(iii) gives B ′ (r, s) = αB(V r, V s) for all
r, s ∈ R.
Three immediate consequences strengthen and generalize the structural results of [5].
Corollary 3.4 (Exact isometry criterion). Under the hypotheses of Theorem 3.3, write ū ∈
(R/m)× = k × for the residue of u modulo m, and let Sim(B) := {λ ∈ k × : λB ∼
=k B} be the group
′
of similarity multipliers of B. Then B and B are isometric over k if and only if Nσ (u) ∈ Z(R)
and ū ∈ Sim(B). In particular, if Nσ (u) ∈ Z(R) and ū ∈ (k × )2 (hence always if k is quadratically
closed), then B ∼
=k B ′ .
Proof. By Theorem 3.3, Nσ (u) ∈ Z(R) implies B ′ ∼
=k ūB. Thus B ′ ∼
=k B if and only if ūB ∼
=k B,
′
′
∼
i.e., ū ∈ Sim(B). Conversely, if B =k B, then B ∼k B so Nσ (u) ∈ Z(R) by Murray’s Theorem 15,
hence ūB ∼
=k B ′ ∼
=k B and ū ∈ Sim(B). Since (k × )2 ⊆ Sim(B) via scalar maps r 7→ βr, the final
claim follows.

Corollary 3.5 (Generalization of Murray’s Theorem 10). Let (R, m) be a finite-dimensional
local Frobenius k-algebra with R/m ∼
= k, nondegenerate associative form B satisfying σ n = IdR ,
and char(k) ∤ 2n. Then R admits a unique homothety class of nondegenerate associative bilinear
forms over k if and only if Nσ (u) ∈ Z(R) for every u ∈ U (R) (equivalently, (σ ′ )n = IdR for every
nondegenerate associative form B ′ on R).
Proof. Immediate from Theorem 3.3(i) and Lemma 2.1(iv). For n = 1 (σ = IdR ), Nσ (u) = u,
so the condition reads U (R) ⊆ Z(R), which for a local ring is equivalent to commutativity of R
(recovering Theorem 10 of [5]).
Corollary 3.6 (Explicit closed-form resolution of Murray’s Example 17). Let k be any field
with char(k) ̸= 2, and let R = k⟨x, y⟩/(x2 = y 2 = 0, xyx = yxy) be Murray’s 6-dimensional
extended Nakayama-Nesbitt algebra (Example 17 of [5]), with ordered basis (1, x, y, xy, yx, xyx)
and standard form B(r, s) = λ(rs) where λ extracts the coefficient of xyx (so σ(x) = y, σ(y) = x,
and n = 2). A unit u = α(1 + ax + by + cxy + dyx + f xyx) ∈ U (R) satisfies Nσ (u) ∈ Z(R) if
and only if b = −a. Setting ϵ := a, the constructive formula of Theorem 3.3(ii) produces the exact
unipotent matrix


1
0
0
0 0 0


1
0
0 0 0
 0


 0
0
1
0 0 0

,
V (ϵ, c, d, f ) =  c+d
(12)
− 2ϵ
− 2ϵ 1 0 0
 4

 c+d

ϵ
ϵ
0 1 0
 4
2
2
f
3d−c
3c−d
ϵ −ϵ 1
2
4
4
8


which satisfies αV (ϵ, c, d, f )T BV (ϵ, c, d, f ) = B ′ identically for all α ∈ k × and all ϵ, c, d, f ∈ k.
Proof. For ũ = 1 + ax + by + cxy + dyx + f xyx, direct multiplication gives
Nσ (ũ) = ũσ(ũ) = 1 + (a + b)(x + y) + (c + d + a2 )xy + (c + d + b2 )yx + 2f + (a + b)(c + d) xyx.


The center of R is Z(R) = spank {1, xy + yx, xyx}, since [x, y] = xy − yx ̸= 0, [x, xy] = −xyx, and
[x, yx] = xyx. Hence Nσ (ũ) ∈ Z(R) if and only if a + b = 0 and a2 = b2 , i.e., b = −a = −ϵ (with
c, d, f ∈ k completely arbitrary; notice that (a + b)(c + d)xyx is central and vanishes when b = −a).
1
N 3 yields
Direct evaluation of W = 12 (Id +σ ′ σ −1 ), T = W t ρũ W , and S = Id + 12 N − 18 N 2 + 16
T
′
(12); scaling by 4 gives a polynomial identity (4V ) B(4V ) = 16B /α over Z[ϵ, c, d, f ], verified in
Lean 4 for all (ϵ, c, d, f ) ∈ Z4 (ex17_universal_homothety; since Z is an infinite integral domain,
vanishing on Z4 implies equality in Z[ϵ, c, d, f ] and hence specialization to every field k with
char(k) ̸= 2).

4

Exact Sharpness of the Characteristic Condition char(k) ∤ 2n

We now show that neither prime factor 2 nor any odd prime divisor p of n can be removed from
the characteristic hypothesis char(k) ∤ 2n of Theorem 3.3, even over algebraically closed fields Fp .

4.1

Auxiliary Local Building Blocks

We introduce two elementary local Frobenius algebras over an arbitrary field k.
Definition 4.1 (Cyclic-shift local Frobenius algebra Rcyc (n)). For any integer n ≥ 2 and any field
k, let Rcyc (n) be the (2n+2)-dimensional k-vector space with basis {1, x0 , . . . , xn−1 , y0 , . . . , yn−1 , s},
identity element 1, and nonvanishing products on mcyc := spank {x0 , . . . , xn−1 , y0 , . . . , yn−1 , s}
given by
xi yi = s,
yi xi+1 mod n = s
(0 ≤ i ≤ n − 1),
with all other products of elements of mcyc equal to zero.
Because m3cyc = 0, Rcyc (n) is automatically associative and local with maximal ideal mcyc
and Rcyc (n)/mcyc ∼
= k. For any scalar γ ∈ k, define the linear functional λγ : Rcyc (n) → k by
λγ (1) = γ, λγ (s) = 1, and λγ (xi ) = λγ (yi ) = 0, and set Bcyc,γ (r, s′ ) := λγ (rs′ ).
Lemma 4.2. For every field k, every n ≥ 2, and every γ ∈ k, the associative bilinear form Bcyc,γ
on Rcyc (n) is nondegenerate, and its Nakayama automorphism σcyc fixes 1 and s and acts by cyclic
shifts σcyc (xi ) = xi+1 mod n and σcyc (yi ) = yi+1 mod n . In particular, ord(σcyc ) = n over every field
k.
Proof. In the ordered basis
! (1, s, x0 , . . . , xn−1 , y0 , . . . , yn−1 ), the matrix of Bcyc,γ is block diagonal
γ 1
with a 2×2 block
of determinant −1 on {1, s} and a 2n×2n monomial block of determinant
1 0
±1 pairing xi with yi and yi with xi+1 mod n . Thus Bcyc,γ is nondegenerate. Since the {1, s}-block
is symmetric, σcyc fixes 1 and s. For 0 ≤ i ≤ n − 1, Bcyc,γ (xi , yi ) = 1 = Bcyc,γ (yi , xi+1 mod n )
and Bcyc,γ (yi , xi+1 mod n ) = 1 = Bcyc,γ (xi+1 mod n , yi+1 mod n ), forcing σcyc (xi ) = xi+1 mod n and
σcyc (yi ) = yi+1 mod n , which has exact order n.
Definition 4.3 (Constant-dimension 5-dimensional order-p local algebra R(M3 )). For any field k
of odd characteristic p ≥ 3, let R(M3 ) := k · 1 ⊕ k 3 ⊕ k · s be the 5-dimensional local k-algebra
with m0 = k 3 ⊕ k · s, multiplication v · w = (v T M3 w) s for v, w ∈ k 3 , and m0 · s = s · m0 = 0, where
0 0 1


M3 := 0 1 1 ∈ GL3 (k),
1 0 0




equipped with the associative form B0 (r, s′ ) = λ0 (rs′ ) where λ0 extracts the coefficient of s.
9


Because m30 = 0, R(M3 ) is associative and local with R(M3 )/m0 ∼
= k. Its Nakayama automor3
phism σ0 fixes 1 and s and acts on k by
1 1 0


SM3 := M3−1 M3T = 0 1 −1 .
0 0 1




(13)

Since SM3 − I3 is strictly upper triangular with (SM3 − I3 )2 ̸= 0 and (SM3 − I3 )3 = 0, over any
p
field k of odd characteristic p ≥ 3 we have SM
= I3 + (SM3 − I3 )p = I3 (as p ≥ 3) while SM3 ̸= I3 ,
3
⊕2
so σ0 has exact order p and is similar to J1 (1) ⊕ J3 (1).
We also recall that if (R1 , m1 ) and (R2 , m2 ) are finite-dimensional local Frobenius k-algebras
∼ k, forms Bi , and Nakayama automorphisms σi , then R = R1 ⊗k R2 is a finitewith Ri /mi =
dimensional local Frobenius k-algebra with unique maximal ideal m = m1 ⊗k R2 + R1 ⊗k m2
(nilpotent since m1 , m2 are nilpotent), residue field R/m ∼
= k ⊗k k ∼
= k, nondegenerate associative
form B = B1 ⊗ B2 , and Nakayama automorphism σ = σ1 ⊗ σ2 .

4.2

Universal Local Disproof Whenever char(k) | 2n

Theorem 4.4 (Exact Sharpness of char(k) ∤ 2n for Local Frobenius Algebras). Let k be any
field and n ≥ 1 any integer such that char(k) | 2n. Then there exists a finite-dimensional local
Frobenius k-algebra (R, m) with R/m ∼
= k, a nondegenerate associative bilinear form B whose
Nakayama automorphism σ has exact order ord(σ) = n, and a unit u ∈ 1 + m with Nσ (u) ∈ Z(R)
such that B and B ′ (r, s) = B(r, su) are not homothetic over k, nor over any field extension K/k.
Specifically:
(a) Characteristic 2 (all n ≥ 1): For n = 1, take R = k[x]/(x2 ) (dimk R = 2) with
B(a + bx, c + dx) = ad + bc and u = 1 + x. For n ≥ 2, take R = k[x]/(x2 ) ⊗k Rcyc (n)
(dimk R = 4n + 4) with B = Bx ⊗ Bcyc,1 (setting γ = 1) and u = (1 + x) ⊗ 1 ∈ Z(R)× .
In every case Nσ (u) ∈ Z(R), σ ′ = σ, and B|ker(σ−Id) is alternating whereas B ′ |ker(σ−Id) is
non-alternating.
(b) Odd characteristic p ≥ 3 dividing n: Let Λ(k 3 ) be the 8-dimensional exterior algebra on
generators a, b, c with symmetric associative form BΛ (r, s) = λΛ (rs) extracting the coefficient
of abc. Take R = Λ(k 3 ) ⊗k Rcyc (n) (dimk R = 16n + 16) with B = BΛ ⊗ Bcyc,0 (or,
when n = p, the constant-dimension 40-dimensional algebra R = Λ(k 3 ) ⊗k R(M3 ) with
B = BΛ ⊗ B0 ) and unit u = (1 + a) ⊗ 1 ∈ 1 + m. Then ord(σ) = n, Nσ (u) = 1 ∈ Z(R), and
rankk (σ ′ − IdR ) = rankk (σ − IdR ) + 4.

(14)

Proof. Part (a) (char(k) = 2). For n = 1, R = k[x]/(x2 ) is commutative and local with m = (x),
R/m ∼
= k, σ = IdR , and u = 1+x ∈ Z(R)× = U (R) satisfies Nσ (u) = u ∈ Z(R). Since char(k) = 2,
B(a + bx, a + bx) = 2ab = 0 for all a, b ∈ K, so B is alternating over every extension K/k, whereas
B ′ (1, 1) = B(1, 1 + x) = 1 ̸= 0. By Lemma 2.2(ii), B and B ′ are not homothetic over any extension
K/k.
For n ≥ 2, let R = k[x]/(x2 )⊗k Rcyc (n) with B = Bx ⊗Bcyc,1 , where Bx (a+bx, c+dx) = ad+bc.
By Lemma 4.2, σ = Id2 ⊗σcyc has exact order n. The unit u = (1 + x) ⊗ 1 lies in Z(R) ∩ (1 + m)
and is fixed by σ, so Nσ (u) = un ∈ Z(R) and σ ′ = Iu ◦ σ = σ. Every element v ∈ ker(σ − Id)
over an extension K/k has the form v = 1 ⊗ a + x ⊗ b with a, b ∈ ker(σcyc − Id). Because
Bx (1, 1) = Bx (x, x) = 0 and Bx (1, x) = Bx (x, 1) = 1, we have
B(v, v) = Bcyc,1 (a, b) + Bcyc,1 (b, a) = Bcyc,1 (a, b) + Bcyc,1 (a, σcyc (b)) = 2Bcyc,1 (a, b) = 0,
since σcyc (b) = b and char(K) = 2. Thus B|ker(σ−Id) is alternating. On the other hand, v0 :=
1 ⊗ 1 ∈ ker(σ − Id) satisfies
B ′ (v0 , v0 ) = B(1 ⊗ 1, (1 + x) ⊗ 1) = Bx (1, 1 + x) Bcyc,1 (1, 1) = 1 · 1 = 1 ̸= 0.
10


Hence B ′ |ker(σ−Id) is not alternating, and Lemma 2.2(ii) rules out any homothety over K.
Part (b) (odd char(k) = p ≥ 3 dividing n). First verify the exterior factor Λ(k 3 ), which is local
∼ k, and basis (1, a, b, c, ab, bc, ca, abc). Because a · bc = abc = bc · a
with mΛ = (a, b, c), Λ(k 3 )/mΛ =
(and cyclically for b, c), the associative form BΛ (r, s) = λΛ (rs) is symmetric (σΛ = Id8 ). For
2
uΛ := 1 + a, we have u−1
Λ = 1 − a (since a = 0), and the twisted Nakayama automorphism
′
σΛ (r) = (1 + a)r(1 − a) acts on the basis by
′
σΛ
(b) = (1 + a)b(1 − a) = b + 2ab,

′
σΛ
(c) = (1 + a)c(1 − a) = c − 2ca,

while fixing 1, a, ab, bc, ca, abc (for instance, (1 + a)(bc)(1 − a) = bc + abc − bca = bc since bca = abc).
′ is similar over k to J (1)⊕4 ⊕ J (1)⊕2 .
Because char(k) = p ≥ 3 is odd, 2 ̸= 0 in k, so σΛ
1
2
Now let R2 be either Rcyc (n) (with B2 = Bcyc,0 and σ2 = σcyc ) or, when n = p, R(M3 ) (with
B2 = B0 and σ2 = σ0 ), and set R := Λ(k 3 ) ⊗k R2 , B := BΛ ⊗ B2 , and u := (1 + a) ⊗ 1 ∈ 1 + m.
Then σ = Id8 ⊗σ2 has exact order n and fixes u. Since a2 = 0 and p | n implies n = 0 in k,
Nσ (u) = un = (1 + a)n ⊗ 1 = (1 + na) ⊗ 1 = 1 ⊗ 1 ∈ Z(R),
′ ⊗σ .
while σ ′ = σΛ
2
To prove (14), pass to an algebraic closure k (which preserves matrix rank). For R2 = R(M3 )
(n = p), we saw above that σ2 ∼ J1 (1)⊕2 ⊕ J3 (1). For R2 = Rcyc (n), write n = pe m with
e ≥ 1 and p ∤ m. The minimal polynomial of an n-cycle permutation matrix over k is T n − 1 =
Q
e
e
(T m − 1)p = ζ m =1 (T − ζ)p with m distinct m-th roots of unity ζ, so an n-cycle is similar over
L
k to ζ m =1 Jpe (ζ). Because σcyc consists of two 1-cycles (on {1, s}) and two n-cycles (on {xi }
and {yi }),
M
σcyc ∼ J1 (1)⊕2 ⊕ Jpe (1)⊕2 ⊕
Jpe (ζ)⊕2 .
ζ m =1
ζ̸=1

In both choices of R2 , the Jordan canonical form of σ2 over k has exactly two J1 (1) blocks, and
every remaining Jordan block Jr (ζ) satisfies either ζ ̸= 1 or r ≥ 2 (as pe ≥ 3 and 3 ≥ 2).
We now compare dimk ker(J2 (1) ⊗ Jr (ζ) − I2r ) against dimk ker(I2 ⊗ Jr (ζ) − I2r ) for every
Jordan block Jr (ζ). In r × r block form,
!

J2 (1) ⊗ Jr (ζ) − I2r =
r

Jr (ζ) − Ir
Jr (ζ)
.
0
Jr (ζ) − Ir

r

A block vector (v1 , v2 )T ∈ k ⊕ k lies in the kernel if and only if (Jr (ζ) − Ir )v2 = 0 and
(Jr (ζ) − Ir )v1 + Jr (ζ)v2 = 0.
• If ζ ̸= 1, then Jr (ζ) − Ir is invertible, so v2 = v1 = 0; hence dim ker = 0 = dim ker(I2 ⊗
Jr (ζ) − I2r ).
• If ζ = 1 and r = 1, then J1 (1) − I1 = 0 and J1 (1) = 1, forcing v2 = 0 with v1 ∈ k arbitrary;
hence dim ker(J2 (1) ⊗ J1 (1) − I2 ) = 1 = dim ker(I2 ⊗ J1 (1) − I2 ) − 1.
• If ζ = 1 and r ≥ 2, let Nr := Jr (1) − Ir be the standard upper-shift matrix. Then
ker(Nr ) = ke1 and im(Nr ) = span{e1 , . . . , er−1 }, which contains e1 because r ≥ 2. For every
v2 = ce1 ∈ ker(Nr ), we have Jr (1)v2 = ce1 ∈ im(Nr ), so Nr v1 = −ce1 admits a 1-parameter
affine family of solutions v1 for each c ∈ k. Hence dim ker(J2 (1) ⊗ Jr (1) − I2r ) = 2 =
dim ker(I2 ⊗ Jr (1) − I2r ).
′ ∼ I ⊕ J (1)⊕2 differs from Id = I ⊕ I ⊕2 by replacing two copies of I with two copies
Since σΛ
4
2
8
4
2
2
of J2 (1), and σ2 has exactly two J1 (1) blocks, the nullity drops by exactly 2 × 2 = 4:

dimk ker(σ ′ − IdR ) = dimk ker(σ − IdR ) − 4.
By rank-nullity, rankk (σ ′ − IdR ) = rankk (σ − IdR ) + 4. By Lemma 2.2(i), B and B ′ cannot be
homothetic over k or over any field extension K/k.
11


Combining Theorems 3.3 and 4.4 yields a complete if-and-only-if characterization for local
Frobenius algebras.
Corollary 4.5 (Exact Local Dichotomy). Fix a field k and an integer n ≥ 1. The local version
of Murray’s Conjecture 16 holds for all finite-dimensional local Frobenius k-algebras (R, m) with
R/m ∼
= k and exact Nakayama order ord(σ) = n if and only if char(k) ∤ 2n.

5

Complete Disproof of Murray’s Literal Non-Local Conjecture

In Theorem 15 and Conjecture 16 of [5], Murray explicitly relaxed locality to the existence of
a two-sided ideal m with R/m ∼
= k, highlighting finite group algebras and finite-dimensional
Hopf algebras as motivating examples. We now show that Conjecture 16 fails completely in the
non-local setting: for every order n ≥ 2 it fails over every field k (including C) and in particular
for indecomposable unimodular pointed finite-dimensional Hopf algebras, while for n = 1 strictly
non-local Conjecture 16 fails over every field of characteristic 2 and (for char(k) ̸= 2) holds
universally over k if and only if k is quadratically closed.
Theorem 5.1 (Complete Disproof of Non-Local Murray Conjecture 16). Let k be any field.
(i) Universal indecomposable counterexample (all fields k, all n ≥ 2): For every integer
n ≥ 2, let Qn (k) be the (4n + 2)-dimensional k-algebra with basis
{e1 , s1 } ∪ {g a , g a s2 : a ∈ Z/nZ} ∪ {xi , yi : i ∈ Z/nZ},
identity 1 = e1 + g 0 , orthogonal idempotents e1 , e2 := g 0 , and multiplication defined on basis
elements by
e1 s1 = s1 e1 = s1 ,
g g =g
a b

a+b

,

e1 xi = xi ,

yi e1 = yi ,

g (g s2 ) = (g s2 )g = g
a

b

a

xi g = xi+a ,

g yi = yi−a ,

xi yj = δi,j s1 ,

yj xi = g i−j s2 ,

a

b

a+b

s2 ,

a

with all other basis products equal to zero (indices modulo n). Then Qn (k) is an associative, indecomposable Frobenius k-algebra with two-sided ideal m = spank {s1 , g a , g a s2 , xi , yi }
satisfying Qn (k)/m ∼
= k. For the associative form B(r, s) = λ(rs) with λ(s1 ) = λ(g 1 s2 ) = 1
(and 0 on all other basis elements), B is nondegenerate and non-symmetric with ord(σ) = n
and Tr(σ) = (2n + 2) · 1k . Taking u := e1 + g 1 ∈ U (Qn (k)) gives Nσ (u) = 1 ∈ Z(Qn (k)), yet
B ′ (r, s) = B(r, su) is symmetric (σ ′ = Id, Tr(σ ′ ) = (4n + 2) · 1k ). Hence B and B ′ are not
homothetic over any field extension K/k.
(ii) Finite-dimensional indecomposable unimodular pointed Hopf algebras (all n ≥ 2,
whenever k contains a primitive n-th root of unity ω): Let Hn (ω) be the n3 dimensional book Hopf algebra (a bosonized quantum linear space in the sense of [1, 2])
Hn (ω) := k⟨g, x, y⟩/ g n = 1, xn = y n = 0, gx = ωxg, gy = ω −1 yg, xy = ω −1 yx ,


(15)

equipped with the Hopf algebra structure
∆(g) = g ⊗ g,

∆(x) = x ⊗ 1 + g ⊗ x,

∆(y) = y ⊗ 1 + g ⊗ y,

ε(g) = 1,

ε(x) = ε(y) = 0,

S(g) = g −1 , S(x) = −g −1 x, S(y) = −g −1 y.

Then Hn (ω) is an indecomposable finite-dimensional unimodular pointed Hopf algebra whose
counit ideal m = ker(ε) satisfies Hn (ω)/m ∼
= k. For the form B(r, s) = λ(rs) induced
by the right integral λ ∈ Hn (ω)∗ extracting the coefficient of xn−1 y n−1 in the PBW basis
12


{g a xb y c : 0 ≤ a, b, c ≤ n − 1}, B is nondegenerate and non-symmetric with σ(g a xb y c ) =
ω b−c g a xb y c , ord(σ) = n, and Tr(σ) = 0. The group-like unit u := g −1 ∈ U (Hn (ω)) satisfies
Nσ (u) = 1 ∈ Z(Hn (ω)), yet B ′ (r, s) = B(r, sg −1 ) is symmetric (σ ′ = Id, Tr(σ ′ ) = n3 ·1k ̸= 0).
In particular, B and B ′ are not homothetic over any field extension K/k. (For n = 2
and ω = −1, H2 (−1) ∼
= Λ(k 2 )#k[C2 ] is 8-dimensional and valid over every field k with
char(k) ̸= 2, including Q, R, and C.)
(iii) Constant-dimension 6-dimensional indecomposable algebra A6 (ω) (all n ≥ 2, whenever k contains a primitive n-th root of unity ω): Let A6 (ω) be the 6-dimensional
self-injective Nakayama algebra of Kupisch series (3, 3) with basis {e1 , e2 , x, y, xy, yx}, orthogonal idempotents e1 + e2 = 1, e1 xe2 = x, e2 ye1 = y, and xyx = yxy = 0. Its two-sided
ideal m = spank {e2 , x, y, xy, yx} satisfies A6 (ω)/m ∼
= k. For B(r, s) = λ(rs) with λ(xy) = 1,
−1
λ(yx) = ω (other basis values 0), we have σ = diag(1, 1, ω, ω −1 , 1, 1) of exact order n.
The unit u := e1 + ωe2 satisfies Nσ (u) = 1 ∈ Z(A6 (ω)), yet B ′ is symmetric (σ ′ = Id), so B
and B ′ are not homothetic over any extension K/k.
(iv) Complete non-local symmetric dichotomy (n = 1): When char(k) = 2, Conjecture 16
fails among indecomposable strictly non-local symmetric Frobenius k-algebras over every field
k (and every extension K/k) via A6 (1) with λ(xy) = λ(yx) = 1 and u = 1 + xy ∈ Z(A6 (1))× .
When char(k) ̸= 2, Murray’s Conjecture 16 for n = 1 holds for all finite-dimensional
symmetric Frobenius k-algebras with a two-sided ideal m satisfying R/m ∼
= k if and only if k
is quadratically closed (k × = (k × )2 ).
Proof. Proof of (i). Decompose Qn (k) = D ⊕ J, where D := ke1 ⊕ spank {g a : a ∈ Z/nZ} ∼
=
k × k[Cn ] is an associative subalgebra and J := X ⊕ Y ⊕ S with X = spank {xi }, Y = spank {yi },
and S = spank {s1 , g a s2 }. Direct inspection of the multiplication table shows that X, Y , and S are
D-bimodules with Peirce corners X = e1 Xe2 , Y = e2 Y e1 , and S = e1 Se1 ⊕ e2 Se2 (for example,
xi (g a g b ) = xi+a+b = (xi g a )g b and (g a g b )yj = yj−a−b = g a (g b yj )), while J 2 ⊆ S and SJ = JS = 0.
Consequently, associativity holds on all basis triples:
• every triple in D3 is associative because D ∼
= k × k[Cn ] is associative;
• every triple with two factors in D and one in J is associative by the D-bimodule axioms on
X, Y, S;
• every triple in J 3 vanishes on both sides because J 2 ⊆ S and SJ = JS = 0;
• for triples with one factor in D and two in J, if either J-factor lies in S then both sides
vanish because SJ = JS = 0 and D preserves J and S; if both J-factors lie in X ∪ Y , any
incompatible Peirce idempotent vanishes on both sides, the unit actions of e1 , e2 agree by
the corner decomposition, and the three cyclic-index compatibilities hold directly:
(xi g a )yj = xi+a yj = δi+a,j s1 = δi,j−a s1 = xi yj−a = xi (g a yj ),
(g a yj )xi = yj−a xi = g i−j+a s2 = g a (g i−j s2 ) = g a (yj xi ),
yj (xi g a ) = yj xi+a = g i+a−j s2 = (g i−j s2 )g a = (yj xi )g a .
Because no product of two basis elements can produce e1 unless both factors are e1 , m is a twosided ideal of codimension 1 with Qn (k)/m ∼
= ke1 ∼
= k. Moreover, Qn (k) is indecomposable: let
c ∈ Z(Qn (k)) be a central idempotent. Since c commutes with e1 and e2 , its X- and Y -components
vanish, so c = µe1 + νs1 + h(g) + q(g)s2 with µ, ν ∈ k and h(g), q(g) ∈ k[Cn ]. Equating e1 Qn e1 components in c2 = c gives µ2 = µ (so µ ∈ {0, 1}, hence 2µ − 1 = ±1 ̸= 0 in every characteristic)
and (2µ − 1)ν = 0, forcing ν = 0. Centrality against x0 gives µx0 = cx0 = x0 c = x0 h(g); since
{x0 g a = xa }a∈Z/nZ is linearly independent, h(g) = µe2 . Writing z := q(g)s2 , we have c = µ · 1 + z
with z 2 = 0, so c2 = c yields (2µ − 1)z = 0 and therefore z = 0, i.e., c = µ · 1 ∈ {0, 1}.
13


In the given basis, the bilinear form B pairs e1 with s1 , g a with g 1−a s2 , xi with yi , and yj
with xj+1 (each with entry 1, all other entries 0). Thus B is a permutation matrix (det B = ±1),
hence nondegenerate. Checking (1) on every basis pair gives σ(e1 ) = e1 , σ(s1 ) = s1 , σ(g a ) = g a ,
σ(g a s2 ) = g a s2 , and
B(xi , yi ) = 1 = B(yi , xi+1 ) =⇒ σ(xi ) = xi+1 ,
B(yj , xj+1 ) = 1 = B(xj+1 , yj+1 ) =⇒ σ(yj ) = yj+1 .
Thus ord(σ) = n and Tr(σ) = (2n + 2) · 1k (as σ fixes the 2n + 2 basis vectors in e1 Qn e1 ⊕ e2 Qn e2
and permutes {xi } and {yj } without fixed points since n ≥ 2). In particular, B is non-symmetric
(B(x0 , y0 ) = 1 ̸= 0 = B(y0 , x0 )).
Now take u = e1 + g 1 ∈ U (Qn (k)) (with u−1 = e1 + g −1 ). Since σ(u) = u, we have
Nσ (u) = un = e1 + g n = e1 + e2 = 1 ∈ Z(Qn (k)).
Computing σ ′ (r) = uσ(r)u−1 on the basis gives σ ′ = Id on e1 Qn e1 ⊕ e2 Qn e2 , and
σ ′ (xi ) = (e1 + g 1 )xi+1 (e1 + g −1 ) = xi+1 g −1 = xi ,
σ ′ (yj ) = (e1 + g 1 )yj+1 (e1 + g −1 ) = g 1 yj+1 = yj .
Hence σ ′ = IdQn (k) , so B ′ is symmetric while B is non-symmetric (a characteristic-independent
obstruction: σ ̸= Id cannot be similar to σ ′ = Id). By Lemma 2.2(i), B and B ′ are never
homothetic over any extension K/k.
Proof of (ii). We verify that Hn (ω) is a well-defined n3 -dimensional unimodular pointed Hopf
algebra. Because k contains a primitive n-th root of unity ω, the derivative of T n − 1 at ω is
nω n−1 =
̸ 0, so char(k) ∤ n. Define an associative multiplication on the n3 -dimensional k-vector
space with basis {g a xb y c : 0 ≤ a, b, c ≤ n − 1} by
(

(g x y )(g x y ) =
a1 b1 c1

a2 b2 c2

ω e g (a1 +a2 ) mod n xb1 +b2 y c1 +c2
0

if b1 + b2 < n, c1 + c2 < n,
otherwise,

(16)

where e := (c1 − b1 )a2 + c1 b2 . Associativity of (16) holds directly: on any triple (ai , bi , ci )3i=1 with
b1 + b2 + b3 < n and c1 + c2 + c3 < n, both parenthesizations yield the exact same exponent
(c1 − b1 )(a2 + a3 ) + (c2 − b2 )a3 + c1 (b2 + b3 ) + c2 b3 (and zero otherwise). The generators g = g 1 x0 y 0 ,
x = g 0 x1 y 0 , y = g 0 x0 y 1 satisfy all relations of (15) and span the quotient via the monomials g a xb y c ,
so (15) has dimension exactly n3 with basis {g a xb y c }. To check that ∆ is an algebra homomorphism:
∆(g)n = g n ⊗ g n = 1 ⊗ 1; ∆(g)∆(x) = gx ⊗ g + g 2 ⊗ gx = ω(xg ⊗ g + g 2 ⊗ xg) = ω∆(x)∆(g) and
similarly ∆(g)∆(y) = ω −1 ∆(y)∆(g); using xy = ω −1 yx, xg = ω −1 gx, and gy = ω −1 yg,
∆(x)∆(y) = xy ⊗ 1 + xg ⊗ y + gy ⊗ x + g 2 ⊗ xy
= ω −1 yx ⊗ 1 + gx ⊗ y + yg ⊗ x + g 2 ⊗ yx = ω −1 ∆(y)∆(x).


Furthermore, A := x ⊗ 1 and Bop := g ⊗ x satisfy Bop A = ωABop ; because ω is a primitive n-th
n =
root of unity, the q-binomial coefficients nr ω vanish for 1 ≤ r ≤ n − 1, giving ∆(x)n = An + Bop
xn ⊗ 1 + g n ⊗ xn = 0. The same argument with ω −1 gives ∆(y)n = 0. Coassociativity and counit
axioms hold immediately on the skew-primitive generators x, y and group-like generator g, and
extend to all of Hn (ω) since ∆ and ε are algebra homomorphisms. For the antipode S, S reverses
n
all defining relations: S(g)n = g −n = 1, S(x)n = (−g −1 x)n = (−1)n ω −( 2 ) g −n xn = 0, similarly
S(y)n = 0, S(x)S(g) = (−g −1 x)g −1 = −ωg −2 x = ωS(g)S(x), S(y)S(g) = ω −1 S(g)S(y), and
S(y)S(x) = ω −1 g −2 yx = ω −1 S(x)S(y), so S extends uniquely to an algebra anti-homomorphism
of Hn (ω). On generators, S(x) · 1 + S(g)x = −g −1 x + g −1 x = 0 = xS(1) + gS(x) (and identically
for y, g); because ∆ is multiplicative and S is anti-multiplicative, the set of elements satisfying
14


m(S ⊗ Id)∆(h) = ε(h)1 = m(Id ⊗S)∆(h) is a subalgebra of Hn (ω), so the antipode axiom holds
identically on Hn (ω).
Because ε : Hn (ω) → k is a surjective algebra homomorphism, m = ker(ε) is a two-sided
ideal with Hn (ω)/m ∼
= k. For indecomposability and non-locality, let J := (x, y) ◁ Hn (ω); then
2n−1
∼ k[Cn ] ∼
J
= 0 and Hn (ω)/J =
= k n (as char(k) ∤ n), so J = rad(Hn (ω)) and the Fourier
1 Pn−1 −jr r
idempotents ej = n r=0 ω g (j ∈ Z/nZ) are n ≥ 2 primitive orthogonal idempotents. Since
xg r = ω −r g r x, we have
X
X
1 n−1
1 n−1
−jr
r
xej =
ω xg =
ω −(j+1)r g r x = ej+1 x ̸= 0
n r=0
n r=0

(and similarly yej = ej−1 y ̸= 0), so every central idempotent must take a constant value in
{0, 1} along the connected n-cycle of vertices; thus Hn (ω) is indecomposable and non-local. To
verify pointedness, grade Hn (ω) as a coalgebra by total (x, y)-degree d = b + c; its degree-0
subcoalgebra is k[Cn ], and in the dual algebra Hn (ω)∗ the annihilator of k[Cn ] is a nilpotent ideal
(convolution strictly increases the minimum positive degree of a nonzero pairing, while total degree
is bounded by 2n − 2) with quotient k[Cn ]∗ ∼
(equivalently
= k n , so every simple Hn (ω)∗ -module
P
a n−1 y n−1
every simple subcoalgebra of Hn (ω)) is 1-dimensional. Note also that Λ = ( n−1
a=0 g )x
satisfies gΛ = Λg = Λ and xΛ = Λx = yΛ = Λy = 0, so Λ is a nonzero two-sided integral in
Hn (ω) and Hn (ω) is unimodular. Moreover, for any PBW monomial h = g a xb y c , expanding
∆(h) = (g ⊗ g)a (x ⊗ 1 + g ⊗ x)b (y ⊗ 1 + g ⊗ y)c shows that the first tensor factor reaches xn−1 y n−1
only when b = c = n − 1 and every skew-primitive term contributes to the first tensor factor,
giving (g a xn−1 y n−1 ) ⊗ g a ; hence (λ ⊗ Id)∆(h) = δa,0 · 1 = λ(h)1, so λ is a right integral in Hn (ω)∗ .
Now compute B(t1 , t2 ) = λ(t1 t2 ) on basis monomials t1 = g a1 xb1 y c1 and t2 = g a2 xb2 y c2 . By
(16), B(t1 , t2 ) ̸= 0 if and only if a1 + a2 ≡ 0 (mod n), b1 + b2 = n − 1, and c1 + c2 = n − 1, so B is
a monomial matrix with nonzero entries in ⟨ω⟩, hence nondegenerate. Comparing the exponents
e12 of t1 t2 and e21 of t2 t1 modulo n for this complementary pair yields
e12 = (c1 − b1 )(−a1 ) + c1 (n − 1 − b1 ) ≡ (b1 − c1 )a1 − c1 − c1 b1
e21 = (b1 − c1 )a1 + (n − 1 − c1 )b1 ≡ (b1 − c1 )a1 − b1 − c1 b1

(mod n),

(mod n),

whence e12 − e21 ≡ b1 − c1 (mod n). Therefore B(t1 , t2 ) = ω b1 −c1 B(t2 , t1 ), so
σ(g a xb y c ) = ω b−c g a xb y c .
n−1 −c
b
Thus ord(σ) = n and Tr(σ) = n n−1
= 0. For the group-like unit u = g −1 , we
c=0 ω
b=0 ω
have σ(g −1 ) = g −1 , so Nσ (g −1 ) = (g −1 )n = 1 ∈ Z(Hn (ω)). Yet

P

 P


σ ′ (g a xb y c ) = g −1 (ω b−c g a xb y c )g = ω b−c · ω c−b g a xb y c = g a xb y c ,
so σ ′ = Id (Tr(σ ′ ) = n3 · 1k ̸= 0 since char(k) ∤ n) and B ′ is symmetric while B is non-symmetric.
By Lemma 2.2(i), B and B ′ are never homothetic over any extension K/k.
Proof of (iii). In A6 (ω), every triple product of elements in {x, y, xy, yx} vanishes, and m =
spank {e2 , x, y, xy, yx} is a two-sided ideal with A6 (ω)/m ∼
= ke1 ∼
= k. Indecomposability follows
from e1 xe2 = x ̸= 0, and non-locality from the orthogonal idempotents e1 , e2 . The form B has
B(e1 , xy) = B(xy, e1 ) = 1, B(e2 , yx) = B(yx, e2 ) = ω −1 , B(x, y) = 1, and B(y, x) = ω −1 , so
det B = −ω −3 ̸= 0 and σ = diag(1, 1, ω, ω −1 , 1, 1) has exact order n. For u = e1 + ωe2 , σ(u) = u,
so Nσ (u) = un = e1 + ω n e2 = 1 ∈ Z(A6 (ω)), whereas σ ′ (x) = (e1 + ωe2 )(ωx)(e1 + ω −1 e2 ) = x and
σ ′ (y) = y, giving σ ′ = Id (B ′ symmetric) while B is non-symmetric.
Proof of (iv). First suppose char(k) = 2 and n = 1. Consider the 6-dimensional indecomposable
non-local algebra A6 (1) of part (iii) with λ(xy) = λ(yx) = 1 (all other basis values 0). Its
Gram matrix is symmetric, nondegenerate (det B = 1), and has zero diagonal, so B is symmetric
(σ = Id) and alternating over every extension K/k. The element xy ∈ A6 (1) is central (since
15


e1 (xy) = xy = (xy)e1 , e2 (xy) = 0 = (xy)e2 , and x, y annihilate xy on both sides) with (xy)2 = 0,
so u := 1 + xy ∈ Z(A6 (1))× satisfies Nσ (u) = u ∈ Z(A6 (1)) and σ ′ = Id. However, B ′ (1, 1) =
λ(1 + xy) = 1 ̸= 0, so B ′ is non-alternating, and by Lemma 2.2(ii) B and B ′ are not homothetic
over any extension K/k.
Now let char(k) ̸= 2 and n = 1 (so σ = IdR and B is symmetric). First suppose k is
quadratically closed (k × = (k × )2 ). If Nσ (u) = u ∈ Z(R), then B ′ is also symmetric, since
B ′ (r, s) = B(r, su) = B(su, r) = B(s, ur) = B(s, ru) = B ′ (s, r) for all r, s ∈ R (cf. Lemma 7 of [5],
which requires no locality assumption). Over any field of characteristic ̸= 2, every nondegenerate
symmetric bilinear form on a finite-dimensional vector space R is orthogonal-basis diagonalizable;
since k × = (k × )2 , each diagonal entry can be normalized to 1 by scaling basis vectors. Thus B
and B ′ are congruent to the identity matrix, hence isometric and a fortiori homothetic over k.
Conversely, suppose k is not quadratically closed, and choose c ∈ k × \ (k × )2 . Consider the
2-dimensional commutative group algebra R = k[C2 ] ∼
= k × k (valid since char(k) ̸= 2), with
augmentation ideal m = {0} × k satisfying R/m ∼
= k. Take the symmetric associative form
B((a1 , a2 ), (b1 , b2 )) = a1 b1 + a2 b2 (matrix I2 , det B = 1) and the central unit u = (1, c) ∈ Z(R)× .
Then Nσ (u) = u ∈ Z(R), and B ′ ((a1 , a2 ), (b1 , b2 )) = a1 b1 + ca2 b2 has matrix diag(1, c) with
det B ′ = c. If there existed α ∈ k × and V ∈ GL2 (k) with B ′ = αV T BV , taking determinants
would give c = det B ′ = α2 (det V )2 det B = (α det V )2 ∈ (k × )2 , contradicting the choice of c.

6

Conclusion

We have determined completely and unconditionally the universal validity of Murray’s Conjecture 16 from [5] across all pairs (k, n) of fields k and Nakayama orders n ≥ 1 (allowing arbitrary
finite dimensions) and all characteristics. In the local setting (R, m) with R/m ∼
= k and ord(σ) = n,
the conjecture holds universally for (k, n) if and only if char(k) ∤ 2n: when char(k) ∤ 2n, our
constructive Maschke-Catalan factorization V = SW −1 produces an explicit unipotent homothety
over k without requiring algebraic closure, whereas whenever char(k) | 2n explicit local counterexamples fail over every field extension via an alternating-form obstruction (at char(k) = 2)
or a Nakayama rank jump of +4 (at odd char(k) = p | n). In the literal non-local setting of [5]
∼ k), strictly non-local Conjecture 16 fails for every
(retaining only a codimension-one ideal R/m =
n ≥ 2 over every field k (including finite-dimensional indecomposable unimodular pointed Hopf
algebras over C), fails for n = 1 over every field of characteristic 2 (via A6 (1)), and for n = 1 with
char(k) ̸= 2 holds universally over k if and only if k is quadratically closed.

A

Verification Architecture and Reproducibility Ledger

All proofs of our main results in Sections 2 through 5 are complete and auditable by hand (with
the forward implication of Theorem 3.3(i) citing Murray’s Theorem 15 [5]). As an independent
machine check, the accompanying public MIT repository (https://github.com/lluiseriksson/
murray-frobenius-homothety) provides five verification layers, summarized with their exact
scopes in Table 2 and Table 3.

Exact Reproduction Commands
From the repository root on Linux (using the pinned dependencies in requirements.txt, matching
GitHub Actions CI):
pip install -r requirements.txt
sha256sum --check SHA256SUMS
python3 verify/verify_zero_float.py
python3 verify/hp_check.py
pytest -W error -v
16


Table 2: Exact verification layer coverage in the public companion repository.
Layer / Script

Arithmetic / Engine

verify/verify_zero_float.py

Catalan series k ≤ 20; Ex. 17 unrestricted 5-symbol
norm and 4-symbol (ϵ, c, d, f ) direct equality with (12);
Rcyc (n) (n = 2..5) over Q; F3 [t]/(t4 ) ⊗ REx17
(L = 7 > p = 3); Thm. 4.4a (n = 1..6); Thm. 4.4b dim
40 (p ∈ {3, 5, 7, 11, 13}) and
(p, n) ∈ {(3, 3), (3, 6), (5, 5), (7, 7)}; Qn (n = 2..6), full
6 × 6 Gram A6 (ω) (n = 2..6), A6 (1) char 2, Hn (ω)
(full
P jassoc. n = 2, 3; pairings/trace/twist n = 2..4;
ω = 0), Q[C2 ]
50-digit mpmath
Selected non-rational
√ complex Ex. 17
(HP_ALL_PASS)
(ϵ = π, c = e, d = 2, f = γ) and Rcyc (n) (n = 2..5)
residuals asserted < 10−45 at 50-digit precision (before
JSON float serialization); complex traces of Hn (e2πi/n )
(n = 2..5) and A6 (e2πi/n ) (n = 2..8)
pytest -W error (9
AST (0, 0, 0) audit; Z[1/2] denominators; full
basis-level counit, coproduct, and antipode verification
tests)
on H2 (−1); fixed rational Ex. 17 samples; negative
controls (non-central norm, GL2 (F2 ) exhaustive search,
non-local and char-p obstructions)
Pure-Init
46 audited theorems (Table 3),
Lean 4.36.0
-DwarningAsError=true, 0
sorry/admit/native_decide, axioms
⊆ {propext, Quot.sound}
Selected ledger parity Verifies selected ledger constants, Lean/pytest counts,
single-document integrity, author spelling, and prose
punctuation

verify/hp_check.py

tests/test_adversarial.py

lean/MurrayFrobenius/

verify/check_tex_parity.py

Exact Scope Verified

Exact
Z, Q, Fp , Q[ω]/(Φn ),
AST (0, 0, 0)
zero-float

python3 verify/check_tex_parity.py
cd lean && lake build
lake env lean AuditAxioms.lean > /tmp/axioms.out
python3 -c ’
import pathlib, re
for p in pathlib.Path(".").rglob("*.lean"):
txt = p.read_text(encoding="utf-8")
assert not re.search(r"\b(sorry|admit|native_decide)\b", txt)
raw = pathlib.Path("/tmp/axioms.out").read_text(encoding="utf-8")
lines = [l.strip() for l in raw.splitlines() if l.strip()]
assert len(lines) == 46
for l in lines:
if "does not depend on any axioms" not in l:
m = re.search(r"\[(.*)\]", l).group(1)
ax = {x.strip() for x in m.split(",") if x.strip()}
assert ax <= {"propext", "Quot.sound"}, l
print("LEAN_AXIOM_AUDIT_PASS")
’

References
[1] N. Andruskiewitsch and H.-J. Schneider, Lifting of quantum linear spaces and pointed Hopf
algebras of order p3 , J. Algebra 209 (1998), no. 2, 658-691.
[2] M. Helbig, On the lifting of Nichols algebras, Comm. Algebra 40 (2012), no. 9, 3317-3351.
17


Table 3: Honest breakdown of the 46 Lean 4.36.0 theorems audited in lean/AuditAxioms.lean
(pure-Init, standard axioms ⊆ {propext, Quot.sound}).
Module

Decls Nature of Formalized Statements

CatalanSqrt.lean

4

HomothetyCore.lean

11

Certificates.lean
(universal)

2

Certificates.lean (finite
certificates)

29

Universal abstract theorems: Segner convolution (scaledConv_eq_zero),
catalanSqrt_self_adjoint, catalanSqrt_sq (∀L ≥ 1),
homothety_factorization
Universal abstract theorems: Murray Lemmas 2, 4, 6, 12,
transpose_ell_rho, sigmaPrime_pow_id, pulled_back_self_adjoint,
maschke_intertwiner, filtration_nilpotent,
filtration_unipotent_comp
Universal symbolic and arithmetic theorems:
ex17_universal_homothety (∀ϵ, c, d, f ∈ Z, (4V )T B(4V ) = 16B ′ ),
no_int_sqrt_two (Q[C2 ])
Concrete finite-matrix and algebra kernel certificates (rfl, zero
native_decide): A6 (−1) (6), H2 (−1) (5), Q2 (6), Q3 (6), char 2
n = 1, 2 (3), char 3 M3 and rank jump (3)

[3] R. A. Horn and V. V. Sergeichuk, Canonical forms for complex matrix congruence and
*congruence, Linear Algebra Appl. 416 (2006), no. 2-3, 1010-1032.
[4] W. Murray, Nakayama automorphisms of Frobenius algebras, J. Algebra 269 (2003), no. 2,
599-609.
[5] W. Murray, Bilinear forms on Frobenius algebras, J. Algebra 293 (2005), no. 1, 89-101. (Also
arXiv:1401.6486.)
[6] T. Nakayama, On Frobeniusean algebras. I, Ann. of Math. (2) 40 (1939), 611-633.
[7] T. Nakayama, On Frobeniusean algebras. II, Ann. of Math. (2) 42 (1941), 1-21.
[8] C. Riehm, The equivalence of bilinear forms, J. Algebra 31 (1974), 45-66.
[9] Y. Watanabe, Symmetric algebras and 3-fold multilinear forms, Comm. Algebra 20 (1992),
no. 2, 563-571.

18
