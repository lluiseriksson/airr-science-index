# Universal Plancherel Hook-Length Resolvent, All-r Catalan-Free Half-Integer Extinction Law with Odd-Harmonic Constants, Inverse-Square Bridge, and Order-3 Alternating Hook-Parity Oscillations

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1XQA10SDPE8QXT96/](https://airr.science/papers/ARR-2026-1XQA10SDPE8QXT96/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1XQA10SDPE8QXT96/versions/v1/paper.pdf](https://airr.science/papers/ARR-2026-1XQA10SDPE8QXT96/versions/v1/paper.pdf)
- **AIRR Identifier:** `ARR-2026-1XQA10SDPE8QXT96` (`v1`) · **Date:** `2026-12-02` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Mathematics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.48/10 (3★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261xqa10sdpe8qxt96.v1](https://n2t.net/ark:/77985/a1arr20261xqa10sdpe8qxt96.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Plancherel Hook-Length Resolvent, All-r Catalan-Free Half-Integer Extinction Law with Odd-Harmonic Constants, Inverse-Square Bridge, and Order-3 Alternating Hook-Parity Oscillations. AIRR.SCIENCE, ARR-2026-1XQA10SDPE8QXT96 (v1). https://airr.science/papers/ARR-2026-1XQA10SDPE8QXT96/

```bibtex
@article{arr_2026_1xqa10sdpe8qxt96,
  author  = {Lluis Eriksson},
  title   = {{Universal Plancherel Hook-Length Resolvent, All-r Catalan-Free Half-Integer Extinction Law with Odd-Harmonic Constants, Inverse-Square Bridge, and Order-3 Alternating Hook-Parity Oscillations}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1XQA10SDPE8QXT96 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1XQA10SDPE8QXT96/},
}
```

## Abstract

Building on the exact finite-n hook-length multiplicity formula of Han and Xiong (arXiv:2611.40999) for Plancherel-random integer partitions λ⁽²⁾_n, we introduce the universal hook-length resolvent R_n(z):= E[∑_(square ∈ λ⁽²⁾_n) (h_square² - z)⁻¹] and prove four sharp structural and asymptotic theorems. First, via a closed-form Lagrange divided-difference evaluation, we establish an exact finite-n formula for R_n(z) valid for all z ∈ C∖{1²,2²,…,n²}, yielding exact closed formulas for all negative even hook-power moments W_n^(r):= E[∑_square h_square^(-(2r+2))] in terms of complete homogeneous symmetric polynomials h_r(1⁻²,…,m⁻²). Second, at z=0 we uncover an exact inverse-square bridge W_n:= E[∑_square h_square⁻²] = ½F_n + ½∑_(k=1)ⁿ F_k/k connecting inverse-square hook sums directly to expected distinct parts F_n, yielding an order-5 inhomogeneous recurrence with identically vanishing coefficient sum, the sharp expansion W_n = 16/π²√n - 1/4log n + C_W - (log n)/16π²√n + O(n^(-1/2)), and exact half-amplitude leading oscillation -(e⁸cos(8√n+π/4))/1024π^(3/2)n^(7/4). Third, at every half-integer squared spectral point z = (r-½)² (r ∈ Z_(≥ 1)), every Catalan and double-factorial factor cancels identically, yielding a rational Catalan-free finite sum and a sharp universal asymptotic law \begin{multline*} R_n\Bigl(\bigl(r-\tfrac{1}{2}\bigr)^2\Bigr) = 2\,\delta_{r,1}\sqrt{n} - \frac{1}{4}\log n - \frac{\gamma}{2} - \log 2 + H_r^{\mathrm{odd}} - \frac{r}{2r-1} \\ + \frac{8\,\delta_{r,1} - (2r-1)}{32\sqrt{n}} + O_r\!\left(n^{-3/4}\right) \end{multline*} with H_r^(odd):= ∑_(k=1)^r (2k-1)⁻¹: the √n term is extinguished identically for every r ≥ 2, matching both a telescoping Bufetov-density identity and an explicit indicial-root flip θ=+½ ↦ -½ between 1-term monomial Zeilberger order-4 recurrences at r=1 and r=2. Fourth, for the alternating hook-parity statistic Δ_n:= E[∑_square(-1)^(h_square-1)], all double-Catalan weights collapse via the central-binomial second-moment identity to a single-Catalan sum governed by a 1-term monomial Zeilberger order-3 recurrence, a zero-logarithm algebraic series 2/π(n^(1/2)+17/128n^(-1/2)+159/32768n^(-3/2)-13831/4194304n^(-5/2)+⋯)-1/8, and an exact O(n⁻¹) oscillation +e⁸/(256π n)cos(8√n)+O(n^(-3/2)) proved directly from the Wigner semicircle representation and the multi-term Fej\'er Laguerre expansion. We also prove an elementary deterministic Durfee-square upper bound on E[d(λ^(β)_n)] for all β ≥ 0 and verify all algebraic, recurrence, and rational certificates independently in standalone Lean~4.36.0 (14 theorems, zero sorry, zero Classical.choice) and pure-Q Python.

## Full Text

AIRR.SCIENCE | ARR-2026-1XQA10SDPE8QXT96 | v1
Universal Plancherel Hook-Length Resolvent, All-r
Catalan-Free Half-Integer Extinction Law with
Odd-Harmonic Constants, Inverse-Square Bridge,
and Order-3 Alternating Hook-Parity Oscillations
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 2, 2026
Abstract
Building on the exact ﬁnite-n hook-length multiplicity formula of Han and Xiong
(arXiv:2611.40999) for Plancherel-random integer partitions λ(2)
n , we introduce the univer-
sal hook-length resolvent Rn(z) := E
P
□∈λ(2)
n (h2
□−z)−1
and prove four sharp structural
and asymptotic theorems. First, via a closed-form Lagrange divided-diﬀerence evaluation,
we establish an exact ﬁnite-n formula for Rn(z) valid for all z ∈C \ {12, 22, . . . , n2}, yielding
exact closed formulas for all negative even hook-power moments W (r)
n
:= E
P
□h−(2r+2)
□

in
terms of complete homogeneous symmetric polynomials hr(1−2, . . . , m−2). Second, at z = 0
we uncover an exact inverse-square bridge Wn := E
P
□h−2
□

= 1
2Fn + 1
2
Pn
k=1 Fk/k con-
necting inverse-square hook sums directly to expected distinct parts Fn, yielding an order-5
inhomogeneous recurrence with identically vanishing coeﬃcient sum, the sharp expansion
Wn = 16
π2
√n−1
4 log n+CW −
log n
16π2√n +O(n−1/2), and exact half-amplitude leading oscillation
−e8 cos(8√n+π/4)
1024π3/2n7/4
. Third, at every half-integer squared spectral point z = (r −1
2)2 (r ∈Z≥1),
every Catalan and double-factorial factor cancels identically, yielding a rational Catalan-free
ﬁnite sum and a sharp universal asymptotic law
Rn
r −1
2
2
= 2 δr,1
√n −1
4 log n −γ
2 −log 2 + Hodd
r
−
r
2r −1
+ 8 δr,1 −(2r −1)
32√n
+ Or

n−3/4
with Hodd
r
:= Pr
k=1(2k −1)−1: the √n term is extinguished identically for every r ≥2,
matching both a telescoping Bufetov-density identity and an explicit indicial-root ﬂip θ =
+ 1
2 7→−1
2 between 1-term monomial Zeilberger order-4 recurrences at r = 1 and r = 2.
Fourth, for the alternating hook-parity statistic ∆n := E
P
□(−1)h□−1
, all double-Catalan
weights collapse via the central-binomial second-moment identity to a single-Catalan sum
governed by a 1-term monomial Zeilberger order-3 recurrence, a zero-logarithm algebraic
series 2
π
n1/2+ 17
128n−1/2+ 159
32768n−3/2−13831
4194304n−5/2+· · ·

−1
8, and an exact O(n−1) oscillation
+
e8
256πn cos(8√n) + O(n−3/2) proved directly from the Wigner semicircle representation and
the multi-term Fejér Laguerre expansion. We also prove an elementary deterministic Durfee-
square upper bound on E[d(λ(β)
n )] for all β ≥0 and verify all algebraic, recurrence, and
rational certiﬁcates independently in standalone Lean 4.36.0 (14 theorems, zero sorry, zero
Classical.choice) and pure-Q Python.
1
Introduction
Let P(n) denote the set of integer partitions of n ≥1. For λ ∈P(n) and a cell □= (i, j) of
its Young diagram, let h□= λi + λ′
j −i −j + 1 be its hook length, and let fλ = n!/ Q
□∈λ h□
1


be the number of standard Young tableaux of shape λ given by the Frame–Robinson–Thrall
hook-length formula [3]. The β-Plancherel probability measure on P(n) (β ≥0) is deﬁned by [1]
P(β)
n (λ) :=
fβ
λ
P
µ∈P(n) fβ
µ
,
(1)
interpolating between the uniform measure (β = 0), the Gelfand measure (β = 1), and the
canonical Plancherel measure P(2)
n (λ) = f2
λ/n! (β = 2).
Hook-length observables under the
Plancherel measure play a central role in asymptotic representation theory, random partitions,
and Seiberg–Witten geometry [5, 12, 6, 10, 7, 9].
Let dh(λ) := #{□∈λ : h□= h} denote the number of boxes of hook length h, so that d(λ) :=
d1(λ) counts the corners (equivalently, distinct part sizes) of λ, and write F (h)
n
:= E[dh(λ(2)
n )] and
Fn := F (1)
n . Bufetov [2] proved that dh(λ(2)
n )/√n →
32h2
(4h2−1)π2 in probability for each ﬁxed h ≥1.
Recently, Han and Xiong [4] established the remarkable exact ﬁnite-n formula
F (h)
n
=
n
X
m=h
(−1)m−h
n
m

h2(m + 1)!
m(m −h)!(m + h)! Cm−1Cm
(1 ≤h ≤n),
(2)
where Ck =
1
k+1
2k
k

is the k-th Catalan number, together with an order-4 inhomogeneous recur-
rence and complete asymptotic expansion for Fn,
Fn = 32
3π2
√n −1
2 + 3 log n + 6γ + 36 log 2 + 29
24π2√n
+ O
n−3/2 log n

,
(3)
whose leading oscillatory term is −e8 cos(8√n+π/4)
512π3/2n7/4
.
Whereas Han and Xiong [4] analyze F (h)
n
at ﬁxed individual hook lengths h and the linear
hook-length sum E[P
□h□] (recovering Schachinger [9]), equation (2) encodes the entire spectral
distribution of squared hook lengths h2
□simultaneously. In this paper we pass from ﬁxed-h counts
to global spectral functionals of {h2
□: □∈λ(2)
n } and uncover four sharp algebraic and analytic
phenomena invisible at any ﬁxed h:
1. Universal hook-length resolvent and negative even hook-power moments (The-
orem 2.2). Summing (2) against (h2 −z)−1 collapses the inner h-sum via an explicit
Lagrange divided-diﬀerence identity on {02, 12, . . . , m2}, giving the exact ﬁnite-n formula
Rn(z) := E

X
□∈λ(2)
n
1
h2
□−z

=
n
X
m=1
(−1)m−1
n
m
Λm−1
m! m
m
Y
j=1
1
1 −z/j2
for all z ∈C \ {12, . . . , n2}, where Λm−1 := 1
2(m + 1) Cm−1Cm = (2m−2)!(2m)!
2 (m−1)! (m!)3 . Expanding
around z = 0 gives exact closed formulas for every negative even hook-power moment
W (r)
n
:= E[P
□h−(2r+2)
□
] (r ≥0).
2. Exact inverse-square bridge to Fn (Theorem 2.3).
At z = 0, the observable
Wn := Rn(0) = E[P
□h−2
□] satisﬁes the exact ﬁnite-sum bridge Wn = 1
2Fn + 1
2
Pn
k=1 Fk/k
and an order-5 inhomogeneous recurrence LW [W](n) = 1 with identically vanishing polyno-
mial coeﬃcient sum, proved both via an explicit operator factorization from Han–Xiong’s
order-4 recurrence and via a 1-term monomial Zeilberger certiﬁcate. Unlike Fn (which
has constant subleading shift −1
2 and no log n term), Wn acquires a −1
4 log n subleading
term, leading coeﬃcient 16
π2
√n, exact O(n−1/2 log n) correction −
log n
16π2√n, and exact half-
amplitude leading oscillation −e8 cos(8√n+π/4)
1024π3/2n7/4 .
2


3. All-r Catalan-free half-integer family, exact √n-extinction, and universal odd-
harmonic constants (Theorem 3.1).
Evaluating Rn(z) at any half-integer squared
point z = (r −1
2)2 (r ∈Z≥1) causes every Catalan and double-factorial factor in Λm−1
to cancel identically against Qm
j=1(1 −(r −1
2)2/j2). The resulting rational Laguerre-type
ﬁnite sum admits an exact 1D Laguerre-polynomial integral representation for all r ≥1,
yielding the universal asymptotic law
Rn
r −1
2
2
= 2 δr,1
√n −1
4 log n −γ
2 −log 2 + Sr + 8 δr,1 −(2r −1)
32√n
+ Or
n−3/4
,
where Sr := Hodd
r
−
r
2r−1 = Pr−1
k=1
2k
(2k−1)(2k+1) and Hodd
r
:= Pr
k=1
1
2k−1 is the r-th odd
harmonic number. Strikingly, the √n growth present at r = 1 (2√n) is extinguished iden-
tically for every r ≥2, leaving a pure −1
4 log n divergence shifted by Sr.
We conﬁrm
this extinction by three independent routes: (i) the 1D Laguerre integral and logarith-
mic derivative at m = 0, (ii) an exact telescoping identity for the Bufetov density series
P
h≥1
32h2
(4h2−1)π2
4
4h2−(2r−1)2 = 2 δr,1, and (iii) explicit order-4 inhomogeneous recurrences
with 1-term monomial Zeilberger certiﬁcates [8] at r = 1 and r = 2 whose indicial roots
ﬂip cleanly from θ ∈{0, + 1
2} to θ ∈{0, −1
2}.
4. Order-3 alternating hook-parity collapse and O(n−1) oscillations (Theorem 4.1).
For the signed hook-parity imbalance ∆n := E[P
□(−1)h□−1] = Pn
h=1(−1)h−1F (h)
n , the
central-binomial second-moment identity cancels one full Catalan factor, collapsing ∆n =
Pn
m=1(−1)m−1n
m
 4m−1Cm−1
m!
. Consequently, ∆n satisﬁes an order-3 inhomogeneous recur-
rence L∆[∆](n) = 1 certiﬁed by a 1-term monomial Zeilberger identity, has a zero-logarithm
formal algebraic series
∆smooth
n
= 2
π

n1/2 + 17
128n−1/2 +
159
32768n−3/2 −
13831
4194304n−5/2 + · · ·

−1
8,
and displays an exact O(n−1) oscillation +
e8
256πn cos(8√n)+O(n−3/2)—a full n3/4 stronger
than the n−7/4 oscillation of Fn and Wn—proved from ﬁrst principles via the Wigner
semicircle integral for Cm−1 and the multi-term Fejér Laguerre expansion [11].
Finally, in Section 5 we prove an elementary deterministic Durfee-square and triangular-
sum bound d(λ) ≤min

2D(λ), ⌊(√1 + 8n −1)/2⌋
	
≤
√
2n yielding a ﬁnite-n upper envelope
on E[d(λ(β)
n )] for all β ≥0 alongside exact rational small-n β-monotonicity certiﬁcates, and
Section 6 documents our dual formal veriﬁcation in Lean 4.36.0 (14 theorems, zero sorry, zero
Classical.choice) and pure-Q Python.
2
Universal Hook-Length Resolvent and Inverse-Square Bridge
2.1
Exact Lagrange divided-diﬀerence evaluation of the resolvent
We begin with the elementary divided-diﬀerence lemma that collapses the h-summation in (2).
Lemma 2.1 (Symmetric divided-diﬀerence identity on squares). For every integer m ≥1 and
every complex number z ∈C \ {12, 22, . . . , m2},
m
X
h=1
(−1)m−h
h2
(m −h)!(m + h)!
1
h2 −z = (−1)m−1
2 (m!)2
m
Y
j=1
1
1 −z/j2 .
(4)
3


Proof. Consider the function gz(x) := (x−z)−1 at the m+1 distinct nodes xh := h2 (0 ≤h ≤m)
for z /∈{0, 12, . . . , m2}. By induction on k ≥1, the k-th divided diﬀerence satisﬁes
gz[x0, x1, . . . , xk] =
(−1)k
Qk
j=0(xj −z)
,
since at the induction step (x0 −z) −(xk −z) = −(xk −x0) cancels the denominator (xk −x0)
and introduces a single minus sign. On the other hand, the Lagrange representation of the m-th
divided diﬀerence gives
gz[02, 12, . . . , m2] =
m
X
h=0
1
(h2 −z) Q
0≤j≤m
j̸=h
(h2 −j2).
For h = 0, Qm
j=1(0 −j2) = (−1)m(m!)2. For 1 ≤h ≤m, separating j < h and j > h gives
Y
0≤j≤m
j̸=h
(h2 −j2) = h2
h−1
Y
j=1
(h−j)(h+j)·(−1)m−h
m
Y
j=h+1
(j −h)(j +h) = (−1)m−h (m −h)!(m + h)!
2
.
Substituting these weights into the Lagrange identity yields
(−1)m
(−z) Qm
j=1(j2 −z) =
(−1)m
(−z)(m!)2 + 2
m
X
h=1
(−1)m−h
(m −h)!(m + h)! (h2 −z).
Since h2/(h2 −z) = 1 + z/(h2 −z) and Pm
h=1(−1)m−h
2
(m−h)!(m+h)! = (−1)m−1
(m!)2
(the h = 0 term of
Pm
h=−m(−1)m−h 2m
m−h

= 0 divided by (2m)!), multiplying the previous display by z/2 gives
m
X
h=1
(−1)m−h
(m −h)!(m + h)!

h2
h2 −z −1

= (−1)m−1
2(m!)2
 
1
Qm
j=1(1 −z/j2) −1
!
.
Cancelling the −1 contributions from both sides yields (4) for all z /∈{0, 12, . . . , m2}, and
hence also at z = 0 by continuity of both sides (where the z = 0 evaluation recovers
Pm
h=1
(−1)m−h
(m−h)!(m+h)! = (−1)m−1
2(m!)2 ).
Theorem 2.2 (Universal Plancherel hook-length resolvent and negative even moments). Let
n ≥1 and deﬁne the Catalan-weighted amplitude
Λm−1 := 1
2(m + 1) Cm−1Cm = (2m −2)!(2m)!
2 (m −1)! (m!)3
(m ≥1).
(5)
(a) For every z ∈C \ {12, 22, . . . , n2},
Rn(z) := E

X
□∈λ(2)
n
1
h2
□−z

=
n
X
m=1
(−1)m−1
n
m
Λm−1
m! m
m
Y
j=1
1
1 −z/j2 .
(6)
(b) For every integer r ≥0, the negative even hook-power moment W (r)
n
:= E
P
□∈λ(2)
n h−(2r+2)
□

satisﬁes the exact ﬁnite-n formula
W (r)
n
=
n
X
m=1
(−1)m−1
n
m
(m + 1) Cm−1Cm
2 m! m
hr
 1
12 , 1
22 , . . . , 1
m2

,
(7)
where hr(x1, . . . , xm) := P
1≤i1≤···≤ir≤m xi1 · · · xir is the r-th complete homogeneous sym-
metric polynomial (h0 ≡1).
4


Proof. For (a), every box of λ ∈P(n) has 1 ≤h□≤n, so Rn(z) = Pn
h=1
F (h)
n
h2−z. Substituting (2)
and interchanging the ﬁnite sums over 1 ≤h ≤m ≤n yields
Rn(z) =
n
X
m=1
n
m
(m + 1)! Cm−1Cm
m
m
X
h=1
(−1)m−h
h2
(m −h)!(m + h)!
1
h2 −z .
Applying Lemma 2.1 turns the inner sum into
(−1)m−1
2(m!)2
Qm
j=1(1 −z/j2)−1.
Noting that
(m+1)! Cm−1Cm
2(m!)2m
= (m+1)Cm−1Cm
2 m! m
= Λm−1
m! m establishes (6).
For (b), for |z| < 1 we have the absolutely convergent Taylor expansions (h2 −z)−1 =
P∞
r=0 h−(2r+2)zr and Qm
j=1(1 −z/j2)−1 = P∞
r=0 hr(1−2, . . . , m−2) zr. Extracting the coeﬃcient
of zr on both sides of (6) yields (7).
2.2
The inverse-square bridge at z = 0
Setting r = 0 in (7) gives a striking exact relation between the expected sum of inverse squared
hook lengths Wn := W (0)
n
= Rn(0) and the expected number of distinct parts Fn.
Theorem 2.3 (Exact inverse-square bridge, order-5 recurrence, and asymptotics of Wn). Let
Wn := E
P
□∈λ(2)
n h−2
□

for n ≥1 (with W0 := F0 := 0).
(a) (Exact bridge to Fn.) For every n ≥1,
Wn = 1
2Fn + 1
2
n
X
k=1
Fk
k ,
equivalently
2n (Wn −Wn−1) = (n + 1)Fn −nFn−1.
(8)
(b) (Exact order-5 recurrence.) For every n ≥1, Wn satisﬁes the order-5 inhomogeneous linear
recurrence LW [W](n) := P5
j=0 wj(n) Wn+j = 1, where
w0(n) = −n4 −10n3 −35n2 −50n −24,
w1(n) = 5n4 + 44n3 + 121n2 + 94n −24,
w2(n) = −10n4 −92n3 −255n2 −131n + 228,
w3(n) = 10n4 + 112n3 + 437n2 + 668n + 288,
w4(n) = −5n4 −74n3 −418n2 −1081n −1093,
w5(n) = n4 + 20n3 + 150n2 + 500n + 625 = (n + 5)4,
whose polynomial coeﬃcient sum vanishes identically: P5
j=0 wj(n) ≡0.
(c) (Complete leading, logarithmic, and oscillatory asymptotics.) As n →∞,
Wn = 16
π2
√n −1
4 log n + CW −
log n
16π2√n + O
n−1/2
,
(9)
where the constant CW is given by the absolutely convergent series
CW = −1
4 −γ
4 + 16
3π2 ζ
 1
2

+ 1
2
∞
X
k=1
Fk −32
3π2
√
k + 1
2
k
= −0.7886078 . . . ≈−0.789,
(10)
and, deﬁning the oscillatory residual W osc
n
:= Wn −W smooth
n
relative to the smooth asymp-
totic series W smooth
n
induced via (8) from the Han–Xiong smooth-plus-oscillatory decompo-
sition of Fn [4, Theorem B], the leading oscillation of Wn has exactly half the amplitude of
Fn:
W osc
n
= −e8 cos
8√n + π
4

1024 π3/2 n7/4
+ O
n−9/4
.
(11)
5


Proof. (a) From (7) at r = 0 and Fn = Pn
m=1(−1)m−1n
m
 Cm−1Cm
m!
[4], write am := Cm−1Cm
m!
.
Then Wn = Pn
m=1(−1)m−1n
m
 m+1
2m am = 1
2Fn + 1
2
Pn
m=1(−1)m−1n
m
 am
m . Using the elementary
binomial identity Pn
k=m
1
k
 k
m

=
1
m
n
m

(veriﬁed by induction on n, since
1
m
n
m

−1
m
n−1
m

=
1
m
n−1
m−1

= 1
n
n
m

), we interchange the sums:
n
X
k=1
Fk
k =
n
X
k=1
1
k
k
X
m=1
(−1)m−1
 k
m

am =
n
X
m=1
(−1)m−1am
n
X
k=m
1
k
 k
m

=
n
X
m=1
(−1)m−1
n
m
am
m ,
which proves both forms of (8).
(b) Direct polynomial addition gives P5
j=0 wj(n) = 0 (Lean 4.36.0 Theorem 3). Deﬁning
the partial sums cj(n) := P5
r=j wr(n) for 1 ≤j ≤5, summation by parts rewrites LW [W](n) =
P5
j=1 cj(n)(Wn+j −Wn+j−1). Remarkably, every cj(n) is divisible by (n+j) in Z[n], with explicit
cubic quotients qj(n) := cj(n)/(n + j) given by
q1(n) = n3 + 9n2 + 26n + 24,
q2(n) = −4n3 −26n2 −34n + 24,
q3(n) = 6n3 + 40n2 + 49n −60,
q4(n) = −4n3 −38n2 −116n −117,
q5(n) = n3 + 15n2 + 75n + 125.
Substituting the bridge (8), 2(n+j)(Wn+j −Wn+j−1) = (n+j +1)Fn+j −(n+j)Fn+j−1, converts
LW [W](n) into an exact linear combination of Fn, . . . , Fn+5:
LW [W](n) = 1
2
5
X
j=1
qj(n)
(n + j + 1)Fn+j −(n + j)Fn+j−1

.
By [4, Proposition 2.4], Fn satisﬁes the order-4 recurrence LF [F](n) := P4
i=0 pi(n)Fn+i = −2
for all n ≥0, where p0(n) = −(n + 1)(n + 2)(n + 3), p1(n) = (4n −5)(n + 2)(n + 3), p2(n) =
−(6n2+7n−16)(n+3), p3(n) = 4n3+29n2+73n+72, and p4(n) = −(n+4)2(n+5). Matching all
six polynomial coeﬃcients of Fn+m (0 ≤m ≤5) yields the exact universal operator factorization
(certiﬁed for all n ∈Z in Lean 4.36.0 Theorem 4)
LW [W](n) = n + 4
2
LF [F](n) −n + 5
2
LF [F](n + 1) = n + 4
2
(−2) −n + 5
2
(−2) = 1.
Independently, writing Wn = Pn
m=1 TW (n, m) from (7) (r = 0), creative telescoping certiﬁes
LW [TW ](n, m) = GW (n, m + 1) −GW (n, m) via the 1-term monomial Zeilberger certiﬁcate
GW (n, m) := −m5
n+5TW (n + 5, m), which reduces to a bivariate identity of degree ≤9 in n and
≤5 in m (certiﬁed in Python Module M3) and telescopes to −GW (n, 1) =
1
n+5 · (n + 5) = 1.
In the forward-diﬀerence basis ∆f(n) = f(n + 1) −f(n), LW = (n + 5)4∆5 + (26n3 + 332n2 +
1419n + 2032)∆4 + (16n3 + 265n2 + 1344n + 2166)∆3 + (48n2 + 387n + 784)∆2 + (12n + 49)∆,
whose leading indicial polynomial on nθ is 4θ(4θ2 −1) (roots θ ∈{0, + 1
2, −1
2}) and which maps
c log n to (12 −48 + 32)c + O(n−1) = −4c + O(n−1), forcing c = −1
4 to match the right-hand
side 1.
(c) Substitute the Han–Xiong expansion (3) directly into (8). Write rk := Fk −32
3π2
√
k + 1
2 =
log k
8π2√
k + O(k−1/2). By Euler–Maclaurin summation,
n
X
k=1
1
√
k
= 2√n + ζ
 1
2

+
1
2√n + O(n−3/2),
n
X
k=1
1
k = log n + γ + O(n−1).
Since rk/k = O(k−3/2 log k), the series P∞
k=1 rk/k converges absolutely with tail
1
2
∞
X
k=n+1
rk
k =
1
16π2
∞
X
k=n+1
log k
k3/2 + O(n−1/2) =
log n
8π2√n + O(n−1/2).
6


Combining 1
2Fn =
16
3π2
√n −1
4 +
log n
16π2√n + O(n−1/2) with
1
2
n
X
k=1
Fk
k = 32
3π2
√n −1
4 log n −γ
4 + 16
3π2 ζ
 1
2

+ 1
2
∞
X
k=1
rk
k −log n
8π2√n + O(n−1/2)
gives
 16
3π2 +
32
3π2
√n =
16
π2
√n, logarithmic term −1
4 log n, exact constant (10), and
1
16π2 −
1
8π2
 log n
√n = −
log n
16π2√n, proving (9). For (11), Han and Xiong [4, Theorem B] establish the full
smooth-plus-oscillatory decomposition Fk = F smooth
k
−e8 cos(8
√
k+π/4)
512π3/2k7/4
+ O(k−9/4). Summing the
oscillatory residual against
1
2k produces a convergent constant 1
2
P∞
k=1 F osc
k
/k (absorbed into CW
within W smooth
n
) minus a tail P
k>n
cos(8
√
k+π/4)
k11/4
plus O(n−9/4); summation by parts against the
discrete antiderivative of e8i
√
k (whose phase increment is 8(
√
k + 1 −
√
k) ∼4/
√
k) gains an
extra factor k1/2 in the denominator, bounding the summed oscillation by O(n−9/4). Thus the
leading oscillation of W osc
n
:= Wn −W smooth
n
arises solely from 1
2F osc
n , establishing (11).
3
All-r Catalan-Free Half-Integer Family and √n-Extinction
Evaluating the universal resolvent (6) at any squared half-integer z = (r−1
2)2 (r ∈Z≥1) produces
a complete cancellation of all Catalan numbers and double factorials, revealing a sharp phase
transition between r = 1 and all r ≥2.
Theorem 3.1 (All-r Catalan-free family, √n-extinction, odd-harmonic constants, and indicial
ﬂip). Let r ≥1 and n ≥1 be integers, and let Hodd
r
:= Pr
k=1
1
2k−1 denote the r-th odd harmonic
number.
(a) (Exact Catalan-free formula for all r ≥1.) For every n ≥1,
Rn
r −1
2
2
=
n
X
m=1
(−1)m−1
n
m
16m−1
m!
Fr(m),
(12)
where the rational kernel Fr(m) contains no Catalan or factorial factors:
F1(m) =
4
m(4m2 −1),
Fr(m) = (−1)r−1 4(2r −1)
m
Qr−2
j=1(2m −2j −1)
Qr
j=1(2m + 2j −1)
(r ≥2),
(13)
with the empty product for r = 2 equal to 1.
(b) (Exact √n-extinction for all r ≥2 and universal odd-harmonic asymptotic law.) Deﬁne
Sr :=
r−1
X
k=1
2k
(2k −1)(2k + 1) = Hodd
r
−
r
2r −1
(r ≥1, S1 = 0).
(14)
Then for every ﬁxed r ≥1, as n →∞,
Rn
r −1
2
2
= 2 δr,1
√n −1
4 log n −γ
2 −log 2 + Sr + 8 δr,1 −(2r −1)
32√n
+ Or
n−3/4
. (15)
Moreover, this extinction coincides with the exact Bufetov-density telescoping identity
∞
X
h=1
32h2
(4h2 −1)π2 ·
4
4h2 −(2r −1)2 = 2 δr,1
(∀r ≥1).
(16)
(c) (Order-4 recurrences, 1-term monomial Zeilberger certiﬁcates, and indicial ﬂip at r = 1, 2.)
Let T1/4(n, m) and T9/4(n, m) denote the summands of (12) at r = 1 and r = 2. Then:
7


• At r = 1 (z = 1
4), Rn( 1
4) satisﬁes L1/4[R( 1
4)](n) := P4
j=0 p(1)
j (n) Rn+j( 1
4) = 4 with
p(1)
0 (n) = 2n3 + 12n2 + 22n + 12,
p(1)
1 (n) = −8n3 −29n2 + 7n + 66,
p(1)
2 (n) = 12n3 + 47n2 + 8n −75,
p(1)
3 (n) = −8n3 −55n2 −141n −147,
p(1)
4 (n) = 2n3 + 25n2 + 104n + 144,
with 1-term monomial Zeilberger certiﬁcate G1/4(n, m) := −m3(2m+1)
n+4
T1/4(n + 4, m),
obeying L1/4[T1/4](n, m) = G1/4(n, m + 1) −G1/4(n, m).
• At r = 2 (z = 9
4), Rn( 9
4) satisﬁes L9/4[R( 9
4)](n) := P4
j=0 p(2)
j (n) Rn+j( 9
4) = 4 with
p(2)
0 (n) = −2n3 −12n2 −22n −12,
p(2)
1 (n) = 8n3 + 31n2 + 3n −54,
p(2)
2 (n) = −12n3 −53n2 −12n + 117,
p(2)
3 (n) = 8n3 + 61n2 + 151n + 125,
p(2)
4 (n) = −2n3 −27n2 −120n −176,
with 1-term monomial Zeilberger certiﬁcate G9/4(n, m) := + m3(2m+3)
n+4
T9/4(n + 4, m),
obeying L9/4[T9/4](n, m) = G9/4(n, m + 1) −G9/4(n, m).
• Both operators satisfy P4
j=0 p(r)
j (n) ≡0, yielding the exact indicial equations
16θ(2θ−1) = 0
(r = 1 : θ ∈{0, + 1
2}),
−16θ(2θ+1) = 0
(r = 2 : θ ∈{0, −1
2}),
and both map c log n to −16c + O(n−1) = 4, uniquely forcing c = −1
4.
Proof. (a) Write a := 2r −1 ≥1 so z = a2/4. For every m ≥1,
m
Y
j=1

1 −a2
4j2

=
1
4m(m!)2
m
Y
j=1
(2j −a)(2j + a).
Using (2k)! = 2kk!(2k −1)!! for k = m −1 and k = m, equation (5) simpliﬁes identically to
Λm−1 = (2m −2)!(2m −1)! m
(m −1)! (m!)3
= 4m−1 (2m −3)!! (2m −1)!!
(m!)2
,
(17)
with (−1)!! := 1. Hence the m-th factor in (6) satisﬁes
Λm−1
Qm
j=1(1 −a2/(4j2)) = 4 · 16m−1 · (2m −3)!! (2m −1)!!
Qm
j=1(2j −a)(2j + a).
(18)
We verify the cancellation of odd double factorials for r = 1 and r ≥2:
• For r = 1 (a = 1): Qm
j=1(2j −1) = (2m −1)!! and Qm
j=1(2j + 1) = (2m + 1)(2m −1)!!.
Thus
(2m −3)!! (2m −1)!!
(2m −1)!! (2m + 1)(2m −1)!! =
1
(2m −1)(2m + 1) =
1
4m2 −1.
• For r ≥2 (a = 2r −1 ≥3): split Qm
j=1(2j −a) at j ≤r −1 (where 2j −a = −(2r −2j −1)
runs over the r −1 negative odd integers −(2r −3), . . . , −1) and j ≥r (where 2j −a
runs over the positive odd integers 1, 3, . . . , 2m −2r + 1).
Meanwhile Qm
j=1(2j + a) =
Qm
j=1(2j + 2r −1) = (2m+2r−1)!!
(2r−1)!!
. For m ≥r −1, the product of the ﬁrst r −1 factors of
Qm
j=1(2j −a) is (−1)r−1(2r−3)!!, and the remaining factors equal (2m−2r+1)!!; therefore
m
Y
j=1
(2j −a)(2j + a) = (−1)r−1 (2r −3)!!
(2r −1)!! (2m −2r + 1)!! (2m + 2r −1)!!
= (−1)r−1
2r −1 ·
(2m −3)!!
Qr−2
j=1(2m −2j −1)
· (2m −1)!!
r
Y
j=1
(2m + 2j −1).
8


When 1 ≤m ≤r−2, the same formula holds identically without case split: Qm
j=1(2j−a) =
(−1)m
(2r−3)!!
(2r−2m−3)!!, while Qr−2
j=1(2m −2j −1) = (−1)r−1−m(2m −3)!! (2r −2m −3)!! (since
2m −2j −1 runs from 2m −3 down to 1 for 1 ≤j ≤m −1, giving (2m −3)!!, and from −1
down to −(2r −2m −3) for m ≤j ≤r −2, giving (−1)r−1−m(2r −2m −3)!!). Multiplying
(−1)r−1 by (−1)r−1−m reproduces (−1)m, so the ratio in (18) equals (−1)r−14(2r −1) ·
16m−1
∏r−2
j=1(2m−2j−1)
∏r
j=1(2m+2j−1) for every m ≥1.
Dividing by m! m in (6) yields (12)–(13).
(b) Decompose the rational function Fr(m) into simple partial fractions:
Fr(m) = −4
m +
4 δr,1
2m −1 +
r
X
j=1
cr,j
2m + 2j −1.
(19)
Indeed, at m = 0, Gr(m) := −1
4mFr(m) satisﬁes
Gr(0) = (−1)r(2r −1)
Qr−2
j=1(−2j −1)
Qr
j=1(2j −1) = (−1)r(2r −1)(−1)r−2(2r −3)!!
(2r −1)!!
= 1,
so the residue of Fr(m) at m = 0 is identically −4 for every r ≥1. At m = −1/2 (2m = −1) for
r ≥2, the residue coeﬃcient of (2m + 1)−1 is
cr,1 = (−1)r−1 4(2r −1)
−1/2
Qr−2
j=1(−2j −2)
Qr
j=2(2j −2) = (−1)r 8(2r −1)(−2)r−2(r −1)!
2r−1(r −1)!
= 4(2r −1)
(20)
(which also holds at r = 1, since F1(m) =
4
m(4m2−1) = −4
m +
4
2m−1 +
4
2m+1 has c1,1 = 4).
Moreover, since Gr(m) = 1 −1
4
Pr
j=1
m cr,j
2m+2j−1 (for r ≥2), diﬀerentiating at m = 0 gives
G′
r(0) = −1
4
r
X
j=1
cr,j
2j −1.
On the other hand, taking the logarithmic derivative of Gr(m) = const ·
∏r−2
j=1(2m−2j−1)
∏r
j=1(2m+2j−1) at m = 0
(using Gr(0) = 1) yields in one line
G′
r(0) =
r−2
X
j=1
2
−2j −1 −
r
X
j=1
2
2j −1 = −4
r−1
X
k=1
1
2k −1 +2−
2
2r −1 = −4

Hodd
r
−
r
2r −1

= −4Sr,
where the identity Sr = Pr−1
k=1
2k
(2k−1)(2k+1) = Hodd
r
−
r
2r−1 follows immediately by summing
2k
(2k−1)(2k+1) = 1
2
1
2k−1 +
1
2k+1

over 1 ≤k ≤r −1 to obtain 1
2
Hodd
r−1 + Hodd
r
−1

= Hodd
r
−
r
2r−1.
Hence for every r ≥2,
1
16
r
X
j=1
cr,j
2j −1 = −1
4G′
r(0) = Sr.
(21)
Now substitute (19) into (12) and express each partial-fraction sum via the Laguerre poly-
9


nomial Ln(t) = Pn
m=0(−1)mn
m
 tm
m!:
n
X
m=1
(−1)m−1
n
m
 16m
m! m =
Z 16
0
1 −Ln(t)
t
dt,
(22)
n
X
m=1
(−1)m−1
n
m

16m
m! (2m + 2j −1) =
Z 1
0
u2j−21 −Ln(16u2)

du
=
1
2j −1 −
Z 1
0
u2j−2Ln(16u2) du
(j ≥1),
(23)
n
X
m=1
(−1)m−1
n
m

16m
m! (2m −1) =
Z 1
0
u−21 −Ln(16u2)

du = 2
Z 16
0
1 −Ln(t)
t3/2
dt.
(24)
We evaluate each integral as n →∞using Hilb’s uniform formula [11, Thm. 8.22.4] (N := n+ 1
2),
Ln(t) = et/2J0
2
√
Nt

+ O

t5/4n−3/4
(t ∈[0, 1]),
(25)
together with the exact identity
d
dt
Ln(t) −Ln+1(t)

= Ln(t) and the uniform bound Ln(t) −
Ln+1(t) =
t
n+1L(1)
n (t) = O(n−3/4t1/4) on [0, 16] (following from |L(1)
n (t)| ≤n+1 on [0, 1/n], Hilb’s
formula for α = 1 [11, Thm. 8.22.4] on [1/n, 1], and Fejér’s formula [11, Thm. 8.22.1] on [1, 16]):
1. For (22): split at the ﬁxed point t0 = 1. On [1, 16],
R 16
1 t−1 dt = 4 log 2, while integrating
R 16
1 t−1Ln(t) dt once by parts via Ln(t) = (Ln(t) −Ln+1(t))′ bounds both boundary values
(t = 1, 16) and
R 16
1 t−2|Ln(t)−Ln+1(t)| dt by O(n−3/4). On [0, 1], substitute (25): the error
contributes
R 1
0 t1/4n−3/4 dt = O(n−3/4), the smooth remainder
R 1
0
1−et/2
t
J0(2
√
Nt) dt =
O(n−3/4) by integration by parts with
d
dt[
√
t J1(2
√
Nt)] =
√
N J0(2
√
Nt), and rescaling
v = 2
√
Nt gives
Z 1
0
1 −J0(2
√
Nt)
t
dt = 2
Z 2
√
N
0
1 −J0(v)
v
dv
= log N + 2
Z 2
0
1 −J0(v)
v
dv −
Z ∞
2
J0(v)
v
dv

+ O(n−3/4)
= log n + 2γ + O(n−3/4),
using the Bessel–Euler identity
R 2
0
1−J0(v)
v
dv −
R ∞
2
J0(v)
v
dv = γ and log(n + 1
2) = log n +
O(n−1). Adding 4 log 2 and multiplying by −4
16 = −1
4 gives −1
4 log n−γ
2 −log 2+O(n−3/4).
2. For (23) at j = 1: split
R 1
0 Ln(16u2) du = 1
8
R 16
0 t−1/2Ln(t) dt at t0 = 1. On [1, 16], integra-
tion by parts with (Ln −Ln+1)′ gives O(n−3/4). On [0, 1], Hilb’s formula (25) gives
1
8
Z 1
0
t−1/2Ln(t) dt =
1
8
√
N
Z 2
√
N
0
J0(v) dv + O(n−3/4) =
1
8√n + O(n−3/4),
since
R ∞
0 J0(v) dv = 1 and
R 1
0 t−1/2(et/2 −1)J0(2
√
Nt) dt = O(n−3/4) by integration by
parts. Multiplying −
1
8√n by cr,1
16 = 2r−1
4
from (20) produces the exact O(n−1/2) coeﬃcient
−2r−1
32√n for every r ≥1.
3. For (23) at every j ≥2: changing variables to t = 16u2 and integrating by parts once with
Ln(t) = (Ln(t) −Ln+1(t))′ gives
Z 16
0
tj−3/2Ln(t) dt =
h
tj−3/2Ln(t) −Ln+1(t)
i16
0
−

j −3
2
 Z 16
0
tj−5/2Ln(t) −Ln+1(t)

dt = Oj
n−3/4
,
10


since tj−5/2 · t1/4 = tj−9/4 is integrable at 0 for every j ≥2. Summing the constant terms
1
16
Pr
j=1
cr,j
2j−1 = Sr from (21) establishes (15) for all r ≥2.
4. For (24) (r = 1 only): split 2
R 16
0 t−3/2(1 −Ln(t)) dt at t0 = 1. On [1, 16], 2
R 16
1 t−3/2 dt =
4(1 −1
4) = 3 and −2
R 16
1 t−3/2Ln(t) dt = O(n−3/4) by integration by parts with (Ln −
Ln+1)′. On [0, 1], substitute (25) (error
R 1
0 t−1/4n−3/4 dt = O(n−3/4)) and decompose 1 −
et/2J0(2
√
Nt) = (1 −J0(2
√
Nt)) + (1 −et/2)J0(2
√
Nt):
2
Z 1
0
1 −J0(2
√
Nt)
t3/2
dt = 8
√
N
Z ∞
0
1 −J0(v)
v2
dv −
Z ∞
2
√
N
dv
v2

+ O(n−3/4)
= 8
√
N −4 + O(n−3/4) = 8√n −4 + 2
√n + O(n−3/4),
using
R ∞
0
1−J0(v)
v2
dv =
R ∞
0
J1(v)
v
dv = 1 and
q
n + 1
2 = √n +
1
4√n + O(n−3/2). Meanwhile,
since 1−et/2
t3/2
= −1
2
√
t + O(
√
t) on [0, 1],
2
Z 1
0
1 −et/2
t3/2
J0(2
√
Nt) dt = −
Z 1
0
J0(2
√
Nt)
√
t
dt + O(n−3/4) = −1
√n + O(n−3/4).
Combining [0, 1] and [1, 16] gives 8√n −1 +
1
√n + O(n−3/4). Adding (23) at j = 1 (=
1 −
1
8√n + O(n−3/4)) cancels the −1 constant identically (conﬁrming S1 = 0) and yields
8√n +
7
8√n + O(n−3/4); multiplying by
4
16 = 1
4 gives 2√n +
7
32√n + O(n−3/4), matching
8−1
32√n in (15) (and independently conﬁrmed by the order-4 recurrence L1/4).
For the Bufetov-density check (16), let a = 2r −1 ≥1. For r = 1 (a = 1), the partial-fraction
identity
8h2
(4h2−1)2 =
1
2(2h−1)2 +
1
2(2h+1)2 +
1
2(2h−1) −
1
2(2h+1) sums over h ≥1 to 1
2 · π2
8 + 1
2
 π2
8 −1

+ 1
2 =
π2
8 , and multiplying by 16
π2 yields 2. For r ≥2 (a ≥3), the partial-fraction identity
4h2(a2 −1)
(4h2 −1)(4h2 −a2) =
a2
4h2 −a2 −
1
4h2 −1
reduces the sum to P∞
h=1
1
4h2−a2 =
1
2a
P∞
h=1
1
2h−a −
1
2h+a

=
1
2a2 (telescoping cleanly because a
is odd, with all negative odd denominators canceling all positive odd denominators up to a −2,
leaving solely 1
a), so
a2
2a2 −1
2 = 0 identically.
(c) Multiplying the Zeilberger equations L1/4[T1/4](n, m) = G1/4(n, m + 1) −G1/4(n, m) and
L9/4[T9/4](n, m) = G9/4(n, m + 1) −G9/4(n, m) by (n + 1)(n + 2)(n + 3)(n + 4)/T(n + 4, m)
reduces both to exact bivariate polynomial identities of degree ≤7 in n and ≤4 in m over
Z[n, m] (machine-certiﬁed in Lean 4.36.0 Theorem 12 and Python Module M3). Summing over
m = 1, . . . , n + 4 telescopes the right-hand side to G(n, n + 5) −G(n, 1) = −G(n, 1), since
T(n + 4, n + 5) = 0:
−G1/4(n, 1) = + 13 · 3
n + 4 · 4(n + 4)
3
= 4,
−G9/4(n, 1) = −13 · 5
n + 4 ·

−4(n + 4)
5

= 4.
Expanding L1/4 and L9/4 in the forward-diﬀerence basis ∆k gives:
L1/4 = (2n3 + 25n2 + 104n + 144)∆4 + (45n2 + 275n + 429)∆3
+ (32n2 + 209n + 348)∆2 + (16n + 51)∆,
L9/4 = (−2n3 −27n2 −120n −176)∆4 + (−47n2 −329n −579)∆3
+ (−32n2 −279n −564)∆2 + (−48n −149)∆.
11


Both ∆0 terms vanish identically. Acting on nθ isolates the leading O(nθ) coeﬃcients 32θ(θ −
1)+16θ = 16θ(2θ−1) at r = 1 (roots θ ∈{0, + 1
2}) and −32θ(θ−1)−48θ = −16θ(2θ+1) at r = 2
(roots θ ∈{0, −1
2}), while acting on c log n yields (16 −32)c = −16c and (−48 + 32)c = −16c
respectively, both forcing c = −1
4.
Table 1: Exact ﬁnite-n rational values of the Plancherel observables Fn, Wn, ∆n, and the half-
integer resolvent family Rn((r −1
2)2) for n = 1, . . . , 6, together with the exact odd-harmonic
constants Sr = Hodd
r
−
r
2r−1. Every entry matches direct partition enumeration over P(n).
n
Fn
Wn
∆n
Rn( 1
4)
Rn( 9
4)
Rn( 25
4 )
1
1
1
1
4
3
−4
5
−4
21
2
1
5
4
0
8
5
−8
35
−40
63
3
5
3
67
36
7
3
764
315
−188
189
−212
2079
4
7
4
611
288
0
368
135
−944
1485
−2608
3861
5
119
60
17543
7200
23
15
54092
17325
−461452
675675
−172
275
6
137
60
19993
7200
32
15
2407208
675675
−54728
61425
−5270168
11486475
Odd-harmonic constants Sr = Hodd
r
−
r
2r−1: S1 = 0, S2 = 2
3, S3 = 14
15, S4 = 116
105, S5 = 388
315, S6 = 4618
3465, S7 = 63814
45045,
S8 = 67048
45045.
4
Order-3 Alternating Hook-Parity Collapse and O(n−1) Oscilla-
tions
We now analyze the signed alternating hook-parity imbalance ∆n := E
P
□∈λ(2)
n (−1)h□−1
, which
counts odd hook lengths minus even hook lengths.
Theorem 4.1 (Single-Catalan collapse, order-3 Zeilberger recurrence, and O(n−1) oscillation of
∆n). For every integer n ≥1:
(a) (Single-Catalan ﬁnite-n collapse and Wigner semicircle integral.)
∆n =
n
X
m=1
(−1)m−1
n
m
4m−1Cm−1
m!
= 1
8π
Z 16
0
1 −Ln(t)
t3/2
√
16 −t dt.
(26)
(b) (Order-3 recurrence and 1-term monomial Zeilberger certiﬁcate.) Let T∆(n, m) denote the
summand in (26). Then ∆n satisﬁes the order-3 inhomogeneous recurrence L∆[∆](n) :=
P3
j=0 qj(n) ∆n+j = 1, where
q0(n) = −n2 −3n −2,
q1(n) = 3n2 −4n −20,
q2(n) = −3n2 + n + 5,
q3(n) = n2 + 6n + 9 = (n + 3)2,
with constant coeﬃcient sum P3
j=0 qj(n) ≡−8, certiﬁed universally by the 1-term mono-
mial Zeilberger certiﬁcate G∆(n, m) := −m3
n+3T∆(n + 3, m) satisfying L∆[T∆](n, m) =
G∆(n, m + 1) −G∆(n, m).
(c) (Zero-logarithm formal smooth series and exact O(n−1) cosine oscillation.)
The recur-
rence L∆[∆smooth](n) = 1 admits a unique zero-logarithm formal half-integer power series
solution with leading amplitude 2
π,
∆smooth
n
∼2
π

n1/2 + 17
128n−1/2 +
159
32768n−3/2 −
13831
4194304n−5/2 −
3314981
2147483648n−7/2 + · · ·

−1
8,
(27)
12


and as n →∞, ∆n satisﬁes the sharp asymptotic expansion
∆n = 2
π

n1/2 + 17
128n−1/2

−1
8 +
e8
256π n cos
8√n

+ O

n−3/2
.
(28)
Proof. (a) Summing (−1)h−1F (h)
n
from (2) over 1 ≤h ≤n and exchanging the ﬁnite sums gives
∆n =
n
X
m=1
(−1)m−1
n
m
(m + 1)! Cm−1Cm
m (2m)!
m
X
h=1
h2
 2m
m −h

.
By the central-binomial second-moment identity P2m
k=0(m −k)22m
k

= m · 22m−1 (obtained
by diﬀerentiating (1 + x)2m twice at x = 1 and using symmetry around k = m), we have
Pm
h=1 h2 2m
m−h

= m · 4m−1. Since (m+1)! Cm
(2m)!
=
1
m!, the Cm and (2m)! factors cancel identically,
yielding the ﬁrst equality in (26). For the integral representation, substitute the Wigner semicircle
moment identity Cm−1 =
1
2π
R 4
0 xm−1
q
4−x
x dx, rescale t = 4x ∈[0, 16] to obtain 4m−1Cm−1 =
1
8π
R 16
0 tm−1
q
16−t
t
dt, and sum Pn
m=1(−1)m−1n
m
 tm
m! = 1 −Ln(t).
(b) Multiplying L∆[T∆](n, m) = G∆(n, m+1)−G∆(n, m) by (n+1)(n+2)(n+3)/T∆(n+3, m)
yields the exact polynomial identity
3
X
j=0
qj(n)
 jY
i=1
(n + i)
!

3
Y
i=j+1
(n + i −m)

= (n + 1)(n + 2)
8(n + 3 −m)(2m −1) + m3
for all n, m ∈Z (proved universally in Lean 4.36.0 Theorem 9). Summing over m = 1, . . . , n + 3
telescopes the right-hand side to G∆(n, n + 4) −G∆(n, 1) = 0 −
−
1
n+3 · (n + 3)

= 1.
(c) In the forward-diﬀerence basis, L∆= (n+3)2∆3 +(19n+32)∆2 +(16n+17)∆−8. Since
∆0 has nonzero constant coeﬃcient −8, the unique constant solution of L∆[c] = 1 is c = −1
8 (with
no logarithmic resonance), and the homogeneous indicial equation on nθ is 16θ −8 = 0, giving
the unique power root θ = + 1
2. Substituting the formal series ∆smooth
n
= −1
8 + A P
k≥0 ckn1/2−k
(c0 = 1) into L∆[∆smooth] = 1 recursively determines the exact rational coeﬃcients c1 =
17
128,
c2 =
159
32768, c3 = −13831
4194304, c4 = −
3314981
2147483648 (certiﬁed in pure-Q Python Module M3).
To prove (28) directly from (26) to full O(n−3/2) accuracy with zero cutoﬀartifacts, ﬁx a
smooth bump function χ ∈C∞([0, 16]) with χ ≡1 on [0, 1] and χ ≡0 on [2, 16], and decompose
∆n = Iorig(n) + Iosc(n), where
Iorig(n) := 1
8π
Z 2
0
χ(t)
√16 −t
t3/2
1 −Ln(t)

dt,
Iosc(n) := 1
8π
Z 16
1
1 −χ(t)
√16 −t
t3/2
1 −Ln(t)

dt.
• Origin part Iorig(n) (t ∈[0, 2]) via 2-term Bessel–Volterra expansion: Set ν := n + 1
2 and
y(t) := e−t/2Ln(t). The Laguerre diﬀerential equation ty′′ + y′ + νy = t
4y with y(0) = 1,
y′(0) = −ν becomes, in the variable x := 2
√
νt,
d2y
dx2 + 1
x
dy
dx + y =
x2
16ν2 y,
y(0) = 1,
dy
dx(0) = 0.
Iterating the corresponding Volterra integral equation [11, §8.64] twice from y0(x) = J0(x)
yields the exact explicit decomposition
e−t/2Ln(t) = J0(x) + u1(x)
16ν2 + u2(x)
256ν4 + R3(n, t),
13


where direct diﬀerentiation using J′
0 = −J1, (xJ1)′ = xJ0, and J2 = 2
xJ1 −J0 veriﬁes the
exact ODE solutions u′′
1 + 1
xu′
1 +u1 = x2J0 and u′′
2 + 1
xu′
2 +u2 = x2u1 with u1(0) = u′
1(0) =
u2(0) = u′
2(0) = 0:
u1(x) = x3J1(x) −x2J2(x)
6
,
u2(x) = x2(−5x4 + 63x2 −168)
360
J0(x) + x(x4 −7x2 + 14)
15
J1(x),
and the Volterra–Grönwall bound on t ∈[0, 2] gives |R3(n, t)| ≤C t17/4ν−7/4 uniformly for
t ∈[0, 2]. Let g(t) := χ(t)et/2
√16−t
8π
∈C∞([0, 2]), which vanishes identically near t = 2 and
satisﬁes g(t) =
1
2π + 15
64πt+O(t2) on [0, 1]. Writing 1−Ln(t) = (1−et/2)+et/2(1−e−t/2Ln(t))
splits Iorig(n) into four pieces:
1. Volterra remainder:


R 2
0 g(t) t−3/2R3(n, t) dt


 ≤Cν−7/4 R 2
0 t11/4 dt = O(n−7/4) ⊂
O(n−3/2).
2. Second iterate u2:
In t, the leading term
−5x6
360·256ν4 J0(x) = −t3
288ν J0(2
√
νt) con-
tributes O(ν−1)
R 2
0 t3/2g(t)J0(2
√
νt) dt; one integration by parts via J0(2
√
νt) =
ν−1/2 d
dt[
√
t J1(2
√
νt)] (vanishing at t = 0, 2) yields O(ν−3/2 · ν−1/4) = O(n−7/4).
Every remaining term in u2/(256ν4) carries at least ν−3/2 and integrates directly
against t−3/2g(t) to O(n−7/4) ⊂O(n−3/2).
3. First iterate u1: Substituting x = 2
√
νt (t−3/2dt = 4ν1/2x−2dx) gives
−
Z 2
0
g(t) t−3/2 u1(2
√
νt)
16ν2
dt = −
1
24ν3/2
Z 2
√
2ν
0
g
x2
4ν
 xJ1(x) −J2(x)

dx.
Using the exact identity d
dx[xJ2(x)] = xJ1(x)−J2(x), one integration by parts (bound-
ary terms vanish at x = 0 and t = 2) yields +
1
48ν5/2
R 2
√
2ν
0
x2g′ x2
4ν

J2(x) dx. Since
x2J2(x) =
d
dx

−x2J1(x) −3xJ0(x) + 3
R x
0 J0(u) du

with antiderivative O(x3/2), a sec-
ond integration by parts bounds this integral by O(ν−7/2 R 2
√
2ν
0
x5/2 dx) = O(n−7/4) ⊂
O(n−3/2).
4. Leading Bessel term J0: Set ˜h(t) := g(t) −χ(t)
 1
2π + 15
64πt

= t2h1(t) (h1 ∈C∞([0, 2]),
vanishing near t = 2). Using
R ∞
0 t−3/2(1−J0(2
√
νt)) dt = 4√ν,
R ∞
0 t−1/2J0(2
√
νt) dt =
ν−1/2, and repeated integration by parts on [1, ∞) (where 1 −χ vanishes to inﬁnite
order at t = 1) yields
Z 2
0
g(t) t−3/21 −J0(2
√
νt)

dt
= 2
π
√ν −
15
64π√ν + Clo(χ) −
Z 2
0
t1/2h1(t) J0(2
√
νt) dt + O(n−3/2),
where Clo(χ) := −1
2π
R ∞
1 (1−χ(t))t−3/2 dt+ 15
64π
R 2
0 χ(t)t−1/2 dt+
R 2
0 ˜h(t)t−3/2 dt. For the
remaining integral, two integrations by parts using J0(2
√
νt) = ν−1/2 d
dt[
√
t J1(2
√
νt)]
and J1(2
√
νt) = −
p
t/ν d
dt[J0(2
√
νt)] convert
R 2
0 t1/2h1(t)J0(2
√
νt) dt into
−1
ν
Z 2
0
q1(t)
2
√
t +
√
t q′
1(t)

J0
2
√
νt

dt,
q1(t) := 1
2h1(t) + th′
1(t) ∈C∞([0, 2]);
its singular part splits via q1(t) = q1(0)χ(t)+t ˜q1(t) (˜q1 ∈C∞([0, 2]), vanishing near t =
2): the χ(t) piece gives −q1(0)
2ν3/2
R 2
√
2ν
0
χ( x2
4ν )J0(x) dx = O(n−3/2) (using
R ∞
0 J0(x) dx =
1 and repeated integration by parts on 1 −χ), while the remaining smooth
√
t-terms
vanish at both t = 0 and t = 2 and gain another ν−1/2 upon one further integration
by parts.
14


Expanding ν = n + 1
2 gives 2
π
q
n + 1
2 −
15
64π
√
n+ 1
2
= 2
π
n1/2 + 17
128n−1/2
+ O(n−3/2).
• Upper part Iosc(n) (t ∈[1, 16]) and exact constant cancellation: Let Chi(χ) :=
1
8π
R 16
1 (1 −
χ(t))
√16−t
t3/2
dt. Combining all n-independent constants from Iorig(n) and Iosc(n) cancels
χ(t) identically:
Chi(χ) + 1
8π
Z 2
0
χ(t)
√16 −t
t3/2
(1 −et/2) dt + Clo(χ)
= lim
ϵ→0+
 1
8π
Z 16
ϵ
√16 −t
t3/2
dt −1
2π
Z ∞
ϵ
t−3/2 dt

= −1
8.
For −1
8π
R 16
1 (1 −χ(t))
√16−t
t3/2 Ln(t) dt, we apply the 3-term Fejér–Szegő expansion [11,
Thm. 8.22.1, Eq. (8.22.2)] (equivalently obtained by applying Hankel’s expansion to the
2-term Bessel–Volterra representation on [1, 16]), uniformly for t ∈[1, 16]:
Ln(t) =
et/2
√π t1/4 n1/4
h
cos
2
√
nt −π
4

+ a1(t)
√n sin
2
√
nt −π
4

+ a2(t)
n
cos
2
√
nt −π
4
i
+ O

n−7/4
,
where a1(t), a2(t) are smooth on [1, 16]. Introducing a second smooth cutoﬀη ∈C∞([1, 16])
with η ≡1 on [1, 15] and η ≡0 on [15.5, 16] separates the interior (1 −χ)η (which vanishes
to inﬁnite order at both t = 1 and t = 15.5, so repeated integration by parts eliminates
it up to O(n−3/2) with no boundary artifact) from the upper-endpoint region t = 16 −y
(y ∈[0, 1], where (1 −χ)(1 −η) equals 1 on [0, 0.5] and vanishes to inﬁnite order at y = 1).
On y ∈[0, 1], change variables to the exact phase coordinate u := 8 −2√16 −y ∈[0, u0]
(u0 := 8 −2
√
15), a smooth diﬀeomorphism with y = 4u −1
4u2 and dy = (4 −1
2u) du. This
linearizes the phase identically to 2
√
nt = 8√n −√n u, transforming the leading Ln-term
integral into
−1
n1/4 Re

ei(8√n−π/4)
Z u0
0
u1/2 Ψ(u) e−i√n u du

,
where ρ(u) := 1 −η(16 −y(u)) ∈C∞([0, ∞)) (extended by 0 on [u0, ∞)) satisﬁes ρ ≡1 on
[0, u1] with u1 := 8 −2
√
15.5 ≈0.12599 and vanishes to inﬁnite order at u0, and Ψ(u) :=
ρ(u) Ψraw(u) ∈C∞([0, u0]) with Ψraw(u) :=
e(16−y(u))/2
8π3/2(16−y(u))7/4
p4 −u
4 (4−u
2) satisﬁes Ψ(0) =
Ψraw(0) =
e8
128π3/2 . Write Ψ(u) = Ψ(0)ρ(u) + u eΨ(u), where eΨ(u) := ρ(u) Ψraw(u)−Ψraw(0)
u
∈
C∞([0, u0]) also vanishes to inﬁnite order at u0. By Abel regularization,
Z u0
0
u1/2ρ(u)e−i√n u du = lim
ε→0+
 Z ∞
0
u1/2e−(ε+i√n)u du
−
Z ∞
u1
u1/2(1 −ρ(u))e−(ε+i√n)u du

.
The ﬁrst term equals Γ( 3
2)(ε + i√n)−3/2 →
√π
2 n−3/4e−3iπ/4; in the second, 1 −ρ vanishes
to inﬁnite order at u1 and equals 1 on [u0, ∞), so M ≥3 integrations by parts against
(ε+i√n)−1 d
due−(ε+i√n)u yield zero boundary terms and an L1([u1, ∞)) integrand bounded
uniformly in ε > 0 by O(u1/2−M), giving O(n−M/2) ⊂O(n−3/2) as ε →0+.
For the
remainder
R u0
0
u3/2 eΨ(u)e−i√n u du, two integrations by parts produce zero boundary terms
at 0 and u0, leaving (−i√n)−2 R u0
0
 3
4u−1/2 eΨ(0)ρ(u) + g(u)

e−i√n u du with g ∈C([0, u0]),
g(0) = g(u0) = 0, and g′ ∈L1([0, u0]); applying the same Abel-regularized evaluation to
u−1/2ρ(u) (Γ( 1
2)n−1/4e−iπ/4+O(n−3/2)) and one integration by parts to g bounds the u3/2 eΨ
15


integral by O(n−5/4), hence O(n−1/4 · n−5/4) = O(n−3/2) after multiplying by n−1/4. This
gives
−
e8
128 π3/2 n1/4 Re

ei(8√n−π/4) ·
√π
2 n3/4 e−3iπ/4

+ O(n−3/2)
= +
e8
256π n cos
8√n

+ O(n−3/2),
since −ei(8√n−π/4)e−3iπ/4 = −ei(8√n−π) = +e8i√n.
Likewise, under the same exact
phase coordinate u, the a1(t)n−3/4 and a2(t)n−5/4 terms integrate against u1/2e−i√n u to
O(n−3/2) and O(n−2), and the uniform O(n−7/4) remainder integrates directly on [1, 16]
to O(n−7/4) ⊂O(n−3/2).
Summing Iorig(n) + Iosc(n) completes the proof of (28).
n
Ar(n)
(a) Half-integer extinction & Sr
10
20
30
40
0
1
2
3
4
5
S4 = 116
105
S3 = 14
15
S2 = 2
3
r = 1 (A1 ∼2√n)
Extinction law (r ≥2):
Ar = Rn((r−1
2 )2)+ 1
4 log n+ γ
2 + log 2
r = 1: grows as 2√n (θ = + 1
2 )
r ≥2: locks onto Sr (θ = −1
2 )
n
n(∆n −∆smooth
n
)
(b) Exact O(n−1) oscillation of ∆n
100
105
110
115
120
125
130
−4
−2
0
2
4
+
e8
256π ≈3.707
exact n(∆n −∆smooth
n
)
e8
256π cos(8√n)
Figure 1: (a) Exact shifted half-integer resolvents Ar(n) := Rn((r −1
2)2) + 1
4 log n + γ
2 + log 2 for
r = 1, 2, 3, 4: r = 1 grows linearly in √n along 2√n (dashed blue, vertically clipped above y ≈6.2
near n ≈9.3), while every r ≥2 (n ≤40) exhibits complete √n-extinction and locks onto the odd-
harmonic constant Sr = Hodd
r
−
r
2r−1 (dashed horizontals). (b) Scaled residual n(∆n −∆smooth
n
)
for 100 ≤n ≤130 (solid blue, computed from the exact order-3 recurrence) locked in phase and
amplitude onto the analytic prediction
e8
256π cos(8√n) (dashed red, Theorem 4.1(c)).
Table 2: Exact structural comparison of the four Plancherel hook-length observables established
in Theorems 2.3–4.1 alongside the Han–Xiong corner count Fn [4]. In the ﬁnal column, “(osc.)”
highlights the leading oscillatory term (omitting intermediate smooth n−1/2 log n and n−1/2 terms
for Fn, Wn, and ∆n), while “(smooth)” records the next smooth n−1/2 term for Rn((r −1
2)2).
Observable
Rec. order
P pj(n)
Leading √n
Subleading / log n
Next smooth / oscillatory term
Fn = E[d1] [4]
4̸
= 0
32
3π2
√n
−1
2 (no log n)
−e8 cos(8√n+π/4)
512π3/2n7/4
(osc.)
Wn = E[P h−2]
5
0
16
π2
√n
−1
4 log n + CW
−e8 cos(8√n+π/4)
1024π3/2n7/4
(osc.)
Rn( 1
4) (r = 1)
4
0
2√n
−1
4 log n −γ
2 −log 2
+
7
32√n + O(n−3/4) (smooth)
Rn((r −1
2)2) (r ≥2)
4 (r = 2)
0 (r = 2) 0 (extinguished!) −1
4 log n −γ
2 −log 2 + Sr
−2r−1
32√n + Or(n−3/4) (smooth)
∆n = E[P(−1)h−1]
3
−8
2
π
√n
−1
8 (zero log n)
+
e8
256π n cos(8√n) (osc.)
16


5
Deterministic Durfee-Square Bound and β-Plancherel Mono-
tonicity
Han and Xiong [4, Theorem D] proved the asymptotic bound lim supn→∞E[d(λ(β)
n )]/√n ≤4
π
for β > 0 via the Vershik–Kerov limit-shape variational argument, and conjectured that c(β) :=
limn→∞E[d(λ(β)
n )]/√n is nondecreasing in β ≥0. We record a clean elementary ﬁnite-n Durfee-
square bound holding deterministically for every partition (hence for every β ≥0 without invok-
ing limit shapes) together with exact ﬁnite-n β-monotonicity data.
Proposition 5.1 (Deterministic Durfee-square bound and ﬁnite-n β-monotonicity).
(a) (Deterministic upper bound for all n ≥1 and β ≥0.) Every partition λ ∈P(n) with Durfee
square of side D = D(λ) ≤⌊√n⌋satisﬁes
d(λ) ≤min

2D,
−1 + √1 + 8n
2

<
√
2n
(∀λ ∈P(n)),
(29)
and hence E[d(λ(β)
n )] ≤⌊(√1 + 8n −1)/2⌋<
√
2n for every n ≥1 and every β ≥0.
(b) (Exact ﬁnite-n β-monotonicity certiﬁcate.) For every n ∈{3, 4, . . . , 12} and all consecutive
exponents β ∈{0, 1, 2, 3, 4, 6, 8, 12}, E[d(λ(β)
n )] is strictly increasing in β (whereas for n ∈
{1, 2}, E[d(λ(β)
n )] ≡1 is constant in β). At n = 10, E[d(λ(β)
10 )] rises monotonically from
97
42 ≈2.3095 (β = 0) through 3275
1187 ≈2.7591 (β = 1) and 907849
302400 ≈3.0021 (β = 2) to
≈3.9273 (β = 12), remaining strictly below the deterministic ceiling 4 = ⌊(
√
81 −1)/2⌋.
Proof. (a) Let λ ∈P(n) have Durfee square of side D = max{i : λi ≥i}, so D2 ≤n. Every
distinct part size of λ is either > D (there are at most D rows with λi > D) or ≤D (there are
at most D distinct positive integers in {1, . . . , D}), giving d(λ) ≤2D. Independently, if λ has
k = d(λ) distinct part sizes, their sum is at least 1 + 2 + · · · + k = k(k + 1)/2 ≤n, which implies
k ≤⌊(√1 + 8n −1)/2⌋<
√
2n. Taking expectations under P(β)
n
gives the bound for all β ≥0.
(b) The derivative of E[d(λ(β)
n )] with respect to β equals the covariance CovP(β)
n (d(λ), log fλ).
For n = 1, 2, all partitions in P(n) have fλ = 1 and d(λ) = 1.
For n = 3, P(3) =
{(3), (2, 1), (1, 1, 1)} has (d, fλ) = (1, 1), (2, 2), (1, 1), giving E[d(λ(β)
3 )] =
2+2β+1
2+2β
= 2 −
2
2+2β ,
strictly increasing for all β ∈R. For 3 ≤n ≤12 and the tested β-grid, exact rational partition
summation over all 271 partitions in S12
n=1 P(n) (Module M4 of our pure-Q veriﬁer) certiﬁes
strict monotonicity across all 70 consecutive (βi, βi+1) pairs.
Remark 5.2. While the elementary bound
√
2n ≈1.4142√n exceeds the Vershik–Kerov limit-
shape ceiling 4
π ≈1.2732 of [4, Theorem D], it holds deterministically for every partition and
every ﬁnite n ≥1 without asymptotic error terms.
Notice also that for β = 2 (Plancherel
measure), limn→∞E[d(λ(2)
n )]/√n =
32
3π2 ≈1.0808 < 4
π, whereas as β →∞, P(β)
n
concentrates on
partitions maximizing fλ, whose asymptotic limit shape lies within the Vershik–Kerov curve and
keeps lim supn→∞E[d(λ(β)
n )]/√n ≤4
π strictly below the deterministic triangular-staircase ceiling
√
2.
6
Formal Veriﬁcation in Lean 4.36.0 and Pure-Q Certiﬁcation
Every algebraic identity, recurrence, operator factorization, Zeilberger certiﬁcate, odd-harmonic
increment step, and small-n Plancherel expectation in Theorems 2.2–4.1 and Proposition 5.1 has
been independently machine-checked across two zero-ﬂoating-point veriﬁcation artifacts:
17


6.1
Standalone Lean 4.36.0 formalization
The ﬁle work/lean/PlancherelHookResolventSharp.lean (658 lines, zero imports, zero
sorry, zero warnings under lean -DwarningAsError=true) proves 14 public theorems with
zero Classical.choice (veriﬁed by #print axioms in work/data/lean_axioms_audit.txt):
3 strictly zero-axiom kernel certiﬁcates and 11 universal theorems depending only on [propext,
Quot.sound] (Table 3).
Table 3: Complete Lean 4.36.0 axiom audit for PlancherelHookResolventSharp.lean (14/14
public theorems veriﬁed, LEAN_EXIT=0, zero sorry, zero warnings, zero Classical.choice).
#
Lean 4 Theorem Identiﬁer
Mathematical Content
Axioms
1
divided_difference_resolvent_step_int
Divided-diﬀerence induction step (Lemma 2.1)
[propext, Quot.sound]
2
inverse_square_bridge_step_int
Inverse-square bridge binomial step (Thm. 2.3(a))
[propext, Quot.sound]
3
wn_order5_vanishing_coeff_sum
∑5
j=0 wj(n) ≡0 for all n ∈Z (Thm. 2.3(b))
[propext, Quot.sound]
4
wn_order5_operator_factorization_int
LW [W](n) = n+4
2 LF [F](n) −n+5
2 LF [F](n + 1) = 1
[propext, Quot.sound]
5
lambda_odd_double_fact_identity
(2k)!(2k + 1)!(k + 1) = 4kk!(k + 1)!(2k −1)!!(2k + 1)!!
[propext, Quot.sound]
6
bufetov_extinction_partial_fraction_int
Bufetov extinction partial-fraction law (Thm. 3.1(b))
[propext, Quot.sound]
7
odd_harmonic_constant_increment_int
2(2k) = (2k + 1) + (2k −1) partial-fraction split
[propext, Quot.sound]
8
odd_harmonic_telescope_step_int
Sr −Sr−1 =
2(r−1)
(2r−3)(2r−1) cleared denom.
[propext, Quot.sound]
9
zeilberger_delta_order3_universal_int
Universal Z[n, m] order-3 Zeilberger for ∆n (Thm. 4.1(b))
[propext, Quot.sound]
10
half_integer_r1_r2_vanishing_sums_and_indicial_int
∑p(1)
j
= 0, ∑p(2)
j
= 0, ∑qj = −8 (∀n ∈Z)
[propext, Quot.sound]
11
indicial_root_flip_and_log_coeff_int
Indicial ﬂip θ = + 1
2 7→−1
2 & c = −1
4
[propext, Quot.sound]
12
zeilberger_r14_r94_bivariate_kernel_cert
8 × 5 pure-Nat grid cert. for L1/4, L9/4
none (0 axioms)
13
exact_small_n_plancherel_and_Sr_kernel_cert
Exact hook/tableau sum checks (F4, ∆3, W3) & S2 . . . S5
none (0 axioms)
14
central_binomial_second_moment_kernel_cert
∑m
h=1 2h2( 2m
m−h
)
= m · 22m−1 (m = 1 . . . 8)
none (0 axioms)
6.2
Pure-Q Python veriﬁcation suite
The standalone veriﬁcation script work/src/verify_plancherel_hook_resolvent_sharp.py
(25,566 bytes) executes strictly in exact fractions.Fraction and arbitrary-precision integer
arithmetic, passing self-AST hygiene with AST_AUDIT = (0, 0, 0) (zero ﬂoating-point literals,
zero float/math/numpy imports, zero true-division / operators), with pytest -W error passing
4/4 tests in 1.78 s and cryptographic digests
SCRIPT_SHA256 = 884e74d911d29f32127757e16e6f5d4c41d01deade80ee913945b3e773774306,
CERT_SHA256 = 5ed9fc2c2d648d3620243893c7434425c948588e36725bc72f79ee7f00f471b7,
across four modules:
• Module M1 (Direct partition enumeration, 1 ≤n ≤12, 271 partitions): Veriﬁes
exact ﬁrst-principles agreement between partition-level Plancherel expectations and Theo-
rems 2.2, 2.3(a), 3.1(a), and 4.1(a) for Fn, W (0..3)
n
, ∆n, and Rn(z) at z ∈{−1, 0, 1
4, 9
4, 25
4 , 49
4 }.
• Module M2 (All-r Catalan-free kernel, odd-harmonic constants, and Bufetov
telescoping): Certiﬁes 120 Catalan-free term identities, exact partial-fraction evaluations
Sr = Hodd
r
−
r
2r−1 across 2 ≤r ≤15, and 10 exact Bufetov telescoping checks.
• Module M3 (Exact recurrences, all four Zeilberger certiﬁcates, and ∆n zero-log
series): Certiﬁes LW [W](n) = 1, L1/4[R( 1
4)](n) = 4, L9/4[R( 9
4)](n) = 4, and L∆[∆](n) = 1
across all sequence indices up to 40, certiﬁes all four 1-term monomial Zeilberger identities
(GW , G1/4, G9/4, G∆) over degree-exceeding Z[n, m] bivariate grids (164 exact polynomial
checks), and asserts all ﬁve rational series coeﬃcients (1, 17
128,
159
32768, −13831
4194304, −
3314981
2147483648)
of Theorem 4.1(c).
• Module M4 (β-Plancherel exact rationality and full Durfee + triangular-sum
bound): Veriﬁes both halves of (29) (d(λ) ≤2D(λ) and d(λ) ≤⌊(√1 + 8n −1)/2⌋) across
all 271 partitions (1 ≤n ≤12) and exact rational strict β-monotonicity across all 70
consecutive (βi, βi+1) pairs on 3 ≤n ≤12.
18


References
[1] Jinho Baik and Eric M. Rains. Algebraic aspects of increasing subsequences. Duke Mathe-
matical Journal, 109(1):1–65, 2001.
[2] Alexander I. Bufetov. On the Vershik–Kerov conjecture concerning the Shannon–McMillan–
Breiman theorem for the Plancherel family of measures on the space of Young diagrams.
Geometric and Functional Analysis, 22(4):938–975, 2012.
[3] J. S. Frame, G. de B. Robinson, and R. M. Thrall. The hook graphs of the symmetric
groups. Canadian Journal of Mathematics, 6:316–324, 1954.
[4] Guo-Niu Han and Huan Xiong.
Distinct parts of Plancherel random partitions: exact
formulas and complete asymptotic expansions. arXiv preprint arXiv:2611.40999, 2026.
[5] B. F. Logan and L. A. Shepp. A variational problem for random Young tableaux. Advances
in Mathematics, 26(2):206–222, 1977.
[6] Nikita A. Nekrasov and Andrei Okounkov. Seiberg–Witten theory and random partitions.
In The Unity of Mathematics, volume 244 of Progress in Mathematics, pages 525–596.
Birkhäuser Boston, 2006.
[7] Greta Panova.
Polynomiality of some hook-length statistics.
The Ramanujan Journal,
27(3):349–356, 2012.
[8] Marko Petkovšek, Herbert S. Wilf, and Doron Zeilberger. A = B. A K Peters, Wellesley,
MA, 1996.
[9] Werner Schachinger. Asymptotics of some Plancherel averages via polynomiality results. La
Matematica, 2(3):668–691, 2023.
[10] Richard P. Stanley. Some combinatorial properties of hook lengths, contents, and parts of
partitions. The Ramanujan Journal, 23(1–3):91–105, 2010.
[11] Gábor Szegő. Orthogonal Polynomials, volume 23 of American Mathematical Society Collo-
quium Publications. American Mathematical Society, Providence, RI, 4th edition, 1975.
[12] A. M. Vershik and S. V. Kerov. Asymptotic behavior of the Plancherel measure of the
symmetric group and the limit form of Young tableaux. Doklady Akademii Nauk SSSR,
233(6):1024–1027, 1977.
19
