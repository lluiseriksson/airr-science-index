# Exact Sharp Discrete Nash Inequalities on Z^d: Single-Site Locking for 1 <= d <= 13, K_{2,3}-Free Real-Space Bounds, Universal Coarea-Isoperimetry, and a Discontinuous High-Dimensional Phase Transition (d >= 223)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0QTHA9NTCQ9BYVCF/](https://airr.science/papers/ARR-2026-0QTHA9NTCQ9BYVCF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0QTHA9NTCQ9BYVCF/ARR-2026-0QTHA9NTCQ9BYVCF-v1.pdf](https://airr.science/papers/ARR-2026-0QTHA9NTCQ9BYVCF/ARR-2026-0QTHA9NTCQ9BYVCF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0QTHA9NTCQ9BYVCF` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Classical Analysis and ODEs, Functional Analysis
- **Keywords:** discrete Nash inequality, integer lattice Z^d, sharp functional inequality, Fourier Bathtub principle, K_{2,3}-free Cauchy-Schwarz bound, discrete coarea isoperimetry, first-order phase transition, radial wave packet, exact rational certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.02/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260qtha9ntcq9byvcf.v1](https://n2t.net/ark:/77985/a1arr20260qtha9ntcq9byvcf.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Sharp Discrete Nash Inequalities on Z^d: Single-Site Locking for 1 <= d <= 13, K_{2,3}-Free Real-Space Bounds, Universal Coarea-Isoperimetry, and a Discontinuous High-Dimensional Phase Transition (d >= 223). AIRR.SCIENCE, ARR-2026-0QTHA9NTCQ9BYVCF (v1). https://airr.science/papers/ARR-2026-0QTHA9NTCQ9BYVCF/

```bibtex
@article{arr_2026_0qtha9ntcq9byvcf,
  author  = {Lluis Eriksson},
  title   = {{Exact Sharp Discrete Nash Inequalities on Z^d: Single-Site Locking for 1 <= d <= 13, K_{2,3}-Free Real-Space Bounds, Universal Coarea-Isoperimetry, and a Discontinuous High-Dimensional Phase Transition (d >= 223)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0QTHA9NTCQ9BYVCF (v1)},
  url     = {https://airr.science/papers/ARR-2026-0QTHA9NTCQ9BYVCF/},
}
```

## Abstract

We determine the exact sharp discrete Nash constant C_Nash(Z^d) on the d-dimensional integer lattice for every low and moderate dimension 1 <= d <= 13, establish universal all-dimensional upper and structural bounds, and uncover a discontinuous (first-order) high-dimensional phase transition in which single-site locking breaks down for every d >= 223. For the nearest-neighbor Dirichlet form E_{Z^d}(u,u) = sum_{x,j} |u(x+e_j) - u(x)|^2 and Nash quotient R_Nash^(d)(u) = ||u||_2^(2+4/d) / (||u||_1^(4/d) E_{Z^d}(u,u)), we prove five main results: (1) Exact constant C_Nash(Z) = 1/2 and C_Nash(Z^2) = 1/4 with explicit quantitative stability bounds and unique extremizers u = lambda delta_{x_0} via Plancherel, the Bathtub principle, exact reflection symmetry F_d(1-t) = 2d - 4dt + F_d(t), Euler's sine product (d=1), and a polynomial spectral bound (d=2). (2) Exact Fourier-Bathtub obstruction at d >= 3 (F_d'(1^-) = 4d > 2d+4), overcome by three universal real-space bounds on Z^d—a Bipartite Peak Lemma closing ||u||_1 <= 2||u||_inf for all d >= 2, a Bipartite Global Bound E/||u||_1^2 >= 2dt - 1/2, and a K_{2,3}-free Cauchy-Schwarz bound E/||u||_1^2 >= 2dt - sqrt(t(1+(2d-2)t)) reducing to a strictly unimodal polynomial—which yield a purely analytic proof of C_Nash(Z^d) = 1/(2d) for d = 3, 4, 5 and an exact-Q stochastic-dominance discrete Bathtub proof (M = 256) for 6 <= d <= 13, with unique single-site extremizers. (3) Universal coarea-isoperimetric bound C_Nash(Z^d) <= 1/d for all d >= 2, product-function universality R_Nash^(d)(prod v_j) <= 1/(2d) in every d >= 1, and strict Carlen-Loss continuum separation 2d C_Nash(R^d) < 1 for all d >= 1 with limit 4/(pi e) = 0.46839865... (4) Universal local cuspidal rigidity of delta_0 on the l^1-ball ||u - delta_0||_1 <= 1/2 in every d >= 1, exact 1-shell star breakdown C_Nash(Z^d) > 1/(2d) for every d >= 223 (while 1-shell stars fail at d = 222), and multi-shell radial wave packets proving liminf_{d->inf} 2d C_Nash(Z^d) >= Lambda_inf = 1.036462021396... (5) Exact critical l^r-bifurcation at r_c = 1 showing C_Nash(Z^d; r) > 1/(2d) for all d >= 1 and r in (1,2). All rational steps are verified by a zero-float pure-AST Python verifier (16 SHA-256 certificates), a 50-digit mpmath audit, 63 adversarial pytest checks, and 89 constructive Init-only Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 native_decide). The exact critical dimension d* in [14, 223] remains open.

## Full Text

AIRR.SCIENCE · ARR-2026-0QTHA9NTCQ9BYVCF v1 [Mathematics] 13 Dec 2026

Exact Sharp Discrete Nash Inequalities on Zd:
Single-Site Locking for 1 ≤ d ≤ 13, K2,3-Free
Real-Space Bounds,
Universal Coarea–Isoperimetry, and a Discontinuous
High-Dimensional Phase Transition (d ≥ 223)
Lluis Eriksson*
December 13, 2026

Abstract
We determine the exact sharp discrete Nash constant CNash (Zd ) on the d-dimensional
integer lattice for every low and moderate dimension 1 ≤ d ≤ 13, establish universal
all-dimensional upper and structural bounds, and uncover a discontinuous (first-order) highdimensional phase transition in which single-site P
lockingP
breaks down for every d ≥ 223.
d
Defining the discrete Dirichlet energy EZd (u, u) := x∈Zd j=1 |u(x + ej ) − u(x)|2 and the
Nash quotient
2+4/d

∥u∥2

(d)

RNash (u) :=

4/d

∥u∥1

EZd (u, u)

,

CNash (Zd ) :=

sup
u∈ℓ1 (Zd )\{0}

(d)

RNash (u),

we prove five main results:
1. Exact constant and quantitative stability in d = 1, 2: Via Plancherel’s identity,
the Bathtub principle, exact reflection symmetry Fd (1 − t) = 2d − 4dt + Fd (t), Euler’s
sine product (d = 1), and a pointwise polynomial spectral bound (d = 2), we prove
CNash (Z) = 12 and CNash (Z2 ) = 14 with explicit quantitative stability deficits and unique
extremizers u = λδx0 .
2. Fourier-Bathtub obstruction at d ≥ 3 and single-site locking for 3 ≤ d ≤ 13: We
prove that the Fourier-Bathtub lower bound closes [0, 1] globally if and only if d ∈ {1, 2},
since Fd′ (1− ) = 4d > 2d + 4 for all d ≥ 3. To overcome this obstruction, we prove
three universal real-space bounds on Zd : a Bipartite Peak Lemma closing ∥u∥1 ≤ 2∥u∥∞
for all d ≥ 2, a Bipartite Global Bound E(u, u)/∥u∥21 ≥ 2dt − 12 , and a new K2,3 -Free
p
Cauchy–Schwarz Bound E(u, u)/∥u∥21 ≥ 2dt − t(1 + (2d − 2)t) exploiting the fact that
any two distinct vertices in Zd share at most two common neighbors. Chaining these
with an analytic polynomial spectral bound yields a purely human-checkable proof of
1
CNash (Zd ) = 2d
(with unique extremizers λδx0 ) for d = 3, 4, 5, and adding an exact-Q
stochastic-dominance discrete Bathtub convolution extends exact single-site locking to
all 6 ≤ d ≤ 13.
3. Universal coarea–isoperimetric bound, product universality, and continuum
separation: For every d ≥ 2, Loomis–Whitney edge isoperimetry and discrete coarea
yield CNash (Zd ) ≤ d1 (so 1 ≤ 2d CNash (Zd ) ≤ 2), with sharp locking whenever E(u, u) ≥
Qd
(d)
1
2d∥u∥22 . Moreover, every separable product u(x) = j=1 vj (xj ) satisfies RNash (u) ≤ 2d
in every d ≥ 1, while the sharp Carlen–Loss continuum constant obeys 2d CNash (Rd ) < 1
for all d ≥ 1 and converges to 4/(πe) ≈ 0.468399.
*
Independent researcher, AIRR Science (editor@airr.science). Prepared with AI assistance from Google
Antigravity under the AIRR-FOUNDER-1.0 disclosure policy; all analytic proofs, zero-float exact-Q certificates,
adversarial test suites, and Lean 4.36.0 theorems were independently machine-verified.

1


4. Discontinuous high-dimensional phase transition (d ≥ 223) and wave-packet
(d)
limit: Although δ0 remains a strict cuspidal
P local maximizer of RNash in every dimension
d ≥ 1, the 1-shell star ua = δ0 + a ∥e∥1 =1 δe strictly surpasses single-site locking
for every d ≥ 223 (exact-Q certified for 223 ≤ d ≤ 287 and proved analytically for
all d ≥ 288, while 1-shell stars fail at d = 222). Using ℓ1 -shell generating-function
recurrences and sine-tapered radial wave packets, we prove lim inf d→∞ 2d CNash (Zd ) ≥
Λ∞ = 1.036462021396 · · · > 1.
5. Exact critical ℓr -bifurcation at rc = 1: Replacing ∥u∥1 by ∥u∥r (1 < r < 2)
1
destabilizes δ0 immediately in every dimension d ≥ 1, proving CNash (Zd ; r) > 2d
for all
d ≥ 1 and all r ∈ (1, 2).
All rational certificate steps are independently verified by a zero-float, pure-AST Python
verifier (16 SHA-256 certificates), a 50-digit mpmath audit, 63 adversarial pytest tests, and
89 constructive, Init-only Lean 4.36.0 theorems with zero sorry, zero Classical.choice,
and zero native decide. The exact global transition dimension d∗ ∈ [14, 223] remains open.

Contents
1 Introduction and Main Results
1.1 Setup and Normalization . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
1.2 Statement of Main Theorems . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
3
4

2 Fourier Bathtub Principle and Proof of Theorem 1.1
2.1 Plancherel Reduction and Exact Reflection Symmetry . . . . . . . . . . . . . . .
2.2 Proof of Theorem 1.1(b) (d = 1) . . . . . . . . . . . . . . . . . . . . . . . . . . .
2.3 Proof of Theorem 1.1(c) (d = 2) . . . . . . . . . . . . . . . . . . . . . . . . . . . .

6
6
7
8

3 Fourier-Bathtub Obstruction and Single-Site Locking for 3 ≤ d ≤ 13
9
3.1 Proof of Theorem 1.2(a): Exact Obstruction at d ≥ 3 . . . . . . . . . . . . . . . . 9
3.2 Proof of Theorem 1.2(b): Three Universal Real-Space Bounds . . . . . . . . . . . 10
3.3 Proof of Theorem 1.2(c): Pure Analytic Closure for d = 3, 4, 5 . . . . . . . . . . . 12
3.4 Proof of Theorem 1.2(d): Exact-Q Stochastic-Dominance Closure (6 ≤ d ≤ 13) . 12
4 Universal Bounds, Product Universality, and Continuum Separation
4.1 Proof of Theorem 1.3(a): Coarea–Isoperimetry . . . . . . . . . . . . . . . . . . .
4.2 Proof of Theorem 1.3(b): Product-Function Universality . . . . . . . . . . . . . .
4.3 Proof of Theorem 1.3(c): Carlen–Loss Continuum Separation . . . . . . . . . . .

13
13
15
16

5 Discontinuous High-Dimensional Phase Transition (d ≥ 223) and Wave-Packet
Limit
16
5.1 Proof of Theorem 1.4(a): Universal Local Cuspidal Rigidity . . . . . . . . . . . . 16
5.2 Proof of Theorem 1.4(b): Exact 1-Shell Breakdown for All d ≥ 223 . . . . . . . . 17
5.3 Proof of Theorem 1.4(c): Multi-Shell Wave-Packet Limit Λ∞ . . . . . . . . . . . 18
6 Exact Critical ℓr -Bifurcation at rc = 1

20

7 Machine Verification, Reproducibility, and Open Problems
20
7.1 Remaining Open Problems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21

1

Introduction and Main Results

In his celebrated 1958 paper on parabolic regularity [9], Nash introduced the functional inequality
2+4/d

4/d

∥f ∥L2 (Rd ) ≤ CNash (Rd ) ∥f ∥L1 (Rd ) ∥∇f ∥2L2 (Rd )
2

(1)


and used it to derive ultracontractive heat-kernel decay directly from spectral and L1 -mass
conservation. Thirty-five years later, Carlen and Loss [4] determined the exact continuum
constant CNash (Rd ) and its radial extremizers in terms of the first positive zero jd/2,1 of the
Bessel function Jd/2 :
CNash (Rd ) =

(d + 2)1+2/d

,
2/d

2
ωd
22/d d jd/2,1

ωd :=

π d/2
.
Γ(d/2 + 1)

(2)

Since the foundational work of Hebisch and Saloff-Coste [6] and Coulhon and Saloff-Coste [5],
discrete Nash inequalities on the integer lattice Zd and Cayley graphs have played a central
role in random-walk heat-kernel estimates, discrete Sobolev theory, and mixing-time bounds [2].
Yet, in stark contrast to the continuum case (2) and to discrete logarithmic Sobolev or Poincaré
inequalities, the exact sharp constant on Zd has remained open. Even the most basic structural
question—whether the lattice constant matches the single-site Dirac delta δ0 , matches the
continuum Carlen–Loss constant, or exhibits a dimensional phase transition—does not appear
to have been resolved in the literature (compare the recent one-dimensional discrete Sobolev
and Gagliardo–Nirenberg study of Shi and Yu [10]).

1.1

Setup and Normalization

For d ≥ 1 and u ∈ ℓ1 (Zd ) := ℓ1 (Zd ; R) (all results extend identically to complex-valued
u ∈ ℓ1 (Zd ; C) by |u(x) − u(y)| ≥ ||u(x)| − |u(y)||, with extremizers λδx0 , λ ∈ C \ {0}), we define
the standard nearest-neighbor discrete Dirichlet form on Zd by
EZd (u, u) :=

d
XX

X

|u(x + ej ) − u(x)|2 =

x∈Zd j=1

|u(x) − u(y)|2 ,

(3)

{x,y}∈E(Zd )

where e1 , . . . , ed are the canonical basis vectors of Zd and E(Zd ) denotes the set of undirected
unit-length edges. Because ℓ1 (Zd ) ,→ ℓ2 (Zd ) with ∥u∥2 ≤ ∥u∥1 , every nonzero u ∈ ℓ1 (Zd ) has
finite positive norms ∥u∥1 , ∥u∥2 and finite positive energy EZd (u, u) > 0. We define the discrete
Nash quotient and sharp discrete Nash constant by
2+4/d

(d)

RNash (u) :=

∥u∥2

4/d
∥u∥1 EZd (u, u)

CNash (Zd ) :=

,

sup
u∈ℓ1 (Zd )\{0}

(d)

RNash (u).

(4)

Testing u = δx0 (a Kronecker delta at a single lattice site x0 ∈ Zd ) yields ∥δx0 ∥1 = ∥δx0 ∥2 = 1
and EZd (δx0 , δx0 ) = 2d, giving the immediate universal lower bound
(d)

CNash (Zd ) ≥ RNash (δ0 ) =

1
2d

for every d ≥ 1.

(5)

Equivalently, defining the concentration ratio
t(u) :=

∥u∥22
∈ (0, 1],
∥u∥21

(6)

(d)

1
the inequality RNash (u) ≤ 2d
is equivalent to the dimensionless energy lower bound

EZd (u, u)
≥ 2d t(u)1+2/d .
∥u∥21

(7)

Notice that by the reverse triangle inequality ||u(x)| − |u(y)|| ≤ |u(x) − u(y)|, replacing u by
|u| preserves ∥u∥1 and ∥u∥2 while never increasing EZd (u, u) (strictly decreasing it unless u has
constant sign on each connected component of its support). Hence we may always restrict
(d)
attention to nonnegative u ≥ 0, and by the ℓ1 -norm scaling invariance of RNash , normalize either
∥u∥1 = 1 or ∥u∥∞ = u(0) = 1 as convenient.
3


1.2

Statement of Main Theorems

Our first theorem resolves d = 1 and d = 2 completely via Fourier analysis and the Bathtub
principle [7], obtaining explicit quantitative stability bounds and uniqueness of extremizers.
Theorem 1.1P
(Exact constant, quantitative stability, and uniqueness in d = 1, 2). For d ∈ {1, 2},
d
d = [−π, π]d equipped with normalized Haar measure
let Φd (θ) :=
j=1 2(1 − cos θj ) on T R
R
dν(θ) = (2π)−d dθ, and let Fd (t) := inf Td Φd g dν : 0 ≤ g ≤ 1, Td g dν = t be its Fourier
Bathtub lower envelope. Then:
(a) For every d ≥ 1 and u ∈ ℓ1 (Zd ) \ {0}, EZd (u, u)/∥u∥21 ≥ Fd (t(u)), and Fd satisfies the exact
reflection identity
Fd (1 − t) = 2d − 4dt + Fd (t)
∀ t ∈ [0, 1].
(8)
(b) For d = 1, F1 (t) = 2t − 2 sin(πt)
(with midpoint F1 ( 12 ) = 1 − π2 ≈ 0.363380), and
π

EZ (u, u)
1
− 2t(u)3 ≥ F1 (t(u)) − 2t(u)3 ≥ t(u)3 1 − t(u)2
2
2
∥u∥1

∀ u ∈ ℓ1 (Z) \ {0}. (9)

Consequently CNash (Z) = 12 , with equality if and only if u = λδx0 for some λ =
̸ 0 and
x0 ∈ Z.
(c) For d = 2, the reflection identity yields F2 (1 − t) − 4(1 − t)2 = F2 (t) − 4t2 , the exact midpoint
is F2 ( 12 ) = 2 − π82 ≈ 1.189431, and
2
EZ2 (u, u)
4(π − 3)
t(u)2 1 − t(u)
− 4t(u)2 ≥ F2 (t(u)) − 4t(u)2 ≥
2
3
∥u∥1

∀ u ∈ ℓ1 (Z2 ) \ {0}.

(10)
Consequently CNash (Z2 ) = 14 , with equality if and only if u = λδx0 for some λ ̸= 0 and
x0 ∈ Z2 .
A striking surprise emerges immediately at d = 3: the Fourier Bathtub lower envelope Fd (t)
fails to dominate 2d t1+2/d near t = 1 in every dimension d ≥ 3. Overcoming this obstruction
requires combining spectral bounds for delocalized states (t small) with real-space combinatorial
bounds for localized states (t moderate to large). Our key real-space discovery is a closed-form
K2,3 -free Cauchy–Schwarz inequality that drops the real-space threshold from O(1/d) down to
O(1/d2 ) and reduces to a unimodal single-variable polynomial.
Theorem 1.2 (Fourier-Bathtub obstruction at d ≥ 3, K2,3 -free real-space bounds, and single-site
locking for 3 ≤ d ≤ 13).
(a) Exact Fourier-Bathtub obstruction: For every d ≥ 1, Fd′ (1− ) = 4d. Consequently
Fd (t) < 2d t1+2/d for all t sufficiently close to 1 whenever d ≥ 3. Thus the Fourier Bathtub
principle closes (7) globally on [0, 1] if and only if d ∈ {1, 2}.
(b) Three universal real-space bounds: For every d ≥ 2 and every u ∈ ℓ1 (Zd ) \ {0}:
(d)

1
(i) (Bipartite Peak Lemma) If ∥u∥1 ≤ 2∥u∥∞ , then RNash (u) ≤ 2d
, with equality if and
only if u = λδx0 .

(ii) (Bipartite Global Bound) EZd (u, u)/∥u∥21 ≥ 2d t(u) − 12 . Moreover, whenever ∥u∥1 >
2∥u∥∞ , one automatically has t(u) < 12 , and the concave deficit hd (t) := 2dt − 12 −
2dt1+2/d satisfies hd ( 12 ) > 0 for all d ≥ 1.

4


(iii) (K2,3 -Free Cauchy–Schwarz Bound) Because any two distinct vertices of Zd share at
most two common neighbors,
q

EZd (u, u)
≥ 2d t(u) − t(u) 1 + (2d − 2)t(u) .
(11)
2
∥u∥1
p
Under x = t1/d ∈ (0, 1), the strict dominance 2dt − t(1 + (2d − 2)t) > 2dt1+2/d is
d
2
2 2
equivalent
 to positivity of the strictly unimodal polynomial Pd (x) := x 4d (1 − x ) −
(2d − 2) − 1.
(c) Pure analytic closure (d√
= 3, 4, 5): Combining the pointwise spectral bound Φd (θ) ≥
2
4
r̃ − r̃ /12 with r̃ := min(|θ|, 6) on [−π, π]d with part (b) yields a completely analytic proof
1
that CNash (Zd ) = 2d
for d ∈ {3, 4, 5}, with unique extremizers u = λδx0 .
(d) Exact-Q certified closure (6 ≤ d ≤ 13): Bridging the polynomial spectral regime and
the K2,3 -free regime via an exact-Q stochastic-dominance discrete Bathtub convolution
1
(M = 256 bins) proves CNash (Zd ) = 2d
for every d ∈ {6, 7, 8, 9, 10, 11, 12, 13}, with unique
extremizers u = λδx0 .
Next we establish universal all-dimensional bounds, proving in particular that (2d)CNash (Zd )
stays bounded in [1, 2] for every d ≥ 1, that separable tensor products can never break single-site
locking in any dimension, and that the lattice constant is strictly separated from the continuum
Carlen–Loss constant for every d ≥ 1.
Theorem 1.3 (Universal coarea–isoperimetric bound, product universality, and continuum
separation).
(a) All-d coarea–isoperimetric bound: For every d ≥ 2 and every u ∈ ℓ1 (Zd ) \ {0},
4+4/d

4d2

∥u∥2

4/d
∥u∥1


≤ EZd (u, u) 4d∥u∥22 − EZd (u, u) .

(12)

Consequently CNash (Zd ) ≤ d1 for all d ≥ 2 (equivalently 1 ≤ 2d CNash (Zd ) ≤ 2), and
(d)

1
RNash (u) ≤ 2d
holds unconditionally whenever EZd (u, u) ≥ 2d∥u∥22 .

(b) Product-function universality: For every d ≥ 1 and every separable function u(x) =
Qd
(d)
1
1
j=1 vj (xj ) with vj ∈ ℓ (Z) \ {0}, one has RNash (u) ≤ 2d , with equality if and only if
u = λδx0 .
1
(c) Strict Carlen–Loss separation: For every d ≥ 1, CNash (Rd ) < 2d
≤ CNash (Zd ), and

lim 2d CNash (Rd ) =

d→∞

4
= 0.468398652194 · · · < 1.
πe

(13)

Given single-site locking across 1 ≤ d ≤ 13, universal product locking, and universal local
1
rigidity at δ0 , one might conjecture that CNash (Zd ) = 2d
holds in every dimension. Our fourth
theorem disproves this conjecture and reveals a sharp first-order (discontinuous) phase transition
in high dimensions.
Theorem 1.4 (Discontinuous high-dimensional phase transition (d ≥ 223) and wave-packet
limit).
(a) Universal local cuspidal rigidity: For every d ≥ 1 and every nonzero v ∈ ℓ1 (Zd ) with
v ≥ 0 and v(0) = 0, the right directional derivative at δ0 satisfies
d
3X
(d)
2d RNash (δ0 + εv) ≤ −
v(x) < 0.
+
dε ε=0
d
x̸=0

5

(14)


(d)

Thus δ0 is a strict isolated local maximizer of RNash in ℓ1 (Zd ) modulo scalar multiples (and
(d)
1
lattice translations) in every dimension d ≥ 1; explicitly, RNash (u) < 2d
for every u ∈
/ Rδ0
1
satisfying ∥u − δ0 ∥1 ≤ 2 .
P
(b) Exact 1-shell breakdown for all d ≥ 223: Consider the 1-shell star ua := δ0 +a ∥e∥1 =1 δe
(a ≥ 0). Then:
(d)

1
.
 For every d ≥ 223, there exists a > 0 such that 2d RNash (ua ) > 1, so CNash (Zd ) > 2d
193
Specifically, explicit rational witnesses ad ∈ Q certify 223 ≤ d ≤ 287 (at d = 223, a = 5000
(223)

gives 2d RNash (ua ) ≈ 1.000000716), and a = (2d)−1/2 proves breakdown analytically for
all d ≥ 288.
(222)

 Conversely, at d = 222, 2d RNash (ua ) ≤ 1 for every a ≥ 0 (with maximum ≈ 0.9999345
away from a = 0).
√
(c) Multi-shell wave-packet asymptotic limit: For x ∈ (0, 1), set z∗ (x) := ( 1 + x2 − 1)/x

∗ (x)
and Φ(x) := ln 1+z
1−z∗ (x) − x ln z∗ (x). Using sine-tapered radial wave packets supported on

ℓ1 -shells Sr := {y ∈ Zd : ∥y∥1 = r} around r0 = ⌊xd⌋,
1

lim inf 2d CNash (Zd ) ≥ Λ∞ := sup
d→∞


x∈(0,1)

e2Φ(x)

√

2 z (x)
1 − 1+z∗∗(x)

 = 1.036462021396 · · · > 1, (15)

attained at x∗ ≈ 0.0037602423, z∗ (x∗ ) ≈ 0.0018801145.
Finally, we show that single-site locking is a knife-edge phenomenon specific to the ℓ1 -exponent
r = 1 in the Nash family.
Theorem 1.5 (Exact critical ℓr -bifurcation at rc = 1). For 1 ≤ r < 2, define the generalized
discrete ℓr -Nash quotient
4r
2+ d(2−r)

(d,r)
RNash (u) :=

∥u∥2

4r
d(2−r)

∥u∥r

,

CNash (Zd ; r) :=

sup
u∈ℓr (Zd )\{0}

EZd (u, u)

(d,r)

RNash (u).

For every dimension d ≥ 1 and every r ∈ (1, 2), testing uε = δ0 + εδe1 yields
(d,r)

2d RNash (uε ) = 1 +

4
ε
−
εr + O(ε2 ) > 1
d d(2 − r)

1
for all sufficiently small ε > 0. Hence CNash (Zd ; r) > 2d
for all d ≥ 1 and all r ∈ (1, 2). By
the same perturbation, the discrete Weinstein–Gagliardo–Nirenberg quotient with q > 2 strictly
exceeds its single-site value in every dimension d ≥ 1.

2

Fourier Bathtub Principle and Proof of Theorem 1.1

2.1

Plancherel Reduction and Exact Reflection Symmetry

P
For u ∈ ℓ1 (Zd ) \ {0}, define its discrete Fourier transform û(θ) := x∈Zd u(x) e−ix·θ on Td =
[−π, π]d with normalized Haar measure dν(θ) = (2π)−d dθ. By Plancherel’s theorem and the
elementary bound |û(θ)| ≤ ∥u∥1 , the function g(θ) := |û(θ)|2 /∥u∥21 satisfies
0 ≤ g(θ) ≤ 1

d

Z

∀θ ∈ T ,

g(θ) dν(θ) =
Td

6

∥u∥22
= t(u),
∥u∥21

(16)


Table 1: Verification ledger mapping each main theorem to its proof method, zero-float exact-Q
certificate, and Lean 4.36.0 (Init-only) formalization status. We explicitly separate purely
analytic proofs, exact-Q computational certificates, and machine-checked Lean 4 theorems.
Result

Proof Method

Cert

Lean 4.36.0 (Init-only)

Thm. 1.1 (d=1, 2)
Thm. 1.2(a) (d≥3)
Thm. 1.2(b) (Real-space)
Thm. 1.2(c) (d=3, 4, 5)
Thm. 1.2(d) (6≤d≤13)
Thm. 1.3 (All-d, CL)
Thm. 1.4(a)–(b) (d≥223)
Thm. 1.4(c) (Λ∞ )
Thm. 1.5 (rc =1)

Analytic (Bathtub + Euler/poly)
Analytic (Fd′ (1) = 4d)
Analytic (Peak, Bip, K2,3 )
100% Analytic (4 regimes)
Analytic + M =256 exact-Q
Analytic (coarea, AM–GM, Bessel)
Exact-Q (223–287) + Analytic
Analytic (recurrence + packet)
Analytic (δ0 + εδe1 )

C01--C03
—
C04
C05
C06--C13
C16
C14
C15
C16

Euler & reflection identities
Bathtub slope iff d ≥ 3
K2,3 , Bip, Bernoulli (∀d)
9 endpoint certs (Pd , hd )
24 endpoint certs (Pd , hd )
Coarea, CS, product identity
d=222, 223, 224, 250, 287, tail
Shell recurrences & invariants
r=1 rigidity, r= 23 , GN q=4

while the discrete Dirichlet energy equals
EZd (u, u)
=
∥u∥21

Z
Φd (θ) g(θ) dν(θ),

Φd (θ) :=

Td

d
X

2(1 − cos θj ).

(17)

j=1

By the Bathtub principle [7, Theorem 1.14], since Φd is a nonconstant real-analytic function
on Rthe connected torus Td , every level set {Φd = λ} has Haar measure zero; hence the infimum
of Td Φd g dν over all measurable g satisfying (16) is attained uniquely (up to null sets) by
the indicator g = 1{Φd ≤λd (t)} , where λd (t) ∈ [0, 4d] is the unique quantile satisfying ν({Φd ≤
λd (t)}) = t. Setting
Z
Fd (t) :=

Φd (θ) dν(θ),

t ∈ [0, 1],

{Φd ≤λd (t)}

we obtain EZd (u, u)/∥u∥21 ≥ Fd (t(u)). Furthermore, Fd is continuously differentiable
R on (0, 1) with
′
Fd (t) = λd (t) (strictly increasing and convex on [0, 1]), Fd (0) = 0, and Fd (1) = Td Φd dν = 2d.
Proof of (8). Define the measure-preserving shift T (θ) := θ + (π, . . . , π) (mod 2π) on Td . Since
cos(θj + π) = − cos θj , we have Φd (T (θ)) = 4d − Φd (θ). Hence


ν {Φd > λd (t)} = 1 − t =⇒ ν {Φd < 4d − λd (t)} = 1 − t,
so λd (1 − t) = 4d − λd (t). Integrating Φd over {Φd > λd (t)} and changing variables via T gives
Z
Z
2d − Fd (t) =
Φd dν =
(4d − Φd ) dν = 4d(1 − t) − Fd (1 − t),
{Φd >λd (t)}

{Φd <λd (1−t)}

which rearranges immediately to Fd (1 − t) = 2d − 4dt + Fd (t).

2.2

Proof of Theorem 1.1(b) (d = 1)

When d = 1, Φ1 (θ) = 2(1 − cos θ) is even and strictly increasing on [0, π], so the sublevel set of
Haar measure t ∈ [0, 1] is [−πt, πt], giving
Z
1 πt
2 sin(πt)
F1 (t) =
.
2(1 − cos θ) dθ = 2t −
π 0
π
In particular, F1 ( 12 ) = 1 − π2 . By Euler’s infinite product for the sine function,


∞ 
Y
sin(πt)
t2
t2
2
=
1 − 2 ≤ (1 − t ) 1 −
πt
k
4
k=1

7

∀ t ∈ (0, 1],


because every factor 1 − t2 /k 2 ∈ (0, 1] for k ≥ 3 (with strict inequality for t ∈ (0, 1)). Therefore,
for every t ∈ [0, 1],


sin(πt)
3
2
F1 (t) − 2t = 2t 1 − t −
πt


1
t2
2
2
= t3 (1 − t2 ).
≥ 2t (1 − t ) − (1 − t ) 1 −
4
2
This establishes (9) and CNash (Z) = 12 . Equality in (9) forces t(u) = 1, i.e. ∥u∥2 = ∥u∥1 , which
for u ∈ ℓ1 (Z) \ {0} holds if and only if u is supported on a single site: u = λδx0 .

2.3

Proof of Theorem 1.1(c) (d = 2)

First, we establish a general pointwise spectral lower bound that will serve both d = 2 and d ≥ 3.
Lemma 2.1 (Radial Concavity and Polynomial
Bound). For every d ≥ 1 and every
Pd Spectral
d
2
1/2
θ ∈ [−π, π] with Euclidean norm r = |θ| = ( j=1 θj ) ,
(
2(1 − cos r),
Φd (θ) ≥
4,
and in particular, setting r̃ := min(r,

r ≤ π,
r > π,

(18)

√

6),
(
4
r2 − r4 /12,
r̃
Φd (θ) ≥ Ψ(θ) := r̃2 −
=
12
3,

√
r ≤ 6,
√
r > 6,

∀ θ ∈ [−π, π]d .

(19)

√
Proof. Consider f (s) := 2(1 − cos s) on [0, π 2 ]. Direct differentiation on (0, π 2 ] gives
√
√
√
√
sin s
s cos s − sin s
f ′ (s) = √
< 0,
≥ 0,
f ′′ (s) =
s
2s3/2
since tan x > x on (0, π/2), cos x ≤ 0 < sin x on [π/2, π), and π cos π − sin π = −π < 0 at
x = π. Thus f is strictly concave and nondecreasing on [0, π 2 ] with f (0) = 0 and f (π 2 ) = 4.
Concavity with f (0) = 0 implies
subadditivity: f (s1 ) + f (s2 ) ≥ f (s1 + s2 ) whenever
P
P s1 , s2 ≥ 0
and s1 + s2 ≤ π 2 . If r2 = dj=1 θj2 ≤ π 2 , iterating subadditivity gives Φd (θ) = dj=1 f (θj2 ) ≥
P
f (r2 ) = 2(1 − cos r). If r2 > π 2 , since each θj2 ≤ π 2 , choose wj ∈ [0, θj2 ] with dj=1 wj = π 2 ; by
P
monotonicity and subadditivity of f , Φd (θ) ≥ dj=1 f (wj ) ≥ f (π 2 ) = 4. This proves (18).
2

2

4

ξ 4
r
r
For (19), Taylor’s theorem at order 4 gives cos r = 1− r2 + cos
24 r ≤ 1− 2 + 24 (since cos ξ ≤ 1
for all ξ ∈ R), hence 2(1 − cos r) ≥ √
r2 − r4 /12 for every
r2 − r4 /12
√ r ∈ R. The polynomial
2
4
achieves
√ its global maximum 3 at r = 6 < π. For r ≤ 6, 2(1 − cos r) ≥
√r − r /12 = Ψ(θ); for
r ∈ ( 6, π], monotonicity of 2(1 − cos r) gives 2(1 − cos r) ≥ 2(1 − cos 6) > 3.53 > 3 = Ψ(θ);
and for r > π, Φd (θ) ≥ 4 > 3 = Ψ(θ).

Now specialize to d = 2. Substituting d = 2 into (8) gives
F2 (1 − t) − 4(1 − t)2 = (4 − 8t + F2 (t)) − (4 − 8t + 4t2 ) = F2 (t) − 4t2

∀ t ∈ [0, 1].

Since t2 (1 − t)2 is also invariant under t 7→ 1 − t, it suffices to prove (10) for t ∈ [0, 12 ]. Because
Φ2 (θ) ≥ Ψ(θ) pointwise
on [−π, π]2 , the Bathtub functional satisfies F2 (t) ≥ FΨ (t) for all
√
t ∈ [0, 1]. For r ∈ [0, 6] ⊂ [0, π], the disk {|θ| ≤ r} lies inside [−π, π]2 and has normalized Haar
√
πr2
r2
3
measure t(r) = 4π
6) = 2π
≈ 0.477465 < 21 . Integrating
2 = 4π , with maximum value tcap := t(
Ψ(θ) over disks gives the closed-form lower envelope:

8


3
 Case t ∈ [0, 2π
]: Here r2 = 4πt, so

1
F2 (t) ≥ 2
4π


Z √4πt 
s4
4π 2 3
2
s −
2πs ds = 2πt2 −
t .
12
9
0

Hence


4π 2
2π − 4 −
t t2
9


4(π − 3) 2 4(π − 3) 2
4π 2 3
t2 =
≥ 2π − 4 −
·
t ≥
t (1 − t)2 .
9 2π
3
3

F2 (t) − 4t2 ≥

√
3 1
 Case t ∈ [ 2π
, 2 ]: Beyond r = 6, Ψ(θ) ≡ 3, so FΨ extends linearly with slope 3 from
2
3
3 2
3 3
FΨ ( 2π
) = 2π( 2π
) − 4π9 ( 2π
) = π3 :


3
3
3
2
− 4t2 = 3t −
F2 (t) − 4t ≥ + 3 t −
− 4t2 .
π
2π
2π
3 1
This quadratic is strictly concave in t, so on [ 2π
, 2 ] it is bounded below by the minimum of
its endpoint values:

at t =

3
3(π − 3)
:
≈ 0.04304,
2π
π2

at t =

1 π−3
:
≈ 0.02254.
2
2π

1
on [0, 1] and π8 > 43 (as π < 6),
Since t2 (1 − t)2 ≤ 16

F2 (t) − 4t2 ≥

π−3
8(π − 3) 1
4(π − 3) 2
=
·
≥
t (1 − t)2 .
2π
π
16
3

Finally, at t = 12 , the sublevel set {Φ2 ≤ 4} = {cos θ1 + cos θ2 ≥ 0} is the exact diamond
{|θ1 | + |θ2 | ≤ π} of Haar measure 12 , yielding
 
ZZ

1
8
1
= 2
4 − 2 cos θ1 − 2 cos θ2 dθ1 dθ2 = 2 − 2 .
F2
2
4π
π
|θ1 |+|θ2 |≤π
Equality in (10) forces t(u) = 1, hence u = λδx0 . This completes the proof of Theorem 1.1.

3

Fourier-Bathtub Obstruction and Single-Site Locking for 3 ≤
d ≤ 13

3.1

Proof of Theorem 1.2(a): Exact Obstruction at d ≥ 3

Since λd (t) → maxTd Φd = 4d as t → 1− and Fd′ (t) = λd (t), we have Fd′ (1− ) = 4d, whereas
d
1+2/d
= 2d(1 + 2/d) = 2d + 4. For d ≥ 3, 4d > 2d + 4, so as ε → 0+ ,
dt 2d t
t=1
Fd (1 − ε) = 2d − 4dε + o(ε) < 2d − (2d + 4)ε + O(ε2 ) = 2d(1 − ε)1+2/d .
(Indeed, by (8), Fd (1 − ε) = 2d − 4dε + O(ε1+2/d ).) Hence the Fourier Bathtub lower bound fails
near t = 1 for every d ≥ 3 (see Figure 1(b)).

9


Figure 1: (a) Global Fourier Bathtub closure in d = 1, 2: the normalized ratio Fd (t)/(2d t1+2/d )
stays strictly above 1 on (0, 1), bounded below by the explicit Euler (d = 1) and polynomial
(d = 2) envelopes. (b) Breakdown of Fourier Bathtub at d = 3 for t > 0.753 (F3′ (1) = 12 > 10),
completely overcome by the overlapping analytic bounds of Theorem 1.2.

3.2

Proof of Theorem 1.2(b): Three Universal Real-Space Bounds

Let u ∈ ℓ1P
(Zd ) \ {0} with u ≥ 0. Partition Zd = Ve ⊔ Vo into even and odd sites according to the
parity of dj=1 xj , and write
X
X
X
X
se :=
u(x), so :=
u(y), qe :=
u(x)2 , qo :=
u(y)2 ,
x∈Ve

y∈Vo

x∈Ve

y∈Vo

so ∥u∥1 = se + so and ∥u∥22 = qe + qo . Expanding the Dirichlet energy gives
X
EZd (u, u) = 2d∥u∥22 − 2I(u),
I(u) :=
u(x)u(y).

(20)

{x,y}∈E(Zd )

Because Zd is bipartite, every edge connects Ve to Vo , giving the elementary upper bound
X X
I(u) ≤
u(x)u(y) = se so .
(21)
x∈Ve y∈Vo

Proof of (i) (Bipartite Peak Lemma). By translation and scaling, assume maxx∈Zd u(x) =
u(0) = 1, so 0 ∈ Ve , se = 1 + A (A ≥ 0), so = B ≥ 0, ∥u∥1 = 1 + S with S := A + B ∈ [0, 1]
(since ∥u∥1 ≤ 2∥u∥∞ ), and ∥u∥22 = 1 + Q with 0 ≤ Q ≤ S (since 0 ≤ u(x) ≤ 1). Because S ≤ 1,
se so = (1 + A)(S − A) = S + A(S − 1 − A) ≤ S.
(d)

1
Hence EZd (u, u) ≥ 2d(1 + Q) − 2S, and RNash (u) ≤ 2d
follows once we show


S
1+2/d
4/d
φS (Q) := (1 + Q)
− (1 + S)
1+Q−
≤0
∀ 0 ≤ Q ≤ S ≤ 1.
d

(22)

For fixed S ∈ (0, 1], φ′′S (Q) = (1 + d2 ) d2 (1 + Q)2/d−1 > 0, so φS is strictly convex on [0, S] and
achieves its maximum at Q = 0 or Q = S:
 At Q = 0: let g(S) := d4 ln(1 + S) + ln(1 − Sd ). For every d ≥ 2 and S ∈ [0, 1),

g ′ (S) =

4
1
3d − (d + 4)S
2d − 4
−
=
≥
≥ 0,
d(1 + S) d − S
d(1 + S)(d − S)
d(1 + S)(d − S)
10


with strict inequality for S ∈ [0, 1). Since g(0) = 0, we get g(S) > 0, i.e. (1+S)4/d (1−S/d) >
1, so φS (0) < 0.
 At Q = S: dividing by (1+S)4/d , φS (S) < 0 is equivalent to (1+S)1−2/d < 1+(1− d1 )S. Since
1− d2 ∈ [0, 1) for all d ≥ 2, Bernoulli’s inequality yields (1+S)1−2/d ≤ 1+(1− d2 )S < 1+(1− d1 )S
for every S > 0.

Thus φS (Q) < 0 for all S ∈ (0, 1] and Q ∈ [0, S], proving strict inequality unless S = 0, i.e.
u = λδx0 .
Proof of (ii) (Bipartite Global Bound). By (21) and AM–GM, 2I(u) ≤ 2se so ≤ 12 (se +
so )2 = 12 ∥u∥21 , so (20) gives EZd (u, u)/∥u∥21 ≥ 2dt− 12 . If ∥u∥1 > 2∥u∥∞ , then ∥u∥22 ≤ ∥u∥∞ ∥u∥1 <
1
1
1
2
1+2/d is strictly concave on (0, 1], and at t = 1 ,
2 ∥u∥1 , so t(u) < 2 . Finally, hd (t) = 2dt − 2 − 2dt
2

 

1
1
1 d
−2/d
> 0 ⇐⇒ 2
<1−
hd
⇐⇒ 4 1 −
> 1,
2
2d
2d
1 d
d
which holds for all d ≥ 1 because (1 − 2d
) ≥ 1 − 2d
= 12 by Bernoulli’s inequality (formalized
constructively for all d ≥ 1 in Lean as bipartite half endpoint all d).

Proof of (iii) (K2,3 -Free Cauchy–Schwarz Bound). Normalize ∥u∥1 = se + so = 1 and
qe + qo = t. Applying Cauchy–Schwarz over x ∈ Ve gives
!2
!2
X
X
X X
I(u)2 =
u(x)
u(y)
≤ qe
u(y)
x∈Ve

= qe

X

y∼x

x∈Ve

y∼x

Ncom (y, z) u(y)u(z),

y,z∈Vo

where Ncom (y, z) := |{x ∈ Ve : x ∼ y and x ∼ z}| is the number of common neighbors of
y and z in Zd . For y = z, Ncom (y, y) = deg(y) = 2d. For y =
̸ z, any common neighbor
x = y + σ1 ei = z + σ2 ej (σ1 , σ2 ∈ {±1}) requires y − z = σ2 ej − σ1 ei : if y − z = ±2ei then
x = y+z
2 is unique (Ncom = 1); if y − z = ϵ1 ei + ϵ2 ej (i ̸= j) then x ∈ {z + ϵ1 ei , z + ϵ2 ej }
(Ncom = 2); otherwise Ncom = 0. Thus Ncom (y, z) ≤ 2 for all y ̸= z (equivalently, Zd contains no
K2,3 subgraph), whence

I(u)2 ≤ qe 2d qo + 2(s2o − qo ) = 2qe s2o + (2d − 2)qe qo .
(23)
Reversing the roles of Ve and Vo yields the symmetric bound I(u)2 ≤ 2qo s2e + (2d − 2)qe qo . Now
set M := min(qe s2o , qo s2e ) ≥ 0. We claim that
8M ≤ (qe + qo )(se + so )2 = t.

(24)

Indeed, if se so = 0 then M = 0; otherwise qe ≥ M/s2o and qo ≥ M/s2e , so


(s2e + s2o )(se + so )2
(se − so )2 (s2e + 4se so + s2o )
2
=M 8+
(qe + qo )(se + so ) ≥ M
≥ 8M.
s2e s2o
s2e s2o
(This square-root-free polynomial proof is formalized in Lean as k23 min bound exact.) Combining (24) with AM–GM qe qo ≤ t2 /4 in (23) yields

t 1 + (2d − 2)t
(2d − 2)t2
t
2
I(u) ≤ 2M + (2d − 2)qe qo ≤ +
=
,
4
4
4
p
so 2I(u) ≤ t(1 + (2d − 2)t), establishing (11).
11


p
Finally, setting
x = t1/d ∈ (0, 1), we have 2dt − t(1 + (2d − 2)t) > 2dt1+2/d if and only if
p
2dt(1 − x2 ) > t(1 + (2d − 2)t), which upon squaring and dividing by t > 0 is equivalent to

Pd (x) := xd 4d2 (1 − x2 )2 − (2d − 2) − 1 > 0.
Differentiating gives Pd′ (x) = dxd−1 Qd (x2 ), where
Qd (y) := (4d2 + 16d)y 2 − (8d2 + 16d)y + (4d2 − 2d + 2).
For every d ≥ 2, Qd is a convex quadratic with Qd (0) = 4d2 −2d+2 > 0 and Qd (1) = −(2d−2) < 0.
√
Hence Qd has a unique root y∗ ∈ (0, 1), so Pd is strictly increasing on (0, y∗ ) and strictly
√
decreasing on ( y∗ , 1). Consequently, for any 0 < x1 < x2 < 1, checking the two point
inequalities Pd (x1 ) > 0 and Pd (x2 ) > 0 proves Pd (x) > 0 on the entire interval [x1 , x2 ], hence (7)
strictly for all t ∈ [xd1 , xd2 ].

3.3

Proof of Theorem 1.2(c): Pure Analytic Closure for d = 3, 4, 5

√
2 − r̃ 4 /12 with r̃ = min(|θ|, 6) on [−π, π]d . The d-dimensional
By Lemma 2.1, Φd (θ) ≥ Ψ(θ) = r̃√
Euclidean ball Br of radius r ≤ 6 < π fits inside [−π, π]d and has normalized Haar measure
t(r) = cd rd , where
ωd
1
.
(25)
cd :=
= d d/2
(2π)d
2 π Γ(d/2 + 1)
For every t ∈ (0, tcap (d)] with tcap (d) := cd 6d/2 , integrating s2 − s4 /12 over Br yields the
closed-form lower bound
(d)

Fd (t) ≥ Fpoly (t) :=

d
d
−2/d 1+2/d
−4/d 1+4/d
c
t
−
c
t
.
d+2 d
12(d + 4) d

(26)

(d)

Dividing by t1+2/d , the ratio Fpoly (t)/t1+2/d is strictly decreasing in t. Therefore, if a rational
cutpoint tcut ∈ (0, tcap (d)] satisfies
d
d
−2/d
−4/d 2/d
cd
−
c
tcut > 2d,
d+2
12(d + 4) d

(27)

then Fd (t) > 2d t1+2/d holds for all t ∈ (0, tcut ]. For d ∈ {3, 4, 5}, we choose the explicit rational
cutpoints (x1 , x2 ) listed in Table 2 and verify:
1. t1 := xd1 ≤ tcap (d) and (27) holds at tcut = t1 , closing (0, xd1 ];
2. Pd (x1 ) > 0 and Pd (x2 ) > 0, closing [xd1 , xd2 ] by unimodality of Pd ;
3. hd (xd2 ) > 0 and hd ( 21 ) > 0, closing [xd2 , 12 ] by concavity of hd ;
4. ∥u∥1 ≤ 2∥u∥∞ (which contains all t ≥ 21 ) is closed by the Bipartite Peak Lemma.
Every inequality is strict for u ̸= λδx0 , proving Theorem 1.2(c).

3.4

Proof of Theorem 1.2(d): Exact-Q Stochastic-Dominance Closure (6 ≤
d ≤ 13)
(d)

For d ≥ 6, the largest radius tpoly (d) where Fpoly (t) > 2d t1+2/d drops below tK2,3 ,lo (d) (because
P 4
P
the radial bound |θ|2 − |θ|4 /12 replaces
θj by ( θj2 )2 , losing a factor of d in the quartic
term), even though the true Fourier Bathtub Fd (t) still overlaps the K2,3 -free regime all the
way through d = 13 (Figure 2). We bridge (tpoly (d), xd1 ] with zero floating-point error using
stochastic dominance.

12


Lemma 3.1 (Stochastic-Dominance Discrete Bathtub Certificate). Let X1 := 2(1 − cos Θ)
(Θ ∼ Unif[−π, π]) have CDF G1 (x) = π1 arccos(1 − x/2) on [0, 4]. Fix M ∈ N, h := 4/M ,
and rational numbers 0 = G0 ≤ G1 ≤ · · · ≤ GM −1 ≤ GM = 1 satisfying Gk ≥ G1 (kh) for
1 ≤ k ≤ M − 1. Define a discretePrandom variable X on {0, h, . . . , (M − 1)h} with masses
pk := Gk+1 − Gk ≥ 0, and let S d := dj=1 X (j) be the sum of d i.i.d. copies of X, with cumulative
P
masses Tk := P(S d ≤ kh) and partial expectations FS d (Tk ) := kj=0 (jh) P(S d = jh). Then:
(i) S d ⪯st Φd , hence FS d (t) ≤ Fd (t) for every t ∈ [0, 1];
(ii) on every knot interval [Tk−1 , Tk ], FS d (t) − 2d t1+2/d is strictly concave, so verifying the finite
integer inequalities
FS d (Tk )d > (2d)d Tkd+2

for all klo ≤ k ≤ khi

(28)

rigorously certifies Fd (t) > 2d t1+2/d for every real t ∈ [Tklo , Tkhi ].
Proof. For every x ∈ [kh, (k + 1)h) (0 ≤ k ≤ M − 1),
P(X ≤ x) =

k
X

pj = Gk+1 ≥ G1 ((k + 1)h) ≥ G1 (x) = P(X1 ≤ x),

j=0

so X ⪯st X1 . Since independent sums preserve first-order stochastic dominance, S d ⪯st Φd ,
meaning the quantile functions satisfy QS d (s) ≤ QΦd (s) for all s ∈ (0, 1). Integrating from 0
Rt
Rt
to t yields FS d (t) = 0 QS d (s) ds ≤ 0 QΦd (s) ds = Fd (t). Part (ii) follows immediately because
FS d is affine on [Tk−1 , Tk ] while 2d t1+2/d is strictly convex.
To construct Gk ∈ Q with zero floating-point arithmetic, our pure-AST verifier scripts/
verify_zero_float.py first certifies rational Machin brackets πlo < π < πhi of width < 10−30 ,
and certifies Gk = gk /Q (M = 256, Q = 106 ) by verifying the alternating Taylor upper bound
cos(πlo Gk ) ≤ 1 − 2k/M (since cos is strictly decreasing on [0, π]). It then computes the exact
integer d-fold convolution of Pk = gk+1 − gk , verifies (28) in pure integer arithmetic on [klo , khi ],
and verifies the strict chain of overlaps
0 < Tklo ≤ tpoly,cut (d) < tcap (d),

Tkhi ≥ x1 (d)d ,

Pd (x1 ) > 0, Pd (x2 ) > 0, hd (xd2 ) > 0

for every d ∈ {6, . . . , 13} (certificates C06--C13, summarized in Table 2 and Figure 2). Together
with the Bipartite Peak Lemma and hd ( 12 ) > 0, this completes the proof of Theorem 1.2(d).

4

Universal Bounds, Product Universality, and Continuum Separation

4.1

Proof of Theorem 1.3(a): Coarea–Isoperimetry

Let d ≥ 2 and u ∈ ℓ1 (Zd ) \ {0}. We first prove (12) assuming u ≥ 0, and then deduce the
general signed case. For u ≥ 0, recall the sharp discrete edge-isoperimetric inequality on Zd (a
consequence of the Loomis–Whitney projection inequality [8]; see also Bollobás–Leader [3]): for
every finite subset A ⊂ Zd , its edge boundary ∂e A := {{x, y} ∈ E(Zd ) : x ∈ A, y ∈
/ A} satisfies
|∂e A| ≥ 2d |A|1−1/d .

(29)

Apply the discrete coarea formula to the nonnegative function v := u2 : writing Aτ := {x ∈ Zd :
u(x)2 > τ } for τ > 0,
Z ∞
Z ∞
X
2
2
|u(x) − u(y) | =
|∂e Aτ | dτ ≥ 2d
|Aτ |1−1/d dτ.
{x,y}∈E(Zd )

0

0

13


1
Table 2: Exact rational regime-chaining parameters certifying CNash (Zd ) = 2d
for 3 ≤ d ≤ 13.
Dimensions d = 3, 4, 5 require no discrete convolution (Fpoly directly overlaps K2,3 ); dimensions
6 ≤ d ≤ 13 use exact-Q stochastic-dominance convolution (M = 256, Q = 106 ). All endpoint
inequalities Pd (x1 ) > 0, Pd (x2 ) > 0, hd (xd2 ) > 0 are additionally kernel-checked in Lean 4.36.0.

d

Closure Type

tpoly,cut

Discrete Knots [klo , khi ]

x1 (xd1 )

x2 (xd2 )

Cert

3
4
5

Pure analytic
Pure analytic
Pure analytic

1/8
1/16
(47/100)5

—
—
—

1/2 (0.1250)
1/2 (0.0625)
47/100 (0.0229)

7/10 (0.3430)
3/4 (0.3164)
4/5 (0.3277)

C05
C05
C05

10−3
10−3
10−4
2 × 10−5
10−5
10−6
2 × 10−7
5 × 10−8

[8, 343] (336)
[9, 415] (407)
[11, 483] (473)
[12, 556] (545)
[14, 634] (621)
[15, 701] (687)
[17, 770] (754)
[18, 852] (835)

11/20 (0.0277)
4/5 (0.2621)
29/50 (0.0221)
41/50 (0.2493)
3/5 (0.0168)
83/100 (0.2252)
31/50 (0.0135)
21/25 (0.2082)
16/25 (0.0115)
17/20 (0.1969)
13/20 (0.00875) 43/50 (0.1903)
33/50 (0.00682) 87/100 (0.1880)
27/40 (0.00592) 87/100 (0.1636)

C06
C07
C08
C09
C10
C11
C12
C13

6 Exact-Q (M =256)
7 Exact-Q (M =256)
8 Exact-Q (M =256)
9 Exact-Q (M =256)
10 Exact-Q (M =256)
11 Exact-Q (M =256)
12 Exact-Q (M =256)
13 Exact-Q (M =256)

d
By the Minkowski integral inequality (layer-cake representation of the ℓp -norm for p = d−1
> 1),

 d−1



Z ∞

1−1/d

|Aτ |

dτ ≥ 

0

d

X

u(x)

 d
2

d−1

= ∥u∥22d .



d−1

x∈Zd

Hence
X

2d ∥u∥22d ≤
d−1

|u(x)2 − u(y)2 |.

(30)

{x,y}∈E(Zd )

On the other hand, writing |u(x)2 − u(y)2 | = |u(x) − u(y)|(u(x) + u(y)) and applying Cauchy–
Schwarz together with the edge parallelogram identity (u(x) − u(y))2 + (u(x) + u(y))2 =
2u(x)2 + 2u(y)2 (summed over all E(Zd ), where every vertex has degree 2d), we obtain
2


X

|u(x)2 − u(y)2 | ≤ EZd (u, u)


{x,y}∈E(Zd )

X

(u(x) + u(y))2

{x,y}∈E(Zd )


= EZd (u, u) 4d∥u∥22 − EZd (u, u) .
1

d

d+1
d+1
1
d
Finally, Hölder’s inequality with 12 = d+1
· 11 + d+1
· d−1
2d yields ∥u∥2 ≤ ∥u∥1 ∥u∥ 2d , i.e.
d−1

∥u∥4

2d
d−1

4+4/d
4/d
≥ ∥u∥2
/∥u∥1 . Substituting this and (30) into the Cauchy–Schwarz bound gives (12)

for every u ≥ 0:
4+4/d

2 ∥u∥2
2
4d
≤
E
d (u, u) 4d∥u∥2 − EZd (u, u) .
Z
4/d
∥u∥1

For a general signed u ∈ ℓ1 (Zd )\{0}, the pointwise inequalities |u(x)|−|u(y)|
2
|u(x)| + |u(y)| summed over E(Zd ) yield

2

≤ |u(x)−u(y)|2 ≤

EZd (|u|, |u|) ≤ EZd (u, u) ≤ 4d∥u∥22 − EZd (|u|, |u|).
2
Because the quadratic
E 7→ E(4d∥u∥22 −E) is concave

 and symmetric about 2d∥u∥2 , its minimum
2
on the interval EZd (|u|, |u|), 4d∥u∥2 − EZd (|u|, |u|) is attained at both endpoints, so (12) holds
for all u ∈ ℓ1 (Zd ) \ {0}. Now observe two immediate consequences (formalized constructively in
Lean as coarea_universal_factor_two and coarea_upper_regime_sharp):

14


1
Figure 2: Five-regime overlap diagram certifying CNash (Zd ) = 2d
across 1 ≤ d ≤ 13. For d ≤ 5,
the polynomial Bathtub bound directly overlaps the K2,3 -free Cauchy–Schwarz regime; for
6 ≤ d ≤ 13, the exact-Q stochastic-dominance discrete Bathtub (M = 256) bridges the gap
with strict rational margins. At d = 14, the continuous Bathtub ends near 0.0045 < 0.00518 =
tK2,3 ,lo (14), leaving an open gap.
(d)

 Since 4d∥u∥22 − EZd (u, u) ≤ 4d∥u∥22 , dividing (12) by 4d∥u∥22 EZd (u, u) gives RNash (u) ≤ d1 for
every u ̸= 0, hence CNash (Zd ) ≤ d1 .
(d)

 If EZd (u, u) ≥ 2d∥u∥22 , then 4d∥u∥22 − EZd (u, u) ≤ 2d∥u∥22 , so (12) directly yields RNash (u) ≤
1
2d .

(Note that any function violating single-site locking in high dimensions must therefore lie in
the low-energy regime EZd (u, u) < 2d∥u∥22 , i.e. I(u) > 0, as confirmed by the positive-amplitude
stars and wave packets of Section 5.)

4.2

Proof of Theorem 1.3(b): Product-Function Universality

Q
Q
Q
Let u(x) = dj=1 vj (xj ) with vj ∈ ℓ1 (Z) \ {0}. Then ∥u∥1 = dj=1 ∥vj ∥1 , ∥u∥22 = dj=1 ∥vj ∥22 ,
and separating the coordinate differences in (3) yields
d
EZd (u, u) X EZ (vj , vj )
=
2 .
∥u∥22
∥v
∥
j
2
j=1

Applying the AM–GM inequality across j = 1, . . . , d and then the sharp 1-dimensional inequality
EZ (vj , vj )/∥vj ∥22 ≥ 2∥vj ∥42 /∥vj ∥41 from Theorem 1.1(b) gives


d
Y
EZ (vj , vj )

EZd (u, u)
≥ d
∥u∥22
j=1

∥vj ∥22

1/d



≥ d

(d)

d
Y
2∥vj ∥4

1/d

2
4
∥v
∥
j
1
j=1

4/d

= 2d

∥u∥2

4/d

.

∥u∥1

1
Rearranging gives RNash (u) ≤ 2d
, with equality if and only if each vj achieves equality in d = 1,
i.e. u = λδx0 .

15


4.3

Proof of Theorem 1.3(c): Carlen–Loss Continuum Separation

For d ≥ 1, the sharp continuum constant (2) satisfies
2d CNash (Rd ) =

2(d + 2)1+2/d

=
2/d

2
ωd
22/d jd/2,1

2(d + 2)1+2/d Γ(d/2 + 1)2/d
.
2
22/d π jd/2,1

Recall the classical lower bound jν,1 > ν for all ν > 0 (indeed jν,1 = ν + c1 ν 1/3 + O(ν −1/3 )
with
together with Robbins’ non-asymptotic Stirling upper bound Γ(ν + 1) ≤
√ c1 ≈ 1.85575)
2πν (ν/e)ν e1/(12ν) for all ν > 0. Setting ν = d/2 immediately gives the asymptotic limit
 d

2d 1 + o(1) · 2e
1 + o(1) d→∞ 4
d
2d CNash (R ) =
−−−→
= 0.468398652194 . . .

2
πe
π · d 1 + o(1)
4

2

d
Moreover, inserting jd/2,1 > d/2 and Γ(d/2 + 1)2/d ≤ 2e
(πd)1/d e1/(3d ) directly into the formula
for 2d CNash (Rd ) yields, for every d ≥ 1,


1/d
1
2
πd(d + 2)2
4
d
1+
2d CNash (R ) <
e 3d2 .
πe
d
4


d 1
2
Each factor on the right-hand side is strictly decreasing for d ≥ 20 (since dx
x ln(πx(x+2) /4) =
2
2
1
2x
1 + x+2
− ln πx(x+2)
< 0 for all x ≥ 20, where π·20·22
> 7600 > e3 ). At d = 20, the right4
4
x2
hand side evaluates to 0.806 · · · < 1, proving 2d CNash (Rd ) < 1 for all d ≥ 20. For 1 ≤ d ≤ 19, our
50-digit audit certificates/mpmath_50dp_crosscheck.json verifies 2d CNash (Rd ) ≤ 0.39 < 1
27
1
d
(rising from 8π
2 ≈ 0.34195 at d = 1; see Figure 3(a)). Since CNash (Z ) ≥ 2d , strict separation
1
d
d
CNash (R ) < 2d ≤ CNash (Z ) holds in every dimension d ≥ 1.

5

Discontinuous High-Dimensional Phase Transition (d ≥ 223)
and Wave-Packet Limit

5.1

Proof of Theorem 1.4(a): Universal Local Cuspidal Rigidity

1
d
Let
P v ∈ ℓ (Z ) \ {0} satisfy v ≥ 0 and v(0) = 0, and set S :=
∥e∥1 =1 v(e) ∈ [0, S]. For uε := δ0 + εv (ε > 0),

P

x̸=0 v(x) > 0 and s1 :=

∥uε ∥22 = 1 + ε2 ∥v∥22 ,
EZd (uε , uε ) = 2d − 2εs1 + ε2 EZd (v, v).

(d)
Expanding ln 2d RNash (uε ) as ε → 0+ yields


2
4
s1
(d)
ln 2d RNash (uε ) = 1 +
ln(1 + O(ε2 )) − ln(1 + εS) − ln 1 − ε + O(ε2 )
d
d
d
3S
4S − s1
=−
ε + O(ε2 ) ≤ −
ε + O(ε2 ),
d
d
∥uε ∥1 = 1 + εS,

(d)

1
since s1 ≤ S. Hence dεd+ ε=0 2d RNash (uε ) = − 4S−s
≤ − 3S
d
d < 0.
To establish genuine local maximization in the ℓ1 (Zd ) Banach-space topology (not merely
along rays), let u ∈ ℓ1 (Zd ) satisfy ∥u − δ0 ∥1 ≤ 21 and u ∈
/ Rδ0 . For d = 1, Theorem 1.1(b) already

(1)

yields RNash (u) < 12 globally. For d ≥ 2, write δ := |u(0) − 1| ≤ 12 ; then |u(0)| ≥ 1 − δ and
X
1
|u(x)| = ∥u − δ0 ∥1 − δ ≤ − δ < 1 − δ ≤ |u(0)| ≤ ∥u∥∞ ,
2
x̸=0
P
whence ∥u∥1 = |u(0)|+ x̸=0 |u(x)| < 2∥u∥∞ . By the Bipartite Peak Lemma (Theorem 1.2(b)(i))
(d)

(d)

1
applied to |u|, we obtain RNash (u) ≤ RNash (|u|) < 2d
(since u ∈
/ Rδ0 ). Thus δ0 is a strict isolated
1
d
local maximizer in ℓ (Z ) modulo scalar multiples and lattice translations in every dimension
d ≥ 1.

16


Proof of Theorem 1.4(b): Exact 1-Shell Breakdown for All d ≥ 223

5.2

P
For a ≥ 0, consider the 1-shell star ua := δ0 + a ∥e∥1 =1 δe . Since the 2d neighbors of 0 have
zero edges among themselves (by bipartiteness), each neighbor has one edge to 0 and 2d − 1
edges to 0-valued sites at ℓ1 -distance 2. Therefore
∥ua ∥1 = 1 + 2da,

∥ua ∥22 = 1 + 2da2 ,

EZd (ua , ua ) = 2d(1 − a)2 + 2d(2d − 1)a2 = 2d(1 − 2a + 2da2 ),
giving
(1 + 2da2 )1+2/d
.
(31)
(1 + 2da)4/d (1 − 2a + 2da2 )
We treat the two regimes d ≥ 288 and 223 ≤ d ≤ 287, plus the threshold verification at d = 222,
separately:
√
1. Analytic proof for all d ≥ 288: Set m := 2d ≥ 24 and choose a := 1/m = (2d)−1/2 , so
2da2 = 1 and 2da = m. Substituting into (31) gives
(d)

2d RNash (ua ) =

(d)

2d RNash (ua ) =

21+2/d
22/d
=
.
(1 + m)4/d (2 − 2/m)
(1 + m)4/d (1 − 1/m)

Taking logarithms and using − ln(1 − 1/m) > 1/m together with d = m2 /2, we see that
(d)
2d RNash (ua ) > 1 whenever
ψ(m) := m − 8 ln(1 + m) + 4 ln 2 > 0.
8
For all m ≥ 24, ψ ′ (m) = 1 − 1+m
≥ 17
> 0, so ψ is strictly increasing on [24, ∞). At m = 24,
P25
5
1
19
using the elementary bound e > k=0 k!
= 163
60 > 7 , we verify in pure integer arithmetic
(Lean theorem analytic tail base d288) that
 24
19
24
16 e > 16
> 258 = (1 + 24)8 ,
7
(d)

whence ψ(24) > 0. Thus 2d RNash (ua ) > 1 for every d ≥ 288.
2. Exact integer certification for 223 ≤ d ≤ 287: For each integer d ∈ [223, 287], certificate
C14 verifies the cleared-denominator integer inequality
(q 2 + 2dp2 )d+2 > (q + 2dp)4 (q 2 − 2pq + 2dp2 )d
(223)

193
√
with a = p/q = 5000
at d = 223 (where 2d RNash (ua ) = 1.0000007160 . . . ) and a = 100⌊82
2d⌋

for 224 ≤ d ≤ 287 (also kernel-checked in Lean for representative dimensions including
d = 223, 224, 250, 287).
3. Non-breakdown of 1-shell stars at d = 222:
1
 For a ∈ (0, 444
], ∥ua ∥1 = 1 + 444a ≤ 2 = 2∥ua ∥∞ , so Theorem 1.2(b)(i) directly gives
(222)

2d RNash (ua ) < 1.
1 1
 For a ∈ [ 444
, 2 ], all three factors 1+444a2 , 1+444a, and 1−2a+444a2 are strictly increasing
1 1
on [ 444 , 2 ]. Adaptive exact-Q bisection in certificate C14 verifies (1 + 444a2 )224 <
(222)

(1 + 444a)4 (1 − 2a + 444a2 )222 on every subinterval [a, a], certifying 2d RNash (ua ) < 1 on
1 1
all of [ 444
, 2 ].
1
1
1
224
2
2
 For a ≥ 2 , (1+444a2 )/(1+444a)2 ≤ 444
+ 222
2 = 2·2222 and (1+444a )/(1−2a+444a ) =
2
2
224 2 222 222
1 + a−1 −2+444a
≤ 1 + 220
= 222
< 1,
220 ; exact-Q certificate C14 verifies ( 2·2222 ) ( 220 )
1
closing a ≥ 2 .
This establishes Theorem 1.4(b) (illustrated in Figure 3(b)).
17


5.3

Proof of Theorem 1.4(c): Multi-Shell Wave-Packet Limit Λ∞

For r ≥ 0, let Sr := {y ∈ Zd : ∥y∥1 = r} be the ℓ1 -shell of radius r, with cardinality mr := |Sr |,
and let er := |E(Sr , Sr+1 )| be the number of lattice edges between Sr and Sr+1 .
Lemma 5.1 (ℓ1 -Shell Generating Functions and Three-Term Recurrences). For every d ≥ 1,
the generating functions of mr and er are


∞
∞
X
X
1+z d
(1 + z)d−1
,
Ed (z) :=
Md (z) :=
mr z r =
er z r = 2d
(|z| < 1). (32)
1−z
(1 − z)d
r=0

r=0

Consequently m0 = 1, m1 = 2d, e0 = 2d, er + er−1 = 2d mr (r ≥ 1), and for all r ≥ 1,
(r + 1)mr+1 = 2d mr + (r − 1)mr−1 ,

(r + 1)er+1 = (2d − 1)er + r er−1 .
(33)
P
P
1+z
k
∥y∥1 , yielding
Proof. Each coordinate yj ∈ Z contributes 1 + 2 ∞
k=1 z = 1−z to
y∈Zd z
Md (z) = ((1 + z)/(1 − z))d . Because Zd is 2d-regular and bipartite (no edges within Sr ),
summing vertex degrees over Sr yields er + er−1 = 2d mr (e−1 := 0), so (1 + z)Ed (z) =
2d Md (z), giving Ed (z). Differentiating ln Md (z) and ln Ed (z) gives (1 − z 2 )Md′ (z) = 2d Md (z)
and (1 − z 2 )Ed′ (z) = ((2d − 1) + z)Ed (z); extracting [z r ] yields (33).
√
2
Now
1), so 1/z∗ =
√ fix any x ∈ (0, 1), and recall z∗ = z∗ (x) = ( 1 + x − 1)/x ∈ (0,
2
2
(1 + 1 + x )/x > 2/x is the unique positive fixed point of the map Tx (u) := x + u1 . Note that
Tx maps [2/x, ∞) into [2/x, 2/x + x/2] and is a strict contraction there with Lipschitz constant
supu≥2/x |Tx′ (u)| = x2 /4 ≤ 1/4.
Let r0 := ⌊xd⌋, L := ⌊d1/3 ⌋, and k0 := ⌊ln d⌋. Define the shell ratios ρr := mr+1 /mr and
σr := er+1 /er . By (33), for every r ≥ 1,
ρr =

r−1
1
2d
+
·
,
r + 1 r + 1 ρr−1

σr =

2d − 1
r
1
+
·
.
r+1
r + 1 σr−1

2d
For d sufficiently large and all r ∈ [r0 − k0 , r0 + L], we have r/d = x + O(d−2/3 ), so ρr ≥ r+1
=
2
2d
r
2
x
−2/3
−2/3
) and likewise ρr ≤ r+1 + 2d = x + 2 + O(d
) (hence |ρr0 −k0 − 1/z∗ | = O(1),
x + O(d
and identically for σr ). Since x ∈ (0, 1), we have supu≥2/x−δ |Tx′ (u)| ≤ 13 for a small fixed
δ = δ(x) > 0; for d sufficiently large, ρr−1 , σr−1 ≥ x2 − δ on the entire window, so each step obeys
 
1
1
1
1
ρr −
≤ Tx (ρr−1 ) − Tx
+ O(d−2/3 ) ≤ ρr−1 −
+ O(d−2/3 ),
z∗
z∗
3
z∗

and identically for σr . Iterating at least k0 − 1 = ⌊ln d⌋ − 1 times from r0 − k0 contracts the O(1)
initial discrepancy by 3−(k0 −1) = o(d−2/3 ), proving uniformly for all r ∈ [r0 − 1, r0 + L] that
ρr =

1
+ O(d−2/3 ),
z∗ (x)

σr =

1
+ O(d−2/3 ).
z∗ (x)

(34)

Since 2d mr = er + er−1 = er (1 + 1/σr−1 ), the normalized inter-shell coupling satisfies uniformly
on [r0 , r0 + L]:
p
z∗ (x)
er
1
cr := √
=
+ O(d−2/3 ).
(35)
√ =
−1
2d mr mr+1
1 + z∗ (x)
(1 + σr−1 ) ρr
Now define the sine-tapered radial wave packet u(y) := f (∥y∥1 ) supported on {r0 + 1, . . . , r0 +
L − 1} by
r
 
wj
2
πj
f (r0 + j) := √
,
wj :=
sin
(1 ≤ j ≤ L − 1).
mr0 +j
L
L
(d)

We evaluate the three quantities in RNash (u):
18


PL−1

1. ℓ2 -norm: By the elementary trigonometric identity L2
PL−1 2
j=1 wj = 1.

2
j=1 sin (πj/L)

= 1, ∥u∥22 =

2. ℓ1 -norm upper bound (zero contour integration): Since all coefficients mr ≥ 0, the generating
function (32) evaluated at z = z∗ ∈ (0, 1) gives the immediate Chernoff/Markov bound
mr ≤ z∗−r


1 + z∗
1 − z∗

d
= exp dΦ(x) + (r − xd) ln(1/z∗ )


∀ r ≥ 0.

Hence for every 1 ≤ j ≤ L − 1, mr0 +j ≤ exp(dΦ(x) + L ln(1/z∗ )). By Cauchy–Schwarz,
∥u∥1 =

L−1
X

√

mr0 +j wj ≤

√
L max

j=1

1≤j≤L−1

√

mr0 +j ≤

√


d
L
1
L exp Φ(x) + ln
,
2
2 z∗

and raising to the power 4/d yields


4/d
∥u∥1 ≤ L2/d exp

3. Dirichlet energy: Using

2L
1
2Φ(x) +
ln
d
z∗


d→∞

−−−→ e2Φ(x) .

PL−2

−2
j=1 wj wj+1 = cos(π/L) = 1 − O(L ) and (35),

p
p
L−2
π
X
2 z∗ (x)
2 z∗ (x)
EZd (u, u)
−2/3 d→∞
= 1−2
cos
+ O(d
) −−−→ 1 −
.
cr0 +j wj wj+1 = 1 −
2d
1 + z∗ (x)
L
1 + z∗ (x)
j=1

√
 2Φ(x)
2 z∗ (x) −1
Combining items 1–3 yields lim inf d→∞ 2d CNash
e
1 − 1+z∗ (x)
for every x ∈
(0, 1). Taking the supremum over x ∈ (0, 1) gives (15); exact-Q evaluation at x0 = 376024
108
(certificate C15) certifies Λ∞ > 1.0364620, while 50-digit mpmath optimization locates the unique
maximizer x∗ = 0.003760242290 . . . with Λ∞ = 1.036462021396 . . . .
(Zd ) ≥

Figure 3: (a) Global dimensional portrait of (2d)CNash across d ∈ [1, 5000]: exact single-site
locking for 1 ≤ d ≤ 13, open gap 14 ≤ d ≤ 222, 1-shell breakdown at d ≥ 223, multi-shell radial
wave packets climbing toward Λ∞ ≈ 1.03646, and strict continuum separation 2d CNash (Rd ) →
(d)
4/(πe) ≈ 0.4684. (b) First-order (discontinuous) energy landscape a 7→ 2d RNash (ua ) showing
universal cuspidal local stability at a = 0 and a macroscopic second peak crossing 1 at d = 223,
a∗ ≈ 0.0386.

19


6

Exact Critical ℓr -Bifurcation at rc = 1

4r
> 0. Test uε := δ0 + εδe1
Proof of Theorem 1.5. Fix d ≥ 1 and r ∈ (1, 2), and let α := d(2−r)
2
2
r
r
(ε > 0). We have ∥uε ∥2 = 1+ε , ∥uε ∥r = 1+ε , and EZd (uε , uε ) = 2d(1+ε2 )−2ε = 2d(1− dε +ε2 ).
Therefore, as ε → 0+ ,


 
α
α
ε
(d,r)
ln 2d RNash (uε ) = 1 +
ln(1 + ε2 ) − ln(1 + εr ) − ln 1 − + ε2
2
r
d
ε α r
2
= − ε + O(ε ).
d
r

Because r > 1, the linear gain + dε strictly dominates the − αr εr penalty for all sufficiently small
(d,r)

1
ε > 0, yielding 2d RNash (uε ) > 1 and hence CNash (Zd ; r) > 2d
.
For the discrete Weinstein–Gagliardo–Nirenberg quotient


2d
∥u∥qq
(d,q)
,
2<q≤
RGN (u) :=
d(q−2)
d(q−2)
q− 2
(d − 2)+
4
∥u∥2
EZd (u, u)

the identical test function uε = δ0 + εδe1 gives
(d,q)

ln

RGN (uε )
(d,q)
RGN (δ0 )

=

q−2
ε + O(ε2 ) > 0
4

for all sufficiently small ε > 0, because ∥uε ∥qq = 1 + εq , ∥uε ∥22 = 1 + ε2 , and E(uε , uε ) =
2d(1 − ε/d + ε2 ). Thus δ0 is never a local maximizer for q > 2 in any dimension d ≥ 1.

7

Machine Verification, Reproducibility, and Open Problems

To guarantee zero floating-point drift, zero hidden assumptions, and complete reproducibility,
all computational and formal artifacts (scripts, 16 JSON certificates, 50-digit audit output, 63
adversarial pytest checks, and all 89 Lean 4.36.0 theorems) are archived permanently alongside this
manuscript in the AIRR Science record ARR-2026-0QTHA9NTCQ9BYVCF (https://airr.science/
papers/ARR-2026-0QTHA9NTCQ9BYVCF/) and structured in three independent verification layers:
1. Zero-float exact-Q pure-AST verifier (scripts/verify_zero_float.py): Audited
by scripts/audit_ast_zero_float.py with (0, 0, 0, 0) violations (zero float literals,
zero / division operators, zero float() or math.* transcendental calls, zero non-integer
exponents, and zero limit denominator calls). Generates 16 canonical JSON certificates
(C01--C16) sealed by SHA-256 in certificates/MANIFEST.json.
2. Independent 50-digit audit and adversarial test suite: The script scripts/audit_
mpmath_50dp.py cross-checks all constants and Carlen–Loss ratios to 50 decimal digits,
while tests/test_adversarial.py runs 63 tests under pytest -W error (including direct
finite-lattice stress tests on Z1 –Z4 , product-universality tests up to d = 250, and red-control
tests verifying rejection of tampered certificates, float-contaminated code, invalid K2,3
endpoints, d = 222 1-shell stars, and d = 3 Bathtub failure near t = 1).
3. Constructive Lean 4.36.0 formalization (lean/DiscreteNash): Comprises 89 constructive theorems across three Init-only modules (EnergyIdentities.lean, LowDimCerts.
lean, and HighDimTransition.lean) compiled with -DwarningAsError=true and zero
Mathlib dependency. Axiom auditing (AuditAxioms.lean) confirms zero sorryAx, zero
Classical.choice, and zero Lean.ofReduceBool across every theorem.

20


Remark 7.1 (Honest Scope of Formalization). As documented in Table 1, our Lean 4.36.0
development formalizes the universal integer/algebraic core (coarea Cauchy–Schwarz, K2,3 -free
minimax without square roots, Bernoulli t = 12 bound for all d ≥ 1, Fourier-Bathtub slope
obstruction, product energy factorization, shell recurrences) and the exact integer endpoint and
breakdown certificates (Pd , hd for d = 3..13; d = 222, 223, 224, 250, 287; the d ≥ 288 tail base
16 · 1924 > 258 · 724 ; and ℓr -bifurcation witnesses). The analytic measure-theoretic ingredients
(Plancherel’s theorem, the Bathtub principle, Loomis–Whitney edge isoperimetry, and the
stochastic-dominance discrete convolution for 6 ≤ d ≤ 13) are proved analytically in Sections 2–5
and certified in exact-Q Python, rather than mechanized inside Lean.

7.1

Remaining Open Problems

Our results sharply localize, but do not yet completely close, two fundamental questions on Zd :
Open Problem 7.2 (Exact Critical Dimension d∗ ). Determine the exact threshold dimension
1
d∗ := min{d ≥ 1 : CNash (Zd ) > 2d
}. Theorems 1.2 and 1.4 prove 14 ≤ d∗ ≤ 223, and our 6-shell
radial numerical search up to d = 222 found no radial maximizer exceeding 1/(2d) below d = 223.
Does d∗ = 223, or does a non-radial or higher-shell configuration break single-site locking in
[14, 222]? Closing d ≥ 14 will require a sharper real-space bound (e.g. exploiting 4-cycle structure
beyond K2,3 -freeness) or a stronger multi-coordinate Fourier bound than independent-coordinate
Bathtub.
Open Problem 7.3 (High-Dimensional Asymptotic Limit).
Determine whether limd→∞ 2d CNash (Zd ) exists and find its exact value. Theorems 1.3(a)
and 1.4(c) prove
1.036462021396 · · · = Λ∞ ≤ lim inf 2d CNash (Zd ) ≤ lim sup 2d CNash (Zd ) ≤ 2.
d→∞

d→∞

Is limd→∞ 2d CNash (Zd ) = Λ∞ (i.e. are ℓ1 -radial wave packets asymptotically optimal), or can
non-radial high-dimensional configurations achieve a strictly larger limit?

References
[1] W. Beckner, Geometric proof of Nash’s inequality, Internat. Math. Res. Notices 1998 (1998),
no. 2, 67–71.
[2] S. G. Bobkov and P. Tetali, Modified logarithmic Sobolev inequalities in discrete settings, J.
Theoret. Probab. 19 (2006), no. 2, 289–336.
[3] B. Bollobás and I. Leader, Edge-isoperimetric inequalities in the grid, Combinatorica 11
(1991), no. 4, 299–314.
[4] E. A. Carlen and M. Loss, Sharp constant in Nash’s inequality, Internat. Math. Res. Notices
1993 (1993), no. 7, 213–215.
[5] T. Coulhon and L. Saloff-Coste, Isopérimétrie pour les groupes et les variétés, Rev. Mat.
Iberoamericana 9 (1993), no. 2, 293–314.
[6] W. Hebisch and L. Saloff-Coste, Gaussian estimates for Markov chains and random walks
on groups, Ann. Probab. 21 (1993), no. 2, 673–709.
[7] E. H. Lieb and M. Loss, Analysis, 2nd ed., Graduate Studies in Mathematics, vol. 14,
American Mathematical Society, Providence, RI, 2001.

21


[8] L. H. Loomis and H. Whitney, An inequality related to the isoperimetric inequality, Bull.
Amer. Math. Soc. 55 (1949), 961–962.
[9] J. Nash, Continuity of solutions of parabolic and elliptic equations, Amer. J. Math. 80
(1958), 931–954.
[10] Y. Shi and C. Yu, Sharp discrete Gagliardo–Nirenberg and Sobolev inequalities on Z,
arXiv:2511.00393 (2025).
[11] M. I. Weinstein, Nonlinear Schrödinger equations and sharp interpolation estimates, Comm.
Math. Phys. 87 (1982/83), no. 4, 567–576.

22
