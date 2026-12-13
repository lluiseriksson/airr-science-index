# Polynomial-Exponential Dichotomy, Universal Phase-Transition Scaling, and All-k Sylvester Resolution of Miyadera's Teacher-Habit Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2QTQ7DZNHH9EN8MM/](https://airr.science/papers/ARR-2026-2QTQ7DZNHH9EN8MM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2QTQ7DZNHH9EN8MM/ARR-2026-2QTQ7DZNHH9EN8MM-v2.pdf](https://airr.science/papers/ARR-2026-2QTQ7DZNHH9EN8MM/ARR-2026-2QTQ7DZNHH9EN8MM-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2QTQ7DZNHH9EN8MM` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Analysis
- **Keywords:** Miyadera teacher-habit conjecture, run-length constrained binary sequences, transfer matrix, polynomial-exponential dichotomy, singular perturbation, phase-transition scaling, Sylvester matrix equation, m-bonacci numbers, Lean 4 formalization, zero-float verification
- **AIRR-RATING-1.4 Screening:** 4.83/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262qtq7dznhh9en8mm.v2](https://n2t.net/ark:/77985/a1arr20262qtq7dznhh9en8mm.v2)

## How to Cite

> Lluis Eriksson (2026). Polynomial-Exponential Dichotomy, Universal Phase-Transition Scaling, and All-k Sylvester Resolution of Miyadera's Teacher-Habit Conjecture. AIRR.SCIENCE, ARR-2026-2QTQ7DZNHH9EN8MM (v2). https://airr.science/papers/ARR-2026-2QTQ7DZNHH9EN8MM/

```bibtex
@article{arr_2026_2qtq7dznhh9en8mm,
  author  = {Lluis Eriksson},
  title   = {{Polynomial-Exponential Dichotomy, Universal Phase-Transition Scaling, and All-k Sylvester Resolution of Miyadera's Teacher-Habit Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2QTQ7DZNHH9EN8MM (v2)},
  url     = {https://airr.science/papers/ARR-2026-2QTQ7DZNHH9EN8MM/},
}
```

## Abstract

Let Adm_n^(k) subset {+1,-1}^n denote the set of binary answer keys of length n avoiding k consecutive equal entries, and for any positive weight w: N_{>=1} -> R_{>0} define the weighted position bias D_i^(k),w(n) = sum_{s in Adm_n^(k), d(s)>0} s_i w(d(s)), where d(s) = sum_{j=1}^n s_j. Miyadera (arXiv:2612.00079) proved that for k=3 the negative set neg_w(n) = {i: D_i^(3),w(n) < 0} stabilizes to {3, n-2} for all n >= 7 under both proportional weight w(d)=d (Theorem A) and uniform weight w == 1 (Theorem B, giving a computer-assisted proof of Kohno's theorem), conjectured (Conjecture 8.1) that the same sign pattern persists for all nonnegative, not-identically-zero weights w, and remarked in Section 8 on higher run-length bounds k >= 4. We establish a complete structural resolution across all three fronts: (1) Polynomial-Exponential Dichotomy (Conjecture 8.1): Conjecture 8.1 is true for every nonnegative, not-identically-zero odd polynomial weight w(d) = sum_{r=0}^R c_r d^(2r+1) (c_r >= 0, c_R > 0), with neg_w(n) = {3, n-2} for all n >= n_0(w), governed by the spectral curvature kappa = (3 phi - 4)/5 and exact edge constants c_L in Z[phi] with c_2 = -sqrt(5) uniquely negative; by contrast, Conjecture 8.1 fails for exponential and super-exponential weights, with w(d)=4^d satisfying D_6^(3),4^d(n) < 0 for all n >= 19 and w(d)=2^(d^2) producing neg_{2^(d^2)}(3m+2) = {3,6,...,3m} of cardinality m for all m >= 1. (2) Infinite Phase-Transition Cascade and Universal Scaling Law: for w(d)=C^d (C > 1), the asymptotic signed bias sigma_{3m}(C) undergoes a sign reversal at a critical base C_m* in (1, infinity) for every m >= 2; via a singular conjugation C^(-1/3) D^(-1) T(C) D = P_0 + eps P_1 + eps^2 P_2 (eps = C^(-2/3)), we prove the exact joint scaling limit sigma_{3m}(C)/(C lambda_1(C)^(3m-1)) -> Psi(tau) = 1/3 - (4/3) exp(-3 tau / 2) cos(sqrt(3) tau / 2) as m C^(-2/3) -> tau, show Psi has a unique positive root tau_* in (0.7655099, 0.7655100), and establish lim_{m->infinity} C_m* / m^(3/2) = tau_*^(-3/2) in (1.493047, 1.493049), complemented by pure-Q interval certificates for m=2..8 with neighbor positivity verified at both endpoints. (3) Universal All-k >= 3 Sylvester Resolution (Section 8 Remark): we construct an explicit universal integer solution 2 Z_k of the (k-1) x (k-1) matrix Sylvester equation Z_k A_k - B_k Z_k = A_k for every k = m+1 >= 3, proving the exact bilinear decomposition 2 D_{L+1}^(k),d(L+M+1) = Q_k(L,M) + g_k(M,L) + g_k(L,M) with (Q_k)_{r,c} = 2 min(rc, (m-r)(m-c)), yielding a sharp proportional trichotomy: infinitely many negative entries for k=3; a unique strictly negative entry (n,i)=(7,4) -> -8 for k=4 (sharpening the uniform tie D_4^(4),1(7)=0); and strict positivity D_i^(k),d(n) > 0 for all k >= 5, all n >= 1, and all 1 <= i <= n. Verified by 20 standalone zero-Mathlib Lean 4.36.0 theorems (5 direct over admList/D_comb including D_comb 3 (4^d) (28+m) 6 < 0, plus 15 algebraic/DP/Sylvester/m-bonacci engine theorems; 0 sorryAx, 0 Lean.ofReduceBool), 6,191 AST-audited zero-float Python assertions, and 6 pytest suites.

## Full Text

--- PAGE 1 ---
Polynomial–Exponential Dichotomy, Universal
Phase-Transition Scaling, and All-k Sylvester
Resolution of Miyadera’s Teacher-Habit Conjecture
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 6, 2026
Abstract
Let Adm(k)
n
⊂{+1, −1}n denote the set of binary answer keys of length n avoiding k
consecutive equal entries, and for any positive weight w : N≥1 →R>0 define the weighted
position bias
D(k),w
i
(n) :=
X
s∈Adm(k)
n
d(s)>0
si w
d(s)

,
d(s) :=
n
X
j=1
sj.
Miyadera [4] proved that for k = 3, the negative set negw(n) := {i : D(3),w
i
(n) < 0} stabilizes
to {3, n−2} for all n ≥7 under both proportional weight w(d) = d (Theorem A) and uniform
weight w ≡1 (Theorem B, giving a computer-assisted proof of Kohno’s theorem), conjectured
(Conjecture 8.1) that the same sign pattern persists for all nonnegative, not-identically-zero
weights w, and remarked in Section 8 on the behavior of higher run-length bounds k ≥4.
We establish a complete structural resolution across all three fronts:
1. Polynomial–Exponential Dichotomy (Conjecture 8.1): Conjecture 8.1 is true
for every nonnegative, not-identically-zero odd polynomial weight w(d) = PR
r=0 crd2r+1
(cr ≥0, cR > 0): there exists n0(w) such that negw(n) = {3, n −2} for all n ≥n0(w),
governed by the spectral curvature κ = (3φ −4)/5 and exact edge constants cL ∈Z[φ]
with c2 = −
√
5 uniquely negative. By contrast, Conjecture 8.1 fails for exponential
and super-exponential weights: w(d) = 4d satisfies D(3),4d
6
(n) < 0 for all n ≥19, while
w(d) = 2d2 produces neg2d2(3m + 2) = {3, 6, . . . , 3m} of cardinality m for all m ≥1.
2. Infinite Phase-Transition Cascade and Universal Scaling Law: For w(d) = Cd
(C > 1), the asymptotic signed bias σ3m(C) undergoes a sign reversal at a critical base
C∗
m ∈(1, ∞) for every m ≥2. Via a singular conjugation C−1/3D−1T(C)D = P0 +
εP1 + ε2P2 (ε = C−2/3), we prove the exact joint scaling limit σ3m(C)/(Cλ1(C)3m−1) →
Ψ(τ) := 1
3 −4
3e−3
2 τ cos
 √
3
2 τ

as mC−2/3 →τ, show that Ψ has a unique positive root
τ∗∈(0.7655099, 0.7655100), and establish the universal scaling law limm→∞C∗
m/m3/2 =
τ −3/2
∗
∈(1.493047, 1.493049), complemented by pure-Q interval certificates for m =
2, . . . , 8.
3. Universal All-k ≥3 Sylvester Resolution (Section 8 Remark): We construct
an explicit universal integer solution 2Zk of the (k −1) × (k −1) matrix Sylvester
equation ZkAk −BkZk = Ak for every k = m + 1 ≥3, proving the exact bilinear
decomposition 2D(k),d
L+1 (L + M + 1) = Qk(L, M) + gk(M, L) + gk(L, M) with (Qk)r,c =
2 min(rc, (m −r)(m −c)). This yields a sharp proportional trichotomy: infinitely many
negative entries for k = 3; a unique strictly negative entry (n, i) = (7, 4) 7→−8 for k = 4
(sharpening the uniform tie D(4),1
4
(7) = 0); and strict positivity D(k),d
i
(n) > 0 for all k ≥5,
all n ≥1, and all 1 ≤i ≤n.
Five direct combinatorial theorems (over concrete admList and D_comb, including D(3),4d
6
(n) <
0 for all n ≥28) and fifteen algebraic, DP, Sylvester, and m-bonacci engine theorems (20
1
AIRR.SCIENCE  ·  ARR-2026-2QTQ7DZNHH9EN8MM v2  [Mathematics]  6 Dec 2026


--- PAGE 2 ---
theorems total across 4 modules) are formally verified in standalone Lean 4.36.0 (0 sorryAx,
0 Lean.ofReduceBool), backed by an AST-audited zero-float Python suite.
Version Note (v2). This second version supersedes v1 of ARR-2026-2QTQ7DZNHH9EN8MM with
six substantive mathematical, scholarly, and formal advances: (i) a complete positive rescue
theorem for all nonnegative odd polynomial weights (Section 3.1); (ii) unconditional existence
of C∗
m for all m ≥2, the exact universal scaling law C∗
m ∼τ −3/2
∗
m3/2, and pure-Q certificates
through m = 8 with neighbor positivity verified at both endpoints (Section 4); (iii) an explicit
universal Sylvester operator Zk for all k ≥3 and the sharp k = 3/k = 4/k ≥5 proportional
trichotomy (Section 5); (iv) direct Lean 4.36.0 formalization over the concrete admissible key
set admList k n and D_comb (thm01–thm03, thm06, thm08), together with in-kernel zero-axiom
closure of the n = 18–28 DP bridge (thm09) and precise scope delineation of all 20 Lean theorems
(Section 6); (v) corrected citation title and section numbering for Miyadera [4] (Conjecture 8.1
and the Section 8 remark on k ≥4, misnumbered as 7.1/7.2 in v1); and (vi) explicit open-problem
boundaries (even polynomial weights and all-n uniform w ≡1 for k ≥4).
1
Introduction and Main Results
In multiple-choice testing and run-restricted binary coding, a natural heuristic—dubbed the
teacher-habit problem by Miyadera [4]—is that a human author avoids writing k identical answers
in a row. Formally, for integers k ≥3 and n ≥1, let
Adm(k)
n
:=
 s = (s1, . . . , sn) ∈{+1, −1}n :
∀j ∈{1, . . . , n −k + 1}, ¬(sj = sj+1 = · · · = sj+k−1)
	
be the set of binary keys avoiding runs of length k. For s ∈Adm(k)
n , define its surplus d(s) :=
Pn
j=1 sj. Given a positive weight function w : N≥1 →R>0, the w-weighted sign bias at position
i ∈{1, . . . , n} is
D(k),w
i
(n) :=
X
s∈Adm(k)
n
d(s)>0
si w
d(s)
,
(1)
with negative-bias position set neg(k)
w (n) := { i ∈{1, . . . , n} : D(k),w
i
(n) < 0 }. By palindrome
reversal (sj 7→sn+1−j), D(k),w
i
(n) = D(k),w
n+1−i(n) for every k, n, i, w.
For k = 3, Miyadera [4] established two core theorems showing that the same counterintuitive
boundary pattern holds for both canonical weights: for the proportional weight w(d) = d
(Theorem A, via 2 × 2 transfer matrices and a Sylvester equation), the doubled bias W (3)
i
(n) :=
2D(3),d
i
(n) satisfies
neg(3)
d (n) = {3, n −2}
for all n ≥7,
and for the uniform weight w ≡1 (Theorem B, giving a concise computer-assisted proof via
Laplace’s method and interval arithmetic for n ≥243 of the original puzzle theorem proved by
Kohno), the exact same negative set neg(3)
1 (n) = {3, n −2} persists for all n ≥7 (for example,
D(3),1
3
(7) = −1 < 0). Conditioned on overall positive surplus, the third position from either
end is negatively correlated with the majority symbol. Based on numerical evidence including
w(d) = 2d, Miyadera posed two open questions in Section 8 of [4]:
• Conjecture 8.1 ([4]): For k = 3 and every nonnegative, not-identically-zero weight w :
N≥1 →R≥0, does there exist n0(w) such that neg(3)
w (n) = {3, n −2} (with strict positivity at
all other positions) for all n ≥n0(w)?
• Section 8 Remark on k ≥4 ([4]): For higher run-length bounds k ≥4, computational
evidence for the uniform teacher suggests an all-T optimal strategy (with a tie at k = 4, n =
7, i = 4), and the k = 3 anomaly is attributed to the finite-order matrix identity A3
3 = I2.
How does the bias behave across all k ≥4?
2


--- PAGE 3 ---
In this paper we resolve Conjecture 8.1 across the polynomial, exponential, and super-
exponential weight hierarchies, correct the finite-order diagnosis (Ak
k = Ik−1 for every k ≥2),
and completely resolve the proportional weight w(d) = d for all k ≥3 and all n ≥1 (while
auditing the uniform weight w ≡1 for k = 4, n ≤18 and k = 5, n ≤16). Our main results are
summarized in the following four theorems.
Theorem 1.1 (Polynomial–Exponential Dichotomy for Conjecture 8.1). Let k = 3, let φ =
(1 +
√
5)/2, and let κ :=
1
3φ+1 = 3φ−4
5
≈0.1708204.
(a) Odd-Polynomial Positive Rescue: Let w(d) = PR
r=0 crd2r+1 be any nonnegative, not-
identically-zero odd polynomial weight (cr ≥0 for all r, cR > 0; more generally, any odd
polynomial with cR > 0 that is nonnegative on N≥1). Then there exists n0(w) ∈N such that
neg(3)
w (n) = {3, n −2}
for all n ≥n0(w).
More precisely, for each monomial w(d) = d2r+1 (r ≥0), D(3),d2r+1
i
(n) obeys the exact leading
asymptotics
D(3),d2r+1
L+1
(n) =
cL
2
√
5 (2r + 1)!! (κn)r φn−1−L1 + Or,L(n−1)

(L ≥0 fixed, n →∞),
D(3),d2r+1
L+1
(n) = 1
5 (2r + 1)!! (κn)r φn−1
1 + Or
n−1 + (1.05/φ)min(L,M)
(L, M →∞),
where M = n −1 −L and cL ∈Z[φ] is given in (12), with c2 = −
√
5 < 0 unique and cL > 0
for all L̸ = 2. (At r = 0, the exact boundary terms in Theorem 1.3(b) give relative bulk error
Θ(φ−min(L,M)).)
(b) Exponential Disproof (w(d) = 4d): For w(d) = 4d, we have D(3),4d
6
(18) = 6048 > 0 and
D(3),4d
6
(n) < 0
for every integer n ≥19.
Hence 6, n −5 ∈neg(3)
4d (n) for all n ≥19, refuting Conjecture 8.1 for exponential weights.
(c) Super-Exponential Disproof (w(d) = 2d2): For w(d) = 2d2 and every integer m ≥1, at
length n = 3m + 2,
neg(3)
2d2(3m + 2) = {3, 6, 9, . . . , 3m},
which has cardinality m (disproving Conjecture 8.1 for all m ≥3, i.e., all n = 3m + 2 ≥11).
Theorem 1.2 (Infinite Phase-Transition Cascade and Universal Scaling Law). For C > 1, let
T(C) be the 4 × 4 transfer matrix (6), let λ1(C) > 1 be its simple Perron–Frobenius eigenvalue
with positive right eigenvector vR(C) normalized by (vR(C))1 = 1, and define the asymptotic
signed edge bias
σi(C) := a(C)⊤T(C)i−1E vR(C),
i ≥1,
whose sign coincides with the sign of D(3),Cd
i
(n) for all sufficiently large n whenever σi(C)̸ = 0.
(a) Unconditional Existence for All m ≥2: For every integer m ≥2, σ3m(C) > 0 for all
C > 1 sufficiently close to 1, whereas σ3m(C) < 0 for all sufficiently large C. Consequently,
there exists at least one critical base C∗
m ∈(1, ∞) with σ3m(C∗
m) = 0.
(b) Exact Joint Scaling Limit: Define the universal scaling function
Ψ(τ) := 1
3 −4
3 e−3
2 τ cos
 √
3
2 τ
!
,
τ ≥0.
(2)
Whenever m →∞and C →∞with mC−2/3 →τ ∈(0, ∞),
σ3m(C)
C λ1(C)3m−1 −→Ψ(τ),
uniformly on compact subsets of (0, ∞).
3


--- PAGE 4 ---
(c) Unique Root and Universal m3/2 Scaling Law: The function Ψ is strictly increasing
on [0, 4π
3
√
3) and satisfies Ψ(τ) > 0.245 for all τ ≥π/
√
3; hence Ψ has a unique positive root
τ∗> 0, certified in pure rational arithmetic to lie in
τ∗∈
7655099
107
, 7655100
107

(τ∗≈0.765509925).
Consequently, every sequence of roots C∗
m ∈(1, ∞) of σ3m(C) = 0 obeys the universal scaling
law
lim
m→∞
C∗
m
m3/2 = α∗:= τ −3/2
∗
∈
1493047
106
, 1493049
106

(α∗≈1.49304797),
so in particular C∗
m,max/C∗
m,min →1. Moreover, for every m ∈{2, 3, 4, 5, 6, 7, 8}, a sign-
change bracket C∗
m ∈(am, bm) of width 10−3 (Table 2) is certified purely in Q, together with
strict positivity of the adjacent indices σ3m±1 at both endpoints am and bm.
Theorem 1.3 (Universal All-k ≥3 Sylvester Operator and Sharp Sign Trichotomy). Let
k = m + 1 ≥3 (so m = k −1 ≥2), and let (t(m)
x
)x≥0 denote the m-bonacci composition sequence
defined by t(m)
0
= 1 and t(m)
n+1 = Pm−1
j=0 t(m)
n−j (with t(m)
x
= 0 for x < 0). Define the m×m companion
matrices Ak, Bk, the anti-triangular matrix Uk, and the explicit integer matrix 2Zk indexed by
0 ≤r, c ≤m −1:
(Ak)r,c = −δr,0 + δr,c+1,
(Bk)r,c = δr,0 + δr,c+1,
(Uk)r,c = 1r+c<m,
(3)
(2Zk)r,c =







c + 1
c < r,
3r −m + 2
c = r,
c −m
c > r.
(4)
Then:
(a) Universal Order and Sylvester Identity: Ak has exact multiplicative order k (Ak
k = Im
and Ar
k̸ = Im for 1 ≤r < k), and Zk satisfies the matrix Sylvester equation [1]
(2Zk)Ak −Bk(2Zk) = 2Ak
for every k ≥3, with universal boundary row 1⊤(2Zk)At
k = (1, 2, . . . , m −t, −t, −(t −
1), . . . , −1) for 0 ≤t ≤m and universal symmetric bilinear matrix
(Qk)r,c :=
2Uk −Uk(2Zk) −(Uk(2Zk))⊤
r,c = 2 min
rc, (m −r)(m −c)
.
(b) Exact Doubled Proportional Bias Formula: For every k = m + 1 ≥3 and every
L, M ≥0 (length n = L + M + 1, position i = L + 1),
W (k)
L+1(L + M + 1) := 2D(k),d
L+1 (L + M + 1) = Qk(L, M) + gk(M, L) + gk(L, M),
(5)
where
Qk(L, M) =
m−1
X
r,c=0
(Qk)r,c t(m)
M−rt(m)
L−c,
gk(p, x) =
1⊤(2Zk)Ap mod k
k
 ·
t(m)
x
, t(m)
x−1, . . . , t(m)
x−m+1
⊤.
(c) Sharp k = 3/k = 4/k ≥5 Sign Trichotomy:
• For k = 3: W (3)
i
(n) < 0 for i ∈{3, n −2} and W (3)
i
(n) > 0 otherwise for all n ≥7
(infinitely many negative entries).
4


--- PAGE 5 ---
• For k = 4: (n, i) = (7, 4) is the unique pair with W (4)
i
(n) ≤0, attaining W (4)
4 (7) = −8
(i.e., D(4),d
4
(7) = −4, sharpening the uniform tie D(4),1
4
(7) = 0); for every (n, i)̸ = (7, 4),
W (4)
i
(n) > 0.
• For every k ≥5: W (k)
i
(n) > 0 strictly for all n ≥1 and all 1 ≤i ≤n (zero exceptions).
Theorem 1.4 (Machine-Checked Formalization and Exact Verification Scope). In standalone
Lean 4.36.0 (teacher_habit_v2, zero external dependencies, -DwarningAsError=true, 0 sorryAx,
0 Lean.ofReduceBool), we verify 20 theorems across four modules (Table 4):
(a) Five direct combinatorial theorems over admList and D_comb: | Adm(3)
n | = 2Fn+1
(thm01), | Adm(4)
n | = 2tn (thm02), direct enumeration of Adm(4)
7
giving D(4),1
4
(7) = 0 and
D(4),d
4
(7) = −4 (thm03, zero axioms), the all-C, L, M transfer-matrix identity (8) over
admList 3 n (thm06), and the complete w(d) = 4d disproof D(3),4d
6
(28 + m) < 0 directly
over D_comb for all m ≥0 (thm08).
(b) Fifteen algebraic, DP, Sylvester, and m-bonacci engine theorems: the w(d) = 2d2
maximizer and dominance gap (thm04–thm05), M4 cone invariance (thm07), in-kernel DP
bridge n = 18–28 (thm09, zero axioms), Q(
√
5) edge bounds and α∗integer propagation
(thm10), universal order/Sylvester/bilinear/telescoping identities (thm11–thm15), and the
complete k = 3/k = 4/k ≥5 positivity proof for the Sylvester formula Wk(L, M) (thm16–
thm20). The combinatorial bridges linking these reduced models back to Adm(k)
n
and D(k),w
i
(n)
are proved in Sections 2, 3.2, and 5, and cross-checked against direct key enumeration by
our AST-audited zero-float Python suite.
2
Combinatorial Transfer Formalism and Super-Exponential
Disproof
2.1
Concrete Admissible Automaton and Exact Transfer-Matrix Identity
For k = 3, any prefix of a key s ∈Adm(3)
n
terminates in one of four states recording the last
symbol and current run length:
S3 = {(+1, 1), (+1, 2), (−1, 1), (−1, 2)},
ordered 0, 1, 2, 3. Appending +1 multiplies Cd(s) by C (and is allowed from states 0, 2, 3), while
appending −1 multiplies Cd(s) by C−1 (allowed from states 0, 1, 2). Thus the 4 × 4 weighted
transfer matrix T(C), initial state row a(C)⊤, and position-sign matrix E are
T(C) =





0
C
C−1
0
0
0
C−1
0
C
0
0
C−1
C
0
0
0




,
a(C) =





C
0
C−1
0




,
E = diag(1, 1, −1, −1).
(6)
Multiplying by C removes denominators and yields the integer transfer matrix MC := C T(C)
and integer initial row aC := C a(C) = (C2, 0, 1, 0)⊤.
Proposition 2.1 (Exact Cardinalities and End-to-End Transfer Identity). Let F0 = 0, F1 =
1, Fn+2 = Fn+1 + Fn be the Fibonacci sequence and tn = t(3)
n
the Tribonacci sequence (t0 = t1 =
1, t2 = 2, tn+3 = tn+2 + tn+1 + tn).
(a) For all n ≥1, | Adm(3)
n | = 2Fn+1 and | Adm(4)
n | = 2tn.
(b) For every C ∈C× and all L, M ≥0 (n = L + M + 1, i = L + 1), the full exponential
generating sum Gi(C; n) := P
s∈Adm(3)
n si Cd(s) satisfies
GL+1(C; L + M + 1) = a(C)⊤T(C)LE T(C)M1,
(7)
5


--- PAGE 6 ---
and in cleared-denominator integer form,
CnGL+1(C; L + M + 1) =
X
s∈Adm(3)
n
sL+1 Cn+d(s) =
a⊤
CML
CE M M
C
1.
(8)
Proof. Part (a) follows by structural induction on the remaining length r of admissible continua-
tions Adm(k)
from(b, run, r): for k = 3, the counts with run = 1 and run = 2 satisfy (Fr+2, Fr+1); for
k = 4, the counts with run ∈{1, 2, 3} satisfy (tr+1, tr + tr−1, tr) (with t−1 = 0). Summing over
initial bit b ∈{+1, −1} yields 2Fn+1 and 2tn (formalized directly over admList in Lean thm01
and thm02).
For part (b), observe that n + d(s) = 2 · #{j : sj = +1}, so Cn+d(s) = Qn
j=1(C2 if sj =
+1 else 1). Defining the four suffix sums over Adm(3)
from(b, run, r), induction on r shows they equal
the four coordinates of Mr
C1. A second induction on L inserts the factor sL+1 (applying E when
L = 0 and stepping by MC for L 7→L + 1), proving (8) for every integer C and all L, M ≥0
(formalized end-to-end in Lean thm06). Dividing by Cn gives (7).
2.2
Elementary All-m Super-Exponential Disproof for w(d) = 2d2
Before turning to spectral methods, we prove Theorem 1.1(c) by pure elementary combinatorics.
Proof of Theorem 1.1(c). Fix m ≥1 and n = 3m + 2. Define the periodic key ε∗∈{+1, −1}n
by ε∗
j = −1 if 3 | j and ε∗
j = +1 otherwise (1 ≤j ≤n):
ε∗= (+, +, −, +, +, −, . . . , +, +, −, +, +).
Clearly ε∗∈Adm(3)
3m+2 and d(ε∗) = m + 2. We prove by induction on m ≥0 that for every
s ∈Adm(3)
3m+2:
d(s) ≤m + 2,
with equality if and only if s = ε∗.
(9)
For m = 0 (n = 2), d(s) ≤2 with equality iff s = (+, +). For m = k + 1, partition s =
(s1, s2, s3) ∥s′, where s′ ∈Adm(3)
3k+2. Since s1, s2, s3 ∈{+1, −1} avoid three equal consecutive
entries, s1+s2+s3 ≤1. By the induction hypothesis, d(s′) ≤k+2, so d(s) ≤1+(k+2) = (k+1)+2.
Equality forces both s1 + s2 + s3 = 1 and d(s′) = k + 2; by the induction hypothesis, s′ starts
with (s4, s5) = (+1, +1). Because s ∈Adm(3)
n
forbids (s3, s4, s5) = (+1, +1, +1), we must have
s3 = −1, which together with s1 + s2 + s3 = 1 forces s1 = s2 = +1, hence s = ε∗(Lean thm04).
Next, for any s ∈{+1, −1}n, d(s) ≡n ≡m (mod 2), so every s ∈Adm(3)
3m+2 \{ε∗} satisfies
d(s) ≤m. Separating ε∗from the remaining at most 23m+2 keys yields
D(3),2d2
i
(3m + 2) = ε∗
i 2(m+2)2 + Ri,
|Ri| ≤23m+2 2m2.
Since (m + 2)2 −(m2 + 3m + 2) = m + 2 ≥2 > 0 for all m ≥0 (and m + 2 ≥3 for m ≥1), we
have 23m+22m2 < 2(m+2)2 for all m ≥0 (Lean thm05). Therefore sgn
D(3),2d2
i
(3m + 2)
 = ε∗
i for
every 1 ≤i ≤3m + 2, giving neg(3)
2d2(3m + 2) = {3, 6, . . . , 3m}.
3
The Polynomial–Exponential Dichotomy for Conjecture 8.1
3.1
Positive Rescue for All Odd Polynomial Weights
We now prove Theorem 1.1(a). The central algebraic observation is that sign-flip involution
s 7→−s on Adm(3)
n
maps (si, d(s)) 7→(−si, −d(s)). Hence for every odd integer 2r + 1 ≥1, the
term sid(s)2r+1 is invariant under s 7→−s and vanishes at d(s) = 0, giving the exact derivative
identity
2D(3),d2r+1
i
(n) =
X
s∈Adm(3)
n
si d(s)2r+1 =
∂2r+1
∂t2r+1


t=0
Gi(et; n).
(10)
6


--- PAGE 7 ---
Lemma 3.1 (Spectral Data of T(et) near t = 0). Let T(C) be given by (6).
(a) The characteristic polynomial of T(C) is
P(λ, C) := det
λI4 −T(C)
 = λ4 −λ2 −
C + C−1λ −1.
(11)
At C = 1, P(λ, 1) = (λ2−λ−1)(λ2+λ+1), whose four simple eigenvalues are φ = (1+
√
5)/2,
−φ−1, ω = e2πi/3, and ω2.
(b) There exists δ0 ∈(0, 1/10) such that for all complex t with |t| ≤δ0, T(et) has a simple
dominant eigenvalue λ1(et) satisfying |λ1(et)| ≥1.58, while its remaining three eigenvalues
satisfy |λj(et)| ≤1.05 (j = 2, 3, 4). Moreover, λ1(et) is holomorphic and even in t on |t| ≤δ0,
with Taylor expansion
λ1(et) = φ

1 + 1
2κt2 + O(t4)

,
κ = λ′′
1(0)
φ
=
1
3φ + 1 = 3φ −4
5
> 0.
(c) Let J =

0 I2
I2 0

be the sign-swap involution. Then JT(et)J = T(e−t), JEJ = −E, and
Ja(et) = a(e−t). Fixing the unique holomorphic Perron eigenvectors vR(t), vL(t) of T(et)
on |t| ≤δ0 by the J-invariant linear gauge 1⊤vR(t) = 1⊤vR(0) (with vR(0) = vL(0) =
(φ, 1, φ, 1)⊤/
q
5 +
√
5) and biorthogonality vL(t)⊤vR(t) = 1, we have vR(−t) = JvR(t) and
vL(−t) = JvL(t) identically on |t| ≤δ0.
Proof. Direct cofactor expansion of λI4 −T(C) yields (11). Because λ1(1) = φ is a simple root of
P(λ, 1) separated from the remaining roots {−φ−1, ω, ω2} of moduli ≤1, analytic perturbation
theory [3] yields holomorphic λ1(et), rank-1 spectral projection P1(t) = vR(t)vL(t)⊤, and
complementary operator R(t) = T(et)(I4 −P1(t)) on a disk |t| ≤δ0 with spectral radius
ρ(R(t)) ≤1.03, whence ∥R(t)m∥≤C0(1.05)m uniformly on |t| ≤δ0 for all m ≥0. Since
P(λ, et) = λ4 −λ2 −2 cosh(t)λ −1 is even in t, λ1(et) is even and λ′
1(0) = 0. Differentiating
P(λ1(et), et) = 0 twice at t = 0 yields
(4φ3 −2φ −2)λ′′
1(0) −2φ = 0.
Using φ2 = φ + 1 and φ3 = 2φ + 1, we get 2φ3 −φ −1 = 3φ + 1, so κ = λ′′
1(0)/φ = 1/(3φ + 1).
Since (3φ + 1)(3φ −4) = 9φ2 −9φ −4 = 5 (Lean thm10), κ = (3φ −4)/5. Part (c) is immediate
from JT(et)J = T(e−t) and uniqueness of the simple Perron eigenspace.
Lemma 3.2 (Exact Edge Constants cL ∈Z[φ]). For L ≥0, define
cL :=







2FL + 2 + φ
L ≡0
(mod 3),
2FL −1 + φ
L ≡1
(mod 3),
2FL −1 −2φ
L ≡2
(mod 3).
(12)
Then:
(a) For every fixed L ≥0, limM→∞φ−MW (3)
L+1(L + M + 1) = cL/
√
5.
(b) c2 = 1 −2φ = −
√
5 < 0, while cL > 0 for every integer L̸ = 2.
Proof. By Theorem 1.3(b) specialized to k = 3 (m = 2, t(2)
x
= Fx+1),
W (3)
L+1(L + M + 1) = 2FLFM + g3(M, L) + g3(L, M),
where g3(L, M) = FM+1 + 2FM if L ≡0, FM+1 −FM if L ≡1, and −(2FM+1 + FM) if L ≡2
(mod 3). Using Binet’s formula FM = (φM −(−φ)−M)/
√
5 and FM+1 = φFM + O(φ−M),
dividing by φM and letting M →∞gives
W (3)
L+1(L + M + 1)
φM
−→
1
√
5







2FL + φ + 2
L ≡0,
2FL + φ −1
L ≡1,
2FL −2φ −1
L ≡2,
=
cL
√
5.
7


--- PAGE 8 ---
For part (b), writing cL = aL+bLφ, note that 8/5 < φ < 5/3, so 5aL+8bL > 0 and 3aL+5bL > 0
together imply aL + bLφ > 0 regardless of the sign of bL. Direct inspection covers L ∈{0, 1, 3, 4}
(c0 = 2 + φ, c1 = 1 + φ, c3 = 6 + φ, c4 = 5 + φ), while for all L ≥5, FL ≥F5 = 5, so even
in the worst residue L ≡2, 2FL −1 −2φ ≥9 −2φ > 5.76 > 0. At L = 2, F2 = 1 gives
c2 = 1 −2φ = −
√
5 < 0 (all verified in Lean thm10).
Proof of Theorem 1.1(a). By palindrome symmetry we may assume 0 ≤L ≤M, so M ≥
(n −1)/2 ≥1 (for n ≥3). By Lemma 3.1, on |t| ≤δ0 we have T(et)m = λ1(et)mP1(t) + R(t)m
for every integer m ≥1. Substituting this for T(et)M in (7) gives
GL+1(et; n) = λ1(et)MhL(t)β(t) + EL,M(t),
(13)
where β(t) := vL(t)⊤1, hL(t) := a(et)⊤T(et)LEvR(t), and EL,M(t) := a(et)⊤T(et)LER(t)M1. By
Lemma 3.1(c), β(−t) = β(t) is even while hL(−t) = −hL(t) is odd (in particular hL(0) = 0).
Step 1: Uniform exponential bound on E(2r+1)
L,M
(0). Fix r ≥0. For n sufficiently large so that
δn := n−1/2 ≤δ0, every |t| = δn satisfies |λ1(et)| = φ(1 + O(n−1)), so |λ1(et)|L ≤C1φL uniformly
for 0 ≤L ≤n, and ∥R(t)M∥≤C0(1.05)M. Hence on |t| = δn,
|EL,M(t)| ≤C2 φL(1.05)M = C2 φn−1
1.05
φ
M
≤C2 φn−1(0.65)(n−1)/2,
since 1.05/φ < 0.649 and M ≥(n −1)/2. By Cauchy’s integral formula on |t| = δn = n−1/2,


E(2r+1)
L,M
(0)


 ≤(2r + 1)! nr+1/2 C2 (0.65)(n−1)/2 φn−1
(14)
uniformly over all 0 ≤L ≤M.
Step 2: Derivatives of λ1(et)N. For any N ≥δ−2
0
and u ∈C with |u| ≤1, rescaling t = u/
√
N
stays inside |t| ≤δ0 and gives
φ−Nλ1(eu/
√
N)N = exp

1
2κu2 + O(u4/N)

= e
1
2 κu2 + O(N−1),
holomorphically on |u| ≤1. By Cauchy’s estimate on |u| = 1, for every fixed k ≥0,
d2k
dt2k


t=0
λ1(et)N = φN
(2k −1)!! (κN)k + Ok(Nk−1)

,
(15)
while all odd derivatives vanish identically because λ1(et) is even.
Step 3: Uniform bulk regime (L0 ≤L ≤M). For L ≥1, expanding T(et)L = λ1(et)LP1(t) +
R(t)L inside hL(t) gives hL(t) = λ1(et)Lα(t)+ ˜hL(t), where α(t) := (a(et)⊤vR(t))(vL(t)⊤EvR(t))
is odd and independent of L, M, and ˜hL(t) := a(et)⊤R(t)LEvR(t) is odd and satisfies |˜hL(t)| ≤
C3(1.05)L on |t| = δ0. By Cauchy’s estimate on the fixed disk |t| = δ0, |˜h(s)
L (0)| ≤C4(s)(1.05)L
for every s ≥0.
For r = 0, taking t-derivatives of (13) and dividing by φn−1 gives 2D(3),d
L+1 (n)/φn−1 =
α′(0)β(0) + O((1.05/φ)L + (0.65)n/2), while W (3)
L+1(n)/φn−1 = (2FLFM + O(φL + φM))/φL+M →
2/5 as L, M →∞; hence α′(0)β(0) = 2/5. Now differentiate λ1(et)n−1α(t)β(t)+λ1(et)M˜hL(t)β(t)
(2r + 1) times at t = 0 using Leibniz’s rule and (15).
Because α(t)β(t) is odd, only odd
derivatives of αβ paired with even derivatives of λ1(et)n−1 survive; the j = 1 term yields
(2r + 1) · 2
5 · (2r −1)!!(κ(n −1))rφn−1 = 2
5(2r + 1)!!(κn)rφn−1(1 + Or(n−1)), whereas every j ≥3
term is Or(nr−1φn−1). Similarly, the (2r + 1)-th derivative of λ1(et)M˜hL(t)β(t) is bounded in
magnitude by C5(r) nrφM(1.05)L = C5(r)(1.05/φ)Lnrφn−1. Choosing L0(r) ≥1 so large that
C5(r)(1.05/φ)L0(r) ≤1
10(2r + 1)!!κr, and combining with (14) and (10), we obtain
D(3),d2r+1
L+1
(n) = 1
5(2r + 1)!!(κn)rφn−1
1 + Or
n−1 + (1.05/φ)L
> 0
8


--- PAGE 9 ---
uniformly for all L0(r) ≤L ≤M and all n ≥n1(r).
(Notice that at r = 0, the exact
boundary terms g3(L, M) + g3(M, L) in Theorem 1.3(b) yield relative bulk error of exact order
Θ(φ−min(L,M)), matching the exponential decay rate up to the slack factor 1.05 from the analytic
perturbation disk.)
Step 4: Fixed edge regime (0 ≤L < L0(r)). For each of the finitely many indices L ∈
{0, 1, . . . , L0(r) −1}, differentiating (13) once at t = 0 and applying Lemma 3.2(a) identifies
h′
L(0)β(0) = cL/
√
5. Applying Leibniz’s rule and (15) to λ1(et)MhL(t)β(t) at order 2r + 1,
together with (14), yields
D(3),d2r+1
L+1
(n) =
cL
2
√
5 (2r + 1)!! (κn)r φn−1−L1 + Or,L(n−1)
.
By Lemma 3.2(b), c2 = −
√
5 < 0 whereas cL > 0 for every L̸ = 2. Taking n0(d2r+1) :=
max
n1(r), max0≤L<L0(r) n2(r, L)
, we conclude neg(3)
d2r+1(n) = {3, n −2} for all n ≥n0(d2r+1).
Step 5: General odd polynomials w(d) = PR
r=0 crd2r+1 with cR > 0. Because both the
uniform bulk leading term 1
5(2R + 1)!!(κn)Rφn−1 and every fixed-edge leading term
cL
2
√
5(2R +
1)!!(κn)Rφn−1−L dominate all lower odd degrees 2r + 1 < 2R + 1 by a factor Θ(nR−r), the
sign of D(3),w
i
(n) agrees with the sign of cRD(3),d2R+1
i
(n) uniformly across all 1 ≤i ≤n for all
sufficiently large n ≥n0(w). (When cr ≥0 for all r, one immediately has the explicit bound
n0(w) ≤maxcr>0 n0(d2r+1).)
Exact integer dynamic programming confirms the sharp finite stabilization onsets reported in
Table 1: d1 stabilizes at n0 = 7, d3 at n0 = 12, d5 at n0 = 15, and d7 at n0 = 21, all remaining
identically equal to {3, n −2} through n = 60.
3.2
Exponential Disproof for w(d) = 4d and In-Kernel Closure of n = 18–28
We now prove Theorem 1.1(b). For any C > 1, separating positive from non-positive surpluses
in (7) gives
D(3),Cd
i
(n) = Gi(C; n) −
X
s∈Adm(3)
n
d(s)≤0
si Cd(s).
Since Cd(s) ≤1 whenever d(s) ≤0, the remainder is bounded in absolute value by | Adm(3)
n | =
2Fn+1 (Proposition 2.1(a)). Multiplying by Cn and using (8) yields the exact sufficient condition
for D(3),Cd
L+1 (L + M + 1) < 0:
2CnFn+1 < −
a⊤
CML
CE M M
C
1
(n = L + M + 1).
(16)
Proof of Theorem 1.1(b). Specialize to C = 4 and position i = 6 (L = 5). Define the row vector
rk := a⊤
4 M5
4 EMk
4 and the explicit positive Perron–Frobenius cone vector [5] u := (25, 8, 60, 53)⊤.
Direct integer arithmetic (Lean thm07–thm08) verifies:
1. 2M4u = (376, 120, 906, 800)⊤≥(375, 120, 900, 795)⊤= 15u componentwise, and u ≤601.
Since M4 ≥0 entrywise, induction on m ≥0 gives
15mu ≤2mMm
4 u ≤60 · 2mMm
4 1.
2. Every coordinate of r22 is strictly negative:
r22 =
 −72 720 472 146 865 530 339 328, −185 545 802 210 876 663 529 472,
−22 590 573 191 780 045 422 592, −3 852 779 896 195 984 130 048
,
and −r22 · u = 4 862 009 947 363 841 450 967 040 > 4 446 492 542 943 557 352 161 280 = 60 · 2 ·
428F29.
9


--- PAGE 10 ---
3. For all n ≥3, 4Fn+1 ≤7Fn (equivalently Fn−1 ≤3Fn−2, which holds because Fn−3 ≤Fn−2
implies Fn−1 = Fn−2 + Fn−3 ≤2Fn−2 ≤3Fn−2), hence 4mF29+m ≤7mF29 for all m ≥0.
For every n = 28 + m ≥28 (M = 22 + m), combining the three inequalities with 14m ≤15m
yields
60 · 2m2 · 428+mF29+m
 ≤60 · 2 · 428F29 · (2 · 7)m ≤15m60 · 2 · 428F29

< 15m(−r22 · u) ≤60 · 2m(−r22Mm
4 1) = 60 · 2m(−a⊤
4 M5
4 EM22+m
4
1).
Canceling 60 · 2m > 0 establishes (16), hence D(3),4d
6
(n) < 0 for all n ≥28 (Lean thm08).
Finally, the finite bridge 18 ≤n ≤28 is computed by exact integer dynamic programming
directly inside the Lean 4.36.0 kernel (thm09, zero axioms), giving the exact values in Table 1:
D(3),4d
6
(18) = +6048 and D(3),4d
6
(n) < 0 for every 19 ≤n ≤28. Combining both ranges proves
D(3),4d
6
(n) < 0 for all n ≥19.
Table 1: Left: Verified stabilization onsets n0(w) for odd monomial weights w(d) = d2r+1 through
n = 60. Right: Exact in-kernel Lean 4.36.0 DP bridge (thm09, zero axioms) for D(3),4d
6
(n) over
18 ≤n ≤28, closing the gap to the Perron–Frobenius cone threshold n ≥28.
Weight w(d)
Last transient n
Stable n0
negw(n) (n0 ≤n ≤60)
d1
6
7
{3, n −2}
d3
11
12
{3, n −2}
d5
14
15
{3, n −2}
d7
20
21
{3, n −2}
n
D(3),4d
6
(n)
n
D(3),4d
6
(n)
18
+6 048
24
−159 424
19
−19 188
25
−652 512
20
−36 064
26
−1 016 160
21
−2 672
27
−1 505 196
22
−111 696
28
−3 950 496
23
−175 132
≥28
< 0 (cone)
4
Infinite Phase-Transition Cascade and Universal Scaling Law
Let ρ(C) := maxj≥2 |λj(C)|/λ1(C) < 1 denote the Perron–Frobenius spectral gap ratio of T(C),
and let ˜ρ(C) ∈(ρ(C), 1) be any strictly intermediate constant (absorbing any Jordan-block
polynomial factors). Because D(3),Cd
i
(n) = λ1(C)n−i(vL(C)⊤1) σi(C) + OC(λ1(C)n−i˜ρ(C)n−i +
φn) as n →∞(with vL(C)⊤1 > 0, vL(C)⊤vR(C) = 1 rescaled to match (vR(C))1 = 1, and
λ1(C) > φ for all C > 1), the sign of D(3),Cd
i
(n) for all large n is determined by σi(C) :=
a(C)⊤T(C)i−1EvR(C). For i = 3m (m ≥2), the v1 study bracketed sign reversals C∗
m only
for m ∈{2, 3, 4, 5}, leaving existence for m ≥6 and the asymptotic law open. We now prove
Theorem 1.2 in full generality.
Proof of Theorem 1.2. Part (a): Unconditional existence for all m ≥2. Let vb
R(t) denote the
biorthogonal Perron eigenvector of Lemma 3.1(c) and vR(et) = (vb
R(t))−1
1 vb
R(t) the eigenvector
normalized by (vR)1 = 1; since (vb
R(t))1 > 0 on [0, δ0], we have σ3m(et) = (vb
R(t))−1
1 h3m−1(t). At
t = 0 (C = 1), Lemma 3.1(c) gives h3m−1(0) = 0, hence σ3m(1) = 0, while Lemma 3.2(b) gives
d
dt


t=0 σ3m(et) = (vb
R(0))−1
1 h′
3m−1(0) = (vb
R(0))−1
1 c3m−1/(
√
5 β(0)) > 0 (since 3m −1 ≥5̸ = 2
for every m ≥2). Hence σ3m(C) > 0 for all C > 1 sufficiently close to 1. Conversely, for
fixed m ≥2 as C →∞, part (b) below (taking τ →0+ along m fixed, C →∞) yields
10


--- PAGE 11 ---
σ3m(C)/(Cλ1(C)3m−1) →Ψ(0) = −1 < 0. By continuity of σ3m(C) on (1, ∞) and the Interme-
diate Value Theorem, there exists C∗
m ∈(1, ∞) with σ3m(C∗
m) = 0.
Part (b): Exact singular perturbation and joint scaling limit.
Set ε := C−2/3 > 0 (so
C = ε−3/2) and define the diagonal similarity matrix D := diag(1, ε, ε−1, ε−1). A direct matrix
multiplication shows that
M(ε) := C−1/3D−1T(C)D = P0 + εP1 + ε2P2,
(17)
where
P0 =





0
1
0
0
0
0
1
0
1
0
0
0
1
0
0
0




,
P1 =





0
0
1
0
0
0
0
0
0
0
0
0
0
0
0
0




,
P2 =





0
0
0
0
0
0
0
0
0
0
0
1
0
0
0
0




.
The characteristic polynomial of M(ε) is
det
µI4 −M(ε)
 = µ4 −εµ2 −(1 + ε3)µ −ε2.
At ε = 0, this reduces to µ(µ3 −1) = 0, so P0 has four simple eigenvalues µ0(0) = 1, µ1(0) =
ω = e2πi/3, µ2(0) = ω2, and µ3(0) = 0. By analytic perturbation theory [3], for small ε > 0 there
are four analytic eigenvalue branches µj(ε) with λ1(C) = C1/3µ0(ε), where µ3(ε) = −ε2 + O(ε4)
and, for j ∈{0, 1, 2}, differentiating µ4
j −εµ2
j −(1 + ε3)µj −ε2 = 0 at ε = 0 (using ω3j = 1) gives
(4ω3j −1)µ′
j(0) = ω2j, i.e.,
µj(ε) = ωj + ω2j
3 ε + O(ε2) = ωj
1 + ωj
3 ε + O(ε2)

(j = 0, 1, 2).
(18)
Consequently, using ω −1 = −3
2 + i
√
3
2 ,
µ1(ε)
µ0(ε)
3m−1
= ω−1 exp
3m −1
3
(ω −1)ε + O(mε2)

= ω2 exp
 
−3
2τ + i
√
3
2 τ
!
1 + o(1)

uniformly as m →∞, ε →0, mε →τ on any compact subset of (0, ∞) (and likewise with
τ →0+ when m is fixed and ε →0).
The j = 2 ratio is its complex conjugate, while
|µ3(ε)/µ0(ε)|3m−1 = O(ε6m−2) = o(1).
Next, for j ∈{0, 1, 2}, the right and left eigenvectors of P0 for ωj are
uR,j = (1, ωj, ω2j, ω2j)⊤,
u⊤
L,j = (1, ω2j, ωj, 0),
u⊤
L,juR,j = 3.
Since D and E are diagonal, D−1ED = E. Moreover, a(C)⊤D = (C, 0, C−1/3, 0) = C(e⊤
1 +ε2e⊤
3 ),
and the normalized Perron eigenvector vR(C) with (vR(C))1 = 1 satisfies D−1vR(C) = uR,0 +
O(ε) = (1, 1, 1, 1)⊤+ O(ε), so ED−1vR(C) = (1, 1, −1, −1)⊤+ O(ε). Expanding
σ3m(C)
C λ1(C)3m−1 = (e⊤
1 + ε2e⊤
3 )
M(ε)
µ0(ε)
3m−1
E
D−1vR(C)

in the analytic eigenbasis of M(ε) yields the three leading spectral amplitudes:
j = 0 :
(e⊤
1 uR,0)(u⊤
L,0EuR,0)
3
· 1 = 1 + 1 −1
3
= 1
3,
j = 1 :
(e⊤
1 uR,1)(u⊤
L,1EuR,0)
3
· ω2 = (1 + ω2 −ω)ω2
3
= ω2 + ω −1
3
= −2
3,
j = 2 :
−2/3 = −2
3.
Summing the j = 0, 1, 2 contributions yields
σ3m(C)
C λ1(C)3m−1 = 1
3 −2
3e−3
2 τ+i
√
3
2 τ −2
3e−3
2 τ−i
√
3
2 τ + o(1) = Ψ(τ) + o(1),
11


--- PAGE 12 ---
uniformly on compact subsets of (0, ∞), proving part (b).
Part (c): Uniqueness of τ∗, universal m3/2 scaling, and pure-Q certificates. Differentiating (2)
yields
Ψ′(τ) = 4
3e−3
2 τ
 
3
2 cos
 √
3
2 τ
!
+
√
3
2 sin
 √
3
2 τ
!!
=
4
√
3 e−3
2 τ sin
 √
3
2 τ + π
3
!
.
For every τ ∈[0, 4π
3
√
3)—which strictly contains [0, π/
√
3] since 4
3 > 1—we have
√
3
2 τ + π
3 ∈[π/3, π),
hence Ψ′(τ) > 0 strictly. For every τ ≥π/
√
3,
4e−3
2 τ ≤4e−
√
3
2 π < 4e−2.7206 < 0.264 < 1,
whence Ψ(τ) ≥1
3(1 −4e−3
2 τ) > 0.245 > 0. Since Ψ(0) = −1 < 0 and Ψ(π/
√
3) > 0, Ψ has a
unique positive root τ∗∈(0, π/
√
3).
Evaluating Ψ(τ) in pure rational arithmetic via alternating Taylor–Lagrange series of e−3
2 τ
and cos(
√
3
2 τ) certifies Ψ(7655099/107) < 0 < Ψ(7655100/107), and Lean thm10 certifies the
integer inequalities 14930472 · 76551003 < 1033 < 14930492 · 76550993, proving α∗= τ −3/2
∗
∈
(1.493047, 1.493049).
Finally, to deduce limm→∞C∗
m/m3/2 = α∗for every sequence of zeros C∗
m ∈(1, ∞) of
σ3m(C) = 0, we exclude both bounded subsequences and extreme scaling ratios τm := mC∗−2/3
m
→
0 or ∞.
First, for C = et ∈(1, eδ0] with δ0 from Lemma 3.1, the expansion h3m−1(t) =
λ1(et)3m−1α(t) + ˜h3m−1(t) with α(t) =
2
5β(0)t + O(t3) and |˜h3m−1(t)| ≤C3(1.05)3m−1t (since
˜h3m−1 is odd) implies that for all sufficiently large m and all t ∈(0, δ0],
h3m−1(t) ≥λ1(et)3m−1t
 
1
5β(0) −C3
1.05
1.58
3m−1!
> 0.
Second, on any compact interval [eδ0, K], the Perron–Frobenius spectral gap ratio maxj≥2 |λj(C)|/λ1(C)
is uniformly bounded below 1, while the Perron amplitude is strictly positive everywhere on (1, ∞):
because columns 1, 2 of T(et) carry et and columns 3, 4 carry e−t, we have
d
dtT(et) = T(et)E;
differentiating T(et)vR(t) = λ1(et)vR(t) and left-multiplying by vL(t)⊤(with v⊤
LvR = 1) gives
the exact Feynman–Hellmann identity
vL(C)⊤E vR(C) = vL(C)⊤T(C)E vR(C)
λ1(C)
= C λ′
1(C)
λ1(C)
=
C −C−1
4λ1(C)3 −2λ1(C) −(C + C−1) > 0
(19)
for every C > 1 (as ∂λP(λ1, C) > 0 at the largest real root of (11)). Hence σ3m(C) > 0
uniformly on (1, K] for all sufficiently large m, forcing C∗
m →∞. Similarly, in the regime
C →∞, equation (18) gives |µ1(ε)/µ0(ε)| = 1 −1
2ε + O(ε2), so for sufficiently large τ1 we have
σ3m(C)/(Cλ1(C)3m−1) > 1
6 > 0 whenever mε ≥τ1, while for sufficiently small τ0 > 0 we have
σ3m(C)/(Cλ1(C)3m−1) < −1
2 < 0 whenever mε ≤τ0. Thus τm ∈[τ0, τ1] for all large m, every
accumulation point of (τm) is a zero of Ψ in (0, ∞), and uniqueness of τ∗yields τm →τ∗, i.e.,
C∗
m/m3/2 = τ −3/2
m
→τ −3/2
∗
= α∗.
For each m ∈{2, . . . , 8}, we compute pure-Q interval enclosures of λ1(C) (via Sturm/bisection
on (11)) and vR(C) (from the explicit rational formula in λ1(C)), and certify strictly opposite
signs of σ3m(am) > 0 > σ3m(bm) plus σ3m±1 > 0 at both endpoints (Table 2).
5
Universal All-k ≥3 Sylvester Resolution of Section 8
We now turn to the Section 8 remark on k ≥4 in Miyadera [4] and prove Theorem 1.3, establishing
a single closed-form Sylvester framework valid for every run-length bound k = m + 1 ≥3.
12


--- PAGE 13 ---
Table 2: Pure-Q certified phase-transition cascade brackets C∗
m ∈(am, bm) for m = 2, . . . , 8
(i = 3m), showing convergence of C∗
m/m3/2 to α∗= τ −3/2
∗
≈1.493048, strict positivity of
neighboring positions i = 3m ± 1 at both endpoints, and exact rational witness numerator digit
counts from verify_teacher_habit_v2.py.
m
i = 3m
am
bm
am/m3/2
σ3m(am)
σ3m(bm)
σ3m±1 > 0
Digits (am, bm)
2
6
3.548
3.549
1.2544
> 0
< 0
Yes
(97, 97)
3
9
7.431
7.432
1.4301
> 0
< 0
Yes
(107, 103)
4
12
11.816
11.817
1.4770
> 0
< 0
Yes
(108, 117)
5
15
16.708
16.709
1.4944
> 0
< 0
Yes
(122, 125)
6
18
22.072
22.073
1.5018
> 0
< 0
Yes
(122, 138)
7
21
27.874
27.875
1.5051
> 0
< 0
Yes
(145, 117)
8
24
34.088
34.089
1.5065
> 0
< 0
Yes
(143, 159)
∞
∞
α∗= τ −3/2
∗
∈(1.493047, 1.493049)
Universal limit Ψ(τ∗) = 0
5.1
Block-Toeplitz Reduction and the Universal Sylvester Matrix 2Zk
For general k = m + 1 ≥3, an admissible key in Adm(k)
n
is a sequence of alternating runs of
lengths r1, r2, . . . , rℓ∈{1, . . . , m} with P rj = n. Equivalently, the transfer automaton has 2m
states {(+1, 1), . . . , (+1, m), (−1, 1), . . . , (−1, m)}; acting on column state vectors (u+, u−)⊤(the
transpose of the row-vector convention used for T(C) in Section 2 when k = 3), its unweighted
2m × 2m transition matrix decomposes into m × m blocks:
Tk(1) =
 
S
R
R
S
!
,
Sr,c = δr,c+1,
Rr,c = δr,0
(0 ≤r, c ≤m −1),
where the block sum Bk := R + S and block difference Ak := S −R are precisely the companion
matrices in (3).
In the symmetric/antisymmetric basis (u+ + u−, u+ −u−), Tk(1) block-
diagonalizes into diag(Bk, Ak), while the first derivative
d
dt


t=0 Tk(et) = EkTk(1) maps the
symmetric subspace to the antisymmetric subspace via Bk and vice versa via Ak. Differentiating
G(k)
L+1(et; L + M + 1) once at t = 0 therefore expresses W (k)
L+1(L + M + 1) = 2D(k),d
L+1 (L + M + 1)
directly in terms of the Sylvester matrix sums
Σp(Bk, Ak) :=
p−1
X
j=0
Bp−1−j
k
Aj+1
k
(p ∈{L, M}).
Lemma 5.1 (Universal Order, Explicit Sylvester Solution, and Bilinear Matrix). For every
m = k −1 ≥2, let Ak, Bk, Uk, 2Zk be defined by (3)–(4).
(a) Am+1
k
= Im and Ar
k̸ = Im for all 1 ≤r ≤m (Lean thm11).
(b) (2Zk)Ak −Bk(2Zk) = 2Ak identically (Lean thm12), and by telescoping (Lean thm15),
2 Σp(Bk, Ak) = (2Zk)Ap
k −Bp
k(2Zk)
for every p ≥0.
(c) The column sums of 2Zk satisfy Pm−1
r=0 (2Zk)r,c = c+1, and for all 0 ≤t ≤m and 0 ≤c < m,
1⊤(2Zk)At
k

c =
(
c + 1
c < m −t,
−(m −c)
c ≥m −t
(Lean thm13).
(d) For all 0 ≤r, c < m,
2Uk −Uk(2Zk) −(Uk(2Zk))⊤
r,c = 2 min
rc, (m −r)(m −c)

(Lean thm14).
13


--- PAGE 14 ---
Proof. (a) For any vector v = (v0, . . . , vm−1)⊤, define its (m + 1)-periodic zero-sum extension
˜vj := vj mod (m+1) if j mod (m + 1) < m and ˜vj := −Pm−1
r=0 vr if j ≡m (mod m + 1). By
induction on t, (At
kv)j = ˜vj+tm for all 0 ≤j < m. Setting t = m + 1 gives (Am+1
k
v)j = ˜vj = vj,
whereas for 1 ≤r ≤m and v = e0, (Ar
ke0)0 = ˜vrm = ˜vm+1−r ∈{0, −1}̸ = 1.
(b) For any 0 ≤r, c < m, ((2Zk)Ak)r,c = −(2Zk)r,0 + 1c+1<m(2Zk)r,c+1, while (Bk(2Zk))r,c =
Pm−1
j=0 (2Zk)j,c for r = 0 and (2Zk)r−1,c for r ≥1. For any prefix 0 ≤N ≤m,
N−1
X
j=0
(2Zk)j,c =
(
N(c −m)
N ≤c,
c(c −m) + (3c −m + 2) + (N −c −1)(c + 1)
N > c.
(20)
Setting N = m gives Pm−1
j=0 (2Zk)j,c = c(c −m) + 3c −m + 2 + (m −c −1)(c + 1) = c + 1. Direct
case-by-case comparison across r = 0 and r ≥1 (c+1 < r, c+1 = r, c+1 > r, c = m−1) verifies
((2Zk)Ak −Bk(2Zk))r,c = 2(Ak)r,c identically. The telescoping identity follows by induction on p:
2
BkΣp+Ap+1
k
 = Bk
(2Zk)Ap
k−Bp
k(2Zk)
+
(2Zk)Ak−Bk(2Zk)
Ap
k = (2Zk)Ap+1
k
−Bp+1
k
(2Zk).
(c) By induction on t: at t = 0 the row is (c + 1)m−1
c=0 , and right-multiplication by Ak maps
a row w to c 7→−w0 + 1c+1<mwc+1, which shifts the sign boundary one step left at each step
t 7→t + 1 for 0 ≤t ≤m −1.
(d) Since (Uk)r,j = 1j<m−r, (Uk(2Zk))r,c = Pm−r−1
j=0
(2Zk)j,c. Substituting (20) with N =
m −r (and symmetrically N = m −c) splits cleanly into r + c < m (where m −r > c and
m −c > r, yielding 2 −[(m −r)(c + 1) + (m −c)(r + 1) −. . . ] = 2rc) and r + c ≥m (where
m−r ≤c and m−c ≤r, yielding 0−(m−r)(c−m)−(m−c)(r −m) = 2(m−r)(m−c)). Since
(m −r)(m −c) −rc = m(m −r −c), the two regimes coincide with 2 min(rc, (m −r)(m −c)).
Applying Lemma 5.1(b)–(d) yields the exact decomposition (5) in four lines. Observe that
Bx
ke0 = (t(m)
x
, t(m)
x−1, . . . , t(m)
x−m+1)⊤for all x ≥0 (with t(m)
<0 = 0), and direct entrywise inspection
confirms the intertwining identities UkBk = B⊤
k Uk, UkAk = A⊤
k Uk, and Uke0 = 1, whence
1⊤Bp
k = e⊤
0 UkBp
k = (Bp
ke0)⊤Uk. Splitting d(s) = sL+1 + dpref(s) + dsuff(s) around position
i = L + 1 in W (k)
L+1(L + M + 1) = P
s∈Adm(k)
n sL+1d(s):
• the self-term contributes P
s s2
L+1 = | Adm(k)
n | = 21⊤BL+M
k
e0 = 2(BM
k e0)⊤Uk(BL
k e0);
• in the (u+ + u−, u+ −u−) basis, Tk(et) = diag(etIm, e−tIm)Tk(1) has derivative T ′
k(1) =
EkTk(1) 7→
 0
Ak
Bk
0

, so differentiating the M suffix transitions yields P
s sL+1dsuff(s) =
21⊤ΣM(Bk, Ak)(BL
k e0);
• by palindrome reversal (L ↔M), P
s sL+1dpref(s) = 21⊤ΣL(Bk, Ak)(BM
k e0).
Substituting 2Σp(Bk, Ak) = (2Zk)Ap
k −Bp
k(2Zk) and 1⊤Bp
k = (Bp
ke0)⊤Uk immediately gives
W (k)
L+1(L + M + 1) = (BM
k e0)⊤
2Uk −Uk(2Zk) −
Uk(2Zk)
⊤
(BL
k e0)
+ 1⊤(2Zk)AM
k (BL
k e0) + 1⊤(2Zk)AL
k (BM
k e0)
= Qk(L, M) + gk(M, L) + gk(L, M),
which is (5) (manifestly symmetric in (L, M) since Qk is symmetric).
5.2
Complete Proof of the Sharp k = 3/k = 4/k ≥5 Trichotomy
Lemma 5.2 (Universal m-bonacci and Boundary Bounds). For every m ≥2 and all x, p ≥0:
(a) t(m)
x
= 2x−1 for all 1 ≤x ≤m, and t(m)
x
≤t(m)
x+1 ≤2t(m)
x
for all x ≥0.
(b) For 1 ≤L < m, PL−1
j=0 (j + 1) t(m)
L−(j+1) = 2L −1.
(c) For all x ≥1 and p ≥0, −gk(p, x) ≤(2m −1)t(m)
x
≤(4m −2)t(m)
x−1.
14


--- PAGE 15 ---
(d) For 1 ≤L < m and all p ≥0, −gk(p, L) ≤(m −1)2L + 1.
Proof. All four parts are proved in Lean thm16. Briefly: (a) follows by strong induction on x ≤m
via 1 + Px−2
i=0 2i = 2x−1 and the telescoping identity t(m)
x+2 = 2t(m)
x+1 −t(m)
x−m+1 ≤2t(m)
x+1; (b) follows
by induction on L < m splitting off j = 0; (c) uses −gk(p, x) ≤Pm−1
j=0 (m−j)t(m)
x−j ≤mt(m)
x
+(m−
1) Pm−1
j=1 t(m)
x−j ≤(2m−1)t(m)
x
; and (d) evaluates PL
j=0(m−j)t(m)
L−j = m·2L−(2L−1) = (m−1)2L+1
using (b).
Proof of Theorem 1.3(c). By symmetry in (L, M), assume 0 ≤L ≤M.
Case k = 3 (m = 2): Here Q3(L, M) = 2FMFL (with t(2)
x
= Fx+1). For L = 2 and
M ≥4, 2FMF2 + g3(2, M) = −FM −2FM−1 ≤−7 while g3(M, 2) ≤F3 + 2F2 = 4, so
W (3)
3 (M+3) ≤−3 < 0. For L̸ = 2, M̸ = 2, and L+M+1 ≥7: if L ≥5 then 2FLFM ≥5(FL+FM)
strictly dominates −(g3(M, L) + g3(L, M)) ≤(3FL + 2FL−1) + (3FM + 2FM−1) < 5(FL + FM);
the remaining small L ∈{0, 1, 3, 4} are checked directly (Lean thm17).
Case k = 4 (m = 3): Direct evaluation gives W (4)
4 (7) = W3(3, 3) = −8 (and concrete
enumeration of all 88 keys in Adm(4)
7
confirms D(4),1
4
(7) = 0 and D(4),d
4
(7) = −4 in Lean thm03).
For 5 ≤L ≤M, t(3)
L−2, t(3)
M−2 ≥t(3)
3
= 4, so the two cross terms 4t(3)
M−1t(3)
L−2 + 4t(3)
M−2t(3)
L−1 ≥
16(t(3)
L−1 + t(3)
M−1) strictly dominate −(g4(M, L) + g4(L, M)) ≤10(t(3)
L−1 + t(3)
M−1) by Lemma 5.2(c).
For L ∈{0, 1, 2, 3, 4} and M ≥5, expanding t(3)
M = t(3)
M−1 + t(3)
M−2 + t(3)
M−3 yields W3(L, M) > 0
across all four residues M mod 4; the finite 5 × 5 grid excluding (3, 3) is strictly positive (Lean
thm18).
Case k ≥5 (m ≥4): We partition all pairs 0 ≤L ≤M into five exhaustive regimes (Lean
thm19–thm20):
1. Free regime (L+M < m): Every nonzero term in gk(M, L) has j ≤L < m−M, hence positive
coefficient j + 1 ≥1, so gk(M, L) ≥t(m)
L
≥1, similarly gk(L, M) ≥1, and Qk(L, M) ≥0,
giving Wk(L, M) ≥2 > 0.
2. Bulk regime (m ≤L ≤M): Retaining only the four terms (r, c) ∈{1, 2}2 in Qk(L, M)
(where (Qk)r,c = 2rc since m ≥4) and applying t(m)
x−1 ≤2t(m)
x−2 gives
Qk(L, M) ≥2
t(m)
M−1 + 2t(m)
M−2
t(m)
L−1 + 2t(m)
L−2
 ≥8 t(m)
M−1t(m)
L−1.
Since L −1, M −1 ≥m −1, Lemma 5.2(a) yields t(m)
L−1, t(m)
M−1 ≥2m−2, so
Qk(L, M) ≥4 · 2m−2t(m)
L−1 + t(m)
M−1
 = 2mt(m)
L−1 + t(m)
M−1

> (4m −2)
t(m)
L−1 + t(m)
M−1
 ≥−gk(M, L) −gk(L, M),
because 2m > 4m −2 for every m ≥4 (16 > 14 at m = 4 and doubles each step)!
3. Left boundary (L = 0, M ≥m): Here Qk(0, M) ≥0, gk(M, 0) ≥−m, and gk(0, M) ≥
t(m)
M
+ 2t(m)
M−1 ≥2m−1 + 2 · 2m−2 = 2m > m, so Wk(0, M) > 0.
4. Mixed regime (1 ≤L < m, L ≤M, L + M ≥m, with m ≥7 or M ≥m): Group
Qk(L, M) + gk(L, M) by t(m)
M−r for 0 ≤r < m:
Qk(L, M) + gk(L, M) =
m−1
X
r=0
γr(L) t(m)
M−r,
γr(L) :=
m−1
X
c=0
(Qk)r,c t(m)
L−c +
(
r + 1
r < m −L,
−(m −r)
r ≥m −L.
Remarkably, γr(L) ≥0 for every r ≥2: for r < m −L this is immediate; for r ≥m −L,
the single term c = m −r ∈{1, . . . , L} contributes (Qk)r,m−r t(m)
L−(m−r) ≥2r(m −r) ≥
15


--- PAGE 16 ---
4(m −r) > m −r! Retaining only r = 0 (γ0 = 1) and r = 1 (using Lemma 5.2(b) to compute
PL
c=1 2c t(m)
L−c = 2(2L −1)) yields
Qk(L, M) + gk(L, M) ≥t(m)
M
+

2(2L −1) + 1L<m−1 · 2 −1L=m−1 · (m −1)

t(m)
M−1.
By Lemma 5.2(d), −gk(M, L) ≤(m −1)2L + 1.
• If L < m −1, the r = 1 term is 2L+1t(m)
M−1 and t(m)
M
≥2; since m ≥7 ∨M ≥m implies
2t(m)
M−1 ≥m, we get t(m)
M
+ 2L+1t(m)
M−1 ≥2 + m2L > (m −1)2L + 1.
• If L = m−1, the r = 1 term is (2m−m−1)t(m)
M−1 with M ≥m−1 and t(m)
M−1 ≥2min(M,m)−2;
for m ≥7 or M ≥m we have 2min(M,m)−2 ≥m and 2m −m −1 ≥2m−1, whence
(2m −m −1)2min(M,m)−2 ≥m2m−1 > (m −1)2m−1 + 1.
5. Finite Case-4b pairs (m ∈{4, 5, 6}, 1 ≤L ≤M < m, L + M ≥m): Exactly 4 + 6 + 9 = 19
pairs remain, listed in Table 3; all 19 satisfy Wk(L, M) ≥22 > 0, verified inside the Lean
kernel (case4b_19_pairs).
This exhausts all m ≥4 and all L, M ≥0, completing the proof of Theorem 1.3.
Table 3: All 19 finite Case-4b pairs (m ∈{4, 5, 6}, 1 ≤L ≤M < m, L + M ≥m) with exact
W (m+1)
L+1
(L + M + 1) = 2D(m+1),d
L+1
(L + M + 1) ≥22, completing the universal all-k ≥5 strict
positivity proof (Lean case4b_19_pairs).
(m, L, M)
(k, n, i)
W
(m, L, M)
(k, n, i)
W
(m, L, M)
(k, n, i)
W
(4, 1, 3)
(5, 5, 2)
22
(5, 2, 4)
(6, 7, 3)
94
(6, 2, 5)
(7, 8, 3)
216
(4, 2, 2)
(5, 5, 3)
22
(5, 3, 3)
(6, 7, 4)
94
(6, 3, 3)
(7, 7, 4)
114
(4, 2, 3)
(5, 6, 3)
36
(5, 3, 4)
(6, 8, 4)
168
(6, 3, 4)
(7, 8, 4)
216
(4, 3, 3)
(5, 7, 4)
56
(5, 4, 4)
(6, 9, 5)
296
(6, 3, 5)
(7, 9, 4)
408
(5, 1, 4)
(6, 6, 2)
52
(6, 1, 5)
(7, 7, 2)
114
(6, 4, 4)
(7, 9, 5)
408
(5, 2, 3)
(6, 6, 3)
52
(6, 2, 4)
(7, 7, 3)
114
(6, 4, 5)
(7, 10, 5)
768
(6, 5, 5)
(7, 11, 6)
1440
6
Verification Architecture, Scope Boundaries, and Open Prob-
lems
6.1
Standalone Lean 4.36.0 Formalization and Exact Axiom Audit
Unlike v1—whose Lean files verified only standalone arithmetic helpers detached from Adm(k)
n —our
v2 Lean 4.36.0 library (teacher_habit_v2, zero Mathlib, compiled with -DwarningAsError=true)
defines the concrete admissible key list admList k n :
List (List Bool), exact surplus
surplus, and exact weighted bias D_comb k w n i.
Five theorems (thm01, thm02, thm03,
thm06, thm08) are proved directly end-to-end over admList and D_comb, while the remaining
fifteen theorems (thm04, thm05, thm07, thm09, thm10, thm11–thm20) formalize the reduced
algebraic, DP, Sylvester, and m-bonacci engines whose combinatorial bridges to Adm(k)
n
and
D(k),w
i
(n) are proved in Sections 2, 3.2, and 5 and cross-checked by direct enumeration in Python:
• TeacherHabit/Combinatorics.lean (thm01–thm05): direct admList/D_comb theorems | Adm(3)
n | =
2Fn+1, | Adm(4)
n | = 2tn, and kernel enumeration of all 88 keys in Adm(4)
7
(D(4),1
4
(7) = 0,
D(4),d
4
(7) = −4, D(4),1
3
(7) = 8, D(4),d
3
(7) = 20); plus the reduced sumSurplus/noRun3 maxi-
mizer and w(d) = 2d2 gap (thm04–thm05).
16


--- PAGE 17 ---
Figure 1: Global quantitative overview of Theorems 1.1–1.3. (a) Certified pure-Q phase-transition
cascade C∗
m (m = 2, . . . , 8, with higher cascade m = 9, . . . , 12) tracking the universal scaling
law τ −3/2
∗
m3/2 (α∗≈1.4930).
(b) Universal scaling function Ψ(τ) =
1
3 −4
3e−3
2 τ cos(
√
3
2 τ)
showing the unique positive root τ∗≈0.76551 and strict tail positivity > 0.245 for τ ≥π/
√
3.
(c) Polynomial–exponential dichotomy (k = 3): odd-polynomial weights d1, d3, d5, d7 stabilize
to negw(n) = {3, n −2} at onsets n0 = 7, 12, 15, 21, whereas w(d) = 4d fails permanently for all
n ≥19. (d) All-k proportional trichotomy at the critical midpoint (2k −1, k) (k = 3, 4, 5, 6, 7):
k = 3 has infinitely many negative entries, k = 4 has the unique exception (7, 4) 7→−8, and
every k ≥5 is strictly positive.
17


--- PAGE 18 ---
• TeacherHabit/Transfer.lean (thm06–thm10): direct admList/D_comb structural induction
equating G_comb_scaled with (a⊤
CML
CEMM
C )1 for all C, L, M (thm06) and direct end-to-end
disproof D_comb 3 (4ˆd) (28+m) 6 < 0 for all m ≥0 (thm08); plus M4 cone invariance
(thm07), exact in-kernel DP engine dpExp4Pos6 for n = 18–28 (thm09, zero axioms), and
Q(
√
5) edge bounds, C = 10 vector certificate, and integer α∗propagation from τ∗(thm10; the
transcendental bracket Ψ(τlo) < 0 < Ψ(τhi) is certified in verify_teacher_habit_v2.py).
• TeacherHabit/SylvesterAllK.lean (thm11–thm15): universal matrix identities on matA,
matB, matZ2, matU (Ak
k = Im, (2Zk)Ak −Bk(2Zk) = 2Ak, boundary row, bilinear matrix
(Qk)r,c = 2 min(rc, (m −r)(m −c)), and matrix Sylvester telescoping).
• TeacherHabit/PositivityAllK.lean (thm16–thm20): structurally recursive fuel-based m-
bonacci sequence mbon (100% kernel-reducible) and the complete k = 3, k = 4, and universal
all-k ≥5 positivity theorems for the Sylvester formula WK m L M (including the 19 finite
Case-4b pairs).
Table 4 records the verbatim #print axioms output of lean/AuditAxioms.lean together with
the exact scope tag (Direct over admList/D_comb vs. Engine on the reduced algebraic/DP
model): every theorem has 0 sorryAx and 0 Lean.ofReduceBool; thm03 and thm09 use no ax-
ioms whatsoever, thm01, thm02, and thm05 use only [propext, Quot.sound], and the remaining
15 theorems use only standard Lean 4 core [propext, Classical.choice, Quot.sound].
Table 4: Exact per-theorem scope and axiom audit from lean/AuditAxioms.lean (Lean 4.36.0,
-DwarningAsError=true, 0 sorryAx, 0 Lean.ofReduceBool). Scope tags distinguish Direct
theorems over concrete admList/D_comb from Engine theorems on reduced algebraic/DP models.
ID
Scope
Formalized Lean Statement
Exact Lean Axioms
thm01
Direct
|admList 3 n| = 2Fn+1 (n ≥1)
[propext, Quot.sound]
thm02
Direct
|admList 4 n| = 2tn (n ≥1)
[propext, Quot.sound]
thm03
Direct
admList 4 7: | · | = 88, D1
4 = 0, Dd
4 = −4, D1
3 = 8,
Dd
3 = 20
None (0 axioms)
thm04
Engine
Unique maximizer ε∗(↔) on sumSurplus/noRun3
[propext, Classical.choice, Quot.sound]
thm05
Engine
Super-exponential dominance 23m+22m2 < 2(m+2)2
[propext, Quot.sound]
thm06
Direct
G_comb_scaled over admList 3 n = (a⊤
CML
CEMM
C )1
[propext, Classical.choice, Quot.sound]
thm07
Engine
M4 Perron–Frobenius cone invariance and 4Fn+1 ≤
7Fn
[propext, Classical.choice, Quot.sound]
thm08
Direct
r18, r22 < 0 and D_comb 3 (4ˆd) (28+m) 6 < 0 (∀m)
[propext, Classical.choice, Quot.sound]
thm09
Engine
In-kernel DP engine dpExp4Pos6 for n = 18, . . . , 28
None (0 axioms)
thm10
Engine
κ = (3φ −4)/5, cL > 0 (∀L̸ = 2), C = 10, α∗propaga-
tion
[propext, Classical.choice, Quot.sound]
thm11
Engine
Universal exact order Ak
k = Ik−1 (∀k ≥2)
[propext, Classical.choice, Quot.sound]
thm12
Engine
Universal Sylvester (2Zk)Ak−Bk(2Zk) = 2Ak (∀k ≥3)
[propext, Classical.choice, Quot.sound]
thm13
Engine Universal boundary row 1⊤(2Zk)At
k (∀k ≥3, 0 ≤t ≤
m)
[propext, Classical.choice, Quot.sound]
thm14
Engine Universal bilinear matrix (Qk)r,c = 2 min(rc, (m −
r)(m −c))
[propext, Classical.choice, Quot.sound]
thm15
Engine
Universal matrix Sylvester telescoping identity (∀m, p)
[propext, Classical.choice, Quot.sound]
thm16
Engine Universal m-bonacci identities and gk linear/small-L
bounds
[propext, Classical.choice, Quot.sound]
thm17
Engine
k = 3 sign classification for WK 2 L M (L + M + 1 ≥7)
[propext, Classical.choice, Quot.sound]
thm18
Engine
k = 4 unique negative exception WK 3 3 3 = -8
[propext, Classical.choice, Quot.sound]
thm19
Engine
All-k ≥5 constructive positivity bounds for WK m L M
[propext, Classical.choice, Quot.sound]
thm20
Engine Universal all-k ≥5 strict positivity:
WK m L M > 0
(∀m ≥4)
[propext, Classical.choice, Quot.sound]
6.2
AST-Audited Zero-Float Verification Suite
The companion script scripts/verify_teacher_habit_v2.py uses exclusively arbitrary-precision
int and fractions.Fraction, enforces a self-AST audit (7,313 AST nodes, 0 float liter-
als, 0 banned numerical imports, 0 float-returning divisions), and executes 6,191 exact as-
sertions (canonical report SHA-256 922d29733bac1b9d73fa14692ffdec0d5f3dab97ff8fd9e5
a344aa4fbd319df8), backed by 6/6 passing pytest suites in tests/test_teacher_habit_
18


--- PAGE 19 ---
v2.py. It cross-checks: (1) direct enumeration vs. transfer matrix; (2) the odd-polynomial
stabilization onsets through n = 60; (3) the w(d) = 4d cone and DP bridge; (4) the pure-Q
Taylor–Lagrange root brackets for τ∗, α∗, and all seven cascade thresholds C∗
2, . . . , C∗
8; and
(5) exact universal Sylvester and Wk sign audits across 3 ≤k ≤15 plus uniform-weight audits
for k = 4 (n ≤18, unique non-positive entry (7, 4) 7→0) and k = 5 (n ≤16, zero non-positive
entries).
6.3
Scope Transparency and Remaining Open Problems
For full precision, we record two natural boundaries that remain open beyond the theorems
proved here:
1. Even Polynomial Weights w(d) = d2r (r ≥1) for k = 3: For even powers, sid(s)2r is
odd under sign-flip s 7→−s, so the full generating sum P
s∈Adm(3)
n sid(s)2r vanishes identically
and (10) does not apply directly; instead D(3),d2r
i
(n) is a half-space moment P
d(s)>0 sid(s)2r
requiring saddle-point / Fourier-inversion extraction of 1d>0 [2].
Proving an analogous
uniform rescue theorem for arbitrary positive polynomials (including even degrees) is a clean
analytic-combinatorics problem.
2. All-n Uniform Weight w ≡1 for k ≥4: While Theorem 1.3 completely resolves the
proportional weight w(d) = d for all k ≥3 and all n ≥1, and our exact audit confirms
D(4),1
i
(n) > 0 for all (n, i)̸ = (7, 4) with n ≤18 (with D(4),1
4
(7) = 0) and D(5),1
i
(n) > 0 for
all n ≤16, an all-n proof for the uniform half-space sum D(k),1
i
(n) (k ≥4) via local-limit /
ballot-reflection expansions remains an attractive open direction.
Artifact and Reproducibility Statement
All Lean 4.36.0 sources, axiom audit logs, zero-float verification scripts, pytest suites, figure
generation code, and JSON verification reports are archived under the MIT license at
https://github.com/lluiseriksson/teacher-habit-conjecture-v2
with persistent record page https://airr.science/papers/ARR-2026-2QTQ7DZNHH9EN8MM/.
References
[1] Rajendra Bhatia and Peter Rosenthal. How and why to solve the operator equation AX −
XB = Y . Bulletin of the London Mathematical Society, 29(1):1–21, 1997.
[2] Philippe Flajolet and Robert Sedgewick. Analytic Combinatorics. Cambridge University
Press, Cambridge, 2009.
[3] Tosio Kato. Perturbation Theory for Linear Operators. Classics in Mathematics. Springer,
Berlin, reprint of the 1980 edition, 1995.
[4] Ryohei Miyadera. A habit of a teacher: an exact formula for a weighted version and a
computer-assisted proof of the original puzzle, 2026.
[5] Eugene Seneta. Non-negative Matrices and Markov Chains. Springer Series in Statistics.
Springer, New York, revised printing of 2nd edition, 2006.
19
