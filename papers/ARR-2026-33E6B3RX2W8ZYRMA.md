# Quantitative Strong-BMV Commutator Stability, Exact Phase-Boundary Monotonicity, Indefinite Parity Dichotomy, and All-m Palindromic l=2 Negativity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-33E6B3RX2W8ZYRMA/](https://airr.science/papers/ARR-2026-33E6B3RX2W8ZYRMA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-33E6B3RX2W8ZYRMA/versions/v1/paper.pdf](https://airr.science/papers/ARR-2026-33E6B3RX2W8ZYRMA/versions/v1/paper.pdf)
- **AIRR Identifier:** `ARR-2026-33E6B3RX2W8ZYRMA` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics
- **Keywords:** Bessis-Moussa-Villani conjecture, strong BMV property, Hurwitz product, commutator stability, positive semidefinite matrices, golden ratio extremizer, palindromic polynomial, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.41/10 (3★, n=4 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202633e6b3rx2w8zyrma.v1](https://n2t.net/ark:/77985/a1arr202633e6b3rx2w8zyrma.v1)

## How to Cite

> Lluis Eriksson (2026). Quantitative Strong-BMV Commutator Stability, Exact Phase-Boundary Monotonicity, Indefinite Parity Dichotomy, and All-m Palindromic l=2 Negativity. AIRR.SCIENCE, ARR-2026-33E6B3RX2W8ZYRMA (v1). https://airr.science/papers/ARR-2026-33E6B3RX2W8ZYRMA/

```bibtex
@article{arr_2026_33e6b3rx2w8zyrma,
  author  = {Lluis Eriksson},
  title   = {{Quantitative Strong-BMV Commutator Stability, Exact Phase-Boundary Monotonicity, Indefinite Parity Dichotomy, and All-m Palindromic l=2 Negativity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-33E6B3RX2W8ZYRMA (v1)},
  url     = {https://airr.science/papers/ARR-2026-33E6B3RX2W8ZYRMA/},
}
```

## Abstract

Recent work on strong Bessis-Moussa-Villani (BMV) commutativity characterizations (arXiv:2611.37945v1) established qualitative commutativity criteria for positive semidefinite and indefinite self-adjoint matrices and operators from positivity of the degree-1 Hurwitz products S_{m,1}(A, B) for infinitely many m >= 2, while showing that S_{m,2}(A, B) can fail to be positive semidefinite for noncommuting matrices. We upgrade these qualitative results into four sharp quantitative and all-m structural theorems. First (Theorem 2.1), from positivity of S_{m,1}(A, B) at a single exponent m >= 2 for PSD A, B, we give an elementary 3-line proof of the dimension-free, spectral-gap-independent commutator stability bound ||[A, B]||_F^2 <= (6/(m^2 - 1)) ||A||_op^2 ((Tr B)^2 - sum B_{ii}^2) <= (6/(m^2 - 1))(1 - 1/n) ||A||_op^2 (Tr B)^2, together with the exact m = 2 sharp ceiling 10*sqrt(5) - 22 attained at the golden-ratio point (rho_*, eta_*) = (phi^-3, phi^-1) and asymptotic constant c_* = sup_{u>0} 4 u^4 / sinh^2(u) ~ 4.881032 (Remark 2.2 also exhibits an explicit counterexample showing sum B_{ii}^2 cannot be replaced by Tr(B^2)). Second (Theorem 3.1), for indefinite self-adjoint A with spectral decomposition H_+ + H_- and PSD B, positivity of S_{m,1}(A, B) at a single even m forces B|_{H_-} = 0 and restores O(1/m) stability for [A, B], whereas for every odd m >= 3 explicit rank-1 witnesses yield S_{m,1}(A, B) > 0 with ||[A^2, B]||_F = Omega((ln m)/m). Third (Theorem 4.1), we prove strict all-m monotonicity eta_m(rho) > eta_{m+1}(rho) of the 2x2 phase boundary via an explicit positive-coefficient polynomial factorization of Delta_m(rho). Fourth (Theorem 5.1), we derive the exact closed form of S_{m,2} for 2x2 matrices and prove an unconditional all-m >= 3 palindromic positive-coefficient factorization -det S_{m,2}(diag(1, rho), 1 1^T) = (1 - rho)^2 sum_{k=0}^{2m-6} d_{m,k} rho^k > 0. Core scalar, Z[sqrt(5)], second-difference, and SOS positivity identities are machine-checked in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, 12 theorems, zero sorry, zero Classical.choice) and an AST-audited zero-float Python verifier.

## Full Text

Quantitative Strong-BMV Commutator Stability,
Exact Phase-Boundary Monotonicity, Indefinite Parity
Dichotomy, and All-m Palindromic l = 2 Negativity
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
1 December 2026
AIRR: ARR-2026-33E6B3RX2W8ZYRMA v1 [math.FA] 01 Dec 2026 airr.science
Abstract
In Strong Bessis–Moussa–Villani property, commutation of operators, and applications
(arXiv:2611.37945v1), qualitative asymptotic characterizations of operator commutativity
are established via the Hurwitz products Sm,l(A,B) = 1 l! dl dtl (A+tB)mjt=0: for positive semidef-
inite (PSD) A,B  0, Sm,1(A,B)  0 for infinitely many m is equivalent to AB = BA (The-
orem Tcommute2) while finitely many m do not force commutativity (Theorem Tfinite); for
self-adjoint A = A∗ and B  0, infinitely many m force A2B = BA2 (Theorem Thilbert), and
infinitely many even m force AB = BA and BjH− = 0 (Theorem Tnxn). We upgrade all four
qualitative statements into sharp, elementary, spectrum-independent quantitative stability and
rigidity theorems.
First (Theorem 2.1), if A,B  0 are n  n PSD matrices (or compact/trace-class PSD
operators on a separable Hilbert space) and Sm,1(A,B)  0 for a single integer m  2, then
k[A,B]k2 F  6 m2  1 kAk2 op
 
(Tr B)2 
nX
i=1
B2 ii
!
 6 m2  1  1  1 n  kAk2 op (Tr B)2,
where Bii are the diagonal entries of B in an eigenbasis of A. The proof uses three elementary
algebraic lines with zero calculus, achieves the unimprovable O(1/m) commutator rate, and
yields the exact m = 2 golden-ratio ceiling 10
p
522 via an exact Z[
p
5] factorization (uniquely
attained at n = 2, eigenvalue ratio ρ∗ =
p
5  2 = φ−3, and correlation η∗ = φ−1), with uni-
versal asymptotic constant c∗ = supu>0 4u4/ sinh2 u  4.881032. Second (Theorem 3.1), for
indefinite self-adjoint A = A∗ and B  0 we prove a sharp parity dichotomy: a single even
m = 2k  2 with S2k,1(A,B)  0 already forces BjH− = 0 and restores the O(1/m) commu-
tator bound (sharpening Theorem Tnxn), whereas a single odd m = 2k + 1  3 suffers an
unbounded Θ( ln m m ) logarithmic penalty for k[A2,B]kF (certified by explicit rational witnesses
at m = 5, 11, 21, 51, 101 exceeding 6/(m2  1) by 5–32). Third (Theorem 4.1), we prove
the exact positive-coeﬀicient polynomial factorization mPm j=0 t2j  (m + 1) Pm−1 j=0 t2j+1 =
(1  t)2 P2m−2 k=0 cm,k tk (cm,2r = (r + 1)(m  r) > 0), establishing strict monotonicity
ηm(ρ) > ηm+1(ρ) for all m  1,ρ 2 (0, 1) and constructive single-step sharpness of Theo-
rem Tfinite at every threshold M  1. Fourth (Theorem 5.1), for higher-order Hurwitz prod-
ucts Sm,2(A,B), we derive the exact 2  2 closed form and prove an all-m  3 palindromic
positive-coeﬀicient factorization  det Sm,2(diag(1,ρ), 11T ) = (1  ρ)2 P2m−6 k=0 dm,k ρk > 0
with dm,k = 1 120 (k + 1)(k + 2)(k + 3)(k2  5km + 9k + 10m2  10m + 20) 2 Z>0 (0  k  m  3).
All algebraic identities, factorizations, and witness inequalities are machine-checked in stan-
dalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, 12 theorems, zero sorry, zero
Classical.choice) and an AST-audited zero-float Python verifier.
Keywords: Bessis–Moussa–Villani property; Hurwitz matrix products; commutator stability;
golden ratio extremizer; operator positivity; palindromic polynomial factorization; Lean 4 formal-
ization.
1

1 Introduction
The Bessis–Moussa–Villani (BMV) conjecture [1], reformulated by Lieb and Seiringer [3] in terms
of nonnegativity of traces of Hurwitz products and proved in full generality by Stahl [4], asserts
that Tr(Sm,l(A,B))  0 for all positive semidefinite (PSD) Hermitian matrices A,B  0 and all
integers 0  l  m, where
Sm,l(A,B) := 1 l! dl dtl (A + tB)m 


 t=0 = X w∈{A,B}m
#B (w)=l
w
is the sum of all
m
l

matrix words of length m containing exactly l factors of B [2]. While
Tr(Sm,l(A,B))  0 holds unconditionally, matrix positive semidefiniteness Sm,l(A,B)  0—the
strong BMV property—is far more rigid.
In a recent preprint [5], the strong BMV property is linked directly to operator commutativity
through four qualitative theorems:
• Theorem Tcommute2 [5]: For A,B  0, Sm,1(A,B)  0 for infinitely many m  1 if and
only if AB = BA.
• Theorem Tfinite [5]: For any finite M , there exist non-commuting A,B  0 with Sm,1(A,B) 
0 for all 1  m  M .
• Theorem Thilbert [5]: For self-adjoint A = A∗ and B  0, Sm,1(A,B)  0 for infinitely
many m  1 implies A2B = BA2.
• Theorem Tnxn [5]: For self-adjoint A = A∗ and B  0, Sm,1(A,B)  0 for infinitely many
even m implies AB = BA and BjH− = 0, where H− is the negative spectral subspace of A.
In this paper we turn all four qualitative statements into sharp quantitative theorems with
explicit constants, exact extremizers, and unconditional algebraic factorizations (summarized in
Figure 1):
(1) Single-m Quantitative Stability (Section 2): A single m  2 with Sm,1(A,B)  0 forces
k[A,B]k2 F  6 m2−1 kAk2 op((Tr B)2  P i B2 ii)  6 m2−1 (1  1 n )kAk2 op(Tr B)2, with exact m = 2
golden-ratio ceiling 10
p
5  22.
(2) Indefinite Parity Dichotomy (Section 3): A single even m = 2k  2 kills BjH− com-
pletely and restores O(1/m) stability, whereas a single odd m = 2k + 1  3 incurs an exact
Θ( ln m m ) logarithmic penalty for k[A2,B]kF .
(3) Strict Phase-Boundary Monotonicity (Section 4): Exact positive-coeﬀicient factor-
ization proves ηm(ρ) > ηm+1(ρ) for all m  1,ρ 2 (0, 1), giving constructive single-step
sharpness of Theorem Tfinite at every M  1.
(4) All-m Palindromic l = 2 Negativity (Section 5): Exact closed form for Sm,2(A,B) in
2  2 and an unconditional all-m  3 palindromic positive-coeﬀicient factorization proving
det Sm,2(diag(1,ρ), 11T ) < 0 for all m  3 and all ρ 2 (0, 1).
2 Single-m Quantitative Stability and the Golden-Ratio Ceiling
Let A,B  0 be nn positive semidefinite Hermitian matrices. Diagonalizing A = U diag(λ1,...,λn)U ∗
(λi  0) and working in the eigenbasis of A (writing Bij := (U ∗BU )ij , so Bii  0 and Tr B =
2

(a) PSD Single-m Commutator Stability (A, B ⪰ 0, Theorem 2.1) & Strict Phase Monotonicity (The-
orem 4.1):
Single m ≥ 2 with Sm,1(A, B) ⪰ 0 =⇒ ∥[A, B]∥2 F ≤ 6 m2 −1 ∥A∥2 op ( (Tr B)2 − ∑ i B2 ii ) ≤ 6 m2 −1 ( 1 − 1 n ) ∥A∥2 op(Tr B)2.
Sharp m = 2 ceiling: 10
√
5 − 22 ≈ 0.3607 (unique extremizer ρ∗ = φ−3, η∗ = φ−1); η1(ρ) > η2(ρ) > · · · >
ηm(ρ) → 0.
(b) Indefinite A = A∗ Parity Dichotomy
(Thm. 3.1):
Single even m = 2k: 2kλ2k−1Bii ≥ 0 (λ < 0) =⇒
B|H− = 0 and full O(1/m) PSD stability.
Single odd m = 2k + 1: A = diag(1, −rm), Sm,1 ≻ 0
with ∥[A2, B]∥F = Θ( ln m m ) ≫ 1 m .
(c) All-m ≥ 3 Palindromic l = 2 Negativity
(Thm. 5.1):
At η = 1 (B = 11T ), for ALL m ≥ 3, ρ ∈ (0, 1):
− det Sm,2 = (1 − ρ)2 ∑2m−6 k=0 dm,k ρk > 0,
palindromic dm,k ∈ Z>0 via exact SOS 4(· · · ) ≥ 20.
Figure 1: Overview of the four quantitative strong-BMV theorems established in Sections 2–5 and
formalized in lean/StrongBMVStabilitySharp.lean.
Pn
i=1 Bii), the matrix Sm,1(A,B) = Pm−1 j=0 Aj BAm−1−j has entries

Sm,1(A,B)

ij = ψm(λi,λj ) Bij , ψm(λ,µ) :=
m−1X
r=0
λrµm−1−r =
8
<
:
mλm−1 (λ = µ),
λm  µm
λ  µ (λ 6= µ).
(1)
In particular, if Sm,1(A,B)  0, every 2  2 principal minor is nonnegative:
ψm(λi,λj )2 jBij j2  m2λm−1 i λm−1 j BiiBjj (8 1  i,j  n). (2)
Theorem 2.1 (Single-m Quantitative Strong-BMV Commutator Stability & Exact m = 2 Ceil-
ing). Let A,B  0 be n  n PSD Hermitian matrices, and suppose Sm,1(A,B)  0 for a single
integer m  2. Then, writing Bii for the diagonal entries of B in an eigenbasis of A,
k[A,B]k2 F  6 m2  1 kAk2 op
 
(Tr B)2 
nX
i=1
B2 ii
!
 6 m2  1  1  1 n  kAk2 op (Tr B)2, (3)
independent of the spectral gaps of A. The same inequality holds (with the factor 1  1/n replaced
by 1) for any positive bounded self-adjoint operator A  0 with pure-point spectrum and any positive
trace-class operator B  0 on a separable Hilbert space.
Moreover:
(i) (Exact m = 2 golden-ratio ceiling) At m = 2, the constant 6 m2−1 = 2 improves sharply to
k[A,B]k2 F   10 p 5  22  kAk2 op
 
(Tr B)2 
nX
i=1
B2 ii
!

10
p
5  22  0.3606798

,
with exact equality attained uniquely (up to scaling and unitary conjugation) at n = 2, A =
diag(1,ρ∗) with ρ∗ =
p
5  2 = φ−3 (φ = 1+
√
5
2 ), and B =
 1 pη∗pη∗ 1  with η∗ = φ−1 = √
5−1
2 .
(ii) (Asymptotic sharpness) Defining hm(ρ) := m2ρm−1(1−ρ)4 (1−ρm)2 , the exact 2  2 supremum satisfies
lim
m→∞
m2 sup
ρ∈(0,1)
hm(ρ) = c∗ := sup
u>0
4u4
sinh2 u  4.881032,
showing that the O(1/m) commutator decay rate is unimprovable and the closed-form con-
stant 6 lies within a factor 6/c∗  1.229 of the asymptotic optimum.
3

Proof. Because k[A,B]k2 F = P i̸=j (λi  λj )2jBij j2, consider any ordered pair (i,j) with λi 6= λj ;
by symmetry assume λi > λj  0. If λj = 0, then (2) reads λ2m−2 i jBij j2  0, forcing Bij = 0.
If λi > λj > 0, set ρ := λj /λi 2 (0, 1), t := pρ 2 (0, 1), and z := t + t−1  2 = (1  t)2/t > 0.
Dividing (2) by λ2m−2 i gives
(λi  λj )2jBij j2  λ2 i hm(ρ) BiiBjj , hm(ρ) = m2ρm−1(1  ρ)4 (1  ρm)2 = m2(1  t2)2 Sm(t2)2 ,
where
Sm(t2) := t−(m−1)
m−1X
j=0
t2j =
⌊m/2⌋−1X
j=0

t−(m−1−2j) + tm−1−2j  + 1m odd.
For every integer r  1 and every t > 0, setting s :=
p
t > 0, the reciprocal-pair AM–GM
inequality Pr−1 a=0 sr−1−2a  r gives
t−r + tr  2 = (sr  s−r)2 = (s  s−1)2
 r−1X
a=0
sr−1−2a
!2
 r2(s  s−1)2 = r2z.
Summing over r = m  1  2j (0  j < bm/2c) and applying the exact sum-of-squares identity
6 P⌊m/2⌋−1 j=0 (m  1  2j)2 = m(m2  1) (certified for all m in Lean 4: pairedSumSq_exact_all_
m) yields
Sm(t2)  m + m(m2  1) 6 z.
By AM–GM (amgm_single_m_denominator), Sm(t2)2  4  m  m(m2−1) 6 z = 2 3 m2(m2  1)z. Mean-
while, for t 2 (0, 1], (1  t2)2 = t(1 + t)2z  4z (one_minus_rho_sq_le_4z). Dividing immediately
gives
hm(ρ)  m2  4z 2
3 m2(m2  1)z = 6 m2  1 (8 m  2, 8 ρ 2 (0, 1)).
Summing over all ordered pairs i 6= j and noting λi  kAkop and P i̸=j BiiBjj = (Tr B)2 Pn
i=1 B2 ii  (1  1 n )(Tr B)2 (by Cauchy–Schwarz Pn i=1 B2 ii  1 n (Tr B)2) proves (3).
For (i), at m = 2, h2(ρ) = 4ρ(1−ρ)2 (1+ρ)2 , and we have the exact algebraic factorization in Z[ p 5][ρ]
(m2_golden_ratio_zsqrt5_exact in Lean 4):
(10
p
5  22)(1 + ρ)2  4ρ(1  ρ)2 =  ρ  ( p 5  2) 2(2 p 5 + 2  4ρ)  0 (8 ρ 2 [0, 1]),
since 2
p
5 + 2  4ρ  2
p
5  2 > 0 on [0, 1], with equality uniquely at ρ∗ =
p
5  2 = φ−3.
At this ratio, the 2  2 positivity threshold η2(ρ∗) = 4ρ∗ (1+ρ∗)2 = 4(
√
5−2)
(
√
5−1)2 =
√
5−1
2 = φ−1 < 1 is
strictly admissible for B =
 1 pη∗pη∗ 1   0 and attains equality in both S2,1(A,B)  0 and
k[A,B]k2 F = (10 p 5  22)  2.
For (ii), setting ρ = e−2u/m (u > 0) gives 1  ρ = 2u m (1 + O(m−1)), 1  ρm = 1  e−2u, and
ρ(m−1)/2 = e−u(1 + O(m−1)), whence m2hm(e−2u/m) ! 16u4e−2u (1−e−2u)2 = 4u4 sinh2 u uniformly on compact
subsets of (0, 1) (with uniform tail decay as u ! 1 since m2hm(ρ)  6m2/(m2  1) and Sm
grows exponentially in u).
Remark 2.2 (Sharpness of (Tr B)2  P i B2 ii vs. (Tr B)2  Tr(B2)). Because Tr(B2) = P i B2 ii +P
i̸=j jBij j2  P i B2 ii, one cannot replace Pn i=1 B2 ii in (3) by the larger quantity Tr(B2). Indeed, at
m = 2, A = diag(1, 9 10 ), and B =
1 b
b 1

with b2 = η2( 9 10 ) = 360 361 (so S2,1(A,B)  0 with rank 1),
one has k[A,B]k2 F = 720 36100  0.01994, whereas 6 22−1 kAk2 op((Tr B)2  Tr(B2)) = 2  2(1  360 361 ) =
4
361  0.01108 < k[A,B]k2 F . By contrast, (3) holds universally with exact equality at ρ∗ = φ−3 for
m = 2.
4

3 Sharp Parity Dichotomy for Indefinite Self-Adjoint A = A
When A = A∗ is allowed to have negative eigenvalues (decomposing the underlying space as
H = H+ H0 H− according to λ> 0, = 0,< 0), the parity of m produces a dramatic quantitative
phase transition.
Theorem 3.1 (Single-Even-m H− Collapse vs. Single-Odd-m Θ( ln m m ) Separation). Let A = A∗
be an n  n self-adjoint matrix and B  0 be PSD.
(i) (Single-even-m collapse of H−, sharpening Theorem Tnxn [5]) If S2k,1(A,B)  0 for a single
even integer m = 2k  2, then BjH− = 0 (and B vanishes on all cross-terms involving H−),
and consequently
k[A,B]k2 F  6 m2  1 kA+k2 op
 
(Tr B)2 
nX
i=1
B2 ii
!
,
where A+ := AjH+⊕H0  0.
(ii) (Single-odd-m Θ( ln m m ) logarithmic separation) For every odd integer m = 2k + 1  3 and
every r 2 (0, 1), setting A = diag(1, r) and rank-1 B =
1 1
1 1

, we have
Sm,1(A,B)  0 () mr(m−1)/2(1 + r) > 1 + rm.
In particular, taking rm := 1  ln m m (or rm := 1  c ln m m for any fixed c 2 (0, 2)) yields
Sm,1(A,B)  0 strictly for all suﬀiciently large odd m (in fact for every odd m  3 when
c = 1) while
k[A2,B]kF = p 2(1  r2 m) = 2 p 2 c ln m m  1 + o(1)  = Θ  ln m m  ,
strictly exceeding the PSD O(1/m) commutator scale by an unbounded Θ(ln m) factor.
Proof. For (i), let v 2 H− be a unit eigenvector of A with eigenvalue λ< 0. Then
0  hv,S2k,1(A,B)vi = 2kλ2k−1 hv,Bvi  0,
because 2k  1 is odd so 2kλ2k−1 < 0 while hv,Bvi  0. Hence hv,Bvi = 0 (single_even_m_
kills_neg_eigenspace in Lean 4). Since B  0, Cauchy–Schwarz jhu,Bvij2  hu,Buihv,Bvi = 0
forces Bv = 0 for every eigenvector v 2 H−, so B is supported entirely on H+  H0 where A
coincides with A+  0, and Theorem 2.1 applies verbatim.
For (ii), with A = diag(1, r) and B =
1 1
1 1

at odd m = 2k + 1, (1) gives
Sm,1(A,B) =
0
B@ m 1 + rm 1 + r 1 + rm
1 + r mrm−1
1
CA.
Since the diagonal entries are strictly positive, Sylvester’s criterion yields Sm,1(A,B)  0 ()
m2rm−1 >  1+rm 1+r 2 () mr(m−1)/2(1 + r) > 1 + rm. For any fixed c 2 (0, 2) and rm := 1  c ln m m
(m large enough that rm 2 (0, 1)),
r(m−1)/2 m = exp
m  1
2 ln

1  c ln m m  = m−c/2 1 + o(1)  ,
whence mr(m−1)/2 m (1+rm) = 2m1−c/2(1+o(1)) ! 1 while 1+rm m = 1+m−c(1+o(1)) ! 1. Hence
Sm,1(A,B)  0 strictly, while k[A2,B]kF = p 2(1r2 m) = 2 √ 2 c ln m m (1+o(1)) = Θ( ln m m ). (For c = 1,
r3 = 1  ln 3 3  0.6338 already satisfies 3r3(1 + r3) > 3.1 > 1.26 > 1 + r3 3 , and mr(m−1)/2 m (1 + rm)
increases monotonically for all odd m  3.)
5

Table 1: Explicit rational indefinite odd-m separation witnesses A = diag(1, r), B = 11T
satisfying Sm,1(A,B)  0 strictly while k[A2,B]k2 F = 2(1  r2)2 beats the PSD scale 6/(m2  1) by
an unboundedly growing factor (verified in exact Q in verify_strong_bmv_stability_sharp.py
and at m = 5 in Lean 4).
Odd m Rational r Sm,1(A,B)  0 k[A2,B]k2 F = 2(1  r2)2 PSD scale 6 m2 −1 Ratio  ∥[A2 ,B]∥2 F 6/(m2 −1) 
5 2/5 strict 882/625 = 1.4112 1/4 = 0.2500 5
11 7/10 strict 2601/5000 = 0.5202 1/20 = 0.0500 10
21 4/5 strict 162/625 = 0.2592 3/220  0.0136 19
51 9/10 strict 361/5000 = 0.0722 3/1300  0.00231 31
101 19/20 strict 38025/2000000  0.01901 3/5100  0.000588 32
4 Exact Phase-Boundary Monotonicity and Sharpness of Theo-
rem Tfinite
For 2  2 PSD matrices A = diag(1,ρ) (ρ 2 (0, 1)) and B =
1 b
b 1

(η := b2 2 [0, 1]), (2) gives
Sm,1(A,B)  0 () η  ηm(ρ) := m2ρm−1(1  ρ)2 (1  ρm)2 .
To turn Theorem Tfinite of [5] into a sharp single-step phase transition at every integer M  1,
we prove that ηm(ρ) is strictly decreasing in m for every ρ 2 (0, 1) via an exact positive-integer
polynomial factorization.
Theorem 4.1 (Positive-Coeﬀicient Factorization and Strict Phase-Boundary Monotonicity). For
every integer m  1, the polynomial identity
m
mX
j=0
t2j  (m + 1)
m−1X
j=0
t2j+1 = (1  t)2
2m−2X
k=0
cm,k tk (4)
holds identically in Z[t] with explicit nonnegative integer coeﬀicients
cm,2r = (r+1)(mr) > 0 (0  r  m1), cm,2r+1 = (r+1)(m1r)  0 (0  r  m2).
Consequently, for every ρ 2 (0, 1) the sequence fηm(ρ)gm≥1 is strictly decreasing:
1 = η1(ρ) > η2(ρ) >    > ηM (ρ) > ηM +1(ρ) >    ! 0.
In particular, for every integer M  1 and every ρ 2 (0, 1), choosing any η 2 (ηM +1(ρ),ηM (ρ))
produces an explicit 22 pair (A,B) with Sm,1(A,B)  0 for all 1  m  M and det Sm,1(A,B) <
0 for all m  M + 1.
Proof. Extend cm,k := 0 for k< 0 and k> 2m  2 (noting that the closed formulas automatically
give cm,−1 = cm,−2 = cm,2m−1 = cm,2m = 0!). The coeﬀicient of tk in (1  t)2 P2m−2 k=0 cm,ktk is the
second difference cm,k  2cm,k−1 + cm,k−2. For even k = 2r (0  r  m),
(r + 1)(m  r)  2r(m  r) + r(m  r + 1) = m,
and for odd k = 2r + 1 (0  r  m  1),
(r + 1)(m  1  r)  2(r + 1)(m  r) + r(m  r) = (m + 1).
Both second-difference identities and strict positivity cm,2r  1 are certified for all m,r in Lean 4
(phase_monotonicity_second_diff_even, phase_monotonicity_second_diff_odd, phase_monotonicity_
coeffs_pos).
6

Now put t := pρ 2 (0, 1). Then ηm(ρ) >ηm+1(ρ) is equivalent to
m
t−(m−1) Pm−1 j=0 t2j > m + 1 t−m Pm j=0 t2j () m mX j=0 t2j  (m + 1) m−1X j=0 t2j+1 > 0,
which holds strictly for every t 2 (0, 1) by (4) since (1  t)2 > 0 and every cm,2r > 0.
5 Higher-Order l = 2 Exact Formula and All-m Palindromic Neg-
ativity
We finally extend the exact 22 analysis to the second Hurwitz product Sm,2(A,B) := P i+j+k=m−2 AiBAj BAk,
proving an unconditional all-m  3 palindromic positive-coeﬀicient factorization at the rank-1
boundary η = 1.
Theorem 5.1 (Exact 2  2 Sm,2 Closed Form and All-m  3 Palindromic Rank-1 Negativity).
Let A = diag(1,ρ) and B =
1 b
b 1

(η = b2). For every integer m  2, defining M := m 2  ,
Pm(ρ) := Pm−2 j=0 (m  1  j)ρj , and Qm(ρ) := Pm−2 j=0 (j + 1)ρj = ρm−2Pm(ρ−1), the second Hurwitz
product is given identically by
Sm,2(A,B) =
 
M + ηPm(ρ) b

Pm(ρ) + Qm(ρ)

b

Pm(ρ) + Qm(ρ)

Mρm−2 + ηQm(ρ)
!
. (5)
Moreover, at the rank-1 boundary η = 1 (B = 11T ), for every integer m  3 the negated
determinant admits the exact palindromic positive-integer factorization
 det Sm,2

diag(1,ρ),
1 1
1 1

= (1  ρ)2
2m−6X
k=0
dm,k ρk, (6)
where dm,2m−6−k = dm,k and, for every 0  k  m  3,
dm,k = (k + 1)(k + 2)(k + 3)

k2  5km + 9k + 10m2  10m + 20 
120 2 Z>0. (7)
Consequently, det Sm,2(diag(1,ρ), 11T ) < 0 strictly for every m  3 and every ρ 2 (0, 1).
Proof. For (5), compute the (u,v) entry of AiBAj BAk directly for each i + j + k = m  2:
• (1, 1) entry: 1 + b2ρj . Summing over i + k = m  2  j (m  1  j pairs for each 0  j  m  2)
gives Pm−2 j=0 (m  1  j)(1 + ηρj ) = M + ηPm(ρ).
• (2, 2) entry: ρi+j+k + b2ρi+k = ρm−2 + ηρm−2−j , summing to Mρm−2 + ηQm(ρ).
• (1, 2) entry: b(ρk + ρj+k). Reindexing r = k and s = j + k gives bPm−2 r=0 (m  1  r)ρr +
bPm−2 s=0 (s + 1)ρs = b(Pm(ρ) + Qm(ρ)).
For (6)–(7), let Φm(ρ) :=  det Sm,2(η = 1) = (Pm + Qm)2  (M + Pm)(Mρm−2 + Qm) =
P 2 m + PmQm + Q2 m  MQm  Mρm−2Pm  M 2ρm−2. Observe first that Φm is palindromic of
degree 2m  4: replacing ρ 7! ρ−1 and multiplying by ρ2m−4 swaps Pm with Qm and M + Pm with
Mρm−2 +Qm, leaving Φm invariant. Because (1ρ)2 and the polynomial Dm(ρ) := P2m−6 k=0 dm,kρk
are likewise palindromic of degrees 2 and 2m  6, proving Φm(ρ) = (1  ρ)2Dm(ρ) reduces to
matching the coeﬀicients of ρk for 0  k  m  2.
7

Table 2: Exact palindromic positive-integer quotient polynomials Dm(ρ) =
 det Sm,2(diag(1,ρ), 11T )/(1  ρ)2 for m = 3,..., 7 (Theorem 5.1), verified identically
against direct word sums in verify_strong_bmv_stability_sharp.py.
m Palindromic coeﬀicient vector (dm,0,dm,1,...,dm,2m−6)
3 [4]
4 [7, 26, 7]
5 [11, 41, 96, 41, 11]
6 [16, 60, 141, 266, 141, 60, 16]
7 [22, 83, 196, 371, 616, 371, 196, 83, 22]
Direct summation of the convolution [ρk](P 2 m + PmQm + Q2 m  MQm) for 0  k  m  2 gives
c(2) m,k :=
kX
a=0

(m  1  a)(m  1  k + a) + (m  1  a)(k  a + 1) + (a + 1)(k  a + 1)

 M (k + 1)
= (k + 1)(k2  3km + 5k + 3m2  3m + 6) 6 .
For 0  k  m  3, the terms Mρm−2Pm  M 2ρm−2 do not contribute, so [ρk]Φm = c(2) m,k.
Extending (7) to k = 1, 2 automatically gives dm,−1 = dm,−2 = 0 (from the factor (k + 1)(k +
2)(k + 3)!), and the interior second difference matches identically for all 0  k  m  3 (certified
for all m,k 2 Z in Lean 4: l2_palindromic_interior_second_diff):
dm,k  2dm,k−1 + dm,k−2 = c(2) m,k = [ρk]Φm.
At the central peak k = m  2, palindromic symmetry gives dm,m−2 = dm,m−4, while [ρm−2]Φm =
c(2) m,m−2  M 2  M (m  1) =  m(m−2)(m−1)(3m+7) 12 , matching identically (certified for all m 2 Z in
Lean 4: l2_palindromic_peak_second_diff):
2dm,m−4  2dm,m−3 =  m(m  2)(m  1)(3m + 7) 12 = [ρm−2]Φm.
Integrality dm,k 2 Z follows immediately from dm,0 =
m
2

+ 1 2 Z, dm,−1 = 0, and dm,k =
2dm,k−1  dm,k−2 + c(2) m,k (with c(2) m,k 2 Z by construction as an integer matrix convolution). Finally,
strict positivity dm,k > 0 for all m  3,k  0 follows from the exact sum-of-squares identity
(certified in Lean 4: l2_palindromic_coeff_sos_pos):
4

k2  5km + 9k + 10m2  10m + 20  = (2k  5m)2 + 15(m  2)2 + 20m + 36k + 20  20 > 0.
6 Machine Verification in Lean 4.36.0 and Exact Zero-Float Python
Every algebraic identity, SOS certificate, second-difference factorization, and finite witness in
Theorems 2.1–5.1 is machine-verified in two standalone artifacts:
(1) Standalone zero-dependency Lean 4.36.0 kernel (lean/StrongBMVStabilitySharp.lean):
compiles with exit code 0 under lean -DwarningAsError=true with 12 theorems, zero
sorry, zero warnings, zero custom axioms, and zero Classical.choice (Table 3).
8

Table 3: Summary of the 12 machine-checked theorems in lean/StrongBMVStabilitySharp.lean
(Lean 4.36.0, -DwarningAsError=true, exit 0, 0 sorry, 0 Classical.choice).
Theorem Group (Count) Formalized Mathematical Content Axiom Footprint
Single-m PSD Stability (4) 6 ∑(m − 1 − 2j)2 = m(m2 − 1), (1 − t2)2 ≤
4z, AM–GM square identity, exact Z[
√
5] golden-
ratio factorization
propext, Quot.sound
Phase Monotonicity (3) Even/odd second-difference identities for (1 −
t)2 ∑ cm,k tk , strict positivity cm,2r ≥ 1 propext, Quot.sound
Indefinite Dichotomy (2) Single-even-m H− annihilation, zero-axiom odd-
m separation & m = 3 l = 2 cert
0 axioms (cert);
propext, Quot.sound
All-m l = 2 Palindrome (3) Exact SOS positivity 4(· · · ) ≥ 20, interior
second-difference (∀m, k ∈ Z), central-peak
second-difference (∀m ∈ Z)
propext, Quot.sound
(2) AST-audited pure-stdlib exact-Q Python verifier (src/verify_strong_bmv_stability_
sharp.py + tests/test_strong_bmv_stability_sharp.py, 4/4 pytest pass, AST audit
float_consts=0, float_calls=0, div_ops=0): verifies (i) sum-of-squares (m = 1,..., 30),
72 rational Chebyshev/AM–GM pairs, exact Z[
p
5] golden-ratio factorization and extremizer
η2(φ−3) = φ−1, and a 3  3 PSD m = 4 Sylvester check; (ii) all 5 indefinite odd-m witnesses
in Table 1; (iii) exact phase-monotonicity factorization (m = 1,..., 15) and constructive
single-step flips (M = 1,..., 12); and (iv) direct
m
2

-word matrix sums (m = 2,..., 7) and
exact palindromic polynomial equality (6) across m = 3,..., 15, sealed into data/strong_
bmv_stability_sharp_certs.json (SHA-256 520277a6919f10dc...).
7 Open Frontiers
Two natural quantitative problems remain open:
(i) Exact universal single-m stability constant for general l  2: While Theorem 5.1 proves that
Sm,2(A,B)  0 strictly forbids η = 1 for every m  3, establishing an explicit dimension-free
commutator bound k[A,B]k2 F  Cm,lkAk2 op(Tr B)2 from Sm,l(A,B)  0 for general l  2
remains open.
(ii) Sharp constant for odd-m indefinite stability of [A2,B]: Theorem 3.1(ii) proves a lower bound
Ω( ln m m ) on k[A2,B]kF under Sm,1(A,B)  0 for indefinite A and odd m; proving a matching
upper bound O( ln m m ) for arbitrary n  n self-adjoint A = A∗ and B  0 is an attractive next
target.
References
[1] Daniel Bessis, Pierre Moussa, and Matteo Villani. Monotonic converging variational approxi-
mations to the functional integrals in quantum statistical mechanics. Journal of Mathematical
Physics, 16(11):2318–2325, 1975.
[2] Christopher J. Hillar and Charles R. Johnson. Eigenvalues of words in two positive definite
letters. SIAM Journal on Matrix Analysis and Applications, 23(4):916–928, 2002.
[3] Elliott H. Lieb and Robert Seiringer. Equivalent forms of the Bessis–Moussa–Villani conjecture.
Journal of Statistical Physics, 115(1–2):185–190, 2004.
[4] Herbert R. Stahl. Proof of the BMV conjecture. Acta Mathematica, 211(2):255–290, 2013.
[5] Strong Bessis–Moussa–Villani property, commutation of operators, and applications. arXiv
preprint arXiv:2611.37945v1, 2026. November 27, 2026.
9
