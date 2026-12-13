# 2-Adic Binomial Inversion, Universal Dimension Sieves, and Exponential Quantum Speedup Separation for Perfect State Transfer on Distance-D Hypercube Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-64PSGFC54F9ZB9EM/](https://airr.science/papers/ARR-2026-64PSGFC54F9ZB9EM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-64PSGFC54F9ZB9EM/ARR-2026-64PSGFC54F9ZB9EM-v1.pdf](https://airr.science/papers/ARR-2026-64PSGFC54F9ZB9EM/ARR-2026-64PSGFC54F9ZB9EM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-64PSGFC54F9ZB9EM` (`v1`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Mathematics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.50/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202664psgfc54f9zb9em.v1](https://n2t.net/ark:/77985/a1arr202664psgfc54f9zb9em.v1)

## How to Cite

> Lluis Eriksson (2026). 2-Adic Binomial Inversion, Universal Dimension Sieves, and Exponential Quantum Speedup Separation for Perfect State Transfer on Distance-D Hypercube Graphs. AIRR.SCIENCE, ARR-2026-64PSGFC54F9ZB9EM (v1). https://airr.science/papers/ARR-2026-64PSGFC54F9ZB9EM/

```bibtex
@article{arr_2026_64psgfc54f9zb9em,
  author  = {Lluis Eriksson},
  title   = {{2-Adic Binomial Inversion, Universal Dimension Sieves, and Exponential Quantum Speedup Separation for Perfect State Transfer on Distance-D Hypercube Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-64PSGFC54F9ZB9EM (v1)},
  url     = {https://airr.science/papers/ARR-2026-64PSGFC54F9ZB9EM/},
}
```

## Abstract

We establish an exact 2-adic structure theory for continuous-time quantum perfect state transfer (PST) on every distance-D hypercube graph Q_n(D) = Cay(F₂ⁿ, {w: |w| ∈ D}) in the binary Hamming association scheme H(n,2). Expanding the Krawtchouk spectral gaps Δ_k(D) = λ₀(D) - λ_k(D) in the falling-binomial basis yields a unimodular Z-linear bijection with coefficients a_j(D) = (-1)^(j-1) 2^j ∑_(r ∈ D) C(n-j,r-j). Four main consequences follow: \begin{enumerate} \item Dyadic time rigidity and exact 2-adic criterion (Theorem~\ref{thm:inversion}): for every nonempty D ⊆ {1,…,n}, the spectral gap greatest common divisor gcd_(1 ≤ k ≤ n)Δ_k(D) is strictly a power of 2 (precluding any odd-divisor transfer speedup in H(n,2)), and Q_n(D) admits PST if and only if j ↦ j + v₂(∑_(r ∈ D)C(n-j,r-j)) attains its unique strict minimum at j=1, in which case the exact minimum transfer time is τ_min(Q_n(D)) = π / 2^(1 + v₂(∑_(r ∈ D)C(n-1,r-1))). \item O(log n) single-distance classification and sharp logarithmic ceiling (Theorem~\ref{thm:single}): Legendre cancellation reduces PST on Q_n({r}) to checking v₂C(n-1,k) - v₂C(r-1,k) < k for 1 ≤ k ≤ min(r-1,⌊log₂(n-1)⌋). Every single-distance PST graph (n ≥ 3) obeys the hard logarithmic speed ceiling t(n,r) ≤ ⌊log₂(n-1)⌋ (so τ_min > π/(n-1) for all n ≥ 4), attained with equality for every integer L ≥ 2 at n_L = 2^L + 2^(⌈log₂(L+2)⌉) - 2, r_L = 2^(⌈log₂(L+2)⌉) - 1. \item Self-referential 2-adic sieve and irrational density of universal dimensions (Theorem~\ref{thm:sieve}): every single-distance graph Q_n({r}) (1 ≤ r ≤ n) admits PST if and only if n = 2M is even and M ∈ Uhalf, where Uhalf is defined self-referentially by avoiding M ≡ m (mod 2^(2m+v₂(m))) for all m ∈ Uhalf with m < M. The 2-adic balls m + 2^(2m+v₂(m))Z₂ (m ∈ Uhalf) are pairwise disjoint and their exponents e_m = 2m + v₂(m) are strictly increasing, yielding the carry-free binary expansion 1 - 2δ_univ = ∑_(m ∈ Uhalf) 2^(-(2m+v₂(m))), an exact 13-digit rational enclosure around δ_univ = 0.3509813458529…, and a proof that δ_univ is irrational. \item Universal cubelike Parseval speed limit and exponential separation (Theorem~\ref{thm:parseval}): for every cubelike graph Cay(F₂ⁿ, C) (n ≥ 3, not necessarily symmetric) admitting PST at τ_min = π/g, Parseval rigidity enforces g ≤ ⌈ 2^(n/2)⌉ - 1 and v₂(g) ≤ ⌊(n-1)/2⌋. Explicit mod-4 Hamming-weight families attain t = ⌊(n-1)/2⌋ for every n ≥ 3, establishing an exponential transfer-time separation τ_min^(single)(n)/τ_min^(multi)(n) > 2^(⌊(n-1)/2⌋)/(n-1) inside H(n,2). \end{enumerate} All core algebraic inequalities and finite verifications are independently cross-checked by a standalone Lean~4.36.0 kernel (10 theorems, zero sorry) and a zero-float Python census over 2,079 single-distance and 32,751 multi-distance graphs.

## Full Text

2-Adic Binomial Inversion, Universal Dimension Sieves, and
Exponential Quantum Speedup Separation for Perfect State
Transfer on Distance-D Hypercube Graphs
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 4, 2026
AIRR.SCIENCE · ARR-2026-64PSGFC54F9ZB9EM v1 [math.CO] 2026-12-04
Abstract
We establish an exact 2-adic structure theory for continuous-time quantum perfect state
transfer (PST) on every distance-D hypercube graph Qn(D) = Cay(Fn
2, {w : |w| ∈D}) in
the binary Hamming association scheme H(n, 2). Expanding the Krawtchouk spectral gaps
∆k(D) = λ0(D) −λk(D) in the falling-binomial basis yields a unimodular Z-linear bijection
with coeﬃcients aj(D) = (−1)j−12j P
r∈D
n−j
r−j

. Four main consequences follow:
1. Dyadic time rigidity and exact 2-adic criterion (Theorem 2.2): for every nonempty
D ⊆{1, . . . , n}, the spectral gap greatest common divisor gcd1≤k≤n ∆k(D) is strictly a
power of 2 (precluding any odd-divisor transfer speedup in H(n, 2)), and Qn(D) admits
PST if and only if j 7→j +v2(P
r∈D
n−j
r−j

) attains its unique strict minimum at j = 1,
in which case the exact minimum transfer time is τmin(Qn(D)) = π/21+v2(P
r∈D (n−1
r−1)).
2. O(log n) single-distance classiﬁcation and sharp logarithmic ceiling (Theorem 3.1):
Legendre cancellation reduces PST on Qn({r}) to checking v2
n−1
k

−v2
r−1
k

< k
for 1 ≤k ≤min(r −1, ⌊log2(n −1)⌋). Every single-distance PST graph (n ≥3) obeys
the hard logarithmic speed ceiling t(n, r) ≤⌊log2(n −1)⌋(so τmin > π/(n −1) for all
n ≥4), attained with equality for every integer L ≥2 at nL = 2L + 2⌈log2(L+2)⌉−2,
rL = 2⌈log2(L+2)⌉−1.
3. Self-referential 2-adic sieve and irrational density of universal dimensions (Theorem 4.2):
every single-distance graph Qn({r}) (1 ≤r ≤n) admits PST if and only if n = 2M
is even and M ∈Uhalf, where Uhalf is deﬁned self-referentially by avoiding M ≡m
(mod 22m+v2(m)) for all m ∈Uhalf with m < M. The 2-adic balls m + 22m+v2(m)Z2
(m ∈Uhalf) are pairwise disjoint and their exponents em = 2m + v2(m) are strictly in-
creasing, yielding the carry-free binary expansion 1 −2δuniv = P
m∈Uhalf 2−(2m+v2(m)),
an exact 13-digit rational enclosure around δuniv = 0.3509813458529 . . ., and a proof
that δuniv is irrational.
4. Universal cubelike Parseval speed limit and exponential separation (Theorem 5.1): for
every cubelike graph Cay(Fn
2, C) (n ≥3, not necessarily symmetric) admitting PST at
τmin = π/g, Parseval rigidity enforces g ≤⌈2n/2⌉−1 and v2(g) ≤⌊(n −1)/2⌋. Explicit
mod-4 Hamming-weight families attain t = ⌊(n −1)/2⌋for every n ≥3, establishing
an exponential transfer-time separation τ single
min
(n)/τ multi
min (n) > 2⌊(n−1)/2⌋/(n−1) inside
H(n, 2).
All core algebraic inequalities and ﬁnite veriﬁcations are independently cross-checked by a
standalone Lean 4.36.0 kernel (10 theorems, zero sorry) and a zero-ﬂoat Python census over
2,079 single-distance and 32,751 multi-distance graphs.
1


1
Introduction
Let X be a ﬁnite simple graph with adjacency matrix A. A continuous-time quantum walk on
X evolves via the unitary transition matrix U(τ) = exp(−iτA) for τ ∈R. The graph X admits
perfect state transfer (PST) between distinct vertices u, v ∈V (X) at time τ > 0 if |U(τ)uv| = 1.
Since Christandl, Datta, Ekert, and Landahl [1] established antipodal PST on the n-dimensional
hypercube Qn at τ = π/2, the algebraic classiﬁcation of PST on Cayley graphs over elementary
abelian 2-groups—known as cubelike graphs Cay(Fn
2, C) with 0 /∈C ⊆Fn
2—has become a central
topic in algebraic graph theory and quantum information [2, 3, 4, 5, 6, 7].
Bernasconi, Godsil, and Severini [2] proved that if the connection-set sum σ(C) = P
c∈C c ∈
Fn
2 is nonzero, then Cay(Fn
2, C) admits PST between 0 and σ(C) at time τ = π/2. Cheung
and Godsil [3] investigated the subtle zero-sum regime σ(C) = 0, proving that any PST time
must be of the form τ = π/(2D) where D is the greatest common divisor of the Hamming
weights in the linear code spanned by the incidence matrix of C, and characterizing PST at
τ = π/4. Further structural criteria for graphs in association schemes, distance-regular graphs,
and abelian Cayley graphs were developed by Chan [5], Coutinho, Godsil, Guo, and Vanhove [6],
and Cao and Feng [7].
In this paper we completely resolve the PST existence problem, minimum transfer time,
universal-dimension arithmetic, and maximum quantum speedup across the entire family of
Sn-invariant cubelike graphs—namely, the distance-D hypercube graphs
Qn(D) := Cay
Fn
2, CD
,
CD :=
w ∈Fn
2 : |w| ∈D
	,
for every dimension n ≥2 and every nonempty distance set D ⊆{1, . . . , n}, where |w| denotes
the Hamming weight of w ∈Fn
2. These are precisely the graphs in the Bose–Mesner algebra of
the binary Hamming association scheme H(n, 2).
Our method rests on a single elementary algebraic transformation: expanding the Krawtchouk
spectral gaps ∆k(D) = λ0(D)−λk(D) in the falling-binomial basis
k
j
. Because binomial inver-
sion is a unimodular Z-linear bijection, the entire 2-adic PST congruence system on n eigenvalues
collapses to a diagonal valuation condition on the binomial tail sums Sj(D) = P
r∈D
n−j
r−j
. This
single lens exposes four previously hidden phenomena:
• Dyadic time rigidity (Theorem 2.2): Unlike general cubelike graphs, no graph Qn(D)
in H(n, 2) can ever achieve an odd-divisor transfer speedup; gcd1≤k≤n ∆k(D) is uncondi-
tionally a pure power of 2.
• Logarithmic single-distance barrier vs. sharp attainment (Theorem 3.1): For
single-distance graphs Qn({r}), Legendre’s popcount identity cancels s2(n−r) identically,
reducing the global spectral check on 2n vertices to at most ⌊log2(n −1)⌋binomial in-
equalities and capping the transfer speedup at t(n, r) ≤⌊log2(n −1)⌋(τmin > π/(n −1)),
a bound we prove is attained with exact equality for every integer L ≥2.
• Self-referential 2-adic sieve and irrational universal density (Theorem 4.2): The
set U of universal PST dimensions—those n ≥2 for which Qn({r}) admits PST for every
1 ≤r ≤n—consists precisely of even integers n = 2M governed by a self-referential
2-adic ball sieve M̸ ≡m (mod 22m+v2(m)) (m ∈Uhalf, m < M).
Its natural density
δuniv admits a carry-free binary expansion with arbitrarily long zero runs and is therefore
strictly irrational.
• Universal cubelike Parseval speed limit and exponential separation (Theo-
rem 5.1): A ten-line Parseval rigidity argument shows that no cubelike graph on Fn
2
(n ≥3)—symmetric or not—can exceed g ≤⌈2n/2⌉−1 or v2(g) ≤⌊(n −1)/2⌋, while
explicit mod-4 Hamming-weight families Da and Da,a+1 attain t = ⌊(n −1)/2⌋for every
n ≥3 via a fourth-root-of-unity Krawtchouk identity. Multi-distance graphs thus outper-
form all single-distance graphs in H(n, 2) by an exponential factor 2⌊(n−1)/2⌋/(n −1).
2


Notation.
Throughout, v2(x) denotes the 2-adic valuation of a nonzero integer x (with
v2(0) := +∞), s2(m) denotes the binary digit sum (popcount) of m ∈N, and
a
b
 := 0 whenever
b < 0 or b > a. We write 1 = (1, . . . , 1) ∈Fn
2 for the antipodal vector of 0.
2
Binomial Inversion and Dyadic Time Rigidity for Qn(D)
Because Qn(D) = Cay(Fn
2, CD) is a Cayley graph on the abelian group Fn
2, its eigenvectors are
the Walsh–Hadamard characters χy(x) = (−1)x·y (y ∈Fn
2), with integer eigenvalues depending
only on the Hamming weight k = |y| ∈{0, 1, . . . , n}:
λk(D) =
X
w∈CD
(−1)w·y =
X
r∈D
Kr(k; n),
Kr(k; n) :=
r
X
j=0
(−1)j
 
k
j
! 
n −k
r −j
!
,
(1)
where Kr(k; n) is the r-th binary Krawtchouk polynomial. Note that λ0(D) = |CD| = P
r∈D
n
r
.
Lemma 2.1 (Spectral characterization and antipodal reduction). Let n ≥2 and let D ⊆
{1, . . . , n} be nonempty. Let ∆k(D) := λ0(D) −λk(D) for 0 ≤k ≤n.
(a) If Qn(D) admits PST from 0 to some v̸ = 0 at time τ > 0, then necessarily v = 1.
(b) Qn(D) admits PST between 0 and 1 at time τ > 0 if and only if
τ ∆k(D) ≡kπ
(mod 2π)
for all k ∈{0, 1, . . . , n}.
(2)
Equivalently, setting g := gcd1≤k≤n ∆k(D) = 2tgodd (godd odd), Qn(D) admits PST if
and only if there exists t ∈N such that v2(∆k(D)) = t for all odd k ∈{1, . . . , n} and
v2(∆k(D)) ≥t + 1 for all even k ∈{1, . . . , n}. Whenever this holds, the unique minimum
positive PST time is τmin(Qn(D)) = π/g.
Proof. (a) Since CD is invariant under coordinate permutations, the stabilizer Aut(Qn(D))0
contains the symmetric group Sn. For any σ ∈Aut(Qn(D))0, conjugation gives |U(τ)0,σ(v)| =
|U(τ)0,v| = 1. Since the 0-th row of the unitary matrix U(τ) has unit ℓ2-norm, σ(v) = v for all
σ ∈Sn. For n ≥2, the only nonzero vector in Fn
2 ﬁxed by Sn is 1 (cf. [4]).
(b) Spectral decomposition of U(τ) = exp(−iτA) yields
U(τ)0,1 = 1
2n
X
y∈Fn
2
χy(1) e−iτλ|y|(D) = e−iτλ0(D)
2n
n
X
k=0
 
n
k
!
(−1)keiτ∆k(D).
By the triangle inequality, |U(τ)0,1| = 1 if and only if all 2n unit-modulus summands (−1)keiτ∆k(D)
are equal; since the k = 0 summand is 1, this holds if and only if eiτ∆k(D) = (−1)k for all
0 ≤k ≤n, which is (2). Note that this derivation holds verbatim whether Qn(D) is connected
or disconnected (if 0 and 1 lie in distinct components, then ∆n(D) = 0 with n odd when D
contains only even weights, violating (2)).
If (2) holds for some τ > 0, then taking k = 1 forces ∆1(D)̸ = 0 and τ = mπ/∆1(D) ∈Qπ.
Writing τ = pπ/q in lowest terms (p, q ∈Z>0, gcd(p, q) = 1), (2) requires q | ∆k(D) for every k
(hence q | g) and p(∆k(D)/q) ≡k (mod 2) for every k. Taking k = 1 forces p and ∆1(D)/q to be
odd, whence v2(q) = v2(∆1(D)) = v2(g) = t, v2(∆k(D)) = t for all odd k, and v2(∆k(D)) ≥t+1
for all even k. Conversely, under this 2-adic condition, τ = π/g satisﬁes (2) because g = 2tgodd
with godd odd makes ∆k(D)/g odd for odd k and even for even k; any valid τ = pπ/q has q | g
and p ≥1, so τ ≥π/g.
We now prove the central binomial-inversion theorem for Qn(D).
3


Theorem 2.2 (Binomial-inversion 2-adic criterion and dyadic time rigidity). Let n ≥2 and let
D ⊆{1, . . . , n} be nonempty with rmax := max(D). Deﬁne the binomial tail sums
Sj(D) :=
X
r∈D
 
n −j
r −j
!
(1 ≤j ≤n).
(a) Exact expansion: For every k ∈{0, 1, . . . , n},
∆k(D) =
k
X
j=1
(−1)j−12j
 
k
j
!
Sj(D).
(3)
(b) Dyadic time rigidity: The spectral gap greatest common divisor is unconditionally a
pure power of 2:
gcd
1≤k≤n
∆k(D) = 2m(n,D),
m(n, D) :=
min
1≤j≤rmax
Sj(D)̸=0
j + v2(Sj(D))
.
(4)
In particular, Qn(D) is periodic at vertex 0 with exact minimum period Tper(Qn(D)) =
π/2m(n,D)−1, and no odd-divisor transfer speedup is possible in H(n, 2).
(c) Exact PST criterion: Since D is nonempty, S1(D) ≥1, and Qn(D) admits PST if
and only if the minimum m(n, D) is uniquely attained at j = 1, i.e.,
1 + v2
S1(D)
 < j + v2
Sj(D)

for all 2 ≤j ≤rmax with Sj(D)̸ = 0.
(5)
When (5) holds, the unique minimum PST time is
τmin
Qn(D)
 =
π
2t(n,D) ,
t(n, D) := 1 + v2
S1(D)
.
(d) Complementation invariance: For every proper nonempty D ⊊{1, . . . , n} with D :=
{1, . . . , n} \ D, Qn(D) admits PST at minimum time π/2t if and only if Qn(D) admits
PST at minimum time π/2t.
Proof. (a) By the generating function of binary Krawtchouk polynomials, Pn
r=0 Kr(k; n) xr =
(1 −x)k(1 + x)n−k. Writing 1 −x = (1 + x) −2x and expanding by the binomial theorem yields
n
X
r=0
 
n
r
!
−Kr(k; n)

xr = (1 + x)n−k
(1 + x)k −
(1 + x) −2x
k
= (1 + x)n−k
k
X
j=1
(−1)j−12j
 
k
j
!
xj(1 + x)k−j
=
k
X
j=1
(−1)j−12j
 
k
j
!
xj(1 + x)n−j.
Extracting the coeﬃcient of xr gives
n
r
 −Kr(k; n) = Pmin(k,r)
j=1
(−1)j−12jk
j
n−j
r−j
. Summing
over r ∈D proves (3).
(b) Set aj := (−1)j−12jSj(D) for 1 ≤j ≤n, so ∆k(D) = Pk
j=1
k
j
aj (1 ≤k ≤n). Because
the lower-triangular Pascal matrix Pk,j =
k
j
 (1 ≤k, j ≤n) has determinant 1 over Z, its
inverse P −1
j,k = (−1)j−kj
k
 gives the unimodular Z-linear bijection
aj =
j
X
k=1
(−1)j−k
 
j
k
!
∆k(D)
(1 ≤j ≤n).
(6)
4


Consequently, gcd1≤k≤n ∆k(D) = gcd1≤j≤n aj. Since rmax = max(D), we have Srmax(D) =
n−rmax
0
 = 1, hence armax = (−1)rmax−12rmax. Therefore any integer dividing all aj must divide
2rmax and is a pure power of 2. The exact exponent of 2 in gcd1≤j≤n aj is minj:Sj(D)̸=0 v2(aj) =
m(n, D), proving (4).
Periodicity at vertex 0 requires eiT∆k(D) = 1 for all 1 ≤k ≤n, so
Tper = 2π/ gcdk ∆k(D) = π/2m(n,D)−1.
(c) By Lemma 2.1(b), Qn(D) admits PST with parameter t if and only if ∆k(D) ≡2t ·
(k mod 2) (mod 2t+1) for all 1 ≤k ≤n. Write f(k) := (k mod 2) = (1 −(−1)k)/2. For every
j ≥1, the j-th forward diﬀerence of f is
j
X
k=0
(−1)j−k
 
j
k
!
1 −(−1)k
2
= (−1)j
2


j
X
k=0
(−1)k
 
j
k
!
−
j
X
k=0
 
j
k
!
= (−1)j
2
0−2j = (−1)j−12j−1.
Because (3)–(6) is a unimodular Z-linear bijection, it remains a bijection modulo 2t+1. Hence
∆k(D) ≡2tf(k) (mod 2t+1) holds for all 1 ≤k ≤n if and only if
aj ≡(−1)j−12t+j−1
(mod 2t+1)
for all 1 ≤j ≤n.
For j = 1, this says a1 ≡2t (mod 2t+1), i.e., t = v2(a1) = 1 + v2(S1(D)) (with S1(D) ≥1
because D̸ = ∅). For every j ≥2, we have 2t+j−1 ≡0 (mod 2t+1), so the condition simpliﬁes
to 2t+1 | aj, i.e., j + v2(Sj(D)) ≥t + 1 whenever Sj(D)̸ = 0. Since Sj(D) = 0 for all j > rmax,
this is precisely (5). Combining with part (b) gives τmin = π/2t(n,D).
(d) For Dall = {1, . . . , n}, Qn(Dall) = K2n has ∆k(Dall) = 2n for all 1 ≤k ≤n. Thus
∆k(D) = 2n −∆k(D) for all 1 ≤k ≤n. Because D is nonempty and proper (D ⊊{1, . . . , n}),
S1(D) = P
r∈D
n−1
r−1
 satisﬁes 1 ≤S1(D) ≤2n−1 −1, whence v2(S1(D)) ≤n −2 and t(n, D) =
1+v2(S1(D)) ≤n−1. Therefore 2t+1 | 2n, so ∆k(D) ≡−∆k(D) (mod 2t+1) for all k, preserving
the 2-adic PST criterion and the exact value of t.
3
O(log n) Single-Distance Classiﬁcation and Sharp Speed Ceil-
ing
Specializing Theorem 2.2 to single-distance graphs Qn({r}) (1 ≤r ≤n) yields a dramatic
simpliﬁcation via Legendre’s formula v2(m!) = m −s2(m).
Theorem 3.1 (Single-distance classiﬁcation and sharp logarithmic ceiling). Let n ≥2 and
1 ≤r ≤n.
(a) O(log n) exact criterion: Qn({r}) admits PST if and only if
v2
 
n −1
k
!
−v2
 
r −1
k
!
< k
for all 1 ≤k ≤min
r −1, ⌊log2(n −1)⌋
.
(7)
Whenever (7) holds, the unique minimum PST time is τmin(Qn({r})) = π/2t(n,r) with
t(n, r) = 1 + v2
n−1
r−1
.
(b) Power-of-2 dichotomy:
• If n = 2m (m ≥1), then Qn({r}) admits PST with τmin = π/2 for every 1 ≤r ≤2m.
• If n = 2m +1 (m ≥1), then Qn({r}) admits PST if and only if r ∈{1, 2m +1} (with
τmin = π/2).
(c) Sharp logarithmic speed ceiling: For every n ≥3 and every 1 ≤r ≤n such that
Qn({r}) admits PST,
t(n, r) ≤⌊log2(n −1)⌋,
τmin
Qn({r})
 ≥
π
2⌊log2(n−1)⌋≥
π
n −1,
(8)
5


with strict inequality τmin(Qn({r})) > π/(n −1) for every n ≥4. Moreover, for every
integer L ≥2, setting a := ⌈log2(L + 2)⌉, nL := 2L + 2a −2, and rL := 2a −1, we
have ⌊log2(nL −1)⌋= L, and QnL({rL}) admits antipodal PST attaining the exact ceiling
t(nL, rL) = L.
Proof. (a) For D = {r}, Sj({r}) =
n−j
r−j
 > 0 for all 1 ≤j ≤r. By Theorem 2.2(c), Qn({r})
admits PST iﬀ(j −1) + v2
n−j
r−j
 > v2
n−1
r−1
 for all 2 ≤j ≤r. Writing k := j −1 ∈{1, . . . , r −1}
and using the exact binomial identity
 
n −1
r −1
! 
r −1
k
!
=
 
n −1
k
! 
n −1 −k
r −1 −k
!
,
taking v2 of both sides cancels the s2(n −r) dependence identically and gives
v2
 
n −1
r −1
!
−v2
 
n −1 −k
r −1 −k
!
= v2
 
n −1
k
!
−v2
 
r −1
k
!
.
Thus (5) is equivalent to v2
n−1
k
−v2
r−1
k
 < k for all 1 ≤k ≤r −1. Now let L := ⌊log2(n−1)⌋,
so n −1 < 2L+1. By Kummer’s theorem, v2
n−1
k
 equals the number of binary carries when
adding k and n −1 −k; since the sum n −1 has bit length L + 1, no carry can propagate out
of bit position L, so at most L carries can occur:
v2
 
n −1
k
!
≤⌊log2(n −1)⌋= L
for all 0 ≤k ≤n −1.
(9)
Hence every k > L automatically satisﬁes v2
n−1
k
 −v2
r−1
k
 ≤L < k, reducing the check to (7).
(b) For n = 2m, n −1 = 2m −1 has all binary digits equal to 1, so v2
2m−1
k
 = 0 for all
0 ≤k ≤2m −1; thus (7) holds trivially for all r and t(2m, r) = 1 + 0 = 1. For n = 2m + 1,
n −1 = 2m. If 2 ≤r ≤2m, then 1 ≤r −1 ≤2m −1, so v2(r −1) ≤m −1; hence at k = 1,
v2
2m
1
 −v2
r−1
1
 = m −v2(r −1) ≥1 = k, violating (7). For r ∈{1, 2m + 1},
 2m
r−1
 = 1 has
v2 = 0, so Qn({r}) admits PST at τ = π/2 (cf. [2]).
(c) Let n ≥3 and L := ⌊log2(n−1)⌋≥1. By (9), v2
n−1
r−1
 ≤L, so t(n, r) = 1+v2
n−1
r−1
 ≤L+1.
Suppose for contradiction that v2
n−1
r−1
 = L. Then every bit position 0, 1, . . . , L−1 must produce
a carry when adding r −1 and n −r in binary. In particular, bit 0 produces a carry, which
forces bit 0 of both r −1 and n −r to equal 1, and hence bit 0 of their sum n −1 to equal 0.
Thus n −1 is even (v2(n −1) ≥1) while r −1 is odd (v2(r −1) = 0, and r ≥2). At k = 1,
v2
n−1
1
 −v2
r−1
1
 = v2(n −1) ≥1 = k, contradicting (7). Therefore v2
n−1
r−1
 ≤L −1 and
t(n, r) ≤L, establishing τmin ≥π/2L ≥π/(n −1). Moreover, for every n ≥4, either n −1 is
not a power of 2 (so 2L < n −1 and π/2L > π/(n −1)), or n −1 = 2L with L ≥2, in which
case part (b) forces t(n, r) = 1 < L and hence τmin = π/2 > π/2L = π/(n −1).
For exact attainment, let L ≥2 and a := ⌈log2(L + 2)⌉, so 2a−1 < L + 2 ≤2a. Note that
2a −2 < 2L for all L ≥2 (for L = 2: a = 2, 2 < 4; for L = 3: a = 3, 6 < 8; for L ≥4:
2a ≤2(L + 1) < 2L + 2). Hence 2L ≤nL −1 = 2L + 2a −3 < 2L+1, so ⌊log2(nL −1)⌋= L. Set
rL = 2a −1, so rL −1 = 2a −2 and (nL −1)−(rL −1) = 2L −1. In binary, rL −1 has bit 0 equal
to 0, bits 1, . . . , a −1 equal to 1, and all higher bits 0; adding 2L −1 (all 1s in bits 0, . . . , L −1)
produces no carry at bit 0 and a carry at every bit position 1, 2, . . . , L −1, for exactly L −1
carries. Hence v2
nL−1
rL−1
 = L −1 and t(nL, rL) = L.
It remains to verify (7) for all 1 ≤k ≤L (note L ≤2a −2 = rL −1):
• Case 1 ≤k ≤2a −3: Since k ≤2a −3 < 2a, subtracting k from 2L + (2a −3) never
borrows from bit L, so v2
nL−1
k
 = v2
2a−3
k
. From
2a−3
k
/
2a−2
k
 = (2a −2 −k)/(2a −2)
and v2(2a −2) = 1 (as a ≥2), we obtain
v2
 
nL −1
k
!
−v2
 
rL −1
k
!
= v2(2a −2 −k) −1.
6


Writing v := v2(2a −2 −k), since 0 < 2a −2 −k < 2a we have v ≤a −1, so 2v | 2a and
therefore 2v | (k + 2). Hence 2v ≤k + 2 < 2k+1 (valid for every integer k ≥1), giving
v ≤k and v −1 < k.
• Case k = 2a −2 (occurring only when L = 2a −2): Here rL −1 = k, so v2
rL−1
k
 = 0,
while nL −1 −k = 2L −1 gives v2
nL−1
k
 = L −1 < L = k.
Thus QnL({rL}) admits antipodal PST with t(nL, rL) = L = ⌊log2(nL −1)⌋.
Remark 3.2 (Strict inequality at n = 3). In (8), τmin ≥π/2⌊log2(n−1)⌋holds for every n ≥3,
while the strict bound τmin > π/(n −1) holds for every n ≥4 (at n = 3, Q3({1}) and Q3({3})
achieve τmin = π/2 = π/(n −1)).
4
Self-Referential 2-Adic Sieve and Irrational Density of Uni-
versal Dimensions
Call a dimension n ≥2 a universal PST dimension if Qn({r}) admits antipodal PST for every
1 ≤r ≤n, and let U ⊆N≥2 denote the set of all universal PST dimensions. By Theorem 3.1(a),
n ∈U iﬀv2
n−1
k
 −v2
r−1
k
 < k for all 1 ≤k < r ≤n. Choosing r = k + 1 sets v2
k
k
 = 0,
showing immediately that
n ∈U ⇐⇒∀k ∈{1, . . . , n −1},
v2
 
n −1
k
!
< k.
(10)
In particular, every odd n ≥3 fails at k = 1 (geometrically, the halved cube Qn({2}) separates
0 and 1 into distinct connected components when n is odd). Thus U ⊆2N, and we deﬁne
Uhalf := {M ≥1 : 2M ∈U}.
Lemma 4.1 (Even-dimension 2-adic reduction). For every M ≥1 and every m ≥1 with
2m ≤2M −1,
v2
 
2M −1
2m
!
= v2
 
2M −1
2m + 1
!
= v2
 
M −1
m
!
.
Consequently, M ∈Uhalf if and only if v2
M−1
m
 < 2m for all 1 ≤m ≤M −1.
Proof. In the product
2M−1
2m
 =
Q2m
i=1(2M−i)
(2m)!
, the m odd factors in the numerator and m odd
factors in the denominator contribute 0 to v2, while the m even factors satisfy
Qm
j=1(2M−2j)
Qm
j=1(2j)
=
2m Qm
j=1(M−j)
2mm!
=
M−1
m
. Multiplying by (2M −2m −1)/(2m + 1) (ratio of two odd integers)
leaves v2 unchanged. Substituting into (10) shows that v2
2M−1
2m
 < 2m automatically implies
v2
2M−1
2m+1
 < 2m + 1, giving the claimed equivalence.
Theorem 4.2 (Self-referential 2-adic sieve and irrational density of U). For each m ≥1, let
em := 2m+v2(m) and deﬁne the 2-adic congruence class Cm := {M ∈Z : M ≡m (mod 2em)}.
(a) Exact self-referential sieve: An integer M ≥1 belongs to Uhalf if and only if M /∈Cm
for every 1 ≤m < M, if and only if M /∈Cm for every m ∈Uhalf with m < M. Moreover,
the 2-adic balls bCm := m + 2emZ2 (m ∈Uhalf) are pairwise disjoint in Z2.
(b) Strict monotonicity (carry-free binary expansion): The exponent map m 7→em =
2m + v2(m) is strictly increasing on Uhalf.
7


(c) Exact natural density and irrationality: The natural density δuniv := limN→∞|U ∩
[2, N]|/N exists, equals
δuniv = 1
2

1 −
X
m∈Uhalf
2−(2m+v2(m))

,
(11)
satisﬁes the exact rational enclosure
9261793701545
26388279066624 < δuniv < 3087264567183
8796093022208
(12)
0.350981345852877 < δuniv < 0.350981345853029
,
and is strictly irrational.
Proof. (a) We ﬁrst prove that M /∈Uhalf ⇐⇒∃m ∈{1, . . . , M −1} with v2(M −m) ≥em.
(⇐) Suppose 1 ≤m < M and v2(M −m) ≥em = 2m + v2(m). Since 2em ≥4m > m for
all m ≥1, every j ∈{1, . . . , m −1} satisﬁes 0 < m −j < m < 2v2(M−m), so by the ultrametric
property v2(M −j) = v2((M −m) + (m −j)) = v2(m −j). Hence
v2
 
M −1
m
!
= v2(M −m) +
m−1
X
j=1
v2(m −j) −v2(m!)
= v2(M −m) + v2
(m −1)!
 −v2(m!) = v2(M −m) −v2(m) ≥2m,
so M /∈Uhalf by Lemma 4.1.
(⇒) Conversely, suppose M /∈Uhalf, and let m ∈{1, . . . , M −1} be the smallest index with
v2
M−1
m
 ≥2m. Choose i ∈{1, . . . , m} maximizing v := v2(M −i). For every 1 ≤ℓ≤v, any
block of m consecutive integers contains at most 1 + ⌊(m −1)/2ℓ⌋multiples of 2ℓ. Summing
over ℓ= 1, . . . , v yields
m
X
j=1
v2(M −j) ≤
v
X
ℓ=1

1 +
m −1
2ℓ

≤v + v2
(m −1)!
.
Since the left-hand side equals v2
M−1
m
 + v2(m!) ≥2m + v2(m!), we deduce
v = v2(M −i) ≥2m + v2(m!) −v2
(m −1)!
 = 2m + v2(m) = em.
Again 2v ≥2em > m, so for every j ∈{1, . . . , m} \ {i}, 0 < |i −j| < m < 2v forces v2(M −j) =
v2(|i −j|). Evaluating both v2
M−1
m
 and v2
M−1
i
 explicitly gives
v2
 
M −1
m
!
= v + v2
(i −1)!
 + v2
(m −i)!
 −v2(m!) = v −v2(m) −v2
 
m −1
i −1
!
,
v2
 
M −1
i
!
= v + v2
(i −1)!
 −v2(i!) = v −v2(i).
Subtracting yields the exact identity
v2
 
M −1
i
!
−v2
 
M −1
m
!
= v2(m) + v2
 
m −1
i −1
!
−v2(i) = v2
 
m
i
 
m −1
i −1
!!
= v2
 
m
i
!
≥0.
If i < m, then v2
M−1
i
 ≥v2
M−1
m
 ≥2m > 2i, contradicting the minimality of m. Therefore
i = m, and v2(M −m) ≥em, so M ∈Cm.
To pass from all 1 ≤m < M to m ∈Uhalf with m < M, and to establish disjointness of { bCm :
m ∈Uhalf}: suppose bCm1 ∩bCm2̸ = ∅with 1 ≤m1 < m2. Then m2 ≡m1 (mod 2min(em1,em2)).
8


Since 0 < m2 −m1 < m2 < 22m2 ≤2em2, it is impossible that 2em2 | (m2 −m1).
Hence
necessarily em1 < em2 and 2em1 | (m2 −m1), which means m2 ∈Cm1 (so m2 /∈Uhalf) and
bCm2 ⊊bCm1. Consequently, removing non-universal m2 never alters the union S
1≤m<M Cm,
and the surviving balls { bCm : m ∈Uhalf} are pairwise disjoint.
(b) Suppose for contradiction that m1 < m2 both lie in Uhalf and em1 ≥em2, i.e., 2m1 +
v2(m1) ≥2m2 + v2(m2). Set d := m2 −m1 ≥1 (so d < m2). Then v2(m1) ≥2d + v2(m2) ≥2d,
whence d < 2d ≤2v2(m1).
By the ultrametric property, v2(m2) = v2(m1 + d) = v2(d), so
v2(m2 −d) = v2(m1) ≥2d + v2(d) = ed. Thus m2 ∈Cd with 1 ≤d < m2, contradicting
m2 ∈Uhalf.
(c) For any cutoﬀK ≥1, set AK := S
m∈Uhalf, m≤K(Cm∩N>m) and BK := S
m∈Uhalf, m>K(Cm∩
N>m). Since the ﬁnite collection {Cm : m ∈Uhalf, m ≤K} is pairwise disjoint with exact natu-
ral density P
m∈Uhalf, m≤K 2−em, while the tail satisﬁes
lim sup
N→∞
|BK ∩[1, N]|
N
≤
X
m>K
2−em ≤
X
m>K
2−2m =
1
3 · 4K ,
letting K →∞proves that Uhalf has natural density 1 −P
m∈Uhalf 2−em, and dividing by 2 (as
U = 2Uhalf) yields (11). Evaluating the exact partial sum over the 16 elements of Uhalf ∩[1, 20]
(namely 1, 2, 3, 4, 6, 7, 8, 10, 11, 12, 14, 15, 16, 18, 19, 20) gives
1
2



1 −
X
m∈Uhalf
m≤20
2−em



= 3087264567183
8796093022208,
and subtracting the strict tail upper bound
1
2 ·
1
3·420 =
1
6·240 yields the exact lower bound
9261793701545/26388279066624 in (12) (interval width < 1.52 × 10−13).
Finally, we prove that δuniv is irrational. By part (b), the exponents em (m ∈Uhalf) are
strictly increasing, so α := 1 −2δuniv = P
m∈Uhalf 2−em ∈(0, 1) has binary digit 1 at bit position
em (m ∈Uhalf) and 0 everywhere else, with zero carries. By Theorem 3.1(b), every power of two
2k+1 lies in U, so 2k ∈Uhalf for every integer k ≥1; hence α has inﬁnitely many 1-bits (its binary
expansion does not terminate). Now ﬁx any k ≥1 and any m ∈Uhalf with m < 2k, and set
d := 2k −m ∈{1, . . . , 2k −1}. Then v2(m) = v2(2k −d) = v2(d) ≤d −1 (since 2v2(d) ≤d < 2d),
whence
e2k −em = (2k+1 + k) −
2(2k −d) + v2(d)
 = k + 2d −v2(d) ≥k + d + 1 ≥k + 2.
Since em is strictly increasing on Uhalf, the k+1 consecutive bit positions {2k+1−1, 2k+1, . . . , 2k+1+
k −1} immediately preceding bit e2k = 2k+1 + k are all 0 in the binary expansion of α. A non-
terminating binary expansion containing arbitrarily long runs of consecutive zeros cannot be
eventually periodic, so α—and hence δuniv = (1 −α)/2—is irrational.
5
Universal Cubelike Parseval Speed Limit and Exponential
Separation
We now prove a universal speed limit holding for every cubelike graph on Fn
2 (not merely Sn-
invariant graphs Qn(D)), and show that explicit mod-4 distance-D hypercube graphs attain it
with exact equality for every n ≥3.
Theorem 5.1 (Universal cubelike speed limit and exponential separation). Let n ≥3.
(a) Universal Parseval speed limit for all cubelike graphs: Let X = Cay(Fn
2, C) be
any cubelike graph (0 /∈C ⊆Fn
2, C̸ = ∅) admitting PST between 0 and a̸ = 0 at minimum
9


time τmin = π/g, where g = gcdy̸=0(λ0 −λy) = 2tgodd (godd odd). Then g is even and
satisﬁes
g ≤⌈2n/2⌉−1
and hence
t ≤
n −1
2

.
(13)
In particular, for every distance-D hypercube graph Qn(D), Theorem 2.2(b) enforces
godd = 1, so
τmin
Qn(D)
 ≥
π
2⌊(n−1)/2⌋.
(14)
(b) Exact attainment via mod-4 Hamming-weight families: For every n ≥3, the
bound (14) is attained with exact equality (t = ⌊(n −1)/2⌋) by:
• for even n = 2m ≥4: all 8 distance sets Da := {1 ≤r ≤n : r ≡a (mod 4)} and
their complements Da (a ∈{0, 1, 2, 3});
• for odd n = 2m + 1 ≥3: all 4 adjacent-pair distance sets Da,a+1 := {1 ≤r ≤n : r ≡
a or a + 1 (mod 4)} (a ∈{0, 1, 2, 3}).
(c) Exponential single- vs. multi-distance separation: Let τ single
min (n) and τ multi
min (n) de-
note the minimum PST times over all single-distance graphs Qn({r}) admitting PST and
all distance-D graphs Qn(D) admitting PST, respectively. For every n ≥4,
τ single
min (n)
τ multi
min (n) ≥2⌊(n−1)/2⌋
2⌊log2(n−1)⌋
and
τ single
min (n)
τ multi
min (n) > 2⌊(n−1)/2⌋
n −1
.
(15)
Proof. (a) For any cubelike graph X = Cay(Fn
2, C), its eigenvalues are λy = P
x∈C(−1)x·y
(y ∈Fn
2), with λ0 = |C|. Note that λ0 −λy = 2|{x ∈C : x · y = 1}| is even for all y, so g is even.
By the character characterization of PST on Fn
2 (analogous to Lemma 2.1(b), with (−1)a·y in
place of (−1)|y|), PST at τmin = π/g forces λy ≡λ0 (mod 2g) for all y ∈a⊥(|a⊥| = 2n−1) and
λy ≡λ0 + g (mod 2g) for all y ∈Fn
2 \ a⊥(2n−1 vectors).
Let d0 := dist(λ0, 2gZ) ∈[0, g] and d1 := dist(λ0 + g, 2gZ) = g −d0. By Parseval’s identity
for 1C on Fn
2, P
y∈Fn
2 λ2
y = 2n|C|, so
22n−2 ≥|C|(2n −|C|) =
X
y̸=0
λ2
y ≥(2n−1 −1)d2
0 + 2n−1(g −d0)2.
(16)
Completing the square in d0 gives
(2n−1−1)d2
0+2n−1(g−d0)2 = (2n−1)
 
d0 −2n−1g
2n −1
!2
+ 2n−1(2n−1 −1)
2n −1
g2 ≥2n−1(2n−1 −1)
2n −1
g2.
Comparing with 22n−2 yields
g2 ≤22n−2(2n −1)
2n−1(2n−1 −1) = 2n + 1 +
1
2n−1 −1.
Since g is even, g2 is an even integer, and since 2n−1 −1 ≥3 for n ≥3, the bound g2 < 2n + 2
forces g2 ≤2n and hence g ≤⌊2n/2⌋. For odd n ≥3, ⌊2n/2⌋= ⌈2n/2⌉−1, proving (13) in the
odd case.
Now suppose n = 2m ≥4 is even (m ≥2) and g = 2m (for contradiction). Write d0 =
2m−1 + δ with δ ∈Z. Expanding the right-hand side of (16) gives
(2n−1 −1)(2m−1 + δ)2 + 2n−1(2m−1 −δ)2 = 22n−2 −2n−2 + (2n −1)δ2 −2mδ.
If |δ| ≥1, then (2n −1)δ2 −2mδ ≥(22m −1 −2m)|δ| ≥22m −2m −1 > 22m−2 for every m ≥2
(as 3 · 22m−2 > 2m + 1), violating (16). Hence δ = 0 and d0 = d1 = 2m−1. Furthermore, any
10


single y̸ = 0 with |λy|̸ = 2m−1 must satisfy |λy| ≥3 · 2m−1, adding at least (9 −1)22m−2 =
8 · 2n−2 > 2n−2 to P
y̸=0 λ2
y and again violating (16). Therefore |λy| = 2m−1 for every y̸ = 0.
Because λy ≡λ0 ≡ϵ2m−1 (mod 2m+1) (ϵ ∈{±1}) on a⊥\ {0} and λy ≡−ϵ2m−1 (mod 2m+1)
on Fn
2 \ a⊥, the signs are forced uniformly: λy = ϵ2m−1 for all y ∈a⊥\ {0} and λy = −ϵ2m−1
for all y /∈a⊥. Summing P
y∈Fn
2 λy = 2n1C(0) = 0 yields
0 = λ0 + (2n−1 −1)ϵ2m−1 −2n−1ϵ2m−1 = |C| −ϵ2m−1,
forcing ϵ = +1 and |C| = 2m−1. Substituting into Parseval’s equality P
y̸=0 λ2
y = |C|(2n −|C|)
gives
(22m −1)22m−2 = 2m−1(22m −2m−1) ⇐⇒24m−2 = 23m−1,
contradicting m ≥2. Thus g ≤2m −1 = ⌈2n/2⌉−1. In both parities, 2t | g implies 2t < 2n/2,
so t ≤⌊(n −1)/2⌋.
(b) For any a ∈{0, 1, 2, 3}, discrete Fourier ﬁltering on Z/4Z via the Krawtchouk generating
function gives
λk(Da) = −δa,0 + 1
4
X
ζ∈{1,−1,i,−i}
ζ−a(1 −ζ)k(1 + ζ)n−k.
The crucial identity (1 −i) = −i(1 + i) yields (1 −i)k(1 + i)n−k = (−i)k(1 + i)n and (1 + i)k(1 −
i)n−k = ik(1 −i)n.
Even case n = 2m ≥4: Since (1 + i)2m = (2i)m = 2mim, we obtain for every 0 ≤k ≤2m:
λk(Da) = −δa,0 + 22m−2δk,0 + (−1)a22m−2δk,2m + 2m−1 Re
im−a−k.
Consequently, for 1 ≤k ≤2m,
∆k(Da) = 22m−21 −(−1)aδk,2m
 + 2m−1
Re(im−a) −Re(im−a−k)

.
Since m ≥2, 2m −2 ≥m, so the ﬁrst term is divisible by 2m. In the second term, as k varies,
Re(im−a) −Re(im−a−k) lies in {±1} (odd) for every odd k, and in {0, ±2} (even) for every
even k. Hence v2(∆k(Da)) = m −1 = ⌊(n −1)/2⌋for all odd k, and v2(∆k(Da)) ≥m for
all even k. By Lemma 2.1(b) and Theorem 2.2(b), Q2m(Da) admits PST with t = m −1; by
Theorem 2.2(d), so does Q2m(Da).
Odd case n = 2m + 1 ≥3: Summing λk(Da) + λk(Da+1) multiplies each root term by
1 + ζ−1, which vanishes at ζ = −1, equals 2 at ζ = 1, and at ζ = i satisﬁes (1 −i)(1 + i)2m+1 =
2(1 + i)2m = 2m+1im. Thus
λk(Da,a+1) = −(δa,0 + δa,3) + 22mδk,0 + 2m Re
im−a−k,
whence ∆k(Da,a+1) = 22m + 2m(Re(im−a) −Re(im−a−k)) for all 1 ≤k ≤2m + 1. Since m ≥1
gives 2m ≥m + 1, the ﬁrst term is divisible by 2m+1, so v2(∆k) = m = (n −1)/2 for all odd k
and ≥m + 1 for all even k. Thus all four sets Da,a+1 attain t = (n −1)/2.
(c) For every n ≥4, combining Theorem 3.1(c) with parts (a)–(b) immediately gives
τ single
min (n)/τ multi
min (n) ≥2⌊(n−1)/2⌋/2⌊log2(n−1)⌋.
Whenever n −1 is not a power of 2, we have
2⌊log2(n−1)⌋< n −1, which gives the strict second inequality in (15); whenever n −1 = 2L
with L ≥2, Theorem 3.1(b) gives τ single
min (n) = π/2, so τ single
min (n)/τ multi
min (n) = 2⌊(n−1)/2⌋−1 >
2⌊(n−1)/2⌋/2L = 2⌊(n−1)/2⌋/(n −1).
Remark 5.2 (Connection to symmetric quadratic bent and semi-bent functions). For D = {r :
r ≡2, 3 (mod 4)}, the indicator 1CD(x) =
|x|
2
 mod 2 = P
1≤u<v≤n xuxv is precisely the unique
symmetric quadratic bent Boolean function (for even n) or semi-bent function (for odd n). In
our exhaustive multi-distance census for 5 ≤n ≤14 (Table 2), the 4 (odd n) and 8 (even n)
mod-4 families of Theorem 5.1(b) are the only maximizers of t(n, D) among all 2n −1 distance
sets, separated from the next-largest attainable t by a growing spectral gap (e.g., at n = 13,
t ∈{1, 2, 3, 6} with t = 4, 5 completely absent).
11


6
Exact Zero-Float Census and Mechanized Lean 4.36.0 Veriﬁ-
cation
Theorem 6.1 (Independent computational and mechanized veriﬁcation). All ﬁnite claims and
structural lemmas in Sections 2–5 have been independently veriﬁed with zero ﬂoating-point arith-
metic:
(a) Zero-ﬂoat Python census (scripts/verify_ov80_hypercube_pst.py, AST audit (0,
0, 0) for ﬂoat literals, float() calls, and true divisions; canonical JSON digest preﬁx
94140e8b134e6baf; 4/4 live pytest -W error checks):
• Exact Krawtchouk-to-inversion equality (3) veriﬁed on all 2,869 triples (n, r, k) for
2 ≤n ≤20.
• Complete single-distance census across all 2,079 pairs (n, r) (2 ≤n ≤64, with direct
Krawtchouk and pure-power-of-2 GCD cross-check through n = 36): exactly 1,280
admit PST (552 with t ≥2, τmin ≤π/4), and 25 dimensions n ≤64 are universal
(Table 1).
• Sharp ceiling family (nL, rL) veriﬁed for all 29 integers 2 ≤L ≤30 (up to n30 =
1,073,741,854, r30 = 31, τmin = π/230).
• Self-referential sieve Uhalf cross-checked identically against Lemma 4.1 for all 1 ≤
M ≤1,000 (|Uhalf ∩[1, 1000]| = 705, strictly increasing em).
• Exhaustive multi-distance census across all 32,751 graphs Qn(D) for 2 ≤n ≤14
(Table 2), plus veriﬁcation of all 468 mod-4 family instances for 3 ≤n ≤80.
(b) Standalone Lean 4.36.0 kernel (lean/OV80_HypercubePST.lean, zero external imports,
compiled with -DwarningAsError=true, zero sorryAx, exact axiom log recorded in
data/lean_axioms_audit.txt): machine-checks 10 theorems:
• Pascal row and alternating sums: binomSumTo_eq_pow, even_eq_odd_binomSum;
• Pure-Nat Krawtchouk inversion (649 triples, 2 ≤n ≤12, axiom-free []):
krawtchouk_inversion_up_to_12;
• Sublinear 2-adic valuation and sieve monotonicity:
v2_lt_self, sieveExp_strict_mono_on_UHalf;
• Irrationality zero-run gap: irrationality_zero_run_gap;
• Parseval even-dimension rigidity:
parseval_even_delta_strict, parseval_even_card_contradiction;
• Sharp single-distance ceiling arithmetic bound and executable Legendre-expression
check (2 ≤L ≤14, axiom-free []):
two_pow_succ_gt_add_two, ceiling_family_2_to_14.
Remark 6.2 (Scope of mechanization). The Lean kernel formally certiﬁes the discrete com-
binatorics, 2-adic ultrametric monotonicity, irrationality gap bound, Parseval integer rigidity
inequalities, ﬁnite pure-Nat Krawtchouk inversion (n ≤12), and ﬁnite Legendre-popcount ceil-
ing evaluation (2 ≤L ≤14; Legendre’s identity itself and direct Krawtchouk/binomial equality
are proved in prose and cross-checked in exact integer Python). The analytic unitary evolution
U(τ) = exp(−iτA), Parseval’s identity on Fn
2, and complex fourth-root-of-unity Fourier ﬁltering
are proved in full in Sections 2–5.
12


Table 1: Selected rows from the exact zero-ﬂoat single-distance census (2 ≤n ≤64, 2,079 pairs)
and sharp ceiling records (t = ⌊log2(n −1)⌋, Theorem 3.1(c)). Here cnt(n) = |{1 ≤r ≤n :
Qn({r}) has PST}|, U ﬂags universality (cnt(n) = n), and r∗is the smallest distance attaining
tsingle
max (n).
n
cnt(n)
U?
tsingle
max
r∗
n
cnt(n)
U?
tsingle
max
r∗
2
2
Yes
1
1
18
6
No
2
9
3
2
No
1
1
19
10
No
3
5
4
4
Yes
1
1
20
20
Yes
3
5
5
2
No
1
1
22
22
Yes
4
7
6
6
Yes
2
3
24
24
Yes
2
9
8
8
Yes
1
1
26
14
No
3
13
9
2
No
1
1
28
28
Yes
3
13
10
6
No
2
5
30
30
Yes
4
15
11
6
No
2
5
32
32
Yes
1
1
12
12
Yes
2
5
34
6
No
2
17
14
14
Yes
3
7
36
36
Yes
4
5
16
16
Yes
1
1
38
38
Yes
5
7
17
2
No
1
1
64
64
Yes
1
1
Table 2: Exhaustive multi-distance census over all 2n−1 nonempty distance sets D ⊆{1, . . . , n}
for 2 ≤n ≤14 (32,751 graphs Qn(D)). For every n ≥5, the unique maximizers attaining
tmulti
max (n) = ⌊(n−1)/2⌋are precisely the 4 (odd n) or 8 (even n) mod-4 families of Theorem 5.1(b).
n
2n −1
PST
tmulti
max
# max
Histogram (t : count)
Example maximizer D
2
3
2
1
2
(1:2)
{1}
3
7
4
1
4
(1:4)
{1}
4
15
8
1
8
(1:8)
{1}
5
31
20
2
4
(1:16), (2:4)
{2, 3}
6
63
40
2
8
(1:32), (2:8)
{3}
7
127
76
3
4
(1:64), (2:8), (3:4)
{1, 4, 5}
8
255
160
3
8
(1:128), (2:24), (3:8)
{1, 5}
9
511
324
4
4
(1:256), (2:64), (4:4)
{2, 3, 6, 7}
10
1023
648
4
8
(1:512), (2:128), (4:8)
{3, 7}
11
2047
1300
5
4
(1:1024), (2:256), (3:16), (5:4)
{1, 4, 5, 8, 9}
12
4095
2624
5
8
(1:2048), (2:512), (3:56), (5:8)
{1, 5, 9}
13
8191
5316
6
4
(1:4096), (2:1024), (3:192), (6:4)
{2, 3, 6, 7, 10, 11}
14
16383
10600
6
8
(1:8192), (2:2048), (3:320), (4:32), (6:8)
{3, 7, 11}
13


n
Speedup exponent t
(a) Multi- vs. Single-Distance
6
14
22
30
38
3
6
9
12
15
18
tmulti
max = ⌊(n −1)/2⌋
⌊log2(n −1)⌋
tsingle
max (n) (even n)
Bit j
Binary digit of 1 −2δuniv
(b) Carry-Free Binary Spectrum
0
1
5
10
15
20
25
30
35
40
k =1 k =2
k =3
k =4 (5 zeros)
Red dots: e2k = 2k+1 + k
δuniv = 0.3509813458529 . . . /∈Q
Figure 1: (a) Exponential separation (Theorem 5.1(c)) between the optimal multi-distance
speedup exponent tmulti
max (n) = ⌊(n−1)/2⌋and the single-distance ceiling tsingle
max (n) ≤⌊log2(n−1)⌋
(red dots mark the exact attainment records at n = 6, 14, 22, 38). (b) Exact carry-free binary
digits of 1 −2δuniv = P
m∈Uhalf 2−(2m+v2(m)) for bit positions 1 ≤j ≤40, illustrating the forced
runs of ≥k + 1 consecutive zeros preceding each spike e2k = 2k+1 + k (shaded), which establish
irrationality of δuniv (Theorem 4.2(c)).
7
Discussion and Open Directions
Three natural open problems emerge directly from our results:
1. Uniqueness of mod-4 maximizers for all n ≥5: Table 2 establishes exhaustively that
for 5 ≤n ≤14, the 4 (odd n) and 8 (even n) mod-4 distance sets of Theorem 5.1(b) are
the only distance sets D ⊆{1, . . . , n} attaining t = ⌊(n −1)/2⌋. Characterizing equality
in the Parseval inequality (16) at g = 2⌊(n−1)/2⌋for Sn-invariant sets is a promising route
to proving this uniqueness for all n ≥5, as well as determining the exact spectral gap
below ⌊(n −1)/2⌋.
2. Non-symmetric cubelike graphs with odd speedup factor godd > 1: Theorem 2.2(b)
rules out godd > 1 across the entire binary Hamming scheme H(n, 2), while Theorem 5.1(a)
bounds g ≤⌈2n/2⌉−1 for all cubelike graphs.
For even n = 6, this allows g = 6
(t = 1, godd = 3) while restricting Q6(D) to g ≤4. Determining the sharp maximum of
g over general cubelike graphs Cay(Fn
2, C) (especially whether g can exceed 2⌊(n−1)/2⌋via
two-weight projective binary codes) remains open.
3. Higher-alphabet Hamming schemes H(n, q): Extending our binomial-inversion basis
to q-ary Krawtchouk polynomials K(q)
r (k; n) on Cay(Zn
q , CD) replaces 2-adic valuations by
p-adic valuations for primes p | q, raising the question of whether universal PST dimension
sieves exhibit analogous self-referential p-adic ball structures and irrational densities.
References
[1] M. Christandl, N. Datta, A. Ekert, and A. J. Landahl, Perfect state transfer in quantum
spin networks, Phys. Rev. Lett. 92 (2004), 187902.
[2] A. Bernasconi, C. Godsil, and S. Severini, Quantum networks on cubelike graphs, Phys. Rev.
A 78 (2008), 052320.
[3] W.-C. Cheung and C. Godsil, Perfect state transfer in cubelike graphs, Linear Algebra Appl.
435 (2011), 2468–2474.
14


[4] C. Godsil, State transfer on graphs, Discrete Math. 312 (2012), 129–147.
[5] A.
Chan,
Complex
Hadamard
matrices,
instantaneous
uniform
mixing
and
cubes,
arXiv:1102.5601 / Ph.D. thesis, University of Waterloo (2013).
[6] G. Coutinho, C. Godsil, K. Guo, and F. Vanhove, Perfect state transfer on distance-regular
graphs and association schemes, Linear Algebra Appl. 478 (2015), 108–130.
[7] X. Cao and K. Feng, Perfect state transfer on Cayley graphs over dihedral groups and abelian
groups, Linear Multilinear Algebra 69 (2021), 343–360.
15
