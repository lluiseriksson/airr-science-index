# Improved Constants in Littlewood's L^1 Conjecture via Exact H^2 Outer-Product Telescoping and Coupled Multi-Scale Duality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4AAGZTPTKX9FV806/](https://airr.science/papers/ARR-2026-4AAGZTPTKX9FV806/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4AAGZTPTKX9FV806/ARR-2026-4AAGZTPTKX9FV806-v2.pdf](https://airr.science/papers/ARR-2026-4AAGZTPTKX9FV806/ARR-2026-4AAGZTPTKX9FV806-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4AAGZTPTKX9FV806` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Harmonic Analysis, Number Theory, Additive Combinatorics, Fourier Analysis
- **Keywords:** Littlewood L^1 conjecture, McGehee-Pigno-Smith test function, Generalized Hardy inequality, Outer function Parseval telescoping, Coupled multi-scale duality, Hardy-Littlewood-Polya rearrangement, Poisson-Lorentzian moments, Zero-float exact verification, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264aagztptkx9fv806.v2](https://n2t.net/ark:/77985/a1arr20264aagztptkx9fv806.v2)

## How to Cite

> Lluis Eriksson (2026). Improved Constants in Littlewood's L^1 Conjecture via Exact H^2 Outer-Product Telescoping and Coupled Multi-Scale Duality. AIRR.SCIENCE, ARR-2026-4AAGZTPTKX9FV806 (v2). https://airr.science/papers/ARR-2026-4AAGZTPTKX9FV806/

```bibtex
@article{arr_2026_4aagztptkx9fv806,
  author  = {Lluis Eriksson},
  title   = {{Improved Constants in Littlewood's L^1 Conjecture via Exact H^2 Outer-Product Telescoping and Coupled Multi-Scale Duality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4AAGZTPTKX9FV806 (v2)},
  url     = {https://airr.science/papers/ARR-2026-4AAGZTPTKX9FV806/},
}
```

## Abstract

Littlewood's 1948 conjecture, proved independently by Konyagin (1981) and McGehee-Pigno-Smith (1981), asserts that every N-term exponential sum ||1_A^hat||_{L^1(T)} >= (c_L - o(1)) log N for an absolute constant c_L > 0, conjectured by Hardy and Littlewood to be 4/pi^2 ~ 0.405285. More generally, McGehee-Pigno-Smith (1981), Stegeman (1982), and Yabuta (1982) proved ||sum_{k=1}^N a_k e(-n_k theta)||_1 >= (c_gen - o(1)) log N for all complex coefficients |a_k| >= 1 with standing bound c_gen >= 0.12959, while Bloom and Green (Quart. J. Math. 2026, arXiv:2602.16482v2) improved the 0/1 constant to c_L >= 0.17093489.... We surpass the 1/4 threshold in both problems simultaneously via four refinements: (i) exact discrete geometric rank weights w_s^{(i)} ~ q_i^{s-1} on all of A (q_i = (1-t_i)/(1+t_i)), minimizing both the pointwise Cauchy-Schwarz and half-space rearrangement functionals at Phi = 1/2 and yielding pointwise nonnegativity at every frequency n_k; (ii) exact logarithmic outer completion |G_l^hat| = 1 - c|mu_l^hat| combined with an exact H^2 Parseval telescoping identity for the full product F_tilde_i = prod_{l>i} G_l - delta_0 in ell^1(Z_{<=0}) and multi-scale Psi-subadditivity; (iii) coupled multi-scale (D + gamma_k Q) duality with a single AM-GM rebalancing parameter s_1, cancelling the x=0 terms identically and forcing strict endpoint dominance at all scales k >= 1 (general |a_k| >= 1) and k >= 2 (0/1 sums); and (iv) an exact discrete Poisson-Lorentzian even-moment bound from the 2m-fold discrete rearrangement theorem of Gabriel (1932) and Hardy-Littlewood (1948), paired with a 3-term even-polynomial majorant P(x) = y_0 + (3097/2500)x^8 + (517/10000)x^{52} at scale k = 1. Unconditionally, we prove c_gen > 533/2000 = 0.2665 > 1/4 (certified [0.266509064878, 0.266509064879]) and c_L > 2739/10000 = 0.2739 > 1/4 (certified [0.273955804348, 0.273955804349]). Verified by a standalone zero-float exact-Z verifier (AST_AUDIT 0/0/0, 1s, 2382 intervals), 48 standalone Init-only Lean 4.36.0 theorems (algebraic/combinatorial/certificate core; 0 sorryAx, 0 Classical.choice, 0 ofReduceBool), and 22/22 adversarial pytest tests.

## Full Text

AIRR.SCIENCE · ARR-2026-4AAGZTPTKX9FV806 v2 [Mathematics] 10 Dec 2026

Improved Constants in Littlewood’s L1 Conjecture via
Exact H 2 Outer-Product Telescoping and Coupled
Multi-Scale Duality
Lluı́s Eriksson
December 10, 2026

Abstract
Littlewood’s 1948 conjecture, proved independently by Konyagin (1981) and McGehee–
P
−2πinθ
Pigno–Smith (1981), asserts that every N -term exponential sum 1c
A (θ) =
n∈A e
(A ⊂ Z, |A| = N ) satisfies ∥1c
A ∥L1 (T) ≥ (cL − o(1)) log N for an absolute constant cL > 0,
conjectured by Hardy and Littlewood to be 4/π 2 ≈ 0.405285. More generally, McGehee–
PN
Pigno–Smith (1981), Stegeman (1982), and Yabuta (1982) proved ∥ k=1 ak e−2πink θ ∥L1 (T) ≥
(cgen − o(1)) log N for all complex coefficients |ak | ≥ 1 with standing bound cgen ≥ 0.12959,
while Bloom and Green (Quart. J. Math. 2026, arXiv:2602.16482v2) improved the 0/1
constant to cL ≥ 0.17093489 . . . .
We surpass the 1/4 threshold in both problems simultaneously via four refinements of
the McGehee–Pigno–Smith outer-function construction: (i) exact discrete geometric rank
(i)
weights ws ∝ qis−1 supported on all of A with qi = (1 − ti )/(1 + ti ), which minimize both
the pointwise Cauchy–Schwarz functional and the half-space rearrangement functional at the
extremal value Φ = 1/2 and yield pointwise nonnegativity at every frequency nk ; (ii) exact
cℓ | = 1−c|µbℓ | combined with an exact H 2 Parseval telescoping
logarithmic outer completion |G
Q
identity for the full product Fei = ℓ>i Gℓ − δ0 ∈ ℓ1 (Z≤0 ) and multi-scale Ψ-subadditivity,
eliminating both the Hilbert-transform L2 loss and the triangle inequality across scales;
(iii) coupled multi-scale (D + γk Q) duality with a single AM–GM rebalancing parameter
s1 , which cancels the x = 0 diagonal and cross terms identically and forces strict endpoint
dominance at all scales k ≥ 1 (for general |ak | ≥ 1) and all scales k ≥ 2 (for 0/1 sums);
and (iv) an exact discrete Poisson–Lorentzian even-moment bound derived from the 2m-fold
discrete rearrangement theorem of Gabriel (1932) and Hardy–Littlewood (1948), paired with
517
8
52
a 3-term even-polynomial majorant P (x) = y0 + 3097
at scale k = 1.
2500 x + 10000 x
Unconditionally, we prove
cgen >

533
1
= 0.2665 >
2000
4

and

cL >

2739
1
= 0.2739 > ,
10000
4

with certified intervals cgen ∈ [0.266509064878, 0.266509064879] and cL ∈ [0.273955804348, 0.273955804349].
All rational parameters, transcendental enclosures, and the 2382-subinterval polynomial certificate are verified by a standalone zero-float exact-Z script archived with this deposit, while
the algebraic, combinatorial, Vandermonde, and rational-certificate components are formalized in standalone Init-only Lean 4.36.0 (48 theorems, zero sorry, zero Classical.choice,
zero Lean.ofReduceBool).

1

Introduction and Main Results

For finitely supported functions f, g : Z → C we use the sesquilinear inner product ⟨f, g⟩ :=
P
P
n∈Z f (n)g(n), the convolution (f ∗ g)(n) :=
m∈Z f (m)g(n − m), and the Fourier transform
P
b
f (θ) := n∈Z f (n)e(−nθ) for θ ∈ T := R/Z, where e(x) := e2πix . By Parseval’s identity,

1


Table 1: Historical progression of unconditional asymptotic lower bounds ∥Fb ∥1 ≥ (c − o(1)) log N
for arbitrary complex coefficients |ak | ≥ 1 and for 0/1 exponential sums 1cA .
Reference

Year

Class of F

Constant c

McGehee–Pigno–Smith [6]
Stegeman [7]
Yabuta [8]
Bloom–Green [1]

1981
1982
1982
2026

Complex |ak | ≥ 1
Complex |ak | ≥ 1
Complex |ak | ≥ 1
0/1 (1c
A)

1/30 ≈ 0.03333
4/π 3 ≈ 0.12901
0.12959
0.17093489 . . .

8.2%
31.8%
32.0%
42.2%

Theorem 1.1 (this work)
Theorem 1.3 (this work)

2026
2026

Complex |ak | ≥ 1
0/1 (1c
A)

533
0.266509 · · · > 2000
2739
0.273955 · · · > 10000

65.8%
67.6%

Hardy–Littlewood [3]

1948

Arith. progression

4/π 2 ≈ 0.405285

100.0%

⟨f, g⟩ = 01 fb(θ)gb(θ) dθ, and we write ∥fb∥1 :=
progression P ⊂ Z, the Dirichlet kernel yields
R

∥1cP ∥1 =

4
log N + O(1),
π2

Share of 4/π 2

R1 b
0 |f (θ)| dθ. For any N -element arithmetic

4
≈ 0.4052847346.
π2

In 1948, Littlewood conjectured that ∥1cA ∥1 ≫ log N uniformly over all finite sets A ⊂ Z of
cardinality N , and Hardy and Littlewood [3] asked whether 4/π 2 is the sharp leading constant
(the Strong Littlewood Conjecture). Littlewood’s conjecture was proved in 1981 independently
by Konyagin [5] and McGehee, Pigno, and Smith [6]. The test-function method of McGehee–
Pigno–Smith (MPS) applies more generally to any trigonometric polynomial
Fb (θ) =

N
X

ak e(−nk θ),

n1 < n2 < · · · < nN in Z,

|ak | ≥ 1,

(1)

k=1

yielding ∥Fb ∥1 ≥ (cgen − o(1)) log N with cgen = 1/30 ≈ 0.03333. Subsequent optimizations of
the MPS test function by Stegeman [7] (4/π 3 ≈ 0.12901, refined to 0.1293) and Yabuta [8]
(0.12959) stood as the best known constants for over four decades. Recently, while establishing
structural inverse theorems for sets with small ∥1cA ∥1 , Bloom and Green [1] (Quart. J. Math.
2026, arXiv:2602.16482v2) incorporated a rearrangement bound on the additive energy of
initial segments (ω[Ai ] ≤ 2/3 + o(1)) into the MPS construction, obtaining cL ≥ 0.17093489 . . .
for 0/1 exponential sums 1cA .
Our first main theorem more than doubles Yabuta’s constant for arbitrary complex coefficients
|ak | ≥ 1 and already exceeds Bloom–Green’s 0/1 constant, using a self-contained closed-form
argument that requires no rearrangement inequality.
Theorem 1.1 (Improved Constant for Arbitrary Complex Coefficients |ak | ≥ 1). For every
integer N ≥ 2, every strictly increasing sequence n1 < n2 < · · · < nN in Z, and every choice of
complex numbers a1 , . . . , aN ∈ C with |ak | ≥ 1,
Z 1 X
N
0

ak e(−nk θ) dθ ≥ cgen − oN →∞ (1) log N,


k=1

where the o(1) term is explicit of order O (log log N )/ log N uniformly in (nk ) and (ak ), and


cgen =

c1
1
533
1
1 − Egen ∈ [0.266509064878, 0.266509064879] >
= 0.2665 > ,
log λ1
2
2000
4


423
323
1669
attained at the exact rational parameters r1 = 1000
, λ1 = r1−2 = 1000000
178929 , c1 = 400 , s1 = 1000 ,
with exact rational error square
2
Egen
= 2c21

"

r1
1 − r1

2

r13 (s1 − 1)2
33195203775889157965671
+
=
.
1 − r1
s1
44452680080000000000000
#

2


b ∞ ≤ 1) satisfies the pointwise positivity
Moreover, the constructed test function R ∈ ℓ1 (Z) (∥R∥


PJ−1 (i)
bound Re εk R(nk ) ≥ c1 i=0 wk 1 − ( 12 + O( log1N ))Egen > 0 for every k ∈ {1, . . . , N }, where
εk := ak /|ak |.

Corollary 1.2 (Phase-Averaged Generalized Hardy Inequality). Let N ≥ 16, n1 < · · · < nN
in Z, and a1 , . . . , aN ∈ C be arbitrary. Set L0 := 12 log N and LJ := 12 λJ1 log N , where J :=
 log(N/(log N )2 ) 

N
(so 2λ1 N
log N < LJ ≤ 2 log N ). Averaging the test function of Theorem 1.1 over a
continuous scale phase τ ∈ [0, 1] yields
log λ1

Z 1 X
N
0

ak e(−nk θ) dθ ≥ cgen − O (log N )−1

k=1

N
 X

|ak |

k=1

e−k/LJ − e−k/L0
.
k

In particular, whenever the edge ranges k ≤ (log N )2 and k ≥ N/(log N )2 contribute o(
P
one obtains ∥Fb ∥1 ≥ (cgen − o(1)) N
k=1 |ak |/k with cgen > 533/2000.

PN

k=1 |ak |/k),

For 0/1 exponential sums 1cA , every nonnegative probability measure µi supported on A
obeys the 2m-fold discrete rearrangement inequality
of Gabriel [2] and Hardy–Littlewood [3]
R
(see also [4, Theorem 376]) for every even moment 01 |µbi (θ)|2m dθ. Combining our exact discrete
Poisson–Lorentzian even-moment bound with a 3-term even-polynomial majorant at the single
nearest scale k = 1 raises the 0/1 constant beyond 0.2739.
Theorem 1.3 (Improved Constant for Littlewood’s 1948 L1 Conjecture). For every finite set
A ⊂ Z of cardinality N ≥ 2,
Z 1 X
0

e(−nθ) dθ ≥ cL − oN →∞ (1) log N,


n∈A

with explicit error O (log log N )/ log N and


1
2739
27
1
c2
cL =
1 − E0/1 ∈ [0.273955804348, 0.273955804349] >
= 0.2739 >
> ,
log λ2
2
10000
100
4


47
73
131
certified at the exact rational parameters r2 = 125
, λ2 = r2−2 = 15625
2209 , c2 = 80 , s1 = 100 , and the
517 52
8
3-term even-polynomial certificate P (x) = y0 + 3097
using only two exact rational
2500 x + 10000 x
106
2
(
)
53
Lorentzian moments Mexp (10) = 12155
32768 and Mexp (54) = 453 .

We also record the variational optimality of the individual sub-step components used in the
proofs of Theorems 1.1 and 1.3.
Proposition 1.4 (Variational Optimality of Sub-Step Components).
1. (Weight profile
optimality.) For every nonnegative probability density w ∈ L1 (R≥0 ) ∩
R∞
2
L (R≥0 ) ( 0 w = 1), both the pointwise Cauchy–Schwarz functional
Φpt (w) := ∥w∥2

Z ∞ Z ∞
0

1/2

w(s)2 ds

dt

t

and the half-space rearrangement functional
Φrearr (w) := ∥w∥2

Z ∞ Z ∞
0

2

w(s) ds

1/2

dt

t

satisfy Φpt (w) ≥ 1/2 and Φrearr (w) ≥ 1/2, with equality in each case if and only if
w(t) = βe−βt for some β > 0. Discretely, every finite vector w = (w1 , . . . , wN ) ∈ RN
P
P P
P
2
4
satisfies 4( k wk2 )( k ( N
s=k ws ) ) ≥ ( k wk ) .
3


(a) Historical World Records (1981--2026)
Certified asymptotic constant c

0.40

(b) Mechanism Ablation (+60.3% Cumulative Gain)

Barrier 1/4 = 0.2500
Conjectured 4/π2 ≈ 0.4053

Bloom--Green
(2026)

0.35

+ Geometric

Φ → 1/2

0.30

0.2665

0.2740

0.20
0.1290

0.2424 (+41.8%)

+ Outer-Prod.
Telescoping

0.1709

0.15

0.1876 (+9.7%)

+ Exact H 2
Parseval

0.25

0.1296

0.2599 (+52.0%)

+ Coupled D + γQ
(|ak| ≥ 1)

0.10
0.05

0.1709

0.2665 (+55.9%)

+ 3-Term HLP
(0/1 Thm 2)

0.0333

0.00

0.2740 (+60.3%)

0.00

981)
(19821) buta (19821) reen (2026))̂ ork (Thm 11) ork (Thm 2))̂
1 geman
MPS |(1ak| ≥Ste
|≥ G
1A W
|a k| ≥ Ya
|alo
|a k|T≥
his W 0/1 (1A
0/1 T( his
B k om--

0.05

0.10

0.15

0.20

0.25

Asymptotic constant c

0.30

0.35

Figure 1: (a) Historical progression of unconditional constants in Littlewood’s L1 conjecture
(1981–2026), showing both the arbitrary complex coefficient |ak | ≥ 1 track (Theorem 1.1) and
the 0/1 track (Theorem 1.3). (b) Mechanism ablation waterfall isolating the gain from each
analytic refinement.
2. (Outer-function boundary monotonicity.) Among all outer functions G ∈ H ∞ (D) satisfying
b(θ)| a.e. and G(0) > 0, the exact logarithmic outer completion
|G(e−2πiθ )| ≤ 1 − c|µ
R
b| minimizes the Parseval upper bound 01 (|G|2 − 1 − 2 log |G|) dθ on ∥G − 1∥22 .
|G| = 1 − c|µ
3. (Optimality of rank-1 AM–GM rebalancing on x = 0-saturated scales.) In the coupled
multi-scale AM–GM dual with arbitrary positive weights tk,m > 0 (1 ≤ k < m), on the
regime where all scales k ≥ 2 attain their maximum at x = 0 (which holds for all scales in
Theorem 1.1 and all scales k ≥ 2 in Theorem 1.3), choosing t1,m = s1 for all m ≥ 2 and
tk,m = 1 for all 2 ≤ k < m minimizes the dual bound over all infinite positive matrices
(tk,m ).
Figure 1 summarizes the historical progression and the step-by-step ablation from Bloom–
Green’s 0.170935 to 0.273956: replacing uniform segments by geometric rank weights (Φ → 1/2)
gives 0.187570; replacing the exponential majorant by exact H 2 Parseval outer completion raises
Q
the bound to 0.242403; telescoping the full outer product ℓ>i Gℓ − 1 crosses 1/4 at 0.259858;
coupled (D + γk Q) duality reaches 0.266509 without rearrangement (and for arbitrary |ak | ≥ 1);
and the 3-term HLP polynomial at scale k = 1 yields 0.273956.

2

Geometric Rank Weights and Pointwise Nonnegativity

Let A = {n1 < n2 < · · · < nN } ⊂ Z and let a1 , . . . , aN ∈ C satisfy |ak | ≥ 1, with phases
εk := ak /|ak | ∈ S 1 . Fix scale parameters λ > 1 (with r := λ−1/2 ∈ (0, 1)) and c ∈ (0, 1), and
assume N is sufficiently large that t0 := (log N )−1 ∈ (0, 1/2) and N > (log N )2 . Define the
geometric scale sequence
ti := t0 λ−i ,

qi :=

1 − ti
∈ (0, 1),
1 + ti

i = 0, 1, . . . , J − 1,

(2)

where J ≥ 1 is maximal such that tJ−1 ≥ logNN . Then t0 λ−J < logNN , so
log N − 2 log log N
log log N
= 1−O
J>
log λ
log N


log N
.
log λ

(3)

−2t for all t ∈ [0, 1), every scale 0 ≤ i < J satisfies the uniform
Moreover, since 1−t
1+t ≤ e
exponential tail bound
qiN ≤ e−2N ti ≤ e−2 log N = N −2 .
(4)

4


For each i ∈ {0, . . . , J − 1}, define the discrete geometric probability weights on all of A (no
nested initial-segment truncation is required):
ws(i) :=

1 − qi s−1
q
1 − qiN i

(1 ≤ s ≤ N ),

µi :=

N
X

(5)

ws(i) εs δns .

s=1

(i)

bi ∥∞ ≤ 1, and by the finite geometric sum identity (1 − qi2 )
Then N
s=1 ws = 1, ∥µ
1 − qi2N ,
N
X
2
1 − qi 1 + qiN
1 + qiN
·
∥µi ∥22 =
ws(i) =
= ti ·
.
N
1 + qi 1 − qi
1 − qiN
s=1
P

PN −1 2s
s=0 qi =

(6)

In particular, by (4), the ratio of L2 norms across scales is locked to r2k = λ−k up to O(N −2 ):
N
N
−2
∥µi+k ∥22
−k (1 + qi+k )(1 − qi )
2k 1 + N
=
λ
·
≤
r
·
N )(1 + q N )
1 − N −2
∥µi ∥22
(1 − qi+k
i

(0 ≤ i < i + k < J).

(7)

The following elementary lemma is our first departure from Bloom–Green [1]: instead of
averaging the error over k via L2 Cauchy–Schwarz on 1Ai ∗ µ◦i (which fails when coefficients
|ak | are unbounded), geometric weights make the pointwise Cauchy–Schwarz bound at each
frequency nk tight at the extremal constant 1/2.
Lemma 2.1 (Pointwise Geometric Cauchy–Schwarz Bound). For every i ∈ {0, . . . , J − 1}, every
function Fei ∈ ℓ2 (Z) supported on Z≤0 , and every index k ∈ {1, . . . , N },
(µi ∗ Fei )(nk ) ≤

1 + ti 1 + qiN (i) ∥Fei ∥2
w ·
.
2 1 − qiN k ∥µi ∥2

Proof. Since supp(Fei ) ⊆ Z≤0 and n1 < · · · < nN is strictly increasing, the condition nk − ns ≤ 0
holds if and only if s ≥ k. Therefore, by Cauchy–Schwarz,
(µi ∗ Fei )(nk ) =

N
X

µi (ns )Fei (nk − ns ) ≤

N
X

s=k

ws(i)

2 1/2

∥Fei ∥2 .

s=k

Evaluating the geometric tail sum directly gives
N
X

2
ws(i) =

s=k

2(k−1)

2(k−1)

(1 − qi )2 qi
− qi2N
ti
1 − qi
q
2(k−1)
·
≤
· i N 2 =
qi
.
2
N
N
2
2
1
+
q
1
−
q
(1 − qi )
(1 − qi )
i (1 − qi )
i
1−q N

(i)

2ti
Taking square roots and substituting qik−1 = 1−qii wk , 1 − qi = 1+t
, and ∥µi ∥2 =
i

√

r

ti

from (6), we obtain
∥µi ∥2

N
X

1/2
(i) 2

ws

s=k

using

r

ti
≤
1 − qiN

s

1+qiN
1−qiN

1 + qiN 1 − qiN (i) 1 + ti 1 + qiN (i)
·
w ≤
w ,
2 1 − qiN k
1 − qiN 1 − qi k

1+qiN
1+qiN
≤
. Dividing both sides by ∥µi ∥2 completes the proof.
N
1−qi
1−qiN

Proof of Proposition 1.4(1). For Φpt (w), let V (t) :=
−w(t)2 a.e. By Cauchy–Schwarz,
1=
≤

Z ∞
0

w(t) dt =

Z ∞ −V ′ (t)
0

Z ∞
0

dt
V (t)1/2

R∞
t

w(s)2 ds, so V (0) = ∥w∥22 and V ′ (t) =

w(t)
V (t)1/4 dt
V (t)1/4

1/2 Z ∞
0

1/2

V (t)1/2 dt

5

q

= 2 V (0)

Z
1/2  ∞
0

V (t)1/2 dt

1/2

.


Squaring gives 1 ≤ 2 V (0) 0∞ V (t) dt = 2Φpt (w), with equality iff w(t)2 /V (t)1/2 =
λV (t)1/2 ,
R
∞
i.e., −V ′ (t) = λV (t), which uniquely yields Rw(t) = βe−βt . For Φrearr (w), let W (t) := t w(s) ds;
integrating by parts gives 1 = W (0)2 = −2 0∞ W (t)W ′ (t) dt ≤ 2∥W ∥2 ∥W ′ ∥2 = 2Φrearr (w), with
equality iff W ′ (t) = −βW (t), again uniquely giving w(t) = βe−βt . Discretely, for any w ∈ RN
P
P
P
P
P
2
2
2
with Wk := N
algebraic identity 2 N
s=k ws , the P
k=1 wk Wk = ( P
k wk ) +
k wk ≥ ( k wk ) and
P
P
2
2
2
4
Cauchy–Schwarz yield 4( k wk )( k Wk ) ≥ (2 k wk Wk ) ≥ ( k wk ) .
p

3

R

p

Exact H 2 Outer-Product Telescoping and Ψ-Subadditivity

cℓ (θ)
Fix c ∈ (0, 1) and the measures µ0 , . . . , µJ−1 from (5). For each ℓ ∈ {0, . . . , J − 1}, since µ
cℓ ∥∞ ≤ 1, its modulus |µ
cℓ (θ)| is Lipschitz on T. Because
is a trigonometric polynomial with ∥µ
c
x 7→ − log(1 − cx) is C ∞ on [0, 1] with derivative bounded by 1−c
, the nonnegative function
cℓ (θ)| ≥ 0
uℓ (θ) := − log 1 − c|µ


(8)

is Lipschitz on T, hence belongs to the Sobolev space H 1 (T). Writing its Fourier
series as
R1
P
uℓ (θ) = n∈Z αℓ,n e(−nθ) (with αℓ,−n = αℓ,n since uℓ is real-valued, and αℓ,0 = 0 uℓ (θ) dθ ≥ 0),
P
P
we have n∈Z (1 + n2 )|αℓ,n |2 < ∞, whence n∈Z |αℓ,n | < ∞ by Cauchy–Schwarz. Define
hℓ ∈ ℓ1 (Z≤0 ) by


n = 0,

αℓ,0
hℓ (n) := 2αℓ,n n < 0,


0
n > 0.
c(θ) = u (θ) everywhere on T. Because ℓ1 (Z≤0 ) is a commutative Banach algebra
Then Re h
ℓ
ℓ
under convolution, the convolution exponential

Gℓ :=

∞
X
(−1)m

m!

m=0

1
h∗m
ℓ ∈ ℓ (Z≤0 )

converges absolutely in ℓ1 (Z), is supported on Z≤0 , and satisfies pointwise on T:
cℓ (θ) = e−hℓ (θ) ,
G
b

cℓ (θ)| = e−uℓ (θ) = 1 − c|µ
cℓ (θ)|.
|G

(9)

Moreover, since hℓ is supported on Z≤0 , the only tuple (n1 , . . . , nm ) ∈ Zm
≤0 summing to 0
∗m
m
−h
(0)
−c
ℓ
0,ℓ
is (0, . . . , 0), so (hℓ )(0) = hℓ (0) and therefore Gℓ (0) = e
= e
, where c0,ℓ :=
R1
u
(θ)
dθ
≥
0.
0 ℓ
Now define the MPS test function R = RJ−1 ∈ ℓ1 (Z) iteratively by R0 := cµ0 and
Rj := Rj−1 ∗ Gj + cµj

(j = 1, . . . , J − 1).

(10)

cj (θ)| ≤ |R
c
[
cj (θ)| ≤ (1 − c|µ
cj (θ)|) + c|µ
cj (θ)| = 1 for
By induction and (9), |R
j−1 (θ)| · |Gj (θ)| + c|µ
b
every θ ∈ T, so ∥R∥∞ ≤ 1. Unrolling (10) yields the exact telescoping representation

R=c

J−1
X

µi + c

i=0

J−2
X

µi ∗ Fei ,

Fei :=

i=0

 J−1

∗

ℓ=i+1


Gℓ − δ0 ∈ ℓ1 (Z≤0 ).

(11)

Instead of expanding Fei = J−1
i<ℓ<j Gℓ and applying the triangle inequality
j=i+1 (Gj − δ0 ) ∗

P
J−1
across j as in [1], we observe that ∗ℓ=i+1 Gℓ = exp − J−1
ℓ=i+1 hℓ is itself a single outer function
in ℓ1 (Z≤0 ), and evaluate ∥Fei ∥22 directly via Parseval.
P

Q

6


Lemma 3.1 (Exact H 2 Parseval Telescoping Identity
and Ψ-Subadditivity). For every i ∈
R1
PJ−1
{0, . . . , J − 2}, let Ui (θ) := ℓ=i+1 uℓ (θ) and C0,i := 0 Ui (θ) dθ. Then
∥Fei ∥2 =

Z 1

−2Ui (θ)

e

2

0

−C0,i 

− 1 dθ + 2 1 − e


≤

Z 1
0

ψ Ui (θ) dθ,

(12)


where ψ(u) := e−2u − 1 + 2u. Furthermore, for any finite list of nonnegative reals u1 , . . . , uL ≥ 0,
ψ

L
X

!

≤

uk

k=1

L
X

ψ(uk ) +

k=1

1 − e−2uk 1 − e−2um .

X


(13)


1≤k<m≤L

1
e
Proof. Let Pi := ∗J−1
ℓ=i+1 Gℓ ∈ ℓ (Z≤0 ), so Fi = Pi − δ0 . Because Pi = exp(−Hi ) with Hi =
PJ−1
1
−Hi (0) = e−C0,i ∈ R and |P
ci (θ)| = e−Ui (θ) . By Parseval’s
ℓ=i+1 hℓ ∈ ℓ (Z≤0 ), we have Pi (0) = e
identity,

ci − 1∥2 =
∥Fei ∥2 = ∥P
2

2

Z 1
0

Z 1

Z 1
2
c
c
|Pi (θ)| dθ − 2 Re
Pi (θ) dθ + 1 =
e−2Ui (θ) dθ − 2e−C0,i + 1,
0

0

ci (θ) dθ = Pi (0) = e−C0,i . Rearranging yields the exact identity in (12), and the
since 01 P
R
R
elementary inequality 1 − e−C0,i ≤ C0,i = 01 Ui (θ) dθ yields the upper bound 01 ψ(Ui ) dθ.
For (13), note the exact two-term identity
R

ψ(x + y) − ψ(x) − ψ(y) = e−2(x+y) − e−2x − e−2y + 1 = (1 − e−2x )(1 − e−2y )
and the subadditivity 1 − e−2(x+y) = (1 − e−2x ) + (1 − eP−2y ) − (1 − e−2x )(1 − e−2y ) ≤ (1 − e−2x ) +
L−1

(1 − e−2y ) for all x, y ≥ 0. By induction on L, 1 − e−2 k=1 uk ≤
P
the two-term identity to x = L−1
k=1 uk and y = uL gives (13).

k=1 (1 − e

PL−1

−2uk ), and applying

∞
−v
b| and G(0) =
Proof
R of Proposition 1.4(2). For any outerR G ∈ H (D) with |G| = e ≤ 1 − c|µ
1
− v
2
e
> 0, the Parseval upper bound is 0 q(|G(θ)|) dθ where q(t) := t − 1 − 2 log t. Since
q ′ (t) = 2(t2 − 1)/t < 0 on (0, 1), q(t) is strictly decreasing on (0, 1], so maximizing |G(θ)|
b(θ)| minimizes the functional.
pointwise at 1 − c|µ

4

Coupled (D + γk Q) Multi-Scale Duality and Proof of Theorem 1.1

For each scale ℓ ∈ {0, . . . , J − 1}, let νℓ denote the pushforward of Lebesgue measure on T under
cℓ (θ)| ∈ [0, 1], and define the L2 -normalized probability measure on [0, 1] by
θ 7→ x = |µ
x2
dσℓ (x) :=
dνℓ (x)
∥µℓ ∥22

Z 1
0

dσℓ (x) =

R1

cℓ (θ)|
0 |µ
∥µℓ ∥22

2 dθ

!

=1 .

(14)

cℓ |, we have 1 − e−2uℓ = 2c|µ
cℓ | − c2 |µ
cℓ |2 and
Since e−uℓ = 1 − c|µ
cℓ |)2 − 1 − 2 log(1 − c|µ
cℓ |) = c2 |µ
cℓ |2 + 2 − log(1 − c|µ
cℓ |) − c|µ
cℓ | .
ψ(uℓ ) = (1 − c|µ


Define the two continuous functions D, Q : [0, 1] → R>0 (depending on c ∈ (0, 1)) by
∞
X
2 − log(1 − cx) − cx
2 m m−2
2
D(x) := c +
=
2c
+
c x
,
2
x
m
m=3


2

Q(x) := (2c − c2 x)2 = 4c2 − 4c3 x + c4 x2 .

7

(15)


Then for every ℓ,
Z 1
0

ψ(uℓ ) dθ = ∥µℓ ∥22

Z 1
0

D(x) dσℓ (x) =: ∥µℓ ∥22 D(σℓ ),

and by Cauchy–Schwarz on T, for every ℓ < m,
Z 1
0

q

(1 − e−2uℓ )(1 − e−2um ) dθ ≤ ∥µℓ ∥2 ∥µm ∥2 Q(σℓ ) Q(σm ),

R1

where Q(σℓ ) := 0 Q(x) dσℓ (x).
Substituting (7) into Lemma 3.1 yields, for every i ∈ {0, . . . , J − 2} with L := J − 1 − i ≥ 1,
∥Fei ∥22
1 + N −2
≤
· EL ,
1 − N −2
∥µi ∥22

L
X

EL :=

r2k D(σi+k ) +

k=1

q

rk+m Q(σi+k ) Q(σi+m ). (16)

X
1≤k<m≤L

Lemma 4.1 (δ0 -Padding Monotonicity and Exact AM–GM Cancellation). Let L ≥ 1, r ∈ (0, 1),
r2
and define
and s1 > 0, and set sk := 1 for all k ≥ 2. Let Σ := sr1 + 1−r
1
rk
ck := rk sk Σ −
2
sk

!

γk :=

,

ck
r2k

(k ≥ 1),

rs1
so γ1 = 2(1−r)
and γk = 2rΣk − 12 for k ≥ 2 (strictly increasing in k ≥ 2). Extending the finite
sequence (σi+1 , . . . , σi+L ) by setting σi+k := δ0 for all k > L, we have
∞
X

EL ≤ E∞ ≤

r2k D(σi+k ) + γk Q(σi+k ) .

(17)


k=1

Moreover, the x = 0 baseline satisfies the exact cancellation identity
∞
X

"

r2k D(0) + γk Q(0) = 2c2


k=1

r
1−r

2

r3
(s1 − 1)2
+
·
.
1−r
s1
#

(18)

Proof. Since D(δ0 ) = 2c2 > 0 and Q(δ0 ) = 4c2 > 0, appending σi+k = δ0 for all k > L adds
only strictly positive
E . For each pair 1 ≤ k < m, the AM–GM
 ∞
√ terms to EL , giving EL ≤
inequality gives Qk Qm ≤ 12 ssmk Qk + ssmk Qm . Summing over all 1 ≤ k < m collects the

rm
rk
2
m≥1 sm − sk ) on Qk , proving (17). For (18), using D(0) = 2c ,


P
P
r2
1
r2
r
r2
r2
r2
Q(0) = 4c2 , k≥1 r2k = 1−r
2 , and
k≥1 ck = 2 (rs1 + 1−r )( s1 + 1−r ) − 1−r2 , the 1−r2 terms

exact coefficient ck = 12 rk sk (

P

cancel identically:

∞
X

r2
rs1 +
1−r

r D(0) + ck Q(0) = 2c
2k


2

k=1

= 2c

2

r
r2
+
s1 1 − r

r3
1
r2 +
s1 +
1−r
s1

"

= 2c2

!


"

r
1−r

3

2

4


!

r4
+
(1 − r)2

#

r3 (s1 − 1)2
+
,
1−r
s1

2r
r
since s1 + s1−1 = 2 + (s1 − 1)2 /s1 and r2 + 1−r
+ (1−r)
2 =

#


r 2
1−r .

Remark 4.2 (Mechanism of coupled (D + γk Q) duality). Because D(x) = 2c2 + 23 c3 x + . . . is
increasing while Q(x) = 4c2 − 4c3 x + c4 x2 is decreasing, the linear term in D(x) + γk Q(x) equals
( 23 − 4γk )c3 x, which becomes negative once γk > 1/6. Moreover, both D and Q are strictly
8


convex on [0, 1] (D′′ (x) = m≥4 2(m−2)(m−3)
cm xm−4 > 0 and Q′′ (x) = 2c4 > 0). Thus for every
m
γ ≥ 0, the coupled kernel Hγ (x) := D(x) + γQ(x) is strictly convex on [0, 1], so its global
maximum over [0, 1] is attained at an endpoint x ∈ {0, 1}. Whenever γk ≥ γcrit (c) := D(1)−D(0)
Q(0)−Q(1) ,
the logarithmic tail of D(x) is completely absorbed by the negative slope of γk Q(x), and
supσ (D(σ) + γk Q(σ)) = D(0) + γk Q(0).
P

Proof
of Proposition 1.4(3). Suppose arbitrary positive weights tk,m > 0 (k < m) are applied in
√
Qk Qm ≤ 12 (tk,m Qk + t−1
k,m Qm ) and that scales k ≥ 2 saturate at x = 0 (where Qk = Q0 ). For
−1
2 ≤ k < m, Q0 (tk,m + tk,m ) ≥ 2Q0 is uniquely minimized at tk,m = 1. For k = 1 and m ≥ 2, the
1 P
m
total contribution of the weights (t1,m )m≥2 to γ1 is 2r
m≥2 r t1,m , while their contribution
P
P
P
P
to m≥2 cm Q0 is Q20 r m≥2 rm t−1
. By Cauchy–Schwarz, ( m≥2 rm t1,m )( m≥2 rm t−1
1,m
1,m ) ≥
P
m
2
( m≥2 r ) , with equality if and only if t1,m ≡ s1 is independent of m.
423
323
1669
Proof of Theorem 1.1. Set r = 1000
, λ = r−2 = 1000000
178929 , c = 400 , and s1 = 1000 . Direct exact
705987
10002 ·577+4232 ·1669
arithmetic gives γ1 = 1154000 ≈ 0.6117738 and γ2 =
≈ 1.074779 > γ1 . Exact-Z
2·423·1669·577
interval evaluation of D(1) = c2 + 2(− log(1 − c) − c) certifies

D(1) + γ1 Q(1) < D(0) + γ1 Q(0)
with strict margin (equivalently γ1 > γcrit (c) ≈ 0.6117096). Since γk ≥ γ2 > γ1 > γcrit (c) for all
k ≥ 2, strict convexity of D + γk Q on [0, 1] implies D(σi+k ) + γk Q(σi+k ) ≤ D(0) + γk Q(0) for
every k ≥ 1 and every probability measure σi+k on [0, 1]. By Lemma 4.1 and (16),
∥Fei ∥2
≤
∥µi ∥2

s

1 + N −2
Egen
1 − N −2

(0 ≤ i ≤ J − 2),

2 = 33195203775889157965671 < (0.86415)2 .
where Egen
44452680080000000000000
P
Now pair F = N
a = |ak |εk ) with the test function R from (11) using the
k=1 ak δnk (where
PNk
b ∞ ≤ 1, Parseval’s identity gives
sesquilinear inner product ⟨F, R⟩ = k=1 ak R(nk ). Because ∥R∥

∥Fb ∥1 ≥ Re⟨F, R⟩ =

N
X

|ak | Re εk R(nk ) .


k=1
(i)

(i)

(i)

Since µi (nk ) = wk εk , we have εk µi (nk ) = wk |εk |2 = wk , and therefore Lemma 2.1 and (11)
yield, for every single index k ∈ {1, . . . , N },
Re εk R(nk ) ≥ c


≥c

J−1
X
i=0
J−1
X

(i)

wk − c

J−2
X

(µi ∗ Fei )(nk )

i=0

1 + t0  1 + N −2 3/2
1−
Egen .
2
1 − N −2
!

(i)
wk

i=0

Since 12 Egen < 0.4321 < 1, for all sufficiently large N the bracket is strictly positive for every
k ∈ {1, . . . , N }. Applying |ak | ≥ 1 pointwise and
∥Fb ∥1 ≥

N
X

(i)
k=1 wk = 1 for every i, we obtain

PN

1 + O(1/ log N )
Re εk R(nk ) ≥ cJ 1 −
Egen .
2
k=1


Substituting (3) yields ∥Fb ∥1 ≥ (cgen − O( logloglogNN )) log N with cgen =
533
[0.266509064878, 0.266509064879] > 2000
.

9


c
1
log λ (1 − 2 Egen )

∈


Proof of Corollary 1.2. Fix J :=

 log(N/(log N )2 ) 
log λ1

independently of τ ∈ [0, 1], and replace ti in (2)

−(i+τ )

by ti (τ ) := t0 λ1
for i = 0, . . . , J − 1 and τ ∈ [0, 1]. For every τ ∈ [0, 1] and 0 ≤ i < J, we
log N
have tJ := t0 λ−J
≥
and ti (τ ) ∈ [tJ , t0 ], so qi (τ )N ≤ e−2N tJ ≤ N −2 holds uniformly in τ
1
N
(τ ) ∥
and i. Letting R(τ ) denote the resulting test function (with ∥Rd
∞ ≤ 1) and defining Ravg :=
R 1 (τ )
(i)
d
dτ , convexity gives ∥Ravg ∥∞ ≤ 1. Because wk (τ ) = (1 + O(1/ log N )) 2ti (τ )qi (τ )k−1 ,
0 R
−(i+τ )
substituting u = t0 λ1
∈ [tJ , t0 ] (du/u = −(log λ1 ) dτ ) gives

Z 1 J−1
X
0

1 + O(1/ log N )
(i)
wk (τ ) dτ =
log λ1
i=0
=

1−u
2
1+u
tJ

Z t0


k−1

du

1 + O(1/ log N ) e−2ktJ − e−2kt0
,
log λ1
k
3

−2u+O(u ) and ku3 ≤ O((log N )−1 ) on the range ku ≲ log log N
where the last step uses 1−u
1+u = e
(while e−2ku is negligible for ku ≫ log log N ). Setting L0 := (2t0 )−1 = 12 log N and LJ :=
(2tJ )−1 = 12 λJ1 log N yields the stated bound.

5

Exact Discrete Poisson–Lorentzian Moments and Proof of
Theorem 1.3
(ℓ)

We now restrict to 0/1 exponential sums 1cA (ak = 1, so every µℓ = N
s=1 ws δns is a nonnegative
discrete probability measure on Z). For any finitely supported nonnegative sequence u : Z → R≥0 ,
let u∗ : Z → R≥0 denote its symmetrically decreasing rearrangement in the order u∗ (0) ≥ u∗ (1) ≥
u∗ (−1) ≥ u∗ (2) ≥ u∗ (−2) ≥ . . . . By the classical 2m-fold discrete rearrangement theorem of
Gabriel [2, Theorem 3] and Hardy–Littlewood [3, Theorem 1] (see also Hardy–Littlewood–
Pólya [4, Section 10.10, Theorem 376], under their zero-sum multi-index convention generalizing
the three-sequence Theorem 371), every integer m ≥ 1 satisfies
P

Z 1
0

b(θ)|
|u

2m

dθ =

m
Y

X

u(xj )u(yj ) ≤

x1 ,...,xm ,y1 ,...,ym ∈Z j=1
x1 +···+xm =y1 +···+ym

Z 1
0

c∗ (θ)|2m dθ.
|u

(19)

We apply (19) to our discrete geometric weights and evaluate the rearranged moments explicitly
in closed discrete form with zero continuum-approximation error.
Lemma 5.1 (Exact Discrete Poisson–Lorentzian Moment Bound). Let q ∈ (0, 1), N ≥ 1, and
P
1−q s−1
µ= N
and n1 < · · · < nN in Z. Then for every integer m ≥ 1,
s=1 ws δns with ws = 1−q N q
R1

b(θ)|2m dθ
0 |µ
∥µ∥22

1

(1 + q)2
4m − 2
≤
·
.
N
2m−2
2N
2
4m−1
(1 − q )
(1 − q ) (1 + q )
2m − 1
!

(20)

In particular, as q → 1− with q N ≤ N −2 , for any fixed integer m ≥ 1,
R1

b(θ)|2m dθ
0 |µ
∥µ∥22

2 4m−2
2m−1
Mexp (2m) := 2m−1
.
4


≤ 1 + Om (1 − q + N

−2 

) Mexp (2m),

1
s−1 (1 ≤ s ≤ N ). Applying (19) to the finitely
Proof. Write ws = 1−q
N us where us := (1 − q)q

supported nonnegative
sequence N
s=1 us δns Rand then extending the nonnegative 2m-fold sum
R1
2m
c∗ (θ)|2m dθ, where u∗ ∈ ℓ1 (Z) is the two-sided
b|
from N to ∞ yields 0 |µ
≤ (1 − q N )−2m 01 |u
geometric sequence
P

u∗ (0) = 1 − q,

u∗ (j) = (1 − q)q 2j−1 ,
10

u∗ (−j) = (1 − q)q 2j

(j ≥ 1).


Setting z = e(−θ) and r := q 2 ∈ (0, 1), we sum the two geometric series in closed form:
qz
1
+
−1
1 − rz
1 − rz

3
(1 − q) 1 − q + q(1 − q)z
(1 − q)2 (1 + q + q 2 + qz)
=
=
.
|1 − rz|2
1 − 2r cos(2πθ) + r2

c∗ (θ) = (1 − q)
u


By the triangle inequality, |1 + q + q 2 + qz| ≤ 1 + 2q + q 2 = (1 + q)2 , and (1 − q)2 (1 + q)2 =
(1 − q 2 )2 = (1 − r)2 . Hence pointwise on T,
c∗ (θ)| ≤
|u

(1 − r)2
(1 − r)2
=
.
1 − 2r cos(2πθ) + r2
|1 − rz|2

(21)

Raising (21) to
the 2m-th power and applying Parseval to the binomial series (1 − rz)−2m =
P∞ 2m−1+j  j j
r z , we obtain
j=0
j
Z 1
0

c∗ (θ)|2m dθ
|u

≤ (1 − r)

4m

!2
∞
X
2m − 1 + j
r2j .
j=0

j

(22)

By the Euler–Gauss transformation for the hypergeometric series 2 F1 (2m, 2m; 1; r2 ) = (1 −
r2 )−(4m−1) 2 F1 (1 − 2m, 1 − 2m; 1; r2 ),
!2
∞
X
2m − 1 + j
r2j =

j

j=0

!2

2m−1
X 2m − 1
1
(1 − r2 )4m−1 ν=0
ν

r2ν

!2

2m−1
X 2m − 1
1
≤
2
4m−1
ν
(1 − r )
ν=0

4m−2
2m−1
=
,
(1 − r2 )4m−1


n2
4m /(1 −
= 2n
ν=0 ν
n . Combining (1 − r)
2N
N
1+q
1−r 1−q
r2 )4m−1 = (1 − r)/(1 + r)4m−1 with ∥µ∥22 = 1−q
1+q 1−q N = (1+q)2 (1−q N )2 yields (20). Finally, as
(1+q)2
4
2
q → 1− , (1+q
2 )4m−1 → 24m−1 = 42m−1 .

where the final step is Vandermonde’s identity

Pn

2

In terms of the L2 -normalized probability measure dσℓ (x) = ∥µx ∥2 dνℓ (x) from (14), Lemma 5.1
ℓ 2
says precisely that for every fixed integer j ≥ 1,
Z 1
0

x dσℓ (x) =
2j

R1

cℓ (θ)|2j+2 dθ
0 |µ
∥µℓ ∥22

≤ 1 + Oj (1/ log N ) Mexp (2j + 2).


(23)

Notice that the padding measure δ0 used in Lemma 4.1 satisfies 01 x2j dδ0 = 0 ≤ Mexp (2j + 2)
R
trivially. Thus, to upper-bound 01 (D(x) + γ1 Q(x)) dσi+1 (x) at scale k = 1, it suffices to
P
exhibit any nonnegative even-power polynomial majorant P (x) = y0 + j≥1 yj x2j (yj ≥ 0) with
P (x) ≥ D(x) + γ1 Q(x) on [0, 1].
R

47
Lemma 5.2 (3-Term Even-Polynomial Certificate at Scale k = 1). Let r2 = 125
, c2 = 73
80 ,
r2 s1
131
6157
2
2
s1 = 100 , and γ1 = 2(1−r2 ) = 15600 . Set y0 := D(0) + γ1 Q(0) = 2c2 + 4c2 γ1 , y4 := 3097
,
and
2500
517
y26 := 10000
. Then for every real x ∈ [0, 1],

P (x) := y0 + y4 x8 + y26 x52 ≥ D(x) + γ1 Q(x).

(24)

Proof. Write H(x) := D(x) + γ1 Q(x). Because D′′ (x) > 0 and Q′′ (x) > 0, H is strictly
convex on [0, 1] with H(0) = y0 . Exact-Z interval evaluation at δ = 3/5 certifies H(3/5) −
y0 ∈ [−0.090144, −0.090143] < 0. Hence by convexity, every x ∈ [0, 3/5] satisfies H(x) ≤
max(H(0), H(3/5)) = y0 ≤ P (x), establishing (24) on [0, 3/5].
11


Coupled kernel value

4.2
4.0

(b) Scale-by-Scale Collapse (x = 0 Dominates for All k ≥ 2)

(a) 3-Term Even-Polynomial Majorant at Scale k = 1

vk(x = 0) (Sidon / x = 0)

H(x) = D(x) + γ1Q(x)
517
P(x) = y0 + 3097
x 8 + 10000
x 52
2500

y0 = H(0)

Scale-k error contribution (log scale)

4.4

≈ 2.9798

Convexity zone [0, 3/5] (H ≤ y0)
Active contact points

3.8
3.6
3.4
3.2
3.0
2.8
0.0

0.2

0.4

0.6

Fourier amplitude x = |μ(̂ θ)| ∈ [0, 1]

0.8

vk(x = 1) (Unconstrained)

Certified HLP bound

10−1

10−2

1.0

k=1

(γ1 = 0.39)

k=2

(γ2 = 1.32)

k=3

(γ3 = 4.33)

k=4

(γ4 = 12.3)

517 52
8
Figure 2: (a) Exact 3-term even-polynomial majorant P (x) = y0 + 3097
lying
2500 x + 10000 x
strictly above H(x) = D(x) + γ1 Q(x) on [0, 1], with convexity zone [0, 3/5] (H ≤ y0 ) and
near-tangent contact at x ≈ 0.8835 and x = 1. (b) Scale-by-scale error breakdown showing
vk (x = 0) > vk (x = 1) for all k ≥ 2 (no moment bound needed beyond k = 1).

(a) Complex |ak| ≥ 1 Landscape (Thm 1)

12

Certified Thm 1 (0.26651)

11

0.22691

7

0.21127

6
5

Scale ratio λ = r−2

0.24255
cgen(c, λ)

Scale ratio λ = r−2

10

8

0.19564

4
3
0.55 0.60 0.65 0.70 0.75 0.80 0.85 0.90

Certified Thm 2 (0.27396)

11

0.25818

9

(b) Littlewood 0/1 Landscape with HLP (Thm 2)

10

0.25833

9

0.24267

8

0.22700

7
6

0.21133

5

0.19567

4

0.18000

3
0.55 0.60 0.65 0.70 0.75 0.80 0.85 0.90

Outer parameter c

0.27400

cL(c, λ)

12

0.18000

Outer parameter c

Figure 3: Two-dimensional optimization landscapes in (c, λ) for (a) Theorem 1.1 (complex
|ak | ≥ 1, exact closed form) and (b) Theorem 1.3 (Littlewood 0/1 conjecture with HLP moment
duality), with stars marking the exact rational certified operating points.
On the remaining interval [3/5, 1], observe that P is strictly increasing (y4 , y26 > 0), D is
strictly increasing (every Taylor coefficient in (15) is positive), and Q(x) = (2c2 − c22 x)2 is strictly
decreasing (2c2 − c22 x ≥ 2c2 − c22 > 0). Hence on any rational subinterval [a, b] ⊆ [3/5, 1],
inf

x∈[a,b]

P (x) − D(x) − γ1 Q(x) ≥ P (a) − D(b) − γ1 Q(a).


Our zero-float exact-Z verifier (python/verify littlewood exact.py, scale S = 1030 ) adaptively partitions [3/5, 1] into 2382 exact rational subintervals [am , bm ] and certifies P (am ) −
γ1 Q(am ) > Dhi (bm ) on every subinterval (minimum margin +1.05 × 10−4 near x ≈ 0.8835, see
Figure 2(a)). Thus P (x) > H(x) for all x ∈ [3/5, 1].
47
73
Proof of Theorem 1.3. Fix the exact rational parameters r2 = 125
, λ2 = r2−2 = 15625
2209 , c2 = 80 ,
125·100·78+472 ·131
and s1 = 131
≈
100 from Lemma 5.2. At scale k = 2, exact arithmetic gives γ2 =
2·47·131·78
945
1.316387 > 1000 > γcrit (c2 ) ≈ 0.944029, and γk increases strictly for all k ≥ 2. Therefore, by

12


strict convexity of D + γk Q, every scale k ≥ 2 satisfies D(σi+k ) + γk Q(σi+k ) ≤ D(0) + γk Q(0)
unconditionally (Figure 2(b)).
At scale k = 1, integrating Lemma 5.2 against σi+1 and applying (23) for the two fixed
indices j = 4 (2j + 2 = 10) and j = 26 (2j + 2 = 54) yields
D(σi+1 ) + γ1 Q(σi+1 ) ≤ D(0) + γ1 Q(0) + 1 + O(1/ log N ) y4 Mexp (10) + y26 Mexp (54) ,


2 ,
uniformly over all i ∈ {0, . . . , J−2}. Substituting into Lemma 4.1 gives EL ≤ (1+O(1/ log N ))E0/1
where
2
E0/1
:= 2c22

"

r2
1 − r2

2

r23 (s1 − 1)2
+
1 − r2
s1

#

+ r22 y4 Mexp (10) + y26 Mexp (54) .


Here Mexp (10) =

2(18
9)
= 12155
32768 and
49

2 106
392032816163265715595619229845
53
Mexp (54) = 53
=
,
4
2535301200456458802993406410752


2
yielding E0/1
≈ 0.6811500962 < (0.82532)2 . Repeating the final pairing step of Theorem 1.1

with ak = 1 gives ∥1cA ∥1 ≥ (cL − O( logloglogNN )) log N with
c2
1
2739
cL =
1 − E0/1 ∈ [0.273955804348, 0.273955804349] >
.
log λ2
2
10000


Remark 5.3 (Infinite-dimensional convergence and multi-exponential profiles). Allowing arbitrary even powers x2j up to degree 500 (j ≤ 250) in the moment linear program at k = 1
activates no monomial beyond j = 26, converging to cL = 0.27395882 . . . (within 3 × 10−6 of
our 3-term rational certificate). Replacing the 1-exponential geometric profile (Φ = 1/2) by a
2-exponential mixture slightly lowers M10 while raising Φ above 1/2, reaching cL ≈ 0.27424—a
gain of under 0.0003 at the cost of losing both the closed-form discrete Poisson–Lorentzian
bound and the pointwise Cauchy–Schwarz inequality of Lemma 2.1.

6

Computational Verification, Scope, and Open Problems

The numerical certificates, transcendental enclosures, algebraic identities, and finite-set sanity
checks are archived directly inside this deposit (in python/, lean/, and certificates/) and
mirrored in the public MIT repository lluiseriksson/littlewood-l1-sharp-constant:
1. Zero-Float Exact-Z Verifier (python/verify littlewood exact.py): Uses pure arbitraryprecision integer interval arithmetic at scale S = 1030 (verified by an internal AST check
to contain zero float literals, zero float() calls, and zero imports of floating-point libraries), with Newton isqrt and range-reduced atanh series plus rigorous geometric
tails for log. In approximately 1 s, it certifies Vandermonde (k = 1 . . . 30), AM–GM
cancellation, Theorem 1.1 (cgen ∈ [0.266509064878, 0.266509064879] > 533/2000), and
Theorem 1.3 (convexity on [0, 3/5], 2382 exact-Z subintervals on [3/5, 1], and cL ∈
[0.273955804348, 0.273955804349] > 2739/10000).
2. Standalone
Init-Only
Lean
4.36.0
Formalization
(lean/LittlewoodSharpConstant.lean): Compiles with -DwarningAsError=true and
zero external dependencies; all 48 theorems pass AuditAxioms.lean with zero sorryAx,
zero Classical.choice, zero Lean.ofReduceBool, and zero Lean.trustCompiler. The
Lean development formalizes the algebraic, combinatorial, and rational-certificate core:
13


(b) End-to-End Adversarial Set Validation (N = 200, J = 4)

(a) Quantitative Discrete-to-Limit Convergence
Ratio to q → 1 − asymptotic limit

1.6

Ratio to certified lower bound (log scale)

Φ(q)/(1/2) = 2/(1 + q)

Exact discrete Mq(10)/Mexp(10)
Vandermonde UB Mqub(4)/Mexp(4)

1.5
1.4
1.3
1.2
1.1
1.0
0.5

0.6

0.7

0.8

0.9

Geometric weight parameter q = (1 − t)/(1 + t)

1.0

Certified lower bound = 1

⟨ ⟩
‖F‖1/LB

Re F, RJ /LB

102

̂

101

100
AP
(ak = 1)

AP
(rand phase)

AP + Spike
(|a1| ≈ 104)

Random +
Spike (500)

Figure 4: (a) Quantitative convergence of the discrete geometric factor Φ(q)/(1/2) = 2/(1+q) and
exact discrete Poisson–Lorentzian moments to their q → 1− limits. (b) End-to-end adversarial
finite-set validation (N = 200, J = 4) confirming LB ≤ Re⟨F, RJ ⟩ ≤ ∥Fb ∥1 across 0/1 sets,
random phases, and large coefficient spikes (|a1 | ≈ 104 , |a5 | = 500).
discrete telescoping (telescoping sum identity), zero-mode convolution multiplicativity
(neg support conv pow zero), multi-scale Ψ-subadditivity for arbitrary list lengths
(psi multi term bound), weighted half-space rearrangement and discrete Φ ≥ 1/2
via constructive Lagrange Cauchy–Schwarz (discrete phi ge half), exact AM–GM
x = 0 cancellation (am gm x0 cancellation exact), full Vandermonde convolution
and Poisson–Lorentzian moment bounds (vandermonde sq sum, poisson moment ub),
certified O(n2 ) Pascal-row equivalence (pascalRow get eq choose), and in-kernel
2 , E2 , c
rfl/decide verification of Mexp (10), Mexp (54), Egen
gen > 533/2000, and
0/1
cL > 2739/10000. Analytic steps (outer-function construction in ℓ1 (Z≤0 ), Parseval on T,
Gabriel’s rearrangement inequality (19), and strict convexity of D) are proved classically
in Sections 2–5.
3. Adversarial Test Suite (python/test adversarial.py): Executes 22 tests checking
tamper-rejection of perturbed certificates, machine-precision (< 10−12 ) agreement of the
exact H 2 Parseval identity across arithmetic progressions, random sets, two-cluster sets,
and random phases, 160 random adversarial checks of the 2m-fold discrete rearrangement
inequality (19) (m = 2, 3, 4, 5), discrete Poisson–Lorentzian moment dominance, δ0 -padding
monotonicity for finite L ∈ {1, 2, 3, 5}, and end-to-end FFT construction of RJ with
cJ ∥∞ ≤ 1 and LB ≤ Re⟨F, RJ ⟩ ≤ ∥Fb ∥1 under large coefficient spikes (|a1 | ≈ 104 ,
∥R
|a5 | = 500; Figure 4).
Open Problems. Proposition 1.4 indicates that within the iterative outer-function MPS
cj |, the
recursion Rj = Rj−1 ∗ Gj + cµj with scalar-amplitude outer factors |Gj | = 1 − c|µ
2
remaining gap to Hardy–Littlewood’s conjectured
4/π ≈ 0.405285 arises from two structural
R
losses: (a) bounding the cross-scale overlap 01 (1 − e−2uℓ )(1 − e−2um ) dθ via Cauchy–Schwarz
without exploiting scale separation between µℓ and µm , and (b) bounding ⟨F, µi ∗ Fei ⟩ via L2
Cauchy–Schwarz rather than using phase alignment with Fb . Two natural open problems remain:
• Problem 1 (Surpassing 0.30 via multi-scale correlation bounds): For 0/1 sets A with small
∥1cA ∥1 , the scales µℓ and µm (ℓ < m) concentrate near common major arcs, whereas on
Sidon-type sets the additive energy ω[Ai ] vanishes. Coupling cross-scale overlap with
ω[Ai ] (along the lines of Bloom–Green’s inverse analysis [1]) offers a plausible path toward
cL > 0.30.
14


• Problem 2 (Non-asymptotic generalized Hardy constant): Determine the largest absolute
P
constant CH valid for all finite N ≥ 1 and all a1 , . . . , aN ∈ C in ∥ N
k=1 ak e(−nk θ)∥1 ≥
PN
CH k=1 |ak |/k without edge-weight restrictions.

References
[1] T. F. Bloom and B. Green, Remarks on the inverse Littlewood conjecture, Quart. J. Math.
(2026), arXiv:2602.16482v2 [math.NT].
[2] R. M. Gabriel, The rearrangement of positive Fourier coefficients, Proc. London Math. Soc.
(2) 33 (1932), 32–51.
[3] G. H. Hardy and J. E. Littlewood, A new proof of a theorem on rearrangements, J. London
Math. Soc. 23 (1948), 163–168.
[4] G. H. Hardy, J. E. Littlewood, and G. Pólya, Inequalities, 2nd ed., Cambridge University
Press, 1952.
[5] S. V. Konyagin, On the Littlewood problem, Izv. Akad. Nauk SSSR Ser. Mat. 45 (1981),
243–265.
[6] O. C. McGehee, L. Pigno, and B. Smith, Hardy’s inequality and the L1 norm of exponential
sums, Ann. of Math. (2) 113 (1981), 613–618.
[7] J. D. Stegeman, On the constant in the Littlewood problem, Math. Ann. 261 (1982), 51–54.
[8] K. Yabuta, A remark on the Littlewood conjecture, Bull. Fac. Sci. Ibaraki Univ. Ser. A 14
(1982), 19–21.

15
