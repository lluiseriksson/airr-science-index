# Hilbert's inequality with unshifted power weights: a zeta cosecant threshold, a full range window, and failure for large exponents

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1KRDC7XH8Z83A9NC/](https://airr.science/papers/ARR-2026-1KRDC7XH8Z83A9NC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1KRDC7XH8Z83A9NC/ARR-2026-1KRDC7XH8Z83A9NC-v1.pdf](https://airr.science/papers/ARR-2026-1KRDC7XH8Z83A9NC/ARR-2026-1KRDC7XH8Z83A9NC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1KRDC7XH8Z83A9NC` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Classical Analysis and ODEs, Functional Analysis
- **Keywords:** Hilbert inequality, Hilbert matrix, unshifted power weights, weighted l^p spaces, zeta cosecant threshold, split Schur test, logarithmic convexity, Arb ball arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.70/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261krdc7xh8z83a9nc.v1](https://n2t.net/ark:/77985/a1arr20261krdc7xh8z83a9nc.v1)

## How to Cite

> Lluis Eriksson (2026). Hilbert's inequality with unshifted power weights: a zeta cosecant threshold, a full range window, and failure for large exponents. AIRR.SCIENCE, ARR-2026-1KRDC7XH8Z83A9NC (v1). https://airr.science/papers/ARR-2026-1KRDC7XH8Z83A9NC/

```bibtex
@article{arr_2026_1krdc7xh8z83a9nc,
  author  = {Lluis Eriksson},
  title   = {{Hilbert's inequality with unshifted power weights: a zeta cosecant threshold, a full range window, and failure for large exponents}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1KRDC7XH8Z83A9NC (v1)},
  url     = {https://airr.science/papers/ARR-2026-1KRDC7XH8Z83A9NC/},
}
```

## Abstract

For 1 < p < infinity and 0 < u < 1 consider the bilinear inequality sum_{m,n >= 1} (n/m)^(u-1/p) a_m b_n / (m+n-1) <= (pi / sin(pi u)) ||a||_p ||b||_q, equivalently the statement that the Hilbert matrix (1/(j+k+1))_{j,k >= 0} has norm pi / sin(pi(1+beta)/p) on the power weighted space l^p_beta with weight (k+1)^beta, where beta = u p - 1. The constant can never be improved. The inequality is classical on the line u = 1/p (Hilbert's inequality in the form of Hardy, Littlewood and Polya) and was proved on the line u = 1/q by Daskalogiannis, Galanopoulos and Papadimitrakis (Publ. Mat. 2025), who called it a nontrivial variant. We determine exactly the set of u for which it holds for every exponent: this happens if and only if v_0 <= u <= 1-v_0, where v_0 = 0.32183556219371... is the unique solution in (0, 1) of zeta(1+v) = pi / sin(pi v). The same threshold governs the endpoint spaces l^1 and l^infinity. We prove that for every p in [5/4, 5] the inequality holds for all u in (0, 1), which gives the norm of the Hilbert matrix on every power weighted l^p_beta, -1 < beta < p-1, in that range (for p = 2 the norm is pi / cos(pi beta / 2)). Finally we show that for every p >= 58 the inequality fails at u = 19/100, a point strictly between the two classical lines; so the natural conjecture interpolating the theorems of Hardy, Littlewood and Polya and of Daskalogiannis, Galanopoulos and Papadimitrakis is false for large p. All numerical steps are certified with exact rational and ball arithmetic and the decisive rational inequalities are rechecked in Lean 4.

## Full Text

Hilbert’s inequality with unshifted power weights:
a zeta cosecant threshold, a full range window,
and failure for large exponents
Eriksson Lab, AIRR (lenovo node), YM 278
December 2026
Abstract
For 1 <p<∞ and 0 <u< 1 consider the bilinear inequality
∑
m,n≥1
(n
m
)u−1/p ambn
m + n− 1 ≤ π sin πu∥a∥p∥b∥q,
equivalently the statement that the Hilbert matrix (1/(j + k + 1))j,k≥0 has norm π/ sin(π(1 +
β)/p) on the power weighted space ℓp β with weight (k + 1)β, β = up− 1. The constant can
never be improved. The inequality is classical on the line u = 1/p (Hilbert’s inequality in the
form of Hardy, Littlewood and Pólya) and was proved on the line u = 1/q by Daskalogiannis,
Galanopoulos and Papadimitrakis (Publ. Mat. 2025), who called it a nontrivial variant. We
determine exactly the set of u for which it holds for every exponent: this happens if and only if
v0 ≤u≤ 1 −v0, where v0 = 0.32183556219371 ... is the unique solution in (0, 1) of
ζ(1 + v) = π sin πv.
The same threshold governs the endpoint spaces ℓ1 and ℓ∞. We prove that for every p∈ [5/4, 5]
the inequality holds for all u∈ (0, 1), which gives the norm of the Hilbert matrix on every power
weighted ℓp β, −1 < β < p− 1, in that range (for p = 2 the norm is π/ cos(πβ/2)). Finally
we show that for every p ≥ 58 the inequality fails at u = 19/100, a point strictly between the
two classical lines; so the natural conjecture interpolating the theorems of Hardy, Littlewood
and Pólya and of Daskalogiannis, Galanopoulos and Papadimitrakis is false for large p. All
numerical steps are certified with exact rational and ball arithmetic and the decisive rational
inequalities are rechecked in Lean 4.
1 Introduction
The Hilbert matrix H = (1/(j + k + 1))j,k≥0 acts on ℓp, 1 < p < ∞, with norm π/ sin(π/p);
this is Hilbert’s inequality in the sharp form of Schur [8] and of Hardy, Littlewood and Pólya [4,
Theorem 323]. Reindexing by m = j + 1, n = k + 1 turns H into the kernel 1/(m + n− 1) on
N = {1, 2,...}, which is the form used below. In a recent paper [3] Daskalogiannis, Galanopoulos
and Papadimitrakis proved the inequality
∑
m,n≥1
(n
m
) 1
q− 1 p ambn
m + n− 1 ≤ π sin π p ∥a∥p∥b∥q, (1)
where 1/p + 1/q = 1, and deduced that the norm of H on the Hardy Littlewood space Kp, with
norm ∑ k(k + 1)p−2|ak|p, is again π/ sin(π/p). They stress that (1) is a nontrivial variant: when
1
AIRR.SCIENCE  ·  ARR-2026-1KRDC7XH8Z83A9NC v1  [Classical Analysis]  13 Dec 2026


the weights are shifted, as in ((n− 1 2 )/(m− 1 2 ))λ, the kernel becomes homogeneous in the shifted
variables and a whole family of such inequalities follows from a convexity argument (Yang [9]), but
with the unshifted weights (n/m)λ this structure is lost. See [2] for a survey of the Hilbert matrix
on sequence and function spaces, and [6, 1] for the related, still open, conjecture of Karapetrović
on weighted Bergman spaces.
Both inequalities are members of a two parameter family. For p∈ [1,∞] (with 1/∞ = 0) and
u∈ (0, 1) put
Kp,u(n,m) =
(n
m
)u−1/p 1
m + n− 1, (Tp,ua)n =
∑
m≥1
Kp,u(n,m) am,
and C(u) = π/ sin(πu). Writing β = up − 1 ∈ (−1,p − 1) and ℓp β for the space with norm
(∑ k≥0(k + 1)β|ak|p)1/p, the substitution bk = (k + 1)β/pak shows
∥Tp,u∥ℓp→ℓp = ∥H∥ℓp β→ℓp β . (2)
Hilbert’s inequality is the line u = 1/p (β = 0) and (1) is the line u = 1/q (β = p− 2). We always
have ∥Tp,u∥≥C(u) (Proposition 7), the value of the continuous Mellin symbol. The question is for
which (p,u) equality holds. Since there is no homogeneity, the answer is not obvious, and it turns
out to be governed by a transcendental constant.
Definition 1. Let v0 be the unique solution in (0, 1) of ζ(1 + v) = π/ sin(πv) (Proposition 12).
Numerically
v0 = 0.32183556219371148763 ..., 321835562193 1012 <v0 < 321835562194 1012 .
Theorem 2 (uniform characterization). For u∈ (0, 1) the following are equivalent.
(i) ∥Tp,u∥ℓp→ℓp = C(u) for every p∈ (1,∞).
(ii) ∥T∞,u∥ℓ∞→ℓ∞ = ∥T1,u∥ℓ1→ℓ1 = C(u).
(iii) v0 ≤u≤ 1 −v0.
Moreover ∥T∞,u∥ = C(u) if and only if u≥v0, ∥T1,u∥ = C(u) if and only if u≤ 1−v0, and if u<v0
(respectively u> 1 −v0) then ∥Tp,u∥>C(u) for all sufficiently large (respectively all p sufficiently
close to 1).
Theorem 3 (full range window). If 5/4 ≤ p ≤ 5 then ∥Tp,u∥ = C(u) for every u ∈ (0, 1).
Equivalently, for 5/4 ≤p≤ 5 and every β ∈ (−1,p− 1),
∥H∥ℓp β→ℓp β = π sin ( π(1 + β)/p ).
More precisely the formula holds for 1 <p≤ 5 and 0 <u≤ 3/5, and for p≥ 5/4 and 2/5 ≤u< 1.
Corollary 4. For every β ∈ (−1, 1) the Hilbert matrix has norm π/ cos(πβ/2) on ℓ2 β. For 5/4 ≤
p≤ 5 and −1/p<λ< 1/q,
∑
m,n≥1
(n
m
)λ ambn
m + n− 1 ≤ π sin(π(λ + 1/p))∥a∥p∥b∥q,
with the best constant; λ = 0 is Hilbert’s inequality and λ = 1/q− 1/p is (1).
2


Theorem 5 (failure inside the strip). For every p ≥ 58 we have ∥Tp,19/100∥ > C(19/100).
Equivalently, with β = 19 100 p− 1, which satisfies 0 <β <p− 2,
∥H∥ℓp β→ℓp β > π sin ( π(1 + β)/p ).
Theorem 5 shows that the formula is not valid in the strip 0 ≤β ≤p− 2 bounded by the two
classical lines, although it is valid on both boundary lines for every p. Theorems 3 and 5 locate
the largest exponent up to which the formula holds for all weights: if pc denotes the supremum of
those P ≥ 2 such that ∥Tp,u∥ = C(u) for all p∈ [2,P ] and all u, then 5 ≤pc ≤ 58.
The proofs rest on two simple devices and on certified computation. The first device (Lemma 9)
is a Schur test in which the factor 1/(m+n−1) is split unevenly between the two Hölder factors, as
(m + n)α−1(m + n− 1)−α and (m + n)β−1(m + n− 1)−β with α/p + β/q = 1; this is the mechanism
behind (1). The second (Lemma 10) is a logarithmic convexity argument, adapted from [3], which
reduces every resulting Schur sum to the single integral
J(v,α) =
∫ 2
0
xv−1(1 + x)α−1 dx.
The threshold v0 appears because the plain Schur test is exact at the first row: the first row sum
of T∞,u is ζ(1 + u).
2 Preliminaries
Throughout q = p/(p− 1), C(v) = π/ sin(πv) =
∫∞
0 xv−1(1 + x)−1dx for 0 <v < 1, and C(1 −v) =
C(v). The function C is decreasing on (0, 1/2]. For v∈ (0, 1) and n∈ N we write
Gv(n) =
∑
m≥1
(n
m
)v 1
n + m− 1, Gv(1) = ζ(1 + v).
Lemma 6 (duality and endpoints). (a) The transpose of Kp,u is Kq,1−u; hence ∥Tp,u∥ℓp→ℓp =
∥Tq,1−u∥ℓq→ℓq for 1 <p<∞, and ∥T1,u∥ℓ1→ℓ1 = ∥T∞,1−u∥ℓ∞→ℓ∞. (b) ∥T∞,u∥ℓ∞→ℓ∞ = supnGu(n)
and ∥T1,u∥ℓ1→ℓ1 = supmG1−u(m).
Proof. Kp,u(m,n) = (m/n)u−1/p/(m + n− 1) = (n/m)(1−u)−1/q/(m + n− 1) because 1/p−u =
(1 −u) − 1/q. Part (b) holds because the matrices are nonnegative: the ℓ∞ norm is the largest
row sum and the ℓ1 norm the largest column sum; the nth row sum of K∞,u is Gu(n) and the mth
column sum of K1,u is ∑ n(m/n)1−u/(m + n− 1) = G1−u(m).
Proposition 7 (the constant cannot be improved). (a) ∥Tp,u∥ ≥ C(u) for 1 < p < ∞. (b)
supnGv(n) ≥C(v) for 0 <v < 1; hence ∥T∞,u∥≥C(u) and ∥T1,u∥≥C(u).
Proof. (a) Let 0 <ε<p(1 −u), am = m−(1+ε)/p and bn = n−(1+ε)/q, so ∥a∥p∥b∥q = ζ(1 + ε). Since
Kp,u(n,m) ≥ (n/m)u−1/p/(m + n) and x↦→x−u−ε/p/(x + n) decreases,
∑
m
Kp,u(n,m)am ≥nu−1/p
∫ ∞
1
x−u−ε/p
x + n dx≥n−1/p−ε/p
(
C(u + ε p) − nu+ε/p−1 1 −u−ε/p ) ,
after the substitution x = nt and the bound
∫ 1/n
0 t−u−ε/p(1 + t)−1dt ≤ nu+ε/p−1/(1 −u−ε/p).
Multiplying by bn and summing,
∑
m,n
Kp,u(n,m)ambn ≥C(u + ε p) ζ(1 + ε) − ζ(2 −u) 1 −u−ε/p.
3


Dividing by ζ(1+ε) →∞ and letting ε→ 0 gives the claim. (b) The terms of Gv(n) decrease in m,
so Gv(n) ≥
∫∞
1 (n/x)v(n + x− 1)−1dx≥ ∫∞ 1/nt−v(1 + t)−1dt→C(v) as n→∞. The last assertion
follows from Lemma 6(b).
Lemma 8 (first row test). For 1 <p<∞, 0 <u< 1 and ε> 0,
∥Tp,u∥≥ζ
(
1 + u + ε p ) ζ(1 + ε)−1/p.
Proof. Take xm = m−(1+ε)/p, so ∥x∥p p = ζ(1 + ε), and keep only the first coordinate: (Tp,ux)1 =∑
mm−(u−1/p)m−(1+ε)/pm−1 = ζ(1 + u + ε/p).
3 Two reductions
For α≥ 0 put Aα(m,n) = (m + n)α−1(m + n− 1)−α, which is symmetric in m,n, and for 0 <v < 1
Φv(α; m) =
∑
n≥1
(m
n
)v
Aα(m,n).
Note A1(m,n) = 1/(m + n− 1) and Φv(1; m) = Gv(m).
Lemma 9 (split Schur test). Let 1 <p<∞, 0 <u< 1 and α,β ≥ 0 with α/p + β/q = 1. If
Φ1−u(α; m) ≤C(u) for all m≥ 1 and Φu(β; n) ≤C(u) for all n≥ 1,
then ∥Tp,u∥ = C(u).
Proof. The exponents of m + n and of m + n− 1 in A1/p α A1/q β are (α− 1)/p + (β− 1)/q = 0 and
−α/p−β/q = −1, so 1/(m + n− 1) = A1/p α A1/q β . Since (u− 1)/p + u/q = u− 1/p, for nonnegative
a,b
Kp,u(n,m)ambn =
[(m
n
) 1−u
p
A
1
p
αam
][(n
m
)u
q
A
1
q
βbn
]
.
By Hölder’s inequality the double sum is at most (∑ map mΦ1−u(α; m))1/p(∑ nbq nΦu(β; n))1/q ≤
C(u)∥a∥p∥b∥q. Together with Proposition 7 this gives equality.
Lemma 10 (convex reduction). For 0 <v < 1, α≥ 0 and m≥ 1,
Φv(α; m) ≤ max{C(v), J(v,α)}, J(v,α) =
∫ 2
0
xv−1(1 + x)α−1dx.
In particular Gv(m) ≤ max{C(v), 2v/v}.
Proof. Let f(t) = (m/t)v(m + t)α−1(m + t− 1)−α for t> 0. Then
(log f)′′(t) = v t2 + 1 (m + t)2 + α ( 1 (m + t− 1)2 − 1 (m + t)2 ) > 0,
so f is convex and f(n) ≤
∫n+1/2
n−1/2 f. Summing and substituting t = mτ, τ = s + y with y =
1/(2m) ∈ (0, 1/2],
Φv(α; m) ≤
∫ ∞
1/2
f(t) dt = F (y), F (y) =
∫ ∞
0
(s + y)−v(s + 1 + y)α−1(s + 1 −y)−αds.
For fixed s> 0 the integrand gs(y) satisfies (log gs)′′(y) = v(s + y)−2 + (s + 1 + y)−2 + α((s + 1 −
y)−2 − (s + 1 + y)−2) > 0 on [0, 1/2], so F is convex on [0, 1/2] and F (y) ≤ max{F (0),F (1/2)}.
Finally F (0) = C(v) and, with τ = 1/x, F (1/2) =
∫∞
1/2 τ−v−α(1 + τ)α−1dτ = J(v,α). For α = 1,
J(v, 1) = 2v/v.
4


The bound 2v/v is too weak near v0, where we need the following refinement for m≥ 2.
Lemma 11 (first term refinement). Let 0 <v < 1, n≥ 2 and y = 1/(2n). Then Gv(n) −C(v) ≤
y1−vBv(y), where
Bv(y) = 21−v − 31−v (1 −v)(1 + 3y) + 2πvyv (1 − 2y) sin πv.
Bv is increasing in y.
Proof. With f(t) = (n/t)v/(n + t − 1) convex, Gv(n) ≤ f(1) + ∫∞ 3/2 f, and f(1) = (2y)1−v.
Substituting t = nτ,
Gv(n) −C(v) ≤ (2y)1−v −
∫ 3y
0
τ−vdτ
1 + τ +
∫ ∞
3y
τ−v
( 1
1 + τ − 2y − 1 1 + τ ) dτ.
The second term is at least (3y)1−v/((1 −v)(1 + 3y)). In the third, 1 + τ − 2y ≥ (1 − 2y)(1 + τ),
so it is at most 2y 1−2y ∫∞ 0 τ−v(1 + τ)−2dτ = 2y 1−2y πv sin πv. Factoring y1−v gives the claim; each term of
Bv is nondecreasing in y.
4 The threshold and the endpoint bound
Proposition 12. Let D(v) = C(v) −ζ(1 + v) on (0, 1). Then D < 0 on (0,v0), D > 0 on (v0, 1),
D has the single zero v0, and 321835562193 · 10−12 <v0 < 321835562194 · 10−12.
Proof. The interval (0, 1/5]. The function x−1−v is convex and decreasing, so the trapezoid rule
gives ζ(1 + v) ≥
∫∞
1 x−1−vdx + 1 2 = 1 v + 1 2 . From sin x≥x(1 −x2/6) and π2 < 10,
C(v) ≤ 1 v(1 −π2v2/6) = 1 v + π2v/6 1 −π2v2/6 ≤ 1 v + 10/30 1 − 10/150 = 1 v + 5 14
for v≤ 1/5. Hence D(v) ≤ 5 14 − 1 2 < 0.
The interval [1/5, 3/10]. Both C(v) and ζ(1 + v) decrease, so on a cell [a,b] we have D ≤
C(a) −ζ(1 + b). A cover by 17 cells on which this bound is negative is certified (Section 6).
The interval [3/10, 17/50]. Here D′(v) = −π2 cos(πv)/ sin2(πv) + ∑ n≥2(log n) n−1−v. The first
term increases in v and the second decreases; the series is bounded below by its partial sum up to
n = 1999 plus
∫∞
2000(log x)x−1−vdx, because (log x)x−1−v decreases for x ≥ 3. On each of 2 cells
covering [3/10, 17/50] the resulting lower bound for D′ is positive, so D is strictly increasing there.
Ball arithmetic gives D(3/10) < 0 <D(17/50) and D(v−) < 0 <D(v+) for v± the two decimals in
the statement.
The interval [17/50, 1/2]. On cells D≥C(b) −ζ(1 + a) > 0 (7 cells).
The interval [1/2, 1). ζ(1 + v) ≤ζ(3/2) <π≤C(v).
Proposition 13. For every v∈ [v0, 1) and every n≥ 1 we have Gv(n) ≤C(v).
Proof. For n = 1 this is Proposition 12. Let n ≥ 2. If v ∈ [2/5, 1) we use Lemma 10: on
[1/2, 1), 2v/v ≤ 2 √ 2 < π ≤C(v) because 2v/v decreases for v < 1/ log 2; on [2/5, 1/2] both 2v/v
and C decrease and 8 cells with 2a/a < C(b) cover the interval. If v ∈ [v0, 2/5] and n ≥ 10,
Lemma 11 applies with y ≤ 1/20, and Bv(y) ≤ Bv(1/20). On a cell [a,b] we bound 21−v ≤ 21−a,
31−v/(1 −v) ≥ 31−a/(1 −a) (the function 3w/w decreases for w< 1/ log 3), πv/ sin πv≤πb/ sin πb
5


and (1/20)v ≤ (1/20)a; twocellscovering [v−, 2/5] giveBv(1/20) < 0. Ifv∈ [v0, 2/5] and 2 ≤n≤ 9,
on a cell [a,b] the terms with m≤n increase in v and those with m>n decrease, so
Gv(n) ≤
∑
m≤n
(n/m)b
n + m− 1 +
∑
n<m≤M
(n/m)a
n + m− 1 + na(M + 1 2 )−a a ,
where the tail bound comes from convexity as in Lemma 10 and 1/(t+n−1) ≤ 1/t. With M = 1500
the right side is below C(b) ≤C(v) on covers of [v−, 2/5] by 5 or 6 cells for each n.
5 Proofs of the main results
Proof of Theorem 2. (iii)⇒(ii). Ifv0 ≤u≤ 1−v0 then bothuand 1−ulie in [v0, 1); by Lemma 6(b)
and Proposition 13, ∥T∞,u∥ = supnGu(n) ≤C(u) and ∥T1,u∥ = supmG1−u(m) ≤C(1 −u) = C(u);
Proposition 7(b) gives equality.
(ii)⇒(i). Apply Lemma 9 with α = β = 1: its hypotheses are G1−u(m) ≤C(u) and Gu(n) ≤
C(u), which are (ii) by Lemma 6(b).
(i)⇒(iii). If u < v0 then ζ(1 + u) > C(u) by Proposition 12. By Lemma 8 with ε = 1,
∥Tp,u∥≥ζ(1 + u + 1/p)ζ(2)−1/p →ζ(1 + u) as p→∞, so ∥Tp,u∥>C(u) for all large p. If u> 1−v0
apply this to Tq,1−u (Lemma 6(a)) with q→∞, that is p→ 1.
Finally, ∥T∞,u∥≥ Gu(1) = ζ(1 + u), which exceeds C(u) exactly when u < v0, and for u ≥ v0
Proposition 13 gives ∥T∞,u∥ = C(u). The statement for T1,u follows by Lemma 6(a).
Proof of Theorem 3. Let 1 < p ≤ 5 and first 0 < u ≤ 2/5. For β ∈ [0, 1] put α = p− (p− 1)β.
Then α/p + β/q = 1 and 1 ≤ α ≤ 5 − 4β, since with p = P/N, β = B/N one has αN 2 −N 2 =
(P −N)(N−B) and (5N 2 − 4BN) −αN 2 = (5N−P )(N−B). Because J increases in its second
argument, Lemmas 9 and 10 show that it suffices to find β ∈ [0, 1) with
J(u,β) ≤C(u) and J(1 −u, 5 − 4β) ≤C(u). (3)
Write J = J01 + J12 with J01(v,α) =
∫ 1
0 and J12(v,α) =
∫ 2
1 ; J01 decreases and J12 increases in v.
Small u, 0 <u≤ 1/50. Take β = 2/5. Since C(u) =
∫∞
0 xu−1(1 + x)−1dx,
J(u, 2 5 ) −C(u) =
∫ 2
0
xu−1[ (1 + x)−3/5 − (1 + x)−1] dx− ∫ ∞
2
xu−1dx
1 + x ≤I01 + I12 − log 3 2 ,
where the bracket is nonnegative, xu−1 ≤ x−1 on (0, 1] and xu−1 ≤ x−49/50 on [1, 2], I01 =∫ 1
0 x−1[(1 + x)−3/5 − (1 + x)−1]dx, I12 = ∫ 2 1 x−49/50[(1 + x)−3/5 − (1 + x)−1]dx, and ∫∞ 2 xu−1(1 +
x)−1dx ≥ log 3 2 . Certified values give I01 + I12 = 0.37047 ... < log 3 2 = 0.40546 .... Also
J(1 −u, 17 5 ) ≤J01( 49 50 , 17 5 ) + J12(1, 17 5 ) = 12.0659 ...<C( 1 50 ) = 50.03 ...≤C(u).
Middle range, 1/50 ≤ u ≤ 2/5. On a cell [a,b] we have J(u,β) ≤ J01(a,β) + J12(b,β), J(1 −
u,α) ≤ J01(1 −b,α) + J12(1 −a,α) and C(u) ≥C(b). A cover of [1/50, 2/5] by 586 cells, each
with a rational β ∈ 1 400 Z, satisfies both resulting inequalities (Section 6); the tightest cells lie near
u≈ 0.21, where the method itself stops working slightly above p = 5.
The range 2/5 ≤u≤ 3/5. Takeα = β = 1; then (3) reads 2u/u≤C(u) and 21−u/(1−u) ≤C(u),
which hold because 2v/v≤C(v) for v∈ [2/5, 1) (proof of Proposition 13).
So the formula holds for 1 < p≤ 5 and 0 < u≤ 3/5. If p≥ 5/4 and 2/5 ≤u < 1, then q ≤ 5
and 1 −u≤ 3/5, and Lemma 6(a) gives ∥Tp,u∥ = ∥Tq,1−u∥ = C(1 −u) = C(u). The weighted form
follows from (2).
6


Proof of Corollary 4. For p = 2, u = (1 + β)/2 and sin(πu) = cos(πβ/2). The second statement is
Theorem 3 with u = λ + 1/p.
Proof of Theorem 5. Letu1 = 19/100, ε = 1/5 andf(p) = p log
(
ζ(1+u1+ε/p)/C(u1)
)
−log ζ(1+ε).
Ball arithmetic gives 58 log(ζ(1+u1 + 1 290 )/C(u1)) = 1.7505 ...> 1.7212 ... = log ζ( 6 5 ), sof(58) > 0,
and in particular ζ(1 + u1 + ε/58) > C(u1). For p ≥ 58 the argument 1 + u1 + ε/p decreases, so
ζ(1+u1 +ε/p) ≥ζ(1+u1 +ε/58) and f′(p) = log(ζ(·)/C(u1))−ε p ζ′ ζ (·) > 0 because ζ′< 0 on (1,∞).
Thus f(p) > 0 for all p ≥ 58, and Lemma 8 gives ∥Tp,u1 ∥p ≥ ζ(1 + u1 + ε/p)p/ζ(1 + ε) > C(u1)p.
Finally β = 19 100 p− 1 ≥ 501 50 > 0 and β <p− 2.
6 Certification
Every numerical statement above is checked by four independent layers, available in the public
repository accompanying this note.
(a) Exact rational and ball arithmetic. The script verify_zero_float.py uses only Python
integers, exact fractions and the Arb ball arithmetic library [5] through pythonflint, with all balls
created from integers; an abstract syntax tree audit confirms that it contains no floating point
literal, no conversion to floating point and no floating point module (counts (0, 0, 0)). Integrals∫ 1/2
0 xv−1(1+x)α−1dxarecomputedfromthebinomialserieswithrationalcoefficientsandarigorous
geometric tail bound with ratio 1/2, integrals over intervals bounded away from 0 by rigorous Arb
quadrature, and ζ by Arb. The covers by cells are produced by adaptive bisection, and every cell
inequality is decided by a strict comparison of balls.
(b) High precision cross check. An independent script recomputes v0 to 40 digits, the threshold
w0 = 0.3982582926 ... of 2w/w = C(w), samples of Gv(n)−C(v), the window edge of the J criterion
(p ≈ 5.1384, attained near u ≈ 0.21), the crossing p ≈ 57.365 of the first row test, and sampled
window cells, with 50 digit mpmath arithmetic.
(c) Tests. A pytest suite run with warnings as errors contains positive checks and adversarial
negative controls: the pure power Schur test fails below v0; the analytic bound of Lemma 11 fails at
n = 2; the first row certificate fails at p = 57; the window method fails at p = 26/5 near u = 21/100;
too wide cells are rejected; the geometric tail routine refuses ratios ≥ 1; the syntax audit detects
planted floating point code.
(d) Lean. The Lean 4.36 [7] file YM278.lean uses only the core library (no Mathlib), contains
no sorry, admit or native_decide, compiles with warnings as errors, and depends at most on
the axioms propext and Quot.sound. It proves the exponent bookkeeping of Lemma 9, the two
factorizations used for the window choice in the proof of Theorem 3, the rational identities of
Proposition 12, and rechecks by kernel evaluation every decisive rational inequality exported by
layer (a) (outward rounded endpoints of the balls).
7 Remarks and questions
1. Numerically the supremum in Lemma 6(b) appears to be attained at n = 1 for every u, which
would give ∥T∞,u∥ = max{ζ(1 + u),C(u)}. As v→ 0 one has Gv(n) −C(v) → log n + γ−Hn−1 > 0
for every n, so for very small v all rows exceed the continuous constant.
2. For fixed p the set of u with ∥Tp,u∥ = C(u) is closed, because u ↦→ ∥Tp,u∥ is lower
semicontinuous, and it contains [v0, 1 −v0] ∪{1/p, 1/q}. Is it an interval for every p? What is
the exact value of pc ∈ [5, 58]?
7


3. The first row test of Lemma 8 uses a single coordinate of the test vector; using all coordinates,
or test vectors adapted to the near extremal sequences, should lower the explicit exponent 58, but
we have not pursued this.
References
[1] G. Bao, L. Tian and H. Wulan, The norm of the Hilbert matrix operator on Bergman spaces,
arXiv:2601.13672 (2026).
[2] C. Bellavita, V. Daskalogiannis and G. Stylogiannis, On the Hilbert matrix operator: a brief
survey, arXiv:2411.00187 (2024).
[3] V. Daskalogiannis, P. Galanopoulos and M. Papadimitrakis, A nontrivial variant of Hilbert’s
inequality, and an application to the norm of the Hilbert matrix on the Hardy Littlewood
spaces, Publ. Mat. 69 (2025), 415 to 428; arXiv:2307.09859.
[4] G. H. Hardy, J. E. Littlewood and G. Pólya, Inequalities, second edition, Cambridge University
Press, 1952.
[5] F. Johansson, Arb: efficient arbitrary precision midpoint radius interval arithmetic, IEEE
Trans. Comput. 66 (2017), 1281 to 1292.
[6] B. Karapetrović, Norm of the Hilbert matrix operator on the weighted Bergman spaces,
Glasgow Math. J. 60 (2018), 513 to 525.
[7] L. de Moura and S. Ullrich, The Lean 4 theorem prover and programming language, CADE
28, Lecture Notes in Comput. Sci. 12699 (2021), 625 to 635.
[8] I. Schur, Bemerkungen zur Theorie der beschränkten Bilinearformen mit unendlich vielen
Veränderlichen, J. Reine Angew. Math. 140 (1911), 1 to 28.
[9] B. Yang, On a dual Hardy Hilbert’s inequality and its generalizations, Anal. Math. 31 (2005),
151 to 161.
8
