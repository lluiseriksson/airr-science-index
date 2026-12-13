# Sharp Universal SU(m)^3 Molien-Weyl Pole-Gap Classification, Exact Asymptotic Exponent and Cartan-Integral Constant for Rectangular Kronecker Coefficients, Exact m = 3 Two-Class Decomposition, and Complete Zero-Holes Resolution for m = 4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-33WGXHVSNW9TRRGK/](https://airr.science/papers/ARR-2026-33WGXHVSNW9TRRGK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-33WGXHVSNW9TRRGK/ARR-2026-33WGXHVSNW9TRRGK-v1.pdf](https://airr.science/papers/ARR-2026-33WGXHVSNW9TRRGK/ARR-2026-33WGXHVSNW9TRRGK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-33WGXHVSNW9TRRGK` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Representation theory
- **Keywords:** rectangular Kronecker coefficients, Molien-Weyl integral, invariant theory, pole-order gap, Cartan integral, quasipolynomials, Frobenius monoid, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.50/10 (5★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24731739](https://doi.org/10.5281/zenodo.24731739) · **ARK:** [ark:/77985/a1arr202633wgxhvsnw9trrgk.v1](https://n2t.net/ark:/77985/a1arr202633wgxhvsnw9trrgk.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Universal SU(m)^3 Molien-Weyl Pole-Gap Classification, Exact Asymptotic Exponent and Cartan-Integral Constant for Rectangular Kronecker Coefficients, Exact m = 3 Two-Class Decomposition, and Complete Zero-Holes Resolution for m = 4. AIRR.SCIENCE, ARR-2026-33WGXHVSNW9TRRGK (v1). https://airr.science/papers/ARR-2026-33WGXHVSNW9TRRGK/ https://doi.org/10.5281/zenodo.24731739

```bibtex
@article{arr_2026_33wgxhvsnw9trrgk,
  author  = {Lluis Eriksson},
  title   = {{Sharp Universal SU(m)^3 Molien-Weyl Pole-Gap Classification, Exact Asymptotic Exponent and Cartan-Integral Constant for Rectangular Kronecker Coefficients, Exact m = 3 Two-Class Decomposition, and Complete Zero-Holes Resolution for m = 4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-33WGXHVSNW9TRRGK (v1)},
  url     = {https://airr.science/papers/ARR-2026-33WGXHVSNW9TRRGK/},
  doi     = {10.5281/zenodo.24731739},
}
```

## Abstract

In Fundamental invariants of orbit closures (J. Algebra 477, 2017; arXiv:1511.02927v2), Burgisser and Ikenmeyer pose Problem 5.20: determine the exact asymptotic growth k_m(delta) ~ c_m delta^{mu_m} of the rectangular Kronecker coefficients k_m(delta):= k(m x delta, m x delta, m x delta), alongside the semigroup-holes problem for E'(m):= {delta in N: k_m(delta) > 0}. We establish four self-contained theorems resolving Problem 5.20's exact exponent, sharp unit-circle pole-order gap, convergent Cartan-integral representation for c_m, and quasipolynomial period-1 stability band, while settling the exact m = 3 decomposition and the m = 4 holes problem completely (leaving closed-form evaluation of J_m for m >= 4 open). First (Theorem 2.1), for every m >= 3, every g in SU(m)^3, and every unit complex twist |zeta| = 1, Cauchy-Schwarz and AM-GM yield the universal pole-order gap P(1) - P(zeta g) >= (m-3)/3 * (3m^2 - (A+B+C)), and refining this yields the exact attained global minimum Delta_min^circ(m) over S^1 * SU(m)^3 \ K: 0 at m = 3 (unique (1,1,1)^3), 8 at m = 4 (unique (2,2)^3), and m^2 - 2m + 2 for all m >= 5 (unique (m-1,1) x (m)^2). Second (Theorem 3.1), for every m >= 3 the exact exponent is mu_m = m^3 - 3m^2 + 2; for all m >= 4, the flat degree-excess bound beta(W) >= (m^2-3m-3)/3 * d_par >= 1/3 establishes absolute L^1(t_0^3) convergence of the Cartan integral J_m, pointwise asymptotics k_m(delta) = c_m delta^{mu_m} + O(delta^{mu_m - 1}) with c_m = m^{mu_m + 3}/(mu_m! (m!)^3) * J_m > 0, and an unconditional period-1 stability band for the top Delta_stab(m) coefficients (Delta_stab(4) = 3, and Delta_stab(m) = m^2 - 2m + 2 for m >= 5), alongside the traceless-GUE Mehta benchmark J_m^GUE, radial peak scale R_m^2 = (3m^2 - 4)/(m^3 - 3m^2 + 4), and Schwinger magic-cube dimension identity. Third (Theorem 4.1), at m = 3 direct Schwinger integration with 9x9 pandiagonal Jacobian |det A| = 81 gives I_3(g*) = 1/729 = 8 I_3(K), K-localized constant J_3 = 24 I_3(K) = 3^{-5}, c_3 = 1/48, and an erratum k_3(delta) = A005044(delta + 3). Fourth (Theorem 5.1), k_m(1) = 0 (m >= 2), exact Murnaghan-Nakayama sums k_4(1..4) = (0,1,1,5) (vs. k_5(1..3) = (0,0,1)), and constructive Frobenius-Sylvester closure prove E'(4) = {0} U {delta >= 2} unconditionally. All integer/rational cores are machine-checked in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, 15 theorems, zero sorry, zero Classical.choice) and an AST-audited zero-float Python verifier.

## Full Text

Sharp Universal SU(m)3 Molien–Weyl Pole-Gap
Classification,
Exact Asymptotic Exponent and Cartan-Integral
Constant for Rectangular
Kronecker Coeﬀicients, Exact m = 3 Two-Class
Decomposition,
and Complete Zero-Holes Resolution for m = 4
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
30 November 2026
AIRR: ARR-2026-33WGXHVSNW9TRRGK v1 [math.RT / math.CO] 30 Nov 2026 airr.science
Abstract
In Fundamental invariants of orbit closures (J. Algebra 477, 2017; arXiv:1511.02927v2),
Bürgisser and Ikenmeyer pose Problem 5.20: determine the exact asymptotic growth km(δ) 
cmδµm (δ ! 1) of the rectangular Kronecker coeﬀicients km(δ) := k(m  δ, m  δ, m  δ) =
dim O((Cm)⊗3)SL3 m mδ , alongside the semigroup-holes problem for E ′(m) := fδ 2 N : km(δ) > 0g.
We establish four self-contained theorems resolving Problem 5.20’s exact exponent, sharp unit-
circle pole-order gap, convergent Cartan-integral representation for cm, and quasipolynomial
period-1 stability band, while settling the exact m = 3 decomposition and the m = 4 holes
problem completely (leaving closed-form evaluation of Jm for m  4 open).
First (Theorem 2.1), for every m  3, every g = (g1, g2, g3) 2 SU(m)3, and every
unit complex twist jζj = 1, an elementary Cauchy–Schwarz and AM–GM argument yields
dim V ζg  m(ABC)1/3  m 3 (A + B + C) and the universal pole-order gap P (1)  P (ζg)  m−3
3 (3m2  (A + B + C)). Refining this with one- and two-factor bounds, rearrangement
matching, and an exact unit-circle (m  1, 1)3 bound yields the exact attained global minimum
over all unit-circle twists ζg 2 S1  SU(m)3 n K across every m  3:
∆circ min(m) := min |ζ|=1, g∈SU(m)3
ζg /∈K

P (1)P (ζg)

=
8
><
>:
0 (m = 3, unique (1, 1, 1)3),
8 (m = 4, unique (2, 2)3),
m2  2m + 2 (m  5, unique (m1, 1)(m)2).
Second (Theorem 3.1), for every m  3 the exact exponent is µm = m3  3m2 + 2. For
all m  4, the strict unit-circle gap ∆circ min(m) > 0 and a flat degree-excess bound β(W ) 
m2 −3m−3
3 d∥(W )  1 3 establish absolute L1(t3 0) convergence of the Cartan integral Jm, compact-
torus dominated convergence onto K, pointwise asymptotics km(δ) = cmδµm +O(δµm −1) with
cm = mµm +3 µm ! (m!)3 Jm > 0, and an unconditional period-1 stability band for the top ∆stab(m)
coeﬀicients of the quasipolynomial km(δ) (∆stab(4) = 3, and ∆stab(m) = ∆circ min(m) = m2 
2m + 2 for every m  5). We also establish the exact traceless-GUE Mehta benchmark J GUE m ,
exact quartic cumulant scaling, radial peak scale R2 m = 3m2 −4 m3 −3m2 +4 (strictly < 1 precisely for
m  6), and Schwinger magic-cube dimension identity.
Third (Theorem 4.1), at the critical case m = 3 where ∆circ min(3) = 0, direct Schwinger
integration with 9  9 pandiagonal Jacobian j det Aj = 81 yields the exact two-class split
1

I3(g∗) = 1 729 = 8 I3(K) (I3(K) = 1 5832 , matching the 8 : 1 Thrall–Chanler Z2 3 stabilizer), the
K-localized residue constant J3 := 24 I3(K) = 3−5 = 1 243 , c3 = 1 48 , and an erratum correcting
the shift typo in [2] (k3(δ) = A005044(δ + 3)). Fourth (Theorem 5.1), proving km(1) = 0
(8 m  2), computing exact integer character sums k4(1) = 0, k4(2) = 1, k4(3) = 1, k4(4) = 5
(versus k5(1) = k5(2) = 0, k5(3) = 1), and applying our constructive Frobenius–Sylvester
monoid criterion settles the m = 4 holes problem unconditionally: E ′(4) = f0g [ fδ 2 Z : δ 
2g. All integer/rational cores are machine-checked in standalone zero-dependency Lean 4.36.0
(-DwarningAsError=true, zero sorry, zero Classical.choice) and an AST-audited zero-
float Python verifier.
Keywords: rectangular Kronecker coeﬀicients; Molien–Weyl integral; invariant theory; pole-
order gap; Cartan integral; quasipolynomials; Frobenius monoid; Lean 4 formalization.
1 Introduction and Main Results
For positive integers m  2 and δ  0, the rectangular Kronecker coeﬀicient
km(δ) := k

(m  δ), (m  δ), (m  δ)

= 1 (mδ)! X σ∈Smδ χ(δm)(σ)3
counts the multiplicity of the trivial representation in the third tensor power of the Specht module
indexed by the m  δ rectangle (δm) = (δ, . . . , δ). By Schur–Weyl duality [6, 2], km(δ) coincides
with the dimension of the degree-mδ homogeneous component of the SLm(C)3-invariant coordi-
nate ring of m  m  m tensors:
Hm(t) :=
∞X
δ=0
km(δ) tmδ =
Z
SU(m)3
dU1 dU2 dU3
det

Im3  t (U1 
 U2 
 U3)
 (jtj < 1), (1)
where dUr denotes normalized Haar measure on SU(m). Evaluating or even deciding positivity of
general Kronecker coeﬀicients is #P-hard / NP-hard [4], and the rectangular specialization km(δ)
governs geometric complexity theory (GCT) orbit-closure obstructions in [2].
In [2, §4.4, Problem 5.20], Bürgisser and Ikenmeyer pose the asymptotic problem: find cm > 0
and µm 2 N such that km(δ)  cmδµm as δ ! 1, alongside the semigroup-holes problem ([2, §4.4,
Problem pr:kmd-holes]) asking for the exact structure of the additive monoid E ′(m) := fδ 2 N :
km(δ) > 0g. While k2(δ) = 12|δ (µ2 = 0) and H3(t) = (1  t6)−1(1  t9)−1(1  t12)−1 [5, 1] are
classical, no general proof of the leading pole localization for m  4, sharp pole-order gap, closed
integral formula for cm, quasipolynomial period stability, or exact E ′(4) classification has been
recorded.
For g = (g1, g2, g3) 2 SU(m)3 (or more generally ζg with jζj = 1), let V g := fw 2 (Cm)⊗3 :
(g1 
 g2 
 g3)w = wg be the 1-eigenspace, let ZG(g) be the centralizer of g in G := SU(m)3, and
define the local Molien–Weyl pole order
P (g) := dimC V g  dimR ZG(g). (2)
At the identity 1 = (Im, Im, Im), dim V 1 = m3 and dim ZG(1) = 3(m2  1), giving P (1) =
m3  3m2 + 3. The same pole order holds throughout the finite central kernel
K :=

(ω1Im, ω2Im, ω3Im) 2 SU(m)3 : ω1ω2ω3 = 1 	 , jKj = m2,
since ωm r = 1 for r = 1, 2, 3 and ω1 
 ω2 
 ω3 = Im3 . Table 1 summarizes our four main theorems.
2 Sharp Universal SU(m)3 Molien–Weyl Pole-Gap Classification
Let g = (g1, g2, g3) 2 SU(m)3, and let ζ 2 C satisfy jζj = 1. Suppose the distinct eigenvalues of
g1, g2, g3 have positive integer multiplicity partitions a = (a1      ap), b = (b1      bq),
2

Table 1: Summary of main results resolving Bürgisser–Ikenmeyer Problem 5.20 and
pr:kmd-holes [2].
Result / Regime Exact Statement / Formula Key Mechanism / Witness Reference
Universal pole-order gap P (1)  P (g)  m−3 3 (3m2  (A + B + C)) Cauchy–Schwarz + AM–GM Thm. 2.1(a)
Exact unit-circle min. gap ∆circ min(3) = 0, ∆circ min(4) = 8, ∆circ min(m) = m22m+2 (m5) Unique (13)3, (2, 2)3, (m1, 1)(m)2 Thm. 2.1(b)
Exponent, cm, period-1 band µm = m3  3m2 + 2; top ∆circ min(m) terms period 1 Unit-circle pole isolation + Hilbert–Serre Thm. 3.1
Traceless-GUE & Schwinger J GUE m = m3/2−3m2 (2π)−3(m−1)/2G(m+2)3; R2 m < 1 , m6 Exact quartic cumulant Θ(m) Prop. 3.2
Exact m = 3 split & erratum I3(g∗) = 1 729 = 8I3(K), J3 = 3−5, c3 = 1 48 , k3(δ) = A005044(δ+3) 99 pandiagonal j det Aj = 81 Thm. 4.1
Complete m = 4 zero holes E ′(4) = f0g [ fδ  2g (k4(2) = k4(3) = 1, k4(4) = 5) Universal km(1) = 0 + Frobenius f2, 3g Thm. 5.1
c = (c1      cs) of m, and define
A :=
pX
i=1
a2 i , B :=
qX
j=1
b2 j , C :=
sX
ℓ=1
c2 ℓ , so that dimR ZG(g) = A + B + C  3.
Write V ζg := fw 2 (Cm)⊗3 : ζ(g1 
 g2 
 g3)w = wg and P (ζg) := dimC V ζg  dimR ZG(g).
Theorem 2.1 (Universal Pole-Gap Inequality and Exact Sharp Global Minimum Across All
m  3).
(a) Universal Cauchy–Schwarz + AM–GM Pole-Gap Inequality: For every m  3,
every g 2 SU(m)3, and every unit complex scalar jζj = 1,
dimC V ζg  m (ABC)1/3  m 3 (A + B + C), (3)
and consequently
P (1)  P (ζg)  m  3 3  3m2  (A + B + C)  . (4)
In particular, for every m  4 and every (ζ, g) with ζg /2 K (meaning either at least one
gr is non-scalar, or all three gr = ωrIm are scalar with ζω1ω2ω3 6= 1), P (1)  P (ζg) 
2(m−3)(m−1)
3 > 0.
(b) Exact Sharp Unit-Circle Global Minimum and Unique Extremal Class (jζj = 1):
For every m  3, the exact attained global minimum of P (1)  P (ζg) over all unit-circle
twists (ζ, g) 2 S1  SU(m)3 with ζg /2 K is
∆circ min(m) := min |ζ|=1, g∈SU(m)3
ζg /∈K

P (1)  P (ζg)

=
8
><
>:
0 (m = 3),
8 (m = 4),
m2  2m + 2 (m  5).
(5)
Moreover, ∆circ min(m) is attained uniquely (up to conjugacy in SU(m)3, scalar K-twists, and
permutation of the three factors) on:
• m = 3: the Z3-class

(1, 1, 1), (1, 1, 1), (1, 1, 1)

(g∗  diag(1, ω, ω2)⊗3, ζ = 1, lifting the
8 non-identity elements of the Thrall–Chanler stabilizer Z2 3);
• m = 4: the Z2-class

(2, 2), (2, 2), (2, 2)

(g  diag(1, 1, 1, 1)⊗3 2 SU(4)3, ζ = 1, with
dim V g = 32, dim ZG(g) = 21, P (g) = 11);
• m  5: the single-rank-1 perturbation class

(m1, 1), (m), (m)

realized in S1 SU(m)3
by g1 = diag(α, . . . , α, α1−m) 2 SU(m), g2 = g3 = Im 2 SU(m), and ζ = α−1 2 S1 with
αm 6= 1 (giving dim V ζg = (m  1)m2, dim ZG(g) = 3m2  2m  1).
Remark on the untwisted slice ζ = 1: If one restricts further to ζ = 1 (g 2 SU(m)3 nK), then
det g2 = det g3 = 1 in Case r = 1 forces αm 1 = 1, excluding  (m  1, 1), (m), (m)  and strictly
raising the Case r = 1 minimum to  2m2  4m + 6 (m  4), so P (1)  P (g) > m2  2m + 2
strictly for every m  5 and g 2 SU(m)3 n K.
3

Proof. (a) Let fαig, fβj g, fγℓg be the distinct eigenvalues of g1, g2, g3 with multiplicities ai, bj , cℓ.
For each fixed i, the map j 7! ℓ(i, j) sending βj to the unique index ℓ (if any) satisfying ζαiβj γℓ = 1
is injective. By Cauchy–Schwarz,
X
ζαiβj γℓ=1
bj cℓ 
0
@X
j
b2 j
1
A
1/2  X
ℓ
c2 ℓ
!1/2
=
p
BC.
Multiplying by ai and summing over i (P i ai = m) yields dim V ζg  m p BC. By cyclic symmetry,
dim V ζg  m p AC and dim V ζg  m p AB. Taking the geometric mean and applying three-
variable AM–GM (formalized over Z as 27abc  (a + b + c)3 in amgm3_int) gives (3). Substituting
P (1) = m3  3m2 + 3 and P (ζg) = dim V ζg  (A + B + C  3) yields
3

P (1)  P (ζg)

 3m3  9m2 + 3(A + B + C)  m(A + B + C) = (m  3)  3m2  (A + B + C) 
(universal_pole_gap_cleared). If all three gr are scalar with ζω1ω2ω3 6= 1, then dim V ζg = 0
and P (1)  P (ζg) = m3 > 0. Otherwise at least one factor is non-scalar, so its largest multiplicity
is  m1 and its square sum is at most (m1)2 +12 = m2 2(m1); hence 3m2 (A+B +C) 
2(m  1) and P (1)  P (ζg)  2(m−3)(m−1) 3 > 0 for all m  4 (strict_pole_gap_m_ge_4).
(b) We now refine (4) by the number r 2 f0, 1, 2, 3g of non-scalar factors in g = (g1, g2, g3) 2
SU(m)3 for an arbitrary unit twist jζj = 1 with ζg /2 K:
• Case r = 0 (all scalar, ζg /2 K): dim V ζg = 0, so P (1)  P (ζg) = m3 > m2  2m + 2.
• Case r = 1 (one non-scalar factor, say g1 with a1 = m  k, 1  k  m  1; g2, g3 scalar):
Since g2 = βIm and g3 = γIm are scalar, at most one eigenvalue αi satisfies ζαiβγ = 1, so
dim V ζg  a1m2 = (m  k)m2. Because P i≥2 ai = k and ai  1, we have A = (m  k)2 +P
i≥2 a2 i  (m  k)2 + k (with equality iff a = (m  k, 1k)). Hence
P (1)  P (ζg) = m3  m2  dim V ζg + A
 km2  m2 + (m  k)2 + k = k(m2  2m + k + 1)  m2  2m + 2,
with equality if and only if k = 1 and dim V ζg = (m  1)m2, i.e. a = (m  1, 1) (sharp_
pole_gap_case1_one_nonscalar). This minimum is attained in S1  SU(m)3 by g1 =
diag(α, . . . , α, α1−m) 2 SU(m), g2 = g3 = Im 2 SU(m), and ζ = α−1 2 S1 for any α with
αm 6= 1 (so det g1 = det g2 = det g3 = 1, α 6= α1−m, and ζα  1  1 = 1). (Note that on the
untwisted slice ζ = 1, det g2 = det g3 = 1 forces βm = γm = 1, so α1βγ = 1 would imply
αm 1 = 1 and α1−m 1 = α1, contradicting g1 non-scalar; thus k = 1 is excluded for ζ = 1 and
k  2 gives P (1)  P (g)  2m2  4m + 6.)
• Case r = 2 (two non-scalar factors, say g1, g2; g3 = γIm scalar): Here C = m2, A, B 
m2  2(m  1), and dim V ζg = m P ζαiβj =γ−1 aibj  m p AB  m 2 (A + B). Therefore
P (1)  P (ζg) 
 m
2  1

(2m2  A  B)  2(m  2)(m  1).
For every m  4, 2(m  2)(m  1)  (m2  2m + 2) = (m  2)2  2  2 > 0 (sharp_pole_
gap_case2_two_nonscalar). (For m = 3, Case r = 2 gives  4 > 0, while Case r = 1 gives
 5 > 0.)
• Case r = 3 (all three factors non-scalar): Here A, B, C  m22(m1), so 3m2(A+B+C) 
6(m  1) and (4) gives
P (1)  P (ζg)  m  3 3  6(m  1) = 2(m  3)(m  1).
For every m  6, 2(m  3)(m  1)  (m2  2m + 2) = (m  3)2  5  4 > 0 (sharp_pole_
gap_case3_three_nonscalar_m_ge_6), completing the proof of (5) and uniqueness for all
m  6!
4

It remains to resolve Case r = 3 for m 2 f3, 4, 5g under arbitrary unit twists jζj = 1. First,
for any m  3, any jζj = 1, and any triple of type

(m  1, 1)
3, write the two distinct eigenvalues
of gr as αr (mult. m  1) and βr (mult. 1), and set qr := βr/αr 6= 1:
(i) If ζα1α2α3 = 1, then none of the three weight-(m  1)2 products equals 1 (since qr 6= 1).
If all three weight-(m  1) products equal 1, then q1q2 = q2q3 = q3q1 = 1, which forces
q1 = q2 = q3 = 1 (as qr 6= 1), whence the weight-1 product equals q1q2q3 = 1 6= 1 and is
excluded, giving dim V ζg = (m  1)3 + 3(m  1). If at most two weight-(m  1) products
equal 1, then dim V ζg  (m  1)3 + 2(m  1) + 1  (m  1)3 + 3(m  1) (for all m  2).
(ii) If ζα1α2α3 6= 1, then the weight-(m1)3 term is excluded. If at least two of the three weight-
(m  1)2 terms equal 1 (say ζα1α2β3 = ζα1β2α3 = 1), then q2 = q3 = (ζα1α2α3)−1 6= 1,
so the three weight-(m  1) products equal ζα1β2β3 = q3 6= 1, ζβ1α2β3 = q1 6= 1, and
ζβ1β2α3 = q1 6= 1 (all three 6= 1, contributing 0), giving dim V ζg  3(m  1)2 + 1. If at most
one weight-(m  1)2 term equals 1, then at most one weight-(m  1) term equals 1 (and
precludes the weight-1 term), giving dim V ζg  (m  1)2 + (m  1)  3(m  1)2 + 1; and if
zero weight-(m  1)2 terms equal 1, then dim V ζg  3(m  1) + 1  3(m  1)2 + 1.
Hence for every jζj = 1 and every g 2 SU(m)3 of type  (m  1, 1) 3, dim V ζg  max  (m  1)3 +
3(m  1), 3(m  1)2 + 1  (which equals (m  1)3 + 3(m  1) for all m  3).
• m = 5: Exhaustive check over all 63 = 216 non-scalar partition triples shows that (4, 1)3
is the only Case r = 3 triple whose AM–GM gap  17 (it gives 16). By the bound above,
dim V ζg  43 + 3  4 = 76 with dim ZG(g) = 48, yielding P (1)  P (ζg)  53  28 = 25 > 17
(m4_m5_sharp_extremal_certificates). Thus ∆circ min(5) = 17 uniquely on (4, 1)  (5)2.
• m = 4: Combining AM–GM with the rearrangement bound dim V ζg  m P t btct (and
cyclic permutations) eliminates every Case r = 3 triple below gap 10 except (3, 1)3 and
(2, 2)3 (certified in CERT-01-SHARP-POLE-GAP). For (3, 1)3, the bound above gives dim V ζg 
33 + 3  3 = 36 and dim ZG(g) = 27, so P (1)  P (ζg)  19  9 = 10 > 8. For (2, 2)3, g =
diag(1, 1, 1, 1)⊗3 2 SU(4)3 with ζ = 1 attains dim V g = 4  23 = 32 and dim ZG(g) = 3(8 
1) = 21, giving P (1)  P (g) = 19  11 = 8 < 10 (m4_m5_sharp_extremal_certificates).
• m = 3: Equality P (1)  P (ζg) = 0 in (3) requires A = B = C and dim V ζg = 3A. For
(2, 1)3 (A = 5), the bound above gives dim V ζg  23 + 3  2 = 14 < 15, so only (1, 1, 1)3
(A = 3, dim V ζg = 9) achieves equality, forcing ζg to be K-equivalent to g∗  diag(1, ω, ω2)⊗3
(with ζ 3 = 1).
Figure 1 illustrates the three-regime phase transition in Theorem 2.1(b) alongside the universal
AM–GM lower bound.
3 Exact Asymptotics, Cartan Integral cm, Quasipolynomial Pe-
riod Collapse, and Traceless-GUE Scaling
Let t0 := fλ = (λ1, . . . , λm) 2 Rm : Pm j=1 λj = 0g denote the traceless Cartan subalgebra
of su(m), parameterized by (λ1, . . . , λm−1) 2 Rm−1 with λm = (λ1 +    + λm−1), and let
∆(λ) := Q 1≤a<b≤m(λb  λa) be the Vandermonde determinant.
Theorem 3.1 (Exact Exponent µm, Closed Cartan-Integral Constant cm, and Quasipolynomial
Period Collapse). For every integer m  3, set µm := m33m2+2  2 (kronecker_exponent_ge_2).
(a) Exact pointwise asymptotics and Cartan integral (m  4): For every m  4, the
3(m  1)-dimensional Cartan integral
Jm := 1 (2π)3(m−1)
Z
t3 0
∆(λ(1))2 ∆(λ(2))2 ∆(λ(3))2
Qm
j,k,ℓ=1

1  i(λ(1) j + λ(2) k + λ(3) ℓ )  dλ (6)
5

m
Pole-order gap P (1) − P (g)
3 4 5 6 7 8
0
10
20
30
40
50
AM–GM bound 2 3 (m − 3)(m − 1)
m = 3: ∆min = 0 ((13)3)
m = 4: ∆min = 8 ((2, 2)3)
m ≥ 5: exact ∆min(m) = m2 − 2m + 2
uniquely attained on (m − 1, 1) × (m)2
50
37
26
17
Figure 1: Three-regime phase transition in the exact sharp unit-circle minimum pole-order gap
∆circ min(m) over S1  SU(m)3 n K (Theorem 2.1(b)) versus the universal AM–GM lower bound 2
3 (m  3)(m  1): critical tie at m = 3 (Z3-class (13)3), Z2-class dominance at m = 4 ((2, 2)3, gap
8 < 10), and universal rank-1 dominance m2  2m + 2 for all m  5 (attained on (m  1, 1)  (m)2
with ζ = α−1).
converges absolutely in L1(t3 0) and is strictly positive, and the rectangular Kronecker coeﬀi-
cients satisfy the pointwise asymptotic law
km(δ) = cm δµm + O  δµm−1 (δ ! 1), cm = mm3−3m2+5 (m3  3m2 + 2)! (m!)3 Jm > 0.
(7)
(b) Quasipolynomial Period-1 Stability Band: Write eHm(u) := P δ≥0 km(δ) uδ (so Hm(t) =
eHm(tm)), and define the unconditional flat-shifted stability width
∆stab(m) :=
(
3 (m = 4),
∆circ min(m) = m2  2m + 2 (m  5).
For every m  4, eHm(u) is a rational function whose unique pole of maximal order µm +1 on
juj = 1 lies at u = 1, while every pole at u 2 S1 n f1g has order at most (µm + 1)  ∆stab(m).
Consequently, for all suﬀiciently large δ, the quasipolynomial expansion
km(δ) =
µmX
j=0
aj (δ) δj
has constant (period-1) coeﬀicients aj (δ)  aj 2 Q for every degree j > µm  ∆stab(m)
(the top 3 coeﬀicients a18, a17, a16 at m = 4, and the top m2  2m + 2 coeﬀicients for every
m  5).
Proof. (a) By the Weyl integration formula [6] on SU(m) with normalized Haar measure, each fac-
tor in (1) integrates over θ(r) 2 [0, 2π)m−1 (θ(r) m :=  Pm−1 j=1 θ(r) j ) with weight 1 m! j∆(eiθ(r) )j2 dθ(r) (2π)m−1 .
Set t = ζe−ϵ with jζj = 1 and ϵ ! 0+.
First, near any point g 2 SU(m)3, choosing local geodesic coordinates Ur = gr exp(iϵλ(r))
inside the centralizer ZG(g) (dimension dim ZG(g) = A + B + C  3) yields a local tangent-
space volume factor ϵdim ZG(g) (after integrating out the orbit transverse to ZG(g), where the
denominator stays bounded away from 0), while the denominator vanishes to order dimC V ζg in
ϵ. Thus the local contribution of any compact neighborhood of g is O(ϵ−P (ζg)) (up to logarithmic
factors if sub-poles collide), strictly o(ϵ−P (1)) whenever P (ζg) < P (1).
6

Second, to verify absolute L1(t3 0) convergence of Jm for all m  4, consider the hyperplane
arrangement in t3 0 formed by the root hyperplanes λ(r) a = λ(r) b and resonance hyperplanes λ(1) j +
λ(2) k + λ(3) ℓ = 0. By standard dyadic power-counting on hyperplane arrangements, the integralR
t3 0
Q
r ∆(λ(r))2 Q j,k,ℓ(1 + jλ(1) j + λ(2) k + λ(3) ℓ j)−1 dλ converges absolutely whenever every non-zero
linear subspace (flat) W  t3 0 has strictly positive degree excess β(W ) > 0, where β(W ) equals the
number of non-identically-zero denominator factors on W minus the degree of the non-identically-
zero Vandermonde factors on W minus dim W . Let a generic point ˆλ 2 W have distinct-eigenvalue
counts (p, q, s) and multiplicity square sums (A, B, C) across the three factors. Because ˆλ 6= 0
has trace zero, d∥ := (p  1) + (q  1) + (s  1)  1, and W lies inside the multiplicity stratum
of dimension d∥, so dim W  d∥. The vanishing order of ∆(λ(1))2 on W is 2 Pp i=1 ai 2  = A  m,
leaving 3m(m  1)  (A + B + C  3m) = 3m2  (A + B + C) non-vanishing linear factors
in the numerator. On the denominator, let Z0(W ) := f(j, k, ℓ) : λ(1) j + λ(2) k + λ(3) ℓ  0 on W g;
by the identical additive Cauchy–Schwarz + AM–GM argument of Theorem 2.1(a), jZ0(W )j 
m
3 (A + B + C). Moreover, for any partition (a1, . . . , ap) of m, convexity of x 7! x2 gives A 
(m  p + 1)2 + (p  1), hence m2  A  (p  1)(2m  p)  m(p  1), and summing across all three
factors yields 3m2  (A + B + C)  m d∥. Combining these inequalities gives, for every non-zero
flat W  t3 0 and every m  4:
β(W ) =

m3  jZ0(W )j    3m2  (A + B + C)   dim W
 m  3 3  3m2  (A + B + C)   d∥  m2  3m  3 3 d∥  1 3 > 0
(formalized constructively over Z in l1_flat_convergence_margin_m_ge_4). Thus Jm converges
absolutely in L1(t3 0) for every m  4.
Third, to prove the compact-torus dominated-convergence limit (9) rigorously, fix a small
radius δ0 2 (0, π/m) so that the balls Bδ0 (g) := fθ 2 T 3 : kθ  θgk∞ < δ0g around the m2 points
g 2 K are pairwise disjoint. For every φ 2 [π, π] and ϵ 2 (0, 1], the elementary chord bound
j1  e−ϵ+iφj2 = (1  e−ϵ)2 + 4e−ϵ sin2(φ/2)  c0 (ϵ2 + φ2)  c0 := 4 π2 e−1
and jeiθa  eiθb j  jθa  θbj hold uniformly. Inside each ball Bδ0 (g) (g 2 K), rescaling θ 
θg = ϵλ yields pointwise convergence of ϵµm+1 times the Weyl integrand to the integrand
of Jm (with dθ(r) = ϵm−1dλ(r), j∆(eiϵλ(r) )j2 = ϵm(m−1)∆(λ(r))2(1 + O(ϵ2)), and Q j,k,ℓ(1 
e−ϵ+iϵ(λ(1) j +λ(2) k +λ(3) ℓ )) = ϵm3 Q(1  i(λ(1) j + λ(2) k + λ(3) ℓ ))(1 + O(ϵ))), uniformly dominated for all
ϵ 2 (0, 1] by
Cm
Q3
r=1 ∆(λ(r))2
Qm
j,k,ℓ=1

1 + jλ(1) j + λ(2) k + λ(3) ℓ j  2 L1(t3 0)
by Step 2 above. By Lebesgue’s Dominated Convergence Theorem, the union S g∈K Bδ0 (g) con-
tributes m2 (m!)3 Jm + o(1) to ϵµm+1Hm(e−ϵ).
On the compact complement T 3 n S g∈K Bδ0 (g) (and on the entire torus T 3 whenever ζ m 6= 1,
where ζg /2 K for all g 2 T 3), cover the compact set by finitely many coordinate balls Bη(g0)
centered at points g0 with ζg0 /2 K, chosen small enough that ζg /2 K throughout Bη(g0) and
every non-resonant triple (j, k, ℓ) /2 V ζg0 stays bounded away from 1 by  η0 > 0. Applying the
chord bound to the dim V ζg0 resonant triples and rescaling θ  θg0 = ϵλ on jλj  η/ϵ, dyadic
power-counting along every flat W  t3 0 of the local hyperplane arrangement at g0 (with generic
point gW := g0 exp(iθW ) 2 Bη(g0) for small θW 2 W ) scales the λ∥  R 2 [1, η/ϵ] slice as
ϵ−P (ζg0) Rdim W +P (ζgW )−P (ζg0) = ϵ−P (ζg0) R−βg0 (W ),
where βg0 (W ) := P (ζg0) 

P (ζgW ) + dim W

. At R = 1 this yields ϵ−P (ζg0) and at R = η/ϵ it
yields ϵ−(P (ζgW )+dim W ); hence the ball integral is bounded by O  ϵ−Emax(g0)(ln(1/ϵ))3(m−1) where
7

Emax(g0) := maxW

P (ζgW ) + dim W

(and without any logarithmic factor whenever βg0 (W ) > 0
for all non-zero flats W ).
We now prove that for every m  4, every ζg0 /2 K, and every non-zero flat W  t3 0
(dim W  1), the shifted pole-gap bound
P (1) 

P (ζgW ) + dim W

 ∆stab(m)

strictly > ∆circ min(m) for all m  5  (8)
holds unconditionally! Let gW have eigenspace partitions of m with k1, k2, k3  1 parts, square
sums (A, B, C), Vandermonde vanishing degree dvan(gW ) := A+B+C3m = dim ZG(gW )3(m
1)  0, deficits t1 := m2  A, t2 := m2  B, t3 := m2  C, and D := (k1  1) + (k2  1) + (k3  1) 
dim W . If V ζgW = 0, then P (ζgW ) + dim W = dvan(gW )  3(m  1) + dim W  0 < P (1) 
∆circ min(m) (since P (1)  ∆circ min(4) = 11 > 0 and P (1)  ∆circ min(m) = m3  4m2 + 2m + 1  36 > 0 for
m  5). Assume now V ζgW 6= 0 and dim W  1, and let r 2 f1, 2, 3g be the number of non-scalar
factors (ka  2) of gW :
• r = 1 (WLOG k1  2, k2 = k3 = 1): If k1 = 2 (D = 1), then θ(2)  θ(3)  0 on W
while θ(1) moves both blocks of gW,1 with non-zero velocities of opposite sign (trace zero),
forcing V ζgW = 0, contradiction. Thus D = k1  1  2. Let L := maxi ai  m  D and
u := m  L  D  2. Since gW,2, gW,3 are scalar, dim V ζgW  Lm2, while A = P i a2 i 
L2 + (m  L) = L2 + u, so t1  u(2m  u  1) and
P (1)P (ζgW )D  um2 u(2mu1)u = u(m2 2m+u) > ∆circ min(m) (8 m  4).
• r = 2 (WLOG k1, k2  2, k3 = 1): By Cauchy–Schwarz, dim V ζgW  m p AB  m 2 (A + B),
so P (1)  P (ζgW )  D  P2 a=1 h(ka  1), where h(x) := m−2 2 x(2m  1  x)  x (using
ta  (ka 1)(2mka)) is concave on [1, m1] with minimum at x = 1: h(1) = m2 3m+1 
h(m  1). Hence P (1)  P (ζgW )  D  2m2  6m + 2 > ∆circ min(m) for all m  4.
• r = 3 (k1, k2, k3  2): By Theorem 2.1(a) (the exact AM–GM bound dim V ζgW  m(ABC)1/3 
m
3 (A + B + C)) and ta  (ka  1)(2m  ka),
P (1)  P (ζgW )  D  m  3 3 (t1 + t2 + t3)  3X a=1 (ka  1)  3X a=1 g(ka  1),
where g(x) := m−3 3 x(2m  1  x)  x is concave on [1, m  1] with endpoints g(1) = 2m2−8m+3 3
and g(m  1) = (m−1)(m2−3m−3) 3  g(1) (8 m  4). Hence P (1)  P (ζgW )  D  3g(1) =
2m2  8m + 3, which satisfies 2m2  8m + 3 > m2  2m + 2 = ∆circ min(m) for every m  6! At
m = 5, exhaustive exact-integer evaluation of P (1)(min(b5(ABC)1/3c, rearr)dvan 12+D)
over all 63 = 216 triples exceeds 17 on 215/216 triples, and on the sole remaining triple (4, 1)3
(D = 3) Theorem 2.1(b) gives P (1)  P (ζgW )  25, whence P (1)  P (ζgW )  D  25  3 =
22 > 17! Finally, at m = 4, the same formula gives 3g(1) = 3 = ∆stab(4) directly for all 64
triples (and P (1)  P (ζg0)  8 > 3 at W = f0g).
All integer endpoint inequalities for m  5 are machine-checked in flat_shifted_pole_gap_
strict_gt_delta_circ, and the exact m = 4, 5 triple scans are certified in CERT-01-SHARP-POLE-GAP.
Summing over the finite open cover yields
lim
ϵ→0+
ϵµm+1Hm(e−ϵ) = m2 (m!)3 Jm, and 


Hm(ζe−ϵ) 


 = O  ϵ−P (1)+∆stab(m)  ln(1/ϵ) 3(m−1)
(9)
for every jζj = 1 with ζ m 6= 1 (with no logarithmic factor for m  5, where (8) is strict on
every non-zero flat). Since eHm(u) is rational, the pole order of eHm(u) at u = ζ m 2 S1 n f1g
is an integer strictly less than P (1)  ∆stab(m) + 1, hence at most (µm + 1)  ∆stab(m)! Strict
positivity cm > 0 (hence Jm > 0) follows because the invariant ring O((Cm)⊗3)SL3 m has Krull
8

dimension m3  3(m2  1) = µm + 1 (generic stabilizer in SL3 m/K is trivial for m  4, [2, §4.1]), so
its rational Hilbert–Serre series eHm(u) has a pole of order µm + 1 at u = 1 with strictly positive
leading coeﬀicient bµm+1 > 0, which must equal mµm+1 m2 (m!)3 Jm by (9).
(b) Expanding the rational function eHm(u) into partial fractions using the unit-circle pole-
order bound (µm + 1)  ∆stab(m) established in (9),
eHm(u) =
µm+1X
j=1
bj
(1  u)j +
X
ξ∈S1\{1}
1≤r≤(µm+1)−∆stab(m)
bξ,r
(1  ξ−1u)r + Q(u),
immediately yields BOTH the pointwise asymptotic law km(δ) = bµm+1 µm! δµm + O(δµm−1) without
requiring monotonicity of km(δ), AND constancy (period 1) of every coeﬀicient aj (δ) for j >
µm  ∆stab(m)! Matching Hm(e−ϵ) = eHm(e−mϵ)  bµm+1(mϵ)−(µm+1) with (9) gives bµm+1 =
mµm+1 m2 (m!)3 Jm and hence cm = bµm+1 µm! = mµm+3 µm! (m!)3 Jm, proving (7).
Proposition 3.2 (Traceless-GUE Mehta Benchmark, Exact Quartic Cumulant, and Schwinger
Duality).
(a) Exact Traceless Cumulant Expansion: For all (a, b, c) 2 t3 0 (P j aj = P k bk = P ℓ cℓ =
0), writing sp(x) := Pm j=1 xp j :
mX
j,k,ℓ=1
(aj + bk + cℓ) = 0,
mX
j,k,ℓ=1
(aj + bk + cℓ)2 = m2 s2(a) + s2(b) + s2(c)  ,
mX
j,k,ℓ=1
(aj + bk + cℓ)3 = m2 s3(a) + s3(b) + s3(c)  ,
mX
j,k,ℓ=1
(aj + bk + cℓ)4 = m2 s4(a) + s4(b) + s4(c) 
+ 6m

s2(a)s2(b) + s2(b)s2(c) + s2(c)s2(a)

.
(b) Exact Traceless-GUE Mehta Integral and Radial Peak Scale: Replacing Q(1 
i(aj + bk + cℓ))−1 by its exact quadratic Gaussian factor exp   m2 2 (s2(a) + s2(b) + s2(c)) 
decouples the three Cartan factors and evaluates in closed form via Selberg–Mehta [3] to
J GUE m = m 3 2 −3m2 (2π)− 3 2 (m−1)
0
@
mY
j=1
j!
1
A
3
. (10)
The radial modulus integrand ρ3m2−4(1 + ρ2)−m3/2 (combining the degree-3m(m  1) Van-
dermonde factor with the spherical volume element ρ3(m−1)−1 = ρ3m−4) peaks at
R2 m = 3m2  4 m3  3m2 + 4  3 m ,
which takes values R2 3 = 23 4 , R2 4 = 11 5 , R2 5 = 71 54 > 1 and transitions to the strictly sub-
unitary regime R2 m < 1 if and only if m  6 (m3  6m2 + 8 > 0, R2 6 = 13 14 ; radial_peak_
scale_sub_unitary). At the GUE scale s2  1 and s4  2/m, the quadratic exponent
scales as  3 2 m2 whereas the quartic cumulant + 1 4 P(aj + bk + cℓ)4 scales as +6m = O(m)
(strictly subleading to m2 in ln Jm, while accounting for the large finite-m enhancement
J3/J GUE 3 = 3−5/  3−51/2(2π)−3(1! 2! 3!)3 = 335/2π3 8  8.67  108).
9

(c) Schwinger Magic-Cube Dimension Identity: Inserting (1  ix)−1 = R ∞ 0 e−t+itx dt
into (6) expresses Jm as the Vandermonde differential operator Q3 r=1 ∆(∂M (r) )2 of total
degree 3m(m  1) acting on the (m3  3m + 2)-dimensional 3-way Birkhoff magic-cube
polytope ftjkl  0 : all plane sums equalg, with exact dimension difference (m3  3(m  1) 
1)  3m(m  1) = m3  3m2 + 2 = µm (schwinger_magic_cube_dim_identity).
Proof. (a) Expanding (aj + bk + cℓ)p by the multinomial theorem and summing over j, k, ℓ 2
[m], every term containing any linear power a1 j , b1 k, or c1 ℓ vanishes by P aj = P bk = P cℓ =
0; the remaining terms are s2, s3, s4 each multiplied by m2, plus the cross term 4 2  = 6 for
a2 j b2 k (summed over ℓ giving 6m s2(a)s2(b)) and its two cyclic permutations (verified directly in
CERT-03-GUE-CUMULANTS-AND-SCHWINGER).
(b) In the classical Mehta integral
R
Rm ∆(x)2e− m2 2 ∑ x2 j dx = m−m2 (2π)m/2 Qm j=1 j! [3], chang-
ing variables from (x1, . . . , xm) to (x1, . . . , xm−1, s = Pm j=1 xj ) has unit Jacobian and splitsP x2 j = P(xj  s/m)2 + s2/m while leaving ∆(x)2 invariant under xj 7! xj  s/m. Dividing byR ∞
−∞ e− m 2 s2 ds = p 2π/m gives the single-factor traceless integral M1(m) = m 1 2 −m2 (2π) m−1 2 Qm j=1 j!,
and cubing M1(m)/(2π)m−1 yields (10).
(c) The 3m plane-sum equalities R1 =    = Rm = C1 =    = Cm = D1 =    = Dm = S/m
impose 3(m1)+1 independent linear constraints on Rm3 + (total sum S plus 3(m1) differences),
leaving dimension m3  3(m  1)  1; subtracting the Vandermonde degree 3m(m  1) equals
m3  3m2 + 2 = µm.
4 Exact m = 3 Two-Class Decomposition, J3 = 35, and Erratum
to [2]
At the critical threshold m = 3, ∆min(3) = 0 and Theorem 2.1(b) shows that exactly two conjugacy
classes contribute to the leading ϵ−3 pole of H3(e−ϵ): the central kernel K (jKj = 9) and the
unique non-central class g∗  diag(1, ω, ω2)⊗3 (lifting the 8 non-identity elements of the generic
stabilizer Z2 3 [5]).
Theorem 4.1 (Exact m = 3 Two-Class Decomposition, Exact 6D Cartan Integral J3, and Shift
Erratum).
(a) Exact 8 : 1 residue decomposition and J3 = 3−5: The total leading residue limϵ→0+ ϵ3H3(e−ϵ) =
1
6·9·12 = 1 648 (giving c3 = 33 2!  1 648 = 1 48 ) splits exactly as
I3(g∗) = 1 729 = 8 9  1 648 , I3(K) = 1 5832 = 1 9  1 648 , J3 = (3!)3 32 I3(K) = 1 243 = 3−5.
(b) Erratum to [2, Remark 4.9 / arXiv:1511.02927v2, L2407]: The twelve quasipolyno-
mials qr(δ) copied from OEIS A005044 in [2] evaluate k3(δ  3) rather than k3(δ) (producing
q0(0) = 0 and q2(2) = 0 instead of k3(0) = 1 and k3(2) = 1). The exact formula for all
δ  0 is
k3(δ) = [uδ ] 1 (1  u2)(1  u3)(1  u4) = A005044(δ + 3). (11)
Proof. (a) For H3(t) = (1t6)−1(1t9)−1(1t12)−1 [5, 1], substituting t = e−ϵ gives limϵ→0+ ϵ3H3(e−ϵ) =
1
6·9·12 = 1 648 and c3 = 27 2  1 648 = 1 48 .
At the unique non-central conjugacy class g∗  diag(1, ω, ω2)⊗3 (which is stable under K-
twists since ω  f1, ω, ω2g = f1, ω, ω2g, and has exactly (3!)3 = 216 ordered representatives in the
maximal torus T 3), the Weyl factor 1 (3!)3 cancels the (3!)3 torus representatives identically. More-
over, j∆(1, ω, ω2)j2 = 27 on each of the three factors (contributing 273 = 39 to the numerator),
while the 18 non-resonant triples (9 with ω and 9 with ω2) contribute ((1  ω)(1  ω2))−9 = 3−9
10

to the denominator, leaving exact prefactor 1  39  3−9 = 1 on the 6-dimensional tangent space
t3 0 around the 9 resonant triples f(j, k, ℓ) : j + k + ℓ  0 (mod 3)g. Writing t1, . . . , t9  0 for
the 9 Schwinger variables of the 3  3 pandiagonal index table (j, k) 7! ℓ  (j + k) (mod 3),
the 6-dimensional t3 0-integral enforces all six independent row, column, and broken-diagonal sum
equalities to equal S/3 (where S := P9 i=1 ti). In the 9  9 integer linear map A : R9 ! R9 taking
(t1, . . . , t9) to the 6 zero-sum constraints, the total sum S, and the 2 free simplex coordinates
(x, y) = (t8, t9):
A =
0
BBBBBBBBBBBB@
1 1 1 0 0 0 1 1 1
0 0 0 1 1 1 1 1 1
1 0 1 1 0 1 1 0 1
0 1 1 0 1 1 0 1 1
1 1 0 1 0 1 0 1 1
0 1 1 1 1 0 1 0 1
1 1 1 1 1 1 1 1 1
0 0 0 0 0 0 0 1 0
0 0 0 0 0 0 0 0 1
1
CCCCCCCCCCCCA ,
exact rational Gaussian elimination gives j det Aj = 81 (CERT-02-M3-TWO-CLASS-AND-ERRATUM),
and solving At = (0, 0, 0, 0, 0, 0, S, x, y)T yields the explicit circulant pandiagonal fiber
t1 = t5 = t9 = y, t3 = t4 = t8 = x, t2 = t6 = t7 = S 3  x  y.
Hence the nine nonnegativity inequalities ti  0 reduce identically to the 2-simplex fx  0, y 
0, x + y  S/3g of area S2 18 . Integrating R ∞ 0 e−S S2 18 dS = 2! 18 = 1 9 and dividing by j det Aj = 81
yields
I3(g∗) = 1 9  81 = 1 729 .
Subtracting from the total residue 1 648 gives the K-localized residue I3(K) = 1 648  1 729 = 1 5832 =
1
8 I3(g∗). Defining the K-localized constant J3 := (3!)3 32 I3(K) = 24 I3(K) (note that at m = 3
the L1 flat margin (m2  3m  3)/3 = 1 is negative, so J3 is defined via the K-localized
residue rather than an absolutely convergent integral on t3 0) yields J3 = 24 5832 = 1 243 = 3−5
(m3_exact_residue_decomposition).
(b) Expanding eH3(u) = 1 (1−u2)(1−u3)(1−u4) = u3 (1−u2)(1−u3)(1−u4)  u−3, while OEIS A005044
counts integer-sided triangles of perimeter n, whose generating function is u3 (1−u2)(1−u3)(1−u4)
(starting at n = 3 with A005044(3) = 1, A005044(0) = A005044(2) = 0). Comparing coeﬀi-
cients gives k3(δ) = A005044(δ + 3) identically for all δ  0 (verified directly across δ = 0, . . . , 60
in CERT-02-M3-TWO-CLASS-AND-ERRATUM).
5 Complete Zero-Holes Resolution of E 0(4) and Semigroup Clo-
sure
Recall from [2, Prop. 4.2] that the set E ′(m) := fδ 2 N : km(δ) > 0g is an additive submonoid
of (N, +) (since the product of a degree-mδ1 invariant and a degree-mδ2 invariant in the integral
domain O((Cm)⊗3)SL3 m is a non-zero degree-m(δ1 + δ2) invariant).
Theorem 5.1 (Universal km(1) = 0, Constructive Frobenius–Sylvester Criterion, and Exact
E ′(4)).
(a) Universal δ = 1 hole: For every m  2, km(1) = 0.
(b) Constructive Frobenius–Sylvester zero-holes criterion: If d  1 and fd, d+1, . . . , 2d
1g  E ′(m), then fδ 2 N : δ  dg  E ′(m) (zero holes  d; formalized constructively in
monoid_zero_holes_above_d).
11

(c) Complete resolution of pr:kmd-holes for m = 4: Exact Murnaghan–Nakayama integer
character summation yields k4(1) = 0, k4(2) = 1, k4(3) = 1, k4(4) = 5 (and k5(1) = k5(2) =
0, k5(3) = 1). Consequently,
E ′(4) = f0g [ fδ 2 Z : δ  2g (12)
unconditionally: δ = 1 is the unique hole in E ′(4) (in sharp contrast to m = 5, which already
has at least two holes f1, 2g).
Proof. (a) At δ = 1, the partition (1m) of m labels the sign representation χ(1m)(σ) = sgn(σ) of
Sm. Since sgn(σ)3 = sgn(σ) and m  2, km(1) = 1 m! P σ∈Sm sgn(σ) = 0.
(b) By strong induction on n  d: if d  n < 2d then n 2 E ′(m) by hypothesis; if n  2d,
then d  n  d < n, so n  d 2 E ′(m) by the induction hypothesis and d 2 E ′(m), whence
n = (n  d) + d 2 E ′(m) by additive closure.
(c) Applying the exact integer Murnaghan–Nakayama rule over all conjugacy classes of S4δ
(δ = 1, 2, 3, 4; sizes 4, 8, 12, 16, with 5, 22, 77, 231 partitions respectively) gives k4(1) = 0, k4(2) = 1,
k4(3) = 1, and k4(4) = 5 (certified in CERT-04-M4-ZERO-HOLES-AND-TABLE, alongside k2(1..6) =
(0, 1, 0, 1, 0, 1), k3(1..5) = (0, 1, 1, 2, 1), and k5(1..3) = (0, 0, 1)). Since 2, 3 2 E ′(4), applying
part (b) at d = 2 (m4_zero_holes_from_2_and_3) proves δ 2 E ′(4) for every δ  2, while
k4(0) = 1 and k4(1) = 0 give (12).
6 Machine Verification in Lean 4.36.0 and Exact Python
All integer/rational algebraic cores, sharp pole-gap inequalities, exhaustive partition-triple checks
(m = 3..8), pandiagonal Jacobian determinants, traceless cumulant identities, exact Murnaghan–
Nakayama Kronecker tables, and constructive monoid-closure proofs are machine-verified without
floating-point arithmetic (while the analytic Weyl-integration localization, L1-stratum conver-
gence, and Hilbert–Serre partial-fraction step are proved in Section 3):
(1) Standalone Lean 4.36.0 formalization (archived at lean/RectangularKronecker
Sharp.lean): compiles with exit code 0 under lean -DwarningAsError=true, with zero
sorry, zero external dependencies, zero Classical.choice, and zero custom axioms (au-
dited via #print axioms). Table 2 lists all fifteen exported theorems.
(2) AST-audited pure-stdlib zero-float Python verifier (archived at src/verify_
kronecker_sharp.py and tests/test_kronecker_sharp.py, 5/5 pytest pass, zero
float literals, zero float(), zero true-division /): verifies all four certificate
suites and outputs data/kronecker_sharp_certs.json (SHA-256 1a12d89b925f0eaf
43ea0814cdad5d1c73180ef6b8a809c95e484db419b04e3d).
7 Concluding Remarks
We have established the sharp unit-circle SU(m)3 Molien–Weyl pole-order gap ∆circ min(m) across all
m  3 (uncovering the exact three-regime transition (13)3 ! (2, 2)3 ! (m  1, 1)  (m)2), proved
the exact rectangular Kronecker exponent µm = m3  3m2 + 2 together with the convergent
Cartan-integral representation for cm and period-1 quasipolynomial stability band, evaluated
the K-localized constant J3 = 3−5 and documented the m = 3 shift erratum, and settled the
semigroup-holes problem for m = 4 (E ′(4) = f0g [ fδ  2g). Closed-form evaluation of the
3(m  1)-dimensional Cartan integral Jm for m  4 (beginning with 9-dimensional J4 for c4) and
determining the exact conductor of E ′(5) remain inviting next targets.
Data and Code Availability. All source code, exact verification certificates, and standalone
Lean 4.36.0 proofs are archived in the AIRR record ARR-2026-33WGXHVSNW9TRRGK.
12

Table 2: Correspondence between paper theorems and standalone Lean 4.36.0 declarations in
RectangularKroneckerSharp.lean (zero sorry, zero Classical.choice, zero custom axioms).
Paper Result Lean 4.36.0 Declaration(s) Exact Algebraic Core Verified
Thm. 2.1(a) amgm3_int, universal_pole_gap_cleared,
strict_pole_gap_m_ge_4
27abc ≤ (a + b + c)3 & strict gap
≥ 2 3 (m − 3)(m − 1) (m ≥ 4)
Thm. 2.1(b)
(r = 1, 2, 3)
sharp_pole_gap_case1_one_nonscalar,
sharp_pole_gap_case2_two_nonscalar,
sharp_pole_gap_case3_three_nonscalar_m_ge_6
Exact sharp global minimum
m2 − 2m + 2 for all m ≥ 6
Thm. 2.1(b)
(m = 4, 5)
m4_m5_sharp_extremal_certificates ∆circ min(4) = 8 < 10 ((2, 2)3);
(3, 1)3 ≥ 10, (4, 1)3 ≥ 25 > 17
Thm. 3.1 &
Prop. 3.2
kronecker_exponent_ge_2,
l1_flat_convergence_margin_m_ge_4,
flat_shifted_pole_gap_strict_gt_delta_circ,
schwinger_magic_cube_dim_identity,
radial_peak_scale_sub_unitary
µm ≥ 2, L1 flat margin ≥ 1 3 ,
strict flat pole-gap > ∆circ min,
magic-cube diff = µm, R2 m < 1
(m ≥ 6)
Thm. 4.1 (m = 3) m3_exact_residue_decomposition Exact 8 : 1 split, I3(g∗) = 1 729 ,
I3(K) = 1 5832 , J3 = 3−5, c3 = 1 48
Thm. 5.1 (Holes) monoid_zero_holes_above_d,
m4_zero_holes_from_2_and_3
Constructive
Frobenius–Sylvester closure &
{2, 3} ⇒ δ ≥ 2
References
[1] Murray R. Bremner and Jiaxiong Hu. Fundamental invariants for the action of SL3(C) 
SL3(C)  SL3(C) on 3  3  3 arrays. Mathematics of Computation, 82(284):2421–2438, 2013.
[2] Peter Bürgisser and Christian Ikenmeyer. Fundamental invariants of orbit closures. Journal
of Algebra, 477:390–434, 2017. arXiv:1511.02927v2.
[3] Madan Lal Mehta. Random Matrices. Elsevier/Academic Press, Amsterdam, 3rd edition,
2004.
[4] Igor Pak and Greta Panova. On the complexity of computing Kronecker coeﬀicients. Com-
putational Complexity, 26(1):1–36, 2017.
[5] Robert M. Thrall and Josephine H. Chanler. Ternary trilinear forms in the field of complex
numbers. Duke Mathematical Journal, 4(4):678–690, 1938.
[6] Hermann Weyl. The Classical Groups: Their Invariants and Representations. Princeton
University Press, Princeton, 1939.
13
