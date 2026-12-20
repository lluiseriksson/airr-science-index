# Centennial Quantitative Stability of van der Waerden's Permanent Theorem, Sharp Gurvits-Bethe Simplex Inequalities, Multi-Column Gibbs Couplings, and the n = 6 Birkhoff Phase Transition

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2P6RNK4XVV815S4M/](https://airr.science/papers/ARR-2026-2P6RNK4XVV815S4M/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2P6RNK4XVV815S4M/ARR-2026-2P6RNK4XVV815S4M-v1.pdf](https://airr.science/papers/ARR-2026-2P6RNK4XVV815S4M/ARR-2026-2P6RNK4XVV815S4M-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2P6RNK4XVV815S4M` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Analysis
- **Keywords:** van der Waerden permanent theorem, quantitative stability, Birkhoff polytope, Gurvits hyperbolic capacity, Bethe permanent, Schur inequality, Mobius inversion, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.37/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262p6rnk4xvv815s4m.v1](https://n2t.net/ark:/77985/a1arr20262p6rnk4xvv815s4m.v1)

## How to Cite

> Lluis Eriksson (2026). Centennial Quantitative Stability of van der Waerden's Permanent Theorem, Sharp Gurvits-Bethe Simplex Inequalities, Multi-Column Gibbs Couplings, and the n = 6 Birkhoff Phase Transition. AIRR.SCIENCE, ARR-2026-2P6RNK4XVV815S4M (v1). https://airr.science/papers/ARR-2026-2P6RNK4XVV815S4M/

```bibtex
@article{arr_2026_2p6rnk4xvv815s4m,
  author  = {Lluis Eriksson},
  title   = {{Centennial Quantitative Stability of van der Waerden's Permanent Theorem, Sharp Gurvits-Bethe Simplex Inequalities, Multi-Column Gibbs Couplings, and the n = 6 Birkhoff Phase Transition}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2P6RNK4XVV815S4M (v1)},
  url     = {https://airr.science/papers/ARR-2026-2P6RNK4XVV815S4M/},
}
```

## Abstract

One century after B. L. van der Waerden's 1926 permanent conjecture (resolved qualitatively by Egorychev and Falikman in 1981 and unified via real-stable polynomial capacity by Gurvits in 2008 and 2011), we establish four exact structural theorems governing the sharp quantitative stability of the permanent on the Birkhoff polytope B_n of n x n doubly stochastic matrices relative to the uniform barycenter J_n = (1/n) 1 1^T (with d_n = per(J_n) = n!/n^n and g(n) = ((n-1)/n)^{n-1}). First (Theorem 1: Sharp Gurvits-Bethe Simplex Stability), for every n >= 3 and every p in Delta_{n-1}, the Bethe-entropic functional Psi_n(p) = prod_{i=1}^n (1-p_i)^{1-p_i} satisfies the sharp log-quadratic stability inequality log(Psi_n(p)/g(n)) >= beta_n^* ||p - u_n||_2^2, where beta_n^* = n(n-1) log(g(n-1)/g(n)) in (1/2, n/(2(n-1))), with equality if and only if p = u_n or p is a permutation of p^(0) = (0, 1/(n-1),..., 1/(n-1)). The proof combines a positive divided-difference power series, a one-inflection-point reduction, an n-inductive boundary elimination, and strict convexity of G_n' (G_n''' > 0). By one-line weighted AM-GM, the 1-step capacity simplex functional Phi_n(p) = sum_i p_i prod_{j!=i}(1-p_j) dominates Psi_n(p) everywhere; at n=3, Phi_3 further obeys the exact degree-3 Schur identity Phi_3(p) - (4/9)(1 + (3/4)||p-u_3||_2^2) = (1/3) Schur_3(p) >= 0, strictly outperforming Psi_3 whose linear-quadratic log-ratio bound at alpha_3^* = 3/4 fails by -9.78e-4. Second (Theorem 2: Double-AM-GM Capacity Bound and Hybrid Quantitative Stability), a four-line double AM-GM proof shows Cap(q_j) >= Psi_n(A_{:,j}) for the 1-step Gurvits derivative q_j, yielding unconditional quantitative van der Waerden stability for all n >= 3 and all A in B_n: per(A) >= d_n exp(beta_n^* max{max_j ||A_{:,j}-u_n||_2^2, max_i ||A_{i,:}-u_n||_2^2}) >= d_n exp((beta_n^*/n) ||A - J_n||_F^2), attained with exact equality at J_n, the single-zero matrix A_{1,1}, 1 (+) J_{n-1} for all n >= 3, and D_3 at n=3. Coupling Theorem 1 with Gurvits's Bethe-Schrijver inequality per(A) >= F(A) = prod_j Psi_n(A_{:,j}) further yields the sharp full-O(1)-exponent upgrade per(A) >= F(A) >= g(n)^n exp(beta_n^* ||A - J_n||_F^2), exact on every derangement matrix P D_n Q. Third (Theorem 3: Multi-Column Injective Gibbs Couplings), for any column subset S of size l, the Gibbs variational principle on Birkhoff-von Neumann injective couplings W in C_inj(A_{:,S}) gives per(A) >= ((n-l)!/(n-l)^{n-l}) exp(-I_tot^{min}(A_{:,S})) prod_m (1 - s_m(S))^{1 - s_m(S)}, interpolating from Gurvits's 1-column bound (l=1) to the capacity-lossless exact-marginal Gibbs lower bound exp(-I_tot^{min}(A)) at l=n (where q_{[n]} = per(A)) and attaining exact equality on every k x l zero-block matrix A_{k,l} (k+l <= n). Fourth (Theorem 4: Mobius Perturbation Invariants, Exact B_3 Stability, Universal Non-Locality Gap, and n = 6 Phase Transition), Mobius inversion on singleton-free set partitions Pi_k^{>=2} x Pi_k^{>=2} derives universal n-independent formulas for sigma_2(H), sigma_3(H), and sigma_4(H) on T_{J_n} B_n, yielding the exact local Hessian curvature c_n^{loc} = n/(2(n-1)) and the exact global Row-Schur identity on B_3: per(A)/d_3 - 1 - (1/4)||A - J_3||_F^2 = sum_{i=1}^3 Schur_3(A_{i,:}) >= 0, establishing c_3^* = 1/4 with equality iff A = J_3 or A in {P D_3 Q}. For every n >= 3, we prove the universal non-locality sandwich beta_n^*/n <= c_n^* < 1/2 < c_n^{loc} via A_{1,1} (r_n(A_{1,1}) = 1/2 - 1/(6n) + O(n^{-2})). Finally, we uncover a first-order symmetry-breaking phase transition at n = 6: while the 2-regular cycle C_2^{(n)} yields r_3 = 1/4, r_4 = 1/3, r_5 = 241/576, at n = 6 we certify r_6(C_2^{(6)}) = 41/80 = 0.5125 is strictly beaten by an explicit 3-level rational matrix A_6 in B_6 (entries in {0, 9/46, 7/23, 9/23}) with r_6(A_6) = 298982029/649231120 < 461/1000 < 1/2 < 41/80. Dual-verified by 23 audited top-level standalone zero-Mathlib Lean 4.36.0 theorems (49 total declarations, -DwarningAsError=true, 0 sorry, 0 Classical.choice, 0 native_decide, including universal-dimension formal proofs of both sigma_2 and sigma_3 for all n) and 6 AST-audited zero-float exact-Q Python suites.

## Full Text

AIRR.SCIENCE · ARR-2026-2P6RNK4XVV815S4M v1 [Mathematics] 13 Dec 2026

Centennial Quantitative Stability of van der Waerden’s
Permanent Theorem,
Sharp Gurvits–Bethe Simplex Inequalities,
Multi-Column Gibbs Couplings,
and the n = 6 Birkhoff Phase Transition
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026

Abstract
One century after B. L. van der Waerden’s 1926 permanent conjecture—resolved qualitatively by Egorychev and Falikman (1981) and unified via real-stable polynomial capacity
by Gurvits (2008, 2011)—we establish four exact structural theorems governing the sharp
quantitative stability of the permanent on the Birkhoff polytope Bn of n × n doubly stochastic
matrices relative to the uniform barycenter Jn = n1 11T (with dn := per(Jn ) = n!/nn and
g(n) := ((n − 1)/n)n−1 ).
First (Theorem 1: Sharp Gurvits–Bethe Simplex Stability), forQ
every n ≥ 3 and
n
every probability vector p ∈ ∆n−1 , the Bethe-entropic functional Ψn (p) := i=1 (1 − pi )1−pi
satisfies the sharp log-quadratic stability inequality


g(n − 1)
1
n
Ψn (p)
≥ βn∗ ∥p − un ∥22 ,
βn∗ := n(n − 1) log
∈
,
,
log
g(n)
g(n)
2 2(n − 1)
1
1
with equality if and only if p = un or p is a permutation of p(0) = (0, n−1
). The
, . . . , n−1
proof combines a positive divided-difference power series, a one-inflection-point reduction,
an n-inductive boundary elimination, and strict convexity of G′n (G′′′
By one-line
nP> 0). Q
n
p
weighted AM–GM, the 1-step capacity simplex functional Φn (p) :=
i=1 i
j̸=i (1 − pj )
dominates Ψn (p) everywhere; at n = 3, Φ3 further obeys the exact degree-3 Schur identity
Φ3 (p) − 94 (1 + 34 ∥p − u3 ∥22 ) = 13 Schur3 (p) ≥ 0, strictly outperforming Ψ3 whose linear-quadratic
log-ratio bound at α3∗ = 3/4 fails by −9.78 × 10−4 .
Second (Theorem 2: Double-AM–GM Capacity Bound & Hybrid Quantitative
Stability), a four-line double AM–GM proof shows Cap(qj ) ≥ Ψn (A:,j ) for the 1-step Gurvits
derivative qj , yielding unconditional quantitative van der Waerden stability for all n ≥ 3 and
all A ∈ Bn :


per(A) ≥ dn exp βn∗ max max ∥A:,j − un ∥22 , max ∥Ai,: − un ∥22
j

i

 ∗

βn
2
≥ dn exp
∥A − Jn ∥F ,
n
attained with exact equality at Jn , the single-zero matrix A1,1 , 1 ⊕ Jn−1 for all n ≥ 3, and
D3 at nQ= 3. Coupling Theorem 1 with Gurvits’s Bethe–Schrijver inequality per(A) ≥
n
F (A) = j=1 Ψn (A:,j ) further yields the sharp full-O(1)-exponent upgrade per(A) ≥ F (A) ≥
g(n)n exp(βn∗ ∥A − Jn ∥2F ), exact on every derangement matrix P Dn Q.
Third (Theorem 3: Multi-Column Injective Gibbs Couplings), for any column
subset S ⊂ [n] of size ℓ, the Gibbs variational principle on Birkhoff–von Neumann injective

1


couplings W ∈ Cinj (A:,S ) gives
n
Y
1−sm (S)
(n − ℓ)!
min
exp −Itot (A:,S )
per(A) ≥
1 − sm (S)
,
(n − ℓ)n−ℓ
m=1

interpolating from Gurvits’s 1-column bound (ℓ = 1) to the capacity-lossless exact-marginal
min
Gibbs lower bound exp(−Itot
(A)) at ℓ = n (where q[n] = per(A)) and attaining exact equality
on every k × ℓ zero-block matrix Ak,ℓ (k + ℓ ≤ n).
Fourth (Theorem 4: Möbius Perturbation Invariants, Exact B3 Stability, Universal Non-Locality Gap, and n = 6 Phase Transition), Möbius inversion on singleton-free
≥2
set partitions Π≥2
k × Πk derives universal n-independent formulas for σ2 (H), σ3 (H), and
n
σ4 (H) on TJn Bn , yielding the exact local Hessian curvature cloc
n = 2(n−1) and the exact global
Row–Schur identity on B3 :
3
X
per(A)
1
− 1 − ∥A − J3 ∥2F =
Schur3 (Ai,: ) ≥ 0,
d3
4
i=1

establishing c∗3 = 1/4 with equality iff A = J3 or A ∈ {P D3 Q}. For every n ≥ 3, we prove the
1
1
−2
universal non-locality sandwich βn∗ /n ≤ c∗n < 1/2 < cloc
)).
n via A1,1 (rn (A1,1 ) = 2 − 6n + O(n
Finally, we uncover a first-order symmetry-breaking phase transition at n = 6: while the 2(n)
regular cycle C2 yields r3 = 1/4, r4 = 1/3, r5 = 241/576 (matching numerical global optima),
(6)
at n = 6 we certify r6 (C2 ) = 41/80 = 0.5125 is strictly beaten by an explicit 3-level rational
matrix A6 ∈ B6 (entries in {0, 9/46, 7/23, 9/23}) with r6 (A6 ) = 298982029/649231120 <
461/1000 < 1/2 < 41/80.
The algebraic identities, universal all-n identities for σ2 and σ3 , all-n polynomial certificates,
raw-matrix permanents for n = 4, 5, 6, and exact rational bounds are dual-verified by 23 audited
top-level standalone zero-Mathlib Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorry, 0
Classical.choice, 0 native_decide) and 6 AST-audited zero-float exact-Q Python suites
(covering σ2 , σ3 across 20 rational matrices for n = 3, . . . , 6 and σ4 across the 15 matrices with
n = 4, 5, 6).

Keywords: van der Waerden permanent theorem; quantitative stability; Birkhoff polytope;
Gurvits hyperbolic capacity; Bethe permanent; Schur inequality; Möbius inversion; Lean 4 formal
verification.

1

Introduction and Summary of Main Results

In 1926, B. L. van der Waerden [14] posed his celebrated conjecture: on the Birkhoff polytope Bn
of n × n doubly stochastic matrices [2], the permanent
per(A) :=

n
X Y

Ai,π(i)

π∈Sn i=1

attains its global minimum uniquely at the uniform barycenter Jn := n1 11T , where per(Jn ) = dn :=
n!/nn . Following more than half a century of partial advances [11], Egorychev [5] and Falikman
[6] proved the conjecture independently using the Alexandrov–Fenchel inequality for mixed
discriminants. Two decades later, Gurvits [7] (see also Laurent–Schrijver [9] and Borcea–Brändén
[3]) revolutionized the subject by showing that van der Waerden’s theorem and Schrijver’s matching
bound [13] follow from a single theorem on the capacity of real-stable (H-stable) homogeneous
polynomials, and subsequently connected Schrijver’s inequality to the Bethe permanent [8, 15, 4, 1].
On the centenary of van der Waerden’s problem (1926–2026), a fundamental structural question
remains conspicuously incomplete: what is the sharp quantitative stability of van der Waerden’s
inequality on Bn ? Concretely, define the global Birkhoff stability constant
c∗n :=

inf

A∈Bn \{Jn }

rn (A),

rn (A) :=
2

per(A)/dn − 1
,
∥A − Jn ∥2F

(1)


together with the corresponding exponential and column-wise stability laws. Qualitative uniqueness
(per(A) > dn for A ̸= Jn ) and compactness of Bn imply c∗n > 0 only non-constructively, without
explicit dimension-dependent lower bounds, sharp equality loci, or understanding of the global
extremizers of rn across Bn .

1.1

Overview of the Four Main Theorems

Let ∆n−1 := {p ∈ Rn≥0 :

1
1
i=1 pi = 1} be the probability simplex with barycenter un := ( n , . . . , n )

P
n−1
and squared L2 dispersion v(p) := ∥p − un ∥22 = ni=1 (pi − n1 )2 . Set g(1) := 1 and g(n) := n−1
n
Q
for n ≥ 2, noting the telescoping identity dn = nk=2 g(k) and dn /g(n) = (n−1)!/(n−1)n−1 = dn−1 .

Pn

Define the Bethe-entropic and Gurvits 1-step simplex functionals
Ψn (p) :=

n
Y

(1 − pi )1−pi ,

Φn (p) :=

i=1

n
X
i=1

pi

Y

(1 − pj ),

(2)

j̸=i

with the convention 00 = 1 (0 log 0 = 0). Notice Ψn (un ) = Φn (un ) = g(n), while at the single-zero
1
1
boundary point p(0) := (0, n−1
, . . . , n−1
) ∈ ∆n−1 we have Ψn (p(0) ) = Φn (p(0) ) = g(n − 1) and
1
v(p(0) ) = n(n−1)
. Define for n ≥ 3 the sharp log-quadratic constant
βn∗ := n(n − 1) log

n−2
n−1
g(n − 1)
.
= n(n − 1) (n − 2) log
− (n − 1) log
g(n)
n−1
n


(3)

Our four main contributions resolve the simplex, 1-step capacity, multi-column coupling, and
Birkhoff-polytope layers in a unified framework:
1. Theorem 2.1 (Sharp Quantitative Gurvits–Bethe Simplex Stability): For every
n ≥ 3, βn∗ admits a strictly positive divided-difference power series, decreases strictly with
1
n
∗
∗
2
2 < βn < 2(n−1) , and governs the exact global stability log(Ψn (p)/g(n)) ≥ βn ∥p − un ∥2
on ∆n−1 , with equality iff p = un or p is a permutation of p(0) . Moreover, Φn (p) ≥ Ψn (p)
everywhere by one-line weighted AM–GM, while at n = 3 the linear-quadratic stability
Φ3 (p) ≥ 49 (1 + 34 v(p)) holds identically via the degree-3 Schur excess 13 Schur3 (p) (strictly
separating Φ3 from Ψ3 ).
2. Theorem 3.1 (Double-AM–GM Capacity Bound & Two-Regime Quantitative
Stability): A four-line double AM–GM proof shows Cap(qj ) ≥ Ψn (A:,j ) for every A ∈ Bn ,
yielding unconditional quantitative van der Waerden stability per(A) ≥ dn exp(βn∗ maxj ∥A:,j −
∗
un ∥22 ) ≥ dn exp( βnn ∥A − Jn ∥2F ) for all n ≥ 3 (sharp at Jn , A1,1 , 1 ⊕ Jn−1 , D3 ), together with
the full-O(1)-exponent Bethe–Schrijver upgrade per(A) ≥ F (A) ≥ g(n)n exp(βn∗ ∥A − Jn ∥2F )
(sharp at Jn and every derangement matrix P Dn Q).
3. Theorem 3.4 (Multi-Column Injective Gibbs Coupling Bound): For any column
set S ⊂ [n] of size ℓ, applying the Gibbs variational principle over Birkhoff–von Neumann
injective couplings W ∈ Cinj (A:,S ) produces a sharp multi-column lower bound governed by
min (A ). It interpolates from Theorem 3.1 (ℓ = 1) to the
the minimum total correlation Itot
:,S
min (A)) (ℓ = n), and achieves exact
capacity-lossless exact-marginal Gibbs bound exp(−Itot
equality on the entire two-parameter family of k × ℓ zero-block matrices Ak,ℓ (k + ℓ ≤ n).
4. Theorem 4.1 (Möbius Perturbation Invariants, Exact B3 Stability, Universal
Non-Locality Gap, & n = 6 Phase Transition): Möbius inversion over singleton-free
≥2
set partitions Π≥2
k × Πk derives universal n-independent formulas for σ2 , σ3 , σ4 on TJn Bn ,
n
proving cloc
n = 2(n−1) for all n ≥ 2 and establishing the exact global Row–Schur identity
on B3 (c∗3 = 1/4, attained uniquely at J3 and the 6 derangement/cycle matrices P D3 Q).
For every n ≥ 3, the single-zero family A1,1 proves the universal non-locality sandwich
(n)
βn∗ /n ≤ c∗n < 1/2 < cloc
ceases to be optimal:
n . Finally, at n = 6 the 2-regular cycle C2
3


Table 1: Master summary of Theorems 1–4, sharp constants, equality loci, and formal/exact-Q
verification coverage.
Result

Main Quantitative Law

Sharp Equality Locus

Verification Anchors

Theorem 2.1

log(Ψn (p)/g(n)) ≥ βn∗ v(p) (n ≥
3); Φ3 − 94 (1 + 34 v) = 13 Schur3 ≥
0

un and permutations
of p(0)

Lean: 8 thms (schur_*,
phi*, thm1_*); Q-Suites 1,
6

Theorem 3.1

per(A) ≥ dn exp( nn ∥H∥2F );
per(A)
≥
F (A)
≥
g(n)n exp(βn∗ ∥H∥2F )

Jn , A1,1 , 1⊕Jn−1 , D3 ;
F -bound exact at
P Dn Q

Analytical double AM–
GM + Theorem 2.1; QSuite 4

Theorem 3.4

per(A)

All k × ℓ zero-block
faces Ak,ℓ (k + ℓ ≤ n)

Analytical Gibbs–Gurvits;
Q-Suite 4 (34/34 matrices)

Theorem 4.1

β∗

≥

min Q
(n−ℓ)!
1−sm
e−Itot
m (1−sm )
(n−ℓ)n−ℓ
σ2 , σ3 , σ4 universal; c∗3 = 14
β∗
(Row–Schur); nn ≤ c∗n < 21 <
461
41
cloc
n ; r6 (A6 ) < 1000 < 80

15
thms
B3 : J3 and 6 matri- Lean:
ces P D3 Q; n = 6: 3- (sigma2/3_exact_all_n,
(6)
b3_*, b6_A6_*, thm4_*);
level A6 beats C2
Q-Suites 2, 3, 5

(6)

r6 (C2 ) = 41/80 = 0.5125 is strictly beaten by an explicit 3-level rational matrix A6 ∈ B6
achieving r6 (A6 ) = 298982029/649231120 < 461/1000 < 1/2 < 41/80.
Table 1 summarizes the main theorems together with their formal Lean 4.36.0 and zero-float
exact-Q verification anchors.

2

Sharp Quantitative Gurvits–Bethe Simplex Stability

We begin with the exact quantitative stability of the simplex functionals Ψn and Φn defined in (2).
Theorem 2.1 (Sharp Gurvits–Bethe Simplex Stability). Let n ≥ 2 and p ∈ ∆n−1 with v(p) =
∥p − un ∥22 .
(a) (Exact Series, Monotonicity, and Sharp Envelope for βn∗ ) For every n ≥ 3,
βn∗ := n(n − 1) log

∞
r−1
X
g(n − 1)
1 X
1
1
= +
.
g(n)
2 r=2 r(r + 1) j=0 (n − 1)j nr−1−j

(4)

In particular, β3∗ > β4∗ > · · · > 12 with limn→∞ βn∗ = 12 , and
1
n
< βn∗ <
2
2(n − 1)

for all n ≥ 3.

(5)

(b) (Sharp Global Log-Quadratic Stability of Ψn ) For n = 2, log(Ψ2 (p)/g(2)) ≥ v(p) with sharp
constant 1 and equality iff p = u2 . For every n ≥ 3 and every p ∈ ∆n−1 ,
log

Ψn (p)
≥ βn∗ ∥p − un ∥22 ,
g(n)

(6)

1
1
with equality if and only if p = un or p is a permutation of p(0) = (0, n−1
, . . . , n−1
).

(c) (AM–GM Dominance and Exact Schur Stability of Φ2 , Φ3 ) For every n ≥ 2 and every
p ∈ ∆n−1 ,
Φn (p) ≥ Ψn (p),
(7)

4


with equality iff p is uniform on its support; consequently log(Φn (p)/g(n)) ≥ βn∗ v(p) for all
n ≥ 3. Moreover, in linear-quadratic form,

1
1 + 2 v(p)
(∀p ∈ ∆1 ),
2


4
3
1
Φ3 (p) −
1 + v(p) = Schur3 (p) ≥ 0
(∀p ∈ ∆2 ),
9
4
3

Φ2 (p) =

where Schur3 (p) :=

(8)
(9)

cyc p1 (p1 − p2 )(p1 − p3 ) = 1 − 4e2 (p) + 9e3 (p) ≥ 0.

P

Remark 2.2 (Strict Separation between Φ3 and Ψ3 in Linear-Quadratic Form). At n = 3,
3
α3∗ := 6(g(2)/g(3) − 1) = 3/4 coincides with the local Hessian curvature 2(3−1)
= 3/4. While
3
(9) proves Φ3 (p) ≥ g(3)(1 + 4 v(p)) globally on ∆2 , the corresponding linear-quadratic inequality
1−x
Ψ3 (p) ≥ g(3)(1 + 34 v(p)) fails on the interior ray p(x) = (x, 1−x
2 , 2 ) (x ∈ (0, 1/3)), where
3
log(Ψ3 (p(x))/g(3)) − log(1 + 4 v(p(x))) has negative initial slope −0.02648 at x = 0 and reaches
−9.782 × 10−4 . Thus the log-quadratic formulation (6) with βn∗ is the exact universal law for Ψn
across all n ≥ 3.
We establish Theorem 2.1 through four self-contained lemmas.
Lemma 2.3 (Exact Series and Bounds for βn∗ ). Identity (4) and the strict envelope (5) hold for
1
every n ≥ 3; moreover, βn∗ < 12 + 3(n−2)
for every n ≥ 5.
Proof. For u ∈ (0, 1), expanding log(1 − u) = −
(1 − u) log(1 − u) = −u +

∞ 
X
1
r=1

r

P∞

1
− ψ n1
ψ n−1


1
1
n−1 − n


=

∞
X
1
ur+1
ur+1 = −u +
.
r+1
r(r + 1)
r=1


−

Dividing by u gives ψ(u) := 1−u
u log(1−u) = −1+
1
1
1
1
ψ( n ) and n−1 − n = n(n−1) , we obtain
βn∗ =

k
k=1 u /k yields

1
ur
r=1 r(r+1) . Since log g(n) = (n−1) log(1− n ) =

P∞

∞
r−1
X
1
1
1
(n − 1)−r − n−r
1 X
=
+
.
−1
−1
r(r + 1) (n − 1) − n
2 r=2 r(r + 1) j=0 (n − 1)j nr−1−j
r=1
∞
X

Every r ≥ 2 summand is strictly positive and strictly decreasing in n, proving β3∗ > β4∗ > · · · > 12
and limn→∞ βn∗ = 12 .
n
1
For the upper bound βn∗ < 2(n−1)
= 12 + 2(n−1)
:
• Case n ≥ 5: Each inner sum has r terms each strictly bounded above by (n − 1)−(r−1) , hence
βn∗ −

∞
∞
1
1
1 X
1
1 X
1
1
<
<
=
<
,
r−1
m
2 r=2 r + 1 (n − 1)
3 m=1 (n − 1)
3(n − 2)
2(n − 1)

since 2(n − 1) < 3(n − 2) ⇐⇒ n ≥ 5 (Lean: thm1_all_n_ge_5_beta_ub).
2
13
• Case n = 4: β4∗ = 12 log 256
243 < 3 ⇐⇒ 18 log(1 + 243 ) < 1. Using log(1 + x) < x (x > 0),
13
234
18 · 243 = 243 < 1 (Lean: thm1_n4_beta_ub_cert).

8

9
• Case n = 3: β3∗ = 6 log 98 < 34 ⇐⇒
< e. Since e > 1 + 1 + 12 + 16 = 83 and
8
8
3 · 98 = 129 140 163 < 134 217 728 = 8 · 88 (Lean: thm1_n3_beta_ub_cert), 98 < 38 < e.

Lemma 2.4 (One-Inflection-Point Reduction on ∆n−1 ). Fix n ≥ 3 and define f (t) := (1−t) log(1−
P
t) − βn∗ t2 on [0, 1] (with f (1) := −βn∗ ) and Fn (p) := ni=1 f (pi ), which satisfies Fn (p) − nf ( n1 ) =
log(Ψn (p)/g(n)) − βn∗ v(p) on ∆n−1 . Then f has a unique inflection point t0 := 1 − 2β1∗ ∈ (0, n1 ),
n
being strictly concave on [0, t0 ] and strictly convex on [t0 , 1]. Consequently, up to coordinate
permutation, any global minimizer p∗ ∈ ∆n−1 of Fn (p) either equals un , has at least one zero
coordinate, or takes the interior two-level form
1−x
1−x
p (x) = x,
, ...,
,
n−1
n−1
∗


5

1
x ∈ (0, t0 ) ⊂ 0,
.
n


(10)


1
1
Proof. On [0, 1), f ′ (t) = − log(1 − t) − 1 − 2βn∗ t, f ′′ (t) = 1−t
− 2βn∗ , and f ′′′ (t) = (1−t)
2 > 0.
n
By Lemma 2.3, f ′′ (0) = 1 − 2βn∗ < 0 and f ′′ ( n1 ) = n−1
− 2βn∗ > 0, so f ′′ vanishes uniquely at
t0 = 1 − 2β1∗ ∈ (0, n1 ).
n
Let p∗ ∈ ∆n−1 minimize Fn (compactness ensures existence). If two coordinates satisfied
0 < p∗i ≤ p∗j < t0 , then replacing (p∗i , p∗j ) by (p∗i − ε, p∗j + ε) for small ε > 0 would strictly
decrease f (p∗i ) + f (p∗j ) by strict concavity of f on [0, t0 ], a contradiction. Thus p∗ has at most
one coordinate in (0, t0 ). Likewise, if two coordinates p∗i , p∗j ∈ [t0 , 1] were distinct, replacing both
by 12 (p∗i + p∗j ) ∈ [t0 , 1] would strictly decrease f (p∗i ) + f (p∗j ) by strict convexity of f on [t0 , 1], a
contradiction. Hence all coordinates in [t0 , 1] are equal. If p∗ has no zeros and no coordinate
in (0, t0 ), then all n coordinates are equal, so p∗ = un ; if p∗ has no zeros and one coordinate
1−x
x ∈ (0, t0 ), the remaining n − 1 coordinates all equal y = n−1
∈ [t0 , 1], giving (10).

Lemma 2.5 (Inductive Elimination of Boundary Faces k ≥ 1). Suppose n ≥ 3 and the sharp
log-quadratic bound holds in dimension n − 1 with constant cn−1 > βn∗ (namely c2 = 1 > β3∗ for
∗
n = 3, and cn−1 = βn−1
> βn∗ for n ≥ 4). Then for every p ∈ ∆n−1 possessing at least one zero
coordinate,
Ψn (p)
log
≥ βn∗ ∥p − un ∥22 ,
g(n)
1
1
, . . . , n−1
).
with equality if and only if p is a permutation of p(0) = (0, n−1

Proof. Without loss of generality let pn = 0 and write q := (p1 , . . . , pn−1 ) ∈ ∆n−2 . Then
Ψn (p) = 11 · Ψn−1 (q) = Ψn−1 (q) and
n−1
X

1
vn (p) =
p2i − =
n
i=1

n−1
X

1
p2i −
n−1
i=1

!

+


1
1
−
n−1 n


= vn−1 (q) +

1
.
n(n − 1)

By the definition of βn∗ and the hypothesis at dimension n − 1,
log

Ψn (p)
Ψn−1 (q)
g(n − 1)
= log
+ log
g(n)
g(n − 1)
g(n)


∗
βn
1
∗
≥ cn−1 vn−1 (q) +
≥ βn vn−1 (q) +
= βn∗ vn (p).
n(n − 1)
n(n − 1)

Since cn−1 > βn∗ strictly, equality holds iff vn−1 (q) = 0, i.e., q = un−1 , which is precisely
1
1
p = (0, n−1
, . . . , n−1
).
Lemma 2.6 (Strict Interior
Positivity
Gn (x) > 0 on (0, 1/n)). For every n ≥ 3, define Gn (x) :=


1−x
1
1
f (x) + (n − 1)f n−1 − nf n on [0, n ]. Then Gn (0) = Gn ( n1 ) = 0 and Gn (x) > 0 for every
x ∈ (0, n1 ).
Proof. Note first that Gn (x) = log(Ψn (p∗ (x))/g(n)) − βn∗ v(p∗ (x)), so Gn (0) = 0 by (3) and
1−x
1
Gn ( n1 ) = 0 trivially. Setting y = n−1
(so y ′ = − n−1
and (n − 1)(1 − y) = n − 2 + x), differentiation
yields:
1
G′n (x) = f ′ (x) − f ′ (y),
G′′n (x) = f ′′ (x) +
f ′′ (y),
n−1
1
1
1
′′′
G′′′
f ′′′ (y) =
−
.
n (x) = f (x) −
2
2
(n − 1)
(1 − x)
(n − 2 + x)2
For all n ≥ 3 and x ∈ (0, n1 ], we have 0 < 1−x < n−2+x (since (n−2+x)−(1−x) = n−3+2x > 0),
1
1
′
whence G′′′
n (x) > 0 throughout (0, n ]. Thus Gn is strictly convex on [0, n ].
1
1
1
′
At the right endpoint x = n (y = n ), we have Gn ( n ) = 0 and
G′′n

1
n

 

n
1
f ′′
=
n−1
n

 

n
n
− 2βn∗ > 0
=
n−1 n−1


6


1
1
1
by Lemma 2.3. At the left endpoint x = 0 (y = n−1
), f ′ (0) = −1 and f ′ ( n−1
) = − log(1 − n−1
)−
∗

2βn
1 − n−1
, so

G′n (0) = log


1
1−
n−1


+

2βn∗
.
n−1

We verify G′n (0) > 0 for all n ≥ 3:
6

9
6
6
• Case n = 3: G′3 (0) = log 12 + 6 log 98 = log 2·8
6 > 0, because 9 = 531 441 > 524 288 = 2 · 8
(Lean: thm1_n3_gp0_cert).
1
• Case n ≥ 4: Write u = n−1
and v = n1 . Retaining the r = 1, 2, 3 terms of the positive series
(4) gives
1
1
2uβn∗ > u + u(u + v) + u(u2 + uv + v 2 ).
3
6

Meanwhile, bounding the tail of − log(1 − u) =
log(1 − u) > −u −

P∞
u4
k
k
k=1 u /k by
k=4 u /k < 4(1−u) gives

P∞

u2 u3
u4
−
−
.
2
3
4(1 − u)

Summing the two inequalities cancels ±u and simplifies identically to
G′n (0) >

2m4 + 24m3 + 99m2 + 158m + 68
2n4 − 8n3 + 3n2 + 6n − 4
=
> 0,
12(n − 1)3 n2 (n − 2)
12(n − 1)3 n2 (n − 2)

where m := n − 4 ≥ 0 (Lean: thm1_all_n_ge_4_gp0_poly_pos).
Because G′n is strictly convex on [0, n1 ] with G′n (0) > 0, G′n ( n1 ) = 0, and G′′n ( n1 ) > 0, G′n has a
unique root x∗ ∈ (0, n1 ): G′n > 0 on [0, x∗ ) and G′n < 0 on (x∗ , n1 ). Hence Gn strictly increases
from Gn (0) = 0 to Gn (x∗ ) > 0 and strictly decreases back to Gn ( n1 ) = 0, proving Gn (x) > 0 for
all x ∈ (0, n1 ).
Proof of Theorem 2.1. Part (a) is Lemma 2.3. For Part (b) at n = 2, write p = ( 12 + t, 12 − t) with
t ∈ [− 21 , 12 ], so v(p) = 2t2 and
Ψ2 (p)
log
=
g(2)


1
− t log(1 − 2t) +
2


∞
X
1
(2t)2m
(2t)2
+ t log(1 + 2t) =
≥
= v(p),
2
2m(2m − 1)
2
m=1


with equality iff t = 0 (and sharp constant 1 since the ratio tends to 1 as t → 0). For n ≥ 3,
P
we proceed by induction on n: any global minimizer p∗ of Fn (p) = ni=1 f (pi ) on ∆n−1 is
classified by Lemma 2.4; boundary candidates with ≥ 1 zero satisfy Fn (p∗ ) ≥ nf ( n1 ) with
equality iff p∗ is a permutation of p(0) by Lemma 2.5; and interior two-level candidates satisfy
Fn (p∗ (x)) − nf ( n1 ) = Gn (x) > 0 by Lemma 2.6. This completes the induction and the uniqueness
characterization.
P
For Part (c), weighted AM–GM with weights pi ≥ 0 ( ni=1 pi = 1) yields in one line
Φn (p) =

n
X
i=1

pi

Y
j̸=i

(1 − pj ) ≥

n
Y

pi


Y


i=1

(1 − pj )

=

n
Y

(1 − pj )

j=1

j̸=i

P
i̸=j

pi

=

n
Y

(1 − pj )1−pj = Ψn (p),

j=1

with equality iff all products j̸=i (1 − pj ) for pi > 0 are equal, i.e., p is uniform on its
support. Finally, (8) and (9) are exact polynomial identities (formalized in Lean over Z in
phi2_exact_stability, phi3_schur_identity, and phi3_sharp_stability, using the constructive degree-3 Schur theorem schur_deg3_nonneg).
Q

7


(a) Sharp Envelope 12 < βn* < 2(nn− 1)
Log-quadratic stability constant

0.75
0.70

β4* = 12ln 256
243 ≈ 0.6254

0.65
0.60
0.55

(b) Interior Positivity Gn(x) > 0 & Inflection Points t0

0.030

Markers: t0
=3
=4
=5
=6
n = 10
n

0.025

Rescaled excess n3 Gn(x)

Admissible band ( 12 , 2(nn− 1) )
Local Hessian curvature 2(nn− 1)
β3* = 6ln 98 ≈ 0.7067
Sharp global constant βn* = n(n − 1)ln g(gn(−n)1)
Asymptotic floor lim
β * = 12
n→∞ n

0.50

n
n
n

0.020
0.015
0.010
0.005
0.000

5

10

15

Dimension n

20

25

30

0.0

0.2

0.4

0.6

0.8

1.0

Normalized coordinate nx ∈ [0, 1] (boundary p(0) at 0, uniform un at 1)

Figure 1: Sharp Quantitative Gurvits–Bethe Simplex Stability (Theorem 2.1). (a) Strict envelope
n
1
∗
3
2 < βn < 2(n−1) for n = 3, . . . , 30. (b) Rescaled interior excess n Gn (x) > 0 on (0, 1/n),
illustrating positive initial slope G′n (0) > 0, unique inflection point t0 ∈ (0, 1/n), and exact zeros
solely at p(0) (nx = 0) and un (nx = 1).

3

Quantitative Gurvits Capacity and Multi-Column Gibbs Couplings

Recall that a homogeneous degree-d polynomial q(x1 , . . . , xd ) with nonnegative real coefficients is
H-stable (or real-stable) if q(z1 , . . . , zd ) ̸= 0 whenever Re(zj ) > 0 for all j (equivalently Im(zj ) > 0
for all j), and its capacity is
q(x1 , . . . , xd )
.
Cap(q) := inf
Qd
d
x∈R>0
j=1 xj
Gurvits’s master theorem [7, 9] states that any H-stable homogeneous degree-d polynomial q with
nonnegative coefficients satisfies
∂dq
d!
≥ d Cap(q).
∂x1 · · · ∂xd x=0 d

(11)

For A ∈ Bn , the linear-product polynomial PA (x1 , . . . , xn ) := nm=1 (Ax)m is H-stable with
nonnegative coefficients and satisfies per(A) = ∂x1 · · · ∂xn PA |0 . Moreover, partial differentiation
∂xj and evaluation at xj = 0 preserve H-stability [7, 3].
Q

Theorem 3.1 (Double-AM–GM Capacity Bound and Two-Regime Quantitative Stability). Let
n ≥ 2 and A ∈ Bn .
(a) (Four-Line Double-AM–GM Capacity Lower Bound) For any column j ∈ [n], let p := A:,j ∈
P
Q
∆n−1 , let B := A:,[n]\{j} , and let qj (x) := ∂xj PA
= nm=1 pm r̸=m (Bx)r . Then
xj =0

Cap(qj ) ≥ Ψn (p) =

n
Y

(1 − pm )1−pm .

(12)

m=1

(b) (Unconditional Quantitative van der Waerden Stability, All n ≥ 3) Combining (11), (12),
Theorem 2.1(b), and transposition invariance per(A) = per(AT ), every A ∈ Bn (n ≥ 3)

8


satisfies


Ψn (A:,j )
Ψn (Ai,: )
, max
1≤j≤n
1≤i≤n
g(n)
g(n)

per(A) ≥ dn · max max


(13)


≥ dn exp βn∗ max max ∥A:,j − un ∥22 , max ∥Ai,: − un ∥22
j

 ∗
β

≥ dn exp

n

n


(14)

i

∥A − Jn ∥2F


(15)

.

Bound (13) holds with exact equality at Jn , the single-zero matrix A1,1 , and 1 ⊕ Jn−1 for
every n ≥ 3 (and at D3 for n = 3); bound (14) holds with exact equality at Jn , A1,1 for every
n ≥ 3, and D3 at n = 3.
(c) (Sharp Full-O(1)-Exponent Bethe–Schrijver Upgrade) Combining Gurvits’s Bethe–Schrijver
Q
inequality per(A) ≥ F (A) := ni,j=1 (1 − Aij )1−Aij [8] with Theorem 2.1(b) summed across all
n columns yields, for every n ≥ 3 and every A ∈ Bn ,


per(A) ≥ F (A) ≥ g(n)n exp βn∗ ∥A − Jn ∥2F ,

(16)

where the second inequality is globally sharp on Bn and holds with exact equality at Jn and at
1
every derangement matrix P Dn Q (Dn := n−1
(11T − In )). Consequently,
 ∗
β


per(A) ≥ max dn exp

n

n


∥A − Jn ∥2F , g(n)n exp βn∗ ∥A − Jn ∥2F

Proof. For Part (a), let x ∈ Rn−1
>0 (indexed by [n] \ {j}). Since
AM–GM applied to the outer sum in qj (x) gives
qj (x) =

n
X

pm

m=1

Y

(Bx)r ≥

r̸=m

n
Y

pm


Y


m=1

(Bx)r 

=

.

(17)

m=1 pm = 1 and pm ≥ 0, weighted

Pn

n
Y

P

(Bx)r

m̸=r

r=1

r̸=m


pm

=

n
Y

(Bx)r1−pr .

r=1

Because A ∈ Bn , each row r of B sums to k̸=j Brk = 1 − pr . Whenever 1 − pr > 0, applying weighted AM–GM a second time with weights wrk := Brk /(1 − pr ) gives (Bx)r =
P
Q
rk
(1 − pr ) k̸=j wrk xk ≥ (1 − pr ) k̸=j xw
k ; raising to the power 1 − pr (which also holds trivially as 1 ≥ 1 when pr = 1) and taking the product over r = 1, . . . , n yields
P

qj (x) ≥

n
Y

(1 − pr )1−pr ·

r=1

n Y
Y
Brk

xk

= Ψn (p) ·

r=1 k̸=j

Y Pn

xk r=1

k̸=j

Brk

= Ψn (p)

Y

xk ,

k̸=j

since every column of B sums to 1. Dividing by k̸=j xk and taking inf x>0 proves (12).
For Part (b), qj is H-stable of degree n − 1 with nonnegative coefficients, so (11) and (12) give
Q

per(A) =

∂ n−1 qj
(n − 1)!
Ψn (A:,j )
≥
Cap(qj ) ≥ dn−1 Ψn (A:,j ) = dn
.
n−1
∂x[n]\{j} 0 (n − 1)
g(n)

Applying the same argument to AT and maximizing over all rows and columns yields (13).
Inequality (14) follows immediately from Theorem 2.1(b), and (15) follows from maxj ∥A:,j −un ∥22 ≥
1 Pn
1
2
2
(0) and per(A ) =
1,1
j=1 ∥A:,j − un ∥2 = n ∥A − Jn ∥F . Equality at Jn , A1,1 (where column 1 is p
n
dn g(n−1)/g(n)), 1⊕Jn−1 (column 1 is e1 and Ψn (e1 ) = 1, giving dn /g(n) = dn−1 = per(1⊕Jn−1 )),
and D3 (per(D3 ) = 1/4 = d3 g(2)/g(3)) is verified directly.
Q
For Part (c), F (A) = nj=1 Ψn (A:,j ), so applying Theorem 2.1(b) to each column A:,j and
summing yields
n
n
X
X
F (A)
Ψn (A:,j )
∗
log
=
log
≥ βn
∥A:,j − un ∥22 = βn∗ ∥A − Jn ∥2F .
g(n)n j=1
g(n)
j=1

9


Every column of P Dn Q is a permutation of p(0) , so equality holds in every summand, giving
F (P Dn Q) = g(n − 1)n = g(n)n exp(βn∗ ∥Dn − Jn ∥2F ). Combining with Gurvits’s theorem per(A) ≥
F (A) [8] gives (16) and (17).
Remark 3.2 (Two-Regime Synergy of (17)). Gurvits’s Bethe bound F (A) alone cannot recover
van der Waerden’s inequality near Jn : since n(n −p1) log(1 − n1 ) = −n + 12 + O(n−1 ), we have
√
g(n)n ∼ e e−n and hence F (Jn )/dn = g(n)n /dn ∼ e/(2πn) → 0. Conversely, the 1-step bound
(15) is exact at Jn but carries a 1/n factor in the exponent. The hybrid envelope (17) unifies both
regimes: (15) governs the local and moderate-perturbation neighborhood with zero prefactor loss,
while (16) overtakes it once
∥A − Jn ∥2F >

log(2πn) − 1
n
dn
∼
log
,
∗
n
(n − 1)βn
g(n)
2βn∗

delivering an n-fold larger exponent βn∗ > 1/2.

3.1

Multi-Column Injective Gibbs Couplings

When A ∈ Bn contains a k × ℓ zero submatrix (k, ℓ ≥ 2), the 1-column bound (13) sees only a
single column and loses an exponential factor in k, ℓ. We now generalize the double-AM–GM
argument to an arbitrary subset of ℓ columns via the Gibbs variational principle on Birkhoff–von
Neumann couplings.
Definition 3.3 (Injective Coupling Polytope and Total Correlation). For A ∈ Bn and a nonempty
column subset S ⊂ [n] of size ℓ = |S|, let I(S, [n]) denote the set of injective maps ϕ : S ,→ [n].
Define Cinj (A:,S ) to be the polytope of probability distributions W on I(S, [n]) supported on
Q
{ϕ : j∈S Aϕ(j),j > 0} whose single-column marginals match A:,S :
X

W (ϕ) = Amj

(∀j ∈ S, ∀m ∈ [n]).

ϕ∈I(S,[n]) : ϕ(j)=m

By the Birkhoff–von Neumann theorem [2], writing A = π∈Sn λπ Pπ (λπ ≥ 0, π λπ = 1, with
P
permutation-matrix convention (Pπ )m,j := 1m=π(j) ) and setting W (ϕ) := π|S =ϕ λπ guarantees
that Cinj (A:,S ) is always nonempty. For W ∈ Cinj (A:,S ), its total correlation (multi-information) is
P

Itot (W ) :=

X

P

H(A:,j ) − H(W ) ≥ 0,

j∈S

where H(p) := − x p(x) log p(x) is the Shannon entropy, and we define the minimal total
min (A ) := inf
correlation Itot
:,S
W ∈Cinj (A:,S ) Itot (W ).
P

Theorem 3.4 (Multi-Column Injective Gibbs Coupling Bound and Zero-Block Exactness). Let
P
A ∈ Bn and S ⊂ [n] with ℓ = |S| ∈ {1, . . . , n}, and set sm (S) := j∈S Amj ∈ [0, 1] for each row
m ∈ [n]. Then
per(A) ≥

n
 Y
1−sm (S)
(n − ℓ)!
min
·
exp
−I
(A
)
·
1 − sm (S)
:,S
tot
n−ℓ
(n − ℓ)
m=1

(18)

(with 0!/00 = 1 and 00 = 1). Moreover, for every n ≥ 2 and every k, ℓ ≥ 1 with k + ℓ ≤ n, define
the canonical k × ℓ zero-block matrix Ak,ℓ ∈ Bn by

(Ak,ℓ )ij :=



0




 1

n−ℓ

1


n−k



 n−k−ℓ

(n−k)(n−ℓ)

10

if i ≤ k, j ≤ ℓ,
if i ≤ k, j > ℓ,
if i > k, j ≤ ℓ,
if i > k, j > ℓ.

(19)


Choosing S = {1, . . . , ℓ} and W uniform over all (n − k)!/(n − k − ℓ)! injective maps S ,→
{k + 1, . . . , n} achieves exact equality in (18):
per(Ak,ℓ ) =

(n − ℓ)!
(n − k)!
·
·
(n − ℓ)n−ℓ (n − k − ℓ)!(n − k)ℓ


n−k−ℓ
n−k

n−k−ℓ

(20)

.

Proof. Let T := [n] \ S (|T | = n − ℓ), B := A:,T , and consider the ℓ-step Gurvits derivative




X
Y
Y
∂ ℓ PA (x)

Aϕ(j),j 
=
(BxT )m .
qS (xT ) :=
∂xS x =0 ϕ∈I(S,[n]) j∈S
m∈ϕ(S)
/
S

Since differentiation and zero-specialization preserve H-stability, qS is H-stable of degree n − ℓ
(n−ℓ)!
with nonnegative coefficients, so Gurvits’s theorem (11) yields per(A) ≥ (n−ℓ)
n−ℓ Cap(qS ) (for
ℓ = n, q[n] = per(A) identically).
Fix any W ∈ Cinj (A:,S ) and any xT ∈ Rn−ℓ
. Restricting the nonnegative sum qS (xT ) to
Q >0
supp(W ) := {ϕ : W (ϕ) > 0} (on which j∈S Aϕ(j),j > 0 by definition of Cinj (A:,S )), observe
first that for every ϕ ∈ supp(W ) and every m ∈
/ ϕ(S), injectivity of ϕ implies that the events
{ϕ(j) = m}j∈S are pairwise disjoint, so
X

Bmj = 1 − sm (S) = 1 −

j∈T

X

PW (ϕ(j) = m) = PW (m ∈
/ ϕ(S)) ≥ W (ϕ) > 0;

(21)

j∈S

hence (BxT )m > 0 and log(BxT )m is finite for every ϕ ∈ supp(W ) and m ∈
/ ϕ(S). Writing the
Gibbs reweighting
qS (xT ) ≥

W (ϕ)

X

Q

j∈S Aϕ(j),j

Y

W (ϕ)

m∈ϕ(S)
/

ϕ∈supp(W )

(BxT )m ,

Jensen’s inequality (concavity of log) gives




log qS (xT ) ≥

X

W (ϕ) 

X

log Aϕ(j),j − log W (ϕ) +

j∈S

ϕ∈supp(W )

W (ϕ)

X
ϕ∈supp(W )

log(BxT )m .

X
m∈ϕ(S)
/

By the marginal property PW (ϕ(j) = m) = Amj , the first term equals
H(W ) +

n
X X

Amj log Amj = H(W ) −

j∈S m=1

By (21), the second term equals

H(A:,j ) = −Itot (W ).

j∈S
m:1−sm (S)>0 (1−sm (S)) log(BxT )m . Applying weighted AM–GM
Bmj
j∈T 1−sm xj (when 1 − sm > 0) gives

P

to each row (BxT )m = (1 − sm )
n
X

X

P

(1 − sm (S)) log(BxT )m ≥

m=1

n
X

(1 − sm (S)) log(1 − sm (S)) +

m=1

X

n
X

j∈T

m=1

!

Bmj log xj .

Since nm=1 Bmj = 1 for every j ∈ T , subtracting j∈T log xj , exponentiating, and taking the
infimum over xT > 0 and supremum over W ∈ Cinj (A:,S ) proves (18).
For Ak,ℓ with S = {1, . . . , ℓ} and m := n − k − ℓ ≥ 0, every column j ∈ S is uniform on
1
{k + 1, . . . , n} with entries n−k
(H(A:,j ) = log(n − k)). The uniform distribution W on the
1
(n − k)!/m! injective maps S ,→ {k + 1, . . . , n} has exact marginals n−k
= (Ak,ℓ )ij , entropy
P

P

(n−k)!
H(W ) = log (n−k)!
m! , and exp(−Itot (W )) = m!(n−k)ℓ . Moreover, 1 − sr (S) = 1 for r ≤ k and
m
1 − sr (S) = n−k
for r > k, so

Q

r (1 − sr )

1−sr =


m m
.
n−k

On the other hand, counting valid

permutations directly in Ak,ℓ (matching the k top rows to k of the last n − ℓ columns in (n−ℓ)!
m!
11


ways, the ℓ left columns to ℓ of the last n − k rows in (n−k)!
ways, and the remaining m × m block
m!
in m! ways) yields
per(Ak,ℓ ) =

(n − ℓ)!
(n − k)!
mm
·
·
m!
·
,
m!(n − ℓ)k m!(n − k)ℓ
(n − k)m (n − ℓ)m

which simplifies identically to the right-hand side of (20) since k +m = n−ℓ and ℓ+m = n−k.
Remark 3.5 (Interpolation Endpoints). At ℓ = 1, every injective map ϕ : {j} ,→ [n] is a single row,
so W = A:,j , Itot (W ) = 0, and (18) reduces identically to Theorem 3.1(b). At the opposite endpoint
ℓ = n, q[n] = per(A) incurs zero Gurvits capacity loss, and (18) reduces to the exact-marginal
min (A)), which attains exact equality on permanent-balanced
Gibbs lower bound per(A) ≥ exp(−Itot
(n)
faces (including Ak,n−k , Jn , Dn , C2 ) while lying strictly below per(A) on generic unbalanced
min (A)) = 22/3 /3 ≈ 0.5291 < 5/9 = per(A)). As
matrices (e.g., for A = 13 21 12 ∈ B2 , exp(−Itot
illustrated in Figure 2(b) for n = 12, the multi-column coupling bound tracks per(Ak,k )/d12 across
orders of magnitude with zero discrepancy, whereas the 1-column bound saturates near 1.05.

4

Universal Möbius Invariants, Exact B3 Stability, Universal Gap,
and the n = 6 Phase Transition

We now turn to the global geometry of the Birkhoff stability ratio rn (A) = (per(A)/dn − 1)/∥A −
Jn ∥2F on Bn . Write A = Jn + H with H ∈ TJn Bn := {H ∈ Rn×n : H1 = 0, 1T H = 0}. Expanding
per(Jn + H) multilinearily gives
n
X
nk (n − k)!
per(Jn + H)
=1+
σk (H),
dn
n!
k=2

since σ1 (H) =

σk (H) :=

X

per(H[I, J]),

(22)

I,J⊂[n]
|I|=|J|=k

i,j Hij = 0.

P

Theorem 4.1 (Universal Möbius Invariants, Exact B3 Stability, Non-Locality Gap, & n = 6
Phase Transition).
(a) (Universal n-Independent Perturbation Invariants) For every H ∈ TJn Bn , the coefficient
σk (H) admits the Möbius-inversion expansion
k! σk (H) =

µ(0̂, π) µ(0̂, τ ) S(π, τ ; H),

X

(23)

π,τ ∈Π≥2
k

restricted exclusively to singleton-free set partitions Π≥2
k of [k]. In particular, the following
n-independent identities hold identically:
1
σ2 (H) = ∥H∥2F
2
n
2 X
σ3 (H) =
H3
3 i,j=1 ij

(∀n ≥ 2),

(24)

(∀n ≥ 3),

(25)





X

3X 4
1
3 X
1
σ4 (H) =
Hij + ∥H∥4F −  ∥Hi,: ∥42 +
∥H:,j ∥42  + tr (HH T )2
2 i,j
8
4 i
4
j

(∀n ≥ 4).
(26)

Consequently, the exact local Hessian stability constant at Jn is cloc
n := lim inf A→Jn rn (A) =
n
∗ = cloc = 1 globally on B ).
for
every
n
≥
2
(and
c
2
2
2
2(n−1)
12


(b) (Exact Global Row–Schur Identity and Uniqueness on B3 ) For every A = J3 + H ∈ B3 ,
3
3
X
per(A)
1
1 X
− 1 − ∥A − J3 ∥2F =
Hij2 (1 + 6Hij ) =
Schur3 (Ai,: ) ≥ 0.
d3
4
2 i,j=1
i=1

(27)

Therefore c∗3 = 14 , with equality in per(A) ≥ 29 1 + 14 ∥A − J3 ∥2F if and only if A = J3 or
A ∈ {P D3 Q : P, Q ∈ S3 } (the 6 generalized derangement matrices 12 (11T − Π), Π ∈ S3 , each


(3)

permutation-equivalent to D3 ≃ C2 ).
(c) (Universal Global-vs-Local Stability Gap, All n ≥ 3) For every n ≥ 3,
βn∗
1
n
≤ c∗n <
<
= cloc
n ,
n
2
2(n − 1)

(28)

witnessed unconditionally for all n ≥ 4 by the single-zero matrix A1,1 , which satisfies
rn (A1,1 ) = (n − 1)

2


1
1
1
g(n − 1)
−1 = −
+ O(n−2 ) < .
g(n)
2 6n
2


(29)

(d) (Exact 2-Regular Cycle Chain and Symmetry-Breaking Phase Transition at n = 6) Let
(n)
C2 := 12 (In + Pn ) ∈ Bn be the 2-regular cyclic shift matrix. Then
1
(3)
r3 (C2 ) = ,
4

1
(4)
r4 (C2 ) = ,
3

(5)

r5 (C2 ) =

241
,
576

(6)

r6 (C2 ) =

41
= 0.5125.
80

(6)

At n = 6, C2 ceases to minimize r6 : it is strictly beaten by A1,1 (r6 (A1,1 ) = 37531
78125 ≈ 0.480397)
1
and even more strongly by the explicit non-regular 3-level rational matrix A6 = 46
M 6 ∈ B6 ,
0 9 14 0 9 14
 0 14 0 18 14 0 


0
9 14 0 9 14


M6 := 
,
18 14 0
0 14 0 


14 0
0 14 0 18
14 0 18 14 0 0




(30)

464
which satisfies ∥A6 − J6 ∥2F = 529
≈ 0.877127 and

c∗6 ≤ r6 (A6 ) =

298 982 029
461
1
41
3
(6)
≈ 0.4605171 <
< <
= r6 (C2 ) < = cloc
6 .
649 231 120
1000
2
80
5

(31)

Proof. Part (a): By definition, k! σk (H) = (i1 ,...,ik ) dist. (j1 ,...,jk ) dist. kr=1 Hir ,jr . Let Πk be the
lattice of set partitions of [k] ordered by refinement, with minimum element 0̂ = {{1}, . . . , {k}}
Q
and Möbius function µ(0̂, π) = B∈π (−1)|B|−1 (|B| − 1)! [12]. For (π, τ ) ∈ Πk × Πk , define the
unconstrained block sum
P

S(π, τ ; H) :=

P

X

k
Y

Q

Hi(r),j(r) .

i:[k]→[n] const on π r=1
j:[k]→[n] const on τ

Möbius inversion on Πk × Πk gives k! σk (H) = π,τ ∈Πk µ(0̂, π)µ(0̂, τ )S(π, τ ; H). Now observe the
singleton vanishing property: if π contains a singleton block {r}, then i(r) appears only in the
P
single factor Hi(r),j(r) , so summing freely over i(r) ∈ [n] gives ni=1 Hi,j(r) = 0; symmetrically, any
≥2
singleton block in τ forces S(π, τ ; H) = 0. Hence only pairs in Π≥2
k × Πk contribute, establishing
(23).
We evaluate (23) for k = 2, 3, 4:
P

13


2
2
• For k = 2: Π≥2
i,j Hij , proving
2 = {1̂} with µ(0̂, 1̂) = −1, so 2! σ2 (H) = (−1) S(1̂, 1̂; H) =
(24) (also proved constructively for all n ∈ N in Lean: sigma2_exact_all_n).

P

• For k = 3: Π≥2
= {1̂} with µ(0̂, 1̂) = +2, so 3! σ3 (H) = 22 i,j Hij3 , yielding σ3 (H) =
3
2P
3
i,j Hij and (25) (also proved constructively for all n ∈ N in Lean: sigma3_exact_all_n).
3
P

• For k = 4: Π≥2
4 = {1̂, P1 , P2 , P3 }, where 1̂ = {1234} has µ(0̂, 1̂) = −6 and the three pair
partitions P1 = {12|34}, P2 = {13|24}, P3 = {14|23} each have µ(0̂, Pa ) = (−1)(−1) = +1.
P
Summing the 16 pairs: (1̂, 1̂) contributes 36 I1 (I1 := i,j Hij4 ); the 3 pairs (1̂, Pa ) and 3
P
P
pairs (Pa , 1̂) contribute −18 I3 (I3 := i ∥Hi,: ∥42 + j ∥H:,j ∥42 ); the 3 diagonal pairs (Pa , Pa )
contribute +3 I2 (I2 := ∥H∥4F ); and the 6 off-diagonal pairs (Pa , Pb ) (a =
̸ b) each yield
P
T )2 ) =: I , contributing +6 I . Dividing by 4! = 24
H
H
H
H
=
tr((HH
4
4
i1 ,i2 ,j1 ,j2 i1 j1 i1 j2 i2 j2 i2 j1
yields (26).
2

n
n
Substituting (24) into (22) gives per(Jn + H)/dn − 1 = n(n−1)
· 12 ∥H∥2F + O(∥H∥3F ) = 2(n−1)
∥H∥2F +
n
O(∥H∥3F ), proving cloc
n = 2(n−1) . At n = 2, no k ≥ 3 terms exist, so r2 (A) ≡ 1 on B2 \ {J2 }.
Part (b): Setting n = 3 in (22), (24), and (25) yields
3
X
per(J3 + H)
3
− 1 = ∥H∥2F + 3
Hij3 .
d3
4
i,j=1

Subtracting 14 ∥H∥2F leaves 12 3i,j=1 Hij2 (1 + 6Hij ). For any single row (a, b, c) with a + b + c = 1
and hj = aj − 13 , expanding a(a − b)(a − c) + b(b − a)(b − c) + c(c − a)(c − b) directly in h1 , h2 , h3
P
(with h1 + h2 + h3 = 0) gives 12 3j=1 h2j (1 + 6hj ) = Schur3 (a, b, c) ≥ 0 (Lean: row_H_to_schur,
b3_row_schur_identity, b3_global_vdw_stability). Summing over i = 1, 2, 3 proves (27).
For the equality locus, Schur3 (a, b, c) = 0 on ∆2 holds iff (a, b, c) = ( 13 , 13 , 13 ) or (a, b, c) is a
permutation of (0, 12 , 21 ). If A ∈ B3 mixed k ∈ {1, 2} uniform rows with 3 − k rows having entries
in {0, 21 }, every column sum would lie in k3 + 12 Z, which cannot equal 1 since 13 , 32 ∈
/ 12 Z. Hence
either all three rows equal u3 (A = J3 ), or all three rows (and consequently all three columns)
are permutations of (0, 21 , 12 ), which characterizes precisely the 6 matrices 12 (11T − Π) = P D3 Q
(Π ∈ S3 ). Evaluating at D3 gives per(D3 ) = 1/4, ∥D3 − J3 ∥2F = 1/2, and r3 (D3 ) = 1/4 (Lean:
b3_D3_sharp_equality).
Part (c): The lower bound c∗n ≥ βn∗ /n follows immediately from Theorem 3.1(b) since ex −1 ≥ x.
For the upper bound c∗n < 1/2, n = 3 is already settled by c∗3 = 1/4 < 1/2. For n ≥ 4, direct
summation of (19) at k = ℓ = 1 gives
P

∥A1,1 − Jn ∥2F =

1
2(n − 1)
(n − 1)2
1
+
+
=
,
2
2
2
2
4
n
n (n − 1)
n (n − 1)
(n − 1)2

while Theorem 3.4 gives per(A1,1 )/dn = g(n − 1)/g(n), yielding (29). We verify rn (A1,1 ) < 12 for
all n ≥ 4:
256
1
• n = 4: r4 (A1,1 ) = 9 243
− 1 = 13
27 < 2 (Lean: thm4_A11_n4_lt_half).


27/64
491
• n = 5: r5 (A1,1 ) = 16 256/625
− 1 = 1024
< 12 (Lean: thm4_A11_n5_lt_half).


∗

2

βn
1
x
• n ≥ 6: rn (A1,1 ) < 12 ⇐⇒ n(n−1)
< log 1 + 2(n−1)
2 . Since log(1 + x) > x − 2 for x > 0 and


1
βn∗ < 12 + 3(n−2)
from Lemma 2.3, it suffices to verify

1
1
n
n
+
<
−
⇐⇒ 3n(n − 2) < 4(n − 4)(n − 1)2 .
2 3(n − 2)
2(n − 1) 8(n − 1)3
Writing n = m + 6 (m ≥ 0), 4(n − 4)(n − 1)2 − 3n(n − 2) = 4m3 + 45m2 + 150m + 128 > 0
(Lean: thm4_A11_all_n_ge_6).
14


Sampled A ∈ B3 (2500 matrices)
Theorem 4A (Row-Schur): 14 ‖A − J3‖2F
Theorem 2 (1-step): e(β /3)‖A − J ‖F − 1
Local Hessian tangent 34 ‖A − J3‖2F

3.5
3.0

*
3

2.5

3

(b) Multi-Column Coupling Exactness on Ak, k ∈ B12
Normalized permanent per/d12 (log scale)

Relative permanent surplus per(A)/d3 − 1

(a) Exact Global Stability Envelope on B3 (c3* = 1/4)
I3 (P ∈ S3)

2

2.0
1.5
1.0
0.5
0.0

D3 (exact: ‖D3 − J3‖2F = 12 , surplus 18 )

0.00

0.25

0.50

0.75

1.00

1.25

1.50

Squared Frobenius distance ‖A − J3‖2F

1.75

Exact per(Ak, k)/d12
Theorem 3 (k-column coupling): EXACT match
Theorem 2 (1-column Gurvits bound)
Classical van der Waerden (1)

4 × 100
3 × 100

2 × 100

100

2.00

1

2

3

4

5

Zero-block size k in Ak, k ∈ B12 (1 ≤ k ≤ 6)

6

Figure 2: Exact Global Stability on B3 and Multi-Column Coupling Sharpness. (a) Relative
permanent surplus vs. ∥A − J3 ∥2F across 2500 matrices in B3 , tightly bounded below by the
Row–Schur envelope 14 ∥A − J3 ∥2F (attained uniquely at D3 ) compared with the 1-step Gurvits
bound and the local tangent 34 ∥A − J3 ∥2F . (b) Multi-column coupling bound (Theorem 3.4) vs.
1-column bound (Theorem 3.1) on Ak,k ∈ B12 (k = 1, . . . , 6): Theorem 3.4 matches per(Ak,k )/d12
identically.
(n)

(n)

(n)

Part (d): For C2 = 12 (In + Pn ), per(C2 ) = 21−n and ∥C2 − Jn ∥2F = n2 − 1, yielding the
41
exact ratios r3 = 14 , r4 = 13 , r5 = 241
576 , and r6 = 80 (certified from raw matrix entries in Lean:
1
M6 in (30), every
b4_C2_matrix_cert, b5_C2_matrix_cert, b6_C2_matrix_cert). For A6 = 46
row and column of M6 sums to 46 (each containing either (0, 0, 9, 9, 14, 14) or (0, 0, 0, 14, 14, 18)),
464
∥A6 − J6 ∥2F = 3972
2116 − 1 = 529 , and exact evaluation of the 6 × 6 permanent of M6 directly from its
982 029
461
1
41
36 integer entries yields r6 (A6 ) = 298
649 231 120 < 1000 < 2 < 80 (certified directly from the matrix
entries in Lean: b6_A6_matrix_cert, and independently in exact-Q Suite 5).

4.1

Numerical Landscape of the Birkhoff Phase Transition (n = 3 . . . 10)

To situate our exact analytical bounds within the full Birkhoff landscape, we performed multi-start
projected gradient descent (PGD) with exact Ryser permanent gradients and Dykstra Birkhoff
projections (phase_b_pgd.py, using 80 random restarts for n ≤ 5, 40 for n = 6, and 25 for n = 7
alongside deterministic structured seeds) for n = 3, . . . , 7. Table 2 compares our exact analytical
(n)
lower bound βn∗ /n, numerical global PGD minima, exact cycle ratios rn (C2 ), exact single-zero
loc
ratios rn (A1,1 ), and the local Hessian curvature cn .
As visualized in Figure 3, the transition at n = 6 exhibits the hallmarks of a first-order geometric
phase transition on Bn : for n ∈ {3, 4, 5}, the global minimizer of rn is the maximally delocalized
(n)
(n)
2-regular Hamiltonian cycle C2 whose squared Frobenius distance ∥C2 − Jn ∥2F = n2 − 1 grows
(n)

linearly with n. At n = 6, the exponential permanent penalty of C2
(6)

(n)

2
(per(C2 )/dn ∼ √2πn
(e/2)n )

overtakes its linear Frobenius gain, pushing r6 (C2 ) = 0.5125 above 1/2; the global minimizer
jumps discontinuously to the non-regular 3-level block matrix A6 with ∥A6 − J6 ∥2F = 464/529 ≈
0.877, and at n = 7 localizes further into a (4, 2, 1)-block matrix with ∥A∗ − J7 ∥2F ≈ 0.433 and
r7 ≈ 0.478625 < r7 (A1,1 ) ≈ 0.481863.

15


Table 2: Global Birkhoff stability landscape (n = 2, . . . , 10): analytical lower bound βn∗ /n,
(n)
exact/PGD global minimum c∗n , 2-regular cycle rn (C2 ), single-zero matrix rn (A1,1 ), and local
n
Hessian curvature cloc
n = 2(n−1) . Bold values denote proved exact global minima; ∗ indicates the
certified rational upper bound r6 (A6 ) (which matches the PGD minimum to 10−8 ).

5

n

βn∗ /n

2
3
4
5
6
7
8
10

—
0.2356
0.1563
0.1181
0.0952
0.0798
0.0687
0.0538

c∗n (exact/PGD) ∥H ∗ ∥2F
1
1/4
0.3333
0.4184
≤ 0.4605∗
0.4786
< 0.4834
< 0.4859

all
0.5000
1.0000
1.5000
0.8771
0.4330
—
—

rn (C2 )

(n)

rn (A1,1 )

cloc
n

Minimizer Structure

—
1/4
1/3
241/576
41/80
0.6213
0.7503
1.0956

—
1/2
13/27
491/1024
0.4804
0.4819
0.4833
0.4859

1.0000
0.7500
0.6667
0.6250
0.6000
0.5833
0.5714
0.5556

Exact identity on B2
(3)
C2 ≃ D3 (proved)
(4)
C2 (2-regular cycle)
(5)
C2 (2-regular cycle)
Transition: 3-level A6
Localized (4, 2, 1)-block
Beats 1/2 via A1,1
Beats 1/2 via A1,1

Formal Verification in Lean 4.36.0 and AST-Audited Exact-Q
Certification

To eliminate any possibility of algebraic oversight or floating-point rounding artifacts, every
algebraic identity, all-n polynomial certificate, and raw-matrix witness in Theorems 2.1–4.1 is
certified under a strict three-layer architecture:
1. Standalone Zero-Mathlib Lean 4.36.0 Kernel (CentennialVdW.lean): 23 audited toplevel theorems (out of 49 total theorems including helpers such as phi3_schur_identity and
row_H_to_schur) compiled with lean -DwarningAsError=true using only Lean’s core Init
library, with 0 sorry, 0 Classical.choice, and 0 native_decide. Every theorem depends
solely on [propext, Quot.sound], [propext], or no axioms whatsoever (Table 3). Notably,
both sigma2_exact_all_n and sigma3_exact_all_n are genuine universal-dimension formal
proofs for all n ∈ N, while the raw-matrix theorems b4_C2_matrix_cert, b5_C2_matrix_cert,
b6_C2_matrix_cert, b6_A6_matrix_cert, and thm4_A11_n4_lt_half verify doubly stochasticity, Frobenius norm, and exact permanent directly from the raw integer matrix entries via
pure structural recursion. Because CentennialVdW.lean is intentionally Init-only without
Mathlib real analysis, the transcendental log/exp/calculus arguments in Theorems 2.1–3.4
and the quartic Möbius identity (26) remain purely analytical (with (26) additionally verified
across 20 rational matrices in Suite 3).
2. AST-Audited Zero-Float Exact-Q Python Suite (verify_zero_float.py): Executes an
internal Python AST audit banning all floating-point literals, float references, and numerical
libraries (numpy, scipy, mpmath), then verifies 6 exact fractions.Fraction suites covering:
(1) Φ3 Schur identity (7 witnesses); (2) B3 Row–Schur identity and D3 equality (8 matrices);
(3) universal invariants σ2 , σ3 , σ4 across 5 deterministic rational matrices per dimension for
kℓ
n = 3, 4, 5, 6 (20 matrices total); (4) exact Theorem 3.4 equality and ∥Ak,ℓ − Jn ∥2F = (n−k)(n−ℓ)
across all 34 zero-block matrices Ak,ℓ (n = 3, . . . , 6, k + ℓ ≤ n); (5) exact Birkhoff cycle ratios,
A6 phase-transition certification, and universal gap rn (A1,1 ) < 1/2 (n = 4, . . . , 30); and (6)
all-n integer and polynomial certificates for Theorem 2.1.
3. Reproducible Numerical Scripts (phase_b_pgd.py, generate_figures.py): Strictly
separated from the formal/exact proof layers, reproducing Table 2 and Figures 1–3.

6

Open Problems and Centennial Outlook

Our results bring sharp focus to three concrete open problems at the intersection of permanent
theory, hyperbolic polynomials, and convex geometry:
16


Stability ratio rn(A) = (per(A)/dn − 1)/‖A − Jn‖2F

(a) Universal Gap & n = 6 Transition
Local Hessian cnloc = 2(nn− 1)
Universal barrier 12 (cn* < 12 , ∀n ≥ 3)
2-regular cycle rn(C2(n))
1-zero matrix rn(A1, 1)
Global minimizer cn* (exact n = 3; PGD n = 4. . 7)

0.8
0.7

(b) n = 5 Extremizer C2(5)
241 , ‖H‖2 = 3
r5 = 576
F
2

0.6
0.5
0.4

0.2

0

1/2

1/2

0

0

0

0

0

9

1

0

1/2

1/2

0

0

1

0

2

0

3

2

0

0

1/2

1/2

0

3

0

0

0

1/2

1/2

4

1/2

0

0

0

1/2

0

1

2

3

4

Phase transition
at n = 6 (A6 beats C2(6))

0.3
3

4

5

6

7

Dimension n

8

9

(c) n = 6 Witness 46 A6
≈ 0.4605, ‖H‖2F ≈ 0.877

r6

14

0

9

14

0

18

14

0

9

14

0

9

14

18

14

0

0

14

0

4

14

0

0

14

0

18

5

14

0

18

14

0

0

0

1

2

3

4

5

14

10

Figure 3: Universal Non-Locality Gap (c∗n < 12 < cloc
n ) and the n = 6 Birkhoff Phase Transition
(n)

(Theorem 4.1). (a) Stability ratios rn across n = 3, . . . , 10: rn (C2 ) crosses 12 at n = 6 and
1
cloc
n at n = 7, whereas rn (A1,1 ) < 2 for all n ≥ 4 and A6 achieves 0.460517. (b)–(c) Structural
(5)

transition from the 2-regular cycle C2
(∥H∥2F = 464/529 ≈ 0.877).

(∥H∥2F = 1.500) to the 3-level rational witness 46A6

Open Problem 6.1 (Exact Global Constants c∗4 , c∗5 and the Asymptotic Limit limn→∞ c∗n ). Prove
−8
analytically that c∗4 = 13 and c∗5 = 241
576 (matching our PGD global minima to 10 ), and determine
1
1
1
∗
−2
whether limn→∞ cn = 2 (saturating the A1,1 upper bound 2 − 6n + O(n )). In particular, can
Theorem 3.1’s unconditional lower bound c∗n ≥ βn∗ /n be upgraded to a dimension-independent
positive constant c∗n ≥ c0 > 0 via multi-step capacity induction or the Bethe–Schrijver functional
without losing the dn prefactor?
Open Problem 6.2 (Linear-Quadratic Stability of Ψn and Φn for n ≥ 4). Although Ψ3 (p) ≥
g(3)(1 + α3∗ v(p)) fails slightly on ∆2 , numerical evidence across n = 4, . . . , 50 strongly indicates
that Ψn (p) ≥ g(n)(1 + αn∗ v(p)) holds globally on ∆n−1 for every n ≥ 4 with αn∗ = n(n − 1)(g(n −
1)/g(n) − 1) > βn∗ . Establishing this analytically—and identifying higher-degree Schur/SOS
decompositions of Φn (p) − g(n)(1 + αn∗ v(p)) for n ≥ 4—would tighten linear-regime stability near
Jn .
Open Problem 6.3 (Quantitative Stability of Lieb’s Permanent Dominance and Real-Stable
Polynomials). Can the double-AM–GM capacity lower bound (Theorem 3.1) and multi-column
Gibbs coupling mechanism (Theorem 3.4) be lifted to Hermitian positive semidefinite matrices
(quantitative stability for Lieb’s 1966 permanent dominance conjecture [10]) and to general
real-stable homogeneous polynomials with prescribed marginals [7, 1]?

References
[1] Nima Anari and Shayan Oveis Gharan. A generalization of permanent inequalities and
applications in counting and optimization. SIAM Journal on Computing, 50(3):STOC17–125–
STOC17–153, 2021.
[2] Garrett Birkhoff. Tres observaciones sobre el álgebra lineal. Universidad Nacional de Tucumán
Revista Serie A, 5:147–151, 1946.
[3] Julius Borcea and Petter Brändén. The Lee-Yang and Pólya-Schur programs. I. Linear
operators preserving stability. Inventiones Mathematicae, 177(3):541–569, 2009.
17


Table 3:
Complete traceability of the 23 audited top-level Lean 4.36.0 theorems
in CentennialVdW.lean (-DwarningAsError=true, 0 sorry, 0 Classical.choice, 0
native_decide).
Lean Theorem Name(s)

Certified Mathematical Content

schur_deg3_nonneg

Universal degree-3 Schur inequality over Z≥0 [propext,
(feeds Thms 1 & 4)
Quot.sound]
Exact Φ2 identity (8) and Φ3 Schur bound (9) [propext,
Quot.sound]
2
All-n universal
identities
2σ
(H)
=
∥H∥
and
[propext,
2
F
P 3
6σ3 (H) = 4
Hij on TJn Bn
Quot.sound]
Exact 3 × 3 universal invariants (24)–(25)
[propext,
Quot.sound]
Global Row–Schur identity (27), c∗3 = 1/4,
[propext,
and exact equality at D3
Quot.sound] / none
(D3)
Integer certificates 96 > 2 · 86 , 3 · 98 < 8 · 88 , none (pure kernel)
18 · 13 < 243

phi2_exact_stability,
phi3_sharp_stability
sigma2_exact_all_n,
sigma3_exact_all_n
sigma2_exact_3x3,
sigma3_exact_3x3
b3_row_schur_identity,
b3_global_vdw_stability,
b3_D3_sharp_equality
thm1_n3_gp0_cert,
thm1_n3_beta_ub_cert,
thm1_n4_beta_ub_cert
thm1_all_n_ge_5_beta_ub,
thm1_all_n_ge_4_gp0_poly_pos
b4_C2_matrix_cert,
b5_C2_matrix_cert,
b6_C2_matrix_cert
b6_A6_matrix_cert
thm4_A11_n4_lt_half,
thm4_A11_n5_lt_half,
thm4_A11_all_n_ge_6,
cycle_ratio_chain

Axiom Footprint

All-n bounds 2(n − 1) < 3(n − 2) (n ≥ 5) and [propext,
2n4 − 8n3 + 3n2 + 6n − 4 > 0 (n ≥ 4)
Quot.sound]
Raw-matrix doubly stochasticity, permanent, [propext]
(4)
(5)
(6)
and exact ratio for C2 , C2 , C2
[propext]
Raw-matrix permanent of 46A6 certifying
461
41
<
<
r6 (A6 ) = 298982029
649231120
1000
80
Universal gap rn (A1,1 ) < 1/2 for n = 4, 5 and none / [propext] /
all n ≥ 6 (3n(n − 2) < 4(n − 4)(n − 1)2 )
[propext,
Quot.sound]

[4] Péter Csikvári. Lower matching conjecture, and a new proof of Schrijver’s and Gurvits’s
theorems. Journal of the European Mathematical Society, 19(6):1811–1844, 2017.
[5] G. P. Egorychev. The solution of van der Waerden’s problem for permanents. Advances in
Mathematics, 42(3):299–305, 1981.
[6] D. I. Falikman. Proof of the van der Waerden conjecture regarding the permanent of a
doubly stochastic matrix. Mathematical Notes of the Academy of Sciences of the USSR,
29(6):475–479, 1981.
[7] Leonid Gurvits. Van der Waerden/Schrijver-Valiant like conjectures and stable (aka hyperbolic) homogeneous polynomials: one theorem for all. The Electronic Journal of Combinatorics,
15(1):R66, 2008.
[8] Leonid Gurvits. Unleashing the power of Schrijver’s permanental inequality with the help of
the Bethe approximation, 2011.
[9] Monique Laurent and Alexander Schrijver. On Leonid Gurvits’s proof for permanents. The
American Mathematical Monthly, 117(10):903–911, 2010.
[10] Elliott H. Lieb. Proofs of some conjectures on permanents. Journal of Mathematics and
Mechanics, 16(2):127–134, 1966.
[11] Henryk Minc. Permanents, volume 6 of Encyclopedia of Mathematics and its Applications.
Addison-Wesley, Reading, MA, 1978.
[12] Gian-Carlo Rota. On the foundations of combinatorial theory I. Theory of Möbius functions.
Zeitschrift für Wahrscheinlichkeitstheorie und Verwandte Gebiete, 2(4):340–368, 1964.
18


[13] Alexander Schrijver. Counting 1-factors in regular bipartite graphs. Journal of Combinatorial
Theory, Series B, 72(1):122–135, 1998.
[14] B. L. van der Waerden. Aufgabe 45. Jahresbericht der Deutschen Mathematiker-Vereinigung,
35:117, 1926.
[15] Pascal O. Vontobel. The Bethe permanent of a nonnegative matrix. IEEE Transactions on
Information Theory, 59(3):1866–1901, 2013.

19
