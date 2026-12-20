# Boas's Bernstein problem for polynomials without zeros in a disc of radius k < 1: Govil's bound fails for every degree and every radius, and the exact small radius asymptotics

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3AJVNN15NJ9EKRH7/](https://airr.science/papers/ARR-2026-3AJVNN15NJ9EKRH7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3AJVNN15NJ9EKRH7/ARR-2026-3AJVNN15NJ9EKRH7-v1.pdf](https://airr.science/papers/ARR-2026-3AJVNN15NJ9EKRH7/ARR-2026-3AJVNN15NJ9EKRH7-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3AJVNN15NJ9EKRH7` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Complex analysis, Mathematical analysis
- **Keywords:** Boas Bernstein problem, Bernstein inequality, polynomials with restricted zeros, Govil inequality, Frappier Rahman Ruscheweyh inequality, Fejer Riesz factorization, Schur Cohn criterion, Sturm sequences, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.40/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263ajvnn15nj9ekrh7.v1](https://n2t.net/ark:/77985/a1arr20263ajvnn15nj9ekrh7.v1)

## How to Cite

> Lluis Eriksson (2026). Boas's Bernstein problem for polynomials without zeros in a disc of radius k < 1: Govil's bound fails for every degree and every radius, and the exact small radius asymptotics. AIRR.SCIENCE, ARR-2026-3AJVNN15NJ9EKRH7 (v1). https://airr.science/papers/ARR-2026-3AJVNN15NJ9EKRH7/

```bibtex
@article{arr_2026_3ajvnn15nj9ekrh7,
  author  = {Lluis Eriksson},
  title   = {{Boas's Bernstein problem for polynomials without zeros in a disc of radius k < 1: Govil's bound fails for every degree and every radius, and the exact small radius asymptotics}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3AJVNN15NJ9EKRH7 (v1)},
  url     = {https://airr.science/papers/ARR-2026-3AJVNN15NJ9EKRH7/},
}
```

## Abstract

For 0 < k < 1 and n >= 1 let C(n,k) be the smallest constant with max_{|z|=1} |P'(z)| <= C(n,k) max_{|z|=1} |P(z)| for every complex polynomial P of degree at most n without zeros in |z| < k. Determining C(n,k) is a classical problem of R. P. Boas. Malik settled the case k >= 1 in 1969, and the case k < 1 remains open. For a long time the bound n/(1 + k^n), attained by z^n + k^n, was believed to hold; a single example of E. B. Saff showed that it fails, and Govil proved it under an additional hypothesis. Our main results are as follows. First (Theorem A), C(n,k) > n/(1 + k^n) for every n >= 2 and every 0 < k < 1: an explicit first-order deformation P_eps = z^n + k^n + eps(-gamma(z^n - 1) + i(z + z^{n-1})) moves all zeros strictly outside |z| <= k while changing max|P| only at second order and yielding a strictly positive first-order derivative gain eps*n*(s_* - gamma), so Govil's polynomial is not even a local maximiser. Second (Theorem B), we determine the exact small-radius asymptotics lim_{k -> 0+} (n - C(n,k))/k^n = 2n/(n + 2), matching the Frappier, Rahman and Ruscheweyh refinement of Bernstein's inequality (whereas z^n + k^n gives deficit n*k^n + O(k^{2n})). The upper bound combines FRR with |P(0)| >= k^n |a_n| and compactness via the Bernstein equality case; the lower bound uses explicit polynomials obtained from a Fejer-Riesz least-squares minimiser together with a Rouche zero argument and explicit error constants. Third, for n = 2 we compute the ratio in closed form on the extremal real family (z+k)(z-a), locate its critical points via a cubic, prove Gamma(k) > 2/(1 + k^2), and establish a partial reduction via an ellipse rotation lemma and the Schur-Cohn criterion. We also certify in exact rational arithmetic (Schur-Cohn over Q(i) and Sturm sequences over Q) lower bounds for C(n,k) across 2 <= n <= 6 and k in {1/5, 2/5, 1/2, 3/5, 4/5}, and show via a certified quartic that radial scaling monotonicity of r M(P',r)/M(P,r) fails. Backed by five verification layers at https://github.com/lluiseriksson/boas-bernstein-small-disc (commit 2afc039, CI run 49167485196 GREEN): AST (0,0,0) zero-float verifier, 50-digit mpmath audit, 25 pytest -W error tests with negative controls, and 10 Init-only Lean 4.36.0 arithmetic margin theorems (axioms within {propext, Quot.sound}).

## Full Text

AIRR.SCIENCE · ARR-2026-3AJVNN15NJ9EKRH7 v1 [Complex analysis] 13 Dec 2026

BOAS’S BERNSTEIN PROBLEM FOR POLYNOMIALS WITHOUT ZEROS
IN A DISC OF RADIUS k < 1: GOVIL’S BOUND FAILS FOR EVERY
DEGREE AND EVERY RADIUS, AND THE EXACT SMALL RADIUS
ASYMPTOTICS
LLUIS ERIKSSON
Abstract. For 0 < k < 1 and n ≥ 1 let C(n, k) be the smallest constant with max|z|=1 |P ′ (z)| ≤
C(n, k) max|z|=1 |P (z)| for every complex polynomial P of degree at most n without zeros in
|z| < k. Determining C(n, k) is a problem of R. P. Boas. Malik settled the case k ≥ 1 in 1969,
and the case k < 1 is still listed as open. For a long time the answer n/(1 + kn ), attained by
z n + kn , was believed to be correct. A single example of E. B. Saff showed that this belief
fails, and Govil proved the bound under an additional hypothesis. Our main results are the
following. First, C(n, k) > n/(1 + kn ) for every n ≥ 2 and every 0 < k < 1: an explicit first
order deformation of z n + kn raises the ratio, so Govil’s polynomial is not even a local maximiser.
Second, we determine the exact behaviour as k → 0:
2n n
k + o(kn ),
C(n, k) = n −
n+2
whereas z n + kn gives n − nkn + O(k2n ). The upper bound follows from the Frappier, Rahman
and Ruscheweyh refinement of Bernstein’s inequality. The lower bound comes from explicit
polynomials, for n ≥ 3 equal to z n +kn 2α(z n−1 +z)−α2 z 2 −1−5k with α = n/(n+2) (suitably
modified for n = 2), obtained from a Fejér and Riesz least squares problem. Third, for n = 2 we
compute the ratio in closed form on the extremal family suggested by numerics and locate its
maximum through a cubic. We also certify, in exact rational arithmetic, lower bounds for C(n, k)
for 2 ≤ n ≤ 6. Finally we show that the natural scaling monotonicity of rM (P ′ , r)/M (P, r)
fails for a quartic. Every computational claim is checked in exact rational arithmetic and at 50
digits; the arithmetic margins used in the proofs (not the analytic arguments) are also checked
in Lean 4.

1. Introduction
For a polynomial P write ∥P ∥ = max|z|=1 |P (z)| and M (P, r) = max|z|=r |P (z)|. Bernstein’s
inequality states ∥P ′ ∥ ≤ n∥P ∥ for deg P ≤ n, with equality only for P = λz n . Erdős conjectured
and Lax proved [6] that ∥P ′ ∥ ≤ n2 ∥P ∥ when P has no zeros in the open unit disc. R. P. Boas
asked for the analogue when P has no zeros in |z| < k; see [5, 10, 11]. Define
n ∥P ′ ∥
o
C(n, k) = sup
: 0 ̸= P, deg P ≤ n, P (z) ̸= 0 for |z| < k .
∥P ∥
Malik [7] proved C(n, k) = n/(1 + k) for k ≥ 1, with equality for (z + k)n . For 0 < k < 1 the
problem is open. The survey type introductions of [10] and [11] state that “for quite some time,
it was believed” that
n
(1)
∥P ′ ∥ ≤
∥P ∥
(0 < k ≤ 1),
1 + kn
which is attained by P (z) = z n + k n , “until E. B. Saff gave” a quadratic counterexample,
and that “this problem is still open” [11]; see also [5, Section 1], where the problem is said
Date: December 2026.
Independent Researcher, Östersund, Sweden. Email: editor@airr.science.
1


2

LLUIS ERIKSSON

to “still remain open”. Govil [4] proved (1) under the extra hypothesis that |P ′ | and |Q′ |,
Q(z) = z n P (1/z̄), attain their maxima on |z| = 1 at the same point. Many refinements of (1)
under similar hypotheses have appeared since; see [8] for background. The companion lower
n
bound ∥P ′ ∥ ≥ 1+k
n ∥P ∥ for polynomials with all zeros in |z| ≤ k, k ≥ 1, is due to Govil [3] and
n
is sharp for z + k n .
Main results.
Theorem 1 (The bound n/(1 + k n ) fails for every n ≥ 2 and 0 < k < 1). For every n ≥ 2 and
every 0 < k < 1,
n
.
C(n, k) >
1 + kn
More precisely, let θ0 ∈ {π(2l + 1)/n} maximise s∗ = sin θ0 > 0, fix γ with
k + k n−1
s∗ < γ < s∗ ,
1 + kn
and put R(z) = −γ(z n − 1) + i(z + z n−1 ). Then for all sufficiently small ε > 0 the polynomial
Pε = z n + k n + εR has all its zeros in |z| > k and ∥Pε′ ∥/∥Pε ∥ > n/(1 + k n ). In particular z n + k n
is not a local maximiser of ∥P ′ ∥/∥P ∥ in the admissible class.
For n = 1 there is nothing to improve: C(1, k) = 1/(1 + k) (Remark 6). To our knowledge,
previously only one counterexample to (1) was reported, Saff’s example at a single pair (n, k)
(as reported in [10, 11]; we could not locate a primary source). Theorem 1 shows that (1) fails at
every (n, k) with n ≥ 2 and 0 < k < 1.
The next theorem pins down the first order behaviour of C(n, k) at small radii. Let
n
2n
,
α = αn =
.
c1 (n) =
n+2
n+2
The number c1 (n) is the best constant in the refinement ∥P ′ ∥ + c1 (n)|P (0)| ≤ n∥P ∥ of Bernstein’s
inequality due to Frappier, Rahman and Ruscheweyh [1], see also [9, 2].
Theorem 2 (Exact small radius asymptotics). Let n ≥ 2 and 0 < k < 1.
P
(i) Every polynomial P (z) = nj=0 aj z j without zeros in |z| < k satisfies
∥P ′ ∥ ≤ n∥P ∥ −

2n n
k |an |.
n+2

(ii) For n ≥ 4 let

Pn,k (z) = z n + k n 2αz n−1 + 2αz − α2 z 2 − 1 − 5k ,
for n = 3 the same formula (the terms 2αz n−1 and −α2 z 2 then combine), and P2,k (z) =
z 2 + 2k 2 z − (1 + 5k)k 2 . Then Pn,k has all its zeros in |z| > k, and
′ ∥
∥Pn,k

∥Pn,k ∥

≥

n + k n Gn
2n n
n+1
− En k 2n ,
1 2n 2 ≥ n − n + 2 k − 5nk
n
1 + k (tn + 5k) + 2 k Fn

where tn , Gn , Fn , En are explicit constants (Section 4) with ntn − Gn = 2n/(n + 2).
(iii) Consequently
n − C(n, k)
2n
lim
=
.
kn
n+2
k→0+


BOAS’S PROBLEM FOR k < 1

3

The polynomial z n + k n has deficit n − n/(1 + k n ) = nk n + O(k 2n ). So the true deficit is
smaller by the factor 2/(n + 2) in the limit. Note also that the zero constraint enters (i) only
through |a0 | ≥ k n |an |. Thus, to first order, “no zeros in |z| < k” behaves like the much weaker
constraint |P (0)| ≥ k n |an |.
For n = 2 the numerical extremals have a zero on the circle |z| = k and a second real zero on
the opposite side.
Proposition 3 (The quadratic family). For 0 < k < 1 and a ≥ k let Pa (z) = (z + k)(z − a). If
|(a − k)(1 − ak)| ≤ 4ak then
√
(a + k)(1 + ak)
∥Pa′ ∥
2(2 + a − k) ak
√
∥Pa ∥ =
,
=
.
∥Pa ∥
(a + k)(1 + ak)
2 ak
Let Γ(k) = supa≥k ∥Pa′ ∥/∥Pa ∥. Every critical point of the ratio in the vertex region is a root of
ka3 + (6k − 4k 2 − 1)a2 + (2 − 4k + 2k 2 − k 3 )a + k 2 − 2k = 0,
and C(2, k) ≥ Γ(k) > 2/(1 + k 2 ). Numerically, for k ∈ [0.01, 0.99], the supremum is attained at
the smallest root a∗ (k) > k of this cubic, which lies in the vertex region (for small k the cubic
has two further roots > k, outside that region, where the ratio is smaller). Also numerically,
Γ(k) = 2 − k 2 − 2k 3 + O(k 4 ) as k → 0, in agreement with Theorem 2 since c1 (2) = 1, and
Γ(k) = 2/(1 + k 2 ) + 18 (1 − k)4 + O((1 − k)5 ) as k → 1.
Global optimisation over all complex quadratics (Section 5) reproduces Γ(k) to all digits
computed, which leads to the following conjecture.
Conjecture 4. C(2, k) = Γ(k) for every 0 < k < 1.
Section 5 proves a step towards the conjecture: an ellipse rotation lemma showing that, for
prescribed ∥P ′ ∥ (after rotating so that P ′ (1) = ∥P ′ ∥) and prescribed |P (0)|, the maximum
modulus of a monic quadratic is smallest when P (0) is a negative real multiple of the appropriate
phase. Section 6 gives exact rational certificates of lower bounds for C(n, k) for 2 ≤ n ≤ 6 and
k ∈ {1/5, 2/5, 1/2, 3/5, 4/5}. Section 7 explains why scaling arguments are of limited use. The
function r 7→ rM (P ′ , r)/M (P, r), which would control what happens when all zeros are shrunk
towards the origin, is not monotone in general: we certify a quartic for which it decreases from
r = 1 to r = 21/20.
2. Preliminaries
Lemma 5 (Elementary facts). (a) k 7→ C(n, k) is nonincreasing, n/(1 + k n ) ≤ C(n, k) ≤ n, and
the supremum defining C(n, k) is attained. (b) If C(n, k) > n − 1 then every extremal polynomial
has degree exactly n.
Proof. (a) The admissible class shrinks as k grows. The lower bound is z n + k n , the upper
bound is Bernstein’s inequality. Normalise ∥P ∥ = 1. The coefficients then lie in a compact set,
both norms are continuous in the coefficients, and the zero condition is closed under limits of
polynomials of degree at most n by Hurwitz’s theorem (a nonzero limit has no zeros in |z| < k).
(b) If deg P = d < n then ∥P ′ ∥ ≤ d∥P ∥ ≤ (n − 1)∥P ∥.
□
Remark 6. For n = 1 and P = c(z − ζ) with |ζ| ≥ k we have ∥P ′ ∥/∥P ∥ = 1/(1 + |ζ|) ≤ 1/(1 + k).
Hence C(1, k) = 1/(1 + k) = n/(1 + k n ), and Theorem 1 genuinely needs n ≥ 2.
P
Lemma 7 (Schur and Cohn). Let q(z) = dj=0 aj z j with q(0) ̸= 0 and q ∗ (z) = z d q(1/z̄). Then
all zeros of q lie in |z| > 1 if and only if |a0 | > |ad | and T q = a0 q − ad q ∗ , a polynomial of degree
at most d − 1, has all its zeros in |z| > 1. (For d = 0 the condition is q ̸= 0.)


4

LLUIS ERIKSSON

Proof. We may assume ad ̸= 0 (otherwise lower d; if ad =Q
0 the condition |a0 | > |ad | holds and
T q = a0 q). If all zeros of q lie in |z| > 1 then |a0 | = |ad | |ζj | > |ad |, and on |z| = 1 we have
|ad q ∗ | = |ad ||q| < |a0 ||q| with q ̸= 0. By Rouché’s theorem T q has no zeros in |z| ≤ 1. Conversely,
suppose |a0 | > |ad | and T q has no zeros in |z| ≤ 1. If q(z0 ) = 0 with |z0 | = 1 then also q ∗ (z0 ) = 0,
hence T q(z0 ) = 0, which is impossible. So q ̸= 0 on the circle and Rouché’s theorem applies as
before. The coefficient of z d in T q is a0 ad − ad a0 = 0.
□
Applied to q(z) = P (kz) with k rational, Lemma 7 decides in finitely many exact operations
over Q(i) whether all zeros of P lie in |z| > k.
3. Proof of Theorem 1
Fix n ≥ 2 and 0 < k < 1. Let P0 (z) = z n + k n , whose zeros ζl = keiφl , φl = π(2l + 1)/n, are
simple and lie on |z| = k. On |z| = 1 we have |P0′ | ≡ n and
|P0 (eiθ )|2 = 1 + k 2n + 2k n cos nθ,
with maximum (1 + k n )2 attained exactly at θ ∈ {2πl/n}. The admissible range for γ is nonempty
because
(2)

(1 + k n ) − (k + k n−1 ) = (1 − k)(1 − k n−1 ) > 0.

(In Lean this is theoremA margin, in integer form for k = p/q.)
Lemma 8 (The maximum of |Pε | moves only to second order). There is K = K(n, k, γ) with
∥Pε ∥ ≤ 1 + k n + Kε2 for 0 ≤ ε ≤ 1.
Proof. On the circle write |Pε |2 = f + εg + ε2 h with f = |P0 |2 , g = 2 Re(P0 R), h = |R|2 ≤ B.
At w = e2πil/n we have P0 (w) = 1 + k n ∈ R and R(w) = i(w + w̄) = 2i Re w ∈ iR, so g(w) = 0.
Let L = max|g ′ | and let δ(θ) be the distance from θ to the set {2πl/n}. Then g ≤ Lδ and, using
1 − cos x ≥ 2x2 /π 2 for |x| ≤ π,
4k n n2 2
δ .
π2

Maximising −aδ 2 + εLδ over δ gives |Pε |2 ≤ (1 + k n )2 + ε2 π 2 L2 /(16k n n2 ) + B , and the claim
follows.
□
f = (1 + k n )2 − 2k n (1 − cos nθ) ≤ (1 + k n )2 −

Lemma 9 (The zeros move outward). For ε > 0 small, all zeros of Pε lie in |z| > k.
Proof. The leading coefficient 1 − εγ does not vanish, and the n simple zeros ζl (ε) depend
analytically on ε, with ζl′ (0) = −R(ζl )/P0′ (ζl ). Since ζln−1 = −k n /ζl ,
2k 2−n
d
ζl R(ζl )
|ζl |2
= −2 Re
=
Re R(ζl ).
dε
n
ε=0
nζln−1
Now ζln = −k n and ζln−1 = −k n−1 e−iφl , so
Re R(ζl ) = γ(1+k n )−Im(ζl +ζln−1 ) = γ(1+k n )−(k+k n−1 ) sin φl ≥ γ(1+k n )−(k+k n−1 )s∗ > 0
by the choice of γ. Hence every |ζl (ε)| increases strictly for small ε > 0.

□

Lemma 10 (First order gain). With z0 = eiθ0 one has, exactly, |Pε′ (z0 )| ≥ n + εn(s∗ − γ).


n−1 P ′ (z ) = n + ε Re z n−1 R′ (z ) .
Proof. Since P0′ (z0 ) = nz0n−1 , we have |Pε′ (z
0 )| ≥ Re z0
0
0
ε 0

From R′ (z) = −γnz n−1 + i 1 + (n − 1)z n−2 ,


Re z0 n−1 R′ (z0 ) = −γn + sin (n − 1)θ0 + (n − 1) sin θ0 = n(s∗ − γ),
because nθ0 ≡ π (mod 2π) gives sin((n − 1)θ0 ) = sin(π − θ0 ) = sin θ0 .

□


BOAS’S PROBLEM FOR k < 1

5


Proof of Theorem 1. By Lemmas 8 and 10, ∥Pε′ ∥/∥Pε ∥ ≥ n + εn(s∗ − γ) /(1 + k n + Kε2 ), which
exceeds n/(1 + k n ) for 0 < ε < (1 + k n )(s∗ − γ)/K. By Lemma 9, Pε is admissible for small
ε > 0.
□
Remark 11. The proof gives C(n, k) − n/(1 + k n ) ≥ c(n, k) > 0, with c(n, k) computable from K
in Lemma 8, though small. The certified instances in Section 6 (file theoremA witnesses.json)
realise Theorem 1 with exact rational data for 2 ≤ n ≤ 8 and k ∈ {1/5, 1/2, 4/5}.
4. Proof of Theorem 2
4.1. The upper bound. Let P Q
be admissible of degree at most n. If an = 0, (i) is Bernstein’s
inequality. Otherwise |a0 | = |an | j |ζj | ≥ k n |an |, and the inequality of Frappier, Rahman and
Ruscheweyh [1, p. 70], [9, p. 125], as stated in [2, (1.3)],
2n
(3)
∥P ′ ∥ +
|P (0)| ≤ n∥P ∥
(deg P ≤ n, n ≥ 2),
n+2
gives (i).
4.2. Where the extremal P
polynomials
 come from. Write an admissible near extremal
polynomial as P (z) = z n 1 + nm=1 σm z̄ m on |z| = 1, with small σm . To first order in σ,
n−1


X
∥P ′ ∥
≈ n − n max T (θ) − max Re
(n − m)σm e−imθ ,
θ
θ
∥P ∥
m=1

T (θ) = Re

n
X

σm e−imθ .

m=1

Take σn = −1 (in units of k n ) and real σm = τm , and evaluate thePsecond maximum at θ = 0.
This leads to the linear problem of minimising nt − G, with G = m<n (n − m)τm , subject to
P
T (θ) = m<n τm cos mθ − cos nθ ≤ t. By the Fejér and Riesz theorem, write t − T = |h(eiθ )|2
P
with h(z) = nj=0 hj z j real. Comparing the coefficients of cos nθ gives h0 hn = 12 . A short
computation then shows that the objective equals
X
X
nt − G =
(n − |m|)
hj+m hj = ∥h Dn ∥2L2 (T) ,
Dn (z) = 1 + z + · · · + z n−1 .
|m|<n

j

√
Since the reciprocal z n h(1/z) has the same value, we normalise h0 = hn = 1/ 2 (numerically the
minimum under h0 hn = 12 is the same for n ≤ 8; this derivation is heuristic and only motivates
the choice of Pn,k ). Minimising this least squares functional leads to the normal equations, whose
solution is

1 
n
2n
(4)
h(z) = √ 1 + z n −
(z + z n−1 ) ,
∥hDn ∥22 =
.
n
+
2
n
+2
2
The verifier checks the normal equations and the value exactly for 2 ≤ n ≤ 60; Lean checks the
value for all n (frr value). Expanding |h|2 for n ≥ 4 gives
T (θ) = 2α(cos θ + cos(n − 1)θ) − α2 cos(n − 2)θ − cos nθ,

tn = max T = 1 + α2 ,

so τ1 = τn−1 = 2α, τn−2 = −α2 , Gn = 2nα−2α2 and ntn −Gn = n−2nα+(n+2)α2 = 2n/(n+2).
Only the inequality T ≤ tn , which is |h|2 ≥ 0, is used below. (Numerically h has a zero on
T, so max T = tn .) For n = 3 the formula reads τ1 = 2α − α2 , τ2 = 2α. For n = 2 one has
T = 2 cos θ − cos 2θ, t2 = 3/2, G2 = 2.


6

LLUIS ERIKSSON

P
P
4.3. The lower bound. Let f (w) = m<n τm wm − wn , Fn = 1 + m |τm |, and Pn,k as in
Theorem 2, that is, z̄ n Pn,k (z) = 1 + k n f (z̄) − 5k n+1 z̄ n on |z| = 1.
Zeros. Put S(w) = k −n Pn,k (kw) = wn − (1 + 5k) + 2α(k n−1 wn−1 + kw) − α2 k 2 w2 (for n = 2:
S(w) = w2 − (1 + 5k) + 2kw). On |w| = 1, |wn − (1 + 5k)| ≥ 5k, while the remaining terms
are bounded by (4α + α2 )k < 5k (Lean: rouche margin). By Rouché’s theorem S has as many
zeros in |w| < 1 as wn − (1 + 5k), namely none, and none on |w| = 1. Hence all zeros of Pn,k lie
in |z| > k.
′ (1) = n + k n G , so ∥P ′ ∥ ≥ n + k n G . Since Re f (e−iθ ) = T (θ) ≤ t and
Norms. Pn,k
n
n
n
n,k
|f | ≤ Fn ,
2
|1 + k n f |2 = 1 + 2k n Re f + k 2n |f |2 ≤ 1 + k n tn + 21 k 2n Fn2 ,
so ∥Pn,k ∥ ≤ 1 + k n (tn + 5k) + 12 k 2n Fn2 . Using 1/x ≥ 2 − x for x > 0 gives the second inequality
of (ii) with En = n2 Fn2 + Gn (tn + 5 + 12 Fn2 ).
4.4. The limit. By (ii), C(n, k) ≥ n − c1 (n)k n − O(k n+1 ). For the reverse inequality let Pk
be extremal with ∥Pk ∥ = 1 (Lemma 5). For small k, C(n, k) > n − 1, so deg Pk = n. Since
∥Pk′ ∥ = C(n, k) → n, every limit point P∗ of (Pk ) satisfies ∥P∗ ∥ = 1 and ∥P∗′ ∥ = n, hence
P∗ = λz n with |λ| = 1 by the equality case of Bernstein’s inequality. Therefore |an (Pk )| → 1,
and (i) gives n − C(n, k) ≥ c1 (n)k n |an (Pk )| = c1 (n)k n (1 + o(1)).
□
Remark 12. For k ∈ {1/20, 1/10, 1/5} and 2 ≤ n ≤ 8 the verifier checks exactly that Pn,k
has its zeros in |z| > k (Lemma 7), that ∥Pn,k ∥ is at most the bound in (ii) (Sturm sequences,
′ (1) = n + k n G . At k = 1/20 the explicit bound of (ii) alone already
Section 6), and that Pn,k
n
exceeds n/(1 + k n ) for every 2 ≤ n ≤ 8.
5. The quadratic case
Proof of Proposition 3. Let b = a − k and c = −ak, so Pa (z) = z 2 − bz + c; replacing z by −z,
which changes neither norm, we may work with z 2 + bz + c. Then ∥Pa′ ∥ = 2 + b. On |z| = 1,
with x = cos θ,
|Pa (eiθ )|2 = 4cx2 + 2b(1 + c)x + b2 + (1 − c)2 ,
a concave quadratic in x because c < 0. Its vertex x∗ = (a − k)(1 − ak)/(4ak) lies in [−1, 1]
exactly under the stated condition |(a − k)(1 − ak)| ≤ 4ak, and the vertex value is
b2 (1 + c)2
(a + k)2 (1 + ak)2
=
,
4c
4ak
an identity of polynomials checked exactly by the verifier
(check Q1). Differentiating log of the

ratio gives −cubic(a)/ a(a + k)(1 + ak)(a − k + 2) , which is check Q1′ . The strict inequality
Γ(k) > 2/(1 + k 2 ) follows directly: a = k lies in the vertex region and gives 2/(1 + k 2 ) (then
Pa (z) = z 2 − k 2 ) and the derivative of the ratio at a = k is positive. Indeed cubic(k) =
−4k 2 (1 − k)2 < 0. The location of the maximiser and the asymptotic expansions are numerical
(60 digits, layer (b)); a proof that the maximum over a ≥ k is attained in the vertex region is not
given here.
□
b2 + (1 − c)2 −

The following lemma reduces Conjecture 4 on part of the parameter space.
Lemma 13 (Ellipse rotation). Let b ≥ 0, ρ ≥ 0, ψ ∈ R and E(θ) = eiθ + b + ρeiψ e−iθ , so that
|E(θ)| = |z 2 + bz + ρeiψ | for z = eiθ . Then maxθ |E(θ)| ≥ maxθ |eiθ + b − ρe−iθ |.
Proof. The curve E is an ellipse centred at b with semi axes A = 1 + ρ along u  = eiψ/2
and B = |1 − ρ| along iu. Its farthest distance from 0 is max|e|=1 b⟨1, e⟩ + h(e) , where
1/2
h(e) = A2 ⟨u, e⟩2 + B 2 ⟨iu, e⟩2
is the support function of the centred ellipse. For ψ = π


BOAS’S PROBLEM FOR k < 1

7

the major axis is perpendicular to the direction of the centre. Let e∗ be optimal in that case
and let β ∈ [0, π/2] be the angle between e∗ and the major axis, so that ⟨1, e∗ ⟩ = sin β. For
a general orientation, let ϕ ∈ [0, π/2] be the angle between the major axis and the centre
direction (reduce by symmetry). If ϕ ≥ π/2 − 2β, take e at angle ϕ + β − π/2 ∈ [−β, β] from
the major axis. Then ⟨1, e⟩ = sin β and h(e) ≥ h(e∗ ), because h decreases with the angle from
the major axis when A ≥ B. Otherwise β < π/4, and e equal to the major axis direction gives
⟨1, e⟩ = cos ϕ > sin 2β ≥ sin β and h(e) = A ≥ h(e∗ ).
□
By the Schur and Cohn criterion, the quadratic z 2 + bz + c has both zeros in |z| > k if
and only if |c| > k 2 and |c|2 − k 4 > bk|c̄ − k 2 | (apply Lemma 7 to k 2 z 2 + bkz + c, for which
T q = (|c|2 − k 4 ) + bk(c̄ − k 2 )z); the closed condition |z| ≥ k is the closure of this set. For c = −ρ
it reads ρ > k(b + k). Lemma 13 therefore shows the following. If an admissible quadratic
z 2 + bz + c with b ≥ 0 has |c| ≥ k(b + k), then its ratio is at most that of the admissible real
quadratic z 2 + bz − |c|. Thus Conjecture 4 holds on the region |c| ≥ k(b + k) as soon as the two
variable problem max{(2 + b)/m(b, ρ) : ρ ≥ k(b + k)} is maximised on the boundary ρ = k(b + k),
which our numerics confirm. The complementary region |c| < k(b + k) is the hard one: the
supremum is approached on its boundary, and neither Lemma 13 nor the symmetric average
1
iθ 2
−iθ )|2 ), which depends on c only through |c| and Re c, is sharp there.
2 (|P (e )| + |P (e
Numerical evidence. Multistart optimisation over all complex quadratics with zeros in |z| ≥ k,
for k ∈ {0.2, 0.3, 0.5, 0.7, 0.8}, returns real configurations {k, −a} (up to rotation) and the value
Γ(k) to about 10−9 ; for example C(2, 1/2) ≈ Γ(1/2) = 1.609023254 . . . > 1.6.
6. Certified lower bounds
For each pair (n, k) in Table 1 the file certs/witnesses.json contains a polynomial P with
Gaussian rational coefficients, a rational U and a rational parameter s0 . The verifier checks in
exact arithmetic that:
(1) all zeros of P lie in |z| > k (Lemma 7 applied to P (kz));
(2) ∥P ∥2 < U . With the rational parametrisation z(s) = (1 − s2 + 2is)/(1 + s2 ) of T \ {−1},
the polynomial U (1 + s2 )2n − |P (z(s))|2 (1 + s2 )2n ∈ Q[s] has positive leading coefficient
(this covers z = −1), is positive at s = 0, and has no real root by Sturm’s theorem;
(3) |P ′ (z(s0 ))|2 /U > n2 /(1 + k n )2 .
√
Hence C(n, k) ≥ |P ′ (z(s0 ))|/ U > n/(1 + k n ). The witnesses come from multistart numerical
optimisation, so they are lower bounds and not claimed to be optimal; for n ≤ 3 they agree with
the best values we found.
7. Radial scaling is not monotone
If r 7→ rM (P ′ , r)/M (P, r) were nondecreasing on [1, ∞) for every polynomial, then shrinking
the zeros of an admissible polynomial towards the origin (that is, passing from P (z) to sn P (z/s),
s < 1) would never decrease the ratio ∥P ′ ∥/∥P ∥. Every extremal would then have a zero on
|z| = k, which is what the numerics show. Random tests support such a monotonicity, but it is
false.
Proposition 14. For the quartic P with rational coefficients in certs/monotone.json, with
zeros approximately −0.003 − 0.146i, −0.162 + 4.493i, 0.058 + 2.191i, 0.1 − 6.588i, one has
M (P ′ , 1)
21 M (P ′ , 21/20)
1·
>
·
M (P, 1)
20 M (P, 21/20)
(numerically 1.4818543 > 1.4817904).


8

LLUIS ERIKSSON

Table 1. Certified lower bounds C(n, k) ≥ L (exact rational certificates in
certs/witnesses.json), compared with Govil’s value n/(1 + k n ). The column
L is rounded down to seven decimals; the other columns are rounded to nearest.
n
2
2
2
2
2
3
3
3
3
3
4
4
4
4
4
5
5
5
5
5
6
6
6
6
6

k n/(1 + k n )
1/5
2/5
1/2
3/5
4/5
1/5
2/5
1/2
3/5
4/5
1/5
2/5
1/2
3/5
4/5
1/5
2/5
1/2
3/5
4/5
1/5
2/5
1/2
3/5
4/5

1.9230769
1.7241379
1.6000000
1.4705882
1.2195122
2.9761905
2.8195489
2.6666667
2.4671053
1.9841270
3.9936102
3.9001560
3.7647059
3.5410765
2.8376844
4.9984005
4.9493190
4.8484848
4.6392518
3.7659677
5.9996160
5.9755243
5.9076923
5.7325425
4.7538157

L L − n/(1 + k n )
1.9421640
1.7402403
1.6090230
1.4744937
1.2197460
2.9871581
2.8584979
2.7013048
2.4875920
1.9858945
3.9969460
3.9372907
3.8176892
3.5874362
2.8440145
4.9992269
4.9689308
4.8964559
4.6966354
3.7792196
5.9997896
5.9866884
5.9426724
5.7862055
4.7778104

1.91e-02
1.61e-02
9.02e-03
3.91e-03
2.34e-04
1.10e-02
3.89e-02
3.46e-02
2.05e-02
1.77e-03
3.34e-03
3.71e-02
5.30e-02
4.64e-02
6.33e-03
8.26e-04
1.96e-02
4.80e-02
5.74e-02
1.33e-02
1.74e-04
1.12e-02
3.50e-02
5.37e-02
2.40e-02

Proof. The verifier certifies M (P, 1)2 < U1 and M (P ′ , 21/20)2 < V2 by Sturm sequences as in
Section 6, evaluates |P ′ | at a rational point of |z| = 1 and |P | at a rational point of |z| = 21/20,
and compares the resulting rational bounds exactly (check M1).
□
8. Verification
The companion repository (MIT license)
https://github.com/lluiseriksson/boas-bernstein-small-disc
contains independent verification layers, all run by GitHub Actions.
(a) verify/verify zero float.py and verify/exactlib.py use exact rational arithmetic
only, and an AST audit confirms zero float literals, zero true divisions and zero power
operators. This layer covers the algebra of Theorem 2 for 2 ≤ n ≤ 60, the explicit
polynomials Pn,k , 21 certified instances of Theorem 1, the table, Proposition 14, and the
identities of Proposition 3.
(b) verify/hp check.py is an independent 50 digit mpmath audit of the first order gain
of Theorem 1 for 2 ≤ n ≤ 10, the extremal trigonometric polynomial, the limit in
Theorem 2(iii), the function Γ, and Proposition 14.


BOAS’S PROBLEM FOR k < 1

9

(c) pytest -W error runs with negative controls: Govil’s polynomial lies on the boundary
of the admissible class, the sharp bound ∥z n + k n ∥ = 1 + k n is accepted with any positive
slack and rejected with any negative slack, and tampered certificates are rejected.
(d) lean/Boas.lean uses Lean 4.36.0 with the core library only and is built with warnings as errors. It checks the arithmetic margins (theoremA margin, rouche margin,
frr value, the n = 2 witness), not the analytic arguments. Every axiom report lies
within {propext, Quot.sound}; there is no sorry and no Classical.choice.
9. Open problems
The exact value of C(n, k) for 0 < k < 1 remains open for every n ≥ 2. Our results suggest
three concrete questions. (1) Prove Conjecture 4; by Lemma 13 it remains to handle quadratics
with |P (0)| < k(|P ′ (0)| + k). (2) Determine the second order term in Theorem 2; for n = 2 the
conjectured value is −2k 3 . (3) Near k = 1, Govil’s value n/(1 + k n ) seems to be correct to high
order; for n = 2 the excess appears to be 18 (1 − k)4 . Is C(n, k) − n/(1 + k n ) = O((1 − k)4 ) for
every n?
References
[1] C. Frappier, Q. I. Rahman and St. Ruscheweyh, New inequalities for polynomials, Trans. Amer. Math. Soc.
288 (1985), 69-99.
[2] C. Frappier, Note on Bernstein’s inequality for the third derivative of a polynomial, J. Inequal. Pure Appl.
Math. 5 (2004), no. 1, Article 7.
[3] N. K. Govil, On the derivative of a polynomial, Proc. Amer. Math. Soc. 41 (1973), 543-546.
[4] N. K. Govil, On a theorem of S. Bernstein, Proc. Nat. Acad. Sci. India 50 (1980), 50-52.
[5] S. Gulzar, R. Kumar and M. A. Bhat, On operators preserving inequalities between polynomials,
arXiv:2411.19821 (2024).
[6] P. D. Lax, Proof of a conjecture of P. Erdős on the derivative of a polynomial, Bull. Amer. Math. Soc. 50
(1944), 509-513.
[7] M. A. Malik, On the derivative of a polynomial, J. London Math. Soc. (2) 1 (1969), 57-60.
[8] Q. I. Rahman and G. Schmeisser, Analytic Theory of Polynomials, London Math. Soc. Monographs 26, Oxford
University Press, 2002.
[9] St. Ruscheweyh, Convolutions in Geometric Function Theory, Les Presses de l’Université de Montréal, 1982.
[10] T. B. Singh, M. T. Devi and B. Chanam, Sharpening of Bernstein and Turán type inequalities for polynomials,
J. Classical Anal. 18 (2021), 137-148.
[11] R. Thoudam, N. K. Singha and B. Chanam, Lower and upper bounds of integral mean estimate for polar
derivative of a polynomial, Ann. Univ. Craiova Math. Comput. Sci. Ser. 51 (2024), no. 2, 468-487.
