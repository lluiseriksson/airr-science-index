# Exact Multilinear Birkhoff-Hopf Contraction, Sharp Z-Eigenvalue Pitchfork Thresholds, Collatz-Wielandt Duality, and Hypergraph Sinkhorn Scaling for Nonnegative Tensors

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-13JSPGQKFQ9A49R3/](https://airr.science/papers/ARR-2026-13JSPGQKFQ9A49R3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-13JSPGQKFQ9A49R3/ARR-2026-13JSPGQKFQ9A49R3-v1.pdf](https://airr.science/papers/ARR-2026-13JSPGQKFQ9A49R3/ARR-2026-13JSPGQKFQ9A49R3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-13JSPGQKFQ9A49R3` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** nonnegative tensors, nonlinear Perron-Frobenius theory, Birkhoff-Hopf contraction, H-eigenvalues, Z-eigenvalues, pitchfork bifurcation, Collatz-Wielandt bounds, tensor Sinkhorn scaling, hypergraph spectral floor
- **AIRR-RATING-1.4 Screening:** 4.28/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24652351](https://doi.org/10.5281/zenodo.24652351) · **ARK:** [ark:/77985/a1arr202613jspgqkfq9a49r3.v1](https://n2t.net/ark:/77985/a1arr202613jspgqkfq9a49r3.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Multilinear Birkhoff-Hopf Contraction, Sharp Z-Eigenvalue Pitchfork Thresholds, Collatz-Wielandt Duality, and Hypergraph Sinkhorn Scaling for Nonnegative Tensors. AIRR.SCIENCE, ARR-2026-13JSPGQKFQ9A49R3 (v1). https://airr.science/papers/ARR-2026-13JSPGQKFQ9A49R3/ https://doi.org/10.5281/zenodo.24652351

```bibtex
@article{arr_2026_13jspgqkfq9a49r3,
  author  = {Lluis Eriksson},
  title   = {{Exact Multilinear Birkhoff-Hopf Contraction, Sharp Z-Eigenvalue Pitchfork Thresholds, Collatz-Wielandt Duality, and Hypergraph Sinkhorn Scaling for Nonnegative Tensors}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-13JSPGQKFQ9A49R3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-13JSPGQKFQ9A49R3/},
  doi     = {10.5281/zenodo.24652351},
}
```

## Abstract

We establish four non-asymptotic structural theorems governing spectral geometry, perturbation stability, variational duality, and diagonal scaling for strictly positive cubical tensors of order m >= 2 (n >= 2). First, via a self-contained cross-ratio refinement of Birkhoff-Hopf contraction using the mode-1 unfolding projective diameter Delta(A), we prove the sharp nonlinear projective bound d_H(Phi_p(x), Phi_p(y)) <= (4/p) arctanh(tanh(Delta/4) tanh((m-1) d_H(x,y)/4)), yielding the order-independent H-eigenvalue contraction constant tau_H = tanh(Delta/4) and proving for m >= 3 that the Z-eigenvalue map is globally contractive for Delta < Delta_c(m) = 2 ln(m/(m-2)) while undergoing a sharp supercritical pitchfork bifurcation across Delta_c(m) witnessed by strictly positive tensors of exact diameter Delta. Second, we prove exact one-step Collatz-Wielandt log-width contraction, a posteriori Banach certificates, and multiplicative perturbation bounds for (rho_H, x_H*). Third, for symmetric positive tensors we prove variational H-radius characterization and a parameter-free global generalized-KL Lyapunov descent law F_r(u_{k+1}) - F_r(u_k) <= -(1/m) D_KL^gen(r||m(e^{u_k})) for parallel m-th-root tensor Sinkhorn scaling. Fourth, we prove the universal 2-marginal hypergraph eigenvalue floor lambda_min(P(B)) >= -1/(m-1) (attained on complete m-partite hypergraphs) and derive the exact local Sinkhorn contraction rate rho(Dg(u*)) = ((m-1)/m)(1 - lambda_min(P_*)) <= 1 - delta_diag(B*) with zero oscillation.

## Full Text

Exact Multilinear Birkhoff–Hopf Contraction, Sharp
Z-Eigenvalue Pitchfork Thresholds, Collatz–Wielandt
Duality, and Hypergraph Sinkhorn Scaling for
Nonnegative Tensors
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
November 29, 2026
Abstract
We establish four non-asymptotic structural theorems governing spectral geometry, pertur-
bation stability, variational duality, and diagonal scaling for strictly positive cubical tensors
A ∈Rn×···×n
>0
of order m ≥2 (n ≥2). First, using a self-contained cross-ratio refinement of
Birkhoff–Hopf contraction via the mode-1 unfolding projective diameter ∆(A), we prove
the sharp nonlinear projective bound dH(Φp(x), Φp(y)) ≤4
p arctanh
tanh(∆/4) tanh((m −
1)dH(x, y)/4)

for every power-normalized tensor map Φp(x) = (TA(x))[1/p] (p > 0). This
yields the universal H-eigenvalue contraction constant τH(A) = tanh(∆/4) (independent of
m and n) and proves that for m ≥3 the Z-eigenvalue map Φ1 is globally contractive whenever
∆(A) < ∆c(m) := 2 ln
m
m−2, while undergoing a sharp supercritical pitchfork bifurcation
across ∆c(m) witnessed by strictly positive tensors A(ε) of exact diameter ∆. Second, we
show that the Collatz–Wielandt relative spectral log-bracket contracts at every step of the
Ng–Qi–Zhou map as ln(M(Φm−1(x))/m(Φm−1(x))) ≤τH(A) ln(M(x)/m(x)), yielding a
one-step a posteriori Hilbert certificate for x∗
H and closed-form multiplicative perturbation
bounds for (ρH(A), x∗
H) under entrywise log-perturbations B = A ◦eE. Third, for symmetric
positive tensors we prove variational characterization of ρH(A) on the ℓm sphere and show
that the parallel m-th-root tensor Sinkhorn map uk+1 = uk + 1
m ln(r/m(euk)) satisfies the
global Lyapunov descent law Fr(uk+1) −Fr(uk) ≤−1
mDgen
KL (r∥m(euk)) from every initial
point. Fourth, for any symmetric nonnegative tensor B with positive marginals r, we prove
the universal 2-marginal hypergraph eigenvalue floor λmin(P(B)) ≥−
1
m−1 (attained with
multiplicity at least m −1 on complete m-partite hypergraphs) and derive the exact local
Jacobian spectrum σ(Dg(u∗)) = { m−1
m (1 −λk(P∗))} ⊂[0, 1), yielding the exact asymptotic
Sinkhorn contraction rate ρ(Dg(u∗)) = m−1
m (1 −λmin(P∗)) ≤1 −δdiag(B∗) with zero oscilla-
tory overshoot. All analytical laws are verified across 235 randomized and structured tensor
benchmarks with zero bound violations and machine-precision identity agreement.
Keywords: nonnegative tensors, nonlinear Perron–Frobenius theory, Birkhoff–Hopf contraction,
H-eigenvalues, Z-eigenvalues, pitchfork bifurcation, Collatz–Wielandt bounds, tensor Sinkhorn
scaling, hypergraph spectral floor.
MSC 2020: 15A69, 47H07, 15B48, 05C65, 90C25.
1
Introduction
The spectral theory of nonnegative tensors extends classical Perron–Frobenius theory from
linear operators to multilinear maps of degree m −1 ≥1 [3, 4, 5, 6, 7, 8]. Given an order-m,
1
AIRR.SCIENCE  ·  ARR-2026-13JSPGQKFQ9A49R3 v1  [math.SP]  29 Nov 2026


dimension-n cubical tensor A = (Ai1,...,im) ∈Rn×···×n
>0
, the mode-1 contraction
(TA(x))i :=
n
X
i2,...,im=1
Ai,i2,...,imxi2 · · · xim,
i ∈[n] := {1, . . . , n},
(1)
generates two canonical eigenproblems on the positive orthant Rn
>0:
 H-eigenpairs (ρH, x∗
H) ∈R>0 × Rn
>0 satisfying TA(x∗
H) = ρH(x∗
H)[m−1] (entrywise (m −1)-
th power), computed via the homogeneous degree-1 Ng–Qi–Zhou (NQZ) power map
Φm−1(x) := (TA(x))[1/(m−1)] [6];
 Z-eigenpairs (λZ, x∗
Z) ∈R>0 × Rn
>0 satisfying TA(x∗
Z) = λZx∗
Z (normalized to ∥x∗
Z∥2 = 1
or ∥x∗
Z∥1 = 1), fixed rays of the degree-(m −1) map Φ1(x) := TA(x) [3, 4].
For m = 2, H- and Z-eigenpairs coincide with the classical Perron–Frobenius eigenpair, and
Hilbert’s projective metric dH provides exact contraction constants via the Birkhoff–Hopf theorem
[1, 2]. For m ≥3, however, the degree-(m −1) homogeneity of TA breaks the unity of the two
problems: whereas Φm−1 always admits a unique positive fixed ray, Φ1 can lose uniqueness and
exhibit multiple positive Z-eigenvectors even for strictly positive tensors [5, 8]. Concurrently,
scaling a symmetric positive tensor A by positive diagonal factors d ∈Rn
>0 to match prescribed
1-marginals r ∈Rn
>0 generalizes classical Sinkhorn–Knopp matrix balancing [10, 9] to weighted
hypergraphs, yet exact non-asymptotic Lyapunov descent laws and the exact local contraction
rate of parallel m-th-root tensor scaling in terms of hypergraph 2-marginal spectra have remained
fragmented across optimization and spectral graph literatures.
This work addresses four interconnected questions with elementary, self-contained, sharp
non-asymptotic proofs:
1. Exact nonlinear contraction and Z-bifurcation threshold: What is the sharp nonlinear
Hilbert projective contraction law of Φp(x) = (TA(x))[1/p] in terms of the mode-1 unfolding
projective diameter ∆(A), and what is the exact critical diameter ∆c(m) below which
positive Z-eigenvectors are guaranteed unique and above which multiplicity bifurcates?
2. Collatz–Wielandt contraction and perturbation stability: How fast does the relative Collatz–
Wielandt spectral bracket ln(M(x)/m(x)) contract under one NQZ step Φm−1, and what ex-
act multiplicative stability bounds govern ρH(A) and x∗
H under entrywise log-perturbations
B = A ◦eE?
3. Global Lyapunov descent for symmetric tensor Sinkhorn scaling: Does the parallel m-th-
root scaling update uk+1 = uk + 1
m ln(r/m(euk)) admit a parameter-free, globally valid
generalized-KL descent inequality on the convex scaling potential Fr(u) for every order
m ≥2 and every initial vector u0 ∈Rn?
4. Hypergraph 2-marginal spectral floor and exact local Sinkhorn rate: What is the sharp
lower bound on the smallest eigenvalue of the normalized symmetric 2-marginal operator
P(B) = D−1/2
r
M(B)D−1/2
r
, and how does it determine the exact local Jacobian spectrum
and asymptotic convergence rate of parallel m-th-root tensor Sinkhorn scaling?
Notation and Preliminaries
Throughout, m ≥2 and n ≥2 are integers, [n] := {1, . . . , n}, and A ∈Rn×···×n
>0
has strictly
positive real entries Ai1,...,im > 0. For x, y ∈Rn
>0, Hilbert’s projective metric is
dH(x, y) := max
i∈[n] ln xi
yi
−min
j∈[n] ln xj
yj
= osc

ln x
y

≥0,
2


where osc(z) := maxi zi −minj zj. The quotient space of positive rays (represented by the open
simplex ∆◦
n := {x ∈Rn
>0 : Pn
i=1 xi = 1}) equipped with dH is a complete metric space [2, 7].
For p > 0, the power-normalized map is Φp(x) := (TA(x))[1/p], whose entries are ((TA(x))i)1/p.
Writing A(1) ∈Rn×nm−1
>0
for the mode-1 matricization (A(1))i,α := Ai,i2,...,im indexed by multi-
indices α = (i2, . . . , im) ∈[n]m−1, we define the mode-1 projective diameter
∆(A) :=
max
i,i′∈[n], α,β∈[n]m−1 ln Ai,αAi′,β
Ai′,αAi,β
∈[0, ∞).
(2)
For E ∈Rn×···×n, we write A ◦eE for the entrywise multiplicatively perturbed tensor (A ◦
eE)i1...im := Ai1...imeEi1...im, ∥E∥∞:= max |Ei1...im|, and osc(E) := max Ei1...im −min Ei1...im. For
r, w ∈Rn
>0, the generalized Kullback–Leibler divergence is Dgen
KL(r∥w) := Pn
i=1
ri ln(ri/wi) −
ri + wi

≥0.
2
Nonlinear Multilinear Birkhoff–Hopf Contraction and Sharp
Z-Eigenvalue Pitchfork Bifurcation
We first prove an elementary, self-contained cross-ratio proof of the sharp nonlinear Birkhoff–Hopf
contraction inequality for positive matrices.
Lemma 2.1 (Sharp Nonlinear Birkhoff–Hopf Inequality). Let M ∈Rn×N
>0
(n, N ≥2) have
projective diameter ∆(M) := maxi,i′,α,β ln
Mi,αMi′,β
Mi′,αMi,β ≥0. Then for all u, v ∈RN
>0,
dH(Mu, Mv) ≤4 arctanh

tanh
∆(M)
4

tanh
dH(u, v)
4

≤tanh
∆(M)
4

dH(u, v).
(3)
Proof. Set ∆:= ∆(M) and R := dH(u, v).
If R = 0, then u = cv for some c > 0, so
dH(Mu, Mv) = 0 and (3) holds trivially. Assume R > 0. Fix any indices i, i′ ∈[n] and define
probability vectors w, ˜w ∈∆◦
N by
wα :=
Mi,αvα
PN
β=1 Mi,βvβ
,
˜wα :=
Mi′,αvα
PN
β=1 Mi′,βvβ
,
α ∈[N].
Let rα := uα/vα > 0, a := minα rα, and b := maxα rα, so that b/a = eR > 1.
Writing
θα := (rα −a)/(b −a) ∈[0, 1], we have rα = a(1 + (eR −1)θα) and therefore
(Mu)i/(Mv)i
(Mu)i′/(Mv)i′ =
PN
α=1 wαrα
PN
α=1 ˜wαrα
= 1 + (eR −1)s
1 + (eR −1)t ,
where s := P
α wαθα ∈(0, 1) and t := P
α ˜wαθα ∈(0, 1) (strictly inside (0, 1) since w, ˜w > 0 and
θ attains both 0 and 1). By definition of ∆, every pair (α, β) satisfies wα ˜wβ =
Mi,αMi′,β
Mi′,αMi,β ˜wαwβ ≤
e∆˜wαwβ. Multiplying by θα(1 −θβ) ≥0 and summing over all α, β ∈[N] yields s(1 −t) ≤
e∆t(1 −s), hence t ≥
s
s+e∆(1−s). Substituting this lower bound into the ratio and writing
ξ := s/(1 −s) ∈(0, ∞) gives
1 + (eR −1)s
1 + (eR −1)t ≤(1 + eRξ)(ξ + e∆)
(1 + ξ)(e∆+ eRξ) = e(R+∆)/2 + e−(R+∆)/2 + e(∆−R)/2ξ−1 + e(R−∆)/2ξ
e(∆−R)/2 + e(R−∆)/2 + e(∆−R)/2ξ−1 + e(R−∆)/2ξ .
Because e(R+∆)/2 +e−(R+∆)/2 ≥e(∆−R)/2 +e(R−∆)/2 (their difference is 4 sinh(R/2) sinh(∆/2) ≥
0), the fraction is decreasing in the additive term e(∆−R)/2ξ−1 + e(R−∆)/2ξ, which by AM–GM
attains its minimum value 2 at ξ = e(∆−R)/2. Thus
(Mu)i/(Mv)i
(Mu)i′/(Mv)i′ ≤cosh
(R + ∆)/2

+ 1
cosh
(∆−R)/2

+ 1 = cosh2(R + ∆)/4

cosh2(∆−R)/4
 =
1 + tanh(∆/4) tanh(R/4)
1 −tanh(∆/4) tanh(R/4)
2
.
3


Taking logarithms and maximizing over i, i′ ∈[n] proves the first inequality in (3). For the
second inequality, let τ := tanh(∆/4) ∈[0, 1) and h(z) := τz −arctanh(τ tanh z) for z ≥0.
Then h(0) = 0 and
h′(z) = τ −
τ sech2 z
1 −τ 2 tanh2 z = τ(1 −τ 2) tanh2 z
1 −τ 2 tanh2 z
≥0
∀z ≥0,
so 4 arctanh(τ tanh(R/4)) ≤τR.
Applying Lemma 2.1 to the mode-1 unfolding A(1) and the tensor-power map x 7→x⊗(m−1)
yields our first main theorem.
Theorem 2.2 (Multilinear Birkhoff–Hopf Contraction and Sharp Z-Eigenvalue Pitchfork).
Let A ∈Rn×···×n
>0
(m ≥2, n ≥2) have mode-1 projective diameter ∆:= ∆(A), and set
τH(A) := tanh(∆/4) ∈[0, 1).
(a) Sharp nonlinear contraction for all p > 0. For every p > 0 and all x, y ∈Rn
>0,
dH(Φp(x), Φp(y)) ≤4
p arctanh

tanh
∆
4

tanh
(m −1)dH(x, y)
4

≤m −1
p
τH(A) dH(x, y).
(4)
(b) Order-independent H-contraction and Z-uniqueness threshold. For p > 0, define
the simplex-normalized self-map bΦp(x) := Φp(x)/∥Φp(x)∥1 on ∆◦
n. For p = m −1, bΦm−1 is
a strict global contraction on (∆◦
n, dH) with constant τH(A) = tanh(∆/4) < 1 independent
of m and n, ensuring a unique positive H-eigenpair (ρH(A), x∗
H) ∈R>0 × ∆◦
n. For m ≥3
and p = 1, whenever
∆(A) < ∆c(m) := 4 arctanh

1
m −1

= 2 ln
m
m −2,
(5)
the normalized Z-eigenvalue map bΦ1(x) = TA(x)/∥TA(x)∥1 is a strict global contraction on
(∆◦
n, dH) with constant (m −1) tanh(∆/4) < 1 and admits a unique positive Z-eigenvector
in ∆◦
n.
(c) Sharp supercritical pitchfork bifurcation across ∆c(m). For every m ≥3 and every
∆≥0, consider the family of strictly positive 2-dimensional tensors A(ε) ∈R2×···×2
>0
(ε > 0)
defined by
A(ε)
i,i2,...,im :=





e∆/2
if i2 = · · · = im = i,
1
if i2 = · · · = im = 3 −i,
ε
otherwise.
Then ∆(A(ε)) = ∆for every ε > 0. Whenever ∆> ∆c(m) and
0 < ε < ε0(∆, m) := (m −1)(e∆/2 −1) −(e∆/2 + 1)
2m−1 −2
,
A(ε) admits at least three distinct positive Z-eigenvectors in ∆◦
2: the symmetric ray (1
2, 1
2)
and a conjugate pair x+(ε), x−(ε) with x−(ε)1 = x+(ε)2. As ε →0+, the bifurcated
separation dH(x+(ε), x−(ε)) converges to the unique positive root R∗(∆, m) > 0 of the
exact nonlinear Birkhoff fixed-point equation
R∗= 4 arctanh

tanh
∆
4

tanh
(m −1)R∗
4

,
(6)
whereas for 0 ≤∆≤∆c(m) the unique positive Z-eigenvector of A(ε) (and of the limit
A(0)) is (1
2, 1
2) (R∗= 0).
4


Proof. (a) Observe that TA(x) = A(1)x⊗(m−1), where x⊗(m−1) ∈Rnm−1
>0
denotes the (m −1)-fold
Kronecker power with entries Qm
k=2 xik. Directly from the definition of dH,
dH(x⊗(m−1), y⊗(m−1)) =
max
α∈[n]m−1
m
X
k=2
ln xαk
yαk
−
min
β∈[n]m−1
m
X
k=2
ln xβk
yβk
= (m −1)dH(x, y),
since the maximum (resp. minimum) is attained when every coordinate αk equals an index
maximizing (resp. minimizing) ln(xj/yj). Applying Lemma 2.1 to M = A(1) with u = x⊗(m−1)
and v = y⊗(m−1) and using dH(z[1/p], w[1/p]) = 1
pdH(z, w) yields (4).
(b) Setting p = m −1 cancels (m −1) in (4), giving dH(Φm−1(x), Φm−1(y)) ≤τH(A)dH(x, y)
with τH(A) = tanh(∆/4) < 1. Because TA is homogeneous of degree m−1, Φm−1 is homogeneous
of degree 1 and induces a strict contraction bΦm−1(x) := Φm−1(x)/∥Φm−1(x)∥1 on the complete
metric space (∆◦
n, dH). By the Banach fixed-point theorem, bΦm−1 has a unique fixed point x∗
H ∈
∆◦
n, satisfying TA(x∗
H) = ρH(A)(x∗
H)[m−1] with ρH(A) := ∥Φm−1(x∗
H)∥m−1
1
> 0. Setting p = 1
gives Lipschitz constant (m−1) tanh(∆/4), which is strictly less than 1 iff ∆< 4 arctanh(
1
m−1) =
2 ln
m
m−2 = ∆c(m) (via 2 arctanh(u) = ln 1+u
1−u); in that regime bΦ1(x) := TA(x)/∥TA(x)∥1 is a
strict contraction on (∆◦
n, dH) with a unique fixed point.
(c) For A(ε), the log-ratios ln(A(ε)
1,α/A(ε)
2,α) take values +∆/2 at α = (1, . . . , 1), −∆/2 at
α = (2, . . . , 2), and ln(ε/ε) = 0 ∈[−∆/2, ∆/2] at every mixed multi-index α. Thus ∆(A(ε)) =
∆/2 −(−∆/2) = ∆for every ε > 0. Parameterize x ∈∆◦
2 by t := ln(x1/x2) ∈R and define
fε(t) := ln
(TA(ε)(x))1/(TA(ε)(x))2

. Setting S(t) := (et + 1)m−1 −e(m−1)t −1 > 0, we have
fε(t) = ln e∆/2e(m−1)t + 1 + εS(t)
e(m−1)t + e∆/2 + εS(t) .
Since S(−t) = e−(m−1)tS(t), fε is odd (fε(−t) = −fε(t)), so t = 0 (i.e., x = ( 1
2, 1
2)) is always
a fixed point. Differentiating at t = 0 (where S(0) = 2m−1 −2 and the identical εS′(0) terms
cancel in numerator and denominator) gives
f′
ε(0) =
(m −1)(e∆/2 −1)
e∆/2 + 1 + ε(2m−1 −2).
When ∆> ∆c(m), (m −1) tanh(∆/4) > 1 implies (m −1)(e∆/2 −1) > e∆/2 + 1, so ε0(∆, m) > 0
and f′
ε(0) > 1 for every 0 < ε < ε0(∆, m). On the other hand, as t →+∞, S(t)/e(m−1)t →0, so
fε(t) →∆/2 < +∞. By the Intermediate Value Theorem there exists t∗
ε > 0 with fε(t∗
ε) = t∗
ε,
yielding conjugate positive Z-eigenvectors x+(ε) (log-ratio +t∗
ε) and x−(ε) (log-ratio −t∗
ε) with
dH(x+(ε), x−(ε)) = 2t∗
ε.
At ε = 0, the exact hyperbolic identity
f0(t) = ln e∆/4e(m−1)t/2 + e−∆/4e−(m−1)t/2
e−∆/4e(m−1)t/2 + e∆/4e−(m−1)t/2 = 2 arctanh

tanh
∆
4

tanh
(m −1)t
2

holds for all ∆≥0. If ∆= 0, then fε(t) = f0(t) ≡0, so t = 0 is trivially the unique fixed point.
Assume now ∆> 0, so τ := tanh(∆/4) ∈(0, 1). Setting u := m−1
2 t, the derivative
f′
0(t) = (m −1)τ sech2 u
1 −τ 2 tanh2 u
=
(m −1)τ
1 + (1 −τ 2) sinh2 u
is strictly positive and strictly decreasing on (0, ∞), so f0 is strictly increasing and strictly concave
on (0, ∞). Hence for 0 < ∆≤∆c(m) (where f′
0(0) = (m −1)τ ≤1), fε(t) < f0(t) < f′
0(0)t ≤t
for all t > 0 and ε > 0 (and f0(t) < t at ε = 0), leaving t = 0 as the unique fixed point. For
∆> ∆c(m), strict concavity of f0 gives a unique positive root t∗
0 > 0 of f0(t) = t with f′
0(t∗
0) < 1,
5


so R∗= 2t∗
0 is the unique positive root of (6). Because the denominator e(m−1)t + e∆/2 + εS(t)
is uniformly bounded below by 1 + e∆/2 > 2 on [0, ∞), fε →f0 in C1([0, t∗
0]) as ε →0+.
Since f′
0(0) > 1, there exist δ ∈(0, t∗
0) and ε1 > 0 such that f′
ε(t) > 1 for all t ∈[0, δ] and
0 < ε < ε1, whence fε(t) > t on (0, δ], excluding any positive fixed points in (0, δ]. Combined
with fε(t) ≤f0(t) < t for all t > t∗
0 and uniform convergence fε →f0 on [δ, t∗
0], every positive
fixed point t∗
ε satisfies t∗
ε →t∗
0 as ε →0+.
Remark 2.3 (Sharpness across all orders m ≥3). Theorem 2.2(c) shows that the threshold
∆c(m) = 2 ln
m
m−2 decays strictly as m grows: ∆c(3) = 2 ln 3 ≈2.1972, ∆c(4) = 2 ln 2 ≈1.3863,
∆c(5) = 2 ln(5/3) ≈1.0217, and ∆c(m) ∼4/m as m →∞. Consequently, high-order positive
tensors lose Z-eigenvector uniqueness at arbitrarily small projective heterogeneity, whereas
H-eigenvectors remain globally unique and uniformly contractive with rate tanh(∆/4) at every
order m.
3
Collatz–Wielandt Log-Width Contraction and Multiplicative
Perturbation Stability
For any A ∈Rn×···×n
>0
(m ≥2, n ≥2) and x ∈Rn
>0, define the Collatz–Wielandt lower and upper
spectral quotients
mA(x) := min
i∈[n]
(TA(x))i
xm−1
i
,
MA(x) := max
i∈[n]
(TA(x))i
xm−1
i
,
omitting the subscript A when clear from context.
Theorem 3.1 (Collatz–Wielandt Contraction, Banach Certificate, and Perturbation Stability).
Let A ∈Rn×···×n
>0
(m ≥2, n ≥2) with unique positive H-eigenpair (ρH(A), x∗
H) and contraction
constant τH(A) = tanh(∆(A)/4).
(a) Exact one-step Collatz–Wielandt log-width contraction.
For every x ∈Rn
>0,
m(x) ≤ρH(A) ≤M(x), and one NQZ step x1 := Φm−1(x) satisfies
ln M(x1)
m(x1) ≤4 arctanh

τH(A) tanh
1
4 ln M(x)
m(x)

≤τH(A) ln M(x)
m(x) .
(7)
(b) A posteriori Hilbert certificate. For every x ∈Rn
>0,
dH(x, x∗
H) ≤dH(x, Φm−1(x))
1 −τH(A)
=
ln(M(x)/m(x))
(m −1)(1 −τH(A)).
(8)
(c) Multiplicative perturbation stability. For any E ∈Rn×···×n and B := A ◦eE with
unique positive H-eigenpair (ρH(B), x∗
B),
min E ≤ln ρH(B)
ρH(A) ≤max E,


ln ρH(B)
ρH(A)


 ≤∥E∥∞,
(9)
dH(x∗
B, x∗
H) ≤
osc(E)
(m −1)
1 −min{τH(A), τH(B)}
.
(10)
Proof. (a) Let c := minj(xj/(x∗
H)j) = xi0/(x∗
H)i0 > 0. Then x ≥cx∗
H entrywise with equality at
i0. By entrywise positivity and degree-(m −1) homogeneity of TA,
(TA(x))i0 ≥cm−1(TA(x∗
H))i0 = cm−1ρH(A)(x∗
H)m−1
i0
= ρH(A)xm−1
i0
,
6


so M(x) ≥(TA(x))i0/xm−1
i0
≥ρH(A). A symmetric argument at i1 ∈arg maxj(xj/(x∗
H)j) gives
m(x) ≤ρH(A). Next, observe the exact identity
ln M(x)
m(x) = max
i
ln (TA(x))i
xm−1
i
−min
j
ln (TA(x))j
xm−1
j
= (m −1)dH(Φm−1(x), x).
(11)
Evaluating (11) at x1 = Φm−1(x) and applying Theorem 2.2(a) with p = m −1 to the pair
(x1, x) yields
ln M(x1)
m(x1) = (m −1)dH(Φm−1(x1), Φm−1(x)) ≤4 arctanh

τH(A) tanh
(m −1)dH(x1, x)
4

,
which substitutes (11) to establish (7).
(b) Since Φm−1(x∗
H) lies on the same ray as x∗
H, the triangle inequality and Theorem 2.2(b)
give
dH(x, x∗
H) ≤dH(x, Φm−1(x)) + dH(Φm−1(x), Φm−1(x∗
H)) ≤dH(x, Φm−1(x)) + τH(A)dH(x, x∗
H).
Rearranging and substituting (11) proves (8).
(c) Set emin := min E and emax := max E. For every x ∈Rn
>0 and i ∈[n], eemin(TA(x))i ≤
(TB(x))i ≤eemax(TA(x))i. Evaluating at x = x∗
H gives
eeminρH(A) ≤mB(x∗
H) ≤ρH(B) ≤MB(x∗
H) ≤eemaxρH(A),
proving (9). Taking (m −1)-th roots yields ln
ΦB,m−1(x)i/ΦA,m−1(x)i

∈[ emin
m−1, emax
m−1] for all
i ∈[n], hence dH(ΦB,m−1(x), ΦA,m−1(x)) ≤osc(E)
m−1 for every x ∈Rn
>0. Evaluating at x = x∗
B (a
fixed ray of ΦB,m−1) and applying the triangle inequality gives
dH(x∗
B, x∗
H) ≤dH
ΦB,m−1(x∗
B), ΦA,m−1(x∗
B)

+ dH
ΦA,m−1(x∗
B), ΦA,m−1(x∗
H)

≤osc(E)
m −1 + τH(A)dH(x∗
B, x∗
H),
so dH(x∗
B, x∗
H) ≤
osc(E)
(m−1)(1−τH(A)). Reversing the roles of A and B (with −E, which has identical
oscillation osc(E)) yields (10).
4
Variational H-Radius and Global m-th-Root Tensor Sinkhorn
Descent
We now restrict to symmetric positive tensors A ∈Rn×···×n
>0
(Aiπ(1),...,iπ(m) = Ai1,...,im for ev-
ery permutation π ∈Sm). Define the homogeneous multilinear form Axm := ⟨x, TA(x)⟩=
Pn
i1,...,im=1 Ai1...imxi1 · · · xim. For a positive scaling vector d = eu ∈Rn
>0 (u ∈Rn), let B(d) be
the symmetrically scaled tensor
B(d)i1,...,im := di1 · · · dimAi1,...,im,
whose 1-marginal vector (identical in every mode by symmetry) is mi(d) := di(TA(d))i =
Pn
i2,...,im=1 B(d)i,i2,...,im. Given a target marginal r ∈Rn
>0, define the convex scaling potential
Fr(u) := 1
mA(eu)m −⟨r, u⟩,
u ∈Rn,
(12)
and the parallel m-th-root tensor Sinkhorn map
g(u) := u + 1
m ln
r
m(eu),
i.e., dk+1 = dk ◦

r
m(dk)
[1/m]
.
(13)
7


Theorem 4.1 (Variational H-Radius and Global Tensor Sinkhorn Lyapunov Descent). Let
A ∈Rn×···×n
>0
(m ≥2, n ≥2) be symmetric with strictly positive entries.
(a) Variational H-spectral radius. The unique positive H-eigenvalue satisfies
ρH(A) =
max
x∈Rn, ∥x∥m=1 Axm =
max
x∈Rn
>0, ∥x∥m=1 Axm,
(14)
uniquely attained on Rn
≥0 ∩{∥x∥m = 1} at x∗
H/∥x∗
H∥m.
(b) Unique diagonal scaling and exact global KL descent. For every r ∈Rn
>0, Fr is
strictly convex and coercive on Rn, admitting a unique global minimizer u∗∈Rn that is
the unique solution of the symmetric tensor scaling equation m(eu∗) = r. Moreover, from
every u ∈Rn, one step u+ := g(u) of (13) satisfies
Fr(u+) −Fr(u) ≤−1
mDgen
KL
r ∥m(eu)

≤0,
(15)
with equality if and only if u = u∗. Consequently, for every initialization u0 ∈Rn, the
iterates uk+1 = g(uk) converge globally to u∗and satisfy the sublinear marginal guarantee
min0≤t<K Dgen
KL(r∥m(eut)) ≤m(Fr(u0)−Fr(u∗))
K
for all K ≥1.
Proof. (a) Because A > 0, |Axm| ≤A|x|m for all x ∈Rn, so the maximum over the compact unit
ℓm sphere is attained on Rn
≥0 ∩{∥x∥m = 1}. Let x ∈Rn
≥0 with ∥x∥m = 1 be any maximizer, and
suppose for contradiction that xi = 0 for some i ∈[n]. For ε > 0, set y(ε) := (x+εei)/∥x+εei∥m.
Since ∥x + εei∥m
m = 1 + εm, symmetry of A gives
Ay(ε)m = Axm + mε(TA(x))i + O(ε2)
1 + εm
= Axm + mε(TA(x))i + O(ε2).
Because A > 0 and x ∈Rn
≥0 \ {0}, we have (TA(x))i > 0, so Ay(ε)m > Axm for sufficiently
small ε > 0 (even for m = 2, where O(ε2) is strictly dominated by +2ε(TA(x))i), contradicting
maximality.
Hence every nonnegative maximizer lies in Rn
>0.
By the Lagrange multiplier
condition on ∇(Axm) = mTA(x) and ∇(∥x∥m
m) = mx[m−1], any interior maximizer satisfies
TA(x) = λx[m−1] with λ > 0. By uniqueness of the positive H-eigenpair (Theorem 2.2(b)),
x = x∗
H/∥x∗
H∥m and Axm = ⟨x, TA(x)⟩= ρH(A)∥x∥m
m = ρH(A).
(b) Direct differentiation using symmetry of A gives ∇iFr(u) = mi(eu) −ri and, for every
v ∈Rn,
v⊤∇2Fr(u)v = 1
m
n
X
i1,...,im=1
B(eu)i1...im
 m
X
k=1
vik
!2
≥m
n
X
i=1
Ai...iemuiv2
i > 0
(v ̸= 0),
(16)
establishing strict convexity of Fr. Setting amin := min Ai1...im > 0, we have
Fr(u) ≥
n
X
i=1
amin
m emui −riui

.
Each scalar summand hi(t) := amin
m emt −rit is bounded below on R and satisfies hi(t) →+∞
as |t| →∞, so Fr(u) →+∞as ∥u∥∞→∞. Thus Fr has a unique global minimizer u∗∈Rn,
characterized by ∇Fr(u∗) = 0, i.e., m(eu∗) = r.
Now let u ∈Rn, B := B(eu), and δi := u+
i −ui = 1
m ln
ri
mi(eu). By convexity of the exponential
function (AM–GM), for every multi-index (i1, . . . , im) ∈[n]m,
exp(δi1 + · · · + δim) = exp
 
1
m
m
X
k=1
(mδik)
!
≤1
m
m
X
k=1
emδik = 1
m
m
X
k=1
rik
mik(eu).
8


Multiplying by 1
mBi1...im, summing over [n]m, and using mode symmetry P
i−k Bi1...im = mik(eu)
for every mode k ∈[m] yields
1
mA(eu+)m = 1
m
n
X
i1,...,im=1
Bi1...imeδi1+···+δim ≤1
m2
m
X
k=1
n
X
i=1
mi(eu)
ri
mi(eu) = 1
m
n
X
i=1
ri.
Since
1
mA(eu)m = 1
m
Pn
i=1 mi(eu), we obtain
Fr(u+) −Fr(u) = 1
mA(eu+)m −1
m
n
X
i=1
mi(eu) −1
m
n
X
i=1
ri ln
ri
mi(eu)
≤−1
m
n
X
i=1

ri ln
ri
mi(eu) −ri + mi(eu)

= −1
mDgen
KL(r∥m(eu)).
Equality in (15) forces Dgen
KL (r∥m(eu)) = 0, hence m(eu) = r, i.e., u = u∗. Telescoping (15) along
uk+1 = g(uk) gives
K−1
X
t=0
Dgen
KL (r∥m(eut)) ≤m
Fr(u0) −Fr(uK)

≤m
Fr(u0) −Fr(u∗)

,
proving the O(1/K) marginal rate and Dgen
KL (r∥m(euk)) →0, so m(euk) →r. Because Fr(uk) ≤
Fr(u0) stays inside a compact sublevel set (by coercivity) and u∗is the unique solution of
m(eu) = r, every limit point of {uk} equals u∗, proving global convergence uk →u∗.
5
Hypergraph 2-Marginal Eigenvalue Floor and Exact Local
Sinkhorn Rate
To determine the exact asymptotic convergence rate of parallel m-th-root tensor Sinkhorn
scaling, we introduce the symmetric 2-marginal contraction of a symmetric nonnegative tensor
B ∈Rn×···×n
≥0
(m ≥2, n ≥2) with strictly positive 1-marginals ri := Pn
i2,...,im=1 Bi,i2,...,im > 0:
M(B)ij :=
n
X
i3,...,im=1
Bi,j,i3,...,im
(m ≥3),
M(B) := B
(m = 2),
and the normalized symmetric 2-marginal operator
P(B) := D−1/2
r
M(B)D−1/2
r
,
Dr := diag(r1, . . . , rn).
(17)
We also define the minimum normalized diagonal mass δdiag(B) := mini∈[n]
Bi,...,i
ri
∈[0, 1].
Theorem 5.1 (Hypergraph 2-Marginal Spectral Floor and Exact Local Sinkhorn Rate). Let
m ≥2 and n ≥2.
(a) Universal 2-marginal spectral floor. For every symmetric nonnegative tensor B ∈
Rn×···×n
≥0
with strictly positive 1-marginals r ∈Rn
>0, the real symmetric matrix P(B) has
top eigenvalue λ1(P(B)) = 1 (with eigenvector √r) and satisfies
λmin(P(B)) ≥−
1
m −1 +
m
m −1δdiag(B) ≥−
1
m −1.
(18)
For every n ≥m, the floor −
1
m−1 is sharp and is attained with multiplicity at least m−1 by
any symmetric complete m-partite hypergraph tensor (with ri > 0) whose support consists
solely of multi-indices hitting each block of a partition [n] = V1 ⊔· · · ⊔Vm into m nonempty
blocks once.
9


(b) Exact local Sinkhorn Jacobian spectrum and contraction rate. Let A ∈Rn×···×n
>0
be
symmetric with strictly positive entries, r ∈Rn
>0, and u∗be the unique Sinkhorn minimizer
of Theorem 4.1(b), with scaled tensor B∗:= B(eu∗) and P∗:= P(B∗). Then the Jacobian
Dg(u∗) of the parallel m-th-root Sinkhorn map (13) satisfies the exact similarity identity
D1/2
r
Dg(u∗) D−1/2
r
= m −1
m
In −P∗

.
(19)
Consequently, every eigenvalue of Dg(u∗) is real and lies in [0, 1) (eliminating oscillatory
overshoot along all eigenmodes), the global scale mode 1n has eigenvalue 0, and the exact
asymptotic local contraction factor is
ρ
Dg(u∗)

= m −1
m
1 −λmin(P∗)

≤1 −δdiag(B∗) < 1.
(20)
Proof. (a) Since M(B) ≥0 satisfies (M(B)1n)i = Pn
j=1 M(B)ij = ri, the vector √r ∈Rn
>0
satisfies P(B)√r = √r. By the Perron–Frobenius theorem for nonnegative matrices, λ1(P(B)) =
ρ(P(B)) = 1. Next, let v ∈Rn be arbitrary and set w := D−1/2
r
v, so Pn
i=1 riw2
i = ∥v∥2
2.
Expanding the nonnegative sum of squares using symmetry of B gives
1
m
n
X
i1,...,im=1
Bi1...im
 m
X
k=1
wik
!2
= 1
m

m
n
X
i=1
riw2
i + m(m −1)
n
X
i,j=1
M(B)ijwiwj


= v⊤In + (m −1)P(B)

v.
(21)
On the other hand, retaining only the diagonal entries (i, . . . , i) in the left-hand side gives
v⊤In + (m −1)P(B)

v ≥1
m
n
X
i=1
Bi...i(mwi)2 = m
n
X
i=1
Bi...i
ri
v2
i ≥m δdiag(B) ∥v∥2
2.
Rearranging and dividing by (m −1)∥v∥2
2 (for v ̸= 0) establishes (18).
For sharpness when n ≥m, let [n] = V1 ⊔· · · ⊔Vm be any partition into m nonempty
blocks and let B be supported strictly on multi-indices (i1, . . . , im) that contain exactly one
index from each Vk (with ri > 0). Consider the (m −1)-dimensional subspace W := {w ∈
Rn : w|Vk ≡ck for all k ∈[m], Pm
k=1 ck = 0}. For every w ∈W and every (i1, . . . , im) ∈
supp(B), Pm
k=1 wik = Pm
k=1 ck = 0, so the left-hand side of (21) vanishes identically. Setting
v = D1/2
r
w yields an (m −1)-dimensional subspace on which v⊤(In + (m −1)P(B))v = 0; since
In + (m −1)P(B) ⪰0, this subspace lies in ker(In + (m −1)P(B)), proving that −
1
m−1 is an
eigenvalue of P(B) with multiplicity at least m −1.
(b) Comparing (16) with (21) at u = u∗(where B(eu∗) = B∗and m(eu∗) = r) yields the
exact Hessian identity
∇2Fr(u∗) = Dr + (m −1)M(B∗).
Differentiating gi(u) = ui + 1
m ln ri −1
m ln mi(eu) at u∗using ∂mi(eu)
∂uj


u∗= (∇2Fr(u∗))ij and
mi(eu∗) = ri gives
Dg(u∗) = In −1
mD−1
r
Dr + (m −1)M(B∗)

= m −1
m
In −D−1
r M(B∗)

.
Conjugating by D1/2
r
proves (19). Because A > 0, we have δdiag(B∗) > 0, so part (a) implies
−
1
m−1 +
m
m−1δdiag(B∗) ≤λmin(P∗) ≤λk(P∗) ≤λ1(P∗) = 1 for every k ∈[n]. Therefore every
eigenvalue µk := m−1
m (1 −λk(P∗)) of Dg(u∗) satisfies 0 ≤µk ≤1 −δdiag(B∗) < 1. In particular,
λ1(P∗) = 1 (eigenvector √r) maps to µ1 = 0 with eigenvector D−1/2
r
√r = 1n, and the spectral
radius is achieved at λmin(P∗), giving (20).
10


Remark 5.2 (Hypergraph obstruction to fast Sinkhorn scaling). Equation (20) reveals a sharp
geometric dichotomy: as a strictly positive symmetric tensor B∗approaches a complete m-partite
hypergraph (where δdiag(B∗) →0 and λmin(P∗) →−
1
m−1), the exact local contraction rate
ρ(Dg(u∗)) = m−1
m (1 −λmin(P∗)) approaches 1, demonstrating that near-m-partiteness is the
canonical spectral obstruction to rapid diagonal tensor scaling (generalizing near-bipartiteness
for m = 2, where λmin(P∗) →−1).
6
Computational Verification and Explicit Benchmarks
All four theorems were verified independently via a self-contained Python suite (tensor pf.py,
verify all.py, test tensor pf.py; four automated unit tests passing in 0.26 s) using deter-
ministic NumPy default rng streams across 235 randomized tensor instances plus structured
bifurcation and complete m-partite witnesses. Every benchmark specification is stated explicitly
below for direct reproduction.
 Theorem 2.2 suite (seed 202621, 100 tensors): For (m, n) ∈{(3, 3), (3, 5), (4, 3), (4, 4)},
25 positive tensors A = exp(Z) (Zi1...im
i.i.d.
∼N(0, 0.72)) and pairs x, y i.i.d.
∼exp(N(0, 0.82))
were tested at p ∈{1, m −1, m}. Both (4) and τH(A)dH(x, y) held with 0.0 violation
across all 300 map evaluations. For the pitchfork witness A(0) across m ∈{3, 4, 5} and
∆∈{0.7, 1.3, 1.8} ∆c(m) (initialized at (0.8, 0.2) for 4000 Z-power steps), the simulated
separation dH(x+, x−) matched the exact root R∗(∆, m) of (6) to maximum error 1.78 ×
10−15 (Figure 1(a)).
 Theorem 3.1 suite (seed 202622, 75 tensors): For (m, n) ∈{(3, 3), (3, 4), (4, 3)}
(25 tensors each, Z ∼N(0, 0.62), x0 = exp(N(0, 0.92)), multiplicative perturbation
E ∼N(0, 0.152)), the Collatz–Wielandt bracket m(x0) ≤ρH ≤M(x0), one-step log-
width contraction (7), Banach certificate (8), and both perturbation inequalities (9)–(10)
held with 0.0 violation across all 75 checks. Figure 1(b) illustrates (7) on a standalone
4 × 4 × 4 tensor (A = exp(N(0, 0.62)), fresh seed 202622, τH ≈0.797) initialized at
x0 = (0.05, 0.15, 0.25, 0.55).
 Theorems 4.1–5.1 suite (seed 202623, 60 symmetric tensors): Looping in order
over (m, n) ∈{(3, 3), (3, 5), (4, 3), (4, 4)}, 15 symmetric positive tensors per pair were
generated by symmetrizing exp(N(0, 0.82)), paired with target marginals ri ∝Unif(0.3, 1.7)
normalized to P
i ri = 1 and u0 ∼N(0, 0.62) (10 Sinkhorn steps checked per instance).
Across all 60 tensors: the variational H-radius identity (14) held to maximum error
7.11 × 10−14; the global generalized-KL descent law (15) and spectral floor (18) exhibited
0.0 violation; central-difference Jacobians (ε = 10−6) of g at u∗matched m−1
m (1−λmin(P∗))
to maximum error 1.79 × 10−10; and complete m-partite hypergraphs (m ∈{3, 4}, n = m)
attained λmin(P) = −
1
m−1 to 2.22 × 10−16.
7
Discussion and Open Directions
The four theorems established above show that two elementary invariants—the mode-1 unfolding
projective diameter ∆(A) and the normalized symmetric 2-marginal operator P(B)—govern
both nonlinear Perron–Frobenius dynamics and symmetric tensor balancing with exact, sharp
constants. Three natural extensions remain open:
1. Symmetric Z-bifurcation thresholds: Theorem 2.2(c) proves sharpness of ∆c(m) =
2 ln
m
m−2 on general (non-symmetric) strictly positive tensors A(ε). Determining whether
the exact critical diameter among symmetric positive tensors equals ∆c(m) or admits a
strictly larger symmetric threshold remains open.
11


Table 1: Exact quantitative verification on trial 0 of each (m, n) block in the symmetric benchmark
suite (seed 202623, Section 6) and on the Z-eigenvalue pitchfork family (Theorem 2.2(c)).
Every Sinkhorn local rate ρ(Dg(u∗)) = m−1
m (1 −λmin(P∗)) matches central-difference Jacobian
eigenvalues to ≤1.79 × 10−10.
Benchmark
∆(A)
τH(A)
ρH(A)
λmin(P∗)
Floor −
1
m−1
ρ(Dg(u∗))
It.
Sym m3 n3
2.2838
0.5161
10.6446
−0.1488
−0.5000
0.7659
103
Sym m3 n5
4.2122
0.7830
34.8293
−0.0355
−0.5000
0.6903
76
Sym m4 n3
2.0249
0.4670
31.3936
−0.0374
−0.3333
0.7781
108
Sym m4 n4
4.2163
0.7834
88.9663
−0.0204
−0.3333
0.7653
105
Exact Z-Eigenvalue Pitchfork Witnesses (∆c(m) = 2 ln
m
m−2):
m = 3 (∆c = 2.1972)
∆/∆c ∈{0.7, 1.3, 1.8} ⇒R∗∈{0.0000, 2.0707, 3.6033} (err 1.78 × 10−15)
m = 4 (∆c = 1.3863)
∆/∆c ∈{0.7, 1.3, 1.8} ⇒R∗∈{0.0000, 1.3349, 2.3052} (err 1.33 × 10−15)
m = 5 (∆c = 1.0217)
∆/∆c ∈{0.7, 1.3, 1.8} ⇒R∗∈{0.0000, 0.9905, 1.7062} (err 1.33 × 10−15)
0
1
2
3
4
5
Projective diameter Δ()
0
1
2
3
4
5
Bifurcated Z-eigenvector separation dH(x + , x −)
(a) Sharp Z-Eigenvalue Pitchfork at Δc(m) = 2ln
m
m −2
Order m = 3 (Δc = 2.197)
Order m = 4 (Δc = 1.386)
Order m = 5 (Δc = 1.022)
0.0
2.5
5.0
7.5
10.0
12.5
15.0
17.5
Power iteration step k
10−15
10−13
10−11
10−9
10−7
10−5
10−3
10−1
101
Relative spectral-radius log-bracket
(b) Geometric Collatz–Wielandt Bracket Contraction (m = 3, n = 4)
Collatz–Wielandt log-width ln(M(xk)/m(xk))
Theorem 3.1 envelope tanh(Δ/4)k (τH = 0.797)
Figure 1: (a) Sharp supercritical Z-eigenvalue pitchfork bifurcation across ∆c(m) = 2 ln
m
m−2
for m ∈{3, 4, 5}: solid/dashed curves show the exact root R∗(∆, m) of (6), while markers show
simulated Z-power iteration separations. (b) Geometric contraction of the Collatz–Wielandt
spectral log-bracket ln(M(xk)/m(xk)) under NQZ iteration Φ2 for a 4 × 4 × 4 tensor (seed
202622) bounded by the Theorem 3.1(a) envelope ln(M(x0)/m(x0)) tanh(∆/4)k.
2. Non-symmetric rectangular tensor scaling: Extending the global generalized-KL
descent law (15) and exact spectral floor (18) to multi-marginal scaling of rectangular m-
mode tensors Bi1...im = d(1)
i1 · · · d(m)
im Ai1...im leads to an m-partite block-2-marginal operator
whose sharp negative eigenvalue floor is an inviting target.
3. Sparse nonnegative hypergraphs: Characterizing quantitative convergence rates of
parallel m-th-root Sinkhorn scaling when δdiag(B∗) = 0 (zero diagonal hyperedges, as
in simple m-uniform hypergraphs) via Cheeger-type hypergraph conductance bounds on
1 + (m −1)λmin(P∗) is left for future investigation.
Reproducibility and Data Availability
All analytical verifications, unit tests, and figure generation scripts are openly archived under
the MIT license (version v1.0.1) at:
https://github.com/lluiseriksson/tensor-perron-frobenius-scaling.
12


0
10
20
30
40
Parallel m-th-root Sinkhorn iteration k
10−14
10−12
10−10
10−8
10−6
10−4
10−2
100
102
Potential suboptimality Fr(uk) −Fr(u * )
(a) Monotone m-th-Root Tensor Sinkhorn Convergence
m = 3, n = 5 (Fr(uk) −F *
r , ρloc = 0.702)
Local quadratic rate ρ2k
loc (m = 3)
m = 4, n = 4 (Fr(uk) −F *
r , ρloc = 0.771)
Local quadratic rate ρ2k
loc (m = 4)
2
3
4
5
Tensor order m
−1.0
−0.8
−0.6
−0.4
−0.2
0.0
Minimum 2-marginal eigenvalue λmin(P())
(b) Hypergraph 2-Marginal Spectral Floor (Theorem 5.1)
Random symmetric positive tensors
Sharp universal floor −1/(m −1) (complete m-partite)
Figure 2: (a) Monotone suboptimality Fr(uk)−Fr(u∗) under parallel m-th-root Sinkhorn scaling
on standalone draws ((m, n) = (3, 5) then (4, 4), fresh seed 202623, u0 = 0) vs. the asymptotic
linear decay ρ(Dg(u∗))2k of the locally quadratic potential suboptimality (Theorem 5.1(b)). (b)
Minimum 2-marginal eigenvalues λmin(P(B)) across 100 random symmetric positive tensors (25
per m ∈{2, 3, 4, 5}, seed 202624, n = max(4, m + 1)) strictly above the sharp m-partite floor
−1/(m −1) (Theorem 5.1(a)).
References
[1] G. Birkhoff, “Extensions of Jentzsch’s theorem,” Transactions of the American Mathematical
Society, vol. 85, no. 1, pp. 219–227, 1957.
[2] P. J. Bushell, “Hilbert’s metric and positive contraction mappings in a Banach space,”
Archive for Rational Mechanics and Analysis, vol. 52, no. 4, pp. 330–338, 1973.
[3] L. Qi, “Eigenvalues of a real supersymmetric tensor,” Journal of Symbolic Computation,
vol. 40, no. 6, pp. 1302–1324, 2005.
[4] L.-H. Lim, “Singular values and eigenvalues of tensors: a variational approach,” in Proceed-
ings of the 1st IEEE International Workshop on Computational Advances in Multi-Sensor
Adaptive Processing (CAMSAP), 2005, pp. 129–132.
[5] K. C. Chang, K. Pearson, and T. Zhang, “Perron–Frobenius theorem for nonnegative
tensors,” Communications in Mathematical Sciences, vol. 6, no. 2, pp. 507–520, 2008.
[6] M. Ng, L. Qi, and G. Zhou, “Finding the largest eigenvalue of a nonnegative tensor,” SIAM
Journal on Matrix Analysis and Applications, vol. 31, no. 3, pp. 1090–1099, 2009.
[7] B. Lemmens and R. Nussbaum, Nonlinear Perron–Frobenius Theory, Cambridge Tracts in
Mathematics, vol. 189. Cambridge University Press, 2012.
[8] A. Gautier, F. Tudisco, and M. Hein, “The Perron–Frobenius theorem for multihomogeneous
mappings,” SIAM Journal on Matrix Analysis and Applications, vol. 40, no. 3, pp. 1179–1205,
2019.
[9] J. Franklin and J. Lorenz, “On the scaling of multidimensional matrices,” Linear Algebra
and its Applications, vol. 114/115, pp. 717–735, 1989.
[10] R. Sinkhorn, “A relationship between arbitrary positive matrices and doubly stochastic
matrices,” The Annals of Mathematical Statistics, vol. 35, no. 2, pp. 876–879, 1964.
13
