# Exact Multi-Outcome Equiangular Tight Frame Laws, Universal Coherence Ceilings, and Re-Entrant Phase Transitions in Spin-Factor Compatibility

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5TZXWCNN4N9DA9D7/](https://airr.science/papers/ARR-2026-5TZXWCNN4N9DA9D7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5TZXWCNN4N9DA9D7/ARR-2026-5TZXWCNN4N9DA9D7-v1.pdf](https://airr.science/papers/ARR-2026-5TZXWCNN4N9DA9D7/ARR-2026-5TZXWCNN4N9DA9D7-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5TZXWCNN4N9DA9D7` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msi_f4_c11_v2
- **AIRR-RATING-1.4 Screening:** 5.87/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265tzxwcnn4n9da9d7.v1](https://n2t.net/ark:/77985/a1arr20265tzxwcnn4n9da9d7.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Multi-Outcome Equiangular Tight Frame Laws, Universal Coherence Ceilings, and Re-Entrant Phase Transitions in Spin-Factor Compatibility. AIRR.SCIENCE, ARR-2026-5TZXWCNN4N9DA9D7 (v1). https://airr.science/papers/ARR-2026-5TZXWCNN4N9DA9D7/

```bibtex
@article{arr_2026_5tzxwcnn4n9da9d7,
  author  = {Lluis Eriksson},
  title   = {{Exact Multi-Outcome Equiangular Tight Frame Laws, Universal Coherence Ceilings, and Re-Entrant Phase Transitions in Spin-Factor Compatibility}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5TZXWCNN4N9DA9D7 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5TZXWCNN4N9DA9D7/},
}
```

## Abstract

We determine the exact multi-outcome compatibility geometry of zero-padded spin-factor measurements E^pad_m(e_1),,E^pad_m(e_g) on every Euclidean spin factor S_n = R R^n (n 2) in the sub-Clifford regime g > n. First, via a Charnes-Cooper polar dual over signed subset patterns \-1,0,+1\^g, we prove an exact 1/g_eff extreme-ray limit dichotomy under parallel axis duplication, a universal all-(n,g,m) coherence ceiling s_S_n(E^pad_m(e_1),,E^pad_m(e_g)) s_eq(g,m;) driven by the exact bivariate identity (1+(r-1)(c-1))^2 - (r + r(r-1)(c^2/2 - 1)) = 12(r-1)(r-2)(2-c)^2 0 with c = 2(1+), and an unconditional zero-duality-gap theorem showing that every real Equiangular Tight Frame (ETF) with Welch coherence _W = (g-n)/(n(g-1)) attains s_eq(g,m; _W) identically for all m 2 + 2(g-2)/(2-c_W) without requiring group transitivity. Second, on the real bit S_2 (R^2, g=3), we establish the exact three-regime law for the 120^ Mercedes ETF and prove re-entrant symmetry breaking: the degenerated T-shape beats Mercedes on m \7,8,9,10\, the pure-rational Pythagorean triple e_1=(1,0), e_2,3=(9/41, 40/41) strictly beats both Mercedes and the T-shape across all seven integers m \5,,11\, and Mercedes permanently re-enters to dominate both for all m 12. Third, on the qubit Bloch sphere S_3 (C^2, g=4), we derive the exact all-m regular tetrahedron law (where r=3 is skipped identically via 32 > 25) and prove a quadruple re-entrant phase diagram with four exact leadership reversals among Merc(3+1), Tetrahedron, and Orth+Dup across Regimes I (m \2,3\), II (m \4,5,6\), III (m \7,8,9,10\), IV (m \11,12,13,14\), and V (all m 15, permanently dominated by Tetrahedron). Fourth, at g=6 on C^2, we solve both the five-regime Cuboctahedron law (yielding the exact rational fixed point s_Cub(3)=1/2 via a 12-effect vertex-orbit POVM and dual margin 1156 > 1152, and an exact tight-frame acute-neighbor law fo

## Full Text

AIRR.SCIENCE · ARR-2026-5TZXWCNN4N9DA9D7 v1 [Mathematics] 17 Dec 2026

Exact Multi-Outcome Equiangular Tight Frame Laws, Universal
Coherence Ceilings, and Re-Entrant Phase Transitions in
Spin-Factor Compatibility
Lluis Eriksson
December 2026

Abstract
We determine the exact multi-outcome compatibility geometry of zero-padded spin-factor
pad
pad
measurements Em
(e1 ), . . . , Em
(eg ) on every Euclidean spin factor Sn = R ⊕ Rn (n ≥ 2) in the
sub-Clifford regime g > n. First, via a Charnes-Cooper polar dual over signed subset patterns
ϵ ∈ {−1, 0, +1}g , we prove an exact 1/geff extreme-ray limit dichotomy under parallel axis
pad
pad
duplication, a universal all-(n, g, m) coherence ceiling sSn (Em
(e1 ), . . . , Em
(eg )) ≤ seq (g, m; ρ)
2
2
driven by the exact bivariate identity (1 + (r − 1)(c − 1)) − (r + r(r − 1)(c /2 − 1)) = 12 (r − 1)(r −
p
2)(2 − c)2 ≥ 0 with c = 2(1 + ρ), and an unconditional zero-duality-gap theorem
showing that
p
every real Equiangular Tight Frame (ETF) with Welch coherence ρW = (g − n)/(n(g − 1))
attains seq (g, m; ρW ) identically for all m ≥ 2 + 2(g − 2)/(2 − cW ) without requiring group
transitivity. Second, on the real bit S2 (R2 , g = 3), we establish the exact three-regime
law for the 120◦ Mercedes ETF and prove re-entrant symmetry breaking: the degenerated
T-shape beats Mercedes on m ∈ {7, 8, 9, 10}, the pure-rational Pythagorean triple e1 = (1, 0),
e2,3 = (9/41, ±40/41) strictly beats both Mercedes and the T-shape across all seven integers
m ∈ {5, . . . , 11}, and Mercedes permanently re-enters to dominate both for all m ≥ 12. Third,
on the qubit Bloch sphere S3 (C2 , g = 4), we derive the exact all-m regular tetrahedron law
(where r = 3 is skipped identically via 32 > 25) and prove a quadruple re-entrant phase diagram
with four exact leadership reversals among Merc(3 + 1), Tetrahedron, and Orth + Dup across
Regimes I (m ∈ {2, 3}), II (m ∈ {4, 5, 6}), III (m ∈ {7, 8, 9, 10}), IV (m ∈ {11, 12, 13, 14}), and
V (all m ≥ 15, permanently dominated by Tetrahedron). Fourth, at g = 6 on C2 , we solve
both the five-regime Cuboctahedron law (yielding the exact rational fixed point sCub (3) = 1/2
via a 12-effect vertex-orbit POVM and dual margin 1156 > 1152, and an exact tight-frame
acute-neighbor law for m ≥ 32) and the four-regime Icosahedron ETF law (skipping r = 5
identically), proving an exact Platonic reversal from Cuboctahedron dominance at m = 2
(16 < 20) to strict Icosahedron dominance for every integer m ≥ 3 (3364 < 3380 at m = 3, and
4 < 5 for m ≥ 32). All rational dual and primal witnesses are printed explicitly in Appendix A
and independently checked by a zero-float exact-Q/Z verifier, an adversarial test suite, and a
standalone zero-Mathlib Lean 4 formalization of the cleared-denominator integer identities and
finite-pattern maxima.

1

Introduction and Main Results

Joint measurability (compatibility) of quantum measurements governs the geometry of free spectrahedra, matrix jewel inclusion constants, and Einstein-Podolsky-Rosen steering [1, 2, 3, 4, 5, 6].
While orthogonal Pauli and Clifford ensembles (g ≤ n) on Euclidean spin factors Sn = R ⊕ Rn
enjoy full O(n) symmetry and yield monotone r-active Clifford cascades [4, 6], the sub-Clifford
overcomplete regime g > n (where pairwise
p orthogonality is impossible and axes must satisfy the
Welch coherence lower bound ρ ≥ ρW = (g − n)/(n(g − 1)) [7, 8, 9]) displays dramatically richer
non-monotone geometry as the number of outcomes m varies. Even for binary measurements
(m = 2), the planar Mercedes configuration and three-dimensional Platonic ensembles exhibit
subtle competition between coherence minimization and zonotope radius [10, 11, 12]. When binary
1


projective measurements are embedded into m-outcome measurements by zero-padding (m − 2
zero effects) under depolarizing noise, increasing m continuously interpolates between the m = 2
zonotope radius and the m → ∞ extreme-ray regime, triggering multi-stage support transitions
and re-entrant symmetry breaking.
Definition 1.1 (Euclidean spin factors and zero-padded m-outcome POVMs). For an integer n ≥ 2,
the Euclidean spin factor Sn = R ⊕ Rn is the formally real Jordan algebra with unit I = (1, 0),
inner product ⟨(a, x), (b, y)⟩ = ab + ⟨x, y⟩Rn , and positive cone Sn+ = {(a, x) : a ≥ ∥x∥2 }. The
cases n = 2, 3, 5 realize the self-adjoint 2 × 2 matrix spaces over R, C (qubit Bloch ball), and H,
respectively. For a unit vector e ∈ S n−1 ⊂ Rn and an integer m ≥ 2, the zero-padded m-outcome
pad (e) = (E , E , 0, . . . , 0) with E = 1 (I ± e) ∈ S + and m − 2
measurement along e is the tuple Em
+
−
±
n
2
zero effects. For visibility s ∈ [0, 1], its depolarized version is
pad
Em,s
(e) =


1−s
1−s 1−s
1−s
sE+ +
I, sE− +
I,
I, . . . ,
I .
m
m
m
m


Given g ≥ 2 unit axes e1 , . . . , eg ∈ S n−1 , the compatibility threshold sSn (e1 , . . . , eg ; m) is the
pad (e ), . . . , E pad (e ) admit a joint POVM
supremum of s ∈ [0, 1] such that the g measurements Em,s
1
m,s g
P
+
{Gω }ω∈{1,...,m}g ⊂ Sn satisfying ω Gω = I and exact marginals for each i ∈ {1, . . . , g}.
Because the m − 2 padded outcomes carry identical isotropic effects 1−s
m I, symmetrizing any
joint POVM over permutations of the m − 2 padded labels collapses the outcome alphabet of each
measurement from {1, . . . , m} to the ternary alphabet {−1, 0, +1}, where 0 aggregates all m − 2
padded outcomes with total marginal (m−2)(1−s)
I. Thus sSn (e1 , . . . , eg ; m) equals the maximum of
m
s ∈ [0, 1] for which there exist nonnegative scalars cϵ ≥ 0 and Bloch vectors vϵ ∈ Rn with ∥vϵ ∥2 ≤ 1
indexed by ϵ ∈ {−1, 0, +1}g satisfying:
X
ϵ:ϵi =+1

cϵ =

X
ϵ:ϵi =−1

s
cϵ vϵ = ei ,
2
ϵ:ϵ =+1
X
i

cϵ =

s 1−s
+
,
2
m

(m − 2)(1 − s)
,
m
ϵ:ϵi =0
X
s
cϵ vϵ = − ei ,
2
ϵ:ϵ =−1
X

i

cϵ =

(1)
X

cϵ vϵ = 0, (2)

ϵ:ϵi =0

for all i ∈ {1, . . . , g}. By inversion symmetry G−ϵ = (cϵ , −vϵ ) (which preserves all marginals),
we may always replace (cϵ , vϵ ) by 12 ((cϵ , vϵ ) + (c−ϵ , −v−ϵ )), reducing (1) and (2) to the compact
P
P
P
symmetric system ϵ cϵ = 1, ϵ:ϵi ̸=0 cϵ = s + 2(1−s)
ϵ ϵi cϵ vϵ = sei for every i ∈ {1, . . . , g}
m , and
P
(with ϵ:ϵi =0 cϵ vϵ = 0 automatic by ϵ 7→ −ϵ).
Definition 1.2 (Real Equiangular Tight Frame (ETF)). A g-tuple of unit vectors (e1 , . . . , eg )
in Rn (g > n ≥ 2) is a real Equiangular Tight Frame if there exists a constant ρ > 0 such that
P
g
|⟨ei , ej ⟩| = ρ for all i =
̸ j and the tight-frame identity gj=1 ej e⊤
j = n In holds. Taking the trace of
the squared Gram matrix immediately forces ρ to attain the Welch bound ρ = ρW (n, g) :=

q

g−n
n(g−1) .

Remark 1.1 (Noise-model dependence of zero-padding). The m-dependence studied here is specific
to uniform depolarizing noise distributed across the m − 2 padded zero outcomes, as in the whitenoise visibility model of [4, 6]. Other incompatibility quantifiers, such as generalized or random
robustness, are invariant under padding with zero effects; see Designolle, Farkas, and Kaniewski [5]
for a systematic analysis of noise-model dependence in quantum incompatibility.
We now state our four main theorems and a tight-frame extension for non-ETF acute-neighbor
ensembles.
Theorem 1.2 (Multi-outcome zonotope polar dual, 1/g dichotomy, universal coherence ceiling, and
exact all-ETF law). Let n, g, m ≥ 2 be integers and let e1 , . . . , eg ∈ S n−1 be arbitrary unit vectors.

2


(a) Exact Charnes-Cooper polar dual. The compatibility threshold satisfies
1
,
1 + τ (e1 , . . . , eg ; m)

sSn (e1 , . . . , eg ; m) =

(3)

where τ (e1 , . . . , eg ; m) is the exact supremum of
Pg

i=1 (⟨ui , ei ⟩ − αi )

1 Pg
i=1 2αi + (m − 2)βi
m

over all dual vectors u1 , . . . , ug ∈ Rn and scalars αi , βi ∈ R with
satisfying the zonotope support inequalities
X

αi +

X

i:ϵi ̸=0

βj ≥

j:ϵj =0

g
X

ϵi ui

i=1

Pg

i=1 (2αi + (m − 2)βi ) > 0

for all ϵ ∈ {−1, 0, +1}g .

2

(4)

(b) Extreme-ray 1/geff limit dichotomy. Let geff ∈ {1, . . . , g} be the number of distinct
projective lines {±ei } among e1 , . . . , eg . Duplicating parallel axes leaves sSn identically
invariant for every m ≥ 2, and
lim sSn (e1 , . . . , eg ; m) =

m→∞

1
.
geff

In particular, limm→∞ sSn (e1 , . . . , eg ; m) = 1/g if and only if e1 , . . . , eg are pairwise nonparallel.
coherence
ceiling. Set ρ := maxi̸=j |⟨ei , ej ⟩| and assume ρ < 1, with c :=
(c) Universal
√
p
2(1 + ρ) ∈ [ 2, 2). Then the exact bivariate identity
2

1 + (r − 1)(c − 1)

 c2

− r + r(r − 1)

2


!

−1

=

(r − 1)(r − 2)
(2 − c)2 ≥ 0
2

(5)

holds for every integer r ≥ 1 and yields unconditionally for all n, g, m ≥ 2 the upper bound
1
sSn (e1 , . . . , eg ; m) ≤ seq (g, m; ρ) :=
g

g−1
1+
2−c
1+ m
2 · c−1

!

,

(6)

which is strictly increasing in ρ ∈ [0, 1).
(d) Exact zero-duality-gap all-ETF q
law. If (e1 , . . . , eg ) is any real Equiangular Tight Frame
p
g−n
n
in R with Welch coherence ρW = n(g−1)
and cW = 2(1 + ρW ), then an explicit 1- and
2-active acute-pair joint POVM matches (6) with exact zero duality gap:
2(g − 2)
.
2 − cW
(7)
2
2
In particular, (7) holds identically for the R Mercedes ETF (m ≥ 10), the C regular
tetrahedron (m ≥ 13), the H2 6-simplex (m ≥ 20), the C2 icosahedron (m ≥ 29), the (6, 16)
Clebsch ETF (m ≥ 79), and the (7, 28) triangular ETF (m ≥ 144).
sSn (e1 , . . . , eg ; m) = seq (g, m; ρW )

for every integer m ≥ mETF (g, ρW ) := 2 +

Proposition 1.3 (Exact tight-frame acute-neighbor law for non-ETF ensembles). Let (e1 , . . . , eg ) ⊂
P
g
S n−1 be a unit-norm tight frame ( gj=1 ej e⊤
j = n In ) such that every axis ei has exactly d+ ≥ 1
neighbors j =
̸ i with |⟨ei , ej ⟩| = ρ > 0 and all remaining g −1−d+ pairs are orthogonal (⟨ei , ej ⟩ = 0).
Then ng − 1 = d+ ρ2 , and an explicit 1- and 2-active acute-pair joint POVM achieves the universal
coherence ceiling (6) identically:
sSn (e1 , . . . , eg ; m) = seq (g, m; ρ)

for every integer m ≥ 2 +

2(g − 2)
p
.
2 − 2(1 + ρ)

In particular, the C2 cuboctahedron (n = 3, g = 6, d+ = 4,
sCub (m) = seq (6, m; 1/2)
√ρ = 1/2) satisfies
√
identically for every integer m ≥ 32 (since 2 + 8/(2 − 3) = 18 + 8 3 ≈ 31.856).
3


Theorem 1.4 (Exact R2 Mercedes law and pure-rational re-entrant symmetry breaking). Consider
g = 3 unit axes in the planar spin factor S2 (R2 ).
(a) Exact all-m
Mercedes law. For the D3 -symmetric Mercedes ETF e1 = (1, 0), e2,3 =
√
(−1/2, ± 3/2), the exact compatibility threshold for every integer m ≥ 2 is

√

3 − 4)
4
+
(m
−
2)(3



 4 + m + (m − 2)(3√3 − 4) , 2 ≤ m ≤ 9,
!
sM2 (m) =
(8)

1
2


√
,
m ≥ 10.

3 1 +
1+ m
4 ( 3 − 1)
√
In particular, sM2 (2) = 2/3 and sM2 (3) = (3 − 3)/2.
(b) Degenerated T-shape dominance window. For the
√ degenerated geff = 2 T-shape
(ex , ey , ey ), whose threshold equals s∗ (2, m) = 12 (1+(1+m/ 2)−1 ), one has s∗ (2, m) < sM2 (m)
strictly for m ∈ {7, 8, 9, 10}, whereas
< s∗ (2, m) for m ∈ {2, 3, 4, 5, 6} and for every
√ sM2 (m) √
integer m ≥ 11 (exact crossing 6( 3 + 1) − 4 2 ∈ (10, 11)).
(c) Pure-rational Pythagorean symmetry breaking and re-entrant restoration. Let
e1 = (1, 0) and e2,3 = (9/41, ±40/41) ∈ Q2 ∩ S 1 . Certified by the single fixed rational dual
triple u1 = (1, 0), u2,3 = (1/9, ±5/9), this symmetry-broken triple satisfies, for all seven
consecutive integers m ∈ {5, 6, 7, 8, 9, 10, 11},
sPyth (m) < min sM2 (m), s∗ (2, m) .


Conversely, sM2 (m) < sPyth (m) for m ∈ {2, 3, 4}, and Mercedes permanently re-enters to
satisfy sM2 (m) < sPyth (m) for every integer m ≥ 12.
Theorem 1.5 (Exact C2 Tetrahedron law and quadruple re-entrant phase diagram at g = 4).
Consider g = 4 unit axes on the qubit Bloch sphere S3 (C2 ).
(a) Exact all-m Tetrahedron law (skipping r = 3). For the S4 -symmetric regular tetrahedron
ETF √13 {(1, 1, 1), (1, −1, −1), (−1, 1, −1), (−1, −1, 1)}, the exact r-active zonotope maxima
√
p
p
are (M1 , M2 , M3 , M4 ) = (1, 8/3, 11/3,√4/ 3). The√r = 3 level is strictly inactive for all
m ≥ 2 via the exact integer margin (2 + 2)2 = 6 + 4 2 > 11 ⇐⇒ 32 > 25, giving

√

2 + (m − 2)( 2 − 1)


√
√
, 2 ≤ m ≤ 12,



m(
3
−
1)
+
2
+
(m
−
2)(
2
−
1)




sTet (m) =



1
3

1 +

√ 
,



4
2− 8/3 

√

1+ m
·
2

(9)

m ≥ 13.

8/3−1

√
In particular, sTet (2) = 1/ 3.
(b) Quadruple re-entrant phase diagram. Compare the three canonical four-axis configurations Merc(3 + 1) (planar Mercedes plus orthogonal pole (0, 0, 1)), Tet (regular tetrahedron),
and Orth + Dup (three orthogonal Pauli axes plus one duplicate, threshold s∗ (3, m)). The
most incompatible (smallest-s) configuration undergoes exactly four leadership reversals across
five regimes:
√
√
• Regime I (m ∈ {2, 3}): Merc(3 + 1) strictly wins: sM31 (2) = 2/ 13 < 1/ 3 and
sM31 (3) < sTet (3) < s∗ (3, 3).
• Regime II (m ∈ {4, 5, 6}): Tet overtakes: sTet (m) < sM31 (m) < s∗ (3, m).
• Regime III (m ∈ {7, 8, 9, 10}): Merc(3 + 1) re-enters: sM31 (m) < sTet (m) and
sM31 (m) < s∗ (3, m).
4


• Regime IV (m ∈ {11, 12, 13, 14}): Orth + Dup overtakes both: s∗ (3, m) < sM31 (m)
and s∗ (3, m) < sTet (m).
• Regime V (all m ≥ 15): Tet re-enters permanently, satisfying sTet (m) < sM31 (m) and
sTet (m) < s∗ (3, m) for every integer m ≥ 15.
Theorem 1.6 (Exact Platonic phase diagrams at g = 6 on C2 and immediate reversal at m = 3).
Consider g = 6 unit axes on the qubit Bloch sphere S3 (C2 ).
(a) Exact five-regime Cuboctahedron law and rational fixed point sCub (3) = 1/2. For the
six cuboctahedron (D3 root) axes √12 (±1, ±1, 0) and coordinate permutations, the exact r-active
√ √ √
√
zonotope maxima are (M1 , . . . , M6 ) = (1, 3, 6, 2 2, 3, 10), yielding exact zero-gap closed
forms across all five active-pair regimes: m = 2 ({5, 6}), 3 ≤ m ≤ 5 ({4, 5}), 6 ≤ m ≤ 12
({3, 4}), 13 ≤ m ≤ 31√({2, 3}), and m ≥ 32 ({1, 2}, exact coherence ceiling seq (6, m; 1/2)).
At m = 3, the radical 2 cancels identically to yield the exact rational fixed point
1
sCub (3) = ,
2
witnessed primally by a 12-effect uniform 5-active joint POVM supported on the 12 cuboctahedron
10/12 = 5/6) and dually by (α, β) =
√ vertices
√ ±ek (weight 1/12, active probability
2
(1 − 2/3, (5 2 − 6)/3) (with r = 6 certified by 34 = 1156 > 1152 = 2 · 242 ).
(b) Exact four-regime
p r = 5). For the six icosahedron
√ Icosahedron ETF law (skipping
√
ETF axes (ρW = 1/ 5, cyclic permutations
of
(0,
±1,
ϕ)/
1 + ϕ2 with
ϕ = (1
+ 5)/2),
√
√
√
√
√
√ the
2
6
8
8
2
exact squared maxima are Mr = (1, 2+ 5 5, 3+ 5 5, 4+ 5 5, 5+ 5 5, 6+2 5 = (1+ 5)2 ).
The level r = 5 is strictly inactive for all m ≥ 2, yielding exact zero-gap closed forms across
all four regimes: 2 ≤ m ≤ 5 ({4, 6}),
√ 6 ≤ m ≤ 11 ({3, 4}), 12 ≤ m ≤ 28 ({2, 3}), and m ≥ 29
({1, 2}, exact ETF law seq (6, m; 1/ 5)).
(c) Exact Platonic reversal. At m = 2, Cuboctahedron strictly beats Icosahedron:
√
√
10
1+ 5
<
= sIco (2)
(16 < 20).
sCub (2) =
6
6
At m = 3, Icosahedron immediately overtakes Cuboctahedron via the 16-unit integer margin
582 = 3364 < 3380 = 5 · 262 :
q
√
2 1 + 2/ 5
1
q
sIco (3) =
√
√ < 2 = sCub (3),
5 − 5 + 2 1 + 2/ 5
and strictly dominates Cuboctahedron (sIco (m) <√sCub (m)) for every integer m ≥ 3 (certified
for 3 ≤ m ≤ 31 and proved for all m ≥ 32 by 1/ 5 < 1/2 ⇐⇒ 4 < 5).

2

Proof of Theorem 1.2: Polar Duality, Coherence Ceiling, and
All-ETF Law

2.1

Part (a): Exact Charnes-Cooper zonotope polar dual

Fix n, g, m ≥ 2 and unit vectors e1 , . . . , eg ∈ S n−1 . By (1) and (2) and inversion symmetrization
(cϵ , vϵ ) 7→ 12 ((cϵ , vϵ ) + (c−ϵ , −v−ϵ )), a visibility s ∈ [0, 1] is achievable if and only if there exist
nonnegative weights cϵ ≥ 0 and vectors wϵ = cϵ vϵ ∈ Rn satisfying ∥wϵ ∥2 ≤ cϵ for every ϵ ∈
{−1, 0, +1}g , together with the linear constraints
X
ϵ:ϵi ̸=0

cϵ = s +

2(1 − s)
,
m

X

cϵ =

ϵ:ϵi =0

(m − 2)(1 − s)
,
m

X

ϵi wϵ = sei

(10)

ϵ

for every i ∈ {1, . . . , g}. Note that summing the first two equations in (10) automatically enforces
P
ϵ cϵ = 1.
5


(a) Planar R2 (g = 3) Re-Entrant Bifurcation
Symmetry breaking
m ∈ {5, . . . , 11}

Re-entrant
Mercedes

Visibility s(m)

0.62

+10

103 (s(m) − sTet (m))

0.64

0.60
0.58
0.56
0.54

Mercedes ETF (120◦ )
Pythagorean (9/41, 40/41)
T-shape (ex , ey , ey )

0.52

(b) Qubit C2 (g = 4) Quadruple Reversal

5

6

7

8

9

II: Tet

III: M(3+1)

IV: O+D

V: Tet

Tetrahedron (0)
Merc(3 + 1) − Tet
Orth + Dup − Tet

+5

0

-5

-10

0.50
4

I

10 11 12 13 14 15

3

5

7

Outcomes m

9

11

13

15

17

Outcomes m

Figure 1: Re-entrant phase diagrams for multi-outcome spin-factor incompatibility. (a) In R2
(g = 3), the exact Mercedes ETF and T-shape curves are plotted alongside certified bounds for the
pure-rational Pythagorean triple (9/41, 40/41) (dual upper bounds on m ∈ {5, . . . , 11} and exact
vector-marginal primal lower bounds on m ∈ {4, 12, . . . , 15}), showing strict symmetry breaking
across m ∈ {5, . . . , 11} (orange band) and permanent Mercedes re-entry at m ≥ 12 (blue band).
(b) On the qubit Bloch sphere C2 (g = 4), plotting 103 (s(m) − sTet (m)) exposes all four exact
leadership reversals across Regimes I (m ∈ {2, 3}: Merc(3 + 1)), II (m ∈ {4, 5, 6}: Tetrahedron),
III (m ∈ {7, 8, 9, 10}: Merc(3 + 1)), IV (m ∈ {11, 12, 13, 14}: Orth + Dup), and V (all m ≥ 15:
permanent Tetrahedron ETF dominance).
g
1
Weak duality. Let u1 , . . . , ug ∈ Rn and αi , βi ∈ R satisfy (4) with D := m
i=1 (2αi + (m −
2)βi ) > 0, and let (s, cϵ , wϵ ) satisfy (10) with ∥wϵ ∥2 ≤ cϵ . By Cauchy-Schwarz and (4), for every
ϵ ∈ {−1, 0, +1}g ,

P

g
DX

ϵi ui , wϵ

E

i=1

≤

g
X



ϵi ui ∥wϵ ∥2 ≤ 
2

i=1


X

αi +

i:ϵi ̸=0

X

βj  cϵ .

j:ϵj =0

Summing over all ϵ ∈ {−1, 0, +1}g and substituting (10) yields
s

g
X

⟨ui , ei ⟩ ≤

i=1

g
X
i=1


αi

2(1 − s)
s+
m


+

g
X
i=1

g

βi

X
(m − 2)(1 − s)
=s
αi + (1 − s)D.
m
i=1

Pg

Setting N := i=1 (⟨ui , ei ⟩−αi ), this rearranges to s(N +D) ≤ D. If N ≤ 0, then s ≤ 1 ≤ D/(N +D)
when N + D > 0 (and the ratio N/D ≤ 0 cannot exceed the trivial dual value 0); if N > 0, dividing
by N + D > 0 gives s ≤ D/(N + D) = (1 + N/D)−1 . Taking the infimum over feasible dual tuples
proves sSn (e1 , . . . , eg ; m) ≤ (1 + τ )−1 .
Strong duality and positivity of D. The primal problem (10) is a finite-dimensional secondorder cone program (SOCP) over Lorentz cones {(cϵ , wϵ ) ∈ R+ × Rn : ∥wϵ ∥2 ≤ cϵ }. We verify
Slater’s strict interiority condition separately for m ≥ 3 and m = 2:
(0)

• For m ≥ 3: define the product-noise distribution cϵ := (1/m)|{i:ϵi ̸=0}| ((m−2)/m)|{i:ϵi =0}| > 0
(0)
with wϵ = 0 on all 3g patterns ϵ ∈ {−1, 0, +1}g . It satisfies (10) exactly at s = 0
(0)
(active probability 2/m per axis, zero-outcome probability (m − 2)/m) with cϵ > 0 and
(0)
(0)
∥wϵ ∥2 = 0 < cϵ on every ϵ ∈ {−1, 0, +1}g .
• For m = 2: the zero-outcome constraint in (10) forces cϵ = 0 on every pattern containing a
0 entry (and the multipliers βi drop out of D since (m − 2)βi = 0). Restricting the SOCP
(0)
domain to the 2g full-support patterns ϵ ∈ {−1, +1}g , the uniform point cϵ = 2−g > 0,
(0)
(0)
(0)
(0)
wϵ = 0 satisfies (10) at s = 0 with cϵ > 0 and ∥wϵ ∥2 = 0 < cϵ on every ϵ ∈ {−1, +1}g .
6


Because the primal objective s ∈ [0, 1] is bounded and attained by compactness, standard conic
strong duality [13] guarantees the existence of dual multipliers (ui , αi , βi ) satisfying (4) (on
{−1, 0, +1}g for m ≥ 3, or on {−1, +1}g for m = 2, extended to all of {−1, 0, +1}g by takP
ing βi sufficiently large without changing D) with gi=1 ⟨ui , ei ⟩ = 1 and s∗ (N + D) = D. Moreover,
Pg
for any feasible dual tuple with i=1 ⟨ui , ei ⟩ > 0 (hence ui ̸= 0 for at least one i), averaging (4)
(0)
against the strictly positive s = 0 product-noise distribution cϵ immediately forces


D=

X


c(0)
ϵ

ϵ



αi +

X

i:ϵi ̸=0

X

βj  ≥

X

c(0)
ϵ

ϵ

j:ϵj =0

g
X

ϵi ui

i=1

2

> 0,

̸ 0 (otherwise flipping ϵi yields 2ui = 0
since at least one pattern ϵ in the support of c(0) has ϵi ui =
P
for all i). Note also that shifting (αi , βi ) 7→ (αi + ti , βi + ti ) with gi=1 ti = 0 leaves (4), N , and D
identically invariant (gauge invariance). This completes the proof of (3).
P

2.2

Part (b): Extreme-ray 1/geff limit dichotomy

First, suppose ej = ±ei for some j =
̸ i. Any joint POVM for the g measurements restricts by
marginalization to a joint POVM for the remaining g − 1 measurements, so s(e1 , . . . , eg ; m) ≤
s(e1 , . . . , ebj , . . . , eg ; m). Conversely, given a joint POVM for the g − 1 measurements excluding
ej , duplicating the i-th outcome label (flipping +1 ↔ −1 when ej = −ei , and keeping 0 as 0)
produces an exact joint POVM for all g measurements at the same visibility s. By induction,
sSn (e1 , . . . , eg ; m) depends only on the geff distinct projective lines {±ei }.
Thus we may assume e1 , . . . , eg are pairwise non-parallel (geff = g), which means ρ :=
pad (e )
maxi̸=j |⟨ei , ej ⟩| < 1. On the one hand, convex-combining the g projective measurements Em
i
with probability 1/g each and outputting a uniformly random label in {1, . . . , m} on the g − 1
unmeasured axes gives an explicit joint POVM for every m ≥ 2 whose marginal on axis i is
pad
g−1
1 pad
1
g Em (ei ) + g · m (I, . . . , I) = Em,1/g (ei ), proving sSn (e1 , . . . , eg ; m) ≥ 1/g identically. On the
other hand, Part (c) below proves sSn (e1 , . . . , eg ; m) ≤ seq (g, m; ρ) = g1 + O(1/m) whenever ρ < 1.
By the squeeze theorem, limm→∞ sSn (e1 , . . . , eg ; m) = 1/g.

2.3

Part (c): Universal coherence ceiling

√
p
Let ρ = maxi̸=j |⟨ei , ej ⟩| < 1 and c = 2(1 + ρ) ∈ [ 2, 2), so ρ = c2 /2 − 1. In the Charnes-Cooper
dual (4), choose ui = ei for all i ∈ {1, . . . , g} and uniform scalars
α=

(g − 1)c − (g − 2)
,
g

β=

2−c
.
g

For any pattern ϵ ∈ {−1, 0, +1}g with support size r = |{i : ϵi ̸= 0}| ∈ {0, 1, . . . , g}:
• If r = 0, the left-hand side of (4) is gβ = 2 − c > 0 = ∥0∥2 .
• If r ≥ 1, the left-hand side of (4) simplifies identically to
rα + (g − r)β = gβ + r(α − β) = (2 − c) + r(c − 1) = 1 + (r − 1)(c − 1) > 0,
whereas the squared right-hand side satisfies the Gram bound
g
X
i=1

2

ϵi ei

2

=r+

X

 c2

ϵi ϵj ⟨ei , ej ⟩ ≤ r + r(r − 1)ρ = r + r(r − 1)

i̸=j
ϵi ,ϵj ̸=0

2


−1 .

Subtracting this upper bound from (1 + (r − 1)(c − 1))2 produces the exact polynomial identity (5):
setting x = r − 1 and y = c − 1,
2(1 + xy)2 − 2(x + 1) + (x + 1)x(y 2 + 2y − 1) = x(x − 1)(1 − y)2 = (r − 1)(r − 2)(2 − c)2 ≥ 0


7


for every integer r ≥ 1 (vanishing at r = 1, 2 and strictly positive for r ≥ 3). Hence (4) holds for
every ϵ ∈ {−1, 0, +1}g . Computing the dual numerator and denominator gives
N = g(1 − α) = (g − 1)(2 − c),

D=


g
2g(c − 1)
2α + (m − 2)β = (2 − c) +
> 0,
m
m

whence N + D = g(2 − c) + 2g(c−1)
and
m
m 2−c
1
D
1 2 c−1 + g
=
= · m 2−c
N +D
g 2 c−1 + 1
g

g−1
1+
2−c
1+ m
2 · c−1

!

= seq (g, m; ρ).

√
1
Finally, 2−c
c−1 = c−1 − 1 is strictly decreasing in c ∈ [ 2, 2), so seq (g, m; ρ) is strictly increasing in
ρ ∈ [0, 1).

2.4

Part (d): Exact zero-duality-gap all-ETF law
q

g−n
Let (e1 , . . . , eg ) be any real ETF in Rn with ρW = n(g−1)
∈ (0, 1) and cW = 2(1 + ρW ) ∈
√
( 2, 2). For every unordered pair 1 ≤ i < j ≤ g, define σij := sgn(⟨ei , ej ⟩) ∈ {−1, +1}, so that
⟨ei , σij ej ⟩ = ρW and ∥ei + σij ej ∥2 = cW . Set s := seq (g, m; ρW ) and u := s + 2(1−s)
m . Observe first
that
2g(1 − s)
gu ≤ 2 ⇐⇒ gs +
≤ 2.
m

Using gs − 1 =

and 1 − s = g−1
m 2−cW
g ·
g−1

1+ 2 c

W −1

2 − gu = 1 − (gs − 1) −

m 2−cW
2 cW −1
2−cW
1+ m
2 cW −1

p

, a direct algebra check shows

2g(1 − s)
m


2(g−2)
2−cW
2−cW
2−cW
1+ m
2(cW −1) m − 2 − 2−cW
2 cW −1 − (g − 1) − (g − 1) cW −1
=
=
2−cW
2−cW
1+ m
1+ m
2 cW −1
2 cW −1


.

Therefore p1 := 2 − gu ≥ 0 holds if and only if m ≥ mETF (g, ρW ) = 2 + 2(g−2)
2−cW . Moreover,
p2 := gu − 1 > 0 holds automatically since s > 1/g implies gu > gs > 1.
Now define a symmetric joint POVM supported exclusively on 1-active and 2-active patterns:
p1
• On each of the 2g singleton patterns ±ei (i ∈ {1, . . . , g}), place weight c = 2g
and unit Bloch
vector ±ei .

• On each of the g(g − 1) acute-pair patterns ±(ei + σij ej ) (1 ≤ i < j ≤ g), place weight
e +σ e
p2
c = g(g−1)
and unit Bloch vector ± i cWij j .
All weights are nonnegative and sum to p1 + p2 = 1. For each axis i ∈ {1, . . . , g}, the active
probability equals
2·

p2
p1 + 2p2
(2 − gu) + 2(gu − 1)
2(1 − s)
p1
+ 2(g − 1) ·
=
=
=u=s+
.
2g
g(g − 1)
g
g
m

g
Crucially, because σij = ⟨ei , ej ⟩/ρW for every j ̸= i, the tight-frame identity gj=1 ej e⊤
j = n In and
g−n
the Welch identity nρ
= (g − 1)ρW force all components orthogonal to ei to cancel identically:
W

P



g



1
1 X
σij ej =
⟨ei , ej ⟩ej − ei  =
ρW j=1
ρW
j̸=i

X

8


g
− 1 ei = (g − 1)ρW ei .
n


Consequently, the Bloch vector marginal along axis i equals
X
ϵ

ϵi cϵ vϵ =


X
p1
p1
p1 + cW p2
2p2
2p2
(g − 1)ei +
σij ej = ei +
(1 + ρW )ei =
ei +
ei .
g
g(g − 1)cW
g
gc
g
W
j̸=i

Finally, since p1 + cW p2 = (2 − cW ) + g(cW − 1)u and u = s + 2(1−s)
m , the identity (2 − cW ) +
2(1−s)
2g(cW −1)
g(cW − 1)(s + m ) = gs is equivalent to (2 − cW )(gs − 1) =
(1 − s), which is satisfied
m
identically by s = seq (g, m; ρW ). Hence this explicit joint POVM achieves visibility seq (g, m; ρW ),
matching the dual upper bound of Part (c) with exact zero gap. √
Checking the six explicit real
ETFs in Certificate C01 (including the (6, 16) Clebsch ETF in {±1/ 6}6 and the (7, 28) triangular
ETF in 1⊥ ⊂ Z8 ) yields the stated thresholds mETF ∈ {10, 13, 20, 29, 79, 144}.
Proof of Proposition 1.3. Under the hypotheses of Proposition 1.3, let N (i) := {j ̸= i :
⟨ei , ej ⟩ ̸= 0} (|N (i)| = d+ ) and σij := sgn(⟨ei , ej ⟩) for j ∈ N (i). Taking the squared Gram trace

2
gives g 1 + d+ ρ2 = tr(G2 ) = gn =⇒ ng − 1 = d+ ρ2 , and the tight-frame identity gives


X
j∈N (i)

σij ej =



g
X

1
1
⟨ei , ej ⟩ej − ei  =
ρ j=1
ρ


g
− 1 ei = d+ ρ ei .
n


Assigning weight p1 /(2g) to each of the 2g singletons ±ei (Bloch vector ±ei ) and weight p2 /(gd+ )
to each
ej ) (j ∈ N (i), unit Bloch vector ±(ei + σij ej )/c with
p of the gd+ acute pairs ±(ei + σij
p1
p2
2
c = 2(1 + ρ)) gives active probability 2 2g
+ 2d+ gd
= p1 +2p
= u and exact vector marginal
g
+

X
p1
2p2 
p1
2p2 (1 + ρ)
p1 + cp2
ei +
d+ ei +
σij ej = ei +
ei =
ei = seq (g, m; ρ) ei ,
g
gd+ c
g
gc
g
j∈N (i)

with p1 = 2 − gu ≥ 0 iff m ≥ 2 + 2(g−2)
gap. For the
2−c , matching Theorem 1.2(c) with zero
√
√
cuboctahedron (n = 3, g = 6, d+ = 4, ρ = 1/2, checked in Lean 4), 2 + 8/(2 − 3) = 18 + 8 3 ≈
31.856, proving exact equality for all m ≥ 32.

3

Proof of Theorem 1.4: Planar R2 Re-Entrant Symmetry Breaking

3.1

Part (a): Exact all-m Mercedes (120◦ ) law

√
For the planar
e1 = (1, 0), e2,3 = (−1/2, ± 3/2) (equivalently
√ D3 -symmetric Mercedes ETF
(2, −1, −1)/ 6 and cyclic permutations in 1⊥ ⊂ R3 ), √
exhausting all 33 = 27 signed patterns gives
exact r-active zonotope maxima (M1 , M2 , M3 ) = (1, 3, 2) (Certificate C02). By D3 transitivity,
3
the symmetric dual optimization reduces to maximizing 3(1 − α)/( m
(2α + (m − 2)β)) subject to
√
α + 2β ≥ 1, 2α + β ≥ 3, and 3α ≥ 2.
√
• For m = 2, (m − 2)β = 0, so setting α = 2/3 and β = 3 − 4/3 gives sM2 (2) ≤ 2/3, attained
by the uniform 3-active POVM on the 6 patterns summing to ±2ei (unit Bloch vector ±ei ,
vector marginal 16 (2 · 1 + 4 · 21 )ei = 23 ei ).
√
• For 3√≤ m ≤ 9, the active pair is {2, 3}: solving 3α =√2 and 2α + β = 3 gives α = 2/3 and
β = 3 − 4/3, with strict slack at r = 1 (α + 2β = 2 3 − 2 > 1 ⇐⇒ 12 > 9). Substituting
into D/(N + D) gives
√
2α + (m − 2)β
4 + (m − 2)(3 3 − 4)
√
sM2 (m) =
=
.
m(1 − α) + 2α + (m − 2)β
4 + m + (m − 2)(3 3 − 4)
9


√
Primally, mixing weight p2 = 3(1 − u) on the 6 acute-pair 2-active patterns (norm 3) and
weight p3 = 3u − 2 on the 6 maximal 3-active patterns (norm 2) is nonnegative iff u ∈ [2/3, 1],
which holds identically for 3 ≤ m ≤ 9 (at m = 9, u ≈ 0.6725 > √
2/3), and√achieves exact
√
3 √
1
marginal 3 ( 3p2 + 2p3 ) = sM2 (m). At m = 3, this simplifies to 3+3 3 3 = 3−2 3 .
√
• For m ≥ 10, since mETF (3, 1/2) = 2 + 2−2√3 = 6 + 2 3 ∈ (9, 10), Theorem 1.2(d) gives
√

√ 3 =
sM2 (m) = seq (3, m; 1/2) = 31 (1 + 1+ m (2√3−1) ) identically (using 2(2−
3−1)
4

3.2

√

3−1
4 ).

Part (b): T-shape dominance window

For the degenerated T-shape (ex , ey ,√
ey ), Theorem 1.2(b) collapses √
s to the two-axis orthogonal
threshold s∗ (2, m) = 12 (1 + (1 + m/ 2)−1 ) (from M1 = 1, M2 = 2). Exact rational interval
comparison (Certificate C02) verifies sM2 (m) < s∗ (2, m) for m ∈ {2, 3, 4, 5, 6} and s∗ (2, m) < sM2 (m)
for m ∈ {7, 8, 9, 10} (e.g., at m = 9,√s∗ (2, 9) ≈ 0.56790 < 0.57891 ≈ sM2 (9)). For m ≥ 10, comparing
√
sM2 (m) = 31 (1 + 1+k2M m ) (kM = ( 3 − 1)/4) against s∗ (2, m) = 12 (1 + 1+k1T m ) (kT = 1/ 2) gives
sM2 (m) < s∗ (2, m) ⇐⇒ kM kT m2 + (4kM − 3kT )m > 0 ⇐⇒ m >

√
√
3
4
−
= 6( 3 + 1) − 4 2.
kM
kT

√
√
Because 6( 3 + 1) − 4 2 ≈ 10.7354 ∈ (10, 11), sM2 (m) < s∗ (2, m) holds unconditionally for every
integer m ≥ 11.

3.3

Part (c): Pure-rational Pythagorean symmetry breaking and permanent
restoration

Let e1 = (1, 0) and e2,3 = (9/41, ±40/41) ∈ Q2 ∩ S 1 (92 + 402 = 412 ).
Strict symmetry breaking on m ∈ {5, 6, 7, 8, 9, 10, 11}. Fix the single rational dual triple u1 =
P
787
(1, 0) and u2,3 = (1/9, ±5/9) ∈ Q2 , whose exact inner-product sum is 3i=1 ⟨ui , ei ⟩ = 1+2 9+200
369 = 369 .
Multiplying by 9 gives integer dual vectors (9, 0), (1, 5), (1, −5), whose orbit norm maxima across
all 26 nonzero patterns ϵ ∈ {−1, 0, +1}3 \ {0} are
√
√
√
∥9u1 ∥ = 9, ∥9u2 ∥ = 26, ∥9(u2 − u3 )∥ = 10, ∥9(u1 + u2 )∥ = 125, ∥9(u1 + u2 − u3 )∥ = 181.
Setting β1 = 0 (by gauge invariance, §2.1), the single explicit 4-digit rational dual vertex
2
P
P
5
1541
(α1 , α2 , β1 , β2 ) = ( 1919
≥
ϵi ̸=0 αi + ϵj =0 βj
5000 , 9 , 0, 5000 ) satisfies all 26 squared-norm inequalities
P
1176889
2
∗
∥ ϵi ui ∥2 identically over Q (with N = 1845000 ) and proves sPyth (m) < min(sM2 (m), s (2, m)) for
every m ∈ {5, 6, 7, 8, 9, 10, 11} (Appendix A, Table 3).
Exact vector-marginal primal POVMs for m ∈ {2, 3, 4} and permanent restoration for
all m ≥ 12. We now construct explicit mirror-symmetric (y 7→ −y, swapping axes 2 ↔ 3) joint
P
POVMs with exact vector marginals ϵ ϵi cϵ vϵ = sei on every axis i ∈ {1, 2, 3} (no projection
relaxation). Denote the inversion-symmetric pattern orbits by total orbit weight:
• S1 = {(±1, 0, 0)} with vector ±(r1 , 0) (0 < r1 ≤ 1; default r1 = 1), contributing (a1 , a2 ) =
(1, 0) and marginals (m1x , m2x , m2y ) = (r1 , 0, 0);
−
• P23
= {(0, +1, −1), (0, −1, +1)} with vector ±(0, 1), contributing (0, 1) and (0, 0, 1);
+
• P12
(vx , vy ) = {±(1, 1, 0), ±(1, 0, 1)} (half weight per mirror partner, vector ±(vx , ±vy )),
contributing (1, 12 ) and (vx , 12 vx , 21 vy );

• T +++ = {±(1, 1, 1)} with vector ±(1, 0), contributing (1, 1) and (1, 1, 0);

10


• T ++− (vx , vy ) = {±(1, 1, −1), ±(1, −1, 1)} with vector ±(vx , ±vy ), contributing activity (1, 1)
and vector marginals (vx , 0, vy ).
9
Every vector marginal equation m1x = s, m2x = 41
s, m2y = 40
41 s and activity equation a1 = a2 =
2(1−s)
s + m holds identically across all four regimes (all rational weights printed in Appendix A,
Table 3, and checked in Certificate C03):
9
1. Regime m ∈ {2, 3, 4}: At m = 2, putting weight wT +++ = 41
s on T +++ and weight
wT ++− = √841 s on T ++− ( √441 , √541 ) satisfies wT +++ + wT ++− = 1 with exact vector marginals
at
2
41
√ > = sM2 (2) ⇐⇒ 1052 = 11025 > 10496 = 256 · 41.
sPyth (2) ≥
3
9 + 8 41

At m = 3 and m = 4, explicit 5-orbit pure-rational POVMs using Pythagorean unit vectors
20 21
3 4
8
( 15
17 , 17 ), ( 29 , 29 ), and ( 5 , 5 ) (Table 3) achieve exact vector-marginal visibilities sPyth (3) ≥
√
3− 3
745
≈
0.64614
>
1153
2
sM2 (4).

≈ 0.63397 = sM2 (3) and sPyth (4) ≥ 615
989 ≈ 0.62184 > 0.61510 ≈

2. Anchor m = 12 and Anchor m = 18: At m = 12, the 5-orbit rational POVM POVM12
56 33
3 4
8
(Table 3, denominator 53111, using ( 15
17 , 17 ), ( 65 , 65 ), and ( 5 , 5 )) achieves exact vector
28823
marginal s12 = 53111 ≈ 0.54269 > 0.54192 ≈ sM2 (12). At m = 18, the 3-orbit rational POVM
−
23
176
POVM18 assigning weights 125
403 to S1 (with shrunk Bloch vector ( 25 , 0)), 403 to P23 , and
2(1−s
+ 15 8
102
125+176+102
18 )
= 1, exact activity u18 = 227
, and
403 to P12 ( 17 , 17 ) satisfies
403
403 = s18 +
18
45
9
205
200
40 205
exact vector marginals m1x = 205
,
m
=
=
·
,
m
=
=
·
,
achieving
2x
2y
403
403
41 403
403
41 403
s18 = 205
403 ≈ 0.50868 > 0.48858 ≈ sM2 (18) (kernel-checked in Lean 4).
3. Bridge m ∈ {13, 14, 15, 16, 17}: Mixing θ(m) POVM12 + (1 − θ(m)) POVM18 with θ(m) ∈
mix )
(0, 1) solving θu12 + (1 − θ)u18 = smix + 2(1−s
preserves exact vector marginals identically
m
and strictly exceeds sM2 (m) at every m ∈ {13, . . . , 17} (Table 3).
4. All m ≥ 18: Mixing θ(m) POVM18 + (1 − θ(m)) POVMsing (where POVMsing is the s = u =
806
1/3 singleton POVM with exact vector marginals 13 ei ) at θ(m) := 33m+212
∈ (0, 1] (for all
(m))
m ≥ 18) satisfies umix (m) = smix (m) + 2(1−smix
identically and achieves
m

m + 212
11m + 212
11
sPyth (m) ≥ smix (m) =
=
.
33m + 212
3m + 212
11
√

m+6(1+ √3)
m+C
Comparing with sM2 (m) = 3m+6(1+
(both of the strictly increasing form 3m+C
), permanent
3)

Mercedes restoration sM2 (m) < sPyth (m) holds unconditionally for every integer m ≥ 18 via
the single integer margin
√
√
212
> 6(1 + 3) ⇐⇒ 73 > 33 3 ⇐⇒ 732 = 5329 > 3267 = 332 · 3.
11

4

Proof of Theorem 1.5: Qubit C2 Quadruple Re-Entrant Phase
Diagram

4.1

Part (a): Exact all-m Tetrahedron law (skipping r = 3)

For the regular tetrahedron axes e1 = √13 (1, 1, 1), e2 = √13 (1, −1, −1), e3 = √13 (−1, 1, −1), e4 =

√1 (−1, −1, 1), exhaustive enumeration of all 34 = 81 signed patterns in {−1, 0, +1}4 (Certificate
3

C04) yields the exact r-active maxima
M1 = 1,

M2 =

r

8
,
3

M3 =
11

r

11
,
3

4
M4 = √
3


(attained respectively by e1 , e1 − e2 = √13 (0, 2, 2), e1 − e2 − e3 = √13 (1, 1, 3), and e1 + e2 − e3 − e4 =
√1 (4, 0, 0)). By S4 transitivity, the dual LP minimizes over (α, β) satisfying rα + (4 − r)β ≥ Mr
3

for r ∈ {1, 2, 3, 4}.
√
√
p
Solving
the√{2, 4} active equations 4α = 4/ 3 and 2α + 2β = 8/3 gives α = 1/ 3 and
√
β = ( 2 − 1)/ 3. Crucially, this line strictly clears the r = 3 constraint:
√
r
√
√
√
11
2+ 2
>
3α + β = √
⇐⇒ (2 + 2)2 = 6 + 4 2 > 11 ⇐⇒ 4 2 > 5 ⇐⇒ 32 > 25.
3
3
√
√
√
√
>
It also strictly clears r = 1 since α + 3β = 3 √2−2
1
⇐⇒
3
2
>
2
+
3
(indeed
3
2 ≈ 4.24 >
3
√
3.73 ≈ 2 + 3). Thus r = 3 lies strictly below the concave hull of r 7→ Mr and can never be
active for any m ≥ 2. Substituting (α, β) into D/(N + D) gives (9) for 2 ≤ m ≤ 12, where the
primal {2, 4}-active S4 -orbit mix has nonnegative weights iff u ∈ [1/2, 1]; since mETF (4, 1/3) =
4
2+ √
≈ 12.8990 ∈ (12, 13), u ≥ 1/2 holds for 2 ≤ m ≤ 12, and Theorem 1.2(d) locks
2−

8/3

sTet (m) = seq (4, m; 1/3) for every integer m ≥ 13.

4.2

Part (b): Proof of all four leadership reversals

For Orth + Dup, Theorem 1.2(b) identifies its threshold identically with the 3-axis Clifford threshold
2 √
s∗ (3, m) (exact {2, 3} law for m ∈ {2, 3, 4, 5} and exact {1, 2} law 13 (1 + 1+m/
) for all m ≥ 6
2
√
√
since 2 + 2/(2 − 2) = 4 + 2 ∈ (5, 6)).
√
For Merc(3+1) with e1 = (1, 0, 0), e2,3 = (−1/2, ± 3/2, 0), and e4 = (0, 0, 1), D3 ×Z2 symmetry
reduces the dual vectors to ui = ei (i = 1, 2, 3) and u4 = (0, 0, z) for a singleqparameter z > 0, with
only 7 orbit classes (k, j) ∈ {0, 1, 2, 3} × {0, 1} \ {(0, 0)} having exact norm Mxy (k)2 + jz 2 where
2 = (0, 1, 3, 4). Every strict inequality across Regimes I through V is certified in exact Q with
Mxy
zero floating-point operations (Certificates C05 and C06):
• Regime I (m
= 2, z = 4/3 yields the exact 1-orbit primal/dual value
√ ∈ {2, 3}): At m √
sM31 (2) = 2/ 13 ≈ 0.55470 < 1/ 3 = sTet (2) = s∗ (3, 2). At m = 3, the exact rational dual
witness at z = 10/7 (tight on {(2, 1), (3, 0), (3, 1)}) proves sM31 (3) ≤ 0.51499 < 0.52365 ≈
sTet (3) < 0.52727 ≈ s∗ (3, 3).
• Regime II (m ∈ {4, 5, 6}): Explicit 3-orbit exact-Q primal joint POVMs for Merc(3 + 1) at
z ∈ {38/25, 5/3, 5/3} (supported on {(2, 0), (2, 1), (3, 0)} at m = 4, 5 with closed-form weights
(3 − 4u, u, 3u − 2), and on {(0, 1), (2, 0), (2, 1)} at m = 6 with weights (1 − 32 u, 1 − u, 25 u − 1))
certify sTet (m) < sM31 (m), while explicit rational dual scalars (Appendix A, Table 4) certify
the upper chain sM31 (m) < s∗ (3, m) at all three integers m ∈ {4, 5, 6}.
• Regime III (m ∈ {7, 8, 9, 10}): Exact short-denominator rational dual witnesses for
Merc(3 + 1) at z ∈ {13/8, 11/7, 3/2, 3/2} (tight on {(0, 1), (2, 0), (2, 1)}, explicitly tabulated
in Appendix A, Table 4) certify sM31 (m) < min(sTet (m), s∗ (3, m)) across all four integers
m ∈ {7, 8, 9, 10}.
• Regime IV (m ∈ {11, 12, 13, 14}): Explicit 3-orbit exact-Q primal joint POVMs for
Merc(3 + 1) on {(0, 1), (2, 0), (2, 1)} (weights (1 − 32 u, 1 − u, 52 u − 1), Table 4) at z ∈
{17/12, 19/14, 22/17, 27/22} certify s∗ (3, m) < sM31 (m), while direct exact comparison gives
s∗ (3, m) < sTet (m) across m ∈ {11, 12, 13, 14}.
√
2− 8/3
1
3
√
• Regime V (all m ≥ 15): First, comparing sTet (m) = 4 (1 + 1+kTet m ) (kTet =
)
2(

2 √
against s∗ (3, m) = 13 (1 + 1+m/
) yields
2

sTet (m) < s∗ (3, m) ⇐⇒ m >
12

8
kTet

√
− 9 2 ≈ 14.868 ∈ (14, 15),

8/3−1)


Table 1: Exact comparison of the three canonical g = 4 Bloch-sphere configurations across all five
regimes of Theorem 1.5(b), showing all four leadership reversals (winning visibility in bold).
Regime

Outcomes m

sM31 (m)

sTet (m)

s∗ (3, m) (O + D)

Winner

I
I

m=2
m=3

0.55470020
0.51498829

0.57735027
0.52364901

0.57735027
0.52726613

Merc(3 + 1)
Merc(3 + 1)

II
II
II

m=4
m=5
m=6

0.49173324
0.47240683
0.45590959

0.49133381
0.46975085
0.45431507

0.49749246
0.47775737
0.46049571

Tet (Rev. 1)
Tet
Tet

III
III

m=7
m = 10

0.44232595
0.41570576

0.44272761
0.42058077

0.44538291
0.41593290

Merc(3 + 1) (Rev. 2)
Merc(3 + 1)

IV
IV

m = 11
m = 14

0.40958820
0.39557035

0.41565473
0.39826321

0.40927927
0.39449825

Orth + Dup (Rev. 3)
Orth + Dup

V
V

m = 15
m→∞

0.39185212
1/4

0.39022704
1/4 (smaller slope)

0.39077191
1/3

Tet (Rev. 4, perm.)
Tet (all m ≥ 15)

proving sTet (m) < s∗ (3, m) for every integer m ≥ 15. Second, to prove sTet (m) < sM31 (m)
for every integer m ≥ 15, Appendix A (Table 4) and Certificate C05 provide explicit 3-orbit
exact-Q primal joint POVMs on {(0, 1), (2, 0), (2, 1)} across the finite bridge 15 ≤ m ≤ 24,
and for every integer m ≥ 25 we construct a single closed-form 3-orbit primal joint POVM
for Merc(3 + 1) supported on {(0, 1), (1, 0), (2, 0)}: put weight p0,1 = u on (0, 0, 0, ±1) (giving
z-marginal u ≥ s), weight p2,0 = 4u − 1 on the 6 acute planar pairs, and weight
√ p1,0 = 2 − 5u
1
on the 6 planar singletons. Setting the planar vector marginal 3 (p1,0 + 3p2,0 ) = s with
solves explicitly to
u = s + 2(1−s)
m
sM31
primal (m) =

1
3
1+
,
4
1 + kM31 m


kM31 =

4
√ ,
4+6 3

√
√
√ 3) ≥ 0 for every integer m ≥ 25 (since (25−14)2 = 121 > 108 = (6 3)2 ).
with p1,0 = 3(m−14−6
4m+4+6 3
Strict slope separation kM31 < 278/1000 < 289/1000 < kTet (verified by integer squaring
28882 < 3 · 16682 and 8 · 15782 < 3 · 25782 in Certificate C06) proves sTet (m) < sM31
primal (m) ≤
sM31 (m) for every integer m ≥ 25.
√ (Remark: for
√ optimal dual parameter of
plarge m, the true
Merc(3 + 1) locks at z∗ = (3 − 3)/4, solving 1 + z∗2 − z∗ = 3 − 1 identically.)

5

Proof of Theorem 1.6: Cuboctahedron vs Icosahedron Reversal
at g = 6

5.1

Part (a): Five-regime Cuboctahedron law and exact fixed point sCub (3) = 1/2

√
Let the six cuboctahedron (D3 root) axes be ek = ck / 2, where c1 , . . . , c6 ∈ Z3 are (1, 1, 0),
(1, −1, 0), (1, 0, 1), (1, 0, −1), (0, 1, 1), and (0, 1, −1). Exhaustive exact integer enumeration over all
36 = 729 signed patterns ϵ ∈ {−1, 0, +1}6 (Certificate C07, independently kernel-verified in Lean 4)
yields the exact r-active maxima
M12 , M22 , M32 , M42 , M52 , M62 = (1, 3, 6, 8, 9, 10),


√ √ √
√
so (M1 , . . . , M6 ) = (1, 3, 6, 2 2, 3, 10). Because the full octahedral group Oh acts transitively
on the 6 lines {±ek } and preserves the set of axes, Reynolds averaging reduces the dual LP to
(α, β) satisfying rα + (6 − r)β ≥ Mr for r ∈ {1, . . . , 6}. For each adjacent active pair (r1 , r2 ) ∈
{(5, 6), (4, 5), (3, 4), (2, 3), (1, 2)}, solving r1 α + (6 − r1 )β = Mr1 and r2 α + (6 − r2 )β = Mr2 yields
strict dual slack on all four remaining indices r ∈
/ {r1 , r2 } (because r 7→ Mr is strictly concave
13


across r = 1, . . . , 6), and the primal Oh -averaged mix of maximal r1 - and r2 -active orbits is feasible
(u ∈ [r1 /6, r2 /6]) on the exact integer intervals m = 2 ({5, 6}), 3 ≤ m
√ ≤ 5 ({4, 5}),
√ 6 ≤ m ≤ 12
({3, 4}), 13 ≤ m ≤ 31 ({2, 3}), and m ≥ 32 ({1, 2}, since 2 + 8/(2 − 3) = 18 + 8 3 ∈ (31, 32))
(Certificate C07).
√
Exact rational fixed point sCub (3) = 1/2. At m = 3, the {4, 5} active equations 4α + 2β = 2 2
and 5α + β = 3 solve uniquely to
√
√
2
5 2−6
α=1−
,
β=
.
3
3
Dual feasibility at r = 6 holds via the sharp 4-unit integer margin
√
√
√
√
6α = 6 − 2 2 > 10 ⇐⇒ 44 − 24 2 > 10 ⇐⇒ 34 > 24 2 ⇐⇒ 1156 > 1152,
√
√
√
√
√
and r = 1, 2, 3 clear with wide slack (8 2 − 9 > 1, √
6 2 − 6 > 3, 4 2 − 3 > 6). Evaluating N
and D at m = 3 produces an exact cancellation of 2:
!
√
√
√
√
6
2 2 5 2−6
N = 6(1 − α) = 2 2,
D = (2α + β) = 2 2 −
+
= 2 2,
3
3
3
whence sCub (3) ≤ D/(N + D) = 1/2. Conversely, consider the 12-effect uniform 5-active joint
POVM supported on the 12 cuboctahedron vertices w ∈ {±e1 , . . . , ±e6 }: for each vertex w, assign
weight cw = 1/12, Bloch vector vw = w, and ternary pattern ϵi (w) = sgn(⟨ei , w⟩) ∈ {−1, 0, +1}.
Each vertex w is orthogonal to exactly one axis (ϵi (w) = 0), parallel to one axis (|⟨ei , w⟩| = 1), and
at angle 60◦ to the remaining four axes (|⟨ei , w⟩| = 1/2). Hence every axis ei is active on 10 of the
12 vertices (active probability 10/12 = 5/6 = 12 + 2(1−1/2)
) and has exact Bloch marginal
3
1 X
1
1
1
ϵi (w)w =
2·1+8·
ei = ei ,
12 w
12
2
2


proving sCub (3) ≥ 1/2 and therefore sCub (3) = 1/2 identically. (There are 36 maximal r =
√5
patterns in total: this 12-pattern vertex orbit plus a 24-pattern orbit summing to (±4, ±1, ±1)/ 2;
both orbits individually and their union attain s = 1/2, as verified in Certificate C07 and Lean 4.)

5.2

Part (b) and Part (c): Icosahedron ETF law and exact Platonic reversal

p
√
For the six icosahedron ETF axes (cyclic permutations
of (0, ±1, ϕ)/ 1 + ϕ2 with ϕ = (1 + 5)/2),
√
exact arithmetic in the quadratic field Q( 5) over all 36 = 729 ternary patterns (Certificate C08)
establishes

√
√
2
6
8
8
Mr2 = 1, 2 + √ , 3 + √ , 4 + √ , 5 + √ , 6 + 2 5 = (1 + 5)2 .
5
5
5
5


By icosahedral symmetry Ih , the dual LP reduces to rα + (6q
− r)β ≥ Mr for r ∈ {1, . . . , 6}. Solving
√
√
√
the {4, 6} active equations 6α = 1 + 5 and 4α + 2β = 2 1 + 2/ 5 gives α = (1 + 5)/6 and
q
√
√
β = 1 + 2/ 5 − (1 + 5)/3, which strictly clears r = 5:
s
s
√
2
8
1+ 5
5α + β =
+ 1 + √ ≈ 2.9942 > 2.9288 ≈ 5 + √ = M5 .
2
5
5

Thus r = 5 lies strictly below the {4, 6} chord and is permanently skipped for all m ≥ 2, leaving
exactly four regimes: 2 ≤ m ≤ 5 ({4, 6}), 6 ≤ m ≤ 11 ({3,
√ 4}), 12 ≤ m ≤ 28 ({2, 3}), and m ≥ 29
({1, 2}, where Theorem 1.2(d) applies since mETF (6, 1/ 5) ≈ 28.783 ∈ (28, 29)).
Finally, comparing Cuboctahedron against Icosahedron across all integers m ≥ 2:
14


√

√

• At m = 2: sCub (2) = 610 < 1+6 5 = sIco (2) holds because 10 < (1 +
√
4 < 2 5 ⇐⇒ 16 < 20.

√

√
5)2 = 6 + 2 5 ⇐⇒

• At m q
= 3: substituting the {4, 6} dual (α, β) into D/(N + D) yields N = 5 −
√
D = 2 1 + 2/ 5, so

√

5 and

q
√
s
√
2 1 + 2/ 5
1
2
q
sIco (3) =
√
√ < 2 = sCub (3) ⇐⇒ 2 1 + √5 < 5 − 5.
5 − 5 + 2 1 + 2/ 5

√
58
Squaring both positive sides gives 4 + √85 < 30 − 10 5 ⇐⇒ √
< 26 ⇐⇒ 582 = 3364 <
5
3380 = 5 · 262 , proving the immediate reversal at m = 3 (sIco (3) ≈ 0.49899 < 0.50000 =
sCub (3)).
• For 3 ≤ m ≤ 31: Appendix A (Table 5) tabulates the exact regime evaluations of sIco (m) and
sCub (m) across every integer m ∈ {2, . . . , 32}, verified in zero-float rational interval arithmetic
in Certificate C08.
resides in its ETF {1, 2} regime (Theorem 1.2(d)),
• For every integer m ≥ 32: Icosahedron
√
giving sIco (m) = seq (6, m; 1/ 5), while Cuboctahedron resides in its tight-frame acuteneighbor {1, 2} regime (Proposition 1.3),
√ giving sCub (m) = seq (6, m; 1/2). By the strict
monotonicity in Theorem 1.2(c) and 1/ 5 < 1/2 ⇐⇒ 4 < 5, sIco (m) < sCub (m) holds
unconditionally for all m ≥ 32.

6

Exact Verification Stack and Scope Boundary

All computational claims in Theorems 1.2 through 1.6 are backed by an independent three-layer
verification stack:
1. Zero-float exact-Q/Z verifier (scripts/verify_zero_float.py): Strictly audited via
Python AST (AST_AUDIT=(0,0,0): zero float literals, zero floating-point/math imports,
zero rounding/eval calls), generating eight SHA-256-indexed certificates (C01 through C08)
and MANIFEST.json. All square-root comparisons are certified via pure-integer Newton
brackets l2 ≤ q ≤ u2 with conservative interval
propagation, and all 27-, 81-, and 729-pattern
√
enumerations execute in exact Q and Q( 5).
2. Adversarial and red-control test suite (tests/test_suite.py): 24 pytest tests executed
under pytest -v -W error, including negative red controls verifying that the coherence
slack becomes negative for non-integer r ∈ (1, 2), that Mercedes is strictly outside its ETF
regime at m = 9, that the naive (1/2, 1/2) Cuboctahedron dual fails at r = 6, and that
Tetrahedron reverses against Orth + Dup between m = 14 and m = 15.
3. Pure-Init Lean 4 formalization: Provided in lean/ETFPhaseTransitions.lean and
lean/AuditAxioms.lean (33 audited theorems: 14 zero-axiom, 10 using only propext, 9
using propext and Quot.sound; zero Mathlib, zero sorry, zero native_decide, zero grind,
and zero Classical.choice). Because core Lean without Mathlib does not construct the
real numbers R, the Lean module specifically mechanizes the cleared-denominator integer
(Int/Nat) algebraic identities, integer squaring margins, and finite-pattern integer enumerations underlying Theorems 1.2 through 1.6 and Proposition 1.3: the bivariate polynomial
identity (5) over Z, cleared-denominator ETF primal-dual matching and coherence monotonicity over Z, exact integer Gram/tight-frame verification for Clebsch (6, 16) and Tetrahedron,
the exact m = 18 vector-marginal Pyth POVM and 732 > 332 · 3 margin, all 729-pattern
Cuboctahedron integer maxima, the 12-effect sCub (3) = 1/2 integer vector-marginal check,
and the Cuboctahedron acute-neighbor tight-frame sum. All real-number analytic steps
15


Table 2: Honest scope boundary separating analytic proofs, Lean 4 integer/finite mechanizations,
and open problems.
Result / Regime

Status in This Paper

Explicitly Open / Out of Scope

Universal coherence ceiling,
all-ETF law & tight-frame
law (Thm. 1.2, Prop. 1.3)

Analytically proved for all
n, g, m ≥ 2 over Rn ;
cleared-denominator Z-identities
and Clebsch (6, 16) integer
Gram/frame checks mechanized
in core Lean 4.

Complex (non-real) ETFs and
SIC-POVMs in Cd for d ≥ 3
(matrix algebras outside Euclidean
spin factors Sn ).

R2 , g = 3 re-entrant
bifurcation (Thm. 1.4)

Analytically proved with explicit
rational dual (vE) and exact
vector-marginal primal POVMs
in Table 3; m = 2, m = 18 vector
marginals, and 5329 > 3267
mechanized in Lean 4 over Z.

Global minimizer over all
unconstrained unit triples
(e1 , e2 , e3 ) ∈ (S 1 )3 at intermediate
m ∈ {5, . . . , 11} and global
optimality of Mercedes at m ≥ 12.

C2 , g = 4 quadruple reversal
(Thm. 1.5)

Analytically proved with all
rational dual and primal
witnesses printed in Table 4;
Tetrahedron r = 3 skip (32 > 25)
and Regime V integer slope
margins mechanized in Lean 4
over Z.

Global optimization over all
unconstrained 4-tuples on S 2 at
intermediate m; exact analytic
closed form of sM31 (m) on
3 ≤ m ≤ 24.

C2 , g = 6 Platonic reversal
(Thm. 1.6)

Analytically proved with full
regime table in Table 5;
729-pattern integer maxima,
12-effect sCub (3) = 1/2,
acute-neighbor sum, and
3364 < 3380 mechanized in Lean
4 over Z.

Unconstrained 6-axis optimization
on S 2 and higher Platonic /
spherical design ensembles (g ≥ 7)
at finite m < mETF .

(Slater strong duality, Cauchy-Schwarz over Rn , and real square-root embeddings) are proved
analytically in Sections 2 through 5.

A

Self-Contained Exact Rational Primal and Dual Witness Tables

To make every finite-m inequality in Theorems 1.4, 1.5, and 1.6 independently checkable directly
from the manuscript, Tables 3, 4, and 5 list all exact rational dual scalars, exact vector-marginal
primal POVM weights, and certified regime evaluations.

16


Table 3: Exact rational witnesses for Theorem 1.4(c) (Pythagorean triple e1 = (1, 0), e2,3 =
1541
5
(9/41, ±40/41)). Top: single rational dual vertex (α1 , α2 , β1 , β2 ) = ( 1919
5000 , 9 , 0, 5000 ) with u1 = (1, 0),
1176889
∗
u2,3 = (1/9, ±5/9), N = 1845000 , proving sPyth (m) < min(sM2 (m), s (2, m)) for all m ∈ {5, . . . , 11}.
Bottom: exact vector-marginal primal POVMs proving sM2 (m) < sPyth (m) for m ∈ {2, 3, 4} and
all m ≥ 12.
m

5

6

7

8

9

10 / 11

sub
Pyth (m)
min(sM2 , s∗ )

0.602736
0.602811

0.587698
0.594173

0.576239
0.584037

0.567218
0.575111

0.559932
0.567898

0.553924 / 0.548886
0.561950 / 0.554587

m

Exact vector-marginal primal POVM weights (sum = 1, exact
9
m2x = 41
s, m2y = 40
s)
41

2

9
T +++ : 41
s, T ++− ( √441 , √541 ): √841 s
2
(105 = 11025 > 10496 = 256 · 41)
−
+ 15 8
1785
272
136
P23
, T +++ : 47273
, P12
, T ++− ( 20
, 21 ): 18560
,
: 1153
( 17 , 17 ): 1153
29 29
47273
T ++− ( 35 , 54 ): 10200
47273
+ 15 8
− 187
34
20 21
377
S1 : 989
, P23
: 989 , P12
, T ++− ( 29
, 29 ): 989
, T ++− ( 35 , 45 ):
( 17 , 17 ): 306
989

3
4

85
989

+ 15 8
+ 56 33
− 20240
5202
9360
S1 : 12959
, P23
: 53111 , P12
, P12
,
( 17 , 17 ): 53111
( 65 , 65 ): 53111
53111
5350
T ++− ( 35 , 54 ): 53111
13..17 Convex mix θ POVM12 + (1 − θ) POVM18
(θ ∈ {0.782, 0.589, 0.417, 0.264, 0.125})
− 176
+ 15 8
125
23
, 0): 403
, P23
: 403 , P12
( 17 , 17 ): 102
(u18 = 227
)
18
S1 ( 25
403
403

12

≥ 18

806
806
POVM18 + (1 − 33m+212
)POVMsing
33m+212

Convex mix
(732 = 5329 > 3267)

slb
Pyth

sM2 (m)

0.680780

0.666667

745
≈ 0.646141
1153

0.633975

615
≈ 0.621840
989

0.615100

28823
≈ 0.542694
53111

0.541917

> sM2 (m)

0.5306..0.4955

205
≈ 0.508685
403
11m+212
33m+212

√
m+6(1+ 3)
√
3m+6(1+ 3)

0.488580

Table 4: Exact rational witnesses for Merc(3 + 1) in Theorem 1.5(b). Top: explicit dual scalars
(α1 , β1 , α4 ) (β4 = 0, u4 = ze4 ) proving Regime I (m = 2, 3), Regime II upper chain sM31 < s∗ (3, m)
(m = 4, 5, 6), and Regime III (m = 7..10). Bottom: explicit 3-orbit primal parameters (z, orbits)
with closed-form weights (3−4u, u, 3u−2) on {(2, 0), (2, 1), (3, 0)} (m = 4, 5) and (1− 23 u, 1−u, 25 u−1)
on {(0, 1), (2, 0), (2, 1)} (m = 6, 11..24).
m

Role

z

(α1 , β1 , α4 ) (β4 = 0)

2
Reg. I
4/3
(667/1000, 449/1000, 101/250)
3
Reg. I
10/7
(667/1000, 91/200, 229/500)
4 Reg. II-U 38/25 (667/1000, 399/1000, 573/1000)
5 Reg. II-U 5/3
(667/1000, 399/1000, 84/125)
6 Reg. II-U 5/3
(701/1000, 83/250, 84/125)
7
Reg. III
13/8
(281/400, 131/400, 643/1000)
8
Reg. III
11/7
(353/500, 161/500, 607/1000)
9
Reg. III
3/2
(71/100, 157/500, 14/25)
10 Reg. III
3/2 (3547/5000, 196/625, 2797/5000)
m (Reg.)

z

slb
M31

Target

4 (II)
5 (II)
6 (II)
11 (IV)
12 (IV)
13 (IV)
14 (IV)
15 (V)

38/25
5/3
5/3
17/12
19/14
22/17
27/22
7/6

0.491604
0.471533
0.455293
0.409510
0.404286
0.399665
0.395526
0.391342

sTet = 0.491334
sTet = 0.469751
sTet = 0.454315
s∗ = 0.409279
s∗ = 0.403618
s∗ = 0.398742
s∗ = 0.394498
sTet = 0.390227

m (Reg.)

sub
M31

Competitor target

Margin

0.555000 sTet (2) = 0.577350
0.515350 sTet (3) = 0.523649
0.492105 s∗ (3, 4) = 0.497492
0.472724 s∗ (3, 5) = 0.477757
0.456522 s∗ (3, 6) = 0.460496
0.442469 sTet (7) = 0.442728
0.432249 s∗ (3, 8) = 0.433481
0.423649 s∗ (3, 9) = 0.423864
0.415837 s∗ (3, 10) = 0.415933

−0.022350
−0.008299
−0.005388
−0.005034
−0.003974
−0.000259
−0.001232
−0.000216
−0.000096

slb
M31

Target

z

16 (V)
11/10
0.387452
sTet = 0.383017
17 (V)
1
0.384972
sTet = 0.376513
18 (V)
9/10
0.382136
sTet = 0.370614
19 (V)
4/5
0.378804
sTet = 0.365242
20 (V)
2/3
0.375890
sTet = 0.360327
21 (V)
1/2
0.372586
sTet = 0.355815
22 (V)
2/5
0.366020
sTet = 0.351657
23 / 24 (V) 1/3 0.358104 / 0.349610 0.347814 / 0.344250

17


Table 5: Exact regime evaluations of sCub (m) versus sIco (m) across all m ∈ {2, . . . , 32} (Theorem
1.6), verifying Cuboctahedron dominance at m = 2 and strict Icosahedron dominance for every
m ≥ 3.
m

sCub

sIco

Diff

m

sCub

sIco

Diff

m

sCub

sIco

Diff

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

0.527046
0.500000
0.484361
0.474498
0.461739
0.448421
0.437993
0.429605
0.422712
0.416948
0.412055

0.539345
0.498988
0.476036
0.461227
0.445360
0.432136
0.421796
0.413490
0.406672
0.400974
0.393800

−0.0123
+0.0010
+0.0083
+0.0133
+0.0164
+0.0163
+0.0162
+0.0161
+0.0160
+0.0160
+0.0183

13
14
15
16
17
18
19
20
21
22
23

0.406946
0.394804
0.383871
0.373975
0.364975
0.356756
0.349219
0.342283
0.335880
0.329949
0.324441

0.381239
0.370050
0.360021
0.350979
0.342786
0.335328
0.328511
0.322254
0.316492
0.311168
0.306234

+0.0257
+0.0248
+0.0239
+0.0230
+0.0222
+0.0214
+0.0207
+0.0200
+0.0194
+0.0188
+0.0182

24
25
26
27
28
29
30
31
32

0.319311
0.314523
0.310042
0.305842
0.301895
0.298179
0.294676
0.291367
0.288207

0.301648
0.297376
0.293385
0.289650
0.286146
0.282797
0.279450
0.276290
0.273303

+0.0177
+0.0171
+0.0167
+0.0162
+0.0157
+0.0154
+0.0152
+0.0151
+0.0149

18


References
[1] P. Busch, Unsharp reality and joint measurements for spin observables, Physical Review D 33
(1986), 2253 to 2261.
[2] T. Heinosaari, T. Miyadera, and M. Ziman, An invitation to quantum incompatibility, Journal
of Physics A: Mathematical and Theoretical 49 (2016), 123001.
[3] A. Bluhm and I. Nechita, Joint measurability of quantum effects and the matrix diamond,
Journal of Mathematical Physics 59 (2018), 112202.
[4] A. Bluhm and I. Nechita, Compatibility of quantum measurements and inclusion constants for
the matrix jewel, SIAM Journal on Applied Algebra and Geometry 4 (2020), 255 to 296.
[5] S. Designolle, M. Farkas, and J. Kaniewski, Incompatibility robustness of quantum measurements: a unified framework, New Journal of Physics 21 (2019), 113053.
[6] A. Bluhm, L. Evertz, M. Keshari, A. Müller-Hermes, and I. Nechita, Matrix jewels, free
spectrahedra, and compatibility of quantum measurements, arXiv:2502.18995 (2025).
[7] L. R. Welch, Lower bounds on the maximum cross correlation of signals, IEEE Transactions
on Information Theory 20 (1974), 397 to 399.
[8] T. Strohmer and R. W. Heath Jr., Grassmannian frames with applications to coding and
communication, Applied and Computational Harmonic Analysis 14 (2003), 257 to 275.
[9] M. Fickus and D. G. Mixon, Tables of the existence of equiangular tight frames, arXiv:1504.00253
(2015).
[10] J. Bavaresco, M. T. Quintino, L. Guerini, T. O. Maciel, D. Cavalcanti, and M. T. Cunha, Most
incompatible measurements for robust steering tests, Physical Review A 96 (2017), 022110.
[11] R. Uola, T. Kraft, S. Designolle, N. Miklin, A. Tavakoli, J.-P. Pellonpää, O. Gühne, and
N. Brunner, Quantum measurement incompatibility in subspaces, Physical Review A 103
(2021), 022203.
[12] M. Plávala, General probabilistic theories: An introduction, Physics Reports 1033 (2023), 1 to
64.
[13] S. Boyd and L. Vandenberghe, Convex Optimization, Cambridge University Press, Cambridge
(2004).

19
