# Parity-Splitting Duality, Self-Contained Mod-8 Tetrachotomy, Kummer Unboundedness for p | b, and Cartier-Automaton Classification of p^2-Avoiding Generalized Motzkin Numbers for p in {3, 5, 7}

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-50P2CD4BBB8BHB29/](https://airr.science/papers/ARR-2026-50P2CD4BBB8BHB29/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-50P2CD4BBB8BHB29/ARR-2026-50P2CD4BBB8BHB29-v2.pdf](https://airr.science/papers/ARR-2026-50P2CD4BBB8BHB29/ARR-2026-50P2CD4BBB8BHB29-v2.pdf)
- **AIRR Identifier:** `ARR-2026-50P2CD4BBB8BHB29` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Mathematics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.43/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202650p2cd4bbb8bhb29.v2](https://n2t.net/ark:/77985/a1arr202650p2cd4bbb8bhb29.v2)

## How to Cite

> Lluis Eriksson (2026). Parity-Splitting Duality, Self-Contained Mod-8 Tetrachotomy, Kummer Unboundedness for p | b, and Cartier-Automaton Classification of p^2-Avoiding Generalized Motzkin Numbers for p in {3, 5, 7}. AIRR.SCIENCE, ARR-2026-50P2CD4BBB8BHB29 (v2). https://airr.science/papers/ARR-2026-50P2CD4BBB8BHB29/

```bibtex
@article{arr_2026_50p2cd4bbb8bhb29,
  author  = {Lluis Eriksson},
  title   = {{Parity-Splitting Duality, Self-Contained Mod-8 Tetrachotomy, Kummer Unboundedness for p | b, and Cartier-Automaton Classification of p^2-Avoiding Generalized Motzkin Numbers for p in {3, 5, 7}}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-50P2CD4BBB8BHB29 (v2)},
  url     = {https://airr.science/papers/ARR-2026-50P2CD4BBB8BHB29/},
}
```

## Abstract

Upgrades ARR-2026-50P2CD4BBB8BHB29 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/OV83_GeneralizedMotzkin.lean, 29/29 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_ov83_motzkin.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-50P2CD4BBB8BHB29 v2 [Combinatorics] · 2026-12-06

Parity-Splitting Duality, Self-Contained Mod-8 Tetrachotomy,
Kummer Unboundedness for p | b, and Cartier-Automaton
Classification of p2-Avoiding Generalized Motzkin Numbers for
p ∈ {3, 5, 7}
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
P⌊n/2⌋ n 
Ck bn−2k ck
For integers b, c ∈ Z, the generalized Motzkin numbers Mn (b, c) = k=0 2k

2k
1
(where Ck = k+1 k is the k-th Catalan number) unify the classical Motzkin numbers
Mn (1, 1), shifted Catalan numbers Mn (2, 1) = Cn+1 , and weighted Motzkin lattice paths.
Prior work established that the classical sequence satisfies 8 ∤ Mn (1, 1) (Eu–Liu–Yeh, 2008)
and 25 ∤ Mn (1, 1) (Rowland–Yassawi, 2015). Here we determine the prime-power avoidance
loci across the entire two-parameter plane (b, c) ∈ Z2 for p = 2 (modulo 4 and 8) and
p ∈ {3, 5, 7} (modulo p2 ), with machine-checked formal proofs of all analytic theorems and
self-contained mod-8 and mod-9 classifications in standalone Lean 4.36.0:
1. Projective collapse and Kummer unboundedness for p | b (Theorem 2.1): for every prime
p ≥ 2, p | c with p ∤ b forces vp (Mn (b, c)) = 0 identically; p ∤ b collapses vp (Mn (b, c)) to
the single projective invariant c̃ = cb−2 ∈ Zp ; and p | b forces vp (M2(pr −2) (b, c)) ≥ r − 1
for all r ≥ 1 (and ≥ r for p ≥ 5), proving supn vp (Mn (b, c)) = +∞ via a unified
zero-borrow Kummer argument.
2. Master mod-8 equation, c 7→ 3c duality, self-contained 8 ∤ Mn (1, 1), and 4-/8-avoidance
classification (Theorem 3.1, Corollary 3.2): splitting M (x) = A(x2 ) + xB(x2 ) for odd
2
+5t3
(c)
2
(c)
b, c yields A(c) (t) ≡ 1+t+5t
(t) ≡
1−t4  + ctA (t) (mod 8), the even/odd duality B
(c)
2 −1
(c+4)
(c)
(3c)
(mod 8), and the shift A
(t) ≡ A (t)+4 A(c) (t)−
A (t)+4 A (t)−(1−t )

(1 − t)−1 (mod 8). Iterating the parity split twice on A(1) (t) yields an exact self-similar
(1)
(1)
(1)
(1)
mod-8 recurrence (A8j+1 ≡ 2 (mod 4), A8j+5 ≡ 4 (mod 8), A8j+7 ≡ A2j+1 (mod 8))
that proves 8 ∤ Mn (1, 1) self-containedly without external citations, completes the exact
mod-8 tetrachotomy across c ∈ {1, 3, 5, 7} (mod 8), and proves that 8 ∤ Mn (b, c) for all
n ≥ 0 iff b is odd and c ̸≡ 5, 7 (mod 8).
3. Formal Z/p2 Z Cartier-operator closure and p2 -avoidance classification for p ∈ {3, 5, 7}
(Theorem 4.1): we prove a lift-independent finite-degree module closure for Q(x)−1/2
modulo p2 and a general soundness theorem for finite Cartier inductive invariants
directly in Lean 4. Among the p(p − 1) unit projective classes c̃ = cb−2 ∈ (Z/p2 Z)× ,
p2 ∤ Mn (b, c) holds for 0 classes at p = 3 (fully proved in Lean 4 as an if-and-onlyif classification), exactly 3 classes at p = 5 (c̃ ∈ {1, 18, 23} (mod 25), identifying
two new 25-avoiding infinite families beyond (1, 1)), and exactly 4 classes at p = 7
(c̃ ∈ {5, 12, 19, 25} (mod 49)). The p ∈ {5, 7} avoidance half is computer-certified
via externally exported state-set certificates audited by a structurally independent
raw-convolution verifier; all non-avoiding unit classes are refuted by explicit minimal
witnesses n ≤ 14, 224, 832.

1


4. Verification scope (Section 5): 29 headline theorems directly on the recurrence motzkin
b c n compile in standalone zero-import Lean 4.36.0 (-DwarningAsError=true, zero
sorry, zero custom axioms), covering all of Theorems 2.1, 3.1, 4.1(a), Corollary 3.2, the
p = 3 classification of Theorem 4.1(b), and Cartier certificate soundness; the p ∈ {5, 7}
certificates and empirical 2k telemetry are verified by a pure-stdlib zero-float Python
suite (6/6 tests under pytest -W error).

1

Introduction

Given integer step weights b, c ∈ Z, the generalized Motzkin numbers Mn (b, c) are defined for
n ≥ 0 by the binomial-Catalan transform
⌊n/2⌋

Mn (b, c) :=

X
k=0

!

n
Ck bn−2k ck ,
2k

1
2k
Ck :=
.
k+1 k
!

(1)

Combinatorially, when b, c ≥ 0, Mn (b, c) counts lattice paths from (0, 0) to (n, 0) staying weakly
above the x-axis using up steps (1, 1) of weight 1, horizontal steps (1, 0) of weight b, and down
P
steps (1, −1) of weight c. Their ordinary generating function M (x) = n≥0 Mn (b, c)xn ∈ Z[[x]]
satisfies the quadratic functional equation
cx M (x) − (1 − bx)M (x) + 1 = 0,
2

2

M (x) =

1 − bx −

p

(1 − bx)2 − 4cx2
2cx2

(c ̸= 0),

(2)

while at c = 0 the functional equation reduces to M (x) = (1 − bx)−1 and Mn (b, 0) = bn .
Equivalently, Mn (b, c) is defined by the convolution recurrence M0 (b, c) = 1, M1 (b, c) = b,
P
Mn+2 (b, c) = bMn+1 (b, c) + c nk=0 Mk (b, c)Mn−k (b, c) (proved equivalent to (1) in Lean 4 as
motzkin_binomial_formula), and satisfies the three-term holonomic recurrence
(n + 2)Mn (b, c) = b(2n + 1)Mn−1 (b, c) + (4c − b2 )(n − 1)Mn−2 (b, c)

(n ≥ 2),

(3)

with M0 (b, c) = 1 and M1 (b, c) = b. Special cases include the classical Motzkin numbers Mn (1, 1),
shifted Catalan numbers Mn (2, 1) = Cn+1 , and scaled Schröder-type sequences such as Mn (3, 2)
and Mn (2, 2).
The arithmetic of classical Motzkin numbers Mn = Mn (1, 1) modulo primes and prime powers
has been extensively investigated. Deutsch and Sagan [2] characterized Mn mod 2 and Mn mod 3
via base-p digit expansions and conjectured that no classical Motzkin number is divisible by 8. Eu,
Liu, and Yeh [3] resolved this conjecture by determining Mn (1, 1) mod 4 and Mn (1, 1) mod 8 and
proving 8 ∤ Mn (1, 1) for all n ≥ 0, followed by shorter structural classifications of Mn (1, 1) mod 8
by Wang and Xin [9] and modulo arbitrary powers of 2 by Krattenthaler and Müller [5]. Building
on Christol’s theorem [1] and algebraic Cartier operators on diagonals of rational functions,
Rowland and Yassawi [7] developed a systematic automatic-congruence algorithm and proved in
particular that 25 ∤ Mn (1, 1) for all n ≥ 0 (while observing no further prime-power exclusions
among the small moduli they examined for Mn (1, 1)). For the two-parameter generalization,
Sun [8] established supercongruences and divisibility properties for generalized central trinomial
coefficients Tn (b, c) = [x0 ](x + b + cx−1 )n and related Motzkin sequences, and Kohen [4] studied
the modulo-p zero densities of generalized Motzkin numbers via reduction to Tn (b, c) mod p.
Extending the prime-power avoidance picture from the single classical point (1, 1) to the full
two-parameter plane (b, c) ∈ Z2 raises three concrete questions:
• Which pairs (b, c) ∈ Z2 satisfy 4 ∤ Mn (b, c) or 8 ∤ Mn (b, c) for all n ≥ 0, and what is the
exact behavior of v2 (Mn (b, c)) on all odd (b, c)?
• For odd primes p, which pairs (b, c) ∈ Z2 satisfy p2 ∤ Mn (b, c) for all n ≥ 0? In particular,
is Rowland–Yassawi’s 25 ∤ Mn (1, 1) an isolated phenomenon, or do further nontrivial
25-avoiding and 49-avoiding infinite families exist?
2


• When p | b, can vp (Mn (b, c)) ever remain bounded?
We resolve these questions for p = 2 (modulo 4 and 8) and p ∈ {3, 5, 7} (modulo p2 ) across all
(b, c) ∈ Z2 , and establish prime-p projective collapse and Kummer unboundedness for p | b valid
for every prime p ≥ 2. While the odd-prime avoidance method adapts the Cartier-operator
framework of Rowland and Yassawi [7], our contributions are fourfold: (i) the general p | b
zero-borrow Kummer unboundedness bound for every prime p, (ii) the parity-splitting master
mod-8 equation, c 7→ 3c even/odd duality, c 7→ c + 4 shift, and a self-contained algebraic proof of
8 ∤ Mn (1, 1) and the mod-8 tetrachotomy across all (b, c) ∈ Z2 , (iii) an explicit lift-independent
degree-(2, 4) Cartier module reduction over Z/p2 Z[[x]] identifying two new 25-avoiding infinite
families and four new 49-avoiding infinite families, and (iv) a standalone zero-import Lean 4.36.0
formalization of all analytic theorems, the complete mod-4, mod-8, and mod-9 classifications, and
the soundness of finite Cartier certificates, paired with externally exported certificates audited
by a structurally independent zero-float Python verifier.

2

Projective Collapse, Kummer Unboundedness for p | b, and
Trinomial Bridge

Throughout, vp (m) denotes the p-adic valuation of m ∈ Z \ {0} (with vp (0) = +∞), and
Tn (b, c) := [x0 ](x + b + cx−1 )n denotes the n-th generalized central trinomial coefficient, whose
−1/2
P
generating function is T (x) = n≥0 Tn (b, c)xn = (1 − bx)2 − 4cx2
.
Theorem 2.1 (Prime-p projective structure, Kummer unboundedness for p | b, and trinomial
bridge). Let p ≥ 2 be any prime and let b, c ∈ Z.
(a) Trivial zero-valuation regime: If p | c and p ∤ b, then Mn (b, c) ≡ bn (mod p) for all n ≥ 0,
so vp (Mn (b, c)) = 0 identically.
(b) Projective invariance: If p ∤ b, then for every n ≥ 0,
⌊n/2⌋
−n

b

Mn (b, c) =

X
k=0

!

n
Ck c̃k =: M̃n (c̃) ∈ Zp ,
2k

c̃ := cb−2 ∈ Zp .

Hence vp (Mn (b, c)) depends on (b, c) solely through the single p-adic invariant c̃ = cb−2 ∈ Zp .
In particular, for every k ≥ 1, the residue of b−n Mn (b, c) (mod pk ) depends only on
c̃ mod pk .
(c) Zero-borrow Kummer unboundedness for p | b: If p | b, then for every c ∈ Z and every
integer r ≥ 1,
vp M2(pr −2) (b, c) ≥ r − 1


(and ≥ r whenever p ≥ 5).

(4)

In particular, supn≥0 vp (Mn (b, c)) = +∞ whenever p | b.
(d) Central-trinomial bridge: For all (b, c) ∈ Z2 (including c = 0) and all n ≥ 0,
2c(n + 2)Mn (b, c) = b Tn+1 (b, c) + (4c − b2 ) Tn (b, c).

(5)

Proof. Parts (a) and (b) follow directly from (1) (and from the recurrence in Lean 4: motzkin_
mod_p_zero_c, motzkin_projective_scaling, and motzkin_projective_mod): when p | c,
n
every k ≥ 1 summand vanishes modulo p, leaving bn ; when p ∤ b, b ∈ Z×
p and factoring out b
n−2k
k
−2
k
k
replaces b
c by (cb ) = c̃ .

3


For (c), set m := pr − 2 (r ≥ 1). For r = 1 and p = 2, m = 0 gives v2 (M0 ) = 0 ≥ 0. Assume
now m ≥ 1 (which holds for all p ≥ 3, r ≥ 1 and p = 2, r ≥ 2). In (1) at n = 2m,
M2m (b, c) =

m
X
k=0

2m
Ck b2(m−k) ck .
2k
!

We lower-bound the p-adic valuation of every summand 0 ≤ k ≤ m. Set d := m − k ∈
{0, 1, . . . , pr − 2}. Because p | b, the factor b2d contributes at least 2d to the p-adic valuation. If
d + 1 = pr − 1 (i.e., k = 0), then 2d = 2(pr − 2) ≥ r for all pr ≥ 3 (and 2d = 0 = r − 1 when
p = 2, r = 1). Otherwise 1 ≤ d + 1 < pr , and there is a unique integer ℓ ∈ {1, . . . , r} such that
pℓ−1 ≤ d + 1 < pℓ .
ℓ−1
j
j
Write pr − 1 = r−1
j=0 (p − 1)p and d + 1 =
j=0 aj p (0 ≤ aj ≤ p − 1). Because every base-p
digit of pr − 1 is p − 1, subtracting d + 1 from pr − 1 incurs zero borrows, so the integer
k = (pr − 1) − (d + 1) has all top r − ℓ base-p digits (at positions j = ℓ, ℓ + 1, . . . , r − 1) identically
equal to p − 1. Since 2(p − 1) ≥ p for every prime p ≥ 2, adding k + k in 
base p generates a carry
2k
at every position j ∈ {ℓ, . . . , r − 1}; by Kummer’s theorem [6], vp k ≥ r − ℓ. Meanwhile,
k + 1 = pr − (d + 1) with 1 ≤ d + 1 < pℓ ≤ pr satisfies vp (k + 1) = vp (d + 1) ≤ ℓ − 1. Hence

P

P

vp (Ck ) = vp

2k
k

!!

− vp (k + 1) ≥ (r − ℓ) − (ℓ − 1) = r + 1 − 2ℓ.

Adding the contribution 2d from b2d and using d + 1 ≥ pℓ−1 ≥ ℓ (since pℓ−1 ≥ ℓ for all p ≥ 2,
ℓ ≥ 1), we obtain
2m
Ck b2d ck
2k
!

vp

!

≥ 2d + r + 1 − 2ℓ ≥ 2(ℓ − 1) + r + 1 − 2ℓ = r − 1.

When p ≥ 5, if d = 0 then k = pr − 2 has units digit p − 2 ≥ (p + 1)/2, contributing one
additional carry at j = 0 so vp (Ck ) ≥ r; if d ≥ 1 and ℓ = 1 then 2d + r − 1 ≥ r + 1; and if
ℓ ≥ 2 then d ≥ pℓ−1 − 1 ≥ 5ℓ−1 − 1 ≥ 2ℓ for all ℓ ≥ 2, giving 2d + r + 1 − 2ℓ ≥ r + 1. Thus
vp (M2(pr −2) (b, c)) ≥ r for all p ≥ 5. Both cases are formalized end-to-end directly on motzkin
in Lean 4 (kummer_unbounded_div and kummer_unbounded_div_ge5).
For (d), when c = 0, Tn (b, 0) = bn and both sidespof (5) vanish identically (0 = b·bn+1 −b2 ·bn ).
For c =
̸ 0, multiplying (2) by 2cx2 and rewriting Q(x) = Q(x)T (x) where Q(x) = 1 − 2bx +
(b2 − 4c)x2 gives

2cx2 M (x) = 1 − bx − 1 − 2bx + (b2 − 4c)x2 T (x).
Extracting [xn+2 ] for any n ≥ 0 gives 2cMn (b, c) = −Tn+2 (b, c) + 2bTn+1 (b, c) − (b2 − 4c)Tn (b, c).
Substituting the standard three-term trinomial recurrence (n+2)Tn+2 (b, c) = b(2n+3)Tn+1 (b, c)+
(4c − b2 )(n + 1)Tn (b, c) yields
2c(n + 2)Mn (b, c) = 2b(n + 2) − b(2n + 3) Tn+1 (b, c) + (4c − b2 ) (n + 2) − (n + 1) Tn (b, c),


which simplifies directly to (5) (proved for all (b, c) ∈ Z2 without case-splitting on c = 0 in
Lean 4 as trinomial_bridge).
Remark 2.2 (Tested sharpness of (4)). The lower bound (4) is attained with equality across
all tested exponents: at (b, c) = (2, 1) (shifted Catalan Cn+1 , tested for 1 ≤ r ≤ 9) and
(3, 1) (1 ≤ r ≤ 6), vp (M2(pr −2) (p, 1)) = r − 1; at (5, 1) (1 ≤ r ≤ 4) and (7, 1) (1 ≤ r ≤ 3),
vp (M2(pr −2) (p, 1)) = r (Section 5). Sample exact-valuation witnesses checking both divisibility
by pv and non-divisibility by pv+1 are verified directly on motzkin in Lean 4 (witness_kummer_
sharp_examples). Proving exact equality for all r ≥ 1 and all primes p remains open.
4


3

Parity-Splitting Duality and Self-Contained Mod-8 Classification

We now determine v2 (Mn (b, c)) modulo 8 across all (b, c) ∈ Z2 . By Theorem 2.1(a)–(c), the only
remaining case is b odd and c odd. Since every odd b satisfies b2 ≡ 1 (mod 8), Theorem 2.1(b)
yields c̃ = cb−2 ≡ c (mod 8), so v2 (Mn (b, c)) up to ≥ 3 depends solely on c mod 8, and we may
(c)
normalize to b = 1 and write Mn := Mn (1, c).
P
(c)
Split the generating function M (c) (x) = n≥0 Mn xn into its even and odd parts:
M (c) (x) = A(c) (x2 ) + xB (c) (x2 ),

A(c) (t) :=

X

(c)

B (c) (t) :=

M2m tm ,

m≥0

X

(c)

M2m+1 tm .

m≥0

For any integer n ≥ 0, write ⌊(n + 2)/2⌋ = 2e u with e ≥ 0 and u odd, and define the parity
indicator
ε(n) := 1[n odd] ⊕ 1[u ≡ 3 (mod 4)] ∈ {0, 1}.
(6)
Theorem 3.1 (Master mod-8 equation, c 7→ 3c duality, and self-contained mod-8 tetrachotomy).
Let c be any odd integer.
(a) Master mod-8 parity-splitting equations: In Z/8Z[[t]],
1 + t + 5t2 + 5t3
+ ct A(c) (t)2 (mod 8),
1 − t4
2
B (c) (t) ≡ 3A(c) (t) −
+ 4t2 A(c) (t)3 (mod 8).
1−t
A(c) (t) ≡

(7)
(8)

(b) Exact c 7→ 3c even/odd duality: In Z/8Z[[t]],


B (c) (t) ≡ A(3c) (t) + 4 A(c) (t) −

1
1 − t2


(mod 8).

(9)

(mod 8),

(10)

(mod 8).

(11)

(c) Exact c 7→ c + 4 parity-flip shift: In Z/8Z[[t]],
1
1−t


1
B (c+4) (t) ≡ B (c) (t) + 4 B (c) (t) −
1−t


A(c+4) (t) ≡ A(c) (t) + 4 A(c) (t) −


(d) Self-contained mod-8 tetrachotomy: For every odd b, every odd c, and every n ≥ 0 with
⌊(n + 2)/2⌋ = 2e u (u odd):
• If e is even (natural density 2/3), then v2 (Mn (b, c)) = 0.
• If e is odd (natural density 1/3), then:
c≡1

(mod 8) :

v2 (Mn (b, c)) = 1 + ε(n) ∈ {1, 2},

c≡3

(mod 8) :

v2 (Mn (b, c)) = 2 − ε(n) ∈ {1, 2},

c≡5

(mod 8) :

v2 (Mn (b, c)) = 1 if ε(n) = 0,

v2 (Mn (b, c)) ≥ 3 if ε(n) = 1,

c≡7

(mod 8) :

v2 (Mn (b, c)) ≥ 3 if ε(n) = 0,

v2 (Mn (b, c)) = 1 if ε(n) = 1.

In particular, 8 ∤ Mn (1, 1) for all n ≥ 0, no term with c ≡ 5, 7 (mod 8) has v2 (Mn (b, c)) = 2,
and the set {n ≥ 0 : 8 | Mn (b, c)} has exact natural density 1/6 for c ≡ 5, 7 (mod 8).

5


Proof. (a) Substitute M (c) (x) = A(x2 ) + xB(x2 ) into cx2 M 2 − (1 − x)M + 1 = 0 and separate
even and odd powers of x (setting t = x2 ):
A(t) = 1 + ctA(t)2 + tB(t) + ct2 B(t)2 ,
B(t) = A(t) + 2ctA(t)B(t) =⇒ B(t) =

(12)
A(t)
.
1 − 2ctA(t)

(13)

(mod 8),

(14)

Expanding (13) modulo 8 gives
B(t) ≡ A(t) + 2ctA(t)2 + 4t2 A(t)3

whence B(t)2 ≡ A(t)2 + 4ctA(t)3 + 4t2 A(t)4 (mod 8). Substituting into (12) yields
(1 − t)A(t) ≡ 1 + ct(1 + 3t)A(t)2 + 4(1 + c2 )t3 A(t)3 + 4ct4 A(t)4

(mod 8).

Since c is odd, c2 ≡ 1 (mod 8), so 4(1 + c2 ) ≡ 0 (mod 8) and 4c ≡ 4 (mod 8). Thus the A(t)3
term cancels identically modulo 8. Writing 1 + 3t = (1 − t) + 4t and using the Frobenius
congruences 4A(t)2 ≡ 4A(t2 ) (mod 8) and 4A(t)4 ≡ 4A(t4 ) (mod 8), we obtain
(1 − t)A(t) ≡ 1 + ct(1 − t)A(t)2 + 4t2 A(t2 ) + 4t4 A(t4 )

(mod 8).

(15)

Reducing (15) modulo 2 and dividing by 1 − t gives the mod-2 master equation
A(t) + tA(t)2 ≡

1
1−t

(mod 2).

(16)

Replacing t 7→ t2 in (16) yields t2 A(t4 ) ≡ A(t2 ) + (1 − t2 )−1 (mod 2); multiplying by 4t2 collapses
the last two terms of (15) to
4t2 A(t2 ) + 4t4 A(t4 ) ≡ 4t2 2A(t2 ) + (1 − t2 )−1 ≡


4t2
1 − t2

(mod 8).

1
m 1+t
Dividing (15) by 1 − t and using the coefficient parity [tm ] (1−t)(1−t
2 ) = ⌊m/2⌋ + 1 ≡ [t ] 1−t4
2

2

4t (1+t)
4t
(mod 8)) gives
(mod 2) (so (1−t)(1−t
2) ≡
1−t4

A(t) ≡

1
4t2
1 + t + 5t2 + 5t3
+
+ ctA(t)2 ≡
+ ctA(t)2
2
1 − t (1 − t)(1 − t )
1 − t4

(mod 8),

2
proving (7). Multiplying (7) by 2 gives 2ctA(t)2 ≡ 2A(t) − 1−t
(mod 8); substituting this
into (14) yields (8) (Lean 4: master_A_mod8, master_B_mod8).
(b) Set A := A(c) (t), S := (1 − t)−1 , and define


e
A(t)
:= B (c) (t) + 4 A −

1
1 − t2


≡ 3A − 2S + 4 t2 A3 + A + S 2


(mod 8),

where we used (8) and (1−t2 )−1 ≡ S 2 (mod 2). Since (X +4Y )2 ≡ X 2 (mod 8) and (3A−2S)2 =
9A2 − 12AS + 4S 2 ≡ A2 + 4AS + 4S 2 (mod 8), multiplying by 3ct (noting 3c · 4 ≡ 4 (mod 8))
yields
e 2 ≡ 3ctA2 + 4tAS + 4tS 2 (mod 8).
3ctA(t)
On the other hand, multiplying the master equation (7) by 3 (using 3 · 4 ≡ 4 (mod 8)) gives
3ctA2 ≡ 3A − 3S −

4t2
(1 − t)(1 − t2 )

6

(mod 8).


2

2

2

3

4t
4t
1+t+5t +5t
e 2 , the
Adding S + (1−t)(1−t
(mod 8) to 3ctA(t)
terms cancel identically
2) ≡
1−t4
(1−t)(1−t2 )
modulo 8, leaving

1 + t + 5t2 + 5t3
e 2≡
+ 3ctA(t)
1 − t4

4t2
S+
(1 − t)(1 − t2 )

!

4t2
+ 3A − 3S −
(1 − t)(1 − t2 )

+ 4tAS + 4tS 2 ≡ 3A − 2S + 4tAS + 4tS 2

!

(mod 8).

In F2 [[t]], equation (16) gives tA2 ≡ A + S, hence
t2 A3 + A + S 2 ≡ tA(A + S) + A + S 2 = (A + S) + tAS + A + S 2
= tAS + S(1 + S) = tAS + tS 2

(mod 2),

e satisfies (7)
because S(1+S) = (1+t)−1 (1+(1+t)−1 ) = t(1+t)−2 = tS 2 in F2 [[t]]. Therefore A(t)
with parameter 3c. Since the formal power series equation X(t) = g(t) + 3ctX(t)2 uniquely
e
determines every coefficient [tm ]X(t) by induction on m ≥ 0, we conclude A(t)
≡ A(3c) (t)
(mod 8), proving (9) (Lean 4: duality_3c_mod8).
(c) Since c + 4 ≡ c (mod 4), equation (7) modulo 4 gives A(c+4) (t) ≡ A(c) (t) (mod 4). Thus
(c+4)
A
− A(c) ≡ 0 (mod 4) and A(c+4) + A(c) ≡ 0 (mod 2), so their product vanishes modulo 8.
Subtracting (7) at c from c + 4 yields

A

(c+4)

1
(t) − A (t) ≡ 4tA (t) ≡ 4 A (t) −
1−t
(c)

(c)


2

(c)


(mod 8),

by (16), proving (10). For (11), since 3(c + 4) ≡ 3c + 4 (mod 8) and A(c+4) ≡ A(c) ≡ B (c)
(mod 2), applying (9) and (10) gives
B (c+4) (t) − B (c) (t) ≡ A(3c+4) (t) − A(3c) (t)


1
1
(3c)
(c)
≡ 4 A (t) −
≡ 4 B (t) −
1−t
1−t

(mod 8),

formalized in Lean 4 as shift_4_mod8.
(c)
(c)
(c)
(d) Extracting [tm ] from (16) gives A2k ≡ 1 (mod 2) and A2k+1 ≡ 1 − Ak (mod 2). By
(c)

strong induction on m, Am ≡ 0 (mod 2) ⇐⇒ v2 (m + 1) is odd; since B (c) (t) ≡ A(c) (t)
(c)
(mod 2), the same holds for Bm (Lean 4: motzkin_mod2_parity_law). For n ∈ {2m, 2m + 1},
⌊(n + 2)/2⌋ = m + 1, so 2 | Mn (b, c) ⇐⇒ e = v2 (⌊(n + 2)/2⌋) is odd, which has natural density
P
−(2j+2) = 1/3.
j≥0 2
We now prove the exact c ≡ 1 (mod 8) valuation law self-containedly directly from (7)–(8)
(independently recovering 8 ∤ Mn (1, 1) of Eu–Liu–Yeh [3] and Wang–Xin [9]). Write A(t) :=
A(1) (t) = A0 (t2 ) + tA1 (t2 ) and set F (u) := 1+5u
. Separating even and odd powers of t in (7) at
1−u2
c = 1 yields, modulo 8,
A0 (u) ≡ F (u) + 2uA0 (u)A1 (u),

A1 (u) ≡ F (u) + A0 (u)2 + uA1 (u)2

(mod 8).

Setting W (u) := uA0 (u)A1 (u),
we have A0 (u) ≡ F (u) + 2W (u) (mod 4), hence A0 (u)2 ≡

2
2
F (u) + 4 F (u)W (u) + W (u) (mod 8). Direct convolution gives [uk ]F (u)2 ≡ k + 1 (mod 8),
while A0 (u) ≡ F (u) ≡ (1 − u)−1 (mod 2) gives W (u) ≡ u(1 − u)−1 A1 (u) (mod 2) and therefore
F (u)W (u) + W (u)2 ≡ u(1 − u)−2 A1 (u) + uA1 (u)2

(mod 2).


Using A2k+1 ≡ 1 + Ak (mod 2) together with Frobenius
squaring shows [uk ](A1 (u) + uA1 (u)2 ) ≡

k
−2
2
1[k odd] (mod 2), whence [u ] u(1−u) (A1 +uA1 ) ≡ 1[k ≡ 2 (mod 4)] (mod 2). Substituting
back into A1 (u) yields the closed-form mod-8 equation (Lean 4: evenM1_odd_slice_mod8):
A1 (u) ≡ G(u) + uA1 (u)2

(mod 8),

[u ]G(u) := 1 + 41[k odd] + (k + 1) + 41[k ≡ 2
k


(17)

(mod 4)].
(1)

(1)

Splitting (17) once more into A1 (u) = E(u2 ) + uO(u2 ) (so Ev = A4v+1 and Ov = A4v+3 ) yields:
7


• On the even slice: Ev ≡ 2(v + 1) + 41[v odd] + 2[v − 1](E · O) (mod 8). Because Ev is even
for all v, reducing modulo 4 gives Ev ≡ 21[v even] (mod 4), which collapses the convolution
P
mod 8 to Ev ≡ 2(v + 1) + 41[v odd] + 4 i<v, i even Ov−1−i (mod 8). Evaluating at v = 2j
(1)

gives A8j+1 ≡ 2 + 4

(1)
i=0 Ai ≡ 2 (mod 4); evaluating at v = 2j + 1 uses O2r ≡ A2r ≡ 1

Pj−1

(1)

(mod 2) to give A8j+5 ≡ 4(j + 1) + 4 + 4(j + 1) ≡ 4 (mod 8).
• On the odd slice: O(v) satisfies O(v) ≡ constO (v) + vO(v)2 (mod 8) with [v k ]constO (v) =
3, 1, 3, 5 for k ≡ 0, 1, 2, 3 (mod 4) (using [v k ]E(v)2 ≡ 41[k ≡ 0 (mod 4)] (mod 8)). Setting
D(v) := O(v) − A(v) gives Dv ≡ 21[v even] (mod 4) and consequently [v 2j+1 ](2vAD +
(1)
(1)
vD2 ) ≡ 0 (mod 8), yielding D2j+1 ≡ 0 (mod 8), i.e., A8j+7 ≡ A2j+1 (mod 8) (Lean 4:
evenM1_mod8_rec).
(1)

(1)

• Substituting into (8) (and using the Thue–Morse prefix parity i<2k Ai ≡ i<k Ai
(1)
(mod 2)) immediately gives the companion odd-index recurrences B8j+1 ≡ 4 (mod 8),
P

(1)

(1)

P

(1)

B8j+5 ≡ 2 (mod 4), and B8j+7 ≡ B2j+1 (mod 8) (Lean 4: oddM1_mod8_rec).
By strong induction on m ≥ 0, every odd-v2 (m + 1) index satisfies m ≡ 1, 5, or 7 (mod 8):
m = 8j + 1 has u = 4j + 1 ≡ 1 (mod 4) (giving v2 (Am ) = 1, v2 (Bm ) = 2); m = 8j + 5
has u = 4j + 3 ≡ 3 (mod 4) (giving v2 (Am ) = 2, v2 (Bm ) = 1); and m = 8j + 7 satisfies
m + 1 = 4 (2j + 1) + 1 , preserving both the parity of v2 (m + 1) and the odd part u, reducing mod
8 directly to 2j + 1. This establishes the exact c ≡ 1 (mod 8) law v2 (Mn (b, c)) = 1 + ε(n) ∈ {1, 2}
and in particular 8 ∤ Mn (1, 1) for all n ≥ 0 (Lean 4: motzkin_1_1_mod8_exact and motzkin_1_
1_not_div_8).
(c)
Now observe that whenever e = v2 (m + 1) is odd, m is odd and Am is even, so [tm ] A(c) (t) −
(c)

(1 − t2 )−1 = Am ≡ 0 (mod 2). Hence duality (9) gives the exact congruence


(c)
Bm
≡ A(3c)
m

(mod 8)

and

(3c)
A(c)
m ≡ Bm

(mod 8)

at every even-Mn index n ∈ {2m, 2m + 1}. Since flipping n between 2m and 2m + 1 flips
ε(n) 7→ 1 − ε(n), setting c = 1 proves the c ≡ 3 (mod 8) law v2 (Mn (b, c)) = 2 − ε(n) ∈ {1, 2}.
(c)
(c)
Finally, at every even-Mn index, Am − 1 ≡ Bm − 1 ≡ 1 (mod 2), so (10)–(11) simply add
+4 (mod 8): every v2 = 1 residue (±2 (mod 8)) stays ∓2 (mod 8) (v2 = 1), while every v2 = 2
residue (4 (mod 8)) shifts to 4 + 4 ≡ 0 (mod 8) (v2 ≥ 3). Applying this +4 shift to c ≡ 1 gives
c ≡ 5 (mod 8), and applying it to c ≡ 3 gives c ≡ 7 (mod 8) (Lean 4: mod8_tetrachotomy).
Because u ≡ 1 and u ≡ 3 (mod 4) occur equally often among odd u, each value ε(n) ∈ {0, 1}
has exact density 12 · 13 = 16 .
Corollary 3.2 (Complete if-and-only-if classification of 4- and 8-avoidance). For integers
b, c ∈ Z:
(a) 4 ∤ Mn (b, c) for all n ≥ 0 if and only if b is odd and c is even;
(b) 8 ∤ Mn (b, c) for all n ≥ 0 if and only if b is odd and c ̸≡ 5, 7 (mod 8).
Proof. If b is even, Theorem 2.1(c) gives 4 | M12 (b, c) and 8 | M28 (b, c). If b is odd and c is even,
Theorem 2.1(a) gives v2 (Mn (b, c)) = 0 for all n ≥ 0. If b and c are both odd, Theorem 3.1(d)
shows 4 | M2 (b, c) when c ≡ 3, 7 (mod 8) and 4 | M3 (b, c) when c ≡ 1, 5 (mod 8) (proving (a)),
while v2 (Mn (b, c)) ≤ 2 for all n ≥ 0 when c ≡ 1, 3 (mod 8), whereas 8 | M3 (b, c) when c ≡ 5
(mod 8) and 8 | M2 (b, c) when c ≡ 7 (mod 8) (proving (b)). Both parts are formalized directly
on motzkin in Lean 4 as not_div_4_iff and not_div_8_iff.
Remark 3.3 (Mod-4 pair-count and (En , On ) viewpoints). Two complementary perspectives
P
illuminate Theorem 3.1(d). First, setting Φ(t) := k≥0, v2 (k+1) even tk , reducing (7) modulo 4
8


yields A(1) (t) ≡ (1 − t)−1 + tΦ(t)2 (mod 4), and counting pairs {a, K − a} with even 2-adic
2(4j −1)
valuations at K = 2 ·4j u gives the exact closed-form identity N (2·4j u) = u−1
u, yielding
2 +
3
(1)

Am ≡ 1 + u (mod 4) directly (cross-checked
in Python). Second,
splitting (1) into even-k and
P
P
n
n
odd-k sums En := k even 2k Ck and On := k odd 2k Ck gives b−n Mn (b, c) ≡ En + cOn
(mod 8), where ε(n) = 0 corresponds to En ≡ On (mod 8) and ε(n) = 1 to En + On ≡ 4 (mod 8)
(Lean 4: mod8_tetrachotomy_typeI, mod8_tetrachotomy_typeII).

4

Cartier-Operator Closure over Z/p2 Z and Classification of
p2 -Avoiding Families for p ∈ {3, 5, 7}

We now turn to odd primes p ≥ 3. By Theorem 2.1(a)–(c), any pair (b, c) ∈ Z2 with p | b has
supn vp (Mn (b, c)) = +∞, any pair with p | c and p ∤ b satisfies vp (Mn (b, c)) = 0 identically, and
for p ∤ bc the divisibility condition p2 | Mn (b, c) depends solely on the single unit projective
invariant c̃ = cb−2 ∈ (Z/p2 Z)× (p(p − 1) classes). Thus we normalize to b = 1 and any integer
lift c ∈ Z with p ∤ c.
Define the quadratic polynomial Q(x) := (1 − x)2 − 4cx2 = 1 − 2x + (1 − 4c)x2 ∈ Z[x] and
the integer formal power series Q(x)1/2 := 1 − x − 2cx2 M (c) (x) ∈ Z[[x]]. By (2) (proved directly
2
over Z[[x]] in Lean 4 as sqrtQ_sq), Q(x)1/2 = Q(x) and for every n ≥ 0,
[xn+2 ]Q(x)1/2 = −2cMn (1, c).
Since p is odd and p ∤ c, −2c is a unit modulo p2 , so p2 | Mn (1, c) if and only if [xn+2 ]Q(x)1/2 ≡ 0
(mod p2 ).

P
m :=
a
x
Recall the Cartier operators Λr : R[[x]] → R[[x]] (0 ≤ r < p) defined
by
Λ
r
m
m≥0

P
j
p
j≥0 apj+r x , which satisfy the projection property Λr f (x)g(x ) = Λr (f (x))g(x) (Lean 4:
cartierLambda_mul_frob) and extract any coefficient [xm ]f (x) as the constant term [x0 ](Λdk ◦
P
· · · ◦ Λd0 )(f ) for the base-p expansion m = ki=0 di pi .
Theorem 4.1 (Formal Z/p2 Z Cartier module closure and p2 -avoidance classification for
p ∈ {3, 5, 7}).
(a) Lift-independent finite-state Cartier module closure: Let p ≥ 3 be an odd prime, let c ∈ Z
be any integer lift of a unit class in (Z/p2 Z)× , let Q(x) = 1 − 2x + (1 − 4c)x2 ∈ Z[x], and
define
Q(x)p − Q(xp )
R(x) :=
∈ Z[x]
(deg R ≤ 2p).
p
The reduction R(x) mod p ∈ Fp [x] depends solely on c mod p2 and is independent of the
choice of integer lift c ∈ Z. Let Mp be the finite set of power series in (Z/p2 Z)[[x]] of the
form
FA,B (x) := A(x) Q(x)−1/2 + p B(x) Q(x)−3/2 (mod p2 ),
with A ∈ (Z/p2 Z)[x] of degree ≤ 2 and B ∈ Fp [x] of degree ≤ 4. Then Q(x)1/2 = FQ,0 (x) ∈
Mp , Mp is closed under every Cartier operator Λr (0 ≤ r < p) via the explicit transition
map
Λr (FA,B ) ≡ FA′ ,B ′ (mod p2 ),
A′ (x) := Λr A(x)Q(x)(p−1)/2


(18)

(mod p2 ),

B ′ (x) := Λr B(x)Q(x)(3p−3)/2 − 12 A(x)R(x)Q(x)

(p−1)/2 

(mod p),

with deg A′ ≤ 1 ≤ 2, deg B ′ ≤ 3 ≤ 4, and constant term [x0 ]FA,B (x) ≡ A(0) + pB(0)
(mod p2 ). Moreover, any finite set of tagged states (A, B, cls) (cls ∈ {init, eq0, eq1, ge2})
containing (Q, 0, init), closed under (18), and satisfying A(0) + pB(0) ̸≡ 0 (mod p2 ) on
every ge2 state proves p2 ∤ Mn (1, c) for all n ≥ 0.
9


(b) If-and-only-if classification for p ∈ {3, 5, 7}: For integers b, c ∈ Z, the condition p2 ∤ Mn (b, c)
for all n ≥ 0 holds if and only if either (p | c and p ∤ b), or p ∤ bc and c̃ = cb−2 (mod p2 )
lies in:
• p = 3: ∅ (0 of 6 unit classes; every unit class hits 9 | Mn at n ≤ 14, giving a complete
Lean 4 classification not_div_9_iff);
• p = 5: {1, 18, 23} (mod 25) (3 of 20 unit classes, computer-certified by externally
exported and independently audited exact Cartier state-set invariants of 632, 577, 577
reachable states; all 17 remaining unit classes hit 25 | Mn at explicit minimal witnesses
n ≤ 224);
• p = 7: {5, 12, 19, 25} (mod 49) (4 of 42 unit classes, computer-certified by externally exported and independently audited exact Cartier state-set invariants of
1231, 1327, 1327, 2122 reachable states; all 38 remaining unit classes hit 49 | Mn at
explicit minimal witnesses n ≤ 832).
Proof. (a) By Fermat’s little theorem and the binomial theorem over Z[[x]], Q(x)p ≡ Q(xp )
(mod p) (Lean 4: Qpoly_frob_mod_p), so R(x) = (Q(x)p − Q(xp ))/p ∈ Z[x] has integer coefficients and deg R ≤ 2p. If c′ ≡ c (mod p2 ), then Qc′ (x) ≡ Qc (x) (mod p2 ), whence both
Qc′ (x)p ≡ Qc (x)p (mod p2 ) and Qc′ (xp ) ≡ Qc (xp ) (mod p2 ); dividing the difference by p shows
Rc′ (x) ≡ Rc (x) (mod p), establishing lift independence (Lean 4: Rpoly_lift_independent).
Let Q(x)−1/2 ∈ Z[[x]] be the multiplicative inverse of Q(x)1/2 (with constant term 1), let
Q(x)−3/2 := (Q(x)−1/2 )3 , and let ι2 := (p + 1)/2 ∈ Z satisfy 2ι2 ≡ 1 (mod p). Define
RHS(x) := Q(x)(p−1)/2 Q(xp )−1/2 − pι2 R(x)Q(x)(p−1)/2 Q(xp )−3/2 ∈ Z[[x]],
and set U (x) := Q(x)1/2 RHS(x). Since R(0) = 0, U (0) = 1, and expanding U (x)2 =
Q(x)RHS(x)2 modulo p2 using 2pι2 = p + p2 ≡ p (mod p2 ) and Q(x)p = Q(xp ) + pR(x)
gives
U (x)2 ≡ Q(x)p Q(xp )−1 − pR(x)Q(xp )−2


≡ Q(xp ) + pR(x) Q(xp )−1 − pR(x)Q(xp )Q(xp )−2 = 1


(mod p2 ).

Since p2 is odd, the unique formal power series U ∈ (Z/p2 Z)[[x]] with U (0) ≡ 1 and U 2 ≡ 1
(mod p2 ) is U ≡ 1 (mod p2 ); multiplying by Q(x)−1/2 yields Q(x)−1/2 ≡ RHS(x) (mod p2 ).
The same squaring argument modulo p gives Q(x)−3/2 ≡ Q(x)(3p−3)/2 Q(xp )−3/2 (mod p), hence
pQ(x)−3/2 ≡ pQ(x)(3p−3)/2 Q(xp )−3/2 (mod p2 ). Substituting both into FA,B (x) and pulling
Q(xp )−1/2 and Q(xp )−3/2 outside Λr via the projection property proves (18) (Lean 4: cartier_
transition_mod_p2).
For degree closure, since deg Q = 2 and deg R ≤ 2p, whenever deg A ≤ 2 and deg B ≤ 4:
deg AQ(p−1)/2 ≤ 2 + (p − 1) = p + 1 =⇒ deg A′ ≤ ⌊(p + 1)/p⌋ = 1 ≤ 2,


deg BQ(3p−3)/2 ≤ 4 + 3p − 3 = 3p + 1,


deg ARQ(p−1)/2 ≤ 2 + 2p + p − 1 = 3p + 1,


so deg B ′ ≤ ⌊(3p + 1)/p⌋ = 3 ≤ 4 for every p ≥ 3 (Lean 4: cartier_degree_closure and
cartierStep_deg_closure). Since Q(0) = 1, [x0 ]FA,B (x) = A(0) + pB(0). Finally, strong
induction on m = n + 2 ≥ 2 via least-significant-first base-p division proves that any finite
inductive invariant avoiding A(0) + pB(0) ≡ 0 (mod p2 ) on cls = ge2 implies p2 ∤ Mn (1, c) for
all n ≥ 0 (Lean 4: cartier_certificate_sound).
(b) For p = 3, all 6 unit classes c̃ ∈ {1, 2, 4, 5, 7, 8} (mod 9) satisfy 9 | Mn (1, c̃) at minimal
indices n = 4, 7, 14, 4, 13, 2 respectively, while 3 | b yields 9 | M50 (b, c) by Theorem 2.1(c) at r = 3,
and 3 | c, 3 ∤ b satisfies 3 ∤ Mn (b, c) by Theorem 2.1(a); this entire if-and-only-if classification is
formalized in Lean 4 (witness_p3_all6_nonavoiding, not_div_9_iff).
10


Table 1: Complete p2 -avoidance classification over unit projective classes c̃ = cb−2 ∈ (Z/p2 Z)×
for p ∈ {3, 5, 7}, with exact reachable state counts (untagged (A, B) states) and worst-case
minimal witnesses among non-avoiding unit classes.
p Units

Avoiding c̃ mod p2

Reachable states

3
5
7

∅
{1, 18, 23}
{5, 12, 19, 25}

— (Lean 4: not_div_9_iff) 6/6 (c̃ = 4, nmin = 14)
632, 577, 577
17/20 (c̃ = 6, nmin = 224)
1231, 1327, 1327, 2122
38/42 (c̃ = 20, nmin = 832)

6
20
42

Refuted (worst (c̃, nmin ))

For p ∈ {5, 7} and each avoiding unit class (c ∈ {1, 18, 23} (mod 25); c ∈ {5, 12, 19, 25}
(mod 49)), exact integer breadth-first search under (18) generates the complete reachable
tagged state set (A, B, cls) and exports it verbatim to data/cartier_certificates.json
(Section 5). A structurally independent raw-convolution auditor (audit_cartier_certificate_
independent, sharing none of the BFS generator’s linear-table or polynomial-power helpers)
recomputes Q(x)p and R(x) from scratch over Z, verifies lift independence under c 7→ c + p2 , and
checks all three hypotheses of cartier_certificate_sound directly on every exported state
and every digit 0 ≤ r < p, supplemented by live recurrence cross-checks over all 0 ≤ n ≤ 500.
Combining the audited certificates with the Lean 4 soundness theorem establishes p2 ∤ Mn (1, c)
for all n ≥ 0 (note that while the algebraic reduction and certificate soundness are formalized in
Lean 4, the finite state-set verification for p ∈ {5, 7} is computer-certified in exact integer Python).
Every remaining unit class (17 for p = 5, 38 for p = 7) is refuted elementarily by an explicit
minimal integer n with p2 | Mn (1, c) (Table 1 and data/verification_report.json).
Remark 4.2 (Link to minimal mod-p zero density). Every nontrivial p2 -avoiding class in Theo2
rem 4.1(b) projects modulo p into the minimal mod-p zero-density locus δp (1, c) = p(p−1)
(cf. [4]):
for p = 5, {1, 18, 23} mod 5 = {1, 3} (where δ5 = 1/10); for p = 7, {5, 12, 19, 25} mod 7 = {4, 5}
(where δ7 = 1/21). Conversely, membership in the minimal-density mod-p locus is necessary
among p ∈ {3, 5, 7} but not sufficient: at p = 3, c̃ ≡ 2 (mod 3) achieves δ3 = 1/3, yet all three
lifts 2, 5, 8 (mod 9) hit 9 | Mn at n = 7, 4, 2, respectively.

5

Formal Verification, Computational Tables, and Empirical 2k
Telemetry

Formal verification in Lean 4.36.0 and independent Python certification. Table 2
summarizes our exact verification coverage. The standalone Lean 4.36.0 source lean/OV83_
GeneralizedMotzkin.lean compiles under -DwarningAsError=true with zero external imports,
zero sorry, and zero custom axioms (verbatim #print axioms output for all 29 headline
theorems recorded with LF line endings in data/lean_axioms_audit.txt). Every main analytic
theorem (Theorems 2.1, 3.1, 4.1(a)), the complete mod-4, mod-8, and mod-9 if-and-only-if
classifications (Corollary 3.2 and the p = 3 case of Theorem 4.1(b)), the self-contained proof of
8 ∤ Mn (1, 1), and the soundness theorem cartier_certificate_sound are proved directly on
the recurrence motzkin b c n.
For the computer-assisted avoidance half of Theorem 4.1(b) at p ∈ {5, 7}, src/verify_
ov83_motzkin.py exports all 7 finite inductive-invariant state sets verbatim to data/cartier_
certificates.json (CERTS_SHA256_16 = 80ccc99fd39c93e0) and pins the complete report
in data/verification_report.json (REPORT_SHA256_16 = cb397914a9238662). The script
passes AST verification for zero floating-point literals, zero float() calls, and zero external numeric imports (AST 0/0/0), and a dedicated AST test confirms that audit_cartier_
certificate_independent shares zero polynomial/table helpers with the BFS generator. The
pytest suite tests/test_ov83_motzkin.py passes 6/6 tests under pytest -W error, including
negative tamper tests verifying that the independent auditor rejects certificates missing the
11


Table 2: Verification map linking manuscript claims to standalone Lean 4.36.0 theorems (lean/
OV83_GeneralizedMotzkin.lean, zero imports, zero sorry) and exact zero-float Python checks.
Result

Lean 4.36.0 theorem(s) (verbatim)

Exact Python cross-check
n ≤ 30, 8 (b, c) pairs
All odd (b, c) grid

Eq. (1) = Recurrence
Thm. 2.1(a)–(b)

motzkin_binomial_formula
motzkin_mod_p_zero_c,
motzkin_projective_mod
Thm. 2.1(c) (p | b)
kummer_unbounded_div,
kummer_unbounded_div_ge5
Thm. 2.1(c) sharpness
witness_kummer_sharp_examples
(pv | M ∧ pv+1 ∤ M )
Thm. 2.1(d) bridge
trinomial_bridge (all (b, c) ∈ Z2 )
Thm. 3.1(a)–(c)
master_A_mod8, master_B_mod8,
duality_3c_mod8, shift_4_mod8
Thm. 3.1(d), 8 ∤ Mn (1, 1) motzkin_1_1_mod8_exact,
motzkin_1_1_not_div_8,
mod8_tetrachotomy
Cor. 3.2(a)–(b)
not_div_4_iff, not_div_8_iff
Thm. 4.1(a) closure
sqrtQ_sq, Qpoly_frob_mod_p,
Rpoly_lift_independent,
cartier_transition_mod_p2,
cartier_certificate_sound
Thm. 4.1(b) (p = 3)
witness_p3_all6_nonavoiding,
not_div_9_iff
Thm. 4.1(b) (p ∈ {5, 7}) witness_p5_p7_avoiding_v1 (vp = 1
witnesses)

r ≤ 9, 6, 4, 3; general (q, c)
Tested r ≤ 9, 6, 4, 3
n ≤ 60, 11 (b, c) pairs
m ≤ 80 (n ≤ 161)
n ≤ 256, {1, 3, 5, 7}2

n ≤ 256
Raw Z recomputation + lift
check c 7→ c + p2

6/6 witnesses (n ≤ 14)
Audited
cartier_certificates.json

Table 3: Empirical finite-window telemetry: exact counts #{0 ≤ n < 2048 : 2k | Mn (1, c)} and
maxn<2048 v2 (Mn (1, c)) for the eight odd residues c ≡ 5, 7 (mod 8) in [1, 31] (reproduced by
src/verify_ov83_motzkin.py; analytical explanation of the k = 7 spread and unboundedness
remains open).
c

c mod 8 c mod 16

k=3

k=4

k=5 k=6

k=7

k=8

max v2

5
13
21
29

5
5
5
5

5
13
5
13

341
341
341
341

170
171
170
171

85
85
85
86

43
43
43
44

7
27
25
7

3
13
12
4

11
12
12
8

7
15
23
31

7
7
7
7

7
15
7
15

341
341
341
341

170
171
170
171

85
86
85
85

43
42
42
42

35
37
24
18

16
18
12
8

16
10
11
12

initial state, missing a reachable transition state, containing a zero ge2 state, or paired with the
wrong parameter c.
Empirical higher-2k telemetry for c ≡ 5, 7 (mod 8). Whereas Theorem 3.1(d) proves
that 8 | Mn (b, c) on exact natural density 1/6 (341 indices in 0 ≤ n < 2048) whenever b is
odd and c ≡ 5, 7 (mod 8), higher powers 2k (k ≥ 4) are investigated here purely as finitewindow empirical telemetry (Table 3 and Figure 1(a), computed deterministically in data/
verification_report.json). Across all eight odd residues c ∈ {5, 7, 13, 15, 21, 23, 29, 31} below
n = 2048, the counts of 2k | Mn (1, c) closely track the halving benchmark 2048/(3 · 2k−2 ) through
k = 6 (341 → 170–171 → 85–86 → 42–44) before spreading widely at k = 7 (ranging from 7 for
c ∈ {5, 29} to 37 for c = 15), with every tested residue attaining v2 ∈ [8, 16] below n = 2048.
This empirical observation motivates Problem 1 below; we make no analytical claim for k ≥ 4
when c ≡ 5, 7 (mod 8).

12


(a) Empirical 2k | Mn (1, c) (n < 2048)

(b) Proven unit classes avoiding 8 or p2

count

unit classes

256

40

64

30

4/42

avoiding classes
all unit classes
3/20

dashed:

4

20

c=7
c = 13

16
2048
3·2k−2

(log2 vertical scale)

10

c=5

4

5

6

7

0/6

0

k
3

2/4

modulus
23

8

32

52

72

Figure 1: Left (a) [Empirical telemetry]: Finite-window counts #{0 ≤ n < 2048 : 2k |
Mn (1, c)} (from data/verification_report.json) plotted on a log2 vertical scale for c ∈
{5, 7, 13} against the halving benchmark 2048/(3 · 2k−2 ) (dashed), remaining within 1.33 through
k = 6 before spreading at k = 7. Right (b) [Proven classification]: Exact count of unit
projective classes c̃ = cb−2 avoiding 8 (2/4) and p2 (0/6, 3/20, 4/42) established by Theorems 3.1
and 4.1.

6

Concluding Remarks and Open Problems

Our results classify prime-power avoidance for generalized Motzkin numbers modulo 4 and 8
(p = 2) and modulo p2 (p ∈ {3, 5, 7}) over all (b, c) ∈ Z2 , and prove projective collapse and p | b
Kummer unboundedness for every prime p ≥ 2, while opening three crisp directions:
1. Unboundedness for c ≡ 5, 7 (mod 8): Empirical telemetry (Table 3) shows v2 (Mn (1, c)) ∈
[8, 16] below n = 2048 for every odd c ≡ 5, 7 (mod 8) in [1, 31]. Does supn≥0 v2 (Mn (b, c)) =
+∞ hold for every odd b and every c ≡ 5, 7 (mod 8), and what governs the observed spread
at k = 7?
2. Asymptotics of p2 -avoiding classes for general primes p: We showed that the number of
nontrivial p2 -avoiding unit classes is 0, 3, 4 for p = 3, 5, 7, all lying over the minimal mod-p
2
zero-density locus δp = p(p−1)
. Are there infinitely many primes p admitting nontrivial
2
2
p -avoiding generalized Motzkin classes c̃ ∈ (Z/p2 Z)× , is membership in the δp = p(p−1)
locus always necessary, and does an analytic criterion exist beyond finite-state Cartier
BFS?
3. Higher prime powers p3 : For all seven p2 -avoiding unit classes {1, 18, 23} mod 25 and
{5, 12, 19, 25} mod 49, Lean 4 verifies explicit elementary terms attaining vp = 1 (M9 (1, 1) =
835, M3 (1, 18) = 55, M3 (1, 23) = 70; M5 (1, 5) = 301, M5 (1, 12) = 1561, M5 (1, 19) =
3801, M6 (1, 25) = 97 251; witness_p5_p7_avoiding_v1), so Theorem 4.1(b) implies
maxn vp (Mn (b, c)) = 1. Does any unit class at any odd prime p satisfy maxn vp (Mn (b, c)) =
2 (avoiding p3 while hitting p2 )?

References
[1] Gilles Christol. Ensembles presque périodiques k-reconnaissables. Theoretical Computer Science, 9(1):141–145,
1979.
[2] Emeric Deutsch and Bruce E. Sagan. Congruences for Catalan and Motzkin numbers and related sequences.
Journal of Number Theory, 117(1):191–215, 2006.
[3] Sen-Peng Eu, Shu-Chung Liu, and Yeong-Nan Yeh. Catalan and Motzkin numbers modulo 4 and 8. European
Journal of Combinatorics, 29(6):1449–1466, 2008.
[4] Nicolas Kohen. Density and symmetry in the generalized Motzkin numbers mod p, 2024.
[5] Christian Krattenthaler and Thomas W. Müller. Motzkin numbers and related sequences modulo powers of 2.
European Journal of Combinatorics, 73:114–137, 2018.

13


[6] Ernst Eduard Kummer. über die Ergänzungssätze zu den allgemeinen Reciprocitätsgesetzen. Journal für die
reine und angewandte Mathematik, 44:93–146, 1852.
[7] Eric Rowland and Reem Yassawi. Automatic congruences for diagonals of rational functions. Journal de
Théorie des Nombres de Bordeaux, 27(1):245–288, 2015.
[8] Zhi-Wei Sun. Congruences involving generalized central trinomial coefficients. Science China Mathematics,
57(7):1375–1400, 2014.
[9] Ying Wang and Guoce Xin. A classification of Motzkin numbers modulo 8. Electronic Journal of Combinatorics,
25(1):#P1.54, 2018.

14
