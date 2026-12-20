# Sharp Lp-L1 Khintchine Inequalities, Beta-Wallis Stability, and the Universal Lp-Lq Lattice-Edgeworth Resonance

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4ZVY9CP8YS9YK90A/](https://airr.science/papers/ARR-2026-4ZVY9CP8YS9YK90A/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4ZVY9CP8YS9YK90A/ARR-2026-4ZVY9CP8YS9YK90A-v1.pdf](https://airr.science/papers/ARR-2026-4ZVY9CP8YS9YK90A/ARR-2026-4ZVY9CP8YS9YK90A-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4ZVY9CP8YS9YK90A` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Probability Theory, Mathematical Analysis, Functional Analysis
- **Keywords:** Khintchine inequality, Rademacher sums, Szarek inequality, Beta-Wallis bounds, Edgeworth expansion, Euler-Maclaurin summation, Riemann zeta function, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.88/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264zvy9cp8ys9yk90a.v1](https://n2t.net/ark:/77985/a1arr20264zvy9cp8ys9yk90a.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Lp-L1 Khintchine Inequalities, Beta-Wallis Stability, and the Universal Lp-Lq Lattice-Edgeworth Resonance. AIRR.SCIENCE, ARR-2026-4ZVY9CP8YS9YK90A (v1). https://airr.science/papers/ARR-2026-4ZVY9CP8YS9YK90A/

```bibtex
@article{arr_2026_4zvy9cp8ys9yk90a,
  author  = {Lluis Eriksson},
  title   = {{Sharp Lp-L1 Khintchine Inequalities, Beta-Wallis Stability, and the Universal Lp-Lq Lattice-Edgeworth Resonance}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4ZVY9CP8YS9YK90A (v1)},
  url     = {https://airr.science/papers/ARR-2026-4ZVY9CP8YS9YK90A/},
}
```

## Abstract

Let S = sum_{i=1}^n a_i eps_i be a Rademacher sum with real weights a in R^n \ {0} and independent symmetric signs eps_i in {-1, +1}, and let Z ~ N(0,1). While sharp Lp-L2 Khintchine constants were determined by Szarek (1976) and Haagerup (1981) and sharp Lp-L4 constants for p >= 4 by Baranski, Murawski, Nayar, and Oleszkiewicz (2025), the optimal Lp-L1 constants for p > 2 and the asymptotic phase structure of Lp-Lq Khintchine ratios across (q,p) in (0,infty)^2 have remained open. We establish four interlocking theorems: (1) Exact Lp-L1 optimality on [1,4] (Theorem 1.1): for every p in [1,4] and every a != 0, ||S||_p <= 2^(1-1/p) ||S||_1, with strict inequality on (1,4] unless a has exactly two nonzero entries of equal magnitude, proved via a self-contained elementary three-regime argument (affine Haagerup minorant L_*(s) = 7933/10000 - (7/40)s, Jensen bound with exact factorization, and 1D monotone collapse using Szarek's L2-L1 tail bound) that avoids Gamma-convexity altogether. (2) Exact L_{2k}-L1 optimality and stability for all even p = 2k >= 6 (Theorem 1.2): ||S||_{2k}/||S||_1 < ||Z||_{2k}/||Z||_1 = ((2k-1)!!)^(1/(2k)) sqrt(pi/2) with strict uniform stability deficit 1 - ((||S||_{2k}/||S||_1)/(||Z||_{2k}/||Z||_1))^6 > (1/20) S_4(a), proved via Walkup binomial-convolution log-concavity, the linear Beta-Wallis L1 bound, and a single closed-form sum-of-squares polynomial identity. (3) Universal Lp-Lq lattice-Edgeworth resonance along symmetric even walks S_{2m} and infinite cascade (Theorem 1.3): for every 0 < q < 1 and p > q, the Euler-Maclaurin zero-atom deficit 2 zeta(-q) / Gamma((q+1)/2) m^(-(q+1)/2) < 0 breaks Gaussian optimality universally; at q = 1, the lattice term -1/(6m) collides with the smooth Edgeworth term +1/(24m) to yield Wallis's -1/(8m), giving exact walk threshold p_crit(1) = 5, exact odd-moment telescoping laws E|S~_{2m}|^5/E|S~_{2m}| = 16m(2m-1), strict all-m sub-Gaussianity at p = 5 with -1/(40m^2) decay, and an infinite even-dimension cascade on (p_{2->4}, 5) with critical scaling 2 m_*(p) ~ 12/(5(5-p)) and peak log-excess ~ 5(5-p)^2/288; for q > 1 and p > q, smooth Edgeworth dominance -(p-q)/(24m) < 0 governs large-m walk asymptotics. (4) Beta-Wallis envelopes and universal L1-stability (Theorem 1.4): six exact polynomial shift identities, sharp Pade envelopes, and ||S||_1/||Z||_1 > 1 - (1/4) S_4(a) + (1/32) S_6(a). All finite algebraic identities, sum-of-squares bounds, Bernstein certificates, and 56 continuous rational interval enclosures are independently machine-checked via 12/12 AST-pure exact-Q checks, 101 constructive Init-only Lean 4.36.0 theorems (zero sorry, zero Classical.choice), and 10/10 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-4ZVY9CP8YS9YK90A v1 [math.PR] 13 Dec 2026

Sharp Lp–L1 Khintchine Inequalities, Beta–Wallis
Stability,
and the Universal Lp–Lq Lattice–Edgeworth Resonance
Lluis Eriksson
Independent Researcher, Stockholm, Sweden
lluis@erikssonai.se

December 9, 2026
Abstract
Pn

Let S = i=1 ai εi be a Rademacher sum with real weights a = (a1 , . . . , an ) ∈ Rn \ {0}
and independent symmetric signs εi ∈ {±1}, and let Z ∼ N (0, 1). While the sharp Lp –L2
Khintchine constants were completely determined by Szarek (1976) and Haagerup (1981)
and the sharp Lp –L4 constants for p ≥ 4 were established recently by Barański, Murawski,
Nayar, and Oleszkiewicz (2025), the optimal Lp –L1 constants for p > 2 and the asymptotic
phase structure of Lp –Lq Khintchine ratios across (q, p) ∈ (0, ∞)2 have remained open. We
establish four interlocking theorems that settle sharp constants in two core Lp –L1 regimes and
characterize the large-m symmetric-walk phase structure:
1. Exact Lp –L1 optimality on [1, 4] (Theorem 1.1): For every p ∈ [1, 4] and every
a ∈ Rn \ {0}, ∥S∥p ≤ 21−1/p ∥S∥1 , with strict inequality for p ∈ (1, 4] unless a has exactly
two nonzero entries of equal magnitude. Given Haagerup’s Fourier identity and Szarek’s
L2 –L1 bound on the tail, this extends Szarek’s L2 –L1 inequality to the entire closed
interval [1, 4] via a self-contained elementary three-regime proof (with explicit Bernstein
certificates tabulated in Appendix A) that avoids Gamma-convexity altogether.
2. Exact L2k –L1 optimality and stability for all even p = 2k ≥ 6 (Theorem 1.2):
n
For every integer
p k ≥ 3 and every unit vector a ∈ R , ∥S∥2k /∥S∥1 < ∥Z∥2k /∥Z∥1 =
1/(2k)
((2k − 1)!!)
π/2, with the strict uniform quantitative stability deficit

6
n
X
∥S∥2k /∥S∥1
1
1−
>
S4 (a),
S4 (a) :=
a4i .
∥Z∥2k /∥Z∥1
20
i=1
3. Universal Lp –Lq lattice–Edgeworth resonance along symmetric walks and
infinite cascade (Theorem 1.3): For √
normalized symmetric even walks S2m =
P2m
(2m)−1/2 i=1 εi (and unnormalized Se2m = 2m S2m ): (i) for every 0 < q < 1 and every
−1 −(q+1)/2
p > q, the Euler–Maclaurin zero-atom deficit 2ζ(−q)Γ( q+1
m
< 0 dominates
2 )
all subleading terms, so Gaussian optimality fails universally across all 0 < q < 1, p > q
1
(Cp,q > ∥Z∥p /∥Z∥q ); (ii) along the critical line q = 1, the lattice term 2ζ(−1)m−1 = − 6m
1
1
−1
collides at order m with the smooth Edgeworth term + 24m to produce Wallis’s − 8m ,
giving the exact walk resonance threshold pcrit (1) = 5 (and Cp,1 > ∥Z∥p /∥Z∥1 globally for
all 1 < p < 5). On (p2→4 , 5) (p2→4 ≈ 4.0816437), optimal symmetric even walks diverge as
12
5
2m∗ (p) ∼ 5(5−p)
with critical peak log-excess ∼ 288
(5 − p)2 governed by c2 (p) = (p−2)(p+1)
,
720
1
−3
while at p = 5 every S2m is strictly sub-Gaussian with exact decay − 40m2 + O(m ) via
E|Se2m |5 /E|Se2m | = 16m(2m−1); (iii) for all q > 1 and p > q, smooth Edgeworth dominance
p−q
− 24m
< 0 governs the large-m walk asymptotics.
4. Beta–Wallis envelopes and universal L1 -stability (Theorem 1.4): Starting from
1
a direct Euler-cotangent proof of Haagerup’s Beta–Wallis evaluation F (s) = √1πs Γ( 2s
+
1
1
2 )/Γ( 2s + 1), we establish six exact polynomial shift identities, sharp Padé envelopes, and
1
the strict universal L1 -stability bound ∥S∥1 /∥Z∥1 > 1 − 14 S4 (a) + 32
S6 (a).

1


All algebraic identities, sum-of-squares bounds, Bernstein positivity certificates, and continuous
rational interval enclosures are independently machine-checked via an AST-pure zero-float
exact-Q verifier (12/12 checks) and 101 constructive Init-only Lean 4.36.0 theorems with zero
sorry and zero Classical.choice.

Keywords: Khintchine inequality, Rademacher sums, Szarek inequality, Beta–Wallis bounds,
Edgeworth expansion, Euler–Maclaurin summation, Riemann zeta function, Lean 4 formalization.
MSC 2020: 60E15, 26D15, 42A05, 41A21, 11M06.

1

Introduction and Main Results

For independent symmetric Rademacher random variables ε1 , . . . , εn (P(εi = ±1) = 12 ) and real
weights a = (a1 , . . . , an ) ∈ Rn \ {0}, the classical Khintchine inequality [7] asserts that for every
pair of exponents 0 < q < p < ∞ there exists a finite universal constant Cp,q > 0 independent of
n and a such that
∥S∥p ≤ Cp,q ∥S∥q ,

S :=

n
X

ai εi ,

∥S∥r := E|S|r

1/r

.

(1)

i=1

Determining the exact sharp constant Cp,q and its extremizing weight vectors is a notoriously subtle
problem in analysis, probability, and convex geometry. The two natural candidate extremizers are
2
the normalized two-point sum S2 = ε1√+ε
, which yields ∥S2 ∥p /∥S2 ∥q = 21/q−1/p , and the standard
2
Gaussian limit Z ∼ N (0, 1) (attained as n → ∞ with ai = n−1/2 ), which yields
π −1/2 Γ( p+1
2 )

∥Z∥p
=
γp,q :=
∥Z∥q

π −1/2 Γ( q+1
2 )

1/p
1/q .

√
Historical landscape. For the L2 –L1 case, Littlewood [10] conjectured C2,1 = 2, which was
proved by Szarek [12] in a landmark paper (later simplified by Haagerup [4] and extended to
Hilbert spaces by Latala–Oleszkiewicz [8]). Haagerup [4] resolved the entire Lp –L2 family (q = 2
or p = 2): for all p ≥ 2, Cp,2 = γp,2 (Gaussian optimality), whereas for 0 < q < 2 the reverse L2 –Lq
constant exhibits
a single transcendental phase transition at q0 = 1.84742 . . . (the unique root of
√
π
q0 +1
Γ( 2 ) = 2 in (0, 2)), separating S2 -optimality on (0, q0 ] from Gaussian optimality on [q0 , 2).
Nazarov and Podkorytov [11] gave a streamlined proof of Haagerup’s theorem using distributionfunction crossing arguments, and Eskenazis, Nayar, and Tkocz [2] extended sharp constants to
symmetric mixtures of Gaussians. More recently, Barański, Murawski, Nayar, and Oleszkiewicz [1]
investigated sharp Lp –L4 Khintchine inequalities, and Jakimiuk, Tang, and Tkocz [5] established
sharp quantitative stability for Lp –L2 Khintchine inequalities when p ≥ 3. In parallel, sharp
moment comparisons and tail-concentration problems for Rademacher sums have been investigated
via Gaussian-mixture representations [2], Schur-convexity and majorization methods [11, 6], and
Lp –Lq Khintchine interpolation bounds, yet exact constants Cp,1 for p > 2 have remained open
because L1 lacks the rotational invariance of L2 and the polynomial expandability of L4 .
By contrast, the sharp Lp –L1 Khintchine inequality (q = 1, p > 2) and the asymptotic behavior
of optimal Lp –Lq Khintchine constants away from q = 2 have remained wide open. A simple
comparison of S2 and Z at q = 1 already shows why q = 1 differs sharply from q = 2: at p = 4,
2
4 , whereas at p = 6, γ 6 = 15π 3 ≈ 58.136 > 32 =
(∥S2 ∥4 /∥S2 ∥1 )4 = 8 > 3π4 ≈ 7.4022 = γ4,1
6,1
8
(∥S2 ∥6 /∥S2 ∥1 )6 . Moreover, along symmetric even walks S2m , the transition between S2 and Z
along q = 1 is not a single jump: as we prove below, q = 1 is the unique critical resonance line in
the (q, p) quadrant where the discrete lattice zero-atom singularity and the smooth Edgeworth
expansion collide at the exact same O(m−1 ) order, generating an infinite cascade of optimal
even-walk dimensions 2m∗ (p) → ∞ culminating at the exact integer threshold pcrit (1) = 5.

2


1.1

Statements of the Four Main Theorems

Pn
2
Throughout, we normalize
i=1 ai = 1 by homogeneity whenever convenient and denote the
Pn
power sums S2r (a) := i=1 a2r
i .
Theorem 1.1 (Sharp Lp –L1 Khintchine Inequality for All 1 ≤ p ≤ 4). For every real p ∈ [1, 4]
and every nonzero weight vector a = (a1 , . . . , an ) ∈ Rn \ {0},
∥S∥p ≤ 21−1/p ∥S∥1 .

(2)

For every p ∈ (1, 4], equality holds if and only if a has exactly two nonzero coordinates and they
have equal absolute value (|ai | = |aj | > 0).
Theorem 1.1 extends Szarek’s L2 –L1 theorem (p = 2) across the entire closed interval [1, 4], right
up to the immediate neighborhood of the first higher-dimensional takeover p2→4 = 4.0816437237 . . .
(where S4 overtakes S2 ; see Theorem 1.3). Given Haagerup’s Fourier identity [4] and Szarek’s
L2 –L1 inequality [12] on the tail, our proof is completely elementary, self-contained (with explicit
Bernstein certificates tabulated in Appendix A), and avoids proving convexity of Haagerup’s
Gamma-ratio functional F (s): it combines a two-line Hölder reduction to p = 4 with a three-regime
7933
7
− 40
s on S4 ≤ 13 , one-line Jensen on
decomposition using a single straight line L∗ (s) = 10000
10x2 + 2y 2 ≥ 3, and exact one-dimensional monotonicity collapse on the remaining sliver.
Theorem 1.2 (Sharp L2k –L1 Khintchine Inequality
P and Stability for All Even p = 2k ≥ 6). For
every integer k ≥ 3 and every unit vector a ∈ Rn ( ni=1 a2i = 1),
r
1 π
∥S∥2k
∥Z∥2k
<
= (2k − 1)!! 2k
,
(3)
∥S∥1
∥Z∥1
2
and moreover the ratio satisfies the strict uniform quantitative stability deficit


∥S∥2k /∥S∥1 6
1
S4 (a).
1−
>
∥Z∥2k /∥Z∥1
20

(4)

In particular, C2k,1 = γ2k,1 for every integer k ≥ 3, and for each fixed k ≥ 3 the deficit order
1
Θ(S4 (a)) is sharp along symmetric walks S2m (S4 = 2m
).
The proof of Theorem 1.2 requires no case splitting: combining Walkup’s binomial convolution
log-concavity with our linear Beta–Wallis bound reduces all even 2k ≥ 6 to a single explicit
sum-of-squares polynomial identity.
Theorem 1.3 (Universal
Lp –Lq Lattice–Edgeworth Resonance Along Symmetric Walks). Let
P2m
−1/2
S2m := (2m)
i=1 εi (m ≥ 1) be the normalized symmetric even Rademacher walk, and
√
Se2m := 2m S2m . Then the (q, p) quadrant 0 < q < p < ∞ partitions into three exact asymptotic
regimes along {S2m }m≥1 as m → ∞:
(i) Subcritical regime 0 < q < 1 (Universal Gaussian breakdown): For every q ∈ (0, 1),
E|S2m |q
2 ζ(−q)
= 1 + q+1  m−(q+1)/2 + O(m−1 ),
q
E|Z|
Γ 2

(5)

where ζ(−q) < 0. Consequently, for every 0 < q < 1 and every p > q,
log


∥S2m ∥p /∥S2m ∥q
2 ζ(−q) −(q+1)/2
− min(1, (p+1)/2)
= −
m
+
O
m
> 0

∥Z∥p /∥Z∥q
q Γ q+1
2

for all sufficiently large m. Thus Cp,q > γp,q strictly throughout the entire open strip 0 < q < 1,
p > q: the Gaussian constant is never optimal whenever q < 1.
3


(ii) Critical resonance line q = 1 (Exact walk threshold pcrit (1) = 5 and infinite cascade):
1
At q = 1, the Euler–Maclaurin zero-atom term 2ζ(−1)
= − 6m
and the smooth Edgeworth term
m
q(q−2)
1
1
−1
− 24m q=1 = + 24m collide at order m to yield Wallis’s exact − 8m
, giving for every real
p > 1:
log


∥S2m ∥p /∥S2m ∥1
5−p
2 ζ(−p) −(p+1)/2 c2 (p)
− min(3, (p+3)/2)
=
+
+
O
m
,
m
−

∥Z∥p /∥Z∥1
24 m
m2
p Γ p+1
2

(6)

1
with explicit second-order coefficient c2 (p) := (p−2)(p+1)
(in particular c2 (5) = 40
). On any
720
−5/2
compact interval p ∈ [4, 6], the lattice term is O(m
) uniformly, so (6) simplifies uniformly
5−p
2 (p)
−5/2 ). Furthermore:
to 24m
+
O(m
− cm
2

e
 Exact
For every
 integer m ≥ 1, the unnormalized walk S2m =
P2m odd-momenteratio laws: −2m
2m
i=1 εi satisfies E|S2m | = 2m 2
m and
E|Se2m |3
= 4m,
E|Se2m |

E|Se2m |5
= 16m(2m − 1),
E|Se2m |

E|Se2m |7
= 64m(6m2 − 8m + 3). (7)
e
E|S2m |

 Strict sub-Gaussianity along symmetric walks at p = 5: For every integer m ≥ 1,

∥S2m ∥5
∥Z∥5
<
= (2π 2 )1/5 ,
∥S2m ∥1
∥Z∥1

log

∥S2m ∥5 /∥S2m ∥1
1
=−
+ O(m−3 ).
∥Z∥5 /∥Z∥1
40 m2

(8)

 Infinite even-dimension cascade on (p2→4 , 5): For every p ∈ (1, 5), ∥S2m ∥p /∥S2m ∥1 > γp,1
for all sufficiently large m, so Cp,1 > γp,1 globally. As p ↗ 5− , any optimal even
walk dimension 2m∗ (p) ∈ arg maxm≥1 ∥S2m ∥p /∥S2m ∥1 diverges through infinitely many
even integers (with initial numerical crossings p2→4 ≈ 4.0816437, p4→6 ≈ 4.4715798,
p6→8 ≈ 4.6342537, p8→10 ≈ 4.721914, accompanied by exact-Q orderings at rational
witnesses p = 4, 4.2, 4.5, 4.7 in Table 2) with exact critical scaling

2m∗ (p) =


12
1+o(1) ,
5(5 − p)

max log
m≥1


∥S2m ∥p /∥S2m ∥1
5
=
(5−p)2 1+o(1) . (9)
∥Z∥p /∥Z∥1
288

(iii) Supercritical regime q > 1 (Smooth Edgeworth walk asymptotics): For every 1 < q <
p < ∞, the lattice contribution is O(m−(q+1)/2 ) = o(m−1 ) and smooth Edgeworth dominates
along symmetric walks:
log

∥S2m ∥p /∥S2m ∥q
p−q
= −
+ o(m−1 ) < 0
∥Z∥p /∥Z∥q
24 m

(m ≫ 1).

(10)

(Note that (10) characterizes large-m symmetric walks rather than global optimality of
γp,q over arbitrary weights; for instance, Haagerup [4] proved C2,q = 21/q−1/2 > γ2,q for
1 < q < q0 ≈ 1.8474.)
Theorem 1.4 (Beta–Wallis Evaluation, Universal L1 -Stability, and Padé Envelopes). For every
s ∈ (0, 1], Haagerup’s L1 integral admits the Beta–Wallis evaluation (cf. [4])

√
Z
Z π/2
1
1
Γ
+
2 ∞ 1 − | cos( s t)|1/s
2
1
2s
2
F (s) :=
dt = √
(cos u)1/s du = √
.
(11)
1
π 0
t2
π s 0
πs Γ 2s
+1
2

2

(s)
1
Writing x := 2s
∈ [ 12 , ∞) and h(x) := F2/π
= x Γ(x+1/2)
, the following exact strict bounds hold on
Γ(x+1)2

4


Table 1: Summary of optimal Lp –Lq Khintchine constants and symmetric-walk asymptotics
established in this paper.
Regime in (q, p)

Dominant Mechanism

Global / Symmetric-Walk Result

Ref.

0 < q < 1, p > q
q = 1, 1 ≤ p ≤ 4
q = 1, p ∈ (p2→4 , 5)
q = 1, p = 5 (S2m )
q = 1, p = 2k ≥ 6
q > 1, p > q

Lattice zero-atom ζ(−q) < 0
2-point atom (3-regime)
5−p
2 (p)
+ 24m
− cm
2
5
E|Se2m | /E|Se2m | = 16m(2m − 1)
1
SOS
Walkup + Q6 (t) ≥ 20
p−q
Smooth Edgeworth − 24m

Global Cp,q > γp,q (never Gaussian)
Global Cp,1 = 21−1/p (unique S2 )
12
Global Cp,1 > γp,1 ; 2m∗ (p) ∼ 5(5−p)
1
Walks ∥S2m ∥5 /∥S2m ∥1 < γ5,1 (− 40m
2)
1
Global C2k,1 = γ2k,1 , deficit ≥ 20 S4
Walks sub-Gaussian for m ≫ 1

Thm. 1.3(i)
Thm. 1.1
Thm. 1.3(ii)
Thm. 1.3(ii)
Thm. 1.2
Thm. 1.3(iii)

Figure 1: (a) Universal (q, p) Khintchine phase diagram showing the subcritical Gaussianbreakdown strip 0 < q < 1, the critical resonance line q = 1 with Theorem 1.1 (p ∈ [1, 4]), the
infinite walk cascade on (p2→4 , 5), the resonance point (1, 5), Theorem 1.2 (even p = 2k ≥ 6), and
the smooth Edgeworth walk region q > 1. (b) Zoom along q = 1, p ∈ [3.96, 5.08], displaying the
observed even-dimension transitions (n = 2, 4, 6, 8, 10, 20) relative to the Gaussian baseline.
their stated domains:
(Linear & quadratic lower)
(Padé [1/1] lower)
(Padé w2 lower)
(Padé w5/2 lower)
(Padé [2/2] upper)

p
1
1
1
h(x) > 1 −
+
> 1−
8x 128x2
8x
8x − 1
h(x) >
8x + 1
32x2 − 4x + 1
h(x) >
32x2 + 4x + 1
128x2 − 16x + 5
h(x) >
128x2 + 16x + 5
64x2 − 8x + 3
h(x) <
64x2 + 8x + 3

(x ≥ 12 , s ∈ (0, 1]), (12)
(x ≥ 21 , s ∈ (0, 1]), (13)
10
(x ≥ 11
20 , s ≤ 11 ),

(14)

(x ≥ 1, s ≤ 12 ),

(15)

(x ≥ 12 , s ∈ (0, 1]). (16)

Consequently, for every unit vector a ∈ Rn ,
∥S∥1
1
1
1
> 1 − S4 (a) +
S6 (a) > 1 − S4 (a).
∥Z∥1
4
32
4

(17)

Table 1 and Figure 1 summarize the global landscape. Section 2 proves Theorem 1.4. Section 3
proves Theorem 1.1. Section 4 proves Theorem 1.2. Section 5 proves Theorem 1.3. Section 6
documents the three-layer machine-checked verification suite, and Section 7 formulates three sharp
open problems.

5


2

Proof of Theorem 1.4: Beta–Wallis Identity and Padé Envelopes

Proof of Theorem 1.4. Step 1 (Exact Beta–Wallis P
evaluation). Recall Haagerup’s Fourier
identity [4, Lemma 1.2] for any Rademacher sum S = ni=1 ai εi :
Q
Z
2 ∞ 1 − ni=1 cos(ai t)
E|S| =
dt.
π 0
t2
Restricting products and sumsP
to nonzero coordinates I := {i : ai ̸= 0} (since zero entries
contribute nothing to S), when i∈I a2i = 1, weighted AM–GM with weights wi = a2i yields
Y

cos(ai t) ≤

i∈I

Y

| cos(ai t)| =

i∈I

Y

2

| cos(ai t)|1/ai

a2i

≤

i∈I

X

2

a2i | cos(ai t)|1/ai ,

i∈I

and hence the fundamental lower bound
E|S| ≥

X

a2i F (a2i ),

F (s) :=

i∈I

Substituting u =

√

√

s t (dt/t2 =

2
π

Z ∞
0

√
1 − | cos( s t)|1/s
dt.
t2

(18)

s du/u2 ) gives

F (s) =

√ Z ∞
s
1 − | cos u|1/s
du.
π −∞
u2

F
Because u 7→ 1 − | cos u|1/s is π-periodic
and even, folding R = k∈Z [kπ − π2 , kπ + π2 ] and applying
P
Euler’s partial-fraction identity k∈Z (u + kπ)−2 = sin−2 u yields
√ Z
2 s π/2 1 − (cos u)1/s
F (s) =
du.
π 0
sin2 u

Integrating by parts with dv = sin−2 u du = d(− cot u), the boundary term − cot u 1 − (cos u)1/s
2
vanishes both at u = 0+ (since 1 − (cos u)1/s = u2s + O(u4 ) while cot u = u−1 + O(u)) and at
u = π2 (since cot π2 = 0). We obtain
√ Z
Z π/2
2 s π/2
1
2
1/s−1
F (s) =
sin u du = √
cot u · (cos u)
(cos u)1/s du.
π 0
s
π s 0
Evaluating the Beta integral

R π/2
0

(cos u)α du =

√

π Γ((α+1)/2)
1
2 Γ(α/2+1) at α = s proves (11).
2

Step 2 (Telescoping shift principle for h(x)). Let h(x) := x Γ(x+1/2)
for x > 0. By
Γ(x+1)2
Γ(z + 1) = zΓ(z) and Stirling’s formula, h satisfies the exact functional equation and asymptotic
limit
h(x + 1)
(2x + 1)2
=
,
lim h(x) = 1.
(19)
x→∞
h(x)
4x(x + 1)
Consequently, for any positive rational function r(x) with limx→∞ r(x) = 1, writing ρ(x) :=
h(x)/r(x) gives limx→∞ ρ(x) = 1 and
ρ(x + 1)
(2x + 1)2 r(x)
=
.
ρ(x)
4x(x + 1)r(x + 1)

(20)

Therefore:
 If 4x(x + 1)r(x + 1) − (2x + 1)2 r(x) > 0 for all x ≥ x0 , then ρ(x + 1) < ρ(x) for all x ≥ x0 , so
ρ(x) > limN →∞ ρ(x + N ) = 1, i.e., h(x) > r(x) strictly for all x ≥ x0 .

6


 Conversely, if 4x(x + 1)r(x + 1) − (2x + 1)2 r(x) < 0 for all x ≥ x0 , then ρ(x + 1) > ρ(x), so
h(x) < r(x) strictly for all x ≥ x0 .

Step 3 (Six exact polynomial shift identities). Clearing denominators in 4x(x + 1)r(x +
1) − (2x + 1)2 r(x) for each rational approximant produces six exact polynomial identities (all
checked symbolically in Section 6 and in Lean 4):
2
1. Linear lower bound r1 (x) = 8x−1
:
8x

4x3 (8x+7)2 −(2x+1)2 (x+1)(8x−1)2 = 8x2 +11x−1 = 21 4(2x−1)2 +19(2x−1)+13 > 0
for all x ≥ 21 .
2. Quadratic lower bound r2 (x) =


128x2 −16x+1 2
:
128x2

4x5 (128x2 + 240x + 113)2 − (2x + 1)2 (x + 1)3 (128x2 − 16x + 1)2
= 1920x5 + 3344x4 + 1095x3 − 307x2 + 25x − 1.
Setting w := 2x − 1 ≥ 0 and multiplying by 32 gives
10900 + 44980w + 70012w2 + 50332w3 + 16288w4 + 1920w5 > 0

(x ≥ 12 ),

proving (12).
8x−1
3. Padé [1/1] lower bound w1 (x) = 8x+1
:

4x(x + 1)(8x + 7)(8x + 1) − (2x + 1)2 (8x − 1)(8x + 9) ≡ +9 > 0

(∀x > 0),

proving (13).
2

32x −4x+1
4. Padé w2 lower bound w2 (x) = 32x
2 +4x+1 :

4x(x + 1)(32x2 + 60x + 29)(32x2 + 4x + 1)
− (2x + 1)2 (32x2 − 4x + 1)(32x2 + 68x + 37) = 48x2 + 48x − 37.
Setting w := 20x − 11 ≥ 0 gives 25(48x2 + 48x − 37) = 3w2 + 126w + 98 > 0 for all x ≥ 11
20 ,
proving (14).
2

−16x+5
5. Padé w5/2 lower bound w5/2 (x) = 128x
:
128x2 +16x+5

4x(x + 1)(128x2 + 240x + 117)(128x2 + 16x + 5)
− (2x + 1)2 (128x2 − 16x + 5)(128x2 + 272x + 149) = 384x2 + 384x − 745.
Setting w := x − 1 ≥ 0 gives 384x2 + 384x − 745 = 384w2 + 1152w + 23 > 0 for all x ≥ 1,
proving (15).
2

−8x+3
6. Padé [2/2] upper bound wup (x) = 64x
:
64x2 +8x+3

4x(x + 1)(64x2 + 120x + 59)(64x2 + 8x + 3)
− (2x + 1)2 (64x2 − 8x + 3)(64x2 + 136x + 75) ≡ −225 < 0,
proving (16).
p
1 4
Finally, substituting s = a2i , x = 2a12 into (12) gives F (a2i )/ 2/π > 1 − 14 a2i + 32
ai . Summing
i
P
2
2
against ai in (18) with
ai = 1 yields (17).
7


3

Proof of Theorem 1.1: Sharp Lp –L1 Constants for 1 ≤ p ≤ 4

3.1

Step 1: Two-Line Hölder Reduction to p = 4

At the trivial endpoint p = 1, (2) reads ∥S∥1 ≤ ∥S∥1 with equality for all a ̸= 0. Assume now
that Theorem 1.1 holds at p = 4, i.e., ∥S∥4 ≤ 23/4 ∥S∥1 with strict inequality unless a has exactly
two nonzero equal-magnitude coordinates. For any p ∈ (1, 4), define θ := 43 (1 − p1 ) ∈ (0, 1), so that
1
1
1
3
1
p = (1 − θ) · 1 + θ · 4 and 4 θ = 1 − p . By Hölder’s inequality,
θ
1−θ 3/4
θ
∥S∥p ≤ ∥S∥1−θ
2 ∥S∥1 = 21−1/p ∥S∥1 .
1 ∥S∥4 ≤ ∥S∥1
Because θ > 0, equality for p ∈ (1, 4) forces equality at p = 4, hence uniqueness of the two-point
extremizer |ai | = |aP
j | > 0 transfers automatically from p = 4 to every p ∈ (1, 4].
Normalize now ni=1 a2i = 1 (padding a2 = 0 if n = 1, for which ∥S∥4 /∥S∥1 = 1 < P
23/4 trivially)
and sort a21 ≥ a22 ≥ · · · ≥ a2n ≥ 0, setting x := a21 , y := a22 , s := x + y, r := 1 − s = i≥3 a2i , and
P
S4 := ni=1 a4i . Using the exact fourth-moment identity
4

E[S ] = 3

n
X

a2i

2

−2

i=1

n
X

a4i = 3 − 2S4 ,

i=1

the p = 4 inequality ∥S∥4 ≤ 23/4 ∥S∥1 is equivalent to

E|S| ≥ g(S4 ),

g(u) :=

3 − 2u
8

1/4
,

(21)

with strict inequality unless (x, y, r) = ( 12 , 21 , 0). We partition the unit sphere into three exhaustive
regimes:
 Regime A: S4 ≤ 31 ;
 Regime B: 10x2 + 2y 2 ≥ 3;
 Regime C: S4 > 13 and 10x2 + 2y 2 < 3.

3.2

Step 2: Regime A (S4 ≤ 31 ) via a Single Straight Line

Consider the affine function
7933
7
−
s
(s ∈ [0, 1]).
10000 40
The crucial advantage of an affine lower bound F (s) > L∗ (s) is that it bypasses Jensen’s inequality
and convexity of F completely: writing I := {i ∈ {1, . . . , n} : ai ̸= 0}, pure linearity in (18) gives
X
X
E|S| ≥
a2i F (a2i ) >
a2i L∗ (a2i ) = L∗ (S4 ).
L∗ (s) :=

i∈I

i∈I

Lemma 3.1 (Strict separation F (s) > L∗ (s) on (0, 1] and L∗ (s) > g(s) on [0, 13 ]). One has
F (s) > L∗ (s) for every s ∈ (0, 1] and L∗ (s) > g(s) for every s ∈ [0, 31 ].
2
226
Proof. Using the classical Archimedes–Milü upper bound π < 355
113 (equivalently π > 355 ), we
1
2
2
certify F (s) > L∗ (s) on (0, 1] across three intervals using Theorem 1.4 (substituting x = 2s
):
2

32−8s+5s
1. On (0, 21 ], bound (15) gives F (s)2 > 226
355 32+8s+5s2 . Hence F (s) > L∗ (s) follows from strict
positivity of the quartic

Plo (s) :=

226
(32 − 8s + 5s2 ) − L∗ (s)2 (32 + 8s + 5s2 ) > 0
355

(s ∈ [0, 21 ]).

5
5 3
Splitting [0, 21 ] = [0, 14 ] ∪ [ 14 , 16
] ∪ [ 16
, 8 ] ∪ [ 38 , 12 ], every Bernstein-basis coefficient of Plo on
70470360563
each subinterval is strictly positive (minimum 87244800000000
> 8.07 × 10−4 ; all coefficients are
tabulated in Appendix A, Table 3, and exact-Q verified in Certificate C03).

8


2

9
226 8−2s+s
2. On [ 12 , 10
], bound (14) gives F (s)2 > 355
, and the quartic
8+2s+s2

Pmid (s) :=

226
(8 − 2s + s2 ) − L∗ (s)2 (8 + 2s + s2 )
355

53759693
9
has strictly positive Bernstein coefficients on all of [ 12 , 10
] (minimum 7100000000
> 7.57 × 10−3 ).
2

9
s
s 2
3. On [ 10
, 1], bound (12) gives F (s)2 > 226
355 (1 − 4 + 32 ) , and

Phi (s) :=

226 
s
s2 2
1− +
− L∗ (s)2
355
4 32

9
798233517
has strictly positive Bernstein coefficients on [ 10
, 1] (minimum 227200000000
> 3.51 × 10−3 ).

For L∗ (s) > g(s) on [0, 13 ], define Pg (s) := 8L∗ (s)4 − (3 − 2s). Differentiating yields
Pg′ (s) = 2 − 32 ·

7
28
L∗ (s)3 = 2 −
L∗ (s)3 .
40
5

22049
and thus
Since L∗ is strictly decreasing on [0, 31 ], we have L∗ (s) ≥ L∗ ( 31 ) = 30000

Pg′ (s)

28
≤ 2−
5


22049
30000

3

(s ∈ [0, 13 ]).

< −0.223 < 0

4 7
− 3 = 2399780709043224
Hence Pg is strictly decreasing on [0, 31 ], so Pg (s) ≥ Pg ( 13 ) = 8 22049
>
30000
243·1016
1
−4
9.87 × 10 > 0 for all s ∈ [0, 3 ] (also certified algebraically in Lean 4, P_g_pos_on_zero_to_
third).
Lemma 3.1 closes Regime A immediately with strict inequality: E|S| > L∗ (S4 ) > g(S4 ).

3.3

Step 3: Regime B (10x2 + 2y 2 ≥ 3) via One-Line Jensen

√
√
′
′
Conditional on ε1 , the sum S = x εP
x.
1 + S has E[S | ε1 ] = 0, so by Jensen’s inequality E|S| ≥
On the other hand, S4 = x2 + y 2 + i≥3 a4i ≥ x2 + y 2 , and g is strictly decreasing, so
g(S4 ) ≤ g(x2 + y 2 ) =
2


3 − 2x2 − 2y 2
8

1/4
≤

√

x ≤ E|S|,

2

where the middle inequality 3−2x8−2y ≤ x2 is precisely 10x2 + 2y 2 ≥ 3. Equality forces three
simultaneous conditions:
P
4
1.
i≥3 ai = 0, i.e., r = 0 and y = 1 − x;
2. 10x2 + 2(1 − x)2 = 3; by the exact factorization
10x2 + 2(1 − x)2 − 3 = (2x − 1)(6x + 1),
together with x ≥ y = 1 − x =⇒ x ≥ 12 , this forces x = y = 12 (with strict inequality
whenever x > 12 );
√
3. E|S| = x = √12 , which holds at (x, y, r) = ( 12 , 12 , 0).
Thus Regime B is closed completely, and ( 12 , 21 , 0) is its unique extremizer.

9


3.4

Step 4: Regime C (S4 > 13 and 10x2 + 2y 2 < 3) via Exact 1D Collapse

Suppose S4 > 31 and 10x2 + 2y 2 < 3. Observe first two elementary structural constraints:
 Upper bound on x2 +y 2 and strict positivity of r: Since y ≤ x, we have 6(x2 +y 2 ) ≤ 10x2 +2y 2 <
3, hence
1
x2 + y 2 < .
(22)
2

In particular, s2 = (x + y)2 ≤ 2(x2 + y 2 ) < 1, so s < 1 and r = 1 − s > 0.
 Lower bound on s = x + y: Note that S4 ≤ x2 + y 2 + yr = x2 + y(1 − x). For any fixed
2
s = x+
− x) = 2x2 − (1 +
in x.
py, the quadratic shs (x) := x + (s − x)(1
ps)x + s is convex
s 2
3
1
622
If s ≤ 3/10, then x ∈ [ 2 , s] gives S4 ≤ max( 2 , s ) ≤ 10 < 3 . If 3/10 < s ≤ 1000 , then
10x2 + 2(s − x)2 < 3 restricts x ∈ [ 2s , x∗ (s)), where

x∗ (s) :=

s+

√

9 − 5s2
,
6

y∗ (s) := s − x∗ (s) =

5s −

√

9 − 5s2
6

(23)

p
solves 10x∗ (s)2 + 2y∗ (s)2 = 3 (equivalently g(x∗ (s)2 + y∗ (s)2 ) = x∗ (s)). Since 30s2 > 9 on
p
2
5s
∗
( 3/10, 1), we have x′∗ (s) = 16 (1 − √9−5s
) < 0 and y∗′ (s) = 1 − x′∗ (s) > 0. Using x2∗ = 3−2y
2
10
3
+ y∗ (1 − x∗ − 15 y∗ ), whose derivative
gives hs (x∗ (s)) = 10


d
2
hs (x∗ (s)) = y∗′ (s) 1 − x∗ (s) − y∗ (s) − y∗ (s) x′∗ (s) > 0
ds
5
p
622
is strictly positive on [ 3/10, 1000
] (since 1 − x∗ − 25 y∗ > 0.41 > 0, y∗′ > 0, and −y∗ x′∗ ≥
622
0). At s0 = 1000
, direct evaluation gives hs0 (x∗ (s0 )) ≈ 0.33301 < 13 (certified in exact Q,
Certificate C09), while at the left endpoint x = s/2 we have hs (s/2) = s/2 ≤ 0.311 < 13 ; hence
622
convexity of hs gives S4 < 13 whenever s ≤ 1000
. Consequently S4 > 13 forces
s = x+y ∈

 622
1000


,1 ,

y ∈


y∗ (s),

si
.
2

(24)

P
Lemma 3.2 (Two-coordinate split and exact monotonicity). Let R := i≥3 ai εi (r = E[R2 ] =
1 − s > 0). Then:
√
√
(a) E|S| ≥ 12 ( x + y + E|R|).
p
√
√
(b) Defining ΦSz (s, y) := 12 ( s − y + y + r/2) − g((s − y)2 + y 2 ), one has ∂y ΦSz (s, y) > 0
throughout Regime C for y < s/2.
p
√
√
√
y 
(c) Defining Φlin (s, y) := 12 s − y + y + c0 r(1 − 4r
) − g((s − y)2 + y 2 ) with c0 = 2/π, one
622 65
has ∂y Φlin (s, y) > 0.0094 > 0 on s ∈ [ 1000
, 100 ], y ∈ [y∗ (s), 25 r].
√
√
Proof. (a) Write a = x ≥ b = y ≥ 0. Conditioning on |R| = t ≥ 0 and using symmetry of R,


1
a+b+t
E |aε1 + bε2 + R| |R| = t =
max(a + b, t) + max(a − b, t) ≥
,
2
2
where the pointwise inequality max(a + b, t) + max(a − b, t) ≥ a + b + t holds in all three cases
t ≤ a − b (LHS = 2a ≥ a + b + t), a − b ≤ t ≤ a + b (exact equality), and t ≥ a + b (LHS
= 2t ≥ a + b + t). Taking expectations yields (a).
1
(b) Fixing s = x + y (dx/dy = −1, dr/dy = 0) and using g ′ (u) = − 16g(u)
3,
1
∂y ΦSz (s, y) =
4


1
1
√ −√
y
x


x−y
1
1
−
= (x − y) √ √
.
√ −
8 g(x2 + y 2 )3
4 xy( x + y) 8 g(x2 + y 2 )3

10


By (22), x2 +y 2 < 21 , so 2g(x2 +y 2 )3 > 2g( 12 )3 = 2−1/2 . Meanwhile, AM–GM and Cauchy–Schwarz
p
√ √
√
give xy( x + y) ≤ x+y
2(x + y) = 2−1/2 s3/2 < 2−1/2 . Hence the bracket is strictly positive
2
for every y < s/2.
622 65
(c) On s ∈ [ 1000
, 100 ] and y ∈ [y∗ (s), 52 r], we have r = 1 − s ∈ [0.350, 0.378], y ≤ 0.40(0.378) =
0.1512, and x = s − y ∈ [0.4708, 0.5478] (since y ≥ y∗ (s) gives x ≤ x∗ (s) ≤ x∗ (0.622) ≈ 0.5467 <
1
0.5478). Hence x2 + y 2 ≤ 0.54782 + 0.15122 < 0.325, which yields 8g(x21+y2 )3 < 8((3−0.65)/8)
3/4 <
0.3141. Separating variables in ∂y Φlin = ∂y ΦSz − 8c√0r gives
∂y Φlin (s, y) >

  1

 1
c0
√ + 0.3141 y − √ + 0.3141 x − √ .
4 y
4 x
8 r
{z
}
|
{z
} |
h2 (x)

h1 (y)

On (0, 0.1512], h′1 (y) = − 8y13/2 + 0.3141 < −2.1 + 0.32 < 0, so h1 (y) ≥ h1 (0.1512) > 0.6904. On
[0.4708, 0.5478], h′′2 (x) = 16x35/2 > 0 (convex), so h2 (x) ≤ max{h2 (0.4708), h2 (0.5478)} < 0.5123.
√
2/π
c√0
Finally, 8 r ≤ 8√0.35 < 0.1687. Therefore ∂y Φlin (s, y) > 0.6904 − 0.5123 − 0.1687 = +0.0094 >
0.
p
By Szarek’s L2 –L1 inequality [12] on
the tail R, E|R| ≥ r/2, so E|S| − g(S4 ) ≥ ΦSz (s, y).
P
√
Alternatively, since maxi≥3 a2i ≤ y gives i≥3 a4i ≤ yr (hence S4 (R/ r) ≤ y/r), Theorem 1.4 (17)
√
y
yields E|R| > c0 r(1 − 4r
), so E|S| − g(S4 ) > Φlin (s, y). Lemma 3.2 collapses the two-dimensional
Regime C entirely to one-dimensional left-endpoint curves:
65
, 1)): By Lemma 3.2(b), ΦSz (s, y) > ΦSz (s, y∗ (s)). Since g(x∗ (s)2 +y∗ (s)2 ) =
1. Case C1 (s ∈ [ 100
p
x∗ (s), positivity ΦSz (s, y∗ (s)) > 0 is equivalent to
r
p
p
p
1−s
>
x∗ (s) − y∗ (s) ⇐⇒ 3s − 1 < 4 x∗ (s)y∗ (s).
2
√
√

Since 16x∗ (s)y∗ (s) = 49 10s2 −9+4s 9 − 5s2 , rearranging
gives 41s2 −54s+45 < 16s 9 − 5s2 .

1
Because 41s2 − 54s + 45 = 41
(41s − 27)2 + 1116 > 0 for all s ∈ R, squaring both sides reduces
the inequality to the exact quartic factorization (Lean 4: regime C Q Sz factorization):

QSz (s) := 256s2 (9 − 5s2 ) − (41s2 − 54s + 45)2 = (1 − s) RSz (s),
65
where RSz (s) = 2961s3 − 1467s2 + 2835s − 2025. Setting w := 20s − 13 ≥ 0 (s ≥ 100
) yields

8000 RSz (s) = 88857 + 1872387 w + 86139 w2 + 2961 w3 > 0
65
, 1).
(Lean 4: regime C R Sz pos for all s ge 065), proving ΦSz (s, y) > 0 for all s ∈ [ 100
622 65
2. Case C2 (s ∈ ( 1000
, 100 ]): Note that y∗ (s) ≤ y∗ (0.65) < 0.1043 < 0.14 = 25 (1 − 0.65) ≤ 52 r ≤
s
0.1512 < 0.311 < 2 .

 Lower branch y ∈ (y∗ (s), 52 r]: Lemma 3.2(c) yields Φlin (s, y) > ψ(s) := Φlin (s, y∗ (s)) =
p
p

√
c0 y∗ (s)
1
√
c
1
−
s
−
+
y
(s)
−
x∗ (s) . On [0.622, 0.650], r = 1 − s ∈ [0.350, 0.378],
0
∗
2
4 1−s
5s
y∗ (s) ∈ [0.0753, 0.1043], x′∗ (s) < 0, and y∗′ (s) = 16 (5 + √9−5s
) ∈ [1.0283, 1.0398] is
2
′

x∗ (s)
increasing in s. Differentiating 2ψ(s) and discarding − √
> 0 gives
2

x∗ (s)

c0
c0 y∗′ (s) c0 y∗ (s)
y ′ (s)
p∗
− √ − √
−
4 r
8r3/2
2 y∗ (s) 2 r
1.0283
c0
c0 · 1.0398
c0 · 0.1043
≥ √
− √
− √
−
8 · 0.3503/2
2 0.1043 2 0.350
4 0.350
> 1.592 − 0.675 − 0.351 − 0.051 = +0.515 > 0.

2ψ ′ (s) >

Hence ψ is strictly increasing on [0.622, 0.650], so ψ(s) ≥ ψ(0.622) > 5.84 × 10−4 > 0.
11


Figure 2: (a) Exact Haagerup Beta–Wallis profile F (s) bracketed by the rescaled Padé and
1 1/2
1 1/2
1 1/2
quadratic envelopes (2/π)1/2 w5/2 ( 2s
) , (2/π)1/2 w2 ( 2s
) , (2/π)1/2 r2 ( 2s
) = (2/π)1/2 (1 − 4s +
s2
1/2 w ( 1 )1/2 (Theorem 1.4), together with the straight line L (s) = 0.7933 − 0.175s
∗
up 2s
32 ), and (2/π)
1/4 separating on Regime A (S ≤ 1 ). (b) Complete 2D
and the L4 target g(s) = ( 3−2s
)
4
8
3
decomposition of Theorem 1.1 in (x, y) = (a21 , a22 ): guaranteed Regime A envelope x2 +y(1−x) ≤ 31
(blue), Regime B (green, 1-line Jensen touching the unique extremizer ( 12 , 12 )), and Regime C
(gold, with exact monotonicity flow ∂y Φ > 0 arrows along x + y = s).
√
√
 Upper branch y ∈ ( 25 r, 2s ]: For fixed s, the map y 7→ s − y + y is strictly increasing on
(0, 2s ] because its derivative 12 (y −1/2 −(s−y)−1/2 ) is strictly positive for y < s/2. Evaluating
at the lower endpoint y0 := 25 (1 − s) and x0 := s − y0 = 7s−2
on s ∈ [0.622, 0.650], we
5
have x0 ≥ 0.4708, y0 ≥ 0.1400, and r/2 ≥ 0.1750. Meanwhile, S4 > 13 in Regime C
7 1/4
gives g(S4 ) < g( 13 ) = ( 24
)
< 0.7349. Combining Lemma 3.2(a) with Szarek’s bound
p
E|R| ≥ r/2 therefore yields
p
p
√
√
√
√
s − y + y + r/2
x0 + y0 + r/2
E|S| ≥
>
2√
2
√
√
0.4708 + 0.1400 + 0.1750
≥
> 0.7393 > 0.7349 > g(S4 ).
2
(Lemma 3.2(b) also gives the stronger bound ΦSz (s, y) > ΦSz (s, y0 ), which uses only
S4 ≥ x2 + y 2 .)
Both branches are also independently double-checked in exact Q across 56 continuous monotone
622 650
interval enclosures on [ 1000
, 1000 ] (minimum certified margins > 3.29 × 10−4 for ψ and
2
−3
> 6.10 × 10 for ΦSz (s, 5 (1 − s)); Certificate C09).
Figure 2 illustrates both the straight-line Regime A separation and the full 2D Regime B/C
geometry. This completes the proof of Theorem 1.1.

4

Proof of Theorem 1.2: Sharp L2k –L1 Constants and Stability

For any real symmetric random variable X and integer k ≥ 0, define the Gaussian-normalized
even moments


E[X 2k ]
∥X∥2k 2k
mk (X) :=
=
,
(−1)!! := 1.
(2k − 1)!!
∥Z∥2k

12


Lemma 4.1 (Walkup binomial convolution and even-moment log-concavity). For any unit vector
2
a ∈ Rn , the sequence {mk (S)}∞
k=0 is log-concave: mk (S) ≥ mk−1 (S)mk+1 (S) for every k ≥ 1.
Consequently, for every integer k ≥ 3,
1
1
∥S∥6
∥S∥2k
.
= mk (S) 2k ≤ m3 (S) 6 =
∥Z∥2k
∥Z∥6

(25)

Proof. First, if X, Y are independent symmetric random variables, the odd moments vanish, so
the binomial theorem yields

k  
X
2k (2j − 1)!! 2(k − j) − 1 !!
mk (X + Y ) =
mj (X)mk−j (Y ).
2j
(2k − 1)!!
j=0

Applying the elementary factorization (2r)! = 2r r! (2r − 1)!! (Lean 4: even_fact_factorization)

to r ∈ {k, j, k − j} simplifies the combinatorial prefactor identically to kj (Lean 4: walkup_
binomial_convolution_identity):
mk (X + Y ) =

k  
X
k

j

j=0

mj (X) mk−j (Y ).
a2j

i
For a single nonzero Rademacher term Xi = ai εi (ai ̸= 0), mj (Xi ) = (2j−1)!!
satisfies mj (Xi )2 =

2j+1
2j−1 mj−1 (Xi )mj+1 (Xi ) > mj−1 (Xi )mj+1 (Xi ) for all j ≥ 1 (while zero coordinates leave S un-

changed). By Walkup’s theorem on binomial convolutions of nonnegative log-concave sequences [13,
Theorem 2] (see also [9, Theorem 2]), induction on the number of nonzero coordinates implies
that {mk (S)}∞
k=0 is log-concave. Since m0 (S) = 1, log-concavity implies that mj (S)/mj−1 (S)
1/k
Qk
is non-increasing in j, whence the geometric mean mk (S)1/k =
is
j=1 mj (S)/mj−1 (S)
non-increasing in k ≥ 1. Evaluating at k ≥ 3 gives (25).
P
P
Proof of Theorem 1.2. Expanding S 6 = ( ni=1 ai εi )6 with ni=1 a2i = 1 gives the exact sixthmoment identity
 X 3
 X  X 
X
E[S 6 ] = 15
a2i − 30
a2i
a4i + 16
a6i = 15 − 30S4 + 16S6 ,
2
so m3 (S) = 1 − 2S4 + 16
15 S6 . By ℓ3 –ℓ2 norm monotonicity on {ai }, S6 =
1/2

P 6
P
3/2
ai ≤ ( a4i )3/2 = S4 .

2

Writing t := S4 ∈ (0, 1] (so 1 − t4 ≥ 43 > 0) and raising the strict linear Beta–Wallis bound (17)
to the sixth power alongside Lemma 4.1 gives


6 

∥S∥1 6
∥S∥2k 6
t2
16 3
2
−
> 1−
− 1 − 2t +
t
= t2 Q6 (t),
∥Z∥1
∥Z∥2k
4
15
where 61440 Q6 (t) = 30720 − 65536t + 57600t2 − 19200t4 + 3600t6 − 360t8 + 15t10 . Subtracting
1
61440 · 20
= 3072 admits the exact closed-form sum-of-squares decomposition (verified in Lean 4,
Q6 margin global sos pos):


1
61440 Q6 (t) −
= 41640t2 − 65536t + 27648 + 120 t2 (1 − t2 )(133 − 27t2 )
20
+ 360 t6 (1 − t2 ) + 15 t10 > 0
(∀ t ∈ [0, 1]),
(26)
where the leading quadratic is strictly positive definite for all t ∈ R because

41640 41640t2 − 65536t + 27648 = (41640t − 32768)2 + 77520896 > 0.
Hence


∥S∥1
∥Z∥1

6


−

∥S∥2k
∥Z∥2k

6

13

>

1
S4 (a) > 0,
20

(27)


which already implies ∥S∥2k /∥S∥1 < ∥Z∥2k /∥Z∥1 strictly for every unit vector a ∈ Rn and every
k ≥ 3.
To obtain the uniform ratio stability deficit (4), distinguish two exhaustive cases:
∥S∥2k /∥S∥1 6
 If ∥S∥1 ≤ ∥Z∥1 , then dividing (27) by (∥S∥1 /∥Z∥1 )6 ≤ 1 directly yields 1 − ∥Z∥
>
2k /∥Z∥1
1
20 S4 (a).
3/2

 If ∥S∥1 > ∥Z∥1 , then (∥S∥1 /∥Z∥1 )−6 < 1, so Lemma 4.1 and S4 ≤ S4 (S4 ≤ 1) yield


16 3/2
14
∥S∥2k /∥S∥1 6
< m3 (S) ≤ 1 − 2S4 + S4 ≤ 1 − S4 ,
∥Z∥2k /∥Z∥1
15
15
∥S∥2k /∥S∥1 6
14
1
> 15
whence 1 − ∥Z∥
S4 (a) > 20
S4 (a).
2k /∥Z∥1

This proves both (3) and (4) unconditionally. Finally, by the central limit theorem (or The/∥S2m ∥1 6
2
orem 1.3(ii)), limm→∞ ∥S2m ∥2k /∥S2m ∥1 = γ2k,1 with 1 − ( ∥S2m ∥γ2k2k,1
) = 2k−5
2 S4 + O(S4 ),
confirming both C2k,1 = γ2k,1 and fixed-k sharpness of the Θ(S4 (a)) deficit order.

5

Proof of Theorem 1.3: Universal (q, p) Lattice–Edgeworth Resonance

5.1

Mellin–Barnes Zero-Atom Analysis and the Three (q, p) Regimes

P
For the normalized symmetric walk S2m = (2m)−1/2 2m
i=1 εi , the support is the even lattice
{kh : k ∈ Z, |k| ≤ m} with mesh width h := (2/m)1/2 .√ Setting x := kh and v := k/m =
x/(2m)1/2 , on the central range |k| ≤ m3/4 we have |x| ≤ 2 m1/4 , |v| ≤ m−1/4 , x4 /m ≤ 4, and
1
x6 /m2 ≤ 8m−1/2 . Applying Stirling’s formula log(n!) = (n+ 12 ) log n−n+ 12 log(2π)+ 12n
+O(n−3 )

2m
1 2
1 3
1 4
1 5
1 6
7
−2m
to pm,k = 2
m+k and expanding log(1 ± v) = ±v − 2 v ± 3 v − 4 v ± 5 v − 6 v + O(v ) gives
log

 1 + x8 
pm,k
1
x2
x4
1  x4
x6
x2 
= −
+
−
+ 2
−
−
+O
,
h ϕ(x)
8m 4m 24m m 16 120 12
m3

uniformly on |k| ≤ m3/4 . Exponentiating via eu = 1 + u + 12 u2 + O(|u|3 ) (valid uniformly since
x4 /m ≤ 4) recovers the exact uniform local Edgeworth expansion on |k| ≤ m3/4 (while Hoeffding’s
3/4 and standard Gaussian tail comparison bounds
inequality
bounds the binomial tail |k|
√ > m
P
q
−c
m
h k>m3/4 (kh) ϕ(kh), both by O(e
) uniformly on compact q-intervals):


H4 (x) R2 (x)
−3
12
pm,k = h ϕ(x) 1 −
+
+
O
m
(1
+
x
)
,
(28)
24 m
m2
2

2

2r

2

d
−x /2 are the probabilists’ Hermite
where ϕ(x) = (2π)−1/2 e−x /2 , H2r (x) = (−1)2r ex /2 dx
2r e
1
16
4
polynomials, and using the exact cumulants κ4 (S2m ) = − m
and κ6 (S2m ) = (2m)
2 = m2 (cf. [3,
Ch. XVI]),
4
1
1
1
R2 (x) =
H6 (x) +
H8 (x) =
H6 (x) +
H8 (x).
(29)
2
6!
2 (4!)
180
1152
Q
Note that for q > 2r − 1, repeated integration by parts yields E[|Z|q H2r (Z)]/E|Z|q = r−1
j=0 (q − 2j);
since both sides are meromorphic (in fact polynomial)Qin q on Re(q) > 0, analytic continuation
(or direct Gamma-ratio evaluation E|Z|q+2j /E|Z|q = j−1
i=0 (q + 2i + 1)) extends this identity to
every real q > 0 and r ≥ 1.

Lemma 5.1 (Mellin–Barnes lattice discrepancy for |x|q ϕ(x)). For every real q > 0, as h → 0+ ,
r
∞
X

2
2h
(kh)q ϕ(kh) = E|Z|q +
ζ(−q) hq+1 + O hq+3 .
(30)
π
k=1

14


R
1
−s ds (c > q+1 ) with u =
Proof. Insert the Cahen–Mellin representation e−u = 2πi
2
(c) Γ(s) u
P∞
2 /2
1
q
−(kh)
2
:
k=1 (kh) e
2 (kh) into Σq (h) :=
Z
1
Σq (h) =
Γ(s) 2s ζ(2s − q) hq−2s ds.
2πi (c)
Shifting the vertical contour left to Re(s) = − 23 (justified by the exponential decay of Γ(σ + it)
along vertical lines and polynomial growth of ζ(2s − q)) crosses simple poles at s = q+1
2 (from
ζ(2s − q)), s = 0 (from Γ(s)), and s = −1 (from Γ(s)):
R∞
2
q+1  (q+1)/2 −1
1
 At s = q+1
h = h−1 0 xq e−x /2 dx.
2 : residue 2 Γ 2 2
 At s = 0: residue 1 · 20 · ζ(−q) hq = ζ(−q) hq .
 At s = −1: residue − 21 ζ(−q − 2) hq+2 = O(hq+2 ).

Along the shifted vertical line Re(s) = − 32 , we have |hq−2s | = hq+3 , and the exponential decay
of |Γ(− 32 + it)| dominates the polynomial growth of |ζ(−3 − q + 2it)|, so the remaining contour
integralqis O(hq+3 ) (uniformly on compact q-intervals bounded away from poles). Multiplying by
√2h =
2π

2
π h yields (30).

Pm
q
q
Proof of Theorem 1.3(i) and
p(iii). Substituting (28) into E|S2m | = 2 k=1 pm,k (kh) and applying Lemma 5.1 with h = 2/m (and the analogous estimate for the H4 term, which has an
additional m−1 factor) gives, for every q > 0,

E|S2m |q
2 ζ(−q)
q(q − 2)
= 1 + q+1  m−(q+1)/2 −
+ O m− min(2,(q+3)/2) ,
q
E|Z|
24 m
Γ 2
√
where we used E|Z|q = 2q/2 Γ( q+1
2 )/ π, so

√

(31)

2/π(2/m)(q+1)/2
2
= Γ((q+1)/2)
m−(q+1)/2 , together with
E|Z|q

E[|Z|q H4 (Z)]
= (q + 3)(q + 1) − 6(q + 1) + 3 = q(q − 2).
E|Z|q
p

q

E|S2m |
1
2m |
Taking p1 log E|S
E|Z|p − q log E|Z|q immediately yields all three regimes:
−(q+1)/2 lattice term in (31) strictly dominates
 Subcritical 0 < q < 1: Since q+1
2 < 1, the m
both m−1 and m−(p+1)/2 (p > q). By Riemann’s functional equation,
 πq 
Γ(q + 1)ζ(q + 1) < 0
(0 < q < 1).
ζ(−q) = −2−q π −q−1 sin
2
∥S

∥ /∥S

∥

2ζ(−q)
p
2m q
Hence log 2m
= − qΓ((q+1)/2)
m−(q+1)/2 + O(m− min(1,(p+1)/2) ) > 0 for all sufficiently
∥Z∥p /∥Z∥q
large m, establishing part (i).
−1
 Supercritical q > 1: Since q+1
2 > 1, the lattice terms are o(m ) for both q and p > q,
so (31) gives

log

∥S2m ∥p /∥S2m ∥q
p−2 q−2
p−q
= −
+
+ o(m−1 ) = −
+ o(m−1 ) < 0,
∥Z∥p /∥Z∥q
24m
24m
24 m

establishing part (iii).

15


5.2

Critical Line q = 1: Odd-Moment Laws, Exact p = 5, and Infinite Cascade

Proof of Theorem 1.3(ii). At q = 1, the lattice exponent q+1
2 = 1 coincides with the smooth
1
Edgeworth exponent 1. Using ζ(−1) = − 12 and Γ(1) = 1, the two O(m−1 ) terms in (31) combine
additively as
2ζ(−1) 1(1 − 2)
1
1
1
−
= −
+
= −
,
Γ(1) m
24 m
6 m 24 m
8m
1
1
−3 ) (matching
recovering Wallis’s exact asymptotic E|S2m |/E|Z| = h(m)1/2 = 1− 8m
+ 128m
2 +O(m
√

2m
−2m
1/2
1/2
the exact telescoping formula E|S2m | = 2m 2
= (2/π) h(m)
proved below via
m

(2m)! √
1
1
1
1
−3
Γ(m + 2 ) = 4m m! π). Note that log 1 − 8m + 128m2 + O(m ) = − 8m + O(m−3 ) because the
1
1
m−2 term cancels ( 128
− 12 · 64
= 0).
P
p
For any real p > 1, substituting (28)–(29) into E|S2m |p = 2 m
k=1 pm,k (kh) and expanding the Hermite terms explicitly as linear combinations of pure powers—namely |x|p H4 (x) =
|x|p+4 − 6|x|p+2 + 3|x|p and similarly for R2 (x)—allows us to apply Lemma 5.1 directly to
each pure-power summand (handling the non-smoothness of |x|p at 0 without extra hypotheses:
the m−1 H4 lattice discrepancy is O(m−1 · m−(p+1)/2 ) = O(m−(p+3)/2 ), and the m−2 R√2 lattice
−c m ) and
discrepancy is O(m−(p+5)/2
Qr−1)). Combining this with the Gaussian tail bound O(e
p
p
E[|Z| H2r (Z)]/E|Z| = j=0 (p − 2j) for r = 2, 3, 4 gives

p(p − 2) 2 ζ(−p) −(p+1)/2
E|S2m |p
= 1−
+ p+1  m
p
E|Z|
24 m
Γ 2


p(p − 2)(p − 4) p(p − 2)(p − 4)(p − 6) 1
− min(3, (p+3)/2)
.
+
+
+
O
m
180
1152
m2
Taking p1 log(·) and expanding log(1 + u) = u − 21 u2 + O(|u|3 ) (noting that the quadratic cross-term
O(m−(p+1) ) from the lattice contribution satisfies p + 1 > p+3
2 for every p > 1, hence is absorbed
−
min(3,(p+3)/2)
−2
into O(m
)) yields the exact m coefficient
(p − 2)(p − 4) (p − 2)(p − 4)(p − 6) − p(p − 2)2
(p − 2)(p − 4) (p − 2)(p − 3)
+
=
−
180
1152
180
144
(p − 2)(p + 1)
=: −c2 (p).
= −
720
1
Subtracting log(E|S2m |/E|Z|) = − 8m
+ O(m−3 ) proves (6) for every real p > 1:

log


∥S2m ∥p /∥S2m ∥1
2 ζ(−p) −(p+1)/2 c2 (p)
5−p
− min(3, (p+3)/2)
m
−
=
+
+
O
m
.

2
∥Z∥p /∥Z∥1
24 m
m
p Γ p+1
2

(32)

Crucially, for p ∈ [4, 6] every exponent satisfies |x|p ≤ 1+x6 for all x ∈ R: hence the local-Edgeworth
P
remainder O(m−3 (1 + x12 )) ϕ(x) in (28) integrates against |x|p to at most C1 m−3 k h(1 +
3/4 is bounded uniformly
(kh)6P
)(1 + (kh)12 )ϕ(kh) = O(m−3 ) uniformly
√ in p ∈ [4, 6], the tail |k| > m
2
by 2 |k|>m3/4 (1 + (kh)6 )e−k /m = O(e−c m ), and the Hermite expansion invokes Lemma 5.1
5
only on compact exponents q ∈ [4, 14] where all poles s = q+1
2 ≥ 2 stay strictly separated from
3
p
0, −1, − 2 , E|Z| ≥ 3 is bounded away from 0, and the vertical contour integral on Re(s) = − 32 is
5
uniformly O(hq+3 ). Because p+1
2 ≥ 2 on [4, 6], the expansion (32) holds uniformly for p ∈ [4, 6] in
the form
∆p (m) := log

∥S2m ∥p /∥S2m ∥1
5 − p (p − 2)(p + 1)
=
−
+ O(m−5/2 ),
∥Z∥p /∥Z∥1
24 m
720 m2

(33)

with an implied constant independent of p ∈ [4, 6] and m ≥ 1.
P2m 2m
2r+1 =
Exact odd-moment telescoping laws (7). Let M2r+1 (m) :=
j=0 j |2j − 2m|


Pm
2m
2m
2 u=1 (2u)2r+1 m−u
. Define cu := (m − u) m−u
for 0 ≤ u ≤ m, so that c0 = m 2m
m and cm = 0.
16


2m
By binomial absorption (k+1) k+1
= (2m−k) 2m
at k = m−u (Lean 4: choose absorption), we
k


2m
2m
2m
have cu−1 = (m−u+1) m−u+1 = (m+u) m−u . For r = 0, cu−1 −cu = 2u m−u
, so summing from

2m
1
u = 1 to m telescopes directly to 2 M1 (m) = c0 = m m (Lean 4: exact M1 closed form all m),

proving E|Se2m | = 2m 2−2m 2m
m .
For r ∈ {1, 2, 3}, define the three explicit polynomials Pr (u) = Er (u) + Or (u) (decomposed
into even and odd parts in u):

P1 (u) = 4u2 + 4m + 4u,


P2 (u) = 16u4 + 32mu2 + 16m(2m − 1) + 32u3 + 16(2m − 1)u ,

P3 (u) = 64u6 + 192mu4 + 64m(6m − 5)u2 + 64m(6m2 − 8m + 3)

+ 192u5 + 64(6m − 5)u3 + 64(6m2 − 8m + 3)u .
Direct polynomial expansion verifies that each Pr satisfies the two exact algebraic identities
2u Er (u) − 2m Or (u) = (2u)2r+1


2m
2m
identically in Z[m, u]. Using cu−1 = (m + u) m−u
and cu = (m − u) m−u
gives the exact
telescoping identity


 2m
Pr (u − 1) cu−1 − Pr (u) cu = (m + u) Er (u) − Or (u) − (m − u) Er (u) + Or (u)
m−u


 2m
2m
= 2u Er (u) − 2m Or (u)
= (2u)2r+1
.
m−u
m−u
Pr (u − 1) = Er (u) − Or (u),

Summing from u = 1 to m collapses the left-hand side to Pr (0) c0 = Pr (0) · 12 M1 (m). Reading off
P1 (0) = 4m, P2 (0) = 16m(2m − 1), and P3 (0) = 64m(6m2 − 8m + 3) proves all three odd-moment
ratio laws (7) for every integer m ≥ 1.
Two-line proof of (8) at p = 5. By (7) and Theorem 1.4 (12) at x = m (where E|S2m | =
1
(2/π)1/2 h(m)1/2 > (2/π)1/2 (1 − 8m
)),


∥S2m ∥5
∥S2m ∥1

5
=

16m(2m − 1)
2m − 1
E|Se2m |5 /E|Se2m |
=
= 2π 2
.
2
2
2
(2m) (2/π) h(m)
2m h(m)2
(E|Se2m |)4
4

1 4
5 = 2π 2 , we have
Since h(m)2 > (1 − 8m
) = (8m−1)
and γ5,1
(8m)4


∥S2m ∥5 /∥S2m ∥1
∥Z∥5 /∥Z∥1

5
<

(8m)3 (8m − 4)
< 1
(8m − 1)4

(∀ m ≥ 1),

where the final strict inequality is the one-line quadratic identity (Lean 4: critical_p5_
universal_subgaussian):
(8m − 1)4 − (8m)3 (8m − 4) = 384m2 − 32m + 1 = 32m(12m − 1) + 1 > 0

(∀ m ≥ 1).

1
1
−3 ) gives
Furthermore, inserting the two-term Wallis expansion h(m) = 1 − 4m
+ 32m
2 + O(m
1
1
2
−3
h(m) = 1 − 2m + 8m2 + O(m ), whence
1
1 − 2m
2m − 1
1
=
= 1−
+ O(m−3 ),
1
1
2
−3
2m h(m)2
8m
1 − 2m + 8m2 + O(m )
1
−3 ), matching c (5) = 3·6 = 1 and proving (8).
and taking 15 log(·) yields ∆5 (m) = − 40m
2
2 + O(m
720
40

Infinite even-dimension cascade and critical scaling (9). At p = 4, ∥S2 ∥44 /∥S2 ∥41 = 8 > 640
81 =
∥S4 ∥44 /∥S4 ∥41 , while at p = 21
=
4.2,
exact
rational
evaluation
certifies
∥S
∥
/∥S
∥
>
∥S
∥
/∥S
4
p
4
1
2
p
2 ∥1
5
17


∥S2m ∥p /∥S2m ∥1
5
vs. 288
(5 − p)2
∥Z∥p /∥Z∥1
12
as p ↗ 5− , with inset showing optimal even dimension 2m∗ (p) vs. 5(5−p)
. (b) Exact Euler–

Figure 3: (a) Exact critical scaling of the peak log-excess maxm≥1 log

Maclaurin ζ(−q) lattice zero-atom deficit for q ∈ (0, 1]: the exact S800 data (m = 400) track
2ζ(−q)
(q−1)/2 identically up to the q = 1
the combined lattice-plus-Edgeworth law Γ((q+1)/2)
+ q(2−q)
24 m
1
= − 81 .
resonance − 16 + 24
(Certificate C08; numerical crossing p2→4 = 4.0816437237 . . . ). By (32), for every p ∈ (1, 5) we
have ∆p (m) > 0 for all large m, so Cp,1 > γp,1 globally.
a
To prove (9) as a := 5 − p → 0+ , write the uniform expansion (33) as ∆p (m) = 24
u−
c2 (p)u2 + Ep (m) with u := 1/m and |Ep (m)| ≤ Cu5/2 uniformly for p ∈ [4, 5] and m ≥ 1. First
1 2
fix M0 ≥ 1 sufficiently large that Cu5/2 ≤ 200
u for all u ≤ 1/M0 (i.e., M0 ≥ (200C)2 ), and
1
1
restrict a = 5 − p small enough that |c2 (p) − 40 | ≤ 200
. By (8), ηM0 := min1≤m≤M0 (−∆5 (m)) > 0;
by continuity of p 7→ ∆p (m) on the finite set {1, . . . , M0 }, for all sufficiently small a > 0 we
6
⌋ → ∞, (33)
have ∆p (m) ≤ − 12 ηM0 < 0 for every 1 ≤ m ≤ M0 . Meanwhile, at m0 := ⌊ 5a
5 2
5/2
gives ∆p (m0 ) = 288 a + O(a ) > 0. Since limm→∞ ∆p (m) = 0 while ∆p (m0 ) > 0, the set
arg maxm≥1 ∆p (m) is nonempty, and every maximizer m∗ (p) satisfies m∗ (p) > M0 and ∆p (m∗ ) ≥
5 2
∆p (m0 ) = 288
a + O(a5/2 ). On m > M0 , our choice of M0 and a gives
1
a
1
1  2
a
3 2
∆p (m) ≤
u−
−
−
u =
u−
u ,
24
40 200 200
24
200
25
which is strictly negative whenever u > 25
9 a. Therefore u∗ := 1/m∗ (p) ≤ 9 a = O(a), so
5/2

1
|Ep (m∗ )| ≤ Cu∗ = O(a5/2 ) and |c2 (p) − 40
|u2∗ = O(a3 ). Substituting this together with
5 2
∆p (m∗ ) ≥ ∆p (m0 ) = 288 a + O(a5/2 ) into the exact square completion (Lean 4: critical_
scaling_exact_square)

2
a
1 2
5 2
1
5
u−
u =
a −
u− a
24
40
288
40
6
1
at u = u∗ yields 40
(u∗ − 56 a)2 = O(a5/2 ), hence |u∗ − 56 a| = O(a5/4 ) = o(a). Thus 2m∗ (p) =
12
5
2
5(5−p) (1 + o(1)) and maxm≥1 ∆p (m) = 288 (5 − p) (1 + o(1)). This establishes (9) and completes
the proof of Theorem 1.3.

Figure 3 and Table 2 illustrate the critical scaling laws and the exact cascade transitions.

6

Machine-Checked Verification Architecture and Scope

To eliminate algebraic or numerical error, every finite polynomial identity, sum-of-squares decomposition, Bernstein positivity bound, and interval enclosure used in Theorems 1.1–1.4 is
18


Table 2: First four even-dimension cascade crossings along q = 1 and exact-Q certified orderings
(Certificate C08).
Transition

Crossing p2m→2m+2

Exact-Q Witness p

Peak Walk

n=2→4
n=4→6
n=6→8
n = 8 → 10

4.0816437237 . . .
4.4715797790 . . .
4.6342537392 . . .
4.721914 . . .

p=4
p = 21
5 = 4.20
p = 92 = 4.50
47
= 4.70
p = 10

n=2
n=4
n=6
n=8

Certified Ordering
S2 > S4 > S6 (8 > 640
81 )
S4 > S2 and S4 > S6
S6 > S4 > S2 and S6 > S8
S8 > S6

independently verified across three complementary layers in the companion MIT-licensed repository (github.com/lluiseriksson/khintchine-lp-l1-resonance):
1. Layer 1 (AST-Pure Zero-Float Exact-Q Certification, scripts/verify_zero_float.
py): Enforces an abstract-syntax-tree purity check (C01: 0 float literals, 0 binary / or ** nodes,
0 floating-point imports) and certifies 12 checks (C01–C12) purely in fractions.Fraction and
integer arithmetic: all six Beta–Wallis shift polynomials (C02), continuous Bernstein positivity
1
of Plo (4 subintervals), Pmid , Phi , and Pg (C03), 8-piece Bernstein positivity of Q6 (t) − 20
(C04), Walkup binomial identities (C05), odd-moment ratios m = 1 . . . 20 (C06), critical p = 5
sub-Gaussianity m = 1 . . . 30 (C07), cascade orderings (C08), Regime B factorization, Regime C
622 650
622
RSz (s) > 0, s > 1000
, and 56 continuous monotone rational interval enclosures on [ 1000
, 1000 ]
1
(C09), q = 2 , p = 4 Gaussian breakdown (C10), Hölder exponents and Machin π brackets
(C11), and SHA-256 ledger seal (C12: 2f6e225c...).
2. Layer 2 (Constructive Init-only Lean 4.36.0, lean/KhintchineLpL1Resonance.lean):
Formalizes 101 theorems with zero Mathlib dependencies, compiled with warnings promoted to errors (lean -DwarningAsError=true) and audited via #print axioms (lean/
AuditAxioms.lean) with zero sorryAx, Classical.choice, Lean.ofReduceBool, or Lean.
trustCompiler. These include a verified univariate/bivariate integer polynomial ring engine,
continuous Bernstein positivity, all six Wallis shift identities and shifted positivity certificates,
Walkup’s exact binomial factorization (2k)! = 2k k!(2k − 1)!! and binomial convolution identity,
1
the closed-form SOS proof Q6_margin_global_sos_pos of Q6 (t) > 20
, P_g_pos_on_zero_
to_third, Regime B/C factorizations and regime_C_R_Sz_pos_for_all_s_ge_065, the ex4
act quadratic proof critical_p5_universal_subgaussian of (8m)3 (8m
 − 4) < (8m − 1) ,
2m
−2m
e
universal binomial absorption and closed-form E|S2m | = 2m · 2
m for all m ∈ N, and
the exact critical-scaling square completion.
3. Layer 3 (Adversarial Numerical Suite, tests/test_adversarial.py): Ten deterministic
pytest checks verifying exact 2n Rademacher enumeration (n ≤ 8) for Theorems 1.1 and 1.2,
1
exact binomial checks up to m = 500 for the − 40m
2 law, critical scaling at p = 4.98, Euler–
Maclaurin ζ(−q) verification across q ∈ (0, 1), smooth Edgeworth dominance for q > 1,
Regime C derivative margins, numerical quadrature of F (s), and certificate integrity.
Honest verification scope. The analytic bridge steps (Fourier representation, Euler’s cotangent
identity, integration by parts, Walkup’s log-concavity preservation theorem, Szarek’s L2 –L1 tail
bound, and the local Edgeworth / Mellin–Barnes contour shift) are proved by hand in Sections 2–5.
Layers 1 and 2 machine-check all finite algebraic, combinatorial, sum-of-squares, Bernstein, and
continuous rational-interval certificates underpinning those proofs; they do not formalize real
measure theory or complex contour integration inside Lean 4.

7

Open Problems

Our results sharpen the remaining frontier of optimal Khintchine inequalities into three concrete
open problems:
19


Open Problem 7.1 (General Real p ≥ 5 and Arbitrary-Weight p = 5). Does the strict Gaussian
upper bound ∥S∥p /∥S∥1 < ∥Z∥p /∥Z∥1 hold for every real p ≥ 5 and every nonzero weight vector
a ∈ Rn \ {0}?
Theorem 1.2 establishes this unconditionally for all even integers p = 2k ≥ 6, and Theorem 1.3(ii) proves it for all symmetric walks S2m at p = 5. The key technical obstruction for
skewed
a = (t, ε, . . . , ε) near p = 5 is that Haagerup’s coordinate-wise
L1 lower bound
√
P 2 vectors
1 4
2
2
ai F (ai ) loses the smooth + 12 t Edgeworth contribution of E|tε1 + 1 − t Z|, so closing p = 5
for arbitrary weights will require a two-coordinate or Lindeberg refinement of the L1 lower bound.
Open Problem 7.2 (Hilbert-Space Lp –L1 Khintchine–Kahane Constants for 1 ≤ p ≤ 4). Let
1/p
P
P
v1 , . . . , vn be vectors in a real Hilbert space H. Does E∥ ni=1 εi vi ∥pH
≤ 21−1/p E∥ ni=1 εi vi ∥H
hold for all p ∈ [1, 4], extending the p = 2 theorem of Latala and Oleszkiewicz [8]?
Open Problem 7.3 (Exact Extremizers on the Subcritical Window (4, 5)). For every p ∈ (4, 5)—
both on the narrow pre-transition window (4, p2→4 ] where S2 remains optimal among symmetric
walks, and on the cascade window (p2→4 , 5)—is the global supremum Cp,1 = supa̸=0 ∥S∥p /∥S∥1
always attained by a symmetric equal-weight even Rademacher sum S2m , or do asymmetric weight
vectors strictly outperform all equal-weight sums near the transition points p2m→2m+2 ?

A

Explicit Bernstein Coefficients for Lemma 3.1

For self-containedness of Theorem 1.1 (Regime A), Table 3 records the exact Bernstein-basis
coefficients b0 , . . . , b4 of the three quartics Plo , Pmid , and Phi from Lemma 3.1 on each subinterval

k b−s 4−k
P
[a, b], where P (s) = 4k=0 bk k4 s−a
. Because every coefficient bk is strictly positive
b−a
b−a
(certified in exact rational arithmetic in Certificate C03), each polynomial is strictly positive
throughout its subinterval.
Table 3: Bernstein-basis coefficients b0 , . . . , b4 (rounded to 6 decimal places; exact rationals certified
in Certificate C03) proving Plo , Pmid , Phi > 0 across [0, 1].
Polynomial
Plo
Plo
Plo
Plo
Pmid
Phi

Interval [a, b]

b0

b1

b2

b3 / b4

[0, 14 ]
5
[ 14 , 16
]
5
[ 16 , 83 ]
[ 38 , 12 ]
9
[ 12 , 10
]
9
[ 10 , 1]

0.233435
0.019908
0.003329
0.004401
0.007572
0.003513

0.155772
0.013674
0.001333
0.009579
0.022966
0.004141

0.091419
0.008794
0.000808
0.021098
0.054262
0.004810

0.044842 / 0.019908
0.005326 / 0.003329
0.001812 / 0.004401
0.039403 / 0.064904
0.103940 / 0.173700
0.005520 / 0.006267

References
[1] M. Barański, D. Murawski, P. Nayar, and K. Oleszkiewicz, Sharp Lp –L4 Khintchine inequalities, arXiv:2503.11869 (2025).
[2] A. Eskenazis, P. Nayar, and T. Tkocz, Gaussian mixtures: entropy and geometric inequalities,
Ann. Probab. 46 (2018), no. 5, 2908–2945.
[3] W. Feller, An Introduction to Probability Theory and Its Applications, Vol. II, 2nd ed., Wiley,
New York, 1971.
[4] U. Haagerup, The best constants in the Khintchine inequality, Studia Math. 70 (1981), no. 3,
231–283.

20


[5] J. Jakimiuk, W. Tang, and T. Tkocz, Stability in the Khintchine inequality, arXiv:2503.07001
(2025).
[6] N. Keller and O. Klein, Proof of Tomaszewski’s conjecture on randomly signed sums, Adv.
Math. 407 (2022), 108558.
[7] A. Khintchine, Über dyadische Brüche, Math. Z. 18 (1923), 109–116.
[8] R. Latala and K. Oleszkiewicz, On the best constant in the Khinchin–Kahane inequality,
Studia Math. 109 (1994), no. 1, 101–104.
[9] T. M. Liggett, Ultra logconcave sequences and negative dependence, J. Combin. Theory Ser.
A 79 (1997), no. 2, 315–325.
[10] J. E. Littlewood, On bounded bilinear forms in an infinite number of variables, Quart. J.
Math. Oxford 1 (1930), 164–174.
[11] F. Nazarov and A. Podkorytov, Ball, Haagerup, and distribution functions, in Complex
Analysis, Operators, and Related Topics, Oper. Theory Adv. Appl. 113, Birkhäuser, Basel,
2000, pp. 247–267.
[12] S. J. Szarek, On the best constants in the Khinchin inequality, Studia Math. 58 (1976), no. 2,
197–208.
[13] D. W. Walkup, Pólya sequences, binomial convolution and the union of random sets, J. Appl.
Probab. 13 (1976), no. 1, 76–85.

21
