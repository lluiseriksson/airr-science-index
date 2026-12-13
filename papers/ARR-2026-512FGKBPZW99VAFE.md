# Machine-Checked Lean 4 Symbolic Audit of Fan-Chen's Proof of the Manickam-Miklos-Singhi Conjecture, Constructive Lower Bound C_opt >= 209/34, and Explicit Effective Stability Constants

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-512FGKBPZW99VAFE/](https://airr.science/papers/ARR-2026-512FGKBPZW99VAFE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-512FGKBPZW99VAFE/ARR-2026-512FGKBPZW99VAFE-v2.pdf](https://airr.science/papers/ARR-2026-512FGKBPZW99VAFE/ARR-2026-512FGKBPZW99VAFE-v2.pdf)
- **AIRR Identifier:** `ARR-2026-512FGKBPZW99VAFE` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Manickam-Miklos-Singhi conjecture, Milojevic-Sudakov conjecture, weighted Bernoulli sums, effective stability constants, barycentric Bernstein certificates, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.13/10 (6★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731752](https://doi.org/10.5281/zenodo.24731752) · **ARK:** [ark:/77985/a1arr2026512fgkbpzw99vafe.v2](https://n2t.net/ark:/77985/a1arr2026512fgkbpzw99vafe.v2)

## How to Cite

> Lluis Eriksson (2026). Machine-Checked Lean 4 Symbolic Audit of Fan-Chen's Proof of the Manickam-Miklos-Singhi Conjecture, Constructive Lower Bound C_opt >= 209/34, and Explicit Effective Stability Constants. AIRR.SCIENCE, ARR-2026-512FGKBPZW99VAFE (v2). https://airr.science/papers/ARR-2026-512FGKBPZW99VAFE/ https://doi.org/10.5281/zenodo.24731752

```bibtex
@article{arr_2026_512fgkbpzw99vafe,
  author  = {Lluis Eriksson},
  title   = {{Machine-Checked Lean 4 Symbolic Audit of Fan-Chen's Proof of the Manickam-Miklos-Singhi Conjecture, Constructive Lower Bound C_opt >= 209/34, and Explicit Effective Stability Constants}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-512FGKBPZW99VAFE (v2)},
  url     = {https://airr.science/papers/ARR-2026-512FGKBPZW99VAFE/},
  doi     = {10.5281/zenodo.24731752},
}
```

## Abstract

Upgrades ARR-2026-512FGKBPZW99VAFE v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/MMSAuditStabilitySharp.lean, 16/16 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_mms_audit_and_stability_sharp.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-512FGKBPZW99VAFE v2 [math.CO] 08 Dec 2026 · arr:version:0f66ec80-37d1-4f10-af94-884466e9f3aa

Machine-Checked Lean 4 Symbolic Audit of
Fan–Chen’s Proof of the Manickam–Miklós–Singhi
Conjecture, Constructive Lower Bound Copt ≥ 209
34 , and
Explicit Effective Stability Constants
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

08 December 2026
Abstract
Liangdong Fan and Yaojun Chen [5] (arXiv:2611.41040v1, November 2026) recently announced a proof of the 1988 Manickam–Miklós–Singhi
(MMS) conjecture (n ≥ 4k: every
Pn
n−1
real weight vector x ∈ Rn with
x
≥
0
has
at
least
i
i=1
k−1 nonnegative k-subset sums,
with equality iff G(x) =
S
),
together
with
a
non-constructive
compactness stability theorem
1

|G△S1 | ≤ C(|G| − n−1
)
and
a
corollary
for
centered
weighted
Bernoulli
sums (the Milojević–
k−1
Sudakov conjecture for 0 < p ≤ 1/4). Two substantive gaps remained in [5]: (i) all computational steps—Lemma A.1 (F0 (v, a) > 0 on a trapezoid where min F0 ≈ 6.08 × 10−4 ),
Proposition 2.3’s four all-k ≥ 8 rational inequalities, and the 12 small-k equality inequalities
at (n, k) ∈ {(17, 4), (21, 5), (25, 6)}—were left as uncertified computer checks; and (ii) the compactness proof gave no explicit constant C and no lower bound on the optimal constant Copt .
We resolve both gaps with a standalone, zero-import, zero-Classical.choice Lean 4.36.0
verification kernel (lean/MMSAuditStabilitySharp.lean, 16 headline theorems) and a purestdlib exact-Z/Q symbolic Python verifier (AST_AUDIT = 0/0/0), while explicitly separating unconditional algebraic and combinatorial theorems from upper-bound stability consequences conditional on the combinatorial and moment framework of [5]: (1) Unconditional symbolic audit: every uncertified analytic and arithmetic claim in [5] is formally certified in Lean 4.36.0, including a symbolic polynomial identity in Q(u, w) proving PA1 (u, w) = 121(1764 Da Bc )3 F0 (v, a)
of exact degree (18, 7) together with a 2-rectangle 2D barycentric Bernstein positivity proof, and
fully symbolic constructions of J(1/2) and J(7/10) for all k ≥ 8; (2) Unconditional constructive lower bound: an explicit all-k ≥ 4 family at n = 4k + 1 proves Copt ≥ 209
34 ≈ 6.147059
(sharp for the 4-negative-weight and Bernoulli-4 families, attained as a supremum for
PnE = {Y ≥
0} as p ↑ (1/4)− ); (3) Unconditional k = 2 bound: C2 ≤ 7 for all n ≥ 8 and i=1 xi ≥ 0;
and (4) Conditional explicit effective stability constants (derived step-by-step from the
spectral-exchange and moment inequalities of [5] with full T -monotonicity, M (u)-monotonicity,
a ≤ H0 exclusion, and n = 4k closure): CBern = 177 for all 0 < p ≤ 1/4 (3-interval Lean 4
certificate + symbolic identity), C = 25 for n ≥ max(5k, 35) (k ≥ 2, zero-axiom Lean 4 cert),
Ceff (k ≥ 7) = 1041 uniformly for all k ≥ 7 and all n ≥ 4k (backed by a formal symbolic identity
and 6-rectangle 2D Bernstein certificate of P520 for 4k + 1 ≤ n < 5k, plus a complete Lean 4
proof of the n = 4k case including n = 28, k = 7), and a finite-pocket ceiling Cglobal ≤ 474 673
eliminating compactness across all n ≥ 4k.

1

Introduction, Scope Boundary, and Symbolic Forensic Audit

For integers n ≥ 4k ≥ 4 and any real weight vector x = (x1 , . . . , xn ) ∈ Rn with nonnegative total
P
sum ni=1 xi ≥ 0, sorted so that x1 ≥ x2 ≥ · · · ≥ xn , let
G(x) :=

n

S∈

[n]
k

!

:

X

o

xi ≥ 0 ,

i∈S

1

S1 :=

n

S∈

[n]
k

!

o

:1∈S .


The 1988 Manickam–Miklós–Singhi (MMS) conjecture [7, 8] asserts |G(x)| ≥ n−1
k−1 for all n ≥ 4k,
following the divisible case [2, 8], small-k LP bounds [6], polynomial thresholds [1], and the first
linear threshold [10]. Writing b := |S1 \ G| and c := |G \ S1 |, we have


n−1
|G| −
k−1

!

= c − b,

|G△S1 | = c + b.

n−1
When b = 0, |G△S1 | = c = |G| − n−1
k−1 , so |G△S1 | ≤ C(|G| − k−1 ) holds for every C ≥ 1. When
b > 0, any uniform ratio bound c/b ≥ t0 := 1 + ε (ε > 0) is algebraically equivalent to


|G△S1 | = c + b ≤

2


n−1 
+ 1 (c − b) = C |G| −
,
ε
k−1


!


C =

2
+ 1.
ε

(1)

Fan and Chen [5] recently posted an unrefereed preprint announcing the full MMS conjecture with uniqueness of equality (G = S1 , Theorem 1.1), a compactness-based stability theorem
|G△S1 | ≤ C(|G| − n−1
k−1 ) with unspecified C (Theorem 1.2), and applications to hypergraph fractional matchings and weighted Bernoulli sums (Corollary 4.2, resolving the Milojević–Sudakov conjecture [9] for 0 < p ≤ 1/4 via Csóka’s limit argument [3]).
Remark 1.1 (Explicit Unconditional vs. Conditional Scope Boundary). Because [5] is a November 2026 unrefereed preprint, we separate our contributions cleanly into two tiers:
• Proved unconditionally in this manuscript and Lean 4.36.0: (a) Theorem 1.2 (complete
symbolic and Bernstein verification of every uncertified algebraic and rational claim in [5]);
(b) Theorem 2.1 (the explicit constructive lower bound Copt ≥ 209
34 ); (c) the elementary bound
C2 ≤ 7 for k = 2, n ≥ 8 (Theorem 4.1(iv), using only the classical k = 2 MMS theorem [8]);
and (d) every algebraic reduction, monotonicity theorem, symbolic rational identity, and 1D/2D
barycentric Bernstein certificate used in Sections 3–4.
• Conditional on Fan–Chen [5]: The explicit stability upper bounds CBern = 177 (Theorem 3.1), C = 25 (n ≥ max(5k, 35)), Ceff (k ≥ 7) = 1041 (n ≥ 4k), and Cglobal ≤ 474 673
(Theorem 4.1(i)–(iii),(iv)) assume the combinatorial, spectral, and moment inequalities proved
in [5]—specifically Proposition 2.1, Lemma 2.2, Proposition 2.3, Section 3’s normalization and
Lemmas 3.1, 3.2, 3.4, Proposition 3.3, Theorem 1.1 (for n − k ≥ 4k and finite-pocket c − b ≥ 1),
and Corollary 4.2’s Csóka limit approximation. Every step from those imported inputs to our
explicit constants is derived explicitly below and certified in Lean 4.

1.1

Complete Definitions and Forensic Audit of Fan–Chen

To make the audit self-contained without consulting external code, we record every object audited
from [5]:
(a) Lemma A.1 (lem:moment-comparison): On the trapezoid
T0 :=

1 3
9 o
(v, a) : 0 ≤ v ≤ ,
≤a≤
,
7 11
16 + 9v

n

(0)
185
1
v
2
:= 4+v
define Q0 (v) := 3+v
+ 4(3+v)a
, X0 (v, a) := 252
+ v6 + 21
a, d0 (v, a) := (X0 −
4 , P0 (v, a)
Q0 a)/P0 , and κ0 (v) := 16
9 + v. The moment-comparison rational function is
(0)

F0 (v, a) := (1 − v)(d0 − X0 ) − a

3

−

2
9
(0)
(1 − v) (d0 )2 1 − κ0 (v) a .
16

(2)

−1
:= k1 , SP := 3 + 2v, QP := SSP −v
:=
(b) Proposition 2.3 (k ≥ 8): Set tP := 41
= 2k+2
54 , v
3k+1 , PP
P
tP
2v
:= (1 − tP )(3 + v)(2 + v) = 13(3k+1)(2k+1)
, and the affine function
SP + (SP −1)(SP −v) , κP
54k2

h 48  1

J(a) := (1 − v)

tP tP


−a −
2

i
24
QP + 1 + (54κP − 27)a − 54.
tP

(3)


Proposition 2.3 requires tP QP /2 − PP > 0, 49 (1 − tP /2) − PP > 0, J(1/2) > 0, and J(7/10) > 0
for every integer k ≥ 8.
(c) Small-k Equality Cases (n, k) ∈ {(17, 4), (21, 5), (25, 6)} (n = 4k + 1): Define
7
6  3k−2
k
,
Bk :=
−

3k
5 k−1
18


θk :=

Qk :=

(k − 1)(n − k − 1)
,
(n − 2)(n − 3)

uk (H) :=

n−k
,
n−1

pk :=

k
,
n

rk :=

k
,
n−k

pk + rk /((n − 1)H)
,
1−H

x + 10 (1−4B x )

3
and Vk (x1 ) := 25
432θk3 − Q3k + 1 91−1/k k 1 . Section 4 of [5] requires the four strict rational
7
5 −1
7
7
7 2
inequalities Bk > 13
− 1), uk ( 25
) < 21 , and Qk (1 − 3uk ( 25
) + 3uk ( 25
) )>
20 , Vk ( 25 ) < Qk (uk ( 13 )
7
3θk uk ( 25 ) for each k ∈ {4, 5, 6}.


(d) Lemmas 2.2, 2.4, and t = 1 H0 -Exclusion: 12k 2 +29k−81 > 0 (∀k ≥ 2), 21k 2 −127k−79 > 0
(∀k ≥ 7), and 4 > 4v + 79v 2 + 21v 3 (∀v ∈ [0, 1/7], equivalent to 52 (1 − H0 ) > P0 (v, H0 ) at
1−v
H0 = 3+v
).
Theorem 1.2 (Unconditional Machine-Checked Symbolic Audit of Fan–Chen [5]). Every uncertified
algebraic and rational claim in [5] listed in (a)–(d) holds strictly:
(0)

(0)

(i) Lemma A.1: Parameterizing T0 by v = u/7 and a = Na (u, w)/Da (u) for (u, w) ∈ [0, 1]2 ,
where
Da(0) (u) := 11(112 + 9u),
Na(0) (u, w) := (336 + 27u) + (357 − 27u)w,
and defining the explicit integer polynomials
(0)
TX := (185 + 6u)Da(0) + 24Na(0) ,

(0)
(0)
A(0)
c := (185 + 6u)Da − (165 + 9u)Na ,

Bc(0) := (588 + 28u)Na(0) + (28u + u2 )Da(0) ,

Dc(0) := (588 + 49u + u2 )Na(0) A(0)
c ,

(0)

(0)
(0)
− 1764 Na(0) Bc(0) ,
L(0)
c := (7 − u) 4Dc − TX Bc


the bivariate polynomial
PA1 (u, w) := 121 L(0)
c

3

2

− 252(7 − u) Da(0) Bc(0) Dc(0) (119 − 9u)2 (1 − w)2

(4)

has exact degree (18, 7) and satisfies the formal symbolic rational identity
PA1 (u, w) = 121 1764 Da(0) (u) Bc(0) (u, w)

3

F0 (v, a)
(0)

in Q(u, w),

(5)

(0)

certified symbolically in Lean 4 (Table 1, #1). Moreover, Da , Bc > 0 on [0, 1]2 and all
19 × 8 = 152 bivariate barycentric coefficients of PA1 are strictly positive on both halves [0, 1] ×
[0, 1/2] and [0, 1] × [1/2, 1] (Table 1, #2), proving F0 (v, a) > 0 everywhere on T0 .
(ii) Proposition 2.3 (∀k ≥ 7): All four cleared numerators—including 1681 · 2k 2 (3k + 1)J(1/2) =
21 853 + 210 342k − 122 074k 2 + 31 083k 3 and 1681 · 10k 2 (3k + 1)J(7/10) = 152 971 + 1 613 902k +
641 770k 2 + 32 169k 3 , built symbolically from (3) inside Lean 4 without interpolation—have
strictly positive coefficients already after shifting k = x + 7 (x ≥ 0) (fan_chen_prop23_all_k_
ge_7), covering both Fan–Chen’s k ≥ 8 analytic case and k = 7 (where Hartke–Stolee [6] also
gives the full star bound).
(iii) Small-k Equality Cases: All 12 rational inequalities in (c) hold strictly (fan_chen_small_
k_equality_certs, zero axioms).
(iv) Lemmas 2.2, 2.4, and t = 1 H0 -Exclusion: All three inequalities in (d) hold strictly (fan_
chen_lemmas_22_24_h0_all_k).
3


(0)

(0)

(0)

(0)

Proof. For (i), direct rational algebra gives X0 = TX /(252Da ), X0 − Q0 a = Ac /(252Da ),
(0)
(0)
(0)
(0)
(0) (0)
(0)
P0 = Bc /(4(21 + u)(28 + u)Na ), hence d0 = 4Dc /(252Da Bc ) and (1 − v)(d0 − X0 ) − a =
(0)
(0) (0)
Lc /(1764Da Bc ) with 1764 = 7 · 252. Meanwhile the linear factor (112 + 9u) cancels identically
in
(0)
112 + 9u
Na
(119 − 9u)(1 − w)
1 − κ0 (v) a = 1 −
·
=
,
63
11(112 + 9u)
231
(0)

(0)

(0)

yielding (5). Tracking degrees confirms deg(Da ) = (1, 0), deg(Bc ) = (3, 1), deg(Dc ) = (5, 2),
(0)
(0)
(0) (0)
(0)
deg(Lc ) = (6, 2), so deg((Lc )3 ) = (18, 6) and deg((7 − u)Da Bc (Dc )2 (119 − 9u)2 (1 − w)2 ) =
(0) (0)
(17, 7); thus deg(PA1 ) = (18, 7) while the denominator factor (Da Bc )3 has degree (12, 3) with
no degree discrepancy. Every stage of (5) is verified symbolically in Lean 4 by rbpEq_sound and
exact integer factor identities, and strict positivity of PA1 on [0, 1]2 follows from Theorem 5.1 on
[0, 1]×[0, 1/2] and [0, 1]×[1/2, 1]. Parts (ii)–(iv) follow by shifted univariate positivity (evalP_pos_
of_isPosShift), 1D barycentric positivity on u ∈ [0, 1], and exact integer arithmetic in Lean 4.

2

Constructive Lower Bound Copt ≥ 209
34 for MMS and Bernoulli
Stability

Before deriving upper bounds on C, we prove an unconditional constructive lower bound on the
optimal stability constant Copt in both finite MMS (n ≥ 4k) and centered weighted Bernoulli sums
(0 < p ≤ 1/4). This lower bound is sharp within the 4-negative-weight / Bernoulli-4 family, though
a substantial gap remains to our effective upper bounds CBern = 177 and Ceff (k ≥ 7) = 1041.
Theorem 2.1 (Unconditional Constructive Lower Bound Copt ≥ 209
34 ≈ 6.147059).
(i) All-k ≥ 4 Finite MMS Family (n = 4k + 1): For every integer k ≥ 4 and n = 4k + 1, let
x ∈ Rn be the zero-sum vector consisting
of 4k − 3 entries
equal to +4 and four entries equal to

4k
4k−4
−(4k − 3). Then G(x) = [4k−3]
has
b
=
−
>
0, c = 4k−4
> b, and exact stability
k−1
k−1
k
k
ratio
c+b
Nk
418k 4 − 735k 3 + 320k 2 + 15k − 18
C4 (k) :=
=
=
.
(6)
c−b
Dk
(4k − 3)(k − 1)(17k 2 + 11k − 6)
For every integer k ≥ 4, C4 (k) is strictly increasing and converges from below to 209
34 (mms_
lower_bound_209_34_all_k in Lean 4). Hence Copt ≥ 209
.
34
−

(ii) Weighted Bernoulli Supremum (p ↑ 41 ) and Boundary Event Convention: For every
0 < p < 1/4 and independent B1 , . . . , B5 ∼ Bernoulli(p), set a1 = 0 ≥ −1 = a2 = a3 = a4 = a5
and consider the centered sum
Y =

5
X

aj (Bj − p) = 4p − (B2 + B3 + B4 + B5 ),

E[Y ] = 0.

j=1

Because 0 < 4p < 1, the non-strict event E = {Y ≥ 0} coincides identically with {B2 = B3 =
B4 = B5 = 0} of probability (1 − p)4 , yielding b(p) = p(1 − (1 − p)4 ), c(p) = (1 − p)5 , and
P(E△{B1 = 1})
(1 − p)5 + p(1 − (1 − p)4 )
243 + 175
209
≥ lim
=
=
.
4
P(E) − p
(1 − p) − p
243 − 175
34
p↑1/4−
0<p<1/4
sup

At the endpoint p = 1/4 itself, the non-strict event {Y ≥ 0} includes the boundary atom
{B2 + · · · + B5 = 1} (changing the ratio for that fixed instance); for the centered strict event
P
{Y > 0} = {B2 = B3 = B4 = B5 = 0} at p = 1/4 (Y = 1 − 5j=2 Bj , E[Y ] = 0), the exact ratio
209
34 is attained directly.

4


Proof. In (i), any k-subset S ⊂ [4k + 1] containing at least one entry −(4k − 3) has sum at most

,
4(k − 1) − (4k − 3) = −1 < 0, whereas every S ⊂ [4k − 3] has sum 4k > 0. Thus G(x) = [4k−3]
k
4k 
4k−4
4k−4
giving b = k−1 − k−1 and c = k . Notice
c
4k−4
k−1

=

3k − 3
,
k

b
4k−4
k−1

=

4k(4k − 1)(4k − 2)(4k − 3)
− 1.
(3k + 1)(3k)(3k − 1)(3k − 2)

Hence dividing both c+b and c−b by the positive factor 4k−4
k−1 / k(3k +1)(3k)(3k −1)(3k −2) clears
all fractions and yields (6) identically (verified symbolically in Python). Shifting k = x + 4 (x ≥ 0)
in Lean 4 proves Dk > 0, 209Dk − 34Nk > 0, and Nk+1 Dk − Nk Dk+1 > 0 for every integer k ≥ 4.
Part (ii) follows immediately from independence of B1 and (B2 , . . . , B5 ), which gives P(E \ {B1 =
1}) = (1 − p)P(E) and P({B1 = 1} \ E) = p(1 − P(E)); for every 0 < p < 1/4 we have 0 < 4p < 1
so {Y ≥ 0} = {B2 = · · · = B5 = 0}, and at p = 1/4 we have {Y > 0} = {B2 = · · · = B5 = 0}.


3


Self-Contained t0 -Perturbed Reduction and Weighted Bernoulli
Stability (CBern = 177)

We now derive explicitly how assuming b > 0 and c/b < t0 = 1 + ε perturbs the spectral-exchange
and moment inequalities of Fan–Chen [5], closing the non-constructive compactness gap in both
Corollary 4.2 and Theorem 1.2 of [5].

3.1

Self-Contained t0 -Perturbed Stability Framework

Fix n ≥ 4k ≥ 8, a real weight vector x ∈ Rn with ni=1 xi ≥ 0 (x1 ≥ · · · ≥ xn ), and a target ratio
t0 = 1 + ε > 1. Assume for contradiction that b > 0 and c/b < t0 .
P

Step 1. Normalization ([5, Sec. 3]): Subtracting the mean x̄ = n1 xi ≥ 0 and perturbing x1
by +(n − 1)δ and xj (j ≥ 2) by −δ for sufficiently small δ > 0, then rescaling positively so

P
k(n−k)
(where F = i∈S xi for uniform S ∈ [n]
E[F+ ] = E[Y ] = λ := n(n−1)
k and Y = (−F )+ ),
produces normalized zero-sum weights with all k-sums nonzero, x1 ∈ (0, 1] maximal, |xj | ≤ 1,
and b′ ≥ b > 0, c′ ≤ c. Retain the notation xi , b, c for these normalized weights; then b > 0 and
c/b < t0 still hold. Put v := 1/k, T := n/k ≥ 4, p := k/n = 1/T
, r := k/(n − k) = 1/(T − 1),
n−1
:=
:=
QT
λ/p = (n − k)/(n − 1) = (T − 1)/(T − v), β
b/ k−1 ∈ (0, 1], βb := n−1
k β = (T − v)β,
Pn
2 ]/λ, and w := d /d ∈ (0, 1). Since no
E[Y
d := j=1 x2j = d+ + d− with d+ = E[F+2 ]/λ, d− =
+

normalized sum vanishes, µ := P(F > 0) = |G|/ nk , and
P

t :=

c

µ
|G|
=
= 1+
− 1 β ≤ 1 + (t0 − 1) = t0 .
p
|S1 |
b

(7)

Moreover, assuming Fan–Chen Theorem 1.1 [5] (c ≥ b for all n ≥ 4k), we also have t ≥ 1,
b
while max{b,c}
≥ t10 .
b
1
b Substituting
Step 2. Perturbed Spectral Lower Bounds on β and β:
max{b,c} ≥ t0 into Fan–Chen
Proposition 2.1 [5, eqs. (2.2)–(2.3)] gives


1 g(n − k, k)
7
5
1 + r
1 + 4r + (8 − 9r)β ≤
+ β.
 ≤
n−k−1
t0
8
18 6
k−1

(8)

In particular:
• Whenever 3k ≤ n − k ≤ 4k, Proposition 2.3 of [5] gives g(n − k, k)/ n−k−1
> 41
k−1
54 , so (8)
yields
6  41
7
β ≥ b0 (t0 ) :=
−
.
(9)
5 54 t0 18


5


3k
5
• At n = 4k + 1 (T = 4 + v, T − v = 4), Lemma 2.2 of [5] gives g(3k + 1, k)/ k−1
> 41
54 + 24 v,
so (8) gives
41
5
+ 24
v
7
24  54
−
.
(10)
βb = 4β > k1 (v; t0 ) :=
5
t0
18


k
k
1
• For 4k + 2 ≤ n < 5k, we have r = n−k
≤ 3k+2
= 3+2v
=: rmax (v) and T − v = n−1
k ≥ 4 + v.
Because the middle expression
in (8) is increasing in r and β, solving (8) at r = rmax (v)

41
with g(n − k, k)/ n−k−1
>
yields
k−1
54

βb > k2 (v; t0 ) := (4 + v)
• At n = 4k (k | 3k), g(3k, k) ≥
7
(4 − v) 56 ( t10 − 18
).

8·41
54 t0 (1+rmax (v)) − (1 + 4rmax (v))

8 − 9rmax (v)

3k−1
k−1 ([2, 8]), so (8) yields β

.

(11)

7
≥ 65 ( t10 − 18
) and βb ≥

By Fan–Chen Lemma 3.1 (x1 βb ≤ 1), any lower bound βb ≥ κ implies 0 < a := x1 ≤ 1/κ.
Step 3. Perturbed Second-Moment Exchange Bounds: Choose h = λ/µ = QT /t in Fan–Chen
Lemma 3.2 [5, eq. (3.4)]. Since 2h − µh2 /λ = λ/µ = QT /t and µ = p(1 − β) + qγ = tp with
β
n−1 qγ
n−1 β
t ≥ 1 implies qγ = p(t − 1 + β) ≥ pβ, hence n−1
n γ = n q ≥ n T −1 = T (T −1) , we obtain

b

d+ ≥


βb
QT 2
QT
+
a−v
.
t
T (T − 1)
t

(12)

−1
4
5
= 14
For 4 ≤ T ≤ 5, 0 ≤ v ≤ 1/7, and t ≥ 1, we have QtT ≤ QT = TT −v
≤ 5−1/7
17 < 6 . Thus
3
5
whenever a > 56 v (in particular whenever a ≥ 11
> 42
≥ 65 v), we have a − vQT /t ≥ a − 56 v > 0,
so (12) implies

QT
κ
5 2
d+ ≥ LT (v, a; t0 , κ) :=
+
a− v .
(13)
t0
T (T − 1)
6

For the upper exchange bound, Fan–Chen Lemma 3.2 [5, eq. (3.5)] with µ = tp ≤ t0 p gives,
for every H ≥ max{a, T1−v
−1 },
d+ ≤ UT (v, H; t0 ) := QT H + PT (v, H; t0 ) d,

PT (v, H; t0 ) :=

v
t0
+
.
T
H(T − 1)(T − v)
(14)

Step 4. Monotonicity in T = n/k ∈ [4 + v, 5) (Reducing All 4k + 1 ≤ n < 5k to T = S := 4 + v):
Differentiating (13) in T gives
T2

κ(a − 56 v)2 (2T − 1)
∂LT
(1 − v)T 2
1−v
7
=
−
≥
−
,
2
2
∂T
t0 (T − v)
(T − 1)
t0
9κ

7
−1
5 2
2
since T ≥ T − v > 0, (T2T−1)
2 ≤ 9 for T ≥ 4, and κ(a − 6 v) ≤ κa ≤ 1/κ. Thus whenever
1−v
7
t0 > 9κ (verified in Lean 4 for both t0 = 89/88 at v = 0 and t0 = 521/520 on v ∈ [0, 1/7]),
LT is strictly increasing in T ∈ [4, 5]. Similarly, since (T −v)2 −(1−v)T 2 = v(T (T −2)+v) ≥ 0
∂PT
t0
1−v
1
T
for T ≥ 2, we have dQ
dT = (T −v)2 ≤ T 2 , and ∂T ≤ − T 2 , so

T2

∂UT
≤ H − t0 d.
∂T

Because d ≥ d+ ≥ λ/µ = QT /t, we have t0 d ≥ td ≥ QT ≥ 34 uniformly in t ∈ [1, t0 ]. Hence
whenever H < 43 (which holds for H = a ≤ 1/κ < 34 and H = H0 ≤ 31 ), UT is strictly decreasing
in T ∈ [4, 5]. Consequently, for every 4k + 1 ≤ n < 5k (where T = n/k ≥ 4 + 1/k = S) and
1−v
1−v
every H ≥ max{a, H0 } with H0 := 1−v
3+v = S−1 ≥ T −1 , both bounds tighten monotonically to
T = S:
3+v
LS (v, a; t0 , κ) ≤ d+ ≤ QS H + PS (v, H; t0 ) d,
QS =
.
(15)
4
6


Step 5. Full a ≤ H0 Exclusion via Disjoint-w Monotonicity: From d+ ≥ QT /t and (14) we
obtain (1 − tH)w ≤ PT (v, H; t), so whenever t0 H < 1,
w ≤ wup (v, H; t0 ) :=

PS (v, H; t0 )
.
1 − t0 H

(16)

Meanwhile, Fan–Chen Proposition 3.3 [5, eq. (3.8)] gives 1 + (1 + r)w2 ≤ [2 + r + t(1 − r)]w,
i.e.,
1 + w2 − (2 + t)w + r w(w + t − 1) ≤ 0.
Because w > 0 and t ≥ 1, the coefficient w(w + t − 1) is strictly positive. Hence when T < 5
(r > 1/4) and t ≤ t0 , we obtain
9
5
3 
qt0 (w) := 1 + w2 −
+ t0 w < 0.
4
4 4

(17)

0
0
Crucially, qt′ 0 (w) = 25 w − 9+3t
< 0 for every w ∈ [0, 1] (as t0 ≥ 1 =⇒ 9+3t
≥ 3 >
4
4
5
is
strictly
decreasing
on
[0,
1].
For
every
a
∈
(0,
H
],
taking
H
= H0
).
Therefore
q
0
t0
2
in (16) yields w ≤ wup (v, H0 ; t0 ); hence proving wup (v, H0 ; t0 ) < 1 and qt0 (wup (v, H0 ; t0 )) > 0
contradicts (17) across the entire interval 0 < a ≤ H0 , forcing a > H0 and making H = a
admissible.

Step 6. Monotonicity of M (u) and Exact Justification of X → Xc Relaxation: Suppose
Xc ≤ d+ ≤ Qa + P d with 0 < P < 1 and Xc > Qa. Then d ≥ d0 := (Xc − Qa)/P > 0 and
d− = d − d+ ≥ (1 − P )d − Qa. Write A := (1 − v)(1 − P ) > 0 and B := (1 − v)Qa + a > 0,
and consider
M (u) :=

(1 − v)((1 − P )u − Qa) − a
Au − B
=
2/3
u
u2/3

(u > 0).

Because M ′ (u) = 31 (Au + 2B) u−5/3 > 0 for all u > 0 (whose numerator identity 3Au2 −
2u(Au − B) = u(Au + 2B) > 0 is formalized in Table 1, #15), M (u) is strictly increasing on
(0, ∞). Moreover (1 − P )d0 − Qa = d0 − Xc , so d ≥ d0 yields
(1 − v)d− − a
(1 − v)(d0 − Xc ) − a
≥ M (d) ≥ M (d0 ) =
.
2/3
2/3
d
d
0

Consequently, proving
3

(1 − v)(d0 − Xc ) − a

−

9
(1 − v) d20 (1 − κa)2 > 0
16

(18)

3 2/3
(1 − v)1/3 (1 − κa)2/3 , contradicting Fan–Chen’s Hölder bound [5,
4d

a
1−κa 2/3
eq. (3.12)] d− − 1−v
≤ 3d
(valid whenever k ≥ 7 and 4k ≤ n ≤ 5k, since K ≤ 9/16).
4 1−v
Note that Xc enters only via the lower bound d ≥ d0 (Xc ): no separate check of ∂F/∂X > 0
is needed beyond Xc > Qa and M ′ (u) > 0.

forces (1 − v)d− − a >

3.2


Explicit Stability Constant CBern = 177 for All 0 < p ≤ 1/4

Theorem 3.1 (Conditional Explicit Stability CBern = 177 for Weighted Bernoulli Sums). Conditional on the spectral, moment, and limit-approximation framework of Fan–Chen [5] (specifically
Proposition 2.1, Proposition 2.3, Section 3, Theorem 1.1, and the proof of Corollary 4.2), for every 0 < p ≤ 1/4, independent Bj ∼ Bernoulli(p), independent Z ∼ N (0, 1), real coefficients with
P 2
P
j aj < ∞, and σ ∈ R, let Y =
j aj (Bj − p) + σZ and E = {Y ≥ 0}. After adjoining a zero
coefficient if necessary and labeling a largest nonnegative coefficient a1 ,
P E△{B1 = 1} ≤ 177 P(E) − p .


7

(19)


(a) Complete Effective Stability Spectrum for MMS (n ≥ 4k) & Weighted Bernoulli (0 < p ≤ 1/4)
Constructive
Lower Bound
Copt ≥ 209/34 ≈ 6.15
n = 4k + 1 (∀k ≥ 4)
& Bern(p ↑ 1/4− )

Far Regime & k ≤ 2
k = 1: C1 = 1
k = 2, n ≥ 8: C2 ≤ 7
n ≥ max(5k, 35):
C = 25

Weighted Bernoulli
0 < p ≤ 1/4 (Cor. 4.2)
CBern = 177
(ε = 1/88)
3-interval Lean 4 cert

All k ≥ 7, n ≥ 4k
Ceff (k ≥ 7) = 1041
6-rect P520 +
full n = 4k
Lean 4 Bernstein certs

(b) Exact 6-Rectangle Dyadic 2D Bernstein Partition of [0, 1]2 Certified in Lean 4 for P520 (u, w) > 0 (Ceff = 1041)
1
w ∈ [0, 1]

R6
3/4

R2
R3

1/2

R5
R4

R1 : [0, 1] × [0, 21 ]
0

0

1/2 3/4 1
u = 7v ∈ [0, 1]

Exact Disjoint Dyadic Cover (Area = 1):
• R1 = [0, 1] × [0, 12 ] (area 1/2)
• R2 = [0, 12 ] × [ 21 , 1] (area 1/4)
• R3 = [ 12 , 43 ] × [ 12 , 34 ] (area 1/16)
• R4 = [ 34 , 1] × [ 21 , 58 ] (area 1/32)
• R5 = [ 34 , 1] × [ 85 , 34 ] (area 1/32)
• R6 = [ 12 , 1] × [ 43 , 1] (area 1/8)
Kernel Guarantee: Every one of the 6 × 152 = 912
exact integer barycentric coefficients of P520 (u, w) is
strictly positive (decide, zero Classical.choice).

Figure 1: (a) Complete quantitative stability spectrum for MMS (n ≥ 4k) and weighted Bernoulli
sums (0 < p ≤ 1/4), combining the unconditional lower bound 209/34 and C2 ≤ 7 with conditional
explicit upper constants across every regime. (b) Exact 6-rectangle dyadic 2D Bernstein partition
of [0, 1]2 certified in Lean 4.36.0 for P520 (u, w) > 0 (Ceff (k ≥ 7) = 1041).
Proof. By the finite-sum, CLT, and L2 -limit reduction in the proof of [5, Corollary 4.2] (following
Csóka [3]), it suffices to prove (C + 1)b ≤ (C − 1)c with C = 177 for every finite sum Y =
Pm
j=1 aj (Bj − p), which reduces via appending zeros to length n and taking k = ⌊pn⌋ → ∞ (so
n ≥ 4k, k/n → p, and b ≤ lim inf bn , lim sup cn ≤ c) to proving that no sequence of normalized
finite MMS instances with kn → ∞ (vn = 1/kn → 0) and Tn = n/kn → T = 1/p ≥ 4 can satisfy
bn > 0 and cn /bn < t0 := 89/88 (since C = 2/(1/88) + 1 = 177).
Case 1: 0 < p ≤ 1/5. For all sufficiently large n, kn = ⌊pn⌋ ≥ 2 and n ≥ max(5kn , 35), so
Theorem 4.1(i) below yields cn /bn ≥ 13/12 > 89/88 (giving the stronger constant C = 25 < 177).
Case 2: 1/5 < p ≤ 1/4. Here T = 1/p ∈ [4, 5). Pass to a convergent subsequence of normalized
lists along which x1 → a, βn → β∗ , tn → t∗ ∈ [1, 89/88], d± → D± , d → D > 0, and wn → W =
D+ /D. Taking vn → 0 in Steps 2–5 of Section 3.1:
7
41
(1) Lower density κB : By (9), β∗ ≥ b0 (89/88) = 65 54·(89/88)
− 18
= 1739
4005 , so T β∗ ≥ 4b0 (89/88) =
6956
217
125
4005 > 125 =: κB , whence 0 ≤ a ≤ 217 .


1
(2) H0 = 1/3 exclusion: Since T ≥ 4, H0 = 1/3 ≥ T −1
. If a ≤ 1/3, taking H ↓ 1/3 in (16) at v = 0
t0 /4
267
296 003
gives W ≤ wup = 1−t
= 700
< 1, contradicting (17) since q89/88 ( 267
700 ) = 8 624 000 > 0. Thus
0 /3
a ∈ (1/3, 125/217].
88
875
(3) T -monotonicity and 1D Bernstein contradiction: At v = 0, t10 = 89
> 9κ7B = 1953
and κ1B =
t0
125
3
3
:=
217 < 4 , so Step 4 reduces T ∈ [4, 5) to T = 4: XB (a) ≤ D+ ≤ 4 a + 4 D, where XB (a)
(B)
κB 2
3
66
217 2
352
3
217+158w
:= 89 (XB (a) − 4 a). Setting a(w) =
(w ∈
4t0 + 12 a = 89 + 1500 a and d0 (a)
651
[0, 1]), Lean 4 (mms_bernoulli_explicit_stability_177) proves symbolically in Z[w] that
the degree-6 integer polynomial bernoulli177Poly(w) equals 125(89 · 260 725 500)3 FB (a(w)),
(B)
(B)
9
where FB (a) := (d0 − XB − a)3 − 16
(d0 )2 (1 − κB a)2 , and certifies strict positivity on [0, 1]
across three dyadic intervals [0, 1/2], [1/2, 3/4], [3/4, 1]. By Step 6 this contradicts the v → 0
limit of [5, eq. (3.12)]. (A 2-interval baseline at CBern = 201, ε = 1/100, is also retained in
Lean 4.)

8


4

Uniform Explicit Effective MMS Stability Across All n ≥ 4k

Theorem 4.1 (Explicit Effective MMS Stability Across All n ≥ 4k). Let n ≥ 4k ≥
4 and let x ∈ Rn
Pn
n−1
satisfy i=1 xi ≥ 0 with x1 ≥ · · · ≥ xn . Then |G(x)△S1 | ≤ C(n, k) |G(x)| − k−1 holds with the
following explicit constants:
(i) Far Regime n ≥ max(5k, 35) (∀k ≥ 2, conditional on [5]): C = 25 (ε = 1/12, certified
with zero axioms in mms_regime_5k_stability_25).
(ii) Critical Regime 4k + 1 ≤ n < 5k (∀k ≥ 7, conditional on [5]): Ceff = 1041 (ε = 1/520),
certified in Lean 4 via all four univariate parameter bounds, wup < 1, T -monotonicity, symbolic
polynomial equivalence of P520 (u, w), and its 6-rectangle 2D degree-(18, 7) Bernstein proof.
(iii) Divisible Boundary n = 4k (∀k ≥ 7, conditional on [5]): Ceff = 1041 (ε = 1/520),
certified completely in Lean 4 (mms_n_eq_4k_k_ge_7_stability_1041) via a 1-rectangle 2D
5
degree-(12, 7) certificate for a ∈ [ 1−v
3 , 14 ], exact-eigenvalue H0 -exclusion for all k ≥ 8, and
an exact Hölder-fourth-moment cubic certificate for n = 28, k = 7. Combining (i)–(iii) gives
C ≤ 1041 for every k ≥ 7 and every n ≥ 4k.
(iv) Small k and Global Closure: Unconditionally, C1 = 1 for k = 1 (b = 0) and C2 ≤ 7 for
k = 2, n ≥ 8 (mms_regime_5k_stability_41_and_k2_bound_7). Conditional on Fan–Chen
P
Theorem 1.1 [5] (which gives c − b ≥ 1 whenever
b > 0 for all ni=1 xi ≥ 0), on the finite pocket

33
33
3 ≤ k ≤ 6, 4k ≤ n ≤ 34, b ≤ n−1
k−1 ≤ 5 = 237 336 gives Cglobal ≤ 2 5 + 1 = 474 673,
eliminating compactness across all n ≥ 4k.
Proof. Part (i) (n ≥ max(5k, 35), k ≥ 2, t5 := 13/12). Assume b > 0 and c/b < t5 after
Step 1 normalization. Since n − k ≥ 4k, Theorem 1.1 of [5] gives g(n − k, k)/ n−k−1
≥ 1, and
k−1
5
+ 115
β,
hence
β
≥
bmin :=
r = k/(n − k) ≤ 1/4. Evaluating (8) at r = 1/4 gives t15 ≤ 16
128
5
1016
k
k
n
1 35
7
128 12
115 ( 13 − 16 ) = 1495 . Since n ≥ 5k and n ≥ 35, we have n−1 = n · n−1 ≤ 5 · 34 = 34 , so Lemma 3.1
10 465
1
1
k−1
of [5] gives x1 ≤ 34b7min = 34
544 =: H5 > 4 . Because H5 > 4 ≥ r > n−k , taking H = H5 in [5,
/5+1/34
r
1
1
032
eq. (3.7)] with p ≤ 1/5 and (n−1)H
≤ n−1
≤ 34
gives w ≤ wup,5 := t51−t
= 1510
392 415 < 1. On
5 H5
5
the other hand, Proposition 3.3 of [5] with r > 0 and t ≤ t5 gives 1 + w2 − (2 + t5 )w < 0, which is
726 602 407
2
strictly decreasing on [0, 1]; yet 1 + wup,5
− (2 + t5 )wup,5 = 5 27
816 458 596 675 > 0 (certified with zero
axioms in Lean 4), contradiction.
Part (ii) (4k + 1 ≤ n < 5k, k ≥ 7, t0 := 521/520). Assume b > 0 and c/b < t0 after
:= 11
normalization, and set v = 1/k = u/7 ∈ (0, 1/7], κ(v) := 1769
1000 + v, and cq
75 . In Lean 4 (mms_
uniform_k_ge_7_stability_1041_bounds), we certify for every u ∈ [0, 1]:

(1) k1 (v; t0 ) > κ(v) (linear in u, strictly positive at u = 0 and u = 1);
(2) k2 (v; t0 ) > κ(v) (cleared degree-3 numerator p_k2_gap(u) = 4(258 042 330 + 1 127 559 531u −
928 580 576u2 − 82 646 000u3 ) > 0 on [0, 1] in 1 Bernstein interval);
κ(v)
2
(3) (4+v)(3+v)
≥ cq = 11
75 (cleared quadratic p_cq(u) = 25(1323 − 560u − 440u ) > 0 on [0, 1]);
6/7
7
3
(4) T -monotonicity margins 521/520
> 9·1.769
and 1000
1769 < 4 (justifying Step 4 reduction of all
4k + 1 ≤ n < 5k to T = S = 4 + v);

(5) Full a ≤ H0 = 1−v
3+v exclusion: wup (u) = wN (u)/wD (u) with wN (u) = (3647(7 − u) + 130u(28 +
u))(21 + u) and wD (u) = (28 + u)(7 − u)(7273 + 1041u) satisfies both wD (u) − wN (u) > 0 (so
2 + 2600w 2 − 6243w w > 0
wup < 1) and the degree-6 cleared numerator p_h0(u) = 2080wD
N D
N
on [0, 1], ruling out all a ≤ H0 by Step 5.
Thus a ∈ (H0 , 1/κ(v)] ⊂ [3/11, 1/κ(v)]. Combining (3) with (a − 56 v)2 ≥ 0 and y 2 ≥ 23 y − 91 (∀y ∈ R)
t0
v
yields LS (v, a; t0 , κ) ≥ Xc (v, a) := Qt0S + cq ( 23 (a − 65 v) − 19 ). Setting P520 (v, a) := 4+v
+ 4(3+v)a
,
(520)

d0

:= (Xc − QS a)/P520 , and
(520)

F520 (v, a) := (1 − v)(d0

3

− Xc ) − a
9

−

2
9
(520) 2
(1 − v) d0
1 − κ(v) a ,
16


(520)

(520)

(520)

(520)

parameterize a = Na
(u, w)/Da (u) with Da (u) = 11(12 383 + 1000u) and Na
(37 149 + 3000u) + (39 851 − 3000u)w ((u, w) ∈ [0, 1]2 ), and define
(520)

TX

(u, w) =

:= (7 210 532 + 236 380u)Da(520) + 962 808Na(520) ,
(520)

:= TX
A(520)
c

− 351 675(21 + u)Na(520) ,

Bc(520) := 3647(21 + u)Na(520) + 130(28u + u2 )Da(520) ,
Dc(520) := 520(588 + 49u + u2 )Na(520) A(520)
,
c
(520)

:= (7 − u) Dc(520) − TX
L(520)
c

Bc(520) − 7 · 9 846 900 Na(520) Bc(520) .


(520)

In Lean 4, Table 1 (#15) certifies Ac
> 0 on [0, 1]2 (hence Xc > QS a everywhere), Theorem #13
proves symbolically in Q(u, w) that the degree-(18, 7) integer polynomial
P520 (u, w) := 19 360 000 L(520)
c

3
2

− 886 221(7 − u)Da(520) Bc(520) Dc(520) (39 851 − 3000u)2 (1 − w)2
(520)

(520) 3

satisfies P520 (u, w) = 19 360 000 7 · 9 846 900 Da Bc
F520 (v, a) identically, and Theorem #14
certifies P520 (u, w) > 0 across all six disjoint dyadic rectangles R1 , . . . , R6 covering [0, 1]2 (Figure 1(b)), giving a contradiction by Step 6.
3
Part (iii) (n = 4k, k ≥ 7, t0 = 521/520). Here T = 4, r = 1/3, Q4 (v) = 4−v
, X4 (v) :=
(4k)
v
6 520
7
5713
:= 1−v
, and H0
Q4 (v)/t0 , P4 (v, H) := t40 + 3(4−v)H
3 . By Step 2, β ≥ 5 ( 521 − 18 ) = 7815 , so for
every k ≥ 7,
27 5713
51 417
14
βb = (4 − v)β ≥
·
=
>
=: κ4 ,
7 7815
18 235
5

whence 0 < a ≤ 1/βb < 5/14. We treat two exhaustive ranges for a:
(4k)

(4k)

• Upper range a ∈ [H0 , 5/14] (∀k ≥ 7): Parameterizing v = u/7 and a = Na (u, w)/42 with
(4k)
(4k)
Na = (14 − 2u) + (1 + 2u)w ((u, w) ∈ [0, 1]2 ), let d0 = (X4 − Q4 a)/P4 (v, a) and F4k (v, a) :=
(4k)
(4k)
9
2
(1 − v)(d0 )2 (1 − 14
((1 − v)(d0 − X4 ) − a)3 − 16
5 a) . Clearing positive denominators yields
(4k)

(4k)

a degree-(12, 7) integer polynomial P4k (u, w) = (21 882(28 − u)Bc )3 F4k (v, a) (with Bc
=
(4k)
521(28 − u)Na + 29 120u). Lean 4 (mms_n_eq_4k_k_ge_7_stability_1041) proves both this
symbolic identity and strict positivity of P4k on [0, 1]2 in one single 2D Bernstein rectangle,
giving a contradiction by Step 6.
(4k)

• Lower range a ∈ (0, H0 ]: For all k ≥ 8 (v = u/8 ∈ (0, 1/8]), we use the unrelaxed spectral
k(k−1)
1−v
= 3(3−v)
in the proof of Fan–Chen Proposition 3.3 [5, p. 13], which gives
eigenvalue e = 3k(3k−1)

1
he (w) := (1 − w) ( 3 + e)(1 − w) − e − (1 − e) t40 w ≤ 0. Since h′e (w) = −2( 13 + e)(1 − w) + e −
(1 − e) t40 ≤ − 31 < 0 for all w ∈ [0, 1/2], he is strictly decreasing on [0, 1/2]. Lean 4 certifies both
(4k)

wup (u) =

(4k)

P4 (v,H0

)

(4k)

1−t0 H0

(4k)

< 1/2 and the cleared degree-7 numerator of he (wup (u)) > 0 across all

u ∈ [0, 1], contradicting he (w) ≤ 0.
(4k)

3640
Finally, for k = 7, n = 28 (v = 1/7, Q4 = 7/9, X7 = 4689
, H0

51 417
b
= 2/7, θ = 12
65 , β7 = 18 235 ):
(7)
every positive 7-sum satisfies F ≤ 7a, so X7 ≤ d+ = E[F+2 ]/λ ≤ 7a, forcing a ≥ amin := X7 /7 =
(7)
520
521
7
49 481
48 634 560
:= (X7 − 29 )/P7 = 25
4689 . With H = 2/7 we have P7 = 2080 + 162 = 168 480 , d ≥ d0
779 601 ,
2
543
4
2
3
d− ≥ (1 − P7 )d − 9 , and E[Y ]/λ ≤ Kd − X7 ([5, Lemma 3.4]). For any upper bound K ≥ 1000
,

3
6
2
2
3
7 ((1−P7 )u− 9 )−a /(Ku −X7 )
(7)
29 2
is strictly increasing for u ≥ d0 . On [ 250
, 7 ], Lemma 3.4 gives K ≤ 3θ = 36
65 , and Lean 4

3
6 (7)
6 36 (7) 2
3
2
b
certifies 7 (d0 − X7 ) − a > 7 ( 65 (d0 ) − X7 )(1 − β7 a) in 1 degree-3 Bernstein interval. On
P
P
P
(7) 29
[amin , 250
], since xj <0 (−xj ) = xj >0 xj ≤ 27a and xj <0 x2j ≥ d − 27a2 , Hölder’s inequality
(7)

Lean 4 verifies K(d0 )2 > 3X73 , so by Theorem #15 the ratio

10


(

P
2 3
2 P
4
3 2
xj <0 xj ) ≤ ( xj <0 (−xj )) ( xj <0 xj ) and monotonicity of (d − c) /d for d > c > 0 yield

P

P28

4
j=1 xj
d2

7
Because 1 − 6θ = − 65

(7)

3

29 2
d0 − 27( 250
)
(d − 27a2 )3
≥
≥
2 .
2
2
(7)
29
d (27a)
(d0 )2 27 · 250

P 4
x

543
< 0, Lemma 3.4 of [5] gives K = 3θ + (1 − 6θ) d2 j < 1000
(certified
(7)

29
in Lean 4), and Lean 4 certifies the corresponding degree-3 cubic positivity on [amin , 250
] in 1
Bernstein interval, contradicting [5, eq. (3.11)].

Part (iv) (Small k and Finite Pocket). For k = 1, x1 ≥ 0 forces b = 0, so C1 = 1. For
P
k = 2 and any n ≥ 8 with ni=1 xi ≥ 0, suppose b = |{j ≥ 2 : x1 + xj < 0}| ≥ 1. Then x1 > 0
P
(otherwise
xi ≥ 0 forces x ≡ 0 and b = 0), and the b smallest entries satisfy xj < −x1 , so
Pn−b
x
>
(b
−
1)x1 ≥ 0. Since xi ≤ x1 , this forces at least b positive entries in {2, . . . , n − b}, giving
i
i=2 
c ≥ 2b . For b ≤ 3, J = {2, . . . , n − b} has size m = n − 1 − b ≥ 4 and positive sum, so the classical
P
k = 2 MMS theorem (m ≥ 4 [8]) gives c ≥ n − 2 − b. When b = 3 and n = 8, 5i=2 xi > 2x1 forces
x2 ≥ x3 ≥ x4 > 0 and (x2 + x5 ) + (x3 + x4 ) > 2x1 ≥ x3 + x4 =⇒ x2 + x5 > 0, giving c ≥ 4. Lean 4
(mms_regime_5k_stability_41_and_k2_bound_7) verifies c + b ≤ 7(c − b) in every case. Finally,
Pn
on the finite pocket 3 ≤ k ≤ 6, 4k ≤ n ≤ 34, Fan–Chen Theorem 1.1 [5] (stated
for all
i=1 xi ≥ 0,


33
with equality iff G = S1 ) guarantees c − b ≥ 1 whenever b > 0; since b ≤ n−1
≤
=
237
336, we
k−1
5
have (c + b)/(c − b) = 1 + 2b/(c − b) ≤ 474 673.

5

Formal Verification in Lean 4.36.0 and Exact-Z/Q Python

The standalone zero-import Lean 4.36.0 [4] file lean/MMSAuditStabilitySharp.lean compiles
cleanly under lean with -DwarningAsError=true, achieving zero sorry, zero warnings, zero
Classical.choice, and zero Lean.ofReduceBool across all 16 headline theorems (Table 1).
The file data/lean_axioms_audit.txt stores the verbatim #print axioms lines emitted by the
compiler during that run.
Theorem 5.1 (Summary of the Standalone Lean 4 Soundness Engine). Inside lean/MMSAudit
StabilitySharp.lean (with no Mathlib or external imports), we formally prove three reusable
meta-theorems over Z:
(1) Symbolic Polynomial Equivalence ( evalP_eq_of_polyEq, evalB_eq_of_bEq, rbpEq_
sound): Canonical normalization ( polyNorm, bNorm) strips trailing zero coefficients and rows
while preserving evalP and evalB identically. Hence whenever two formal rational functions
x, y ∈ RatBPoly satisfy rbpEq x y = true (canonical coefficient equality of x.num · y.den and
y.num · x.den in Z[u, w]), then for every u, w ∈ Z (and identically as formal polynomials over
Q and R),
evalB u w x.num · evalB u w y.den = evalB u w y.num · evalB u w x.den.
(2) 1D Barycentric Positivity ( evalHomSubst_pos_of_allPos): Under any linear fractional
map w = (A1 x+B1 y)/(A2 x+B2 y) (x, y ≥ 0, x+y > 0), toHomSubst computes the exact homogeneous (x, y)-coefficients of degree d (proved by structural induction via evalHom_toHomSubst).
If every coefficient is strictly positive ( allPos = true), then every term ci xi y d−i is nonnegative
and at least one is strictly positive (x > 0 or y > 0), certifying strict positivity at all rational
(and, by strictly positive barycentric basis on [0, 1], all real) points of the sub-interval.
(3) 2D Rectangle Barycentric Positivity ( evalBHom_pos_of_allColsPosRect): Given a bivariate polynomial P (u, w) of degree ≤ (du , dw ) and any dyadic sub-rectangle u = (U1 x +
U2 y)/(U3 x + U4 y), w = (W1 z + W2 t)/(W3 z + W4 t), allColsPosRect maps each w-row via
toHomSubst in (x, y), transposes by column ( getCol), and verifies allPos on each column’s
(z, t)-expansion. Structural induction ( evalColsSum_eq_evalBHomRect) proves exact equality
with evalBHom, yielding strict positivity for all x, y, z, t ≥ 0 with x + y > 0, z + t > 0 (and hence
on the entire real rectangle).
11


Table 1: Complete Lean 4.36.0 #print axioms summary for all 16 headline theorems in
lean/MMSAuditStabilitySharp.lean (zero imports, -DwarningAsError=true, zero sorry, zero
Classical.choice; verbatim output in data/lean_axioms_audit.txt).
#

Lean 4 Theorem (MMSAuditStability.*)

Mathematical Content

Exact Axioms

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

fan_chen_lemma_a1_symbolic_identity
fan_chen_lemma_a1_2d_bernstein_positivity
fan_chen_prop23_all_k_ge_7
fan_chen_small_k_equality_certs
fan_chen_lemmas_22_24_h0_all_k
mms_lower_bound_209_34_all_k
mms_bernoulli_explicit_stability_201
mms_bernoulli_explicit_stability_177
mms_regime_5k_stability_41_and_k2_bound_7
mms_regime_5k_stability_25
mms_uniform_k_ge_7_stability_1201_bounds
mms_uniform_k_ge_7_stability_1041_bounds
mms_uniform_k_ge_7_stability_1041_symbolic_identity
mms_uniform_k_ge_7_stability_1041_2d_bernstein
mms_moment_monotonicity_and_x_relaxation
mms_n_eq_4k_k_ge_7_stability_1041

Symbolic Q(u, w) identity PA1 = 121(1764Da Bc )3 F0
2-rect 2D deg-(18, 7) Bernstein cert of PA1 > 0
All-k ≥ 7 Prop. 2.3 positivity (symbolic J(1/2), J(7/10))
All 12 rational inequalities at (17, 4), (21, 5), (25, 6)
Lemmas 2.2, 2.4 & 4 > 4v + 79v 2 + 21v 3 on [0, 1/7]
Exact C4 (k) = Nk /Dk ↑ 209/34 (∀k ≥ 4) + limit
Baseline CBern = 201 (ε = 1/100, 2 intervals, wup < 1)
Sharpened CBern = 177 + symbolic Z[w] id + T -mono
Baseline C = 41 (n ≥ max(5k, 35)) + unconditional C2 ≤ 7
Sharpened C = 25 (n ≥ max(5k, 35), wup,5 < 1)
Baseline Ceff = 1201 parameter & H0 bounds
Ceff = 1041: k1 , k2 , cq , wup < 1, H0 , T -mono
Symbolic Q(u, w) identity for P520 from F520
Complete 6-rect 2D deg-(18, 7) cert of P520 > 0
(520)
M ′ (u) > 0, (1 − P )d0 − Qa = d0 − X, Ac
>0
Full n = 4k (k ≥ 7): 1-rect P4k , k ≥ 8 exact-e, k = 7

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
none (0 axioms)
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
none (0 axioms)
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]

Independently, our pure-stdlib exact-Z/Q Python verification suite provides an orthogonal check
of every algebraic identity and Bernstein certificate:
• Verifier: src/verify_mms_audit_and_stability_sharp.py passes an automated AST audit
confirming 0 float literals, 0 float() calls, and 0 ast.Div nodes (AST_AUDIT: 0/0/0 PASS),
replacing all finite grid sampling with exact symbolic coefficient comparisons in Z[u, w], Z[w],
and Z[k] across all six modules.
• Test Suite: tests/test_mms_audit_and_stability_sharp.py passes all six side-effect-free
pytest -W error checks.
• Deterministic Report: data/verification_report.json (LF-encoded) has SHA-256 digest
b0c57936445252d24ab70c36a70209ef9732a21896e2185c8cc0654f5a0da8b6.

Both the Lean 4.36.0 kernel and the exact-Z/Q Python verification suite are archived directly inside
this AIRR record bundle (indexed with SHA-256 checksums in MANIFEST.sha256) for complete
independent reproducibility.

References
[1] Noga Alon, Hao Huang, and Benny Sudakov. Nonnegative k-sums, fractional covers, and
probability of small deviations. Journal of Combinatorial Theory, Series B, 102(3):784–796,
2012.
[2] T. Bier and N. Manickam. The first distribution invariant of the Johnson-scheme. Southeast
Asian Bulletin of Mathematics, 11:61–68, 1987.
[3] Endre Csóka. Limit theory of discrete mathematics problems. arXiv preprint
arXiv:1505.06984v3, 2017.
[4] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming
language. In Automated Deduction – CADE 28, volume 12699 of Lecture Notes in Computer
Science, pages 625–635. Springer, 2021.
[5] Liangdong Fan and Yaojun Chen. A proof of the Manickam–Miklós–Singhi conjecture. arXiv
preprint arXiv:2611.41040v1, November 2026.
[6] Stephen G. Hartke and Derrick Stolee. A linear programming approach to the
Manickam–Miklós–Singhi conjecture. European Journal of Combinatorics, 36:53–70, 2014.
12


[7] N. Manickam and D. Miklós. On the number of non-negative partial sums of a non-negative
sum. In Combinatorics (Eger, 1987), volume 52 of Colloquia Mathematica Societatis János
Bolyai, pages 385–392. North-Holland, 1988.
[8] N. Manickam and N. M. Singhi. First distribution invariants and EKR theorems. Journal of
Combinatorial Theory, Series A, 48(1):91–103, 1988.
[9] Aleksa Milojević and Benny Sudakov. On the probability a weighted Bernoulli sum exceeds
its mean. arXiv preprint arXiv:2606.30287, 2026.
[10] Alexey Pokrovskiy. A linear bound on the Manickam–Miklós–Singhi conjecture. Journal of
Combinatorial Theory, Series A, 133:280–306, 2015.

13
