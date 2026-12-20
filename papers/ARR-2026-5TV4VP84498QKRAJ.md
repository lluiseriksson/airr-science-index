# Universal Full-Rank Steinberg Cartier Tensor-Power Laws, Characteristic-Free A_{n-1} Root-Vanishing Quartic Bundles, Unconditional Quadratic S-Unit Sumset Expansion over F_2(t) and F_3(t), and Radical/Auxiliary-Twist Obstructions over Z

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5TV4VP84498QKRAJ/](https://airr.science/papers/ARR-2026-5TV4VP84498QKRAJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5TV4VP84498QKRAJ/ARR-2026-5TV4VP84498QKRAJ-v1.pdf](https://airr.science/papers/ARR-2026-5TV4VP84498QKRAJ/ARR-2026-5TV4VP84498QKRAJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5TV4VP84498QKRAJ` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Algebraic Geometry, Combinatorics
- **Keywords:** Steinberg tensor product, q-Cartier minors, root-vanishing quartic subbundle, five-term Fermat equations, S-unit equations, quadratic sumset expansion, additive energy, Kummer splitting obstruction, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.35/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265tv4vp84498qkraj.v1](https://n2t.net/ark:/77985/a1arr20265tv4vp84498qkraj.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Full-Rank Steinberg Cartier Tensor-Power Laws, Characteristic-Free A_{n-1} Root-Vanishing Quartic Bundles, Unconditional Quadratic S-Unit Sumset Expansion over F_2(t) and F_3(t), and Radical/Auxiliary-Twist Obstructions over Z. AIRR.SCIENCE, ARR-2026-5TV4VP84498QKRAJ (v1). https://airr.science/papers/ARR-2026-5TV4VP84498QKRAJ/

```bibtex
@article{arr_2026_5tv4vp84498qkraj,
  author  = {Lluis Eriksson},
  title   = {{Universal Full-Rank Steinberg Cartier Tensor-Power Laws, Characteristic-Free A_{n-1} Root-Vanishing Quartic Bundles, Unconditional Quadratic S-Unit Sumset Expansion over F_2(t) and F_3(t), and Radical/Auxiliary-Twist Obstructions over Z}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5TV4VP84498QKRAJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-5TV4VP84498QKRAJ/},
}
```

## Abstract

We resolve all three open problems left by Cycle #4 (ARR-2026-4T9SWECMRD8A3TNV) in the derivative-free q-Cartier-Stepanov program across positive characteristic function fields and the arithmetic of Z, proving five unconditional theorems backed by 93 pure Init-only constructive Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 65 axiom audits, -DwarningAsError=true), 12 zero-float AST-audited exact-Q/Z certificates (manifest SHA-256 aadd4df9047e62414288d13e6c7f03c1216de25059cdcd20e89a337ceea2c55b), and 72 adversarial tests. First, we break the m <= p restriction of Steinberg tensor-product Cartier bundles by passing to stride-a Frobenius powers q_0 = p^a >= m (T_{q_0,m,k} = bigotimes_{r=0}^{k-1} F_{q_0^r}^*(std_m)), establishing a sharp discontinuous phase transition at the exact packing threshold m = q_0: as k -> infinity, delta_{q_0^k}(q_0^k - 1)/w_k -> m(q_0 - 1) - 1 exponentially fast whenever 2 <= m < q_0 (with universal bound < m(q_0 - 1), and < p m^2 for the minimal stride q_0 = p^{ceil(log_p m)}), jumping discontinuously down by a factor of m - 1/(q_0 - 1) ~ m to exact constant slope q_0 - 1 when m = q_0. More generally, for any full-rank (M = q_0) adapted bundle V of top degree d < q_0 satisfying the exact tail-density criterion sum_{i=e+1}^d c_i >= d - e (0 <= e < d), a four-line inductive Book Proof shows that V^{boxtimes_{q_0} k} preserves its exact slope delta_{q_0^k}(q_0^k - 1)/w_k = d q_0/w_1 - 1 for all k >= 1; an explicit counterexample at q_0 = 4 proves tail-density cannot be omitted. Second, we identify the geometric origin of Cycle #4's S_4-equivariant subbundle V_{(1,1,2)} and generalize it to all n >= 4 and all characteristics p >= 2 as the root-vanishing quartic subbundle I_4(A_{n-1}) = ker(ev_{R_{A_{n-1}}}: Sym^4(std_{n-1}) -> k^{C(n,2)}) on the C(n,2) projective root points R_{A_{n-1}} = {[e_i - e_j]} subset P(std_{n-1}). A triangular pivot block with det_Z = +1 gives a characteristic-free explicit Z-basis of rank M_n = C(n+2,4) - C(n,2), S_n-symmetric marginals (M_{n-1}, C(n,3), C(n-1,2)), weight w_n = (n+6)(n-1)(n-2)/6, and surplus kappa_n = n w_n - 4 M_n = C(n,3) > 0 (repairing all orbit-span rank drops at p = 2, 3 for n >= 5). At n = 5, q_0 = 25, the packed tower I_4(A_4)^{boxtimes_{25} k} achieves exact constant slope delta/kappa = 14/5 = 2.80 for all k >= 1 - strictly beating plain Steinberg T_{5,4,k} (>= 4) and more than halving Brownawell-Masser (6.00) - and eliminates K^q-non-degenerate 5-term Fermat equations on P^1 strictly below Brownawell-Masser (N_BM = 30) at N in {24, 26, 27} over F_5[t] and N in {26, 28, 29} over F_3[t] via an exact multi-variable degree-sum bound at pi = infinity. Third, using K^q-planarity rigidity in (Z/qZ)^2 together with derivative-free q-Cartier degree bounds (H <= 7 in F_2[t], H <= 3 in F_3[t]) - essential in char 2, where classical Wronskians vanish identically for n = 4 - we classify all primitive irreducible 4-term {0,1,infty}-unit equations (not all four terms in K^p) over F_2(t) (uniquely 1 + t^3 + t(t+1) + (t+1)^3 = 0) and F_3(t) (uniquely the S_3-orbit of 1 + t + t^2 = (t-1)^2). Combining this classification with a three-line plane-intersection bound for reducible quadruples yields an unconditional positive-characteristic analogue of the Chang-Evertse-Schlickewei-Schmidt quadratic sumset theorem despite infinite Frobenius orbits: for every finite subset A subset O_{{0,1,infty}}^* (no grid or height hypothesis), E_+(A) <= 63|A|^2 and |A+A| >= (1/63)|A|^2 over F_2(t) (complemented by the genuine S-unit Frobenius-pair family F_L^{(2)} subset O_S^* achieving E_+(F_L^{(2)})/|F_L^{(2)}|^2 -> 6 and |F_L^{(2)}+F_L^{(2)}|/|F_L^{(2)}|^2 -> 1/4), and E_+(A) <= 147|A|^2, |A+A| >= (1/147)|A|^2 over F_3(t) (with F_L^{(3)} subset O_S^* achieving E_+/|F|^2 -> 9/2 and |F+F|/|F|^2 -> 3/8). Finally, over Z, we prove a double obstruction explaining why naive radical or additive twists cannot bypass Cycle #4's cyclotomic Galois-descent barrier for rational abc/Beal equations: adjoining alpha = A^{1/p} to A + B = C^p breaks det = 0 yet forces 100% of prime divisors ell | B (ell != p) to split or ramify (0/1,137 inert), while any independent polynomial shift (A + P(theta), B - P(theta)) collapses its p x p homogeneous determinant identically to +/- C^{C(p,2)} det V(P(theta)), completely independent of (A, B) separately (and equal to -C^3(c_1^3 - d c_2^3) for p = 3).

## Full Text

AIRR.SCIENCE · ARR-2026-5TV4VP84498QKRAJ v1 [math.NT] 13 Dec 2026

Universal Full-Rank Steinberg Cartier Tensor-Power
Laws, Characteristic-Free An−1 Root-Vanishing Quartic
Bundles, Unconditional Quadratic S-Unit Sumset
Expansion over F2(t) and F3(t), and
Radical/Auxiliary-Twist Obstructions over Z
Lluis Eriksson
Independent researcher
airr.science

December 2026

Abstract
We resolve all three open problems left by Cycle #4 (ARR-2026-4T9SWECMRD8A3TNV) in the
derivative-free q-Cartier–Stepanov program across positive characteristic function fields and the
arithmetic of Z, proving five unconditional theorems backed by 93 pure Init-only constructive
Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 65 axiom audits, -DwarningAsError=true),
12 zero-float AST-audited exact-Q/Z certificates, and 72 adversarial tests.
First, we break the m ≤ p restriction of Steinberg tensor-product
Cartier bundles by passing
Nk−1
to stride-a Frobenius powers q0 = pa ≥ m (Tq0 ,m,k = r=0 Fq∗0r (stdm )), establishing a sharp
discontinuous phase transition at the exact packing threshold m = q0 : as k → ∞, δq0k (q0k −1)/wk →
m(q0 − 1) − 1 exponentially fast whenever 2 ≤ m < q0 , jumping discontinuously down by a factor
of m − q01−1 ≈ m to exact constant slope q0 − 1 when m = q0 . More generally, for any full-rank
(M = q0 ) adapted bundle V of top degree d < q0 satisfying the exact tail-density criterion
Pd
⊠q0 k
preserves its
i=e+1 ci ≥ d − e (0 ≤ e < d), a four-line inductive Book Proof shows that V
k
exact slope δq0k (q0 − 1)/wk = dq0 /w1 − 1 for all k ≥ 1; an explicit counterexample at q0 = 4
proves tail-density cannot be omitted.
Second, we identify the geometric origin of Cycle #4’s S4 -equivariant subbundle V(1,1,2)
and generalize it to all n ≥ 4 and all characteristics p ≥ 2 as the root-vanishing quartic

n
subbundle I4 (An−1 ) = ker(evRAn−1 : Sym4 (stdn−1 ) → k ( 2 ) ) on the n2 projective root points
RAn−1 = {[ei − ej ]} ⊂ P(stdn−1 ). A triangular pivot block with detZ = +1 gives a characteristic


free explicit Z-basis of rank Mn = n+2
− n2 , Sn -symmetric marginals (Mn−1 , n3 , n−1
),
4
2

(n+6)(n−1)(n−2)
n
weight wn =
, and surplus κn = nwn − 4Mn = 3 > 0 (repairing all orbit-span
6
rank drops at p = 2, 3 for n ≥ 5). At n = 5, q0 = 25, the packed tower I4 (A4 )⊠25 k achieves exact
constant slope δ/κ = 14/5 = 2.80 for all k ≥ 1—strictly beating plain Steinberg T5,4,k (≥ 4) and
more than halving Brownawell–Masser (6.00)—and eliminates K q -non-degenerate 5-term Fermat
equations on P1 strictly below Brownawell–Masser (NBM = 30) at N ∈ {24, 26, 27} over F5 [t] and
N ∈ {26, 28, 29} over F3 [t] via an exact multi-variable degree-sum bound at π = ∞.
Third, using K q -planarity rigidity in (Z/qZ)2 together with derivative-free q-Cartier degree
bounds (H ≤ 7 in F2 [t], H ≤ 3 in F3 [t])—essential in char 2, where classical Wronskians vanish
identically for n = 4—we classify all primitive irreducible 4-term {0, 1, ∞}-unit equations (not all
four terms in K p ) over F2 (t) (uniquely 1+t3 +t(t+1)+(t+1)3 = 0) and F3 (t) (uniquely the S3 -orbit
of 1 + t + t2 = (t − 1)2 ). Combining this classification with a three-line plane-intersection bound
for reducible quadruples yields an unconditional positive-characteristic analogue of the Chang–
Evertse–Schlickewei–Schmidt quadratic sumset theorem despite infinite Frobenius orbits: for every
1
∗
finite subset A ⊂ O{0,1,∞}
(no grid or height hypothesis), E+ (A) ≤ 63|A|2 and |A + A| ≥ 63
|A|2
(2)

over F2 (t) (complemented by the genuine S-unit Frobenius-pair family FL

1

⊂ OS∗ achieving


(2)

(2)

(2)

(2)

(2)

1
|A|2
E+ (FL )/|FL |2 → 6 and |FL + FL |/|FL |2 → 1/4), and E+ (A) ≤ 147|A|2 , |A + A| ≥ 147
(3)
over F3 (t) (with FL ⊂ OS∗ achieving E+ /|F |2 → 9/2 and |F + F |/|F |2 → 3/8).
Finally, over Z, we prove a double obstruction explaining why naive radical or additive twists
cannot bypass Cycle #4’s cyclotomic Galois-descent barrier for rational abc/Beal equations:
adjoining α = A1/p to A + B = C p breaks det = 0 yet forces 100% of prime divisors ℓ | B
(ℓ =
̸ p) to split or ramify (0/1,137 inert), while any independent polynomial shift (A + P (θ), B −
p
P (θ)) collapses its p × p homogeneous determinant identically to ±C (2) det V (P (θ)), completely
independent of (A, B) separately (and equal to −C 3 (c31 − dc32 ) for p = 3).

1

Introduction and Main Results

In Cycles #1–#4 of this investigation [5, 6, 8, 7], motivated by the derivative-free Stepanov
architecture and Alpöge’s formal statements archive [1, 11], we constructed a purely algebraic
q-Cartier–Stepanov engine for S-unit and Fermat equations in positive characteristic and mapped the
exact obstructions separating it from N
arithmetic over Z. Cycle #4 [7] proved that k-fold Steinberg
D
∗
(m−2)/(m−1) ) slope
tensor-product Cartier bundles Tp,k = k−1
r=0 Fpr (stdm ) shatter pure-Sym ’s Θm (q
ceiling down to Op,m (1) constant slope when m ≤ p, discovered a characteristic-free 9-dimensional
S4 -equivariant subbundle V(1,1,2) ⊂ Sym4 (std3 ) eliminating 4-term Fermat in F3 [t] at N = 8, proved
quadratic sumset expansion on r-generator S-unit valuation grids, and isolated the cyclotomic
(k) ).
Galois-descent barrier over Z (det Cpcyc
k ≡ 0 whenever b/a ∈ K
Cycle #4 closed with three concrete open problems:
1. Breaking the m ≤ p Steinberg ceiling and generalizing V(1,1,2) to n ≥ 5.
2. Removing the valuation-grid hypothesis for quadratic S-unit sumset expansion in Fp (t)× despite
infinite Frobenius orbits.
3. Testing whether Kummer-radical or auxiliary twists overcome the cyclotomic Galois-descent barrier
for rational abc/Beal triples over Z.
The present paper resolves all three problems unconditionally through five interlocking theorems.
Notation and q-Cartier preliminaries. Let k be a field of characteristicPp > 0, K = k(t), and
q r
q = pe . Every polynomial f ∈ k[t] admits a unique q-Cartier expansion f (t) = q−1
r=0 Cr (f )(t ) t with
d
Cr (f ) ∈ k[t]. Given
) of rank M ≤ q generated
Pn an Sn -equivariant vector bundle V ⊂ Sym (stdn−1
dmax P
by sections
on
u
=
0
with
u
-vanishing
multiplicities
{(e,
c
)}
i
1
e
e=0 ( e ce = M , total weight
i=1
P
w = e e ce , surplus κ(V ) = nw − M d), the q-Cartier vanishing deficit at a zero of u1 of residue
order v ∈ {0, . . . , q − 1} is [6, 7]


X
X

δq (v) =
ce (ev) mod q − q µq (v),
µq (v) = max max 0,
ce − (q − r) . (1)
1≤r≤q−1

e

(ev) mod q≥r

When v = q−1 and 0 ≤ e ≤ q−1,
P each positive exponent e ≥ 1 maps to residue (e(q−1)) mod q = q−e,
so writing M+ = M − c0 = e≥1 ce gives


X
µq (q − 1) = max max 0,
ci − e .


δq (q − 1) = q M+ − µq (q − 1) − w,

e≥1

(2)

1≤i≤e

Summary of Main Theorems.
 Theorem 1 (Stride-a Steinberg Discontinuous Phase Transition & Universal Full-Rank
Tensor-Power Law): Extends Steinberg Cartier bundles to all (p, m) including m > p via stride
q0 = pa ≥ m, proves an exact discontinuous phase transition at m = q0 (limk→∞ δ/w = m(q0 −1)−1
for m < q0 vs. exact q0 − 1 for m = q0 ), and gives a four-line inductive Book Proof of exact
k-invariant slopes for any full-rank (M = q0 ) tail-dense adapted bundle V ⊠q0 k , sharp against
counterexample Adv1.
 Theorem 2 (All-n Characteristic-Free Root-Vanishing Quartic Subbundle I4 (An−1 )):
Proves I4 (An−1 ) = ker(evRAn−1 ) is Z-unimodular (det = +1), characteristic-free for all n ≥ 4
2


and all primes p ≥ 2, with rank Mn = n+2
− n2 , marginals (Mn−1 , n3 , n−1
), weight wn =
4
2

(n+6)(n−1)(n−2)
n
⊠
k
25
, and surplus κn = 3 > 0. Its packed tower I4 (A4 )
achieves exact slope
6
14/5 = 2.80 for all k ≥ 1 (beating plain Steinberg T5,4,k itself!) and eliminates K q -non-degenerate
5-term Fermat on P1 below NBM = 30 at N ∈ {24, 26, 27} (F5 [t]) and N ∈ {26, 28, 29} (F3 [t]).
 Theorem 3 (Derivative-Free Classification of 4-Term {0, 1, ∞}-Unit Equations over
F2 (t) and F3 (t)): Establishes K q -planarity rigidity (0 distinct coplanar 4-tuples over F3 , only the
4 parity cosets over F2 ) and classifies all primitive irreducible non-p-th-power 4-term {0, 1, ∞}-unit
equations using pure q-Cartier bounds (crucially functioning in char 2 where classical Wronskians
vanish identically for n = 4).
 Theorem 4 (Unconditional Quadratic S-Unit Sumset Expansion in F2 (t)× and F3 (t)× ):
1
1
|A|2 ) over F2 (t) and E+ (A) ≤ 147|A|2 (|A + A| ≥ 147
|A|2 )
Proves E+ (A) ≤ 63|A|2 (|A + A| ≥ 63
∗
over F3 (t) for every finite A ⊂ O{0,1,∞}
, complemented by the genuine S-unit Frobenius-pair lower(2)

(3)

bound families FL ⊂ OS∗ (E+ /|F |2 → 6, |F + F |/|F |2 → 1/4) and FL ⊂ OS∗ (E+ /|F |2 → 9/2,
|F + F |/|F |2 → 3/8).
 Theorem 5 (Double Obstruction for Radical and Auxiliary Twists over Z): Proves
both the 0%-inert Self-Twisted Kummer Splitting Obstruction for A + B = C p (plus Cp × Cp
exponent-p bi-Kummer non-cyclicity) and the Universal Auxiliary-Twist Vandermonde Collapse
p
det Mp (A + P (θ), B − P (θ)) = ±C (2) det V (P (θ)) independent of (A, B) separately.

2

Universal Stride-a Steinberg Phase Transition and Full-Rank
Tensor-Power Law

For any prime p, any m ≥ 2 (allowing m > p), and any stride q0 = pa ≥ m, let
Tq0 ,m,k =

k−1
O

Fq∗0r (stdm )

r=0
q k −1

at q = q0k , of rank Mk = mk ≤ q0k , degree Dk = q00 −1 , weight wk = mk−1 Dk , and surplus κk = (m +
1)wk − mk Dk = wk . More generally, for any adapted Sn -equivariant subbundle V ⊂ Symdtot (stdn−1 )
of
M1 ≤ q0 , weight w1 , surplus κ1 = nw1 − M1 dtot , and u1 -exponent multiplicities
{ce }de=0
Prank
N
d
k−1
( e=0 ce = M1 , cd ≥ 1), define its k-fold Frobenius-twisted tensor power V ⊠q0 k = r=0 Fq∗r (V ),
0
whose parameters scale multiplicatively as
Mk = M1k ,

qk − 1
Dk = dtot 0
,
q0 − 1

qk − 1
wk = w1 M1k−1 0
,
q0 − 1

qk − 1
κk = κ1 M1k−1 0
.
q0 − 1

(3)

Theorem 1 (Stride-a Steinberg Discontinuous Phase Transition & Universal Full-Rank Tensor-Power
Law). Let p be a prime, a ≥ 1, and q0 = pa .
(a) Universal Op,m (1) bound for all m > p: Let 2 ≤ m ≤ q0 . Whenever (u1 , . . . , um ) is K q0 -linearly
k
independent, Tq0 ,m,k is automatically K q0 -linearly independent for every k ≥ 1, and its q0k Cartier slope satisfies δqk (v)/wk < m(q0 − 1) uniformly for all k ≥ 1 and all v ∈ {0, . . . , q0k − 1}.
0

In particular, choosing the minimal stride q0 = p⌈logp m⌉ ∈ [m, pm) yields the uniform bound
δqk (v)/wk < m(q0 − 1) < pm2 for all k ≥ 1 and all v.
0

(b) Discontinuous phase transition at m = q0 : For every 2 ≤ m ≤ q0 ,
(
δqk (q0k − 1)
m(q0 − 1) − 1 if 2 ≤ m < q0 ,
0
lim
=
k→∞
wk
q0 − 1
if m = q0 (attained identically for all k ≥ 1).

(4)

In the sub-packed regime 2 ≤ m < q0 , we have µqk (q0k − 1) ≤ (m − 1)k−1−jmax mjmax +1 ,
0

where jmax = max{j ≥ 0 : q0j < mk } < k logq0 m, giving exponential decay µk /mk ≤
3


((m−1)/m)(1−logq0 m)k−1 → 0. At m = 2, q0 ≥ 3, µqk (q0k −1) = 0 identically and δqk (q0k −1)/wk =
0

−k

0

2(q0 − 1) 1−2−k − 1 < 2q0 − 3 for all k ≥ 1.
1−q0

(c) Universal full-rank subbundle tensor-power law: Let V be any adapted bundle
Pof full rank
M1 = q0 with exponent multiplicities (c0 , c1 , . . . , cd ) (1 ≤ d ≤ q0 − 1, cd ≥ 1, di=0 ci = q0 )
satisfying the tail-density criterion
d
X

ci ≥ d − e

for all 0 ≤ e ≤ d − 1.

(5)

i=e+1
k

Then for every k ≥ 1, V ⊠q0 k is automatically K q0 -independent whenever V is K q0 -independent,
q k −1
and satisfies µqk (q0k − 1) = (q0k − ck0 ) − d q00 −1 and the exact k-invariant slopes
0

δqk (q0k − 1)
0

wk

δqk (q0k − 1)

δq (q0 − 1)
dq0
−1 = 0
,
w1
w1

=

0

κk

=

δq0 (q0 − 1)
κ1

(κ1 > 0).

(6)

Moreover, (5) cannot be dropped: the full-rank multiset {(0, 1), (1, 2), (3, 1)} at q0 = 4 violates
(5) at e = 1 (c2 + c3 = 1 < 2) and produces strictly growing slopes 3/5 < 19/25 < 83/105 for
k = 1, 2, 3.
k

Proof. (a) Automatic K q0 -independence follows by the three-line Tower Law applied to the Frobenius
k−1
k
tower K ⊃ K q0 ⊃ · · · ⊃ K q0 (if B1 is K q0 -independent and Bk−1 is K q0 -independent, then
k
k
Fq∗0 (Bk−1 ) ⊂ K q0 is K q0 -independent, so B1 ⊗ Fq∗0 (Bk−1 ) is K q0 -independent). For any v ∈
{0, . . . , q0k −1}, (1) gives δqk (v) ≤ M+ (v)(q0k −1) ≤ (mk −(m−1)k )(q0k −1) < mk (q0k −1) = m(q0 −1)wk ,
0
where wk = mk−1 (q0k − 1)/(q0 − 1).
P
r
(b) In Tq0 ,m,k , each base-q0 exponent E = k−1
multiplicity (m−1)k−pop(E) .
r=0 εr q0 (εr ∈ {0, 1}) hasP
By (2), µk := µqk (q0k −1) = maxE≥1 max(0, N≤ (E)−E) where N≤ (E) = 1≤E ′ ≤E mult(E ′ ). Suppose
0

N≤ (E) > E for some E ≥ 1, and let j be the most significant nonzero base-q0 digit of E, so E ≥ q0j .
Since every E ′ ≤ E has ε′r = 0 for all r > j, we obtain q0j ≤ E < N≤ (E) ≤ (m − 1)k−1−j mj+1 ≤ mk .
Hence j ≤ jmax := max{j : q0j < mk } < k logq0 m. Because (m − 1)k−1−j mj+1 is increasing in j,
µk ≤ (m − 1)k−1−jmax mjmax +1 = mk

 m − 1 k−1−jmax
m

≤ mk

 m − 1 (1−logq m)k−1
0

m

.

For 2 ≤ m < q0 , 1 − logq0 m > 0, so µk /mk → 0 exponentially fast, while M+,k /mk = 1 − ((m −
1)/m)k → 1. Substituting into (2) gives
δqk (q0k − 1)
0

wk

=

q0k (M+,k − µk )
k
k−1 q0 −1
q0 −1

− 1 = m(q0 − 1)

m

M+,k − µk q0k
k→∞
− 1 −−−→ m(q0 − 1) − 1.
k
k
m
q0 − 1

P
P
For m = 2, q0 ≥ 3, every E =
εr q0r ≥
εr 2r = N≤ (E) implies µk = 0 identically, yielding the
closed-form formula directly. The case m = q0 is the d = 1, w1 = 1 instance of (c).
q k −1

k

(c) Automatic K q0 -independence follows by the same Tower Law. Let Dkmax = d q00 −1 . By (2),
µqk (q0k − 1) = M+,k − Dkmax is equivalent to proving that for every E ∈ [0, Dkmax ] in the support of
0
P
V ⊠q0 k , the strictly-greater tail multiplicity Tk (E) := E ′ >E multk (E ′ ) satisfies Tk (E) ≥ Dkmax − E
(equality holds at E = Dkmax where Tk (Dkmax ) = 0, moving E left across empty gaps increases
N≤ (E) − E so the maximum is attained on the support, and M+,k ≥ Dkmax follows from E = 0).
We prove Tk (E) + E ≥ Dkmax for all supported E ∈ [0, Dkmax ] by induction on k. For k = 1,
P
T1 (e) = di=e+1 ci ≥ d − e for all 0 ≤ e ≤ d is precisely (5) (with T1 (d) = 0). For k → k + 1, write
max ] as E = q E + e with 0 ≤ e ≤ d < q and supported E ∈ [0, D max ]
any supported E ∈ [0, Dk+1
0 hi
0
0
0
hi
k
′ + e′ with E ′ > E contributes q T (E ) (since all M = q
(so multk (Ehi ) ≥ 1). Every E ′ = q0 Ehi
0 k
1
0
hi
hi
0
hi
4


Figure 1: Discontinuous Phase Transition and Packed Subbundle Towers (Theorem 1).
(a) Exact slope δqk (q0k − 1)/wk for stride-a Steinberg bundles Tq0 ,m,k including m > p: sub-packed
0
bundles (m < q0 ) converge to m(q0 − 1) − 1, whereas exact packing (m = q0 = 4, p = 2) collapses
discontinuously to constant slope 3 for all k ≥ 1. (b) True S-unit slope δ/κ for packed rootvanishing towers I4 (A4 )⊠25 k (exact constant 14/5 = 2.80) and I4 (A3 )⊠9 k (exact constant
2.00),

strictly outperforming plain Steinberg T5,4,k (≥ 4 → 15) and Brownawell–Masser ( 42 = 6.00).
Pd
′ = E with e′ > e contributes mult (E )
choices of e′0 are allowed), while Ehi
0
hi
k
hi
0
i=e0 +1 ci ≥ 1·(d−e0 )
(formalized via the lower bound tensorTail in universal steinberg tail ge). Hence by induction,

max
Tk+1 (E)+E ≥ q0 Tk (Ehi )+(d−e0 )+(q0 Ehi +e0 ) = q0 Tk (Ehi )+Ehi +d ≥ q0 Dkmax +d = Dk+1
.
Thus µqk (q0k − 1) = M+,k − Dkmax for all k ≥ 1. Substituting into (2) and (3) gives δqk (q0k −
0
0

k
dq0
k−1 q0 −1
k
max
1) = q0 Dk − wk = (dq0 − w1 )q0 q0 −1 = w1 − 1 wk , proving (6). The counterexample
{(0, 1), (1, 2), (3, 1)} at q0 = 4 is verified directly in Certificate C02.

3

All-n Characteristic-Free Root-Vanishing Quartic Subbundles
I4 (An−1 )

In Cycle #4 [7], the S4 -orbit V(1,1,2) = Span(S4 · u1 u2 u23 ) ⊂ Sym4 (std3 ) had rank 9 in every
characteristic. Direct computation of the naive Sn -orbit Span(Sn · u1 u2 u23 ) ⊂ Sym4 (stdn−1 ) for
n = 5, 6, 7 reveals rank drops at small primes: for n = 5, rank 25 drops to 24 at p = 2; for n = 6,
rank 55 drops to 50 at p = 2 and 54 at p = 3; for n = 7, rank 105 drops to 90 at p = 2 and 99
at p = 3. Examining the n2 -dimensional annihilator
reveals the exact geometric reason: every

n
2
generator ua ub uc (a, b, c distinct) vanishes at all 2 projective root points of type An−1 ,

RAn−1 = Pab = [ea − eb ] ∈ P(stdn−1 ) : 1 ≤ a < b ≤ n ,
P
P
where stdn−1 = {(u1 , . . . , un ) : ni=1 ui = 0} is parametrized by (u1 , . . . , un−1 ) with un = − n−1
i=1 ui .
Defining the subbundle directly as the kernel of root evaluation eliminates every prime rank drop
forever.
Theorem 2 (All-n Characteristic-Free Root-Vanishing Quartic Subbundle I4 (An−1 )). For every
integer n ≥ 4 and every field k of arbitrary characteristic p ≥ 2, define the Sn -equivariant subbundle


n
I4 (An−1 ) := ker evRAn−1 : Sym4 (stdn−1 ) −→ k ( 2 ) .

5


(a) Characteristic-free Z-unimodularity and exact invariants: The evaluation matrix of the n2 pivot
monomials Pn = {u2i u2j : 1 ≤ i < j ≤ n − 1} ∪ {u4i : 1 ≤ i ≤ n − 1} on RAn−1 is unitriangular
with detZ = +1. Consequently, over every field k (including p = 2, 3), I4 (An−1 ) has exact rank

  
n+2
n
Mn =
−
,
4
2
and admits the explicit Z-unimodular (det = +1), u1 -adapted basis Bn consisting of:

(i) all n−1
4 monomials ui uj uk uℓ (1 ≤ i < j < k < ℓ ≤ n − 1),
2
(ii) all 3 n−1
3  monomials ui uj uk (i, j, k ∈ {1, . . . , n − 1} distinct, j < k),
(iii) all 2 n−1
binomials u2i uj (ui + uj ) (1 ≤ i ̸= j ≤ n − 1).
2
By Sn -invariance of RAn−1 , every variable ur (1 ≤ r ≤ n) has identical vanishing-order


n
n−1
marginals (c0 , c1 , c2 ) = (Mn−1 , n3 , n−1
= (n+6)(n−1)(n−2)
,
2 ), exact weight wn = 3 + 2 2
6
and strictly positive surplus
 
n
κn = nwn − 4Mn =
> 0
(∀ n ≥ 4).
(7)
3
(b) Packed constant-slope towers beating plain Steinberg: Both M4 = 9 = 32 and M5 = 25 = 52
are exact prime powers whose marginals (2, 4, 3) and (9, 10, 6) satisfy the tail-density criterion
(5) (c2 ≥ 1, c1 + c2 ≥ 2). By Theorem 1(c), for every k ≥ 1:

δ9k (9k − 1) 
I4 (A3 )⊠9 k = 2,
κk

 14
δ25k (25k − 1) 
I4 (A4 )⊠25 k =
= 2.80.
κk
5

In particular, for 5-term equations in characteristic 5, I4 (A4 )⊠25 k beats plain Steinberg T5,4,k
(slope ≥ 4 → 15) and more than halves Brownawell–Masser ( 42 = 6.00) for all k ≥ 1.
(c) 5-term Fermat eliminations strictly below Brownawell–Masser (NBM = 30): Let x1 , . . . , x5 ∈
N
Fp [t] be non-constant pairwise-coprime polynomials solving xN
1 + · · · + x5 = 0 such that the 25
N
q
sections of I4 (A4 ) evaluated at (xN
1 , . . . , x4 ) are K -linearly independent (verified generically
by explicit rank-25 polynomial witnesses in Certificate C04). Then:
 over F5 [t] (q = 25), no such solution exists for N ∈ {24, 26, 27} (while N = 25 fails
K 25 -independence vacuously);
 over F3 [t] (q = 27), no such solution exists for N ∈ {26, 28, 29} (while N = 27 fails
K 27 -independence vacuously).

Proof. (a) Order RAn−1 by placing the n−1
roots Pij = ei − ej (1 ≤ i < j ≤ n − 1) before the
2
n − 1 roots Pi,n = ei − en (1 ≤ i ≤ n − 1), and order Pn correspondingly as u2i u2j followed by u4i .
A monomial u2i u2j evaluates to 12 (−1)2 = 1 at Pij and to 0 at every other root Pab (since ui uj ̸= 0
forces {a, b} = {i, j}). A monomial u4i evaluates to 1 at Pi,n and 0 at Pa,n for a ̸= i. Thus the
evaluation matrix on Pn is block upper-triangular with identity diagonal blocks, hence detZ = +1
over Z.
Every element of Bn clearly vanishes on RAn−1 : types (i) and (ii) involve at least three distinct
coordinates among u1 , . . . , un−1 (whereas any root has at most two nonzero coordinates among
u1 , . . . , un−1 ), and type (iii) satisfies u2i uj (ui + uj ) = 0 at Pij (where ui + uj = 1 + (−1) = 0) and
at all other roots (where ui uj = 0). Each element of Bn contains a unique non-pivot monomial of
Sym4 (stdn−1 ) with coefficient 1 (ui uj uk uℓ , u2i uj uk , or u3i uj ), so the non-pivot coordinate
 block
 is
n+2
n
the Mn × Mn identity matrix. Therefore Bn is a Z-basis of I4 (An−1 ) of rank Mn = 4 − 2 in
every characteristic.
Counting u1 -vanishing
orders in Bn :


n−2
 u1 -order 2: 2 elements u21 uj uk plus n − 2 elements u21 uj (u1 + uj ), totaling c2 = n−1
2 ;


2
2
 u1 -order 1: n−2
elements u1 uj uk uℓ , 2 n−2
3
2  elements u1 uj uk , and n−2 elements uj u1 (uj +u1 ),


totaling c1 = n−2
+ 2 n−2
+ n−2
= n3 ;
3
2
1

6


 u1 -order 0: the remaining elements depend only on u2 , . . . , un−1 , giving c0 = Mn−1 (verified
algebraically as Mn−1 + n3 + n−1
= Mn in Lean theorem I4 marginal sum).
2
Dividing the u1 -order-0, order-1, and order-2 elements of Bn by 1, u1 , and u21 respectively and setting
u1 = 0 yields pairwise distinct monomials in u2 , . . . , un−1 with coefficient 1, so no nontrivial k-linear
combination increases u1 -vanishing order in any characteristic (including p = 2, 3). Because Sn acts
on stdn−1 via GLn−1 (Z) preserving RAn−1 , all n variables u1 , . . . , un share the identical vanishing
filtration (c0 , c1 , c2 ) over every field. Multiplying nwn − 4Mn by 6 yields
 
h
i
n
6(nwn − 4Mn ) = n(n − 1) (n + 6)(n − 2) + 12 − (n + 2)(n + 1) = n(n − 1)(n − 2) = 6
,
3

proving (7) (formalized constructively for all n ≥ 4 as I4 surplus eq choose3).
(b) Immediate from Theorem 1(c) and (3) with (q0 , d, w1 , κ1 ) = (9, 2, 10, 4) and (25, 2, 22, 10).
1
(c) Pass to Fp [t] so every finite place π ∈ A
P(Fp ) has degree 1, and let Hx = maxi deg xi ≥ 1,
H = N Hx , and m∞,i = Hx − deg xi ≥ 0, so π∈A1 (Fp ) mπ,i + m∞,i = Hx for each i = 1, . . . , 5.
P
Because 5i=1 xN
i = 0, at least two terms attain maximum degree H; relabeling by S5 -symmetry
(preserving I4 (A4 )), assume m∞,4 = m∞,5 = 0, and write va = N m∞,a ≥ 0 for a ∈ {1, 2, 3} (note
that up to three va may be simultaneously positive). Evaluating the 25 sections of the explicit basis
B5 in (u1 , u2 , u3 , u4 ) directly gives:
 Type (i) (1 section, u1 u2 u3 u4 ): deg = 4H − (v1 + v2 + v3 );
 Type (ii) (12 sections, u2i uj uk ): each va (a ≤ 3) enters with exponent 2 in 3 sections and
exponent 1 in 6 sections, contributing −12va ;
 Type (iii) (12 sections, u2i uj (ui + uj )): deg(u2i uj (ui + uj )) ≤ 4H − (2vi + vj + min(vi , vj )) ≤
4H − (2vi + vj ); each va (a ≤ 3) appears 3 times as i and 3 times as j, contributing at most
−9va .
Summing over all 25 sections (formalized unconditionally in Lean as I4 A4 infty degree sum bound)
yields the exact multi-variable bound
X

deg(s) ≤ 100H − (1 + 12 + 9)(v1 + v2 + v3 ) = 100N Hx − 22

5
X

N m∞,i .

i=1

s∈B5

Consequently, any nonzero 25 × 25 minor ∆ of the q-Cartier matrix Cq (B5 ) with distinct columns
0 ≤ r1 < · · · < r25 ≤ q − 1 satisfies
q deg ∆ ≤

X

deg(s) −

s∈B5

25
X

rj ≤ 100N Hx − 22

j=1

5
X

N m∞,i − 300

i=1

P25

25
2


uniformly for both q = 25 and q = 27 (where j=1 rj ≥
= 300), with zero ∞-Cartier deficit
even under simultaneous vanishing at ∞. At each finite place π ∈ A1 (Fp ), pairwise coprimality of
x1 , . . . , x5 guarantees that at most one xi vanishes, so summing the single-variable local Cartier
lower bounds over all π ∈ A1 (Fp ) gives
100N Hx − 22

5
X

N m∞,i − 300 ≥

i=1

Moving 22

5
X

X 


.

i=1 π∈A1 (Fp )

P5

i=1 N m∞,i to the right-hand side and using

10N Hx + 300 ≤

22N mπ,i − δq (N mπ,i ) mod q

5
X

X

P

π∈A1 mπ,i + m∞,i = Hx yields


δq (N mπ,i ) mod q .

i=1 π∈A1 (Fp )

By periodicity in m mod q and δq (0) = 0, if δq ((N m) mod q) ≤ 2N m for all 1 ≤ m ≤ q,
then the inequality
P P holds for all m ≥ 1 (Lean theorem I4 A4 fermat all m), forcing 10N Hx +
300 ≤ 2N 5i=1 π∈A1 mπ,i ≤ 10N Hx , contradicting 300 > 0. Exhaustive verification of 1 ≤
m ≤ q confirms all listed p-coprime N < 30 (Lean theorems I4 A4 fermat elim F5 all m and
I4 A4 fermat elim F3 all m, Certificate C04).

7


Figure 2: Characteristic-Free I4 (An−1 ) and 5-Term Fermat Eliminations (Theorem

 2).
n+2
n+2
n
4
(a) Exact dimensions
dim Sym (stdn−1 ) = 4 , root-vanishing ranks Mn = 4 − 2 , and

surpluses κn = n3 across n = 4, . . . , 8, holding over every field including p = 2, 3. (b) Worst-case
Fermat elimination ratio maxm≥1 δq (N m mod q)/(2N m) for 5-term equations: values ≤ 1.0 inside
the shaded region eliminate N ∈ {24, 26, 27} over F5 [t] and N ∈ {26, 28, 29} over F3 [t] strictly below
NBM = 30.

4

Derivative-Free Classification of 4-Term {0, 1, ∞}-Unit Equations
over F2 (t) and F3 (t)

×
Let S = {0, 1, ∞} ⊂ P1 (Fp ) so OS∗ = {c ta (t − 1)b : c ∈ F×
p , a, b ∈ Z} ⊂ Fp (t) . A 4-term S-unit
∗
equation u1 + u2 + u3 + u4 = 0 (ui ∈ OS ) is called primitive if ui ∈ Fp [t] with gcd(u1 , u2 , u3 , u4 ) = 1,
and irreducible if no two terms sum to 0 or to an element of OS∗ . Note that in characteristic 2,
dimK 2 (K) = 2 < 3, so classical Wronskian methods [2, 12] vanish identically on every 4-term
equation; our derivative-free q = 4 Cartier matrix bypasses this completely.

Theorem 3 (Complete Classification of 4-Term {0, 1, ∞}-Unit Equations over F2 (t) and F3 (t)). Let
S = {0, 1, ∞}.
(a) K q -planarity rigidity: Representing each S-unit residue class (ra , rb ) ∈ (Z/qZ)2 by the vector
tra (t − 1)rb ∈ K over K q = Fp (tq ):
 for (p, q) = (3, 3), there are 0 dependent pairs, 9 dependent triples (all translates of
{(0, 0), (1, 0), (0, 1)}), and 0 distinct 4-tuples of K 3 -rank ≤ 2;
 for (p, q) = (2, 4), there are 0 dependent pairs, 32 dependent triples, and exactly
4 distinct 4-tuples of K 4 -rank ≤ 2, namely the four mod-2 parity cosets (a0 , b0 ) +
{(0, 0), (0, 2), (2, 0), (2, 2)} (a0 , b0 ∈ {0, 1}).

(b) Complete classification over F2 (t): Every primitive irreducible 4-term {0, 1, ∞}-unit equation in
F2 [t] not having all four terms in K 2 is uniquely
1 + t3 + t(t + 1) + (t + 1)3 = 0.

(8)

Consequently, every irreducible 4-term {0, 1, ∞}-unit solution in F2 (t)× is a scale-and-Frobenius
2 k
image s · 1, t3 , t(t + 1), (t + 1)3
(s ∈ OS∗ , k ≥ 0).
(c) Complete classification over F3 (t): Every primitive irreducible 4-term {0, 1, ∞}-unit equation in
F3 [t] not having all four terms in K 3 is (up to sign ±1) one of the three equations in the single
S3 -Möbius orbit of
1 + t + t2 − (t − 1)2 = 0,
(9)
namely 1 + t + t2 − (t − 1)2 = 0, 1 + (t − 1)2 − (t − 1) − t2 = 0, and 1 − (t − 1)2 − t(t − 1) − t2 = 0.
8


Proof. (a) Because ta (t − 1)b = (t⌊a/q⌋ (t − 1)⌊b/q⌋ )q · ta mod q (t − 1)b mod q , the K q -rank of any tuple
of S-units depends solely on
their mod-q exponent pairs in (Z/qZ)2 . Exact Gaussian
elimination


9
16
q
over Fp (s) (s = t ) on all 3 = 84 triples and all extensions for (3, 3), and all 3 = 560 triples and
extensions for (2, 4), certifies the exact counts in Certificate C05.
(b) and (c) Let u1 + u2 + u3 + u4 = 0 be a primitive irreducible non-p-th-power 4-term S-unit
equation in Fp [t] (p ∈ {2, 3}), and set q = 4 (if p = 2) or q = 3 (if p = 3) and H = maxi deg ui . Since
u4 = −(u1 + u2 + u3 ), we have dimK q SpanK q (u1 , u2 , u3 , u4 ) = dimK q SpanK q (u1 , u2 , u3 ) ≤ 3. We
exhaust all three cases:
Case I: rankK q (u1 , u2 , u3 ) = 3. Pick a nonzero 3 × 3 minor
P ∆ of the 3 × q Cartier matrix
Cq (u1 , u2 , u3 ) with columns 0 ≤ r1 < r2 < r3 ≤ q − 1. Because 4i=1 ui = 0, any three of the four
terms generate the exact same 3 × q Cartier matrix up to sign. At π = ∞, at least two ui attain
degree H (so v∞ = 0), and selecting a 3-term basis including both terms with v∞ > 0 gives
q deg ∆ ≤

3
X
j=1

deg uij − rj


≤ 3H −

4
X

v∞ (ui ) − (0 + 1 + 2) = 3H −

i=1

4
X

v∞ (ui ) − 3.

i=1

At each finite place π ∈ {0, 1}, primitivity
forces at most two ui to vanish, so the local vanishing
P4
order of ∆ satisfies q ordπ (∆) ≥
v
(u
π
i ) − δq (0, rπ,1 , rπ,2 ), where max δ4 (0, r1 , r2 ) = 5 and
i=1
max δ3 (0, r1 , r2 )P= P
3 (proved in max delta two q4 and max delta two q3). Summing over π ∈
{0, 1, ∞} with π 4i=1 vπ (ui ) = 4H and deg ∆ ≥ ord0 (∆) + ord1 (∆) yields
(
5 + 5 − 3 = 7 (p = 2, q = 4),
4H ≤ 3H − 3 + δq (v0 ) + δq (v1 ) =⇒ H ≤
3 + 3 − 3 = 3 (p = 3, q = 3).
Case II: rankK q (u1 , u2 , u3 ) ≤ 2 with all four mod-q residue classes pairwise distinct. For
p = 3, q = 3, Part (a) shows 0 such 4-tuples exist. For p = 2, q = 4, Part (a) shows all four terms
must lie in a single mod-2 parity coset (a0 , b0 ) + (2Z/4Z)2 ; primitivity forces a0 = b0 = 0, making
all four ui squares, a contradiction.
Case III: rankK q (u1 , u2 , u3 ) ≤ 2 with at least two terms sharing the same mod-q residue class.
Without loss of generality, u1 , u2 ∈ K q · w for some w = ta0 (t − 1)b0 , so u1 + u2 = hq w (h ∈ Fp [t] \ {0})
and u3 + u4 = −hq w. If u3 /u4 ∈ K p , then u3 + u4 = (h′ )p w′ implies w′ /w = (−hq/p /h′ )p ∈ K p , so
all four ui lie in the same K p -coset, contradicting non-p-th-power primitivity. Hence u3 /u4 ∈
/ K p,
and in particular u3 /u4 ∈
/ Kq.
q
Divide u3 + u4 + h w = 0 by d2 = gcd(u3 , u4 ) ∈ OS∗ to obtain a coprime 3-term equation
ũ3 + ũ4 + ṽ3 = 0 of height H ′ = max(deg ũ3 , deg ũ4 , deg ṽ3 ), where ũ3 /ũ4 ∈
/ K q and ṽ3 = (w/d2 )hq =
−(ũ3 + ũ4 ) ∈ Fp [t]. Even if w/d2 has negative valuation at 0 or 1 (compensated by t | h or (t − 1) | h),
ṽ3 still lies in Fp [t] and incurs finite deficit ≤ q − 1 at {0, 1}, while at every irreducible place
π∈
/ {0, 1, ∞}, vπ (ṽ3 ) = q vπ (h) ≡ 0 (mod q) so the 2 × 2 q-Cartier minor ∆2 of (ũ3 , ũ4 ) incurs zero
Cartier deficit outside {0, 1, ∞}! Applying the exact degree bound at ∞ (column sum ≥ 0 + 1 = 1)
and finite deficits ≤ q − 1 at {0, 1} gives
(
5 (p = 2, q = 4),
3H ′ ≤ 2H ′ − 1 + 2(q − 1) =⇒ H ′ ≤ 2q − 3 =
3 (p = 3, q = 3).
Because the original equation is irreducible, h ∈
/ OS∗ , so h has an irreducible factor f ∈ Fp [t] coprime
to t(t − 1), and f q | ṽ3 forces q deg f ≤ H ′ .
 For p = 2, q = 4: F2 [t] has no degree-1 irreducible outside {t, t + 1}, so deg f ≥ 2 and 4 deg f ≥
8 > 5 ≥ H ′ —an immediate contradiction (Lean theorem cartier subcase1 F2 impossible)!
 For p = 3, q = 3: 3 deg f ≤ H ′ ≤ 3 forces deg f = 1 (uniquely f = t + 1), H ′ = 3, and
ṽ3 = c(t + 1)3 = c(t3 + 1) (c ∈ F×
3 ). Exhaustive check of all coprime {0, 1, ∞}-unit pairs of
3
degree ≤ 3 summing to c(t + 1) (Certificate C07) finds exactly 6 pairs (±(1, t3 ), ±(1, −(t − 1)3 ),
and ±(t3 , (t − 1)3 ), where t3 + (t − 1)3 = 2t3 − 1 = −(t + 1)3 ), all of which satisfy ũ3 , ũ4 ∈ K 3 ,
contradicting ũ3 /ũ4 ∈
/ K 3.
9


Thus Case III has zero non-p-th-power solutions for both p = 2 and p = 3. Every solution therefore
lies in Case I (H ≤ 7 for F2 [t], H ≤ 3 for F3 [t]). Exhaustive exact verification up to degree 36 in
F2 [t] (703 S-units, Certificate C06) and degree 15 in F3 [t] (272 S-units, Certificate C07) certifies that
(8) and the S3 -orbit of (9) are the sole primitive irreducible non-p-th-power solutions.

5

Unconditional Quadratic S-Unit Sumset Expansion over F2 (t)
and F3 (t)

In characteristic 0, Evertse–Schlickewei–Schmidt [9] implies that any finite subset A of a rank-r multiplicative subgroup Γ ⊂ C× obeys E+ (A) ≤ C(r)|A|2 and |A + A| ≥ c(r)|A|2 [3, 10]. In characteristic
p > 0, 3-term and 4-term S-unit equations admit infinitely many projective solutions via Frobenius
orbits [4], breaking the characteristic-0 finiteness mechanism. Nevertheless, Theorem 3 combined
with a three-line plane-intersection geometry in the valuation lattice Z2 recovers unconditional
∗
quadratic expansion over F2 (t) and F3 (t) for completely arbitrary finite A ⊂ O{0,1,∞}
.
Theorem 4 (Unconditional Quadratic S-Unit Additive Energy and Sumset Expansion). Let S =
{0, 1, ∞} ⊂ P1 (Fp ) and write E+ (A) = |{(a1 , a2 , a3 , a4 ) ∈ A4 : a1 + a2 = a3 + a4 }|.
(a) Universal reducible-quadruple bound (all primes p ≥ 2) and exact genuine S-unit lower-bound
families: For every prime p ≥ 2 and every finite subset A ⊂ OS∗ ⊂ Fp (t)× , the number of
additive quadruples (a1 , a2 , a3 , a4 ) ∈ A4 for which at least one of a1 + a2 , a1 − a3 , or a1 − a4
lies in OS∗ is at most 36(p − 1)|A|2 . Conversely, the genuine S-unit Frobenius-pair families
k
k
k
k
(2)
(2)
(3)
FL = {t2 , (t + 1)2 : 0 ≤ k < L} ⊂ OS∗ ⊂ F2 (t)× (|FL | = 2L) and FL = {±t3 , ±(t − 1)3 :
(3)
0 ≤ k < L} ⊂ OS∗ ⊂ F3 (t)× (|FL | = 4L) satisfy, for all L ≥ 1, the exact closed-form identities
(2) 

(2)

(2)

= 24L2 − 16L = 6|FL |2 − 8|FL |,
(3) 
(3)
(3)
E+ FL = 72L2 − 36L = 92 |FL |2 − 9|FL |,

E+ FL

(2)

(2)

FL + FL
(3)

= L2 − L + 2,

(10)

(3)

(11)

FL + FL

= 6L2 + 3,

giving exact asymptotic ratios E+ /|F |2 → 6 (|F +F |/|F |2 → 1/4) over F2 (t) and E+ /|F |2 → 9/2
(|F + F |/|F |2 → 3/8) over F3 (t).
(b) Complete unconditional quadratic expansion for p ∈ {2, 3}: For every finite subset A ⊂
∗
O{0,1,∞}
⊂ Fp (t)× (with no grid, height, or Frobenius-separation assumption):
p=2:

E+ (A) ≤ 63 |A|2 ,

p=3:

E+ (A) ≤ 147 |A|2 ,

1
|A|2 ;
63
1
|A + A| ≥
|A|2 .
147

|A + A| ≥

(12)
(13)

Proof. (a) Let v : OS∗ → Z2 be the valuation map c ti (t − 1)j 7→ (i, j), whose fibers have size
|F×
p | = p − 1. By Cycle #4 Theorem 4(a) [7] (derivative-free slope-1 Mason–Stothers plus Frobenius
descent, U3 (p, {0, 1, ∞}) = 6), every solution (u, v) ∈ (OS∗ )2 to u + v = 1 in Fp (t) lies in the S3 -orbit
k
k
of {(tp , (1 − t)p ) : k ≥ 0}. Translating to Z2 , whenever a + b = c ∈ OS∗ , the points v(a) and v(b) lie
on two distinct lines through v(c) from the three fixed slope families
L1 (z) = {y = z2 },

L2 (z) = {x = z1 },

L3 (z) = {x + y = z1 + z2 }.

Consider first quadruples with a1 + a2 = c = a3 + a4 ∈ OS∗ . Let α ∈ {1, 2, 3} be the line family of
(v(a1 ), v(c)), and let β3 ̸= β4 be those of (v(a3 ), v(c)) and (v(a4 ), v(c)). Since β3 ̸= β4 , at least one
of β3 , β4 differs from α:
 If β3 =
̸ α, then v(c) is the unique intersection point Lα (v(a1 )) ∩ Lβ3 (v(a3 )); once the scalar of
c is chosen in F×
p (p − 1 ways), a2 = c − a1 and a4 = c − a3 are uniquely determined. Since
there are 6 ordered pairs (α, β3 ) with α ̸= β3 , this yields ≤ 6(p − 1)|A|2 quadruples.
10


 If β3 = α, then β4 ̸= α, so (a1 , a4 ) and (α, β4 ) uniquely determine v(c) and hence (a2 , a3 ) in
≤ 6(p − 1)|A|2 ways.
Thus the pairing a1 + a2 = a3 + a4 ∈ OS∗ contributes at most 12(p − 1)|A|2 quadruples. Applying the
identical argument to a1 − a3 = a4 − a2 ∈ OS∗ and a1 − a4 = a3 − a2 ∈ OS∗ gives at most 36(p − 1)|A|2
reducible quadruples in total.
k
k
k
k
(2)
For FL = {t2 , (t + 1)2 : 0 ≤ k < L} ⊂ OS∗ over F2 (t), using (t + 1)2 = t2 + 1, the
k
k
pairwise sums a + b partition into: (i) 0 (multiplicity 2L); (ii) 1 = t2 + (t + 1)2 (multiplicity 2L);


j
k
j
k
(iii) L2 sums t2 + t2 = (t + 1)2 + (t + 1)2 (j < k), each with multiplicity 4; and (iv) L2 sums
j
k
k
j
t2 + (t + 1)2 = t2 + (t + 1)2 (j < k), each with multiplicity 4. Summing counts and squared


(2)
(2)
(2)
multiplicities yields |FL +FL | = 2+2 L2 = L2 −L+2 and E+ (FL ) = 2(2L)2 +32 L2 = 24L2 −16L,
(3)

k

k

proving (10). Similarly, for FL = {±t3 , ±(t − 1)3 : 0 ≤ k < L} ⊂ OS∗ over F3 (t), using
k
k
k
k
t3 − (t − 1)3 = 1, the sums partition into 0 (mult. 4L), ±1 (2 sums, mult. 2L), ±2t3 , ±2(t − 1)3

k
k
(4L sums, mult. 1), ±(t3 + (t − 1)3 ) (2L sums, mult. 2), 4 L2 cross-difference sums of multiplicity


(3)
(3)
4, and 8 L2 remaining cross-sums of multiplicity 2, totaling |FL + FL | = 3 + 6L + 12 L2 = 6L2 + 3

(3)
and E+ (FL ) = (4L)2 + 2(2L)2 + 12L + 96 L2 = 72L2 − 36L, proving (11) (formalized in Lean as
frobPairs F2 energy exact–frobPairs F3 sumset exact and certified in Certificate C09).
(b) Partition all solutions to a1 + a2 = a3 + a4 in A4 into three cases:
(i) Degenerate (2-term vanishing): a1 = a3 (a2 = a4 ), a1 = a4 (a2 = a3 ), or a1 = −a2 (a3 = −a4 ),
contributing at most 3|A|2 .
(ii) Reducible: by Part (a), at most 36(p − 1)|A|2 (36|A|2 for p = 2, 72|A|2 for p = 3).
(iii) Irreducible: by Theorem 3, every irreducible quadruple (a1 , a2 , a3 , a4 ) is a scale-and-Frobenius
k
image s · (w1 , w2 , w3 , w4 )p (s ∈ OS∗ , k ≥ 0) of one of Op fixed primitive quadruples (O2 = 1,
O3 = 3) whose four valuation vectors v(w1 ), . . . , v(w4 ) ∈ Z2 are pairwise distinct. Choosing
which orbit (Op ways) and which permutation σ ∈ S4 matches (a1 , a2 , a3 , a4 ) (4! = 24 ways),
the ordered pair (a1 , a2 ) determines v(a2 ) − v(a1 ) = pk (v(wσ(2) ) − v(wσ(1) )) ̸= (0, 0), which
uniquely determines pk , hence v(s) = v(a1 ) − pk v(wσ(1) ), hence the scalar of s from a1 , and
therefore both a3 and a4 uniquely! Thus irreducible quadruples contribute at most 24Op |A|2
(24|A|2 for p = 2, 72|A|2 for p = 3).
Summing the three budgets gives E+ (A) ≤ (3 + 36 + 24)|A|2 = 63|A|2 for p =P2 and E+ (A) ≤ (3 +
72 + 72)|A|2 = 147|A|2 for p = 3. Applying discrete Cauchy–Schwarz |A|4 = ( s∈A+A rA+A (s))2 ≤
|A + A| · E+ (A) (proved constructively in Lean theorem energy to sumset quadratic) yields (12)–
(13).

6

Double Obstruction for Radical and Auxiliary Twists over Z

Cycle #4 Theorem 6(d) [7] proved that in any cyclotomic compositum K = Q(ζpn1 ···pnr r ), the
1
constant-1 Cartier–Vandermonde determinant det Cpcyc
k (a, b) vanishes identically whenever b/a ∈
K (k) —blocking every rational abc or Beal equation A + B = C directly. A natural attempt to escape
this Galois-descent barrier over Z is either (i) to adjoin a radical α = A1/p of one summand (a
self-twisted Kummer lift, where disc Q(A1/p ) depends only on rad(A) when A = ax0 is a high power),
or (ii) to perturb (A, B) by an independent polynomial shift (A + P (θ), B − P (θ)) in a fixed auxiliary
degree-p Kummer order Z[θ]/(θp − d). Theorem 5 proves that both mechanisms fail unconditionally
for sharp algebraic reasons.
Theorem 5 (Double Obstruction for Radical and Auxiliary Twists over Z). Let p be an odd prime.
(a) Self-twisted Kummer splitting obstruction and bi-Kummer non-cyclicity: Let A, B, C ∈ Z
be coprime integers with A + B = C p and A not a p-th power in Q, and set K = Q(A1/p ).
Although A1/p ∈
/ Q breaks the Galois-descent barrier, every prime divisor ℓ | B with ℓ ̸= p splits
completely (or has a degree-1 prime factor) in K; in particular, zero primes ℓ | B (ℓ ̸= p) are
inert in K. Furthermore, in any bi-Kummer extension L = Q(ζp , A1/p , B 1/p ) over F = Q(ζp )
11


Figure 3: 4-Term S-Unit Rigidity and Unconditional Quadratic Energy Cap (Theorems 3
and 4). (a) Valuation-lattice geometry of the unique irreducible F2 [t] orbit (1 + t3 + t(t + 1) + (t +
k
1)3 )2 = 0 (k = 0, 1) alongside the Case-2 three-line triangle (L1 , L2 , L3 ). (b) Normalized additive
∗
energy E+ (A)/|A|2 across genuine certified O{0,1,∞}
families in F2 (t)× (Certificates C08–C09, every
(2)

element verified in OS∗ ): Frobenius pairs FL converge monotonically to the exact limit 6, alongside
m
full S-unit degree balls and shift-2m S-units {ti (t + 1)2 }, all strictly bounded by Theorem 4(b)’s
universal cap 63.
with A, B multiplicatively independent mod (F × )p , Gal(L/F ) ∼
= Cp × Cp has exponent p < p2 ,
so no unramified prime of F can remain inert of degree p2 in L.
(b) Universal auxiliary-twist
collapse: Let d ∈ Z be p-th-power-free, let O = Z[θ]/(θp −
Pp−1 Vandermonde
d), and let P (θ) = j=1 cj θj ∈ O. For any integers A, B ∈ Z with C = A+B, set a1 = A+P (θ)
and b1 = B − P (θ) (so a1 + b1 = C), and let Mp (a1 , b1 ) ∈ Zp×p be the coordinate matrix of the
p−2
p−1
p−1 }.
p homogeneous degree-(p − 1) monomials (ap−1
1 , a1 b1 , . . . , b1 ) in the Z-basis {1, θ, . . . , θ
Then


p
p
det Mp A + P (θ), B − P (θ) = (−1)(2) C (2) · det Vp P (θ) ,
(14)
where Vp (P (θ)) ∈ Zp×p is the coordinate matrix of (1, P (θ), . . . , P (θ)p−1 ) in {1, θ, . . . , θp−1 }—
completely independent of A and B separately. In particular, for p = 3 and P (θ) = c1 θ + c2 θ2 ,

det M3 A + c1 θ + c2 θ2 , B − c1 θ − c2 θ2 = −C 3 (c31 − d c32 )
(∀ A, B, c1 , c2 , d ∈ Z). (15)
Proof. (a) Let ℓ | B with ℓ ̸= p. Since A + B = C p , we have C p − A = B ≡ 0 (mod ℓ) (Lean
theorem kummer self twist root mod ell). Thus the polynomial X p − A ∈ Fℓ [X] has the root
X ≡ C (mod ℓ) (and since ℓ ∤ p and ℓ ∤ A by gcd(A, B) = 1, X p − A is separable mod ℓ). By
Kummer–Dedekind (valid because ℓ ∤ [OK : Z[A1/p ]] whenever ℓ ∤ pA, and more generally because
X p − A splits off a linear factor in Qℓ [X] by Hensel’s lemma since ℓ ∤ pC p−1 !), ℓ has a degree-1 prime
factor in OK , so ℓ can never be inert of degree p in K. For the bi-Kummer claim, every element
of Gal(L/F ) ∼
= Cp × Cp has order dividing p < p2 , so no Frobenius conjugacy class can generate
Gal(L/F ).
(b) Substitute b1 = C − a1 into each row ap−1−j
bj1 = ap−1−j
(C − a1 )j (0 ≤ j ≤ p − 1). Ex1
1

P
j
p−2
p−1 T
j
j
r
j−r
panding (C − a1 ) = r=0 r C (−a1 )
expresses the vector (ap−1
1 , a1 b1 , . . . , b1 ) as UC ·
p−2
T
2
p−1 )
(ap−1
1 , a1 , . . . , 1) , where UC is a lower-triangular matrix with diagonal entries (1, C, C , . . . , C
p
p
and hence det UC = C (2) . Reversing row order multiplies the determinant by (−1)(2) , giving
p
p
det Mp (a1 , b1 ) = (−1)(2) C (2) det Vp (a1 ). Finally, because a1 = A + P (θ) with A ∈ Z, each
 j−r
Pj
j
power aj1 =
P (θ)r differs from P (θ)j by a Z-linear combination of lower powers
r=0 r A
j−1
1, P (θ), . . . , P (θ) . Elementary row operations therefore leave det Vp (A + P (θ)) = det Vp (P (θ))
12


Figure 4: Double Obstruction for Radical and Auxiliary Twists over Z (Theorem 5).
(a) Generic Chebotarev inert rate p−1
p among primes ℓ ≡ 1 (mod p) versus the 0/1,137 (0.0%)
observed inert rate among prime divisors ℓ | B (ℓ ̸= p) in Q(A1/p ) across 477 coprime triples A + B =
C p (Certificate C10). (b) Exact normalized determinant | det M3 (A + P, B − P )|/|c31 − dc32 | ≡ C 3
as A varies arbitrarily across [−20, 40] with fixed C = A + B ∈ {5, 8, 12}: completely flat in A
(Certificate C11).
2
2
2
2 2
identically invariantin A, proving (14).
 For p = 3 and P = c1 θ + c2 θ , P = 2c1 c2 d + c2 d θ + c1 θ ,
1
0
0
c1 c2  = c31 − dc32 and (−1)3 = −1, proving (15) (verified directly
so det V3 (P ) = det  0
2c1 c2 d c22 d c21
from the unreduced 3 × 3 coordinates in Lean theorem auxiliary twist M3 full and invariance
corollary auxiliary twist M3 invariant).

Remark 6 (Structural link to Alpöge’s Iwasawa–Behrend and theta-lift engine). Theorem 5 completes
the three-wall obstruction map over Z begun in Cycles #1–#4: (1) Buium–Witt polynomial/rational
δp -maps hit the universal slope-≥ 1 barrier [5, 6]; (2) cyclotomic composita achieve constant-1 Cartier–
Vandermonde inequalities and exponential Chebotarev escape collapse, yet hit the Galois-descent
barrier det = 0 on rational inputs [7]; and (3) both self-twisted Kummer lifts (which force 0% inert
primes on the opposite summand) and additive polynomial auxiliary twists (which collapse trivially
p
to ±C (2) det Vp (P )) fail to produce non-trivial rational height-vs-radical bounds. This sharpens the
structural necessity of genuinely non-abelian / automorphic theta-lift chains and Iwasawa–Behrend
spectral inputs in Alpöge’s characteristic-0 Stepanov architecture [1].

7

Verification Architecture, Epistemic Scope, and Open Problems

All computational claims and algebraic/inductive proofs in this paper are independently certified at
three distinct verification layers on OVH Limburgo (ovh-compute):
Epistemic scope and boundaries. All five theorems are 100% unconditional within their stated
hypotheses. Specifically:
 Theorem 2(c)’s 5-term Fermat eliminations apply to K q -non-degenerate solutions with respect to
I4 (A4 ) (just as classical Wronskian bounds require K p -linear independence).
 Theorems 3 and 4(b) hold specifically for S = {0, 1, ∞} over F2 (t) and F3 (t) (while Theorem 4(a)’s
Case-2 bound 36(p − 1)|A|2 holds for all primes p ≥ 2). Extending the complete irreducible 4-term
classification to p ≥ 5 or |S| ≥ 4 remains open below.

13


Artifact

Scope

Audit Metric

Status

SteinbergRootEnergy.lean

All 5 theorems (incl.
inductions)
Certificates C01–C12

93 thms, 65 #print axioms, 0
bad
ast pure=True, 0 floats, 0
ast.Div
72 tests across all 5 theorems

PASS (Lean 4.36)

Visual inspection: 0 overlap/clip

4/4 VERIFIED

verify cycle5 exact.py
test cycle5 adversarial.py
Figures 1–4

Parametrized adversarial
suite
300 DPI vector-derived
plots

12/12 PASS
72/72 PASS

Table 1: Verification ledger for Cycle #5. Canonical exact-Q/Z certificate manifest SHA-256:
aadd4df9047e62414288d13e6c7f03c1216de25059cdcd20e89a337ceea2c55b. Lean 4.36.0 compiled
with -DwarningAsError=true and zero imports (Init-only, zero sorryAx, zero Classical.choice,
zero ofReduceBool).
 Theorem 5 proves obstructions against single-layer self-twisted Kummer and additive polynomial
auxiliary twists over Z; it does not claim an unconditional abc or Beal proof over Z.

Open Problem 1 (Higher-degree root-vanishing bundles I2r (An−1 ) and n-term Fermat at n ≥ 6).
Generalize Theorem 2 to higher even-degree root-vanishing ideals I2r (An−1 ) ⊂ Sym2r (stdn−1 ) (and
higher-codimension subspace-vanishing ideals on k-sparse root strata). Which (n, r) produce exact
prime-power packed ranks Mn,r = pa beating plain Steinberg at n ≥ 6?
Open Problem 2 (Unconditional quadratic S-unit sumset expansion for all primes p ≥ 5 and
|S| ≥ 4). Extend Theorems 3 and 4(b) to arbitrary primes p ≥ 5 (for S = {0, 1, ∞}) and larger
place sets |S| ≥ 4. Does E+ (A) ≤ C(p, |S|) |A|2 hold for every finite A ⊂ OS∗ ⊂ Fp (t)× , or does a
super-quadratic Frobenius-orbit counterexample emerge once |S| ≥ 4?
Open Problem 3 (Non-additive / multiplicative-automorphic twists overcoming Theorem 5 over
Z). Can multiplicative or modular-curve twists (e.g. Frey–Hellegouarch elliptic-curve division fields
or theta-lift Hecke modules over cyclotomic Iwasawa towers) simultaneously avoid the cyclotomic
Galois-descent barrier, the self-twisted Kummer splitting obstruction, and the Vandermonde collapse
of Theorem 5(b)?

References
[1] Levent Alpöge. Formal statements archive (statements only.tar.gz). Online Lean 4 repository,
http://alpo.ge/statements only.tar.gz, 2026.
[2] W. Dale Brownawell and David W. Masser. Vanishing sums in function fields. Mathematical
Proceedings of the Cambridge Philosophical Society, 100(3):427–434, 1986.
[3] Mei-Chu Chang. Additive and multiplicative structure in matrix spaces and s-unit sets.
Combinatorics, Probability and Computing, 18:859–872, 2009.
[4] Harm Derksen and David Masser. Linear equations over multiplicative groups, recurrences, and
mixing I. Proceedings of the London Mathematical Society, 104(5):1045–1083, 2012.
[5] Lluis Eriksson. Derivative-free q-cartier–stepanov s-unit inequalities in positive characteristic, the
universal buium–witt polynomial slope barrier over Z, and the arakelov–covolume architecture
of absolute shtukas. AIRR Sovereign Archive, ARR-2026-20TZ2EK14H86HSXX, 2026.
[6] Lluis Eriksson. Hall-deficiency valuations of q-cartier minors, derivative-free s-unit inequalities
on curves of arbitrary genus via frobenius pushforward stability, base-p congruence obstructions
for n-term fermat–beal equations, and the multi-prime rational buium–witt barrier over Z.
AIRR Sovereign Archive, ARR-2026-4EZ7XJY0MP967V26, 2026.
14


[7] Lluis Eriksson. Steinberg tensor product cartier bundles breaking the pure-Symd sublinear ceiling,
s4 -equivariant subbundle fermat eliminations at n = 8, quadratic-vs-cubic θ(n2 ) n-term fermat
and skolem zero-exclusion bounds, and the iwasawa split-to-inert phase transition and compositum resonance-delay law over Z. AIRR Sovereign Archive, ARR-2026-4T9SWECMRD8A3TNV,
2026.
[8] Lluis Eriksson. Unipotent cartier–wronskian duality, symmetric-power q-cartier collapse for
multi-term s-unit and fermat equations, derivative-free slope-1 mason–stothers on arbitrarygenus curves, and constant-1 cyclotomic cartier–vandermonde inequalities in Zp -iwasawa towers.
AIRR Sovereign Archive, ARR-2026-6VS5RF8ZP08NG9VS, 2026.
[9] Jan-Hendrik Evertse, Hans Peter Schlickewei, and Wolfgang M. Schmidt. Linear equations in
variables which lie in a multiplicative group. Annals of Mathematics, 155(3):807–836, 2002.
[10] Oliver Roche-Newton and Misha Rudnev. On the minkowski distances and products of sum
sets. Israel Journal of Mathematics, 209:507–526, 2015.
[11] Serguei A. Stepanov. The number of points of a hyperelliptic curve over a finite prime field.
Izvestiya Akademii Nauk SSSR, Seriya Matematicheskaya, 33:1171–1181, 1969.
[12] José Felipe Voloch. Diagonal equations over function fields. Boletim da Sociedade Brasileira de
Matemática, 16(2):29–39, 1985.

15
