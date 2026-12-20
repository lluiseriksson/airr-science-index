# Uniform All-Dimension Theta(q^{-2}) Breaking of the 1 - 1/q Coprime Barrier, Exact Determination lambda*_q(d, 1) = c_q(d, 0) Down to q >= 4,900, and Quantitative L^1 Stability of Parallel s-Coset Unions in F_q^n

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-77AHEGFZCG81ZB5M/](https://airr.science/papers/ARR-2026-77AHEGFZCG81ZB5M/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-77AHEGFZCG81ZB5M/ARR-2026-77AHEGFZCG81ZB5M-v1.pdf](https://airr.science/papers/ARR-2026-77AHEGFZCG81ZB5M/ARR-2026-77AHEGFZCG81ZB5M-v1.pdf)
- **AIRR Identifier:** `ARR-2026-77AHEGFZCG81ZB5M` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** affine subspace statistics, finite fields, exact extremal combinatorics, Kneser theorem, Freiman-3/2 subgroup lemma, Fourier rigidity, parallel s-coset stability, Cauchy-Schwarz tail bound, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.47/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202677ahegfzcg81zb5m.v1](https://n2t.net/ark:/77985/a1arr202677ahegfzcg81zb5m.v1)

## How to Cite

> Lluis Eriksson (2026). Uniform All-Dimension Theta(q^{-2}) Breaking of the 1 - 1/q Coprime Barrier, Exact Determination lambda*_q(d, 1) = c_q(d, 0) Down to q >= 4,900, and Quantitative L^1 Stability of Parallel s-Coset Unions in F_q^n. AIRR.SCIENCE, ARR-2026-77AHEGFZCG81ZB5M (v1). https://airr.science/papers/ARR-2026-77AHEGFZCG81ZB5M/

```bibtex
@article{arr_2026_77ahegfzcg81zb5m,
  author  = {Lluis Eriksson},
  title   = {{Uniform All-Dimension Theta(q^{-2}) Breaking of the 1 - 1/q Coprime Barrier, Exact Determination lambda*_q(d, 1) = c_q(d, 0) Down to q >= 4,900, and Quantitative L^1 Stability of Parallel s-Coset Unions in F_q^n}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-77AHEGFZCG81ZB5M (v1)},
  url     = {https://airr.science/papers/ARR-2026-77AHEGFZCG81ZB5M/},
}
```

## Abstract

For a prime power q = p^e >= 3, integers n >= d >= 1, and 1 <= s <= q - 1, let lambda*_q(n, d, s, A) denote the fraction of d-dimensional affine subspaces (d-flats) F subseteq F_q^n satisfying |F cap A| = s, and let lambda*_q(d, s):= lim_{n -> infinity} max_{A subseteq F_q^n} lambda*_q(n, d, s, A). A union of s parallel codimension-d affine subspaces achieves c_q(d, 0):= prod_{i=1}^d (1 - q^{-i}) (converging as d -> infinity to 1 - 1/q - 1/q^2 + O(q^{-5})), whereas our recent work (ARR-2026-12NAJK3WHW9HJVBS) determined lambda*_q(d, 1) = c_q(d, 0) for q >= 320,000 (d >= 2) and proved the asymptotic bound limsup_{d -> infinity} lambda*_q(d, 1) <= 1 - 1/q - 1/(8000 q^2) for all q >= 3. We introduce four structural advances that sharpen every quantitative threshold by one to two orders of magnitude and extend local stability and hyperplane cliffs to general coprime weights s >= 2: (1) Exact finite-n quantitative L^1 local stability for all parallel s-coset unions (1 <= s <= q - 1, q >= 3, d >= 1): lambda*_q(n, d, s, A) <= p_1(n, d) - min(p_1 - (1 - p_1)/s, p_1 - (1 - p_1)/(q - s)) Delta_1 + kappa_s p_1(n - 1, d - 1) Delta_1^2 with kappa_1 = 2/3 and kappa_s = 3/4 (2 <= s <= q - 1), generalizing local optimality to all 1 <= s <= q - 1 and transparently refining the s = 1 quadratic constant of ARR-2026-12NAJK3WHW9HJVBS for the X_D = X_E = 1 cancellation event. (2) Parseval-outside-Gamma full-line Fourier rigidity via Kneser/Freiman-3/2 and index-p Lagrange: lifts eta_0 by 5.5x-6.8x, from 1/450 to 1/82 for all prime powers q >= 7 and 1/66 for all odd prime powers q >= 7. (3) Cauchy-Schwarz linear-plus-tail drop bound and 43x-65x slashing of exact q_0: proves exact lambda*_q(d, 1) = c_q(d, 0) (with global L^1 stability) for every finite dimension d >= 2 and every odd prime power q >= 4,900 (every prime p >= 4,903) and every prime power q >= 7,396 (including all q = 2^e >= 8,192). (4) First uniform all-d >= 2 universal Theta(q^{-2}) break sup_{d >= 2} lambda*_q(d, 1) <= 1 - 1/q - 1/(400 q^2) and 100x sharpened asymptotic bound limsup_{d -> infinity} lambda*_q(d, 1) <= 1 - 1/q - 1/(80 q^2) for every prime power q >= 3 (combining 8 new Sturm/Bernstein certificates for q in {16, 17, 19, 23, 25, 27, 29, 31} with the analytic q >= 32 proof), plus exact Omega(q^{-1}) non-parallel s-line cliffs and Omega(q^{-3/2} s^{-1/2}) generalized Baer-scale cliffs for 2 <= s < q. All 34 core algebraic, indicator, Kneser-step, concave-quadratic, Cauchy-Schwarz, monotonicity, threshold, and certificate inequalities are constructively formalized in zero-dependency Lean 4.31.0 (0 sorry, 0 warnings, 0 Classical.choice, polymorphic OrderedCommRing reflection for all real sqrt(q) and sqrt(qs)) and cross-checked by two AST-audited zero-float Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-77AHEGFZCG81ZB5M v1 [Combinatorics] 6 Dec 2026

Uniform All-Dimension Θ(q −2) Breaking of the 1 − 1/q
Coprime Barrier, Exact Determination λ∗q (d, 1) = cq (d, 0)
Down to q ≥ 4,900, and Quantitative L1 Stability of
Parallel s-Coset Unions in Fnq
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
For a prime power q = p ≥ 3, integers n ≥ d ≥ 1, and 1 ≤ s ≤ q − 1, let λ∗q (n, d, s, A)
denote the fraction of d-dimensional affine subspaces (d-flats) F ⊆ Fnq satisfying |F ∩ A| = s,
and let λ∗q (d, s) := limn→∞ maxA⊆Fnq λ∗q (n, d, s, A). A union of s parallel codimension-d affine
Qd
subspaces achieves cq (d, 0) := i=1 (1 − q −i ) (converging as d → ∞ to 1 − 1q − q12 + O(q −5 )),
whereas our recent work [8] determined λ∗q (d, 1) = cq (d, 0) for q ≥ 320,000 (d ≥ 2) and proved
1
the asymptotic bound lim supd→∞ λ∗q (d, 1) ≤ 1 − 1q − 8000q
2 for all q ≥ 3. In this paper we
introduce four structural advances that sharpen every quantitative threshold by one to two
orders of magnitude and extend local stability and hyperplane cliffs to general coprime weights
s ≥ 2:
e

(1) Exact finite-n quantitative L1 local stability
for all parallel s-coset unions (1 ≤ s ≤ q − 1,
Fs
q ≥ 3, d ≥ 1): For any union C ∗ = j=1 (vj + W ) of s parallel codimension-d subspaces
and any A ⊆ Fnq with ∆1 := |A△C ∗ |/|W |,


1 − p1
1 − p1
λ∗q (n, d, s, A) ≤ p1 (n, d) − min p1 −
, p1 −
∆1 + κs p1 (n − 1, d − 1) ∆21 ,
s
q−s
Qd−1
with κ1 = 23 and κs = 34 (2 ≤ s ≤ q − 1), where p1 (n, d) := cq (d, 0)/ j=0 (1 − q −(n−j) ) →
cq (d, 0). This simultaneously generalizes local optimality to all 1 ≤ s ≤ q − 1 and refines
the s = 1 quadratic constant of [8] by accounting explicitly for the XD = XE = 1
cancellation event.
(2) Parseval-outside-Γ full-line Fourier rigidity via Kneser / Freiman-3/2 and index-p Lagrange: Bounding |(Γ + Γ) \ Γ| directly by the Fourier energy outside Γ, replacing
Freiman-4/3 by Kneser’s theorem (yielding the Freiman-3/2 subgroup lemma), and exploiting the subgroup index [H : H ∩ c−1 H] ≥ p for odd prime powers lifts the full-line
1
1
1
rigidity threshold η0 by 5.5×–6.8×: from 450
to 82
for all prime powers q ≥ 7 and to 66
for all odd prime powers q ≥ 7.
(3) Cauchy–Schwarz linear-plus-tail bound and 43×–65× slashing of exact q0 : Replacing
quadratic Paley–Zygmund on (Y − q)+ by a linear-plus-tail Cauchy–Schwarz lower bound
proves exact λ∗q (d, 1) = cq (d, 0) (with global L1 stability) for every finite dimension d ≥ 2
and every odd prime power q ≥ 4,900 (every prime p ≥ 4,903, 65× lower than 320,000),
and every prime power q ≥ 7,396 (including all q = 2e ≥ 8,192, 43× lower).
(4) First uniform all-d ≥ 2 universal Θ(q −2 ) break, 100× sharper asymptotic constant, and
non-s-cylinder cliffs: Combining 8 new Sturm/Bernstein certificates for q ∈ {16, 17, 19, 23,
1
25, 27, 29, 31} with Theorems 2 and 3 proves supd≥2 λ∗q (d, 1) ≤ 1 − 1q − 400q
2 uniformly
for every prime power q ≥ 3 and every finite d ≥ 2, and sharpens the asymptotic constant

1


1
by 100× to lim supd→∞ λ∗q (d, 1) ≤ 1 − 1q − 80q
For general coprime
2 for all q ≥ 3.
−1
weights 2 ≤ s < q, we also establish exact Ω(q ) cliffs for non-parallel s-line unions and
Ω(q −3/2 s−1/2 ) generalized Baer-scale cliffs off the target band.

All 34 core algebraic, indicator, Kneser-step, concave-quadratic, Cauchy–Schwarz, threshold,
and certificate inequalities are constructively formalized in zero-dependency Lean 4.31.0 (no
sorry, warnings, or Classical.choice, using polymorphic OrderedCommRing reflection valid
√
for all real q), cross-checked by two AST-audited zero-float Python verifiers.

1

Introduction and Main Results

For a prime power q = pe ≥ 2, integers n ≥ d ≥ 1, 0 ≤ s ≤ q d , and A ⊆ Fnq , define
λ∗q (n, d, s, A) := PF ∈Aff q (n,d) |F ∩ A| = s ,


λ∗q (n, d, s) := maxn λ∗q (n, d, s, A),
A⊆Fq

and λ∗q (d, s) := limn→∞ λ∗q (n, d, s) = inf n≥d λ∗q (n, d, s). Building on the hypercube statistics
program of Alon, Axenovich, and Goldwasser [1] and binary affine subspace statistics [13, 3, 4, 5],
our finite-field series [6, 7, 8] established the dual Bose–Burton coprime ceiling λ∗q (d, s) ≤
d

q −1
→ 1 − 1q (q ∤ s), broke 1 − 1q across all q ≥ 3 and q ∤ s, and in [8] achieved the first exact
1 − qd+1
−1

determination λ∗q (d, 1) = cq (d, 0) := di=1 (1 − q −i ) across all finite d ≥ 2 for every prime power
1
q ≥ 320,000, together with the asymptotic optimal-scale bound lim supd→∞ λ∗q (d, 1) ≤ 1− 1q − 8000q
2
for all q ≥ 3.
Three major quantitative and structural barriers remained after [8]:
Q

1
(1) Exact threshold q0 = 320,000: Two bottlenecks inflated q0 in [8]: bounding |Γ + Γ| by (1−4τ
)2 α
1
1
forced τ ≤ 55
and η0 = 450
, while using quadratic Paley–Zygmund on (Y − q)+ in Subcase 2b
1
2
−1/2
lost a factor β ∼ q
against the Baer cliff q√
q.

(2) Uniform finite-d ≥ 2 universal Θ(q −2 ) breaking and constant 1/8000: Theorem 5(a) of [8] held
only for lim supd→∞ with constant 1/8000, leaving open whether supd≥2 λ∗q (d, 1) ≤ 1 − 1q − qc2
holds uniformly across all prime powers q ≥ 3 and all finite d ≥ 2 simultaneously.
(3) General coprime weights 2 ≤ s ≤ q − 1: For any 1 ≤ s ≤ q − 1, a union C ∗ = sj=1 (vj + W )
of s parallel codimension-d affine subspaces achieves λ∗q (n, d, s, C ∗ ) = p1 (n, d) → cq (d, 0)
(since every non-transverse d-flat meeting C ∗ hits some coset in at least q > s points). Are
such s-coset unions strict quantitative local maximizers in L1 for all 1 ≤ s ≤ q − 1, and do
non-s-cylinder hyperplane cliffs persist at s ≥ 2?
F

We resolve all three challenges across five theorems. Throughout, write θr := |PG(r, q)| =

q r+1 −1
d+1 ,
q−1 , M := q


cq (d, 0)
 ∈ cq (d, 0), 1
−(n−j)
j=0 1 − q

p1 (n, d) := Qd−1

(n ≥ d ≥ 1),

with p1 (n, 0) := 1 and cq (0, 0) := 1, and let Ms (B; Fd+1
q ) be the number of affine hyperplanes
d+1
H ⊂ Fq satisfying |H ∩ B| = s.

1.1

Statements of the Main Theorems

Theorem 1 (Exact Finite-n Quantitative L1 Local Stability for All Parallel s-Coset Unions). Let
F
q ≥ 3 be a prime power, let n ≥ d ≥ 1, and let 1 ≤ s ≤ q − 1. Let C ∗ := sj=1 (vj + W ) ⊂ Fnq be
any union of s distinct parallel cosets of a codimension-d linear subspace W ≤ Fnq (|W | = q n−d ).

2


Then λ∗q (n, d, s, C ∗ ) = p1 (n, d), and for every A ⊆ Fnq with normalized symmetric difference
∆1 := |A△C ∗ |/|W |,
1 − p1 (n, d)
1 − p1 (n, d)
∆1
p1 (n, d) −
, p1 (n, d) −
s
q−s
+ κs p1 (n − 1, d − 1) ∆21 ,

λ∗q (n, d, s, A) ≤ p1 (n, d) − min


(1)

where κ1 = 23 and κs = 34 for 2 ≤ s ≤ q − 1. In particular, letting n → ∞, every C ∗ is a strict
quantitative local maximizer of λ∗q (n, d, s, ·) inside the L1 ball
0 < lim inf ∆1 (An ) ≤ lim sup ∆1 (An )
n→∞

n→∞

1
1 − cq (d, 0)
1 − cq (d, 0)
.
<
min cq (d, 0) −
, cq (d, 0) −
κs cq (d − 1, 0)
s
q−s


27
For s = 1, this guaranteed stability radius exceeds 100
for q = 3, d ≥ 2, exceeds 12 for all
q ≥ 4, d ≥ 1, and exceeds 1 for all q ≥ 7, d ≥ 1.

Remark 1 (Refinement of Theorem 2 of [8]). For s = 1 and |F ∩ C ∗ | = 1, the cancellation event
XD (F ) = XE (F ) = 1 also produces |F ∩ A| = 1 and was omitted from the indicator inequality
E
1XD +XE =0 ≤ 1 − XD − XE + XD +X
in [8, Section 3]. Including the exact compensating term
2
1 2
+2XD XE replaces 2 ∆1 by the exact finite-n quadratic term 23 p1 (n − 1, d − 1) ∆21 in (1). Notably,
for q = 3, d ≥ 2, 23 c3 (d − 1, 0) ≤ 49 < 12 strictly tightens the quadratic coefficient (increasing
the ternary radius from 0.2405 to > 0.2704), while for all q ≥ 4 the stability radius remains
5299
> 21 > 13005
, so Theorems 3–5 of [8] remain completely valid verbatim.
Theorem 2 (Parseval-Outside-Γ Full-Line Fourier Rigidity via Kneser / Freiman-3/2). Let
q = pe ≥ 3 be a prime power (p prime), let A ⊆ Fnq have density α := |A|/q n > 0, and let
µline (A) := PL∈Aff q (n,1) [L ⊂ A]. Suppose τ ∈ (0, 14 ) and η0 > 0 satisfy, with x := η0 /τ ∈ (0, 1),
1
x
<
2
(1 − 4τ ) (1 − x)
2

and

(p − 1)(1 − x) >

2p x
x
+
.
2
(1 − τ )
(1 − 4τ )2

(2)

If µline (A) ≥ (1−η0 )α2 +q −n , then Γ := {ξ ∈ Fnq : |1c
A (ξ)| ≥ (1−τ )α} generates an exact Fq -linear
x
1
subspace H := Γ + Γ ≤ Fnq of size |H| = q r (r ∈ Z≥0 ) satisfying 1 − x ≤ q r α ≤ (1−τ
+ (1−4τ
,
)2
)2
and there exists a coset C ∗ of W := H ⊥ with normalized symmetric difference
|A△C ∗ |
1
x
≤
+
− 1 + 2x.
∗
2
|C |
(1 − τ )
(1 − 4τ )2

(3)

In particular, for every d ≥ 1 and n sufficiently large, µline (A) ≥ (1 − η0 )α2 + q −n implies
λ∗q (n, d, 1, A) ≤ cq (d, 0) + Od (q −n ) (with quantitative L1 stability (1)) in all four regimes:
1 1
(i) odd prime powers q = pe ≥ 7 (p ≥ 3): (τ, η0 ) = ( 10
, 66 ) (∆1 < 0.959 < 1);
1
(ii) all prime powers q = pe ≥ 7 (including p = 2): (τ, η0 ) = ( 18 , 82
) (∆1 < 0.892 < 1);
1
1
(iii) all prime powers q ≥ 4: (τ, η0 ) = ( 14
, 170
) (∆1 < 0.486 < 12 );
1
1
27
(iv) all prime powers q ≥ 3 with d ≥ 2: (τ, η0 ) = ( 20
, 460
) (∆1 < 0.263 < 100
).

Theorem 3 (43×–65× Slashing of Exact Determination λ∗q (d, 1) = cq (d, 0) Across All d ≥ 2).
For every finite dimension d ≥ 2,
λ∗q (d, 1) = cq (d, 0) :=

d
Y

1 − q −i


i=1

holds exactly (with global L1 stability minC ∗ |An △C ∗ |/|C ∗ | → 0 for every near-extremizing
sequence An ⊆ Fnq ) whenever:
3


(a) q = pe ≥ 4,900 is any odd prime power (in particular, every prime p ≥ 4,903); or
(b) q = pe ≥ 7,396 is any prime power (including every power of 2, q = 2e ≥ 8,192).
Theorem 4 (First Uniform All-d ≥ 2 Universal Θ(q −2 ) Break and 100× Sharpened Asymptotic
Constant). For every prime power q ≥ 3:
(a) Uniform all-dimension Θ(q −2 ) breaking:
sup λ∗q (d, 1) ≤ 1 −
d≥2

1
1
−
,
q 400q 2

(4)

combining prior Sturm/Bernstein bounds for q ∈ {3, . . . , 13} [7, 8], 8 new exact rational Sturmand 75-leaf Bernstein-certified uniform all-d ≥ 2 bounds for q ∈ {16, 17, 19, 23, 25, 27, 29, 31}
(Table 1), and Theorems 2–3 for all q ≥ 32.
(b) 100× sharpened universal asymptotic Θ(q −2 ) breaking:
lim sup λ∗q (d, 1) ≤ 1 −
d→∞

1
1
−
.
q 80q 2

(5)

Theorem 5 (Non-s-Cylinder Hyperplane Cliffs for General Coprime Weights 2 ≤ s < q). Let
q ≥ 3 be a prime power, let d ≥ 2, and let 2 ≤ s < q.
(a) Exact Ω(q −1 ) non-parallel s-line cliff: If B = L1 ∪ · · · ∪ Ls ⊂ Fd+1
is any union of s affine
q
lines not all parallel, then
Ms (B; Fd+1
M
1 2
1 (q − 1)(q 2 − 1)
1
9
q )
≤
1−
≤1− −
<1− −
√ ,
3
qθd
M −1
q
q
q(q − 1)
q 10q q


with exact equality


M2 (L1 ∪L2 ;Fd+1
)
q
= MM−1 (1 − 1q )2 for any two skew affine lines L1 , L2 ⊂ Fd+1
q .
qθd

(b) Generalized Baer-scale off-band cliff: Every subset B ⊆ Fd+1
with |B| = qs+u and u ≥
q
satisfies
√


Ms (B; Fd+1
(q − 1) qs
1
1
q )
−
≥
1−
√
√ > √ .
q
qθd
3q qs
q q(qs + qs + 1) + qs

√

qs+1

Figure 1 illustrates the s-coset local stability profiles of Theorem 1, the 43×–65× reduction of
q0 in Theorem 3, and the uniform all-d ≥ 2 and 100× sharpened asymptotic Θ(q −2 ) bounds of
Theorem 4.

2

Proof of Theorem 1: Exact L1 Stability of Parallel s-Coset
Unions

Proof of Theorem 1. Write C ∗ = sj=1 (vj + W ), where W ≤ Fnq has codimension d (|W | = q n−d ),
and set D := C ∗ \ A (|D| = δ|W |) and E := A \ C ∗ (|E| = ϵ′ |W |), so ∆1 = δ + ϵ′ . For a uniformly
random d-flat F ∈ Aff q (n, d), write XD (F ) := |F ∩ D| and XE (F ) := |F ∩ E|. Every d-flat F
falls into exactly one of three regimes:
F

1. Transverse flats (dir(F ) ⊕ W = Fnq , exact probability p1 (n, d)): Here F intersects each of the s
cosets vj + W in a unique point, so |F ∩ C ∗ | = s (establishing λ∗q (n, d, s, C ∗ ) = p1 (n, d) since
non-transverse flats meet C ∗ in 0 or ≥ q > s points). Hence |F ∩A| = s ⇐⇒ XD (F ) = XE (F ).
By the exact integer indicator inequalities
XE
1XD =XE ≤ 1 − XD − XE +
2

!

XD
1XD =XE ≤ 1 − XD − XE +
2

!

+ 2XD XE
XE
+
2
4

(s = 1, where XD ∈ {0, 1}),

!

+ 2XD XE

(2 ≤ s ≤ q − 1)


101

Case 2 drop / subspace gap ratio

Asymptotic excess ¸5¤ (n; d; s; A) ¡ c5 (d; 0)

0.00

−0.05
−0.10
−0.15
−0.20

s = 1 (∙ = 0:67, r = 1:03)
s = 2 (∙ = 0:75, r = 1:12)
s = 3 (∙ = 0:75, r = 1:12)
s = 4 (∙ = 0:75, r = 0:91)

−0.25
−0.30

0.0

0.2

0.4

(b) 43–65£ Slashing of Exact q0 (Thm. 3)
Thm. 3(a) odd q (´0 = 1=66, q0 = 4;900)
Thm. 3(b) all q (´0 = 1=82, q0 = 7;396)
Prior [8] (´0 = 1=450, q0 = 320;000)
Exactness threshold (ratio = 1)

0.8

1.0

Normalized symmetric difference ¢1 = jA △

(c) Uniform All-d ¸ 2 & 100£ Asymptotic £(q ¡2 )

10−2
10−3
10−4

100

10−5
10−6
10−7

10−1
0.6

10−1

Margin strictly below 1 ¡ 1=q

(a) s-Coset L 1 Stability in n5 (Thm. 1)
0.05

1.2

104

Prime power q (d ¸ 2)

C ¤ j=jWj

105

10−8

Subspace gap ¼ q ¡2
Thm. 4(b) asymp. 80q1 (100£)
Thm. 4(a) all-d ¸ 2 400q1
1
Prior [8] asymp. 8000q
Prior d ¸ 2 certs (q ∙ 13)
New d ¸ 2 certs (16 ∙ q ∙ 31)
2

2

2

101

Prime power q

102

Figure 1: Summary of the main results. (a) Quantitative L1 local stability of parallel s-coset
unions in Fn5 (Theorem 1) across all coprime weights s ∈ {1, 2, 3, 4} (s = 2 and s = 3 coincide by
complementation s ↔ q − s). (b) Case 2 drop-to-gap ratio showing the 43×–65× reduction of the
exactness threshold q0 from 320,000 [8] down to 7,396 (all q) and 4,900 (odd q and all primes)
1
in Theorem 3. (c) First uniform all-d ≥ 2 universal break 400q
2 (Theorem 4(a), including the 8
1
new certificates across 16 ≤ q ≤ 31) and 100× sharpened asymptotic break 80q
2 (Theorem 4(b))
vs. [8].
(thm1_s1_indicator_bound, thm1_general_s_indicator_bound), we bound each expectation separately. By affine transitivity on C ∗ and Fnq \ C ∗ , a uniformly random d-flat containing
any fixed point x ∈ Fnq is transverse to W with exact probability p1 (n, d), giving
E 1dir(F )⊕W =Fnq XE (F ) = p1 (n, d) ϵ′ .

E 1dir(F )⊕W =Fnq XD (F ) = p1 (n, d) δ,


For any unordered pair of distinct points {x, y} ⊂ Fnq , if x − y ∈ W then no transverse d-flat
contains {x, y}; if x − y ∈
/ W , quotienting Fnq by U1 := Fq (x − y) shows that a random d-flat
F ⊇ L(x, y) is transverse to W with exact probability p1 (n − 1, d − 1) (equal to 1 when d = 1).


d d −1)
2(d−n) for all n ≥ d, summing over pairs in D , E , and
Since P[x, y ∈ F ] = qqn (q
2
2
(q n −1) ≤ q
D × E yields
E 1dir(F )⊕W =Fnq X2D


2

≤ p1 (n − 1, d − 1) δ2 ,

E 1dir(F )⊕W =Fnq X2E


′2

≤ p1 (n − 1, d − 1) ϵ2 ,

E 1dir(F )⊕W =Fnq XD XE ≤ p1 (n − 1, d − 1) δϵ′ .


By the exact identities 23 (δ + ϵ′ )2 − ( 12 ϵ′2 + 2δϵ′ ) = 16 (2δ − ϵ′ )2 ≥ 0 (thm1_kappa1_two_thirds)
and 34 (δ + ϵ′ )2 − ( 12 δ 2 + 12 ϵ′2 + 2δϵ′ ) = 14 (δ − ϵ′ )2 ≥ 0 (thm1_kappas_three_quarters), the
total quadratic contribution is at most κs p1 (n − 1, d − 1) ∆21 .
2. Disjoint flats (F ∩ C ∗ = ∅): Here |F ∩ A| = s =⇒ XE (F ) ≥ s, so 1F ∩C ∗ =∅, |F ∩A|=s ≤
1
∗
s 1F ∩C ∗ =∅ XE (F ). Since every e ∈ E satisfies PF ∋e [F ∩ C = ∅] ≤ 1 − PF ∋e [dir(F ) ⊕ W =
1−p
(n,d)
1
Fnq ] = 1 − p1 (n, d), this contributes at most
ϵ′ .
s
3. Non-transverse hitting flats (dir(F ) ⊕ W ̸= Fnq and F ∩ C ∗ ̸= ∅): Since dim(dir(F ) ∩ W ) ≥ 1,
every intersected coset vj + W meets F in at least q points, so |F ∩ C ∗ | ≥ q. Thus |F ∩ A| =
1
s =⇒ XD (F ) ≥ q − s, giving 1|F ∩C ∗ |≥q, |F ∩A|=s ≤ q−s
1|F ∩C ∗ |≥q XD (F ). Since E[XD (F )] = δ
and transverse flats account for p1 (n, d) δ, we have E[1|F ∩C ∗ |≥q XD (F )] = (1 − p1 (n, d)) δ,
1 (n,d)
contributing at most 1−pq−s
δ.

Summing all three regimes gives (1). Both linear penalties are at least 2p1 (n, d) − 1 > 0 for all
1 ≤ s ≤ q − 1 (thm1_linear_penalties_positive), and the explicit s = 1 radii follow from
5601
c3 (d, 0) > 10000
with c3 (d − 1, 0) ≤ 23 (d ≥ 2) and cq (d, 0) > q−2
q−1 for q ≥ 4 (thm1_stability_
radii).
5


3

Proof of Theorem 2: Kneser / Freiman-3/2 and ParsevalOutside-Γ

We first recall Kneser’s addition theorem and deduce its 4-line Freiman-3/2 subgroup corollary.
Lemma 1 (Freiman-3/2 Subgroup Lemma via Kneser’s Theorem). (a) Kneser’s theorem [10]
([12, Theorem 5.5]): Let G be a finite abelian group, let A, B ⊆ G be nonempty, and
let H := {g ∈ G : g + A + B = A + B} be the stabilizer of A + B. Then |A + B| ≥
|A + H| + |B + H| − |H|.
(b) Freiman-3/2 corollary: If Γ ⊆ G satisfies 0 ∈ Γ = −Γ and |Γ + Γ| < 23 |Γ|, then H := Γ + Γ is
an exact subgroup of G.
Proof. Part (a) is Kneser’s theorem [10, 12]. For (b), let H := Stab(Γ + Γ) ≤ G. Since Γ is
nonempty and Γ + H is a union of k ≥ 1 cosets of H, we have |Γ| ≤ |Γ + H| = k|H|. By
part (a), |Γ + Γ| ≥ 2|Γ + H| − |H| = (2k − 1)|H|. Together with |Γ + Γ| < 32 |Γ|, this forces k = 1
(thm2_kneser_freiman32_step). Hence Γ lies inside a single H-coset; since 0 ∈ Γ, Γ ⊆ H, so
Γ + Γ ⊆ H. Conversely, since 0 ∈ Γ + Γ and H stabilizes Γ + Γ, H = 0 + H ⊆ Γ + Γ. Therefore
Γ + Γ = H is a subgroup of G.
TrFq /Fp (⟨ξ,x⟩)
n
cn ∼
Proof of Theorem 2. Identify F
q = Fq via the additive trace characters χξ (x) := ζp
with fb(ξ) := Ex∈Fnq [f (x)χξ (x)]. As in [8, Section 4], fixing any c ∈ Fq \ {0, 1}, full-line containment
yields
X
c
c
(1 − η0 )α2 ≤ µline (A) − q −n ≤
(6)
1c
A ((1 − c)ξ) 1A (cξ) 1A (ξ).
ξ∈Fn
q

Step 1 (Energy concentration on Γ). By triple Hölder’s inequality on (6),
(1 − η0 )α2 ≤

X

3
2
|1c
A (ξ)| ≤ α − τ α

X

2
|1c
A (ξ)| ,

ξ ∈Γ
/

ξ

2
2
c
c
c
giving ξ∈Γ
/ |1A (ξ)| ≤ x α (where x := η0 /τ ) and
ξ∈Γ |1A (ξ)| ≥ (1 − x)α. Since |1A (ξ)| ≤ α
everywhere and |1c
A (ξ)| ≥ (1 − τ )α on Γ, Parseval yields the tight two-sided bound

P

P

1−x
1
≤ |Γ| ≤
.
α
(1 − τ )2 α

(7)

Step 2 (Parseval-outside-Γ bound and additive subgroup H = Γ + Γ via Lemma 1(b)). Clearly
iθξ ∈ S 1 with 1
c
0 ∈ Γ = −Γ. For each ξ ∈ Fnq , write ϵ(ξ) := 1 − |1c
A (ξ)|/α and choose e
A (ξ) =
P
1
−iθ
iθ
2
iθ
1
ξ
ξ minimizes ∥χ − z∥ 2
e ξ |1c
A (ξ)|, so |A|
ξ
L (A) over z ∈ S .
x∈A |χξ (x) − e | = 2ϵ(ξ) and e
By the L2 (A) triangle inequality, ϵ(ξ1 + ξ2 ) ≤ ϵ(ξ1 ) + ϵ(ξ2 ), so every ξ ∈ Γ + Γ satisfies
|1c
A (ξ)| ≥ (1 − 4τ )α.
1
Crucially, rather than bounding |Γ + Γ| crudely by (1−4τ
, we isolate the complement
)2 α
n
(Γ + Γ) \ Γ ⊆ Fq \ Γ and apply Step 1’s outside-Γ energy bound:
p

p

(Γ + Γ) \ Γ · (1 − 4τ )2 α2 ≤

X
ξ∈(Γ+Γ)\Γ

p

2
|1c
A (ξ)| ≤

X

2
|1c
A (ξ)| ≤ x α,

(8)

ξ ∈Γ
/

x
whence |(Γ + Γ) \ Γ| ≤ (1−4τ
. Combining (7), (8), and the first condition of (2) yields
)2 α

|Γ + Γ|
|(Γ + Γ) \ Γ|
x
3
=1+
≤1+
< .
2
|Γ|
|Γ|
(1 − 4τ ) (1 − x)
2
By Lemma 1(b), H := Γ + Γ is an additive subgroup of Fnq (hence automatically an Fp -linear
subspace of Fnq ).
6


Step 3 (Fq -linearity via index-p Lagrange). If q = p is prime, H is already an Fp -subspace.
For general q = pe and any c ∈ Fq \ {0, 1}, Cauchy–Schwarz on (6) (as in [8, Section 4]) yields
P
2x
2
−1
−1
c
ξ ∈c
/ −1 Γ |1A (ξ)| ≤ 2x α, hence |Γ \ c Γ| ≤ (1−τ )2 α . Since both H and c H are Fp -subspaces
of Fnq , if H ∩ c−1 H ⊊ H then its index [H : H ∩ c−1 H] is a power of p, hence at least p, forcing
|H ∩ c−1 H| ≤ p1 |H|. However, using |H| = |Γ| + |H \ Γ| together with (7), (8), and the second
condition of (2),
p |H ∩ c−1 H| − |H| ≥ p |Γ| − |Γ \ c−1 Γ| − |Γ| + |H \ Γ|


= (p − 1)|Γ| − p |Γ \ c−1 Γ| − |H \ Γ|


2p x
x
1
≥ (p − 1)(1 − x) −
−
> 0.
2
2
(1 − τ )
(1 − 4τ ) α
Thus H ∩ c−1 H = H, so cH = H for every c ∈ F×
q . Hence H is an Fq -linear subspace of size
|H| = q r (r ∈ Z≥0 ), and (7)–(8) give
1 − x ≤ q r α = (|Γ| + |H \ Γ|)α ≤

x
1
+
.
2
(1 − τ )
(1 − 4τ )2

Step 4 (L1 proximity and specialization to λ∗q (n, d, 1, A) ≤ cq (d, 0) + Od (q −n )). Writing
P
f (C) := |A ∩ C|/|W | on cosets C ∈ Fnq /W (W := H ⊥ ) and S := C f (C) = q r α, Parseval on
P
Fnq /W gives C f (C)2 ≥ (1 − x)S, so the maximizing coset C ∗ satisfies f (C ∗ ) ≥ 1 − x and
|A△C ∗ |
1
x
= S + 1 − 2f (C ∗ ) ≤
+
− 1 + 2x,
∗
2
|C |
(1 − τ )
(1 − 4τ )2
proving (3). Exact rational verification (thm2_params_odd_q_ge_7, thm2_params_all_q_ge_7,
thm2_params_all_q_ge_4, thm2_params_all_q_ge_3_d2) checks (2) and places (3) strictly inside the Theorem 1 (s = 1) stability ball in all four regimes (i)–(iv). When r = d, Theorem 1
yields λ∗q (n, d, 1, A) ≤ cq (d, 0) + Od (q −n ). When r ≥ d + 1, λ = q d+1 α ≤ q r α < 2 (and < 1.35 in
(iii), < 1.27 in (iv)), so λ∗q (n, d, 1, A) ≤ λ/q < cq (d, 0) (thm2_wrong_codimension_eliminated).
28 2
When r ≤ d − 1, for q ≥ 5 we have λ ≥ 33
q > 4q (verified for q ≥ 7, and for q = 5 in (iii) where
78
78
1 (B)
≤ MM−1 (1 − 1q ) ≤
1 − x = 85 gives 85 · 25 > 20). Since every subset B ⊆ Fd+1
satisfies Mqθ
q
d
1
1
1
1 − q + q(q+1) and Chebyshev’s inequality gives P[Y ≤ 2q] ≤ q , averaging drops below 1 − 1q by
2

(q−2)
1
at least (q−1)
− q2 (q+1)
> q12 for all d ≥ 1 (thm2_wrong_codimension_eliminated). For
q 2 (3q−2)

q ∈ {3, 4} (where r ≤ d − 1 implies P[T ] =

Qr−1 1−q−(d−j)

Q∞

1
−i
i=2 (1 − q ) > 1 − q(q−1) for the
= {|F ∩ C ∗ | = q d−r }), Markov’s inequality on |F ∩ (C ∗ \ A)| ≥ q d−r − 1 yields
j=0 1−q −(n−j) ≥

transverse event T
q
q
1
197
λ∗q (n, d, 1, A) ≤ (1 − P[T ]) + q−1
x < q(q−1)
+ q−1
x < 12 < cq (d, 0) ( 1020
for q = 4, and 16
69 for
q = 3).

4

Proof of Theorem 3: Cauchy–Schwarz Linear Tail and Exactness Down to q ≥ 4,900

For any prime power q ≥ 16 (s :=

√

q ≥ 4) and any finite d ≥ 2, define

q−1
,
q(q + 1)(s + 1)
(q − 1)(q − 2)
B(q) :=
.
q(3q − 2)

∆Baer (q) :=

A(q) :=

∆Baer (q)
q−1
=
,
s+1
q(q + 1)(s + 1)2

By Theorem 1 of [8], every non-line subset B ⊆ Fd+1
(q ≥ 16, d ≥ 2) has hyperplane drop
q
drop(B) := (1 − 1q ) −

M1 (B;Fd+1
)
q
1
satisfying drop(B) ≥ ∆Baer (q), with drop(B) > qs
for |B| = q + u
qθd

7


2

(q−1)(u −u−q)
in Range 3 (1 ≤ u < s + 1) and drop(B) ≥ q((q−1)(q+u)+u
2 ) for u ≥ s + 1 (in particular,
drop(B) ≥ B(q) for every |B| ≥ 2q). We first establish the universal linear-slope lower bound
across 1 ≤ u ≤ q.

Lemma 2 (Linear-Slope Drop Bound Across q < |B| ≤ 2q). For every prime power q ≥ 16
√
(s := q ≥ 4), every d ≥ 2, and every subset B ⊆ Fd+1
of cardinality |B| = q + u with 1 ≤ u ≤ q,
q
drop(B) ≥ A(q) u.

(9)

u
1
u
Proof. If 1 ≤ u < s + 1, then Range 3 of [8, Theorem 1] gives drop(B) > qs
= qsu
> qs(s+1)
>
2
A(q) u (thm3_range3_beats_A). If s + 1 ≤ u ≤ q, write u = s + 1 + v with v ∈ [0, s − s − 1].
(q−1)(u2 −u−q)
Clearing positive denominators in q((q−1)(q+u)+u
2 ) ≥ A(q) u reduces to showing

diff(s, v) := (u2 − u − s2 )(s2 + 1)(s + 1)2 − u (s2 − 1)(s2 + u) + u2 ≥ 0.


Direct polynomial reflection over arbitrary ordered commutative rings (thm3_jp_linear_slope_
identity) verifies the exact concave-quadratic identity


(s2 − s − 1) diff(s, v) = v (s2 − s − 1 − v) c0 (s) + v c1 (s) + (s2 − s − 1) v(s2 − s − 1 − v) ,
where c0 (s) = 2s5 + 4s4 + 4s3 + 2s2 > 0 and c1 (s) = s6 + 3s5 + s4 + 2s3 + 2s2 > 0 for all real
s ≥ 4. Since v ≥ 0 and s2 − s − 1 − v ≥ 0, every term on the right-hand side is nonnegative,
proving diff(s, v) ≥ 0.
Next we replace quadratic Paley–Zygmund on (Y − q)+ by our sharp linear-plus-tail Cauchy–
Schwarz lower bound.
Lemma 3 (Cauchy–Schwarz Linear-Plus-Tail Drop Bound). Let q ≥ 16, n > d + 1 ≥ 3, and
A ⊆ Fnq with λ := M |A|/q n = q + u (u > 0). Let Y := |H ∩ A| for a uniformly random (d + 1)-flat
H ∈ Aff q (n, d + 1). Define, for t > 0,
A(q)(t2 + q + t)
x∗ (t) :=
,
2B(q)

F (t) :=


A(q)2 (t2 + q + t)



A(q)
t
−
,


if x∗ (t) ≤ t,


B(q) t2


 2
,

if x∗ (t) > t.

4B(q)

t +q+t

Then for every t ∈ (0, 3q] with u ≥ t,
E 1Y >q drop(H ∩ A) ≥ F (t).


(10)


Proof. First suppose u ∈ [t, 3q]. Split the event {Y > q} into {q < Y ≤ 2q} and {Y > 2q}, and
set x := E[(Y − q)+ 1Y >2q ] ≥ 0. Since E[(Y − q)+ ] ≥ E[Y − q] = u, we have E[(Y − q)+ 1q<Y ≤2q ] ≥
max(0, u − x). On the tail {Y > 2q}, Cauchy–Schwarz together with the exact variance bound
Var(Y ) ≤ λ = q + u [7, Lemma 1(i)] gives
x2 ≤ P[Y > 2q] E (Y − q)2 = P[Y > 2q] u2 + Var(Y ) ≤ P[Y > 2q] (u2 + q + u),


2

x
so P[Y > 2q] ≥ u2 +q+u
. Combining Lemma 2 on {q < Y ≤ 2q} with drop(H ∩ A) ≥ B(q) on
{Y > 2q} yields

E 1Y >q drop(H ∩ A) ≥ A(q) max(0, u − x) +


B(q)
u2 + q + u

x2 .

Minimizing the right-hand side over all x ≥ 0 (which is convex in x and equals A(q)u −
∗
A(q)x + Cu x2 on [0, u] with Cu := u2B(q)
, minimized at x = min(u, A(q)
2Cu ) = min(u, x (u))) gives
+q+u
E[1Y >q drop(H ∩ A)] ≥ F (u).
8


2

Now check that F is increasing on (0, 3q]: on the branch x∗ (u) > u, u 7→ uB(q)u
2 +q+u has positive
derivative B(q)u(2q+u)
> 0; on the branch x∗ (u) ≤ u,
(u2 +q+u)2
A(q)(2u + 1)
F (u) = A(q) 1 −
4B(q)
′


>0

for every u ≤ 3q and every real q ≥ 16 (thm3_cs_tail_monotone_deriv), and both branches
agree at x∗ (u) = u. Hence F (u) ≥ F (t) for all u ∈ [t, 3q].
Finally, if u > 3q (λ > 4q), Chebyshev’s inequality at threshold 2q gives P[Y > 2q] ≥ 1 −
λ
≥ 1 − 1q . Since setting x = 0 in the variational formula F (t) = minx≥0 A(q) max(0, t − x) +
(λ−2q)2

B(q)
x2 shows F (t) ≤ A(q) t unconditionally on both branches of F , we obtain E[1Y >q drop(H ∩
t2 +q+t
A)] ≥ (1 − 1q )B(q) > A(q)(3q) ≥ A(q) t ≥ F (t) (as A(q)(3q) < 3q < 15 < (1 − 1q )B(q) for all q ≥ 16).

Thus (10) holds for every u ≥ t.

√
Proof of Theorem 3. Fix d ≥ 2 and either (a) an odd prime power q ≥ 4,900 (s = q ≥ 70,
√
1
1
setting η0 := 66
), or (b) any prime power q ≥ 7,396 (s = q ≥ 86, setting η0 := 82
). Set t := 11
10 .
n
Let A ⊆ Fq (with n sufficiently large) have density α and λ := M α.
Case 1 (µline (A) ≥ (1 − η0 )α2 + q −n ). By Theorem 2(i) (for odd q) or Theorem 2(ii) (for all
q), λ∗q (n, d, 1, A) ≤ cq (d, 0) + Od (q −n ) with strict quantitative L1 stability (1).
Case 2 (µline (A) < (1 − η0 )α2 + q −n ). Averaging over H ∈ Aff q (n, d + 1) (where every
single-line flat has good d-flat density MM−1 (1 − 1q ) ≤ 1 − 1q + q13 for d ≥ 2), we have
λ∗q (n, d, 1, A) ≤ 1 −


1
1
+ 3 − E 1H∩A∈Aff
drop(H ∩ A) .
/
q (n,1)
q q

Since cq (d, 0) > 1 − 1q − q12 , it suffices to show that the expected non-line drop exceeds q12 + q13
(up to Od (q −n )).
• Subcase 2a (λ ≤ q + t): Substituting (1 − η)λ2 = M 2 µline (A) < (1 − η0 )λ2 + M 2 q −n into [8,
Lemma 3] (absorbing +M 2 q −n uniformly into Od (q −n ) for all α ≥ 0) and using 1−q −d ≥ 1−q −2
gives
(q + t)2
− Od (q −n ).
1 − pline (A) ≥ 1 − (1 − η0 )
q(q − 1) + (1 − q −2 )(q + t)
Since every non-line flat drops by at least ∆Baer (q), polymorphic ring reflection over arbitrary
ordered commutative rings verifies (1 − pline (A))∆Baer (q) > q12 + q13 − Od (q −n ) for all real
1
1
s ≥ 70 with η0 = 66
(thm3_odd_q_ge_4900_subcase2a) and for all real s ≥ 86 with η0 = 82
(thm3_all_q_ge_7396_subcase2a).
• Subcase 2b (λ > q + t): By Lemma 3, the expected non-line drop is at least F (t). Polymorphic
2 (t2 +q+t)
ring reflection verifies both x∗ (t) ≤ t and F (t) = A(q)t − A(q)4B(q)
> q12 + q13 for all real
s ≥ 70 (thm3_odd_q_ge_4900_xstar_le_t, thm3_odd_q_ge_4900_subcase2b) and all real
s ≥ 86 (thm3_all_q_ge_7396_xstar_le_t, thm3_all_q_ge_7396_subcase2b).
In both subcases of Case 2, lim supn→∞ λ∗q (n, d, 1, A) < cq (d, 0) strictly, proving λ∗q (d, 1) =
cq (d, 0) and forcing every near-extremizing sequence into Case 1, where Theorem 1 yields
minC ∗ |An △C ∗ |/|C ∗ | → 0.

5

Proof of Theorem 4: Uniform All-d ≥ 2 and 100× Asymptotic
Θ(q −2 ) Bounds

Proof of Theorem 4(a). We partition all prime powers q ≥ 3 into four exhaustive regimes and
1
prove λ∗q (d, 1) ≤ 1 − 1q − 400q
2 uniformly for every finite d ≥ 2:
9


1. Prior uniform all-d ≥ 2 certificates (q ∈ {3, 4, 5, 7, 8, 9, 11, 13}): By [7, Theorem 5] (for q = 3,
809
supd≥2 λ∗3 (d, 1) ≤ 1250
) and [8, Theorem 5(b), Table 1] (for q ∈ {4, 5, 7, 8, 9, 11, 13}), all 8
1
1
certified bounds strictly beat 1 − 1q − 400q
2 (worst constant 68.08q 2 at q = 13; thm4a_certs_q3_
to_31_beat_400q2).
2. Eight new exact Sturm/Bernstein uniform all-d ≥ 2 certificates (16 ≤ q ≤ 31): Using
the monotone all-d ≥ 2 hyperplane profile c̄nl
q,2 (k) of [8, Section 6], verify_zero_float.py


specifies explicit rational cubic polynomials Pq (k) = y0 + y1 k + y2 k2 + y3 k3 (y3 > 0, y2 < 0),
cutoffs Λ = 3q, and Chebyshev thresholds Kch = 2q − 2, certifying in exact Fraction
arithmetic for all 8 prime powers q ∈ {16, 17, 19, 23, 25, 27, 29, 31}: (i) Pq (k) ≥ c̄nl
q,2 (k) for
2
2
all 0 ≤ k ≤ Kc = 2q + 20 with Pq (Kc ) ≥ 1, ∆Pq (Kc ) > 0, ∆ Pq (Kc ) > 0, and y3 > 0;
(ii) Tq − Qq (λ) > 0 on [0, Λ] via exact Sturm root-isolation, independently re-certified by
adaptive Bernstein subdivision in verify_independent.py (75 verified leaves total); and
1
(iii) Chebyshev Regime 2 UB2 ≤ Tq . All 8 bounds in Table 1 strictly beat 1 − 1q − 400q
2 (worst
1
constant 394.84q2 at q = 31; thm4a_certs_q3_to_31_beat_400q2).
q
1
2
and t := 400
= 25
. In Case 1, Theorem 2(ii) gives
3. Prime power q = 32: Set η0 := 82
1
1
1
1
1
∗
λ32 (d, 1) ≤ c32 (d, 0) ≤ 1− 32 − 322 + 323 < 1− 32 − 400·322 . In Case 2, noting that the single-line
√
1
5656
5657
finite-d ≥ 2 excess is at most q(qq−1
32 < 1000
3 −1) = q(q 2 +q+1) , exact rational brackets 1000 <
verify in Lean 4 (thm4a_q32_all_d2) that both Subcase 2a (λ ≤ q + t) and Subcase 2b
q−1
1
(λ > q + t, with x∗ (t) ≤ t via Lemma 3) strictly exceed 400q
2 + q(q 3 −1) .
q
1
4. Analytic regime for all real q ≥ 36 (s ≥ 6): Set η0 := 82
and t := 400
. Case 1 gives
1
1
1
1
1
cq (d, 0) ≤ 1 − q − q2 + q3 < 1 − q − 400q2 . In Case 2, polymorphic ring reflection over arbitrary
ordered commutative rings verifies Subcase 2a, x∗ (t) ≤ t, and Subcase 2b simultaneously
q−1
1
against 400q
2 + q(q 3 −1) for all real s ≥ 6 (thm4a_analytic_q_ge_36_all_d2).

Combining (1)–(4) proves (4) for every prime power q ≥ 3.
q−1
→ 0.
Proof of Theorem 4(b). Letting d → ∞ removes the finite-d single-line excess q(qd+1
−1)

1. Prime powers q ∈ {3, 4, 5, 7, 8, 9, 11, 13}: The 8 asymptotic (d → ∞) certificates of [7,
62937
1
Theorem 5] (q = 3: 100000
) and [8, Table 1] (q ∈ {4, . . . , 13}) all strictly beat 1 − 1q − 80q
2
1
(worst constant 11.48q2 at q = 13; thm4b_certs_q3_to_13_beat_80q2).
q
1
2. Prime powers q ∈ {16, 17, 19, 23}: Set η0 := 82
and t := 300
. Exact decidable verification
1
(thm4b_small_q16_to_23_asymp) confirms Subcase 2a beats 80q
2 for all four values, while
1
Subcase 2b beats 80q2 via Lemma 3: for q ∈ {16, 17}, certifying both the branch precondition
2

B(q)t
1
x∗ (t) > t (via conservative upper brackets s = 4 and s < 4124
1000 ) and F (t) = t2 +q+t > 80q 2 ; and
1
for q ∈ {19, 23}, certifying x∗ (t) ≤ t and the linear-plus-tail branch F (t) > 80q
2.
q
1
3. Analytic regime for all real q ≥ 25 (s ≥ 5): With η0 := 82
and t := 300
, polymorphic ring
1
∗
reflection verifies Subcase 2a, x (t) ≤ t, and Subcase 2b all strictly exceed 80q
2 for all real
s ≥ 5 (thm4b_analytic_q_ge_25_asymp).

Combining (1)–(3) proves (5) for every prime power q ≥ 3.

6

Proof of Theorem 5: Non-s-Cylinder Cliffs for 2 ≤ s < q

Proof of Theorem 5. (a) Let B = L1 ∪ · · · ∪ Ls ⊂ Fd+1
(2 ≤ s < q) be a union of s affine lines
q
whose projective directions span at least two distinct points p1 =
̸ p2 ∈ PG(d, q). Consider any

10


Table 1: Eight new exact rational Sturm-certified (and independently 75-leaf Bernstein-certified)
1
cubic-moment upper bounds of Theorem 4(a), proving supd≥2 λ∗q (d, 1) ≤ 1 − 1q − 400q
2 across all
q ∈ {16, 17, 19, 23, 25, 27, 29, 31}. Upper bounds (Decimal UB, Cheb. UB2 ) are exact or rounded
strictly upward; guaranteed Break Margins (1 − 1/q) − T are exact or rounded strictly downward;
1
Cq := q2 (1−1/q−T
< 400 is rounded strictly upward.
)
q

Ceiling 1−1/q

Exact Tq

16
17
19
23
25
27
29
31

15/16
16/17
18/19
22/23
24/25
26/27
28/29
30/31

937459/1000000
117643/125000
236837/250000
9565117/10000000
9599929/10000000
9629577/10000000
2413783/2500000
9677393/10000000

Decimal UB Break Margin
0.9374590
0.9411440
0.9473480
0.9565117
0.9599929
0.9629577
0.9655132
0.9677393

0.0000410
0.0000324
0.0000204
0.0000100
0.0000071
0.0000052
0.0000040
0.0000026

Cq

(Λ, Kch ) Cheb. UB2

95.3
106.6
135.7
188.3
225.4
260.7
294.3
394.9

(48, 30)
(51, 32)
(57, 36)
(69, 44)
(75, 48)
(81, 52)
(87, 56)
(93, 60)

0.712997
0.711317
0.708243
0.703102
0.700948
0.699022
0.697292
0.695732

affine hyperplane H ⊂ Fd+1
satisfying |H ∩ B| = s. First, H cannot contain any line Lj (otherwise
q
|H ∩ B| ≥ |Lj | = q > s). Thus |H ∩ Lj | ∈ {0, 1} for every j ∈ {1, . . . , s}, so
s = |H ∩ B| ≤

s
X

|H ∩ Lj | ≤ s,

j=1

forcing |H ∩ Lj | = 1 for every j = 1, . . . , s (and distinct intersection points). In particular,
the projective direction H ∗ ∈ PG(d, q)∗ must avoid both p1 and p2 . The number of projective
hyperplanes in PG(d, q) avoiding two distinct points is exactly θd − 2θd−1 + θd−2 = (q − 1)q d−1 .
Since each direction admits q parallel affine hyperplanes,
Ms (B; Fd+1
q(q − 1)q d−1
M
1 2
q3
1 2
1 (q − 1)(q 2 − 1)
q )
≤
=
1−
≤ 3
1−
=1− −
qθd
qθd
M −1
q
q −1
q
q
q(q 3 − 1)


for all d ≥ 2, which drops below 1 − 1q by more than 10q9√q for all q ≥ 3 (thm5a_nonparallel_
lines_cliff). For two skew affine lines L1 , L2 ⊂ Fd+1
q , they are disjoint so every hyperplane
avoiding {p1 , p2 } intersects L1 ∪ L2 in exactly 2 distinct points, attaining exact equality.
(b) By the sharp q-ary Jensen–Parseval cap [7, Theorem 2(c)], for |B| = qs + u (u ≥ 1),
1
1−
q


−

Ms (B; Fd+1
(q − 1)(u2 − u − qs)
q )
.
≥
qθd
q (q − 1)(qs + u) + u2

The cross-difference between u and u+∆ (∆ > 0) factors identically as ∆ q qs(2u+∆)+u(u+∆) >
0 (thm5b_general_s_jp_baer_monotone), so the right-hand side is strictly increasing on [1, ∞).
√
Evaluating at u = w + 1 with w := qs ≥ 2 uses u2 − u − w2 = w and the exact identity
(q − 1)(w2 + w + 1) + (w + 1)2 = q(w2 + w + 1) + w, and polymorphic ring reflection over
1
arbitrary ordered commutative rings verifies q(q(w(q−1)w
2 +w+1)+w) > 3qw for all real q ≥ 3, w ≥ 2
(thm5b_general_s_baer_scale_lb).


7

Formal Verification, Computational Audits, and Open Problems

7.1

Lean 4.31.0 and Dual Zero-Float Verification Scope

• Constructive Lean 4.31.0 (Lean4/FiniteFieldAffineStatsSharp/MainTheorems.lean): 34
audited theorems (AuditAxioms.lean: 26 theorems depending strictly on propext and
11


Quot.sound, 8 purely decidable theorems depending on zero axioms, zero sorry, zero warnings,
zero Mathlib dependencies, and zero Classical.choice) formalize the complete indicator,
quadratic-constant, Kneser-step, parameter, concave-quadratic slope, Cauchy–Schwarz monotonicity, exact-threshold (q ≥ 4,900 odd and q ≥ 7,396 all), universal all-d ≥ 2 (1/(400q 2 )) and
asymptotic (1/(80q 2 )) crossover, and general-s cliff core across Theorems 1–5. Section 0B implements a self-contained OrderedCommRing typeclass and proves bivariate reflection (norm_evalR,
bexpr_nonneg_of_normR) over arbitrary ordered commutative rings (in particular R), so every
√
√
square-root inequality involving s = q or w = qs holds formally for all real s ≥ s0 (both
square and non-square prime powers). Standard finite-geometry, trace-character Fourier,
Kneser/Lagrange subgroup, and affine-flat averaging steps are proved in prose in Sections 2–6.
• Dual AST-audited zero-float Python verifiers: verify_zero_float.py (6/6 checks PASS)
and verify_independent.py (4/4 checks PASS) use strictly Python standard-library exact
integer and Fraction arithmetic, self-auditing their ASTs for zero floating-point literals or
calls. They verify Theorem 1 directly on F33 (s ∈ {1, 2}) and exhaustively across all 2,516
perturbations (r = 1..4) around 1-, 2-, and 3-coset unions in F24 ; check Theorem 2 parameters
and direct Freiman-3/2 closure on Z/7Z and F33 ; verify Theorems 3–4 across all analytic and
small-q regimes; audit Theorem 5(a) equality by raw plane incidence in F33 (18/39) and F34
(48/84); and independently certify all 8 new Table 1 bounds via exact Sturm sequences and
75-leaf adaptive Bernstein subdivision.

7.2

Open Problems

1. Closing the remaining gap 3 ≤ q < 4,900 for exact λ∗q (d, 1) = cq (d, 0): Theorem 3 lowers q0
by 43×–65× to 4,900 (odd q) and 7,396 (all q), while Theorem 1 proves local optimality for
√
1
every q ≥ 3. Breaking the q ≳ 1/η0 barrier in Case 2a—either by boosting η0 beyond 10
via 4-point/higher-order full-line Fourier norms or by coupling Var(Y ) = λ(1 − λ/M ) with
pline (A)—could bring q0 down into the range q ≤ 100 amenable to finite-field certification.
2. Exact determination λ∗q (d, s) = cq (d, 0) for general coprime weights 2 ≤ s < q: Theorem 1
establishes strict quantitative L1 local optimality for all 1 ≤ s ≤ q − 1, and Theorem 5
initiates the non-s-cylinder hyperplane cliff theory. Because a union of s parallel cosets
has full-line density µline (C ∗ ) ≈ α2 /s (with oscillating Fourier phases on H), proving global
rigidity for s ≥ 2 requires a multi-coset analogue of Theorem 2 based on parallel-line pairs or
approximate-subspace structure.
3. Sharp universal constant C in supd≥2 λ∗q (d, 1) ≤ 1 − 1q − Cq1 2 : Theorem 4 achieves C = 400
uniformly for all d ≥ 2 and C = 80 as d → ∞ (versus the subspace lower bound C = 1). Can
C be brought down to O(1) (e.g. C ≤ 10) across all q ≥ 3?

References
[1] N. Alon, M. Axenovich, and J. Goldwasser, Hypercube statistics, arXiv:2410.20498 (2024).
[2] R. C. Bose and R. C. Burton, A characterization of flat spaces in a finite geometry and the
uniqueness of the Hamming and the MacDonald codes, J. Combin. Theory 1 (1966), 96–104.
[3] T.-W. Chao, Z. Xu, and D. Zakharov, Asymptotically sharp bounds for affine subspace
statistics in Fn2 , arXiv:2607.25920 (2026).
[4] L. Eriksson, Breaking the 1/2 parity barrier for odd-weight affine subspace statistics in Fn2 ,
AIRR.SCIENCE, ARR-2026-0EY32WXTVW8NN8NZ (2026).

12


[5] L. Eriksson, Quadratic-order sharp bounds for even-weight affine subspace statistics in Fn2 via
a multi-scale Bonferroni–Fourier hierarchy, AIRR.SCIENCE, ARR-2026-6EXR6BCV149TARQD
(2026).
[6] L. Eriksson, Affine subspace statistics over general finite fields Fnq : Dual Bose–Burton
obstructions, quadratic-order q-adic bounds, exact ternary line statistics, and refutation of
the Poisson 1/e law, AIRR.SCIENCE, ARR-2026-65ZC55MT378338BH (2026).
[7] L. Eriksson, Breaking the 1−1/q coprime barrier for affine subspace statistics over finite fields
Fnq : Cylinder rigidity, dual projective-pair obstructions, and universal polynomial-moment
bounds, AIRR.SCIENCE, ARR-2026-681SBF3WQX9MTSW6 (2026).
[8] L. Eriksson, Exact affine subspace statistics λ∗q (d, 1) = cq (d, 0) over large finite fields
Fnq , local subspace stability, and optimal Θ(q −2 ) breaking of the 1 − 1/q coprime barrier,
AIRR.SCIENCE, ARR-2026-12NAJK3WHW9HJVBS (2026).
[9] G. A. Freiman, Foundations of a Structural Theory of Set Addition, Translations of Mathematical Monographs 37, Amer. Math. Soc., Providence, RI (1973).
[10] M. Kneser, Abschätzung der asymptotischen Dichte von Summenmengen, Math. Z. 58 (1953),
459–484.
[11] R. E. A. C. Paley and A. Zygmund, A note on analytic functions in the unit circle, Proc.
Cambridge Philos. Soc. 28 (1932), 266–272.
[12] T. Tao and V. H. Vu, Additive Combinatorics, Cambridge Studies in Advanced Mathematics
105, Cambridge Univ. Press (2006).
[13] Z. Xu, Affine subspace statistics in the hypercube, arXiv:2604.04198 (2026).

13
