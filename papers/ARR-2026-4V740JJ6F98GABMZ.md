# Multipartite Spectral Log-Sobolev Upper and Strict Lower Bounds for the All-Transvection Walk on SL_n(F_q) and q-Euler / Erdős–Borwein Asymptotic Expansions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4V740JJ6F98GABMZ/](https://airr.science/papers/ARR-2026-4V740JJ6F98GABMZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4V740JJ6F98GABMZ/ARR-2026-4V740JJ6F98GABMZ-v2.pdf](https://airr.science/papers/ARR-2026-4V740JJ6F98GABMZ/ARR-2026-4V740JJ6F98GABMZ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4V740JJ6F98GABMZ` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Probability and Stochastic Processes
- **Keywords:** Mathematics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264v740jj6f98gabmz.v2](https://n2t.net/ark:/77985/a1arr20264v740jj6f98gabmz.v2)

## How to Cite

> Lluis Eriksson (2026). Multipartite Spectral Log-Sobolev Upper and Strict Lower Bounds for the All-Transvection Walk on SL_n(F_q) and q-Euler / Erdős–Borwein Asymptotic Expansions. AIRR.SCIENCE, ARR-2026-4V740JJ6F98GABMZ (v2). https://airr.science/papers/ARR-2026-4V740JJ6F98GABMZ/

```bibtex
@article{arr_2026_4v740jj6f98gabmz,
  author  = {Lluis Eriksson},
  title   = {{Multipartite Spectral Log-Sobolev Upper and Strict Lower Bounds for the All-Transvection Walk on SL_n(F_q) and q-Euler / Erdős–Borwein Asymptotic Expansions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4V740JJ6F98GABMZ (v2)},
  url     = {https://airr.science/papers/ARR-2026-4V740JJ6F98GABMZ/},
}
```

## Abstract

Upgrades ARR-2026-4V740JJ6F98GABMZ v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/TransvectionLSIExt.lean, 15/15 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_transvection_lsi_ext.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-4V740JJ6F98GABMZ v2 [Probability and Stochastic Processes] · 2026-12-06

Multipartite Spectral Log–Sobolev Upper and Strict
Lower Bounds for the All-Transvection Walk on SLn(Fq )
and q-Euler / Erdős–Borwein Asymptotic Expansions
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
Wang [6] (arXiv:2611.41115) proves that
all-transvection random walk on
PHildebrand’s
n
GLn (F2 ) satisfies log |GLn (F2 )| ≤ CLS (n) ≤ k=1 c2n −2k−1 = n2 log 2 + O(1), and identifies
in Remark 2.5 the linear-algebraic obstruction preventing a direct extension to Fq (q ≥ 3): no
single transvection fixing a subspace U maps a ∈
/ U to b = λa + u (λ ∈ Fq \ {0, 1}, u ∈ U ). We
bypass Remark 2.5 for every integer n ≥ 2 and every prime power q ≥ 2 on Gn,q = SLn (Fq )
via an exact three-subspace multipartite spectral decomposition of the unobstructed column
graph Hk on Xk = V \ Uk−1 and its projective-line quotient HYk on Yk = (V /Uk−1 ) \ {0},
combined with GLn (Fq ) × SLn (Fq ) conjugation–translation averaging (which unifies the split
SL2 (Fq )-conjugacy classes when q is odd). First, on Yk (size q d − 1, d = n − k + 1 ≥ 2),
the normalized unobstructed Dirichlet form satisfies DHYk (Φ, Φ) ≥ VarνYk (Φ) with zero
obstruction penalty relative to variance, reducing the internal 2-step Cauchy–Schwarz pathcomparison multiplier 1 + 3(q−2)
(derived explicitly in Proposition 2.2) to 1 + qd1−2 —an exact
q d −2
3(q − 2)× reduction of the single-step multiplier excess. Our resulting Hybrid Multipartite
Spectral Bound Bhyb (n, q) separates four distinct asymptotic regimes cleanly: (a) for q ≥ 3
q
q
and n ≥ 3, Bhyb (n, q) − log |SLn (Fq )| ≤ 27 qlog
= O( log
2
q 2 ) uniformly in n (decaying as q → ∞,
while for fixed q ≥ 3 as n → ∞ the excess converges to the positive floor Σquot (q) :=
P∞
4 log q−1
q
d
+ O( log
d=2 (c̃q d −1 − log(q − 1)) =
q2
q 3 ), e.g. Σquot (3) ≈ 0.91255); (b) for n = 2 and
q
log q
q ≥ 3, the excess scales as log qq−1 + O( log
q 2 ) = O( q ); (c) for q = 2 and n ≥ 2, Bhyb (n, 2)
recovers Wang’s bound identically with O(n2 /2n ) excess; and (d) across all n ≥ 2 and all
prime powers q ≥ 2, we prove the universal ceiling Bhyb (n, q) − log |SLn (Fq )| < 1.12 (attaining
≈ 1.1117 at (4, 3) on our 48-point grid, and sharpening the internal 2-step path-comparison
baseline by ≈ 2× to > 156× depending on (n, q)). Second, transvection-shell perturbation
fε = 1{e} +ε1Tn,q with exact internal shell degree kT = 2q n−1 −q −2 proves the universal strict
log |SLn (Fq )|
lower bound CLS (SLn (Fq )) ≥ log |SLn (Fq )| + 3|Tn,q
> log |SLn (Fq )| for all n ≥ 2, q ≥ 2
|
(establishing strict separation with lower excess O(n2 (log q)/q 2n−2 ), without matching the
O((log q)/q 2 ) upper-bound scale). On SL2 (F2 ) ∼
= S3 (K3,3 ), the 2-shell witness f9/25,1/5
certifies CLS (SL2 (F2 )) ∈ (2.2029, 2.2030) (closing > 69.1% of Wang’s gap to 2 log 2+1 and lying
within 2×10−4 of the optimum ≈ 2.20314 over the symmetric 2-parameter shell family). Third,
we derive the exact 3-term Erdős–Borwein asymptotic expansion of Wang’s q = 2 upper-bound
P
(2)
sum and log |GLn (F2 )|, together with the all-q Euler constants CEuler (q) = − r≥2 log(1 −
q −r ). All combinatorial identities, the concrete 3-subspace orthogonal decomposition and
discrete Rayleigh-quotient spectral gap on Fin P × Fin r × Fin s, the universal 27/q 2 excesscoefficient bound and q-monotonicity, and explicit matrix-level Cayley-graph verifications for
SL2 (F2 ) and SL2 (F3 ) are machine-checked in standalone Lean 4.36.0 (15 theorems, 0 sorry,
0 Classical.choice; exact scope in Table 3 and Remark 5.1), complemented by a zero-float
Python verifier constructing real transvection Cayley graphs across prime and prime-power
fields (SL2 (F2 ), SL2 (F3 ), SL2 (F4 ), SL2 (F5 ), SL3 (F2 )).

1


1

Introduction

For an integer n ≥ 2 and a prime power q ≥ 2, let V = Fnq , Gn,q := SLn (Fq ), and let

Tn,q := I + u ⊗ φ : u ∈ V \ {0}, φ ∈ V ∗ \ {0}, φ(u) = 0 ⊂ Gn,q
n

(1)

n−1

−1)
be the set of all nontrivial transvections, of cardinality |Tn,q | = (q −1)(q
(cleared-denominator
q−1
−1
identity formalized in Lean Theorem 6). Since (I + u ⊗ φ) = I − u ⊗ φ ∈ Tn,q
P, the uniform probability measure µn,q on Tn,q defines a reversible Markov operator Pn,q f (g) = τ ∈Tn,q f (τ g)µn,q (τ )
on L2 (Gn,q , πn,q ) (where πn,q is uniform on Gn,q ), introduced by Hildebrand [5], with Dirichlet
form
2
1 X X
En,q (f, f ) =
f (τ g) − f (g) µn,q (τ )πn,q (g)
2
τ ∈Tn,q g∈Gn,q

and optimal log–Sobolev constant [4, 2]

Entπn,q (f 2 )
CLS SLn (Fq ) := sup
.
f ̸≡const En,q (f, f )
Wang [6] recently determined the sharp leading asymptotics at q = 2: using column-wise martingale
entropy decomposition, the Diaconis–Saloff-Coste [2, Appendix A.5] loopless complete-graph
log–Sobolev constant
cm :=

(m − 1) log(m − 1)
m−2

(m > 2),

c2 := 1,

c1 := 0,

(2)

and left/right translation averaging, Wang proved
log GLn (F2 ) ≤ CLS GLn (F2 )


≤

n
X

c2n −2k−1 = n2 log 2 + O(1).

(3)

k=1

In Remark 2.5 of [6], Wang observed that for q ≥ 3, a subspace U ⊂ V , and distinct a, b ∈ V \ U ,
a transvection τ ∈ Tn,q satisfying τ |U = idU and τ (a) = b exists if and only if
a∈
/ U + Fq (b − a),

(4)

which fails whenever b ∈ (Fq \ {0, 1})a + U , obstructing a direct column-by-column complete-graph
comparison on SLn (Fq ) for q ≥ 3.
In this work we establish explicit upper and strict lower bounds for CLS (SLn (Fq )) for all n ≥ 2
and all prime powers q ≥ 2, together with asymptotic expansions in three directions:
(1) Multipartite Spectral All-q Upper Bound (Section 2): Rather than routing obstructed
pairs through 2-step paths via Cauchy–Schwarz (which we derive explicitly in Proposition 2.2
as an internal baseline incurring the multiplier 1 + 3(q−2)
and O( logq q ) excess), we compute the
q d −2
exact three-subspace spectrum of the unobstructed column graph Hk on Xk = V \ Uk−1 and
its projective-line quotient HYk on Yk = (V /Uk−1 ) \ {0}. On Yk this eliminates the obstruction
penalty relative to variance (tightening 1 + 3(q−2)
to 1 + qd1−2 ), while GLn (Fq ) × SLn (Fq )
q d −2
averaging unifies the split SL2 (Fq )-conjugacy classes for odd q. The resulting Hybrid Bound
q
Bhyb (n, q) (Theorem 2.3) satisfies Bhyb (n, q) − log |SLn (Fq )| ≤ 27 qlog
for all n ≥ 3, q ≥ 3,
2
q
decays as log qq−1 + O( log
) at n = 2, recovers Wang’s bound identically at q = 2, and satisfies
q2
the universal ceiling Bhyb (n, q) − log |SLn (Fq )| < 1.12 for every n ≥ 2 and every prime power
q ≥ 2 (Corollary 2.4).

2


(2) Universal Strict Lower Bound and Two-Shell K3,3 Witness (Section 3): Perturbing
the Dirac indicator along Tn,q with exact internal shell degree kT = 2q n−1 − q − 2 proves
log |SLn (Fq )|
CLS (SLn (Fq )) ≥ log |SLn (Fq )| + 3|Tn,q
> log |SLn (Fq )| for all n ≥ 2, q ≥ 2 (Theorem 3.1).
|
We explicitly note that this lower excess scales as O(n2 (log q)/q 2n−2 ) and therefore proves
strict separation without matching the O((log q)/q 2 ) upper-bound scale (or O(n2 /2n ) at
q = 2). On SL2 (F2 ) ∼
= S3 (K3,3 ), the explicit 2-shell witness f9/25,1/5 certifies CLS (SL2 (F2 )) ∈
(2.2029, 2.2030), closing > 69.1% of Wang’s gap to 2 log 2 + 1.
(3) Exact 3-Term Erdős–Borwein (q = 2) and All-q Euler Expansions (Section 4):
Building on Wang’s q = 2 upperPbound (3), we establish the exact 3-term asymptotic expansion
of Wang’s upper-bound excess nk=1 (c2n −2k−1 −log(2n −2k−1 )) in terms of the Erdős–Borwein
constant E2 [3, 1] and Klog , yielding CLS (GLn (F2 )) = n2 log 2 − CEuler + O(n2 /2n ), alongside
(2)
the all-q Euler expansion of log |SLn (Fq )| via CEuler (q) (Theorem 4.1).

2

Multipartite Spectral Decomposition and All-q Upper Bound

m
Write c̃m := m−1
cm = m log(m−1)
(m > 2), c̃2 := 2, c̃1 := 0. Because the loopless complete-graph
m−2
P
1
2
Dirichlet form on an m-element set X satisfies DKm (ϕ, ϕ) = 2m(m−1)
x̸=y (ϕ(x) − ϕ(y)) =
m
m−1 VarνX (ϕ), Diaconis–Saloff-Coste’s inequality [2, Appendix A.5] is identically

EntνX (ϕ2 ) ≤ cm DKm (ϕ, ϕ) = c̃m VarνX (ϕ)

2.1

(∀ ϕ : X → R).

(5)

Exact Spectrum of the Unobstructed Column Graph Hk

Fix n ≥ 2, a prime power q ≥ 2, and 1 ≤ k ≤ n − 1. Given linearly independent columns
v<k = (v1 , . . . , vk−1 ) with span Uk−1 , set Xk := V \Uk−1 of size mk := q n −q k−1 , d := n−k+1 ≥ 2,
d −1
≥ 2, r := q − 1, and s := q k−1 . By (4), a distinct pair (a, b) ∈ Xk2 is obstructed
Pk := qq−1
(a ∈ Uk−1 + Fq (b − a)) if and only if b + Uk−1 = λ(a + Uk−1 ) for some λ ∈ Fq \ {0, 1}. Partitioning
Xk into the Pk projective lines L ⊂ (V /Uk−1 ) \ {0}, each a disjoint union of r = q − 1 affine cosets
C1 , . . . , Cr of Uk−1 (each of size s = q k−1 ), two distinct vertices a, b ∈ Xk are linked by a single
Uk−1 -fixing transvection if and only if they lie in distinct projective lines or in the same affine
coset. Let Hk be this regular unobstructed graph on Xk , of degree
Dk := (mk − 1) − (q − 2)s = q n − (q − 1)q k−1 − 1,
P
with normalized Dirichlet form DHk (Φ, Φ) := 2mk1Dk a∼H b (Φ(a) − Φ(b))2 . Similarly, on the
k

quotient Yk := (V /Uk−1 ) \ {0} (|Yk | = q d − 1, corresponding to s = 1), let HYk be the cross-line
complete multipartite graph Kq−1,...,q−1 of degree DYk := q d − q.
Lemma 2.1 (Exact Three-Subspace Spectral Decomposition of Hk and HYk ). Let q ≥ 2 and
1 ≤ k ≤ n − 1. Decompose L2 (Xk , νXk ) ⊖ R1 = W1 ⊕ W2 ⊕ W3 orthogonally, where W1 consists of
zero-mean functions constant on each projective line L (dim = Pk − 1), W2 consists of functions
constant on each coset Ci with zero sum over each line L (dim = Pk (q − 2), so W2 = {0} when
q = 2), and W3 consists of functions with zero sum over each coset Ci (dim = Pk (q − 1)(s − 1),
so W3 = {0} when k = 1).
(i) Every nontrivial Wj is an eigenspace of the normalized Laplacian LHk = I − D1k AHk with
exact eigenvalues
(1)

λk =

mk
,
Dk

(2)

λk =

qn − qk
(for q ≥ 3),
Dk

3

(3)

λk =

Dk + 1
(for k ≥ 2),
Dk

(6)


(2)

(3)

(1)

satisfying λk ≤ λk ≤ λk (for q ≥ 3, while at q = 2, Dk = mk − 1 and Hk = Kmk ).
Consequently, for every q ≥ 3 and every Φ : Xk → R,
DHk (Φ, Φ) ≥

qn − qk
VarνXk (Φ),
Dk

so

EntνXk (Φ2 ) ≤

Dk
c̃m DHk (Φ, Φ).
n
q − qk k

(7)
d
(ii) On the quotient graph HYk (s = 1, |Yk | = q d − 1, DYk = q d − q), W3 = {0}, λ(1) = qqd −1
>
1,
−q
and (when q ≥ 3) λ(2) = 1 (while at q = 2, W2 = {0} and HYk = K2d −1 ). Hence for every
Φ : Yk → R and every q ≥ 2, d ≥ 2,
DHYk (Φ, Φ) =

qd − 1
Var(Φ1 ) + Var(Φ2 ) ≥ VarνYk (Φ),
qd − q

EntνYk (Φ2 ) ≤ c̃qd −1 DHYk (Φ, Φ).
(8)

Proof. Let a ∈ CP
i ⊂ L be any vertex of Hk .
 For Φ ∈ W1 , L′ ̸=L rs Φ(L′ ) = −rs Φ(L), while the s − 1 neighbors in Ci \ {a} contribute
(1)

k
=m
(s − 1)Φ(L), so (AHk Φ)(a) = −((q − 2)s + 1)Φ(a) and λk = 1 + (q−2)s+1
Dk
Dk .
 For Φ ∈ W2 , sums over all other lines vanish, no edges connect Ci to other cosets in L, and
n
k
(2)
−s+1
= q D−q
.
Ci \ {a} contributes (s − 1)Φ(a), so (AHk Φ)(a) = (s P
− 1)Φ(a) and λk = DkD
k
k
 For Φ ∈ W3 (s ≥ 2), sums over other lines vanish and b∈Ci \{a} Φ(b) = −Φ(a), so (AHk Φ)(a) =

(3)

.
−Φ(a) and λk = DDk +1
k
P
(j)
Because W1 , W2 , W3 are pairwise orthogonal and span (R1)⊥ , DHk (Φ, Φ) = 3j=1 λk Var(Φj )
(formalized over Fin P × Fin r × Fin s → Z in Lean Theorems 11–12, together with cleared(2)
(3)
(1)
denominator inequalities in Lean Theorems 2–4). Combining λk ≤ λk ≤ λk with (5) yields (7),
and setting s = 1 gives (8).
To benchmark the spectral gain transparently against a standard path-comparison baseline,
we derive the 2-step Cauchy–Schwarz inequalities on HYk and Hk explicitly.
Proposition 2.2 (Internal 2-Step Cauchy–Schwarz Path-Comparison Baseline). Let q ≥ 3,
1 ≤ k ≤ n − 1, d = n − k + 1 ≥ 2, s = q k−1 , Gk := q n − q k , and DYk = q d − q.
(i) For every Φ : Yk → R, routing each obstructed same-line pair (ā, b̄) through all DYk cross-line
vertices w̄ yields


3(q − 2)
DYk + 4(q − 2)
DHYk (Φ, Φ) = 1 + d
DHYk (Φ, Φ).
(9)
DKqd −1 (Φ, Φ) ≤
qd − 2
q −2
(ii) For every Φ : Xk → R, routing each obstructed pair (a, b) through all Gk cross-line vertices
w yields


Dk
4(q − 2)s
DKmk (Φ, Φ) ≤
1+
DHk (Φ, Φ).
(10)
mk − 1
Gk
Proof. For (i), each of the (q d − 1)(q − 2) obstructed ordered pairs (ā, b̄) onPYk has DYk common
2
cross-line neighbors w̄, and Cauchy–Schwarz gives (Φ(ā) − Φ(b̄))2 ≤ D2Y
w̄ [(Φ(ā) − Φ(w̄)) +
k

(Φ(w̄) − Φ(b̄))2 ]. Summing over all obstructed (ā, b̄), each unobstructed directed edge (ā, w̄) of HYk
is used q−2 times as a first step and q−2 times as a second step, contributing weight 4(q−2)
DYk . Adding

P
P
4(q−2)
2
the unobstructed edges of HYk yields ā̸=b̄ (Φ(ā) − Φ(b̄))2 ≤ 1 + DY
ā∼H b̄ (Φ(ā) − Φ(b̄)) ;
k

Yk

DY +4(q−2)
normalizing by 2(q d − 1)(q d − 2) gives kqd −2
= 1 + 3(q−2)
. For (ii), every obstructed pair
q d −2
(a, b) on Xk (there are (q − 2)s obstructed partners per vertex) shares Gk = q n − q k cross-line
common neighbors w; the identical counting argument weights every cross-line edge by 1 + 4(q−2)s
Gk
4(q−2)s
and every intra-coset edge by 1 ≤ 1 + Gk , yielding (10) upon normalizing by 2mk (mk − 1).

4


2.2

Main All-q Log–Sobolev Upper Bound and Regime Analysis

Theorem 2.3 (All-q SLn (Fq ) Multipartite Spectral Hybrid LSI Upper Bound). For every integer
n ≥ 2 and every prime power q ≥ 2, define for 1 ≤ k ≤ n − 1 (mk = q n − q k−1 , d = n − k + 1,
Dk = q n − (q − 1)q k−1 − 1):

(
cmk ,
q = 2,
c2d −1 + c2k−1 , q = 2,
Bkdir (n, q) :=
BkQF (n, q) :=
Dk
 n
c̃m , q ≥ 3,
c̃qd −1 + cqk−1 , q ≥ 3.
q − qk k
Then the optimal log–Sobolev constant of the all-transvection walk on SLn (Fq ) satisfies:
(i) Hybrid Multipartite Spectral Upper Bound:
n−1


X

CLS SLn (Fq ) ≤ Bhyb (n, q) := cqn−1 +
min Bkdir (n, q), BkQF (n, q) .

(11)

k=1

P
At q = 2, (11) recovers Wang’s upper bound nk=1 c2n −2k−1 identically (since Bkdir (n, 2) =
cmk ≤ BkQF (n, 2) for all 1 ≤ k ≤ n − 1).
(ii) Quotient Spectral Dominance Over the Internal 2-Step Baseline: For every q ≥ 3


and d ≥ 2, c̃qd −1 = 1 + qd1−2 cqd −1 < 1 + 3(q−2)
cqd −1 strictly, reducing the single-step
q d −2
quotient multiplier excess relative to Proposition 2.2(i) by an exact factor of 3(q − 2) (Lean
Theorem 5).
(iii) Explicit Non-Asymptotic Regimes (n ≥ 3 vs. n = 2 vs. Fixed-q Floor):
 Regime q ≥ 3, n ≥ 3: For every n ≥ 3 and every prime power q ≥ 3,

2n
2n
12 n
Bhyb (n, q) − log SLn (Fq ) ≤
+ n
+
n
q − 3 q − q − 2 11 q n−1
n−2
n−1
X 2d
X j 
+
log q
+
(12)
qj − 2
qd − 3
j=2
d=2


27 log q
log q
≤
= O
q2
q2
uniformly in n ≥ 3 (the rational coefficient bound ≤ 27/q 2 and monotonicity in q are
formalized in Lean Theorem 13). Moreover, for any fixed prime power q ≥ 3, as n → ∞
the upper excess does not decay to 0 in n; instead it converges to the positive floor
∞ 


X
lim Bhyb (n, q) − log SLn (Fq ) = Σquot (q) :=
c̃qd −1 − log(q d − 1)

n→∞

d=2

(13)


4 log q − 1
log q
+O
,
=
q2
q3
with Σquot (3) ∈ (0.91255, 0.91256).
 Regime n = 2, q ≥ 3: Bhyb (2, q) − log |SL2 (Fq )| = (c̃q2 −1 − log(q 2 − 1)) + (cq − log q) =
log q−1
q
+ O( log
), which decays at the slower O((log q)/q) rate (leaving an O((log q)/q)
q
q2
2
vs. O((log q)/q ) gap relative to n ≥ 3).
 Regime q = 2, n ≥ 2: Recovering Wang’s bound (3) yields the faster O(n2 /2n ) excess,
refined to three explicit terms in Theorem 4.1(ii).
Proof. (i) Write g = (v1 , . . . , vn ) ∈ Gn,q by its columns and set Fk = σ(V1 , . . . , Vk ) (0 ≤ k ≤ n),
Mk = Eπn,q [f 2 | Fk ]. For a fixed linearly independent prefix v<k = (v1 , . . . , vk−1 ) with span Uk−1 ,
define the fibers B(v<k , a) := {g ∈ Gn,q : g<k = v<k , gk = a}
p (a ∈ Xk ) and B(v<k , ā) := {g ∈
Gn,q : g<k = v<k , gk + Uk−1 = ā} (ā ∈ Yk ), and let Ψk (a) := Eπn,q [f 2 | V<k = v<k , Vk = a]. By
5


P
martingale entropy telescoping [6, Proposition 2.1], Entπn,q (f 2 ) = nk=1 E[Ent(Mk | Fk−1 )]. For
Q
n
1 ≤ k ≤ n − 1, the number of SLn (Fq )-completions of (v<k , a) (a ∈ Xk ) equals q n−1 n−1
j=k+1 (q −
q j−1 ), independent of a (choosing vk+1 , . . . , vn−1 linearly independently leaves a unique
affine hyQn−1
n−1 satisfying det(v , . . . , v ) = 1). Hence |SL (F )| = q n−1
perplane
a
+U
of
size
q
0
1
n
n q
k=1 mk =
n−1
Qn
Qn−1 j 
d
(Lean Theorem 1), and conditioned on v<k , Vk is uniform on Xk , while
d=2 (q − 1)
j=1 q
Vn given v<n is uniform on a0 + Un−1 .
For the final column k = n, any distinct a, b ∈ a0 + Un−1 satisfy b − a ∈ Un−1 \ {0},
so a ∈
/ Un−1 + Fq (b − a) = Un−1 ; by (4), for every prefix v<n and every distinct ordered
pair (a, b) ∈ (a0 + Un−1 )2 , we may fix a deterministic transvection Θn (v<n , a, b) ∈ Tn,q with
τ |Un−1 = idUn−1 and τ (a) = b (zero obstructions). This yields E[Ent(Mn | Fn−1 )] ≤ cqn−1 Qn (f ),
where Qn (f ) = 12 E(g,τ )∼ρn [(f (τ g) − f (g))2 ] and ρn samples g ∼ πn,q , independently samples
b ∼ Unif((a0 + Un−1 ) \ {gn }), and sets τ = Θn (g<n , gn , b).
For each column 1 ≤ k ≤ n − 1, we obtain two valid upper bounds:
 Direct Spectral Bound (Bkdir ): For every prefix v<k and every unobstructed ordered edge (a, b)
of Hk , fix a deterministic transvection Θdir
k (v<k , a, b) ∈ Tn,q fixing Uk−1 and mapping a 7→ b.
Since det τ = 1, left multiplication by τ = Θdir
k (v<k , a, b) is a bijection
P B(v<k , a) → B(v<k , b);
1
2
2
the L reverse triangle inequality gives (Ψk (a) − Ψk (b)) ≤ |B(v<k ,a)| g∈B(v<k ,a) (f (τ g) − f (g))2 .
Averaging over the Dk unobstructed neighbors of a in Hk and applying Lemma 2.1(i) (or (5)
1
dir
at q = 2) yields E[Ent(Mk | Fk−1 )] ≤ Bkdir (n, q) Qdir
k (f ), where Qk (f ) = 2 E(g,τ )∼ρdir [(f (τ g) −
k

f (g))2 ] for the probability law ρdir
k on Gn,q × Tn,q obtained by sampling g ∼ πn,q , sampling
b ∼ Unif(NHk (gk )), and setting τ = Θdir
k (g<k , gk , b).
QF
 Quotient–Fiber Spectral Bound (Bk ): Refine step k by Fk−1/2 := σ(V<k , V k ) where V k = Vk +
Uk−1 ∈ Yk (size q d −1), so Ent(Mk | Fk−1 ) = Ent(Mk−1/2 | Fk−1 )+E[Ent(Mk | Fk−1/2 ) | Fk−1 ].
For every prefix v<k and every cross-line ordered edge (ā, b̄) of HYk , fix representatives a ∈ ā,
b ∈ b̄ and a deterministic transvection Θquot
(v<k , ā, b̄) ∈ Tn,q fixing Uk−1 with τ (a) = b; then
k
τ maps the entire coset ā = a + Uk−1 bijectively onto b̄ = b + Uk−1 and induces a bijection
B(v<k , ā) → B(v<k , b̄). Lemma 2.1(ii) gives E[Ent(Mk−1/2 | Fk−1 )] ≤ c̃qd −1 Qquot
(f ) (or
k
quot
quot
c2d −1 Qk (f ) at q = 2), where ρk
samples g ∼ πn,q , samples b̄ ∼ Unif(NHYk (gk + Uk−1 )),
quot
and sets τ = Θk (g<k , gk + Uk−1 , b̄). Conditioned on (v<k , ā), Vk is uniform on the general
affine coset ā = a + Uk−1 of size q k−1 ; every distinct pair (x, y) ∈ ā2 satisfies y − x ∈ Uk−1 \ {0}
and thus has zero transvection obstructions by (4), yielding E[Ent(Mk | Fk−1/2 )] ≤ cqk−1 Qfib
k (f )
fib
for the analogous probability law ρk on Gn,q × Tn,q (for k = 1, U0 = {0}, |ā| = 1, and c1 = 0).
To collapse any local energy Q(f ) = 12 E(g,τ )∼ρ [(f (τ g) − f (g))2 ] (for any probability law ρ
on Gn,q × Tn,q ) to En,q (f, f ), average over (L, R) ∼ Unif(GLn (Fq ) × SLn (Fq )) via fL,R (g) :=
f (LgL−1 R) (g ∈ SLn (Fq )). Because SLn (Fq ) ⊴ GLn (Fq ), g 7→ LgL−1 R preserves πn,q and hence
2 ) = Ent
2
Entπn,q (fL,R
πn,q (f ), while

fL,R (τ g) − fL,R (g) = f (Lτ L−1 )(LgL−1 R) − f (LgL−1 R) = f (SX) − f (X).
Crucially, Tn,q forms a single GLn (Fq )-conjugacy class for every n ≥ 2 and every prime power
q ≥ 2 (including n = 2, q odd, where T2,q splits into two SL2 (Fq )-classes): given any two
transvections I + u ⊗ φ and I + u′ ⊗ φ′ (φ(u) = 0 = φ′ (u′ )), extending u ∈ ker φ and u′ ∈ ker φ′
to bases (u, e2 , . . . , en ) and (u′ , e′2 , . . . , e′n ) with φ = e∗n , φ′ = (e′n )∗ produces L ∈ GLn (Fq ) with
L(I +u⊗φ)L−1 = I +u′ ⊗φ′ . By Orbit–Stabilizer, S = Lτ L−1 ∼ µn,q for every fixed τ ∈ Tn,q , and
given (L, g, τ ), X = LgL−1 R is uniform on SLn (Fq ) independently of S. Thus (S, X) ∼ µn,q ⊗πn,q ,
quot fib
so EL,R [Q(fL,R )] = En,q (f, f ) identically for every ρ ∈ {ρn , ρdir
, ρk }, proving (11). At q = 2,
k , ρk
writing δ(m) := cm − log m > 0 (m ≥ 2), δ(2) = 1 − log 2 > δ(3) = 2 log 2 − log 3 and for x ≥ 3,
δ ′ (x) = − x log(x−1)−2(x−2)
< 0 (since g(x) := x log(x − 1) − 2(x − 2) has g(3) = 3 log 2 − 2 > 0,
x(x−2)2
x−2
d
k−1 ≥ 2
g ′ (3) = log 2 − 12 > 0, and g ′′ (x) = (x−1)
2 > 0). Hence for a = 2 − 1 ≥ 3 and b = 2
(k ≥ 2), cab − ca − cb = δ(ab) − δ(a) − δ(b) < −δ(b) < 0 (and at k = 1, c1 = 0), proving
Bkdir (n, 2) ≤ BkQF (n, 2) for all n ≥ 2, 1 ≤ k ≤ n − 1.

6


(ii) Immediate from Lemma 2.1(ii) (c̃qd −1 = (1 + qd1−2 )cqd −1 ) and Proposition 2.2(i) since
1 < 3(q − 2) for all q ≥ 3 (Lean Theorem 5).
m
2 log m
(iii) For every integer m ≥ 4, log(1−m−1 ) < 0 gives cm −log m < log
m−2 and c̃m −log m < m−2 .
For n ≥ 3 and q ≥ 3, bound Bhyb (n, q) above by taking Bkdir at k ∈ {1, 2} and BkQF at 3 ≤ k ≤ n−1:
log q
 k = 1: D1 = q n − q = G1 (Lean Theorem 4), so B1dir − log m1 = c̃qn −1 − log(q n − 1) ≤ 2n
q n −3 .
q−1
24
n
2
n−1 , and m = q n − q ≥ 24 gives c̃
2
 k = 2: D
2
m2 ≤ 22 n log q =
G2 = 1 + q n −q 2 , q − q ≥ (q − 1)q
2n log q
12 n log q
12
dir
11 n log q, so B2 − log m2 ≤ q n −q−2 + 11 q n−1 .

 3 ≤ k ≤ n − 1: d = n − k + 1 ∈ {2, . . . , n − 2} and j = k − 1 ∈ {2, . . . , n − 2}, so
q
q
BkQF − log mk ≤ 2dqdlog
+ jqlog
j −2 .
−3
log q
 k = n: cqn−1 − log q n−1 ≤ (n−1)
.
q n−1 −2

P
M −d +
Summing yields the first inequality of (12). By the exact telescoping identity (q−1)2 M
d=2 dq
M
−1
(M + 1)q − M = (2q − 1)q
and termwise rational bounds (all formally machine-checked in Lean
54
36
45
135
8163
27
Theorem 13), the parenthesized coefficient of log q is ≤ 4q92 + 11q
2 + 11q 2 + 4q 2 + 28q 2 = 308 q 2 < q 2
for all n ≥ 3, q ≥ 3.
For the fixed-q limit (13), split the column sum at Kn := ⌊n/2⌋: for 1 ≤ k ≤ Kn , Bkdir −
log mk = O(n(log q)q k−n−1 ) so summing k = 1, . . . , Kn contributes O(n(log q)q −n/2 ) → 0. For
Kn < k ≤ n − 1, BkQF − log mk = (c̃qd −1 − log(q d − 1)) + (cqk−1 − log q k−1 ) where the fiber terms
k
(k − 1 ≥ Kn ) sum to O(n(log q)q −n/2 ) → 0, while for every fixed d = n − k + 1 ≥ 2, D
Gk →
q d −(q−1)
> 1 implies Bkdir − log mk = Θ(n log q) → ∞ whereas BkQF − log mk → c̃qd −1 − log(q d − 1).
q d −q
Thus min(Bkdir , BkQF ) = BkQF for all sufficiently large n and fixed d, proving (13), and expanding
2 −2)
q
c̃q2 −1 − log(q 2 − 1) = 2 log(q
+ log(1 − q21−1 ) = 4 logq2q−1 + O( log
) yields the leading term. At
q 2 −3
q4
QF
log
q−1
log
q
n = 2, q ≥ 3, B1dir (2, q) = c̃q2 −1 = B1 (2, q), giving
+ O( q2 ).
q

Corollary 2.4 (Universal Upper Excess Ceiling Across All n ≥ 2, q ≥ 2). For every integer n ≥ 2
and every prime power q ≥ 2,
Bhyb (n, q) − log SLn (Fq ) < 1.12.
Proof. We partition all (n, q) into four exhaustive branches, each certified by exact rational
arithmetic in Module M2 of data/verification report.json: (1) For q ≥ 7 and n ≥ 3,
q
q
Theorem 2.3(iii) (Lean Theorem 13) gives excess ≤ 27 qlog
; since q 7→ log
is strictly decreasing
2
q2
log 7
on [2, ∞), this is ≤ 27 49
< 1.0723 < 1.12. (2) For q ∈ {3, 4, 5} and n ≥ 3, taking Bkdir for
1 ≤ k ≤ K and BkQF for k > K yields an upper bound strictly decreasing in n for n ≥ N0 (with
(K, N0 ) = (4, 8) at q = 3 giving < 1.0464, and (K, N0 ) = (3, 5) at q = 4, 5 giving < 0.7617 and
< 0.4720), while the finite remaining pairs n < N0 are certified directly in Module M2 (peaking at
(4, 3) with 1.111671–1.111672 < 1.12). (3) For n = 2 and q ≥ 3, q = 3, 4 give < 0.803, < 0.684,
1
4
and for q ≥ 5 the decreasing bound ( q24−3 + q−2
) log q ≤ ( 22
+ 13 ) log 5 < 0.8292 < 1.12. (4)
For q = 2 and n ≥ 2, n ∈ {2, 3, 4, 5} are directly < 0.80, and for n ≥ 6 each term satisfies
2 log 2
log 2
log 2
cmk − log mk ≤ 2nn−1
, summing to ≤ 2nn−1
≤ 36 30
< 0.8318 < 1.12.
−2
−2

3

Universal Strict Lower Bounds and Two-Shell K3,3 Witness

Wang [6] uses the Dirac indicator 1{e} to establish the baseline lower bound CLS (n) ≥ log |GLn (F2 )|.
Perturbing 1{e} along the transvection shell Tn,q proves that this baseline is never attained for
any n ≥ 2, q ≥ 2.
Theorem 3.1 (Universal Strict Lower Bound and Two-Shell K3,3 Witness). Let n ≥ 2, q ≥ 2 be
n
n−1 −1)
a prime power, N := |SLn (Fq )|, and d := |Tn,q | = (q −1)(q
.
q−1
7


Upper excess at n = 20
2.0

q
)
Internal 2-step baseline (Prop. 2.2): O( log
q

1.5

1.0
Theorem 2.3 (Spectral
q
Hybrid): O( log
)
q2
q = 101: 0.00174 vs. 0.2737
(157.4× vs. Prop. 2.2)

0.5

q (log scale)
3

4

5

7

11

16

101

Figure 1: Certified upper excess Bhyb (20, q) − log |SL20 (Fq )| of Theorem 2.3 (solid blue) compared
against the internal 2-step Cauchy–Schwarz path-comparison baseline of Proposition 2.2 (dashed
red) across prime powers q ∈ {3, 4, 5, 7, 11, 16, 101} (Module M2).
Table 1: Certified pure-Q excess Bhyb (n, q) − log |SLn (Fq )| vs. the internal 2-step Cauchy–Schwarz
baseline of Proposition 2.2 (Module M2).
(n, q)

Internal 2-step baseline

Spectral Hybrid (Thm. 2.3)

Gain vs. Prop. 2.2

Scaling regime

(20, 2)
(2, 3)
(4, 3)
(20, 3)
(20, 4)
(20, 5)
(20, 11)
(20, 101)

0.000263–0.000264
1.451424–1.451425
2.224802–2.224803
2.017042–2.017043
2.025177–2.025178
1.904281–1.904282
1.297161–1.297162
0.273674–0.273675

0.000263–0.000264
0.802787–0.802788
1.111671–1.111672
0.912647–0.912648
0.514169–0.514170
0.338727–0.338728
0.084115–0.084116
0.001738–0.001739

1.00× (Wang [6])
1.81×
2.00× (grid peak)
2.21×
3.94×
5.62×
15.42×
157.4×

O(n2 /2n )
O(log q/q)
< 1.12 (Cor. 2.4)
floor Σquot (3) ≈ 0.91255
O(log q/q 2 )
O(log q/q 2 )
O(log q/q 2 )
O(log q/q 2 )

(i) Exact Internal Shell Degree: For every fixed τ0 ∈ Tn,q , the number of σ ∈ Tn,q such
that στ0 ∈ Tn,q is exactly
kT := 2q n−1 − q − 2 ≤ d − 1.
(14)
(ii) Universal Strict Lower Bound: For every ε > 0, the shell perturbation fε := 1{e} +ε1Tn,q
has exact Dirichlet form and entropy

1
En,q (fε , fε ) =
1 − 2ε + (d − kT )ε2 ,
(15)
N

1
Entπn,q (fε2 ) =
log N + dε2 log(N ε2 ) − (1 + dε2 ) log(1 + dε2 ) .
(16)
N
Consequently, for every n ≥ 2 and every prime power q ≥ 2,
log |SLn (Fq )|
> log SLn (Fq ) .
(17)
3 |Tn,q |
2 log q 
log |SLn (Fq )|
The additive lower excess
= O nq2n−2
certifies strict separation for all (n, q)
3|Tn,q |
CLS SLn (Fq )


≥ log SLn (Fq ) +

q
without matching the O( log
) upper-bound scale of Theorem 2.3(iii) (or the O(n2 /2n ) scale
q2
at q = 2).
(iii) Two-Shell Witness on SL2 (F2 ) ∼
= S3 (K3,3 ): Taking the 2-shell test function f9/25,1/5 :=
9
1{e} + 25
1T2,2 + 51 1G2,2 \({e}∪T2,2 ) (scaled to integer values (25, 5, 5 | 9, 9, 9)) yields
1

(625 log 625 + 50 log 25 + 243 log 81) − 153 log 153
CLS SL2 (F2 ) ≥ 6
∈ (2.2029, 2.2030),
48

8


upgrading Wang’s log 6 ≈ 1.7918 and closing > 69.1% of the gap to Wang’s upper bound
2 log 2 + 1 ≈ 2.3863. Within the symmetric 2-parameter shell family fε,δ := 1{e} + ε1T2,2 +
9 39
δ1G2,2 \({e}∪T2,2 ) , the optimum is ≈ 2.20314 (with certified rational point ( 25
, 200 ) exceeding
2.2031 in Module M3; global optimality over all functions on S3 is not claimed).
Proof. (i) Write τ0 = I + u0 ⊗ φ0 (φ0 (u0 ) = 0) and σ = I + u ⊗ φ ∈ Tn,q . Then στ0 − I = u ⊗ φ +
u0 ⊗ φ0 + φ(u0 ) u ⊗ φ0 . For στ0 ∈ Tn,q , we need rank(στ0 − I) = 1 and (στ0 − I)2 = 0. If u ∈
/ Fq u0
and ker φ ̸= ker φ0 , then im(στ0 − I) = Fq u + Fq u0 has dimension 2 (choosing x ∈ ker φ0 \ ker φ
gives (στ0 − I)x = φ(x)u ̸= 0, while y ∈ ker φ \ ker φ0 gives (στ0 − I)y = φ0 (y)(u0 + φ(u0 )u),
linearly independent of u). Conversely, if u ∈ Fq u0 (say u = u0 after rescaling φ), then φ(u0 ) = 0
and στ0 − I = u0 ⊗ (φ + φ0 ) is a nonzero rank-1 nilpotent operator iff φ ∈ {u0 }⊥ \ {0, −φ0 },
giving q n−1 − 2 choices for σ. Dually, if ker φ = ker φ0 (say φ = φ0 ), then στ0 − I = (u + u0 ) ⊗ φ0
gives q n−1 − 2 choices u ∈ ker φ0 \ {0, −u0 }. The intersection (u ∈ Fq u0 and ker φ = ker φ0 )
consists of the q − 2 scalar multiples I + c(u0 ⊗ φ0 ) with c ∈ Fq \ {0, −1}. By inclusion–exclusion,
kT = 2(q n−1 − 2) − (q − 2) = 2q n−1 − q − 2, and kT + 1 ≤ d for all n, q ≥ 2 (Lean Theorem 7).
(ii) Counting edges of the Cayley graph (Gn,q , Tn,q ) weighted by 2N1 d : 2d directed edges
connect e and Tn,q (each contributing (1 − ε)2 ), dkT directed edges lie inside Tn,q (contributing 0),
and 2d(d−1−kT ) directed edges connect Tn,q to Gn,q \({e}∪Tn,q ) (each contributing ε2 ). Summing
yields (15) (also verified directly on the real Cayley edges of 5 finite groups in Module M1 and in
2
Lean Theorem 15 for SL2 (F3 )). Direct expansion of Entπn,q (fε2 ) with E[fε2 ] = 1+dε
gives (16).
N
2
Subtracting (log N ) En,q (fε , fε ) cancels the leading log N and dε log N terms identically:


N Entπn,q (fε2 )−(log N ) En,q (fε , fε ) = 2ε log N +kT ε2 log N +dε2 log(ε2 )−(1+dε2 ) log(1+dε2 ).
For every n ≥ 2 and every prime power q ≥ 2, d ≥ 3, kT ≥ 0,
N ≥ 6, and N ≥ qd ≥ 2d (at n = 2,
Qn−1
2
n−1
n
n
N = q(q − 1) = qd; for n ≥ 3, N = q
(q − 1)(q − q) j=3 (q n − q j−1 ) ≥ q n (q − 1)d ≥ qd).
1
1
Substituting ε := 2d
and using (1 + x) log(1 + x) ≤ x + x2 (x = 4d
> 0) and log(2d) ≤ log N gives

 log N
log(2d)
1
1
N Entπn,q (fε2 ) − (log N ) En,q (fε , fε ) ≥
−
−
−
2
d
2d
4d
16d


13
log N
1 1
log N −
>
,
≥
d 2
48
3d
13
T
because 16 log N ≥ 16 log 6 > 48
. Since N En,q (f1/(2d) , f1/(2d) ) = 1 − d1 + d−k
< 1, dividing
4d2
yields (17).
∼
with T2,2 is K3,3 . Scaling f9/25,1/5 by 25 yields
P (iii) On 2G2,2 = S3 , the CayleyPgraph P
2
g∈G2,2 f (g) = 918 = 6 · 153 and
g∈G2,2
τ ∈T2,2 (f (τ g) − f (g)) = 1728 = 36 · 48 (verified
directly on the actual 2 × 2 matrix Cayley graph of SL2 (F2 ) in Lean Theorem 14 and Module M1).
Exact rational logarithm evaluation in Module M3 certifies (2.2029, 2.2030) and gap closure
> 69.1%.

4

Exact 3-Term Erdős–Borwein and All-q Euler Expansions

P
1
Define the Erdős–Borwein constant E2 := ∞
r=1 2r −1 [3, 1], the q = 2 Euler constant CEuler :=
−r
P
P∞
− log(1−2 )
− r=1 log(1 − 2−r ), Klog := ∞
, and for every prime power q ≥ 2 the q-Euler
r=1
1−2−r
P
(2)
∞
constant CEuler (q) := − r=2 log(1 − q −r ).
Theorem 4.1 (Erdős–Borwein Expansion of Wang’s q = 2 Sum and All-q Euler Sandwich).
(i) Certified Constants (Module M4):
E2 ∈ (1.606695, 1.606696), CEuler ∈ (1.242062, 1.242063), Klog ∈ (2.055838, 2.055839).

9


(ii) Exact 3-Term Expansion of Wang’s q = 2 Upper-Bound Sum: Writing mk =
2n − 2k−1 in Wang’s upper bound (3) [6],
 2
n
X
n2 log 2 + (E2 log 2 − 1)n − E2 − Klog
n
(cmk − log mk ) =
+O n ,
n
2
4

(18)

k=1

and log |GLn (F2 )| = n2 log 2 − CEuler + 2−n + O(4−n ). Combining these expansions with
Wang’s sandwich (3) yields CLS (GLn (F2 )) = n2 log 2 − CEuler + O(n2 /2n ) with explicit
leading constant −CEuler .
(iii) All-q Group Order and
Regime-Calibrated LSI Sandwich: For every prime power
2 −1 Qn
n
−r
n2 −1 (Lean Theorem 8), so
q ≥ 2, |SLn (Fq )| = q
r=2 (1 − q ) ≤ q
(2)

log SLn (Fq ) = (n2 − 1) log q − CEuler (q) +

1
+ O(q −2n ).
(q − 1)q n

Combining Theorems 2.3 and 3.1 yields:
 for all n ≥ 3 and prime powers q ≥ 3:

(2)
(n2 − 1) log q − CEuler (q) < CLS SLn (Fq )
(2)

≤ (n2 − 1) log q − CEuler (q) +

27 log q
1
+
+ O(q −2n );
2
q
(q − 1)q n

q
 for n = 2 and prime powers q ≥ 3: the upper excess scales as log qq−1 + O( log
), with
q2
−2
log |SL2 (Fq )| = 3 log q + log(1 − q );
 for q = 2 and n ≥ 2: CLS (GLn (F2 )) = n2 log 2−CEuler +O(n2 /2n ) via Wang [6] and (18).
m−1
m
Proof. For m ≥ 3, expanding cm − log m = log(m−1)
+ log(1 − m−1 ) = log m
+ O( log
) at
m−2
m2
mk = 2n (1 − 2−r ) (r := n − k + 1 ∈ {1, . . . , n}) gives

cmk − log mk =

n
n log 2 + log(1 − 2−r ) − 1
+
O
.
2n (1 − 2−r )
4n

Using 1−21 −r = 1 + 2r1−1 and summing over r = 1, . . . , n yields
n
X
n log 2 − 1
r=1

1 − 2−r

= n2 log 2+(E2 log 2−1)n−E2 +O

n
2n

,

n
X
log(1 − 2−r )
r=1

1 − 2−r

= −Klog +O(2−n ),

proving (18) (corroborated in Module M4 with ratio ∈ (1.000035, 1.000036) at n = 16 and
(2)
∈ (1.000002, 1.000003) at n = 20). For general q, log |SLn (Fq )| = (n2 − 1) log q − CEuler (q) −
P
(2)
1
−r
2
−2n ). Certified brackets for
r>n log(1 − q ) = (n − 1) log q − CEuler (q) + (q−1)q n + O(q
(2)

E2 , CEuler , Klog , and CEuler (q) (q ∈ {2, 3, 4, 5, 7, 11}) are computed via exact tail enclosures
in Module M4.

5

Formal Verification and Reproducibility

Our companion verification bundle provides two deterministic, independent verification layers:
1. Zero-Dependency Lean 4.36.0 Kernel (lean/TransvectionLSIExt.lean): Compiles
under lean -DwarningAsError=true with 0 sorry, 0 warnings, and 0 Classical.choice
across 15 theorems (4 strictly 0-axiom kernel certificates and 11 [propext, Quot.sound]
theorems, Table 3; verbatim #print axioms log in data/lean axioms audit.txt).

10


Table 2: Summary of exact rational certificates in data/verification report.json (all PASS,
pytest 8/8).
Mod. Certified Result

Exact Verification Scope

M1

Real Cayley graphs &
matrix-action Hk

M2

Spectral Hybrid vs.
Prop. 2.2 & ceiling

M3

Strict LBs & 2-shell K3,3

M4

Erdős–Borwein & q-Euler

Full Cayley graphs SL2 (F2 ), SL2 (F3 ), SL2 (F4 ) (prime
power F2 [x]/(x2 + x + 1)), SL2 (F5 ), SL3 (F2 )
(|G| = 168, |T | = 21): exact |G|, |T |, kT , connectivity,
tr(A), tr(A2 ), tr(A3 ) = |G||T |kT , SLn /GLn conjugacy
classes, edge-level 1-/2-shell Dirichlet sums; extra
transvection checks on SL3 (F3 ), SL3 (F4 ); edge-for-edge
matrix-action equivalence to Hk and exact 3-mode
eigenvectors across 6 triples (n ∈ {2, 3}, q ∈ {3, 4, 5})
48-point (q, n) grid (q ∈ {2..101}, n ∈ {2..20}): max
excess < 1.12, > 156× gain at (20, 101) vs. internal
2-step baseline; PLUS exhaustive branch-by-branch
rational certification of Corollary 2.4 (< 1.12 for all
n ≥ 2, q ≥ 2)
N
Strict beat CLS ≥ log N + log
> log N across 12 (n, q)
3d
pairs (incl. q = 4); 2-shell K3,3 certifies (2.2029, 2.2030)
(> 69.1% gap) and 2-parameter family point
9
39
( 25
, 200
) > 2.2031
(2)
Certified brackets for E2 , CEuler , Klog , CEuler (q)
(q ∈ {2..11}), and q = 2 3-term ratios at n = 16
(1.000035–1.000036) and n = 20 (1.000002–1.000003)

2. Deterministic Zero-Float, Zero-True-Division Python Suite (src/verify
transvection lsi ext.py): Pure standard library (AST audit: 0 float literals, 0
true divisions, 0 float()/math imports), passing pytest -W error (8/8 tests in
2.71 s on Linux) and reproducing data/verification report.json (canonical payload
SHA-256 0d081114791a3a4f1d3317b6bce2927dc27e10186b44a436e465930a93427559; LF
file SHA-256 e6877cb42eff944843b409545436c00470ec97df8cfda68268555ac8d4c404b9,
10,327 bytes), summarized in Table 2.
Remark 5.1 (Honest Formalization Boundary). Table 3 maps each Lean 4.36.0 theorem strictly
1 : 1 to what the kernel actually proves: the concrete three-subspace orthogonal decomposition
and discrete Rayleigh-quotient spectral gap of the literal adjacency operator AHk on Fin P ×
Fin r × Fin s → Z (Theorems 11–12), the exact rational 27/q 2 bound and q-monotonicity of the
excess-coefficient sum in (12) (Theorem 13), explicit 2 × 2 matrix Cayley-graph and column-action
verification for SL2 (F2 ) and SL2 (F3 ) (Theorems 14–15), and the underlying combinatorial and
cleared-denominator inequalities (Theorems 1–10). Real-analytic entropy telescoping, Diaconis–
Saloff-Coste’s complete-graph LSI [2], L2 -fiber reverse triangle inequalities, general-n, q GLn (Fq )×
SLn (Fq ) Orbit–Stabilizer averaging, and logarithm tail expansions are proved in prose and
corroborated by the exact rational Python suite in Modules M1–M4.

References
[1] Peter B. Borwein. On the irrationality of

P

1
q n +r . J. Number Theory, 37(3):253–259, 1991.

[2] Persi Diaconis and Laurent Saloff-Coste. Logarithmic Sobolev inequalities for finite Markov
chains. Ann. Appl. Probab., 6(3):695–750, 1996.
[3] Paul Erdős. On arithmetical properties of Lambert series. J. Indian Math. Soc., 12:63–66,
1948.
[4] Leonard Gross. Logarithmic Sobolev inequalities. Amer. J. Math., 97(4):1061–1083, 1975.

11


Table 3: Complete 1 : 1 Lean 4.36.0 axiom audit for lean/TransvectionLSIExt.lean (15
theorems, 0 sorry, 0 Classical.choice).
# Lean 4 Theorem Identifier

Exact Machine-Checked Statement

Axioms

1

slnq quotient fiber order eq

[propext, Quot.sound]

2

multipartite cross block
orthogonality int
quotient multipartite
dirichlet ge variance
direct column three
eigenvalue domination
spectral strictly beats
two step all q ge 3

Algebraic product identity
slOrderQuotientFiber = slOrderDirect
Zero cross-term crossBlockEnergy split on
zero-sum List Int
Cleared-denominator inequality
(q d − 1)V1 + (q d − q)V2 ≥ (q d − q)(V1 + V2 )
Gk ≤ Dk + 1 ≤ mk , weighted sum bound, and
k = 1 ⇒ Dk = Gk
Cleared inequality
(q d − 2) + 3 ≤ (q d − 2) + 3(q − 2) and 9 ≤ q d
(∀q ≥ 3, d ≥ 2)
(q − 1) · geomSum q n · (q n−1 − 1) =
(q n − 1)(q n−1 − 1)
(q − 1)(2q n−1 − q − 1) ≤ (q n − 1)(q n−1 − 1)
(kT + 1 ≤ |Tn,q |)
slOrderDirect q n <= q^(n*n - 1) (∀n ≥ 2)
Integer arithmetic identities for 1- and 2-shell
K3,3 formulas
Finite evaluations of slOrderDirect, Dk ,
crossBlockEnergy
Literal neighbor-sum operator lapHk on
Fin P × Fin r × Fin s → Z: exact W1 , W2 , W3
eigenspace equations
Canonical 3-block orthogonal split, exact
Rayleigh identity, and universal discrete
spectral gap ⟨Φ, LHk Φ⟩ ≥ (Dk − s + 1)∥Φ∥2 (∀
zero-sum Φ; s = 1 ⇒≥ Dk ∥Φ∥2 )
Exact telescoping sum plus universal QPos
bound excessCoeffSum n q <= 27/q^2 and
q-monotonicity (∀n, q ≥ 3)
Explicit 2 × 2 matrix enum. of SL2 (F2 ):
|G| = 6, |T | = 3, kT = 0, actual Cayley traces
(0, 18, 0) and 2-shell Dirichlet sum 1728
Explicit 2 × 2 matrix enum. of SL2 (F3 ):
|G| = 24, |T | = 8, kT = 1, split SL2 (4 + 4) vs.
single GL2 (8) class, actual Cayley traces
(0, 192, 192), 1-shell sum 3696, and exact action
match to H1

3
4
5

6

transvection count identity

7

transvection shell neighbor
count le
8 q sl order le pow nsq minus one
9 k33 two shell dirichlet
exact cert
10 q2 zero obstruction and
eigenvalue cert
11 hk concrete three eigenspaces

12 hk concrete orthogonal
rayleigh gap

13 excess sum universal q2
bound and monotone
14 sl2 f2 actual cayley graph cert

15 sl2 f3 actual cayley
graph and action cert

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
none (0 axioms)
none (0 axioms)
[propext, Quot.sound]

[propext, Quot.sound]

[propext, Quot.sound]

none (0 axioms)

none (0 axioms)

[5] Martin Hildebrand. Generating random elements in SLn (Fq ) by random transvections. J.
Algebraic Combin., 1(2):133–150, 1992.
[6] Xumin Wang. The asymptotically sharp logarithmic Sobolev constant for the all-transvection
walk on GLn (F2 ), 2026. Preprint, arXiv:2611.41115.

12
