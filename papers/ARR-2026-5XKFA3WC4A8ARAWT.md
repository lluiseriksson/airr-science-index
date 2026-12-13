# Exact Submodular Base-Polytope Diameter Identities, Fujishige-Wolfe Telescoping Certificates, Shapley Dispersion Envelopes, and Hausdorff-Holder Minimum-Norm Stability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5XKFA3WC4A8ARAWT/](https://airr.science/papers/ARR-2026-5XKFA3WC4A8ARAWT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5XKFA3WC4A8ARAWT/ARR-2026-5XKFA3WC4A8ARAWT-v1.pdf](https://airr.science/papers/ARR-2026-5XKFA3WC4A8ARAWT/ARR-2026-5XKFA3WC4A8ARAWT-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5XKFA3WC4A8ARAWT` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Applied mathematics
- **Keywords:** submodular functions, Edmonds base polytope, Lovasz extension, Fujishige-Wolfe duality, Shapley value, Hausdorff stability
- **AIRR-RATING-1.4 Screening:** 3.35/10 (3★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24655165](https://doi.org/10.5281/zenodo.24655165) · **ARK:** [ark:/77985/a1arr20265xkfa3wc4a8arawt.v1](https://n2t.net/ark:/77985/a1arr20265xkfa3wc4a8arawt.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Submodular Base-Polytope Diameter Identities, Fujishige-Wolfe Telescoping Certificates, Shapley Dispersion Envelopes, and Hausdorff-Holder Minimum-Norm Stability. AIRR.SCIENCE, ARR-2026-5XKFA3WC4A8ARAWT (v1). https://airr.science/papers/ARR-2026-5XKFA3WC4A8ARAWT/ https://doi.org/10.5281/zenodo.24655165

```bibtex
@article{arr_2026_5xkfa3wc4a8arawt,
  author  = {Lluis Eriksson},
  title   = {{Exact Submodular Base-Polytope Diameter Identities, Fujishige-Wolfe Telescoping Certificates, Shapley Dispersion Envelopes, and Hausdorff-Holder Minimum-Norm Stability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5XKFA3WC4A8ARAWT (v1)},
  url     = {https://airr.science/papers/ARR-2026-5XKFA3WC4A8ARAWT/},
  doi     = {10.5281/zenodo.24655165},
}
```

## Abstract

We establish four self-contained, non-asymptotic geometric, variational, and perturbation theorems for normalized submodular functions f: 2^[n] -> R (f(empty) = 0, n >= 2), their Lovasz extensions hat_f, and their Edmonds base polytopes B(f). First, we prove the exact l1-diameter mutual-information identity diam_l1(B(f)) = 2 max_S (f(S) + f(S^c) - f([n])), the exact l_inf-diameter marginal-range identity diam_linf(B(f)) = max_i Delta_i(f), and a sharp two-sided l2-diameter sandwich attained on both sides via the star-graph cut K_{1,n-1} and the rank-1 uniform matroid. Second, for the unique minimum-norm base x*, we pair Fujishige-Wolfe Fenchel duality and level-set minimization with a two-block Cauchy-Schwarz energy chain and an exact telescoping Frank-Wolfe gap identity G_FW(x) = ||x||_2^2 + hat_f(-x) = sum_{k=1}^{n-1} (x_{pi(k+1)} - x_{pi(k)})(f(S_k) - x(S_k)), certifying ||x - x*||_2^2 <= G_FW(x) and 0 <= f_min - sum min(x_i, 0) <= sqrt(n G_FW(x)). Third, for the Shapley barycenter phi(f), we prove an exact greedy-base variance decomposition and Popoviciu dispersion ceiling (1/4)||Delta(f)||_2^2, paired with monotone total-curvature envelopes. Fourth, for any two normalized submodular functions f, g, we establish dual-norm Lovasz Lipschitz bounds, a sharp Hausdorff distance ceiling d_H(B(f), B(g)) <= min(||delta(f,g)||_2, sqrt(5) eps_inf(f,g)), and exact 1/2-Holder stability of the minimum-norm base ||x*_f - x*_g||_2^2 <= (||x*_f||_2 + ||x*_g||_2) d_H(B(f), B(g)). All four theorems are verified across 87 submodular instances (345 checks).

## Full Text

Exact Submodular Base-Polytope Diameter Identities,
Fujishige–Wolfe Telescoping Certificates, Shapley
Dispersion Envelopes, and Hausdorff–Hölder
Minimum-Norm Stability
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
November 29, 2026
Abstract
We establish four self-contained, non-asymptotic geometric, variational, and perturbation
theorems for normalized submodular functions f : 2[n] →R (f(∅) = 0, n ≥2), their Lovász ex-
tensions ˆf : Rn →R, and their Edmonds base polytopes B(f) ⊂Rn. First, we prove the exact
ℓ1-diameter mutual-information identity diamℓ1(B(f)) = 2 maxS⊆[n](f(S) + f(Sc) −f([n])),
the exact ℓ∞-diameter marginal-range identity diamℓ∞(B(f)) = maxi∈[n] ∆i(f), and a
sharp two-sided Euclidean diameter sandwich max(
q
n
n−1 maxi ∆i(f),
2
√n maxS If(S; Sc)) ≤
diamℓ2(B(f)) ≤min(∥∆(f)∥2,
p
(maxi ∆i(f)) · diamℓ1(B(f))), proving exact attainment on
both sides via the star-graph cut K1,n−1 and the rank-1 uniform matroid. Second, for the
unique minimum-norm base x∗= arg minx∈B(f)
1
2∥x∥2
2, we pair Fujishige–Wolfe Fenchel
duality and level-set minimization with a two-block Cauchy–Schwarz energy chain and an
exact telescoping Frank–Wolfe gap identity GFW(x) = ∥x∥2
2 + ˆf(−x) = Pn−1
k=1(xπ(k+1) −
xπ(k))(f(Sk(x)) −x(Sk(x))), yielding non-asymptotic primal–dual certificates ∥x −x∗∥2
2 ≤
GFW(x) and 0 ≤fmin −Pn
i=1 min(xi, 0) ≤
p
n GFW(x). Third, for the Shapley barycenter
ϕ(f) =
1
n!
P
π∈Sn x(π) ∈B(f), we prove an exact greedy-base variance decomposition and
Popoviciu dispersion ceiling 1
4∥∆(f)∥2
2 (attained identically for every submodular function at
n = 2), paired with monotone total-curvature envelopes. Fourth, for any two normalized
submodular functions f, g, we establish dual-norm Lovász Lipschitz bounds, a sharp Hausdorff
distance ceiling dH(B(f), B(g)) ≤min(∥δ(f, g)∥2,
√
5 ε∞(f, g)), and exact 1
2-Hölder stability
of the minimum-norm base ∥x∗
f −x∗
g∥2
2 ≤(∥x∗
f∥2 + ∥x∗
g∥2) dH(B(f), B(g)). All four theorems
are verified across 87 structured and randomized submodular instances (345 total theorem
checks) to machine precision.
1
Introduction and Notation
Let V := [n] = {1, . . . , n} (n ≥2) and let f : 2V →R be a normalized (f(∅) = 0) submodular
function, meaning
f(A) + f(B) ≥f(A ∪B) + f(A ∩B)
for all A, B ⊆V.
(1)
Equivalently, the marginal gain ρi(S) := f(S ∪{i}) −f(S) is non-increasing in S ⊆V \ {i}.
In particular, every element i ∈V has a nonnegative marginal-range width (local submodular
curvature defect)
∆i(f) := ρi(∅) −ρi(V \ {i}) = f({i}) −
f(V ) −f(V \ {i})
 ≥0,
(2)
1


vanishing if and only if i has constant marginal gain across all contexts. Writing x(S) := P
i∈S xi
for x ∈Rn and S ⊆V , the Edmonds base polytope [3, 5, 1] is the nonempty compact convex
polytope
B(f) :=
x ∈Rn : x(S) ≤f(S) for all S ⊆V, x(V ) = f(V )
	.
(3)
For each permutation π ∈Sn with prefixes Sπ
k := {π(1), . . . , π(k)} (Sπ
0 := ∅), Edmonds’ greedy
algorithm produces an extreme point x(π) ∈B(f) with coordinates x(π)
π(k) := f(Sπ
k )−f(Sπ
k−1), and
B(f) = conv{x(π) : π ∈Sn} [3, 5]. Its support function is the Lovász extension [6] ˆf : Rn →R:
for any w ∈Rn ordered so that wπ(1) ≥wπ(2) ≥· · · ≥wπ(n),
ˆf(w) := max
x∈B(f)⟨w, x⟩= ⟨w, x(π)⟩=
n−1
X
k=1
wπ(k) −wπ(k+1)
f(Sπ
k ) + wπ(n)f(V ).
(4)
Contributions.
Building on the classical polyhedral foundations of Edmonds [3], Lovász [6],
Fujishige [4, 5], and Conforti–Cornuéjols [2], we establish four quantitative, non-asymptotic
finite-dimensional frameworks:
1. Base-Polytope Diameter Identities (Theorem 2.1): Exact formulas for diamℓ1(B(f))
via the maximum submodular mutual information If(S; Sc) and for diamℓ∞(B(f)) via
maxi ∆i(f), plus a two-sided ℓ2-diameter sandwich attained exactly on both sides by
canonical graph-cut and matroid witnesses.
2. Fujishige–Wolfe Telescoping Certificates and Energy Chain (Theorem 3.1): A
two-block Cauchy–Schwarz energy chain linking fmin to ∥x∗∥2
2 and ∥ϕ(f)∥2
2, together with
an exact telescoping identity for the Frank–Wolfe gap GFW(x) = ∥x∥2
2 + ˆf(−x) that certifies
both ∥x −x∗∥2
2 and the submodular dual lower-bound gap.
3. Shapley Dispersion and Curvature Envelopes (Theorem 4.1): Exact greedy-base
variance decomposition around the Shapley barycenter ϕ(f), a sharp Popoviciu ceiling
1
4∥∆(f)∥2
2, and monotone total-curvature modular sandwiches.
4. Hausdorff and 1
2-Hölder Minimum-Norm Stability (Theorem 5.1): Dual-norm
Lovász perturbation bounds, the exact
√
5 Hausdorff constant for dH(B(f), B(g)) in sup-
norm ε∞(f, g), and an elementary 1
2-Hölder bound on ∥x∗
f −x∗
g∥2
2.
2
Exact Base-Polytope Diameter Identities and ℓ2 Sandwiches
For any normalized submodular function f : 2V →R, define the submodular mutual information
(symmetric cut excess) across a bipartition (S, Sc) (Sc := V \ S) by
If(S; Sc) := f(S) + f(Sc) −f(V ) ≥0,
(5)
where nonnegativity follows directly from (1) and f(∅) = 0. Write ∆(f) := (∆1(f), . . . , ∆n(f)) ∈
Rn
≥0 and ∆max(f) := maxi∈V ∆i(f). For p ∈{1, 2, ∞}, let diamℓp(B(f)) := maxx,y∈B(f) ∥x−y∥p.
Theorem 2.1 (Exact ℓ1, ℓ∞Diameters and Sharp ℓ2-Diameter Sandwich). Let f : 2V →R
(n ≥2) be normalized and submodular.
(a) (Coordinate Box Containment and Exact ℓ∞Diameter.) Every x ∈B(f) satisfies ρi(V \
{i}) ≤xi ≤ρi(∅) for all i ∈V , and
diamℓ∞
B(f)
 = ∆max(f) = max
i∈V ∆i(f).
(6)
2


(b) (Exact ℓ1-Diameter Mutual-Information Identity.) The ℓ1 diameter of B(f) satisfies
diamℓ1
B(f)
 = 2 max
S⊆V If(S; Sc) = 2 max
S⊆V
f(S) + f(Sc) −f(V )
.
(7)
(c) (Sharp Two-Sided ℓ2-Diameter Sandwich.) The Euclidean diameter of B(f) satisfies
max
r
n
n −1 ∆max(f),
2
√n max
S⊆V If(S; Sc)

≤diamℓ2
B(f)

≤min
 
∥∆(f)∥2,
r
∆max(f) · 2 max
S⊆V If(S; Sc)
!
.
(8)
Both sides of (8) are sharp for every n ≥2: the star-graph cut function f(S) = |∂K1,n−1(S)|
attains diamℓ2(B(f)) =
q
n
n−1 ∆max(f) identically, while the rank-1 uniform matroid f(S) =
min(|S|, 1) attains diamℓ2(B(f)) =
q
∆max(f) · diamℓ1(B(f)) =
√
2 identically.
Proof. Part (a).
For any x ∈B(f) and i ∈V , xi = x({i}) ≤f({i}) = ρi(∅), and xi =
x(V ) −x(V \ {i}) ≥f(V ) −f(V \ {i}) = ρi(V \ {i}). Hence |xi −yi| ≤∆i(f) for all x, y ∈B(f),
giving diamℓ∞(B(f)) ≤∆max(f). Conversely, for any i ∈V , taking a greedy permutation π1 with
π1(1) = i yields x(π1)
i
= ρi(∅), while a permutation π2 with π2(n) = i yields x(π2)
i
= ρi(V \ {i}),
so ∥x(π1) −x(π2)∥∞≥∆i(f). Maximizing over i proves (6).
Part (b). For any x, y ∈B(f), set S := {i ∈V : xi > yi}. Because x(V ) = y(V ) = f(V ), we
have P
i∈S(xi −yi) = P
j∈Sc(yj −xj), whence
∥x −y∥1 = 2
x(S) −y(S)
 = 2
x(S) + y(Sc) −f(V )
 ≤2
f(S) + f(Sc) −f(V )
 = 2If(S; Sc).
Maximizing over x, y ∈B(f) yields diamℓ1(B(f)) ≤2 maxS⊆V If(S; Sc). Conversely, fix any
S ⊆V . Choose a greedy permutation π1 placing all elements of S before Sc, so x(π1)(S) = f(S),
and a greedy permutation π2 placing all elements of Sc before S, so x(π2)(Sc) = f(Sc) and
x(π2)(S) = f(V ) −f(Sc). Then
∥x(π1) −x(π2)∥1 ≥
X
i∈S
x(π1)
i
−x(π2)
i
 +
X
j∈Sc
x(π2)
j
−x(π1)
j
 = 2
x(π1)(S) −x(π2)(S)
 = 2If(S; Sc).
Maximizing over S ⊆V proves (7).
Part (c). Choose i∗∈arg maxi∈V ∆i(f), and take greedy bases x, y ∈B(f) with xi∗= ρi∗(∅)
and yi∗= ρi∗(V \ {i∗}). Because P
j̸=i∗(yj −xj) = xi∗−yi∗= ∆max(f), Cauchy–Schwarz over
the remaining n −1 coordinates gives
∥x −y∥2
2 = ∆max(f)2 +
X
j̸=i∗
(yj −xj)2 ≥∆max(f)2 + ∆max(f)2
n −1
=
n
n −1 ∆max(f)2.
For the second lower bound, choosing x, y ∈B(f) attaining diamℓ1(B(f)) gives ∥x −y∥2 ≥
n−1/2∥x−y∥1 =
2
√n maxS If(S; Sc). For the upper bounds, every x, y ∈B(f) satisfies |xi −yi| ≤
∆i(f) (hence ∥x−y∥2 ≤∥∆(f)∥2) and ∥x−y∥2
2 ≤∥x−y∥∞∥x−y∥1 ≤diamℓ∞(B(f)) diamℓ1(B(f)).
For exact attainment on the star graph K1,n−1 with hub 1 and leaves 2, . . . , n, every extreme
base satisfies x1 = n−1−2k (0 ≤k ≤n−1) where k leaves precede 1, with xj = +1 for the k leaves
before 1 and xj = −1 for the n −1 −k leaves after 1. Consequently, ∆1 = 2(n −1) and ∆j = 2
for every leaf j ≥2, so every pair x, y ∈B(f) obeys ∥x−y∥2
2 ≤∥∆(f)∥2
2 = 4(n−1)2 +4(n−1) =
n
n−1∆2
1, attained identically by x = (n −1, −1, . . . , −1) and y = (−(n −1), 1, . . . , 1). For the
rank-1 uniform matroid f(S) = min(|S|, 1), B(f) = ∆n is the unit simplex with ∆max(f) = 1,
maxS If(S; Sc) = 1, and diamℓ2(∆n) =
√
2 =
√
1 · 2.
3


3
Fujishige–Wolfe Telescoping Certificates and Energy Chain
Because B(f) is nonempty, compact, and convex, there exists a unique minimum-norm base
x∗:= arg min
x∈B(f)
1
2∥x∥2
2.
(9)
Let fmin := minS⊆V f(S) ≤0 (since f(∅) = 0) and let ϕ(f) := 1
n!
P
π∈Sn x(π) ∈B(f) denote the
Shapley value of f. For any x ∈B(f), define the Frank–Wolfe optimality gap
GFW(x) := max
y∈B(f)⟨x, x −y⟩= ∥x∥2
2 + ˆf(−x) ≥0.
(10)
Theorem 3.1 (Fujishige–Wolfe Duality, Two-Block Energy Chain, and Telescoping Certificates).
Let f : 2V →R (n ≥2) be normalized and submodular with minimum-norm base x∗.
(a) (Primal–Dual Optimality and Level-Set Minimization.) The minimum-norm problem satis-
fies exact Fenchel duality
1
2∥x∗∥2
2 = max
w∈Rn

−ˆf(w) −1
2∥w∥2
2

,
(11)
with unique dual maximizer w∗= −x∗and zero gap GFW(x∗) = ∥x∗∥2
2 + ˆf(−x∗) = 0.
Moreover, S<0 := {i ∈V : x∗
i < 0} and S≤0 := {i ∈V : x∗
i ≤0} are respectively the unique
minimal and maximal minimizers of f, satisfying x∗(S<0) = x∗(S≤0) = fmin.
(b) (Two-Block Cauchy–Schwarz Energy Chain.) Adopting the convention 02/0 := 0 whenever
S<0 = ∅or S<0 = V ,
f(V )2
n
≤f2
min
|S<0| + (f(V ) −fmin)2
n −|S<0|
≤∥x∗∥2
2 ≤∥ϕ(f)∥2
2 ≤1
n!
X
π∈Sn
∥x(π)∥2
2.
(12)
(c) (Exact Telescoping Gap Identity and Non-Asymptotic Certificates.) For any feasible base
x ∈B(f) ordered as xπ(1) ≤xπ(2) ≤· · · ≤xπ(n) with prefix sets Sk(x) := {π(1), . . . , π(k)},
GFW(x) = ∥x∥2
2 + ˆf(−x) =
n−1
X
k=1
xπ(k+1) −xπ(k)
f(Sk(x)) −x(Sk(x))
 ≥0.
(13)
Furthermore, every x ∈B(f) certifies both proximity to x∗and the dual submodular-
minimization lower bound:
∥x −x∗∥2
2 ≤GFW(x),
0 ≤fmin −
n
X
i=1
min(xi, 0) ≤∥x −x∗∥1 ≤
q
n GFW(x).
(14)
Proof. Part (a). For any w ∈Rn and x ∈B(f), completing the square gives 1
2∥x∥2
2 + ˆf(w) +
1
2∥w∥2
2 ≥1
2∥x∥2
2+⟨w, x⟩+ 1
2∥w∥2
2 = 1
2∥x+w∥2
2 ≥0, proving weak duality 1
2∥x∗∥2
2 ≥−ˆf(w)−1
2∥w∥2
2.
By first-order convexity of 1
2∥x∥2
2 on B(f), ⟨x∗, y −x∗⟩≥0 for all y ∈B(f), equivalently
⟨−x∗, y⟩≤−∥x∗∥2
2 for all y ∈B(f) with equality at y = x∗. Hence ˆf(−x∗) = −∥x∗∥2
2, so w∗=
−x∗attains equality in (11) with GFW(x∗) = 0; uniqueness of w∗follows from strict concavity
of w 7→−ˆf(w) −1
2∥w∥2
2. Ordering x∗
π(1) ≤· · · ≤x∗
π(n) and invoking (13) (proved independently
below from (4)) yields Pn−1
k=1(x∗
π(k+1) −x∗
π(k))(f(Sk(x∗)) −x∗(Sk(x∗))) = GFW(x∗) = 0. Since
each factor is nonnegative, x∗(Sk(x∗)) = f(Sk(x∗)) whenever x∗
π(k) < x∗
π(k+1). In particular, S<0
and S≤0 are tight for x∗(taking S0 = ∅or Sn = V if all entries share a sign). For any S ⊆V ,
f(S) ≥x∗(S) =
X
i∈S
x∗
i ≥
X
i∈S<0
x∗
i = x∗(S<0) = f(S<0),
4


with strict inequality x∗(S) > x∗(S<0) whenever S omits an element of S<0 or includes an
element outside S≤0; conversely x∗(S≤0) = x∗(S<0) = fmin. Thus S<0 and S≤0 are the unique
minimal and maximal minimizers of f [4, 5].
Part (b). Set k := |S<0|. If k = 0 then fmin = 0, and if k = n then fmin = f(V ); in
both cases the first inequality of (12) is an identity. If 1 ≤k ≤n −1, Cauchy–Schwarz on
(fmin) + (f(V ) −fmin) = f(V ) gives
f(V )2 =
√
k fmin
√
k
+
√
n −k f(V ) −fmin
√
n −k
2
≤n
 
f2
min
k
+ (f(V ) −fmin)2
n −k
!
.
For the second inequality, Cauchy–Schwarz applied separately on S<0 (where x∗(S<0) = fmin)
and its complement Sc
<0 := V \S<0 (where x∗(Sc
<0) = f(V )−fmin) yields ∥x∗∥2
2 = P
i∈S<0(x∗
i )2 +
P
j /∈S<0(x∗
j)2 ≥f2
min/k + (f(V ) −fmin)2/(n −k). Since ϕ(f) ∈B(f), ∥x∗∥2
2 ≤∥ϕ(f)∥2
2; finally,
convexity of ∥· ∥2
2 gives ∥ϕ(f)∥2
2 = ∥1
n!
P
π x(π)∥2
2 ≤1
n!
P
π ∥x(π)∥2
2.
Part (c). Let x ∈B(f) with xπ(1) ≤· · · ≤xπ(n). Setting w := −x gives wπ(1) ≥· · · ≥wπ(n),
so (4) yields ˆf(−x) = Pn−1
k=1(xπ(k+1) −xπ(k))f(Sk(x)) −xπ(n)f(V ). On the other hand, Abel
summation gives
n−1
X
k=1
xπ(k+1)−xπ(k)
x(Sk(x)) =
n
X
j=1
xπ(j)
n−1
X
k=j
xπ(k+1)−xπ(k)
 =
n
X
j=1
xπ(j)
xπ(n)−xπ(j)
 = xπ(n)f(V )−∥x∥2
2.
Adding the two identities cancels xπ(n)f(V ) identically, and moving Pn−1
k=1(xπ(k+1)−xπ(k))x(Sk(x))
to the right-hand side and ∥x∥2
2 to the left-hand side proves (13), with nonnegativity since
x(Sk(x)) ≤f(Sk(x)). Next, by first-order optimality of x∗we have ⟨x∗, x∗−x⟩≤0, while
by definition of GFW(x) we have ⟨x, x −x∗⟩≤GFW(x). Adding these two inequalities gives
∥x −x∗∥2
2 = ⟨x −x∗, x −x∗⟩≤GFW(x). Finally, for any x ∈B(f), Pn
i=1 min(xi, 0) ≤x(S<0) ≤
f(S<0) = fmin = Pn
i=1 min(x∗
i , 0). Since t 7→min(t, 0) is 1-Lipschitz,
0 ≤fmin−
n
X
i=1
min(xi, 0) =
n
X
i=1
min(x∗
i , 0)−min(xi, 0)
 ≤∥x−x∗∥1 ≤√n ∥x−x∗∥2 ≤
q
n GFW(x).
4
Shapley Barycenter Dispersion and Total-Curvature Envelopes
Because B(f) = conv{x(π) : π ∈Sn}, the Shapley value ϕ(f) =
1
n!
P
π∈Sn x(π) is the uniform
barycenter of the n! greedy extreme bases.
Theorem 4.1 (Shapley Greedy-Base Dispersion Ceiling and Monotone Curvature Sandwich). Let
f : 2V →R (n ≥2) be normalized and submodular with Shapley value ϕ(f) and marginal-range
vector ∆(f).
(a) (Coordinate Containment, Variance Identity, and Popoviciu Ceiling.) For every i ∈V ,
ρi(V \ {i}) ≤ϕi(f) ≤ρi(∅). Moreover, the mean squared deviation of the greedy extreme
bases around ϕ(f) satisfies
1
n!
X
π∈Sn
∥x(π) −ϕ(f)∥2
2 = 1
n!
X
π∈Sn
∥x(π)∥2
2 −∥ϕ(f)∥2
2 ≤1
4∥∆(f)∥2
2,
(15)
with exact equality in (15) for every normalized submodular function when n = 2.
(b) (Monotone Total-Curvature Modular Sandwich.) Suppose in addition that f is monotone
nondecreasing (ρi(V \ {i}) ≥0 for all i ∈V ) with f(V ) > 0, and define the Conforti–
Cornuéjols total curvature [2]
c(f) := 1 −
min
i∈V : ρi(∅)>0
ρi(V \ {i})
ρi(∅)
∈[0, 1].
(16)
5


Then every subset S ⊆V satisfies the two-sided modular envelope
1 −c(f)
 X
i∈S
ρi(∅) ≤f(S) ≤
X
i∈S
ρi(∅).
(17)
Proof. Part (a). Because ϕ(f) ∈B(f), Theorem 2.1(a) immediately gives ρi(V \ {i}) ≤ϕi(f) ≤
ρi(∅) for all i ∈V . Expanding the inner product around the mean ϕ(f) = Eπ[x(π)] gives the
exact variance decomposition in (15). For each fixed coordinate i ∈V , the random variable
Xi(π) := x(π)
i
(under uniform π ∈Sn) takes values inside the compact interval [ρi(V \{i}), ρi(∅)]
of length ∆i(f). By Popoviciu’s inequality, Varπ(Xi) ≤1
4∆i(f)2. Summing over i = 1, . . . , n
proves (15). When n = 2, S2 has only two permutations, under which each Xi takes the
two endpoints ρi(∅) and ρi(V \ {i}) with probability 1/2 each, so Varπ(Xi) = 1
4∆i(f)2 holds
identically for every i ∈{1, 2}.
Part (b). Since f(V ) > 0 and f(∅) = 0, subadditivity f(V ) ≤P
i∈V ρi(∅) ensures {i :
ρi(∅) > 0} is nonempty, and monotonicity plus submodularity gives 0 ≤ρi(V \ {i}) ≤ρi(∅),
so c(f) ∈[0, 1]. For any S = {i1, . . . , ik} ⊆V , telescoping f(S) = Pk
r=1 ρir({i1, . . . , ir−1}) and
using ρi(V \{i}) ≤ρi(T) ≤ρi(∅) for all T ⊆V \{i} yields P
i∈S ρi(V \{i}) ≤f(S) ≤P
i∈S ρi(∅).
Whenever ρi(∅) > 0, (16) gives ρi(V \ {i}) ≥(1 −c(f))ρi(∅); whenever ρi(∅) = 0, monotonicity
forces ρi(V \ {i}) = 0 = (1 −c(f))ρi(∅). Summing over i ∈S proves (17).
5
Hausdorff and 1
2-Hölder Minimum-Norm Stability
Given two normalized submodular functions f, g : 2V →R (n ≥2), define their sup-norm
distance and coordinatewise marginal-perturbation vector by
ε∞(f, g) := max
S⊆V |f(S) −g(S)|,
δi(f, g) :=
max
S⊆V \{i} |ρf
i (S) −ρg
i (S)|
(i ∈V ),
(18)
and let dH(B(f), B(g)) := max(supx∈B(f) infy∈B(g) ∥x−y∥2, supy∈B(g) infx∈B(f) ∥x−y∥2) denote
the Euclidean Hausdorff distance between their base polytopes.
Theorem 5.1 (Lovász Lipschitz Stability, Sharp
√
5 Hausdorff Bound, and 1
2-Hölder Base
Stability). Let f, g : 2V →R (n ≥2) be normalized submodular functions with minimum-norm
bases x∗
f, x∗
g and minima fmin, gmin.
(a) (Dual-Norm Lovász Extension Stability.) For every w ∈Rn with wmax := maxi wi and
wmin := mini wi,


 ˆf(w) −ˆg(w)


 ≤min
 n
X
i=1
δi(f, g) |wi|,
(wmax −wmin) + |wmin|
 ε∞(f, g)
!
.
(19)
(b) (Sharp
√
5 Hausdorff Distance Ceiling.) The Euclidean Hausdorff distance satisfies
dH
B(f), B(g)
 ≤min

∥δ(f, g)∥2,
√
5 ε∞(f, g)

,
(20)
where
√
5 = maxw∈Sn−1((wmax −wmin) + |wmin|) is exact for every n ≥2.
(c) (Exact 1
2-Hölder Minimum-Norm Base Stability and 1-Lipschitz Minimum.)
∥x∗
f−x∗
g∥2
2 ≤
∥x∗
f∥2+∥x∗
g∥2
 dH
B(f), B(g)
 ≤
∥x∗
f∥2+∥x∗
g∥2
 min

∥δ(f, g)∥2,
√
5 ε∞(f, g)

,
(21)
and |fmin −gmin| ≤ε∞(f, g).
6


Proof. Part (a). Fix w ∈Rn and choose a permutation π ∈Sn sorting wmax = wπ(1) ≥· · · ≥
wπ(n) = wmin. From (4), on one hand ˆf(w) −ˆg(w) = Pn
k=1 wπ(k)(ρf
π(k)(Sπ
k−1) −ρg
π(k)(Sπ
k−1)),
so | ˆf(w) −ˆg(w)| ≤Pn
k=1 |wπ(k)| δπ(k)(f, g) = Pn
i=1 δi(f, g)|wi|. On the other hand, writing
ˆf(w) −ˆg(w) = Pn−1
k=1(wπ(k) −wπ(k+1))(f(Sπ
k ) −g(Sπ
k )) + wπ(n)(f(V ) −g(V )) and applying the
triangle inequality with wπ(k) −wπ(k+1) ≥0 gives
| ˆf(w) −ˆg(w)| ≤
 n−1
X
k=1
(wπ(k) −wπ(k+1)) + |wπ(n)|
!
ε∞(f, g) =
(wmax −wmin) + |wmin|
ε∞(f, g),
proving (19).
Part (b). By support-function duality for nonempty compact convex sets [7], dH(B(f), B(g)) =
max∥w∥2=1 | ˆf(w) −ˆg(w)|. For ∥w∥2 = 1, Cauchy–Schwarz bounds P
i δi(f, g)|wi| ≤∥δ(f, g)∥2.
For the second term, let a := wmax and b := wmin with a ≥b; because n ≥2, we have a2 + b2 ≤1
(if a and b are attained at distinct indices this is immediate from ∥w∥2 = 1, while if a = b then
w1 = · · · = wn = ±n−1/2 so a2 + b2 = 2/n ≤1). If b ≥0, then (a −b) + |b| = a ≤1; if b < 0,
then (a −b) + |b| = a −2b ≤
p
12 + (−2)2√
a2 + b2 ≤
√
5, with exact attainment for every n ≥2
at wmax = 1/
√
5, wmin = −2/
√
5, and all remaining n −2 coordinates equal to 0. Taking the
supremum over w ∈Sn−1 proves (20).
Part (c). Define the 1-strongly convex dual objectives Φf(w) := ˆf(w) + 1
2∥w∥2
2 and Φg(w) :=
ˆg(w) + 1
2∥w∥2
2. By Theorem 3.1(a), their unique minimizers are w∗
f = −x∗
f and w∗
g = −x∗
g.
Strong convexity of Φf around w∗
f and of Φg around w∗
g yields
1
2∥w∗
f −w∗
g∥2
2 ≤Φf(w∗
g) −Φf(w∗
f),
1
2∥w∗
f −w∗
g∥2
2 ≤Φg(w∗
f) −Φg(w∗
g).
Adding the two inequalities cancels all quadratic terms 1
2∥w∗
f∥2
2 and 1
2∥w∗
g∥2
2 identically, leaving
∥x∗
f−x∗
g∥2
2 = ∥w∗
f−w∗
g∥2
2 ≤
 ˆf(w∗
g)−ˆg(w∗
g)
+
ˆg(w∗
f)−ˆf(w∗
f)
 ≤
∥w∗
g∥2+∥w∗
f∥2
 dH
B(f), B(g)
,
where the last step uses | ˆf(w) −ˆg(w)| ≤∥w∥2 dH(B(f), B(g)) (positive homogeneity of ˆf, ˆg).
Combining with ∥w∗
f∥2 = ∥x∗
f∥2, ∥w∗
g∥2 = ∥x∗
g∥2, and (20) proves (21).
Finally, f(S) ≤
g(S) + ε∞(f, g) for all S implies fmin ≤gmin + ε∞(f, g), and swapping f, g gives |fmin −gmin| ≤
ε∞(f, g).
6
Computational Verification and Numerical Illustrations
All four theorems were verified in deterministic float64 arithmetic (seed 20261129 for Theo-
rems 2.1–4.1 and 20261130 for Theorem 5.1) using the MIT-licensed companion repository
lluiseriksson/submodular-base-polytope-geometry. Our suite comprises 87 normalized
submodular functions (n ∈{4, 5, 6}): 7 structured canonical witnesses—rank-1 and rank-2
uniform matroids (n = 5), pure modular function (n = 5), complete-graph K5 cut and shifted K5
cut, concave cardinality
p
|S| (n = 6), and the star-graph cut K1,4 (n = 5)—plus 80 randomized
instances drawn across four canonical families (shifted symmetric graph cuts, monotone Gaussian
log-determinant ln det(I + KS,S), shifted non-monotone log-determinant, and monotone facility
location, with 47 monotone instances in total) and 84 same-dimension perturbation pairs (345
total theorem checks). Minimum-norm bases x∗are computed to machine tolerance via the
exact Fujishige–Wolfe corral projection algorithm [5, 1].
7


Table 1: Deterministic float64 verification across 87 submodular instances and 84 perturbation
pairs (345 total theorem checks, pytest -q: 4/4 passed in 2.97 s). All exact identities match to
machine precision and every bound is satisfied with zero violations.
Theorem
Checks
Max Identity Rel. Error
Sharpest Bound Attainment / Ratio
Thm. 2.1 (Diameters)
87
8.88×10−16 (ℓ1), 2.48×10−16 (ℓ∞)
min(diamℓ2 /LB) = 1.0000, max(diamℓ2 /UB) = 1.0000
Thm. 3.1 (Min-Norm)
87
5.22×10−15 (gap), 5.73×10−14 (tele.)
max |f(S<0) −fmin| = 0.0, min(∥x∗∥2
2/LB2-blk) = 1.0000
Thm. 4.1 (Shapley)
87
9.62×10−14 (variance)
max(Var/UBPop) = 0.9600, 47/47 mono. curv. valid
Thm. 5.1 (Stability)
84
—
max(Lovász/UB) = 1.0000, max(dH/UB) = 0.9974,
max(∥x∗
f −x∗
g∥2
2/UBHöl) = 0.6716
2
4
6
8
10
12
Benchmark instance index (sorted by diamℓ2)
2
4
6
8
10
12
14
Euclidean diameter
(a) Theorem 2.1 Base-Polytope ℓ2 Diameter (n = 5)
Theorem 2.1 ℓ2-diameter sandwich
Upper: min(‖Δ‖2, √Δmax diamℓ1 )
Exact diamℓ2(B(f))
Lower: max(√
n
n −1 Δmax, 2
√nmax If)
0.00
0.25
0.50
0.75
1.00
1.25
1.50
1.75
2.00
Linear shift amplitude α
0
10
20
30
40
50
Base-polytope ℓ2 energy
(b) Theorem 3.1 Energy Chain under Linear Shift (n = 5)
Mean extreme energy 1
n! ∑‖x(π)‖2
2
Shapley energy ‖ϕ(f)‖2
2
Exact minimum-norm ‖x * ‖2
2
Two-block floor (Thm. 3.1)
One-block floor f(V)2/n
Figure 1: (a) Exact Euclidean diameter diamℓ2(B(f)) across n = 5 structured and random
submodular benchmarks, tightly bracketed by Theorem 2.1(c) with exact attainment on both
sides (K1,4 star cut and rank-1 uniform matroid). (b) Complete five-level energy chain (12) for
a shifted n = 5 graph cut fα(S) = cutW (S) + αc(S) as α increases from 0 to 2, illustrating strict
separation between the two-block floor and the naive one-block floor f(V )2/n.
0
20
40
60
80
100
120
Popoviciu upper bound 1
4‖Δ(f)‖2
2
0
20
40
60
80
100
120
Exact variance 1
n! ∑
π
‖x(π) −ϕ(f)‖2
2
(a) Theorem 4.1 Greedy-Base Dispersion vs. Popoviciu
Popoviciu ceiling y = 1
4‖Δ(f)‖2
2
Benchmark instances (N = 86)
10−4
10−3
10−2
10−1
100
Perturbation amplitude ε
10−10
10−8
10−6
10−4
10−2
100
Squared base shift ‖x *
f −x *
gε‖2
2
(b) Theorem 5.1 Stability under Perturbation gε = f + εh
Outer bound: (‖x *
f ‖ + ‖x *
g ‖) UBdH
Hausdorff bound: (‖x *
f ‖ + ‖x *
g ‖) dH
Exact ‖x *
f −x *
gε‖2
2
Figure 2: (a) Exact greedy-base variance
1
n!
P
π ∥x(π) −ϕ(f)∥2
2 versus the Popoviciu ceiling
1
4∥∆(f)∥2
2 across all 86 non-modular instances in our suite, confirming Theorem 4.1(a). (b)
Squared minimum-norm base shift ∥x∗
f −x∗
gε∥2
2 bracketed by the Hausdorff and outer 1
2-Hölder
bounds of Theorem 5.1(c) under gε = f + εh across ε ∈[10−4, 1].
8


7
Scope and Limitations
Three structural boundaries of our results deserve explicit discussion:
1. Computational hardness of exact diamℓ1(B(f)). While Theorem 2.1(b) proves the exact
identity diamℓ1(B(f)) = 2 maxS⊆V If(S; Sc), maximizing a symmetric nonnegative submod-
ular function S 7→If(S; Sc) is NP-hard in general (specializing to Max-Cut for graph cut
functions). By contrast, diamℓ∞(B(f)) = maxi ∆i(f) and the Popoviciu ceiling 1
4∥∆(f)∥2
2
require only 2n + 1 value-oracle queries.
2. Dual versus primal submodular-minimization error in Theorem 3.1(c). The certificate
0 ≤fmin −P
i min(xi, 0) ≤
p
n GFW(x) controls the dual lower-bound deficit unconditionally
for every x ∈B(f). Bounding the primal rounding error mink f(Sk(x)) −fmin requires
additional threshold-averaging arguments (e.g., over random thresholds in [xmin, 0]) because
an individual negative level set {i ∈V : xi < 0} need not be tight when GFW(x) > 0.
3. Dimension-free 1
2-Hölder stability in Theorem 5.1(c) versus fixed-n piecewise-linear Lip-
schitzness. Because Edmonds base polytopes B(f) in fixed Rn have fixed {0, 1}n facet
normals, for any fixed n the map f 7→x∗
f is piecewise linear across finitely many Fujishige–
Wolfe chain cones and hence globally Lipschitz with a dimension-dependent constant
(∥x∗
f −x∗
g∥2 = O(√n ε∞(f, g)) = O(n dH(B(f), B(g))), matching the O(ε2) squared shift
along gε = f +εh in Figure 2(b)). Theorem 5.1(c) trades the linear exponent for a completely
dimension-free bound independent of n that holds universally across general compact convex
sets in Hilbert space.
References
[1] F. Bach, Learning with Submodular Functions: A Convex Optimization Perspective, Found.
Trends Mach. Learn. 6 (2013), no. 2–3, 145–373.
[2] M. Conforti and G. Cornuéjols, Submodular set functions, matroids and the greedy algorithm:
tight worst-case bounds and some generalizations of the Rado–Edmonds theorem, Discrete
Appl. Math. 7 (1984), no. 3, 251–274.
[3] J. Edmonds, Submodular functions, matroids, and certain polyhedra, in Combinatorial
Structures and Their Applications, Gordon and Breach, 1970, pp. 69–87.
[4] S. Fujishige, Lexicographically optimal base of a polymatroid with respect to a weight vector,
Math. Oper. Res. 5 (1980), no. 2, 186–196.
[5] S. Fujishige, Submodular Functions and Optimization, 2nd ed., Annals of Discrete Mathe-
matics, Vol. 58, Elsevier, 2005.
[6] L. Lovász, Submodular functions and convexity, in Mathematical Programming: The State of
the Art, Springer, 1983, pp. 235–257.
[7] R. Schneider, Convex Bodies: The Brunn–Minkowski Theory, 2nd expanded ed., Encyclopedia
of Mathematics and Its Applications, Vol. 151, Cambridge University Press, 2014.
9
