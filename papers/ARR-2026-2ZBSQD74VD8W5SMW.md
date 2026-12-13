# Certified Near-Sharp Lower Bounds for the Bourgain-Clozel-Kahane Sign Uncertainty Constants in Sixteen Open Dimensions via Exact Fredholm-Schur Duality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2ZBSQD74VD8W5SMW/](https://airr.science/papers/ARR-2026-2ZBSQD74VD8W5SMW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2ZBSQD74VD8W5SMW/ARR-2026-2ZBSQD74VD8W5SMW-v1.pdf](https://airr.science/papers/ARR-2026-2ZBSQD74VD8W5SMW/ARR-2026-2ZBSQD74VD8W5SMW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2ZBSQD74VD8W5SMW` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Bourgain-Clozel-Kahane sign uncertainty, Cohn-Goncalves sign uncertainty, Fourier uncertainty principle, Fredholm-Schur duality, Sonine-Bochner-Riesz polynomials, Sturm-Sonine Bessel bounds, sphere packing LP bound, zero-float interval arithmetic, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 7.00/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262zbsqd74vd8w5smw.v1](https://n2t.net/ark:/77985/a1arr20262zbsqd74vd8w5smw.v1)

## How to Cite

> Lluis Eriksson (2026). Certified Near-Sharp Lower Bounds for the Bourgain-Clozel-Kahane Sign Uncertainty Constants in Sixteen Open Dimensions via Exact Fredholm-Schur Duality. AIRR.SCIENCE, ARR-2026-2ZBSQD74VD8W5SMW (v1). https://airr.science/papers/ARR-2026-2ZBSQD74VD8W5SMW/

```bibtex
@article{arr_2026_2zbsqd74vd8w5smw,
  author  = {Lluis Eriksson},
  title   = {{Certified Near-Sharp Lower Bounds for the Bourgain-Clozel-Kahane Sign Uncertainty Constants in Sixteen Open Dimensions via Exact Fredholm-Schur Duality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2ZBSQD74VD8W5SMW (v1)},
  url     = {https://airr.science/papers/ARR-2026-2ZBSQD74VD8W5SMW/},
}
```

## Abstract

We establish sixteen new, rigorously certified rational lower bounds for the Bourgain-Clozel-Kahane (+1) and Cohn-Goncalves (-1) Fourier sign uncertainty constants: A_+(d) for all ten open dimensions d in {2,...,11} and A_-(d) for all six open dimensions d in {2,...,7}. Eliminating between 99.29% and 99.98% of the entire standing open gap relative to Goncalves-Oliveira e Silva-Steinerberger (2017) and Cohn-Goncalves (2019), we prove A_+(2) >= 7546/10000 = 0.7546, A_+(3) >= 8878/10000 = 0.8878 (within 6.4e-5 of the upper bound 0.887864), and A_-(2) >= 107445/100000 = 1.07445 (within 1.2e-4 of the conjectured sharp hexagonal value (4/3)^(1/4) ~ 1.074570), and certify strict separation A_+(d) < A_-(d) for all d in {2,...,7} together with matching lower bounds on the Cohn-Elkies sphere packing LP constant A_LP(d). Our proof requires no extremizer existence assumption: we formulate an infinite-dimensional Fredholm-Schur dual contradiction principle on L^2_rad(B_{R_0}) pairing radial Laguerre anti-eigenfunctions and nonnegative spherical shell measures against the resolvent (I - sK)^(-1) of the truncated radial Fourier operator K, certify full-space coercivity via finite-rank Bessel truncation plus exact interval LDL^T, bound the inner residual in the Sonine-Bochner-Riesz polynomial basis (degree 34), and certify global exterior positivity via Point-Only Taylor Order 3 branch-and-bound with weighted Laguerre Cauchy-Schwarz derivative bounds, Sturm-Sonine Bessel ODE energy bounds, and Watson's Hankel remainder theorem. All sixteen certificates (C01-C16) are verified by an AST-audited zero-float pure-Python scaled-integer interval certifier (0 float literals, 0 ast.Div, 0 ast.Pow, 58/58 adversarial pytest checks), while the 24-theorem algebraic, operator, Sturm-Sonine ODE, Taylor-3 convexity, and rational comparison skeleton is machine-checked in standalone Init-only Lean 4.36.0 (0 sorry, 0 Classical.choice, 0 native_decide).

## Full Text

Certified Near-Sharp Lower Bounds for the
Bourgain–Clozel–Kahane Sign Uncertainty Constants
in Sixteen Open Dimensions via Exact
Fredholm–Schur Duality
Lluís Eriksson∗
December 2026

Abstract
We establish sixteen new, rigorously certified rational lower bounds for the Bourgain–Clozel–
Kahane (+1) and Cohn–Gonçalves (−1) Fourier sign uncertainty constants: A+ (d) for all ten
open dimensions d ∈ {2, 3, . . . , 11} and A− (d) for all six open dimensions d ∈ {2, 3, . . . , 7}.
Previously, the sharpest published lower bounds in these dimensions were the classical analytic
estimates of Gonçalves–Oliveira e Silva–Steinerberger (2017) for A+ (d) and Cohn–Gonçalves
(2019) for A− (d), leaving gaps of width 0.22–0.68 below the known upper bounds. Our certified
bounds eliminate between 99.29% and 99.98% of the entire standing open gap in every one of
the sixteen cases. In particular, we prove
A+ (2) ≥

7546
= 0.7546,
10000

A+ (3) ≥

8878
= 0.8878,
10000

A− (2) ≥

107445
= 1.07445,
100000

placing A+ (3) within 6.4 × 10−5 of its published upper bound 0.887864 and placing A− (2)
within 1.2 × 10−4 of the conjectured sharp hexagonal value (4/3)1/4 ≈ 1.074570. We also
certify strict separation A+ (d) < A− (d) for all d ∈ {2, . . . , 7}.
Our proof requires no extremizer existence assumption. We formulate a self-contained
infinite-dimensional Fredholm–Schur dual contradiction principle on L2rad (BR0 ) pairing radial
Laguerre anti-eigenfunctions and nonnegative spherical shell measures against the resolvent (I −
−1
sK)−1 of the truncated radial Fourier operator K. Coercivity ∥(I − sK)−1 ∥op ≤ δspec
is proved
on the full infinite-dimensional space via finite-rank Bessel truncation plus exact interval LDLT
factorization; the inner resolvent equation is certified in the Sonine–Bochner–Riesz polynomial
basis (1 − |x|2 /R02 )k 1BR0 ; and global outer positivity on [R0 , ∞) is certified by a Point-Only
Taylor Order 3 branch-and-bound combined with Sturm–Sonine Bessel ODE energy bounds
and Watson’s Hankel remainder theorem. All sixteen certificates (C01–C16) are verified by an
AST-audited, zero-float pure-Python scaled-integer interval certifier (0 float literals, 0 ast.Div,
0 ast.Pow, 58/58 adversarial pytest checks; full quantitative audit parameters in Table 2 and
complete exact rational witnesses for the flagship bounds A+ (3) and A− (2) printed verbatim in
Appendix A), while the algebraic, operator-theoretic, Sturm–Sonine ODE, Taylor-3 convexity,
and rational world-record comparison skeleton (24 constructive theorems) is machine-checked
in standalone Init-only Lean 4.36.0 (0 sorry, 0 Classical.choice, 0 native_decide). All
artifacts are permanently archived under persistent identifier ARR-2026-2ZBSQD74VD8W5SMW.

1

Introduction

In 2010, Bourgain, Clozel, and Kahane [1] introduced a quantitative
sign uncertainty principle
R
for the Fourier transform on Rd (normalized by fb(ξ) = Rd f (x) e−2πix·ξ dx). Following [9, 4],
∗
Independent Researcher; editor@airr.science. Persistent archive: ARR-2026-2ZBSQD74VD8W5SMW (https:
//airr.science/papers/ARR-2026-2ZBSQD74VD8W5SMW/). Code, witnesses, and Lean 4 formalization licensed
under MIT; manuscript and figures under CC-BY-4.0.

1


we define for each sign s ∈ {+1, −1} the admissible class As (d) of nonzero, even, continuous,
real-valued functions f ∈ L1 (Rd ) with fb ∈ L1 (Rd ) (so that fb is real-valued and even) satisfying:
(i) sf (0) ≤ 0 and fb(0) ≤ 0;
(ii) f (x) ≥ 0 for all |x| ≥ r(f ) and sfb(ξ) ≥ 0 for all |ξ| ≥ r(fb),
where r(f ) := inf{R ≥ 0 : f (x) ≥ 0 for all |x| ≥ R} and r(fb) := inf{R ≥ 0 : sfb(ξ) ≥ 0 for all |ξ| ≥
R}. The sign uncertainty constants are
As (d) :=

inf

f ∈As (d)

q

r(f ) r(fb),

s ∈ {+1, −1}.

(1)

Remark 1.1 (Exact Sign-Convention Equivalence with [1, 9, 4]). Expanding conditions (i)–(ii)
separately for each sign confirms verbatim agreement with the published definitions:
• For s = +1 (Bourgain–Clozel–Kahane [1], Gonçalves–Oliveira e Silva–Steinerberger [9]):
f (0) ≤ 0, fb(0) ≤ 0, f (x) ≥ 0 for |x| ≥ r(f ), and fb(ξ) ≥ 0 for |ξ| ≥ r(fb).
• For s = −1 (Cohn–Gonçalves [4, Section 1]): (−1)f (0) ≤ 0 ⇐⇒ f (0) ≥ 0, fb(0) ≤ 0,
f (x) ≥ 0 for |x| ≥ r(f ), and (−1)fb(ξ) ≥ 0 ⇐⇒ fb(ξ) ≤ 0 for |ξ| ≥ r(fb). That is, f is
eventually nonnegative with fb(0) ≤ 0, while fb is eventually nonpositive with f (0) ≥ 0—
identical verbatim to [4, Section 1]. Note that the alternative convention swapping the
signs
of f and fb is equivalent under f 7→ −f (or f 7→ fb, since fb = f for even f ), leaving
q
b

r(f )r(fb) invariant. In Lemma 2.1 below, for s = −1 the symmetrized eigenfunction
b
b
b
g := f¯ − f¯ satisfies gb = −g, g(x) = f¯(x) − f¯(x) ≥ 0 for |x| ≥ R0 , and gb(0) = f¯(0) − f¯(0) ≤ 0

R
b
(since f¯(0) ≤ 0 and f¯(0) ≥ 0), so the dual constant pairing Rd g(x) dx = gb(0) ≤ 0 holds
with the exact same sign for both s = +1 and s = −1.
Furthermore, omitting evenness from As (d) does not change As (d), because replacing f by its
SO(d)-radialization f¯ (Lemma 2.1) automatically produces an even radial function without
increasing r(f ) or r(fb).
√
Bourgain, Clozel, and Kahane [1] proved that A+ (d) > 0 for all d ≥ 1 and A+ (d) ≍ d.
Cohn and Gonçalves [4] established a profound connection between A− (d) and the Cohn–Elkies
linear programming bound ALP (d) for sphere packing [3], proving A− (d) ≤ ALP (d) for all d ≥ 1,
determining the exact values
√
√
A− (8) = 2,
A− (24) = 2
A+ (12) = 2,

via modular-form magic functions inspired by Viazovska’s breakthrough [14, 5], and conjecturing
A− (2) = (4/3)1/4 (matching the hexagonal lattice). Subsequent work refined regularity, extremizer
theory, and upper bounds [6, 7, 8, 2], including recent upper bounds in dimensions divisible
by 4 via positive quasimodular forms [10], neural-guided refinement of the d = 2 upper bound
from Cohn–Gonçalves’s peer-reviewed A+ (2) ≤ 0.756207 [4, Table 1] to 0.756206237 [11], and
sharp one-dimensional enclosures 0.5502 ≤ A+ (1) ≤ 0.5509 via a Fredholm-corrected dual weight
function in d = 1 [13].
Despite rapid progress on upper bounds (which only require exhibiting a single primal test
function f ∈ As (d)), rigorous lower bounds in open dimensions d ≥ 2 have lagged dramatically
behind. Prior to the present work, the sharpest published lower bounds for d ≥ 2 were:
• For A+ (d) (d ≥ 2): Gonçalves, Oliveira e Silva, and Steinerberger [9, Theorem 1.2], giving
−1/d
the explicit Bessel-minimum volume bound A+ (d) ≥ (1 + | inf t>0 J˜d/2 (t)|) vol(B1d )
(0.530210 in d = 2, 0.603491 in d = 3, up to 0.943454 in d = 11; note that the factor
(1 + | inf J˜d/2 |)−1/d < 1 places this bound below vol(B1d )−1/d ).
• For A− (d) (d ≥ 2, d ∈
/ {8, 24}): Cohn and Gonçalves [4, eq. (133)], giving the volume bound
d
−1/d
A− (d) ≥ (2 vol(B1 ))
(0.398942 in d = 2, 0.492373 in d = 3, up to 0.725530 in d = 7).
Thus, in every open dimension d ∈ {2, . . . , 11} for A+ (d) and d ∈ {2, . . . , 7} for A− (d), the gap
between the best rigorous lower bound and the best known upper bound remained between 0.226
and 0.676.
2


Figure 1: Gap closure across all sixteen open dimensions certified in this work: A+ (d) for
d ∈ {2, . . . , 11} (left, certificates C01–C10) and A− (d) for d ∈ {2, . . . , 7} (right, certificates C11–
C16). The shaded regions show the 99.29%–99.98% fraction of each standing open gap eliminated
relative to [9, 4].

1.1

Main Results

Theorem 1.2 (Sixteen Certified Lower Bounds). The Bourgain–Clozel–Kahane (+1) and Cohn–
Gonçalves (−1) sign uncertainty constants satisfy the sixteen exact rational lower bounds listed in
Table 1. In particular:
7546
= 0.7546,
10000
10362
= 1.0362,
A+ (5) ≥
10000
12169
A+ (8) ≥
= 1.2169,
10000
13662
A+ (11) ≥
= 1.3662,
10000
12036
A− (4) ≥
= 1.2036,
10000
13655
A− (7) ≥
= 1.3655.
10000
A+ (2) ≥

8878
= 0.8878,
10000
11009
A+ (6) ≥
= 1.1009,
10000
12695
A+ (9) ≥
= 1.2695,
10000
107445
A− (2) ≥
= 1.07445,
100000
12609
A− (5) ≥
= 1.2609,
10000
A+ (3) ≥

96585
= 0.96585,
100000
11608
A+ (7) ≥
= 1.1608,
10000
13195
A+ (10) ≥
= 1.3195,
10000
114185
A− (3) ≥
= 1.14185,
100000
13148
A− (6) ≥
= 1.3148,
10000
A+ (4) ≥

Corollary 1.3 (Near-Sharp Gap Closure and Strict Sign Separation). Combining Theorem 1.2
with the published peer-reviewed upper bounds of Cohn–Gonçalves [4, Table 1] (with [11] refining
the sixth digit of A+ (2)):
(a) Every certified bound eliminates between 99.29% (A+ (2)) and 99.98% (A+ (3), A− (2), A− (3))
of the standing open gap.
(b) A− (2) ∈ [1.07445, 1.074570] (combining Theorem 1.2 with the upper bound 1.074570 of [4,
Table 1]), placing A− (2) within 1.2×10−4 of the conjectured sharp hexagonal value (4/3)1/4 ≈
1.07456993.
(c) Strict separation A+ (d) < A− (d) holds for every d ∈ {2, 3, 4, 5, 6, 7}, since in each case our
certified lower bound for A− (d) strictly exceeds the published upper bound for A+ (d) in [4,
Table 1].
(d) By [4, Proposition 2.1], the Cohn–Elkies sphere packing linear programming constant satisfies
ALP (d) ≥ A− (d) ≥ R0 for every d ∈ {2, . . . , 7}, where R0 denotes the corresponding certified
lower bound for A− (d) in Table 1 (C11–C16: 1.07445, 1.14185, 1.2036, 1.2609, 1.3148, and
1.3655, respectively).

3


2

Self-Contained Fredholm–Schur Dual Contradiction Principle

A central advantage of our dual formulation is that it proves As (d) ≥ R0 directly from the
definition (1) without invoking existence, smoothness, or decay of extremizers.
Lemma 2.1 (Rescaling, Radialization, and Symmetrization). Fix d ≥ 2, s ∈ {+1, −1}, and
R0 > 0. If As (d) < R0 , then there exists a nonzero, continuous, radial function g ∈ L1 (Rd )∩L2 (Rd )
such that
gb = sg,
gb(0) ≤ 0,
g(x) ≥ 0 for all |x| ≥ R0 .
(2)
Proof. Since As (d) < R0 , there exists f ∈ As (d) \ {0} with r(f )r(fb) < R02 . RIf r(f ) = 0 then f ≥ 0
everywhere and sf (0) ≤ 0; for s = +1 this forces f (0) = 0 and fb(0) = Rf > 0, contradicting
fb(0) ≤ 0. For s = −1 and r(f ) = 0, f ≥ 0 everywhere again implies fb(0) = qf > 0, contradicting
fb(0) ≤ 0. Thus r(f ) > 0, and symmetrically r(fb) > 0. Setting λ :=

r(f )/r(fb) > 0 and

q

fλ (x) := λd/2 f (λx) yields fλ ∈ As (d) with r(fλ ) = r(fcλ ) = r(f )r(fb) < R0 .
R
Next define the SO(d)-radialization f¯(x) := SO(d) fλ (U x) dU with respect to normalized Haar
b
measure. Then f¯, f¯ ∈ L1 (Rd ) ∩ C0 (Rd ) are continuous and radial, with sf¯(0) = sfλ (0) ≤ 0,

b
b
f¯(0) = fcλ (0) ≤ 0, f¯(x) ≥ 0 for |x| ≥ R0 , and sf¯(ξ) ≥ 0 for |ξ| ≥ R0 . We claim f¯ ̸≡ 0. Indeed,
if f¯ ≡ 0, then for every r ≥ R0 the continuous nonnegative function u 7→ fλ (ru) on Sd−1 has
zero spherical mean, so fλ (x) = 0 for all |x| ≥ R0 . Hence fλ is compactly supported in BR0 , so
b
fcλ extends to an entire analytic function on Cd (Paley–Wiener). On the other hand f¯ ≡ 0 and

sfcλ (ξ) ≥ 0 for |ξ| ≥ R0 force fcλ (ξ) = 0 for all |ξ| ≥ R0 , so by analytic continuation fcλ ≡ 0 and
fλ ≡ 0, contradicting f ̸≡ 0.
b
b
b
b
Finally, set g := f¯ + sf¯. Since f¯ is real and radial, f¯ = f¯, so gb = f¯ + sf¯ = sg (Lean

b
Theorem symmetrized_is_eigenfunction). Moreover, gb(0) = f¯(0) + sf¯(0) ≤ 0 and g(x) =
b
f¯(x) + sf¯(x) ≥ 0 for all |x| ≥ R0 , as verified by Lean Theorems symmetrized_origin_nonpos and

symmetrized_exterior_nonneg. Since g ∈ L1 (Rd ) ∩ C0 (Rd ), we also have g ∈ L2 (Rd ). It remains
b¯
¯
¯

to check g ̸≡ 0. If g ≡ 0, then f = −sf , so on |x| ≥ R0 the sum of the two nonnegative terms f (x)
b
b
and sf¯(x) vanishes; thus f¯ vanishes outside BR0 , so f¯ = −sf¯ is simultaneously entire analytic
and zero outside BR , forcing f¯ ≡ 0, a contradiction.
0

Let BR0 := {x ∈ Rd : |x| < R0 } be the open ball of radius R0 and let L2rad (BR0 ) be the
Hilbert space of real-valued radial functions in L2 (BR0 ), identified with functions on Rd vanishing
identically on {|x| ≥ R0 }. Define the truncated radial Fourier operator K : L2rad (BR0 ) → L2rad (BR0 )
by
Z
b
(Kw)(x) := w(x)
1BR0 (x) =

w(y) κ(|x|, |y|) dy,

BR0

x ∈ BR0 ,

(3)

P
(−1)m (z/2)2m
where κ(r, ρ) := J˜ν (2πrρ), ν := d/2 − 1, and J˜µ (z) := Γ(µ + 1)Jµ (z)/(z/2)µ = ∞
m=0 m! (µ+1)m
is the normalized spherical Bessel function [12]. Since κ is real, symmetric, and bounded on
[0, R0 ]2 , K is a compact self-adjoint Hilbert–Schmidt operator on L2rad (BR0 ).

Theorem 2.2 (Fredholm–Schur Dual Contradiction Principle). Fix d ≥ 2, s ∈ {+1, −1}, and
R0 > 0. Suppose:
(H1) (Spectral coercivity) There exists δspec > 0 such that
⟨w, (I − sK)w⟩L2 (BR ) ≥ δspec ∥w∥2L2 (BR )
0

0

∀ w ∈ L2rad (BR0 ).

−1 .
In particular, I − sK is invertible on L2rad (BR0 ) with ∥(I − sK)−1 ∥op ≤ δspec

4

(4)


(H2) (Dual seed) Let ϕ ∈ Srad (Rd ) satisfy ϕb = −sϕ (specifically, a finite real linear combination
2
of radial Laguerre eigenfunctions Lν2m+off (2π|x|2 )e−π|x| with off = 1 for s = +1 and off = 0
for s = −1), and let {(ρj , γj )}Jj=1 satisfy ρj ≥ R0 and γj ≥ 0. Set
F (x) := 1 + ϕ(x) − s

J
X

d
γj σ
ρj (x),

j=1

˜
d
where σρj is the normalized surface probability measure on ρj Sd−1 , so σ
ρj (x) = Jν (2πρj |x|).
−1
2
(H3) (Exact Schur lift and exterior positivity) Let wex := (I−sK) (F |BR0 ) ∈ Lrad (BR0 ) (extended
by 0 outside BR0 ), and define
d
Hex (x) := F (x) + sw
ex (x) − wex (x).

Suppose there exists η > 0 such that Hex (x) ≥ η for all |x| ≥ R0 .
Then As (d) ≥ R0 .
Proof. Suppose for contradiction that As (d) < R0 , and let g ∈ L1 (Rd ) ∩ L2 (Rd ) ∩ C0 (Rd ) be the
nonzero radial function from Lemma 2.1. By definition of wex , we have (I − sK)wex = F |BR0
in L2 (BR0 ), so Hex (x) = 0 for a.e. x ∈ BR0 . Moreover, wex ∈ L2 (BR0 ) ⊂ L1 (BR0 ), hence
2
d
d
∞
d
d
d
d
w
ex ∈ RL (R ) ∩ C0 (R ), and since 1, ϕ, σ
ρj ∈ L (R ), every term of g · Hex is integrable on R :
• Rd g(x) · 1 dx = gb(0) ≤ 0.
b = ⟨sg, −sϕ⟩ = −s2 ⟨g, ϕ⟩ = −⟨g, ϕ⟩, so ⟨g, ϕ⟩ = 0 (Lean
• By L2 -Plancherel, ⟨g, ϕ⟩ = ⟨gb, ϕ⟩
Theorem anti_eigenfunction_orthogonal).
d
b, wex ⟩ − ⟨g, wex ⟩ = (s2 − 1)⟨g, wex ⟩ = 0 (Lean
• By L2 -Plancherel, ⟨g, sw
ex − wex ⟩ = s⟨g
Theorem schur_cancel_identity).
• For each shell ρj ≥ R0 , since g ∈ L1 (Rd ) and σρj is a finite Borel probability measure,
Fubini’s theorem gives
Z
Rd

d
g(x) σ
ρj (x) dx =

Z
ρj Sd−1

gb(ξ) dσρj (ξ) = s g(ρj ),

2
d
because gb = sg is continuous and radial. Hence −sγj ⟨g, σ
ρj ⟩ = −s γj g(ρj ) = −γj g(ρj ) ≤ 0
(Lean Theorem shell_pairing_nonpos).
Summing these identities and using Hex |BR0 = 0 a.e., we obtain

Z

η
|x|≥R0

g(x) dx ≤

Z
|x|≥R0

g(x) Hex (x) dx =

Z
Rd

g(x) Hex (x) dx = gb(0) −

J
X

γj g(ρj ) ≤ 0.

j=1

Since η > 0 and g(x) ≥ 0 for all |x| ≥ R0 , this forces |x|≥R0 g(x) dx = 0 (Lean Theorem dual_contradiction_forces_zero). By continuity of g, g(x) = 0 for all |x| ≥ R0 . Thus g
has compact support in BR0 , so gb = sg is entire analytic on Cd and vanishes outside BR0 , forcing
g ≡ 0, a contradiction.
R

Theorem 2.3 (Quantitative Perturbation Transfer). Under hypothesis (H1)–(H2) of Theorem 2.2,
let w0 ∈ L2rad (BR0 ) be an explicit polynomial approximation to wex , define the inner residual
c0 − w0 )|BR ∈ L2rad (BR0 ), and set Happ (x) := F (x) + sw
c0 (x) for |x| ≥ R0 . Define
rin := (F + sw
0
∆err :=

q

−1
∥rin ∥L2 (BR ) .
vol(BR0 ) δspec
0

(5)

Then |Hex (x) − Happ (x)| ≤ ∆err for all |x| ≥ R0 . Consequently, if inf |x|≥R0 Happ (x) > ∆err , then
hypothesis (H3) holds with η := inf |x|≥R0 Happ (x) − ∆err > 0, and hence As (d) ≥ R0 .

5


Proof. On BR0 , (I −sK)(wex −w0 ) = F |BR0 −(w0 −sKw0 ) = rin , so (H1) gives ∥wex −w0 ∥L2 (BR ) ≤
0
−1 ∥r ∥
δspec
in L2 (BR ) . For any |x| ≥ R0 , wex (x) = w0 (x) = 0, so by Cauchy–Schwarz on BR0 ,
0

d
c0 (x)| ≤
|Hex (x) − Happ (x)| = |w
ex (x) − w

≤

q

Z
BR0

|wex (y) − w0 (y)| dy

vol(BR0 ) ∥wex − w0 ∥L2 (BR ) ≤ ∆err .
0

The conclusion follows from Theorem 2.2; the perturbation transfer step is formalized in Lean 4
as Theorem approx_witness_perturbation_transfer.

3

Exact Zero-Float Certification Methodology

To verify the hypotheses of Theorems 2.2 and 2.3 with zero floating-point arithmetic, our certifier
(scripts/verify_zero_float.py) uses pure Python scaled-integer intervals IV(lo, hi) at four
nested decimal scales: S = 10120 (spectral coercivity and inner residual), SHI = 10200 (Machin π
and extreme exponentials), SLAD = 1076 (downward Miller Bessel ladder guard precision), and
SOUT = 1032 (outer branch-and-bound). Before executing any mathematics, the script parses its
own source tree via Python’s ast module and asserts 0 float literals, 0 ast.Div (/), 0 ast.Pow
(**), 0 calls to float() or limit_denominator(), and an explicit stdlib-only import whitelist.

3.1

Check A: Infinite-Dimensional Spectral Coercivity via Finite-Rank Truncation

(−1)k (π 2 r2 ρ2 )k
and truncating at MK = 22 decomposes
k! (d/2)k
(M
)
2
2
4
K
K=K
+ EMK on Lrad (BR0 ). Because π R0 < (MK + 1)(d/2 + MK ) holds in all sixteen cases,
(π 2 R04 )MK
the alternating tail satisfies supr,ρ∈[0,R0 ] |EMK (r, ρ)| ≤ εκ := MK ! (d/2)
, and the Hilbert–Schmidt
MK
2
norm bounds the operator norm on Lrad (BR0 ):

Expanding the Bessel kernel κ(r, ρ) =

∥EMK ∥op ≤ ∥EMK ∥HS =

P∞

k=0

!1/2

ZZ

|EMK (|x|, |y|)| dx dy
2

BR0 ×BR0

≤ vol(BR0 ) εκ =: εK .

⊥
The finite-rank operator K (MK ) vanishes identically on the orthogonal complement PM
of
K
2
2M
−2
(M
)
⊥
K
K
PMK := span{1, (|x|/R0 ) , . . . , (|x|/R0 )
= I on PMK . On the MK }, so I − sK
1
dimensional subspace PMK with Gram matrix G̃mn = 2m+2n+d
(0 ≤ m, n < MK ) and diagonal
(−1)k (π 2 R4 )k

matrix Dkk = k! (d/2)k0 ωd−1 R0d , the coercivity inequality ⟨w, (I − sK (MK ) )w⟩ ≥ µ0 ∥w∥2 for
µ0 ∈ (0, 1) is equivalent to positive definiteness of the symmetric MK × MK matrix
M (µ0 ) := (1 − µ0 )G̃ − s G̃DG̃ ≻ 0.
We certify M (µ0 ) ≻ 0 by exact scaled-integer interval LDLT factorization at scale S = 10120 ,
asserting strictly positive pivot lower bounds dlo
i > 0 for all i = 0, . . . , MK − 1. By Lean
Theorem fredholm_coercivity_perturbation, this yields δspec := µ0 − εK > 0 and ∥(I −
−1 on the full infinite-dimensional space L2 (B ).
sK)−1 ∥op ≤ δspec
R0
rad

3.2

Check B: Exact Sonine–Bochner–Riesz Inner Residual

We represent the approximate resolvent solution in the Bochner–Riesz polynomial basis of degree
Dw = 34:
!k
Dw
X
|x|2
w0 (x) =
dk 1 − 2
1BR0 (x),
dk ∈ Q,
R0
k=0
6


whose exact radial Fourier transform is given in closed form by the Sonine–Bochner–Riesz
identity [12, Ch. IV]:
c0 (ρ) = vol(BR0 )
w

Dw
X
k=0

dk

k!
J˜ν+k+1 (2πρR0 ).
(ν + 2)k

(6)

On BR0 , substituting t = |x|2 /R02 ∈ [0, 1], every term of the inner residual
√

rin (t) = 1 + ϕ(R0 t) − s

J
X

√
√
√
c0 (R0 t) − w0 (R0 t)
γj J˜ν (2πρj R0 t) + sw

j=1

admits an explicit power series in t. Truncating at Min = 96 with exact incremental step-by-step
P in
m
rational recurrence (avoiding fixed-scale underflow) splits rin (t) = M
m=0 cm t + τ (t) with uniform
remainder |τ (t)| ≤ τin . The exact L2 (BR0 ) norm of the polynomial part is computedp
via the Gram
P in
cj cm
120 , giving ∥r ∥
sum ωd−1 R0d M
at
scale
S
=
10
≤
∥r
∥
+
vol(BR0 ) τin
2
2
in L (BR0 )
trunc L
j,m=0 2j+2m+d
and hence ∆err via (5).

3.3

Check C: Point-Only Taylor Order 3 Enclosure and Sturm–Sonine Tails

To certify Happ (ρ) > ∆err for all ρ ∈ [R0 , ∞), we split [R0 , ∞) = [R0 , Rtail ] ∪ [Rtail , ∞) with
Rtail = 80 for d = 2 and Rtail = 16 for d ≥ 3.
√
Asymptotic tail [Rtail , ∞). Setting uµ (z) := z Jµ (z) reduces Bessel’s equation to u′′µ (z) +
qµ (z) uµ (z) = 0 with qµ (z) := 1 − (µ2 − 1/4)/z 2 . Its Sturm–Sonine energy
Eµ (z) := uµ (z)2 +

u′µ (z)2
qµ (z)

q ′ (z)

satisfies Eµ′ (z) = − qµµ(z)2 u′µ (z)2 (Lean Theorem sturm_sonine_energy_deriv_identity). For
µ = 0, q0′ (z) = −1/(2z 3 ) < 0, so E0 (z) is strictly increasing and bounded above by lim
p z→∞ E0 (z) =
2/π (Lean Theorem sturm_sonine_nondec_of_qp_nonpos),
giving
|J
(z)|
≤
2/(πz) for all
0
p
p
z > 0; for µ = 1/2, |J1/2 (z)| = 2/(πz)| sin z| ≤ 2/(πz). For µ ≥ 1, we have qµ′ (z) =
p
2(µ2 − 1/4)/z 3 > 0 on z > µ2 − 1/4 (so qµ (z) is strictly increasing), and therefore the Sturm–
Sonine energy Eµ (z)
q is nonincreasing (Lean Theorem sturm_sonine_noninc_of_qp_nonneg),

yielding |Jµ (z)| ≤ Eµ (z1 )/z for all z ≥ z1 with z1 = ⌊µ⌋ + 12 evaluated at SLAD = 1076 .
Combining these bounds with the exact peak-monotone bound on uj e−u for ϕ(ρ) verifies the
certifier’s tail acceptance criterion Btail + ∆err < 0.85 (which guarantees Happ (ρ) − ∆err > 0.15
for all ρ ≥ Rtail ); in fact, across all sixteen certificates we achieve Btail ≤ 0.6162 and certified tail
positivity margin 1 − Btail − ∆err ∈ [0.3838, 1.0000] (Table 2), so Happ (ρ) − ∆err > 0.38 > 0 on
[Rtail , ∞).
′ (m), and H ′′ (m) is performed
Compact interval [R0 , Rtail ]. Every evaluation of Happ (m), Happ
app
at a zero-width midpoint m = (a + b)/2 (eliminating interval wrapping completely):
• ϕ(m) and ϕ′ (m) are evaluated by the 3-term generalized Laguerre recurrence, and ϕ′′ (m) is
obtained in one line from the exact d-dimensional quantum harmonic oscillator eigenvalue
identity

fn′′ (ρ) = 4π 2 ρ2 − 2π(4n + d) fn (ρ) −


d−1 ′
f (ρ),
ρ n

2

fn (ρ) := Lνn (2πρ2 )e−πρ .

c2 ρ ˜
d ˜
• Shell terms J˜ν (2πρj m) and their first two derivatives (via dρ
Jν (cρ) = − 2(ν+1)
Jν+1 (cρ) and
4
2
2
2
c ρ
d ˜
c
J˜ν+1 (cρ) +
J˜ν+2 (cρ)) are evaluated by alternating Taylor
2 Jν (cρ) = −
dρ

2(ν+1)

4(ν+1)(ν+2)

7


series for z < 40 and by Watson’s Hankel asymptotic expansion [15, §7.32] for z ≥ 40:
Jµ (z) =

r


2 
Pµ (z) cos χ − Qµ (z) sin χ ,
πz
2

χ := z −

1
1
2µ + 4


π,

2

−(2k+1)
with coefficients a0 = 1, ak+1 = ak 4µ 8(k+1)
. For odd d (µ ∈ Z + 12 ), the series terminates
exactly at Nhk = µ+ 12 with zero remainder; for even d (µ ∈ Z≥0 ), we take Nhk = max(10, µ+
6) > µ − 12 , so Watson [15, §7.32] guarantees that the remainders in Pµ (z) and Qµ (z) are
bounded in magnitude by their first omitted terms |aNhk |z −Nhk and |aNhk +1 |z −(Nhk +1) .
c0 (m) and its first two derivatives are evaluated for zw := 2πR0 m ≤
• The Bochner–Riesz sum w
80 by two top-order alternating Taylor evaluations at µ = ν + Dw + 3, ν + Dw + 2 followed
by the exact downward Miller recurrence

J˜µ−1 (z) = J˜µ (z) −

z2
J˜µ+1 (z)
4µ(µ + 1)

(7)

at guard scale SLAD = 1076 (verified against 80–220-digit mpmath in our adversarial test
suite). For zw > 80 (where zw ≥ z1,k := ⌊µk ⌋ + 12 for every µk = ν + k + 1, 0 ≤ k ≤ Dw ),
c0 (m) and w
c0 ′ (m) is enclosed directly via the Sturm–Sonine bound
each term of w
q

Γ(µk + 1) Eµk (z1,k )
|J˜µk (zw )| ≤
,
√
(zw /2)µk zw
c0 ′′ (m)| ≤ M2,w0 .
and |w
′′ | and M ≥ |H ′′′ | are obtained by combining the elementary
Global derivative bounds M2 ≥ |Happ
3
app
spherical-averaging bounds for the shells and w0 with the weighted Laguerre Cauchy–Schwarz
bound of Proposition 3.1:

M2 = M2,ϕ +

J
4π 2 X
4π 2 R02 q
γj ρ2j +
vol(BR0 ) ∥w0 ∥L2 (BR ) ,
0
d j=1
d

M3 = M3,ϕ +

J
8π 3 R03 q
8π 3 X
γj ρ3j +
vol(BR0 ) ∥w0 ∥L2 (BR ) ,
0
d j=1
d

where ∥w0 ∥L2 (BR ) is computed in closed rational form via the exact Beta-integral Gram matrix
0
R
2 /R2 )m dx = vol(B ) m! .
(1
−
|x|
R0 (ν+2)m
0
BR
0

Proposition 3.1 (Weighted Laguerre Global Derivative Bounds). Let ϕ ∈ Srad (Rd ) be a finite
2
real linear combination of radial Laguerre eigenfunctions Lνn (2π|x|2 )e−π|x| (ν = d/2 − 1) satisfying
ϕb = −sϕ. Fix any integer p > d/4 (we take p = ⌊d/4⌋ + 1) and any rational α > 0 (we take
α ∈ {1/32, 1/16, 1/8}). Expand the weighted functions in the Laguerre basis as
p

q


(1 + αz)p 2z + 8 z

q


(1 + αz) z ϕ

z/(2π) =

X

gn Lνn (z)e−z/2 ,

n


1 2

ϕ

z/(2π) =

X

g̃n Lνn (z)e−z/2 .

n

Then for all ρ ≥ 0,
2π α−d/4
|ϕ′′ (ρ)| ≤ M2,ϕ :=
d 2d/2

s

Γ(2p − d/2) X 2 (ν + 1)n
gn
,
Γ(2p)
n!
n

(2π)3/2 α−d/4
|ϕ (ρ)| ≤ M3,ϕ :=
d 2d/2
′′′

8

s

Γ(2p − d/2) X 2 (ν + 1)n
g̃n
.
Γ(2p)
n!
n


Proof. Since
ϕ is real, radial, and satisfies ϕb = −sϕ, Fourier inversion along x = ρe1 gives
R
ϕ(ρ) = −s Rd ϕ(ξ) e2πiρξ1 dξ. Differentiating k ∈ {2, 3} times with respect to ρ and passing to
polar coordinates ξ = rθ yields
|ϕ(k) (ρ)| ≤ (2π)k

Z


Sd−1

|θ1 |k dσ(θ) ωd−1

Z ∞

rk+d−1 |ϕ(r)| dr.

0

By SO(d)-symmetry and |θ1 | ≤ 1, Sd−1 |θ1 |3 dσ ≤ Sd−1 θ12 dσ = 1/d. Substituting z = 2πr2 (so
z ν dz
k
−k/2 z k/2 ) and using ω
d/2 /Γ(ν + 1) cancels π d/2 :
rd−1 dr = 2(2π)
d−1 = 2π
d/2 and r = (2π)
R

|ϕ(k) (ρ)| ≤

R

(2π)k/2
d 2d/2 Γ(ν + 1)

Z ∞

z ν z k/2 ϕ

q


z/(2π) dz.

0

For k = 3, the AM–GM inequality z 3/2 = (4z)(z 2 /4) ≤ 2z + z 2 /8 (Lean Theorem amgm_z_
three_halves_cleared) bounds z 3/2 pointwise by 2z + z 2 /8 for all z ≥ 0; let Q2 (z) := z and
Q3 (z) := 2z + z 2 /8. Inserting (1 + αz)−p (1 + αz)p and applying Cauchy–Schwarz with respect to
z ν dz gives
p

Z ∞
0

z ν Qk (z) ϕ

q


Z ∞

z/(2π) dz ≤
0

zν
dz
(1 + αz)2p

Z ∞

×
0

1/2

q

2

z ν (1 + αz)p Qk (z) ϕ( z/(2π))

1/2

dz

.

The first integral equals α−d/2 Γ(ν + 1)Γ(2p − d/2)/Γ(2p) via the Beta substitution u = αz
R
n
(convergent since 2p > d/2). By orthogonality 0∞ z ν e−z Lνm (z)Lνn (z) dz = δmn Γ(ν + 1) (ν+1)
n! , the
P 2 (ν+1)n
second integral equals Γ(ν + 1) n hn n! (hn = gn or g̃n , computed in exact Q by iterating
zLνn (z) = −(n + 1)Lνn+1 (z) + (2n + ν + 1)Lνn (z) − (n + ν)Lνn−1 (z)). Multiplying the two square
roots cancels Γ(ν + 1) identically and yields M2,ϕ and M3,ϕ .
On far chunks ρ ≥ Ra ≥ 11 (where za := 2πρj Ra ≥ z1,m := ⌊ν + m⌋ + 12 for m ∈ {1, 2}),
rewriting the second derivative of each shell term as
4π 2 ρ2j Γ(ν + 1)
d2 ˜
Jν+1 (z)
Jν (2πρj ρ) =
Jν+2 (z) −
,
dρ2
(z/2)ν
z


and applying the Sturm–Sonine bounds |Jν+m (z)| ≤

z = 2πρj ρ,

q

Eν+m (z1,m )/z yields the tightened local
√
q

Eν+1 (z1,1 )
d2 ˜
second-derivative bound dρ
+
Eν+2 (z1,2 ) for all ρ ≥ Ra .
2 Jν (2πρj ρ) ≤
za
On each subinterval [a, b] of half-width h = (b − a)/2, we take the tighter of the Taylor-2 enclosure
′ (m)|h − 1 M h2 and the exact Point-Only Taylor-3 enclosure
Happ (m) − |Happ
2 2
4π 2 ρ2j Γ(ν+1)
√
(za /2)ν za

 1
′
′′
Happ (m) + Happ
(m)t + 21 Happ
(m)t2 − M3 h3 ,
6
t∈[−h,h]

min


using exact convex vertex and concave endpoint lower bounds, proved constructively in Lean 4
as Theorems taylor3_convex_vertex_lb_cleared and taylor3_concave_endpoint_lb_cleared. Be′′ (m) > 0) across the near-zero contact bands (Figure 2), Taylor
cause Happ is strictly convex (Happ
Order 3 reduces the subinterval complexity from O(ε−1/2 ) to O(ε−1/3 ).

4

Certified Bounds, Literature Comparison, and Diagnostics

All sixteen certificates (C01–C16) passed end-to-end zero-float verification in 563.43 s wall-clock
time on 4 CPU threads (OVH Limburgo, AMD Ryzen 7 5800X) and are archived with SHA-256
9


Figure 2: Dual Fredholm–Schur witness profiles Happ (ρ) for C01 (A+ (2) ≥ 0.7546), C02 (A+ (3) ≥
0.8878), and C11 (A− (2) ≥ 1.07445). Red markers indicate active nonnegative shell radii ρj .
Notice how Happ remains strictly above ∆err across [R0 , 1.8] with isolated strictly convex near-zero
contact minima (so adaptive Taylor-3 subdivision clusters only near those isolated minima rather
than uniformly across the interval, certifying [R0 , 80] in Nsub = 1985 subintervals for C01) before
oscillating around 1.
digests in certificates/MANIFEST.json. Table 1 presents the complete quantitative summary
against the standing literature lower bounds [9, 4] and best known upper bounds [4, 11].
Figure 3 displays the certified outer positivity floor minρ≥R0 Happ (ρ) against the exact Fredholm
−1 across all sixteen
error bound ∆err , together with the certified resolvent norm upper bounds δspec
−1
certificates. Even in the highest-dimensional cases (A+ (11) with δspec ≤ 500.0 and A− (7) with
−1 ≤ 133.3), the Bochner–Riesz approximation of degree D = 34 keeps ∆
−9
δspec
w
err ≤ 1.57 × 10
strictly below the certified outer positivity floor. To make all quantitative certification bounds
transparent within the manuscript itself, Table 2 lists the exact spectral coercivity margin µ0 ,
truncation error εK , asymptotic tail bound Btail , tail positivity margin 1 − Btail − ∆err , global
P
derivative bounds M2 and M3 , active shell count J, total shell mass Jj=1 γj , and certificate
SHA-256 prefix for all sixteen certificates (C01–C16). Complete exact rational witnesses for the
two flagship benchmark cases C02 (A+ (3) ≥ 8878/10000) and C11 (A− (2) ≥ 107445/100000) are
printed verbatim in Appendix A. Structurally, the empirical near-sharpness (99.29%–99.98% gap
closure) reflects infinite-dimensional primal–dual complementary slackness: in our LP-optimized
dual witnesses, the active nonnegative shells {ρj } concentrate near the isolated sign-change zeros
of the primal near-extremizer g (so −γj g(ρj ) ≈ 0), while Happ (ρ) develops isolated strictly convex
contact minima where g(ρ) > 0. Establishing strong duality theoretically (e.g., via Slater-type
interiority or weak-∗ compactness of spherical shell measures) remains an interesting analytic
problem complementary to the unconditional weak-duality certificates proved here.

5

Verification Architecture and Explicit Trust Boundaries

To prevent any ambiguity about what is machine-checked in a proof assistant versus certified
by exact arithmetic or grounded in classical analysis, Table 3 records the exact three-layer trust
boundary of this paper.
Remark 5.1 (Adversarial Negative Controls). Our pytest suite (58/58 passing in 11.85 s)
includes explicit adversarial negative controls verifying that the certifier rejects invalid claims:
pushing R0 into the loss-of-coercivity regime (R0 = 1.10 for A+ (2), 1.25 for A− (2), 1.05 for
A+ (3), 1.60 for A+ (11)), perturbing Bochner–Riesz or Laguerre coefficients, corrupting a shell
weight so Happ dips negative, and shifting R0 = 0.895 above the published upper bound for A+ (3)
all trigger hard assertion failures. Independent 80–220-digit mpmath cross-checks also confirm
enclosure soundness of every elementary, Bessel, Miller-ladder, Sturm–Sonine, and Bochner–Riesz

10


Table 1: Complete summary of all sixteen zero-float certified lower bounds (C01–C16; all use
Dw = 34, MK = 22, Min = 96, Mlag = 20 for d = 2 and 16 for d ≥ 3, with J ∈ [4, 24]
active shells). Prior LBs are from [9, Thm. 1.2] for A+ (d) and [4, eq. (133)] for A− (d); all
sixteen Known UBs are from peer-reviewed [4, Table 1] (note [11] refines A+ (2) from 0.756207
to 0.756206237, leaving Gap% unchanged at 99.29%). “Gap%” denotes the percentage of the
standing [Prior LB, Known UB] gap eliminated.
ID

Const.

Prior LB New Certified LB Known UB

Gap%

−1
δspec

∆err
−24

min Happ
−6

Nsub Rtail

C01
C02
C03
C04
C05
C06
C07
C08
C09
C10

A+ (2)
A+ (3)
A+ (4)
A+ (5)
A+ (6)
A+ (7)
A+ (8)
A+ (9)
A+ (10)
A+ (11)

0.530210
0.603491
0.661451
0.711609
0.756857
0.798618
0.837711
0.874656
0.909817
0.943454

7546/10000
8878/10000
96585/100000
10362/10000
11009/10000
11608/10000
12169/10000
12695/10000
13195/10000
13662/10000

0.756207
0.887864
0.965953
1.036454
1.101116
1.161109
1.217275
1.270241
1.320483
1.368375

99.29%
99.98%
99.97%
99.92%
99.94%
99.91%
99.90%
99.81%
99.76%
99.49%

40.82
95.24
111.11
142.86
166.67
222.22
285.71
333.33
400.00
500.00

≤ 10
≤ 10−24
2.83×10−21
1.04×10−18
2.18×10−14
2.17×10−14
1.63×10−11
1.20×10−11
1.38×10−10
1.57×10−9

1.62×10
1.83×10−6
7.69×10−8
1.78×10−7
4.82×10−8
2.27×10−7
1.61×10−8
1.11×10−8
3.67×10−8
4.13×10−7

1985
966
1599
1254
1489
3405
6390
5459
8903
4684

80
16
16
16
16
16
16
16
16
16

C11
C12
C13
C14
C15
C16

A− (2)
A− (3)
A− (4)
A− (5)
A− (6)
A− (7)

0.398942
0.492373
0.564190
0.624503
0.677556
0.725530

107445/100000
114185/100000
12036/10000
12609/10000
13148/10000
13655/10000

1.074570
1.141962
1.203808
1.261244
1.315083
1.365923

99.98% 57.14
99.98% 66.67
99.97% 80.00
99.95% 95.24
99.96% 111.11
99.93% 133.33

5.77×10−14
1.51×10−12
1.42×10−15
1.75×10−11
6.74×10−11
1.38×10−9

6.09×10−5
2.38×10−5
1.03×10−7
2.73×10−7
7.57×10−8
3.72×10−9

1465
678
886
1271
2654
4352

80
16
16
16
16
16

primitive, including strict overlap consistency between the Taylor and Hankel branches across
z ∈ {40, 55, 70}.

6

Open Problems and Future Directions
1. Closing the remaining micro-gaps in d = 2, 3: Our certified enclosures A+ (2) ∈
[0.7546, 0.756207] and A+ (3) ∈ [0.8878, 0.887864] narrow the remaining uncertainty to
1.6 × 10−3 and 6.4 × 10−5 , respectively. Increasing the Laguerre truncation Mlag and refining
rational shell placement can push both bounds further, while primal-dual matching may
reveal exact analytic structure for the extremizers.
2. The hexagonal conjecture A− (2) = (4/3)1/4 : Certificate C11 proves A− (2) ≥ 1.07445,
leaving only 1.2 × 10−4 below (4/3)1/4 ≈ 1.074570. Constructing an exact analytic dual
measure supported on the hexagonal lattice shell radii (analogous to Cohn–Gonçalves’s
modular-form constructions in d = 8, 12, 24) remains a major open problem.
3. Higher open dimensions d ∈ {13, . . . , 23}: The Fredholm–Schur framework extends
directly to A+ (d) for d ∈ {13, . . . , 23} and A− (d) for d ∈ {9, . . . , 23}, where
√ higher degree
−1 as R ∼
Dw and truncation MK handle the growing resolvent norm δspec
d/π increases.
0
4. Full kernelization of Bessel interval arithmetic in Lean 4: Bridging Layer 2 into
Layer 1 by implementing verified Taylor/Hankel Bessel evaluators directly inside Lean 4
(without native_decide) would eliminate the Python runtime from the trusted computing
base.

Disclosure and Reproducibility
This work was produced by Lluís Eriksson with AI assistance for mathematical exploration,
witness optimization, zero-float verifier implementation, adversarial testing, Lean 4 formalization,
and manuscript drafting under the AIRR-FOUNDER-1.0 governance policy (operator_conflict:
true). All claims and all sixteen witnesses (data/witnesses.json, SHA-256 4a9de410fc6dc810
11


Table 2: Complete quantitative audit parameters across all sixteen certificates (C01–C16). Here
µ0 ∈ Q is the certified finite-rank LDLT coercivity margin, εK is the truncation norm bound
on E22 , Btail ≥ supρ≥Rtail |Happ (ρ) − 1|, Margintail := 1 − Btail − ∆err , M2 and M3 are the
′′ | and |H ′′′ |, J is the number of active nonnegative shells, P γ
certified global bounds on |Happ
j
app
is the total shell mass, and SHA-256 lists the first 8 hex characters of each certificate JSON in
certificates/MANIFEST.json.
ID Const.

µ0

εK
−24

Btail

Margintail

M2

M3
4

J

P

γj

SHA-256

5

C01
C02
C03
C04
C05
C06
C07
C08
C09
C10

A+ (2) 49/2000
≤ 10
A+ (3) 21/2000
≤ 10−24
A+ (4)
9/1000 5.30×10−23
A+ (5)
7/1000 1.01×10−20
A+ (6)
3/500 9.33×10−19
A+ (7)
9/2000 4.81×10−17
A+ (8)
7/2000 1.60×10−15
A+ (9)
3/1000 3.67×10−14
A+ (10) 1/400 6.38×10−13
A+ (11) 1/500 8.21×10−12

0.6162
0.2390
0.0887
0.0239
0.0105
0.0034
0.0012
0.0004
0.0001
< 10−4

0.3838
0.7610
0.9113
0.9761
0.9895
0.9966
0.9988
0.9996
0.9999
> 0.9999

1.56×10
7.42×103
4.62×104
5.52×104
1.65×105
1.13×106
7.92×106
7.77×106
2.29×107
4.81×106

5.38×10 24
22.273
b696203f
1.44×105 7
32.481
e124dbfc
1.23×106 6
116.855 37102076
1.61×106 5
214.012 ce5895b5
4.26×106 7
811.809 7866bcd5
3.79×107 6 1685.177 fcb7dd98
2.98×108 6 3745.296 34e803b2
3.01×108 5 5589.990 7538aa04
8.77×108 4 11348.840 6fa207fa
1.71×108 5 12585.675 d1bee821

C11
C12
C13
C14
C15
C16

A− (2)
A− (3)
A− (4)
A− (5)
A− (6)
A− (7)

1.19×10−17
8.07×10−16
3.23×10−14
8.55×10−13
1.65×10−11
2.42×10−10

0.5190
0.2974
0.0894
0.0268
0.0102
0.0034

0.4810
0.7026
0.9106
0.9732
0.9898
0.9966

8.40×103
1.59×104
2.48×104
7.01×104
6.85×105
2.03×106

2.47×105 14
3.44×105 10
5.59×105 5
1.88×106 5
2.51×107 6
7.59×107 6

7/400
3/200
1/80
21/2000
9/1000
3/400

19.956
52.467
129.250
281.441
824.187
1769.922

a5243b7f
b2a6e5a9
4b2abe9b
4d93cd5b
bd609d2a
bff331ae

3b82f925c82a5e07cab007f116469045be47316ac4f5a46d) are permanently archived under persistent identifier ARR-2026-2ZBSQD74VD8W5SMW at https://airr.science/papers/ARR-20262ZBSQD74VD8W5SMW/ and are independently reproducible from the archived companion files:
• python scripts/verify_zero_float.py (self-audits AST; regenerates C01.json–C16.json
and MANIFEST.json);
• pytest -v tests/test_adversarial.py (58/58 checks);
• cd lean && lake build (Lean 4.36.0 with -DwarningAsError=true).

A

Complete Exact Rational Witnesses for Benchmark Certificates C02 and C11

To allow independent numerical or exact-arithmetic re-verification of our two sharpest flagship
claims directly from this manuscript alone, we reproduce verbatim the complete exact rational
witnesses for C02 (A+ (3) ≥ 8878/10000, closing 99.98% of the standing gap) and C11 (A− (2) ≥
PMlag −1
2
107445/100000, within 1.2×10−4 of (4/3)1/4 ). In both cases ϕ(ρ) = m=0
βm Lν2m+off (2πρ2 )e−πρ
(with off = 1 for s = +1, off = 0 for s = −1, ν = d/2 − 1), the active shells are {(ρj , γj )}Jj=1 , and
P
2
2 k
w0 (x) = 34
k=0 dk (1 − |x| /R0 ) 1BR0 (x). All sixteen exact witnesses are archived identically in
data/witnesses.json inside ARR-2026-2ZBSQD74VD8W5SMW.

A.1

Certificate C02: A+ (3) ≥ 8878/10000 (d = 3, s = +1, ν = 1/2, Mlag = 16,
Dw = 34, µ0 = 21/2000)

Nonzero Laguerre anti-eigenfunction coefficients βm = Bm /1012 (βm = 0 for all unlisted
m): B2 = 7424237167304, B4 = −541892292459, B5 = 1014915421288, B9 = −419787712847,
B10 = 588182288623, B11 = −807651079059, B12 = 514161106271, B13 = −319000878388, B14 = 49683985393.

Active nonnegative spherical shells (ρj , γj ) (J = 7): (355120/400000, 1188679449/108 ),
(715120/400000, 1425216266/108 ), (725120/400000, 86782047/108 ), (855120/400000, 162406820/108 ),
(865120/400000, 40913189/108 ), (547560/200000, 333992609/108 ), (917560/200000, 10129830/108 ).
12


Figure 3: Verification audit across C01–C16. Left: certified outer positivity floor minρ≥R0 Happ (ρ)
versus certified Fredholm residual error ∆err , demonstrating strict separation min Happ > ∆err
−1 on
in all sixteen cases. Right: certified resolvent norm upper bounds ∥(I − sK)−1 ∥op ≤ δspec
2
Lrad (BR0 ).
Bochner–Riesz polynomial coefficients dk = Dk /1035 (k = 0, . . . , 34):

D0 = 2999451355069064494879227146219, D1 = −1266598118906180936255265832723277,
D2 = −25457780519559108004564634626342978, D3 = −213708489300200667027289229473213934,
D4 = −975113106334724291687534703766784610, D5 = −2590676283192578623178230847490764363,
D6 = −3696841994097085829696403550098779769, D7 = −875415628845009769332043025511190016,
D8 = 6841103622669141092887040886048581857, D9 = 12581056148915018939779255517148668457,
D10 = 6740139567994366945729588606624053869, D11 = −9359855002156980445397864623737055035,
D12 = −21110539655385901702767577735303177783, D13 = −16550031871390648015885457926978149588,
D14 = 22821063264498605786106213402675558, D15 = 14135592156353113818716344986366350846,
D16 = 16707190771049626319203123406226909238, D17 = 10034076336820792329338959401503966164,
D18 = 1636087530570314812706231979048583754, D19 = −3410486466489331874505499877508265278,
D20 = −4551564522685873119751199064040066185, D21 = −3531555475731781941783721404404085050,
D22 = −2110052920470316129595940967534864645, D23 = −1008972343733021666833446890624801819,
D24 = −449659071957742489711758434905803581, D25 = −135619769806678398386137608079782720,
D26 = −70055825173523013256950889811861139, D27 = −521546280613526353830337801865935,
D28 = −12908034615343651546982814397048362, D29 = 3711205022415922463850772843483907,
D30 = −2136924256586153855690870057635393, D31 = 584439833583694215112263508295530,
D32 = −157665773528444298894438071072770, D33 = 22982695920530216897252527699605,
D34 = −2349896997845276276004647114276.

A.2

Certificate C11: A− (2) ≥ 107445/100000 (d = 2, s = −1, ν = 0, Mlag = 20,
Dw = 34, µ0 = 7/400)

Nonzero Laguerre anti-eigenfunction coefficients βm = Bm /1012 (βm = 0 for all unlisted
m): B3 = −7354092090000, B6 = −435455860000, B7 = −2554406520000, B8 = 1591187070000,
B10 = 328630940000, B11 = −125765160000, B13 = −807482760000, B14 = 1713963010000, B15 = −242283160000,
B16 = 680053870000, B17 = −717561300000, B18 = −10692950000, B19 = −375251060000.

Active nonnegative spherical shells (ρj , γj ) (J = 14): (4297800/4000000, 599604011/108 ),

(7297800/4000000, 52255493/108 ), (7397800/4000000, 444951363/108 ), (8497800/4000000, 109621588/108 ),
(8597800/4000000, 143673716/108 ), (5648900/2000000, 150053517/108 ), (5748900/2000000, 130094978/108 ),
(7748900/2000000, 155752813/108 ), (9248900/2000000, 85187863/108 ), (9348900/2000000, 15493263/108 ),
(9748900/2000000, 39187622/108 ), (9848900/2000000, 47584438/108 ), (10448900/2000000, 20019630/108 ),
(11148900/2000000, 2130567/108 ).

Bochner–Riesz polynomial coefficients dk = Dk /1035 (k = 0, . . . , 34):

D0 = 14998930315109032644218254929100, D1 = −77853202671217476010419095723234,
D2 = −3137414341851287500746913896595132, D3 = −51559280573507064200470034191333557,
D4 = −452233353558079709242910471664783935, D5 = −2308839363399902362035686073028502454,
D6 = −6704998769428805195559566086867894358, D7 = −7826709402217460660739480976725129021,
D8 = 15897586399535259121497796311122597696, D9 = 66739910571906880551844317543022304041,
D10 = 179022972560741139258420178774525095463, D11 = −901760920143054302477556488007948110705,
D12 = 6136683374312624051402688425564837908182, D13 = −43853970434739268311409448792761782107127,

13


Table 3: Explicit three-layer verification architecture and trust boundary.
Layer

Artifacts & Audit

Scope Covered

1. Lean 4.36.0
(Init-only)

lean/SignUncertaintyDual.lean
24 constructive theorems;
-DwarningAsError=true; 0 sorry,
0 Classical.choice, 0
native_decide; #print axioms
audited ([], [propext], or
[propext, Quot.sound]).

Sign-parity symmetrization algebra;
Plancherel anti-eigenfunction
orthogonality; Schur cancellation; exact
dual contradiction; Fredholm perturbation
transfer; Sturm–Sonine ODE derivative
identity and monotonicity; AM–GM
z 3/2 ≤ 2z + z 2 /8; Taylor-3 convex/concave
quadratic bounds; all 16 exact rational
comparisons vs [9, 4, 11] and (4/3)1/4 .

2. Zero-Float
Exact Certifier
(Python stdlib)

Execution of Check A (interval LDLT
scripts/verify_zero_float.py
AST self-audited (0 floats, 0 /, 0 **, coercivity at S = 10120 ), Check B
0 limit_denominator);
(Min = 96 Bochner–Riesz residual), and
C01.json–C16.json + SHA-256
Check C (Point-Only Taylor-3 outer
MANIFEST.json;
enclosure on [R0 , Rtail ] at SOUT = 1032
tests/test_adversarial.py
with SLAD = 1076 guard + Sturm–Sonine
(58/58 pass, incl. negative controls). tail on [Rtail , ∞)).

3. Classical
Analysis

Peer-reviewed textbook
foundations [12, 15] and proofs in
Sections 2–3.

Plancherel theorem; Paley–Wiener
analyticity of compactly supported
Fourier transforms; Sonine–Bochner–Riesz
identity (6); Poisson integral |J˜µ (z)| ≤ 1;
Watson [15, §7.32] Hankel remainder
bound; harmonic oscillator ODE for
2
Lνn (2πr2 )e−πr .

D14 = 240481298652119696452747684953296091045161, D15 = −1126201963115769026309299758884459507551502,
D16 = 4504569663550135314730005239124951934210199, D17 = −15389541020005619272354827422538831998871881,
D18 = 45179467136298626718664272451239591199235043, D19 = −114249073216364715740830939627690998316362957,
D20 = 249225734774659090678129357995157507161534312, D21 = −469315477160072010596401146344051843971804818,
D22 = 762473682232680828796882201379097848461836887, D23 = −1066912720775487520988079408109168085681685548,
D24 = 1281941171771857943086005709536357524833879715, D25 = −1316565545565794956210919577142950264338694162,
D26 = 1148215645681900419616967974872011147748146583, D27 = −842766526472595269029467115690968698822640940,
D28 = 514196004847233167838940500042265874543068750, D29 = −256357826186117546877517964564997019061572699,
D30 = 101913246433000358782818256352317907204043775, D31 = −31142828014878886817355597263282752447019748,
D32 = 6893296374956043762291886495637716282926117, D33 = −989133747072688243453150920985569126287055,
D34 = 69950056576653576692232214510358256759429.

References
[1] Jean Bourgain, Laurent Clozel, and Jean-Pierre Kahane. Principe d’heisenberg et fonctions
positives. Annales de l’Institut Fourier, 60(4):1215–1232, 2010.
[2] Henry Cohn, Dingding Dong, and Felipe Gonçalves. Sign uncertainty principles and low-degree
polynomials. arXiv preprint arXiv:2210.01684, 2022.
[3] Henry Cohn and Noam Elkies. New upper bounds on sphere packings I. Annals of Mathematics,
157(2):689–714, 2003.
[4] Henry Cohn and Felipe Gonçalves. An optimal uncertainty principle in twelve dimensions
via modular forms. Inventiones Mathematicae, 217(3):799–831, 2019.
[5] Henry Cohn, Abhinav Kumar, Stephen D. Miller, Danylo Radchenko, and Maryna Viazovska.
The sphere packing problem in dimension 24. Annals of Mathematics, 185(3):1017–1033,
2017.

14


[6] Ahram S. Feigenbaum, Peter J. Grabner, and Douglas P. Hardin. Eigenfunctions of the Fourier
transform with specified zeros. Mathematical Proceedings of the Cambridge Philosophical
Society, 171(2):329–360, 2021.
[7] Felipe Gonçalves, Diogo Oliveira e Silva, and João P. G. Ramos. On regularity and mass
concentration phenomena for the sign uncertainty principle. Journal of Geometric Analysis,
31:6080–6101, 2021.
[8] Felipe Gonçalves, Diogo Oliveira e Silva, and João P. G. Ramos. New sign uncertainty
principles. Discrete Analysis, 2023(9):1–46, 2023.
[9] Felipe Gonçalves, Diogo Oliveira e Silva, and Stefan Steinerberger. Hermite polynomials,
linear flows on the torus, and an uncertainty principle for roots. Journal of Mathematical
Analysis and Applications, 451(2):678–711, 2017.
[10] Seewoo Lee. Positive quasimodular forms and the sign uncertainty principle. arXiv preprint
arXiv:2608.15415, 2026.
[11] Mark Patrick Roeling. NeuralCert: certified computational discovery of extremal mathematical
constructions. arXiv preprint arXiv:2609.30296, 2026.
[12] Elias M. Stein and Guido Weiss. Introduction to Fourier Analysis on Euclidean Spaces.
Princeton University Press, 1971.
[13] Tejasvi Singh Tomar. Bounds for the sign uncertainty constant in dimension one. Hexagon
preprint 2611.00484, 2026.
[14] Maryna S. Viazovska. The sphere packing problem in dimension 8. Annals of Mathematics,
185(3):991–1015, 2017.
[15] George Neville Watson. A Treatise on the Theory of Bessel Functions. Cambridge University
Press, 2nd edition, 1944.

15
