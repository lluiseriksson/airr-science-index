# Multi-Block Capacity Reduction, Quantitative van der Waerden Stability, Non-Commutative Variance-Deficit Conservation, and Sharp Boundaries for Normalized Covariance Inequalities

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5P2KW45T778HQAJN/](https://airr.science/papers/ARR-2026-5P2KW45T778HQAJN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5P2KW45T778HQAJN/ARR-2026-5P2KW45T778HQAJN-v1.pdf](https://airr.science/papers/ARR-2026-5P2KW45T778HQAJN/ARR-2026-5P2KW45T778HQAJN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5P2KW45T778HQAJN` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Linear Algebra, Probability Theory, Quantum Information
- **Keywords:** van der Waerden stability, permanent, mixed discriminant, real-stable polynomials, Gurvits capacity, Cheeger conductance, conditional Bernoulli, normalized covariance bound, Bezoutian, determinantal point processes
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265p2kw45t778hqajn.v1](https://n2t.net/ark:/77985/a1arr20265p2kw45t778hqajn.v1)

## How to Cite

> Lluis Eriksson (2026). Multi-Block Capacity Reduction, Quantitative van der Waerden Stability, Non-Commutative Variance-Deficit Conservation, and Sharp Boundaries for Normalized Covariance Inequalities. AIRR.SCIENCE, ARR-2026-5P2KW45T778HQAJN (v1). https://airr.science/papers/ARR-2026-5P2KW45T778HQAJN/

```bibtex
@article{arr_2026_5p2kw45t778hqajn,
  author  = {Lluis Eriksson},
  title   = {{Multi-Block Capacity Reduction, Quantitative van der Waerden Stability, Non-Commutative Variance-Deficit Conservation, and Sharp Boundaries for Normalized Covariance Inequalities}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5P2KW45T778HQAJN (v1)},
  url     = {https://airr.science/papers/ARR-2026-5P2KW45T778HQAJN/},
}
```

## Abstract

We establish four unconditional all-dimension theorems connecting real-stable capacity reduction, quantitative van der Waerden stability on the Birkhoff polytope B_n and its quantum analogue Q_n(C), and the spectral geometry of normalized covariance matrices for fixed-sum distributions. First, we prove a Multi-Block Partition Capacity Reduction on B_n: for every n >= 2, A in B_n, and partition [n] = S_1 u... u S_m with |S_t| = r_t, the multi-block polynomial P_{S_1,...,S_m}(x) is not jointly real-stable across blocks (certified by an exact rational witness in B_4), yet satisfies a Blockwise Real-Stability Peeling Lemma yielding per(A)/(n!/n^n) >= max Psi_{n;(r_1,...,r_m)}(B)/Psi(B_unif), shown via Sinkhorn duality and the uniform local CLT to be asymptotically tight on every strictly positive k-block blowup with limit det_{V_0}(I_k - B^T B)^{-1/2}. Second, combining the m=2 reduction with a self-contained eight-line proof of quantitative Schur-Ostrowski stability on Delta_{n,r} yields cut-deviation stability, a dimension-free Cheeger-conductance bound exp(((n-1)/(2n))(1 - 2h(A))_+^2) for symmetric A in B_n whose constant 1/2 is asymptotically sharp on 2-block blowups, and an O(1/log n) spectral-gap bound exp(((n-1)/(n(log(n-1)+2))) sigma_2(A)^2) via exact layer-cake Abel summation and an elementary integral Cauchy-Schwarz proof of ||delta_n||_2^2 <= (1/2)log(n-1) + 1. Third, on Q_n(C), we prove an exact Variance-Deficit Conservation Law Phi(p_1) = Phi(p_0) when A_n = (1/n)I_n, a complete non-commutative proof of the quadratic dissipation law Phi(p_0) - Phi(p_1) = (n/(n-1))^2 ||E_n||_F^2 eps^2 + O(eps^3) (via z* = O(eps^2)), an exact Scalar-Covariance Identity, and a conditional martingale reduction to dimension-free Frobenius stability on Q_n(C). Fourth, building beyond the recent proof of the hypersimplex normalized covariance bound by Cesari and Colomboni (arXiv:2607.13990), we establish an exact hyperbolic divided-difference kernel, a six-line Sherman-Morrison proof of strict Bezoutian Schur-at-0 positivity H^(2) > 0 for all d >= 3 and an exact rank-2 factorization of H^(3), an exact Bregman-KL-Hoeffding identity unifying global convexity of log Psi_{d,r} (resolving Conjecture 3.1 of ARR-2026-1PNT6T3FZ49QC8WS), KL subadditivity, weighted Hoeffding, reverse Efron-Stein, and a Schoenberg Euclidean metric, a zero-limit lifting theorem to conditioned independent Poisson-Binomial, Poisson, and Gaussian vectors, and a sharp dimensional boundary separating unconditional d=3 universality from exact rational d=4 obstructions (PF_2 on {0,1,2} with 12695/12833, discrete uniform with 252/253, and an irreducible rank-2 projection DPP family K(t) with spectrum {0, 2/(t^2+1), 2t^2/(t^2+1), 2}) and strongly Rayleigh UST obstructions in d in {5, 6, 9, 10}. All symbolic identities and rational witnesses are verified in an AST-audited zero-float SymPy suite and 56 constructive Init-only Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice).

## Full Text

AIRR.SCIENCE · ARR-2026-5P2KW45T778HQAJN v1 [Mathematics] 13 Dec 2026

Multi-Block Capacity Reduction, Quantitative van der
Waerden Stability,
Non-Commutative Variance-Deficit Conservation, and
Sharp Boundaries
for Normalized Covariance Inequalities
Lluı́s Eriksson
December 9, 2026

Abstract
We establish four unconditional all-dimension theorems connecting real-stable capacity
reduction, quantitative van der Waerden stability on the Birkhoff polytope Bn and its quantum
analogue Qn (C), and the spectral geometry of normalized covariance matrices for fixed-sum
distributions.
First, we prove a Multi-Block Partition Capacity Reduction on Bn : for every n ≥ 2, every
doubly stochastic matrix A ∈ Bn , and every partition
= S1 ⊔ · P
· · ⊔ Sm with |St | = rt , the
Qn[n] P
m
rm
multi-block polynomial PS1 ,...,Sm (x) := [y1r1 · · · ym
] i=1 t=1 yt j∈St Aij xj is not jointly
real-stable across blocks (certified by an exact rational witness in B4 ), yet satisfies a Blockwise
Real-Stability Peeling Lemma yielding
Ψn;(r1 ,...,rm ) (B)
per(A)
≥
max
,
n
n!/n
S1 ⊔···⊔Sm =[n] Ψn;(r1 ,...,rm ) (Bunif )
P
∗(r1 ,...,rm )
where Bi,t =
∥ Cat(B))). Using
j∈St Aij and Ψn;(r1 ,...,rm ) (B) = exp(− KL(νB
Sinkhorn duality and the uniform multidimensional local central limit theorem, we prove
e ⊗ Jm this bound is asymptotically tight,
that on every strictly positive k-block blowup Am = B
e T B)
e −1/2 as m → ∞ (with strict finite-m inequality and vanishing
converging to detV0 (Ik − B
o(1) KL gap).
Second, combining the m = 2 reduction with a self-contained eight-line proof of quantitative
Schur–Ostrowski stability on ∆n,r yields three global all-n quantitative van der Waerden
inequalities that improve the O(1/n) dimensional scaling of prior capacity bounds: (a) a
n−1
cut-deviation bound exp( 2|S|(n−|S|)
∥(A − Jn )1S ∥22 ), (b) a dimension-free Cheeger-conductance
1
2
bound exp( n−1
2n (1 − 2h(A))+ ) for symmetric A ∈ Bn whose leading constant 2 is asymptotically
n−1
sharp on 2-block blowups, and (c) an O(1/ log n) spectral-gap bound exp( n(log(n−1)+2)
σ2 (A)2 )
via an exact layer-cake Abel summation and a three-line integral Cauchy–Schwarz proof of
∥δn ∥22 ≤ 12 log(n − 1) + 1 (exact at n = 2).
Third, in the non-commutative quantum Birkhoff polytope Qn (C), we prove an exact
Variance-Deficit Conservation Law Φ(p1 ) = Φ(p0 ) whenever An = n1 In , an exact nonn 2
commutative quadratic dissipation law Φ(p0 ) − Φ(p1 ) = ( n−1
) ∥En ∥2F ε2 + O(ε3 ) (proving that
2
the capacity minimizer shifts only at O(ε )), an exact Scalar-Covariance Identity governing
averaged Gurvits trace contraction, and a conditional martingale reduction to dimension-free
Frobenius stability on Qn (C).
Fourth, building beyond the recent proof of the hypersimplex normalized covariance bound
T
C ⪰ D − vvV by Cesari and Colomboni (arXiv:2607.13990, resolving a conjecture of Anari,
Haqi, and Ma, arXiv:2606.00996), we establish five all-dimension structural results: (i) an
ψ −ψ
θ −θ
exact hyperbolic divided-difference kernel (D−1/2 W D−1/2 )ij = sinh( i 2 j )/ sinh( i 2 j ); (ii)
a six-line Lorentz-boost proof of a strictly stronger Bezoutian Schur-at-0 positive definiteness
H (r) ≻ 0 for r ∈ {1, 2, d − 2, d − 1} and all d ≥ 3, together with a four-line proof of an

1


exact rank-2 factorization of H (3) ; (iii) an exact Bregman–KL–Hoeffding identity unifying
global convexity of log Ψd,r , KL subadditivity, global weighted Hoeffding inequalities, reverse
Efron–Stein, and Schoenberg Euclidean metrics; (iv) a zero-limit block-aggregation lifting
theorem extending λ2 (D−1/2 CD−1/2 ) ≥ 1 to all conditioned independent Poisson-Binomial
(including Bernoulli and Binomial), Poisson, and Gaussian vectors; and (v) a sharp dimensional
boundary proving that d = 3 is unconditionally universal for all pairwise negatively correlated
fixed-sum distributions via (λ2 − 1)(2 − λ2 ) = −2C12 C13 C23 /(D1 D2 D3 ), whereas d = 4 is
the exact minimal dimension for failure—certified by explicit exact rational witnesses for
PF2 on {0, 1, 2} (12695/12833), discrete uniform (252/253), and a one-parameter irreducible
2
rank-2 projection DPP family K(t) (t > 0) with exact spectrum {0, t22+1 , t22t+1 , 2} (failing
for all t > 1)—alongside strongly Rayleigh uniform spanning tree obstructions in dimensions
d ∈ {5, 6, 9, 10} (UST(K4 ) = 1, UST(K3,3 ) = 9/10, UST(K5 ) = 5/6, UST(K4 − e) = 8/15).
All symbolic identities and rational witnesses are verified in an AST-audited zero-float SymPy
suite and 56 constructive Init-only Lean 4.36.0 theorems (-DwarningAsError=true, zero
sorryAx, zero Classical.choice), summarized in Appendix A.

1

Introduction

The van der Waerden permanent inequality [7, 10] asserts that every n×n doubly stochastic matrix
A ∈ Bn satisfies per(A) ≥ n!/nn , with equality if and only if A = Jn := n1 11T . Gurvits’s hyperbolicpolynomial framework [11, 12] gave a short conceptual proof of both van der Waerden’s theorem
and Bapat’s mixed discriminant inequality [3] on the quantum BirkhoffP
polytope Qn (C) (tuples
(A1 , . . . , An ) of n × n positive semidefinite matrices with tr(Aj ) = 1 and nj=1 Aj = In ), reducing
Q
the permanent or mixed discriminant to the polynomial capacity Cap(p) := inf x>0 p(x)/ nj=1 xj
via single-variable differentiation steps.
Establishing quantitative stability of per(A)/(n!/nn ) away from Jn with optimal dimensional
dependence remains an active open problem. Single-step exterior-power operator-Jensen capacity
reduction [8] yields an explicit all-dimension stability bound per(A)/(n!/nn ) ≥ exp n−1
∥A−Jn ∥2F
2n2
(along with its non-commutative mixed discriminant analogue), but its prefactor degrades as
O(1/n) on low-rank perturbations such as 2-block blowups where ∥A − Jn ∥2F = Θ(1) while the
true excess log(per(A)/(n!/nn )) is Θ(1) independently of n.
(r)
A parallel line of research studies the spectral geometry of conditional Bernoulli measures νw
P
∗(r)
on the hypersimplex ∆d,r := {a ∈ [0, 1]d : di=1 ai = r}. Let C = Cov(νa ) denote the covariance
matrix of the maximum-entropy conditional Bernoulli distribution with marginals a ∈ int(∆d,r ),
P
let D = diag(ai (1 − ai )), v = D1, and V = di=1 ai (1 − ai ). Motivated by correlated rounding
on the hypersimplex, Anari, Haqi, and Ma [2] conjectured the sharp normalized covariance lower
bound

vv T
C ⪰ D−
⇐⇒
λ2 D−1/2 CD−1/2 ≥ 1,
(1)
V
where λ2 denotes the second smallest eigenvalue (the smallest eigenvalue is 0 with eigenvector D1/2 1). In [8], we observed independently that (1) is equivalent to global convexity of
∗(r)
log Ψd,r (a) := − KL(νa ∥ Bern(a)) on ∆d,r , proved it for r ∈ {1, d − 1}, and left the general
case as Conjecture 3.1. Very recently, Cesari and Colomboni [5] proved (1) for all d ≥ 2 and
1 ≤ r ≤ d − 1.
Overview of main contributions.
all-dimension advances:

This paper develops four interconnected, self-contained

1. Multi-Block Partition Capacity Reduction (Section 2). Grouping the columns of
A ∈ Bn into an arbitrary partition S1 ⊔ · · · ⊔ Sm = [n] of block sizes (r1 , . . . , rm ), we analyze
the multi-block polynomial PS1 ,...,Sm (x). Although PS1 ,...,Sm (x) is not jointly real-stable across
blocks even for n = 4, m = 2 (certified by an exact rational factorization in Remark 2.2), we
prove a Blockwise Real-Stability Peeling Lemma (Lemma 2.1): every sequential block slice xSt 7→
2


Qt−1 (xSt , xSt+1 , . . . , xSm ) equals a Borcea–Brändén differential/zero-specialization operator
applied to a product of nonnegative linear forms, and is therefore real-stable. Combining
blockwise Gurvits reduction with Gibbs’s variational principle yields Theorem 2.3(a)–(c), and a
Sinkhorn-duality argument proves exact asymptotic tightness on every strictly positive k-block
blowup (Theorem 2.3(d)).
2. Dimension-Free Cheeger and O(1/ log n) Spectral-Gap van der Waerden Stability
(Section 3). To make the paper completely self-contained, we first give an eight-line proof
of quantitative Schur–Ostrowski stability on ∆n,r (Lemma 3.1). Combining it with the
m = 2 case of Theorem 2.3 yields cut-deviation stability (Theorem 3.2(a)), a dimension-free
Cheeger-conductance bound for symmetric A ∈ Bn matching the exact leading constant 12
of 2-block blowups (Theorem 3.2(b)), and an O(1/ log n) spectral-gap bound in terms of
σ2 (A) via exact layer-cake Abel summation and a three-line integral Cauchy–Schwarz proof of
∥δn ∥22 ≤ 21 log(n − 1) + 1 (Theorem 3.2(c)).
3. Non-Commutative Variance-Deficit Conservation and Martingale Reduction (Section 4). On Qn (C), we introduce the variance deficit ∆(p) := (k − 1) − tr(H(p)) and
k
normalized invariant Φ(p) := k−1
∆(p) at the capacity minimizer of a degree-k homogeneous
real-stable polynomial. We prove an exact all-order conservation law Φ(p1 ) = Φ(p0 ) whenever
An = n1 In (Theorem 4.1(a)), a complete non-commutative proof of the quadratic dissipation
n 2
law Φ(p0 ) − Φ(p1 ) = ( n−1
) ∥En ∥2F ε2 + O(ε3 ) via z ∗ = O(ε2 ) (Theorem 4.1(b)), an exact ScalarCovariance Identity (Theorem 4.1(c)), and a conditional martingale reduction to dimension-free
Frobenius stability on Qn (C) (Theorem 4.1(d)).
4. Five Structural Results Beyond Cesari–Colomboni and Sharp Universality Boundaries (Section 5). Explicitly crediting [5] for (1) on the hypersimplex, Theorem 5.1 establishes:
(a) an exact hyperbolic divided-difference kernel for D−1/2 (D − C)D−1/2 ; (b) a six-line Lorentzboost proof of a strictly stronger Bezoutian Schur-at-0 positive definiteness H (r) ≻ 0 for
r ∈ {1, 2, d − 2, d − 1} and all d ≥ 3, together with a four-line proof of an exact rank-2
factorization for H (3) ; (c) an exact Bregman–KL–Hoeffding identity unifying seven global
consequences (resolving Conjecture 3.1 of [8]); (d) a zero-limit block-aggregation lifting theorem
extending (1) to every conditioned independent Poisson-Binomial (including Bernoulli and
Binomial), Poisson, and Gaussian vector; and (e) a sharp dimensional classification proving
unconditional universality at d = 3 for all pairwise negatively correlated fixed-sum distributions,
exact minimal-dimension d = 4 rational obstructions for PF2 on {0, 1, 2}, discrete uniform,
and an irreducible rank-2 projection DPP family K(t) driving λ2 → 0+ , alongside strongly
Rayleigh uniform spanning tree obstructions in dimensions d ∈ {5, 6, 9, 10}.

2

Multi-Block Partition Capacity Reduction on Bn

Let A ∈ Bn be an n × n doubly stochastic
into
Pmmatrix and let [n] = S1 ⊔ · · · ⊔ Sm be a partition n×m
nonempty blocks of sizes rt := |St | ≥ 1 ( t=1 rt = n). Define the block-sum matrix B ∈ [0, 1]
by
X
Bi,t :=
Aij
(i ∈ [n], t ∈ [m]),
j∈St

Pm

P
so that t=1 Bi,t = 1 for every i ∈ [n] and ni=1 Bi,t = rt for every t ∈ [m]. Let P = Pn;(r1 ,...,rm )
n!
denote the set of all ordered partitions I = (I1 , . . . , Im ) of [n] with |It | = rt , so |P| = r1 !···r
.
m!
Since the transportation polytope of 0-1 matrices with row sums 1 and column sums (r1 , . . . , rm )
is totally unimodular, its vertices correspond bijectively to P, and the set M1 (P; B) of probability
distributions ν on P satisfying the marginal constraints Pν [i ∈ It ] = Bi,t is nonempty and compact.
∗(r ,...,r )
Let νB 1 m := arg maxν∈M1 (P;B) H(ν) be the unique maximum-entropy distribution on P with

3


marginals B (where H(ν) = −

P

I∈P ν(I) log ν(I)), and define the multi-block partition functional


∗(r ,...,r )
Ψn;(r1 ,...,rm ) (B) := exp − KL νB 1 m ∥ Cat(B)
∗(r ,...,r ) 
νB 1 m +

= exp H

n X
m
X

(2)

!
Bi,t log Bi,t

,

i=1 t=1

Q Q
where Cat(B) is the product categorical measure Cat(B)(I) := m
t=1
i∈It Bi,t (with 0 log 0 = 0).
For m = 2 with S1 = S, |S| = r, and ai := Bi,1 , Ψn;(r,n−r) (B) coincides identically with the
∗(r)

conditional Bernoulli functional Ψn,r (a) := exp(− KL(νa ∥ Bern(a))). Let Bunif denote the
uniform block-sum matrix (Bunif )i,t = rt /n.
Define the homogeneous degree-n multi-block polynomial




n
m
m Y
Y
X
X
XY
X
rm


PS1 ,...,Sm (x) := [y1r1 · · · ym
]
yt
Aij xj  =
Aij xj  .
(3)
i=1

t=1

I∈P t=1 i∈It

j∈St

j∈St

Lemma 2.1 (Blockwise Real-Stability Peeling Lemma). Let A ∈ Bn and [n] = S1 ⊔ · · · ⊔ Sm with
|St | = rt ≥ 1. Define recursively Q0 (x) := PS1 ,...,Sm (x) and, for t = 1, . . . , m,


Y

Qt (xSt+1 , . . . , xSm ) := 
∂xj  Qt−1 0, xSt+1 , . . . , xSm ,
j∈St

so that Qm = per(A). Then for every t ∈ {1, . . . , m} and every fixed positive assignment
xSt+1 , . . . , xSm > 0, the homogeneous degree-rt polynomial

xSt 7−→ Qt−1 xSt , xSt+1 , . . . , xSm
is real-stable (nonvanishing on Hrt , where H = {z ∈ C : Im(z) > 0}).
u
Proof. Fix t ∈ {1, . . . , m} and positive constants xSu ∈ Rr>0
for u = t + 1, . . . , m. Set βi,u :=
P
Pt
j∈Su Aij xj ≥ 0 for each i ∈ [n] and u > t. Consider the auxiliary polynomial in the ( s=1 rs +
m − t) complex variables (xS1 , . . . , xSt ; yt+1 , . . . , ym ):


n
t X
m
Y
X
X

Ft (xS1 , . . . , xSt ; yt+1 , . . . , ym ) :=
Aij xj +
yu βi,u  .

i=1

s=1 j∈Ss

u=t+1

P
Every factor of Ft is a nonzero linear form with nonnegative real coefficients (since nj=1 Aij = 1,
at least one coefficient in row i is strictly positive). Thus if every variable lies in H, every factor
has strictly positive imaginary part, so Ft is real-stable.
Apply the differential and zero-specialization operator


!
t−1 Y
m
Y
Y
1
r
u
Dt := 
∂xj 
∂
.
ru ! yu
s=1 j∈Ss

u=t+1

xS1 =···=xSt−1 =0, yt+1 =···=ym =0

Q
Expanding Ft by choosing one summand from each of the Q
n row factors, taking j∈Ss ∂xj |xSs =0
for each s < t extracts the exact multilinear coefficient of j∈Ss xj , which selects an rs -element
1 ru
row subset Is weighted by per(A[I
s , Ss ]). Taking
Q
P ru ! ∂yu |yu =0 for each u > t selects an ru -element
row subset Iu weighted by Pi∈Iu βi,u . Since s̸=t rs = n − rt , the remaining rt rows must all be
drawn from the t-th block j∈St Aij xj . Comparing with the definition of Qt−1 gives the exact
polynomial identity

(Dt Ft )(xSt ) ≡ Qt−1 xSt , xSt+1 , . . . , xSm .
By Borcea–Brändén [4], both partial differentiation and real zero-specialization (via Hurwitz’s
theorem as iε → 0+ ) preserve real stability provided the resulting polynomial
Q
Q is not identically
zero. Evaluating at xSt = 1rt gives Qt−1 (1rt , xSt+1 , . . . , xSm ) ≥ per(A) u>t j∈Su xj > 0 (since
A ∈ Bn =⇒ per(A) ≥ n!/nn > 0). Hence xSt 7→ Qt−1 (xSt , xSt+1 , . . . , xSm ) is real-stable.
4


Remark 2.2 (Exact rational proof of failure of joint real stability). Lemma 2.1 is essential:
the polynomial PS1 ,...,Sm (x) is not jointly real-stable in all n variables simultaneously. Take the
cyclic doubly stochastic matrix A = 34 I4 + 14 C4 ∈ B4 (where (C4 )ij = 1j≡i+1 (mod 4) ), partition
S1 = {1, 2}, S2 = {3, 4}, positive direction v = (1, 1, 1, 1), and real shift w = (2, −1, 0, −1). Direct
expansion yields the exact factorization

256 PS1 ,S2 (tv + w) = 160t4 − 96t3 − 162t2 + 224t − 45 = (4t + 5)(4t − 1) 10t2 − 16t + 9 ,
whose quadratic
factor has discriminant (−16)2 − 4(10)(9) = −104 < 0 and non-real conjugate
√
roots t = 4±i5 26 . Thus PS1 ,S2 is not hyperbolic in direction 14 and hence not jointly real-stable,
yet every sequential block slice is real-stable by Lemma 2.1.
Theorem 2.3 (All-n Multi-Block Partition Capacity Reduction). For every n ≥ 2, every doubly
stochastic matrix
P A ∈ Bn , and every partition [n] = S1 ⊔ · · · ⊔ Sm with |St | = rt ≥ 1 and block-sum
matrix Bi,t = j∈St Aij :
(a) Capacity lower bound: Cap(PS1 ,...,Sm ) ≥ Ψn;(r1 ,...,rm ) (B).
Q

m rt !
(b) Blockwise Gurvits reduction: per(A) ≥
r
t=1 r t Cap(PS1 ,...,Sm ).
t

Q

m rt !
n!
(c) Exact factorial cancellation and global ratio bound: Since
t=1 rrt Ψn;(r1 ,...,rm ) (Bunif ) = nn
t
identically,
Ψn;(r1 ,...,rm ) (B)
per(A)
≥
max
.
(4)
n
n!/n
S1 ⊔···⊔Sm =[n] Ψn;(r1 ,...,rm ) (Bunif )
e ∈ Bk be a fixed k × k doubly stochastic
(d) Exact asymptotic tightness on k-block blowups: Let B
eab > 0), and let Am := B
e ⊗ Jm ∈ Bkm be its m-fold
matrix with strictly positive entries (B
blowup. Taking the k-block partition of [km] into the k blocks of size m in (4) yields

Ψkm;(m,...,m) (Bm )
per(Am )
eT B
e −1/2 .
= lim
=
det
I
−
B
k
m→∞ (km)!/(km)km
m→∞ Ψkm;(m,...,m) (Bunif )
V0
lim

P
variational
prinProof. Part (a). Fix x ∈ Rn>0 and set Ni,t (x) := j∈St Aij xj . By (3) and Gibbs’s Q
Q
ciple (nonnegativity of KL divergence against the probability distribution µx (I) ∝ t i∈It Ni,t (x)
∗(r ,...,rm )

on P), choosing ν = νB 1

log PS1 ,...,Sm (x) ≥ H(ν) +

∈ M1 (P; B) yields
X
I∈P

ν(I)

m X
X

log Ni,t (x) = H(ν) +

t=1 i∈It

n X
m
X

Bi,t log Ni,t (x),

i=1 t=1

where any term with Bi,t = 0 has Pν [i ∈ It ] = 0 and contributes 0. Whenever Bi,t > 0,
(Aij /Bi,t )j∈St is a probability distribution on St , so Jensen’s inequality for log gives


X Aij
X Aij
xj  ≥ log Bi,t +
log xj .
log Ni,t (x) = log Bi,t + log
Bi,t
Bi,t
j∈St

j∈St

Multiplying
by Bi,t and summing over all (i, t) cancels Bi,t and uses column-stochasticity
Pn
A
=
1:
ij
i=1
n X
m
n X
m
n
X
X
X
Bi,t log Ni,t (x) ≥
Bi,t log Bi,t +
log xj .
i=1 t=1

i=1 t=1

Pn

j=1

Subtracting j=1 log xj , exponentiating, and taking the infimum over x ∈ Rn>0 yields the lower
bound Cap(PS1 ,...,Sm ) ≥ Ψn;(r1 ,...,rm ) (B).
5


Part (b). By Lemma 2.1, for each t = 1, . . . , m and every fixed (xSt+1 , . . . , xSm ) > 0, the degreert homogeneous polynomial xSt 7→ Qt−1 (xSt , xSt+1 , . . . , xSm ) is real-stable. Applying Gurvits’s
capacity reduction [11] to its rt variables yields


Y
Qt (xSt+1 , . . . , xSm ) = 
∂xj  Qt−1 (0, xSt+1 , . . . , xSm )
j∈St

≥

Qt−1 (xSt , xSt+1 , . . . , xSm )
rt !
Q
inf
.
rtrt xSt >0
j∈St xj

Q
Q
Dividing both sides by m
u=t+1
j∈Su xj and taking the infimum over (xSt+1 , . . . , xSm ) > 0 gives
rt !
Cap(Qt ) ≥ rrt Cap(Qt−1 ). Chaining t = 1, . . . , m with Q0 = PS1 ,...,Sm and Qm = per(A) proves
t

(b).
Part (c). At B = Bunif (where (Bunif )i,t = rt /n), the uniform distribution on P satisfies
∗(r1 ,...,rm )
n!
the marginal
) = log r1 !···r
and
m!
P constraints and maximizes
Pm entropy uniquely, so H(νBunif
moreover i,t (Bunif )i,t log(Bunif )i,t = t=1 rt log(rt /n). Thus
m
Y
rt !
t=1

rtrt

!
Ψn;(r1 ,...,rm ) (Bunif ) =

m
Y
rt !
t=1

!

rtrt

n!
Qm

m  
Y
rt rt

t=1 rt !

t=1

n

=

n!
.
nn

Combining (a) and (b) and dividing by n!/nn establishes (4).
P
Part (d). For any P ∈ Bk with Pab > 0, let Zm (P ) := PP [ ka=1 N (a) = m1k ], where
N (a) ∼ Mult(m; Pa,· ) are independent across a ∈ [k]. Every permutation π ∈ Skm contributing to
per(Am ) induces an ordered partition I(π) ∈ P, and within each column block Sb of size m the
eab /m per row in row-block a;
rows Ib are matched to Sb in m! identical ways with constant entry B
m! k
e
hence per(Am ) = ( mm ) Zm (B) identically for every m ≥ 1. Dividing by n!/nn = ( mm!m )k Zm ( k1 11T )
per(Am )
Zm (B)
gives (km)!/(km)
km = Z ( 1 11T ) for all m ≥ 1. By the multidimensional local central limit theorem
m k
Pk
(a) has mean m1 and covariance mΣ with Σ := I −P T P on V (uniformly
on V0 = 1⊥
0
P
P
k
k
a=1 N
k,
e giving
positive definite in a neighborhood of B),
e

e

per(Am )
Zm (B)
eT B
e −1/2 .
= det Ik − B
= lim
1
km
T
m→∞ (km)!/(km)
m→∞ Zm ( 11 )
V0
k
lim

e = 1. (Note that at finite m, conditioning
It remains to prove limm→∞ Ψkm;(m,...,m) (Bm )/Zm (B)
e11 =
Cat(Bm ) on P generally shifts the block marginals slightly—for example, at k = 2, m = 2, B

2
3/4, P[T11 = j] ∝ 2j 32j (j = 0, 1, 2) gives weights (1, 36, 81) summing to 118 and conditional
e strictly at finite m.)
mean (0 + 36 + 162)/118 = 198/118 ̸= 3/2—so Ψkm;(m,...,m) (Bm ) < Zm (B)
By exact convex duality over the finite set P and row-block symmetry,
X
e
log Ψkm;(m,...,m) (Bm ) = inf log
Cat(Bm )(I) e⟨θ, T (I)−mB⟩ ,
θ∈Rk×k

I∈P

where Tab (I) = |Ib ∩ row-block a|. Since every I ∈ P has row sums m and column sums m
e shifting θab 7→ θab + ca + db leaves ⟨θ, T (I) − mB⟩
e invariant. By Sinkhorn’s theorem
matching mB,
k×k
eab > 0), every θ ∈ R
eab eθab +ca +db is strictly
(as B
has unique shifts (ca , db ) such that Pab := B
eab ) yields the exact
positive doubly stochastic (P ∈ Bk ). Substituting θab + ca + db = log(Pab /B
Sinkhorn-dual identity
(
)
k
X

ea,· ∥ Pa,· .
log Ψkm;(m,...,m) (Bm ) =
inf
log Zm (P ) + m
KL B
(5)
P ∈Bk , P >0

a=1

6


e gives the upper bound log Ψkm;(m,...,m) (Bm ) ≤ log Zm (B).
e For the lower bound,
Taking P = B
note first that for every P ∈ Bk , rounding mP to a feasible integer contingency table T ∈ Zk×k
≥0
with |Tab − mPab | ≤ k and applying Stirling’s bound to that single term of Zm (P ) gives a uniform
polynomial floor log Zm (P ) ≥ −Ck log(m + 1) forqa constant Ck depending only on k. By Pinsker’s
e F ≥ εm := 4(Ck +k) log(m+1) satisfies m P KL(B
ea,· ∥ Pa,· ) ≥
inequality, any P ∈ Bk with ∥P − B∥
a
m
P
e for large m.
2(Ck + k) log(m + 1), so log Zm (P ) + m a KL ≥ (Ck + 2k) log(m + 1) > log Zm (B)
e F ≤ εm → 0. On this ball,
Thus the infimum in (5) is attained on the shrinking ball ∥P − B∥
T
T
every P ∈ Bk is strictly positive with exact zero drift (1k P = 1k ) and ΣP → ΣBe ≻ 0 on V0 , so
the uniform multidimensional local central limit theorem yields
log Zm (P ) = −

inf
e F ≤εm
∥P −B∥

k−1
1
e + o(1).
log(2πm) − log det(ΣBe ) + o(1) = log Zm (B)
V0
2
2

P
ea,· ∥ Pa,· ) ≥ 0, (5) gives log Zm (B)
e + o(1) ≤ log Ψkm;(m,...,m) (Bm ) ≤ log Zm (B),
e
Since m a KL(B
e = 1.
proving limm→∞ Ψkm;(m,...,m) (Bm )/Zm (B)

3

Cut-Deviation, Cheeger, and O(1/ log n) Spectral-Gap van der
Waerden Stability

To make this section completely self-contained, we first prove the quantitative Schur–Ostrowski
∗(r)
inequality for the conditional Bernoulli functional Ψn,r (a) := exp(− KL(νa ∥ Bern(a))) on ∆n,r
(originally established in [8]).
Lemma 3.1 (Quantitative Schur–Ostrowski Stability on ∆n,r ). Let n ≥ 2 and 1 ≤ r ≤ n − 1.
For every a ∈ ∆n,r ,


Ψn,r (a)
r 2
n−1
a− 1
≥ exp
.
(6)
Ψn,r ( nr 1)
2r(n − r)
n 2
∆n,r , it suffices to
Proof. By continuity of Ψn,r on P
Pconsider a ∈ int(∆n,r ). By convex duality,
log Ψn,r (a) = inf w>0 {log er (w) − ni=1 ai log wi } + ni=1 (ai log ai + (1 − ai ) log(1 − ai )), with the
(w−i )
−i )
minimizer w ∈ Rn>0 (unique up to positive scaling) realizing ai = wi er−1
and 1 − ai = ere(w
.
er (w)
r (w)
By the envelope theorem,
∂
ai
er−1 (w−i )
log Ψn,r (a) = − log wi + log
= log
∂ai
1 − ai
er (w−i )

(mod const).

Fix any pair i =
̸ j with ai ≥ aj (equivalently wi ≥ wj ), and let ek := ek (w−i,−j ). Expanding
er (w−i ) = er + wj er−1 and er−1 (w−i ) = er−1 + wj er−2 , set X := er−1 (w−i )er (w−j ) and Y :=
er (w−i )er−1 (w−j ). Direct expansion gives the exact identities


X − Y = (wi − wj ) e2r−1 − er−2 er ≥ 0,
X = er−1 er (w) − wj e2r−1 − er−2 er ≤ er−1 er (w),
and ai − aj =


(wi −wj )er−1
X−Y
. Since log(X/Y ) = − log(1 − X−Y
X ) ≥ X , we obtain
er (w)

∂
∂
−
∂ai ∂aj


X
X −Y
er−2 er
log Ψn,r (a) = log
≥
≥ (ai − aj ) 1 − 2
.
Y
X
er−1

Applying Newton’s log-concavity inequality to the (n − 2)-variable elementary symmetric polyn−2
(n−2
er
er
n−1
r−2 )( r )
nomials ek = ek (w−i,−j ) gives er−2
≤
= (r−1)(n−r−1)
, whence 1 − er−2
≥ r(n−r)
2
2
2
n−2
r(n−r)
er−1
e
r−1
( r−1 )
and


∂
∂
n−1
−
log Ψn,r (a) ≥
(ai − aj )
(∀i, j ∈ [n]).
∂ai ∂aj
r(n − r)
7


Setting a(t) := nr 1 + t(a − nr 1) for t ∈ [0, 1], symmetrizing over all pairs (i, j) gives
n

d
1 X
log Ψn,r (a(t)) =
dt
2n


i,j=1

∂
∂
−
∂ai ∂aj


log Ψn,r (a(t)) · (ai − aj )

n

≥

X
n−1
r 2
n−1
t
t a− 1 ,
(ai − aj )2 =
2nr(n − r)
r(n − r)
n 2
i,j=1

using

Pn

r
i=1 (ai − n ) = 0. Integrating from t = 0 to t = 1 proves (6).

For a symmetric doubly stochastic matrix A ∈ Bn , define its Cheeger conductance by
h(A) :=

1
1≤|S|≤n/2 |S|
min

X

Aij ∈ [0, 1].

i∈S, j ∈S
/

For any A ∈ Bn , let σ2 (A) := maxu∈1⊥ , ∥u∥2 =1 ∥(A − Jn )u∥2 denote its second singular value.
Theorem 3.2 (All-n Cut-Deviation, Cheeger Conductance, and O(1/ log n) Spectral-Gap Stability). Let n ≥ 2 and A ∈ Bn .
(a) Cut-deviation stability:


per(A)
n−1
2
≥
max
exp
(A
−
J
)1
(7)
n S 2 ,
n!/nn
2|S|(n − |S|)
∅̸=S⊊[n]
 1+s 1−s 
T
2
2
and the same holds with A replaced by A . On 2-block blowups 1−s
⊗ Jm , (7) yields
1+s
2

2

1 2
2
2 −1/2 =
exp( n−1
2n s ) → exp( 2 s ), matching the exact leading quadratic coefficient of (1 − s )
exp( 12 s2 + O(s4 )).

(b) Dimension-free Cheeger-conductance stability: If A ∈ Bn is symmetric, then


2
n−1
per(A)
≥ exp
1 − 2h(A) + ,
n!/nn
2n

(8)

where x+ := max(x, 0). The bound is completely dimension-free and its leading constant 12 is
asymptotically sharp on 2-block blowups.
(c) O(1/ log n) spectral-gap stability: For every A ∈ Bn (not necessarily symmetric),
!
per(A)
n−1
2
 σ2 (A) .
≥ exp
n!/nn
n log(n − 1) + 2

(9)

Proof. Part (a). For any nonempty S ⊊ [n] with r = |S|, apply Theorem 2.3(c) to the 2-block
partition S ⊔ S c . Here ai := Bi,1 = (A1S )i satisfies ai − nr = ((A − Jn )1S )i , so Lemma 3.1 directly
yields (7). Since per(AT ) = per(A), the same inequality holds for AT .
Part (b). If h(A) ≥ 12 , (8) reduces to van der Waerden’s theorem per(A) P
≥ n!/nn . Suppose
1
1
h(A) < 2 and pick S ⊂ [n] with 1 ≤ r := |S| ≤ n/2 attaining h(A) = r i∈S,j ∈S
/ Aij . Let
P
P
P
r
n−r
ai :=
A
.
Then
a
=
r(1
−
h(A)),
so
(a
−
)
=
r(
−
h(A)).
Since
j∈S ij
i∈S i P
i∈S i
n
n
Pn
n−r
r
r
i=1 (ai − n ) = 0, we also have
i∈S
/ (ai − n ) = −r( n − h(A)). Applying Cauchy–Schwarz
separately on S and S c gives
n 
X
i=1

r 2
1
ai −
≥
n
r

X
i∈S

r
ai −
n

!2

1
+
n−r

X
i∈S
/

8

r
ai −
n

!2

nr
=
n−r


n−r
− h(A)
n

2
.


Substituting this into the exponent of (7) yields
n−1
n−1
r 2
≥
a− 1
2r(n − r)
n 2
2n


n
n−r

2 

n−r
− h(A)
n

2
=

n−1
2n


1−

n
h(A)
n−r

2
.

n
n
Since r ≤ n/2, we have n−r
≤ 2, and since h(A) < 12 implies 1 − n−r
h(A) ≥ 1 − 2h(A) > 0, the
n−1
2
right-hand side is at least 2n (1 − 2h(A)) , proving (8).
P
Part (c). Let E := A − Jn and choose a unit vector u ∈ 1⊥ (∥u∥2 = 1, nj=1 uj = 0) such
that ∥Eu∥2 = σ2 (A). Permuting columns if necessary, assume u1 ≥ u2 ≥ · · · ≥ un . For every
coordinate j ∈ [n], telescoping gives the exact layer-cake representation
!
n−1
n

X
r
1 X
(ur − ur+1 ) 1j≤r −
= (uj − un ) −
ur − nun = uj .
n
n
r=1

r=1

Since E1 = 0, we obtain Eu =

Pn−1

r=1 (ur − ur+1 )E1[r] . Let M := max1≤r≤n−1

q

n
r(n−r) ∥E1[r] ∥2 ,

q
r(n−r)
n−1
2 . Defining g :=
so that (7) yields log per(A)
≥
M
for 0 ≤ r ≤ n (with g0 = gn = 0)
r
2n
n
n!/nn
and (δn )j := gj − gj−1 for 1 ≤ j ≤ n, the triangle inequality (using ur − ur+1 ≥ 0), Abel summation
by parts, and Cauchy–Schwarz yield
σ2 (A) = ∥Eu∥2 ≤ M

n−1
X

n
X

r=1

j=1

(ur − ur+1 )gr = M

uj (gj − gj−1 ) = M ⟨u, δn ⟩ ≤ M ∥δn ∥2 .

p
We now prove ∥δn ∥22 ≤ 12 log(n − 1) + 1 for all n ≥ 2 in three lines. Set f (t) := t(1 − t) on
√
(0, 1), so gj = n f (j/n) and f ′ (t) = √1−2t . The two endpoints j = 1 and j = n contribute
2 t(1−t)
2
2
2
2
2
(δn )1 + (δn )n = g1 + gn−1 = 2 − n . For each interior index 2 ≤ j ≤ n − 1, Cauchy–Schwarz on
√ R j/n
gj − gj−1 = n (j−1)/n f ′ (t) dt gives

2

Z j/n

(gj − gj−1 ) ≤

′

Z j/n

2

f (t) dt =
(j−1)/n

(j−1)/n


1
1
+
− 1 dt.
4t 4(1 − t)

Summing over j = 2, . . . , n − 1 evaluates in closed form:
∥δn ∥22


 
1−1/n
2
1
t
+
log
−t
≤ 2−
n
4
1−t
1/n

 

2
1
2
1
= 2−
+
log(n − 1) − 1 +
= log(n − 1) + 1.
n
2
n
2
2

σ2 (A)
(The ± n2 terms cancel identically and equality holds at n = 2.) Hence M 2 ≥ 1 log(n−1)+1
, and
2

n−1
2
substituting into log per(A)
n!/nn ≥ 2n M proves (9).

4

Non-Commutative Variance-Deficit Conservation and Averaged
Trace-Contraction Reduction

We now turn to the full non-commutative Frobenius stability problem
P on the quantum Birkhoff
polytope Qn (C): for A = (A1 , . . . , An ) ∈ Qn (C), let p0 (x) := det( nj=1 xj Aj ) and let Dn (A) :=
∂x1 · · · ∂xn p0 (0) denote the mixed discriminant. For any homogeneous degree-k real-stable polynomial p(x1 , . . . , xk ) with nonnegative coefficients and capacity minimizer x∗ ∈ Rk>0 (normalized to
x∗ = 1k via diagonal rescaling xj 7→ x∗j xj ), let H(p) := ∇2z log p(ez ) z=0 be the covariance matrix of
9


(a) Dimension-Free Cheeger & 1/log n Spectral Stability

5.0

Book proof: 12 log(n − 1) + 1

0.25

4.5

− 12 log(1 − s 2)

0.20

Layer-cake norm ‖δn‖22

Log-permanent excess log per(A)
n! /n n

(b) Sharpness of ‖δn‖22 ≤ 12 log(n − 1) + 1

Exact log(per(A)/(n! /n n))
Thm. 2.3: Multi-block log(Ψ/Ψunif)

0.15

− 1 s2
Thm. 3.2(a,b): Cut / Cheeger n2n
n−1
Thm. 3.2(c): Spectral n(log(n
σ2
− 1) + 2) 2

0.10

Prior O(1/n) bound (Mission #5)

0.05

Exact ‖δn‖22

4.0
3.5
Gap ×103 (exact 0 at n = 2)

3.0
2.5

10

2.0

5

1.5

0
101

1.0

0.00
101

102

101

Dimension n = 2m (2-block blowup, s = 0.6)

102

102
n

103

103

Dimension n (log scale)

Figure 1: (a) Comparison of exact log(per(A)/(n!/nn )) on 2-block blowups (s = 0.6, n =
4, . . . , 512) against Theorem 2.3 (strictly below at finite n with vanishing o(1) KL gap, converging
2
asymptotically to − 21 log(1 − s2 )), Theorem 3.2(a,b) (dimension-free Cheeger/cut bound n−1
2n s →
1 2
2 s ), Theorem 3.2(c) (O(1/ log n) spectral-gap bound), and the prior O(1/n) bound [8]. (b) Exact
layer-cake norm ∥δn ∥22 versus the elementary integral bound 12 log(n − 1) + 1; inset shows the gap
( 12 log(n − 1) + 1 − ∥δn ∥22 ) × 103 , vanishing identically at n = 2 and staying below 0.005 for all
n ≤ 2048.
P
the associated degree-k discrete probability distribution on {X ∈ Zk≥0 : kj=1 Xj = k, E[Xj ] = 1}.
Define the variance deficit ∆(p) and normalized variance deficit Φ(p) by
∆(p) := (k − 1) − tr(H(p)),

Φ(p) :=

k
∆(p).
k−1

P
For p0 (x) = det( nj=1 xj Aj ) with (A1 , . . . , An ) ∈ Qn (C), we have x∗ = 1n and H(p0 )jj =
tr(Aj ) − tr(A2j ) = 1 − tr(A2j ), so
∆(p0 ) =

n
X
j=1

2
1
Aj − In ,
n
F

n

2
n X
1
Φ(p0 ) =
Aj − In .
n−1
n
F
j=1

n (A)
n
(Note that 12 Φ(p0 ) = 2(n−1)
∆(p0 ) equals the exact second-order Taylor term of log Dn!/n
n at the
1
1
uniform point ( n In , . . . , n In ) [9].)

Theorem 4.1 (Non-Commutative Conservation Law, Quadratic Dissipation, Scalar-Covariance
Identity,
P and Martingale Reduction). Let n ≥ 3 and A = (A1 , . . . , An ) ∈ Qn (C) with p0 (x) =
det( nj=1 xj Aj ) and p1 (x1 , . . . , xn−1 ) := ∂xn p0 (x1 , . . . , xn−1 , 0).
(a) Exact non-commutative conservation law: Whenever An = n1 In (with A1 , . . . , An−1 ⪰ 0
arbitrary and possibly non-commuting), the uniform point x∗ = 1n−1 remains the exact
capacity minimizer of p1 and
Φ(p1 ) = Φ(p0 ).
(10)
(b) Exact non-commutative quadratic dissipation law: Let Aj (ε) = n1 In + εEj ∈ Qn (C) for
j = 1, . . . , n, where E1 , . . . , En are arbitrary (possibly non-commuting) Hermitian traceless
∗
matrices
summing to 0. Then as ε → 0, the capacity minimizer x∗ (ε) = ez (ε) of p1 (normalized
Pn−1
with j=1 zj∗ = 0) satisfies z ∗ (ε) = O(ε2 ), and

2
n
∥En ∥2F ε2 + O(ε3 ),
(11)
Φ(p0 ) − Φ(p1 ) =
n−1
independently of E1 , . . . , En−1 .
10


(c) Exact scalar-covariance identity: Let p(x1 , . . . , xk ) be any degree-k homogeneous polynomial
with nonnegative coefficients and capacity minimizer x∗ = 1k , and let X ∈ Zk≥0 be its induced
P
P
random count vector ( kj=1 Xj = k, E[Xj ] = 1). Set S2 (X) := ki=1 Xi (Xi − 1), N1 (X) :=
Pk
j=1 1Xj =1 , wj := P[Xj = 1], and mi|j := E[Xi | Xj = 1]. Whenever E[N1 (X)] > 0,
k
X
j=1


wj
Cov(S2 (X), N1 (X))
∆(∂xj p|xj =0 ) x=1 = ∆(p) − 1 +
E[N1 (X)]
E[N1 (X)]
+

k
X
j=1

where ∆(∂xj p|xj =0 )|x=1 := (k − 2) −

(12)
X
wj
(mi|j − 1)2 ,
E[N1 (X)]
i̸=j

P

i̸=j Var(Xi | Xj = 1).

(d) Conditional martingale reduction: Suppose there exist universal constants c > 0 and κ > 0
such that every degree-k (3 ≤ k ≤ n) homogeneous real-stable polynomial p with nonnegative
coefficients and capacity minimizer x∗ = 1k satisfies both the averaged single-step gain bound
k

Cap(∂xj p|xj =0 )
1X
κ
log
≥
∆(p)
k
g(k) Cap(p)
k

(13)

j=1

P
(which holds unconditionally at step k = n for p0 (x) = det( nj=1 xj Aj ) with κ = 12 by [8])
and the averaged trace-contraction inequality
k


1X
c
∆(p),
∆(∂xj p|xj =0 ) ≥ 1 −
k
k

(14)

j=1

where each ∆(∂xj p|xj =0 ) is evaluated at its own capacity minimizer (note (14) holds unconditionally at k = 3 with c = 3: any degree-2 homogeneous real-stable q(x1 , x2 ) =
αx21 + βx1 x2 + αx22 normalized to capacity minimizer (1, 1) satisfies β ≥ 2α by real-rootedness,
4α
whence ∆(q) = 1 − 2α+β
= β−2α
2α+β ≥ 0). Then averaging the Gurvits capacity reduction over a
uniformly random elimination order σ ∈ Sn yields dimension-free Frobenius stability on all of
Qn (C):

X
n
2
Dn (A)
1
1
−c
log
≥ κ
− O(n )
Aj − In .
(15)
n!/nn
c
n
F
j=1

Proof. Part (a). When An = n1 In , set M (x) :=
p1 (x1 , . . . , xn−1 ) =

Pn−1

j=1 xj Aj . By Jacobi’s formula,


∂
xn 
1
det M (x) +
In
=
det(M (x)) tr M (x)−1 .
∂xn
n
n
xn =0
2

−1 = n I and tr(M (1)−1 ) = n .
At x = 1n−1 , we have M (1) = In − An = n−1
n In , so M (1)
n−1 n
n−1
z
z
j
Writing xj = e , the first derivative of log p1 (e ) = − log n + log det M + log tr(M −1 ) at z = 0 is

−1 A M −1

tr
M
∂
j
log p1 (ez )
= tr M −1 Aj −
∂zj
tr(M −1 )
z=0

=

( n )2 tr(Aj )
n
n
1
tr(Aj ) − n−1 n2
=
−
= 1,
n−1
n−1 n−1
n−1

11


confirming that x∗ = 1n−1 is the exact capacity minimizer of p1 . Differentiating a second time
with respect to zj at z = 0 (using ∂zj M = Aj and ∂z2j M = Aj at z = 0):
2

n
n
tr(A2j ),
(M Aj ) =
−
n−1
n−1
2

− tr(M −2 Aj ) + 2 tr(M −3 A2j )
− tr(M −2 Aj )
2
−1
∂zj log tr(M ) z=0 =
−
tr(M −1 )
tr(M −1 )
1
2n
1
=−
+
tr(A2j ) −
.
2
n − 1 (n − 1)
(n − 1)2
∂z2j log det M z=0 = tr(M −1 Aj ) − tr

−1

2


n(n−2)
1
2
Adding the two lines gives H(p1 )jj = 1 − (n−1)
2 − (n−1)2 tr(Aj ) for j = 1, . . . , n − 1. Summing
Pn−1
P
over j and using j=1 tr(A2j ) = nj=1 tr(A2j ) − n1 = ∆(p0 ) + n−1
n gives

∆(p1 ) = (n − 2) −

n−1
X
j=1

n(n − 2)
H(p1 )jj =
(n − 1)2


n−1
n−2
n(n − 2)
∆(p0 ) +
−
=
∆(p0 ).
n
n−1
(n − 1)2

n−1
n−1
n
Multiplying by n−2
yields Φ(p1 ) = n−2
∆(p1 ) = n−1
∆(p0 ) = Φ(p0 ) identically.
Pn−1 zj
n−1
ε
n
Part (b). Set c := n , ε̃ := c = n−1 ε, M (z) := j=1 e Aj , and p1 (ez ) = det(M (z)) tr(M (z)−1 An ).
At z = 0, M := M (0) = In − An = c(In − ε̃En ), so M −1 = c−1 (In + ε̃En + ε̃2 En2 ) + O(ε3 ). Setting
Bj := M −1 Aj and T := M −1 An , direct multiplication gives

Bj =

1
In + εXj + ε2 Yj + O(ε3 ),
n−1

Xj :=

n
n
Ej +
En ,
n−1
(n − 1)2

Pn−1
1
n2
n3
and T = n−1
In + αεEn + βε2 En2 + O(ε3 ) with α = (n−1)
2 and β = (n−1)3 . Because
j=1 Bj =
Pn−1
Pn−1
−1
M M = In identically, we have j=1 Xj = 0 and j=1 Yj = 0. Moreover, tr(Ej ) = tr(En ) = 0
n
1
implies tr(Xj ) = 0, so both tr(Bj ) = n−1
+O(ε2 ) and tr(Bj T )/ tr(T ) = n−1
+O(ε2 ) have vanishing
O(ε) terms. Consequently, the gradient at z = 0 satisfies
tr(Bj T )
∂
= 1 + O(ε2 ).
log p1 (ez )
= tr(Bj ) −
∂zj
tr(T )
z=0
n−2
Since the unperturbed Hessian H(p1 )|ε=0 on 1⊥
n−1 is n−1 I1⊥ ≻ 0, the implicit function theorem
yields z ∗ (ε) = O(ε2 ) in 1⊥
n−1 . Furthermore, by permutation symmetry at ε = 0, the gradient
∇z tr(H(p1 ))|z=0,ε=0 is a scalar multiple of 1n−1 , hence orthogonal to z ∗ (ε) ∈ 1⊥
n−1 ; therefore
shifting z from 0 to z ∗ (ε) altersPtr(H(p1 )) only at O(ε∥z ∗ ∥) = O(ε3 ).
2
It thus suffices to compute n−1
j=1 H(p1 )jj |z=0 to O(ε ). Using Jacobi’s second derivative,


− tr(Bj T ) + 2 tr(Bj2 T )
tr(Bj T ) 2
−
.
tr(T )
tr(T )
P
P
P
Summing over j = 1, . . . , n − 1 using j Bj = In gives j tr(Bj ) = n and − j tr(Bj T )/ tr(T ) =
P
P
P
Pn−1 2
1
2
2
3
−1 identically. Since j Xj = j Yj = 0, we have n−1
j=1 Bj = n−1 In + ε
j=1 Xj + O(ε ),
whence
H(p1 )jj z=0 = tr(Bj ) − tr(Bj2 ) +

n−1
X

n−1

tr(Bj2 ) =

j=1

2

j=1

Pn−1

2
j=1 tr(Bj T )

tr(T )

X
n
+ ε2
tr(Xj2 ) + O(ε3 ),
n−1

=

n−1
2ε2 X

2
+
n−1
n

12

j=1

tr(Xj2 ) + O(ε3 ).


tr(B T )

1
1
Finally, since tr(Tj ) = n−1
+ O(ε2 ) sums to 1, its sum of squares is n−1
+ O(ε4 ). Combining all
four sums yields
n−1

∆(p1 ) = (n − 2) − tr(H(p1 )) =

n−2 2X
ε
tr(Xj2 ) + O(ε3 ).
n
j=1

Expanding

Pn−1

2
j=1 tr(Xj ) using

n−1
X

tr(Xj2 ) =

j=1

=

Pn−1

j=1 Ej = −En and SE :=

Pn

2
j=1 tr(Ej ) =

Pn

2
j=1 ∥Ej ∥F gives


2n2
n2
n2
2
2
S
−
∥E
∥
−
∥E
∥
+
∥En ∥2F
n
n
E
F
F
(n − 1)2
(n − 1)3
(n − 1)3
n2
n3
S
−
∥En ∥2F .
E
(n − 1)2
(n − 1)3

n 2
2 2
3
Multiplying ∆(p1 ) by n−1
n−2 gives Φ(p1 ) = Φ(p0 ) − ( n−1 ) ∥En ∥F ε + O(ε ), proving (11).
Pk
Pk
P
Part (c). Since E[Xi ] = 1 and i=1 Xi = k, we have i=1 Var(Xi ) = ki=1 (E[Xi (Xi − 1)] +
1 − 1) = E[S
P 2 (X)], so ∆(p) = (k − 1) − E[S2 (X)]. On the event {Xj = 1}, Xj (Xj − 1) = 0, so
S2 (X) = i̸=j Xi (Xi − 1) and therefore

X

Var(Xi | Xj = 1) =

i̸=j

X

E[Xi (Xi − 1) | Xj = 1] + mi|j − m2i|j


i̸=j

= E[S2 (X) | Xj = 1] −

X
(mi|j − 1)2 ,
i̸=j

P
P
P
using i̸=j (mi|j − 1) = 0 so i̸=j (mi|j − m2i|j ) = − i̸=j (mi|j − 1)2 . Subtracting from k − 2 gives
P
∆(∂xj p|xj =0 )|x=1 = (k − 2) − E[S2 (X) | Xj = 1] + i̸=j (mi|j − 1)2 . Multiplying by wj = P[Xj = 1],
P
summing over j = 1, . . . , k, and dividing by kj=1 wj = E[N1 (X)] yields (12).
Part (d). Let σ ∈ Sn be a uniformly random elimination order, producing a random sequence
p0 , p1 , . . . , pn−1 of homogeneous real-stable polynomials of degrees k = n, n−1, . Q
. . , 1 (normalized at
each step to capacity minimizer 1k ). Since Dn (A) = pn−1 (1) = Cap(pn−1 ) and nk=2 g(k) = n!/nn ,
taking expectations over σ gives


n
X
Cap(pn−k+1 )
Dn (A)
log
=
Eσ log
.
n!/nn
g(k) Cap(pn−k )
k=2

Conditioning on the first n − k eliminated variables and averaging over the uniformly chosen next
Cap(pn−k+1 )
variable among the remaining k variables, (13) yields Eσ [log g(k) Cap(p
] ≥ κk Eσ [∆(pn−k )] for all
n−k )
3 ≤ k ≤ n (while the k = 2 term is nonnegative by Gurvits’s theorem). For all m ≥ ⌈c⌉ + 1 we have
c
1− m
≥ 0, so inducting (14)
nonnegativity Eσ [∆(pn−k )] ≥ 0 from ∆(p0 ) ≥ 0)
Qn(which preserves
c
gives Eσ [∆(pn−k )] ≥ ∆(p0 ) m=k+1 (1 − m ) forQevery k ≥ ⌈c⌉ + 1. Q
Summing over k =Q
⌈c⌉ + 1, . . . , n
c
c
c
and applying the exact telescoping identity kc nm=k+1 (1 − m
) = nm=k+1 (1 − m
) − nm=k (1 − m
)
yields


n
n
n


Y
Y
X
Dn (A)
1
κ
c 
c
log
≥ κ ∆(p0 )
1−
=
∆(p0 )1 −
1−
.
n!/nn
k
m
c
m
k=⌈c⌉+1

m=k+1

m=⌈c⌉+1

Q
P
P
c
1
Since nm=⌈c⌉+1 (1 − m
) ≤ exp(−c nm=⌈c⌉+1 m
) = O(n−c ) and ∆(p0 ) = nj=1 ∥Aj − n1 In ∥2F , (15)
follows.

13


(a) Exact Non-Commutative Conservation on 4(ℂ)
0.6

Φ(p1) (exact conservation Φ(p1) = Φ(p0))

Averaged contraction constant ck

Normalized variance deficit Φ

(b) Averaged Trace-Contraction ck (Thm. 4.1(c,d))
2.4

Φ(p0) (A4 = 14 I4, non-commuting)
Dissipation Φ(p0) − Φ(p1) (A4 ≠ 14 I4)

0.5

n )2 ‖A − 1 I‖2
Quadratic law ( n −
4
n F
1

0.4
0.3
0.2
0.1

Real-stable boundary ek − 1e1 (ck → 2 + )
Worst sampled A ∈ Bk (40 sharp Sinkhorn)

2.2

2-block blowup in Bk (s = 0.6)
c=2

2.0
1.8
1.6
1.4
1.2

c=1

1.0
0.0
0.00

0.02

0.04

0.06

0.08

0.10

0.12

0.14

5.0

Non-commuting perturbation amplitude ε

7.5

10.0

12.5

15.0

17.5

20.0

22.5

25.0

Degree / dimension k

Figure 2: (a) Exact non-commutative conservation Φ(p1 ) = Φ(p0 ) on Q4 (C) when A4 = 14 I4
across non-commuting perturbations of amplitude ε, contrasted with exact quadratic dissipation
n 2
( n−1
) ∥E4 ∥2F ε2 when A4 ̸= 14 I4 . (b) Empirical averaged trace-contraction constant ck across
B4 –B24 (worst of 40 sharp Sinkhorn matrices and 2-block blowups, staying strictly below 2) versus
the closed-form real-stable boundary polynomial ek−1 e1 (ck → 2+ ).
Remark 4.2 (Empirical contraction barrier and open problem). In (14), the real-stable polynomial p(x) = ek−1 (x)e1 (x) has exact closed-form ∆(p) = (k−1)(k−2)
and ∆(∂k p|xk =0 ) = (k −
k
2

−2(k−1)+1
2) (k−1)
, yielding ck = k(1 − ∆1 /∆0 ) → 2+ as k → ∞ (Figure 2(b)). Numerical sam(k−1)2 +1
pling across B4 –B30 consistently finds ck < 2, and 200 random intermediate degree-3 real-stable
polynomials from B4 satisfy (13) with κ ≥ 12 (minimum ratio 1.719). Establishing (13)–(14)
unconditionally for any universal constants κ, c > 0 would immediately yield dimension-free
Frobenius stability for all of Qn (C) by Theorem 4.1(d).

5

Five Structural Theorems Beyond Cesari–Colomboni and Sharp
Universality Boundaries

We now present five all-dimension structural theorems extending and delimiting the normalized
covariance bound (1) recently proved on the hypersimplex by Cesari and Colomboni [5]. Throughout
(r)
this section, for d ≥ 2, 1 ≤ r ≤ d−1, and w ∈ Rd>0 , let νw be the conditional Bernoulli distribution

Q
(r)
(r)
wi er−1 (w−i )
1
on [d]
, covariance matrix C = Cov(νw ),
i∈S wi , marginals ai =
r with νw (S) = er (w)
er (w)
variance diagonal D = diag(ai (1 − ai )), and off-diagonal deficit W := D − C. Set θi := log wi and
(w−i )
(d,r) (w) ∈ Rd×d by
ψi := log er−1
er (w−i ) . Define the Bezoutian kernel matrix M
er (w)2
(d,r)
Mij (w) :=
Wij =
wi wj
(r)

and the Newton–Bezoutian vector vi
∆1 (w) = e1 (w)2 − e2 (w) = h2 (w)).

(
er−1 (w−i )er−1 (w−j ) − er (w)er−2 (w−i,−j ),
0,

i ̸= j,
i = j,

:= ∆r−1 (w−i ) with ∆k (w) := ek (w)2 − ek−1 (w)ek+1 (w) (so

Theorem 5.1 (Hyperbolic Kernel, Bezoutian Schur-at-0 Positivity, Bregman–KL–Hoeffding
Identity, Block-Aggregation Lifting, and Sharp Universality Boundaries). Let d ≥ 2 and 1 ≤ r ≤
d − 1.

14


(a) Exact hyperbolic divided-difference kernel: For every w ∈ Rd>0 and every i ̸= j with wi ̸= wj ,


ψi −ψj
sinh

2

,
D−1/2 W D−1/2 ij =
0 < ψi − ψj < θi − θj (when θi > θj ),
(16)
θi −θj
sinh
2
and in the confluent limit wi → wj the ratio approaches dψ
dθ ∈ (0, 1).
(b) Strictly stronger Bezoutian Schur-at-0 positive definiteness (r ∈ {1, 2, d − 2, d − 1}) and exact
rank-2 r = 3 factorization: Define the Bezoutian Schur-at-0 matrix
H (r) (w) :=

1
v (r) (v (r) )T − M (d,r) (w).
∆r−1 (w)

For r = 2 and every d ≥ 3 and w ∈ Rd>0 , letting ui := e1 (w) − wi ,
 e2 (w)
H (2) (w) = diag u2i − e2 (w) +
wwT ≻ 0
h2 (w)

(17)

is strictly positive definite (and by particle–hole duality wi 7→ wi−1 , the same holds for
r = d − 2, as well as trivially for r ∈ {1, d − 1}). This implies (1) with strict inequality
λ2 (D−1/2 CD−1/2 ) > 1 at r ∈ {2, d − 2}, because M (d,2) ≺ ∆11 v (2) (v (2) )T bounds M (d,2) strictly
below a rank-1 positive semidefinite matrix on all of Rd , so Weyl’s eigenvalue inequality
ensures that W has at most one positive eigenvalue. Moreover, for r = 3 and every d ≥ 4,
H (3) admits the exact rank-2 plus diagonal factorization

H (3) (w) = diag e2 (w−i )2 − e3 (w)(e1 (w−i ) − wi ) +

e3 (w)
e3 (w)
zz T −
wwT , (18)
e1 (w)∆2 (w)
e1 (w)

where zi := wi ∆1 (w−i ).
(c) Exact Bregman–KL–Hoeffding identity and global consequences: For every a, p ∈ int(∆d,r )
(with w realizing a),


Bern(p)(X)
log EX∼ν (r)
= Dlog Ψd,r (p ∥ a) + KL νp∗(r) ∥ νu(r) ,
(19)
w
Bern(a)(X)
er (w−i )
pi
where ui := er−1
(w−i ) 1−pi and Df (p ∥ a) := f (p) − f (a) − ⟨∇f (a), p − a⟩. Combining (19)
with (1) [5] (and self-contained via part (b) for r ∈ {1, 2, d − 2, d − 1}) yields unconditionally
for all d ≥ 2 and 1 ≤ r ≤ d − 1:
∗(r)

(i) Global convexity: log Ψd,r (a) = − KL(νa ∥ Bern(a)) is convex on ∆d,r (resolving
Conjecture 3.1 of [8]);
P
∗(r)
∗(r)
(ii) KL subadditivity: KL(νa′ ∥ νa ) ≤ di=1 KL(Bern(a′i ) ∥ Bern(ai )) for all a, a′ ∈ ∆d,r ;
(iii) Global weighted Hoeffding inequality: EX∼ν (r) [Bern(p)(X)/ Bern(a)(X)] ≥ 1 for all
w

p ∈ ∆d,r ;
(r)

νw (S)
(iv) Pointwise vertex dominance: log Bern(a)(S)
= Dlog Ψd,r (1S ∥ a) ≥ 0 for every S ∈

[d]
r


(r)

(hence νw (S) ≥ Bern(a)(S), with strict inequality for r ∈ {1, 2, d − 2, d − 1} on int(∆d,r )
by part (b));
(v) Reverse Efron–Stein for linear functionals: for every affine functional f (X) = αT X, the
single-coordinate
conditional expectations gi (Xi ) := E[f (X) | Xi ] satisfy Var(f (X)) ≤
Pd
Var(g
(X
));
i
i
i=1
15


(vi) Spectral-independence lower bound: the Anari–Liu–Oveis Gharan influence matrix
Ψν (r) := D−1 C has all nontrivial eigenvalues ≥ 1, so the off-diagonal influence matrix
w
I − D−1 C has all nontrivial eigenvalues ≤ 0;
Sch := (D −1 (D −
(vii) Schoenberg Euclidean metric: the normalized off-diagonal matrix Kij
−C

C)D−1 )ij = Di Dijj (i ̸= j), KiiSch := 0, is conditionally negative semidefinite on 1⊥ , so
q
Sch embeds isometrically into Euclidean space [13].
d(i, j) := Kij
(d) Block-aggregation lifting for Poisson-Binomial, Poisson, and Gaussian sums: Let Y1 , . . . , Yd
be independent random variables belonging to any of the following three families: (1) finite
sums of independent Bernoulli variables (Bernoulli, Binomial, or arbitrary Poisson-Binomial
distributions), (2) independent Poisson(λi ) variables (λi > 0),
(3) independent Gaussian
Por
d
N (µi , σi2 ) variables (σi > 0). Conditioned
on
any
feasible
sum
i=1 Yi = r with nondegenerate
P
conditional variances
D
=
Var(Y
|
Y
=
r)
>
0,
the
conditional
covariance matrix
i
i
j
P
C = Cov(Y | Yj = r) satisfies
C ⪰ D−

vv T
V

⇐⇒

λ2 D−1/2 CD−1/2


≥ 1.

(20)

(e) Exact minimal-dimension universality (d = 3), minimal d = 4 obstructions, and strongly
Rayleigh matroid failures (d ≥ 5):
P
(i) For d = 3, every fixed-sum random vector (Y1 , Y2 , Y3 ) ( 3i=1 Yi = r, Di > 0) satisfies the
exact algebraic identity
(λ2 − 1)(2 − λ2 ) = λ2 λ3 − 2 =

−2C12 C13 C23
,
D1 D2 D3

(21)

where 0, λ2 , λ3 are the eigenvalues of D−1/2 CD−1/2 . Consequently, every pairwise negatively correlated fixed-sum distribution in d = 3 satisfies λ2 ≥ 1 unconditionally, with
equality if and only if some pair is uncorrelated.
(ii) Conversely, d = 4 is the exact minimal dimension in which (1) fails for pairwise negatively
correlated fixed-sum laws, certified by three explicit exact rational d = 4 witnesses (Table 1):
 PF2 on {0, 1, 2}
P(d = 4): Y1 ∼ Unif{0, 1, 2}, Y2 ∼ Bern(1/2), Y3 , Y4 ∼ Bern(20/21) T
conditioned on 4i=1 Yi = 3 satisfies xT Cx/(xT Dx) = 12695
12833 < 1 at x = (0, −82, 231, 231) ⊥
D1.
 Discrete uniform
P4 (d = 4): Taking Y1 , Y4 ∼252Unif{0, 1} and Y2 , Y3 ∼ Unif{0, . . . , 5} con- T
ditioned on i=1 Yi = 6 gives exact λ2 = 253 < 1 with eigenvector x = (115, −11, −11, 115) .
 Irreducible projection DPPs (d = 4): For every t > 0, the rank-2 orthogonal projection K(t) := t21+2 (u1 uT1 + u2 uT2 ) with u1 = (1, t, 1, 0)T and u2 = (t, −1, 0, 1)T
2

is irreducible and has exact normalized covariance spectrum {0, t22+1 , t22t+1 , 2} with
eigenvector (1, −1, −1, 1)T for t22+1 ; thus λ2 (t) = 1 at t = 1, λ2 (t) = t22+1 < 1 for
every t > 1, and λ2 (t) → 0+ as t → ∞.
(iii) Furthermore, strongly Rayleigh uniform spanning tree measures fail (1) in dimensions
d ∈ {5, 9, 10} while attaining the sharp boundary at d = 6: UST(K4 ) (d = 6 edges) has
9
exact λ2 = 1, whereas UST(K3,3 ) (d = 9) has exact λ2 = 10
, UST(K5 ) (d = 10) has
5
8
exact λ2 = 6 , and UST(K4 − e) (d = 5) has exact λ2 = 15 .
Proof. Part (a). Let ek := ek (w−i,−j ) for fixed i ̸= j. Expanding er (w) = er + (wi + wj )er−1 +
w (e
+wj er−2 )
e +wj er−1
wi wj er−2 and ai = i r−1
, 1 − ai = r er (w)
gives
er (w)

wi wj e2r−1 − er er−2
wi wj er−2
Wij = ai aj −
=
,
er (w)
er (w)2
16

Di =

wi (er−1 + wj er−2 )(er + wj er−1 )
.
er (w)2


(w−i )
Letting gi := eψi = er−1
er (w−i ) =

er−1 +wj er−2
er−1 +wi er−2
er +wj er−1 and gj := er +wi er−1 , direct subtraction yields


(wi − wj ) e2r−1 − er er−2
gi − gj =
.
(er + wj er−1 )(er + wi er−1 )
ψ −ψ

g −g

θ −θ

w −w

Since 2 sinh( i 2 j ) = √igi gjj and 2 sinh( i 2 j ) = √iwi wjj , we obtain


ψ −ψ
√
sinh i 2 j
wi wj
e2r−1 − er er−2

 = √
·
θ −θ
gi gj (er + wj er−1 )(er + wi er−1 )
sinh i 2 j
wi wj (e2r−1 − er er−2 )
1/2 
1/2
wi (er−1 + wj er−2 )(er + wj er−1 )
wj (er−1 + wi er−2 )(er + wi er−1 )
Wij
.
= p
Di Dj

= 

By Newton’s inequality e2r−1 > er er−2 , wi > wj =⇒ gi > gj =⇒ ψi > ψj ; meanwhile
w er +wi wj er−1
wi /gi = eir−1
+wj er−2 is strictly increasing in wi , giving θi − ψi > θj − ψj , i.e. 0 < ψi − ψj < θi − θj .
Part (b) (Six-line Lorentz-boost proof of H (2) (w) ≻ 0 and four-line proof of (18)). For r = 2,
(d,2)
(d,2)
(2)
Mij
= ui uj − e2 (i ̸= j), Mii
= 0, h2 = e21 − e2 , and vi = ∆1 (w−i ) = u2i − (e2 − wi ui ) =
(2) (2)

e1 ui − e2 . Expanding directly verifies vi vj − h2 (ui uj − e2 ) = e2 wi wj for all i, j ∈ [d], giving (17):
H (2) (w) = diag(di ) + he22 wwT with di := u2i − e2 . Relabel so wP
1 ≥ w2 ≥ · · · ≥ wd > 0, whence
u1 ≤ · · · ≤ ud and d1 ≤ · · · ≤ dd . For every i ≥ 2, writing Si := k≥2, k̸=i wk so u1 = wi + Si and
e2 (w−1 ) = wi Si + e2 (w−1,−i ),
X
X
di ≥ u1 ui − e2 = u1 (u1 − wi ) − e2 (w−1 ) = Si2 − e2 (w−1,−i ) =
wk2 +
wa wb > 0.
k≥2
k̸=i

2≤a<b
a,b̸=i

If d1 > 0, then H (2) ≻ 0 immediately; if d1 = 0, diag(di ) ⪰ 0 has kernel span(e1 ) and w1 > 0, so
H (2) ≻ 0. Finally, suppose d1 < 0 and set q := −d1 = e2 − u21 > 0 and E2′ := e2 (w−1 ) > 0 (as
d ≥ 3). By the Sherman–Morrison determinant formula, H (2) ≻ 0 if and only if
!
d
d
e2
w12 X wi2
e2 w12 − h2 q X wi2
1+
+
>
−
< 0 ⇐⇒
.
h2
q
di
e2 q
di
i=2

i=2

Using e2 = w1 u1 + E2′ and h2 = w12 + w1 u1 + u21 − E2′ gives e2 w12 − h2 q = (u21 − E2′ )2 =: K 2 .
Meanwhile, for every i ≥ 2, the exact cancellation identity
u21 di − e2 q = u21 (u2i − e2 ) − e2 (e2 − u21 ) = (u1 ui − e2 )(u1 ui + e2 ) > 0
P
yields di > eu22q pointwise. Summing over i = 2, . . . , d with di=2 wi2 = u21 − 2E2′ gives
1

d
X
w2
i

i=2

di

<

u21 (u21 − 2E2′ )
(u21 − E2′ )2
K2
<
=
,
e2 q
e2 q
e2 q

because (u21 − E2′ )2 − u21 (u21 − 2E2′ ) = (E2′ )2 > 0. This proves H (2) (w) ≻ 0 for all d ≥ 3 and
w ∈ Rd>0 ; by Weyl’s eigenvalue inequality, M (d,2) ≺ ∆11 v (2) (v (2) )T forces M (d,2) (and hence W ) to
have at most one positive eigenvalue, implying (1) with λ2 > 1.
(i)
(ij)
(i)
For r = 3, let ek := ek (w), ek := ek (w−i ), and ek := ek (w−i,−j ). Substituting e3 = e3 −
(i)
(i)
(i)
(3)
(i)
(i) (i)
(i)
(i)
(i)
(i)
wi e2 and e2 + wi e1 = e2 gives vi = (e2 )2 − e1 e3 = e2 e2 − e3 e1 . Likewise, e1 e2 − e2 e1 =
17


(i)

(i)

(i)

(i)

(i)

(3)

(e1 + wi )e2 − (e2 + wi e1 )e1 = −wi ∆1 (w−i ) = −zi . Substituting vi
(3) (3)
(d,3)
∆2 = e22 − e1 e3 into e1 (vi vj − ∆2 Mij ) for i ̸= j gives

(i)

(i)

= e2 e2 − e3 e1 and

h
i
(3) (3)
(i) (j)
(ij) 
(i)
(i)
(j)
(j)
(i) (j)
(ij) 
e1 vi vj − ∆2 (e2 e2 − e3 e1 ) = e3 (e1 e2 − e2 e1 )(e1 e2 − e2 e1 ) − ∆2 e1 e1 − e1 e1

= e3 zi zj − ∆2 wi wj ,
(i) (j)

(ij)

since e1 e1 − e1 e1 = (e1 − wi )(e1 − wj ) − e1 (e1 − wi − wj ) = wi wj . Setting i = j (with
(ii)
(i)
(i)2
(i)
e1 := e1 − 2wi = e1 − wi ) yields the diagonal term e2 − e3 (e1 − wi ), proving (18).
(r)
Part (c). Let X ∼ νw with marginals a. By definition,
log

d

d

i=1

i=1

X
Bern(p)(X)
pi /(1 − pi ) X
1 − pi
.
=
+
Xi log
log
Bern(a)(X)
ai /(1 − ai )
1 − ai

Q
(r)
Since ai /(1 − ai ) = wi eψi , multiplying νw (X) ∝ di=1 wiXi by Bern(p)(X)/ Bern(a)(X) produces
(r)
pi
the tilted conditional Bernoulli distribution νu with weights ui = e−ψi 1−p
, whose partition funci
∗(r)

tion is er (u). Taking logarithms and adding and subtracting log Ψd,r (p) = − KL(νp
yields

log Eν (r)
w

Bern(p)(X)
Bern(a)(X)

∥ Bern(p))

d


= log


er (u) X
1 − pi
+
log
= Dlog Ψd,r (p ∥ a) + KL νp∗(r) ∥ νu(r) ,
er (w)
1 − ai
i=1

∗(r)

(r)

using ∇ log Ψd,r (a) = ψ on 1⊥ (Lemma 3.1) and Legendre duality KL(νp ∥ νu ) = log er (u) −
P
∗(r)
2
−1 − C + ⪰ 0 on 1⊥ , coni pi log ui − H(νp ). Since (1) is equivalent to ∇ log Ψd,r = D
sequences (i)–(vii) follow directly: (i) global convexity of log Ψd,r ; (ii) KL subadditivity from
D−H(ν ∗(r) ) (a′ ∥ a) ≤ D−H(Bern) (a′ ∥ a); (iii) global weighted Hoeffding from nonnegativity of both
ai
terms in (19); (iv) direct substitution of log Ψd,r (1S ) = 0 and ψi = − log wi + log 1−a
yields
i
(r)

νw (S)
≥ 0 (strict
the exact identity Dlog Ψd,r (1S ∥ a) = − log Ψd,r (a) − ⟨ψ, 1S − a⟩ = log Bern(a)(S)

on
d − 1} since H (r) ≻ 0 implies D−1 − C + ≻ 0 on 1⊥ ); (v)
P int(∆d,r )T for r ∈ {1, 2,Td − 2,
−1
T
T
−1/2 CD −1/2 ⪰ I
(D1/2 1)⊥ ;
i Var(E[α X | Xi ]) = α CD Cα ≥ α Cα = Var(α X) since D
−1
−1/2
−1/2
⊥
−1/2
(vi) similarity D C ∼ D
CD
; (vii) for every u ∈ 1 , setting v := D
u gives
⊥
T
1/2
T
1/2
T
Sch
T
−1/2
−1/2
v (D 1) = u 1 = 0, so v ∈ (D 1) and hence u K u = q
v D
(D − C)D
v ≤ 0

Sch by Schoenberg’s theowith KiiSch = 0, establishing an exact Euclidean metric d(i, j) = Kij
rem [13].
Part (d) (Zero-limit proofPfor Poisson-Binomial, Poisson, and Gaussian sums). Case 1
(Poisson-Binomial): Let Ya = i∈Ba Xi be disjoint block sums of independent Bernoulli variables
P
d×N be the block-aggregation matrix
X1 , . . . , XN conditioned on N
i=1 Xi = r. Let M ∈ {0, 1}
P
T
(Mai = 1i∈Ba ), so Y = M X, CY = M CX M , and DY = diag(Var(Ya |
X = r)).
P By pairwise
negative correlation of X (CX,ij ≤ 0 for i =
̸ j), every block satisfies (DY )aa = i∈Ba (DX )ii +
P
T
T
e
i̸=j∈Ba (CX )ij ≤ (M DX M )aa , so D := M DX M ⪰ DY ≻ 0. Applying (1) to X and using
M T 1d = 1N , for every u ∈ 1⊥
d we have

uT CY u = (M T u)T CX (M T u)
!

TD
TD 
e
e
D1
1
D
1
1
X N N X
d d
e−
≥ (M T u)T DX −
(M T u) = uT D
u.
e d
1TN DX 1N
1Td D1
+
e
e −1 ⪯ D−1 on 1⊥ , which is equivalent to
Inverting on 1⊥
d and using D ⪰ DY ≻ 0 gives CY ⪯ D
d
Y

CY ⪰ D Y −

DY 1d 1T
d DY
.
1T
d DY 1d

18


Pd
Case 2 (Poisson):
Independent
Y
∼
Poisson(λ
)
conditioned
on
i
i
i=1 Yi = r follow Mult(r; p1 , . . . , pd )
P
T
with pi = λi / j λj , whose covariance is C = r(diag(p) − pp ), identical up to the positive scalar
r to the r = 1 conditional Bernoulli covariance matrix (for which D−1/2 (D − C)D−1/2 is rank-1
minus diagonal, giving λ2 ≥ 1 directly by Cauchy interlacing).
P
Case 3 (Gaussian): Independent Yi ∼ N (µi , σi2 ) conditioned on di=1 Yi = r have exact
σ2

T

0
conditional covariance C = Σ0 − Σ10T11Σ0Σ
with Σ0 = diag(σi2 ). Hence Di = Cii = σi2 (1 − P iσ2 ) <
1
j

vv T
−1
σi2 , so C + |1⊥ = Σ−1
0 |1⊥ ≺ D |1⊥ , which is equivalent to C ≻ D − V

j

on 1⊥ (λ

2 > 1).
Part (e). For d = 3 with Y1 + Y2 + Y3 = r, taking variances of Y1 = r − (Y2 + Y3 ) gives
C23 = 12 (D1 − D2 − D3 ) and cyclically. The matrix D−1/2 CD−1/2 has trace 3 and eigenvalues
0, λ2 , λ3 with λ2 + λ3 = 3, so (λ2 − 1)(2 − λ2 ) = λ2 λ3 − 2. Computing λ2 λ3 as the sum of the
2 /(D D )) yields the exact Heron-type identity
three 2 × 2 principal minors (1 − Cij
i j

(D1 + D2 + D3 ) 2(D1 D2 + D1 D3 + D2 D3 ) − (D12 + D22 + D32 ) − 8D1 D2 D3
λ2 λ3 − 2 =
4D1 D2 D3
−2C12 C13 C23
.
=
D1 D2 D3

When C12 , C13 , C23 ≤ 0, the right-hand side is nonnegative, so 1 ≤ λ2 ≤ 2 unconditionally.
For d ≥ 4, all obstructions are verified in exact rational arithmetic:
 PF2 (d = 4): For Y1 ∼ Unif{0, 1, 2}, Y2 ∼ Bern(1/2), Y3 , Y4 ∼ Bern(20/21) conditioned on
P
2
Yi = 3, Z = 881 and 881
20 C equals


12982 −9660 −1661 −1661
−9660 9702
−21
−21 

.
−1661 −21
1722
−40 
−1661 −21
−40
1722
12695
< 1.
At x = (0, −82, 231, 231)T , xT D1 = 0 identically and xT Cx/(xT Dx) = 12833
 11 −5 −5 −1 
115 −105 −5
 Discrete uniform (d = 4): For b = (1, 5, 5, 1), r = 6, Z = 22 and 44C = −5
−5 −105 115 −5 ; the
−1 −5

−5

11

vector x = (115, −11, −11, 115)T is D-orthogonal to 1 and is an exact eigenvector of D−1 C
with eigenvalue 252
253 < 1.
 Irreducible projection DPP (d = 4): Since uT1 u2 = 0 and ∥u1 ∥22 = ∥u2 ∥22 = t2 + 2, K(t) is an
irreducible rank-2 orthogonal projection whose covariance matrix satisfies
2

t +1
0
−1
−t2
 0
t2 + 1 −t2
−1 
.
(t2 + 2)2 C(t) = 
2
2
 −1
−t
t +1
0 
−t2
−1
0
t2 + 1
2

+1
T
T
With constant diagonal Di = (tt2 +2)
2 , the orthogonal eigenbasis (1, 1, 1, 1) , (1, −1, −1, 1) ,
2

(1, −1, 1, −1)T , (1, 1, −1, −1)T gives the exact spectrum {0, t22+1 , t22t+1 , 2} for every t > 0.
 Uniform spanning trees (d ∈ {5, 6, 9, 10}): The transfer-current projection matrix P =
2 (e ̸= f ); exact rational eigenB T (BB T )−1 B gives Cee = Pee (1 − Pee ) and Cef = −Pef
9
decompositions yield λ2 (UST(K4 )) = 1 (d = 6), λ2 (UST(K3,3 )) = 10
(d = 9), λ2 (UST(K5 )) =
5
(d
=
10,
on
the
cut
vector
+3
on
the
4
star
edges
at
a
vertex
and
−2
on the 6 complementary
6
8
edges), and λ2 (UST(K4 − e)) = 15
(d = 5, on (0, 1, 1, −1, −1)T supported on the two outer
triangles).

19


Table 1: Sharp universality classification of the normalized covariance lower bound
λ2 (D−1/2 CD−1/2 ) ≥ 1 for fixed-sum random vectors (Theorem 5.1(d,e)).
Distribution family

Holds?

Exact λ2 / witness Mechanism / obstruction
≥1
≥1
≥1

Conditional Bernoulli (∆d,r )
Yes (all d, r)
Indep. Poisson-Binomial / Poisson / Gauss. Yes (all d, r)
Any neg. corr. fixed-sum (d = 3)
Yes (d = 3)
Discrete Unif{0..bi } (d = 4)
PF2 on {0, 1, 2} (d = 4)
Irreducible rank-2 DPP K(t) (d = 4)

Cesari–Colomboni [5]; Thm. 5.1(b)
Zero-limit lifting (Thm. 5.1(d))
Heron identity (21) (Thm. 5.1(e))

No
No
No (t > 1)

252/253 ≈ 0.9960
≤ 12695/12833
2/(t2 + 1) → 0+

b = (1, 5, 5, 1), r = 6
Unif{0, 1, 2} + 3 Bern, r = 3
Exact spectrum for all t > 0

Sharp
No
No
No

1
9/10 = 0.9000
5/6 ≈ 0.8333
8/15 ≈ 0.5333

Transfer-current boundary
Strongly Rayleigh matroid
Star-cut eigenvector
Two-triangle eigenvector

UST(K4 ) (d = 6 edges)
UST(K3,3 ) (d = 9 edges)
UST(K5 ) (d = 10 edges)
UST(K4 − e) (d = 5 edges)

(a) Sharp Universality Boundary (d = 3 vs d ≥ 4)

(b) Exact Irreducible Rank-2 DPP Spectrum Collapse

≥1

Pois.-Bin. / Pois. / Gauss. (Thm. 5.1d)

2.00

≥1

d = 3 Neg. Corr. (Thm. 5.1e)

1.75

Eigenvalues of D −1/2CD −1/2

1

UST(K4) (d = 6, sharp)

252
253

Unif(1, 5, 5, 1), r = 6 (d = 4)

≤ 12695
12833

PF2 on {0, 1, 2} (d = 4)
9
10

UST(K3, 3) (d = 9)
5
6

UST(K5) (d = 10)
8
15

UST(K4 − e) (d = 5)
2
5

Proj. DPP K(2) (d = 4)
1
5

Proj. DPP K(3) (d = 4)

0.0

2

λ3(t) = t 22t+ 1

1.25

λ2(t) = t 2 2+ 1 (t > 1)

1

1.00

Universal threshold λ2 = 1
Failure zone (λ2 < 1)

0.75
0.50

2
5
1
5

0.25

1
13

Proj. DPP K(5) (d = 4)

1.50

1
13

0.00
0.2

0.4

0.6

0.8

1.0

1.2

Normalized covariance spectral gap λ2(D −1/2CD −1/2)

1

2

3

Projection DPP parameter t (K(t) =

4

5

u1u1T + u2u2T
2

t +2

)

Figure 3: (a) Sharp universality boundary for λ2 (D−1/2 CD−1/2 ) ≥ 1 separating conditioned
Poisson-Binomial/Poisson/Gaussian vectors (all d) and d = 3 pairwise negatively correlated
fixed-sum distributions from minimal-dimension d = 4 obstructions (discrete uniform, PF2 on
{0, 1, 2}, irreducible rank-2 projection DPPs) and strongly Rayleigh uniform spanning trees in
2
d ∈ {5, 6, 9, 10}. (b) Exact spectrum {0, t22+1 , t22t+1 , 2} of the irreducible projection DPP family
K(t) (t > 0), crossing λ2 = 1 at t = 1.

6

Formal Verification and Open Problems

Zero-float symbolic verification and constructive Lean 4.36.0 formalization. Every
exact algebraic identity and rational witness in Theorems 2.3–5.1 is verified by two independent
artifacts bundled with this record (summarized in Appendix A):

1. verify zero float.py (AST-audited: 0 float literals, 0 float() calls), generating exact certificates.json
via exact Fraction and SymPy arithmetic across all symbolic identities and exact rational
witnesses.
2. lean/BlockCapacityAndRayleigh.lean: a standalone, constructive Init-only Lean 4.36.0
library containing 56 theorems compiling cleanly under lean -DwarningAsError=true with
zero Mathlib dependencies and an automated #print axioms audit confirming 0 sorryAx, 0
Classical.choice, and 0 Lean.ofReduceBool.
Open problems.

Four concrete problems emerge directly from our theorems:

20


1. Non-commutative multi-block capacity reduction on Qn (C): Numerical stress tests across
40 extreme non-commuting
P rank-1/rank-4 tuples in Q4 (C) satisfy Cap(PS )/Ψ4,2 (λ(HS )) ≥
1.0171 > 1 (where HS = j∈S Aj ). Does Theorem 2.3 extend to Qn (C) with Ψn,r (λ(HS )),
yielding dimension-free Cheeger and O(1/ log n) spectral-gap stability for mixed discriminants?
(Standard pinching fails because Hadamard–Fischer runs in the opposite direction.)
2. Uniform averaged trace contraction for homogeneous real-stable polynomials: Prove (13)–(14)
for any universal constants κ, c > 0. By Theorem 4.1(d), this immediately implies dimensionfree Frobenius stability on Qn (C).
3. Bezoutian Schur-at-0 positive definiteness H (r) (w) ≻ 0 for 3 ≤ r ≤ d − 3: Numerical tests to
60-digit precision confirm H (r) (w) ≻ 0 up to (d, r) = (8, 4). Does the rank-2 factorization (18)
yield a self-contained proof of H (3) (w) ≻ 0 for all d ≥ 4?
4. Pole-bearing PF∞ distributions (Geometric, Negative Binomial, Gamma): Theorem 5.1(d)
covers all finite Bernoulli sums together with Poisson and Gaussian laws, whereas pole-bearing
PF∞ laws in the Edrei–Aissen–Schoenberg–Whitney classification [1, 6] are not limits of
Bernoulli sums. Numerical stress tests across 1,200 conditioned Geometric(wi ) instances
(d ∈ {4, 5}, r ∈ {3, 4, 5, 6}) give min λ2 = 1.00000000. Does (1) hold for all conditioned
independent PF∞ vectors, including Geometric, Negative Binomial, and Gamma distributions?

A

Exact Rational Certificates and Verified Lean 4.36.0 Signatures

Table 2 records the principal exact symbolic and rational certificates verified in exact certificates.json
(produced by AST-audited verify zero float.py with 0 float literals and 0 float() calls) alongside the corresponding constructive Init-only Lean 4.36.0 theorem names in lean/BlockCapacityAndRayleigh.l
(56 theorems, -DwarningAsError=true, 0 sorryAx, 0 Classical.choice, 0 ofReduceBool).
Table 2: Summary of exact zero-float certificates and corresponding constructive Lean 4.36.0
theorems.
Result / witness

Exact verified identity / rational value

Remark 2.2 (B4
non-RS)
Thm. 2.3(c) cancel

256P (t1 + w) = (4t + 5)(4t − 1)(10t2 − 16t + 9),

Thm. 3.2(b,c) algebra
Thm. 4.1(a) Q4 (C)
Thm. 4.1(c) B4
Thm. 5.1(b) H (2) ≻ 0
Thm. 5.1(b) H (3)
Thm. 5.1(e) d = 3
Heron
Thm. 5.1(e) PF2
(d = 4)
Thm. 5.1(e) Unif
(d = 4)
Thm. 5.1(e) DPP
(d = 4)
Thm. 5.1(e) UST
(d ≥ 5)

Lean 4.36.0 theorem(s)

remark non joint rs poly identity,
remark non joint rs neg discriminant
multiblock cancel 2 2 . . .
multiblock cancel 2 3 3
Cheeger CS, Abel parts, (q − 2t)2 = q 2 − 4t(q − t) cheeger cs combination,
delta integrand identity
Non-commuting A4 = 14 I4 : Φ(p0 ) = Φ(p1 ) = 2/25 noncomm Q4 exact conservation
Asymmetric B4 :
scalar cov B4 frob equals Delta0
LHS = RHS = 22084531/152491464
vi vj − h2 (ui uj − e2 ) = e2 wi wj (all d ≥ 3)
r2 schur offdiag all d,
lorentz boost cancellation id
(i)
(i)
(i)
(i) (i)
(e1 + wi )e2 − (e2 + wi e1 )e1 = −zi
r3 bezoutian zi identity,
r3 bezoutian rank2 witness 12345
λ2 λ3 − 2 = −2C12 C13 C23 /(D1 D2 D3 )
d3 universal heron identity,
d3 neg corr implies lambda2 ge 1
x = (0, −82, 231, 231)T :
pf2 d4 witness orthogonal,
xT Cx/xT Dx = 12695/12833
pf2 d4 witness exact rayleigh
b = (1, 5, 5, 1), r = 6: exact λ2 = 252/253
unif d4 b1551 r6 exact eigenvector

∆Q= −104
( rt !/rtrt )Ψunif = n!/nn (n = 4 . . . 8)

All-t K(t): exact eigenvector for λ2 = 2/(t2 + 1)

dpp family exact eigenvector all t

K4 7→ 1, K3,3 7→ 9/10, K5 7→ 5/6, K4 − e 7→ 8/15 ust K4 exact sharp 1,
ust K5 exact 5 over 6,
ust K4me exact 8 over 15

21


References
[1] Michael Aissen, I. J. Schoenberg, and A. M. Whitney. On the generating functions of totally
positive sequences. I. Journal d’Analyse Mathématique, 2:93–103, 1952.
[2] Nima Anari, Alireza Haqi, and Eric Ma. On rounding on the hypersimplex. arXiv:2606.00996,
2026.
[3] R. B. Bapat. Mixed discriminants of positive semidefinite matrices. Linear Algebra and its
Applications, 126:107–124, 1989.
[4] Julius Borcea and Petter Brändén. The Lee–Yang and Pólya–Schur programs. I. Linear
operators preserving stability. Inventiones Mathematicae, 177(3):541–569, 2009.
[5] Tommaso Cesari and Roberto Colomboni. Sharp normalized covariance bounds and constantstretch correlated sampling on the hypersimplex. arXiv:2607.13990, 2026.
[6] Albert Edrei. Proof of a conjecture of Schoenberg on the generating function of a totally
positive sequence. Canadian Journal of Mathematics, 5:86–94, 1953.
[7] G. P. Egorychev. The solution of van der Waerden’s problem for permanents. Advances in
Mathematics, 42(3):299–305, 1981.
[8] Lluı́s Eriksson. Exterior-power operator-jensen capacity reduction, quantitative Schur–
Ostrowski stability of conditional Bernoulli KL divergence, and all-dimension quantitative Bapat–Gurvits mixed discriminant inequalities. AIRR.science, Record ARR-20261PNT6T3FZ49QC8WS, 2026.
[9] Lluı́s Eriksson. Quantum van der Waerden stability, Gurvits capacity reduction on Qn (C),
and exact hyperbolic root-compression obstructions. AIRR.science, Record ARR-20264D93M3C01B8KFVAJ, 2026.
[10] D. I. Falikman. Proof of the van der Waerden conjecture regarding the permanent of a doubly
stochastic matrix. Matematicheskie Zametki, 29(6):931–938, 1981.
[11] Leonid Gurvits. Van der Waerden/Schrijver–Valiant like conjectures and stable (aka hyperbolic) homogeneous polynomials: one theorem for all. Electronic Journal of Combinatorics,
15(1):R66, 2008.
[12] Leonid Gurvits. Unleashing the power of Schrijver’s permanental inequality with the help of
the Bethe approximation. arXiv:1106.2844, 2011.
[13] I. J. Schoenberg. Metric spaces and positive definite functions. Transactions of the American
Mathematical Society, 44(3):522–536, 1938.

22
