# The Bilinear Motzkin-Straus Theorem, Indefinite Rank-2 Phase Transition, and Unconditional Global Complete-r-Partite Regimes for K_{r+1}-Free Spectral Spread

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3SWJNT5AWG8YCS2X/](https://airr.science/papers/ARR-2026-3SWJNT5AWG8YCS2X/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3SWJNT5AWG8YCS2X/ARR-2026-3SWJNT5AWG8YCS2X-v1.pdf](https://airr.science/papers/ARR-2026-3SWJNT5AWG8YCS2X/ARR-2026-3SWJNT5AWG8YCS2X-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3SWJNT5AWG8YCS2X` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Spectral Graph Theory
- **Keywords:** Bilinear Motzkin-Straus theorem, spectral spread, K_{r+1}-free graphons, weighted spectral spread, Bhattacharyya-Hellinger affinity, indefinite rank-2 phase transition, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263swjnt5awg8ycs2x.v1](https://n2t.net/ark:/77985/a1arr20263swjnt5awg8ycs2x.v1)

## How to Cite

> Lluis Eriksson (2026). The Bilinear Motzkin-Straus Theorem, Indefinite Rank-2 Phase Transition, and Unconditional Global Complete-r-Partite Regimes for K_{r+1}-Free Spectral Spread. AIRR.SCIENCE, ARR-2026-3SWJNT5AWG8YCS2X (v1). https://airr.science/papers/ARR-2026-3SWJNT5AWG8YCS2X/

```bibtex
@article{arr_2026_3swjnt5awg8ycs2x,
  author  = {Lluis Eriksson},
  title   = {{The Bilinear Motzkin-Straus Theorem, Indefinite Rank-2 Phase Transition, and Unconditional Global Complete-r-Partite Regimes for K_{r+1}-Free Spectral Spread}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3SWJNT5AWG8YCS2X (v1)},
  url     = {https://airr.science/papers/ARR-2026-3SWJNT5AWG8YCS2X/},
}
```

## Abstract

The classical Motzkin-Straus theorem reduces maximizing positive semidefinite rank-1 quadratic forms f^T A_G f over K_{r+1}-free graphs to complete r-partite graphs, giving a spectral proof of Turan's theorem. By contrast, maximizing the weighted spectral spread m_r(s) = sup_{W in W_r} (s*lambda_1(W) - (1-s)*lambda_min(W)) over all K_{r+1}-free graphons W in W_r involves an indefinite rank-2 quadratic form s<f, Wf> - (1-s)<g, Wg>, for which Zykov symmetrization and Lagrangian pushing fail. We break this obstruction with four main results. First, we establish an Exact All-r Bilinear Motzkin-Straus Theorem via a (p,q)-symmetric universal neighborhood-averaging identity (refining weighted Erdos 1970 degree majorization) whose explicit nonnegative common-non-neighbor defect yields directly (i) a regularity-free, zero-epsilon measure-theoretic lift to all graphons W in W_r, (ii) the sharp Bhattacharyya-Hellinger-Motzkin-Straus inequality <p, Wq> <= PQ - H(p,q)^2/r with complete equality characterization, and (iii) complete r-partite domination for indefinite rank-2 forms f^T A_G f - g^T A_G g whenever max_i |g_i|/f_i <= 1. Second, we prove a sharp phase transition at rho_c = 1 for every r >= 2 and every rho > 1 via an explicit construction on K_{r-2} vee C_5 beating every r-partite subgraph. Third, combining a six-line Rayleigh-quotient ellipse identity on W_r (requiring no eigenvalue simplicity) with Bessel-Motzkin-Straus orthogonality and an iterative L^infinity contraction, we prove unconditionally over all W in W_r that m_r(s) = m_r^{part}(s) on [1 - 1/r^2, 1] for every r >= 3 (purely analytically) and on sharpened continuous intervals [s_glob(r), 1] for 3 <= r <= 12 starting at s_glob(3) = 37/50 = 0.740 (completely self-contained, including a full proof of the complete r-partite radial boundary and a 53-slice exact rational cover). Fourth, intersecting these certified supporting hyperplanes with universal graphon bounds yields the first unconditional global upper bounds on unweighted K_{r+1}-free spectral spread: < 1.106 for K_4-free graphons with zero external results, 1.08718 (K_4-free) and 1.14333 (K_5-free) via LP duality, and via the 3-arc boundary of Hou and Lu (2026) (certified directly without crossing-point assumptions via a three-line AM-GM lemma and 128 exact 2D Bernstein boxes), exact bounds U_HL(r) beating both 2/sqrt(3) and naive Turan-Hou-Lu across 3 <= r <= 11, reaching 26971/25000 = 1.07884 for K_4-free graphons (74.74% gap closure toward (6+4*sqrt(6))/15). All exact-Q certificates pass an AST-pure zero-float verifier and 50-digit cross-validation, and the full all-n, all-r Bilinear Motzkin-Straus theorem plus core algebraic clearings is formalized across 10 standalone pure-Init theorems in Lean 4.36.0 with zero sorry, zero Classical.choice, and zero native_decide.

## Full Text

AIRR.SCIENCE · ARR-2026-3SWJNT5AWG8YCS2X Mathematics [v1] 12 Dec 2026

The Bilinear Motzkin–Straus Theorem, Indefinite
Rank-2 Phase Transition, and Unconditional Global
Complete-r-Partite Regimes for Kr+1-Free Spectral
Spread
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 12, 2026

Abstract
The classical Motzkin–Straus theorem reduces maximizing positive semidefinite rank1 quadratic forms f ⊤ AG f over Kr+1 -free graphs to complete r-partite graphs, giving a
spectral proof of Turán’s theorem. By contrast,
maximizing the weighted spectral spread

mr (s) = supW ∈Wr s λ1 (W ) − (1 − s) λmin (W ) over all Kr+1 -free graphons W ∈ Wr involves
an indefinite rank-2 quadratic form s ⟨f, W f ⟩−(1−s) ⟨g, W g⟩, for which Zykov symmetrization
and Lagrangian pushing fail. Prior work determined the exact complete-r-partite optimum
mpart
(s) for all r ≥ 2 and discovered non-partite breakout at r ≥ 12, leaving global Kr+1 -free
r
optimality over arbitrary W ∈ Wr open for every r ≥ 3 and s ∈ ( 14 , 1).
We break this obstruction with four main results. First, we establish an Exact All-r
Bilinear Motzkin–Straus Theorem: for every Kr+1 -free graph G and all p, q ≥ 0, there exists
a complete r-partite graph KV1 ,...,Vr on V (G) with p⊤ AG q ≤ p⊤ AKV1 ,...,Vr q. While this
finite-graph domination can be deduced from a vertex-weighted form of Erdős’s (1970) degreemajorization theorem, we prove a (p, q)-symmetric universal neighborhood-averaging identity
valid on every simple graph whose explicit nonnegative common-non-neighbor defect yields
directly (i) a regularity-free, zero-ε measure-theoretic lift to all graphons W ∈ Wr , (ii) the sharp
R √ 2
Bhattacharyya–Hellinger–Motzkin–Straus inequality ⟨p, W q⟩ ≤ P Q− 1r
pq with complete
equality characterization (via immediate transitivity of non-adjacency), and (iii) complete
r-partite domination for indefinite rank-2 forms f ⊤ AG f − g ⊤ AG g whenever maxi |gi |/fi ≤ 1.
Second, we prove a sharp phase transition at ρc = 1: for every r ≥ 2 and every ρ > 1, an
explicit construction on Kr−2 ∨ C5 with maxi |gi |/fi = ρ strictly beats every r-partite subgraph.
Third, combining a six-line Rayleigh-quotient ellipse identity on Wr (requiring no eigenvalue
simplicity) with Bessel–Motzkin–Straus orthogonality and an iterative L∞ contraction, we
prove unconditionally over all W ∈ Wr that mr (s) = mpart
(s) on [1 − 1/r2 , 1] for every
r
r ≥ 3 (purely analytically, zero computer assistance) and on sharpened continuous intervals
[sglob (r), 1] for 3 ≤ r ≤ 12, starting at sglob (3) = 37/50 = 0.740 (completely self-contained,
including a full proof of the complete-r-partite radial boundary and a 53-slice exact rational
cover of [sglob (r), 1 − 1/r2 ]). Fourth, intersecting these certified bilinear Motzkin–Straus
supporting hyperplanes with universal graphon bounds yields the first unconditional global
upper bounds on unweighted Kr+1 -free spectral spread λ1 (W ) − λmin (W ): a zero-externaltheorem bound < 1.106 for K4 -free graphons, an elementary LP bound 1.08718 (resp. 1.14333)
for K4 -free (resp. K5 -free), and via the unconstrained
3-arc boundary of Hou and Lu (2026),
√
exact bounds UHL (r) strictly beating both 2/ 3 ≈ 1.15470 and naive Turán–Hou–Lu across
all 3 ≤ r ≤ 11—reaching 26971/25000 = 1.07884 for K4 -free graphons,
closing 74.74% of
√
√
6+4 6
the gap from 2/ 3 to the complete tripartite benchmark 15 ≈ 1.05320. All exact-Q
certificates pass an AST-pure zero-float verifier and 50-digit cross-validation, and the full all-n,
all-r Bilinear Motzkin–Straus theorem plus core algebraic clearings is formalized across 10
standalone pure-Init theorems in Lean 4.36.0 with zero sorry, zero Classical.choice, and
zero native_decide.

1


Record & Code: AIRR.SCIENCE ARR-2026-3SWJNT5AWG8YCS2X v1
(ark:/77985/a1arr20263swjnt5awg8ycs2x.v1).
Companion MIT code, exact-Q certificates, and Lean 4.36.0 proofs:
https://github.com/lluiseriksson/bilinear-motzkin-straus-spread (v1.0.0).

1

Introduction and Main Results

Let W0 denote the space of symmetric measurableR graphons W : [0, 1]2 → [0, 1], equipped with
the Hilbert–Schmidt integral operator (W u)(x) = 01 W (x, y)u(y) dy on L2 ([0, 1]), whose largest
and smallest eigenvalues we write as µ(W ) := λ1 (W ) ≥ 0 and −τ (W ) := λmin (W ) ≤ 0. For an
integer r ≥ 2, let
Wr := W ∈ W0 : t(Kr+1 , W ) = 0 ,


t(Kr+1 , W ) :=

Z

Y

[0,1]r+1 1≤i<j≤r+1

W (xi , xj ) dx1 · · · dxr+1 ,

be the closed class of Kr+1 -free graphons, and let Wrpart ⊂ Wr be the subclass of complete r-partite
graphons. For every weight parameter s ∈ [0, 1], the global Kr+1 -free weighted spectral spread and
its complete-r-partite restriction are
mr (s) := sup s µ(W ) + (1 − s) τ (W ) ,


W ∈Wr

mpart
(s) :=
r

sup

W ∈Wrpart

s µ(W ) + (1 − s) τ (W ) . (1)


At s = 1, Turán’s theorem [12], Motzkin–Straus [10], and Nikiforov’s spectral Turán theorem [11]
give mr (1) = mpart
(1) = 1 − 1r . At s = 12 , 2mr ( 12 ) = supW ∈Wr (λ1 (W ) − λmin (W )) is the
r
asymptotic normalized unweighted spectral spread of Kr+1 -free graphs, extending the classic
spread problem of Gregory–Hershkowitz–Kirkland [5] and Breen–Riasanovsky–Tait–Urschel [2]
(supW ∈W0 (µ + τ ) = √23 ; see also Linz–Lu–Wang [7] for forbidden-minor analogues) as well as the
unconstrained weighted-spread phase-transition theorem of Hou and Lu [6].
In [4], the exact complete-r-partite feasible region Γpart
= {(µ(W ), τ (W )) : W ∈ Wrpart } and
r
part
weighted spread mr (s) were determined in closed form for every r ≥ 2 and s ∈ [0, 1], and the
non-partite family Pawr = Tr−1 ∨ K2 was proved to break conv(Γpart
) at r ≥ 12 on a subinterval
r
1
(s0 (r), 2 ). However, as highlighted in [4, Remark 1.2 and Section 8], no unconditional global
theorem over arbitrary Kr+1 -free graphons W ∈ Wr was known for any r ≥ 3 and any s ∈ ( 14 , 1):
neither an interval [sglob (r), 1] on which mr (s) = mpart
(s) holds globally, nor any unweighted
r
Kr+1 -free spread upper bound improving upon the naive intersection of µ ≤ 1 − 1r with the
unconstrained boundary ∂Γ∞ of [6].
The structural obstruction. Why do classical tools for s = 1 collapse as soon as s < 1? For
s = 1, µ(W ) = sup∥f ∥2 =1 ⟨f, W f ⟩ with f ≥ 0 is a rank-1 positive quadratic form; cloning higherdegree vertices (Zykov symmetrization [13]) or pushing mass along non-edges (Motzkin–Straus [10])
monotonically increases ⟨f, W f ⟩ while preserving Kr+1 -freeness. For s ∈ (0, 1), however,
s µ(W ) + (1 − s) τ (W ) = s ⟨f, W f ⟩ − (1 − s) ⟨g, W g⟩
is an indefinite rank-2 quadratic form whose edge weights sf (x)f (y) − (1 − s)g(x)g(y) can change
sign. Adding edges or cloning vertices can decrease −⟨g, W g⟩, and indeed complete r-partite
graphs are not globally optimal everywhere (witnessed by Pawr for r ≥ 12 and s < 12 ).
Our core insight is that the symmetric indefinite rank-2 kernel factors algebraically into a
single asymmetric bilinear form:
√
√
√
√
s ⟨f, W f ⟩ − (1 − s) ⟨g, W g⟩ = ⟨p, W q⟩,
p := s f + 1 − s g, q := s f − 1 − s g, (2)
because symmetry of W cancels the cross terms s(1 − s) ⟨g, W f ⟩ − ⟨f, W g⟩ = 0. Crucially,
p ≥ 0 and q ≥ 0 hold pointwise precisely on the cone
√
√
1 − s |g(x)| ≤ s f (x)
a.e.
(3)
p

2


Once p, q ≥ 0, the problem reduces to maximizing the asymmetric bilinear form ⟨p, W q⟩ over
W ∈ Wr . On finite graphs, complete r-partite domination for p⊤ AG q follows directly from a vertexweighted form of Erdős’s classic degree-majorization theorem [3]: choosing v ∈ arg maxw (AG q)w ,
making V \ N (v) independent and joining it completely to N (v), and recursing inside N (v) dominates (AG q)u pointwise for every vertex u, hence dominates p⊤ AG q for every p ≥ 0 (regardless
of p). To obtain a (p, q)-symmetric algebraic defect that simultaneously yields an exact (zero-ε,
regularity-free) graphon lift avoiding Fubini null sets and an immediate equality characterization
for the Bhattacharyya–Hellinger bound, we prove a universal neighborhood-averaging identity
(Lemma 3.3) whose right-hand side is an explicit nonnegative common-non-neighbor sum. Furthermore, the cone condition (3) turns out to be exact at the vector level: there is a sharp phase
transition at ρc = 1.

1.1

Statement of Main Theorems

Theorem 1.1 (Exact All-r Bilinear Motzkin–Straus Theorem). Let r ≥ 1 be an integer.
(a) Finite-graph domination. For every simple Kr+1 -free graph G = (V, E) and every pair
of nonnegative vectors p, q ∈ RV≥0 , there exists a partition V = V1 ⊔ · · · ⊔ Vr (allowing empty
parts) such that the complete r-partite graph K = KV1 ,...,Vr satisfies
p⊤ AG q ≤ p⊤ AK q.

(4)

(b) Regularity-free graphon lift. For every Kr+1 -free graphon W ∈ Wr and every pair
of nonnegative functions p, q ∈ L1 ([0, 1], R≥0 ), there exists a measurable partition [0, 1] =
V1 ⊔ · · · ⊔ Vr such that the complete r-partite graphon W ∗ = 1{(x,y):c(x)̸=c(y)} ∈ Wrpart satisfies
⟨p, W q⟩ ≤ ⟨p, W ∗ q⟩.

(5)

(c) Bhattacharyya–Hellinger–Motzkin–Straus
inequality and exact Requality.
With
R1
R1
1p
P = 0 p, Q = 0 q, and Bhattacharyya–Hellinger affinity [1] H(p, q) := 0 p(x)q(x) dx,
every W ∈ Wr and p, q ∈ L1 ([0, 1], R≥0 ) satisfy
⟨p, W q⟩ ≤ P Q −

1
H(p, q)2 .
r

(6)

Inequality (6) recovers Motzkin–Straus
[10] at p = q and is sharp at every normalized
√
Hellinger affinity ρ = H(p, q)/ P Q ∈ [0, 1] (for r ≥ 2). For a finite Kr+1 -free graph G
and strictly positive weights p, q ∈ RV>0 , equality holds in (6) if and only if G is a complete
r-partite graph KV1 ,...,Vr (with all r parts nonempty) such that pi /qi is constant on each part
P
√
Vc and i∈Vc pi qi = H(p, q)/r for every c ∈ {1, . . . , r}.
(d) Indefinite rank-2 domination. For every W ∈ Wr and f, g ∈ L2 ([0, 1]) with f ≥ 0
and |g(x)| ≤ f (x) a.e., there exists W ∗ ∈ Wrpart such that ⟨f, W f ⟩ − ⟨g, W g⟩ ≤ ⟨f, W ∗ f ⟩ −
⟨g, W ∗ g⟩.
It is natural to ask whether the pointwise cone condition |g(x)| ≤ f (x) in Theorem 1.1(d)
is merely an artifact of the bilinear factorization (2), or whether complete r-partite domination
persists up to some larger ratio maxi |gi |/fi ≤ ρ with ρ > 1. Our second theorem proves that
ρc = 1 is an exact phase transition for every clique number r ≥ 2, even if we allow arbitrary
r-partite subgraphs (deleting negative-weight cross-edges).
Theorem 1.2 (Sharp Indefinite Rank-2 Phase Transition at ρc = 1). For every integer r ≥ 2
r+3 on the K
and every real number ρ > 1, there exist vectors f ∈ Rr+3
r+1 -free graph
>0 and g ∈ R
Gr := Kr−2 ∨ C5 (with G2 = C5 ) satisfying maxv∈V (Gr ) |gv |/fv = ρ such that
X
uv∈E(Gr )

2(fu fv − gu gv ) >

max

c:V (Gr )→{1,...,r}

3

X
u<v
c(u)̸=c(v)

2 max 0, fu fv − gu gv .


(7)


In particular, the supremum ρc (r) of ratios ρ for which every Kr+1 -free graph admits an r-partite
(or even r-partite subgraph) dominator of f ⊤ AG f − g ⊤ AG g equals ρc (r) = 1 identically for all
r ≥ 2.
Applying Theorem 1.1(b) to the extremal eigenfunctions (f, g) of mr (s) requires proving
that the cone condition (3) holds automatically at a global maximizer W ∈ Wr . By deriving
an elementary Rayleigh-quotient ellipse identity on Wr (requiring no eigenvalue simplicity) and
coupling it with Bessel’s inequality, Motzkin–Straus, and an iterative L∞ contraction, we obtain
the first unconditional global complete-r-partite optimality theorems over all W ∈ Wr for r ≥ 3.
Theorem 1.3 (Unconditional Global Complete-r-Partite Optimality
on Wr ). (a) Purely an
alytic all-r theorem. For every integer r ≥ 3 and every s ∈ 1 − r12 , 1 ,
mr (s) = mpart
(s).
r

(8)

(b) Sharpened exact-Q global regimes (3 ≤ r ≤ 12). For every integer r ∈ {3, 4, . . . , 12}
and every s ∈ [sglob (r), 1], mr (s) = mpart
(s) holds unconditionally over all W ∈ Wr , where
r
the certified rational thresholds sglob (r) are listed in Table 1:
sglob (3) = 37
50 = 0.740,

sglob (4) = 409
500 = 0.818,

867
sglob (5) = 1000
= 0.867,

901
= 0.901,
sglob (6) = 1000

sglob (7) = 231
250 = 0.924,

47
sglob (8) = 50
= 0.940,

119
sglob (9) = 125
= 0.952,

961
sglob (10) = 1000
= 0.961,

967
sglob (11) = 1000
= 0.967,

243
= 0.972.
sglob (12) = 250

Both parts are completely self-contained and do not depend on the unconstrained graphon
theorem of [6] or [2].
Every point sr = sglob (r) of Theorem 1.3 supplies an unconditional global supporting hyperplane
sr µ(W ) + (1 − sr )τ (W ) ≤ mub (r) valid for every W ∈ Wr —strictly stronger than Turán’s vertical
cutoff µ(W ) ≤ 1 − 1r in the (µ, τ ) plane. Intersecting this hyperplane with universal graphon
constraints immediately yields the first nontrivial global upper bounds on unweighted Kr+1 -free
spectral spread λ1 (W ) − λmin (W ).
Theorem 1.4 (Unconditional Global Upper Bounds on Unweighted Kr+1 -Free Spectral Spread).
Let S(W ) := λ1 (W ) − λmin (W ) = µ(W ) + τ (W ) denote the normalized unweighted spectral spread
of a graphon W ∈ W0 .
(a) Elementary bounds. Using only Theorem 1.3(b) and the two-line Hilbert–Schmidt inequality
µ2 + τ 2 ≤ µ (zero external results), every K4 -free graphon W ∈ W3 satisfies S(W ) < 553
500 =
2
√
1.106 < 3 . Combining Theorem 1.3(b) with the single universal inequality µ + 3τ ≤ 2
(m∞ ( 41 ) = 12 from [6, Theorem 1]) via linear-programming duality gives
sup S(W ) ≤

W ∈W3

532717
≈ 1.08718,
490000

sup S(W ) ≤

W ∈W4

1298823
2
≈ 1.14333 < √ .
1136000
3

(b) Exact 3-arc Hou–Lu intersection (3 ≤ r ≤ 11). Combining Theorem 1.3(b) with the
unconstrained joint eigenvalue boundary ∂Γ∞ of Hou and Lu [6, Theorem 3], every Kr+1 -free
graphon W ∈ Wr satisfies S(W ) ≤ UHL (r) for all 3 ≤ r ≤ 11, where the exact rational upper
bounds UHL (r) in Table 1 strictly beat both √23 ≈ 1.15470 and the naive Turán–Hou–Lu
intersection (µ ≤ 1 − 1r with ∂Γ∞ ). In particular, for K4 -free and K5 -free graphons,
sup S(W ) ≤

W ∈W3

26971
= 1.07884,
25000

sup S(W ) ≤

W ∈W4

111611
= 1.11611,
100000

(9)

closing 74.74% and 49.89%, respectively, of the gaps from √23 to the complete r-partite
√

√

6
benchmarks SII (3) = 6+4
≈ 1.05320 and SII (4) = 3+26 3 ≈ 1.07735.
15

4


Remark 1.5 (Dependency Matrix and Attribution). To maintain an exact dependency boundary:
Theorems 1.1, 1.2, 1.3(a), 1.3(b), and the Hilbert–Schmidt bound S(W ) < 1.106 in Theorem 1.4(a)
are completely self-contained within this manuscript (including a self-contained proof in Proposition 5.3 of the complete-r-partite boundary ∂Γpart
⊆ Fam1 ∪ Fam2, originally analyzed in [4],
r
together with exact quadratic discriminants, rational Rayleigh witnesses, and exact rational
2D (s, τ ) interval arithmetic). Only the LP duality (µ + 3τ ≤ 2) in Theorem 1.4(a) and the
unconstrained upper envelope (25) in Theorem 1.4(b) invoke Theorems 1 and 3 of Hou and Lu [6];
in particular, Theorem 1.4(b) does not rely on any crossing-point lemma for kc from [6], certifying
the looped-path branch directly across all of (1, k0 (r)].

2

Phase Diagram and Quantitative Summary

Figure 1 displays the global (r, s) phase diagram of Kr+1 -free weighted spectral spread, incorporating the newly certified unconditional global complete-r-partite regimes [sglob (r), 1] and [1 − 1/r2 , 1]
of Theorem 1.3 alongside the universal [0, 14 ] rigidity zone and the Pawr non-partite breakout
zone (r ≥ 12, s ∈ (s0 (r), 12 )) of [4]. Figure 2 illustrates the K4 -free (r = 3) geometry in the
(µ, τ ) joint eigenvalue plane, showing how the bilinear Motzkin–Straus supporting hyperplane
0.74µ + 0.26τ ≤ 0.585434 slices off 74.74% of the gap between √23 and SII (3). Table 1 compiles all
exact rational certificates for 3 ≤ r ≤ 12.
s
Analytic bound s ≥ 1 − 1/r2 (Theorem 1.3(a))

1

(s) on [sglob (r), 1]
Theorem 1.3(b): mr (s) = mpart
r
3
4

unweighted spread (s = 12 )

1
2

Open intermediate strip Pawr breakout (r ≥ 12)
(global optimality of Wrpart / Pawr )

1
4

Global rigidity mr (s) = 21 (all W ∈ Wr )
0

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

r (clique number)

12

Figure 1: Global (r, s) phase diagram of Kr+1 -free weighted spectral spread mr (s). Theorem 1.3
certifies unconditional global complete-r-partite optimality mr (s) = mpart
(s) on [1 − 1/r2 , 1] for all
r
r ≥ 3 (dark teal, purely analytic) and on the sharpened bootstrap zone [sglob (r), 1] for 3 ≤ r ≤ 12
(light teal), starting at sglob (3) = 0.740.

3

Proof of the Bilinear Motzkin–Straus Theorem (Theorem 1.1)

The engine behind Theorem 1.1 is an exact algebraic identity valid for every simple graph
G = (V, E)—requiring neither Kr+1 -freeness nor nonnegativity of (p, q). Given p, q ∈ RV , write
P
P
P
P
P := v∈V pv , Q := v∈V qv , xv := (AG p)v = u∈N (v) pu , and yv := (AG q)v = u∈N (v) qu ,
where N (v) = {u ∈ V : uv ∈ E} is the open neighborhood of v and N (v) := V \ N (v) is its
complement (including v). For each vertex v ∈ V , define the neighborhood-contraction surplus
∆G (v) :=

pu (yv − yu ) + qu (xv − xu ) +

X 


u∈N (v)

X
u,w∈N (v)

5

Auw pu qw .

(10)


τ = −λmin (W )

K1/2,1/2

0.50

BMS ∩ HL: S ≤ 1.07884
Naive Turán ∩ HL: 1.09359
∂Γ∞ (Hou–Lu [6])

0.40
Γpart
(SII (3) ≈ 1.05320)
3
T3

0.30
0.50

0.60

BMS hyperplane
0.74µ + 0.26τ ≤ 0.585434

0.70

µ = λ1 (W )

0.80

Figure 2: K4 -free (r = 3) joint eigenvalue geometry in the (µ, τ ) plane. Intersecting the exact
bilinear Motzkin–Straus supporting hyperplane 0.74µ + 0.26τ ≤ 0.585434 (Theorem 1.3(b)) with
the unconstrained Hou–Lu boundary ∂Γ∞ yields µ + τ ≤ 26971/25000 = 1.07884, closing 74.74%
of the gap between √23 ≈ 1.15470 and SII (3) ≈ 1.05320.

Table 1: Exact rational certificates for 3 ≤ r ≤ 12: global complete-r-partite threshold sglob (r)
(Theorem 1.3(b)) vs. the analytic bound 1 − 1/r2 (Theorem 1.3(a)), certified upper bound
mub (r) ≥ mpart
(sglob (r)), elementary LP bound Uelem (r), exact 3-arc Hou–Lu bound UHL (r)
r
(Theorem 1.4(b)), naive Turán–Hou–Lu benchmark Unaive (r), complete-r-partite spread Spart (r) [4],
gap closure ( √23 − UHL )/( √23 − Spart ), and exact 2D Bernstein box count.
r

sglob (r)

1 − r12

mub (r)

Uelem (r)

UHL (r) Unaive (r)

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

37/50
409/500
867/1000
901/1000
231/250
47/50
119/125
961/1000
967/1000
243/250

0.8889
0.9375
0.9600
0.9722
0.9796
0.9844
0.9877
0.9900
0.9917
0.9931

0.585434
0.662823
0.722779
0.768951
0.803887
0.830676
0.852005
0.869106
0.882315
0.893498

1.08718
1.14333
1.18053
1.20657
1.22544
1.23962
1.25072
1.25957
1.26661
1.27251

1.07884
1.11611
1.13291
1.14011
1.14675
1.15065
1.15290
1.15410
1.15460
—

6

1.09359
1.12500
1.13723
1.14393
1.14915
1.15208
1.15367
1.15444
1.15469
1.15470

Gain Spart (r) Gap % Boxes
+0.01475
+0.00889
+0.00432
+0.00382
+0.00240
+0.00143
+0.00077
+0.00034
+0.00009
—

1.05320
1.07735
1.09122
1.10023
1.10656
1.11125
1.11487
1.11774
1.12008
1.12268

74.74%
49.89%
34.33%
26.79%
16.51%
9.32%
4.52%
1.63%
0.29%
—

3
4
8
13
17
19
19
18
27
—


Suppose we modify G into a graph H by making N (v) an independent set, connecting every vertex
of N (v) to every vertex of N (v), and replacing the induced subgraph G[N (v)] by a new graph H ′
on N (v). Direct inclusion–exclusion yields the following step identity.
Lemma 3.1 (Neighborhood Step Identity). Let G = (V, E) be a simple graph, v ∈ V , p, q ∈ RV ,
and let H be any simple graph on V such that the non-neighborhood complement N (v) := V \ N (v)
is independent in H and H contains all edges between V \ N (v) and N (v). Then
⊤
p⊤ AH q − p⊤ AG q = ∆G (v) + p⊤
N (v) AH[N (v)] qN (v) − pN (v) AG[N (v)] qN (v) .

(11)


Proof. Partition V × V into N (v) × N (v) and its complement Ωv := (V × V ) \ (N (v) × N (v)). On
N (v) × N (v), p⊤ AH q − p⊤ AG q equals the bracketed term in (11). On Ωv , the adjacency entries
of H are 1 on N (v) × N (v) and N (v) × N (v) and 0 on N (v) × N (v), so
(AH )ij pi qj =

X
(i,j)∈Ωv

p u y v + qu x v .

X


u∈N (v)

By inclusion–exclusion on Ωv = (N (v) × V ) ∪ (V × N (v)) with overlap N (v) × N (v),
X

Aij pi qj =

(i,j)∈Ωv

X

pu yu +

X

qu x u −

u∈N (v)

u∈N (v)

X

Auw pu qw .

u,w∈N (v)

Subtracting the second equation from the first yields exactly ∆G (v) in (10).
Remark 3.2 (Relation to Weighted Erdős Degree Majorization [3]). For finite graphs, Theorem 1.1(a)
can be deduced in four lines from a vertex-weighted analogue of Erdős’s degree-majorization
theorem [3]: pick v ∈ arg maxw∈V yw (where y = AG q), replace G by KN (v),N (v) on Ωv , and
recurse on G[N (v)]. Then (AK q)u ≥ (AG q)u holds pointwise for every u ∈ V (independently of
p), so multiplying by pu ≥ 0 and summing yields p⊤ AG q ≤ p⊤ AK q. That one-sided proof breaks
(p, q)-symmetry and relies on attaining the exact maximum maxw yw (which on a graphon may
occur on the Fubini null set N0 , requiring an ε-approximation and compactness). The purpose
of Lemma 3.3 below is to provide a (p, q)-symmetric exact algebraic refinement whose explicit
nonnegative common-non-neighbor defect gives both an exact zero-ε graphon lift (Theorem 1.1(b))
and an immediate transitivity-of-non-adjacency proof of the equality case in Theorem 1.1(c).
In the symmetric case p = q, picking v ∈ arg max xv makes xv − xu ≥ 0 termwise and hence
∆G (v) ≥ 0 directly. When p ̸= q, xv and yv can attain their maxima at different vertices, so no
single vertex needs to satisfy both xv ≥ xu and yv ≥ yu . Averaging ∆G (v) against the symmetric
positive weight Qpv + P qv cancels every signed term identically.
Lemma 3.3 (Universal Neighborhood-Averaging Identity). For every simple graph G = (V, E)
and every p, q ∈ RV ,
X

(Qpv + P qv ) ∆G (v) =

X

h

(u,v)∈V 2

v∈V

qw + P qu qv

X

Auv Q pu pv

w∈N (u)∩N (v)

X

i

pw . (12)

w∈N (u)∩N (v)

Proof. Write Āvu := 1 − Avu = 1{u∈N (v)} (symmetric in u, v). Split the left-hand side of (12) into
T1 + T2 according to the two sums in (10).

For T1 , expand (Qpv + P qv ) pu (yv − yu ) + qu (xv − xu ) into four sums:
T1 = Q

X

Āvu pv pu (yv − yu ) + Q

v,u

+P

X

X

Āvu pv qu (xv − xu )

v,u

Āvu qv pu (yv − yu ) + P

v,u

X
v,u

7

Āvu qv qu (xv − xu ).


The first and fourth sums vanish identically by antisymmetry under u ↔ v. For the second sum,
substituting Āvu = 1 − Avu gives
(1 − Avu )pv qu (xv − xu ) = Q

X

v,u

v

u

v,u

X

pv xv − P (p⊤ AG q) −

X

=Q

p v xv − P

X

qu x u −

v

X

Avu pv xv qu +

X

X

Avu pv qu xu

v,u

pv xv yv +

v

X

qu x2u ,

u

P
using u qu xu = p⊤ AG q, u Avu qu = yv , and v Avu pv = xu . By symmetry (p ↔ q, x ↔ y,
P
P
P
noting q ⊤ AG p = p⊤ AG q), the third sum equals P v qv yv − Q (p⊤ AG q) − v qv yv xv + u pu yu2 .
P
P
P

P

For T2 , set Oz (u, w) :=

T2 = Q

v∈V Āvu Āvw zv =

X

v∈N (u)∩N (w) zv . Reordering sums gives

Auw pu qw Op (u, w) + P

u,w

X

Auw pu qw Oq (u, w).

u,w

Expanding Āvu Āvw = 1 − Avu − Avw + Avu Avw inside Op (u, w) yields
X

Auw pu qw Op (u, w) = P (p⊤ AG q) −

X

pu xu yu −

u

u,w

X
w

qw x2w +

X

Auw Avu Avw pu pv qw ,

u,v,w

since w Auw qw = yu , v Avu pv = xu , and u,v Auw Avw pu pv = x2w . Adding the Q-coefficients of
P
T1 and T2 , the terms ±P (p⊤ AG q) and ± w qw x2w cancel identically, leaving
P


Q Q

P

X

p u xu − 2

X

u

=Q

P

pu xu yu +

X

Auv Auw Avw pu pv qw


u

u,v,w

X

X

X

w

u,v

Auv pu pv

u,v

(1 − Auw − Avw + Auw Avw )qw = Q

Auv pu pv Oq (u, v),

using u,v Auv pu pv (Auw + Avw )qw = 2 u pu xu yu by symmetry of Auv pu pv in (u, v). Adding the
symmetric P -coefficient (p ↔ q) yields (12).
P

P

Proof of Theorem 1.1. (a) Finite-graph domination. We induct on r ≥ 1. For r = 1, a K2 -free
graph has no edges, so p⊤ AG q = 0 = p⊤ AKV q. Now let r ≥ 2 and assume the claim holds for
r − 1. If P = 0 or Q = 0, then p = 0 or q = 0 identically and p⊤ AG q = 0, trivial. Otherwise P > 0
and Q > 0. Because p, q ≥ 0, every term on the right-hand side of Lemma 3.3 is nonnegative,
P
while the weights wv := Qpv + P qv ≥ 0 satisfy v∈V wv = 2P Q > 0. Consequently, there exists a
vertex v ∈ V with ∆G (v) ≥ 0.
Since G is Kr+1 -free, the induced subgraph G[N (v)] is Kr -free. By the induction hypothesis
applied to (G[N (v)], pN (v) , qN (v) ), there exists a complete (r − 1)-partite graph H ′ on N (v) with
⊤
′
parts V1 , . . . , Vr−1 such that p⊤
N (v) AG[N (v)] qN (v) ≤ pN (v) AH qN (v) . Setting Vr := N (v) and letting
′
K := KV1 ,...,Vr (whose restriction to N (v) is H and which connects all of Vr to all of N (v)),
Lemma 3.1 gives
⊤
p⊤ AK q − p⊤ AG q = ∆G (v) + p⊤
N (v) AH ′ qN (v) − pN (v) AG[N (v)] qN (v) ≥ 0.


(b) Regularity-free graphon lift. Let W ∈ Wr and p, q ∈ L1 ([0, 1], R≥0 ). Define the symmetric
f (x, y) := 1
f
measurable support indicator W
{W (x,y)>0} . Since 0 ≤ W ≤ W ≤ 1 and p, q ≥ 0, we have
Q
Q
f q⟩. Moreover,
f
⟨p, W q⟩ ≤ ⟨p, W
1≤i<j≤r+1 W (xi , xj ) = 1 if and only if
1≤i<j≤r+1 W (xi , xj ) > 0;
since W ≥ 0 and t(Kr+1 , W ) = 0, this set has Lebesgue measure zero in [0, 1]r+1 , whence
f ) = 0.
t(Kr+1 , W
f ∈ Wr . For r = 1, t(K2 , W
f) =
We now induct on r ≥ 1 directly for {0, 1}-valued graphons W
RR
f = 0 implies W
f = 0 a.e., so ⟨p, W
f q⟩ = 0 is dominated by the empty 1-partite graphon
W
R
R
∗
W ≡ 0. For r ≥ 2, if P = p = 0 or Q = q = 0, the claim is trivial; assume P, Q > 0. For each
f (v, u) = 1} and N (v) := [0, 1] \ N (v). By Fubini’s theorem,
v ∈ [0, 1], set N (v) := {u ∈ [0, 1] : W
f) =
0 = t(Kr+1 , W

Z 1
0


Z



Y

N (v)r 1≤i<j≤r

8

f (xi , xj ) dx1 · · · dxr  dv,
W


so there exists a null set N0 ⊂ [0, 1] such that for every v ∈
/ N0 , the restricted {0, 1}-graphon
fv (x, y) := W
f (x, y) 1
f
W
N (v) (x) 1N (v) (y) satisfies t(Kr , Wv ) = 0.
f ≤ 1, every triple integral in the continuous analogue of
Since p, q ∈ L1 ([0, 1]) and 0 ≤ W
Lemma 3.3 is absolutely integrable; repeating the exact algebraic rearrangement of Lemma 3.3
via Fubini’s theorem yields
Z 1
0

(Qp(v) + P q(v)) ∆W
e (v) dv
=

ZZ
[0,1]2

Z
h
f
W (u, v) Q p(u)p(v)

N (u)∩N (v)

q + P q(u)q(v)

Z
N (u)∩N (v)

i

p du dv ≥ 0.

R1

Because w(v) := Qp(v) + P q(v) ≥ 0 satisfies 0 w(v) dv = 2P Q > 0, the measurable set
S+ := {v ∈ [0, 1] : w(v) > 0 and ∆W
e (v) ≥ 0} has strictly positive Lebesgue measure (otherwise
∆W
0
a.e.
on
{w
>
0},
forcing
the integral to be strictly negative). Since λ(N0 ) = 0, the
<
e
f
set S+ \ N0 is nonempty. Choose any v ∈ S+ \ N0 . Then both ∆W
e (v) ≥ 0 and t(Kr , Wv ) = 0
′
′
fv and p = p 1
hold. Applying the induction hypothesis to W
N (v) , q = q 1N (v) yields a measurable
fv on (p′ , q ′ ).
partition [0, 1] = U1 ⊔ · · · ⊔ Ur−1 whose complete (r − 1)-partite graphon dominates W
Setting Vc := Uc ∩ N (v) for 1 ≤ c ≤ r − 1 and Vr := N (v) defines a measurable partition
[0, 1] = V1 ⊔ · · · ⊔ Vr whose complete r-partite graphon W ∗ satisfies (by the integral form of
Lemma 3.1)

f q⟩ = ∆ (v) + ⟨p′ , W ∗ q ′ ⟩ − ⟨p′ , W
fv q ′ ⟩ ≥ 0.
⟨p, W ∗ q⟩ − ⟨p, W
e
W
(c) Bhattacharyya–Hellinger–Motzkin–Straus inequality and equality. LetR W ∗ ∈ Wrpart
be the
R
complete
r-partite dominator from (b) with parts V1 , . . . , Vr , and set Pc := Vc p, Qc := Vc q, and
R √
Hc := Vc pq. By Cauchy–Schwarz on each part Vc and then across the r parts,
⟨p, W q⟩ ≤ ⟨p, W ∗ q⟩ = P Q−

r
X

Pc Qc ≤ P Q−

c=1

r
X

Hc2 ≤ P Q−

c=1

r
2
1
1 X
Hc = P Q− H(p, q)2 . (13)
r c=1
r

For sharpness at any r ≥ 2 and any ρ ∈ [0, 1] with P = Q = 1, consider Kr on {1, . . . , r}. Set
pc = qc = ρr for 3 ≤ c ≤ r, and set (p1 , q1 ) = (α, β), (p2 , q2 ) = (β, α) where α, β ≥ 0 solve
ρ2
α + β = 1 − r−2
r ρ and αβ = r2 . These real nonnegative roots exist for all ρ ∈ [0, 1] and r ≥ 2
2

4ρ
r−4
2
because the discriminant is (1 − r−2
r ρ) − r2 = (1 − ρ)(1 − r ρ) ≥ 0. Then P = Q = 1,
2

H(p, q) = r · ρr = ρ, and p⊤ AKr q = 1 − rc=1 pc qc = 1 − ρr .
For exact equality on a finite Kr+1 -free graph G with p, q ∈ RV>0 , sufficiency is immediate
from (13). Conversely, suppose p⊤ AG q = P Q − 1r H(p, q)2 . For every vertex v ∈ V , replacing
G[N (v)] by an optimal (r − 1)-partite graphon H ′ and taking K = KV1 ,...,Vr as in part (a) gives
p⊤ AG q + ∆G (v) ≤ p⊤ AK q ≤ P Q − 1r H(p, q)2 = p⊤ AG q, so ∆G (v) ≤ 0 for every v ∈ V . Since
P
v∈V (Qpv + P qv )∆G (v) ≥ 0 by Lemma 3.3 and Qpv + P qv > 0 for all v ∈ V , we obtain ∆G (v) = 0
for all v ∈ V , and the right-hand side of Lemma 3.3 vanishes identically. Because p, q > 0
everywhere, every edge uv ∈ E(G) therefore satisfies N (u) ∩ N (v) = ∅; equivalently, non-adjacency
in G is a transitive equivalence relation. Thus G is a complete k-partite graph KV1 ,...,Vk with all k
parts nonempty and k ≤ r (since G is Kr+1 -free). Applying (13) directly to G yields
P

k
X
1
1
1
P Q − H(p, q)2 = p⊤ AG q ≤ P Q −
Hc2 ≤ P Q − H(p, q)2 ≤ P Q − H(p, q)2 .
r
k
r
c=1

Because H(p, q) > 0, this forces k = r, H1 = · · · = Hr = H(p, q)/r, and Pc Qc = Hc2 (hence
constant ratio pi /qi on each part Vc ).
(d) Indefinite rank-2 domination. Set p := f + g ≥ 0 and q := f − g ≥ 0. By symmetry of W
and W ∗ , ⟨p, W q⟩ = ⟨f, W f ⟩ − ⟨g, W g⟩ and ⟨p, W ∗ q⟩ = ⟨f, W ∗ f ⟩ − ⟨g, W ∗ g⟩, so part (b) applies
directly.
9


Observe how the vanishing of the right-hand side of Lemma 3.3 gives an immediate proof
that non-adjacency is transitive at equality, recovering Turán’s uniqueness theorem as the p = q
specialization.

4

Sharp Phase Transition at ρc = 1 (Theorem 1.2)

We now prove that Theorem 1.1(d) fails at every ratio ρ > 1 for every clique number r ≥ 2.
Proof of Theorem 1.2. Step 1: Base case r = 2 (G2 = C5 ). Fix any real ρ > 1. Label V (C5 ) =
{0, 1, 2, 3, 4} cyclically with edges 01, 12, 23, 34, 40. Define the ratio vector h = (h0 , h1 , h2 , h3 , h4 )
by
1
1+ρ
1
h0 := − ,
h1 := ρ,
h2 := −ρ,
h3 :=
,
h4 := .
ρ
2
ρ
Since 1 < h3 < ρ, we have max0≤i≤4 |hi | = ρ. Consider the open interval
I(ρ) :=


1 + h3 /ρ 1 + ρh3
,
.
1 + 1/ρ2
2


Its width is strictly positive for every ρ > 1:
1 + ρh3 1 + h3 /ρ
(ρ2 − 1)(ρh3 − 1)
(ρ2 − 1)(ρ2 + ρ − 2)
−
=
=
> 0,
2
1 + 1/ρ2
2(ρ2 + 1)
4(ρ2 + 1)

(14)

3 /ρ
3
because ρ2 − 1 > 0 and ρ2 + ρ − 2 = (ρ − 1)(ρ + 2) > 0. Fix the midpoint f4 := 12 1+h
+ 1+ρh
∈
2
1+1/ρ2
I(ρ) (note f4 > 0), set f3 := 1,


α := 1 −

h3 
ρ−1
f3 f4 =
f4 > 0,
ρ
2ρ

and choose any positive δ satisfying
0<δ<

α
.
1 + h3 /ρ + 2f4

(15)

Set f := (δ, α/δ, δ, 1, f4 ) ∈ R5>0 and gi := hi fi for 0 ≤ i ≤ 4, so maxi |gi |/fi = ρ. Let
Wij := fi fj − gi gj = (1 − hi hj )fi fj and Wij+ := max(0, Wij ). Direct computation of all 52 = 10
off-diagonal pairs yields:
• Three heavy C5 edges (O(α)): W01 = 2α, W12 = (ρ2 + 1)α, W34 = α.
• Two light C5 edges (O(δ)): W23 = (1 + ρh3 )δ > 0, W40 = (1 + 1/ρ2 )f4 δ > 0.
+
+
α
• Three non-positive diagonals: W02 = 0, W14 = 0, W13 = − (ρ−1)(ρ+2)
2
δ < 0, so W02 = W14 =
+
W13 = 0.

• Two light positive diagonals (O(δ)): W03 = (1 + h3 /ρ)δ > 0, W24 = 2f4 δ > 0.
+ and Φ(C ) :=
Now let V (C5 ) = A ⊔ B be any bipartition, and set Φ(A, B) := u∈A,v∈B 2Wuv
5


P
2
uv∈E(C5 ) 2Wuv = 2 (3 + ρ )α + W23 + W40 .
Case 1: At least one of the three heavy edges {01, 12, 34} is not cut by (A, B). Then (A, B)
misses at least min(W01 , W12 , W34 ) = α on the heavy edges, cuts at most W23 + W40 on the light
C5 edges, and gains at most W03 + W24 from all positive diagonals. Hence

P


Φ(C5 ) − Φ(A, B)
≥ α − (W03 + W24 ) = α − 1 + h3 /ρ + 2f4 δ > 0
2

by (15).
Case 2: All three heavy edges {01, 12, 34} are cut by (A, B). Cutting 01 and 12 places 0, 2 in
the same part (say 0, 2 ∈ A and 1 ∈ B), and cutting 34 splits {3, 4}. Exactly two bipartitions
remain:
10


• A = {0, 2, 3}, B = {1, 4}: the light positive edges cut are {40, 24}, so

Φ(C5 ) − Φ(A, B)
= W23 − W24 = 1 + ρh3 − 2f4 δ > 0,
2
3
because f4 < 1+ρh
2 .

• A = {0, 2, 4}, B = {1, 3}: the light positive edges cut are {23, 03}, so

Φ(C5 ) − Φ(A, B)
= W40 − W03 = (1 + 1/ρ2 )f4 − (1 + h3 /ρ) δ > 0,
2
3 /ρ
because f4 > 1+h
.
1+1/ρ2

Thus Φ(C5 ) > maxA⊔B Φ(A, B), proving (7) for r = 2.
Step 2: Huge-hub lift to all r ≥ 3 (Gr = Kr−2 ∨ C5 ). Since C5 is K3 -free, the join
Gr = Kr−2 ∨ C5 is Kr+1 -free. Write V (Gr ) = V (C5 ) ⊔ H with |H| = r − 2. Retain (fi , gi )4i=0
from Step 1, and set fu := M and gu := 0 for every u ∈ H, where M > 0 will be chosen large.
Since |gu |/fu = 0 < ρ, we still have maxv∈V (Gr ) |gv |/fv = ρ. Every edge incident to H has strictly
positive weight: Wuv = M 2 for distinct u, v ∈ H and Wui = M fi ≥ M fmin for u ∈ H, i ∈ V (C5 ),
P
where fmin := min0≤i≤4 fi > 0. Set C0 := 0≤i<j≤4 2Wij+ (independent of M ) and choose


M > max fmin ,

C0
.
2fmin


Consider any r-coloring c : V (Gr ) → {1, . . . , r}. If two vertices of H share a color, or some u ∈ H
shares a color with some i ∈ V (C5 ), then the r-partite subgraph misses at least one edge incident
to H of weight ≥ 2 min(M 2 , M fmin ) = 2M fmin > C0 , while the entire C5 contribution of the
r-partite subgraph is at most C0 (and Gr contains every edge incident to H plus strictly positive
C5 weight). Hence such a coloring is strictly worse than Gr . Otherwise, the r − 2 vertices of
H receive r − 2 distinct colors disjoint from c(V (C5 )). Then all edges incident to H contribute
identically to Gr and the r-partite subgraph, while c|V (C5 ) uses at most 2 colors—so by Step 1,
Gr strictly beats it.

5

Extremal Eigenfunction Geometry and Global Optimality (Theorem 1.3)

To unlock Theorem 1.1(b) on Wr , we first establish the existence of a global maximizer and prove
an exact pointwise ellipse identity for its eigenfunctions without assuming eigenvalue simplicity.
Lemma 5.1 (Existence and Rayleigh-Quotient Ellipse Identity on Wr ). Fix r ≥ 2 and s ∈ (0, 1).
(a) There exists a graphon W ∈ Wr attaining mr (s) = s µ(W ) + (1 − s) τ (W ), with unit
eigenfunctions f, g ∈ L2 ([0, 1]) satisfying W f = µf (f ≥ 0 a.e.), W g = −τ g, ∥f ∥2 = ∥g∥2 =
1, and ⟨f, g⟩ = 0.
(b) Any such extremal triple (W, f, g) satisfies the pointwise ellipse identity
s µ f (x)2 + (1 − s) τ g(x)2 = s µ + (1 − s) τ

for a.e. x ∈ [0, 1].

(16)

In particular, f, g ∈ L∞ ([0, 1]), and after redefining f, g on a null set via f = µ−1 W f and
g = −τ −1 W g (when µ, τ > 0), (16) holds everywhere on [0, 1].

11


f0 , δ□ ) of graphons up to weak
Proof. (a) By Lovász–Szegedy compactness [9, 8], the space (W
isomorphism is compact, and both t(Kr+1 , ·) and the extreme eigenvalues λ1 (·), λmin (·) are
continuous in δ□ [8, Section 11.6] (see also [2, Lemma 4]). Hence Wr is closed in δ□ and sµ+(1−s)τ
attains its supremum at some W ∈ Wr . Since W is a compact self-adjoint nonnegative kernel, it
admits a unit eigenfunction f ≥ 0 for λ1 (W ) = µ (replacing f by |f | cannot decrease ⟨f, W f ⟩)
and a unit eigenfunction g for λmin (W ) = −τ ; since µ ≥ mr (Tr ) > 0 > −τ (or τ ≥ 0 with µ > 0),
µ ̸= −τ implies ⟨f, g⟩ = 0.

(b) Let h ∈ L∞ ([0, 1]) be any bounded measurable function with 01 h(x) dx = 0, and let |ε| <
(2∥h∥∞ )−1 so that 1 + εh(x) > 12 everywhere. Reparametrizing [0, 1] by the cumulative distribution
function of the probability measure dνε = (1 + εh(x)) dx produces a graphon Wε ∈ W0 whose
integral operator is unitarily equivalent to
R

(Tε u)(x) :=

Z 1
0

W (x, y)

q

(1 + εh(x))(1 + εh(y)) u(y) dy

on L2 ([0, 1], dx).

Crucially, Wε remains in Wr :
t(Kr+1 , Wε ) =

Z

Y

[0,1]r+1 1≤i<j≤r+1

W (xi , xj )

r+1
Y

(1 + εh(xi )) dx1 · · · dxr+1 = 0,

i=1

because the nonnegative integrand W (xi , xj ) vanishes a.e. on [0, 1]r+1 and
bounded. Test Tε against the fixed unit vectors
Q

fε (x) :=
Because W f = µf and

R

1 + εh(x) f (x)
√
,
∥ 1 + εh f ∥2

p

gε (x) :=

(1 + εh(xi )) is

Q

1 + εh(x) g(x)
√
.
∥ 1 + εh g∥2

p

f 2 = 1, expanding in ε gives
W (x, y)(1 + εh(x))(1 + εh(y))f (x)f (y) dx dy
R
1 + ε hf 2
R
Z 1


µ + 2εµ hf 2 + O(ε2 )
2
R
hf
+ O(ε2 ).
=
µ
1
+
ε
=
1 + ε hf 2
0

⟨fε , Tε fε ⟩ =

RR

Symmetrically, −⟨gε , Tε gε ⟩ = τ 1 + ε 01 hg 2 + O(ε2 ). By variational characterization of λ1 (Wε )
and λmin (Wε ) and extremality of W ∈ Wr ,


R

mr (s) ≥ s λ1 (Wε ) − (1 − s) λmin (Wε ) ≥ s ⟨fε , Tε fε ⟩ − (1 − s) ⟨gε , Tε gε ⟩
= mr (s) + ε

Z 1
0

h(x) sµf (x)2 + (1 − s)τ g(x)2 dx + O(ε2 ).


Dividing
by ε → 0+ and ε → 0− forces 01 h sµf 2 + (1 − s)τ g 2 = 0 for every h ∈ L∞ ([0, 1])
R
with h = 0. Therefore sµf (x)2 + (1 − s)τ g(x)2 is constant a.e.; integrating over [0, 1] (using
∥f ∥2 = ∥g∥2 = 1) fixes the constant to sµ + (1 − s)τ .


R

Testing Tε against fε , gε bypasses eigenvalue perturbation theory and simplicity hypotheses
completely. Next, we assemble the elementary a priori estimates linking µ, τ , and ∥g∥∞ .
Lemma 5.2 (A Priori Spectral and L∞ Estimates on Wr ). Let (W, f, g) be an extremal triple
for mr (s) (r ≥ 3, s ∈ ( 12 , 1)), with µ = λ1 (W ) and τ = −λmin (W ). Write g = g+ − g− with
R
R
R
g+ , g− ≥ 0 disjointly supported, A := 01 g+ , B := 01 g− , and f¯ := 01 f . Then:


(i) τ ≤ µ ≤ 1 − 1r , and τ ≥ τlb (r, s) := max 1r , mr (s)−s(1−1/r)
> 0, while τ ≤ 21 .
1−s
(ii) A + B ≤ 1, 2AB ≥ τ , and |A − B| ≤ min

q

12

r
1 − r−1
µ,

√


1 − 2τ .


(iii) ∥g∥∞ ≤ max(A,B)
.
τ
√
√
(iv) The bilinear cone condition (3) ( 1 − s |g(x)| ≤ s f (x) a.e.) is equivalent to
∥g∥2∞ ≤

sµ + (1 − s)τ
.
(1 − s)(µ + τ )

(17)

√
(v) Iterative ellipse–orthogonality contraction. Let η := (1−s)τ
and fmax := 1 + η. If
sµ
p
∥g∥∞ ≤ M satisfies 1 − η(M 2 − 1) > 0, then setting fmin (M ) := 1 − η(M 2 − 1) yields
fmin (M ) ≤ f (x) ≤ fmax a.e. and
1
fmax
∥g∥∞ ≤ min α0 ,
τ
fmin (M ) + fmax

fmax
,
max(A, B) ≤
fmin (M ) + fmax


where α0 := 21 1 + min

q

r
1 − r−1
µ,


√

1 − 2τ


,

(18)

.

Proof. (i) Since W ≥ 0, |⟨g, W g⟩| ≤ ⟨|g|, W |g|⟩ ≤ µ, so τ ≤ µ. By Theorem 1.1(c) with p = q = f
(the Motzkin–Straus inequality on Wr ),
µ = ⟨f, W f ⟩ ≤

r − 1 ¯2 r − 1
f ≤
,
r
r

(19)

since f¯ ≤ ∥f ∥2 = 1. Comparing with the Turán graphon Tr ∈ Wr (µ(Tr ) = 1 − 1r , τ (Tr ) = 1r )
gives sµ + (1 − s)τ = mr (s) ≥ s(1 − 1r ) + (1 − s) 1r ; substituting µ ≤ 1 − 1r forces τ ≥ 1r and also
τ ≥ mr (s)−s(1−1/r)
. Finally, τ ≤ 12 follows from (ii) below: τ ≤ 2AB ≤ 12 (A + B)2 ≤ 12 .
1−s
(ii) By Cauchy–Schwarz, A + B = ∥g∥1 ≤ ∥g∥2 = 1. Because 0 ≤ W ≤ 1 and g+ , g− ≥ 0,
τ = −⟨g, W g⟩ = −⟨g+ , W g+ ⟩ − ⟨g− , W g− ⟩ + 2⟨g+ , W g− ⟩ ≤ 2⟨g+ , W g− ⟩ ≤ 2AB.
√
Hence (A − B)2 = (A + B)2 − 4AB ≤ 1 − 2τ , giving |A − B| ≤ 1 − 2τ . Simultaneously, since
{f, g} is orthonormal in L2 ([0, 1]), Bessel’s inequality against 1 gives
f¯2 + (A − B)2 = ⟨1, f ⟩2 + ⟨1, g⟩2 ≤ ∥1∥22 = 1.
r
Combined with f¯2 ≥ r−1
µ from (19), this yields |A − B| ≤

R1

q

r
1 − r−1
µ.

R1

(iii) RFrom −τ g(x) = 0 W (x,
y)g+ (y) dy − 0 W (x, y)g− (y) dy and 0 ≤ W ≤ 1, we have
R
τ g(x) ≤ g− = B and −τ g(x) ≤ g+ = A for a.e. x ∈ [0, 1], hence |g(x)| ≤ max(A, B)/τ a.e.
(iv) Solving the ellipse identity (16) for f (x)2 gives sµf (x)2 = sµ + (1 − s)τ − (1 − s)τ g(x)2 .
Thus (1 − s)g(x)2 ≤ sf (x)2 holds if and only if (1 − s)µg(x)2 ≤ sµ + (1 − s)τ − (1 − s)τ g(x)2 ,
which rearranges directly to (17).
(v) From (16), f (x)2 = 1 + η(1 − g(x)2 ), so 0 ≤ g(x)2 ≤ M 2 gives fmin (M ) ≤ f (x) ≤ fmax a.e.
By orthogonality ⟨f, g⟩ = 0,
fmin (M ) A ≤

Z
{g>0}

fg =

Z
{g<0}

f (−g) ≤ fmax B,

and symmetrically fmin (M ) B ≤ fmax A. Adding fmin (M ) max(A, B) to both sides of the inequalfmax
ity fmin (M ) max(A, B) ≤ fmax min(A, B) and using A + B ≤ 1 yields max(A, B) ≤ fmin (M
)+fmax .
1
Since max(A, B) = 2 ((A + B) + |A − B|) ≤ α0 as well, combining with (iii) gives (18).
Proof of Theorem 1.3. Suppose
f, g) √
for mr (s) satisfies (17). Then by
√ an extremal triple (W,
√
√
Lemma 5.2(iv), p := s f + 1 − s g ≥ 0 and q := s f − 1 − s g ≥ 0 a.e. Applying Theorem 1.1(b) produces a complete r-partite graphon W ∗ ∈ Wrpart such that
mr (s) = s ⟨f, W f ⟩ − (1 − s) ⟨g, W g⟩ = ⟨p, W q⟩ ≤ ⟨p, W ∗ q⟩
= s ⟨f, W ∗ f ⟩ − (1 − s) ⟨g, W ∗ g⟩ ≤ s λ1 (W ∗ ) − (1 − s) λmin (W ∗ ) ≤ mpart
(s),
r
13


where the second-to-last inequality uses only ∥f ∥2 = ∥g∥2 = 1 (without needing f ⊥ g on W ∗ ).
Since mr (s) ≥ mpart
(s) trivially, it suffices to verify (17).
r
Proof of (a): Purely analytic all-r threshold s ≥ 1 − r12 (r ≥ 3). Fix any r ≥ 3 and
s ∈ [1 − r12 , 1). (At s = 1, mr (1) = mpart
(1) = 1 − 1r by Turán–Motzkin–Straus.) Note that
r
1−s
1−s
1
8
1
r−1
s ≤ r2 −1 and s ≥ 9 > 2 . Comparing with Tr gives sµ + (1 − s)τ ≥ s r + r , hence by
Lemma 5.2(i) (τ ≤ 12 ):
1−

1
r
r−2
r
1 − s
1 1 1
r
τ−
≤
=
µ ≤
·
· 2
−
.
r−1
r−1
s
r
r−1 r −1 2 r
2(r − 1)2 (r + 1)

1
r−2
2
We claim 2(r−1)
2 (r+1) ≤ 32 for all r ≥ 3: clearing denominators gives 16(r − 2) ≤ (r − 1) (r + 1) =
r3 − r2 − r + 1, equivalently h(r) := r3 − r2 − 17r + 33 ≥ 0, which holds since h(3) = 0 and
h′ (r) = 3r2 − 2r − 17 ≥ 4 > 0 for all r ≥ 3. Consequently,

r

1−

1
r
1
< ,
µ ≤ √
r−1
4
32

α0 ≤

1 + 1/4
5
= .
2
8

2
Since τ ≥ 1r by Lemma 5.2(i), Lemma 5.2(iii) yields ∥g∥∞ ≤ 58 r, so ∥g∥2∞ ≤ 25
64 r . On the other
1
1
1
hand, since s > 2 and µ ≥ τ , we have sµ + (1 − s)τ = 2 (µ + τ ) + (s − 2 )(µ − τ ) ≥ 12 (µ + τ ),
whence
sµ + (1 − s)τ
1
r2
32 2
25 2
≥
≥
=
r >
r ≥ ∥g∥2∞ .
(1 − s)(µ + τ )
2(1 − s)
2
64
64

(s) for all r ≥ 3 and s ∈ [1 − 1/r2 , 1].
Thus (17) holds strictly, proving mr (s) = mpart
r
Proof of (b): Sharpened continuous exact-Q bootstrap (3 ≤ r ≤ 12). Fix r ∈ {3, . . . , 12}
and let sr = sglob (r) from Table 1. Because part (a) already covers [1 − r12 , 1], it remains to
certify (17) uniformly across the entire continuous real interval [sr , 1 − r12 ].
Step 1: Exact rational witness lower bound. We select an explicit complete r-partite graphon
Ww ∈ Wrpart (either from Balanced-Join Fam2 with 2 parts of size b and r − 2 parts of size
1−2b
a
r−2 , or Split Fam1 with 1 part of size 1 − a and r − 1 parts of size r−1 ) together with rational
Rayleigh test vectors u1 , u2 ∈ Q2 on the 2 × 2 quotient matrix of Ww . Evaluating exact rational
Rayleigh quotients produces certified lower bounds µw ≤ λ1 (Ww ) and τw ≤ −λmin (Ww ) with
mlb (r) := sr µw + (1 − sr )τw ≤ mpart
(sr ). Because Ww , Tr ∈ Wrpart ⊂ Wr , every s ∈ [sr , 1 − r12 ]
r
obeys the exact affine lower bound
1 1 − s
+
, s µw + (1 − s) τw .
mr (s) ≥ max s 1 −
r
r
 


(20)

Step 2: Exact monotonic 2D (s, τ ) interval enclosure. Let [sa , sb ] ⊆ [sr , 1 − r12 ] be any rational
subinterval. For any s ∈ [sa , sb ] and any extremal triple (W, f, g) of mr (s) with eigenvalues (µ, τ ):
1. From (20) and µ ≤ 1 − 1r , we have (1 − s)τ ≥ s(µw − (1 − 1r )) + (1 − s)τw . Since 1 − 1r − µw ≥ 0
s
and 1−s
is increasing in s,

1
sb 
1
τ ≥ τlb (sb ) := max , τw −
1 − − µw .
r
1 − sb
r


2. Partition [τlb (sb ), 12 ] into rational subintervals [t0 , t1 ]. For τ ∈ [t0 , t1 ] and s ∈ [sa , sb ],
1
1
1−s
a
comparing against Tr gives µ ≥ (1 − 1r ) − 1−s
sa (t1 − r ) (since τ ≥ r and s is decreasing
in s). Comparing against Ww gives µ ≥ µw − 1−s
s (τ − τw ), which is bounded below by
1−sb
a
µw − 1−s
(t
−
τ
)
when
t
≥
τ
and
by
µ
+
1
w
1
w
w
sa
sb (τw − t1 ) when t1 < τw . Taking the
maximum with t0 yields an exact rational lower bound µ0 ≤ µ on [sa , sb ] × [t0 , t1 ]. (Boxes
with µ0 > 1 − 1r are infeasible and vacuously discharged.)
3. On [sa , sb ] × [t0 , t1 ] with µ ≥ µ0 :
14


a )t1
• η = (1−s)τ
=: ηub ;
≤ (1−s
sµ
sa µ0


q

√
√
√
r
• α0 ≤ α0,ub := 12 1 + min ⌈ 1 − r−1
µ0 ⌉, ⌈ 1 − 2t0 ⌉ , where ⌈ ·⌉ and ⌊ ·⌋ are exact

integer-square-root rational bounds at precision 10−9 ;
through Lemma 5.2(v) up to 18 times with fmax,ub =
• iterating M0 = α0,ub /t0 q
√
⌈ 1 + ηub ⌉ and fmin,lb = ⌊ 1 − ηub (Mk2 − 1)⌋ yields a certified rational upper bound
M ≥ ∥g∥∞ (since fminfmax
+fmax increases with fmax and decreases with fmin );
µ
• the right-hand side of (17) rewrites as 1 + 2s−1
1−s · µ+τ , which is strictly increasing in
s > 12 , strictly increasing in µ, and strictly decreasing in τ , hence bounded below on
[sa , sb ] × [t0 , t1 ] by
sa µ0 + (1 − sa )t1
RHSlb :=
.
(1 − sa )(µ0 + t1 )

Whenever M 2 < RHSlb holds in exact Q arithmetic on every τ -subinterval [t0 , t1 ] across a finite
cover of [sr , 1− r12 ], inequality (17) is proved uniformly for every real s ∈ [sr , 1− r12 ]. The AST-pure
zero-float verifier verify_zero_float.py executes this exact adaptive cover across all ten clique
numbers r ∈ {3, . . . , 12} in 53 total s-slices (5 slices for r = 3, 4–7 slices for r = 4 . . . 12), plus an
independent 500-bin check at each endpoint sr .
Step 3: Self-contained complete-r-partite boundary and exact quadratic upper bound mub (r) ≥
mpart
(sr ). To keep all bounds mub (r) completely self-contained without relying externally on [4],
r
we include a brief direct proof of the radial upper boundary of Γpart
(originally established in [4,
r
Theorem 1.1]).
Proposition 5.3 (Self-Contained Radial Upper Boundary of Γpart
). For every integer r ≥ 3 and
r
P
every complete r-partite graphon Kp ∈ Wrpart with part measures p1 ≥ · · · ≥ pr ≥ 0, ri=1 pi = 1,
and eigenvalues µ = λ1 (Kp ) > 0, −τ = λmin (Kp ) < 0, the ratio k := µ/τ lies in [1, r − 1] and

1
≥ min ρII,r (k), ρI,r (k) ,
τ

(21)

(r−2)k(k−1)
r−2 k
where ρII,r (k) := 2 + (r−3)k+(r−1)
(Balanced-Join Fam2) and ρI,r (k) := r−1
r−2 (k − 1) + r−1 k−1 (Split
Fam1, for k > 1).

Proof. Let p = (p1 , . . . , pr ) have m + 1 strictly positive entries p1 ≥ p2 ≥ · · · ≥ pm+1 > 0 and
pm+2 = · · · = pr = 0; since τ > 0, we must have 2 ≤ m + 1 ≤ r. Restricting Kp to its m + 1 active
parts shows that its nonzero eigenvalues coincide with those of the symmetric (m + 1) × (m + 1)
quotient matrix
√ √
A(p) := p p⊤ − diag(p1 , . . . , pm+1 ),
which is a rank-1 positive-semidefinite update of −diag(p1 , . . . , pm+1 ). Since tr(A(p)) = 0 and A(p)
P
has m nonpositive eigenvalues λ2 , . . . , λm+1 ∈ [−τ, 0], we have µ = − m+1
j=2 λj ≤ mτ ≤ (r − 1)τ ,
1
so k = µ/τ ∈ [1, r − 1]. At k = 1, µ = τ ≤ 2 gives 1/τ ≥ 2 = ρII,r (1). Fix k ∈ (1, r − 1] henceforth.
P
Existence of a global minimizer. Rescaling by τ > 0, set xi := pi /τ ≥ 0 and M (x) := ri=1 xi =
P
r
r
1/τ . On the compact ordered simplex ∆≥
i=1 pi = 1},
r−1 := {p ∈ [0, 1] : p1 ≥ · · · ≥ pr ≥ 0,
≥
the set Kk := {p ∈ ∆r−1 : µ(Kp ) = kτ (Kp ), τ (Kp ) ≥ 1/ max(ρII,r (k), ρI,r (k))} is nonempty
(containing the Fam2 and Fam1 points at ray k) and closed by continuity of the extreme eigenvalues
of A(p), hence compact. Therefore τ (Kp ) attains its maximum τ ∗ > 0 on Kk at some p∗ ∈ Kk
with m + 1 ∈ {2, . . . , r} positive parts, and x∗ := p∗ /τ ∗ minimizes M (x) along ray k.
Exhaustive Cauchy-interlacing dichotomy. Write the distinct positive values among p∗1 ≥ · · · ≥
P
p∗m+1 > 0 as d1 > d2 > · · · > dℓ > 0 with multiplicities n1 , . . . , nℓ ( nj = m + 1). By the matrix
Q
P
nj dj 
determinant lemma, det(λI − A(p∗ )) = ℓj=1 (λ + dj )nj 1 − ℓj=1 λ+d
. Hence: (i) each −dj with
j
nj ≥ 2 is an eigenvalue of A(p∗ ) of multiplicity nj − 1; (ii) every eigenvalue λ ∈
/ {−d1 , . . . , −dℓ }
Pm+1 p∗i
solves the secular equation f (λ) := i=1 λ+p∗ = 1; (iii) for all λ < −d1 = −p∗1 , every term
i

15


p∗i
∗
∗
λ+p∗i < 0, so f (λ) < 0 < 1 and A(p ) has no eigenvalue strictly below −p1 ; and (iv) on each open

interval (−dj , −dj+1 ) (1 ≤ j ≤ ℓ − 1) and on (0, ∞), f is strictly decreasing from +∞ to −∞ (resp.
0), yielding a unique simple root in each interval. In particular, µ = kτ is the unique positive root
P
x∗i
of f (µ) = 1, i.e., m+1
i=1 k+x∗ = 1, and −τ falls into exactly one of two exhaustive cases:
i

• Case A (n1 ≥ 2, i.e., p∗1 = p∗2 ): −p∗1 is an eigenvalue of A(p∗ ) and no eigenvalue lies below
−p∗1 , so −τ = −p∗1 , i.e., x∗1 = x∗2 = 1 ≥ x∗3 ≥ · · · ≥ x∗m+1 > 0.
• Case B (n1 = 1, i.e., pp∗1 > p∗2 ): −p∗1 is not an eigenvalue (the kernel of p∗1 I − diag(p∗ ) is
√ ∗
span(e1 ) with e⊤
p∗1 > 0), so −τ is the unique root of f (−τ ) = 1 in (−p∗1 , −p∗2 ), i.e.,
1 p =
P
x∗i
x∗1 > 1 > x∗2 ≥ · · · ≥ x∗m+1 > 0 and m+1
i=1 x∗ −1 = 1.
i

x∗

2
k−1
i
Analysis of Case A. The secular equation at λ = µ reads ri=3 k+x
∗ = 1 − k+1 = k+1 (with
i
x
x∗i = 0 for i > m + 1). Because ϕ(x) := k+x
is strictly concave and strictly increasing on [0, ∞),
Jensen’s inequality gives

P

r
 M (x∗ ) − 2 
k−1 X
=
ϕ(x∗i ) ≤ (r − 2) ϕ
k + 1 i=3
r−2

=⇒


M (x∗ ) − 2
k−1
k(k − 1)
≥ ϕ−1
=
,
r−2
(r − 2)(k + 1)
(r − 3)k + (r − 1)

(r−2)k(k−1)
= ρII,r (k).
hence M (x∗ ) ≥ 2 + (r−3)k+(r−1)

x∗

1
Analysis of Case B. Here x∗1 > 1 > x∗2 ≥ · · · ≥ x∗m+1 > 0 satisfy both x∗ −1
−

Pm+1 x∗i

1−x∗i = 1
yi
and k+x∗ + i=2 k+x∗ = 1. Substitute yi := 1−x∗ > 0 for 2 ≤ i ≤ m + 1, so x∗i = w(yi ) := 1+y
i
1
i
i
Pm+1
x∗i
yi
∗
and k+x∗ = v(yi ) := k+(k+1)yi . Holding x1 fixed fixes the two constraints U (y) := i=2 yi and
i
P
Pm+1
V (y) := m+1
i=2 v(yi ) while minimizing W (y) :=
i=2 w(yi ). Direct differentiation yields
x∗1

w′ (y) =

1
,
(1 + y)2

1

x∗i

Pm+1 x∗i

v ′ (y) =

k
,
(k + (k + 1)y)2

i=2


w′′ (y)
1
1 3
=
k
+
1
−
.
v ′′ (y)
k(k + 1)
1+y

(22)

′′

(y)
Since y 7→ wv′′ (y)
is strictly increasing on (0, ∞) while v ′ (y) is strictly decreasing, w′ is a strictly
concave function of v ′ .
Step B1 (At most two distinct values among y2 , . . . , ym+1 ). Suppose ya > yb > yc > 0 for three
indices in {2, . . . , m + 1}. Then v ′ (ya ) < v ′ (yb ) < v ′ (yc ), and strict concavity of w′ in v ′ gives
w′ (yb )−w′ (ya )
w′ (yc )−w′ (yb )
v ′ (yb )−v ′ (ya ) > v ′ (yc )−v ′ (yb ) , equivalently the 3 × 3 determinant

1
1
1
 ′

′
′
D3 (ya , yb , yc ) := det  v (ya ) v (yb ) v (yc )  ̸= 0.
w′ (ya ) w′ (yb ) w′ (yc )




The 2 × 2 submatrix on rows 1–2 and columns (ya , yb ) has determinant v ′ (yb ) − v ′ (ya ) ̸= 0.
By the Implicit Function Theorem, holding x∗1 and all other coordinates fixed, there exists a
smooth curve (ya (ε), yb (ε), yc + ε) in (0, ∞)3 through (ya , yb , yc ) preserving U and V identically
d
3 (ya ,yb ,yc )
with dε
W |ε=0 = vD′ (y
=
̸ 0. Because x∗1 > 1 > x∗2 and ya > yb > yc > 0 are strict, for
′
b )−v (ya )
sufficiently small |ε| of the appropriate sign the perturbed vector stays in the open Case-B domain
x∗1 > 1 > maxi≥2 xi (ε) > 0; permuting coordinates into nonincreasing order yields a feasible
competitor with strictly smaller mass M , contradicting optimality of x∗ .
Step B2 (At most one upper value). Suppose two equal larger values exceed a smaller value: b >
yc > 0 among (y2 , . . . , ym+1 ). Consider the symmetric perturbation (b + t − s/2, b − t − s/2, yc + s),
which preserves U identically. Set F (t, s) := v(b + t − s/2) + v(b − t − s/2) + v(yc + s) − 2v(b) − v(yc ).
Since ∂s F (0, 0) = v ′ (yc ) − v ′ (b) > 0, the Implicit Function Theorem gives a unique smooth function
16


s(t) near t = 0 with F (t, s(t)) ≡ 0. Because F (−t, s) = F (t, s) is even in t, uniqueness forces
′′ (b)
2
4
s(−t) = s(t), so s′ (0) = 0 and differentiating twice at t = 0 yields s(t) = − v′ (yvc )−v
′ (b) t + O(t ).
Along this feasible curve,
δW (t) = v ′′ (b)

 ′′
w (b)

v ′′ (b)
′

w′ (b) − w′ (yc ) 2
t + O(t4 ).
v ′ (b) − v ′ (yc )


−
′

′′

′′

(yc )
w (ξ)
w (b)
By Cauchy’s Mean Value Theorem, wv′ (b)−w
(b)−v ′ (yc ) = v ′′ (ξ) for some ξ ∈ (yc , b). By (22), v ′′ (b) >
w′′ (ξ)
′′
v ′′ (ξ) ; multiplying by v (b) < 0 gives δW (t) < 0 for small t ̸= 0, a contradiction.
x∗ = (x∗1 , x∗2 , c, . . . , c) with x∗1 > 1 > x∗2 ≥ c > 0, where c appears q := m − 1 times.

Hence

Step B3 (Cramer’s rule and endpoint minimization over c). If m = 1 (q = 0), the two secular
equations force k = 1, impossible since k > 1; thus m ≥ 2 (q = m − 1 ≥ 1). Write S := x1 + x2 ,
qc
qc
1
2
P := x1 x2 , As := 1−c
, and Bs := k+c
. Clearing denominators in x1x−1
+ x2x−1
= 1 + As and
x1
x2
+
=
1
−
B
yields
two
linear
equations
in
(S,
P
):
s
k+x1
k+x2
−As S + (As − 1)P = −(1 + As ),

kBs S + (1 + Bs )P = (1 − Bs )k 2 .

Solving by Cramer’s rule gives the explicit total mass Mm+1 (c) := S(c) + (m − 1)c on the feasible
k(k−1)
interval c ∈ [cFam2 , cFam1 ] (where cFam2 = (m−2)k+m
corresponds to x2 → 1− with Mm+1 (cFam2 ) =
k−1
corresponds to x2 = c with Mm+1 (cFam1 ) = ρI,m+1 (k)):
ρII,m+1 (k), and cFam1 = m−1

Mm+1 (c) = (m − 1)c −

(m − 2)(k − 1) k 2 m − 2k + m
k(k − 1)
+
−
.
m−1
m(m − 1) c
m(m − 1) c2

Differentiating term-by-term with respect to c gives
dMm+1
k 2 m − 2k + m
2k(k − 1)
= (m − 1) −
+
2
dc
m(m − 1) c
m(m − 1) c3


(m − 1)c − (k − 1) m(m − 1)c2 + m(k − 1)c − 2k
=
.
m(m − 1) c3
On (0, cFam1 ), the first factor (m − 1)c − (k − 1) is strictly negative while the quadratic m(m −
1)c2 + m(k − 1)c − 2k increases strictly from −2k < 0, so dMm+1 /dc changes sign at most once
(from positive to negative). Thus Mm+1 (c) is strictly quasiconcave on [cFam2 , cFam1 ] and achieves
its minimum at an endpoint: M (x∗ ) ≥ min(ρII,m+1 (k), ρI,m+1 (k)).
Step B4 (Active-part monotonicity for m + 1 < r). Direct subtraction gives
ρII,n (k) − ρII,n+1 (k) =

k(k − 1)2

 > 0,
(n − 3)k + (n − 1) (n − 2)k + n
2

(m−k) (mk−(3m−2))
so ρII,m+1 (k) > ρII,r (k) for all k > 1. Moreover, ρI,m+1 (k) − ρII,m+1 (k) = − (k−1)(m−1)m((m−2)k+m)
,
3m−2
3m−2
so whenever k ≤ kcross (m + 1) := m we have ρI,m+1 (k) ≥ ρII,m+1 (k) > ρII,r (k). For k ≥ m
(with m ≥ 2),

ρI,m+1 (k) − ρI,m+2 (k) =

1
1
k
(m + 1)(k − 1)2 − (m − 1)k
(k − 1) −
=
.
(m − 1)m
m(m + 1) k − 1
(m − 1)m(m + 1)(k − 1)

The numerator Nm (k) := (m + 1)(k − 1)2 − (m − 1)k satisfies Nm 3m−2
= m−1
(m2 + 2m − 4) > 0
m
m2
4
3m−2
′
and Nm (k) = 2(m + 1)(k − 1) − (m − 1) ≥ (m − 1)(3 + m ) > 0 for all k ≥ m and m ≥ 2. Hence
ρI,m+1 (k) > ρI,m+2 (k) > · · · > ρI,r (k) by induction, completing (21).


r)
By Proposition 5.3, sr µ + (1 − sr )τ ≤ M holds over all of Wrpart whenever sr k+(1−s
≤ M on
ρII,r (k)
r)
[1, r − 1] and sr k+(1−s
≤ M on (1, r − 1]. Clearing denominators produces two explicit quadratics
ρI,r (k)

17


in k,
Q2 (k) := M (r − 2) − sr (r − 3) k 2 + M (r − 4) − sr (r − 1) − (1 − sr )(r − 3) k


+ (r − 1) 2M − (1 − sr ) ,


Q1 (k) := M (r − 1)2 − sr (r − 1)(r − 2) k 2 + M (r − 2)2 − (r − 1)(r − 2) k + M (r − 2)2 ,


whose nonnegativity on [1, r − 1] and [0, r − 2] (for Q1 shifted to u = k − 1) is certified in exact Q
via positive leading coefficient and nonpositive discriminant (or vertex outside the interval with
nonnegative endpoints). This yields every rational upper bound mub (r) in Table 1 (within 10−6
of mlb (r)).

Unconditional Global Upper Bounds on Unweighted Kr+1 -Free
Spectral Spread (Theorem 1.4)

6

We now intersect the certified global supporting hyperplanes sr µ(W ) + (1 − sr )τ (W ) ≤ mub (r) of
Theorem 1.3(b) with universal graphon inequalities to prove Theorem 1.4.
Proof of Theorem 1.4. Part (a1): Zero-external-theorem Hilbert–Schmidt bound for
K4 -free graphons. For any graphon W ∈ W0 , since 0 ≤ W (x, y) ≤ 1, the Hilbert–Schmidt norm
obeys
µ +τ
2

2

≤

X
i

λi (W ) =
2

ZZ

W (x, y) dx dy ≤
2

[0,1]2

ZZ
[0,1]2

W (x, y) dx dy = ⟨1, W 1⟩ ≤ µ.

13
292717
Now let W ∈ W3 and set U := µ + τ . By Theorem 1.3(b) at r = 3, 37
50 µ + 50 τ ≤ mub (3) = 500000 .
13
553
12
Substituting τ = U − µ gives 25 µ ≤ mub (3) − 50 U . If U ≥ 500 = 1.106, then µ ≤ µ∗ :=
13
553
25 292717
148937
2
2
12 500000 − 50 · 500 = 240000 ≈ 0.620571. On the other hand, µ + (U − µ) ≤ µ implies
2µ2 − (2U + 1)µ + U 2 ≤ 0. Since U ≥ 1.106 > 0 and the quadratic qU (µ) := 2µ2 − (2U + 1)µ + U 2
is decreasing in µ on (−∞, 2U4+1 ] (note µ∗ < 0.621 < 0.803 = 2(1.106)+1
) and increasing in U for
4
U > µ∗ , we get

qU (µ) ≥ q1.106 (µ∗ ) = 2µ2∗ − 3.212 µ∗ + 1.1062 > 1.7 × 10−4 > 0,
a contradiction. Hence every W ∈ W3 satisfies S(W ) < 1.106 < √23 with zero external results.
Part (a2): Two-line LP duality with µ + 3τ ≤ 2. By [6, Theorem 1] (at s = 14 ), every
graphon W ∈ W0 satisfies µ + 3τ ≤ 2. Combining this with sr µ + (1 − sr )τ ≤ mub (r) via the
exact algebraic identity (formalized in Lean 4 as lp_duality_elementary_spread)
(4sr − 1)(µ + τ ) = 2 sr µ + (1 − sr )τ + (2sr − 1)(µ + 3τ )


(23)

and noting 4sr − 1 > 0 and 2sr − 1 > 0 (since sr > 21 ) yields
µ + τ ≤ Uelem (r) :=

2mub (r) + 2(2sr − 1)
.
4sr − 1

292717
532717
Substituting (s3 , mub (3)) = ( 37
50 , 500000 ) gives Uelem (3) = 490000 ≈ 1.08718 (already strictly
662823
improving upon naive Turán–Hou–Lu 1.09359). Substituting (s4 , mub (4)) = ( 409
500 , 1000000 ) gives
1298823
Uelem (4) = 1136000
≈ 1.14333 < √23 .

Part (b): Exact 3-arc Hou–Lu intersection (3 ≤ r ≤ 11). For any W ∈ Wr , if τ = 0 then
S(W ) = µ ≤ 1 − 1r < 1 < UHL (r). Assume τ > 0 and set the eigenvalue ratio k := µ/τ ≥ 1 (since
µ ≥ τ ).
First, from Theorem 1.3(b), (sr k + 1 − sr )τ = sr µ + (1 − sr )τ ≤ mub (r), so
µ + τ = (k + 1)τ ≤

k+1
mub (r).
sr k + 1 − sr

18

(24)


1−2sr
k+1
d
Since sr > 12 , the derivative dk
sr k+1−sr = (sr k+1−sr )2 < 0 is strictly negative. Setting

k0 (r) :=

mub (r) − (1 − sr )UHL (r)
sr UHL (r) − mub (r)

(well-defined since sr UHL (r) > mub (r)),

the bound (24) immediately proves µ + τ ≤ UHL (r) for all k ≥ k0 (r).
It remains to verify µ + τ ≤ UHL (r) for k ∈ [1, k0 (r)], where we invoke the unconstrained joint
eigenvalue boundary of Hou and Lu [6, Theorem 3]. Specifically, Theorem 3 of [6] establishes
√
that every graphon W ∈ W0 with τ (W ) > 0 and eigenvalue ratio k = µ(W )/τ (W ) ∈ [1, 2 + 3]

1
k2 +k+2
satisfies τ (W
) ≥ min k+1 , inf u∈[0,1/k) N (k, u) (corresponding respectively to the Balanced-Join
family and the 3-block looped-path family with parameter u ∈ [0, 1/k), reparametrized
here by
√
x := ku ∈ [0, 1)). Equivalently, for every W ∈ W0 with k = µ/τ ∈ [1, 2 + 3],
(k + 1)2
µ + τ = (k + 1)τ ≤ max 2
,
k +k+2

k+1
sup
,
x∈[0,1) N (k, x/k)
!

(25)
2

d (k+1)
where the first branch is the Balanced-Join arc (strictly increasing on [1, 3) since dk
=
k2 +k+2
(k+1)(3−k)
(k2 +k+2)2

> 0, with global maximum 87 < 1.14286 at k = 3) and the second branch is the
looped-path arc (x = ku ∈ [0, 1]) with
N (k, x/k) =

k(k − 1) x
k(k − 1) (k 2 − x)(1 − x)
+
+ 2
.
k−x
k(k − 1)
(k − x)(1 − x)

(26)

Clearing denominators in N (k, x/k) − k+1
U ≥ 0 (where k > 1 and x ∈ [0, 1) make the denominator
2
k(k − 1)(k − x)(k − x)(1 − x) > 0, while N (k, x/k) → +∞ as x → 1− ) gives the exact degree-(6, 5)
bivariate polynomial
PU (k, x) := k 2 (k − 1)2 (k 2 − x)(1 − x) + (k 2 − x)2 (1 − x)2 (k − x)
1
+ k 2 (k − 1)2 x(k − x) − k(k − 1)(k + 1)(k − x)(k 2 − x)(1 − x).
U

(27)

Crucially, we certify both branches of (25) directly across the entire interval [1, k0 (r)] for every
r ∈ {3, . . . , 11}, without invoking any crossing-point structure for kc :
2

1. Balanced-Join branch on [1, k0 (r)]. Since k 7→ k(k+1)
2 +k+2 is strictly increasing on [1, 3) and
2

(k0 (r)+1)
achieves its global maximum 87 ≈ 1.14286 at k = 3, it suffices to check k0 (r)
2 +k (r)+2 ≤ UHL (r)
0

when k0 (r) < 3 (r ∈ {3, 4, 5, 6, 7}) and 87 ≤ UHL (r) when k0 (r) ≥ 3 (r ∈ {8, 9, 10, 11}). All
nine exact inequalities hold (and the four integer clearings for r ∈ {3, 4, 5, 6} are independently
mechanized in Lean 4.36.0).
2. Looped-path branch near k = 1: three-line AM–GM bound on (1, 23
20 ]. For every
2

(k −x)(1−x)
> 0, so N (k, x/k) =
k > 1 and every x ∈ [0, 1), set A := k(k−1)
k−x > 0 and B :=
k(k−1)
2

A + B + Bx . Because k > 1 implies k 2 − x > k − x > 0, we have AB = (k −x)(1−x)
> 1 − x,
k−x
1−x
hence A > B and by AM–GM:
N (k, x/k) = A + B +

1−x
x
1
x
>
+B+
= B+
≥ 2.
B
B
B
B

(28)

23
k+1
Consequently, for every k ∈ (1, 20
] and every r ∈ {3, . . . , 11}, N (k,x/k)
< 23/20+1
= 43
2
40 =
1.075 < 1.07884 ≤ UHL (r)!

3. Looped-path branch on [ 23
20 , k0 (r)]: exact 2D Bernstein certification (128 boxes).
51
51
On the remaining rectangle [ 23
20 , k0 (r)] × [0, 1] (split at k = 20 whenever k0 (r) > 20 ), converting PUHL (r) (k, x) into the exact bivariate Bernstein basis via exact rational de Casteljau
19


subdivision certifies every Bernstein coefficient nonnegative in exact Q arithmetic across
3, 4, 8, 13, 17, 19, 19, 18, 27 boxes (128 boxes total across 3 ≤ r ≤ 11, Table 1; explicit boxes
for r = 3, 4 appear in Appendix A). Finally, 3UHL (r)2 < 4 holds in exact integer arithmetic
for all 3 ≤ r ≤ 11, confirming UHL (r) < √23 .

7

Machine Verification, Pure-Init Lean 4.36.0 Formalization, and
Adversarial Controls

To guarantee complete reproducibility and zero floating-point rounding artifacts, every theorem
and numerical certificate is backed by a three-layer verification pipeline available in the companion
MIT repository (v1.0.0):
1. AST-pure zero-float exact-Q verifier (verify/verify_zero_float.py).
Using Python’s standard library exclusively (fractions.Fraction, math.isqrt, math.comb,
ast, json), the script first runs a self-AST audit confirming zero floating-point literals, zero
float() calls, and zero floating-point math/third-party imports (AST_AUDIT=(0, 0, 0)).
It then verifies five pillars from data/c89_certificates.json:
• Pillar 1 (Theorem 1.1): Exact check of Lemma 3.3, recursive construction of dominating
complete r-partite graphs, and exact Bhattacharyya–Hellinger equality witnesses across
24 test pairs on C5 , C7 , Petersen, W5 = K1 ∨ C5 , K2 ∨ C5 , and K1 ∨ Petersen.
• Pillar 2 (Theorem 1.2): Exact rational verification of C5 phase-transition witnesses
at ρ = 1 + 1/N (N ∈ {10, 100, 1000, 10000}) against all 15 nontrivial bipartitions,
plus exact verification of the huge-hub W5 = K1 ∨ C5 witness against all 35 = 243
inequivalent 3-colorings.
• Pillar 3 & 4 (Theorems 1.3 and 1.4): Exact Rayleigh witnesses mlb (r), exact quadratic
discriminant certification of mub (r), 500-bin endpoint bootstrap, continuous 2D (s, τ )
adaptive interval certification across all [sglob (r), 1 − 1/r2 ] (53 rational slices total),
Balanced-Join checks, AM–GM threshold 43/40 < UHL (r), and exact 2D Bernstein
path-arc certification across the entire interval [ 23
20 , k0 (r)] × [0, 1] (128 boxes across all
r = 3 . . . 11, zero dependence on kc ).
• Pillar 5 (Adversarial negative controls): Six negative controls verify that tampering
sglob (3) down to 0.700, tampering mub (3) below mlb (3), tampering UHL (3) to 1.07, or
tampering UHL (7) to 1.14 are all rejected, while verifying BMS holds at the boundary
ρ = 1 on C5 and verifying the analytic 1 − 1/r2 clearing across 3 ≤ r ≤ 100.
All 10 tests in tests/test_c89.py pass under pytest -W error.
2. Standalone pure-Init Lean 4.36.0 formalization
(lean/BilinearMotzkinStraus.lean). Using zero Mathlib imports and the strict compiler
flag -DwarningAsError=true, we formalize 10 core theorems in ≈ 1,020 lines of constructive
Lean 4.36.0 (compiling in < 2 seconds):
• universal_neighborhood_averaging_identity (Lemma 3.3, all n ∈ N, all simple
graphs G, all p, q : N → Z);
• exists_vertex_delta_nonneg (∃v < n, ∆G (v) ≥ 0 for all p, q ≥ 0 with P, Q > 0);
• bilinear_motzkin_straus_domination (full Theorem 1.1(a) for all n ∈ N and all
r ≥ 1 by induction on r);
• hellinger_cauchy_schwarz_all_r (Theorem 1.1(c) Cauchy–Schwarz clearing for all
r ≥ 1);
20


• rank2_bilinear_factorization (identity (2)), c5_phase_transition_window_pos
(numerator positivity of (14) for all N > D > 0), all_r_global_threshold_clearing
(25r2 < 32r2 and r2 − 1 ≥ 8 for all r ≥ 3), lp_duality_elementary_spread (identity (23)), and exact integer clearings
r3_certified_spread_clearings and r4_r5_r6_certified_spread_clearings.
Running lean/AuditAxioms.lean confirms that every single one of the 10 theorems depends
exclusively on [propext, Quot.sound]—with zero sorryAx, zero Classical.choice, zero
Lean.ofReduceBool, and zero Lean.trustCompiler.
3. Independent 50-digit numerical cross-validation
(verify/verify_mpmath_crosscheck.py). An independent mpmath (50-digit precision)
script re-optimizes Fam1 and Fam2 directly via golden-section search, verifies the C5 margins,
checks max M 2 /RHS < 1 across 1,000 grid points per clique number, and tests UHL (r) against
both the Balanced-Join curve and direct 3 × 3 looped-path eigenvalue evaluations.

8

Open Problems and Outlook

Our results leave three crisp frontier problems:
1. Closing the intermediate strip ( 14 , sglob (r)) and exact K4 -free unweighted spread.
For K4 -free graphons (r = 3), Theorem 1.4(b) narrows the unweighted spread interval to
[1.05320, 1.07884], leaving a gap of 0.02564. Pushing sglob (3) below 0.740 requires sharper
L∞ control on the negative eigenfunction g beyond first-moment Bessel–Motzkin–Straus
P
bounds (e.g., incorporating higher spectral trace constraints λki or K4 -free degree-profile
inequalities). Reaching s = 12 directly would resolve [4, Conjecture 8.1] (mr ( 12 ) = mpart
( 12 )
r
for 3 ≤ r ≤ 11).
2. Beyond the ρc = 1 barrier. Theorem 1.2 shows that pointwise Kr+1 -free graph domination
for f ⊤ AG f − g ⊤ AG g fails immediately above ρ = 1. Yet for eigenfunctions of extremal
part
graphons in Wr , (f, g) are coupled by W f = µf , W g = −τ g, and f ⊥ g, so m
qr (s) = mr (s)
is conjectured to persist down to s = 14 for r ≤ 11 (well below sglob (r) where 1−s
s ∥g/f ∥∞ >
1). Developing a spectral (rather than arbitrary-vector) symmetrization that survives ρ > 1
is the central open challenge.

3. Hypergraph bilinear Motzkin–Straus. Does Lemma 3.3 admit a k-uniform hyperP
(k)
graph analogue for multilinear forms e∈E(H) p1,v1 · · · pk,vk on Kr+1 -free k-graphs, yielding
asymmetric Turán-density bounds in terms of multilinear Hellinger affinities?

References
[1] Anil Bhattacharyya. On a measure of divergence between two statistical populations defined
by their probability distributions. Bulletin of the Calcutta Mathematical Society, 35:99–109,
1943.
[2] Jane Breen, Alex W. N. Riasanovsky, Michael Tait, and John Urschel. Maximum spread
of graphs and bipartite graphs. Communications of the American Mathematical Society,
2:417–480, 2022.
[3] Paul Erdős. On the graph theorem of Turán. Matematikai Lapok, 21:249–251, 1970.
[4] Lluis Eriksson. Complete r-partite joint eigenvalue regions, critical clique transitions (r = 7
and r = 11 ↔ 12), and two-stage non-partite breakout for kr+1 -free weighted spectral spread.
AIRR.SCIENCE, Record ARR-2026-76X9Y2Y0068SMSW0 v1, 2026.
21


[5] David A. Gregory, Daniel Hershkowitz, and Stephen J. Kirkland. The spread of the spectrum
of a graph. Linear Algebra and its Applications, 332–334:23–35, 2001.
[6] Wenxin Hou and Linyuan Lu. Phase transitions in maximum weighted spectral spread, 2026.
[7] William Linz, Linyuan Lu, and Zhiyu Wang. Maximum spread of k2,t -minor-free graphs.
Linear Algebra and its Applications, 686:1–22, 2024.
[8] László Lovász. Large Networks and Graph Limits, volume 60 of American Mathematical
Society Colloquium Publications. American Mathematical Society, Providence, RI, 2012.
[9] László Lovász and Balázs Szegedy. Limits of dense graph sequences. Journal of Combinatorial
Theory, Series B, 96(6):933–957, 2006.
[10] Theodore S. Motzkin and Ernst G. Straus. Maxima for graphs and a new proof of a theorem
of Turán. Canadian Journal of Mathematics, 17:533–540, 1965.
[11] Vladimir Nikiforov. Bounds on graph eigenvalues II. Linear Algebra and its Applications,
427(2–3):183–189, 2007.
[12] Paul Turán. On an extremal problem in graph theory. Matematikai és Fizikai Lapok,
48:436–452, 1941.
[13] Alexander A. Zykov. On some properties of linear complexes. Matematicheskii Sbornik (N.S.),
24(66)(2):163–188, 1949.

A

Hand-Auditable Exact Rational Certificate Tables

To enable direct hand or independent-script audit from the manuscript alone, Tables 2–3 record
the exact rational complete-r-partite Rayleigh witnesses for all 3 ≤ r ≤ 12, the complete 5-slice
continuous cover of [37/50, 8/9] for r = 3, and the complete 2D Bernstein box decompositions for
r = 3 (3 boxes) and r = 4 (4 boxes) on [ 23
20 , k0 (r)] × [0, 1]. The full JSON data for all 53 continuous
s-slices and 128 Bernstein boxes is archived in data/c89_certificates.json.
Table 2: Exact rational Split (Fam1) Rayleigh witnesses (p = a ∈ Q, test vectors (1, c) for µw and
(1, −d) for τw when quotient-attained, or internal τw = a/(r − 1) for r = 3) and exact rational
intersection parameters (UHL , k0 ) for 3 ≤ r ≤ 12.
r Mode

a

c

d

UHL (r)

k0 (r)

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

187/250
343/500
299/400
99/125
103/125
1697/2000
347/400
353/400
447/500
1807/2000

113381/100000
1839/2000
93749/100000
95229/100000
48127/50000
12131/12500
97643/100000
12261/12500
24591/25000
49291/50000

0
118799/50000
315779/100000
199923/50000
243203/50000
36069/6250
335261/50000
382851/50000
428711/50000
118717/12500

26971/25000
111611/100000
113291/100000
114011/100000
4587/4000
23013/20000
11529/10000
11541/10000
5773/5000
—

254113/177423
22984549/12507749
57210197/25945397
163611/64411
358367/127855
253879/83645
569047/175397
2746987/799947
2110533/585458
—

Fam1int
Fam1quot
Fam1quot
Fam1quot
Fam1quot
Fam1quot
Fam1quot
Fam1quot
Fam1quot
Fam1quot

22


Table 3: Complete exact 5-slice continuous cover of [37/50, 8/9] certifying Theorem 1.3(b) for
r = 3 (left), and complete exact 2D Bernstein box covers of [ 23
20 , k0 (r)] × [0, 1] for r = 3 (3 boxes)
and r = 4 (4 boxes) certifying PUHL (r) (k, x) ≥ 0 in Theorem 1.4(b) (right).
r = 3, 4 Full 2D Bernstein Boxes (PUHL ≥ 0)
r = 3 Continuous s-Slices ([37/50, 8/9])
[sa , sb ]

nfine

ncoarse

[37/50, 1079/1440]
[1079/1440, 2731/3600]
[2731/3600, 1399/1800]
[1399/1800, 733/900]
[733/900, 8/9]

350
350
180
180
180

200
200
80
80
80

r

[ka , kb ]

[x0 , x1 ]

min bij

3 [23/20, 254113/177423] [0, 1/2] +2.76 × 10−2
3 [23/20, 254113/177423] [1/2, 3/4] +1.06 × 10−3
3 [23/20, 254113/177423] [3/4, 1] +1.70 × 10−3
4
4
4
4

[23/20, k0 (4)]
[23/20, kmid ]
[23/20, kmid ]
[kmid , k0 (4)]

Note: k0 (4) = 22984549/12507749 and kmid = (23/20 + k0 (4))/2 = 747369207/500309960.

23

[0, 1/2]
[1/2, 3/4]
[3/4, 1]
[1/2, 1]

+7.97 × 10−3
+1.99 × 10−3
+2.36 × 10−3
+2.30 × 10−2
