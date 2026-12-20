# Complete Classification of Shifted Turan Operators on the Laguerre-Polya Class and the Sporadic Island at r = 8

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-79AAPBKWK38G39VG/](https://airr.science/papers/ARR-2026-79AAPBKWK38G39VG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-79AAPBKWK38G39VG/ARR-2026-79AAPBKWK38G39VG-v1.pdf](https://airr.science/papers/ARR-2026-79AAPBKWK38G39VG/ARR-2026-79AAPBKWK38G39VG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-79AAPBKWK38G39VG` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem89
- **AIRR-RATING-1.4 Screening:** 7.75/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202679aapbkwk38g39vg.v1](https://n2t.net/ark:/77985/a1arr202679aapbkwk38g39vg.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Classification of Shifted Turan Operators on the Laguerre-Polya Class and the Sporadic Island at r = 8. AIRR.SCIENCE, ARR-2026-79AAPBKWK38G39VG (v1). https://airr.science/papers/ARR-2026-79AAPBKWK38G39VG/

```bibtex
@article{arr_2026_79aapbkwk38g39vg,
  author  = {Lluis Eriksson},
  title   = {{Complete Classification of Shifted Turan Operators on the Laguerre-Polya Class and the Sporadic Island at r = 8}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-79AAPBKWK38G39VG (v1)},
  url     = {https://airr.science/papers/ARR-2026-79AAPBKWK38G39VG/},
}
```

## Abstract

For each integer r 0, define the even-shifted and odd-shifted quadratic Tur\'an operators S_r and S_r on real power series f(z) = _k=0^ a_k z^k (with a_k = 0 for k < 0) by \[ S_r[f](z):= _k=0^ (a_k^2 - a_k-r a_k+r) z^k, S_r[f](z):= _k=0^ (a_k a_k+1 - a_k-r a_k+1+r) z^k. \] Let denote the Laguerre-P\'olya class of real entire functions with nonnegative Taylor coefficients and only real nonpositive zeros, and let =. Motivated by infinite log-concavity and nonlinear P\'olya-Schur theory, Fisk (2008, Question~2) asked whether S_r[ ] \0\ holds for all r 0. Br\"and\'en (2011) characterized both preservation properties via the single test function e^z, proved affirmative answers for r \0,1,2,3\, and conjectured that S_r[e^z] \0\ holds for all r 0. Yoshida (2013) extended both affirmative results to r = 4, disproved r = 6 for both S_6 and S_6, and posed the complete classification of all r with S_r[ ] \0\ (and the analogous question for S_r) as an open problem. We give the complete classification for every integer r 0: align* S_r[ ] \0\ & S_r[ ] \0\ r \0, 1, 2, 3, 4, 5, 8\, \\ S_r[ ] \0\ & S_r[ ] \0\ r \0, 1, 2, 3, 4\, align* equivalently S_r[e^z] \0\ r \0,1,2,3,4,5,8\ and S_r[e^z] \0\ r \0,1,2,3,4\. In particular, the preserving set for S_r is strictly non-monotone: r = 5 preserves, both r = 6 and r = 7 fail, an isolated sporadic island reappears at r = 8, and every r 9 fails; moreover, every zero of S_r[e^z] (r \1,2,3,4,5,8\) and of S_r[e^z] (r \1,2,3,4\) is real, strictly negative, and simple. Our proof is completely self-contained on the Bessel side: it combines exact identities S_r[e^-w^2/4] = J_0(w) - (-1)^r J_2r(w) and S_r[e^-w^2/4] = 2w(J_1(w) - (-1)^r J_2r+1(w)), even and odd two-step Bessel telescoping identities paired with a self-contained horizontal-ray Volterra bound and Rouch\'e zero exhaustion covering all positive cases (r \1,2,3,4,5,8\ for S_r and r \1

## Full Text

AIRR.SCIENCE · ARR-2026-79AAPBKWK38G39VG v1 [Mathematics] 19 Dec 2026

Complete Classification of Shifted Turán Operators on the
Laguerre-Pólya Class and the Sporadic Island at r = 8
Lluis Eriksson
December 2026
Abstract
For each integer r ≥ 0, define thePeven-shifted and odd-shifted quadratic Turán operators Sr
∞
and Ser on real power series f (z) = k=0 ak z k (with ak = 0 for k < 0) by
Sr [f ](z) :=

∞
X

Ser [f ](z) :=


a2k − ak−r ak+r z k ,

k=0

∞
X


ak ak+1 − ak−r ak+1+r z k .

k=0

Let L-P denote the Laguerre-Pólya class of real entire functions with nonnegative Taylor
coefficients and only real nonpositive zeros, and let P1+ = R[z] ∩ L-P + . Motivated by infinite
log-concavity and nonlinear Pólya-Schur theory, Fisk (2008, Question 2) asked whether Sr [P1+ ] ⊆
P1+ ∪ {0} holds for all r ≥ 0. Brändén (2011) characterized both preservation properties via
the single test function ez , proved affirmative answers for r ∈ {0, 1, 2, 3}, and conjectured that
Ser [ez ] ∈ L-P + ∪ {0} holds for all r ≥ 0. Yoshida (2013) extended both affirmative results to
r = 4, disproved r = 6 for both S6 and Se6 , and posed the complete classification of all r ∈ N
with Sr [L-P + ] ⊆ L-P + ∪ {0} (and the analogous question for Ser ) as an open problem.
We give the complete classification for every integer r ≥ 0:
+

Sr [L-P + ] ⊆ L-P + ∪ {0} ⇐⇒ Sr [P1+ ] ⊆ P1+ ∪ {0} ⇐⇒ r ∈ {0, 1, 2, 3, 4, 5, 8},
Ser [L-P + ] ⊆ L-P + ∪ {0} ⇐⇒ Ser [P + ] ⊆ P + ∪ {0} ⇐⇒ r ∈ {0, 1, 2, 3, 4},
1

1

equivalently Sr [ez ] ∈ L-P + ∪ {0} ⇐⇒ r ∈ {0, 1, 2, 3, 4, 5, 8} and Ser [ez ] ∈ L-P + ∪ {0} ⇐⇒
r ∈ {0, 1, 2, 3, 4}. In particular, the preserving set for Sr is strictly non-monotone: r = 5
preserves L-P + , both r = 6 and r = 7 fail, an isolated sporadic island reappears at r = 8,
and every r ≥ 9 fails; moreover, every zero of Sr [ez ] (r ∈ {1, 2, 3, 4, 5, 8}) and of Ser [ez ]
(r ∈ {1, 2, 3, 4}) is real, strictly negative, and simple. Our proof is completely self-contained on
2
2
the Bessel side: it combines exact identities Sr [e−w /4 ] = J0 (w) − (−1)r J2r (w) and Ser [e−w /4 ] =
2
r
w (J1 (w) − (−1) J2r+1 (w)), even and odd two-step Bessel telescoping identities paired with a
self-contained horizontal-ray Volterra bound and Rouché zero exhaustion covering all positive
cases (r ∈ {1, 2, 3, 4, 5, 8} for Sr and r ∈ {1, 2, 3, 4} for Ser ), an elementary turning-point ODE
bootstrap proving Laguerre L1 violations uniformly for all r ≥ 160, and certified 200-digit
interval-arithmetic (Arb) witnesses for all intermediate indices r ≤ 159. We also exhibit concrete
finite-degree binomial counterexamples S6 [(1 + z)400 ] ∈
/ P1+ and Se5 [(1 + z)2000 ] ∈
/ P1+ certified
purely in exact integer/rational arithmetic over Q, together with a Lean 4.36.0 (Init-only)
formalization of the algebraic identities, rational threshold brackets, and abstract zero-exhaustion
counting step.

1

Introduction and Main Results

k
A real entire function φ(z) = ∞
k=0 ak z belongs to the Laguerre-Pólya class L-P if it is the uniform
limit on compact subsets of C of real polynomials having only real zeros. The subclass L-P + ⊂ L-P
consists of those nonzero functions φ ∈ L-P with nonnegative Taylor coefficients; equivalently, by
the classical Hadamard factorization theorem (Levin [7, Ch. VIII]), φ ∈ L-P + ∪ {0} if and only if

P

φ(z) = c z m eaz

(1 + ρj z),

Y
j

1

(1)


where c, a, ρj ≥ 0, m ∈ Z≥0 , and j ρj < ∞. We write P1+ := R[z] ∩ L-P + for the set of nonzero
real polynomials with nonnegative coefficients and only real nonpositive zeros.
Understanding which operators preserve real-rootedness and the Laguerre-Pólya class is a
foundational theme stretching from the Pólya-Schur characterization of multiplier sequences [9] and
the Craven-Csordas theory of iterated Turán inequalities [4, 5] to the Borcea-Brändén complete
classification of linear stability preservers [1] (see also Wagner [11]). While the linear theory is now
completely understood, nonlinear determinantal operators on coefficient sequences remain far more
subtle. A central motivating problem in combinatorics and analysis was the conjecture of Boros and
Moll [2] and of Stanley [10] (investigated systematically by McNamara and Sagan [8] and Fisk [6])
P
+
k
on infinite log-concavity: if f (z) = ∞
k=0 ak z ∈ P1 , does the nonlinear quadratic Turán operator
P

S1 [f ](z) :=

∞
X

a2k − ak−1 ak+1 z k


k=0

map P1+ into P1+ (so that iterating S1 preserves log-concavity to all orders)? More generally, for
each integer r ≥ 0 (with the convention aj = 0 for j < 0), Fisk [6, Question 1 and Question 2]
introduced the r-shifted quadratic Turán operator
Sr

"∞
X

#

ak z

k

(z) :=

k=0

∞
X

a2k − ak−r ak+r z k ,


k=0

and asked whether Sr [P1+ ] ⊆ P1+ ∪ {0} holds for every r ≥ 0.

In his landmark resolution of the r = 1 infinite log-concavity conjecture, Brändén [3, Theorems 4.1, 4.2 and Section 5] introduced the odd-shifted companion
Ser

"∞
X
k=0

#

ak z k (z) :=

∞
X

ak ak+1 − ak−r ak+1+r z k ,


k=0

and established Pólya-Schur type characterizations reducing preservation on P1+ and L-P + to the
single test function ez (restated verbatim as Theorem 2.1 below): for every r ∈ Z≥0 ,
Sr [P1+ ] ⊆ P1+ ∪ {0} ⇐⇒ Sr [L-P + ] ⊆ L-P + ∪ {0} ⇐⇒ Sr [ez ] ∈ L-P + ∪ {0},

(2)

Ser [P + ] ⊆ P + ∪ {0} ⇐⇒ Ser [L-P + ] ⊆ L-P + ∪ {0} ⇐⇒ Ser [ez ] ∈ L-P + ∪ {0}.

(3)

1

1

Using multiplier sequences, Brändén verified both inclusions for r ∈ {0, 1, 2, 3} and conjectured
in [3, Section 5] that Ser [ez ] ∈ L-P + ∪ {0} holds for all r ∈ Z≥0 . Subsequently, Yoshida [13]
extended the multiplier-sequence method to prove S4 [ez ] ∈ L-P + and Se4 [ez ] ∈ L-P + , while
disproving both S6 [ez ] ∈ L-P + and Se6 [ez ] ∈ L-P + via violations of the first Laguerre inequality
L1 (φ)(x) = φ′ (x)2 − φ(x)φ′′ (x) ≥ 0 at x0 = −43 and x0 = −56, respectively. Yoshida left open the
complete determination of the preserving index sets [13, Open Problem 3]: find all r ∈ N such that
Sr [L-P + ] ⊆ L-P + ∪ {0} (and the analogous set for Ser ). To the best of our knowledge, based on a
search of the subsequent literature on real-rootedness preservers, Turán inequalities, and Bessel
zero distributions (2013 through 2026), neither Yoshida’s classification problem nor the status of
r = 5, r = 7, r = 8, or general r ≥ 9 for Sr and r = 5 or r ≥ 7 for Ser had previously been resolved.
The purpose of this paper is to completely resolve both classification problems for all integers
r ≥ 0. Beyond settling the open problems of Fisk, Brändén, and Yoshida, our classification uncovers
a striking structural phenomenon in nonlinear Pólya-Schur theory: whereas the odd-shifted family
Ser exhibits a sharp monotone cutoff at r = 4, the even-shifted family Sr is strictly non-monotone
and possesses an isolated sporadic island at r = 8. This refutes any naive expectation that
higher-shift Turán preservation sets form an initial interval {0, 1, . . . , rmax }, and connects nonlinear
stability preservers directly to classical questions on real-rootedness of linear combinations of Bessel
functions [12, 5].
Theorem 1.1 (Complete classification for Sr ). For every integer r ≥ 0, the following conditions
are equivalent:
2


(i) Sr [L-P + ] ⊆ L-P + ∪ {0};
(ii) Sr [P1+ ] ⊆ P1+ ∪ {0};
(iii) Sr [ez ] ∈ L-P + ∪ {0};
(iv) r ∈ {0, 1, 2, 3, 4, 5, 8}.
Moreover, S0 ≡ 0, while for every r ∈ {1, 2, 3, 4, 5, 8} all zeros of the entire function Sr [ez ] are real,
strictly negative, and simple.
Theorem 1.2 (Complete classification for Ser ). For every integer r ≥ 0, the following conditions
are equivalent:
(i) Ser [L-P + ] ⊆ L-P + ∪ {0};
(ii) Ser [P1+ ] ⊆ P1+ ∪ {0};
(iii) Ser [ez ] ∈ L-P + ∪ {0};
(iv) r ∈ {0, 1, 2, 3, 4}.
Moreover, Se0 ≡ 0, for every r ∈ {1, 2, 3, 4} all zeros of the entire function Ser [ez ] are real, strictly
negative, and simple, and for every integer r ≥ 5 one has Ser [ez ] ∈
/ L-P + , disproving Brändén’s
conjecture [3, Section 5] at the smallest previously open index r = 5 and for all larger r.
Passing from ez to (1 + z/N )N also yields explicit finite-degree polynomial counterexamples in

P1+ certified purely in exact integer/rational arithmetic:

Proposition 1.3 (Explicit finite-degree polynomial counterexamples). For the binomial polynomials
(1 + z)N ∈ P1+ :
(i) S6 [(1 + z)400 ] ∈
/ P1+ , certified by exact rational evaluation over Q:
L1 S6 [(1 + z)400 ]


−

42
160000


<0


≈ −889050.9761 .

(ii) Se5 [(1 + z)2000 ] ∈
/ P1+ , certified by exact rational evaluation over Q:

2000 
e
L1 S5 [(1 + z)
] −

33
4000000


<0

≈ −1.924485410e + 13 .


Remark 1.4 (Heuristic spectral-interference mechanism behind the r = 8 island). Under the
substitution z = −w2 /4, Lemma 2.3 transforms Sr [ez ] and Ser [ez ] into exact Bessel differences:

2
J1 (w)−(−1)r J2r+1 (w) .
w
(4)
Heuristically, for w > 2r, both J0 (w) and (−1)r J2r (w) oscillate with the same asymptotic phase as
w
p → ∞, while in Debye’s approximation J2r (w) trails J0 (w) by a decreasing phase lag ∆Φ(w) :=
w2 − (2r)2 − w + 2r arcsin(2r/w) whose maximum at the turning point w = 2r is ∆Φ(2r) =
2r( π2 − 1) ≈ 1.1416 r. For r ≤ 5, one has ∆Φ(2r) < 2π, so no beat node occurs. At r = 6 and r = 7,
the first beat node ∆Φ(w) = 2π falls near the Airy peak of J2r and forces zeros off the real axis. At
r = 8, the single beat node (w ≈ 21.52, close to the seventh zero j0,7 ≈ 21.21 of J0 ) aligns closely
with a zero of J0 , preserving all real sign changes with a small positive scaled Laguerre margin
(h8 (w) ≈ 1.82 × 10−4 near w ≈ 22.09). For r ≥ 9, destructive interference near a beat node or the
Θ(r−1/3 ) turning-point peak of J2r overwhelming the Θ(r−1/2 ) amplitude of J0 forces L1 < 0. The
rigorous proofs in Sections 3 through 5 do not rely on Debye’s heuristic approximation.
2

gr (w) := Sr [e−w /4 ] = J0 (w)−(−1)r J2r (w),

2

ger (w) := Ser [e−w /4 ] =

3


Structure of the paper. Section 2 recalls Brändén’s characterization verbatim, proves the
Bessel identities (4) and the genus-0 Hadamard equivalence, and derives the unified Laguerre-ODE
reduction. Section 3 establishes both even and odd two-step Bessel telescoping identities, a selfcontained horizontal-ray Volterra bound on Re w ≥ 0, and Rouché zero exhaustion on squares Γk
e , giving self-contained proofs of all positive cases (r ∈ {1, 2, 3, 4, 5, 8} for Sr and r ∈ {1, 2, 3, 4}
and Γ
k
for Ser ) including simplicity of all zeros. Section 4 proves from first principles (with zero external
handbook remainder constants) elementary O(ν −1 ) bounds for Jν (ν) and Jν′ (ν) via a 5-term AMGM monotonicity lemma, and deploys a concave first-exit ODE bootstrap on [ν, ν + 2π + 2/25]
proving Laguerre L1 < 0 uniformly for all integers ν ≥ 320 (hence all r ≥ 160 for both Sr and Ser ).
Section 5 completes Theorems 1.1 and 1.2 and Proposition 1.3 via certified 200-digit Arb witnesses
for r ≤ 159 and exact integer Horner evaluations over Q. Section 6 documents our five-layer
computational and formal verification suite, and Appendices A through D reproduce every analytic
constant, rational bracket, Rouché threshold, sign-alternation grid, Laguerre witness, and Lean 4
declaration verbatim.

2

Brändén’s Reduction, Bessel Identities, and Laguerre-ODE Identity

We first record the Pólya-Schur reduction established by Brändén [3].
Theorem 2.1 (Brändén [3], Theorems 4.1 and 4.2). Let r ∈ Z≥0 .
(a) The operator Sr maps P1+ into P1+ ∪ {0} if and only if Sr maps L-P + into L-P + ∪ {0}, which
holds if and only if Sr [ez ] ∈ L-P + ∪ {0}.
(b) The operator Ser maps P1+ into P1+ ∪ {0} if and only if Ser maps L-P + into L-P + ∪ {0}, which
holds if and only if Ser [ez ] ∈ L-P + ∪ {0}.
Remark 2.2. The implications (i) =⇒ (ii) =⇒ (iii) in Theorems 1.1 and 1.2 are elementary:
P1+ ⊂ L-P + gives (i) =⇒ (ii), and applying Sr or Ser to (1 + z/N )N ∈ P1+ yields real-rooted
polynomials converging uniformly on compact subsets of C to Sr [ez ] or Ser [ez ] as N → ∞, so
Hurwitz’s theorem gives (ii) =⇒ (iii). The deep converse (iii) =⇒ (i) is established by Brändén [3,
Theorems 4.1 and 4.2] via the Borcea-Brändén characterization of stability preservers [1] and
multiplier sequences [9]. Thus the equivalence (iii) ⇐⇒ (iv) in both Theorems 1.1 and 1.2 is
proved completely self-containedly in the present paper, while the equivalence with (i) and (ii) rests
on Theorem 2.1.
Lemma 2.3 (Bessel identities and order-1/2 Hadamard equivalence). Let r ≥ 1 be an integer.
(i) For every z ∈ C,
√
√
Sr [ez ] = I0 (2 z) − I2r (2 z),

Ser [ez ] =

√
√
I1 (2 z) − I2r+1 (2 z)
√
,
z

and consequently (4) holds for all w ∈ C, where gr and ger are even entire functions satisfying
gr (0) = ger (0) = 1.
(ii) Both Sr [ez ] and Ser [ez ] are real entire functions of order ρ = 1/2 (hence genus 0) with strictly
positive Taylor coefficients. Consequently, Sr [ez ] ∈ L-P + if and only if every zero of gr in C
is real, and Ser [ez ] ∈ L-P + if and only if every zero of ger in C is real. Moreover, simplicity of
all zeros of gr (resp. ger ) is equivalent to simplicity of all zeros of Sr [ez ] (resp. Ser [ez ]).
Proof. (i) Using Iν (ζ) =

(ζ/2)2m+ν
m=0 m!(m+ν)!

P∞

Sr [ez ] =

and setting k = m + r in the second sum,

∞
X
zk

∞
X
√
√
zk
= I0 (2 z) − I2r (2 z),
−
2
(k!)
(k − r)!(k + r)!
k=0
k=r

4


and similarly
Ser [ez ] =

√
√
∞
X
zk
zk
I1 (2 z) − I2r+1 (2 z)
√
−
=
.
k!(k + 1)! k=r (k − r)!(k + r + 1)!
z
k=0
∞
X

For every k ≥ r ≥ 1,
r
Y
(k!)2
k−j+1
k
=
≤
< 1,
(k − r)!(k + r)! j=1 k + j
k+1
r
Y
k−j+1
k
k!(k + 1)!
=
≤
< 1,
(k − r)!(k + r + 1)! j=1 k + j + 1
k+2

so every Taylor coefficient is strictly positive, with constant term 1. Setting z = −w2 /4 (so
√
2 z = iw and Iν (iw) = iν Jν (w)) yields (4) identically on C by analytic continuation.
(ii) From the bounds just proved, for every k ≥ r we have
1
1
,
≤ [z k ]Sr [ez ] ≤
k!(k + 1)!
(k!)2

2
1
≤ [z k ]Ser [ez ] ≤
.
k!(k + 2)!
k!(k + 1)!

log k
1
By Stirling’s formula, both entire functions have exact order ρ = lim supk→∞ −klog
|ck | = 2 (note
that the upper bound alone already forces ρ ≤ 1/2 < 1, hence genus 0). If every zero of gr is
real, then by evenness and gr (0) = 1, the zeros of gr occur in nonzero real pairs ±αm (αm > 0),
2 /4 < 0 with P α−2 < ∞. Since
so the zeros of Sr [ez ] are strictly negative real numbers −αm
m m
2 /4 is a
gr′ (w) = − w2 (Sr [ez ])′ (−w2 /4) and αm ̸= 0, a zero αm of gr is simple if and only if −αm
Q
z
z
2 ),
simple zero of Sr [e ]. By Hadamard’s factorization theorem for genus 0, Sr [e ] = m (1 + 4z/αm
which lies in L-P + by (1). Conversely, if Sr [ez ] ∈ L-P + , then by (1) and Sr [e0 ] = 1 every zero z0
2
satisfies z0 < 0, so every zero w0 of gr (w) = Sr [e−w /4 ] satisfies w02 = −4z0 > 0, hence w0 ∈ R. The
identical argument applies to Ser [ez ] and ger .

Lemma 2.4 (Laguerre inequality and exact Bessel-ODE reduction). Let φ ∈ L-P + . Then
L1 (φ)(x) := φ′ (x)2 − φ(x)φ′′ (x) ≥ 0 for all x ∈ R. Moreover, for any integer r ≥ 1, set s := (−1)r ,
and for ϵ ∈ {0, 1} set ν := 2r + ϵ and u(w) := Jϵ (w) − s Jν (w). Then for every w > 0, the scaled
Laguerre quantities

w2
w2
hr (w) :=
L1 Sr [ez ] −
4
4

!

4
2

e r (w) := w L1 Ser [ez ] − w
h
16
4

(ϵ = 0),

!

(ϵ = 1)

satisfy the unified identity


Hν,ϵ (w) := u′ (w) +

u(w)
w

2


+ 1−

1 + 3ϵ
ν2 − ϵ
2
u(w)
+
s
u(w) Jν (w),
w2
w2


(5)

e r (w). In particular, if Hν,ϵ (w0 ) < 0 for some w0 > 0,
where H2r,0 (w) = hr (w) and H2r+1,1 (w) = h
z
+
z
e
then Sr [e ] ∈
/ L-P (when ϵ = 0) or Sr [e ] ∈
/ L-P + (when ϵ = 1).

Proof. For φ ∈ L-P + of the form (1), differentiating log |φ(x)| twice away from the zeros of φ yields
ρ2j
φ′ (x)2 − φ(x)φ′′ (x)
d2
m X
=
−
log
|φ(x)|
=
+
≥ 0.
φ(x)2
dx2
x2
(1 + ρj x)2
j
Multiplying by φ(x)2 and extending by continuity across the zeros of φ gives L1 (φ)(x) ≥ 0 for all
x ∈ R.
Now set x = −w2 /4 for w > 0, so dw/dx = −2/w. For any C 2 function G(w) = f (−w2 /4), the
chain rule yields f ′ (x) = −(2/w)G′ (w) and f ′′ (x) = (4/w2 )G′′ (w) − (4/w3 )G′ (w), whence

w2 ′ 2
1
f (x) − f (x)f ′′ (x) = G′ (w)2 − G(w)G′′ (w) + G(w)G′ (w).
4
w

5

(6)


For ϵ = 0, G(w) = gr (w) = u(w) = J0 (w) − sJ2r (w). Using the Bessel differential equation
w2 Jµ′′ + wJµ′ = −(w2 − µ2 )Jµ for µ = 0 and µ = ν = 2r gives w2 u′′ + wu′ = −w2 u − sν 2 Jν .
Substituting −u′′ = u′ /w + u + s(ν 2 /w2 )Jν into (6) produces
2
ν2
u
hr (w) = (u ) + uu′ + u2 + s 2 uJν = u′ +
w
w
w


′ 2

2

1
ν2
+ 1 − 2 u2 + s 2 uJν .
w
w


For ϵ = 1, G(w) = ger (w) = (2/w)u(w) with u(w) = J1 (w) − sJν (w) (ν = 2r + 1). Substituting
G′ = w2 (u′ − u/w) and G′′ = w2 (u′′ − 2u′ /w + 2u/w2 ) into (6) yields
e r (w) =
h


2
w2 ′2
1
G − GG′′ + w1 GG′ = (u′ )2 − uu′′ + uu′ − 2 u2 .
4
w
w

From the Bessel equations for J1 and Jν , we have w2 u′′ + wu′ = −(w2 − 1)u − s(ν 2 − 1)Jν .
Substituting −u′′ = u′ /w + (1 − 1/w2 )u + s((ν 2 − 1)/w2 )Jν yields


4
2 ′
3
ν2 − 1
u 2
ν2 − 1
2
′
2
′ 2
e
+
1
−
uJ
=
u
+
u
+
s
uJν ,
hr (w) = (u ) + uu + 1 − 2 u + s
ν
2
2
2

w

w

w

w

w

w

establishing (5) in both cases.

3

Unified Positive Cases via Two-Step Telescoping and Rouché
Exhaustion

To prove Sr [ez ] ∈ L-P + for all r ∈ {1, 2, 3, 4, 5, 8} and Ser [ez ] ∈ L-P + for all r ∈ {1, 2, 3, 4} (together
with simplicity of all zeros) in a completely self-contained framework, we compare gr (w) with
2r2
e ref (w) := 4r(r+1) J2 (w).
er (w) with h
href
r (w) := w J1 (w) and g
r
w2
Lemma 3.1 (Even and odd two-step Bessel telescoping identities). For every integer r ≥ 1 and
every w ∈ C \ {0} (with empty sums interpreted as 0 when r = 1):
(i) (Even family)
gr (w) =

X
2 r−1
(−1)j (2j + 1) J2j+1 (w),
w j=0

X
2r2
8 r−1
J1 (w) = 2
(−1)m m(r2 − m2 ) J2m (w),
gr (w) −
w
w m=1

with weight sum

Pr−1

m=1 m(r

(7)
(8)

2 − m2 ) = 1 r 2 (r 2 − 1).
4

(ii) (Odd family)
ger (w) =
ger (w) −

r
8 X
(−1)m−1 m J2m (w),
w2 m=1

X

4r(r + 1)
8 r−1
j
J
(w)
=
(−1)
(2j
+
1)
r(r
+
1)
−
j(j
+
1)
J2j+1 (w),
2
w2
w3 j=1

with weight sum

j=1 (2j + 1) r(r + 1) − j(j + 1)

Pr−1


(9)
(10)

= 21 (r − 1)r(r + 1)(r + 2).

Proof. Recall the Bessel three-term recurrence Jn−1 (w) + Jn+1 (w) = 2n
w Jn (w) for n ≥ 1.
2(2j+1)
j
j
(i) Summing (−1) (J2j (w) + J2j+2 (w)) = w (−1) J2j+1 (w) over j = 0, . . . , r − 1 telescopes
P
2
to J0 (w) + (−1)r−1 J2r (w) = gr (w), proving (7). Since r−1
j=0 (2j + 1) = r , we have
gr (w) −

X

2r2
2 r−1
J1 (w) =
(2j + 1) (−1)j J2j+1 (w) − J1 (w) .
w
w j=1

6


Applying the recurrence a second time,
(−1)j J2j+1 (w) − J1 (w) =

j
X

j

(−1)m J2m−1 (w) + J2m+1 (w) =


m=1

4 X
(−1)m m J2m (w).
w m=1

(11)

Substituting (11) and interchanging the order of summation yields




r−1
X
X
X
2r2
8 r−1
8 r−1
gr (w) −
J1 (w) = 2
(−1)m m 
(−1)m m(r2 − m2 ) J2m (w),
(2j + 1) J2m (w) = 2
w
w m=1
w
m=1
j=m
2
2
2 2
proving (8). The identity 4 r−1
m=1 m(r − m ) = r (r − 1) is immediate.
P
(ii) Multiplying (11) at j = r by −2/w directly gives (9). Next, since rm=1 m = r(r+1)
2 , we
have
r

8 X
4r(r + 1)
J
(w)
=
m (−1)m−1 J2m (w) − J2 (w) .
ger (w) −
2
2
2
w
w m=2

P

For every m ≥ 2, the recurrence yields
(−1)m−1 J2m (w) − J2 (w) =

m−1
X

(−1)j J2j (w) + J2j+2 (w) =


j=1

X
2 m−1
(−1)j (2j + 1) J2j+1 (w).
w j=1

Substituting and interchanging sums using rm=j+1 m = 12 (r(r + 1) − j(j + 1)) produces (10).
P
2
2 2
Finally, 2 r−1
j=1 (2j + 1)(r(r + 1) − j(j + 1)) = 2r(r + 1)(r − 1) − r (r − 1) = (r − 1)r(r + 1)(r + 2)
Pr−1
(using 2 j=0 (2j + 1)j(j + 1) = r2 (r2 − 1)).
P

Lemma 3.2 (Self-contained horizontal-ray Volterra bound for Jν ). Let ν ∈ Z≥0 and define
2 −1/4|
|ν 2 −1/4|
κν (R) := π|ν 2R
and κR
.
ν (x) :=
x
(i) For every w ∈ C with Re w ≥ 0 and |w| > π2 |ν 2 − 1/4| (so κν (|w|) < 1), using the principal
branch of w1/2 ,
w

1/2

Jν (w) −

r

2
νπ π
cos w −
−
π
2
4


and consequently
w

1/2

Jν (w) ≤

r


r

≤

2
κν (|w|)
cosh(Im w)
,
π
1 − κν (|w|)

2 cosh(Im w)
.
π 1 − κν (|w|)

(12)

(13)

(ii) For every real x > |ν 2 − 1/4|,
√

x Jν (x) −

r

2
νπ π
cos x −
−
π
2
4


r


≤

2 |ν 2 − 1/4|
.
π x − |ν 2 − 1/4|

(14)

Proof. Set uν (w) := w1/2 Jν (w) on Re w > 0, where uν satisfies the reduced Bessel equation
2
uν (w). Fix w = x + iy with x > 0 and y ∈ R, and define dν (t) :=
u′′ν (w) + uν (w) = ν −1/4
w2
q

π
uν (t+iy)− π2 cos(t+iy− νπ
2 − 4 ) for t ≥ x. By Hankel’s leading asymptotic along the horizontal ray
Im ζ = y as Re ζ → +∞ (Watson [12, §7.21]), dν (t) → 0 and d′ν (t) → 0 as t → +∞, while |uν (t+iy)|
d
stays bounded for fixed y. Integrating dt
[sin(t − x)d′ν (t) − cos(t − x)dν (t)] = sin(t − x)(d′′ν (t) + dν (t))
over t ∈ [x, T ] and letting T → +∞ yields the exact Volterra integral equation


dν (x) = ν 2 −

1
4

Z ∞
0

sin τ
uν (w + τ ) dτ.
(w + τ )2

7

(15)


Because τ ≥ 0 is real, | sin τ | ≤ 1 and Im(w + τ ) = y isR constant along the ray. Write x = |w| cos θ
dτ
and |y| = |w| sin θ with θ ∈ [0, π/2). When y = 0, 0∞ (x+τ
= x1 . When y ̸= 0, substituting
)2
x + τ = |y| tan ϕ gives
Z ∞
dτ
θ
θ
π
=
=
≤
,
2 + y2
(x
+
τ
)
|y|
|w|
sin
θ
2|w|
0
since sin θ/θ is decreasing on (0, π/2] and hence ≥ 2/π.
q

Let Mν (w) := supτ ≥0 |uν (w + τ )| < ∞. Since | cos(a + iy)| = cos2 a + sinh2 y ≤ cosh y for all
a ∈ R, taking absolute values in (15) along the ray w + τ (where |w + τ | ≥ |w|) gives
Mν (w) ≤

r

2
cosh y + κν (|w|) Mν (w),
π

q

cosh y
so Mν (w) ≤ π2 1−κ
whenever κν (|w|) < 1, proving (13). Inserting this bound back into (15)
ν (|w|)
yields (12) for Re w > 0; continuity of both sides extends (12) and (13) to Re w = 0 with
2
|w| > π2 |ν 2 −1/4|. On the real axis (y = 0), replacing κν (|w|) by κR
ν (x) = |ν −1/4|/x yields (14).

e k := (k + 5 )π, together with the closed
For each integer k ≥ 0, define Rk := (k + 34 )π and R
4
square contours

Γk := {w ∈ C : | Re w| ≤ Rk , | Im w| ≤ Rk },

e := {w ∈ C : | Re w| ≤ R
e k , | Im w| ≤ R
e k }.
Γ
k

e ref
e
Lemma 3.3 (Exact zero counts of href
r in Γk and hr in Γk ). For every integer k ≥ 1:
2

2r
(i) The even entire function href
r (w) = w J1 (w) has no zeros on ∂Γk and has exactly 2k zeros
(all real, nonzero, and simple) in the interior of Γk . Moreover, sgn(J1 (Rm )) = (−1)m for all
m ≥ 0.

e ref (w) = 4r(r+1) J2 (w) has no zeros on ∂ Γ
e and has exactly 2k zeros
(ii) The even entire function h
k
r
w2
e . Moreover, sgn(J2 (R
e m )) = (−1)m for all
(all real, nonzero, and simple) in the interior of Γ
k
m ≥ 0.

Proof. (i) All zeros of the even entire function J1 (w)/w are real, nonzero, and simple (Watson [12, §15.22]). On (0, R0 ] with R0 = 3π/4 < 2.36, the alternating power series J1 (x) =
x P∞ (−1)n (x/2)2n
has strictly decreasing term magnitudes (since (x/2)2 < 1.4 < 2), hence
n=0
2
n!(n+1)!
J1 (x) > x2 (1−x2 /8) > 0, so J1 has no zeros in (0, R0 ]. For every m ≥ 1, Rm = (m+ 34 )π ≥ 7π
4 > 5.49,
so by Lemma 3.2(ii) with ν = 1,
p

Rm J1 (Rm ) −

r

2
(−1)m ≤
π

r

2
3/4
< 0.16
π Rm − 3/4

r

2
,
π

m
because cos(Rm − 3π
(−1)m for all m ≥ 0, so J1 has at least
4 ) = (−1) . Hence sgn(J1 (Rm )) =
√
one zero in each (Rm−1 , Rm ) (m ≥ 1). Since u1 (x) = x J1 (x) solves u′′1 + (1 − 4x32 )u1 = 0 with
1 − 4x32 < 1, Sturm’s comparison theorem against v ′′ + v = 0 shows that consecutive positive zeros
of J1 are separated by strictly more than π = Rm − Rm−1 . Therefore each (Rm−1 , Rm ) contains
exactly one zero of J1 , giving k positive zeros in (0, Rk ) and 2k zeros inside Γk .
(ii) Similarly, all zeros of the even entire function J2 (w)/w2 are real, nonzero, and simple
e 0 ] with R
e 0 = 5π/4 < 3.93, set t := (x/2)2 ∈ (0, 4). Then
(Watson [12, §15.22]). On (0, R





∞
X
1
t2j
t
t
t2
t3
.
J2 (x) = t  − +
−
+
1−
2 6 48 720 j=2 (2j)!(2j + 2)!
(2j + 1)(2j + 3)


Every tail term is strictly positive since t < 4 < 35 ≤ (2j + 1)(2j + 3) for j ≥ 2, while P3 (t) :=
1
t
t2
t3
1
7
′
2
2 − 6 + 48 − 720 satisfies P3 (t) = − 240 (t − 10t + 40) < 0 on R and hence P3 (t) ≥ P3 (4) = 90 > 0.
8


e 0 ], so J2 has no zeros in (0, R
e 0 ]. At m = 1 (R
e 1 = 9π/4), certified 200-digit
Thus J2 (x) > 0 on (0, R
e m ≥ 13π/4 > 10.21, so
Arb arithmetic gives J2 (9π/4) ≈ −0.2952141693 < 0. For every m ≥ 2, R
5π
m
e m − ) = (−1) ) yields
Lemma 3.2(ii) with ν = 2 (cos(R
4
q

e m J2 (R
em) −
R

r

2
(−1)m ≤
π

r

15/4
2
< 0.59
e
π Rm − 15/4

r

2
.
π

e m )) = (−1)m for all m ≥ 0. Because u2 (x) = √x J2 (x) satisfies u′′ + (1 − 152 )u2 = 0
Hence sgn(J2 (R
2
4x
15
with 1 − 4x
2 < 1, Sturm’s comparison theorem again forces consecutive positive zeros of J2 to be
em − R
e m−1 . Thus each (R
e m−1 , R
e m ) (m ≥ 1) contains exactly
separated by strictly more than π = R
e
one zero of J2 , giving 2k zeros inside Γk .

Proposition 3.4 (Rouché dominance
for all positive cases).

R > π2 max 34 , (2r − 2)2 − 14 , define
X m(r 2 − m2 )
4 r−1
,
Φr (R) := 2
r R m=1 1 − κ2m (R)

(a) (Even family) Given r ≥ 1 and

Ψ(R) := tanh R −

κ1 (R)
.
1 − κ1 (R)

If Φr (Rk0 ) < Ψ(Rk0 ) for some integer k0 ≥ 1, then for every k ≥ k0 , gr has no zeros on ∂Γk ,
has exactly 2k zeros (counted with multiplicity) inside Γk , and satisfies sgn(gr (Rk )) = (−1)k .
If, in addition, there exist real points 0 = t0 < t1 < · · · < tk0 −1 < Rk0 with (−1)j gr (tj ) > 0
for 0 ≤ j ≤ k0 − 1, then every zero of gr in C is real, nonzero, and simple, hence Sr [ez ] ∈
L-P + with simple negative zeros. Both hypotheses hold for all r ∈ {1, 2, 3, 4, 5, 8} with
k0 ∈ {1, 3, 9, 20, 34, 101}.
1
2
(b) (Odd family) For any integer r ≥ 1 and R > π2 max 15
4 , (2r − 1) − 4 , define


e r (R) :=
Φ

r−1
X (2j + 1) r(r + 1) − j(j + 1)
2
,
r(r + 1)R j=1
1 − κ2j+1 (R)


e
Ψ(R)
:= tanh R −

κ2 (R)
.
1 − κ2 (R)

e r (R
e R
e ,
e k ) < Ψ(
e k ) for some integer k0 ≥ 1, then for every k ≥ k0 , ger has no zeros on ∂ Γ
If Φ
k
0
0
e
e
has exactly 2k zeros (counted with multiplicity) inside Γk , and satisfies sgn(ger (Rk )) = (−1)k .
e k with (−1)j ger (tej ) > 0 for
If, in addition, there exist real points 0 = te0 < te1 < · · · < tek0 −1 < R
0
0 ≤ j ≤ k0 − 1, then every zero of ger in C is real, nonzero, and simple, hence Ser [ez ] ∈ L-P +
with simple negative zeros. Both hypotheses hold for all r ∈ {1, 2, 3, 4} with k0 ∈ {3, 6, 14, 26}.

Proof. (a) Note that Φr (R) is nonincreasing (identically 0 for r = 1, strictly decreasing for r ≥ 2) and
Ψ(R) is strictly increasing on the stated domain; hence Φr (Rk ) < Ψ(Rk ) holds for every k ≥ k0 . Fix
k ≥ k0 and let w = x + iy ∈ ∂Γk with x = Re w ≥ 0, so |w| ≥ Rk . On the vertical segment x = Rk ,
y ∈ [−Rk , Rk ], we have | cos(w− 3π
4 )| = | cos(kπ+iy)| = cosh y. On the horizontal segments y = ±Rk ,
q

2
x ∈ [0, Rk ], we have | cos(w − 3π
cos2 (x − 3π
4 )| =
4 ) + sinh Rk ≥ sinh Rk = (tanh Rk ) cosh y.
Applying Lemma 3.2(i) with ν = 1 and κ1 (|w|) ≤ κ1 (Rk ) gives

href
r (w)

2r2
2r2
1/2
=
w
J
(w)
≥
1
|w|3/2
|w|3/2

r

2
cosh y Ψ(Rk ).
π

On the other hand, Lemma 3.1(i) (8) and Lemma 3.2(i) (13) give
gr (w) − href
r (w)

8
≤
|w|5/2

r

r−1
X m(r 2 − m2 )
2
2r2
cosh y
≤
π
1 − κ2m (Rk )
|w|3/2
m=1

r

2
cosh y Φr (Rk ),
π

ref
using |w| ≥ Rk . Since Φr (Rk ) < Ψ(Rk ), we obtain |gr (w)−href
r (w)| < |hr (w)| on ∂Γk ∩{Re w ≥ 0},
and by evenness on all of ∂Γk . By Rouché’s theorem and Lemma 3.3(i), gr has exactly 2k zeros

9


(counted with multiplicity) inside Γk and none on ∂Γk . At w = Rk ∈ ∂Γk , |gr (Rk ) − href
r (Rk )| <
ref (R )) = (−1)k .
|href
(R
)|
forces
sgn(g
(R
))
=
sgn(h
r
k
k
k
r
r
Setting tk0 := Rk0 , we have (−1)j gr (tj ) > 0 for all j = 0, 1, . . . , k0 , yielding by the intermediate
value theorem at least k0 distinct positive real zeros in (0, Rk0 ) and by evenness at least 2k0 distinct
real zeros in Γk0 . For each k ≥ k0 , the sign flip between Rk and Rk+1 supplies at least two additional
distinct real zeros in Γk+1 \ Γk . By induction on k ≥ k0 , gr has at least 2k distinct real zeros
inside Γk , matching the exact Rouché count of 2k complex zeros with multiplicity. Hence every
S
zero of gr inside Γk (and therefore in C = k≥k0 Γk ) is real, nonzero (as gr (0) = 1), and simple, so
Sr [ez ] ∈ L-P + with simple negative zeros by Lemma 2.3(ii).
e ∩ {Re w ≥ 0} (k ≥ k0 ), | cos(w − 5π )| =
(b) The proof for ger is completely parallel. On ∂ Γ
k
4
e k = (tanh R
e k ) cosh y
e
| cos(kπ + iy)| = cosh y on the vertical side x = Rk and | cos(w − 5π
)|
≥
sinh
R
4
e k . Applying Lemma 3.2(i) with ν = 2 gives
on y = ±R
e ref (w) = 4r(r + 1) w1/2 J2 (w) ≥ 4r(r + 1)
h
r

|w|5/2

r

|w|5/2

2
e R
e k ),
cosh y Ψ(
π

while Lemma 3.1(ii) (10) and Lemma 3.2(i) (13) yield
e ref (w) ≤
ger (w) − h
r

8
|w|7/2

r

r−1
X (2j + 1) r(r + 1) − j(j + 1)
2
cosh y
ek )
π
1 − κ2j+1 (R
j=1

4r(r + 1)
≤
|w|5/2

r


2
e r (R
e k ).
cosh y Φ
π

e ref | < |h
e ref | on ∂ Γ
e r (R
e R
e by evenness. Rouché’s theorem,
e k ) < Ψ(
e k ) implies |ger − h
Hence Φ
k
r
r
Lemma 3.3(ii), and the identical zero-exhaustion induction conclude that every zero of ger in C is
real, nonzero, and simple.
All ten Rouché dominance inequalities (r ∈ {1, 2, 3, 4, 5, 8} even and r ∈ {1, 2, 3, 4} odd) are
verified in 200-digit Arb arithmetic and tabulated in Tables 1 and 2 of Appendix A, and all ten
explicit rational sign-alternation grids are listed verbatim in Appendix B.

4

Uniform Analytic Obstruction for All r ≥ 160

We now prove completely from first principles that Hν,ϵ (w∗ ) < 0 for some w∗ > 0 whenever ν ≥ 320
and ϵ ∈ {0, 1}. No external handbook remainder bounds are used.
Lemma 4.1 (Self-contained O(ν −1 ) bounds for Jν (ν) and Jν′ (ν)). Define the positive constants
cJ :=

Γ(1/3)
,
22/3 31/6 π

cJ ′ :=

31/6 Γ(2/3)
,
21/3 π

CJ :=

2
,
5π

CJ ′ :=

4
.
π(6π)1/3

Then for every integer ν ≥ 1,
Jν (ν) − cJ ν −1/3 ≤

CJ
,
ν

Jν′ (ν) − cJ ′ ν −2/3 ≤

Proof. For every integer ν ≥ 1, Bessel’s integral Jν (x) = π1
with respect to x at x = ν give
1
Jν (ν) =
π

Z π
0

cos ν(θ − sin θ) dθ,


CJ ′
.
ν

(16)

Rπ

0 cos(νθ − x sin θ) dθ and its derivative

1
Jν′ (ν) =

π

Z π
0

sin θ sin ν(θ − sin θ) dθ.


The map u(θ) := θ − sin θ is a smooth strictly increasing bijection from [0, π] onto [0, π] with
u′ (θ) = 1 − cos θ = 2 sin2 (θ/2) > 0 on (0, π]. Changing variables to u = u(θ) yields
1
Jν (ν) =
π

Z π
0

1
Jν′ (ν) =

f (u) cos(νu) du,

π

10

Z π
0

g(u) sin(νu) du,


sin θ(u)
where f (u) := 1−cos1 θ(u) and g(u) := 1−cos
θ(u) = cot(θ(u)/2). Define the leading singular parts
2
2
f0 (u) := (6u)2/3 and g0 (u) := (6u)1/3 , and the smooth remainders

rf (u) := f0 (u) − f (u),

rg (u) := g0 (u) − g(u)

(u ∈ (0, π]).

Using the classical Euler Gamma integrals 0∞ tp−1 cos t dt = Γ(p) cos(πp/2) and
Γ(p) sin(πp/2) (0 < p < 1) at p = 1/3 and p = 2/3, we obtain
R

1
π

Z ∞
0

f0 (u) cos(νu) du = cJ ν

−1/3

1
π

,

Z ∞
0

R ∞ p−1
0

t

sin t dt =

g0 (u) sin(νu) du = cJ ′ ν −2/3 .

Hence
1 ∞
1 π
f0 (u) cos(νu) du −
rf (u) cos(νu) du,
π π
π 0
Z
Z
1 ∞
1 π
Jν′ (ν) − cJ ′ ν −2/3 = −
g0 (u) sin(νu) du −
rg (u) sin(νu) du.
π π
π 0
Jν (ν) − cJ ν −1/3 = −

Z

Z

(17)
(18)

We claim that rf′ (u) < 0 and rg′ (u) > 0 everywhere on (0, π). Writing ϕ := θ/2 ∈ (0, π/2) so
that u = 2ϕ − sin(2ϕ), 1 − cos θ = 2 sin2 ϕ, and sin θ = 2 sin ϕ cos ϕ:
• Differentiating rf with respect to θ gives
drf
sin θ
8(1 − cos θ)
+
=−
,
5/3
dθ
(1 − cos θ)2
(6u)
dr

so dθf < 0 ⇐⇒ sin θ (6u)5/3 < 8(1 − cos θ)3 ⇐⇒ 3(2ϕ − sin(2ϕ)) < 4 sin3 (ϕ)(cos ϕ)−3/5 .
Let k(ϕ) := 4 sin3 (ϕ)(cos ϕ)−3/5 − 3(2ϕ − sin(2ϕ)). Then k(0) = 0 and
k ′ (ϕ) =


12 sin2 ϕ 
2
2
4/5
1
+
4
cos
ϕ
−
5(cos
ϕ)
.
5(cos ϕ)8/5

Setting X := (cos ϕ)2/5 ∈ (0, 1), we have the exact algebraic factorization
1 + 4X 5 − 5X 4 = (1 − X)2 (1 + 2X + 3X 2 + 4X 3 ) > 0
(equivalently, strict 5-term AM-GM on 1, X 5 , X 5 , X 5 , X 5 ). Thus k ′ (ϕ) > 0 on (0, π/2), so
k(ϕ) > 0 and rf′ (u) < 0 on (0, π).
• Differentiating rg with respect to θ gives
drg
4(1 − cos θ)
1
8 sin2 ϕ
1
=
−
,
=−
+
+
2
dθ
2 sin (θ/2)
2 sin2 ϕ
(6u)4/3
(6u)4/3
dr

so dθg > 0 ⇐⇒ 16 sin4 ϕ < (6u)4/3 ⇐⇒ h(ϕ) := 3ϕ − 23 sin(2ϕ) − 2 sin3 ϕ > 0. Since
h(0) = 0 and h′ (ϕ) = 3 − 3 cos(2ϕ) − 6 sin2 ϕ cos ϕ = 6 sin2 ϕ (1 − cos ϕ) > 0 on (0, π/2), we
have h(ϕ) > 0 and hence rg′ (u) > 0 on (0, π).
2

θ
Next compute the endpoint limits as θ → 0+ : since 6u = θ3 (1 − 20
+ O(θ4 )), we have
2
1
2
1
1
1
1
2
2
+
f0 (u) = θ2 + 15 + O(θ ) while f (u) = θ2 + 6 + O(θ ), so rf (0 ) = 15 − 6 = − 10
. At u = π,
1
2
θ
2
1
θ
3
f (π) = 2 , so rf (π) = f0 (π) − 2 . Similarly, g0 (u) = θ + 30 + O(θ ) while g(u) = θ − 6 + O(θ3 ), so
rg (0+ ) = 0, and at u = π we have g(π) = cot(π/2) = 0, hence rg (π) = g0 (π).
Now integrate each integral in (17) and (18) once by parts. In (17), sin(νπ) = 0 (as ν ∈ Z) kills
all boundary terms, and monotonicity of f0 and rf yields

Jν (ν) − cJ ν

−1/3

1
≤
πν

Z ∞
π

(−f0′ (u)) du +

Z π
0


(−rf′ (u)) du
11

=

f0 (π) + (rf (0+ ) − rf (π))
2
=
.
πν
5πν


In (18), integration by parts gives
(−1)ν g0 (π) 1 ∞ ′
g (u) cos(νu) du,
+
ν
ν π 0
π
Z π
Z
(−1)ν rg (π) rg (0+ ) 1 π ′
rg (u) sin(νu) du = −
r (u) cos(νu) du.
+
+
ν
ν
ν 0 g
0

Z ∞

Z

g0 (u) sin(νu) du =

Since rg (π) = g0 (π) and rg (0+ ) = 0, the boundary terms cancel identically. Using g0′ (u) < 0 on
[π, ∞) and rg′ (u) > 0 on (0, π) gives
Jν′ (ν) − cJ ′ ν −2/3

1
≤
πν

Z ∞
π

(−g0′ (u)) du +

Z π
0


rg′ (u) du

=

g0 (π) + rg (π)
4
.
=
πν
π(6π)1/3 ν

Theorem 4.2 (Uniform asymptotic obstruction for all ν ≥ 320). Let ϵ ∈ {0, 1}, let r ≥ 160 be
1
an integer, and set ν := 2r + ϵ ≥ 320, δ := 25
, and D := 2π + 2δ. Then there exists a point
w∗ ∈ [ν, ν + D] such that Hν,ϵ (w∗ ) < 0. Consequently, Sr [ez ] ∈
/ L-P + and Ser [ez ] ∈
/ L-P + for every
integer r ≥ 160.
Proof. Throughout the proof, s := (−1)r ∈ {−1, +1} denotes the parity sign. We proceed in three
self-contained steps.
Step 1 (Existence of the witness w∗ ∈ [ν, ν + D]). Set v(w) := Jϵ (w). Consider the centers
cm := (m + 1+2ϵ
4 )π with m ∈ Z≥1 and m ≡ r (mod 2). Since consecutive centers with m ≡ r
(mod 2) are separated by exactly 2π, the interval [ν + δ, ν + 2π + δ] contains at least one such
center cm , so the subinterval Im := [cm − δ, cm + δ] lies entirely inside [ν, ν + D]. For ν ≥ 320,
Lemma 3.2(ii) applied to Jϵ+1 gives, for all x ∈ Im ,
√

x Jϵ+1 (x) −

r

2
(ϵ + 1)π π
cos x −
−
π
2
4


r


≤

2
kϵ+1 (ν),
π

kϵ+1 (ν) :=

|(ϵ + 1)2 − 1/4|
.
ν − |(ϵ + 1)2 − 1/4|

− π4 ) = cos((m− 12 )π ±δ) = ±(−1)m sin δ. Since kϵ+1 (ν) ≤ kϵ+1 (320) ≤
At x = cm ±δ, cos(x− (ϵ+1)π
2
39989
15
1265 < 1000000 < sin(1/25), Jϵ+1 takes opposite signs at cm − δ and cm + δ, so by the intermediate
value theorem there exists w∗ ∈ (cm − δ, cm + δ) ⊂ [ν, ν + D] with Jϵ+1 (w∗ ) = 0. Using the Bessel
derivative identities J0′ (w) = −J1 (w) (ϵ = 0) and J1′ (w) = w1 J1 (w) − J2 (w) (ϵ = 1), we obtain at
w∗ the exact relation
ϵ
v ′ (w∗ ) =
v(w∗ ).
(19)
w∗
π
m
Moreover, at w∗ ∈ (cm − δ, cm + δ), cos(w∗ − ϵπ
2 − 4 ) = (−1) cos(w∗ − cm ) = s cos(w∗ − cm ) with
2

|ϵ −1/4|
cos(w∗ − cm ) ≥ cos δ. Applying Lemma 3.2(ii) to v = Jϵ with kϵ (ν) := ν−|ϵ
2 −1/4| therefore gives
s v(w∗ ) = |v(w∗ )| > 0 and

ν −1/2 vlo,s (ν) ≤ |v(w∗ )| ≤ ν −1/2 vhi,s (ν),
where

s

vlo,s (ν) :=


2
cos δ − kϵ (ν) ,
π(1 + D/ν)

vhi,s (ν) :=

(20)
r


2
1 + kϵ (ν) .
π

√
Step 2 (Concave first-exit ODE bootstrap for y(w) := w Jν (w) on [ν, ν +D]). Set y(w) :=

2
√
w Jν (w). Then y ′′ (w) = − 1 − ν −1/4
y(w). By Lemma 4.1, y(ν) ∈ [ν 1/6 y0,lo,s (ν), ν 1/6 y0,hi,s (ν)]
2
w
√
′
′
(ν)], where
and y ′ (ν) = ν Jν′ (ν) + 2√1 ν Jν (ν) ∈ [ν −1/6 y0,lo,s
(ν), ν −1/6 y0,hi,s
y0,lo,s (ν) := cJ − CJ ν −2/3 ,

y0,hi,s (ν) := cJ + CJ ν −2/3 ,

′
y0,lo,s
(ν) := cJ ′ − CJ ′ ν −1/3 ,

′
y0,hi,s
(ν) := cJ ′ + CJ ′ ν −1/3 + 12 y0,hi,s (ν) ν −2/3

12


(dropping the positive term 2√1 ν Jν (ν) from the lower bound on y ′ (ν) to preserve monotonicity).
For all τ ≥ 0, the exact algebraic inequality
0<1−

ν 2 − 1/4
2ντ + τ 2 + 1/4
2τ
1
=
≤
+ 2
2
2
(ν + τ )
(ν + τ )
ν
4ν

holds (equivalently, ν 2 (8ντ + 4τ 2 + 1) ≤ (8ντ + 1)(ν + τ )2 , whose difference is 12ν 2 τ 2 + 8ντ 3 +
2ντ + τ 2 ≥ 0).
Define T∗ := sup{T ∈ [0, D] : y(ν + τ ) > 0 for all τ ∈ [0, T ]}. Since y(ν) ≥ ν 1/6 y0,lo,s (ν) > 0 for
all ν ≥ 320, we have T∗ > 0. On [0, T∗ ], y(ν + τ ) ≥ 0 implies y ′′ (ν + τ ) ≤ 0, hence y ′ (ν + τ ) ≤ y ′ (ν)
′
and y(ν + τ ) ≤ y(ν) + τ y ′ (ν) ≤ ν 1/6 y0,hi,s (ν) + τ ν −1/6 y0,hi,s
(ν). Integrating y ′′ twice over [0, t] for
any t ∈ [0, T∗ ] yields
y(ν + t) = y(ν) + ty ′ (ν) +

Z t
0

(t − τ )y ′′ (ν + τ ) dτ ≥ ν 1/6 y0,lo,s (ν) + qν (t),

where
′
qν (t) := t ν −1/6 y0,lo,s
(ν) − ν 1/6 y0,hi,s (ν)

t3
t2
+ 2
3ν
8ν

!
′
− ν −1/6 y0,hi,s
(ν)

t4
t3
+
6ν
24ν 2

!

.

Notice that qν′′ (t) < 0 for all t > 0, so qν is strictly concave on [0, D] with qν (0) = 0. Moreover,
D3
D2
′
ν 1/6 qν (D) = D y0,lo,s
(ν) − y0,hi,s (ν)
+
3ν 2/3 8ν 5/3

!

D4
D3
′
− y0,hi,s
(ν)
+
6ν
24ν 2

!

is strictly increasing in ν (the first term is strictly increasing and the subtracted terms are strictly
decreasing). At ν = 320, certified interval arithmetic gives ν 1/6 q320 (D) ≈ 0.9282684781 > 0, hence
qν (D) > 0 for all ν ≥ 320. By concavity, qν (t) ≥ 0 for all t ∈ [0, D], so y(ν + t) ≥ ν 1/6 y0,lo,s (ν) > 0
for all t ∈ [0, T∗ ]. By continuity this forces T∗ = D, so y(w) ≥ ν 1/6 y0,lo,s (ν) > 0 and y ′′ (w) ≤ 0 hold
on all of [ν, ν + D].
Consequently, for every w ∈ [ν, ν + D], we have y(w) ≤ ν 1/6 ymax,s (ν) where ymax,s (ν) :=
′
y0,hi,s (ν) + D y0,hi,s
(ν) ν −1/3 , and integrating y ′′ once gives
y ′ (ν) − ν −1/6 Iy′ ,s (ν) ≤ y ′ (w) ≤ y ′ (ν),
where

D2
D
Iy′ ,s (ν) := y0,hi,s (ν) 2/3 + 5/3
ν
4ν

!
′
+ y0,hi,s
(ν)

2D3
D2
+ 2
3ν
8ν

!

.

′
′
′
Thus ν 1/6 |y ′ (w)| ≤ yabs,s
(ν) := max y0,hi,s
(ν), max(0, Iy′ ,s (ν) − y0,lo,s
(ν)) , and converting back via
√
√
′
′
3/2
Jν (w) = y(w)/ w and Jν (w) = y (w)/ w − y(w)/(2w ) yields, for all w ∈ [ν, ν + D],


ν −1/3 Jmin,s (ν) ≤ Jν (w) ≤ ν −1/3 Jmax,s (ν),

′
|Jν′ (w)| ≤ ν −2/3 Jmax,s
(ν),

(21)

where
y0,lo,s (ν)
Jmin,s (ν) := p
,
1 + D/ν

Jmax,s (ν) := ymax,s (ν),

′
′
Jmax,s
(ν) := yabs,s
(ν) +

ymax,s (ν)
.
2ν 2/3

Step 3 (Monotone upper bound on ν 5/6 Hν,ϵ (w∗ )). At w∗ ∈ [ν, ν + D], we have s v(w∗ ) =
|v(w∗ )| =: V > 0, so u(w∗ ) = s(V − Jν (w∗ )). Expanding the last two terms of (5) gives the exact
algebraic identity


1 + 3ϵ
ν2 − ϵ
2
1−
u
+
s
uJν =
w∗2
w∗2


ν 2 + 1 + 2ϵ
1 + 3ϵ
1−
Jν2 + 1 −
V2
2
w∗
w∗2
!


ν 2 + 2 + 5ϵ
− 2−
V Jν .
w∗2
!

Since ν ≤ w∗ ≤ ν + D, we have:
13


2

2

2

ν
2νD+D
2D
• 1 − ν +1+2ϵ
< 1 − (ν+D)
2 = (ν+D)2 < ν ,
w2
∗

< 1,
• 1 − 1+3ϵ
w2
∗

2

2

• 2 − ν +2+5ϵ
= 1 − 2+5ϵ
> 0,
≥ 2 − ν +2+5ϵ
ν2
ν2
w2
∗

(1+ϵ)v(w∗ )
∗)
∗)
• by (19), u′ (w∗ ) + u(w
− sJν′ (w∗ ) − s Jνw(w∗ ∗ ) , so u′ (w∗ ) + u(w
≤ |Jν′ (w∗ )| +
w∗ =
w∗
w∗
(1+ϵ)V +Jν (w∗ )
.
ν

Combining these four inequalities with (20) and (21) and multiplying by ν 5/6 yields
ν 5/6 Hν,ϵ (w∗ ) ≤ T1,ϵ (ν) + T2,ϵ (ν) + T3,ϵ (ν) − Nϵ (ν) =: Uϵ (ν),

(22)

where


′
(ν) + (1 + ϵ)vhi,s (ν) ν −5/6 + Jmax,s (ν) ν −2/3
T1,ϵ (ν) := ν −1/2 Jmax,s

2

,

T2,ϵ (ν) := 2D ν −5/6 Jmax,s (ν)2 ,
T3,ϵ (ν) := ν −1/6 vhi,s (ν)2 ,


2 + 5ϵ
Nϵ (ν) := 1 −
vlo,s (ν) Jmin,s (ν).
ν2
′
′
′
By inspection of every constituent factor: y0,hi,s , y0,hi,s
, Iy′ ,s , ymax,s , yabs,s
, Jmax,s , Jmax,s
, and vhi,s
′
are strictly decreasing in ν, while y0,lo,s , y0,lo,s , Jmin,s , and vlo,s are strictly increasing in ν. Therefore
T1,ϵ (ν), T2,ϵ (ν), and T3,ϵ (ν) are strictly decreasing in ν, whereas Nϵ (ν) is strictly increasing in ν;
hence Uϵ (ν) is strictly decreasing for all ν ≥ 320.
Evaluating Uϵ (320) in certified 200-digit Arb ball arithmetic (and cross-checking with the exact
rational certificate in Appendix A and Lean 4 theorem nu320_asymptotic_sum_cert) yields

U0 (320) ≈ 0.01517661251 + 0.08458425212 + 0.2438001547 − 0.3472549919
= −0.003693972494 < 0,
U1 (320) ≈ 0.01556037491 + 0.08458425212 + 0.2445644181 − 0.3466929142
= −0.001983869115 < 0.
By monotonicity, Hν,ϵ (w∗ ) ≤ ν −5/6 Uϵ (320) < 0 for every integer ν ≥ 320 and ϵ ∈ {0, 1}. Since
ν = 2r ≥ 320 and ν = 2r + 1 ≥ 321 > 320 for all r ≥ 160, Lemma 2.4 completes the proof.

5

Finite-Range Certification and Proofs of Main Theorems

Proof of Theorem 1.1. Equivalence of (i), (ii), and (iii) is Theorem 2.1(a) (Brändén [3, Theorem 4.1]). For r = 0, S0 [f ] ≡ 0, so (iii) holds trivially. For every r ∈ {1, 2, 3, 4, 5, 8} (recovering the
previously known cases r ∈ {1, 2, 3, 4} of Brändén [3, Proposition 5.2] and Yoshida [13, Proposition 3.1], and establishing the new cases r = 5 and r = 8), Proposition 3.4(a) together with the
certified Rouché bounds in Table 1 and sign-alternation grids in Appendix B proves that every zero
of gr in C is real, nonzero, and simple, hence Sr [ez ] ∈ L-P + with simple negative zeros.
Conversely, for every integer r ≥ 160, Theorem 4.2 (ϵ = 0) gives Sr [ez ] ∈
/ L-P + . For each
of the remaining 153 indices r ∈ {6, 7} ∪ {9, 10, . . . , 159}, Table 3 in Appendix C specifies an
explicit rational point wr = mr /100 ∈ Q>0 at which certified 200-digit Arb ball arithmetic verifies
hr (wr ) < 0 (the least negative value among all 153 indices occurs at r = 14, w14 = 6354/100, where
h14 (w14 ) ≈ −8.163908531e − 5 with Arb ball radius < 10−150 ). By Lemma 2.4, Sr [ez ] ∈
/ L-P + for
every r ∈ {6, 7} ∪ {9, 10, . . . , 159}.

14


Proof of Theorem 1.2. Equivalence of (i), (ii), and (iii) is Theorem 2.1(b) (Brändén [3, Theorem 4.2]). For r = 0, Se0 ≡ 0. For every r ∈ {1, 2, 3, 4} (providing a self-contained proof recovering
Brändén [3, Proposition 5.3] and Yoshida [13, Proposition 3.2] and additionally proving simplicity
of all zeros), Proposition 3.4(b) together with Table 2 and Appendix B proves that every zero of ger
in C is real, nonzero, and simple, hence Ser [ez ] ∈ L-P + with simple negative zeros.
Conversely, for every integer r ≥ 160, Theorem 4.2 (ϵ = 1, ν = 2r + 1 ≥ 321 > 320)
gives Ser [ez ] ∈
/ L-P + . For each of the remaining 155 indices r ∈ {5, 6, . . . , 159}, Table 4 in
e r /100 ∈ Q>0 certified in 200-digit Arb
Appendix C provides an explicit rational point wr = m
e
arithmetic to satisfy hr (wr ) < 0 (the least negative value occurs at r = 20, w20 = 6866/100, where
e 20 (w20 ) ≈ −0.0001996531905 with Arb ball radius < 10−150 ). By Lemma 2.4, Ser [ez ] ∈
h
/ L-P + for
every r ≥ 5.
Proof of Proposition 1.3. For any polynomial P ∈ P1+ , Lemma 2.4 requires L1 (P )(z) = P ′ (z)2 −
P
4002
400  400  k
P (z)P ′′ (z) ≥ 0 for all z ∈ R. (i) For P (z) = S6 [(1 + z)400 ] = 400
− k−6
k=0
k
k+6 z , exact
rational Horner evaluation over Q at z1 = −42/160000 gives L1 (P )(z1 ) < 0 (with
decimal
value
P1999 2000 2000
2000 2000 k
+
2000
e
≈ −889050.9761), so P ∈
/ P1 . (ii) For Q(z) = S5 [(1 + z)
] = k=0
k
k+1 − k−5 k+6 z ,
exact homogeneous integer Horner evaluation over Z at z2 = p/q = −33/4000000 computes
the exact integer q 3996 L1 (Q)(p/q) < 0 (independently cross-checked in 200-digit Arb to be ≈
−1.924485410e + 13), so Q ∈
/ P1+ .

6

Multi-Layer Computational and Formal Verification

All analytic certificates, rational witnesses, and algebraic identities in this paper are independently verified across five distinct layers in the public MIT repository https://github.com/
lluiseriksson/shifted-turan-lp-classification (with automated GitHub Actions CI):
1. Zero-float Arb and exact-Q verifier (verify/verify_zero_float.py): Enforces an
AST (0, 0, 0) invariant (zero float literals, zero float() calls, zero floating-point math
imports) on both verify_zero_float.py and verify/certificates.py. Uses 200-digit
python-flint (Arb) rigorous ball arithmetic and exact integer/Fraction arithmetic to
certify Lemmas 3.1 through 4.1, Proposition 3.4 (all ten Rouché bounds and sign-alternation
grids for S1 , S2 , S3 , S4 , S5 , S8 and Se1 , Se2 , Se3 , Se4 ), Theorem 4.2 at ν0 = 320, all 153 + 155
Laguerre witnesses, and Proposition 1.3 (both parts in exact integer/rational arithmetic).
2. Independent high-precision mpmath cross-check (verify/hp_check.py): Independently
re-verifies every constant, sign-alternation grid, Laguerre witness, and asymptotic bound
at 60 to 120 decimal digits, confirms zero non-real zeros of g5 inside |w| = R34 , g8 inside
e 26 via direct argument-principle winding integration, and
|w| = R101 , and ge4 inside |w| = R
locates explicit non-real zeros for representative failing cases (e.g., w ≈ 13.107489 + 0.769724 i
for S6 , w ≈ 16.669905 + 0.987260 i for S7 , w ≈ 26.460508 + 0.625941 i for S9 , and w ≈
11.386993 + 0.301028 i for Se5 ).
3. TeX-to-certificate parity audit: The script verify/check_tex_parity.py checks exact digit-for-digit agreement across paper/main.tex, verify/cert_summary.json, verify/
certificates.py, and lean/AuditAxioms.lean for every analytic constant, both Rouché
tables, all ten sign-alternation grids, all 308 Laguerre witness pairs, and all 18 Lean declarations.
4. Adversarial test suite (tests/test_verify.py): Runs under pytest -W error, testing
the AST (0, 0, 0) invariant, TeX parity, positive certifications, and negative adversarial
controls (verifying that S4 , S5 , S8 satisfy hr > 0 at near-minimum points, that k0 − 1 violates
Φr (R) < Ψ(R) for S5 and S8 , and that ν = 300 < 313 yields U0 (300) > 0).

15


5. Lean 4.36.0 Init-only formalization (lean/): Compiled with -DwarningAsError=true,
zero sorry, zero admit, and zero native_decide, and audited by lean/AuditAxioms.lean
to depend only on standard axioms subset of {propext, Quot.sound}. Because Init-only
Lean 4 does not contain transcendental Bessel functions or complex contour integration,
this formal layer specifically certifies the algebraic core (even and odd Bessel telescoping,
Laguerre-ODE algebraic reductions, the 5-term AM-GM factorization, exact rational threshold
brackets at ν0 = 320 and Rouché margins, and the abstract zero-exhaustion counting theorem),
while transcendental evaluations are certified by Layers 1 and 2. See Appendix D for all 18
declarations and their formal statements.

A

Analytic Constants, Rational Brackets, and Rouché Tables

At ν0 = 320 (r0 = 160) with δ = 1/25 and D = 2π + 2/25, the exact constants certified in 200-digit
Arb arithmetic are:
cJ ≈ 0.447307318396,

cJ ′ ≈ 0.410850193850,

CJ ′ ≈ 0.478420459974,

D ≈ 6.36318530718.

CJ ≈ 0.127323954474,

The exact rational brackets certified in verify/verify_zero_float.py (and used in Lean 4) are:
Quantity

Rational lower bound

Rational upper bound

Role

π
cJ
cJ ′
CJ
CJ ′
sin(1/25)
cos(1/25)
3201/3
1/2
320
p
p2/π
1 + D/320

314159/100000
447307/1000000
410850/1000000
127323/1000000
478420/1000000
39989/1000000
999200/1000000
683990/100000
1788854/100000
797884/1000000
100989/100000

314160/100000
447308/1000000
410851/1000000
127324/1000000
478421/1000000
39990/1000000
999201/1000000
683991/100000
1788855/100000
797885/1000000
100990/100000

ek
D, κν , Rk , R
Jν (ν) main constant
Jν′ (ν) main constant
Jν (ν) error constant
Jν′ (ν) error constant
Volterra sign change
Lower bound on |v(w∗ )|
Scaling at ν0 = 320
Scaling at ν0 = 320
Volterra amplitude
Turning-window ratio

At ν0 = 320, both ϵ = 0 and ϵ = 1 satisfy T1,ϵ (320) < 156/10000, T2,ϵ (320) < 846/10000,
T3,ϵ (320) < 2446/10000, and Nϵ (320) > 3466/10000, giving Uϵ (320) < −18/10000 < 0 (verified
directly in Lean 4 by nu320_asymptotic_sum_cert).
Table 1: Certified even Rouché dominance thresholds Φr (Rk0 ) < Ψ(Rk0 ) for all positive cases
r ∈ {1, 2, 3, 4, 5, 8} (Proposition 3.4(a)).

B

r

k0

Rk0 = (k0 + 3/4)π

Φr (Rk0 )

Ψ(Rk0 )

Margin Ψ − Φr

1
2
3
4
5
8

1
3
9
20
34
101

5.497787144
11.78097245
30.63052837
65.18804756
109.1703447
319.6570525

0
0.5092958179
0.8982289557
0.7928404938
0.8993661110
0.8575129545

0.7272391763
0.8888888888
0.9600000000
0.9815950920
0.9890909091
0.9963008631

0.7272391763
0.3795930709
0.06177104428
0.1887545983
0.08972479807
0.1387879086

Sign-Alternation Certificates for All Positive Cases

Each integer entry lists 100 tj (even family) or 100 tej (odd family) for the exact rational sample
e k ).
points satisfying (−1)j gr (tj ) > 0 or (−1)j ger (tej ) > 0 on [0, Rk0 ) or [0, R
0
16


e r (R
e R
e k ) < Ψ(
e k ) for all positive cases
Table 2: Certified odd Rouché dominance thresholds Φ
0
0
r ∈ {1, 2, 3, 4} (Proposition 3.4(b)).
r

k0

ek = (k0 + 5/4)π
R
0

e r (R
ek )
Φ
0

e R
ek )
Ψ(
0

e −Φ
er
Margin Ψ

1
2
3
4

3
6
14
26

13.35176878
22.77654674
47.90928797
85.60839981

0
0.4428659286
0.6999317837
0.8449471936

0.2105263158
0.6511627907
0.8598130841
0.9261083744

0.2105263158
0.2082968621
0.1598813004
0.08116118080

Even certificates for S1 , S2 , S3 , S4 :
• S1 (k0 = 1, minj (−1)j g1 (tj ) = 1.000000000): 100 tj = 0.
• S2 (k0 = 3, minj (−1)j g2 (tj ) ≈ 0.2728679291): 100 tj = 0, 442, 820.
• S3 (k0 = 9, minj (−1)j g3 (tj ) ≈ 0.1004652404): 100 tj = 0, 376, 719, 1097, 1432, 1758, 2080,
2399, 2718.
• S4 (k0 = 20, minj (−1)j g4 (tj ) ≈ 0.05214367262): 100 tj = 0, 402, 674, 992, 1373, 1713, 2043,
2369, 2691, 3011, 3331, 3649, 3967, 4284, 4600, 4917, 5233, 5549, 5864, 6180.
Even certificate for S5 . k0 = 34, R34 = 139π/4 ≈ 109.1703447, minj (−1)j g5 (tj ) ≈ 0.03638900810:
j 100tj

j 100tj

j 100tj

j 100tj

j 100tj

j 100tj

j 100tj

0
0
1 383
2 711
3 983
4 1286

5 1646
6 1989
7 2322
8 2650
9 2976

10 3298
11 3620
12 3940
13 4259
14 4577

15 4895
16 5212
17 5529
18 5846
19 6163

20 6479
21 6795
22 7111
23 7426
24 7742

25 8057
26 8373
27 8688
28 9003
29 9318

30 9634
31 9949
32 10263
33 10578

Even certificate for S8 .
0.002586983826:

k0 = 101, R101 = 407π/4 ≈ 319.6570525, minj (−1)j g8 (tj ) ≈

j 100tj

j 100tj

j 100tj

j 100tj

j 100tj

j 100tj

j 100tj

j 100tj

0
0
1 383
2 702
3 1018
4 1319
5 1675
6 2049
7 2211
8 2493
9 2833
10 3171
11 3505
12 3835

13 4163
14 4489
15 4813
16 5135
17 5457
18 5778
19 6098
20 6417
21 6736
22 7055
23 7373
24 7691
25 8008

26 8326
27 8643
28 8960
29 9276
30 9593
31 9909
32 10225
33 10541
34 10857
35 11173
36 11489
37 11805
38 12120

39 12436
40 12751
41 13066
42 13382
43 13697
44 14012
45 14327
46 14643
47 14958
48 15273
49 15588
50 15903
51 16218

52 16533
53 16848
54 17162
55 17477
56 17792
57 18107
58 18422
59 18736
60 19051
61 19366
62 19681
63 19995
64 20310

65 20625
66 20939
67 21254
68 21568
69 21883
70 22198
71 22512
72 22827
73 23141
74 23456
75 23770
76 24085
77 24399

78 24714 91 28802
79 25028 92 29116
80 25343 93 29430
81 25657 94 29745
82 25972 95 30059
83 26286 96 30374
84 26601 97 30688
85 26915 98 31002
86 27229 99 31317
87 27544 100 31631
88 27858
89 28173
90 28487

Odd certificates for Se1 , Se2 , Se3 , Se4 :
• Se1 (k0 = 3, minj (−1)j ge1 (tej ) ≈ 0.02027342904): 100 tej = 0, 678, 1002.
• Se2 (k0 = 6, minj (−1)j ge2 (tej ) ≈ 0.01162426405): 100 tej = 0, 574, 956, 1288, 1612, 1933.
• Se3 (k0 = 14, minj (−1)j ge3 (tej ) ≈ 0.002878617965): 100 tej = 0, 515, 852, 1233, 1571, 1900, 2223,
2545, 2864, 3183, 3500, 3817, 4134, 4450.
• Se4 (k0 = 26, minj (−1)j ge4 (tej ) ≈ 0.001033602599): 100 tej = 0, 555, 820, 1124, 1509, 1852, 2184,
2511, 2835, 3156, 3477, 3796, 4114, 4432, 4749, 5066, 5382, 5698, 6014, 6330, 6646, 6961,
7277, 7592, 7907, 8222.
17


C

Complete Finite-Range Laguerre Witness Tables (r ≤ 159)

Every entry gives the integer 100 wr for the exact rational witness wr ∈ Q>0 certified in 200-digit
e r (wr ) < 0 (Table 4).
Arb arithmetic to satisfy hr (wr ) < 0 (Table 3) or h
Table 3: All 153 certified rational Laguerre witnesses wr = (100wr )/100 proving hr (wr ) < 0 for
r ∈ {6, 7} ∪ {9, 10, . . . , 159} (Theorem 1.1).
r 100wr
6
7
9
10
11
12
13
14
15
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
31
32

D

r 100wr

r 100wr

r 100wr

r 100wr

r 100wr

1308 33 6655 59 12339
1655 34 6975 60 12670
2638 35 7297 61 12315
3253 36 7623 62 12634
2248 37 7958 63 12953
2575 38 7596 64 13275
2913 39 7914 65 13600
6354 40 8234 66 13257
3833 41 8558 67 13575
3190 42 8885 68 13893
3512 43 9222 69 14213
3839 44 8855 70 14536
4173 45 9175 71 14863
4536 46 9495 72 14515
5077 47 9818 73 14834
4453 48 10146 74 15152
4775 49 9798 75 15472
5101 50 10115 76 15796
5435 51 10434 77 15457
7565 52 10756 78 15773
6332 53 11080 79 16093
5714 54 11409 80 16411
6037 55 11055 81 16733
6363 56 11375 82 17057
6695 57 11694 83 16714
8579 58 12016 84 17033

85 17351
86 17670
87 17992
88 18317
89 17973
90 18292
91 18610
92 18929
93 19251
94 18914
95 19230
96 19550
97 19868
98 20190
99 20512
100 20173
101 20490
102 20810
103 21128
104 21449
105 21114
106 21432
107 21748
108 22068
109 22388
110 22709

111 22372
112 22690
113 23008
114 23327
115 23647
116 23970
117 23631
118 23948
119 24266
120 24585
121 24906
122 24571
123 24889
124 25206
125 25526
126 25843
127 26167
128 25828
129 26146
130 26464
131 26783
132 27103
133 26771
134 27087
135 27404
136 27724

137 28042
138 28363
139 28029
140 28347
141 28663
142 28982
143 29301
144 28969
145 29285
146 29605
147 29923
148 30241
149 30562
150 30228
151 30546
152 30862
153 31181
154 31500
155 31820
156 31485
157 31802
158 32119
159 32440

Lean 4.36.0 Formalization Correspondence Table

All 18 declarations below reside in lean/ShiftedTuranLP/ under Lean 4.36.0 (Init-only, compiled
with the flag -DwarningAsError=true, zero sorry, zero admit, and zero native_decide). Every
declaration is verified by lean/AuditAxioms.lean to depend only on standard axioms subset of
{propext, Quot.sound}. As noted in Section 6, this Init-only formalization proves the exact
integer/rational algebraic identities, threshold inequalities, and abstract zero-exhaustion counting
logic; transcendental Bessel evaluations and complex contour integration are certified by the
200-digit Arb and 60-to-120-digit mpmath layers.

18


e r (wr ) < 0 for
Table 4: All 155 certified rational Laguerre witnesses wr = (100wr )/100 proving h
r ∈ {5, 6, . . . , 159} (Theorem 1.2).
r 100wr

r 100wr

r 100wr

r 100wr

r 100wr

r 100wr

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

31 6869
32 6495
33 6814
34 7135
35 7459
36 7789
37 8133
38 7755
39 8074
40 8395
41 8720
42 9050
43 8696
44 9015
45 9334
46 9656
47 9980
48 10313
49 9955
50 10273
51 10595
52 10916
53 11242
54 11576
55 11215
56 11533

57 11855
58 12176
59 12504
60 12156
61 12474
62 12792
63 13114
64 13436
65 13766
66 13416
67 13734
68 14053
69 14374
70 14697
71 14355
72 14673
73 14993
74 15311
75 15634
76 15959
77 15614
78 15933
79 16251
80 16572
81 16894
82 17219

83 16872
84 17192
85 17510
86 17832
87 18154
88 17813
89 18132
90 18450
91 18768
92 19090
93 19415
94 19072
95 19391
96 19709
97 20028
98 20349
99 20014
100 20330
101 20650
102 20967
103 21288
104 21610
105 21272
106 21590
107 21907
108 22226

109 22547
110 22213
111 22531
112 22849
113 23167
114 23487
115 23807
116 23471
117 23788
118 24106
119 24424
120 24745
121 25067
122 24729
123 25047
124 25364
125 25684
126 26005
127 25672
128 25987
129 26305
130 26624
131 26943
132 27265
133 26930
134 27247

135 27564
136 27882
137 28202
138 27871
139 28186
140 28505
141 28824
142 29140
143 29463
144 29127
145 29444
146 29764
147 30082
148 30400
149 30069
150 30387
151 30702
152 31021
153 31341
154 31660
155 31328
156 31645
157 31962
158 32280
159 32598

1139
1474
1842
2418
3019
3650
2408
2741
3087
3637
4021
3350
3674
4003
4346
6866
5258
4612
4935
5264
5606
7780
5553
5874
6197
6526

Declaration (ShiftedTuranLP.*)

Formalized statement / role

Axioms

bessel_first_telescoping

Pr−1
(−1)j (J2j + J2j+2 ) = J0 − (−1)r J2r (over Z)
Pj=0
j
m
j

⊆ {propext, Quot.sound}

bessel_second_telescoping

(−1) (J2m−1 + J2m+1 ) = (−1) J2j+1 − J1 (over ⊆ {propext, Quot.sound}
m=1

Z)
Pr−1
4 m=1 m(r2 − m2 ) = r2 (r2 − 1)
⊆ {propext, Quot.sound}
Pr−1
(−1)m (J2m+1 + J2m+3 ) = J1 − (−1)r J2r+1 (over ⊆ {propext, Quot.sound}
m=0
Z)
Pm−1
bessel_odd_second_telescoping
(−1)j+1 (J2j+2 + J2j+4 ) = (−1)m J2m+2 − J2
⊆ {propext, Quot.sound}
j=0
sum_m_r2_sub_m2
bessel_odd_first_telescoping

sum_odd_telescoping
even_laguerre_ode_identity
odd_laguerre_ode_identity
unified_cross_term_expansion
amgm_five_term_factor
amgm_five_term_pos
ode_coeff_upper_bound
cbrt320_bracket
sqrt320_bracket
volterra_margin_nu320
nu320_asymptotic_sum_cert
zero_exhaustion_all_real
rouche_margin_s5_s8

Pr−1

2 j=1 (2j +1)(r(r +1)−j(j +1)) = (r −1)r(r +1)(r +2)
Cleared-denominator identity for H2r,0 (Lemma 2.4)
Cleared-denominator identity for H2r+1,1 (Lemma 2.4)
Exact V, Jν cross-term expansion in Theorem 4.2 Step 3
1 + 4X 5 − 5X 4 = (1 − X)2 (1 + 2X + 3X 2 + 4X 3 )
Positivity of 1 + 4X 5 − 5X 4 for rational 0 < X < 1
ν 2 (8ντ + 4τ 2 + 1) ≤ (8ντ + 1)(ν + τ )2 (ν, τ ≥ 0)
(683990/105 )3 < 320 < (683991/105 )3
(1788854/105 )2 < 320 < (1788855/105 )2
15/1265 < 39989/106 (Volterra sign-change margin)
156 + 846 + 2446 < 3466 (Uϵ (320) < −18/104 )
Abstract counting lemma: ≥ 2k real ∧ = 2k total =⇒
all real
Rational margin checks for Φ5 (R34 ) < Ψ(R34 ) and
Φ8 (R101 ) < Ψ(R101 )

⊆ {propext, Quot.sound}
⊆ {propext, Quot.sound}
⊆ {propext, Quot.sound}
⊆ {propext, Quot.sound}
⊆ {propext, Quot.sound}
⊆ {propext, Quot.sound}
⊆ {propext, Quot.sound}
⊆ {propext, Quot.sound}
⊆ {propext, Quot.sound}
⊆ {propext, Quot.sound}
⊆ {propext, Quot.sound}
⊆ {propext, Quot.sound}
⊆ {propext, Quot.sound}

References
[1] J. Borcea and P. Brändén, Pólya-Schur master theorems for circular domains and their
boundaries, Ann. of Math. (2) 170 (2009), no. 1, 465-492.
[2] G. Boros and V. H. Moll, Irresistible Integrals: Symbolics, Analysis and Experiments in the
Evaluation of Integrals, Cambridge University Press, Cambridge, 2004.

19


[3] P. Brändén, Iterated sequences and the geometry of zeros, J. Reine Angew. Math. 658 (2011),
115-131. arXiv:0909.1927.
[4] T. Craven and G. Csordas, Jensen polynomials and the Turán and Laguerre inequalities, Pacific
J. Math. 136 (1989), no. 2, 241-260.
[5] T. Craven and G. Csordas, Composition theorems, multiplier sequences and complex zero
decreasing sequences, in Value Distribution Theory and Related Topics, Adv. Complex Anal.
Appl. 3, Kluwer, Boston, MA, 2004, 131-166.
[6] S. Fisk, Questions about determinants and polynomials, preprint (2008), arXiv:0808.1850.
[7] B. Ja. Levin, Distribution of Zeros of Entire Functions, Revised ed., Transl. Math. Monogr. 5,
Amer. Math. Soc., Providence, RI, 1980.
[8] P. R. W. McNamara and B. E. Sagan, Infinite log-concavity: developments and conjectures,
Adv. in Appl. Math. 44 (2010), no. 1, 1-15.
[9] G. Pólya and J. Schur, Über zwei Arten von Faktorenfolgen in der Theorie der algebraischen
Gleichungen, J. Reine Angew. Math. 144 (1914), 89-113.
[10] R. P. Stanley, Log-concave and unimodal sequences in algebra, combinatorics, and geometry,
Ann. New York Acad. Sci. 576 (1989), 500-535.
[11] D. G. Wagner, Multivariate stable polynomials: theory and applications, Bull. Amer. Math.
Soc. (N.S.) 48 (2011), no. 1, 53-84.
[12] G. N. Watson, A Treatise on the Theory of Bessel Functions, 2nd ed., Cambridge University
Press, Cambridge, 1944.
[13] R. Yoshida, On some questions of Fisk and Brändén, Complex Var. Elliptic Equ. 58 (2013),
no. 7, 933-945. arXiv:1005.4218.

20
