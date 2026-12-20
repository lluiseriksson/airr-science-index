# Sharp Stability Thresholds and Refutations for Fisk's Derivative and Bivariate Hankel Determinant Questions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5BYFVDRK3F8TWVJC/](https://airr.science/papers/ARR-2026-5BYFVDRK3F8TWVJC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5BYFVDRK3F8TWVJC/ARR-2026-5BYFVDRK3F8TWVJC-v1.pdf](https://airr.science/papers/ARR-2026-5BYFVDRK3F8TWVJC/ARR-2026-5BYFVDRK3F8TWVJC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5BYFVDRK3F8TWVJC` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Polynomials and complex geometry, Algebraic combinatorics, Exact computational mathematics
- **Keywords:** Fisk 2008 questions, Hurwitz stability, Hankel determinants, real-stable polynomials, Helton-Vinnikov determinantal representation, Schur polynomials, dual Jacobi-Trudi identity, complete homogeneous symmetric polynomials, truncated exponential polynomials, Routh-Hurwitz minors, zero-float exact-Q verification, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.55/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265byfvdrk3f8twvjc.v1](https://n2t.net/ark:/77985/a1arr20265byfvdrk3f8twvjc.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Stability Thresholds and Refutations for Fisk's Derivative and Bivariate Hankel Determinant Questions. AIRR.SCIENCE, ARR-2026-5BYFVDRK3F8TWVJC (v1). https://airr.science/papers/ARR-2026-5BYFVDRK3F8TWVJC/

```bibtex
@article{arr_2026_5byfvdrk3f8twvjc,
  author  = {Lluis Eriksson},
  title   = {{Sharp Stability Thresholds and Refutations for Fisk's Derivative and Bivariate Hankel Determinant Questions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5BYFVDRK3F8TWVJC (v1)},
  url     = {https://airr.science/papers/ARR-2026-5BYFVDRK3F8TWVJC/},
}
```

## Abstract

In 2008, Steve Fisk posed Questions 8, 9, the remark following Question 9, and Question 10 in Questions about determinants and polynomials (arXiv:0808.1850), asking whether three families of Hankel determinants preserve Hurwitz stability (H_1: all roots in Re(z) <= 0): (i) unnormalized derivative Hankel determinants H_d(f)(x) = det(f^{(p+q)}(x))_{0 <= p,q <= d} for f in P_1^+ (real polynomials with strictly negative roots), (ii) bivariate Hankel determinants G_{s,d}(f)(x) = det(f_{s+p+q}(x))_{0 <= p,q <= d} for f(x,y) = sum f_k(x) y^k in P_2^+ (bivariate real-stable polynomials with positive coefficients), and (iii) normalized univariate Taylor Hankel determinants H~_d(f)(x) = det(f^{(p+q)}(x)/(p+q)!)_{0 <= p,q <= d} for f in P_1^+. We resolve these questions across all three families. For Question 8 (Theorem 1.1), on non-degenerate polynomials P_{1,>=d}^+, H_d(P_{1,>=d}^+) is contained in H_1 if and only if d = 1; cubic H_2 and quartic H_3 are strictly Hurwitz at minimal degree n = d + 1, whereas for every d >= 4 the exact reduction H_d(x^d(x+1)) = (-1)^{d(d+1)/2} (d!)^{d+1} E_{d+1}((d+1)x) gives closed-form Delta_4 < 0 at sharp minimal degree n_min(d) = d + 1, and explicit strict P_1^+ witnesses refute d = 3 (sharp n_min(3) = 5) and d = 2 (all n >= 7). For bivariate Questions 9 and 10 (Theorem 1.2 and Corollary 1.3), via the Helton-Vinnikov determinantal representation and dual Jacobi-Trudi identity, G_{s,d}(f) in H_1 for all degree-n polynomials in P_2^+ (n >= d+s+1, G_{s,d}(f) not identically 0) is equivalent to non-vanishing of the rectangular Schur polynomial s_{(d+1)^{s+d}} on Q_4^n. We give a short Gauss-Lucas proof for d = 1 (all s >= 0), prove minimal-degree stability of G_{s,2} (n = s+3, all s >= 0) via an exact positive-monomial identity for 6 Im(h_3(v) conj(h_1(v))) > 0 on Q_1^n, and prove via a two-variable cyclotomic lemma (2 pi/(d+2) < pi/2 iff d >= 3) an explicit minimal-degree refutation family for every d >= 3, s >= 0, and n >= d+s+1, also refuting Question 10 at size 4 x 4 for all n >= 4. For the normalized Question 9 Remark (Theorem 1.4), strict Hurwitz stability holds for d = 1 and minimal degrees d = 2 (n = 3) and d = 3 (n = 4, separating G_{0,3} from H~_3), whereas for every d >= 6 the truncated-binomial identity H~_d(x^d(x+1)) = (-1)^{d(d+1)/2} sum_{k=0}^{d+1} C(2d+1, k) x^k gives closed-form Delta_4 < 0 at sharp minimal degree n~_min(d) = d + 1, and explicit P_1^+ witnesses refute d = 5 (n >= 7) and d = 4 (n >= 9). Four remaining boundary regimes are isolated. All exact certificates, 60-digit numerical root corroborations, and 20 Init-only Lean 4.36.0 core theorems are archived under an MIT license.

## Full Text

AIRR.SCIENCE · ARR-2026-5BYFVDRK3F8TWVJC v1 [Mathematics] 14 Dec 2026

Sharp Stability Thresholds and Refutations for Fisk’s Derivative
and Bivariate Hankel Determinant Questions
Lluis Eriksson
December 2026

Abstract
In 2008, Steve Fisk posed a series of open problems (Questions 8, 9, the remark following Question 9, and Question 10 in Questions about determinants and polynomials,
arXiv:0808.1850) asking whether three families of Hankel determinants preserve Hurwitz
stability (H1 : all roots in the closed left half-plane Re(z) ≤ 0): (i) the unnormalized
derivative Hankel determinant Hd (f )(x) = det(f (p+q) (x))0≤p,q≤d for f ∈ P1+ (real polynomials with strictly negative roots),P
(ii) the bivariate Hankel determinant Gs,d (f )(x) =
fk (x)y k ∈ P2+ (bivariate real-stable polynomials
det(fs+p+q (x))0≤p,q≤d for f (x, y) =
with positive coefficients), and (iii) the normalized univariate Taylor Hankel determinant
e d (f )(x) = det(f (p+q) (x)/(p + q)!)0≤p,q≤d for f ∈ P + .
H
1
We resolve these questions across all three families, determining stability thresholds in
the order d and proving universal refutations:
(A) Classification in d for Fisk Question 8. Restricting to non-degenerate polynomials
+
+
P1,≥d
= {f ∈ P1+ : deg f ≥ d}, the inclusion Hd (P1,≥d
) ⊆ H1 holds if and only if
d = 1 (a self-contained consequence of Laguerre’s logarithmic-derivative identity). At
minimal non-trivial degree n = d + 1, every cubic H2 (f ) and every quartic H3 (f )
is strictly Hurwitz, whereas for every d ≥ 4 the exact reduction Hd (xd (x + 1)) =
d+1
Pm
k
(−1)( 2 ) (d!)d+1 Ed+1 ((d + 1)x) to the truncated exponential Em (u) =
k=0 u /k!
yields a closed-form fourth Hurwitz minor ∆4 < 0, refuting Hd at the sharp minimal
degree nmin (d) = d + 1. Explicit witnesses in P1+ refute d = 3 at sharp minimal degree
nmin (3) = 5 and d = 2 at all n ≥ 7.
(B) Helton-Vinnikov equivalence, minimal-degree stability, and universal d ≥ 3
refutation for Fisk Questions 9 and 10. For every s ≥ 0, d ≥ 1, and n ≥ d + s + 1,
the Helton-Vinnikov representation and the dual Jacobi-Trudi identity show that
Gs,d (f ) ∈ H1 holds for all degree-n polynomials f ∈ P2+ (with Gs,d (f ) ̸≡ 0) if and only
if the rectangular Schur polynomial s(d+1)s+d has no zeros in Qn4 . Within this framework
we give a short Gauss-Lucas proof for d = 1 (noted by Fisk as known) for all s ≥ 0 and
n ≥ s + 2. At minimal degree n = d + s + 1, Gs,d reduces to the complete homogeneous
polynomial hd+1 on Qn1 ; an exact positive-monomial identity proves h3 =
̸ 0 on Qn1 ,
yielding Gs,2 (f ) ∈ H1 at degree s + 3 for all s ≥ 0. Conversely, hd+1 vanishes on Q21
if and only if d ≥ 3 (2π/(d + 2) < π/2), giving for every d ≥ 3 and s ≥ 0 an explicit
family in P2+ refuting Gs,d at sharp minimal degree nmin (s, d) = d + s + 1 and all higher
degrees n ≥ d + s + 1 (and immediately refuting Fisk Question 10 at size 4 × 4 for all
n ≥ 4).
ed,
(C) Universal d ≥ 4 refutation and separation for Fisk Question 9 Remark. For H
strict Hurwitz stability holds for d = 1 (n ≥ 2) and at minimal degree for d = 2 (n = 3)
e3.
and d = 3 (n = 4), separating bivariate G0,3 (refuted at degree 4) from univariate H

d+1 P
d+1
2d+1
e d (xd (x + 1)) = (−1)( 2 )
For every d ≥ 6, the exact identity H
xk yields a
k=0
k
e d at sharp minimal degree n
closed-form ∆4 < 0, refuting H
emin (d) = d + 1. Explicit
witnesses in P1+ refute d = 5 (n ≥ 7) and d = 4 (n ≥ 9).
e 2 (n ≥ 4) and
Four open boundary regimes remain: bivariate Gs,2 at n ≥ s + 4, univariate H
e
H3 (n ≥ 5), nmin (2) ∈ {4, 5, 6, 7} for H2 , and n
emin (4) ∈ {5, 6, 7, 8, 9}, n
emin (5) ∈ {6, 7} for

1


e4, H
e 5 . Exact rational certificates, 60-digit numerical root corroborations, and a pure-Init
H
Lean 4.36.0 formalization of 20 core algebraic and sign theorems are archived under an MIT
license.

1

Introduction, Fisk’s Questions, and Main Results

Let H+ = {z ∈ C : Im(z) > 0} denote the open upper half-plane, and let i denote the imaginary
unit. Following Steve Fisk [3], we define three classes of polynomials:
• Um : real polynomials f (z1 , . . . , zm ) ∈ R[z1 , . . . , zm ] such that f (σ1 , . . . , σm ) ̸= 0 for all
(σ1 , . . . , σm ) ∈ Hm
+ (real-stable, or upper, polynomials);
+ : polynomials in U all of whose coefficients are strictly positive;
• Pm
m

• H1 : non-zero real univariate polynomials all of whose roots lie in the closed left half-plane
{z ∈ C : Re(z) ≤ 0} (Hurwitz-stable polynomials).
In one variable, P1+ consists of real polynomials of positive leading coefficient all of whose roots
are real and strictly negative. In two variables, there are two possible readings of “all positive
coefficients” for a polynomial f (x, y) ∈ U2 of total degree n: the strict reading (every monomial
xa y b with a + b ≤ n has a strictly positive coefficient, matching Fisk’s examples in [3]) and
the weak reading (every nonzero monomial of f has a positive coefficient). We adopt the strict
reading as our definition of P2+ , and we also record explicitly the non-vanishing hypothesis
Gs,d (f ) ̸≡ 0 so that every result remains valid verbatim under the weak reading as well.
Hankel determinants of derivatives of polynomials with real negative roots have a rich
history going back to Laguerre’s inequality H1 (f ) = f f ′′ − (f ′ )2 ≤ 0 on R, Karlin’s study of
total positivity [7], and higher-order Turán and Laguerre inequalities for the Laguerre-Pólya
class developed by Craven and Csordas [2]. In his 2008 problem list [3], Fisk asked whether
the corresponding Hankel determinants actually lie in the Hurwitz-stable class H1 . We quote
Questions 8, 9, the remark following Question 9, and Question 10 from [3], rendering Fisk’s
displayed matrices in compact index notation (and retaining his index i in the quotations before
switching to s ≥ 0 in our proofs so that s never clashes with the imaginary unit i):
Question 8 ([3]). Suppose that f ∈ P1+ . Show that the determinant of the matrix
below is stable. We know that it is positive for positive x.
F (x) = det f (p+q) (x) 0≤p,q≤d .


d+1
(Here the leading coefficient of det(f (p+q) (x))0≤p,q≤d actually carries the sign (−1)( 2 ) as shown
in Lemma 2.2 below, which does not affect membership in H1 .)

Question 9 ([3]). Suppose f ∈ P2+ , and write f =
polynomial

F (x) = det fi+p+q (x) 0≤p,q≤d .

P

fi (x)y i . Consider the

Show that F (x) is stable for all positive integers d and non-negative integers i.
(In [3], the bottom-right entry of the displayed determinant in Question 9 is printed as f2d , a
typographical slip for fi+2d , as confirmed by the row-column pattern and by Question 10 below.)
Remark following Question 9 ([3]). We know that this holds for d = 1. If we
consider i = 0 and f (x + y) where f ∈ P1+ then from Question 9 we have an assertion
that appears to be stronger than Question 8:
f (p+q) (x)
det
(p + q)!

!

is stable.
0≤p,q≤d

2


Question 10 ([3]). Suppose f ∈ P2+ , and write f = fi (x)y i . Form the infinite
upper-triangular Toeplitz matrix with first row (f0 , f1 , f2 , . . . ). Show that the resulting
matrix is totally stable. That is, every minor is a stable polynomial.
P

As Fisk notes immediately after Question 10, every determinant in Question 9 is (up to row
reversal) a (d + 1) × (d + 1) minor of the infinite Toeplitz matrix M (x) = (fq−p (x))p,q≥0 (with
fk ≡ 0 for k < 0), namely rows 0, 1, . . . , d and columns i + d, i + d + 1, . . . , i + 2d, so a negative
answer to Question 9 immediately refutes Question 10 as well.

1.1

Notation and Degree Thresholds

To avoid symbol overloading throughout the paper, we fix the following notation:
Hd (f )(x) := det f (p+q) (x) 0≤p,q≤d

(f ∈ P1+ , d ≥ 1),

(1)

Gs,d (f )(x) := det fs+p+q (x) 0≤p,q≤d

(f ∈ P2+ , s ≥ 0, d ≥ 1),

(2)


e d (f )(x) := G0,d f (x + y) = det
H


f (p+q) (x)
(p + q)!

!

(f ∈ P1+ , d ≥ 1).

(3)

0≤p,q≤d

We reserve calligraphic H1 for the Hurwitz-stable class (distinct from the operator Hd ), ek
for elementary symmetric polynomials, hk for complete homogeneous symmetric polynomials,
P
k
mλ for monomial symmetric
polynomials, Em (u) := m
k=0 u /k! for the m-th exponential
Pd+1 2d+1 k
section, Td (x) := k=0 k x for the truncated binomial polynomial, A, B, C exclusively for
symmetric matrices in determinantal representations, f0 (x) for the y 0 -coefficient of f (x, y), and
Q1 := {Re > 0, Im > 0}, Q3 := {Re < 0, Im < 0}, Q4 := {Re > 0, Im < 0} for the open first,
+
third, and fourth quadrants of C. For d ≥ 1, we write P1,≥d
:= {f ∈ P1+ : deg f ≥ d}.
e d (f ) vanish identically
By Lemma 2.2 below, for every f ∈ P1+ of degree n, both Hd (f ) and H
when n < d, are non-zero constants when n = d, and have exact degree (d + 1)(n − d) (hence
never vanish identically) whenever n ≥ d + 1. Likewise, for f ∈ P2+ (under the strict reading) of
total degree n, Gs,d (f ) vanishes when n < d + s, is a non-zero constant when n = d + s, and is
non-zero of degree at most (d + 1)(n − d − s) when n ≥ d + s + 1 (Theorem 1.2(i)). Thus the
e d , and n = d + s + 1 for Gs,d .
minimal non-trivial degree is n = d + 1 for Hd and H

1.2

Main Theorems

Theorem 1.1 (Classification in d for Fisk Question 8). Let d ≥ 1 be an integer. The inclusion
+
Hd (P1,≥d
) ⊆ H1 holds if and only if d = 1. More precisely:
(i) For d = 1 and every f ∈ P1+ of degree n ≥ 2, every root of H1 (f ) lies strictly in the open
left half-plane {Re(x) < 0}.
(ii) At minimal non-trivial degree n = d + 1, every cubic H2 (f ) (d = 2, n = 3) and every quartic
H3 (f ) (d = 3, n = 4) with f ∈ P1+ is strictly Hurwitz (Re(x) < 0).
(iii) For every d ≥ 4, the degenerate polynomial qd (x) := xd (x + 1) satisfies the exact exponentialsection identity


d+1
Hd xd (x + 1) = (−1)( 2 ) (d!)d+1 Ed+1 (d + 1)x ,

Em (u) :=

m
X
uk

k!
k=0

,

(4)

whose fourth leading principal Hurwitz minor satisfies, for m = d + 1 ≥ 5,
∆4 m! Em (u) = −16 m2 (m − 3)(m − 2)(m − 1)2 (2m − 9) < 0.


(5)

Consequently, for every d ≥ 4 and all sufficiently small ε > 0, qd,ε (x) := (x+ε)d (x+1) ∈ P1+
satisfies Hd (qd,ε ) ∈
/ H1 , establishing the sharp minimal refutation degree nmin (d) = d + 1.
3


(iv) For d = 3, f (x) = (50x + 1)3 (x + 1)2 ∈ P1+ (degree 5) has ∆7 (H3 (f )) < 0, establishing the
sharp minimal refutation degree nmin (3) = 5. For d = 2, f (x) = (1000x + 1)2 (x + 1)5 ∈ P1+
(degree 7) has ∆14 (−H2 (f )) < 0. By Lemma 2.3, refutations persist for every higher degree
n ≥ 5 (d = 3) and n ≥ 7 (d = 2).
Theorem 1.2 (Bivariate Fisk Question 9: Schur equivalence, positive thresholds, and universal
d ≥ 3 refutation). Let s ≥ 0 and d ≥ 1 be integers.
(i) Master Schur equivalence. For every integer n ≥ d + s + 1, the statement Gs,d (f ) ∈ H1
holds for all f ∈ P2+ of total degree n with Gs,d (f ) ̸≡ 0 (which holds automatically under the
strict definition of P2+ ) if and only if the rectangular Schur polynomial s(d+1)s+d (u1 , . . . , un )
has no zeros in Qn4 .
(ii) Affirmative d = 1 (all s ≥ 0, all degrees). For every s ≥ 0 and every f ∈ P2+ of
total degree n ≥ s + 2 (with Gs,1 (f ) ̸≡ 0), Gs,1 (f ) ∈ H1 . (Fisk noted in his remark after
Question 9 that the case d = 1 was known; we give a short self-contained Gauss-Lucas proof
for all s ≥ 0 within the Schur framework of part (i).)
(iii) Minimal-degree hd+1 reduction and affirmative d = 2 (all s ≥ 0). For every
f ∈ P2+ of minimal degree n = d + s + 1 with symmetric determinantal representation
f (x, y) = det(xA + yB + C) (A, B ⪰ 0, A + B ≻ 0, C ≻ 0, det B > 0),

d+1
Gs,d (f )(x) = (−1)( 2 ) (det B)d+1 hd+1 v1 (x), . . . , vd+s+1 (x) ,

(6)

where v1 (x), . . . , vd+s+1 (x) ∈ Q1 whenever Re(x) ≥ 0, Im(x) > 0, and A ≻ 0. At d = 2,
every nonempty tuple vk = ξk + iηk ∈ Q1 satisfies
6 Im h3 (v)h1 (v) = 2V1 (U13 −U3 )+2U1 (V13 −V3 )+6(U12 +V12 )W1,1 +6U1 W2,1 +6V1 W1,2 > 0,
(7)
P p
P p
P p q
where Up = ξk , Vp = ηk , and Wp,q = ξk ηk . Consequently, Gs,2 (f ) ∈ H1 for every
s ≥ 0 and every f ∈ P2+ of minimal degree n = s + 3 (with Gs,2 (f ) ̸≡ 0).


(iv) Universal refutation for all d ≥ 3 and all s ≥ 0. For every d ≥ 3, every s ≥ 0, and
all sufficiently large M > 0, the strictly positive real-stable polynomial of minimal degree
n=d+s+1
fd,s,M (x, y) := (x + 10y + 100)(x + y + 1)(x + M y + 1)d+s−1 ∈ P2+

(8)

satisfies Gs,d (fd,s,M ) ∈
/ H1 , with a root converging as M → ∞ to a simple root x⋆ satisfying
2π
1010 cos d+2
− 200


Re(x⋆ ) =

1 − 10e

2πi/(d+2) 2

>

103
> 0.
121

(9)

Thus nmin (s, d) = d + s + 1 is sharp for every d ≥ 3 and s ≥ 0, and by Lemma 2.3(b)
refutations persist for every higher total degree n ≥ d + s + 1. In particular, at (s, d) = (0, 3)
and M = 100, G0,3 (f3,0,100 ) is an explicit quartic with ∆3 < 0.
Corollary 1.3 (Refutation of Fisk Question 10). For every total degree n ≥ 4, Fisk Question 10
fails: there exists g ∈ P2+ of total degree n (namely g = f3,0,100 for n = 4, and the degree-n
perturbation of f3,0,100 provided by Lemma 2.3(b) for n > 4) whose infinite Toeplitz matrix
M (x) = (gq−p (x))p,q≥0 possesses a 4 × 4 minor G0,3 (g) ∈
/ H1 .
Theorem 1.4 (Normalized univariate Fisk Question 9 Remark: universal d ≥ 4 refutation and
e d (f )(x) = det(f (p+q) (x)/(p + q)!)0≤p,q≤d for f ∈ P + .
sharp separation). Consider H
1
4


e 1 (f ) is strictly Hurwitz. At minimal non-trivial degree n = d + 1,
(i) For d = 1 and all n ≥ 2, H
e 2 (f ) (d = 2, n = 3) and quartic H
e 3 (f ) (d = 3, n = 4) are strictly Hurwitz for
both cubic H
+
every f ∈ P1 . In particular, (d, n) = (3, 4) exhibits a sharp separation between bivariate
e 3 (strictly Hurwitz).
G0,3 (refuted) and its univariate specialization H

(ii) For every d ≥ 1, the degenerate polynomial qd (x) = xd (x + 1) satisfies the exact truncatedbinomial identity
e d xd (x + 1) = (−1)(
H


) T (x),

d+1
2

d

Td (x) :=

d+1
X
k=0

2d + 1 k
x ,
k
!

(10)

whose fourth leading principal Hurwitz minor satisfies, for all d ≥ 4, with κd := 2d+1
d+1 ,


128 d2 (d − 2)(d − 1)(d + 1)(2d + 3) d3 + 3d2 − 31d − 96
∆4 (Td )
=
−
.
(d + 2)3 (d + 3)3 (d + 4)2 (d + 5)2 (d + 6)(d + 7)
κ4d


(11)

Since d3 + 3d2 − 31d − 96 = (d − 6)(d2 + 9d + 23) + 42 ≥ 42 > 0 for all d ≥ 6 (whereas
∆4 (T5 ) > 0), we have ∆4 (Td ) < 0 for every d ≥ 6. Hence for every d ≥ 6 and all sufficiently
e d ((x + ε)d (x + 1)) ∈
small ε > 0, H
/ H1 , establishing the sharp minimal refutation degree
e min (d) = d + 1.
n
e 5 (f )) < 0. For d = 4,
(iii) For d = 5, f (x) = (50x + 1)5 (x + 1)2 ∈ P1+ (degree 7) has ∆11 (−H
+
4
5
e
e d (P + ) ̸⊆ H1
f (x) = (400x + 1) (x + 1) ∈ P1 (degree 9) has ∆24 (H4 (f )) < 0. Thus H
1,≥d
for every d ≥ 4, and refutations persist for all n ≥ 7 (d = 5) and n ≥ 9 (d = 4) by
Lemma 2.3(a).

Table 1 summarizes the stability and refutation map across all three operators and lists every
remaining undetermined boundary regime.

2

Preliminaries

2.1

Routh-Hurwitz Criterion and Degree-Extension Lemma

m−k of degree m ≥ 1 with leading coefficient c > 0, the
For a real polynomial P (x) = m
0
k=0 ck x
Hurwitz matrix M(P ) = (µp,q )1≤p,q≤m has entries µp,q = c2q−p (with cj = 0 outside 0 ≤ j ≤ m),
and its k-th leading principal minor is ∆k (P ) := det(c2q−p )1≤p,q≤k for 1 ≤ k ≤ m.

P

Lemma 2.1 (Routh-Hurwitz criterion and closed-half-plane necessity). Let P (x) =
be a real polynomial of degree m ≥ 1 with c0 > 0.

Pm

k=0 ck x

m−k

(a) (Routh-Hurwitz [4, 10]) All roots of P lie strictly in the open left half-plane {Re(z) < 0} if
and only if ∆k (P ) > 0 for every k ∈ {1, . . . , m}. In particular, for m = 3 strict Hurwitz
stability is equivalent to c0 , c1 , c2 , c3 > 0 and ∆2 = c1 c2 − c0 c3 > 0; for m = 4 it is equivalent
to c0 , c1 , c2 , c3 , c4 > 0, ∆2 = c1 c2 − c0 c3 > 0, and ∆3 = c3 ∆2 − c21 c4 > 0.
(b) If P ∈ H1 (all roots in {Re(z) ≤ 0}), then ck ≥ 0 for all k and ∆k (P ) ≥ 0 for every
k ∈ {1, . . . , m}. Consequently, the existence of any index k ∈ {1, . . . , m} with ∆k (P ) < 0
rigorously refutes P ∈ H1 .
Proof. Part (a) is the classical Routh-Hurwitz theorem (noting that ∆m (P ) = cm ∆m−1 (P )).
For part (b), if P ∈ H1 , then for every δ > 0 the shifted polynomial Pδ (x) := P (x + δ) has
roots z − δ (where P (z) = 0), which all lie strictly in {Re(w) < 0}, while its leading coefficient
remains c0 > 0. Factoring Pδ over R into linear factors (x + a) (a > 0) and irreducible quadratics
(x2 + 2σx + σ 2 + τ 2 ) (σ > 0) shows ck (Pδ ) > 0 for all k, and part (a) gives ∆k (Pδ ) > 0 for all
δ > 0 and 1 ≤ k ≤ m. Since ck (Pδ ) and ∆k (Pδ ) are polynomials in δ, letting δ → 0+ yields
ck (P ) ≥ 0 and ∆k (P ) ≥ 0.
5


Table 1: Stability and refutation map for Fisk’s three Hankel determinant families. “Strictly
Hurwitz” denotes all roots in {Re < 0}; “In H1 ” denotes all roots in {Re ≤ 0} (via the limit in
Theorem 1.2(i)).
Operator

Order d

Degree n

Status and mechanism

Hd (Q8)
Hd (Q8)
Hd (Q8)
Hd (Q8)
Hd (Q8)
Hd (Q8)
Hd (Q8)

d=1
d=2
d=2
d=2
d=3
d=3
d≥4

all n ≥ 2
n=3
n ∈ {4, 5, 6}
all n ≥ 7
n=4
all n ≥ 5
all n ≥ d + 1

Strictly Hurwitz (logarithmic derivative)
Strictly Hurwitz (cubic Hurwitz ∆2 > 0)
Open boundary (nmin (2) ∈ {4, 5, 6, 7})
Refuted (n = 7: (1000x + 1)2 (x + 1)5 , ∆14 < 0; Lem. 2.3)
Strictly Hurwitz (quartic SOS + positive monomials)
Refuted (sharp nmin (3) = 5: (50x + 1)3 (x + 1)2 )
Refuted (sharp nmin (d) = d + 1: Ed+1 and ∆4 < 0)

Gs,d (Q9)
Gs,d (Q9)
Gs,d (Q9)
Gs,d (Q9)

d=1
d=2
d=2
d≥3

s ≥ 0, n ≥ s + 2
s ≥ 0, n = s + 3
n≥s+4
s ≥ 0, n ≥ d + s + 1

In H1 (Gauss-Lucas + Q4 form; Fisk noted d = 1)
In H1 (exact h3 quadrant identity)
Open boundary ( ⇐⇒ s(3)s+2 ̸= 0 on Qn
4)
Refuted (sharp nmin = d + s + 1: cyclotomic hd+1 )

ed (Q9R)
H
ed (Q9R)
H
ed (Q9R)
H
ed (Q9R)
H
ed (Q9R)
H
ed (Q9R)
H
ed (Q9R)
H
ed (Q9R)
H
ed (Q9R)
H

d=1
d=2
d=3
d ∈ {2, 3}
d=4
d=4
d=5
d=5
d≥6

all n ≥ 2
n=3
n=4
n≥d+2
n ∈ {5, 6, 7, 8}
all n ≥ 9
n=6
all n ≥ 7
all n ≥ d + 1

e1 = 12 (f f ′′ − 2(f ′ )2 ))
Strictly Hurwitz (H
Strictly Hurwitz (exact h3 quadrant identity)
Strictly Hurwitz (exact h4 (x + r) monomials; separates G0,3 )
Open boundary (univariate specialization)
Open boundary (n
emin (4) ∈ {5, 6, 7, 8, 9})
Refuted (n = 9: (400x + 1)4 (x + 1)5 , ∆24 < 0; Lem. 2.3)
Open boundary (n
emin (5) ∈ {6, 7})
Refuted (n = 7: (50x + 1)5 (x + 1)2 , ∆11 < 0; Lem. 2.3)
Refuted (sharp n
emin (d) = d + 1: Td and ∆4 < 0)

e d (f )). Let d ≥ 1 and let f (x) =
Lemma 2.2 (Non-vanishing and exact degree of Hd (f ) and H
n
αx + · · · ∈ R[x] have degree n ≥ d and leading coefficient α > 0. Then:

(a) Hd (f ) has exact degree (d + 1)(n − d) with nonzero leading coefficient
αd+1 det (n)p+q 0≤p,q≤d = (−1)( 2 ) αd+1
d+1


d
Y

k! (n)k ̸= 0.

(12)

k=0

e d (f ) has exact degree (d + 1)(n − d) with nonzero leading coefficient
(b) H

n
p+q

αd+1 det

!!

d+1
= (−1)( 2 ) αd+1 s(d+1)d (1, . . . , 1) ̸= 0.

| {z }

0≤p,q≤d

n

e d (f ) vanishes identically for any f ∈ P + .
In particular, neither Hd (f ) nor H
1,≥d

Proof. For every permutation σ of {0, . . . , d}, the degree of dp=0 f (p+σ(p)) (x) is dp=0 (n − p −

σ(p)) = (d + 1)(n − d), so the coefficient of x(d+1)(n−d) in Hd (f ) is αd+1 det (n)p+q 0≤p,q≤d .
Using the identity (n)p+q = (n)p (n − p)q , factor (n)p out of row p (0 ≤ p ≤ d). The remaining
(p, q) entry (n − p)q is a monic polynomial of degree q in (−p), so unit upper-triangular column
operations reduce det((n − p)q )0≤p,q≤d to the Vandermonde determinant
Q

det (−p)q 0≤p,q≤d =


Y


d+1
(−t) − (−r) = (−1)( 2 )

P

d
Y

k!,

k=0

0≤r<t≤d

e d (f ) is αd+1 det n
proving (12). For part (b), the coefficient of x(d+1)(n−d) in H
p+q 0≤p,q≤d .

n
Since k = ek (1, . . . , 1) in n variables, reversing columns and applying the dual Jacobi-Trudi
d+1
identity [9, I.3, (3.5)][11, Corollary 7.16.2] gives (−1)( 2 ) s
d (1, . . . , 1), which is strictly


(d+1)

positive because n ≥ d = ℓ((d + 1)d ).
6


Lemma 2.3 (Degree extension and simple-root perturbation). Let d ≥ 1 and s ≥ 0 be integers.
e d (f ) ̸≡ 0 and
(a) If f ∈ P1+ of degree n satisfies Hd (f ) ̸≡ 0 and Hd (f ) ∈
/ H1 (resp. H
+
e
Hd (f ) ∈
/ H1 ), then for every integer r ≥ 0 there exists a polynomial g ∈ P1 of degree n + r
e d (g) ∈
with n + r distinct strictly negative roots such that Hd (g) ∈
/ H1 (resp. H
/ H1 ).

/ H1 , then for every integer
(b) If f ∈ P2+ of total degree n satisfies Gs,d (f ) ̸≡ 0 and Gs,d (f ) ∈
r ≥ 0 there exists a polynomial g ∈ P2+ of total degree n + r such that Gs,d (g) ∈
/ H1 . If f is
a product of positive linear forms, g may be chosen as a product of n + r pairwise distinct
positive linear forms.
e d . Since T (f ) ̸≡ 0 and T (f ) ∈
/ H1 , there exists
Proof. For part (a), let T denote either Hd or H
a root z0 ∈ C of T (f ) with Re(z0 ) > 0. Choose ρ > 0 small enough that the closed disk D(z0 , ρ)
lies strictly inside {Re(z) > 0} and T (f ) has no zeros on the boundary circle ∂D(z0 , ρ). For
Q
(k)
η > 0, define fη (x) := f (x) rj=1 (ηjx + 1) ∈ P1+ of degree n + r. As η → 0+ , fη (x) → f (k) (x)
uniformly on compact subsets of C for every k ≥ 0, and therefore T (fη )(x) → T (f )(x) uniformly
on D(z0 , ρ). By Hurwitz’s theorem (equivalently Rouché’s theorem on ∂D(z0 , ρ)), T (fη ) has at
least one root inside D(z0 , ρ) ⊂ {Re(z) > 0} for all sufficiently small η > 0. Fixing such an η
and applying the same compact-disk Hurwitz argument while perturbing any repeated roots of
fη by arbitrarily small distinct real shifts produces g ∈ P1+ with n + r distinct strictly negative
roots and T (g) ∈
/ H1 .
For part (b), let z0 be a root of Gs,d (f ) with Re(z0 ) > 0 and pick D(z0 , ρ) ⊂ {Re(z) > 0}
Q
avoiding zeros of Gs,d (f ) on ∂D(z0 , ρ). For η > 0, set fη (x, y) := f (x, y) rj=1 (ηjx+ηjy+1) ∈ P2+
of total degree n + r. As η → 0+ , each y-coefficient fη,k (x) converges uniformly on compacta
to fk (x) (with fk ≡ 0 for k > n), so Gs,d (fη ) → Gs,d (f ) ̸≡ 0 uniformly on D(z0 , ρ). Hurwitz’s
theorem yields a root of Gs,d (fη ) inside D(z0 , ρ) for all sufficiently small η > 0; if f factors into
positive linear forms, a second small perturbation separates any repeated linear factors.

2.2

Determinantal Representation of P2+

Lemma 2.4 (Positive-definite Helton-Vinnikov representation for P2+ ). Let f ∈ P2+ have total
degree n ≥ 1 (under either the strict or the weak positive-coefficient reading). Then there exist
real symmetric n × n matrices A, B, C with A ⪰ 0, B ⪰ 0, A + B ≻ 0, and C ⪰ 0 such that
f (x, y) = det(xA + yB + C).

(13)

Moreover, C ≻ 0 if and only if f (0, 0) > 0. Under the strict reading of P2+ , we have A ≻ 0,
B ≻ 0, and C ≻ 0.
Proof. Let F (x, y, z) := z n f (x/z, y/z) be the homogenization of f of degree n. We verify directly
that F is Gårding hyperbolic of degree n with respect to every direction eθ := (1 − θ, θ, 0) with
θ ∈ (0, 1). Because f has total degree n and all nonzero coefficients of f are positive, F (eθ ) > 0.
Given (x0 , y0 , z0 ) ∈ R3 with z0 ̸= 0, the univariate polynomial
t 7−→ F x0 + t(1 − θ), y0 + tθ, z0 = z0n f


x 0 1 − θ y0
θ
+
t,
+ t
z0
z0
z0 z0


has degree n (leading coefficient F (eθ ) > 0) and only real roots in t: if t ∈ C \ R, then both
arguments have imaginary parts of the same nonzero sign, so they lie simultaneously in H+ or
simultaneously in −H+ , where f cannot vanish because f ∈ U2 has real coefficients. The case
z0 = 0 follows by taking z0 → 0 (since the set of real-rooted degree-n polynomials with fixed
positive leading coefficient F (eθ ) is closed). Thus F is hyperbolic with respect to eθ for every
θ ∈ (0, 1), and in particular with respect to e = (1, 1, 0) (cf. [1]).
By the Helton-Vinnikov theorem [6] in the Lax-conjecture form of Lewis, Parrilo, and
Ramana [8] (see also [1, Section 5]), there exist real symmetric n × n matrices A0 , B0 , C0 with
7


A0 + B0 = In such that F (x, y, z) = F (1, 1, 0) det(xA0 + yB0 + zC0 ). Since F (1, 1, 0) > 0, setting
(A, B, C) := F (1, 1, 0)1/n (A0 , B0 , C0 ) gives real symmetric n × n matrices with A + B ≻ 0 and
F (x, y, z) = det(xA + yB + zC), whence dehomogenizing at z = 1 yields (13).
For every θ ∈ (0, 1), F (1 − θ, θ, 0) = det (1 − θ)A + θB > 0 because all nonzero degree-n
terms of f have positive coefficients. Since (1 − θ)A + θB is positive definite at θ = 1/2 and
nonsingular throughout (0, 1), continuity of eigenvalues implies (1−θ)A+θB ≻ 0 for all θ ∈ (0, 1).
Letting θ → 0+ and θ → 1− yields A ⪰ 0 and B ⪰ 0.

Next, consider the univariate diagonal restriction g(t) := f (t, t) = det t(A + B) + C . Since
f ∈ U2 , g ∈ U1 is real-rooted with nonnegative coefficients, so all roots of g lie in (−∞, 0] (and
strictly in (−∞, 0) if and only if f (0, 0) = g(0) > 0). Writing


g(t) = det(A + B) det tIn + (A + B)−1/2 C(A + B)−1/2 ,
every eigenvalue of (A + B)−1/2 C(A + B)−1/2 is nonnegative (and strictly positive if and only
if f (0, 0) > 0). Therefore C ⪰ 0, with C ≻ 0 ⇐⇒ f (0, 0) > 0. Finally, under the strict
reading, f (0, 0) > 0 and the coefficients of y n and xn in f are det B > 0 and det A > 0, forcing
A, B, C ≻ 0.

2.3

Lower-Hessenberg Toeplitz Inversion

Lemma 2.5 (Lower-Hessenberg Toeplitz determinant generating function). Let (bk )k≥0 be a
sequence in a commutative ring with b0 = 1, and define D0 := 1 and, for m ≥ 1, the m × m
lower-Hessenberg Toeplitz determinant
Dm := det bp−q+1 0≤p,q≤m−1 ,


where bj := 0 for j < 0. Then as formal power series in t,
∞
X

m

Dm t

m=0

=

∞
X

!−1

(−1) bk t
k

k

.

(14)

k=0

Proof. For m ≥ 1, expanding Dm = det(bp−q+1 )0≤p,q≤m−1 along its first column (q = 0) yields
Dm =

m−1
X

m
X

p=0

k=1

(−1)p bp+1 · 1p · Dm−1−p =

(−1)k−1 bk Dm−k ,

because deleting row p and column 0 produces a block-lower-triangular matrix whose top-left
p × p block is lower triangular with diagonal entries b0 = 1, whose top-right p × (m − 1 − p)
block is zero, and whose bottom-right (m − 1 − p) × (m − 1 − p) block is the Toeplitz matrix
P
k
of Dm−1−p . Rearranging
gives m
k=0 (−1) bk Dm−k = 0 for all m ≥ 1, which is equivalent to

P
P∞
∞
k
k
m
= b0 D0 = 1.
k=0 (−1) bk t
m=0 Dm t

3

Complete Classification of Fisk Question 8 (Proof of Theorem 1.1)

3.1

Affirmative Proof for d = 1

Let f (x) = α nk=1 (x + rk ) ∈ P1+ with α > 0, n ≥ 2, and r1 , . . . , rn > 0. Differentiating
P
f ′ (x)/f (x) = nk=1 (x + rk )−1 yields
Q

2

H1 (f )(x) = f (x)f ′′ (x) − f ′ (x)
8

= −f (x)2

n
X

1
.
(x + rk )2
k=1

(15)


For x ∈ [0, ∞), every (x + rk )−2 > 0 and f (x) > 0, so H1 (f )(x) < 0. For x = a + ib with a ≥ 0
and b > 0, every x + rk = (a + rk ) + ib ∈ Q1 , whence
1
Im
(x + rk )2


=

−2(a + rk )b
(a + rk )2 + b2

2 < 0.

Summing over k = 1, . . . , n shows Im nk=1 (x + rk )−2 < 0, while f (x) ̸= 0 for Re(x) ≥ 0. Hence
H1 (f )(x) ̸= 0 for Re(x) ≥ 0, Im(x) > 0, and by conjugation for Re(x) ≥ 0, Im(x) < 0. Thus
every root of H1 (f ) lies strictly in {Re(x) < 0}, proving Theorem 1.1(i).


P

3.2

Minimal-Degree Stability at d = 2 (Cubic) and d = 3 (Quartic)

Proposition 3.1 (Minimal-degree stability of H2 and H3 ). Let f (x) = α
with α > 0 and r1 , . . . , rn > 0.

+
k=1 (x + rk ) ∈ P1

Qn

(a) If n = 3, then −H2 (f )(x) is a cubic with strictly positive coefficients and strictly positive
Hurwitz minor ∆2 > 0; hence H2 (f ) is strictly Hurwitz.
(b) If n = 4, then H3 (f )(x) is a quartic with strictly positive coefficients and strictly positive
Hurwitz minors ∆2 > 0 and ∆3 > 0; hence H3 (f ) is strictly Hurwitz.
Proof. Since Hd (αf ) = αd+1 Hd (f ) with αd+1 > 0, we may assume α = 1 without loss of
generality. For part (a), let e1 , e2 , e3 be the elementary symmetric polynomials in r1 , r2 , r3 > 0.
Direct expansion of −H2 (f )(x) = c0 x3 + c1 x2 + c2 x + c3 gives
c0 = 36,

c1 = 36e1 ,

c2 = 12(2e21 − 3e2 ) = 12 2m(2) + m(1,1) ,


c3 = 4(2e31 − 6e1 e2 + 9e3 ) = 4 2m(3) + 3m(1,1,1) ,


all strictly positive on (0, ∞)3 , and
∆2 = c1 c2 − c0 c3 = 144(4e31 − 3e1 e2 − 9e3 ) = 144 4m(3) + 9m(2,1) + 6m(1,1,1) > 0.


By Lemma 2.1(a), H2 (f ) is strictly Hurwitz.
For part (b), write H3 (f )(x) = c0 x4 + c1 x3 + c2 x2 + c3 x + c4 as a symmetric polynomial
in r = (r1 , r2 , r3 , r4 ). Exact algebraic expansion in the monomial symmetric basis mλ (r)
(independently verified in Z[r1 , r2 , r3 , r4 ] in verify/verify_zero_float.py, Check 6d) gives
the explicit formulas:
c0 = 13824,

c1 = 13824 m(1) ,

c2 = 3456 3m(2) + 2m(1,1) ,


c3 = 1728 3m(3) + m(2,1) + 2m(1,1,1) ,

(16)


∆2 = c1 c2 − c0 c3 = 23887872 3m(3) + 9m(2,1) + 10m(1,1,1) ,

(17)


∆3 = c3 ∆2 − c21 c4 = 13759414272 9m(6) + 54m(5,1) + 103m(4,2) + 110m(4,1,1)
+ 116m(3,3) + 188m(3,2,1) + 312m(3,1,1,1) + 138m(2,2,2) + 340m(2,2,1,1) .


(18)

Every coefficient in (16), (17), and (18) is a strictly positive integer, so c0 , c1 , c2 , c3 , ∆2 , ∆3 > 0
on (0, ∞)4 . For the constant term c4 ,
c4
= 9e41 − 36e21 e2 + 48e1 e3 + 16e22 − 96e4 = 9m(4) − 2m(2,2) + 8m(2,1,1) − 24m(1,1,1,1) ,
144
which admits the exact sum-of-squares and positive-monomial decomposition
h
i
X
c4
=
(rj2 − rk2 )2 + 6 (r12 − r22 )2 + (r32 − r42 )2 + 2(r1 r2 − r3 r4 )2 + 8m(2,1,1) (r) > 0 (19)
144 1≤j<k≤4

on (0, ∞)4 . By Lemma 2.1(a), H3 (f ) is strictly Hurwitz.
9


3.3

The Exponential-Section Master Identity and Universal Refutation for
d≥4

Proof of Theorem 1.1(iii). Let d ≥ 1 and qd (x) := xd+1 + xd . For 0 ≤ k ≤ d,
(k)

qd (x) =
(d+1)

(d + 1)!
d!
xd+1−k +
xd−k ,
(d + 1 − k)!
(d − k)!

(k)

while qd

(p+q)

(x) = (d + 1)! and qd (x) = 0 for k ≥ d + 2. Reversing the rows of (qd
(x))0≤p,q≤d
d+1
(
)
multiplies the determinant by (−1) 2 and produces the (d + 1) × (d + 1) lower-Hessenberg

Toeplitz matrix (ap−q+1 )0≤p,q≤d , where a0 = (d + 1)! and, for 1 ≤ k ≤ d + 1,
xk
xk−1
1
+
.
k!
d + 1 (k − 1)!
!

(d+1−k)
ak = qd
(x) = (d + 1)!

d+1
Setting bk := ak /(d + 1)! (so b0 = 1), we have Hd (qd )(x) = (−1)( 2 ) ((d + 1)!)d+1 Dd+1 in the
notation of Lemma 2.5. Since Dd+1 depends only on b0 , . . . , bd+1 , we may extend bk by the same
formula for all k ≥ 1; the alternating generating series is then

∞
X

∞
X
(−xt)k

(−1)k bk tk =

k=0

By Lemma 2.5,

k!

k=0
∞
X

m

Dm t

m=0

∞
t X
(−xt)j
t
e−xt .
= 1−
d + 1 j=0 j!
d+1


−

ext
=
t =
1 − d+1

∞
X
xk t k
k=0

k!

!

∞
X

tℓ
(d + 1)ℓ
ℓ=0

!

.

Extracting [td+1 ] yields
Dd+1 =

d+1
X

xk
Ed+1 ((d + 1)x)
=
.
d+1−k
k! (d + 1)
(d + 1)d+1
k=0

d+1
Multiplying by (−1)( 2 ) ((d + 1)!)d+1 establishes (4) since (d + 1)!/(d + 1) = d!.
P
m−j , where c = m!/(m − j)! =
Now set m := d + 1 and write Φm (u) := m! Em (u) = m
j
j=0 cj u
(m)j . Expanding the formal 4 × 4 Hurwitz determinant ∆4 (Φm ) = det((m)2q−p )1≤p,q≤4 (with
(m)j := 0 for j < 0) in the indeterminate m (formalized over Z[m] in Lean 4, Theorem
P
szego_exp_delta4_identity; note also that each product in ∆4 has total index 4q=1 2q −
P4
p=1 p = 10, so this formal 4 × 4 determinant has degree at most 10 in m and is independently determined by exact evaluation at the 13 integers m = 0, . . . , 12 in Check 1 of
verify_zero_float.py) yields (5):



c1
c

∆4 (Φm ) = det  0
0
0

c3
c2
c1
c0

c5
c4
c3
c2



c7
c6 

 = −16 m2 (m − 3)(m − 2)(m − 1)2 (2m − 9).
c5 
c4

(For comparison, ∆3 (Φm ) = −2m2 (m−5)(m−2)(m−1) vanishes at m = 5 and becomes negative
only for m ≥ 6, whereas ∆4 (Φ5 ) = −38400 < 0 already captures m = 5, while at the boundary
m = 4 we have ∆4 (Φ4 ) = +4608 > 0.) Every factor in 16 m2 (m − 3)(m − 2)(m − 1)2 (2m − 9) is
strictly positive for all m ≥ 5, so ∆4 (Φd+1 ) < 0 for every d ≥ 4.
(k)
Finally, for ε > 0 consider qd,ε (x) := (x + ε)d (x + 1) ∈ P1+ . The leading term of qd,ε (x)
d+1
is independent of ε, so Q (x) := (−1)( 2 ) H (q )(x) has degree d + 1 with constant positive
ε

d

d,ε

leading coefficient (d!)d+1 (d + 1)d+1 /(d + 1)! for all ε ≥ 0, and its remaining coefficients are
polynomials in ε. Since rescaling u = (d + 1)x multiplies ∆k by (d + 1)k(d+1)−k(k+1)/2 > 0,
we have ∆4 (Q0 ) < 0. By continuity in ε, ∆4 (Qε ) < 0 for all sufficiently small ε > 0, whence
Hd (qd,ε ) ∈
/ H1 by Lemma 2.1(b).
10


Remark 3.2 (Classical context for exponential sections). The root distribution of the exponential
sections Em (u) is classical: Szegő [12] proved that the scaled zeros z/m accumulate on the Szegő
curve |ze1−z | = 1, |z| ≤ 1, which enters the open right half-plane, and the fact that Em (u) is
Hurwitz-stable if and only if m ≤ 4 is classical in the stability theory of explicit Runge-Kutta
methods (see e.g. Hairer and Wanner [5, Section IV.2]). The contribution of Theorem 1.1(iii) is
the exact reduction (4) connecting Fisk’s derivative Hankel determinant Hd (xd (x + 1)) directly
to Ed+1 ((d + 1)x), together with the elementary closed-form Hurwitz minor (5) that certifies
instability uniformly for all d ≥ 4 without asymptotic estimates. Explicit strict P1+ witnesses with
exact ∆4 < 0 include (100x + 1)4 (x + 1) (d = 4), (50x + 1)5 (x + 1) (d = 5), and (50x + 1)6 (x + 1)
(d = 6); see Table 2.

3.4

Explicit Refutations at d = 3 and d = 2

Proof of Theorem 1.1(iv). At d = 3, Proposition 3.1(b) proves that every quartic f ∈ P1+ yields
strictly Hurwitz H3 (f ), so nmin (3) ≥ 5. Take f (x) = (50x + 1)3 (x + 1)2 ∈ P1+ (degree 5). Then
H3 (f ) has degree 8 and positive leading coefficient, and exact fraction-free Bareiss evaluation
(verify/verify_zero_float.py, Check 2) certifies ∆7 (H3 (f )) < 0, refuting H3 (f ) ∈ H1 by
Lemma 2.1(b) and establishing nmin (3) = 5.
At d = 2, take f (x) = (1000x + 1)2 (x + 1)5 ∈ P1+ (degree 7). Then −H2 (f ) has degree
15 and positive leading coefficient, and exact Bareiss evaluation certifies ∆14 (−H2 (f )) < 0,
refuting H2 (f ) ∈ H1 . Degree extension to all n ≥ 5 (d = 3) and n ≥ 7 (d = 2) follows from
Lemma 2.3(a).

4

Bivariate Fisk Question 9 (Proof of Theorem 1.2)

4.1

Master Schur Equivalence via Helton-Vinnikov and Dual Jacobi-Trudi

Proof of Theorem 1.2(i). First note that for any univariate factorization f (x, y) = f0 (x) nk=1 (1+
uk y) with f0 (x) ̸= 0, the coefficients satisfy fk (x) = f0 (x)ek (u1 , . . . , un ). Reversing the columns
of the (d + 1) × (d + 1) Hankel determinant Gs,d (f )(x) = det(fs+p+q (x))0≤p,q≤d multiplies
d+1
by (−1)( 2 ) and produces det(e
(u))
. By the dual Jacobi-Trudi identity [9,
Q

(s+d)+p−q

0≤p,q≤d

I.3, (3.5)][11, Corollary 7.16.2] for the rectangular partition µ = (d + 1)s+d with conjugate
µ′ = (s + d)d+1 ,
d+1
Gs,d (f )(x) = (−1)( 2 ) f0 (x)d+1 s(d+1)s+d (u1 , . . . , un ).
(20)
In particular, under the strict reading of P2+ , f (0, y) = nk=0 fk (0)y k ∈ P1+ has degree n and
strictly negative roots −1/uk (0) with uk (0) > 0. Since n ≥ d + s + 1 > s + d = ℓ(µ) and
Schur polynomials have nonnegative integer coefficients with at least one positive monomial,
s(d+1)s+d (u(0)) > 0 and f0 (0) > 0, whence Gs,d (f )(0) ̸= 0 and therefore Gs,d (f ) ̸≡ 0 holds
automatically.
Sufficiency. Suppose s(d+1)s+d has no zeros in Qn4 , and let f ∈ P2+ have total degree
n ≥ d + s + 1 with Gs,d (f ) ̸≡ 0. By Lemma 2.4, f (x, y) = det(xA + yB + C) with A, B ⪰ 0,
A + B ≻ 0, and C ⪰ 0 (C ≻ 0 whenever f (0, 0) > 0). For δ > 0, set Aδ := A + δIn ≻ 0,
Bδ := B + δIn ≻ 0, Cδ := C + δIn ≻ 0, and fδ (x, y) := det(xAδ + yBδ + Cδ ) ∈ P2+ .
Fix x = a + ib with a ≥ 0 and b > 0. Since aAδ + Cδ ≻ 0 and bAδ ≻ 0, the matrix xAδ + Cδ
is invertible (for any nonzero w ∈ Cn , Im(w∗ (xAδ + Cδ )w) = b w∗ Aδ w > 0). Hence
P

fδ (x, y) = det(xAδ + Cδ ) det In + y(xAδ + Cδ )−1 Bδ = fδ,0 (x)


n
Y

1 + λk (x)y ,


k=1

where fδ,0 (x) = det(xAδ + Cδ ) ̸= 0 and λ1 (x), . . . , λn (x) are the eigenvalues of (xAδ + Cδ )−1 Bδ .

11


For each eigenpair Bδ w = λk (x)(xAδ + Cδ )w (w ̸= 0), taking the inner product with w gives
vk (x) :=

1
(a w∗ Aδ w + w∗ Cδ w) + i(b w∗ Aδ w)
=
∈ Q1 ,
λk (x)
w∗ Bδ w

(21)

so λk (x) ∈ Q4 for all 1 ≤ k ≤ n. By (20),

d+1
Gs,d (fδ )(x) = (−1)( 2 ) fδ,0 (x)d+1 s(d+1)s+d λ1 (x), . . . , λn (x) ̸= 0

for all Re(x) ≥ 0, Im(x) > 0, and by conjugation for all Re(x) ≥ 0, Im(x) < 0. For x ∈
[0, ∞), xAδ + Cδ ≻ 0 and Bδ ≻ 0 imply λk (x) > 0 for all k, whence s(d+1)s+d (λ(x)) > 0 and
Gs,d (fδ )(x) ̸= 0. Thus Gs,d (fδ ) is strictly Hurwitz for every δ > 0. Since Gs,d (fδ ) → Gs,d (f ) ̸≡ 0
coefficientwise as δ → 0+ , Hurwitz’s theorem yields Gs,d (f ) ∈ H1 .
Necessity. Suppose u = (u1 , . . . , un ) ∈ Qn4 satisfies s(d+1)s+d (u) = 0. Write vk := 1/uk =
αk + iβk ∈ Q1 with αk , βk > 0. Choose ε ∈ (0, mink (αk /βk )) and set βk′ := 1/βk > 0 and
γk := αk /βk − ε > 0. Define the strictly positive real-stable polynomial of total degree n
f (x, y) :=

n
Y

(x + βk′ y + γk ) ∈ P2+ .

k=1

At x0 := ε + i (which satisfies Re(x0 ) = ε > 0), we have f0 (x0 ) =

k=1 (ε + γk + i) ̸= 0 and

Qn

αk
x0 + γk
1
− ε = αk + iβk = vk =
,
= βk ε + i +
βk′
βk
uk


so f (x0 , y) = f0 (x0 ) nk=1 (1 + uk y). Applying the purely algebraic identity (20) at x = x0 gives
d+1
Gs,d (f )(x0 ) = (−1)( 2 ) f0 (x0 )d+1 s(d+1)s+d (u) = 0. Meanwhile Gs,d (f )(0) ̸= 0 as established
above, so Gs,d (f ) ̸≡ 0 has a root strictly in {Re(x) > 0}, refuting Gs,d (f ) ∈ H1 .
Q

Affirmative Proof for d = 1 (All Shifts s ≥ 0 and All Degrees)

4.2

Proof of Theorem 1.2(ii). By Theorem 1.2(i), it suffices to show that for every s ≥ 0 and
n ≥ s + 2, s(2)s+1 (u) = es+1 (u)2 − es (u)es+2 (u) never vanishes on Qn4 .
Q
P
Let u = (u1 , . . . , un ) ∈ Qn4 and form P (y) := nk=1 (1 + uk y) = nk=0 ek (u)y k . The roots of
P (y) are yk = −1/uk ∈ Q3 , which is open and convex. By the Gauss-Lucas theorem [10], all
m := n − s ≥ 2 roots ζ1 , . . . , ζm of the s-th derivative P (s) (y) lie strictly inside Q3 ; in particular
0∈
/ Q3 , so P (s) (0) = s! es (u) ̸= 0 directly (without invoking the necessity construction). Setting
wj := −1/ζj ∈ Q4 (1 ≤ j ≤ m), we have
P (s) (y) = s! es (u) + (s + 1)! es+1 (u)y +

m
Y
(s + 2)!
es+2 (u)y 2 + · · · = s! es (u)
(1 + wj y).
2
j=1

Matching coefficients of y and y 2 yields
m
es+1 (u)
1 X
=
wj ,
es (u)
s + 1 j=1

X
es+2 (u)
2
=
wj wℓ .
es (u)
(s + 1)(s + 2) 1≤j<ℓ≤m

Hence




m
X
X
X
es+1 (u)2 − es (u)es+2 (u)
1
2

=
wj2 + 2
wj wℓ
wj wℓ  −
2
2
es (u)
(s + 1)
(s + 1)(s + 2) 1≤j<ℓ≤m
j=1
1≤j<ℓ≤m





m
X
X
1
(s + 2)
wj2 + 2
wj wℓ  .
=
2
(s + 1) (s + 2)
j=1
1≤j<ℓ≤m

(22)

Writing wj = aj + ibj ∈ Q4 (aj > 0, bj < 0), we have Im(wj2 ) = 2aj bj < 0 and Im(wj wℓ ) =
aj bℓ + bj aℓ < 0. Since m ≥ 2 and s + 2 ≥ 2, the imaginary part of (22) is strictly negative,
proving es+1 (u)2 − es (u)es+2 (u) ̸= 0.
12


4.3

Minimal-Degree Reduction and Affirmative d = 2 Theorem

Proof of Theorem 1.2(iii). At minimal degree n = d + s + 1, the rectangular partition µ =
(d + 1)s+d padded to n parts is (d + 1, . . . , d + 1, 0) (s + d copies of d + 1 and one 0). By the
box-complementation identity for Schur polynomials in n variables [9, I.3],
−1
d+1
s(d+1)s+d (λ1 , . . . , λn ) = (λ1 · · · λn )d+1 s(d+1,0,...,0) (λ−1
hd+1 (v1 , . . . , vn ),
1 , . . . , λn ) = en (λ)

where vk = λ−1
k . Substituting into (20) and noting that f0 (x)en (λ(x)) = fn (x) = det B proves (6)
for A, B, C ≻ 0 (and hence for A ⪰ 0, B ≻ 0 by continuity).
Now set d = 2, and let vk = ξk + iηk ∈ Q1 (ξk > 0, ηk > 0) for k = 1, . . . , n (n ≥ 1). Write
P
pr := nk=1 vkr for the power sums, so that Newton’s identity reads 6h3 (v) = p31 + 3p1 p2 + 2p3
P
P
P
P
and h1 (v) = p1 = U1 + iV1 . In terms of Ur = ξkr , Vr = ηkr , W1,1 = ξk ηk , W2,1 = ξk2 ηk ,
P
and W1,2 = ξk ηk2 ,
p1 = U1 + iV1 ,

p2 = (U2 − V2 ) + 2iW1,1 ,

p3 = (U3 − 3W1,2 ) + i(3W2,1 − V3 ).

Computing Im 6h3 (v)p1 = Im(6h3 (v))U1 − Re(6h3 (v))V1 cancels (U2 − V2 ) identically:


Im(p31 p1 ) = |p1 |2 Im(p21 ) = 2(U12 + V12 )U1 V1 = 2V1 U13 + 2U1 V13 ,
Im(3p1 p2 p1 ) = 3|p1 |2 Im(p2 ) = 6(U12 + V12 )W1,1 ,
Im(2p3 p1 ) = 2(3W2,1 − V3 )U1 − 2(U3 − 3W1,2 )V1 = −2V1 U3 − 2U1 V3 + 6U1 W2,1 + 6V1 W1,2 .
Summing these three lines gives (7) identically. Because ξk , ηk > 0 for every k, we have
U1 , V1 , W1,1 , W2,1 , W1,2 > 0 and U13 − U3 ≥ 0, V13 − V3 ≥ 0. Hence the right-hand side of (7) is
strictly positive, proving h3 (v) ̸= 0 on Qn1 (and hence s(3)s+2 (u) ̸= 0 on Qs+3
4 ). Theorem 1.2(i)
therefore implies Gs,2 (f ) ∈ H1 for every s ≥ 0 and every f ∈ P2+ of degree s + 3 with
Gs,2 (f ) ̸≡ 0.

4.4

Cyclotomic Quadrant Criterion and Universal Refutation for All d ≥ 3

We first isolate the exact geometric threshold separating d = 2 from d ≥ 3.
Lemma 4.1 (Two-variable complete homogeneous quadrant criterion). For an integer d ≥ 1,
the two-variable complete homogeneous symmetric polynomial hd+1 (v1 , v2 ) vanishes at some pair
2π
(v1 , v2 ) ∈ Q21 if and only if d ≥ 3 (equivalently d+2
< π2 ).
k
2πi/(d+2) , a zero (v , v ) ∈ Q2 exists if
Proof. Since hd+1 (v1 , v2 ) = d+1
1 2
1
k=1 (v1 − ω v2 ) with ω = e
k
and only if some ratio v1 /v2 = ω (1 ≤ k ≤ d + 1) can be realized with arg(v1 ), arg(v2 ) ∈ (0, π/2).
Because the difference of two angles in (0, π/2) ranges over the open interval (−π/2, π/2), this
holds if and only if some ω k (1 ≤ k ≤ d + 1) lies strictly in the open right half-plane {Re(z) > 0},
2π
which holds if and only if d+2
< π2 , i.e. d ≥ 3.

Q

Proof of Theorem 1.2(iv). Fix integers d ≥ 3 and s ≥ 0. For M > 0, consider the minimal-degree
(n = d + s + 1) polynomial fd,s,M (x, y) = (x + 10y + 100)(x + y + 1)(x + M y + 1)d+s−1 ∈ P2+ .
By (6),




QM (x) :=

 x + 100
Gs,d (fd,s,M )(x)
x+1
x + 1
.
,
x
+
1,
,
.
.
.
,
= hd+1 
d+1
 10

M
M
(−1)( 2 ) (10M d+s−1 )d+1
|
{z
}
d+s−1

As M → ∞, QM (x) converges uniformly on compact subsets of C to the degree-(d+1) polynomial
Q∞ (x) := hd+1


d+1
Y

x + 100
, x+1 =
u(x) − ω k v(x) ,
10
k=1


13


where u(x) = (x + 100)/10, v(x) = x + 1, and ω = e2πi/(d+2) . Since |10ω k | = 10 ̸= 1, each factor
k
k
u(x) − ω k v(x) = 1−10ω
10 x + (10 − ω ) has a unique root
xk =

10(ω k − 10)
,
1 − 10ω k

1 ≤ k ≤ d + 1.

The Möbius map w 7→ 10(w − 10)/(1 − 10w) has determinant −990 ̸= 0 and is injective on
C \ {1/10}, so x1 , . . . , xd+1 are distinct simple roots of Q∞ . For x⋆ := x1 , rationalizing the
denominator gives
10(ω − 10)(1 − 10ω)
10(ω + 100ω − 20)
x⋆ =
=
,
2
|1 − 10ω|
|1 − 10ω|2
whose real part is


Re(x⋆ ) =

2π
− 200
1010 cos d+2

|1 − 10ω|2

.

2π
Because d ≥ 3, we have 0 < d+2
≤ 2π
5 , so

2π
cos
d+2


(where

√

5−1
3
> 10
4


2π
≥ cos
5


√
=

5−1
3
20
>
>
4
10
101

√
⇐⇒ 5 5 > 11 ⇐⇒ 125 > 121). Moreover |1 − 10ω|2 ≤ 112 = 121, giving
Re(x⋆ ) >

3
1010 · 10
− 200
103
=
> 0,
121
121

which proves (9). Choose ρ > 0 small enough that D(x⋆ , ρ) ⊂ {Re(z) > 0} contains no other
root of Q∞ . By Hurwitz’s theorem, QM has a unique simple root inside D(x⋆ , ρ) ⊂ {Re(z) > 0}
for all sufficiently large M > 0, refuting Gs,d (fd,s,M ) ∈ H1 . Since fd,s,M lies strictly in P2+ ,
Theorem 1.2(i) guarantees Gs,d (fd,s,M ) ̸≡ 0, so Lemma 2.3(b) extends the refutation to every
higher total degree n ≥ d + s + 1 for every d ≥ 3 and s ≥ 0.
For an explicit quartic witness at (s, d) = (0,3) and M = 100, exact rational computation of
G0,3 (x + 10y + 100)(x + y + 1)(x + 100y + 1)2 gives
G0,3 (x) = 5 · 1012 22673149x4 + 339967468x3 + 3601288770x2 + 33829859332x + 222665066881 ,


whose primitive factor has third Hurwitz minor
∆3 = −10265046284127050665074368000 < 0
(verified in Lean 4 and exact rational Python), certifying G0,3 (f3,0,100 ) ∈
/ H1 by Lemma 2.1(b).
Together with Lemma 2.3(b), this also establishes Corollary 1.3.

5

Normalized Univariate Fisk Question 9 Remark (Proof of
Theorem 1.4)

5.1

Affirmative Regimes and Sharp Separation at (d, n) = (3, 4)

Proof of Theorem 1.4(i). For d = 1 and f (x) = α
1
′′
′ 2
2 f f − (f ) satisfies

k=1 (x + rk )

Qn

n
e 1 (f )(x)
H
1X
1
1
=
−
−
2
2
f (x)
2 k=1 (x + rk )
2

14

n
X

e 1 (f ) =
∈ P1+ (n ≥ 2), H

1
x + rk
k=1

!2

.


For x = a + ib with a ≥ 0 and b > 0, every (x + rk )−1 ∈ Q4 , so (x + rk )−1 ∈ Q4 ,
P
P
whence both (x + rk )−2 and ( (x + rk )−1 )2 have strictly negative imaginary part. Thus
e 1 (f )(x)/f (x)2 ) > 0, while on [0, ∞) the ratio is strictly negative; hence H
e 1 (f ) is strictly
Im(H
Hurwitz.
e d (αf ) = αd+1 H
e d (f ) we may take f (x) = Q3 (x + rk )
For d = 2 and n = 3, by scaling H
k=1

e 2 (f )(x) =
with r1 , r2 , r3 > 0. Applying (6) to f (x + y) = det xI3 + yI3 + diag(r1 , r2 , r3 ) gives H
−h3 (x + r1 , x + r2 , x + r3 ). For Re(x) ≥ 0 and Im(x) > 0, every vk (x) = x + rk lies strictly in
Q1 , so (7) yields h3 (x + r1 , x + r2 , x + r3 ) ̸= 0; by conjugation it does not vanish for Re(x) ≥ 0,
e 2 (f ) is strictly Hurwitz.
Im(x) < 0, and on [0, ∞) every term of h3 is strictly positive. Hence H
Q4
For d = 3 and n = 4, take f (x) = k=1 (x+rk ) with r = (r1 , r2 , r3 , r4 ) ∈ (0, ∞)4 . Applying (6)
to f (x + y) = det xI4 + yI4 + diag(r1 , r2 , r3 , r4 ) gives
P

e 3 (f )(x) = h4 (x+r1 , x+r2 , x+r3 , x+r4 ) =
H

4
X

7
hj (r) x4−j = ce0 x4 + ce1 x3 + ce2 x2 + ce3 x+ ce4 ,
4−j
!

j=0

with exact positive coefficients
ce0 = 35,

ce1 = 35 h1 (r),

ce2 = 21 h2 (r),

ce3 = 7 h3 (r),

ce4 = h4 (r).

(23)

Direct expansion of the Hurwitz minors ∆2 = ce1 ce2 − ce0 ce3 and ∆3 = ce3 ∆2 − ce21 ce4 in the
monomial symmetric basis mλ (r) (independently verified in Q[r1 , r2 , r3 , r4 ] in Check 6d of
verify_zero_float.py) gives:
∆2 = 245 3h1 h2 − h3 = 245 2m(3) + 5m(2,1) + 8m(1,1,1) ,


(24)


∆3 = 245 21h1 h2 h3 − 7h23 − 5h21 h4

= 245 9m(6) + 34m(5,1) + 64m(4,2) + 105m(4,1,1) + 78m(3,3)
+ 170m(3,2,1) + 278m(3,1,1,1) + 221m(2,2,2) + 364m(2,2,1,1) .

(25)


Every coefficient in (23), (24), and (25) is a strictly positive integer, so ce0 , . . . , ce4 , ∆2 , ∆3 > 0 on
e 3 (f ) is strictly Hurwitz for every quartic f ∈ P + . Comparing with
(0, ∞)4 . By Lemma 2.1(a), H
1
Theorem 1.2(iv) at (s, d) = (0, 3) (where G0,3 fails at degree 4) demonstrates a sharp separation
between general bivariate polynomials in P2+ and univariate translates f (x + y).

5.2

The Truncated-Binomial Master Identity and Universal Refutation for
d≥6
(p+q)

Proof of Theorem 1.4(ii). Let d ≥ 1 and qd (x) := xd+1 +xd . Reversing the rows of qd
(x)/(p+

d+1
(
)
q)!
multiplies the determinant by (−1) 2 and produces the (d + 1) × (d + 1) lower0≤p,q≤d

(d+1)

Hessenberg Toeplitz matrix (ebp−q+1 )0≤p,q≤d , where eb0 = qd
(x)/(d + 1)! = 1 and, for 1 ≤ k ≤
d + 1,
!
!
(d+1−k)
q
(x)
d
+
1
d
e
bk = d
=
xk +
xk−1 .
(d + 1 − k)!
k
k−1
The alternating generating polynomial of (ebk )0≤k≤d+1 is
d+1
X

d+1
X
(−1)kebk tk =
k=0
k=0

d
X
d+1
d
(−xt)k − t
(−xt)j
k
j
j=0

!

!

= (1 − xt)d+1 − t(1 − xt)d = 1 − (1 + x)t (1 − xt)d .


d+1
e d (qd )(x) = (−1)( 2 ) D
e d+1 (x), where
By Lemma 2.5, H

∞
X
m=0



e m (x)t
D

m



∞
X
d−1+ℓ ℓ ℓ
1
j j


=
(1 + x) t
xt .
=
d
d−1
1 − (1 + x)t (1 − xt)
j=0
ℓ=0

15

∞
X

!

!


Extracting [td+1 ] gives
e d+1 (x) =
D

d+1
X
ℓ=0

d−1+ℓ ℓ
x (1 + x)d+1−ℓ .
d−1
!

For each 0 ≤ k ≤ d + 1, expanding (1 + x)d+1−ℓ and collecting the coefficient of xk gives
e d+1 (x) =
[x ] D
k

k
X
d−1+ℓ
ℓ=0

d−1

!

d+1−ℓ
k−ℓ

!

=

k
X
d−1+ℓ
ℓ=0

!

d−1

d+1−ℓ
.
d+1−k
!

Substituting r = d − 1 + ℓ, a = d − 1, b = d + 1 − k ≥ 0, and N = 2d transforms this into the
dual Chu-Vandermonde sum
N
−b
X
r=a

!

r
a

N −r
b

!

=

N +1
a+b+1

!

=

2d + 1
2d + 1 − k

!

2d + 1
,
k
!

=

which counts (a + b + 1)-element subsets of {0, 1, . . . , 2d} according to their (a + 1)-st smallest
element r. This proves (10).
P
2d+1 
d+1−j in descending powers, where c =
Now write Td (x) = d+1
j
j=0 cj x
d+1−j . Letting
κd := 2d+1
d+1 , Pascal symmetry gives c0 /κd = c1 /κd = 1, and for 2 ≤ j ≤ 7,


cj
d(d − 1) · · · (d − j + 2)
=
.
κd
(d + 2)(d + 3) · · · (d + j)
Multiplying by the positive integer scale S7 (d) := 7r=2 (d + r) yields integer polynomials
cb0 (d), . . . , cb7 (d) in d. Exact expansion of ∆4 (cb0 , . . . , cb7 ) (formalized over Z in Lean 4, Theorem
truncated_binom_delta4_identity) gives
Q

∆4 (cb0 , . . . , cb7 ) = −128 d2 (d − 2)(d − 1)(d + 1)(2d + 3) d3 + 3d2 − 31d − 96


× (d + 2)(d + 3)(d + 4)2 (d + 5)2 (d + 6)3 (d + 7)3 .
Dividing by S7 (d)4 produces (11). (The third minor is ∆3 (Td )/κ3d = −4d(d − 1)(d + 1)(d2 −
4d − 24)/[(d + 2)2 (d + 3)2 (d + 4)(d + 5)], which becomes negative only at d ≥ 8, whereas ∆4 (Td )
captures d = 6 and d = 7 as well.) Writing
d3 + 3d2 − 31d − 96 = (d − 6)(d2 + 9d + 23) + 42
shows that the cubic factor is at least 42 > 0 for every d ≥ 6, while at d = 5 it equals −51 < 0.
Indeed, both boundary polynomials T4 and T5 are strictly Hurwitz: direct exact evaluation of
their complete sequences of leading principal Hurwitz minors yields
∆1 (T4 ), . . . , ∆5 (T4 ) = (126, 6048, 90720, 435456, 435456) > 0,


∆1 (T5 ), . . . , ∆6 (T5 ) = (462, 76230, 3186414, 37063026, 170724708, 170724708) > 0,


so T4 , T5 are strictly Hurwitz by Lemma 2.1(a), whereas ∆4 (Td ) < 0 for every d ≥ 6.
d+1
e d (qd,ε )(x)
As in Theorem 1.1(iii), for qd,ε (x) = (x+ε)d (x+1) ∈ P1+ the polynomial (−1)( 2 ) H
has degree d+1 with constant positive leading coefficient κd and remaining coefficients polynomial
e d (qd,ε ) ∈ H1 by
in ε. Continuity in ε gives ∆4 < 0 for all sufficiently small ε > 0, refuting H
e min (d) = d + 1. Explicit strict P1+ witnesses with
Lemma 2.1(b) at the sharp minimal degree n
exact ∆4 < 0 include (100x + 1)6 (x + 1) (d = 6) and (50x + 1)7 (x + 1) (d = 7).

16


5.3

Explicit Refutations at d = 5 and d = 4

Proof of Theorem 1.4(iii). At d = 5, take f (x) = (50x + 1)5 (x + 1)2 ∈ P1+ (degree 7). Then
e 5 (f ) has degree 12 and positive leading coefficient, and exact Bareiss evaluation (Check 4 of
−H
e 5 (f )) < 0, refuting H
e 5 (f ) ∈ H1 by Lemma 2.1(b).
verify_zero_float.py) certifies ∆11 (−H
+
e 4 (f ) has degree
At d = 4, take f (x) = (400x + 1)4 (x + 1)5 ∈ P1 (degree 9). Then H
e 4 (f )) < 0,
25 and positive leading coefficient, and exact Bareiss evaluation certifies ∆24 (H
e 4 (f ) ∈ H1 . Degree extension to all n ≥ 7 (d = 5) and n ≥ 9 (d = 4) follows from
refuting H
Lemma 2.3(a).

6

Verification Architecture and Open Boundary Problems

6.1

Four-Layer Independent Verification

All computational and formal artifacts accompanying this paper are publicly archived under
the MIT license at https://github.com/lluiseriksson/fisk-2008-hankel-stability with
GitHub Actions continuous integration across four independent layers:
(a) Zero-float exact rational arithmetic (verify/verify_zero_float.py). Enforces an
automated Python AST self-audit AST=(0, 0, 0) (zero float/complex calls, zero floatingpoint literals, zero floating-point library imports). Every determinant and Hurwitz minor
is computed via exact fraction-free Bareiss elimination over Z and Q. Checks 1 through 6
verify both master identities for d = 1, . . . , 7, the formal 4 × 4 determinant closed form (5)
(m = 0, . . . , 12) and (11) (d = 4, . . . , 12), every strict P1+ and P2+ Hurwitz-minor refutation
(digests of the four large integer certificates are recorded in Table 3), the exact complete
Hurwitz sequences of T4 and T5 , the cyclotomic margin 5 > (11/5)2 , the h3 identity, and
the universal symbolic multivariate expansions (16) through (19) and (23) through (25)
over Q[r1 , r2 , r3 , r4 ].
(b) High-precision numerical root corroboration (verify/hp_check.py). Every mathematical refutation in this paper is already rigorously certified by an exact rational Hurwitz
minor ∆k < 0 or an exact analytic proof. As independent numerical corroboration,
hp_check.py computes all distinct roots of the exact squarefree parts of all 12 refutation
witnesses and 5 stable boundary controls at 60-digit working precision in mpmath, verifying

P
m−j is at
that for every candidate root z the relative residual |P (z)|/ max 1, m
j=0 |cj | |z|
most 4.8 × 10−62 against both the monic squarefree part and the full monic polynomial
(Table 2).
(c) Adversarial test suite (tests/test_fisk_hankel.py). Runs under pytest -W error,
validating the AST gate, all zero-float checks, the 60-digit corroboration suite, and sharp
negative controls (∆4 (4! E4 ) = +4608 > 0, ∆4 (T5 ) > 0, G0,2 stability vs. G0,3 instability on
matching factors, and d = 1 strict Hurwitz stability).
(d) Pure-Init Lean 4.36.0 formalization (lean/FiskHankel/Basic.lean). Formalizes 20
discrete algebraic and sign core theorems using only Lean’s standard Init library (no
external dependencies, compiled with -DwarningAsError=true), discharging polynomial
identities via a self-contained constructive univariate/multivariate integer polynomial
normalizer (Poly1/MPoly) proved sound by structural induction and checked by decide.
The formalized suite covers the quadrant sign lemmas for d = 1 (Fisk Q8 and bivariate Q9 for
all s ≥ 0), the closed-form exponential ∆3 and ∆4 identities and universal ∆4 < 0 for all m ≥
5, the cleared-denominator truncated-binomial ∆3 and ∆4 identities and universal ∆4 < 0 for
all d ≥ 6, the universal h3 quadrant identity (7) and strict positivity for arbitrary nonempty
tuples in Q1 , the cyclotomic bound, the exact bivariate (0, 3) quartic ∆3 < 0, the cubic H2
17


Table 2: Exact Hurwitz-minor certifications and 60-digit numerical root corroboration for 12
refutation witnesses and 5 stable boundary controls. Here “Full deg” is the degree of the full
Hankel determinant polynomial; numerical roots are computed on the exact squarefree part and
verified against both squarefree and full polynomials (all relative residuals ≤ 4.8 × 10−62 ).
Regime

Witness polynomial f

Full deg RHP

Q8, d = 2
Q8, d = 3
Q8, d = 4
Q8, d = 5
Q8, d = 6

(1000x + 1)2 (x + 1)5
(50x + 1)3 (x + 1)2
(100x + 1)4 (x + 1)
(50x + 1)5 (x + 1)
(50x + 1)6 (x + 1)

15
8
5
6
7

2
2
2
2
2

Q9, (0, 3)
Q9, (1, 3)
Q9, (0, 4)

(x + 10y + 100)(x + y + 1)(x + 100y + 1)2
(x + 10y + 100)(x + y + 1)(x + 100y + 1)3
(x + 10y + 100)(x + y + 1)(x + 100y + 1)3

4
4
5

2 +1.13946479 ∆3 < 0 (refuted, nmin = 4)
2 +1.11816169 ∆3 < 0 (refuted, nmin = 5)
2 +3.29782181 ∆3 < 0 (refuted, nmin = 5)

Q9R, d = 4
Q9R, d = 5
Q9R, d = 6
Q9R, d = 7

(400x + 1)4 (x + 1)5
(50x + 1)5 (x + 1)2
(100x + 1)6 (x + 1)
(50x + 1)7 (x + 1)

25
12
7
8

2
2
2
2

+0.00055395
+0.00032842
+0.02557893
+0.06416318

∆24 < 0 (refuted)
∆11 < 0 (refuted)
∆4 < 0 (refuted, e
nmin = 7)
∆4 < 0 (refuted, e
nmin = 8)

Control
Control
Control
Control
Control

H2 ((1000x + 1)2 (x + 1))
H3 ((50x + 1)3 (x + 1))
e3 ((50x + 1)3 (x + 1))
H
G0,2 ((x + 10y + 100)(x
 k + y + 1)(x + 100y + 1))
P6
11
T5 (x) =
x
k=0 k

3
4
4
3
6

0
0
0
0
0

−0.23475407
−0.08628616
−0.20406368
−1.99918586
−0.02346149

Stable (Prop. 3.1)
Stable (Prop. 3.1)
Stable (Thm. 1.4(i))
Stable (Thm. 1.2(iii))
Stable (∆4 > 0)

max Re Exact certificate / status
+0.00082218
+0.01216482
+0.03748167
+0.11125656
+0.17692203

∆14 < 0 (refuted)
∆7 < 0 (refuted, nmin = 5)
∆4 < 0 (refuted, nmin = 5)
∆4 < 0 (refuted, nmin = 6)
∆4 < 0 (refuted, nmin = 7)

Table 3: Digests of the four large exact integer Hurwitz-minor refutation certificates produced
by fraction-free Bareiss elimination in verify/verify_zero_float.py (each integer is strictly
negative).
Certificate


2

∆7 H3 ((50x + 1)3 (x + 1) )

∆14 −H2 ((1000x + 1)2 (x + 1)5 )

e5 ((50x + 1)5 (x + 1)2 )
∆11 −H

e4 ((400x + 1)4 (x + 1)5 )
∆24 H

Sign

Digits

Leading 12 digits

SHA-256 prefix

−
−
−
−

175
304
600
1427

737789041975
763960856886
979702284319
309912453185

2fced72b3cf5a671
eb8bc2e96ab4543f
5a35354d00f3664a
c6cb4b4ec75e10df

∆2 > 0, and the quartic H3 SOS positivity (19). Every formalized theorem is audited via
AuditAxioms.lean: zero sorry, zero admit, zero native_decide, zero Classical.choice,
and all axiom dependencies lie strictly inside {propext, Quot.sound}. Classical complexanalytic theorems used in the manuscript (Routh-Hurwitz, Helton-Vinnikov, Gauss-Lucas,
and Hurwitz’s theorem) and the symbolic quartic ∆2 , ∆3 expansions (17), (18), (24), (25)
(verified in exact Python Check 6d) are not formalized in Lean.

6.2

Sharply Isolated Open Boundary Problems

e d on P + ) and Theorem 1.2(i) (for Gs,d on strict P + of degree
By Lemma 2.2 (for Hd and H
2
1,≥d
n ≥ d + s + 1), the Hankel determinants never vanish identically in the non-degenerate regime,
so Lemma 2.3 applies to every counterexample and ensures that the set of unstable degrees for
each operator and order d is an upper interval {n ≥ nmin } (possibly empty). Our results narrow
what remains open across Fisk’s Questions 8 and 9 (and the remark following Question 9) to
four cleanly delimited boundary regimes:

Open Problem 1 (Bivariate Gs,2 beyond minimal degree). By Theorem 1.2(i) and (iii),
Gs,2 (f ) ∈ H1 holds at minimal degree n = s + 3 for all s ≥ 0, and for general n ≥ s +
4 it is equivalent to the non-vanishing of the three-column rectangular Schur polynomial
s(3)s+2 (u1 , . . . , un ) on Qn4 . Does s(3)s+2 vanish on Qn4 for some s ≥ 0 and n ≥ s + 4?
18


e 2 and H
e 3 beyond minimal degree). Theorem 1.4
Open Problem 2 (Normalized univariate H
e 2 (n = 3) and H
e 3 (n = 4) and refutes H
e d for every d ≥ 4.
proves minimal-degree stability for H
+
+
e
e
Does H2 (P1,≥2 ) ⊆ H1 hold for all n ≥ 4, and does H3 (P1,≥3 ) ⊆ H1 hold for all n ≥ 5?

Open Problem 3 (Exact minimal refutation degree nmin (2) for H2 ). Theorem 1.1 establishes
nmin (d) = d + 1 for all d ≥ 4, nmin (3) = 5, and 4 ≤ nmin (2) ≤ 7. Determine the exact minimal
degree nmin (2) ∈ {4, 5, 6, 7} at which H2 (f ) ∈
/ H1 first occurs for f ∈ P1+ .
e 4 and H
e 5 ).
e min (4) and n
e min (5) for H
Open Problem 4 (Exact minimal refutation degrees n
e min (d) = d + 1 for all d ≥ 6. For d ∈ {4, 5}, the trivial non-degeneracy
Theorem 1.4 establishes n
lower bound d + 1 and the explicit witnesses of Theorem 1.4(iii) constrain the minimal refutation
e min (4) ∈ {5, 6, 7, 8, 9} and n
e min (5) ∈ {6, 7}. Moreover, because T4 and T5 are strictly
degrees to n
Hurwitz and strict Hurwitz stability is an open condition, the one-cluster family (x + ε)d (x + 1)
e d for all sufficiently small ε > 0 when d ∈ {4, 5}, so any refutation
produces strictly Hurwitz H
at minimal degree d + 1 (if one exists) requires a genuinely different root geometry. Determine
e min (4) and n
e min (5).
the exact values of n

References
[1] J. Borcea and P. Brändén, Applications of stable polynomials to mixed determinants:
Johnson’s conjectures, unimodality, and symmetrized Fischer products, Duke Mathematical
Journal 143 (2008), 205-223.
[2] T. Craven and G. Csordas, Jensen polynomials and the Turán and Laguerre inequalities,
Pacific Journal of Mathematics 136 (1989), 241-260.
[3] S. Fisk, Questions about determinants and polynomials, arXiv:0808.1850 (2008).
[4] F. R. Gantmacher, The Theory of Matrices, Vol. 2, Chelsea Publishing Co., New York,
1959.
[5] E. Hairer and G. Wanner, Solving Ordinary Differential Equations II: Stiff and DifferentialAlgebraic Problems, 2nd ed., Springer Series in Computational Mathematics, Vol. 14,
Springer-Verlag, Berlin, 1996.
[6] J. W. Helton and V. Vinnikov, Linear matrix inequality representation of sets, Communications on Pure and Applied Mathematics 60 (2007), 654-674.
[7] S. Karlin, Total Positivity, Vol. 1, Stanford University Press, Stanford, CA, 1968.
[8] A. S. Lewis, P. A. Parrilo, and M. V. Ramana, The Lax conjecture is true, Proceedings of
the American Mathematical Society 133 (2005), 2495-2499.
[9] I. G. Macdonald, Symmetric Functions and Hall Polynomials, 2nd ed., Oxford University
Press, Oxford, 1995.
[10] M. Marden, Geometry of Polynomials, 2nd ed., Mathematical Surveys, No. 3, American
Mathematical Society, Providence, RI, 1966.
[11] R. P. Stanley, Enumerative Combinatorics, Vol. 2, Cambridge University Press, Cambridge,
1999.
[12] G. Szegő, Über eine Eigenschaft der Exponentialreihe, Sitzungsberichte der Berliner Mathematischen Gesellschaft 23 (1924), 50-64.

19
