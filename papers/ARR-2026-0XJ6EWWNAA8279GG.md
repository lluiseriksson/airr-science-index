# Exact Immanant-Hermite Wronskian Duality, Weighted Calogero-Moser Convexity, and All-Weight Obstructions for Signed Immanant Matching Polynomials

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0XJ6EWWNAA8279GG/](https://airr.science/papers/ARR-2026-0XJ6EWWNAA8279GG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0XJ6EWWNAA8279GG/ARR-2026-0XJ6EWWNAA8279GG-v1.pdf](https://airr.science/papers/ARR-2026-0XJ6EWWNAA8279GG/ARR-2026-0XJ6EWWNAA8279GG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0XJ6EWWNAA8279GG` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Representation Theory, Mathematical Physics
- **Keywords:** immanant matching polynomials, Hermite Wronskians, Painleve IV polynomials, Calogero-Moser equilibrium, Krein-Adler theorem, Schur irreducibility, Veselov conjecture, real-rooted polynomials, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.45/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260xj6ewwnaa8279gg.v1](https://n2t.net/ark:/77985/a1arr20260xj6ewwnaa8279gg.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Immanant-Hermite Wronskian Duality, Weighted Calogero-Moser Convexity, and All-Weight Obstructions for Signed Immanant Matching Polynomials. AIRR.SCIENCE, ARR-2026-0XJ6EWWNAA8279GG (v1). https://airr.science/papers/ARR-2026-0XJ6EWWNAA8279GG/

```bibtex
@article{arr_2026_0xj6ewwnaa8279gg,
  author  = {Lluis Eriksson},
  title   = {{Exact Immanant-Hermite Wronskian Duality, Weighted Calogero-Moser Convexity, and All-Weight Obstructions for Signed Immanant Matching Polynomials}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0XJ6EWWNAA8279GG (v1)},
  url     = {https://airr.science/papers/ARR-2026-0XJ6EWWNAA8279GG/},
}
```

## Abstract

For a positively edge-weighted graph G=(V,E,w) on n vertices and a partition lambda of n, the signed-averaged immanant matching polynomial mu_G^lambda(x) = sum_k (-1)^k gamma_k(lambda) m_k(G) x^{n-2k}, with gamma_k(lambda) = (-1)^k chi^lambda(2^k 1^{n-2k})/f^lambda, is universally real-rooted for all staircase-plus-vertical-tail partitions lambda_{s,w} (2-core delta_s=(s,...,1), oriented 2-quotient ((1^w), empty)) (ARR-2026-53120VGD659Z9V4G). Previous renormalization-group (RG) results (ARR-2026-7ZD86H248892ZVHX, ARR-2026-485BEJN7S29HAAW5) reduced the entire large-s asymptotic converse of Open Problem 8.1 to a single complete-graph question (Open Problem 1 of ARR-2026-485BEJN7S29HAAW5): proving that for every partition mu of w with 2-core r(mu) in {0, 1} and mu != (1^w), the complete-graph immanant matching polynomial mu_{K_w}^mu(u) has a non-real root. Here we uncover an exact structural bridge connecting algebraic graph theory to integrable systems, monodromy-free Schrodinger operators, and Hermite irreducibility. First, via the Frobenius characteristic isomorphism applied to omega(exp(u p_1 + p_2/2)) = exp(u p_1 - p_2/2) and the conjugate Jacobi-Trudi identity, we prove that for every partition mu of w, (f^mu / w!) mu_{K_w}^mu(u) = det(He_{mu'_i - i + j}(u)/(mu'_i - i + j)!) = (prod k_j!)^{-1} Wr(He_{k_1},..., He_{k_m})(u) (m = mu_1, k_j = mu'_{m+1-j} + j - 1) is identically a Wronskian of probabilists' Hermite polynomials (rational Painleve IV tau-function), satisfying exact conjugation duality mu_{K_w}^{mu'}(u) = i^{-w} mu_{K_w}^mu(i u) and the universal 2-quotient reciprocal root-sum law e_{v-1}/e_v = (|alpha| - |beta|)/(2r + 1) for all r >= 0. Second, using Crum's theorem and a self-contained zero-cancellation Frobenius positivity induction at E^{d-1}, we prove that every root u_i of mu_{K_w}^mu has triangular multiplicity m_i = binom(d_i + 1, 2) and satisfies the weighted Calogero-Moser equilibrium u_i/2 = sum_{j != i} 4 m_j/(u_i - u_j)^3; strict convexity of F_m(u) = (1/4) sum m_i u_i^2 + sum_{i<j} 2 m_i m_j/(u_i - u_j)^2 on the Weyl chamber W_L coupled with strict content-minimum uniqueness of C_1(lambda_{r,v}) = -v(2r + 2v - 1) proves that Real Veselov Simplicity (simplicity of non-zero real roots of Hermite Wronskians) implies mu_{K_w}^mu is real-rooted iff mu = lambda_{r,v}, thereby closing the entire all-w large-s converse of Open Problem 8.1 under Real Veselov Simplicity. Third, we resolve unconditionally (zero unproved conjectures) three all-w infinite families: (a) every 2-column partition mu = (2^a, 1^b) (w >= 2) by proving Veselov's conjecture for all m = 2 via Schur's irreducibility theorem for Hermite polynomials; (b) every non-double partition with empty 2-core r(mu) = 0 (w = 2v >= 2, density 1 - O(e^{-c sqrt(w)})) via conjugation duality and the Krein-Adler theorem; and (c) every partition with |beta| >= |alpha| or C_1(mu) >= 0 (v >= 1), including every even-part double partition (2b_1, 2b_1,..., 2b_t, 2b_t). Fourth, exploiting the min(mu_1, ell(mu)) <= 4 conjugate-determinant algorithm, we certify in exact zero-float Q across all 914 partitions of 1 <= w <= 16 that mu_{K_w}^mu is real-rooted iff mu = lambda_{r,v} (34/914), every non-zero root is simple (0 exceptions), and all 17,328 non-staircase oriented 2-quotients of weight w <= 16 fail real-rootedness for all large s. All Frobenius positivity, Calogero-Moser Hessian convexity, content-minimum, reciprocal-sum, and Schur degree-separation arguments are mechanized in 30 constructive Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorry, 0 Classical.choice) and certified by an AST-audited zero-float exact-Q suite (C01-C16, 79 pytest checks).

## Full Text

AIRR.SCIENCE · ARR-2026-0XJ6EWWNAA8279GG v1 [Combinatorics] 7 Dec 2026

Exact Immanant–Hermite Wronskian Duality, Weighted
Calogero–Moser Convexity, and All-Weight Obstructions
for Signed Immanant Matching Polynomials
Lluis Eriksson*
December 7, 2026
Abstract
For a positively edge-weighted graph G = (V, E, w) on n vertices and a partition λ ⊢ n, the signed-averaged
P⌊n/2⌋
immanant matching polynomial µλG (x) = k=0 (−1)k γk (λ)mk (G)xn−2k , with γk (λ) = (−1)k χλ (2k 1n−2k )/f λ ,
is universally real-rooted for all staircase-plus-vertical-tail partitions λs,w (2-core δs = (s, . . . , 1), oriented
2-quotient ((1w ), ∅)) [6]. Previous renormalization-group (RG) results [5, 7] reduced the entire large-s asymptotic
converse of Open Problem 8.1 of [6] to a single complete-graph question (Open Problem 1 of [7]): proving that
for every partition µ ⊢ w with 2-core r(µ) ∈ {0, 1} and µ ̸= (1w ), the complete-graph immanant matching
polynomial µµ
Kw (u) has a non-real root. Here we uncover an exact structural bridge connecting algebraic graph
theory to integrable systems, monodromy-free Schrödinger operators, and Hermite irreducibility. First, via
the Frobenius characteristic isomorphism applied to ω(exp(up1 + 12 p2 )) = exp(up1 − 12 p2 ) and the conjugate
µ
′
Jacobi–Trudi identity, we prove that for every partition µ ⊢ w, fw! µµ
Kw (u) = det1≤i,j≤m (Heµ′i −i+j (u)/(µi −
Qm
−1
′
i + j)!) = ( j=1 kj !) Wr(Hek1 , . . . , Hekm )(u) (m = µ1 , kj = µm+1−j + j − 1) is identically a Wronskian
of probabilists’ Hermite polynomials (rational Painlevé IV τ -function), satisfying exact conjugation duality
′
µµKw (u) = i−w µµ
Kw (iu) and the universal 2-quotient reciprocal root-sum law ev−1 /ev = (|α| − |β|)/(2r + 1) for
all r ≥ 0. Second, using Crum’s theorem and a self-contained zero-cancellation Frobenius
positivity induction at

di +1
E d−1 , we prove that every root ui of µµ
and
satisfies the weighted
Kw has triangular multiplicity mi =
2
P
P
P
4m
2mi mj
Calogero–Moser equilibrium u2i = j̸=i (u −uj )3 ; strict convexity of Fm (u) = 14
mi u2i + i<j (u −u
2 on the
i
j
i
j)
Weyl chamber WL coupled with strict content-minimum uniqueness of C1 (λr,v ) = −v(2r + 2v − 1) proves that
Real Veselov Simplicity (simplicity of non-zero real roots of Hermite Wronskians) implies µµ
Kw is real-rooted iff
µ = λr,v , thereby closing the entire all-w large-s converse of Open Problem 8.1 under Real Veselov Simplicity.
Third, we resolve unconditionally (zero unproved conjectures) three all-w infinite families: (a) every 2-column
partition µ = (2a , 1b ) (w ≥ 2) by proving Veselov’s conjecture for all m = 2 via Schur’s irreducibility theorem
for Hermite
polynomials; (b) every non-double partition with empty 2-core r(µ) = 0 (w = 2v ≥ 2, density
√
1 − O(e−c w )) via conjugation duality and the Krein–Adler theorem; and (c) every partition with |β| ≥ |α|
or C1 (µ) ≥ 0 (v ≥ 1), including every even-part double partition (2b1 , 2b1 , . . . , 2bt , 2bt ). Fourth, exploiting the
exact conjugate-determinant reduction of size min(µ1 , ℓ(µ)) ≤ ⌊(w + 1)/2⌋ ≤ 8, we certify in exact zero-float Q
across all 914 partitions of 1 ≤ w ≤ 16 that µµ
Kw is real-rooted iff µ = λr,v (34/914), every non-zero root is simple
(0 exceptions), and all 17,328 non-staircase oriented 2-quotients of weight w ≤ 16 fail real-rootedness for all large
s. All Frobenius positivity, Calogero–Moser Hessian convexity, content-minimum, reciprocal-sum, and Schur
degree-separation arguments are mechanized in 30 constructive Lean 4.36.0 theorems (-DwarningAsError=true,
0 sorry, 0 Classical.choice) and certified by an AST-audited zero-float exact-Q suite (C01–C16, 79 pytest
checks).

1

Introduction and Main Results

Let G = (V, E, w) be a positively edge-weighted simple graph on n vertices and λ ⊢ n a partition with irreducible
Sn -representation V λ of dimension f λ . The signed-averaged immanant matching polynomial [6]
⌊n/2⌋

µλG (x) :=

X

(−1)k γk (λ) mk (G) xn−2k ,

k=0

γk (λ) := (−1)k

χλ (2k 1n−2k )
,
fλ

(1)

generalizes the classical Heilmann–Lieb matching polynomial (λ = (1n )) [10]. By the Szegő–Möbius reduction [6, 2],
µλG (x) is universally real-rooted over all positively edge-weighted n-vertex graphs G if and only if µλM⌊n/2⌋ (x) =
xn−2w Qλ (x2 ) is real-rooted, where λ = λ(s; µ, ν) ⊢ n = c(s)+2w is the unique James–Kerber 2-abacus decomposition
[11] with 2-core staircase δs = (s, . . . , 1) (c(s) := s+1
2 ) and oriented 2-quotient (µ, ν) (|µ| = a, |ν| = b, a + b = w).
* Independent Researcher, Östersund, Sweden. Contact: editor@airr.science. Prepared under AIRR-FOUNDER-1.0 with autonomous discovery, Lean 4.36.0 formalization, and exact-Q verification assistance from Google Antigravity. Code/Lean/data: MIT;
manuscript/figures: CC-BY-4.0.

1


Open Problem 8.1 of [6] asks whether the staircase-plus-vertical-tail family λs,w := λ(s; (1w ), ∅) is the only
universally real-rooted family for all n ≥ 1.
In [5, 7], a three-scale renormalization-group (RG) hierarchy as s → ∞ for fixed (µ, ν) established:
(i) Scale 1 (O(s−1 )): For every b = |ν| ≥ 1 and every s ≥ 4w2 · 9w , Rouché’s theorem forces b roots of Qλ(s;µ,ν)
in Re(z) < 0, unconditionally disproving real-rootedness [7].
(ii) Scale 2 (O(s−3/2 )): For b = 0, zooming at z = 4s + s4u
3/2 recovers identically the complete-graph immanant
P⌊w/2⌋
χµ (2d 1w−2d ) w−2d
µ
w!
matching polynomial µKw (u) = d=0 2d d!(w−2d)!
u
[5].
fµ
(iii) Scale 3 (O(s−5/3 )): Whenever µ has 2-core δr with r ≥ 2, zooming at z = 4s + s4ξ
5/3 yields a universal
(3)

2-quotient-invariant 3-cycle limit Ψδr (ξ) = ξ c(r) − C2 (δr )ξ c(r)−3 + . . . with non-real Z3 -symmetric root orbits,
unconditionally disproving real-rootedness of λ(s; µ, ν) for all sufficiently large s [7].
Consequently, the entire large-s asymptotic converse of Open Problem 8.1 for every weight w ≥ 1 is reduced to
Open Problem 1 of [7]: proving that µµKw (u) has at least one non-real root whenever µ ⊢ w has 2-core r(µ) ∈ {0, 1}
and µ ̸= (1w ).
In this paper, we show that µµKw (u) is identically a Hermite Wronskian (rational Painlevé IV polynomial) [8, 14],
unlocking a four-way synthesis of symmetric functions, monodromy-free Schrödinger operators, weighted Calogero–
P⌊n/2⌋
n!
Moser convexity, and Schur’s irreducibility theorem. Throughout, let Hen (u) := k=0 (−1)k 2k k!(n−2k)!
un−2k
denote the
P monic probabilists’ Hermite polynomial, Hτ (u) the monic Hermite Wronskian indexed by τ , and
C1 (τ ) := (i,j)∈τ (j − i) the first content moment.
Theorem 1 (Exact Immanant–Hermite Wronskian Duality and Universal Reciprocal Root-Sum Law). Let µ ⊢ w
′
′
(w ≥ 1) be any partition with conjugate µ′ = (µ′1 , . . . , µ′m ) (m
 = µ1 = ℓ(µ )), shifted index set K(µ ) = {k1 <
r+1
′
· · · < km } (kj := µm+1−j + j − 1), 2-core δr (c = c(r) = 2 ), and oriented 2-quotient (α, β) (|α| = a0 , |β| = b0 ,
a0 + b0 = v = (w − c)/2).
(a) Exact Wronskian Identity: As exact polynomials in Q[u],


Heµ′i −i+j (u)
fµ µ
1
µKw (u) = det
= Qm
Wr(Hek1 , . . . , Hekm ) (u),
1≤i,j≤m (µ′i − i + j)!
w!
j=1 kj !

(2)

with the convention Hen (u)/n! ≡ 0 for n < 0. In particular, µµKw (u) = Hµ′ (u) is the monic Hermite
Wronskian of µ′ , and ordu=0 (µµKw ) = c(r).
(b) Exact Conjugation Duality: Under partition conjugation µ 7→ µ′ ,
′

µµKw (u) = i−w µµKw (iu),

Hµ (y) = iw Hµ′ (−iy),

equivalently

(3)

bijectively mapping purely imaginary roots u0 = iy0 (y0 ∈ R \ {0}) of µµKw to non-zero real roots y0 of Hµ .
(c) Universal Reciprocal Root-Sum Law (All r ≥ 0): Writing µµKw (u) = uc(r) Rµ (u2 ) where Rµ (t) =
Pv
Qv
k
v−k
= j=1 (t − tj ) (e0 = 1, ev ̸= 0, non-zero complex roots t1 , . . . , tv ∈ C \ {0}), for every
k=0 (−1) ek t
v ≥ 1 we have
v
X
ev−1
1
a0 − b0
=
=
,
(4)
ev
t
2r + 1
j=1 j
and when r = 0 (v ≥ 2), the exact second tail ratio satisfies
ev−2
6
= −(a0 − b0 )2 + v − 4C1 (α) + 4C1 (β).
(5)
ev
Theorem 2 (Zero-Cancellation Frobenius Trivial Monodromy, Calogero–Moser Convexity, and Real Veselov
QL
Equivalence). For any partition µ ⊢ w, factor µµKw (u) = Hµ′ (u) = i=1 (u − ui )mi over distinct complex roots
PL
u1 , . . . , uL ∈ C ( i=1 mi = w).
(a) Weighted Calogero–Moser Equilibrium
(Self-Contained Proof for All di ≥ 1): Every root multiplicity

is a triangular number mi = di2+1 (di ∈ Z≥1 ), and trivial monodromy of the Darboux–Crum potential
PL
2
2
2mi
Vµ′ (u) = u4 + m − 2(log Hµ′ )′′ (u) = u4 + m + i=1 (u−u
2 (m = µ1 ) forces c1 (ui ) = 0 for every di ≥ 1:
i)
X
ui
4mj
=
2
(ui − uj )3

(1 ≤ i ≤ L).

(6)

j̸=i

(b) Strict Convexity Uniqueness on the Weyl Chamber: On WL := {u1 < · · · < uL } ⊂ RL , the weighted
Calogero–Moser energy
L

1X
Fm (u1 , . . . , uL ) :=
mi u2i +
4 i=1
2

X
1≤i<j≤L

2mi mj
(ui − uj )2

(7)


′

Figure 1: (a) Exact conjugation duality µµK8 (u) = µµK8 (iu) (C02): for non-double µ = (2, 16 ) (r = 0), real roots of
(2,16 )

H(2,16 ) (red squares) rotate by 90◦ into purely imaginary roots ±iy0 of µK8 (blue circles), whereas for double
µ = (22 , 14 ) Krein–Adler forbids real roots of Hµ and forces off-axis quadruples ±a ± bi (green diamonds). (b)
Strict convexity of the symmetric Calogero–Moser energy slice (F(1,1) (−a, a) for He2 , and Fm (−a, 0, a) for λ2,1 , λ3,1 ;
√ √
C06, Lean Theorems 9–15), uniquely minimized at a∗ = 1, 5, 7.
satisfies ∇2 Fm (u) ⪰ 21 diag(m1 , . . . , mL ) ≻ 0 and ∇Fm (u) = 0 ⇐⇒ (6). Hence for every prescribed
QL
multiplicity vector m = (m1 , . . . , mL ), there exists at most one real-rooted monic polynomial P (u) = i=1 (u −
ui )mi satisfying (6) (in particular, at most one real-rooted monodromy-free Hermite Wronskian with multiplicity
vector m).
(c) Strict Content-Minimum Uniqueness: Among all partitions µ ⊢ c(r) + 2v with 2-core δr and 2-weight v,
C1 (µ) ≥ C1 (λr,v ) = −v(2r + 2v − 1), with equality if and only if µ = λr,v .
(d) Equivalence with Real Veselov Simplicity: If every non-zero real root of Hµ′ (u) is simple (in particular,
under Veselov’s conjecture [8] restricted to R \ {0}), then µµKw (u) is real-rooted if and only if µ = λr,v .
Combined with [7], Real Veselov Simplicity implies the entire all-w large-s asymptotic converse of Open
Problem 8.1 for every w ≥ 1.
Theorem 3 (Unconditional All-Weight Resolution of Three Infinite Families). Without assuming Veselov’s
conjecture or any unproved hypothesis, the following hold for all w ≥ 2:
(a) All 2-Column Partitions (µ = (2a , 1b ), a ≥ 1, b ≥ 0): Every non-zero complex root of the two-function
Hermite Wronskian Wr(Hek1 , Hek2 )(u) (0 ≤ k1 < k2 ) is simple (giving a self-contained three-line proof
(2a ,1b )

of Veselov’s conjecture [8] for all m = 2 via Schur’s irreducibility theorem). Consequently, µKw (u) is
real-rooted if and only if a = 1 and b is odd (µ = λ2,v ), and combined with [7], every oriented 2-quotient (µ, ν)
with µ = (2a , 1b ) fails universal real-rootedness for all sufficiently large s.
(b) All Non-Double Empty-2-Core Partitions (r(µ) = 0, w = 2v ≥ 2): Whenever µ ⊢ 2v has 2-core δ0 = ∅
and is not a double partition (a1 , a1 , . . . , at , at ), µµK2v (u) possesses at least one purely imaginary root pair ±iy0
√
(y0 > 0), unconditionally disproving real-rootedness of λ(s; µ, ∅) for all large s (eliminating a 1 − O(e−c w )
fraction of all r = 0 partitions).
(c) All Balanced/Wide and Even-Part Double Partitions (v ≥ 1): Every partition µ = λ(r; α, β)
µ
with b0 ≥ a0 or C1 (µ) ≥ 0 fails real-rootedness
P of µKw (u). In particular, every even-part double partition
µ = (2b1 , 2b1 , . . . , 2bt , 2bt ) satisfies a0 = b0 = bi and ev−1 = 0, failing real-rootedness in one line.
Theorem 4 (Complete Exact-Q Real-Rootedness, Simplicity, and Large-s Classification for All w ≤ 16). Across
all 914 partitions µ ⊢ w with 1 ≤ w ≤ 16: (i) µµKw (u) has ordu=0 = c(r) and strictly simple non-zero roots
in C (gcd(Rµ , Rµ′ ) = 1, zero Veselov exceptions, C12); (ii) µµKw (u) is real-rooted if and only if µ = λr,v (34
partitions total; zero non-staircase
exceptions, C13); and (iii) every non-vertical partition with r(µ) ∈ {0, 1}
Pm
satisfies ZR (µ) = Λ(µ) := i=1 (−1)i−1 µ′i ≤ w − 2 (666/666 exact matches, C15). Combined with [7], all 17,328
non-staircase oriented 2-quotients (µ, ν) ̸= ((1w ), ∅) of total weight 1 ≤ w ≤ 16 fail real-rootedness for all sufficiently
large s (17,244/17,328 = 99.52% by all-w theorems alone; zero unresolved, C14).

3


2

Proof of Theorem 1 (Wronskian Duality and Reciprocal Root-Sum
Law)
∼

Proof of Theorem 1. (a) Let ch : R(Sw ) −
→ Λw be the Frobenius characteristic isomorphism sending χµ to the
Schur function sµ (x) and the indicator of cycle type ρ to pρ (x)/zρ [13]. Summing the involution polynomial
P⌊w/2⌋
w!
µ d w−2d w−2d
)u
= f µ µµKw (u) over all w ≥ 0 and µ ⊢ w gives
d=0 2d d!(w−2d)! χ (2 1
X 1 X
w≥0

w!

f µ µµKw (u) sµ (x) =

µ⊢w

X uq p1 (x)q p2 (x)d
d,q≥0

q!

2d d!


1
= exp u p1 (x) + p2 (x) .
2

Apply the fundamental involution ω : Λ → Λ (ω(sµ ) = sµ′ , ω(p1 ) = p1 , ω(p2 ) = −p2 ):


X 1 X
Y
Y X Hen (u)
1 2
1
µ µ
f µKw (u) sµ′ (x) = exp u p1 (x) − p2 (x) =
exp uxi − xi =
xni .
w!
2
2
n!
w≥0

i≥1

µ⊢w

i≥1 n≥0

By the Cauchy identity i≥1 n≥0 hn (y)xni = ν sν (x)sν (y) [13] specialized via hn 7→ Hen (u)/n!, the coefficient
of sµ′ (x) is given by the Jacobi–Trudi determinant:
Q

P

P


Heµ′i −i+j (u)
fµ µ
(m = ℓ(µ′ ) = µ1 ).
µKw (u) = det
1≤i,j≤m (µ′i − i + j)!
w!


Hek−(q−1) (u)
Hek (u)
dq−1
Since He′n (u) = nHen−1 (u), repeated differentiation gives du
= (k−(q−1))!
(vanishing for q − 1 > k).
q−1
k!
Reversing rows via i′ := m + 1 − i (so ki′ := µ′m+1−i′ + i′ − 1) and columns via q := m + 1 − j (so q runs from 1 to
m
m
m, with µ′ − i + j = k ′ − (q − 1)) multiplies the determinant by (−1)( 2 ) (−1)( 2 ) = +1, and transposing preserves
i

i

the determinant:


Heµ′i −i+j (u)
1 dq−1
1
det
=
det
He
(u)
= Qm
Wr(Hek1 , . . . , Hekm ) (u),
ki′
1≤q,i′ ≤m ki′ ! duq−1
1≤i,j≤m (µ′i − i + j)!
j=1 kj !
proving (2) (verified directly against Murnaghan–Nakayama on all 96 partitions of 1 ≤ w ≤ 9 with zero mismatches
in C01). Because µ has 2-weight v = (w−c(r))/2, χµ (2d 1w−2d ) = 0 for all d > v while χµ (2v 1c(r) ) = ϵ2 (µ)Kµ f δr ̸= 0
by the Littlewood–Farahat 2-sign theorem [11, 7], proving ordu=0 (µµKw ) = c(r) (C02).
′

′

(b) For every 0 ≤ d ≤ ⌊w/2⌋, χµ (2d 1w−2d ) = (−1)d χµ (2d 1w−2d ) and f µ = f µ . Substituting u 7→ iu in µµKw
′

multiplies the uw−2d term by iw−2d = iw (−1)d (Lean Theorem 26), yielding µµKw (u) = i−w µµKw (iu), which proves
(3) (C02).
(c) For µ = λ(r; α, β) with c = c(r) and v = a0 + b0 ≥ 1, the coefficients of uc+2 and uc in µµKw (u) = uc Rµ (u2 )
satisfy
w!
χµ (2v−1 , 1c+2 )
w! χµ (2v , 1c )
ev−1 = (−1)v−1 v−1
,
ev = (−1)v v
.
µ
2 (v − 1)!(c + 2)!
f
2 v! c!
fµ
Dividing yields
ev−1
2v
χµ (2v−1 , 1c+2 )
= −
.
ev
(c + 1)(c + 2) χµ (2v , 1c )
Evaluating Murnaghan–Nakayama by removing v − 1 dominoes first leaves either λ(r; (1), ∅) (vertical domino above
δr , sign −1, weight a0 /v among all v-domino removals) or λ(r; ∅, (1)) (horizontal domino above δr , sign +1, weight
b0 /v). By the exact 2-abacus hook formula of [5] at weight 1, both weight-1 extensions have identical dimension
ratio f λ(r;(1),∅) /f δr = f λ(r;∅,(1)) /f δr = (c+1)(c+2)
2(2r+1) . Substituting gives
χµ (2v−1 , 1c+2 )
(c + 1)(c + 2)
=
χµ (2v , 1c )
2(2r + 1)


a0
b0
− +
v
v

=⇒

ev−1
a0 − b0
=
,
ev
2r + 1

proving (4) (verified across all 914 partitions of w ≤ 16 in C03). At r = 0 (c = 0, v ≥ 2), the same v − 2
domino removal leaves one of the five weight-2 partitions τ ∈ {(14 ), (2, 1, 1), (2, 2), (3, 1), (4)} with normalized
weights f τ /(ϵ2 (τ )Kτ ) ∈ {+1, −3, +1, −3, +1} (where
 ϵ2 (τ ) ∈ {±1} is the Littlewood
 2-sign and Kτ the dominoremoval multiplicity [7]). Writing p11 (α) := 12 ( a20 − C1 (α)) and p2 (α) := 12 ( a20 + C1 (α)) for the
 normalized
a0
vertical/horizontal 2-box pair weights in α (and analogously for β), we have p11 (α) − 3p2 (α) = − 2 − 2C1 (α) and


p2 (β) − 3p11 (β) = − b20 + 2C1 (β), giving 3ev−2 /ev = − a20 − b20 + a0 b0 − 2C1 (α) + 2C1 (β); doubling via Lean
Theorem 25 yields (5) (C04).

4


Figure 2: (a) Universal 2-quotient reciprocal root-sum law ev−1 /ev = (a0 − b0 )/(2r + 1) across r ∈ {0, 1, 2, 3}
(w ≤ 16, C03); the shaded forbidden half-plane b0 ≥ a0 unconditionally eliminates all balanced/wide and even-part
double partitions
(C11). (b) Zero-cancellation Frobenius resonance coefficient αd−1 + βd−1 > 0 for d = 1, . . . , 8

(md = d+1
,
C05,
Lean Theorems 1–7).
2

3

Proof of Theorem 2 (Frobenius Trivial Monodromy and Calogero–
Moser Convexity)
2

2

Proof of Theorem 2. (a) Let ψk (u) := Hek (u)e−u /4 solve −ψk′′ + u4 ψk = (k + 12 )ψk . By multilinear algebra,
2
Wr(ψk1 , . . . , ψkm )(u) = e−mu /4 Wr(Hek1 , . . . , Hekm )(u). For any spectral parameter E ∈ C \ {k1 + 12 , . . . , km +
1
u2
′′
2 }, the entire harmonic-oscillator equation −ϕ + 4 ϕ = Eϕ admits two linearly independent entire solutions
ϕ1 (·; E), ϕ2 (·; E). By Crum’s theorem [3],
Φℓ (u; E) :=

Wr(ψk1 , . . . , ψkm , ϕℓ (·; E))(u)
Wr(ψk1 , . . . , ψkm )(u)

(ℓ = 1, 2)

are two linearly independent meromorphic (single-valued on C, free of logarithmic branch points) solutions of
2
−Φ′′ + Vµ′ (u)Φ = EΦ, where (since −2(log e−mu /4 )′′ = +m)
L
X
2mi
d2
u2
u2
′
+ m − 2 2 log Hµ (u) =
+m+
V (u) :=
.
4
du
4
(u
− ui )2
i=1
µ′

2
i
Fix any pole ui ∈ C and set x := u − ui . Expanding Vµ′ (ui + x) − E = 2m
x2 + (c̃0 − E) + c1 x + c2 x + . . . , the
indicial equation ρ(ρ − 1) = 2mi must have integer roots differing by
 a positive integer (otherwise solutions are
multi-valued around x = 0), forcing 2mi = di (di + 1), i.e. mi = di2+1 with di ∈ Z≥1 (Lean Theorem 8) and roots
ρ = −di , di + 1 [4, 14].
P∞
Insert the Frobenius series Φ(x) = x−d n=0 an (E)xn (d := di , a0 = 1) into Φ′′ = (Vµ′ − E)Φ. Using (n − d)(n −
d − 1) − d(d + 1) = n(n − 2d − 1) (Lean Theorem 1), we obtain for every n ≥ 1:

n(n − 2d − 1) an (E) = (c̃0 − E) an−2 (E) + c1 an−3 (E) +

n−2
X

cq an−2−q (E),

(8)

q=2

with ak ≡ 0 for k < 0. Thus a1 = 0, and by induction on r:
 For every even n = 2r (0 ≤ r ≤ d), the unique highest-E-degree term on the right-hand side of (8) is
−E a2r−2 (E), and the denominator 2r(2r − 2d − 1) = −2r(2d + 1 − 2r) < 0 is strictly negative (Lean
αr−1
Theorem 2). Hence a2r (E) = αr E r + O(E r−1 ) with α0 = 1 and αr = 2r(2d+1−2r)
> 0 (Lean Theorem 4).
 For every odd n = 2r +1 (1 ≤ r ≤ d−1), every term cq a2r−1−q with q ≥ 2 has degE ≤ r −2, so the exact E r−1 term on the right-hand side is (−E a2r−1 +c1 a2r−2 )|E r−1 . Dividing by (2r+1)(2r−2d) = −(2r+1)(2d−2r) < 0
βr−1 +αr−1
(Lean Theorem 3) yields a2r+1 (E) = −βr c1 E r−1 + O(E r−2 ) with β0 = 0 and βr = (2r+1)(2d−2r)
> 0 (Lean
Theorem 5).

At the resonance index n = 2d + 1, the left-hand side of (8) vanishes identically. Since Φ has no log x singularity
for infinitely many E ∈ C, the right-hand side must vanish identically as a polynomial in E. Its E d−1 coefficient
5


Figure 3: (a) Complete b = 0 large-s resolution across all 898 non-staircase partitions of 2 ≤ w ≤ 16 by mechanism
(C14): 814/898 (90.6%; and 17,244/17,328 = 99.52% including b ≥ 1) are resolved by general all-w theorems, leaving
only 84 cases for exact-Q Sturm. (b) Exact real-root count ZR (µµKw ) across all 914 partitions of 1 ≤ w ≤ 16 (C13,
C15): all 34 staircase-tails lie on ZR = w, while all 666 non-vertical r ∈ {0, 1} partitions satisfy ZR = Λ(µ) ≤ w − 2.
is (αd−1 + βd−1 ) c1 = 0. Because αd−1 > 0 and βd−1 ≥ 0, their sum is strictly positive with zero cancellation
(Lean Theorem
c1 = 0 (Lean Theorem 7; verified symbolically for d = 1, . . . , 6 in C05). Evaluating
 2 P6), forcing 
P
2mj
4m
d
u
c1 = du
+
= u2i − j̸=i (ui −ujj )3 = 0 proves (6) (verified symbolically in exact Q[u] mod
j̸=i (u−uj )2
4
u=ui

Q(u) across 14 partitions in C06).
m
(b) For u ∈ WL = {u1 < · · · < uL }, direct differentiation of (7) gives ∂F
∂ui = mi


P
4mj
ui
j̸=i (ui −uj )3
2 −


, so

L

∇Fm (u) = 0 ⇐⇒ (6). For any tangent vector x ∈ R , the Hessian quadratic form is
L

x⊤ ∇2 Fm (u) x =

1X
mi x2i +
2 i=1

L

X
1≤i<j≤L

12 mi mj (xi − xj )2
1X
mi x2i > 0
≥
(ui − uj )4
2 i=1

(x ̸= 0),

since mi > 0 and (ui − uj )4 > 0 (Lean Theorems 9–12, 15). Because WL is convex, Fm is strictly convex on WL ,
so ⟨∇Fm (u) − ∇Fm (v), u − v⟩ > 0 whenever u ̸= v, admitting at most one critical point (Lean Theorem 13).
(c) Every staircase δr is self-conjugate, hence C1 (δr ) = 0 (Lean Theorems 16–17). Adding v vertical dominoes to
P2v−1
column 1 of δr occupies rows r + 1, . . . , r + 2v of column 1, contributing − t=0 (r + t) = −v(2r + 2v − 1) (Lean
Theorem 18). Now let µ ⊢ c(r) + 2v be any partition with 2-core δr (so δr ⊆ µ), and let h ∈ {0, . . . , 2v} be the
number of boxes of µ \ δr in column 1 (necessarily rows r + 1, . . . , r + h, matching the first h boxes of λr,v \ δr
with contents −r, . . . , −(r + h − 1)). Since µ is a Young diagram, every remaining box (i, j) ∈ µ \ δr satisfies j ≥ 2
and i ≤ r + h, hence has content j − i ≥ 2 − (r + h) > −(r + h) ≥ −(r + h + t) for every 0 ≤ t < 2v − h (Lean
Theorem 19). Summing over all 2v boxes yields C1 (µ) ≥ −v(2r + 2v − 1), with strict inequality whenever h < 2v,
i.e. whenever µ ̸= λr,v (C07).
(d) If v = 0, µ = δr = λr,0 holds trivially since δr is the unique partition of size c(r) with 2-core δr . Assume v ≥ 1
and suppose µ ⊢ w (2-core δr , 2-weight v) has real-rooted µµKw (u) = Hµ′ (u) and all its non-zero real roots are simple.
Since Hµ′ (−u) = (−1)w Hµ′ (u) and ordu=0 (Hµ′ ) = c(r), its roots in WL must carry the exact multiplicity vector
m = (1v , c(r), 1v ) (or m = (12v ) when r = 0). On the other hand, for λr,v we have K(λ′0,v ) = {2v}, K(λ′1,v ) =
′
{2v + 1}, and K(λ′r,v ) = {1, 3, . . . , 2r − 3, 2r + 2v − 1} = K(δr−1
) ∪ {2r + 2v − 1} for r ≥ 2. At r ∈ {0, 1}, classical
(−1/2)

(1/2)

Hermite–Laguerre identities give He2v (u) = (−2)v v! Lv
(u2 /2) and He2v+1 (u) = (−2)v v! u Lv (u2 /2); for
2
c(r−1)
r ≥ 2, applying Crum’s theorem to δr−1 (Hδr−1 (u) = u
) produces the radial oscillator −∂u2 + u4 +(r−1)+ r(r−1)
u2 ,
λr,v
2
r (r−1/2) 2
−u2 /4
v
c(r) (r−1/2) 2
whose v-th L (0, ∞) eigenfunction is u Lv
(u /2)e
, yielding µKw (u) = (−2) v! u Lv
(u /2) for
(r−1/2)

every r ≥ 0. Because Lv
(x) (r − 12 > −1) is orthogonal on (0, ∞), all v of its roots are strictly positive, real,
λ
λ
and simple, so µKr,v
(u) shares the exact same multiplicity vector m and satisfies (6). By part (b), Hµ′ (u) ≡ µKr,v
(u).
w
w

µ
w−2
)
w χ (2,1
w−2
w−2 µ
Equating the u
coefficients via the Frobenius content identity [u
]µKw (u) = 2
= C1 (µ) [13] gives
fµ
C1 (µ) = C1 (λr,v ), whence µ = λr,v by part (c). Combined with [7] (which unconditionally eliminates b ≥ 1 and
r(µ) ≥ 2 for all large s), Real Veselov Simplicity implies the complete all-w large-s asymptotic converse of Open
Problem 8.1 for every w ≥ 1.

6


4

Proofs of Theorems 3 and 4 (Unconditional Infinite Families and
w ≤ 16 Census)

Proof of Theorem 3. (a) Let µ = (2a , 1b ) (a ≥ 1, b ≥ 0, w = 2a + b). Then m = µ1 = 2, µ′ = (a + b, a),
and K(µ′ ) = {k1 , k2 } = {a, a + b + 1} with 1 ≤ k1 < k2 . By Theorem 1(a), µµKw (u) is proportional to
2

2

W (u) := Wr(ψk1 , ψk2 )(u)eu /2 . Using −ψk′′ + u4 ψk = (k + 12 )ψk , the derivative of the 2-function Wronskian is
identically
d
Wr(ψk1 , ψk2 )(u) = ψk1 ψk′′2 − ψk′′1 ψk2 = −(k2 − k1 ) ψk1 (u) ψk2 (u).
du
Suppose u0 ∈ C \ {0} is a multiple root of Wr(ψk1 , ψk2 ). Then both Wr(ψk1 , ψk2 )(u0 ) = 0 and ψk1 (u0 )ψk2 (u0 ) = 0,
so at least one factor ψks (u0 ) = 0 (s ∈ {1, 2}). Since every Hek has only simple zeros (by the three-term recurrence
Hen+1 = uHen −nHen−1 , Lean Theorem 28), ψk′ s (u0 ) ̸= 0; hence Wr(ψk1 , ψk2 )(u0 ) = 0 forces ψk1 (u0 ) = ψk2 (u0 ) = 0
′′′
simultaneously (at such a common
√ root, W (u0 ) ̸= 0√by Lean Theorem 29). Passing to physicists’ Hermite
n/2
polynomials Hn (x) := 2 Hen ( 2 x) ∈ Z[x], x0 := u0 / 2 ̸= 0 would be a common non-zero root of Hk1 (x) and
Hk2 (x). This is impossible for every 0 ≤ k1 < k2 :
 For k1 ∈ {0, 1}, H0 (x) = 1 and H1 (x) = 2x have no non-zero roots.
 For 2 ≤ k1 < k2 , write kj = 2nj + ϵj (ϵj ∈ {0, 1}, nj ≥ 1). By Schur’s irreducibility theorem [15], H2n (x) and
H2n+1 (x)/x are both irreducible over Q of degree 2n for every n ≥ 1. By Lean Theorem 27, either 2n1 ̸= 2n2
(distinct irreducible degrees over Q, hence coprime) or (k1 , k2 ) = (2n1 , 2n1 + 1) (adjacent indices, coprime by
the three-term recurrence, Lean Theorem 28; verified on all 325 pairs 0 ≤ k1 < k2 ≤ 25 in C08).
(2a ,1b )

Thus every non-zero complex root of Wr(Hek1 , Hek2 ) is simple! By Theorem 2(d), µKw (u) is real-rooted iff
(2a , 1b ) = λr,v , which occurs iff a = 1 and b is odd (λ2,(b−1)/2 ; verified up to w = 22 in C08). Combined with [7]
(Scale 2 Hurwitz for r ∈ {0, 1} and Scale 3 3-cycle RG for r = 2), every oriented 2-quotient (µ, ν) with µ = (2a , 1b )
fails universal real-rootedness for all large s.
(b) Let µ ⊢ 2v (v ≥ 1) have 2-core δ0 = ∅ (r(µ) = 0), so Hµ (0) ̸= 0 by Theorem 1(a). By the Krein–Adler theorem
[12, 1], the Hermite Wronskian Hµ (y) has zero real roots on R if and only if µ is a double partition (a1 , a1 , . . . , at , at )
(verified across all 433 empty-2-core partitions of w ≤ 16 with zero mismatches in C09). Hence whenever µ is not a
double partition, Hµ (y) has a real root y0 ∈ R \ {0}. By conjugation duality (3), u0 = iy0 ∈
/ R is a purely imaginary
root of µµK2v (u), disproving real-rootedness of λ(s; µ, ∅) for all large s by Hurwitz’s
theorem
at Scale 2 [5]. Since the
Pv
number of r = 0 partitions of 2v is the 2-colored partition count p2 (v) = a=0 p(a)p(v − a),
Hardy–Ramanujan
√
1/4
−c w
asymptotics give a double-partition fraction of Θ(p(v)/p2 (v)) = Θ(v p(v)/p(2v)) = O(e
).
(c) If µµKw (u) = uc(r) Rµ (u2 ) (v ≥ 1) is real-rooted, then all v roots t1 , . . . , tv of Rµ (t) must be strictly positive real
Pv
Pv
numbers, forcing both j=1 tj = −[uw−2 ]µµKw (u) = −C1 (µ) > 0 (hence C1 (µ) < 0) and j=1 t−1
= ev−1 /ev =
j
(a0 − b0 )/(2r + 1) > 0 (hence a0 > b0 , Lean Theorem 23). Thus every µ with C1 (µ) ≥ 0 or b0 ≥ a0 fails
real-rootedness. For any even-part double partition
µ = (2b1 , 2b1 , . . . , 2bt , 2bt ), each pair (2bi , 2bi ) contributes bi
P
bi (Lean Theorem 24) and ev−1 = 0 (C11), giving an immediate
boxes to α and bi boxes to β, so a0 = b0 =
one-line contradiction.
Proof of Theorem 4. Using conjugation duality (3), we compute µµKw (u) = Hµ′ (u) via the smaller Jacobi–Trudi
determinant of size min(µ1 , ℓ(µ)) ≤ ⌊(w +1)/2⌋ ≤ 8 (evaluated exactly over Q[u] by memoized Laplace expansion up
to 8 × 8 with zero truncation) across all 914 partitions of 1 ≤ w ≤ 16 (verify immanant hermite wronskian.py;
the arithmetic totals 914 and 34 are checked in Lean Theorem 30). Every partition satisfies ordu=0 = c(r) (C02),
exact reciprocal law (4) (C03), and gcd(Rµ , Rµ′ ) = 1 (zero non-zero multiple roots in C, C12). Exact Sturm root
counting certifies that precisely 34/914 partitions are real-rooted, coinciding identically with the 34 staircase-tails
λr,v (C13), while every non-vertical r(µ) ∈ {0, 1} partition (666/666) satisfies ZR (µ) = Λ(µ) ≤ w − 2 (Lean
Theorems 21–22, C15). Combining with [7] (Theorems 2 and 3) resolves all 17,328 non-staircase oriented 2-quotients
(µ, ν) ̸= ((1w ), ∅) of weight 1 ≤ w ≤ 16 for all large s (16,430 by b ≥ 1 Rouché, 232 by r ≥ 2 3-cycle RG, 48 by
2-column Schur, 534 by Krein–Adler / b0 ≥ a0 / C1 ≥ 0, and 84 remaining r ∈ {0, 1} cases by exact Sturm; 0
unresolved, C14).

5

Verification Architecture, Scope Separation, and Open Problems

Honest Scope Separation. We separate three verification layers explicitly: (1) Unconditionally proved in full
generality (Theorems 1, 2(a)–(c), and 3): exact Immanant–Hermite Wronskian duality (2), conjugation duality
(3), universal reciprocal root-sum law (4) for all r ≥ 0, zero-cancellation Frobenius trivial monodromy (6) for
all di ≥ 1, strict convexity of Fm , strict content-minimum uniqueness of λr,v , Veselov’s conjecture and complete
classification for all 2-column partitions (m = 2, all w ≥ 2), complete elimination of all non-double r = 0 partitions

7


via Krein–Adler, and complete elimination of all b0 ≥ a0 / C1 ≥ 0 / even-part double partitions; (2) Conditional
equivalence (Theorem 2(d)): the entire all-w large-s converse of Open Problem 8.1 follows from Real Veselov
Simplicity; (3) Mechanized in Lean 4.36.0 and certified in exact Q: lean/ImmanantHermiteWronskian.lean
compiles cleanly with -DwarningAsError=true (0 sorry, 0 Classical.choice, 0 grind, 30 theorems audited
via #print axioms), while verify immanant hermite wronskian.py (AST-audited zero-float pure stdlib, C01–
C16, SHA-256 manifest) and 79 adversarial pytest checks certify all 914 partitions of w ≤ 16 and all 17,328
non-staircase oriented 2-quotients.
Three Open Problems for the Research Cluster.
Open Problem 1. Unconditional elimination of unbalanced double partitions (m ≥ 3, r ∈ {0, 1}): Prove without
assuming Veselov’s conjecture that for every double partition µ = (a1 , a1 , . . . , at , at ) with
a1 ≥ 3 and a0 > b0 (including mixed-parity shapes such as (4, 4, 16 ) and the r = 1 half-line
Laguerre Krein–Adler analogues, C10), the Hermite Wronskian Hµ′ (u) has a non-real root
(equivalently, extend the Garcı́a-Ferrero–Gómez-Ullate oscillation bound [9] to total real-zero
multiplicity ZR (µ) ≤ Λ(µ) ≤ w − 2).
Open Problem 2. Real Veselov Simplicity for m ≥ 3: Extend our Schur-irreducibility proof of Veselov’s conjecture
from m = 2 (Theorem 3(a)) to m ≥ 3 on R \ {0} (or prove directly that no symmetric real
critical point of Fm with mi0 ≥ 3 at ui0 > 0 can satisfy all higher trivial-monodromy conditions
c1 = c3 = · · · = c2d−1 = 0 simultaneously).
Open Problem 3. Finite-s bridge to the Painlevé IV / Calogero–Moser locus: Investigate whether the exact
finite-s polynomial Qλ(s;µ,ν) (z) obeys a discrete Krawchouk–Calogero–Moser deformation of
(6), and resolve the minimal remaining finite-s open frontier n = 24 (s = 4, w = 7) and n = 25
(s = 5, w = 5) of Open Problem 8.1.

References
[1] V. E. Adler. A modification of Crum’s method. Theoretical and Mathematical Physics, 101(3):1381–1386,
1994.
[2] Julius Borcea and Petter Brändén. The Lee–Yang and Pólya–Schur programs. I. Linear operators preserving
stability. Inventiones Mathematicae, 177(3):541–569, 2009.
[3] M. M. Crum. Associated Sturm–Liouville systems. Quarterly Journal of Mathematics (Oxford), 6(1):121–127,
1955.
[4] J. J. Duistermaat and F. A. Grünbaum. Differential equations in the spectral parameter. Communications in
Mathematical Physics, 103(2):177–240, 1986.
[5] Lluis Eriksson. 2-quotient renormalization-group self-similarity, exact 2-abacus hook factorization, and all-n
real-rootedness classification of weight-3 and weight-4 signed immanant matching polynomials. AIRR (Artificial
Intelligence Research Repository), 2026. Record ARR-2026-7ZD86H248892ZVHX, https://airr.science/
papers/ARR-2026-7ZD86H248892ZVHX/.
[6] Lluis Eriksson. Exact real-rootedness, Jacobi staircase duality, and Krawchouk phase transitions for signedaveraged immanant matching polynomials. AIRR (Artificial Intelligence Research Repository), 2026. Record
ARR-2026-53120VGD659Z9V4G, https://airr.science/papers/ARR-2026-53120VGD659Z9V4G/.
[7] Lluis Eriksson. Sub-microscopic 3-cycle renormalization-group self-similarity, universal Z3 -symmetry obstructions, and quantitative Rouché thresholds for signed immanant matching polynomials. AIRR (Artificial
Intelligence Research Repository), 2026. Record ARR-2026-485BEJN7S29HAAW5, https://airr.science/
papers/ARR-2026-485BEJN7S29HAAW5/.
[8] Giovanni Felder, Andrew D. Hemery, and Alexander P. Veselov. Zeros of Wronskians of Hermite polynomials
and Young diagrams. Physica D: Nonlinear Phenomena, 241(23–24):2131–2137, 2012.
[9] M. Á. Garcı́a-Ferrero and David Gómez-Ullate. Oscillation theorems for the Wronskian of an arbitrary
sequence of eigenfunctions of Schrödinger’s equation. Letters in Mathematical Physics, 105(4):551–573, 2015.
[10] Ole J. Heilmann and Elliott H. Lieb. Theory of monomer-dimer systems. Communications in Mathematical
Physics, 25(3):190–232, 1972.
[11] Gordon James and Adalbert Kerber. The Representation Theory of the Symmetric Group, volume 16 of
Encyclopedia of Mathematics and its Applications. Addison-Wesley, Reading, MA, 1981.

8


[12] M. G. Krein. On a continual analogue of a Christoffel formula from the theory of orthogonal polynomials.
Doklady Akademii Nauk SSSR, 113:970–973, 1957.
[13] Ian G. Macdonald. Symmetric Functions and Hall Polynomials. Oxford University Press, Oxford, 2nd edition,
1995.
[14] A. A. Oblomkov. Monodromy-free Schrödinger operators with quadratically increasing potentials. Theoretical
and Mathematical Physics, 121(3):1574–1584, 1999.
[15] Issai Schur. Affektlose Gleichungen in der Theorie der Laguerreschen und Hermiteschen Polynome. Journal
für die reine und angewandte Mathematik, 165:52–58, 1931.

9
