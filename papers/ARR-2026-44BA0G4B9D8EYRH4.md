# An Unconditional Lower Bound R_n > 251/500 for Turán's Pure Power Sum Constant via Dual Defect Conservation, Discrete Gronwall Self-Coherence, and Lean 4 Kernel Verification

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-44BA0G4B9D8EYRH4/](https://airr.science/papers/ARR-2026-44BA0G4B9D8EYRH4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-44BA0G4B9D8EYRH4/ARR-2026-44BA0G4B9D8EYRH4-v1.pdf](https://airr.science/papers/ARR-2026-44BA0G4B9D8EYRH4/ARR-2026-44BA0G4B9D8EYRH4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-44BA0G4B9D8EYRH4` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number Theory, Complex Analysis
- **Keywords:** Turan power sum method, Erdos Problem 519, pure power sum constant, Newton identities, discrete Gronwall inequality, interval arithmetic certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.70/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202644ba0g4b9d8eyrh4.v1](https://n2t.net/ark:/77985/a1arr202644ba0g4b9d8eyrh4.v1)

## How to Cite

> Lluis Eriksson (2026). An Unconditional Lower Bound R_n > 251/500 for Turán's Pure Power Sum Constant via Dual Defect Conservation, Discrete Gronwall Self-Coherence, and Lean 4 Kernel Verification. AIRR.SCIENCE, ARR-2026-44BA0G4B9D8EYRH4 (v1). https://airr.science/papers/ARR-2026-44BA0G4B9D8EYRH4/

```bibtex
@article{arr_2026_44ba0g4b9d8eyrh4,
  author  = {Lluis Eriksson},
  title   = {{An Unconditional Lower Bound R_n > 251/500 for Turán's Pure Power Sum Constant via Dual Defect Conservation, Discrete Gronwall Self-Coherence, and Lean 4 Kernel Verification}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-44BA0G4B9D8EYRH4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-44BA0G4B9D8EYRH4/},
}
```

## Abstract

For every integer n >= 1, let R_n:= min_{max_i |z_i| = 1} max_{1 <= k <= n} |sum_{i=1}^n z_i^k| and C_42:= limsup_{n -> infty} R_n denote Turán's pure power sum minimum and its asymptotic constant (Erdős Problem #519; Constant 42a in Tao's Optimization Problems catalog). Improving upon Biró's classical bound R_n >= 1/2 (1994) and ineffective R_n > 1/2 (2000), as well as the recent unrefereed computational lower bounds 501/1000 = 0.501 of Huang (2026) and 401/800 = 0.50125 of Feng (Dec 7, 2026; checked by an unformalized C++ grid of 104,558-146,335 leaves), we give a completely self-contained proof that R_n > 251/500 = 0.502 for every integer n >= 1, and hence C_42 >= 251/500 = 0.502. Our improvement rests on five elementary, strictly finite-k analytic upgrades to the first-escape two-Newton-identity framework: (i) dual defect-position conservation laws combined with a negative radial excess term -2 q^2 (3 - sqrt(2)) delta_j and exact finite-sum piecewise AM-GM (zero discretization error); (ii) algebraic sublinear growth with alpha_0 = 2/3 reducing 1/k from O(t) to O(t^{3/2}) via a single square root; (iii) an exact second-moment identity 2 W_1 + M_2 - M = k(k-1)A with two-step monotone feedback tightening the variance bound to <= 0.234791 across all leaves; (iv) a discrete Gronwall self-coherence theorem built from completing the square at gamma_1 = 5/3, a two-sided polynomial propagator sandwich (k/(j+1))^{2/5} <= prod_{m=j+1}^{k-1}(1 + 2/(5m)) < (k/j)^{2/5} that rigorously controls sign-indefinite forcing terms with an exact +s_X/30 correction, and a two-branch center-of-mass Chebyshev shift lifting coherence from c = 0.9656 to h >= 0.9756 at the tightest leaf; and (v) derivative-free algebraic monotonicity reductions eliminating all calculus from interval exclusion. Together, these compress the required parameter-space partition by 35x-50x to 768 outer leaves (2,665 inner v-leaves, 2,944 h-interval checks) in exact 30-bit integer arithmetic with minimum strict margin +3609/2^30 approx +3.361e-6. All rational gates, six global polynomial telescoping/propagator/positivity theorems, finite-sum combinatorial identities, algebraic monotonicities, sound 30-bit arithmetic primitives, and every leaf of the complete 22-shard certificate are formally verified inside the standalone Init-only Lean 4.36.0 kernel (0 sorry, 0 native_decide, axiom footprint [propext, Quot.sound]), corroborated by an AST-audited zero-float Python replay.

## Full Text

An Unconditional Lower Bound Rn > 251
500 for Turán’s
Pure Power Sum Constant via Dual Defect
Conservation, Discrete Gronwall Self-Coherence, and
Lean 4 Kernel Verification
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

AIRR.SCIENCE • ARR-2026-44BA0G4B9D8EYRH4 • v1 • 2026-12-09

December 9, 2026

Abstract
For every integer n ≥ 1, let
Rn :=

min

max

n
X

z1 ,...,zn ∈C
1≤k≤n
i=1
max1≤i≤n |zi |=1

zik ,

C42 := lim sup Rn ,
n→∞

denote the Turán pure power sum minimum and its asymptotic constant (Erdős Problem #519;
Constant 42a in Tao’s Optimization Problems catalog). Improving upon Biró’s classical bound
Rn ≥ 1/2 (1994) and ineffective Rn > 1/2 (2000), as well as the recent unrefereed computational
lower bounds 501/1000 = 0.501 of Huang (2026) and 401/800 = 0.50125 of Feng (Dec. 7,
2026; checked by an unformalized C++ grid of 104,558–146,335 leaves), we give a completely
self-contained proof that
Rn >

251
= 0.502
500

for every integer n ≥ 1,

and hence

C42 ≥

251
= 0.502.
500

This improves Feng’s 401/800 = 0.50125 by +0.00075 and Huang’s 501/1000 = 0.501 by +0.001,
while replacing unformalized C++ grid verification with a compact Lean 4 kernel certificate.
Our improvement rests on five elementary, strictly finite-k analytic upgrades to the firstescape two-Newton-identity framework: (i) a pair of dual defect-position conservation laws
Pk−1
Pk−1
V,eff and
i=1 (k − i)ai ∆i ≤ kAδ
i=1 iai ∆i ≤ kA(e − δV,eff ) combined with a negative radial
√
excess term −2q 2 (3 − 2)δj and exact finite-sum piecewise AM–GM (zero discretization error);
(ii) an algebraic sublinear growth bound with α0 = 2/3 reducing 1/k from O(t) to O(t3/2 )
via a single square root; (iii) an exact second-moment identity 2W1 + M2 − M = k(k − 1)A
with two-step iterated feedback collapsing the covariance variance bound from ≈ 0.36 to ≤
0.234791; (iv) a discrete Gronwall self-coherence theorem built from completing the square at
Qk−1
γ1 = 5/3, a two-sided polynomial sandwich (k/(j + 1))2/5 ≤ m=j+1 (1 + 2/(5m)) < (k/j)2/5
that rigorously controls sign-indefinite forcing terms, and a center-of-mass Chebyshev shift
lifting coherence from c = 0.9656 to h ≥ 0.975657 at the tightest leaf; and (v) derivative-free
algebraic monotonicity reductions eliminating all calculus from interval exclusion. Together,
these reduce the required parameter-space partition by 35×–50× to 768 outer leaves (2,665 inner
v-leaves, 2,944 h-interval checks) in exact 30-bit integer arithmetic with minimum strict margin
+3609/230 ≈ +0.000003361. All rational gates, six global polynomial telescoping and positivity
theorems, finite-sum combinatorial identities, algebraic monotonicities, sound 30-bit arithmetic
primitives, and every leaf of the complete 768-outer-leaf certificate are formally verified inside the
standalone Init-only Lean 4.36.0 kernel (0 sorry, 0 native_decide, axiom audit [propext,
Quot.sound]), corroborated by an AST-audited zero-float Python replay.
Keywords: Turán’s power sum method, Erdős Problem #519, pure power sum constant,
Newton identities, discrete Gronwall inequality, Lean 4 formal verification.

1


Table 1: Progression of unconditional lower bounds on Rn and C42 (Erdős Problem #519 / 42a).
Asterisks denote unrefereed results tracked in [7].

1

Reference

Year

Bound q

Excess q − 1/2

Leaves

Formal verification

Atkinson [3]
Biró [4]
Biró [5]
Pinho [7]
Huang [8]
Feng [9]
This work

1961
1994
2000
2026
2026
2026
2026

1/6 ≈ 0.1667
1/2 = 0.500000
> 1/2 (ineff.)
1/2 + 2−4096 *
501/1000 = 0.501000*
401/800 = 0.501250*
251/500 = 0.502000

—
0
>0
2−4096
+0.001000
+0.001250
+0.002000

—
—
—
—
Grid
104,558
2, 944

Classical (later Lean)
Classical
Classical
Unrefereed
Unrefereed (C++/Python)
Unrefereed (C++ only)
Lean 4.36.0 kernel

Introduction and Main Result

One of the foundational problems of Turán’s power sum method [1, 2], popularized also as Erdős
Problem #519 [6], asks for the largest absolute constant c > 0 such that for every integer n ≥ 1 and
every n-tuple of complex numbers z1 , . . . , zn ∈ C normalized by max1≤i≤n |zi | = 1,
M (z1 , . . . , zn ) := max

1≤k≤n

n
X

zik > c.

i=1

Writing Rn := minmaxi |zi |=1 M (z1 , . . . , zn ) and C42 := lim supn→∞ Rn (following the numbering 42a
of Terence Tao’s Optimization Problems catalog [7]), Atkinson [3] established the first absolute lower
bound Rn > 1/6 in 1961, later improved by Biró [4] to Rn ≥ 1/2 in 1994 and shown ineffectively by
Biró [5] to satisfy C42 > 1/2 (and in fact Rn > 1/2 + ε0 for an unspecified absolute ε0 > 0). On the
upper-bound side, multi-block phase constructions give C42 ≤ 0.686360751* [7].
In late 2026, explicit quantitative improvements strictly above 1/2 were obtained in unrefereed
preprints and repositories tracked in [7]: Pinho obtained 1/2 + 2−4096 *, Huang [8] introduced the
first-escape two-Newton-identity covariance reduction to reach Rn > 501/1000 = 0.501*, and Kairui
Feng [9] sharpened the shared defect budget and escape tail to prove Rn > 401/800 = 0.50125* via
an unformalized C++ 4D interval search visiting 104,558 leaves (52-bit) and 146,335 leaves (56-bit),
with a 0.501275 control remaining inconclusive.
The purpose of this paper is to overcome five structural sources of slack in the first-escape
Newton-identity framework, proving a substantially stronger unconditional bound completely from
first principles (without relying on any unrefereed proof step from [8, 9]) and verifying the entire
finite-box exclusion certificate inside the Lean 4.36.0 kernel.
Theorem 1.1 (Main Theorem). For every integer n ≥ 1 and every tuple z1 , . . . , zn ∈ C with
maxi |zi | = 1,
n
X
251
= 0.502.
max
zik >
1≤k≤n
500
i=1
Consequently, Rn > 251/500 for every n ≥ 1, and C42 = lim supn→∞ Rn ≥ 251/500 = 0.502.

Scope of Formal Verification and Self-Contained Proof Architecture
We delineate cleanly what is proved in the manuscript versus what is machine-checked by the
Lean 4.36.0 kernel:
1. Completely Self-Contained Analytic Reduction (Sections 2–7): Every single step
of the reduction from a normalized complex tuple (z1 , . . . , zn ) satisfying max1≤l≤n |Sl | ≤
251/500 to the six-parameter real inequality system (u, z, w, ρ, v, h) is proved in full inside
this manuscript—including the formal power-series Newton identities, first-escape geometry,
and both covariance transfers. Citations to [8, 9] credit priority for the general first-escape
architecture; no logical step of Theorem 1.1 depends on an unrefereed external source.
2


2. Standalone Init-Only Lean 4.36.0 Verification (Section 8): The companion Lean 4.36.0
library (TuranC42, zero Mathlib dependencies, built with strict warnings as errors, 0 sorry, 0
native_decide) formally verifies: (a) all rational parameter gates; (b) all six global polynomial
telescoping, propagator, and positivity theorems; (c) the exact finite-sum combinatorial
P
identities (first and second moments, j<k jbj = kCk−1 −Uk , and both dual defect conservation
laws by induction on k); (d) the exact radial excess, coherence completing-the-square, and
derivative-free algebraic monotonicity lemmas; (e) soundness of all 30-bit outward-rounded
integer arithmetic primitives; and (f) both recursive coverage soundness (outerTree_covers,
innerTree_covers) and strict exclusion of all 768 outer leaves, 2,665 v-leaves, and 2,944
h-interval checks directly inside the Lean 4 kernel via decide, with final axiom footprint
[propext, Quot.sound]. Subsection 8.1 documents the exact 1:1 correspondence between
every inequality in Sections 2–7 and the Lean predicates in CertVerifier.lean. The analytic
bridge from Cn tuples to the real parameter system is proved in Sections 2–7 rather than
formalized in Mathlib; the entire finite-box exclusion layer—which was an unformalized C++
program in [9]—is 100% kernel-verified in Lean 4.

2

First-Escape Setup, Newton Identities, and Growth Gate

Fix n ≥ 1 and z1 , . . . , zn ∈ C with maxi |zi | = 1. Permuting indices so |z1 | = 1 and replacing each
P
zi by zi /z1 leaves |Sl | invariant, where Sl := ni=1 zil . Thus we may assume z1 = 1 and |zi | ≤ 1 for
all 1 ≤ i ≤ n. For n = 1, |S1 | = 1 > 251/500. Fix n ≥ 2 and assume for contradiction that
251
= 0.502
500

|Sl | ≤ q :=

for all 1 ≤ l ≤ n.

(1)

√
Set r := 1/ 2, ξ := q 2 − 1/4 = 501/250,000 = 0.002004, and c := 1207/1250 = 0.9656. Exact
integer arithmetic (Lean 4 theorems gate_coherence, gate_growth_sum, gate_sublinear_alpha0)
verifies the parameter gates
p

2c 1 − c2 > q,
Define the polynomial B(T ) :=
Define for j ≥ 0 and l ≥ 1:
aj := |bj |,

Aj :=

j
X

ai ,

r+

p

ξ+

1
≤ 1,
5

i=2 (1 − zi T ) =

Qn

Cj :=

i=0

j
X

bi ,

1 p
17
2
+ ξ+
r≤ .
2
100
3

Pn−1

j=0 bj T

Xj := |Cj |,

(2)

j , with b = 1 and b = 0 for all j ≥ n.
0
j

Ul :=

i=0

l−1
X

Cj ,

Vl :=

j=0

In the ring of formal power series C[[T ]], since z1 = 1 gives 1 − Sm = −

l−1
X

Xj .

j=0
m
i=2 zi ,

Pn

n
∞
X
−zi T
T B ′ (T ) X
=
=
(1 − Sm )T m .
B(T )
1
−
z
T
i
m=1
i=2

Multiplying by B(T ) = j≥0 bj T j and reading off the coefficient of T l (1 ≤ l ≤ n) gives lbl =
Pl−1
Pl−1
P
j
j≥0 Cj T , we
j=0 bj Sl−j . Similarly, letting F (T ) := B(T )/(1 − T ) =
j=0 bj (1 − Sl−j ) = Cl−1 −
have
∞
X
T
T B ′ (T )
T F ′ (T )
=
+
=
(2 − Sm )T m .
F (T )
1−T
B(T )
m=1
P

Multiplying by F (T ) and reading off [T l ] (1 ≤ l ≤ n) gives lCl = l−1
j=0 Cj (2 − Sl−j ) = 2Ul −
Pl−1
j=0 Cj Sl−j . Rearranging both identities gives the two exact Newton identities:
P

Cl−1 − lbl =

l−1
X

bj Sl−j ,

2Ul − lCl =

j=0

l−1
X

Cj Sl−j

(1 ≤ l ≤ n).

j=0

By the triangle inequality and (1), |Cl−1 − lbl | ≤ qAl−1 and |2Ul − lCl | ≤ qVl for all 1 ≤ l ≤ n.
3

(3)


Lemma 2.1 (First Escape and Basic Enclosures). Under (1), there exists a smallest index k ∈
{1, . . . , n − 1} such that bj =
̸ 0, Cj−1 =
̸ 0, and the unsigned angle θj := ∠(Cj−1 , bj ) ∈ [0, π/4] for
all 1 ≤ j < k, while bk ̸= 0, Ck−1 ̸= 0, and θk ∈ (π/4, π/2). Putting A := Ak−1 , X := Xk−1 ,
x0 := Ck−1 /X, s := X/A = r + t, U := Uk , V := Vk , v := V /(kA), R := kX/V = s/v,
Pk−1
P
jaj , W0 := k−1
M := j=0
j=0 Aj , ∆j := cos θj − r ≥ 0, and yj := aj ∆j ≥ 0 for 1 ≤ j < k, we have:
1. Xj and δj := Xj − rAj are nondecreasing on 0 ≤ j < k, with δ0 = 1 − r, δk−1 = tA, and
Dj := δj − (1 − r) ≥ 0 satisfying D0 = 0, Dj − Dj−1 ≥ yj for 1 ≤ j < k, and Dk−1 = eA,
where e := t − (1 − r)/A ∈ [0, t).
2. 0 < t ≤ (q − 1/2)/r. Setting u := rt/(q − 1/2) ∈ (0, 1], rs = 1/2 + (q − 1/2)u, and
P := q 2 − s2 /2 = (q − 1/2)(1 − u)(q + rs) ≥ 0, the vectors d := (Ck−1 − kbk )/A and µ := dx̄0 /r
satisfy |d|2 = s2 /2 + zP for some z ∈ [0, 1], with
√
a := |µ|2 = s2 + 2zP,
|x′ − rs| ≤ zP (x′ := Re µ),
σ 2 := q 2 − |d|2 = (1 − z)P.
3. k ≥ 104 and A ≥ 104, with the coarse growth bound
Aj
5
≤ 1 + eA
j+1
4

(0 ≤ j < k),

t 1 − 5r−1
1
1
5
4 w
≤ + e=
,
k
A 4
1−r


(4)

where w := e/t ∈ [0, 1).
Proof. We prove (1)–(2) completely from (3). Note first that X0 = A0 = 1, so X0 = rA0 + (1 − r) >
qA0 (as q < r < 1). Suppose inductively that for some j ∈ {1, . . . , n}, Xj−1 ≥ rAj−1 + (1 − r) >
qAj−1 . Then Cj−1 ̸= 0, and the first identity in (3) yields |Cj−1 − jbj | ≤ qAj−1 < Xj−1 , which forces
bj ̸= 0. Hence the unsigned angle θj := ∠(Cj−1 , bj ) ∈ [0, π] is well-defined. Moreover, θj < π/2,
2
2
because cos θj ≤ 0 would give |Cj−1 − jbj |2 = Xj−1
− 2jXj−1 aj cos θj + j 2 a2j ≥ Xj−1
> q 2 A2j−1 . If
θj ≤ π/4, then cos θj ≥ r > 0, so
2
Xj2 = |Cj−1 + bj |2 = Xj−1
+ 2Xj−1 aj cos θj + a2j ≥ (Xj−1 + aj cos θj )2 ,

and taking nonnegative square roots gives Xj − Xj−1 ≥ aj cos θj = raj + yj . Consequently,
δj − δj−1 = (Xj − Xj−1 ) − raj ≥ yj ≥ 0, so Xj ≥ Xj−1 and Xj ≥ rAj + (1 − r) > qAj , advancing
the induction. If θj ≤ π/4 held for every 1 ≤ j ≤ n − 1, then Xn−1 > qAn−1 would force bn =
̸ 0,
contradicting bn = 0. Therefore a smallest index k ∈ {1, . . . , n − 1} exists with θk ∈ (π/4, π/2) and
θj ∈ [0, π/4] for all 1 ≤ j < k. Summing δj − δj−1 ≥ yj ≥ 0 from j = 1 to k − 1 yields item (1),
with tA = δk−1 ≥ δ0 = 1 − r > 0 so t > 0 and e = t − (1 − r)/A ∈ [0, t).
At escape k, put d′ := dx̄0 = s − (kbk /A)x̄0 . Because ∠(Ck−1 , bk ) = θk ∈ (π/4, π/2), the rotated
vector (kbk /A)x̄0 has modulus ℓ := kak /A > 0 and argument ±θk , so Re d′ = s − ℓ cos θk and
| Im d′ | = ℓ sin θk . Since sin θk > cos θk > 0, we obtain | Im d′ | > ℓ cos θk = s − Re d′ > 0. By
elementary algebra,
q 2 ≥ |d′ |2 = (Re d′ )2 + (Im d′ )2 > (Re d′ )2 + (s − Re d′ )2 =


s2
s 2
s2
+ 2 Re d′ −
≥
.
2
2
2

√
In particular s/ 2 = r(r + t) ≤ q, giving 0 < t ≤ (q − 1/2)/r and P = q 2 − s2 /2 = (q − 1/2)(1 −
u)(q + rs) ≥ 0. Writing |d|2 = |d′ |2 = s2 /2 + zP with z ∈ [0, 1] gives σ 2 = q 2 − |d|2 = (1 − z)P ,
a = |µ|2 = |d′ |2 /r2 = s2 + 2zP
, and 2(Re d′ − s/2)2 ≤ zP ; multiplying by 1/r2 = 2 yields
√
(x′ − rs)2 ≤ zP , i.e., |x′ − rs| ≤ zP , proving item (2).
For item (3), expanding |Cj−1 − jbj |2 ≤ q 2 A2j−1 for 1 ≤ j < k with cos θj = r + ∆j and
1 − r2 = 1/2 gives
1 2
(jaj − rXj−1 )2 ≤ q 2 A2j−1 − Xj−1
+ 2Xj−1 jyj ≤ ξA2j−1 + 2Xj−1 jyj ,
2
4

(5)


using Xj−1 ≥ rAj−1 . Taking square roots and√applying 2Xj−1 jyj ≤ 51 Xj−1 + 52 jyj together with
Xj−1 ≤ Aj−1 and the second gate in (2) (r + ξ + 1/5 ≤ 1) gives
p


jaj ≤ r +

p

ξ+

5
1
5
Aj−1 + jyj ≤ Aj−1 + jyj .
5
2
2

Hence for every 1 ≤ j < k,
Aj
Aj−1
jaj − Aj−1
5
5
−
=
≤
yj ≤ yj .
j+1
j
j(j + 1)
2(j + 1)
4
Summing from i = 1 to j (starting at A0 /1 = 1) gives Aj /(j + 1) ≤ 1 + 54 ji=1 yi ≤ 1 + 54 eA.
Evaluating at j = k −1 and dividing by A gives 1/k ≤ 1/A+ 54 e. Substituting 1/A = (t−e)/(1−r) =
(1 − w)t/(1 − r) and e = wt yields (4). Since 5r − 1 > 0, the maximum over w ∈ [0, 1] occurs at
w = 0, giving 1/k ≤ tmax /(1 − r) = (q − 1/2)/(r(1 − r)) < 0.00966 < 1/103, so k ≥ 104 (and likewise
1/A ≤ tmax /(1 − r) < 1/103, hence A ≥ 104).
P

3

Dual Defect-Position Conservation and Exact Finite-Sum AM–
GM

Define the normalized excess integral δV := (V −rW0 )/(kA) and effective defect integral δV,eff := δV −
1 Pk−1
(1 − r)/A = kA
j=0 Dj . Since 0 ≤ Dj ≤ Dk−1 = eA, we have δV,eff ∈ [0, e], so ρ := δV,eff /e ∈ [0, 1]
(with ρ = 0 if e = 0) and δV = (1 − w + wρ)t.
Lemma 3.1 (Dual Defect-Position Conservation Laws). For every k ≥ 1,
k−1
X

k−1
X

i=1

i=1

(k − i)yi ≤ kA δV,eff ,

i yi ≤ kA (e − δV,eff ).

(6)

Proof. Since D0 = 0 and yi ≤ Di − Di−1 for 1 ≤ i < k, summation by parts gives
k−1
X

k−1
X

i=1

i=1

(k − i)yi ≤

and

k−1
X
i=1

i yi ≤

k−1
X

(k − i)(Di − Di−1 ) =

k−1
X

Dj − kD0 = kA δV,eff ,

j=0

i(Di − Di−1 ) = kDk−1 −

i=1

k−1
X

Dj = kA(e − δV,eff ).

j=0

Both inequalities are formalized by induction on k in Lean 4 (dual_defect_conservation_left and
dual_defect_conservation_right).
From the first-moment identity W0 + M = kA (first_moment_identity), substituting W0 =
(V − kAδV )/r and M = rV + (M − rV ) gives the exact balance equation


r+

δV
M − rV
1
v = 3rv = 1 +
−
.
r
r
kA

(7)

Observe how (6) resolves a key bottleneck of [9]: small v (large R = s/v) favors small δV (small ρ),
yet by Lemma 3.1 small δV,eff forces the defect mass yi into a narrow boundary layer near i ≈ k,
1 Pk−1
where its contribution to b∗ := kA
j=0 |rXj − jaj | is controlled by the first conservation law;
conversely, large δV,eff shrinks e − δV,eff in the second conservation law.
√
Lemma 3.2 (Negative Radial Excess). Set κ := 2q 2 (3 − 2) > 0. For every 1 ≤ j < k,
2
(jaj − rXj−1 )2 ≤ 2ξXj−1
− κXj−1 δj−1 + 2Xj−1 jyj .

5

(8)


Proof. Substituting rAj−1 = Xj−1 − δj−1 into the first inequality of (5) gives the exact identity
(radial_excess_identity)
1 2
1 2
2
q 2 A2j−1 − Xj−1
= 2q 2 (Xj−1 − δj−1 )2 − Xj−1
= 2ξXj−1
− 2q 2 δj−1 (2Xj−1 − δj−1 ).
2
2
Because rAj−1 ≤ Xj−1 ≤ Aj−1 , we have δj−1 = Xj−1 − rAj−1 ≤ (1 − r)Aj−1 ≤ 1−r
r Xj−1 =
√
√
2
( 2 − 1)Xj−1 , hence 2Xj−1 − δj−1 ≥ (3 − 2)Xj−1 . Multiplying by −2q δj−1 ≤ 0 yields (8).
Theorem 3.3 (Discrepancy Bounds on b∗ and Initial v-Enclosure). Let δV,sh := (δV − t/k)+ . Then
1 Pk−1
b∗ = kA
j=0 |rXj − jaj | satisfies both:
1. (Sharpened Cauchy–Schwarz)
b∗ ≤


r q
+ v 2ξv + 2(e − δV,eff ) − κ δV,sh + .
k

(9)

2. (Exact 4-Step Finite-Sum AM–GM) Fix cutpoints (θ0 , θ1 , θ2 , θ3 )√= (3/5, 17/20, 19/20, 1) and
any integers µ, ν ≥ 0 not both zero. Define inductively M−1 := 2ξ and


Mi := max Mi−1 ,

θi
,
µ(1 − θi ) + νθi


ϕi :=

ξ
Mi
+
Mi
2

(i = 0, 1, 2, 3).

Then ϕ0 ≤ ϕ1 ≤ ϕ2 ≤ ϕ3 and, for every finite k ≥ 1 with zero discretization error,
b∗ ≤

3
X

κ
r
(ϕi − ϕi−1 ) min v, (1 − θi−1 )s −
+ µ δV,eff + ν(e − δV,eff ) + ϕ0 v +
δV,sh . (10)
k
2M3
i=1

In particular, v ∈ [1/5, s] unconditionally.
Proof. Since Xj is nondecreasing, shifting rXj to rXj−1 for 1 ≤ j < k and adding the j = 0 term
1 Pk−1
rX0 = r costs at most r(Xk−1 − 1) + r = rX ≤ rA, giving b∗ ≤ r/k + kA
j=1 |jaj − rXj−1 |.
Pk−1
Pk−1
Moreover, j=1 δj−1 = j=0 δj − δk−1 = kA(δV − t/k) ≥ kAδV,sh .
For (9), dividing (8) by Xj−1 > 0, summing over 1 ≤ j < k, applying Cauchy–Schwarz with
P
weights Xj−1 ( k−1
j=1 Xj−1 ≤ V = kAv), and invoking the second bound in (6) gives (9).
For (10), assign to each j ∈ {1, . . . , k − 1} the index i(j) ∈ {0, 1, 2, 3} with θi(j)−1 k < j ≤ θi(j) k
√
s
(where θ−1 := 0), and apply AM–GM u ≤ 2suj + 2j with sj := Xj−1 Mi(j) > 0 to (8):
|jaj − rXj−1 | ≤ Xj−1 ϕi(j) −

κ
j
δj−1 +
yj .
2Mi(j)
Mi(j)

x
Because x 7→ µ(1−x)+νx
is nondecreasing on [0, 1], every j ≤ θi k satisfies j/Mi ≤ µ(k − j) + νj.
κ
Since Mi(j) ≤ M3 and δj−1 ≥ 0, we have − 2Mκ δj−1 ≤ − 2M
δj−1 . Since M 7→ ξ/M + M/2 is
3
i(j)
√
nondecreasing for M ≥ 2ξ, we have ϕ0 ≤ ϕ1 ≤ ϕ2 ≤ ϕ3 , and Abel summation gives
k−1
X
j=1

Xj−1 ϕi(j) = ϕ0

k−1
X

Xj−1 +

j=1

3
X
i=1

(ϕi − ϕi−1 )

X

Xj−1 .

1≤j<k
j>θi−1 k

The number of integers j ∈ {1, . . . , k −1} satisfying j > θi−1 k is (k −1)−⌊θi−1 k⌋ < (k −1)−(θi−1 k −
P
1) = (1 − θi−1 )k for every integer k ≥ 1. Because Xj−1 ≤ X = sA and k−1
j=1 Xj−1 ≤ V = kAv,
each inner sum is bounded by min(kAv, (1 − θi−1 )ksA) with zero +1/k error. Combining with
Lemma 3.1 yields (10).
Finally, Xj ≤ X = sA gives v = V /(kA) ≤ s ≤ r + (q − 1/2)/r < 0.711. From (9) together with
k ≥ 104, ξ = 0.002004, and e ≤ tmax < 0.00283, we obtain the coarse bound
q
r
b∗ ≤
+ 0.711 · (2 · 0.002004 · 0.711 + 2 · 0.00283) < 0.0068 + 0.0778 < 0.085.
104
Hence by (7), |M − rV |/(kA) ≤ b∗ < 0.085 and δV ≥ 0 imply v ≥ (1 − b∗ )/(3r) > 0.915/2.122 >
0.431 > 1/5.
6


4

Algebraic Sublinear Growth and O(t3/2 ) Escape-Index Bound

In [9], the growth bound A/k ≤ 1 + eA yielded only 1/k = O(t), inflating both the escape tail
L = kak /V and the shift term r/k. Because rXj−1 ≈ r2 Aj−1 = 12 Aj−1 , the sequence Aj actually
grows like O(j 2/3 ) rather than O(j), compressing 1/k to O(t3/2 ) via pure rational polynomial
telescoping.
Lemma 4.1 (Polynomial Telescoping for α0 = 2/3). For every integer m ≥ 2,


Consequently, defining Qj :=
every k ≥ 2:

1+

2 3  m 2
≤
.
3m
m−1

Qj

m=1 (1 + 2/(3m))

k−1
X

Qj
3
3
= (1 − Qk−1 ) ≤ ,
j
2
2
j=1

−1 for j ≥ 0 (with Q

Qk−1 ≥

3 −2/3
k
,
5

0 = 1, Q1 = 3/5), we have for

Qj
397
≤
for j ≥ ⌈k/2⌉.
Qk−1
250

(11)

Proof. Clearing denominators, (3m + 2)3 (m − 1)2 ≤ (3m)3 m2 is equivalent for m = j + 2 (j ≥ 0) to
the exact identity (poly_alpha0_telescope)
(3(j + 2))3 (j + 2)2 − (3(j + 2) + 2)3 (j + 1)2 = 45j 3 + 280j 2 + 560j + 352 > 0.
k−1
For the first item of (11), Qj−1 − Qj = Qj · 2/(3j) telescopes directly to j=1
Qj /j = (3/2)(Q0 −
Qk−1
Qk−1
Qk−1 ). For the second, m=1 (1 + 2/(3m)) = (5/3) m=2 (1 + 2/(3m)) ≤ (5/3)(k − 1)2/3 < (5/3)k 2/3 .
For the third, when k ≥ 2 and j ≥ ⌈k/2⌉ (for k = 2, j = 1 gives Q1 /Q1 = 1; for k ≥ 3,
Q
2/3 < 22/3 ≤ 397/250 since
j ≥ 2), telescoping gives Qj /Qk−1 = k−1
m=j+1 (1 + 2/(3m)) ≤ ((k − 1)/j)
3973 = 62,570,773 > 62,500,000 = 4 · 2503 (gate_two_pow_two_thirds).

P

Theorem 4.2 (Sublinear Escape-Index Bound). Set ε0 := 17/100. Whenever (397/85)e < 1/2,
Qup :=

(1−w)t
3
60
1−r + 2 (r + ε0 )t + 17 δV,eff
1 − 397
85 e

5
3/2
t 1 − 5r−1
1
4 w
≤ min
,
Qup
.
=⇒
k
1−r
3


Proof. Using Xj−1 ≤ rAj−1 + tA in (5) and applying AM–GM
jaj ≤ (r + ε0 )(rAj−1 + tA) +
By the third gate in (2), 1/2 +
gives

p

√

ξAj−1 +

p

!

(12)

2Xj−1 jyj ≤ ε0 Xj−1 + 2ε10 jyj gives

1 p

50
50
jyj =
+ ξ + ε0 r Aj−1 + (r + ε0 )tA + jyj .
17
2
17

ξ + ε0 r ≤ 2/3. Dividing by j, adding Aj−1 , and multiplying by Qj

Qj Aj − Qj−1 Aj−1 ≤ (r + ε0 )tA

50
Qj
+ Qj yj .
j
17

Summing from j = 1 to k − 1 (with Q0 A0 = 1), applying the first identity in (11), and splitting
Pk−1
j=1 Qj yj at J := ⌈k/2⌉:
• For 1 ≤ j < J, we have k − j ≥ k/2, so Qj yj ≤ Q1 · k2 (k − j)yj = (6/(5k))(k − j)yj ; summing
via (6) yields at most (6/5)AδV,eff .
• For J ≤ j ≤ k − 1, Lemma 4.1 gives Qj ≤ (397/250)Qk−1 , so summing yields at most
(397/250)Qk−1 eA.
Noting (50/17) · (6/5) = 60/17 and (50/17) · (397/250) = 397/85, dividing by A and solving
q for Qk−1
−2/3
3/2
gives Qk−1 ≤ Qup . By (11), k
≤ (5/3)Qup , so 1/k ≤ ((5/3)Qup )
= ((5/3)Qup ) (5/3)Qup .

7


5

Exact Second-Moment Collapse and v1 Feedback

k−1 2
k−1
k−1
Let M2 :=
j=0 j aj , W1 :=
j=0 jAj , V1 :=
j=0 jXj , and set the normalized moments
P
2
2
m1 := M/(kA), m2 := M2 /(k A), v1 := V1 /(k A), and b2 := k21A k−1
j=0 j|rXj − jaj |.

P

P

P

Lemma 5.1 (Exact Second-Moment Identity and v1 Enclosures). For every k ≥ 1,
2W1 + M2 − M = k(k − 1)A,

(13)

+
and consequently, setting δV,1
:= min(t/2, δV ),

r
1  1 − 1/k
m1 
r
+
1 − m2 −
+
1 − m2 +
+ δV,1
.
δV ≤ v1 ≤
2
k
2
2
k

(14)

Proof. Identity (13) is proved by induction on k (second_moment_identity), alongside W0 + M =
P
kA (first_moment_identity). From V1 − rW1 = k−1
j=0 jδj : on the upper side, 0 ≤ δj ≤ tA gives
2

+
jδj ≤ k(k−1)
.
tA ≤ k2 tA, while j ≤ k gives jδj ≤ k δj = k 2 AδV , so (V1 − rW1 )/(k 2 A) ≤ δV,1
2
On the lower side, because j and δj are both nondecreasing on 0 ≤ j < k, Chebyshev’s sum
P
k−1 Pk−1
k−1
1
inequality yields k−1
j=0 jδj ≥ 2
j=0 δj = 2 kAδV . Substituting W1 = 2 (k(k − 1)A − M2 + M )
and noting 0 ≤ M ≤ kAm1 gives (14).

P

P

P

Theorem 5.2 (Weighted Discrepancy b2 and Second-Moment Bound). Let v1+ ≥ v1 . Then b2
satisfies both:
1. (Cauchy–Schwarz) b2 ≤ r(s−v)
+
k

q

v1+ 2ξv1+ + 2(e − δV,eff ) .


2. (Exact 3-Step Finite-Sum AM–GM) For cutpoints
√ (θ̃0 , θ̃1 , θ̃2 ) = (13/20, 22/25, 1) and any
integers µ, ν ≥ 0 not both zero, defining M̃−1 := 2ξ, M̃i := max(M̃i−1 , θ̃i2 /(µ(1 − θ̃i ) + ν θ̃i )),
and ϕ̃i := ξ/M̃i + M̃i /2,
2
X

r(s − v)
+ µ δV,eff + ν(e − δV,eff ) + ϕ̃0 v1+ +
(ϕ̃i − ϕ̃i−1 ) min v1+ , (1 − θ̃i−1 )s .
k
i=1

b2 ≤

+
Moreover, any upper bound b+
2 ≥ b2 and m1 ≥ m1 yield both the lower and upper moment bounds

1 − 1/k 4 +
− b2 ,
m2 ≥
5
5

m2 ≤ min

m+
1,

1 4r +
4
m+
1
+
δV,1 + b+
+
5
5
5 2
5k

!

(15)

.

Proof. Shifting rXj to rXj−1 costs k−1
j=1 rj(Xj − Xj−1 ) = r (k − 1)Xk−1 − (V − Xk−1 ) = r(kX −
V ) = r(s − v)kA, i.e., r(s − v)/k after dividing by k 2 A. Also


P

k−1
X

jXj−1 =

j=1

k−2
X

(i + 1)Xi = V1 + V − kXk−1 ≤ V1 ,

(16)

i=0

since V ≤ kXk−1 . Weighted Cauchy–Schwarz with weights jXj−1 on (5) gives item (1). For item (2),
applying AM–GM with sj = Xj−1 M̃i(j) to (j/k)|jaj − rXj−1 | gives
j
j
j2
|jaj − rXj−1 | ≤ Xj−1 ϕ̃i(j) +
yj .
k
k
k M̃i(j)
θ̃2

2

On j ≤ θ̃i k, kjM̃ ≤ M̃i k · θ̃jk ≤ µ(k − j) + νj since x 7→ x2 /(µ(1 − x) + νx) is nondecreasing on
i

i

i

[0, 1]. Summing by parts with (16) and (k − 1) − ⌊θ̃i−1 k⌋ ≤ (1 − θ̃i−1 )k proves item (2). Finally,
2
|M2 − rV1 | ≤ k 2 Ab+
2 together with (14) and r = 1/2 gives
1 − 1/k 1
1
m+ 
+
− m2 − b+
1 − m2 + 1 + r δV,1
+ b+
2 ≤ m2 ≤
2.
4
4
4
k
8


Solving both linear inequalities for 54 m2 gives (15). Moreover, because the probability weights
P
P
P
pj := aj /A satisfy k−1
pj (j/k)2 ≥ ( pj (j/k))2 =
j=0 pj = 1, Cauchy–Schwarz yields m2 =
(0)−

2
2
m21 ≥ (m−
:= (m−
1 ) . Starting from m2
1 ) , any finite number of monotone feedback iterations
(m)+
(m−1)−
(m)+
(m)+
+
v1
:= 2r (1 − m2
+ m+
≥ b2 (evaluated from item (1) or (2) at v1
), and
1 ι) + δV,1 , b2
(m)−

m2

(m−1)−

:= max(m2

(m)+

, (1 − ι)/5 − 45 b2

(m)+

) preserves v1 ≤ v1

(m)+

, b2 ≤ b2

(m)−

, and m2 ≥ m2

,

(m)+
and concludes with the upper bound (15) at b+
.
2 = b2

Remark 5.3. In the Lean 4 checker checkVLeaf of Section 8, two iterations (m = 1, 2) of the
monotone feedback recurrence from Theorem 5.2 are evaluated in 30-bit outward-rounded integer
arithmetic on each v-leaf; across the verified 2,665-leaf certificate, the maximum recorded upper
bound is maxleaf m+
2 ≤ 0.234791 (down from the trivial bound m2 ≤ m1 ≈ 0.36).

6

Discrete Gronwall Self-Coherence Theorem

In [8, 9],√the coherence h := |Uk |/Vk was bounded below solely by the coarse constant c ≈ 0.9656,
leaving 1 − c2 q ≈ 0.130 as the single largest error term. We now prove a sharp self-coherence
lower bound via a pure-algebraic discrete Gronwall inequality with a two-sided propagator sandwich
that rigorously handles sign-indefinite forcing terms.
Lemma 6.1 (Coarse Coherence Induction). For every 1 ≤ j ≤ k, |Uj | ≥ cVj > 0 (where c =
1207/1250).
Proof. At j = 1, |U1 | = V1 = 1 ≥ c. If |Uj | ≥ cVj > 0 for some 1 ≤ j < k, then |2Uj − jCj | ≤ qVj
by (3). Since 2c > q, Cj =
̸ 0. If ϕj := ∠(U
√ j , Cj ) ≥ π/2
√ then |2Uj − jCj | ≥ 2|Uj | > qVj ; if
2
ϕj ∈ (arccos c, π/2) then |2Uj − jCj | > 2|Uj | 1 − c ≥ 2c 1 − c2 Vj > qVj by (2). Thus cos ϕj ≥ c,
so |Uj+1 | ≥ |Uj | + Xj cos ϕj ≥ c(Vj + Xj ) = cVj+1 .
Lemma 6.2 (Global Polynomial Inequalities for α = 2/5). For every integer m ≥ 2,


1+

2 5  m 2
≤
.
5m
m−1

(17)

For every integer m ≥ 1,
 m + 1 2

m


≤ 1+

2 5
,
5m

For every real x ≥ 0,


1−

2 5  m 2
≤
,
5m
m+1

(m − 1)3 (5m)5 ≤ m3 (5m − 3)5 . (18)


5 3/5
x − x ≤ 1 − x.
2

(19)

Proof. All five inequalities reduce to exact positive-coefficient polynomial identities formally verified in TuranC42/Basic.lean (poly_alpha_upper, poly_alpha_lower, poly_alpha_concavity,
poly_xW_le_one_sub_x, and poly_alpha_propagator_lower):
(5(j + 2))5 (j + 2)2 − (5(j + 2) + 2)5 (j + 1)2 = 4375j 5 + 45500j 4 + 187600j 3
+ 382368j 2 + 383936j + 151168,
(5m + 2)5 − 3125m3 (m + 1)2 = 1875m3 + 2000m2 + 400m + 32,
(5(j + 1))5 (j + 1)2 − (5j + 3)5 (j + 2)2 = 4375j 5 + 20125j 4 + 35350j 3
+ 30282j 2 + 12803j + 2153,
(j + 1)3 (5j + 2)5 − j 3 (5(j + 1))5 = 1875j 6 + 7625j 5 + 12025j 4
+ 9107j 3 + 3296j 2 + 496j + 32,
(2 + 3x)5 − 3125x3 = (x − 1)2 (243x3 + 1296x2 + 304x + 32) ≥ 0.
9


In particular, substituting j = m − 1 ≥ 0 into the fourth identity gives (m − 1)3 (5m)5 ≤ m3 (5m − 3)5 ,
3
which is equivalent to (1 − 5m
)m3/5 ≥ (m − 1)3/5 , i.e., m−2/5 ≤ 53 m3/5 − (m − 1)3/5 for every
P
−2/5 ≤ 5 N 3/5 for every integer N ≥ 1.
m ≥ 1. Telescoping from m = 1 to N yields N
m=1 m
3
Theorem 6.3 (Discrete Gronwall Self-Coherence Theorem). Set γ1 := 5/3, α := 2/5, c0 :=
ξ/4 + 1/144, and c1 := 1/6. Let v1− ≤ v1 , and let ι ∈ (0, 1/2) satisfy 1/k ≤ ι (which holds for the
bound of Theorem 4.2 since k ≥ 104). Define
s

Fend :=

1
,
1−ι


5
v
,
Veff := v − v1− − (s − v)ι −
3
2 +

5
2
v
SA
Veff
:= v Fend − v1− −
,
3
5
2 +

bW :=

q

2Veff (ξVeff + δV,eff ),

together with the finite-k shift quantities
1  5 7 √  t 1 − 5r−1
4 w
ι
sX :=
+
,
v 3 2
1−r

s
2
ηsh := Fend ι + sX .
v
5


Then the final coherence h = |Uk |/Vk satisfies
2  δV,eff + rbW
1
2c0 SA 
Veff + c1 − c0
+ ηsh +
sX .
1−h ≤
3v
3
v
30


(20)

Proof. For every 1 ≤ j < k, set gj := Vj − |Uj | ≥ 0, hj := |Uj |/Vj ∈ [c, 1], and Rj := jXj /Vj .
Expanding |2Uj − jCj |2 ≤ q 2 Vj2 gives
4|Uj |jXj (1 − cos ϕj ) = |2Uj − jCj |2 − (2|Uj | − jXj )2 ≤ q 2 Vj2 − (2|Uj | − jXj )2 .
Since |Uj+1 | − |Uj | ≥ Xj cos ϕj , we obtain gj+1 − gj ≤ Xj (1 − cos ϕj ) ≤ (Vj /j)F (Rj , hj ), where
F (R, h) :=

q 2 − (2h − R)2
R2
q2
= R−h−
+
.
4h
4h
4h

Completing the square at γ1 = 5/3 (coherence_completing_square) gives −R2 /(4h) ≤ −(γ1 /2)R+
(γ12 /4)h. Writing R = 3/2 + (R − 3/2), h = 1 − (1 − h), and 1/h = 1 + (1 − h)/h ≤ 1 + (1 − h)/c
(Lemma 6.1) yields


F (Rj , hj ) ≤ c0 + c1 Rj −

3
+ αreq (1 − hj ),
2

αreq := 1 −

γ12 q 2
11 q 2
2
+
=
+
≤ = α,
4
4c
36 4c
5

where the last inequality is verified by gate_gronwall_alpha. Multiplying by Vj /j gives the linear
recurrence
gj+1 ≤


1+

α
gj + fj ,
j

fj := c0


Vj
3 Vj 
+ c1 Xj −
j
2 j

(1 ≤ j < k),

with g1 = V1 − |U1 | = 0. Define the exact nonnegative propagators wj := k−1
m=j+1 (1 + 2/(5m)) for
1 ≤ j ≤ k − 1 (with the empty product wk−1 = 1). Unrolling the linear recurrence from j = 1 to
k − 1 yields the exact inequality
Q

gk ≤

k−1
X

wj fj .

(21)

j=1

Step 0: Two-sided propagator sandwich and sign-indefinite correction. Because fj can be negative
when Rj < 3/2, we cannot simply bound wj from above inside (21). Instead, we bound wj from
both sides using Lemma 6.2. For every 1 ≤ j ≤ k − 1:
2/5 < (k/j)2/5 (holding trivially at j = k − 1
• By (17), wj = k−1
m=j+1 (1 + 2/(5m)) ≤ ((k − 1)/j)
since 1 < (k/(k − 1))2/5 ).

Q

10


• By the first inequality of (18), 1 + 2/(5m) ≥ ((m + 1)/m)2/5 for all m ≥ 1, so telescoping
yields wj ≥ (k/(j + 1))2/5 (holding with equality 1 = (k/k)2/5 at j = k − 1).
Consequently, using the second inequality of (18) (j −2/5 − (j + 1)−2/5 ≤ 52 j −7/5 for all j ≥ 1), every
1 ≤ j ≤ k − 1 satisfies
 k 2/5

0 ≤

j

− wj ≤

 k 2/5

j

Moreover, because Xi is nondecreasing, Vj =
unconditional pointwise lower bound
fj = c0

−


k 2/5
2  k 2/5 1
≤
.
j+1
5 j
j

(22)

Pj−1

i=0 Xi ≤ jXj , so Vj /j ≤ Xj and c0 > 0 give the


3 
Vj
3 Vj 
1
≥ c1 Xj − Xj = − c1 Xj
+ c1 Xj −
j
2 j
2
2

(1 ≤ j ≤ k − 1).

Writing wj fj = (k/j)2/5 fj +((k/j)2/5 −wj )(−fj ) in (21) and applying (22) yields the unconditionally
valid bound
X  k 2/5 Xj
1 k−1
gk ≤ c0 SA + c1 SB + c1
,
(23)
5 j=1 j
j
α
where SA := k−1
j=1 (k/j) (Vj /j) and SB :=
Pk−1
α
j=1 (k/j) Xj − SB , we rewrite (23) as

P

gk ≤

j=1 (k/j)

Pk−1

α (X − 3 V /j). Since 1 c = 1 and 3 S =
j
2 j
5 1
30
2 A


X  k α
X  k α Xj
2 k−1
2 
1 k−1
Xj + c1 − c0 SB +
c0
,
3 j=1 j
3
30 j=1 j
j

2/5 ≤ 5 k (third
with c1 − 23 c0 > 0. By (4), Xj ≤ Aj ≤ (j + 1)(1 + 54 eA), so using k−1
j=1 (k/j)
3
Pk−1 −7/5
P
−2/5 − j −2/5 ) < 7/2 (by (17)), we have the
inequality of (18)) and j=1 j
((j
−
1)
≤ 1 + 52 k−1
j=2
finite-k bound
X  k 2/5 Xj
1 k−1
1  5 7 −3/5  1
5 
≤
+ k
+ e ≤ sX ,
(24)
Vk j=1 j
j
v 3 2
A 4

P

using k −3/5 ≤ k −1/2 ≤
gk /Vk .

√

1
ι. Thus the propagator-error term contributes at most 30
sX to 1 − h =

α
Step 1: Bounding k−1
j=1 (k/j) Xj . On the k − 1 indices j ∈ {1, . . . , k − 1}, Xj is nondecreasing with
Pk−1
Pk−1
−
1 Pk−1
2
2/5 ≤ 5 (k/(k−1))2/5 ≤
j=1 (k/j)
j=1 Xj = V −1 < kAv and
j=1 jXj = V1 ≥ k Av1 , while k−1
3
5
2/5 ≤ (1 − ι)−1/2 = F
F
(using
Lemma
6.2
and
(k/(k
−
1))
).
We
obtain
two
unconditional
end
end
3
Chebyshev upper bounds:

P

1. (Unshifted branch) Since (k/j)2/5 is strictly decreasing in j, Chebyshev’s sum inequality on
j = 1, . . . , k − 1 gives
X  k 2/5
X  k 2/5
1 k−1
V −1
1 k−1
5
Xj ≤
·
≤ v Fend .
kA j=1 j
kA
k − 1 j=1 j
3

2. (Center-of-mass shifted branch) Applying (17) at m = j + 1 ≥ 2 gives j −2/5 − (j + 1)−2/5 ≥
2
−7/5 ≥ 2 k −7/5 for 1 ≤ j ≤ k − 2, so a := (k/j)2/5 + 2 (j/k) is strictly decreasing
j
5 (j + 1)
5
5
1 Pk−1 2
1
in j ∈ {1, . . . , k − 1}, with exact average k−1
(j/k)
=
.
j=1 5
5 Applying Chebyshev’s sum
2 Pk−1
2
inequality to aj and Xj and subtracting 5k2 A j=1 jXj = 5 v1 ≥ 25 v1− yields
X  k 2/5
1 k−1
5
1
Xj ≤ v
Fend +
kA j=1 j
3
5


11


2
5
2
v
− v1− = v Fend − v1− −
.
5
3
5
2


Taking the minimum of both branches yields identically
X  k 2/5
5
v
1 k−1
5
2
Xj ≤ min vFend , vFend − v1− −
kA j=1 j
3
3
5
2


=

5
v
2
SA
= Veff
.
v Fend − v1− −
3
5
2 +

Step 2: Exact Vj -indexed decomposition of SB . For every 1 ≤ j < k, the first-moment identity
P
Pj−1
jAj−1 = W0 (j) + M (j) (where W0 (j) := j−1
i=0 Ai and M (j) :=
i=0 iai ) multiplied by r gives
rjAj−1 = 32 Vj − (Vj − rW0 (j)) + r(M (j) − rVj ) since r2 = 1/2. Adding j(Xj − Xj−1 ) + jδj−1
and dividing by j yields the exact identity (with the constant 1 − r in δi = 1 − r + Di cancelling
identically):
j−1

Xj −

j−1


3 Vj
1X  rX
= (Xj − Xj−1 ) + Dj−1 −
Di +
(iai − rXi ).
2 j
j i=0
j i=0

Multiplying by (k/j)α and summing over j = 1, . . . , k − 1 splits SB = SB,1 + SB,2 + SB,3 :
• Shift term SB,1 : Abel summation gives
SB,1 =


 α 
k−2
X
k α
k α
k
.
Xk−1 − k α X0 +
Xj
−
k−1
j
j+1
j=1

Dropping −k α X0 < 0 and applying j −2/5 − (j + 1)−2/5 ≤ 25 j −7/5 together with (24) yields
SB,1 /Vk ≤ Fend vs ι + 25 sX = ηsh .
• Excess term SB,2 : Because D0 = 0, swapping the double sum gives
SB,2 =

k−2
X
i=1



k−1
 k α
X
j −1−α  .
− kα
Di 

i+1

j=i+1

−7/5 ≥ 5 ((i +
By the second inequality of (18), j −7/5 ≥ 52 (j −2/5 − (j + 1)−2/5 ), so k−1
j=i+1 j
2
5
3
1)−2/5 − k −2/5 ). Thus every coefficient of Di ≥ 0 is at most 2 − 2 (k/(i + 1))2/5 ≤ 1, proving
P
SB,2 ≤ k−2
i=1 Di ≤ kA δV,eff .

P

• Weighted discrepancy term SB,3 : The i = 0 summand is −rX0 < 0 and drops out. For
1 ≤ i ≤ k − 2, since Xi ≥ Xi−1 , we have iai − rXi ≤ iai − rXi−1 ≤ |iai − rXi−1 |. Swapping
sums gives
SB,3 ≤ r

k−2
X

fi ,
|iai − rXi−1 | W

fi := k 2/5
W

i=1

k−1
X

j −7/5 ≤ Wα (i/k) :=

j=i+1


5  k 2/5
−1 ,
2 i

by (17). Applying AM–GM with a single constant M > 0 (si = Xi−1 M ) to (5) gives
Wα (i/k) |iai − rXi−1 | ≤ Xi−1 Wα (i/k)

 ξ

M

+

M  iWα (i/k)
+
yi .
2
M

By (19), iWα (i/k) ≤ k − i for all 1 ≤ i < k, so i=1 iWα (i/k)yi ≤ kAδV,eff by Lemma 3.1.
For the Xj−1 sum (j = 1, . . . , k − 1), set uk := 1 − 1/k ∈ (0, 1). Since Xj−1 is nondecreasing
P
with k−1
j=1 Xj−1 = V − Xk−1 = kA(v − s/k) ≤ kAvuk (as s ≥ v by V ≤ kXk−1 ), while
Pk−1

−2/5
3/5
1 Pk−1
5 5 −2/5
− 1) = 25
− 25 (Lemma 6.2) and (19) gives uk ≤ 25 + 35 uk ,
j=1 Wα (j/k) ≤ 2 ( 3 uk
k−1
6 uk

we again obtain two unconditional Chebyshev bounds:

(a) (Unshifted) Wα (j/k) is strictly decreasing, so Chebyshev gives
 25
 25
X
1 k−1
5
5 
−2/5
3/5
Xj−1 Wα (j/k) ≤ vuk
uk
−
=v
uk − uk
kA j=1
6
2
6
2

≤ v

5

12

5
5  5
+ uk − uk = v.
3 2
2
3


(b) (Shifted) By (17) at m = j + 1, Wα (j/k) + j/k is strictly decreasing in j ∈ {1, . . . , k − 1}
1 Pk−1
with k−1
j=1 (j/k) = 1/2. Chebyshev yields

 25

 25

X
1 k−1
j
−2/5
3/5
≤ vuk
Xj−1 Wα (j/k) +
uk
−2 =v
uk − 2uk
kA j=1
k
6
6

≤ v

1  5
v
+ uk < v + .
3 2
3
2

5

−
Subtracting k21A k−1
j=1 jXj−1 = v1 − (s − v)/k ≥ v1 − (s − v)ι (from (16)) gives
P
k−1
−
1
5
j=1 Xj−1 Wα (j/k) ≤ 3 v − (v1 − (s − v)ι − v/2).
kA

P

−
5
−(s−v)ι−v/2)+ =
j=1 Xj−1 Wα (j/k) ≤ 3 v−(v
q1
Veff . Optimizing over M > 0 (minM >0 [(ξVeff + δV,eff )/M + 12 Veff M ] = 2Veff (ξVeff + δV,eff ) =

1
Taking the minimum of (a) and (b) gives kA

Pk−1

bW ) gives SB,3 ≤ rkAbW .

Dividing (23) by Vk = kAv yields (20).

7

Self-Contained Covariance Transfer and Algebraic Exclusion

We now derive the full covariance-transfer feasibility system completely from (3), without delegating
any step to external preprints.
Theorem √
7.1 (Covariance Transfer and Feasibility System). Under (1), set D := (R − h)+ ,
L := (rs + P )/(kv),
E :=

qb∗ +

σ 2 (m2 − v 2 D2 )+
,
rv

p

√
m0 := ( a D − E)+ ,

and define
p

A1 := h 4 − 4Rx′ + R2 a,

A2 :=

p

R2 − 2Rh2 x′ + h4 a,

U∗ := L + hE +

q

(1 − h2 )(q 2 − m20 )+ .

Then necessarily
m0 ≤ q,

A1 − A 2 ≤ U ∗ .

(25)

Proof. Set p := Uk /|Uk | (well-defined since |Uk | ≥ cVk > 0), y := x0 p̄ (|y| = 1), Z := p(Ry − h),
P
Pk−1
and m := k−1
j=0 (Xj /V )Sk−j . Since |Sk−j | ≤ q and
j=0 Xj /V = 1, we have |m| ≤ q.
Step 1: Escape tail kak /V ≤ L. At escape k, cos θk < r, so expanding |Ck−1 − kbk |2 ≤ q 2 A2 yields
|Ck−1 − kbk |2 s2
kak
s2
2
−
+
2s
(cos
θ
−
r)
≤
q
−
= P.
k
A
A2
2
A
2
√
√
Hence kak /A ≤ rs + P , and dividing by V /A = kv gives kak /V ≤ (rs + P )/(kv) = L.
Step 2: First covariance transfer (|m − µ(R − hy)| ≤ E). By Lemma 2.1, aj > 0 for all 0 ≤ j < k.
P
Define probability weights νj := aj /A ( j<k νj = 1) and random variables ηj := bj /aj (|ηj | = 1),
Yj := ηj Sk−j , and Hj := (j/k)η̄j on {0, . . . , k − 1}. By the first Newton identity in (3) at l = k,
 ka

k

2

− rs

=

Eν [Y ] =

X
1 k−1
Ck−1 − kbk
bj Sk−j =
= d.
A j=0
A

Since |Yj | = |Sk−j | ≤ q, the variance satisfies Eν [|Y − d|2 ] = Eν [|Y |2 ] − |d|2 ≤ q 2 − |d|2 = σ 2 . Next,
by summation by parts on real and imaginary parts (sum_jb_identity),
k−1
X
j=0

jbj = kCk−1 −

k−1
X

Cj = kXx0 − hV p = V p(Ry − h) = V Z.

j=0

13


k−1
1
V
Conjugating and dividing by kA gives Eν [H] = kA
j=0 j b̄j = kA Z̄ = v Z̄, while its exact second
moment is
X  j 2
1 k−1
2
Eν [|H| ] =
aj = m 2 .
A j=0 k

P

Because |Z| = |Ry − h| ≥ (R − h)+ = D, we have Eν [|H − Eν H|2 ] = m2 − v 2 |Z|2 ≤ (m2 − v 2 D2 )+ .
Now compute the exact difference rV m − dV Z̄:
rV m − dV Z̄ =

k−1
X

rXj Sk−j − kA Eν [H] Eν [Y ]

j=0

=
=

k−1
X

k−1
X

j=0

j=0

(rXj − jaj )Sk−j +

k−1
X

jaj Sk−j − kA Eν [H] Eν [Y ]

(rXj − jaj )Sk−j + kA Eν (H − Eν H)(Y − d) ,


j=0

where we used jaj Sk−j = kaj (j/k)η̄j (ηj Sk−j ) = kAνj Hj Yj . Applying the triangle inequality
(|Sk−j | ≤ q) to the first sum and Cauchy–Schwarz to the covariance yields
q

|rV m − dV Z̄| ≤ qkAb∗ + kA σ 2 (m2 − v 2 D2 )+ .
Notice that Z̄ = p̄(Rȳ − h) = x̄0 y(Rȳ − h) = x̄0 (R − hy) (since p̄ = x̄0 y and y ȳ = 1), so
(d/r)Z̄ = (dx̄0 /r)(R − hy) = µ(R − hy). Dividing by rV = rkAv therefore gives
m − µ(R − hy) ≤

qb∗ +

p

σ 2 (m2 − v 2 D2 )+
= E.
rv

(26)

√
√
Since |µ| = a and |R − hy| ≥ D, the reverse triangle inequality gives m0 = ( a D − E)+ ≤ |m| ≤ q,
proving the first inequality in (25).
Step 3: Second covariance transfer (A1 − A2 ≤ U∗ ). Define probability weights πj := Xj /V
(0 ≤ j < k) and unit-modulus variables uj := p̄Cj /Xj (|uj | = 1). Then Eπ [u] = p̄Uk /V = h and
Eπ [|u − h|2 ] = 1 − h2 , while Eπ [Sk−· ] = m and Eπ [|Sk−· − m|2 ] = Eπ [|Sk−· |2 ] − |m|2 ≤ q 2 − |m|2 ≤
(q 2 − m20 )+ . By the second Newton identity in (3) at l = k (using Ck = Ck−1 + bk ),
X
p̄ k−1
p̄(2Uk − kCk−1 − kbk )
kbk p̄
Cj Sk−j =
Eπ [uSk−· ] =
= 2h − Ry −
.
V j=0
V
V

Applying Cauchy–Schwarz to Eπ [uSk−· ] − hm = Eπ [(u − h)(Sk−· − m)] yields
2h − Ry −

q
kbk p̄
− hm ≤ (1 − h2 )(q 2 − m20 )+ .
V

Substituting hm = hµ(R − hy) + h(m − µ(R − hy)), noting the identity 2h − Ry − hµ(R − hy) =
h(2 − µR) − (R − h2 µ)y, and applying the triangle inequality with Step 1 and (26) gives
h(2 − µR) − (R − h2 µ)y ≤

q
kak
+ h|m − µ(R − hy)| + (1 − h2 )(q 2 − m20 )+ ≤ U∗ .
V

Finally, since |y| = 1, the reverse triangle inequality gives h|2 − µR| − |R − h2 µ| ≤ U∗ . Expanding
|2 − µR|2 = 4 − 4Rx′ + R2 a and |R − h2 µ|2 = R2 − 2Rh2 x′ + h4 a yields A1 − A2 ≤ U∗ .
Lemma 7.2 (Derivative-Free Algebraic Monotonicity). On any closed box h ∈ [h− , h+ ], R ∈
′ , x′ ], a ∈ [a , a ] with 0 < h ≤ h ≤ 1, 0 < R ≤ R , and upper bounds
[R− , R+ ], x′ ∈ [xq
− +
−
+
−
+
− +
E + ≥ E, W + ≥

(q 2 − m20 )+ :

14


√
1. (Right-hand
side in h) For all h ∈ [h− , h+ ], hE + +W + 1 −q
h2 is bounded above by min(h+ E + +
q
p
W + 1 − h2− , (E + )2 + (W + )2 ), and also by h− E + +W + 1 − h2− whenever (E + )2 (1−h2− ) ≤
h2− (W + )2 .
2. ((h, R)-monotonicity) Whenever R+ a+ ≤ 2x′− , R− ≥ h2+ x′+ , and a+ h2+ ≤ R− x′− , we have
A1 (h, R, x′ , a) − A2 (h, R, x′ , a) ≥ A1 (h− , R+ , x′ , a) − A2 (h− , R+ , x′ , a) for all (h, R, x′ , a) in
the box.
3. ((x′ , a)-monotonicity) At fixed (h− , R+ ), let A1,max ≥ A1 (h− , R+ , x′− , a+ ) and 0 < A2,min ≤
2A
A2 (h− , R+ , x′+ , a− ). Whenever A1,max ≤ 2A2,min and h2− A1,max ≤ R+
2,min , we have
A1 (h− , R+ , x′ , a) − A2 (h− , R+ , x′ , a) ≥ A1 (h− , R+ , x′+ , a− ) − A2 (h− , R+ , x′+ , a− ).
√
p
Proof. (1) Cauchy–Schwarz gives hE + + W + 1 − h2 ≤ (E + )2 + (W + )2 . If (E + )2 (1 − h2− ) ≤
h2− (W + )2 , then for h ≥ h− ,
q

W + ( 1 − h2− −

p

W + (h − h− )(h + h− )
W + h−
(h − h− ) ≥ E + (h − h− ).
1 − h2 ) = q
≥q
√
2
2
1 − h− + 1 − h2
1 − h−

(2) For R ≤ R+ , A21 (R) − A21 (R+ ) = h2 (R+ − R)(4x′ − a(R + R+ )) ≥ 0 and A22 (R+ ) − A22 (R) =
(R+ − R)((R + R+ ) − 2h2 x′ ) ≥ 0. For h ≥ h− , A1 (h) ≥ A1 (h− ) and A22 (h− ) − A22 (h) = (h2 −
h2− )(2Rx′ − a(h2 + h2− )) ≥ 0. (3) For x′ ≤ x′+ with ∆x = x′+ − x′ ≥ 0, A21 (x′ ) − A21 (x′+ ) =
4h2− R+ ∆x and A22 (x′ ) − A22 (x′+ ) = 2h2− R+ ∆x , so A1 (x′ ) − A1 (x′+ ) ≥ A2 (x′ ) − A2 (x′+ ) follows
from A1 (x′ ) + A1 (x′+ ) ≤ 2A1,max ≤ 4A2,min ≤ 2(A2 (x′ ) + A2 (x′+ )) (algebraic_monotonicity_x).
2 ∆ and A2 (a)−A2 (a ) = h4 ∆ ,
Similarly, for a ≥ a− with ∆a = a−a− ≥ 0, A21 (a)−A21 (a− ) = h2− R+
a
− a
2
2 −
2
2A
so A1 (a) − A1 (a− ) ≥ A2 (a) − A2 (a− ) follows from h− (A1 (a) + A1 (a− )) ≤ 2h2− A1,max ≤ 2R+
2,min ≤
2
R+ (A2 (a) + A2 (a− )) (algebraic_monotonicity_a).

8

30-Bit Witness-Checked Certificate and Lean 4.36.0 Verification

By Sections 2–7, any tuple (z1 , . . . , zn ) violating Theorem 1.1 yields a point (u, z, w, ρ) ∈ [0, 1]4
and (v, h) ∈ [1/5, s] × [c, 1] satisfying (25). We scale [0, 1] by S := 230 = 1,073,741,824 and verify
strict exclusion across all of [0, S]4 inside the Lean 4.36.0 kernel using sound outward-rounded
Nat arithmetic (mulLo, mulHi, fdivLo, fdivHi, cdiv) and witness-checked square roots (okSqrtLo
checking w2 ≤ aS, and okSqrtHi checking aS ≤ w2 ).

8.1

Exact 1:1 Specification of the Lean 4.36.0 Leaf Verifier

To make the correspondence between Sections 2–7 and TuranC42/CertVerifier.lean completely
auditable, we list the exact computations encoded in each Lean predicate (with every lower bound
rounded down and every upper bound rounded up in units of S −1 = 2−30 ):
1. Outer leaf context (checkOuterLeaf): Given a dyadic box [u− , u+ ] × [z− , z+ ] × [w− , w+ ] ×
[ρ− , ρ+ ] ⊆ [0, S]4 , compute outward enclosures for t = u(q − 1/2)/r, s = r + t, rs = 1/2 + (q −
+
1/2)u, P = (q − 1/2)(1 − u)(q + rs), e+ = w+ t+ , δV,eff
= ρ+ e+ , (e − δV,eff )+ = (1 − ρ− )e+ , and
δV = (1 − w(1 − ρ))t ∈ [δV− , δV+ ]. Nextq
compute ι ≥ 1/k from Theorem 4.2 (taking the minimum
(0)

(0)

of (4) and (12) via witness-checked (5/3)Qup ). Starting from [v− , v+ ] := [S/5, s+ ] (valid
by Theorem 3.3), execute five contraction iterations using (7): at step m ∈ {1, . . . , 5}, compute
(m−1)
b(m) ≥ b∗ on v ≤ v+
via evalBStar (encoding (9) if useCS_g is true, or (10) with witnesses

15


(µg , νg ) otherwise), and update
$
(m)
v− := max

(m−1)
v−
,

(m)
v+ := min

(m−1)
v+
,

&

(5)

1 + δV− /r+ − b(m)
3r+

1 + δV+ /r− + b(m)
3r−

%!

,

'!

.

(5)

The resulting enclosure [vlo , vhi ] := [v− , v+ ] is then passed to the recursive binary v-tree
checker checkInnerTree, which splits [vl , vh ] at vm = ⌊(vl + vh )/2⌋ until every subinterval is
verified by checkVLeaf.
2. Inner v-leaf bounds (checkVLeaf): On [vl , vh ] ⊆ [vlo , vhi ]:
√
• Compute b+ ≥ b∗ via evalBStar (Theorem 3.3), and L+ ≥ (rs+ + P+ )ι/vl (Theorem 7.1,
Step 1).
−
+
+
+
+
• Compute m+
1 = min(r+ vh + b , 1 − (vl − δV )/r+ ) and m1 = (r− vl − b )+ , set δV,1 =
− 2
min(t+ /2, δV+ ) and m−
2,0 = (m1 ) , and execute two feedback steps of Lemma 5.1 and
−
−
+
+
+
+
+
1
Theorem 5.2: v1 = 2 r+ (1 − m−
2 + m1 ι) + δV,1 , b2 = evalB2(v1 ), m2 ← max(m2 , (1 −
−
+
+ 1
+
4
4 +
1 +
1
ι)/5 − 45 b+
2 ). Then set m2 = min(m1 , 5 + 5 r+ δV,1 + 5 b2 + 5 m1 ι) and v1 = 2 r− (1 −
−
1
m+
2 − ι) + 2 (1 − ι)δV .

• Compute the Gronwall coherence lower bound hmin := max(c
A + termB +
p − , 1 − (term
SA,+
+
prop_err)) directly from Theorem 6.3 (20), with Fend ≥ 1/(1 − ι), Veff , Veff
, b+
W,
+
+
+
+
+
1
2 + SA,+
35
sX , ηsh , termA = 3 c0 Veff /vl , termB = ( 216 − 6 ξ− )((δV,eff + r+ bW )/vl + ηsh ), and the
propagator-error correction prop_err = ⌈s+
X /30⌉.
Finally, checkVLeaf invokes checkHInterval either on [hmin , S] directly (hSplit = false)
or on both closed halves [hmin , hmid ] and [hmid , S] (hSplit = true).
3. Exclusion predicate (checkHInterval): On [vl , vh ] × [h− , h+ ], compute R− = s− /vh ,
2 , D = (R −h ) , E + from (25), m− = (√a D −E + ) ,
R+ = s+ /vl , [a− , a+ ], [x′− , x′+ ], σ+
+
−
−
+ +
− −
0
q

2 − (m− )2 ) , and U + via Lemma 7.2(1). Verify the three (h, R)-monotonicity
W + ≥ (q+
+
0
inequalities of Lemma 7.2(2) and, in Mode 1 (used on 2,944/2,944 checks), verify the two
(x′ , a)-monotonicity inequalities of Lemma 7.2(3) and strict separation wA1 > wA2 + U + where
wA1 ≤ A1 (h− , R+ , x′+ , a− ) and wA2 ≥ A2 (h− , R+ , x′+ , a− ).

Proof of Theorem 1.1. Fix n ≥ 1. For n = 1, |S1 | = 1 > 251/500. For n ≥ 2, suppose a normalized
tuple (z1 , . . . , zn ) satisfies |Sl | ≤ 251/500 for all 1 ≤ l ≤ n. By Lemma 2.1, a first escape k ∈
[104, n−1] exists with parameters (u, z, w, ρ) ∈ [0, 1]4 , v ∈ [1/5, s] (proved explicitly in Theorem 3.3),
and h ∈ [c, 1] (Lemma 6.1). Scaling by S = 230 , the integer tuple (⌊Su⌋, ⌊Sz⌋, ⌊Sw⌋, ⌊Sρ⌋) lies in
[0, S]4 , and each real parameter lies in [x0 /S, x1 /S] for its covering outer leaf. By the Lean 4.36.0
kernel-verified theorem full_domain_excluded (assembled from all 22 shards in Table 4 via
outerTree_covers and innerTree_covers), every point of [0, S]4 lies in an accepted outer leaf
whose 5-step global v-enclosure [vlo , vhi ] is covered by verified v-leaves on which every h ∈ [hmin , 1]
satisfies A1,lo > A2,hi + Uhi , contradicting Theorem 7.1 (25). Thus M (z1 , . . . , zn ) > 251/500 for
every normalized n-tuple. Because the domain {(z1 , . . . , zn ) ∈ Cn : maxi |zi | = 1} is compact and M
is continuous, the attained minimum satisfies Rn > 251/500 for all n ≥ 1, and taking lim supn→∞
yields C42 ≥ 251/500 = 0.502.

9

Discussion and Structural Outlook

Our five analytic upgrades push the unconditional first-escape two-Newton-identity framework from
Feng’s 0.50125 to 251/500 = 0.502 with a 35×–50× smaller certificate completely verified inside
16


Table 2: Auto-generated audit summary of the verified 30-bit certificate cert_251_500.json for
q = 251/500 = 0.502 (ARR-2026-44BA0G4B9D8EYRH4). Every figure is extracted directly from
summary_stats.json.
Metric

Verified Value

Threshold q / coarse coherence c
Fixed-point scale S = 230
Outer 4D leaves / max outer depth
Inner v-leaves / h-interval checks
4D hypervolume partition check
Activation of Theorem 4.2 (α0 = 2/3)
Discrepancy witnesses on b∗
Exclusion mode (Lemma 7.2)
Global worst enclosures across leaves
Minimum strict margin A1,lo − A2,hi − Uhi
Tightest leaf (u, z)
Tightest leaf (w, ρ)
Tightest leaf v / coherence hmin
Tightest leaf discrepancy / moment
Certificate JSON size / SHA-256

q = 251/500 = 0.502000, c = 1207/1250 = 0.965600
1,073,741,824
768 / 17
2,665 / 2,944 (2,386
single, 279 split)
P
Exact match ( vol = S 4 , 0 gaps, 0 overlaps)
768/768 outer leaves (100%)
1,038 4-step AM–GM, 1,627 sharpened CS
2,944/2,944 pure algebraic monotonicity (Mode 1)
min hmin = 0.965600, max b+ = 0.058149, max m+
2 = 0.234791
+3609/230 ≈ +0.000003361 > 0
u ∈ [0.812500, 0.875000], z ∈ [0.750000, 0.812500]
w ∈ [0.875000, 1.000000], ρ ∈ [0.187500, 0.250000]
v ∈ [0.446268, 0.459050], hmin = 0.975657
b+ = 0.051146, m+
2 = 0.232138
666,779 bytes; fb67746db8e06a95e5c7d97a787aef07
b29390538ae21e0b8df55a3af80186c3

Lean 4.36.0 kernel verification
Python AST zero-float pytest

56/56 jobs green, 22 shards via decide, [propext, Quot.sound]
5/5 tests passed (zero float / / AST nodes)

Table 3: Distribution of outer leaf depths across the 768-leaf adaptive partition of [0, 1]4 .
Outer depth d

5

6

7

8

9

10

11

12

13

14

15

16

17

Outer leaves

6

12

50

13

40

19

99

55

125

31

213

91

14

the Lean 4.36.0 kernel (and companion numerical tests indicate the same framework saturates
near ≈ 0.5024–0.5025). The tightest-leaf diagnostics in Table 2 clarify the structural
barrier near
√
q ≈ 0.5025–0.503: because thepfirst-escape angle θ0 = π/4 maximizes r 1 p
− r2 = 1/2, both
the radial discrepancy b∗ ∼ O( q − 1/2) and the √
covariance
variance σ ∼ O( q − 1/2) scale as
√
p
q − 1/2, while the ideal q = 1/2 gap A1 − A2 = 434 − 25 ≈ 0.3397 narrows as R = s/v widens
away from 3/2. Advancing substantially further toward the upper bound 0.68636* will likely require
coupling higher-order or fractional generating-function identities (1 − T )−γ B(T ) with direct phase
cancellation beyond the single first-escape index k.

A

Complete 22-Shard Lean 4.36.0 Partition Table

Table 4 lists all 22 kernel-verified shards (CertShard0.lean–CertShard21.lean) whose conjunction
proves full_cert_valid and full_domain_excluded in Lean 4.36.0.

References
[1] P. Turán, Eine neue Methode in der Analysis und deren Anwendungen, Akadémiai Kiadó,
Budapest, 1953.
[2] P. Turán, On a New Method of Analysis and Its Applications, Pure and Applied Mathematics,
John Wiley & Sons, New York, 1984.
[3] F. V. Atkinson, On sums of powers of complex numbers, Acta Math. Acad. Sci. Hungar. 12
(1961), 185–188.
[4] A. Biró, On a problem of Turán concerning sums of powers of complex numbers, Acta Math.
Hungar. 65 (1994), no. 3, 209–216.
17


Table 4: Complete 22-shard dyadic decomposition of [0, 1]4 verified via decide in Lean 4.36.0.
Shard

Outer leaves

u-interval

z-interval

w-interval

ρ-interval

0
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21

38
4
52
35
4
58
55
35
4
60
4
41
44
22
4
38
31
55
15
58
56
55

[0, 1/2]
[1/2, 1]
[1/2, 3/4]
[3/4, 1]
[3/4, 1]
[3/4, 1]
[1/2, 3/4]
[3/4, 1]
[3/4, 1]
[3/4, 1]
[1/2, 1]
[1/2, 1]
[1/2, 1]
[0, 1/2]
[1/2, 1]
[1/2, 3/4]
[3/4, 1]
[3/4, 1]
[1/2, 3/4]
[3/4, 1]
[1/2, 1]
[0, 1]

[0, 1/2]
[0, 1/2]
[0, 1/4]
[0, 1/4]
[0, 1/4]
[0, 1/4]
[1/4, 1/2]
[1/4, 1/2]
[1/4, 1/2]
[1/4, 1/2]
[0, 1/2]
[0, 1/4]
[1/4, 1/2]
[1/2, 1]
[1/2, 1]
[1/2, 3/4]
[1/2, 3/4]
[1/2, 3/4]
[3/4, 1]
[3/4, 1]
[1/2, 1]
[0, 1]

[0, 1]
[0, 1/2]
[1/2, 1]
[1/2, 1]
[1/2, 3/4]
[3/4, 1]
[1/2, 1]
[1/2, 1]
[1/2, 3/4]
[3/4, 1]
[0, 1/2]
[1/2, 1]
[1/2, 1]
[0, 1]
[0, 1/2]
[1/2, 1]
[1/2, 1]
[1/2, 1]
[1/2, 1]
[1/2, 1]
[0, 1]
[0, 1]

[0, 1/2]
[0, 1/4]
[0, 1/4]
[0, 1/8]
[1/8, 1/4]
[1/8, 1/4]
[0, 1/4]
[0, 1/8]
[1/8, 1/4]
[1/8, 1/4]
[1/4, 1/2]
[1/4, 1/2]
[1/4, 1/2]
[0, 1/2]
[0, 1/4]
[0, 1/4]
[0, 1/8]
[1/8, 1/4]
[0, 1/4]
[0, 1/4]
[1/4, 1/2]
[1/2, 1]

Total

768

Exact partition of [0, 1]4 (2,665 v-leaves, 2,944 h-checks, min margin +3609/230 )

[5] A. Biró, An upper estimate in Turán’s pure power sum problem, Indag. Math. (N.S.) 11 (2000),
no. 4, 499–508.
[6] T. Bloom (ed.), Erdős Problem #519, https://www.erdosproblems.com/519 (accessed December 2026).
[7] T. Tao et al., Optimization Problems: Constant 42a (Turán’s pure power sum constant), https:
//github.com/teorth/optimizationproblems/blob/main/constants/42a.md (accessed December 9, 2026).
[8] J. Huang, Uniform lower bound 0.501 for Turán’s pure power sum constant, Zenodo preprint
and verification supplement, 2026, https://doi.org/10.5281/zenodo.24502737.
[9] K. Feng, A stronger lower bound (401/800) for the Turán pure power sum constant, GitHub verification repository kelvinfkr/tao-42a-certificate-20261207, December 7, 2026 (PR #633
in [7]).

18
