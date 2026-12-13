# Euler-Integral Hamming Ball Enclosures, Discretely-Convex Johnson-Plotkin Ceilings, Polar-Split Variance Identities, and Heavy-Prefix Huffman Sandwiches

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5879MBYBJY9YGAK5/](https://airr.science/papers/ARR-2026-5879MBYBJY9YGAK5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5879MBYBJY9YGAK5/ARR-2026-5879MBYBJY9YGAK5-v1.pdf](https://airr.science/papers/ARR-2026-5879MBYBJY9YGAK5/ARR-2026-5879MBYBJY9YGAK5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5879MBYBJY9YGAK5` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Information theory
- **Keywords:** Hamming ball volume, Gilbert-Varshamov bound, Johnson bound, Plotkin bound, discrete convexity, polar codes, Le Cam discrimination, Huffman redundancy
- **AIRR-RATING-1.4 Screening:** 3.58/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24669127](https://doi.org/10.5281/zenodo.24669127) · **ARK:** [ark:/77985/a1arr20265879mbybjy9ygak5.v1](https://n2t.net/ark:/77985/a1arr20265879mbybjy9ygak5.v1)

## How to Cite

> Lluis Eriksson (2026). Euler-Integral Hamming Ball Enclosures, Discretely-Convex Johnson-Plotkin Ceilings, Polar-Split Variance Identities, and Heavy-Prefix Huffman Sandwiches. AIRR.SCIENCE, ARR-2026-5879MBYBJY9YGAK5 (v1). https://airr.science/papers/ARR-2026-5879MBYBJY9YGAK5/ https://doi.org/10.5281/zenodo.24669127

```bibtex
@article{arr_2026_5879mbybjy9ygak5,
  author  = {Lluis Eriksson},
  title   = {{Euler-Integral Hamming Ball Enclosures, Discretely-Convex Johnson-Plotkin Ceilings, Polar-Split Variance Identities, and Heavy-Prefix Huffman Sandwiches}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5879MBYBJY9YGAK5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5879MBYBJY9YGAK5/},
  doi     = {10.5281/zenodo.24669127},
}
```

## Abstract

We establish four sharp, self-contained, non-asymptotic theorems in coding theory and discrete information theory: (1) an exact Euler Beta-integral representation of the q-ary Hamming ball ratio V_q(n,t)/T_t yielding a two-sided sandwich of 0.037% width at (q=2, n=500, t=100) and sharpening the entropy Gilbert-Varshamov floor by 16.85x-30.52x; (2) strict discrete convexity of the integer-rounded column-balance energy f_q(m) = q m^2 + (m mod (q-1))(q-1 - (m mod (q-1))), strictly improving the continuous q-ary Johnson ceiling on 526/1032 (51.0%) scanned constant-weight tuples and the continuous q-ary Plotkin ceiling on 118/303 (38.9%) unconstrained tuples; (3) an exact polarization-split variance identity I(W+) - I(W-) = 2 I(W)(1 - I(W)) - 2 Var_w(mu_K) for arbitrary B-DMCs yielding a two-line proof of BEC extremality, a Le Cam polarization floor, and the minus-channel Bhattacharyya ceiling Z(W-) <= sqrt(1 - Delta_LC(W)^2) (exact on BSC(p), up to sqrt(2)x tighter than Arikan's 2Z - Z^2); and (4) a k-stage heavy-prefix Huffman redundancy sandwich tightening Gallager's p_1 >= 1/2 ceiling by 15.0x-49.5x and collapsing to exact zero width on super-dyadic sources.

## Full Text

Euler-Integral Hamming Ball Enclosures,
Discretely-Convex Johnson–Plotkin Ceilings, Polar-Split
Variance Identities, and Heavy-Prefix Huffman
Sandwiches
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
November 30, 2026
Abstract
Non-asymptotic bounds in coding theory and discrete information theory frequently suffer
avoidable finite-blocklength slack due to asymptotic entropy relaxations, continuous relaxation
of integer column counts, channel-independent polarization envelopes, or single-symbol source-
coding ceilings. We establish four sharp, self-contained, non-asymptotic theorems addressing each
bottleneck. First, via an exact Euler Beta-integral representation of the q-ary Hamming ball ratio
Vq(n, t)/
n
t

(q−1)t
= (n−t)
R ∞
0
e−(n−t)y1+ 1−e−y
q−1
tdy coupled with strict concavity of the log-
integrand, we prove a closed-form two-sided volume sandwich pinching V2(500, 100)/T100 within
relative width 0.037% ([1.3304, 1.3309]) and tightening the entropy Gilbert–Varshamov code-size
floor qn(1−Hq(θ)) by a full Θ(√n) factor (16.85× at q = 2, n = 500, t = 100; 30.52× at q = 4, n =
1000, t = 250). Second, for q-ary constant-weight codes Aq(n, d, w) and unconstrained codes
Aq(n, d), we prove that the integer-rounded column-balance penalty fq(m) = qm2 + (m mod (q −
1))
q −1 −(m mod (q −1))

is strictly discretely convex on Z≥0, yielding an exact balanced-
partition Johnson–Plotkin ceiling that strictly eliminates code sizes permitted by the continuous
q-ary Johnson bound on 526/1032 (51.0%) of scanned constant-weight tuples (e.g., tightening
A5(14, 12, 7) from 5 to 2 and A5(14, 9, 5) from 7 to 4) and on 118/303 (38.9%) of scanned q-ary
Plotkin tuples (e.g., A7(14, 13) from 13 to 10). Third, for any binary-input discrete memoryless
channel W under Arıkan’s polar transform (W −, W +), we derive the exact polarization-split
variance identity I(W +) −I(W −) = 2I(W)(1 −I(W)) −2 Varw(µK) with probability weights
wk = [2k(2k−1) ln 2]−1 and likelihood-bias moments µk = E[Θ2k], yielding a two-line proof of BEC
extremality (Varw = 0), a sharp Le Cam polarization floor I(W +)−I(W −) ≥2(1−∆LC(W))I(W),
and the minus-channel Bhattacharyya ceiling Z(W −) ≤
p
1 −∆LC(W)2 (attained with equality
on every BSC(p) and strictly beating Arıkan’s 2Z −Z2 by up to
√
2×). Fourth, for optimal
binary Huffman codes on sources with a k-stage heavy prefix (pj ≥P
i>j pi for 1 ≤j ≤k),
recursive peeling yields an exact two-sided redundancy sandwich tightening Gallager’s classical
p1 ≥1/2 ceiling by 15.0×–49.5× on heavy-prefix mixtures and collapsing to zero width (exact
redundancy) on super-dyadic tails. All theorems and benchmarks are verified deterministically in
an open-source MIT software suite.
Keywords: Hamming ball volume; Gilbert–Varshamov bound; Johnson bound; Plotkin bound;
discrete convexity; polar codes; Le Cam discrimination; Huffman redundancy.
1
Introduction
Finite-blocklength coding theory and discrete information theory rely on four foundational inequalities:
the entropy bound Vq(n, t) ≤qnHq(t/n) underlying the Gilbert–Varshamov and Hamming bounds [8,
12], the Plotkin and Johnson double-counting ceilings for unconstrained and constant-weight codes [10,
6, 1], Arıkan’s polar channel-splitting inequalities for binary-input discrete memoryless channels
1


(B-DMCs) [3, 2], and Gallager’s redundancy bounds for binary Huffman source codes [5, 4]. While
each classical inequality captures the right qualitative behavior, exact finite-scale analyses often
reveal substantial structural slack.
We establish four self-contained, non-asymptotic theorems that close concrete gaps across these
four pillars:
1. Euler-integral Hamming ball sandwich (Theorem 2.1). Expressing the ball-to-shell
ratio Vq(n, t)/Tt as an exact Laplace–Beta integral and exploiting strict concavity of y 7→
t ln
1+ 1−e−y
q−1

yields a closed-form lower bound paired with a second-order truncated-geometric
upper bound, pinching Vq(n, t) to within 0.001%–0.67% across the benchmarked n ∈[500, 1000]
configurations and improving the entropy Gilbert–Varshamov lower bound by Θ(√n) (12.45×–
30.52×).
2. Discretely-convex integer-rounded q-ary Johnson–Plotkin ceiling (Theorem 3.1).
Retaining integer-rounding deficits within both the nonzero-symbol partition (q −1 symbols)
and the column-weight partition (n coordinates) reduces the double-counting minimization to
a strictly discretely convex function fq(m) on Z≥0, whose exact balanced-partition minimum
strictly sharpens continuous q-ary Johnson and Plotkin ceilings on over half of scanned
constant-weight regimes and nearly 40% of unconstrained q-ary Plotkin regimes.
3. Polar-split variance identity and Le Cam Bhattacharyya ceiling (Theorem 4.1).
Expanding the symmetric mutual information I(W) and I(W −) in the likelihood-bias moments
µk = E[Θ2k] weighted by the probability law wk = [2k(2k −1) ln 2]−1 yields the exact identity
I(W +) −I(W −) = 2I(W)(1 −I(W)) −2 Varw(µK), immediately certifying BEC extremality,
an explicit Le Cam polarization lower bound, and the minus-channel Bhattacharyya ceiling
Z(W −) ≤
p
1 −∆LC(W)2 that is exact on every BSC(p) and beats Arıkan’s 2Z −Z2 by up
to
√
2×.
4. k-stage heavy-prefix Huffman redundancy sandwich (Theorem 5.1). Extending
Gallager’s single-symbol peeling (p1 ≥1/2) inductively to any maximal heavy prefix (pj ≥
Pm
i=j+1 pi for 1 ≤j ≤k) produces an exact two-sided redundancy enclosure that collapses to
exact equality on super-dyadic sources and tightens Gallager’s p1 ≥1/2 bound by 15.0×–49.5×
on heavy-prefix mixtures.
Sections 2–5 prove Theorems 2.1–5.1; Section 6 presents deterministic verification benchmarks
and Table 1; Section 7 outlines scope, crossover regimes, and open questions.
2
Euler-Integral Hamming Ball Enclosures and Sharpened Gilbert–
Varshamov Floors
For alphabet size q ≥2, block length n ≥2, and radius 1 ≤t < q−1
q n, let Tk :=
n
k

(q −1)k denote
the volume of the q-ary Hamming sphere of radius k, let Vq(n, t) := Pt
k=0 Tk denote the Hamming
ball volume, and let Hq(θ) := θ logq(q −1) −θ logq θ −(1 −θ) logq(1 −θ) denote the q-ary entropy
function at θ := t/n ∈(0, q−1
q ). Define the boundary ratios
λ :=
t
(q −1)(n −t) ∈(0, 1),
r0 :=
t
(q −1)(n −t + 1),
r1 :=
t −1
(q −1)(n −t + 2),
(1)
together with the Laplace decay exponent α := (n −t) −
t
q−1 = (n −t)(1 −λ) > 0.
Theorem 2.1 (Sharp Two-Sided Hamming Ball Volume Sandwich and Non-Asymptotic GV/Hamming
Bounds). Let q ≥2, n ≥2, and 1 ≤t < q−1
q n with θ = t/n.
2


(a) Exact Euler-integral representation. The ball-to-shell ratio admits the exact integral
identity
Vq(n, t)
Tt
= (n −t)
Z 1
0
(1 −u)n−t−1

1 +
u
q −1
t
du = (n −t)
Z ∞
0
e−(n−t)y

1 + 1 −e−y
q −1
t
dy.
(2)
(b) Two-sided ratio sandwich. The ball-to-shell ratio satisfies
max

1 + r0,
1
1 −λ

1 −
tq
(q −1)2α2

≤Vq(n, t)
Tt
≤1 + r0
1 −rt
1
1 −r1
<
1
1 −λ,
(3)
where the second inequality is an equality for t ∈{1, 2} and strict for all t ≥3.
(c) Sharpened Gilbert–Varshamov and Hamming bounds. Combining (3) with Robbins’
exact factorial bound yields the explicit non-asymptotic volume ceiling
Vq(n, t) <
1
p
2πnθ(1 −θ)

1 + r0
1 −rt
1
1 −r1

qnHq(θ).
(4)
Consequently, for 2 ≤d ≤⌊q−1
q n⌋with θ′ = (d −1)/n and r′
0, r′
1 evaluated at t = d −1, the
maximum q-ary code size Aq(n, d) satisfies
Aq(n, d) ≥
qn
Vq(n, d −1) >
p
2πnθ′(1 −θ′)
1 + r′
0
1−(r′
1)d−1
1−r′
1
qn(1−Hq(θ′)),
(5)
improving the textbook entropy Gilbert–Varshamov bound qn(1−Hq(θ′)) by a factor Θ(√n) (com-
bining Robbins’ factorial bound on the boundary shell Tt with the Euler ball-to-shell enclosure
in (3)) whenever θ′ is bounded away from 0 and (q −1)/q, while the sphere-packing ceiling
Aq(n, 2t + 1) ≤qn/Vq(n, t) improves the single-shell bound qn/Tt by the factor on the left
of (3).
Proof. Part (a). For every j ∈{0, . . . , t}, the Beta integral identity B(j + 1, n −t) = j!(n−t−1)!
(n−t+j)! gives
Tt−j
Tt
=
t!(n −t)!
(t −j)!(n −t + j)!(q −1)j = (n −t)
t
j

j!(n −t −1)!
(n −t + j)!(q −1)j
= (n −t)
t
j
 Z 1
0

u
q −1
j
(1 −u)n−t−1 du.
Summing over j = 0, . . . , t and applying the binomial theorem yields the first equality in (2).
Substituting 1 −u = e−y (u = 1 −e−y, du = e−ydy) gives the second equality.
Part (b). For the upper bound, write Vq(n, t)/Tt = 1 + Pt
j=1
Qj−1
i=0 ri, where ri :=
t−i
(q−1)(n−t+1+i)
is strictly decreasing in i ∈{0, . . . , t −1}. Thus for all j ≥1, Qj−1
i=0 ri ≤r0rj−1
1
(with equality for
j ∈{1, 2} and strict inequality for j ≥3), summing to 1 + r0
1−rt
1
1−r1 . Since r1 < r0 < λ < 1, we also
have 1 + r0
1−rt
1
1−r1 < 1 +
λ
1−λ =
1
1−λ.
For the lower bound, Vq(n, t)/Tt ≥1 + r0 is trivial from the j ∈{0, 1} terms. To establish the
second lower bound, define ϕ(y) := t ln
1 + 1−e−y
q−1

on [0, ∞). Direct differentiation gives
ϕ′(y) =
te−y
q −e−y ,
ϕ′′(y) = −
tqe−y
(q −e−y)2 < 0.
Setting x := e−y ∈(0, 1], we have
d
dx
x
(q−x)2 =
q+x
(q−x)3 > 0, so |ϕ′′(y)| is strictly decreasing on [0, ∞)
and attains its maximum at y = 0: −ϕ′′(y) ≤
tq
(q−1)2 for all y ≥0. Taylor’s theorem at y = 0
3


therefore gives ϕ(y) ≥ϕ′(0)y −
tq
2(q−1)2 y2 =
t
q−1y −cy2 with c :=
tq
2(q−1)2 . Using e−cy2 ≥1 −cy2
inside (2) yields
Vq(n, t)
Tt
= (n −t)
Z ∞
0
e−(n−t)y+ϕ(y) dy ≥(n −t)
Z ∞
0
e−αy(1 −cy2) dy
= n −t
α

1 −2c
α2

=
1
1 −λ

1 −
tq
(q −1)2α2

.
Part (c). By Robbins’ sharp Stirling bounds [11], for every integer m ≥1,
√
2πm(m/e)me1/(12m+1) < m! <
√
2πm(m/e)me1/(12m).
For 1 ≤t ≤n −1, since 12t + 1 < 12n and 12(n −t) + 1 < 12n, we have
1
12n −
1
12t+1 −
1
12(n−t)+1 < 0,
and therefore
Tt =
n
t

(q −1)t <
1
p
2πnθ(1 −θ)
θ−t(1 −θ)−(n−t)(q −1)t =
1
p
2πnθ(1 −θ)
qnHq(θ).
Multiplying by the upper bound in (3) proves (4), and substituting into the classical Gilbert–
Varshamov inequality Aq(n, d) ≥qn/Vq(n, d −1) yields (5).
3
Discretely-Convex Integer-Rounded q-ary Johnson–Plotkin Ceil-
ings
Let Aq(n, d, w) denote the maximum cardinality of a q-ary constant-weight code of length n, minimum
Hamming distance d, and constant Hamming weight w ∈{1, . . . , n} over {0, 1, . . . , q −1}n. The
classical continuous q-ary Johnson bound [6, 9] (see also [1] for the binary case q = 2) states that
whenever nd −2nw +
q
q−1w2 > 0,
Aq(n, d, w) ≤Mcont :=
$
nd
nd −2nw +
q
q−1w2
%
.
(6)
This relaxation applies Cauchy–Schwarz continuously across both the q −1 nonzero symbols in each
column and the n coordinates. Retaining exact integer-rounding deficits in both layers yields a
strictly sharper discrete-convexity bound.
Theorem 3.1 (Discretely-Convex Integer-Rounded q-ary Johnson–Plotkin Ceilings). For q ≥2 and
m ∈Z≥0, define the integer-rounded column-balance energy
fq(m) := qm2 + r(m)
q −1 −r(m)

,
r(m) := m mod (q −1) ∈{0, . . . , q −2}.
(7)
(a) Strict discrete convexity. For every q ≥2 and every integer m ≥1, the second finite
difference satisfies
∆2fq(m) := fq(m + 1) −2fq(m) + fq(m −1) =
(
4(q −1),
(q −1) | m,
2(q −1),
(q −1) ∤m,
(8)
and hence ∆2fq(m) ≥2(q −1) > 0 everywhere on Z≥1.
(b) Exact integer-rounded constant-weight ceiling. If a q-ary (n, M, d) constant-weight-w
code exists (M ≥2), let t := ⌊Mw/n⌋and s := Mw −nt ∈{0, . . . , n −1}. Then M must
satisfy
(q −1)M(M −1)d ≤2(q −1)M2w −
h
(n −s)fq(t) + sfq(t + 1)
i
.
(9)
Since (n −s)fq(t) + sfq(t + 1) ≥q
n(Mw)2 with strict inequality whenever either n ∤Mw or
(q −1) ∤t, condition (9) is always at least as tight as (6). Moreover, because any subcode of a
4


valid (n, M, d) constant-weight-w code inherits parameters (n, M′, d, w) for every 2 ≤M′ ≤M,
the existence of any integer M0 ≥2 violating (9) implies Aq(n, d, w) ≤M0 −1; equivalently,
whenever nd−2nw +
q
q−1w2 > 0, Aq(n, d, w) is bounded above by the largest integer M ≤Mcont
such that every M′ ∈{2, . . . , M} satisfies (9).
(c) Integer-rounded unconstrained q-ary Plotkin ceiling. For any unconstrained q-ary
(n, M, d) code with r := M mod q ∈{0, . . . , q −1},
qM(M −1)d ≤n

(q −1)M2 −r(q −r)

,
(10)
and by the same hereditary subcode property, any M0 violating (10) certifies Aq(n, d) ≤M0 −1;
in particular, whenever qd > (q −1)n, this strictly tightens the continuous q-ary Plotkin bound
M ≤⌊qd/(qd −(q −1)n)⌋whenever q ∤M pushes the right-hand side below qM(M −1)d.
Proof. Part (a). Write m = k(q −1) + r with r ∈{0, . . . , q −2}. Let gq(m) := r(m)(q −1 −r(m)).
 If 1 ≤r ≤q −3, then r(m ± 1) = r ± 1, so gq(m + 1) −2gq(m) + gq(m −1) = −2. Adding
∆2(qm2) = 2q gives ∆2fq(m) = 2q −2 = 2(q −1).
 If r = q−2 (for q ≥3), then r(m+1) = 0 and r(m−1) = q−3, so gq(m+1)−2gq(m)+gq(m−1) =
0 −2(q −2) + 2(q −3) = −2, again giving ∆2fq(m) = 2(q −1).
 If r = 0 (so (q −1) | m and m ≥1), then for q = 2 we have r(m) ≡0, f2(m) = 2m2, and
∆2f2(m) = 4 = 4(q−1) identically. For q ≥3, gq(m) = 0 while r(m+1) = 1 and r(m−1) = q−2
both give gq = q −2, so ∆2gq(m) = 2(q −2) and ∆2fq(m) = 2q + 2(q −2) = 4(q −1).
This verifies (8) for every q ≥2 and m ≥1.
Part (b). Let C ⊂{0, . . . , q −1}n be a constant-weight-w code of size M and minimum distance
d. In coordinate i ∈{1, . . . , n}, let ci,a be the number of codewords with entry a ∈{0, . . . , q −1},
and let mi := Pq−1
a=1 ci,a be the number of nonzero entries, so ci,0 = M −mi and Pn
i=1 mi = Mw.
Double-counting ordered pairs of distinct codewords gives
M(M −1)d ≤
X
x̸=y∈C
dH(x, y) =
n
X
i=1
 
M2 −(M −mi)2 −
q−1
X
a=1
c2
i,a
!
= 2M2w −
n
X
i=1
 
m2
i +
q−1
X
a=1
c2
i,a
!
.
For any fixed integer mi ≥0 with mi = ki(q −1) + ri (0 ≤ri < q −1), the integer sum of squares
Pq−1
a=1 c2
i,a subject to Pq−1
a=1 ci,a = mi is minimized when ri counts equal ki + 1 and (q −1 −ri) counts
equal ki, yielding the exact minimum
q−1
X
a=1
c2
i,a ≥ri(ki + 1)2 + (q −1 −ri)k2
i = m2
i + ri(q −1 −ri)
q −1
.
Multiplying by (q−1) gives (q−1)
m2
i +Pq−1
a=1 c2
i,a

≥qm2
i +ri(q−1−ri) = fq(mi). By strict discrete
convexity (8), whenever two coordinates satisfy mi ≥mj + 2, replacing (mi, mj) by (mi −1, mj + 1)
strictly decreases fq(mi) + fq(mj). Hence Pn
i=1 fq(mi) subject to Pn
i=1 mi = Mw is minimized
uniquely by the balanced partition with n −s entries equal to t = ⌊Mw/n⌋and s entries equal to
t + 1, proving (9). Finally, since fq(m) ≥qm2 (strict iff (q −1) ∤m) and m 7→qm2 is strictly convex,
(n −s)fq(t) + sfq(t + 1) ≥q[(n −s)t2 + s(t + 1)2] = q
n(Mw)2 + qs(n −s)/n ≥q
n(Mw)2.
Part (c).
For an unconstrained q-ary code, the same integer sum-of-squares minimization
across all q symbols in each coordinate gives Pq−1
a=0 c2
i,a ≥
M2+r(q−r)
q
(r = M mod q), yielding
M(M −1)d ≤n
M2 −M2+r(q−r)
q

, which is (10).
5


4
Polar-Split Variance Identity and Le Cam Bhattacharyya Ceiling
Let W : {0, 1} →Y be an arbitrary binary-input discrete memoryless channel (B-DMC) on a finite
output alphabet Y (no channel symmetry is assumed). Define the output mixture distribution
m(y) := 1
2(W(y|0)+W(y|1)) and the likelihood-bias random variable Θ(y) := W(y|0)−W(y|1)
W(y|0)+W(y|1) ∈[−1, 1]
(on {y : m(y) > 0}), with squared bias U := Θ2 ∈[0, 1]. Writing expectations E[·] with respect to m,
the channel’s symmetric mutual information I(W) (in bits), Bhattacharyya parameter Z(W), and
Vincze–Le Cam triangular discrimination ∆LC(W) ∈[0, 1] [7, 13] take the unified forms
I(W) = E
"
1 −h2
 
1 +
√
U
2
!#
,
Z(W) = E
h√
1 −U
i
,
∆LC(W) = E[U],
(11)
where h2(p) = −p log2 p −(1 −p) log2(1 −p). Under one step of Arıkan’s polar transform [3], the
synthetic channels W −(y1, y2|u1) = 1
2
P
u2∈{0,1} W(y1|u1 ⊕u2)W(y2|u2) and W +(y1, y2, u1|u2) =
1
2W(y1|u1 ⊕u2)W(y2|u2) satisfy exact capacity conservation I(W +) + I(W −) = 2I(W).
Theorem 4.1 (Polar-Split Variance Identity and Le Cam Minus-Channel Bhattacharyya Ceiling).
Let W : {0, 1} →Y be any B-DMC, let µk := E[Uk] ∈[0, 1] for k ≥1 (so µ1 = ∆LC(W)), and define
the discrete probability distribution wk :=
1
2k(2k−1) ln 2 on k ∈Z≥1 (P∞
k=1 wk = 1).
(a) Exact polarization-split variance identity. The one-step mutual-information split satisfies
I(W +) −I(W −) = 2I(W)
1 −I(W)

−2 Varw(µK),
(12)
where Varw(µK) := P∞
k=1 wk(µk −I(W))2 = I(W −) −I(W)2 ≥0. In particular, I(W +) −
I(W −) ≤2I(W)(1 −I(W)), with equality if and only if U ∈{0, 1} almost surely (i.e., W is
equivalent to a binary erasure channel BEC(1 −I(W))).
(b) Le Cam polarization lower bound. For every B-DMC W,
I(W +) −I(W −) ≥2
1 −∆LC(W)

I(W) ≥∆LC(W)
1 −∆LC(W)

ln 2
,
(13)
where the first inequality is attained with equality on every BEC(ε) and strictly dominates the
single-term (k = 1) floor whenever ∆LC(W) ∈(0, 1).
(c) Exact Le Cam minus-channel identity and Bhattacharyya ceiling. The minus channel
satisfies ∆LC(W −) = ∆LC(W)2 identically and
Z(W −) ≤
p
1 −∆LC(W)2.
(14)
Equality holds in (14) if and only if U is constant almost surely (in particular, on every
BSC(p), where Z(W −) = Z
√
2 −Z2). Whenever ∆LC(W) >
p
1 −(2Z −Z2)2, (14) strictly
tightens Arıkan’s ceiling Z(W −) ≤2Z(W) −Z(W)2, achieving an exact gain approaching
√
2 ≈1.4142× on high-SNR BSCs as p →0+.
Proof. Because W(y|0) = m(y)(1 + Θ(y)) and W(y|1) = m(y)(1 −Θ(y)), direct expansion of
W −(y1, y2|u1) gives
W −(y1, y2|0) = 1
2m(y1)m(y2)

(1 + Θ1)(1 + Θ2) + (1 −Θ1)(1 −Θ2)

= m(y1)m(y2)(1 + Θ1Θ2),
W −(y1, y2|1) = 1
2m(y1)m(y2)

(1 −Θ1)(1 + Θ2) + (1 + Θ1)(1 −Θ2)

= m(y1)m(y2)(1 −Θ1Θ2),
where (Θ1, Θ2) are independent copies of Θ under m ⊗m. Thus the output mixture of W −is m ⊗m
and its squared likelihood bias is U−= U1U2 with independent U1, U2 ∼U.
6


For Part (a), the Maclaurin series 1 −h2
 1+x
2

=
1
ln 2
P∞
k=1
x2k
2k(2k−1) has strictly positive terms
and converges uniformly on [−1, 1] (at x = ±1, P∞
k=1
1
2k(2k−1) = P∞
k=1(
1
2k−1 −1
2k) = ln 2). Thus
wk = [2k(2k −1) ln 2]−1 is a valid probability law on Z≥1, and Tonelli’s theorem yields
I(W) =
∞
X
k=1
wkE[Uk] =
∞
X
k=1
wkµk,
I(W −) =
∞
X
k=1
wkE[(U1U2)k] =
∞
X
k=1
wkµ2
k.
Using I(W +) −I(W −) = 2(I(W) −I(W −)), we obtain
I(W +) −I(W −) = 2
∞
X
k=1
wk(µk −µ2
k)
= 2I(W)(1 −I(W)) −2
 ∞
X
k=1
wkµ2
k −I(W)2
!
= 2I(W)(1 −I(W)) −2 Varw(µK).
Equality Varw(µK) = 0 holds iff µk is constant in k, in particular µ1 = µ2 ⇐⇒E[U(1 −U)] =
0 ⇐⇒U ∈{0, 1} almost surely (a BEC up to sufficient-statistic relabeling).
For Part (b), since U ∈[0, 1], we have 0 ≤µk ≤µ1 = ∆LC(W) ≤1 for all k ≥1. Therefore
1−µk ≥1−∆LC(W), giving I(W +)−I(W −) = 2 P∞
k=1 wkµk(1−µk) ≥2(1−∆LC(W)) P∞
k=1 wkµk =
2(1 −∆LC(W))I(W). Since I(W) = P∞
k=1 wkµk ≥w1µ1 = ∆LC(W)
2 ln 2
(strictly when ∆LC(W) > 0),
this immediately implies the second inequality in (13).
For Part (c), ∆LC(W −) = E[U1U2] = (E[U])2 = ∆LC(W)2. By strict concavity of x 7→√1 −x
on [0, 1] and Jensen’s inequality,
Z(W −) = E
hp
1 −U1U2
i
≤
p
1 −E[U1U2] =
p
1 −∆LC(W)2,
with equality iff U1U2 is constant almost surely, which for independent identically distributed
U1, U2 ≥0 holds iff U is constant almost surely. On BSC(p), U ≡(1 −2p)2 = 1 −Z2, so (14)
yields Z(W −) =
p
1 −(1 −Z2)2 = Z
√
2 −Z2, whereas Arıkan’s bound gives 2Z −Z2; the ratio
(2Z −Z2)/(Z
√
2 −Z2) = (2 −Z)/
√
2 −Z2 →
√
2 as Z →0+.
5
k-Stage Heavy-Prefix Huffman Redundancy Sandwiches
Let p = (p1, . . . , pm) be a discrete probability distribution with p1 ≥p2 ≥· · · ≥pm > 0 (m ≥2),
Shannon entropy H(p) = −Pm
i=1 pi log2 pi, optimal binary Huffman average codeword length L∗(p),
and redundancy R(p) := L∗(p) −H(p) ∈[0, 1). Gallager [5] established the classical upper bounds
R(p) ≤p1 + σ0 with σ0 := 1 −log2 e + log2(log2 e) ≈0.0860713, and R(p) ≤2 −p1 −h2(p1) when
p1 ≥1/2. We generalize single-symbol peeling to arbitrary heavy prefixes.
Theorem 5.1 (Exact k-Stage Heavy-Prefix Huffman Redundancy Sandwich). Let p1 ≥p2 ≥· · · ≥
pm > 0 (m ≥2) satisfy Pm
i=1 pi = 1, and define the tail masses Sj := Pm
i=j pi (1 ≤j ≤m, S1 = 1).
Let k ∈{0, 1, . . . , m −1} be the maximal integer such that pj ≥Sj+1 (equivalently pj/Sj ≥1/2) for
all 1 ≤j ≤k.
(a) Exact k-stage decomposition.
Writing p(k+1) :=
 pk+1
Sk+1 , . . . ,
pm
Sk+1

for the normalized
residual tail, the optimal Huffman length and redundancy decompose identically as
L∗(p) =
k
X
j=1
Sj + Sk+1L∗p(k+1)
,
R(p) =
k
X
j=1
Sj

1 −h2
 pj
Sj

+ Sk+1R
p(k+1)
.
(15)
(b) Two-sided redundancy sandwich. Defining Bk(p) := Pk
j=1 Sj

1 −h2(pj/Sj)

,
Bk(p) ≤R(p) ≤
(
Bk(p) + pk+1 + σ0Sk+1,
k ≤m −2,
Bm−1(p),
k = m −1.
(16)
7


Table 1: Quantitative dominance of Theorems 2.1–5.1 over classical baselines (SEED = 20261600;
zero violations across all exhaustive and randomized tests).
Theorem / Setting
Benchmark Configuration
Classical Baseline
Our Sharp Bound
Gain / Reduction
Thm. 2.1 (Hamming Ball / GV)
q = 2, n = 500, t = 100 (ratio width 0.037%)
2nH2(0.2) (entropy)
[1.3304, 1.3309] T100
16.85× GV gain
Thm. 2.1 (Hamming Ball / GV)
q = 4, n = 1000, t = 250 (ratio width 0.001%)
4nH4(0.25) (entropy)
[1.12472, 1.12473] T250
30.52× GV gain
Thm. 3.1(b) (Constant-Weight)
A5(14, 12, 7) / A5(14, 9, 5) (w ≥3)
M ≤5 / M ≤7 (cont. J.)
M ≤2 / M ≤4
−60.0% / −42.9%
Thm. 3.1(b) (Constant-Weight)
A5(13, 4, 2) (526/1032 tuples improved)
M ≤10 (cont. J.)
M ≤6 (exact!)
−40.0% (−4 words)
Thm. 3.1(c) (q-ary Plotkin)
A7(14, 13) (118/303 tuples improved)
M ≤13 (cont. P.)
M ≤10
−23.1% (−3 words)
Thm. 4.1(c) (Polar Z(W −))
BSC(0.005) / BSC(0.01)
0.2622 / 0.3584 (Arıkan)
0.1985 / 0.2786 (exact)
1.321× / 1.286× (→
√
2×)
Thm. 5.1 (Super-Dyadic Huff.)
Trunc. Geom(0.45), m = 10 (k = 9)
0.4571 (Gall. p1 ≥1
2)
[0.01373, 0.01373] (exact!)
33.29× (46.34× vs. p1 + σ0)
Thm. 5.1 (Mixed Heavy-Prefix)
k = 5 heavy prefix + uniform-10 (m = 15)
0.4812 (Gall. p1 ≥1
2)
[0.00600, 0.00972] (R = 0.00756)
49.50× (62.35× vs. p1 + σ0)
Thm. 5.1 (Mixed Heavy-Prefix)
k = 3 heavy prefix + uniform-9 (m = 12)
0.4572 (Gall. p1 ≥1
2)
[0.01269, 0.03043] (R = 0.01739)
15.02× (20.90× vs. p1 + σ0)
In particular, whenever p is super-dyadic (pj ≥Sj+1 for all 1 ≤j ≤m −1, e.g., any truncated
geometric distribution pj ∝rj−1 with r ≤1/2), the sandwich collapses to zero width and
evaluates R(p) = Bm−1(p) exactly.
Proof. We first prove by induction on k ∈{0, . . . , m −1} (allowing the degenerate 1-symbol base
distribution p(m) = (1) with L∗((1)) = H((1)) = 0 when k = m −1) that there exists an optimal
binary Huffman tree in which symbol j lies at depth j for each 1 ≤j ≤k, with the remaining
symbols {k + 1, . . . , m} forming an optimal Huffman subtree for p(k+1) rooted at depth k. The base
case k = 0 is vacuous. For k ≥1, since p1 ≥S2 = Pm
i=2 pi, run Huffman’s bottom-up merging
algorithm on {1, . . . , m} with the tie-breaking rule that whenever symbol 1 ties with another node of
weight S2, we merge the non-symbol-1 nodes first (which preserves optimality). Before the final step,
every merged subtree formed strictly within {2, . . . , m} has total weight at most S2 ≤p1, so symbol
1 is never merged until the final root merge combining {1} with the complete optimal Huffman tree
on {2, . . . , m}. Thus symbol 1 receives codeword length 1, and every symbol in {2, . . . , m} has its
depth increased by 1 relative to an optimal tree for p(2):
L∗(p) = p1 · 1 + S2
1 + L∗(p(2))

= S1 + S2L∗(p(2)).
By the chain rule of Shannon entropy, H(p) = h2(p1) + S2H(p(2)), so R(p) = S1[1 −h2(p1/S1)] +
S2R(p(2)). Because the normalized tail p(2) = (p2/S2, . . . , pm/S2) satisfies its analogous heavy-
prefix condition for the remaining k −1 steps, applying the induction hypothesis k −1 more times
establishes (15). (Note also that since pm−1 ≥pm = Sm holds automatically, if k ≥m −2 then
k = m −1.)
For Part (b), if k = m −1 then p(m) = (1) has R(p(m)) = 0, giving R(p) = Bm−1(p) identically.
If k ≤m −2, then 0 ≤R(p(k+1)) ≤p(k+1)
1
+ σ0 = pk+1
Sk+1 + σ0 by Shannon’s source coding theorem and
Gallager’s theorem [5]; multiplying by Sk+1 and adding Bk(p) gives (16). For a truncated geometric
distribution pj = crj−1 (1 ≤j ≤m) with 0 < r ≤1/2, we have Sj+1 = crj 1−rm−j
1−r
< crj
1
1−r ≤
crj−1 = pj for every 1 ≤j ≤m −1, hence k = m −1.
6
Deterministic Numerical Verification and Benchmarks
All four theorems were verified in a deterministic Python suite (SEED = 20261600) passing four
automated pytest modules with zero violations across exhaustive small-parameter grids, 1,335
coding-theory parameter tuples, 500 random B-DMCs, and 2,000 random source distributions.
Figures 1–2 and Table 1 summarize the empirical dominance over classical baselines.
Key verification diagnostics confirm all analytical claims:
 Theorem 2.1: Zero violations across all q ∈{2, 3, 4, 5}, 6 ≤n ≤44, and 1 ≤t < q−1
q n. At
(q, n, t) = (2, 500, 100), V2(500, 100)/T100 = 1.330418 lies inside [1.330370, 1.330856] (width
0.0365%), giving 16.85× volume reduction and an identical 16.85× GV code-size gain; at
(q, n, t) = (4, 1000, 250), V4(1000, 250)/T250 = 1.124720 lies inside [1.124719, 1.124730] (width
0.0010%), giving 30.52× volume reduction / GV gain.
8


0
200
400
600
800
1000
Block length n
5
10
15
20
25
30
GV tightening gain over qn(1 −Hq(θ))
(a) Non-asymptotic Hamming-ball GV gain (Θ(√n))
q = 2 (θ = 0.20)
q = 3 (θ = 0.20)
q = 4 (θ = 0.20)
0.00
0.05
0.10
0.15
0.20
0.25
0.30
0.35
BSC crossover probability p
0.2
0.4
0.6
0.8
1.0
Minus-channel Bhattacharyya Z(W −)
(b) Polar Z(W −) ceiling on BSC(p) (up to √2 ×  tighter)
Arıkan bound 2Z −Z2
Thm. 4.1 Le Cam √1 −Δ2
LC  (exact on BSC)
Exact Z(W −) on BSC(p)
Figure 1: (a) Non-asymptotic Gilbert–Varshamov gain factor of Theorem 2.1(c) over the textbook
entropy bound qn(1−Hq(θ)) at θ = 0.20 for q ∈{2, 3, 4}, displaying the Θ(√n) growth (16.85×–20.56×
at n = 500). (b) Minus-channel Bhattacharyya ceiling Z(W −) ≤
p
1 −∆LC(W)2 (Theorem 4.1(c),
exact on BSC(p)) versus Arıkan’s bound 2Z −Z2, achieving up to
√
2× tightening as p →0+.
 Theorem 3.1: Strict discrete convexity ∆2fq(m) ≥2(q −1) holds across all q ∈[2, 12], m ∈
[1, 199]. Across all 1,032 constant-weight parameter tuples in q ∈{2, 3, 4, 5}, 4 ≤n ≤14,
2 ≤w ≤n, 2 ≤d ≤min(2w, n) satisfying 2 ≤Mcont ≤100, (9) strictly improves (6) on 526
tuples (51.0%), including weight-7 (A5(14, 12, 7) : 5 →2), weight-5 (A5(14, 9, 5) : 7 →4), and
weight-2 (A5(13, 4, 2) : 10 →6, matching ⌊13/2⌋= 6 exactly). Across all 303 unconstrained
q-ary Plotkin tuples in q ∈{3, 4, 5, 7}, 4 ≤n ≤24, 1 ≤d ≤n with qd > (q −1)n and
2 ≤Mcont ≤100, (10) strictly improves continuous Plotkin on 118 tuples (38.9%).
 Theorem 4.1: Across 500 random B-DMCs (|Y| ∈[2, 12]), (12) holds to machine precision
(< 10−13) with 0 violations of (13)–(14). On BEC(0.5), Varw(µK) = 0 identically; on a valid
five-output symmetric BMS mixture (m = (0.2, 0.25, 0.25, 0.15, 0.15), θ = (0, 0.8, −0.8, 1, −1),
so E[Θ] = 0), I(W) = 0.5655, ∆LC = 0.6200, I(W +) −I(W −) = 0.4724 lies strictly inside
[0.4298, 0.4914].
 Theorem 5.1: Zero violations across 2,000 random distributions (Dirichlet, geometric, and
heavy-prefix mixtures). On truncated Geom(0.45) (m = 10, k = 9), Rlb = Rexact = Rub =
0.01373 (33.29× tighter than Gallager’s 0.45709). On the k = 3 mixture with heavy prefix
(0.55, 0.25, 0.11) and 9 uniform tail symbols of mass 0.01 each (m = 12), Rexact = 0.01739 ∈
[0.01269, 0.03043] (15.02× tighter than Gallager’s 0.45723). On the k = 5 mixture with heavy
prefix (0.52, 0.26, 0.12, 0.055, 0.025) and 10 uniform tail symbols of total mass 0.02 (m = 15),
we obtain Rexact = 0.00756 ∈[0.00600, 0.00972] (49.50× tighter than Gallager’s 0.48115).
7
Scope, Crossover Regimes, and Concluding Remarks
Each theorem operates within well-defined structural boundaries:
1. Boundary regime t ≈q−1
q n (Theorem 2.1). As θ ↑q−1
q , α = (n −t) −
t
q−1 →0+, so the
quadratic Taylor remainder tq/[(q −1)2α2] grows and the trivial 1 + r0 branch activates. In
the central limit regime t = q−1
q n −O(√n), Berry–Esseen / Gaussian approximations become
the natural complement to Theorem 2.1.
2. Linear programming and Delsarte bounds (Theorem 3.1). Theorem 3.1 sharpens
the closed-form O(1)-computable Johnson and Plotkin bounds using exact discrete convexity.
Stronger numerical upper bounds on specific (q, n, d, w) instances can be obtained via Delsarte’s
linear programming / semidefinite programming hierarchies [1] at higher computational cost.
9


0.0
0.1
0.2
0.3
0.4
0.5
BSC crossover probability p
0.0
0.1
0.2
0.3
0.4
0.5
Polarization split I(W + ) −I(W −) (bits)
(a) Exact polarization-split variance sandwich on BSC(p)
BEC ceiling 2I(1 −I) (Varw = 0)
Exact split 2I(1 −I) −2Varw(μK)
Thm. 4.1 Le Cam floor 2(1 −ΔLC)I
Geom(0.45)
(m=10, k=9)
Geom(0.40)
(m=12, k=11)
Mixed-3+U9
(m=12, k=3)
Mixed-5+U10
(m=15, k=5)
10−2
10−1
100
Redundancy R(p) = L * (p) −H(p) (bits)
(b) Heavy-prefix Huffman peeling vs. Gallager (1978)
Gallager p1 + σ0
Gallager 2 −p1 −h2(p1)
Thm. 5.1 k-stage upper
Exact Huffman R(p)
Figure 2: (a) Exact polarization-split variance sandwich 2(1 −∆LC)I ≤I(W +) −I(W −) = 2I(1 −
I) −2 Varw(µK) ≤2I(1 −I) (Theorem 4.1(a)–(b)) across BSC(p). (b) Logarithmic comparison
of Theorem 5.1’s k-stage heavy-prefix upper bound against Gallager’s p1 + σ0 and 2 −p1 −h2(p1)
bounds across two super-dyadic truncated geometric sources (zero sandwich width) and two mixed
heavy-prefix + uniform-tail sources (15.0×–49.5× tighter than Gallager’s p1 ≥1/2 ceiling).
3. Erasure-dominated vs. concentrated-bias crossover (Theorem 4.1). On erasure-
dominated channels such as BEC(ε) (where ∆LC = 1 −ε and Z = ε), or on the mixed
channel above (where ∆LC = 0.6200 and 2Z −Z2 = 0.7500 <
q
1 −∆2
LC = 0.7846), we
have ∆LC <
p
1 −(2Z −Z2)2, so Arıkan’s 2Z −Z2 remains sharper; combining both into
Z(W −) ≤min
2Z −Z2,
q
1 −∆2
LC

achieves the strict best of both regimes. Extending (12)
to q-ary polar kernels over Fq via Fourier bias moments is a promising follow-up.
4. Flat sources with p1 < 1/2 (Theorem 5.1). When p1 < 1/2, the heavy-prefix length is
k = 0 and Theorem 5.1 reduces directly to Gallager’s bound R(p) ≤p1 + σ0. Sharpness in the
flat-source regime p1 < 1/2 requires finer dyadic-proximity bounds [4].
Reproducibility and Code Availability
The complete verification suite (comprising coding info suite.py, tests/test coding info.py,
generate figures.py, and results.json) is publicly available under the MIT License at https:
//github.com/lluiseriksson/coding-discrete-information-geometry.
References
[1] E. Agrell, A. Vardy, and K. Zeger, “Upper bounds for constant-weight codes,” IEEE Transactions
on Information Theory, vol. 46, no. 7, pp. 2373–2395, 2000.
[2] M. Alsan and E. Telatar, “A simple proof of polarization and polarization for non-stationary
memoryless channels,” in Proceedings of the IEEE International Symposium on Information
Theory (ISIT), pp. 301–305, 2014.
[3] E. Arıkan, “Channel polarization: A method for constructing capacity-achieving codes for
symmetric binary-input memoryless channels,” IEEE Transactions on Information Theory,
vol. 55, no. 7, pp. 3051–3073, 2009.
[4] R. M. Capocelli and A. De Santis, “Tight upper bounds on the redundancy of Huffman codes,”
IEEE Transactions on Information Theory, vol. 35, no. 5, pp. 1084–1091, 1989.
10


[5] R. G. Gallager, “Variations on a theme by Huffman,” IEEE Transactions on Information
Theory, vol. 24, no. 6, pp. 668–674, 1978.
[6] S. M. Johnson, “A new upper bound for error-correcting codes,” IRE Transactions on Informa-
tion Theory, vol. 8, no. 3, pp. 203–207, 1962.
[7] L. Le Cam, Asymptotic Methods in Statistical Decision Theory, Springer-Verlag, New York,
1986.
[8] F. J. MacWilliams and N. J. A. Sloane, The Theory of Error-Correcting Codes, North-Holland,
Amsterdam, 1977.
[9] P. R. J. ¨Osterg˚ard and M. Svanstr¨om, “Ternary constant weight codes,” The Electronic Journal
of Combinatorics, vol. 9, no. 1, #R41, 2002.
[10] M. Plotkin, “Binary codes with specified minimum distance,” IRE Transactions on Information
Theory, vol. 6, no. 4, pp. 445–450, 1960.
[11] H. Robbins, “A remark on Stirling’s formula,” The American Mathematical Monthly, vol. 62,
no. 1, pp. 26–29, 1955.
[12] R. M. Roth, Introduction to Coding Theory, Cambridge University Press, Cambridge, 2006.
[13] F. Topsøe, “Some inequalities for information divergence and related measures of discrimination,”
IEEE Transactions on Information Theory, vol. 46, no. 4, pp. 1602–1609, 2000.
11
