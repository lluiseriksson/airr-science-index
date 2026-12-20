# Exact Base-p Carry-Graph Edge-Isoperimetric Trichotomy, Sharp O(|A|) vs. Theta(|A| log |A|) Three-Term S-Unit Phase Transition, and Genus- and Support-Independent Rank-r Expansion in Characteristic 2

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0J7BEAJXFB9Z9V10/](https://airr.science/papers/ARR-2026-0J7BEAJXFB9Z9V10/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0J7BEAJXFB9Z9V10/ARR-2026-0J7BEAJXFB9Z9V10-v1.pdf](https://airr.science/papers/ARR-2026-0J7BEAJXFB9Z9V10/ARR-2026-0J7BEAJXFB9Z9V10-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0J7BEAJXFB9Z9V10` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Combinatorics, Algebraic Geometry
- **Keywords:** carry-graph isoperimetry, edge-isoperimetric inequality, S-unit equations, three-term additive triples, Frobenius hypercubes, quadratic sumset expansion, few-products many-sums, rank-r multiplicative subgroups, characteristic 2, higher-genus curves, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.50/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260j7beajxfb9z9v10.v1](https://n2t.net/ark:/77985/a1arr20260j7beajxfb9z9v10.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Base-p Carry-Graph Edge-Isoperimetric Trichotomy, Sharp O(|A|) vs. Theta(|A| log |A|) Three-Term S-Unit Phase Transition, and Genus- and Support-Independent Rank-r Expansion in Characteristic 2. AIRR.SCIENCE, ARR-2026-0J7BEAJXFB9Z9V10 (v1). https://airr.science/papers/ARR-2026-0J7BEAJXFB9Z9V10/

```bibtex
@article{arr_2026_0j7beajxfb9z9v10,
  author  = {Lluis Eriksson},
  title   = {{Exact Base-p Carry-Graph Edge-Isoperimetric Trichotomy, Sharp O(|A|) vs. Theta(|A| log |A|) Three-Term S-Unit Phase Transition, and Genus- and Support-Independent Rank-r Expansion in Characteristic 2}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0J7BEAJXFB9Z9V10 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0J7BEAJXFB9Z9V10/},
}
```

## Abstract

In characteristic 0, the Subspace Theorem implies that every finite subset A of a rank-r multiplicative subgroup (with no scalar multiples, m(A)=1) satisfies both linear 3-term additive-triple bounds T_+(A):= |{(a_1, a_2, a_3) in A^3: a_1 + a_2 = a_3}| <= C_3(r)|A| and quadratic sumset expansion |A+A| >= C_4(r)^{-1}|A|^2, the latter depending solely on the rank r and implying the few-products, many-sums theorem. In positive characteristic p >= 2, recent work established quadratic expansion E_+(A) <= (m(A)-1+K_all(g,|S|))|A|^2 for S-unit subsets on smooth projective curves C/k of genus g >= 0, with constants growing exponentially in g + |S|, while leaving open both the behavior of odd-term additive configurations (T_+(A) and 5-term sums) and whether support- and genus-independent pure rank-r expansion can hold. We resolve these questions through four interlocking results spanning additive combinatorics, extremal graph isoperimetry, and positive-characteristic arithmetic geometry. (1) Exact Sharp Weighted Base-p Carry-Graph Edge-Isoperimetric Trichotomy (Theorem 1.1): for every integer p >= 2 and every finitely supported weight w: Z -> N with W:= sum_x w(x) >= 1, the weighted edge count e_p(w):= sum_{x, j >= 0} min(w(x), w(x + p^j)) on Cay(Z, {+-p^j}) satisfies e_p(w) <= kappa_p (W log_2 W - sum_x w(x) log_2 w(x)) with exact sharp constants kappa_2 = 1, kappa_3 = 1/log_2 3, and kappa_p = 1/2 for all p >= 4. The proof uses mod-p residue induction, a four-line rotated-path forest inequality sum_{r=0}^{p-1} min(t_r, t_{r+1 mod p}) <= 1 - t_max + t_min, and extreme-vertex concavity on the ordered simplex. The constant kappa_p exhibits an exact structural phase transition at p = 4: intervals [0, p^N - 1] saturate kappa_2 = 1 and kappa_3 = 1/log_2 3, tie at p = 4, and are strictly outperformed for every p >= 5 by base-p binary-digit hypercubes H_{N,p} = {sum_{j=0}^{N-1} eps_j p^j: eps_j in {0,1}}, which attain exact zero-deficit equality e_p(H_{N,p}) = (1/2)|H_{N,p}| log_2 |H_{N,p}| for every p >= 3 and N >= 1. (2) Sharp O(|A|) vs. Theta(|A| log |A|) Three-Term Phase Transition (Theorem 1.2): across every prime p >= 2, every field k of characteristic p, every smooth projective geometrically connected curve C/k of genus g >= 0, every finite S subset C(kbar) (|S| >= 2, 2g-2+|S| >= 1), and every finite A subset O_S^*(k), weighted line decomposition yields T_+(A) <= (m(A)-1)|A| + N_3(C,S) kappa_p (|A| log_2 |A| - sum_x w_A(x) log_2 w_A(x)), with no m(A) multiplier on the logarithmic term, immunity to Jac(C)[p] torsion, and automatic vanishing on single scalar cosets. Conversely, the Frobenius hypercubes A_{N,p} subset O_{{0,-1,infty}}^*(F_p) (|A_{N,p}| = 3^N, m = 1) satisfy T_+(A_{N,2}) = (2/log_2 3)|A_{N,2}| log_2 |A_{N,2}| and T_+(A_{N,p}) >= (2/(3 log_2 3))|A_{N,p}| log_2 |A_{N,p}| for all odd p >= 3 (with 5-term counts T_5(A_{N,p}) = Omega(|A|^2 log |A|)), establishing a sharp qualitative separation from characteristic 0 (and extending to arbitrary characteristic-p fields and rank-r subgroups via Koymans-Pagano 2017). (3) Genus- and Support-Independent Pure Rank-r Expansion and Few-Products, Many-Sums in Characteristic 2 (Theorem 1.3): for every field k of characteristic 2, every smooth projective geometrically connected curve C/k of arbitrary genus g >= 0, every subgroup Gamma subset k(C)^* of finite Q-rank r, and every nonempty finite A subset Gamma, finite-depth 2-radical closure Gamma_{A,M}:= {y in Kbar^*: y^{2^M} in <A>} eliminates Jac(C)[2] 2-torsion divisibility, reduces constant-branch multiplicity to 1, and upgrades 2-to-1 rigidity to strict 1-to-1 rigidity, yielding a self-contained reduction to primitive 3-term pairs in rank <= 2r+2 (and exact E_+(A) <= (m(A)+2)|A|^2 for r <= 1). Combined with Koymans-Pagano (2017) and a six-line self-contained proof of Freiman's sharp simplex rank bound r <= floor(2L-2), this proves E_+(A) <= (m(A)-1+C_2(r))|A|^2 independent of g and |S|, and yields the characteristic-2 few-products, many-sums theorem: |A. A| <= L|A| with m(A) = 1 implies |A + A| >= C_2(floor(2L-2))^{-1}|A|^2. (4) Certified Extremals, Benchmarks, and Ordinary 2-Torsion Witness (Theorem 1.4): exact zero-float certificates audit 2,588 cyclic compositions, 20,475 finite subsets across p in {2,3,4,5,7}, Frobenius hypercube crossovers (N=4 at p=2, N=10 at odd p), high-degree rank-2 subgroups <t, t^q+t> with |S|=q+1 in {3,5,9,17}, and the ordinary elliptic curve E/F_2: y^2+xy=x^3+1 (du/u = dx/x = omega_E). Backed by 36 pure Init-only Lean 4.36.0 declarations (15 public #print axioms-audited theorems, 0 sorryAx/Classical.choice/ofReduceBool), 10 AST-pure exact-Q/Z certificates (manifest SHA-256 edf5e54af710406cccb497bc9d4b8d6691bd52d138a6402db08e7ea5fc5b8775), and 57 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-0J7BEAJXFB9Z9V10 v1 [math.NT] 13 Dec 2026

Exact Base-p Carry-Graph Edge-Isoperimetric
Trichotomy, Sharp O(|A|) vs. Θ(|A| log |A|) Three-Term
S-Unit Phase Transition, and Genus- and
Support-Independent Rank-r Expansion in
Characteristic 2
Lluis Eriksson
Independent researcher

December 2026
Abstract
In characteristic 0, the Subspace Theorem implies that every finite subset A of a rank-r
multiplicative subgroup (with no scalar multiples, m(A) = 1) satisfies both linear 3-term
additive-triple bounds T+ (A) := |{(a1 , a2 , a3 ) ∈ A3 : a1 +a2 = a3 }| ≤ C3 (r)|A| and quadratic
sumset expansion |A + A| ≥ C4 (r)−1 |A|2 , the latter depending solely on the rank r and
implying the few-products, many-sums theorem. In positive characteristic p ≥ 2, recent work
established quadratic expansion E+ (A) ≤ (m(A) − 1 + Kall (g, |S|))|A|2 for S-unit subsets
on smooth projective curves C/k of genus g ≥ 0, with constants growing exponentially in
g + |S|, while leaving open both the behavior of odd-term additive configurations (T+ (A) and
5-term sums) and whether support- and genus-independent pure rank-r expansion can hold.
We resolve these questions through four interlocking results spanning additive combinatorics, extremal graph isoperimetry, and positive-characteristic arithmetic geometry:
1. Exact Sharp Weighted Base-p Carry-Graph Edge-Isoperimetric Trichotomy
(Theorem P
1.1): For every integer p ≥ 2 and every finitely supported
weight w : Z → N
P
with W := x w(x) ≥ 1, the weighted edge count ep (w) := x,j≥0 min(w(x), w(x+pj ))
on Cay(Z, {±pj }) satisfies




(p = 2),
1
X
ep (w) ≤ κp W log2 W −
w(x) log2 w(x) ,
κp := 1/ log2 3 (p = 3),


x∈Z
1/2
(p ≥ 4).
The
Pp−1proof uses mod-p residue induction, a four-line rotated-path forest inequality
r=0 min(tr , tr+1 mod p ) ≤ 1−tmax +tmin , and extreme-vertex concavity on the ordered
simplex. The constant κp is sharp for every p ≥ 2 and exhibits an exact structural
phase transition at p = 4: intervals [0, pN − 1] saturate κ2 = 1 and κ3 = 1/ log2 3,
tie at p = 4, and arePstrictly outperformed for every p ≥ 5 by base-p binary-digit
N −1
hypercubes HN,p = { j=0 εj pj : εj ∈ {0, 1}}, which attain exact zero-deficit equality
ep (HN,p ) = 12 |HN,p | log2 |HN,p | for every p ≥ 3 and N ≥ 1.
2. Sharp O(|A|) vs. Θ(|A| log |A|) Three-Term Phase Transition (Theorem 1.2):
Across every prime p ≥ 2, every field k of characteristic p, every smooth projective
geometrically connected curve C/k of genus g ≥ 0, every finite S ⊂ C(k) (|S| ≥ 2,
2g − 2 + |S| ≥ 1), and every finite A ⊂ OS∗ (k), weighted line decomposition yields


X
T+ (A) ≤ (m(A) − 1)|A| + N3 (C, S) κp |A| log2 |A| −
wA (x) log2 wA (x) ,
x

with no m(A) multiplier on the logarithmic term and automatic vanishing on single scalar
∗
cosets. Conversely, the Frobenius hypercubes AN,p ⊂ O{0,−1,∞}
(Fp ) (|AN,p | = 3N , m =

1


2
|AN,p | log2 |AN,p |
1) satisfy T+ (AN,2 ) = log2 3 |AN,2 | log2 |AN,2 | and T+ (AN,p ) ≥ 3 log
2
23
2
for all odd p ≥ 3 (with 5-term counts T5 (AN,p ) = Ω(|A| log |A|)), establishing a sharp
qualitative separation from characteristic 0 (and extending to arbitrary characteristic-p
fields and rank-r subgroups via Koymans–Pagano).

3. Genus- and Support-Independent Pure Rank-r Expansion and Few-Products,
Many-Sums in Characteristic 2 (Theorem 1.3): For every field k of characteristic 2,
every smooth projective geometrically connected curve C/k of arbitrary genus g ≥ 0,
every subgroup Γ ⊂ k(C)× of finite Q-rank r := dimQ (Γ ⊗Z Q), and every nonempty
M
×
finite A ⊂ Γ, finite-depth 2-radical closure ΓA,M := {y ∈ K : y 2 ∈ ⟨A⟩} eliminates
Jac(C)[2] 2-torsion divisibility, reduces constant-branch multiplicity to 1, and upgrades
2-to-1 rigidity to strict 1-to-1 rigidity, giving a self-contained reduction to primitive
3-term pairs in rank ≤ 2r + 2. Combined with Koymans–Pagano (2017) and a sixline self-contained proof of Freiman’s sharp simplex rank bound r ≤ ⌊2L − 2⌋, this
proves E+ (A) ≤ (m(A) − 1 + C2 (r))|A|2 independent of g and |S|, and yields the
characteristic-2 few-products, many-sums theorem: |A · A| ≤ L|A| with m(A) = 1
implies |A + A| ≥ C2 (⌊2L − 2⌋)−1 |A|2 .
4. Certified Extremals, Benchmarks, and Ordinary 2-Torsion Witness (Theorem 1.4): Exact zero-float certificates audit 2,588 cyclic compositions, 20,475 finite
subsets across p ∈ {2, 3, 4, 5, 7}, Frobenius hypercube crossovers above the characteristic0 ceiling (N = 4 at p = 2, N = 10 at odd p), high-degree rank-2 subgroups ⟨t, tq + t⟩
with |S| = q + 1 ∈ {3, 5, 9, 17}, and the ordinary elliptic curve E/F2 : y 2 + xy = x3 + 1
(du/u = dx/x = ωE ).
Fifteen core theorems (36 top-level declarations: 15 public axiom-audited theorems, 13
private lemmas, 8 definitions; zero external imports, 0 sorryAx, 0 Classical.choice,
0 ofReduceBool) are formalized in pure Init-only Lean 4.36.0, backed by 10 AST-pure
exact-Q/Z certificates and 57 adversarial pytest checks.

1

Introduction and Main Results

1.1

Additive Configurations in Multiplicative Subgroups: Char 0 vs. Char p

Over a field of characteristic 0, the Subspace Theorem of Evertse, Schlickewei, and Schmidt [10]
implies two fundamental phenomena for any finite subset A of a multiplicative subgroup Γ of
finite Q-rank r := dimQ (Γ ⊗Z Q) (assuming no scalar multiples, m(A) = 1):
1. Linearity of 3-term additive triples: Fixing a1 ∈ A, the equation 1 + (a2 /a1 ) = a3 /a1
has at most C3 (r) solutions, so T+ (A) := |{(a1 , a2 , a3 ) ∈ A3 : a1 + a2 = a3 }| ≤ C3 (r)|A|
grows linearly in |A|.
2. Rank-only quadratic sumset expansion and few-products, many-sums: As shown
by Chang [4, 5], E+ (A) ≤ C4 (r)|A|2 and |A + A| ≥ C4 (r)−1 |A|2 with constants depending
solely on the rank r, independent of the heights, degrees, or prime-support size |S| of the
generators of Γ. Combined with Freiman’s structural bounds [11, 3], small multiplicative
doubling |A · A| ≤ L|A| immediately forces quadratic sumset expansion |A + A| ≥ c(L)|A|2 .
In positive characteristic p ≥ 2, the Frobenius endomorphism x 7→ xp generates infinite
j
j
solution orbits (xp , y p ) to 1 + x + y = 0 and Derksen–Masser p-normal sets [6], while finite
subfields Fq ⊂ K violate sum-product growth completely [1, 17, 16]. Building on Stepanov–Hasse
Wronskian techniques [18, 15, 2, 20], recent work [7, 8, 9] established unconditional quadratic
expansion E+ (A) ≤ (m(A) − 1 + Kall (g, |S|))|A|2 for every finite S-unit subset A ⊂ OS∗ (k)
on every smooth projective curve C/k of genus g ≥ 0 across
p all primes p ≥ 2, together with
opt
sub-exponential lower bounds K (g, |S|) ≥ exp((2 − og (1)) |S|).
Two sharp structural questions remained open:

2


(Q1) How do odd-term additive configurations (3-term triples a1 + a2 = a3 and 5-term relations
a1 + a2 + a3 = a4 + a5 ) behave in positive characteristic? Because Frobenius orbits generate
j
j
arbitrarily long chains a1 + a1 U p = −a1 V p , the characteristic-0 bound T+ (A) = O(|A|)
fails; determining the exact sharp growth rate reduces to an extremal edge-isoperimetric
problem on the carry-coupled infinite Cayley graph Cay(Z, {±pj : j ≥ 0}) (contrasting
with the carry-free homocyclic cubes (Z/mZ)n studied by Harper [12] and Lev [14]).
(Q2) Can quadratic sumset expansion hold with a constant depending purely on the multiplicative
Q-rank r, independent of curve genus g and support size |S|, and yield a function-field
few-products, many-sums theorem? While Koymans and Pagano [13] resolved Voloch’s
conjecture for 3-term equations x + y = 1 in rank-r subgroups (31 · 19r primitive solutions),
4-term rank-r bounds remain wide open for general p ≥ 3. In characteristic 2, however,
2
[K : K ] = 2 annihilates the 4-term rank-3 stratum on every curve, opening a path to a
completely genus- and support-independent rank-r theory provided the Jac(C)[2] 2-torsion
and constant-branch obstructions of [9] can be neutralized without invoking |S| or g.
We answer both (Q1) and (Q2) completely in this paper.

1.2

Notation and Main Theorems

Throughout, p ≥ 2 denotes an integer in Theorem 1.1 and
P a prime in Theorems 1.2–1.4. For a
finite-support weight w : Z → N with total weight W := x∈Z w(x) ≥ 1, we define the weighted
carry-graph edge functional on Cay(Z, {±pj : j ≥ 0}) by
ep (w) :=

∞
XX


min w(x), w(x + pj ) ,

x∈Z j=0

and for a finite subset X ⊂ Z we write ep (X) := ep (1X ) = |{(x, y) ∈ X 2 : y−x = pj for some j ≥
P
0}|. For a probability vector t = (t0 , . . . , tp−1 ) ∈ ∆p−1 := {t ∈ Rp≥0 : p−1
r=0 tr = 1}, we write
Pp−1
H2 (t) := − r=0 tr log2 tr (with 0 log2 0 := 0) for binary Shannon entropy.
For a field k of characteristic p ≥ 2 and a smooth projective geometrically connected curve
C/k of genus g ≥ 0, we write K := k(C), K := k(Ck ), and for any finite S ⊂ C(k) with |S| ≥ 2
×
and D := 2g − 2 + |S| ≥ 1, OS∗ (k) := {f ∈ K : Supp(div(f )) ⊆ S} and OS∗ (k) := OS∗ (k) ∩ K × .
Fixing a base place w0 ∈ S, the valuation-lattice homomorphism eS : OS∗ (k) → Z|S|−1 is
×
eS (u) := (vw (u))w∈S\{w0 } (with ker(eS ) = k ). For any nonempty finite subset A ⊂ K × :
 m(A)
:= maxx∈A |A ∩ xk × | and wA (x) := |{a ∈ A : eS (a) = x}| (for A ⊂ OS∗ (k), so
P
x wA (x) = |A| and maxx wA (x) ≤ m(A));
 T+ (A) := |{(a1 , a2 , a3 ) ∈ A3 : a1 + a2 = a3 }| and T5 (A) := |{(a1 , . . . , a5 ) ∈ A5 : a1 + a2 +
a3 = a4 + a5 }|;
 E+ (A) := |{(a1 , a2 , a3 , a4 ) ∈ A4 : a1 + a2 = a3 + a4 }|;
p

 N3 (C, S) denotes the number of ordered primitive solutions (U, V ) ∈ (OS∗ (k) \ K )2 to
1 + U + V = 0;
 for any integer R ≥ 0, N3pair (K, R) denotes the supremum over all finitely generated
×
×
subgroups G ≤ K × K of Q-rank dimQ (G ⊗Z Q) ≤ R of the number of solutions
2
(W1 , W2 ) ∈ G \ G2 to 1 + W1 + W2 = 0 with W1 , W2 ∈
/K .

3


Theorem 1.1 (Exact Sharp Weighted Base-p Carry-Graph Edge-Isoperimetric P
Trichotomy). For
every integer p ≥ 2 and every finitely supported weight w : Z → N with W := x∈Z w(x) ≥ 1,


if p = 2,


1
X
ep (w) ≤ κp W log2 W −
w(x) log2 w(x) ,
κp := 1/ log2 3 if p = 3,
(1)


x∈Z
1/2
if p ≥ 4.
In particular, for every nonempty finite subset X ⊂ Z, ep (X) ≤ κp |X| log2 |X|. The constant κp
is exact and exhibits a structural phase transition at p = 4:
(a) Interval exact formula (p ≥ 2). For every p ≥ 2 and N ≥ 0, the integer interval
IN,p := {0, 1, . . . , pN − 1} satisfies
ep (IN,p ) = N pN −

|IN,p | − 1
1
pN − 1
=
|IN,p | log2 |IN,p | −
,
p−1
log2 p
p−1

asymptotically saturating κ2 = 1 (p = 2), κ3 = 1/ log2 3 (p = 3), and κ4 = 1/2 (p = 4).
(p ≥ 3). For every p ≥ 3 and N ≥ 1, the base-p
(b) Zero-deficit binary hypercubes
P −1
j
N
binary-digit hypercube HN,p := { N
j=0 εj p : εj ∈ {0, 1}} (|HN,p | = 2 ) satisfies the exact
zero-deficit equality
ep (HN,p ) = N · 2N −1 =

1
|HN,p | log2 |HN,p |,
2

attaining (1) with zero lower-order loss for every p ≥ 4 and strictly outperforming IN,p
(1/ log2 p < 1/2) for every p ≥ 5.
Theorem 1.2 (Sharp O(|A|) vs. Θ(|A| log |A|) Three-Term S-Unit Phase Transition). Let p ≥ 2
be any prime and k any field of characteristic p.
(a) Unconditional all-genus upper bound. For every smooth projective geometrically
connected curve C/k of genus g ≥ 0, every finite S ⊂ C(k) (|S| ≥ 2, D := 2g − 2 + |S| ≥ 1),
and every nonempty finite A ⊂ OS∗ (k),


X

T+ (A) ≤ m(A) − 1 |A| + N3 (C, S) κp |A| log2 |A| −
wA (x) log2 wA (x) , (2)
x∈Z|S|−1
D+|S| 
) and κ is given by Theorem 1.1. In particular, T (A) ≤
where N3 (C, S) ≤ 6 ( |S|
p
+
3
(m(A) − 1)|A| + N3 (C, S)κp |A| log2 |A| universally, and the logarithmic term vanishes
identically whenever A lies in a single k × -coset.

(b) Sharp Frobenius hypercube lower bounds (3-term and 5-term). On P1Fp with
S = {0, −1, ∞} (isomorphic to {0, 1, ∞} via t 7→ −t, coinciding at p = 2, with N3 = 6),
define for every N ≥ 1 the 3N -element monic S-unit family (m(AN,p ) = 1)
n PN −1 j
o
PN −1
j
∗
AN,p := t j=0 εj p (t + 1) j=0 δj p : εj , δj ∈ {0, 1}, εj + δj ≤ 1 ⊂ O{0,−1,∞}
(Fp ).
Then T+ (AN,2 ) = 2N · 3N = log2 3 |AN,2 | log2 |AN,2 | identically for every N ≥ 1 (surpassing
2
the characteristic-0 ceiling 6|A| from N = 4, |A| = 81 onward), while for every odd prime
p ≥ 3,
2
T+ (AN,p ) ≥ 2N · 3N −1 =
|AN,p | log2 |AN,p |
3 log2 3
(surpassing 6|A| from N = 10 onward). Consequently, 5-term relations satisfy T5 (AN,p ) ≥
T+ (AN,p )|AN,p | = Ω(|AN,p |2 log |AN,p |), in sharp contrast to the characteristic-0 bound
T5 (A) = O(|A|2 ).
4


(c) Arbitrary-field rank-r corollary. For every field L of characteristic p ≥ 2, every
subgroup Γ ⊂ L× of finite Q-rank r := dimQ (Γ ⊗Z Q), and every nonempty finite A ⊂ Γ
×
with malg (A) := maxx∈A |A ∩ xFp |, combining Theorem 1.1 with Koymans–Pagano [13,
Theorem 2] gives

T+ (A) ≤ malg (A) − 1 |A| + 31 · 192r κp |A| log2 |A|.
Theorem 1.3 (Genus- and Support-Independent Pure Rank-r Expansion and Few-Products,
Many-Sums in Characteristic 2). Let k be any field of characteristic 2, C/k any smooth projective
geometrically connected curve of arbitrary genus g ≥ 0, and K = k(C).
(a) Self-contained structural reduction via finite-depth 2-radical closure. For every
multiplicative subgroup Γ ⊂ K × of finite Q-rank r := dimQ (Γ ⊗Z Q) and every nonempty
finite subset A ⊂ Γ,

 r


2 −1
E+ (A) ≤ m(A) − 1 + 3 + 6
1 + N3pair (K, 2r + 2)
3
 r


(3)

2 −1
pair
+ 12
1 + N3 (K, 2r + 1) |A|2 ,
2
which is independent of the genus g, the support size |S|, and the 2-rank γC of Jac(C)[2](k).
For r ≤ 1, (3) reduces to the exact bound E+ (A) ≤ (m(A) + 2)|A|2 .
(b) Unconditional pure rank-r expansion and characteristic-2 few-products, manysums. Substituting the Koymans–Pagano bound N3pair (K, R) ≤ 31 · 19R [13, Theorem 2]
into (3) yields E+ (A) ≤ (m(A) − 1 + C2 (r))|A|2 and |A + A| ≥ |A|2 /(m(A) − 1 + C2 (r))
with
 r

 r


2 −1
2 −1
2r+2
C2 (r) := 3 + 6
1 + 31 · 19
+ 12
1 + 31 · 192r+1 .
(4)
3
2
Moreover, for every nonempty finite A ⊂ K × with m(A) = 1 and small multiplicative
doubling |A · A| ≤ L|A| (L ≥ 1), Freiman’s sharp simplex rank bound places A inside a
single coset of a subgroup of Q-rank r ≤ ⌊2L − 2⌋, yielding
−1
|A + A| ≥ C2 ⌊2L − 2⌋
|A|2 ,


E+ (A) ≤ C2 ⌊2L − 2⌋ |A|2 ,

(5)

purely in terms of the doubling constant L (independent of k, C, g, and |S|).
Theorem 1.4 (Certified Extremals, High-Degree Rank-2 Benchmarks, and Ordinary 2-Torsion
Witness). Exact zero-float computations (Certificates C01–C10) establish:
(a) Exhaustive verification of the cyclic linear-forest bound on 2,588 compositions (978 tight),
exact integerized extreme-vertex inequalities through k = 24, and exhaustive verification
of ep (X) ≤ κp |X| log2 |X| across all 4,095 nonempty subsets of {0, . . . , 11} for each p ∈
{2, 3, 4, 5, 7} (20,475 subsets) plus 190 weighted distributions, alongside exact interval vs.
hypercube values certifying the p = 4 phase transition.
(b) Exact Frobenius hypercube 3-term counts T+ (AN,2 ) ∈ {6, 36, 162, 648, 2,430} (N = 1, . . . , 5),
5-term counts T5 (AN,2 ) ∈ {60, 3,600, 69,660} (N = 1, 2, 3), and exact odd-prime counts
T+ (AN,p ) = 2N · 3N −1 for p = 3 (N = 1, 2, 3: 2, 12, 54) and p = 5 (N = 1, 2: 2, 12).
(c) Exact rational additive energies in the characteristic-2 rank-2 subgroups Γq = ⟨t, tq + t⟩ ⊂
Fq (t)× of growing support |S| = q + 1 ∈ {3, 5, 9, 17}: across boxes (L = 5, 7) and Frobenius
orbits (|A| = 16), E+ (A)/|A|2 remains uniformly within [2.875, 4.199] even as |S| grows,
while C2 (r) equals 3 (r ≤ 1) and 11,513,860,395 (r = 2).
5


Figure 1: (a) Exact carry-graph edge-isoperimetric trichotomy κp of Theorem 1.1 across bases
p = 2, . . . , 13, showing the sharp phase transition at p = 4 between integer intervals [0, pN − 1]
(1/ log2 p) and zero-deficit base-p binary hypercubes HN,p (1/2 exact for all p ≥ 3). (b) Certified
finite-size ratios from Certificate C02, showing H8,p (|X| = 256, exact 1/2) overtaking [0, pN − 1]
from p = 4 onward.
(d) On the smooth ordinary elliptic curve E/F2 : y 2 + xy = x3 + 1 (|E(F2 )| = 4, |E(F4 )| = 8,
γE = 1), u = x satisfies div(x) = 2((0, 1) − O) and du/u = dx/x = ωE ̸= 0, giving
v2 (eS (x)) = 1 in Div0S (E) while v2 (x̄) = 0 identically inside the 2-radically closed group
ΓA,M /T .

2

Proof of Theorem 1.1: Exact Carry-Graph Isoperimetric Trichotomy

We begin with a four-line elementary lemma on cyclic adjacent minima that requires no sorting
or Abel summation.
Lemma 2.1 (Rotated-Path Cyclic
Forest Bound). For every integer p ≥ 3 and every t =
Pp−1
p
(t0 , . . . , tp−1 ) ∈ R≥0 , letting S := r=0 tr , tmax := maxr tr , and tmin := minr tr , we have
p−1
X

min(tr , tr+1 mod p ) ≤ S − tmax + tmin .

(6)

r=0

Proof. First, for any finite sequence (x0 , . . . , xn−1 ) ∈ Rn≥0 (n ≥ 1), we claim the path inequality
n−2
X
i=0

min(xi , xi+1 ) + max xi ≤
0≤i<n

n−1
X

xi .

(7)

i=0

For n = 1 this is 0 + x0 ≤ x0 . For n ≥ 2, let M ′ := max1≤i<n xi . Since x1 ≤ M ′ , we have
min(x0 , x1 ) + max(x
M ′ ) ≤ x0 + M ′ (if x0 ≤ M ′ , min(x0 , x1 ) ≤ x0 ; if x0 > M ′ , min(x0 , x1 ) ≤
P0 ,n−2
′
x1 ≤ M ). Adding i=1 min(xi , xi+1 ) to both sides and applying the induction hypothesis to
(x1 , . . . , xn−1 ) yields (7) (formalized constructively over N in Lean 4.36.0 as path adj min add
max le sum).
Now cyclically shift t so that tp−1 = tmin (leaving the left-hand side of (6), S, tmax ,
and tmin unchanged). Applying (7) to (t0 , . . . , tp−1 ) and adding the single wrap-around edge
min(tp−1 , t0 ) = min(tmin , t0 ) = tmin yields (6) (Lean cyclic adj min forest bound).
6


Lemma 2.2 (Simplex Cyclic-Entropy Inequality). For
Pp−1every integer p ≥ 2 and every t ∈
∆p−1 , define M2 (t0 , t1 ) := 2 min(t0 , t1 ) and Mp (t) := r=0 min(tr , tr+1 mod p ) for p ≥ 3. Then
Mp (t) ≤ κp H2 (t) with κ2 = 1, κ3 = 1/ log2 3, and κp = 1/2 for all p ≥ 4.
Proof. For p = 2, write t = (t, 1 − t) with t ∈ [0, 1/2] by symmetry. The function h(t) :=
H2 (t, 1 − t) − 2t is concave on [0, 1/2] with h(0) = h(1/2) = 0, hence h(t) ≥ 0 throughout [0, 1/2].
For p ≥ 3, by Lemma 2.1 it suffices to prove 1 − tmax + tmin ≤ κp H2 (t). Since both
sides are symmetric under permuting
Pp coordinates of t, restrict to the ordered (p − 1)-simplex
∆≥
:=
{t
≥
t
≥
·
·
·
≥
t
≥
0
:
1
2
p
p−1
i=1 ti = 1}, on which 1 − tmax + tmin = 1 − t1 + tp is affine
linear and κp H2 (t) is strictly concave. Consequently, the minimum of κp H2 (t) − (1 − t1 + tp ) on
the compact simplex ∆≥
p−1 is attained at one of its p extreme vertices
vk :=


1
1
...,0
k , . . . , k , 0,
| {z }

| {z }
k

(1 ≤ k ≤ p),

p−k

at which H2 (vk ) = log2 k and 1 − t1 + tp equals (k − 1)/k for 1 ≤ k ≤ p − 1 and 1 for k = p.
 Case p = 3 (κ3 = 1/ log2 3): At k = 1, 0 = 0; at k = 2, 1/2 < log2 2/ log2 3 (equivalently
31 < 22 ); at k = 3, 1 = log2 3/ log2 3 (Lean vertex p3 exact and phase transition).
 Case p ≥ 4 (κp = 1/2): At k = 1, 0 = 0; at k = 2, 1/2 = 12 log2 2; for 3 ≤ k ≤ p − 1,
(k − 1)/k < 21 log2 k ⇐⇒ 22(k−1) < k k , which holds by induction on k ≥ 3 (base k = 3:
16 < 27; step: 22k = 4 · 22(k−1) < 4k k ≤ (k + 1)k k < (k + 1)k+1 , Lean vertex pge4
strict all k); finally at k = p, 1 ≤ 12 log2 p ⇐⇒ 4 ≤ p, with exact equality at p = 4 and
strict inequality for all p ≥ 5.

This proves Mp (t) ≤ κp H2 (t) for every p ≥ 2 and every t ∈ ∆p−1 .
Proof of Theorem 1.1. We prove (1) by induction on the diameter diam(w) := max Supp(w) −
min Supp(w). If diam(w) = 0, then w is supported at a single integer x0 , so ep (w) = 0 and
W log2 W − w(x0 ) log2 w(x0 ) = 0.
Now assume diam(w)
classes modulo p, setting wr (y) :=
P≥ 1. Partition Z into its p residueP
w(py + r) and Wr := y∈Z wr (y) for 0 ≤ r ≤ p − 1, so p−1
r=0 Wr = W . Notice that if at
least two classes are nonempty, each nonempty wr has diam(wr ) ≤ ⌊diam(w)/p⌋ < diam(w);
if only one residue class r0 is nonempty, then ep (w) = ep (wr0 ) (no j = 0 edges exist) and
diam(wr0 ) = diam(w)/p < diam(w), so the induction hypothesis applies immediately.
Splitting the sum defining ep (w) into j = 0 and j ≥ 1:
r and corresponds
 For j ≥ 1, x+pj ≡ x (mod p), so (x, x+pj ) lies in the same residue classP
j−1
bijectively to (y, y + p ) in wr . Hence the j ≥ 1 contribution equals p−1
r=0 ep (wr ).
 For j = 0, every x ≡ r (mod p) satisfies x + 1 ≡ r + 1 (mod p), so
X

X
X

min w(x), w(x+1) ≤ min
w(x),
w(x+1) = min(Wr , Wr+1 mod p ).
x≡r

(mod p)

x≡r

x≡r

Summing over r = 0, . . . , p − 1 bounds the j = 0 contribution by W · Mp (t) for t :=
(W0 /W, . . . , Wp−1 /W ) (at p = 2, both r = 0 and r = 1 contribute min(W0 , W1 ), giving
2 min(W0 , W1 ) = W · M2 (t)).

7


Figure 2: (a) Normalized 3-term additive triples T+ (A)/|A| for Frobenius hypercubes AN,p ⊂
∗
O{0,−1,∞}
(Fp ) (|AN,p | = 3N , m = 1) vs. the characteristic-0 ceiling 6 (Certificate C09): characteristic 2 surpasses 6 at N = 4 (|A| = 81) and odd primes surpass 6 at N = 10. (b) Sharp
two-sided Θ(|A| log2 |A|) bracket on S = {0, −1, ∞} (N3 = 6) from Theorem 1.2.
Applying Lemma 2.2 to t := (W0 /W, . . . , Wp−1 /W ) and the induction hypothesis to each
nonempty wr yields


X
X
κp Wr log2 Wr −
wr (y) log2 wr (y)
ep (w) ≤ W · Mp (t) +
y

r:Wr >0


X
X
X
Wr
≤ κp −
Wr log2
+
Wr log2 Wr −
w(x) log2 w(x)
W
r:Wr >0
r:Wr >0
x∈Z


X
= κp W log2 W −
w(x) log2 w(x) ,
x∈Z

proving (1).
Part (a): For IN,p = {0, . . . , pN −1}, each step pj (0 ≤ j ≤ N −1) admits exactly pN −pj pairs
PN −1 N
2 , and no pairs exist for j ≥ N . Summing gives e (I
j
(x, x + pj ) ∈ IN,p
p N,p ) =
j=0 (p − p ) =
N
N
N p − (p − 1)/(p − 1) (Lean interval carry edges exact).
Part (b): For p ≥ 3 and x, y ∈ HN,p with base-p digits εj , ηj ∈ {0, 1}, we claim y − x = pj
(j ≥ 0) holds if and only if j < N , εj = 0, ηj = 1, and εi = ηi for all i =
̸ j. Indeed, adding pj
to x adds 1 to digit j: if εj = 0, digit j becomes 1 with no carry; if εj = 1, digit j becomes
1+1 = 2 < p (since p ≥ 3), which does not belong to {0, 1} and triggers no carry, so x+pj ∈
/ HN,p .
Counting choices of j ∈ {0, . . . , N − 1} and the remaining N − 1 binary digits gives ep (HN,p ) =
N · 2N −1 = 12 |HN,p | log2 |HN,p | identically (Lean hypercube zero deficit exact).

3

Proof of Theorem 1.2: Sharp Three-Term S-Unit Phase Transition

Proof of Theorem 1.2. Part (a): Unconditional all-genus upper bound. Base-change K =
k(C) ,→ K = k(Ck ) preserves m(A) (since C/k is smooth and geometrically connected,
K ∩k = k), |A|, and T+ (A). Let (a1 , a2 , a3 ) ∈ A3 satisfy a1 +a2 = a3 , equivalently 1+x2 +x3 = 0
with x2 := a2 /a1 , x3 := −a3 /a1 ∈ OS∗ (k).
×

×

 Constant triples (x2 ∈ k ): Then x3 = −1 − x2 ∈ k as well, so a2 , a3 ∈ A ∩ a1 k × . For
each fixed a1 ∈ A, the element a3 = a1 + a2 ∈ A ∩ a1 k × satisfies a3 ̸= a1 (since a2 ̸= 0),

8


leaving at most |A ∩ a1 k × | − 1 ≤ m(A) − 1 choices for a3 , each uniquely determining
a2 = a3 − a1 . Hence constant triples contribute at most (m(A) − 1)|A| in total.
T
×
pn
 Non-constant triples (x2 ∈
/ k ): Since n≥0 K = k on any smooth curve, there is a
j
j
unique maximal j ≥ 0 such that (x2 , x3 ) = (U p , V p ) with 1 + U + V = 0 and (U, V ) ∈
D+|S| 
p
p
p
(O∗ (k) \ K )2 (indeed U ∈ K ⇐⇒ V = −1 − U ∈ K ). There are N (C, S) ≤ 6 ( |S| )
3

S

3

choices for (U, V ) (by [9, Theorem 1.1(c)], whose height bound H(1, U, V ) ≤ D comes
directly from (1 : U : V ) = (ωV − ωU : −ωV : ωU ) in H 0 (Ck , Ω1C (S))).
×

Fix one primitive solution (U, V ) and let u := eS (U ) ∈ Z|S|−1 \ {0} (nonzero since U ∈
/k
×
and ker(eS ) = k ). For every triple (a1 , a2 , a3 ) belonging to (U, V ) at Frobenius depth
j
j
j ≥ 0, we have a2 = a1 U p and a3 = −a1 V p , so a1 and j determine a2 uniquely, a2 and
j determine a1 uniquely, and eS (a2 ) − eS (a1 ) = pj u. Therefore, for any fixed x ∈ Z|S|−1
and j ≥ 0, the number of triples with eS (a1 ) = x and eS (a2 ) = x + pj u is at most
min(wA (x), wA (x + pj u)).
Decompose Z|S|−1 into disjoint cosetsP
C of the cyclic subgroup Z · u. On each coset
C = x0 + Zu with total weight WC := n∈Z wA (x0 + nu) > 0, define the 1-dimensional
weight w̃C (n) := wA (x0 + nu). By Theorem 1.1,
XX

ep (w̃C ) =
min wA (x0 + nu), wA (x0 + (n + pj )u)
n∈Z j≥0


X
≤ κp WC log2 WC −
wA (x) log2 wA (x) .
x∈C

Notice that this argument holds regardless of whether u ∈ pZ|S|−1 , so higher-genus
Jac(C)[p] p-torsion
causes zero loss.
Summing over all nonempty cosets C and using
P
P
WC ≤ |A| (so C WC log2 WC ≤ ( C WC ) log2 |A| = |A| log2 |A|) yields


X X
X

j
min wA (x), wA (x + p u) ≤ κp |A| log2 |A| −
wA (x) log2 wA (x) .
x∈Z|S|−1 j≥0

x∈Z|S|−1

Summing over all N3 (C, S) primitive solutions (U, V ) establishes (2).
Part (b): Sharp Frobenius P
hypercube lower P
bounds. Fix any prime p ≥ 2 and N ≥ 1. Because
−1
N −1
j and
j
N
the base-p representations of N
ε
p
j
j=0
j=0 δj p with εj , δj ∈ {0, 1} are unique, the 3
polynomials in AN,p are pairwise distinct and monic, so |AN,p | = 3N and m(AN,p ) = 1. For any
a1 ∈ AN,p and any coordinate j ∈ {0, . . . , N − 1} at which (εj , δj ) = (0, 0) (there are N · 3N −1
j
j
such pairs (a1 , j)), both a2 := a1 tp and a3 := a1 (t + 1)p belong to AN,p and satisfy
j

j

a1 + a2 = a1 (1 + tp ) = a1 (t + 1)p = a3 ,
giving two distinct ordered triples (a1 , a2 , a3 ) and (a2 , a1 , a3 ) in A3N,p (since a1 ̸= a2 ). Differj

ent choices of (a1 , j) yield distinct triples because a2 /a1 = tp determines j uniquely. Thus
T+ (AN,p ) ≥ 2N · 3N −1 = 3 log2 3 |AN,p | log2 |AN,p | for every prime p ≥ 2 (Lean frobenius
2
hypercube beats char0 odd verifies 2N · 3N −1 > 6 · 3N for all N ≥ 10).
When p = 2, a1 + a2 + a3 = 0 is S3 -symmetric, so each unordered Frobenius triangle
{a1 , a2 , a3 } yields all 6 ordered triples (T+ (AN,2 ) ≥ 6N · 3N −1 = 2N · 3N ). Conversely, for any
j
j
triple a1 + a2 = a3 in AN,2 , (a2 /a1 , a3 /a1 ) = (U 2 , V 2 ) for one of the 6 primitive solutions
(U, V ) on S = {0, −1, ∞} = {0, 1, ∞} (since −1 = 1 in F2 ). By S3 -symmetry of {a1 , a2 , a3 },
assume (U, V ) = (t, t + 1), so e0 (a2 ) = e0 (a1 ) + 2j , e1 (a2 ) = e1 (a1 ), e0 (a3 ) = e0 (a1 ), and
e1 (a3 ) = e1 (a1 ) + 2j . In binary, bit j of e0 (a1 ) must be 0: if bit j of e0 (a1 ) were 1, then bit j
9


of e1 (a1 ) would be 0 (by εj (a1 ) + δj (a1 ) ≤ 1), whence e0 (a3 ) = e0 (a1 ) and e1 (a3 ) = e1 (a1 ) + 2j
would both have bit j equal to 1, violating εj (a3 ) + δj (a3 ) ≤ 1. Symmetrically, bit j of e1 (a1 )
must also be 0 (otherwise e0 (a2 ) = e0 (a1 ) + 2j and e1 (a2 ) = e1 (a1 ) both have bit j equal to
1). Thus (εj (a1 ), δj (a1 )) = (0, 0) is forced, proving exact equality T+ (AN,2 ) = 2N · 3N for every
N ≥ 1 (and for every odd prime p ≥ 3, the same digit constraint forces T+ (AN,p ) = 2N · 3N −1
j
j
since 1 + tp = (t + 1)p is the unique positive-sign primitive relation among monic polynomials
in AN,p ).
For 5-term relations a1 + a2 + a3 = a4 + a5 , every triple (a1 , a2 , a4 ) ∈ A3N,p with a1 + a2 = a4
and every a3 = a5 ∈ AN,p gives a distinct 5-tuple, proving T5 (AN,p ) ≥ T+ (AN,p )|AN,p | =
Ω(|AN,p |2 log |AN,p |).
Part (c): Arbitrary-field rank-r corollary. Let L be any field of characteristic p ≥ 2, Γ ⊂ L×
any subgroup with dimQ (Γ⊗Z Q) = r < ∞, and A ⊂ Γ nonempty finite. Replace Γ by the finitely
×
generated subgroup ΓA := ⟨A⟩ (rank ≤ r) and let T := ΓA ∩ Fp (finite of order coprime to p),
×
×
so ΛA := ΓA /T ∼
= Zr0 (r0 ≤ r). Constant triples (a2 /a1 ∈ F , hence a3 /a1 = 1 + a2 /a1 ∈ F )
p

p

contribute at most (malg (A) − 1)|A|. For every non-constant triple a1 + a2 = a3 , let x2 = a2 /a1 ,
×
x3 = −a3 /a1 ∈ ΓA (note −1 ∈ Fp , so enlarging ΓA by −1 does not change its Q-rank r0 ≤ r).
Let GA := ⟨ΓA , −1⟩ × ⟨ΓA , −1⟩ ≤ L× × L× (rank ≤ 2r). Since ΛA ∼
= Zr0 is finitely generated
and has no nontrivial infinitely p-divisible elements, each non-constant (x2 , x3 ) ∈ GA admits a
j
j
unique maximal j ≥ 0 such that (x2 , x3 ) = (U p , V p ) with (U, V ) ∈ GA \ GpA (noting T p = T
since p ∤ |T |). By Koymans–Pagano [13, Theorem 2], the equation (−U ) + (−V ) = 1 has at
most 31 · 192r solutions (U, V ) ∈ GA \ GpA . For each such (U, V ), u := Ū ∈ ΛA \ {0}, and
applying Theorem 1.1 along cosets of Z · u in ΛA yields at most κp |A| log2 |A| triples, completing
Part (c).

4

Proof of Theorem 1.3: Characteristic-2 Pure Rank-r Expansion and Few-Products, Many-Sums

Proof of Theorem 1.3. Part (a): Finite-depth 2-radical closure and structural reduction. Let k
be any field of characteristic 2, C/k smooth projective geometrically connected of arbitrary genus
g ≥ 0, Γ ⊂ K × of finite Q-rank r, and A ⊂ Γ nonempty finite. Base-change K ,→ K = k(Ck )
preserves m(A), |A|, |A + A|, and E+ (A). Set ΓA := ⟨A⟩ ⊆ Γ, a finitely generated subgroup of
Q-rank r0 ≤ r.
For every additive quadruple (a1 , a2 , a3 , a4 ) ∈ A4 with a1 +a2 = a3 +a4 , set x2 := a2 /a1 , x3 :=
a3 /a1 , x4 := a4 /a1 ∈ ΓA (in characteristic 2, −1 = 1), so 1 + x2 + x3 + x4 = 0.
 Case 0 (vanishing proper subsum): Contributes at most 3|A|2 .
×

 Case 1 (all ratios in k ): Contributes at most (m(A) − 1)|A|2 via
(m(A) − 1)|A|2 (Lean coset case1 energy bound).

P

mi (mi − 1)2 ≤

2

 Case 2 (K -rank 3): Because Ck is a smooth curve over an algebraically closed field of
2
characteristic 2, the Frobenius extension satisfies [K : K ] = 2. Hence no 3-dimensional
2
K -subspace exists, and Case 2 is identically empty for every genus g ≥ 0.
T
j
2n
For all remaining quadruples, n≥0 K = k gives a unique maximal j ≥ 0 with xi = yi2
2

and dimK 2 spanK 2 {1, y2 , y3 , y4 } = 2, occupying d ∈ {3, 4} distinct K -cosets (d = 2 is excluded
2

because K -independence of {1, u} would split 1 + y2 + y3 + y4 = 0 into a 2 + 2 vanishing proper
subsum, already counted in Case 0). Because A4 is finite, let M0 ≥ 2 be strictly larger than
max(j + k + 2) over all non-Case-0/1 quadruples in A4 (where k ≥ 0 is the inner Frobenius
depth defined below). Define the finite-depth 2-radical closure


M0
M0 −2
×
×
Γ∗ := y ∈ K : y 2 ∈ ΓA ,
H := y ∈ K : y 2
∈ ΓA ⊆ Γ∗ .
10


×

M

×

Because the Frobenius power map y 7→ y 2 0 is an injective group homomorphism K ,→ K in
characteristic 2, both H and Γ∗ embed into the finitely generated abelian group ΓA . Consequently,
H and Γ∗ are finitely generated abelian groups of Q-rank at most r0 ≤ r, and their torsion
n
×
×
subgroups TH := H ∩ F2 ⊆ T∗ := Γ∗ ∩ F2 have finite odd order (since z 2 = 1 ⇐⇒ z = 1 in
characteristic 2). Three decisive consequences follow immediately:
1. Genus- and support-free coset count: Since H 2 ⊆ H ∩ K
H/(H ∩ K

×2

×2

and TH = TH2 (odd order),

) ≤ |H/H 2 | = 2rank(H) ≤ 2r .

j

Every yi has yi2 = xi ∈ ΓA with j ≤ M0 − 2, so yi ∈ H. Fixing one representative u ∈ H

r
2
per nontrivial K -coset of H gives at most 2r − 1 nontrivial cosets, hence at most 2 2−1

r
unordered coset pairs (and 0 if r ≤ 1) and at most 2 3−1 unordered coset triples (and 0 if
r ≤ 1).
×

2. Zero 2-divisibility of every non-square in Λ∗ := Γ∗ /(Γ∗ ∩ k ): Because Γ∗ is finitely
×
×
×
generated and Γ∗ ∩ k is saturated inside Γ∗ (if z m ∈ k then z ∈ k ), Λ∗ is a free abelian
2
group of rank ≤ r. For every y ∈ Γ∗ \ K , we have ȳ ∈
/ 2Λ∗ (i.e. v2 (ȳ) = 0 identically,
completely unaffected by Jac(C)[2](k)): indeed, if ȳ = 2h̄ in Λ∗ for some h ∈ Γ∗ , then
×
×
2
y/h2 ∈ k = (k )2 , contradicting y ∈
/K .
3. Finite-rank closure of inner coefficients: For any pair {u, v} ⊂ H in distinct nontrivial
2
K -cosets with a relation 1 + α2 u + β 2 v = 0, the coordinate-free Kähler-differential identity
×
(1 : α2 u : β 2 v) = (ωv − ωu : ωv : ωu ) (characteristic 2) fixes α, β ∈ K uniquely from the
2
2
cosets (uK , vK ) alone.
We now bound Subcases 3a (d = 4) and 3b (d = 3):

r
 Subcase 3a (d = 4, four distinct cosets in H): There are at most 6 2 3−1 ordered coset
quadruples (1, u2 , u3 , u4 ). For each such quadruple, write yi = gi2 ui ; since gi2 = yi /ui ∈
M −1
×
H, we have gi2 0 ∈ ΓA , so gi ∈ Γ∗ . Fix the unique α2 , α3 , β2 , β4 ∈ K satisfying
1 + α22 u2 + α32 u3 = 0 and 1 + β22 u2 + β42 u4 = 0 (α2 ̸= β2 ), obtaining 1 + w1 + w2 = 0 with
w1 := g3 /α3 , w2 := g4 /β4 , and g2 = w1 α2 + w2 β2 .
×

2

– Constant branch (w1 = c ∈ k \ {1}): Here y2 = g2 (c)2 u2 ∈ H \ K , so Property 2
above gives v2 (ȳ2 ) = 0 in Λ∗ . Hence a2 /a1 = 2j ȳ2 in Λ∗ determines j = v2 (a2 /a1 )
uniquely (Lconst = 1, independent
of g and |S|), recovering y2 , g2 (c), c, and (a3 , a4 ).

r
Contribution: ≤ 6 2 3−1 |A|2 .
×

k

k

/ k ): Write (w1 , w2 ) = (W12 , W22 ) with 1 + W1 + W2 = 0
– Non-constant branch (w1 ∈
2
and W1 , W2 ∈
/ K (k ≤ M0 − 2). Define

e 1 := z ∈ K × : z 22M0 ∈ ⟨ΓA , α2M0 ⟩ ,
Γ
3


e 2 := z ∈ K × : z 22M0 ∈ ⟨ΓA , β 2M0 ⟩ ,
Γ
4

e 12 := {z ∈ K × : z 22M0 ∈ ⟨ΓA , α2M0 , β 2M0 ⟩}. By injectivity of z 7→ z 22M0 , Γ
e 1 and
and Γ
3
4
e 2 are finitely generated of Q-rank at most r + 1, so G := Γ
e1 × Γ
e 2 is finitely generated
Γ
M0 −1
2
of Q-rank at most 2r + 2. Since k ≤ M0 − 2 and g3
∈ ΓA , we have
2M0

W12

2M0 −k

= (g3 /α3 )2

M0 −1

= g32

2M0 +1−k

M0

α32

−2M0 −k

M0

∈ ⟨ΓA , α32

⟩,

2
e 1 and identically W2 ∈ Γ
e 2 , with (W1 , W2 ) ∈ G \ G2 (since W1 , W2 ∈
so W1 ∈ Γ
/ K ).
Hence there are at most N3pair (K, 2r + 2) choices for (W1 , W2 ). For each fixed

11


2

k+1

e 12 \ K ; then y3 = W 2 U3 , so in the free abelian group
(W1 , W2 ), set U3 := α32 u3 ∈ Γ
1
e 12 := Γ
e 12 /(Γ
e 12 ∩ k × ),
Λ
a3 /a1 = 2j U 3 + 2j+k+1 W 1 .
e 12 \ K 2 , Property 2 yields v2 (U 3 ) = 0 ≤ v2 (W 1 ) in Λ
e 12 . Applying the
Because U3 ∈ Γ
strict 1-to-1 regime of 2-adic valuation rigidity (formalized in Lean 4.36.0 as char2
e 12 where at least one
odd g strict one to one, and directly on coordinates of Λ
coordinate of U 3 is odd, fixing j as the minimum 2-adic valuation of a3 /a1 , and then
fixing k uniquely from a3 /a1 − 2j U 3 since W 1 ̸= 0), each (a1, a3 ) ∈ A2 determines
r
(j, k) uniquely (multiplicity 1, not 2). Contribution: ≤ 6 2 3−1 N3pair (K, 2r + 2) |A|2 .

 Subcase 3b (d = 3, one colliding coset pair): Choosing which unordered pair collides ( 42 = 6
choices), normalizing by a canonical element a′1 of the
the two
 colliding pair, and2 ordering
2r −1
2
non-colliding cosets (2 choices) gives at most 12 2 configurations 1+g2 +g3 u3 +g42 u4 = 0
e 1 :=
with gi ∈ Γ∗ and fixed 1 + α32 u3 + α42 u4 = 0, yielding 1 + g2 + (g3 /α3 ) = 0. Define Γ
2M0
M0
×
2
2
e 1 := Γ
e 1 /(Γ
e 1 ∩ k × ),
{z ∈ K : z
∈ ⟨ΓA , α3 ⟩} (finitely generated of Q-rank ≤ r + 1), Λ
e 1 \ K 2 , so Property 2 yields v2 (U 3 ) = 0 in Λ
e 1 . In the constant branch
and U3 := α32 u3 ∈ Γ
×
2
j
′
′
e
(g2 = c ∈ k \ {1}), y3 = (1 + c) U3 has a3 /a1 = 2 U 3 in Λ1 , fixing j uniquely from (a′1 , a′3 )

r
k
k
and contributing ≤ 12 2 2−1 |A|2 . In the non-constant branch, (g2 , g3 /α3 ) = (W12 , W22 )
e 1 (where Γ∗,2 := {z ∈ K × : z 22M0 ∈ ΓA } has Q-rank ≤ r), giving total rank
lies in Γ∗,2 × Γ
e 1 fixes
≤ 2r + 1 and at most N3pair (K, 2r + 1) pairs (W1 , W2 ); strict 1-to-1 rigidity in Λ
 pair
2r −1
2
(j, k) uniquely, contributing ≤ 12 2 N3 (K, 2r + 1)|A| .


r
r
Summing Cases 0, 1, 3a, and 3b establishes (3), and for r ≤ 1, 2r −1 ≤ 1 forces 2 2−1 = 2 3−1 = 0
(Lean char2 rank le1 exact constant).
Part (b): Pure rank-r bound and self-contained proof of few-products, many-sums. Applying
×
×
Koymans–Pagano [13, Theorem 2] directly to G ≤ K × K of Q-rank ≤ R gives N3pair (K, R) ≤
2
31 · 19R (since 1 + W1 + W2 = 0 is W1 + W2 = 1 in characteristic 2 and W1 , W2 ∈
/ K =⇒
(W1 , W2 ) ∈
/ G2 ), proving (4) and |A + A| ≥ |A|2 /(m(A) − 1 + C2 (r)) by Cauchy–Schwarz (Lean
cauchy schwarz list bound).
Finally, let A ⊂ K × be any nonempty finite set with m(A) = 1 and |A · A| ≤ L|A|. Let
×
TK := K × ∩ F2 ; since C/k is geometrically connected, k is algebraically closed in K, so
TK ⊆ k × . Because m(A) = 1, the projection π : A → K × /TK into the torsion-free abelian
group K × /TK is injective, giving |π(A)| = |A| and |π(A) · π(A)| ≤ |A · A| ≤ L|π(A)|. Let
X ⊂ V := ⟨π(A)⟩ ⊗Z Q ⊂ RN be the additive image of π(A) (so |X| = |A| and |X + X| ≤ L|X|),
and let d ≥ 0 be the affine dimension of X. We prove Freiman’s Lemma [11, 19],


d+1
|X + X| ≥ (d + 1)|X| −
,
(8)
2
by induction on d + |X|: for d = 0, 1 ≥ 1. For d ≥ 1, choose a vertex v0 of conv(X), set
X ′ := X \ {v0 }, and let d′ := dimaff (X ′ ) ∈ {d − 1, d}.
 If d′ = d − 1, let H be the affine hyperplane containing X ′ . Then X ′ + X ′ ⊂ 2H,
v0 + X ′ ⊂ v0 + H, and 2v0 ∈ {2v0 } lie in three parallel hyperplanes and are therefore
pairwise disjoint,
so the induction hypothesis
on X ′ yields |X + X| = |X ′ + X ′ | + |X ′ | + 1 ≥


d|X ′ | − d2 + |X ′ | + 1 = (d + 1)|X| − d+1
2 .
 If d′ = d, choose a supporting hyperplane H0 of conv(X ′ ) visible from v0 that contains
a (d − 1)-dimensional facet F = X ′ ∩ H0 of conv(X ′ ) (so |F | ≥ d), with associated
linear functional ℓF constant on H0 , bounded above by ℓF (H0 ) on X ′ , and satisfying
ℓF (v0 ) > ℓF (H0 ). Then 2v0 and all v0 + y (y ∈ F ) have ℓF -values strictly exceeding

12


Figure 3: (a) Exact additive-energy ratios E+ (A)/|A|2 in the characteristic-2 rank-2 subgroups
Γq = ⟨t, tq + t⟩ ⊂ Fq (t)× as support size |S| = q + 1 grows across {3, 5, 9, 17} (Certificate C07):
all three families remain uniformly bounded in [2.875, 4.199]. (b) Decimal digits of the genusand support-independent pure rank-r ceiling C2 (r) of Theorem 1.3(b) across r = 0, . . . , 6
(Certificate C06).
2ℓF (H0 ) ≥ max ℓF (X ′ + X ′ ), contributing at least 1 + |F | ≥ d + 1 sums outside X ′ + X ′
and closing the induction.

Because |X| ≥ d + 1, d+1
= d2 (d + 1) ≤ d2 |X|, so (8) gives L|X| ≥ |X + X| ≥ ( d2 + 1)|X|
2
(Lean freiman rank bound from lemma, sharp on the d-simplex by freiman simplex sharp
all d), hence d ≤ ⌊2L − 2⌋. Translating X by a base point a0 ∈ A places a−1
0 A inside a
×
×
subgroup Γ ⊂ K whose quotient Γ/(Γ ∩ TK ) has rank d ≤ ⌊2L − 2⌋; since TK ⊆ F2 is torsion,
−1
dimQ (Γ ⊗Z Q) = d ≤ ⌊2L − 2⌋. Applying (4) to a−1
0 A (which has m(a0 A) = m(A) = 1,
−1
−1
−1
E+ (a0 A) = E+ (A), and |a0 A + a0 A| = |A + A|) proves (5).

5

Certified Benchmarks, Ordinary 2-Torsion Witness, and Tables

Proof of Theorem 1.4. All computations are performed in exact integer and rational arithmetic
via verify cycle11 exact.py (0 float literals, 0 ast.Div nodes; manifest SHA-256 prefix
edf5e54af710406c).
 Part (a) (Certificates C01–C03): Exhaustive enumeration over all 2,588 compositions of
(3, 12), (4, 10), (5, 8), (6, 7), (7, 6) confirms Lemma 2.1 (978 tight); exact integer inequalities
22(k−1) < k k (3 ≤ k ≤ 24) and 4a aa (100−a)100−a ≤ 100100 (0 ≤ a ≤ 50) confirm Lemma 2.2;
all 4,095 nonempty subsets of {0, . . . , 11} for each p ∈ {2, 3, 4, 5, 7} (20,475 subsets) and
190 weighted distributions satisfy the exact integerized form of (1). Table 1 displays the
certified interval vs. binary-hypercube comparison across p ∈ {2, 3, 4, 5, 6, 7, 11}.
 Part (b) (Certificates C04, C05, C09): Exact Fp [t] arithmetic confirms N3 (P1 , {0, 1, ∞}) = 6
over F2 , F3 , F5 , F7 (giving exact upper-to-lower ratio 9 at p = 3), exact Frobenius hypercube
counts T+ (AN,2 ) = 2N · 3N (N = 1, . . . , 5) and T+ (AN,p ) = 2N · 3N −1 (p = 3, 5), exact
5-term counts T5 (AN,2 ) = 60, 3,600, 69,660 (N = 1, 2, 3), and the exact crossover thresholds
N = 4 (p = 2: 648 > 486) and N = 10 (odd p: 393,660 > 354,294).
 Part (c) (Certificates C06, C07): Exact F2 [t] arithmetic evaluates E+ (A)/|A|2 and T+ (A) in
Γq = ⟨t, tq + t⟩ across q ∈ {2, 4, 8, 16} (Table 2), alongside exact C2 (r) values (r = 0, . . . , 6),

13


Table 1: Certified carry-graph edge counts on integer intervals IN,p = [0, pN − 1] vs. binary-digit
hypercubes H8,p (|X| = 256, ep /(|X| log2 |X|) = 1/2 exact for all p ≥ 3), witnessing the p = 4
phase transition (Certificate C02).
N (|IN,p |) ep (IN,p ) ep (I)/|I| log2 |I|

Base p

κp

2
3
4
5
6
7
11

1.0000
0.6309
0.5000
0.5000
0.5000
0.5000
0.5000

9 (512)
6 (729)
5 (1,024)
4 (625)
3 (216)
3 (343)
2 (121)

4,097
4,010
4,779
2,344
605
972
230

0.8891
0.5784
0.4667
0.4038
0.3612
0.3365
0.2747

ep (H8,p ) ep (H8,p )/2048
1,793
1,024
1,024
1,024
1,024
1,024
1,024

0.8755
0.5000
0.5000
0.5000
0.5000
0.5000
0.5000

Asymptotic winner
Interval (= HN,2 )
Interval (1/ log2 3)
Exact tie (1/2)
Hypercube (1/2 exact)
Hypercube (1/2 exact)
Hypercube (1/2 exact)
Hypercube (1/2 exact)

Table 2: Left: exact rational additive energies in characteristic-2 rank-2 subgroups Γq =
⟨t, tq + t⟩ ⊂ Fq (t)× as |S| = q + 1 grows (Certificate C07). Right: exact closed-form pure rank-r
ceiling C2 (r) of Theorem 1.3(b) across r = 0, . . . , 6 (Certificate C06).
q (|S|)

Family

|A|

Exact E+ /|A|2

Dec.

r

Cosets

C2 (r) (exact / digits)

Lmax

2 (3)
4 (5)
8 (9)
16 (17)
2 (3)
8 (9)
16 (17)

Box L = 7
Box L = 7
Box L = 7
Box L = 7
Frob. orb.
Frob. orb.
Frob. orb.

49
49
49
49
16
16
16

10,081/2,401
7,345/2,401
145/49
145/49
55/16
49/16
23/8

4.199
3.059
2.959
2.959
3.438
3.063
2.875

0
1
2
3
4
5
6

0
1
3
7
15
31
63

3 (1 dig.)
3 (1 dig.)
11,513,860,395 (11 dig.)
1.175×1014 (15 dig.)
5.315×1017 (18 dig.)
1.871×1021 (22 dig.)
5.932×1024 (25 dig.)

1.0
1.5
2.0
2.5
3.0
3.5
4.0

Freiman simplex sharpness (d = 0, . . . , 7), and 1,300 pairs (g, b) confirming strict 1-to-1
rigidity at odd g.
 Part (d) (Certificate C08): On E/F2 : F (x, y) := y 2 + xy + x3 + 1 = 0, direct enumeration
finds 3 affine F2 -points (0, 1), (1, 0), (1, 1) (|E(F2 )| = 4) and 7 smooth affine F4 -points
(|E(F4 )| = 8, (Fx , Fy ) ̸= (0, 0) everywhere). At x = 0, y 2 + 1 = (y + 1)2 (mod 2) (Lean
f2 elliptic 2torsion mod2), so div(x) = 2((0, 1) − O). Differentiating F = 0 gives
Fy = x, so the invariant holomorphic differential is ωE = dx/Fy = dx/x = du/u ̸= 0. Thus
2
u=x∈
/ K has v2 (eS (x)) = 1 in Div0S (E) yet v2 (x̄) = 0 inside ΓA,M /T .

6

Lean 4.36.0 Formalization and Verification Scope

The companion file CarryGraphRankExpansion.lean compiles cleanly under pure Init-only
Lean 4.36.0 (lean -DwarningAsError=true, 0 imports, 0 errors, 0 warnings). It contains
36 top-level declarations (15 public #print axioms-audited theorems depending solely on
[propext, Quot.sound] or no axioms, 13 private helper lemmas, and 8 definitions; 0 sorryAx,
0 Classical.choice, 0 ofReduceBool).
Scope boundary. The Lean artifact constructively mechanizes the full arbitrary-length
path and rotated-cycle forest bounds (path adj min add max le sum, cyclic adj min forest
bound), the exact integerized extreme-vertex proofs for p = 3 and all k ≥ 3 at p ≥ 4 (vertex
p3 exact and phase transition, vertex pge4 strict all k), the exact interval and zerodeficit binary-hypercube formulas (interval carry edges exact, hypercube zero deficit
exact), the Frobenius hypercube characteristic-0 crossover inequalities (frobenius hypercube
beats char0 char2, frobenius hypercube beats char0 odd), Freiman’s rank deduction and
all-dimension simplex sharpness (freiman rank bound from lemma, freiman simplex sharp
all d), characteristic-2 strict 1-to-1 rigidity at odd g (char2 odd g strict one to one), the
14


Table 3: Cryptographic SHA-256 audit of all 10 AST-pure exact-Q/Z certificates (MANIFEST.json
SHA-256 edf5e54af710406c...; verify cycle11 exact.py has 0 float literals and 0 ast.Div
nodes).
File

Mathematical scope verified

Bytes

SHA-256 prefix

C01.json
C02.json
C03.json
C04.json
C05.json
C06.json
C07.json
C08.json
C09.json
C10.json

Cyclic forest (2,588 comp.) & integerized vertex checks (k ≤ 24)
Interval IN,p vs. zero-deficit HN,p (p = 2, . . . , 13)
Exhaustive 20,475 subsets (p ∈ {2, 3, 4, 5, 7}) & 190 weighted checks
Frobenius hypercubes T+ (AN,p ) (p = 2, 3, 5) & T5 (AN,2 )
Exact N3 (P1 , {0, 1, ∞}) = 6 (p = 2, 3, 5, 7) & ratio 9 at p = 3
Pure rank-r C2 (r) (r ≤ 6), Freiman simplex, 1,300 1-to-1 checks
High-degree rank-2 Γq = ⟨t, tq + t⟩ (|S| ∈ {3, 5, 9, 17})
Ordinary elliptic E/F2 : y 2 + xy = x3 + 1 (du/u = dx/x = ωE )
Char-0 6|A| vs. char-p T+ (AN,p ) crossover (N = 4, 10)
AST zero-float / zero-ast.Div purity audit (ast pure = true)

1,709
2,679
1,777
1,923
395
2,921
2,764
595
3,039
230

5ef57f3539c08136
89bbb3c2c17aaf19
48f4f3b043ae2906
ee03806d75576830
9e599a1e0764ba01
8ee3f6eeb11e2053
396475e5a332b2a8
4bb94e157d1d2581
620104c852847221
0e06a7e7a2d0509e

ordinary elliptic 2-torsion mod-2 identity (f2 elliptic 2torsion mod2), list-induction Cauchy–
Schwarz (cauchy schwarz list bound), the Case-1 coset energy bound (coset case1 energy
bound), and the rank-≤ 1 exact constant (char2 rank le1 exact constant). The continuous
real-valued Shannon-entropy induction, ambient curve algebraic geometry, convex-hull facet
slice in Freiman’s Lemma, and external invocation of Koymans–Pagano [13, Theorem 2] are
proved and cited in Sections 2–4. All 10 zero-float certificates (MANIFEST.json SHA-256
edf5e54af710406c...) and 57 adversarial pytest checks pass deterministically (Table 3).

7

Open Problems
1. Pure rank-r quadratic expansion in odd characteristic p ≥ 3. Theorem 1.3
proves genus- and support-independent expansion E+ (A) ≤ (m(A) − 1 + C2 (r))|A|2 in
2
characteristic 2 because [K : K ] = 2 forces M4 = 0. Does an analogous rank-only bound
E+ (A) ≤ (m(A) − 1 + Cp (r))|A|2 hold for odd primes p ≥ 3? Settling this reduces directly
p
to bounding primitive K -rank-3 solutions to 1 + y2 + y3 + y4 = 0 purely in terms of the
rank r of Γ.
2. Higher-order k-fold sumsets |kA| and Ek (A) for k ≥ 3. While Theorem 1.2 settles
the sharp Θ(|A| log |A|) transition for 3-term triples and Ω(|A|2 log |A|) for 5-term equations, does cubic sumset expansion |3A| ≥ c(g, |S|)|A|3 (and E3 (A) ≤ C(g, |S|)|A|3 ) hold
unconditionally for m(A) = 1 in positive characteristic, or can Frobenius-coupled 6-term
relations force E3 (A) ≫ |A|3 logc |A|?
3. Exact finite-M extremals of Cay(Z, {±pj : j ≥ 0}). Theorem 1.1 determines the exact
leading constant κp for all p ≥ 2 and proves exact zero-deficit optimality of HN,p for
M = 2N and p ≥ 4. Characterizing the exact maximizing subset of size M for every integer
M ≥ 1 and p ∈ {2, 3} (analogous to Lev’s generalized Takagi profiles [14] on carry-free
cubes) remains open.

References
[1] J. Bourgain, N. Katz, and T. Tao, A sum-product estimate in finite fields, and applications,
Geom. Funct. Anal. 14 (2004), 27–57.
[2] W. D. Brownawell and D. W. Masser, Vanishing sums in function fields, Math. Proc.
Cambridge Philos. Soc. 100 (1986), 427–434.

15


[3] M.-C. Chang, A polynomial bound in Freiman’s theorem, Duke Math. J. 113 (2002), 399–419.
[4] M.-C. Chang, Factorization in generalized arithmetic progressions and applications to the
Erdős–Szemerédi sum-product problems, Geom. Funct. Anal. 13 (2003), 720–736.
[5] M.-C. Chang, Sum and product of different sets, Contrib. Discrete Math. 1 (2006), 47–56.
[6] H. Derksen and D. Masser, Linear equations over multiplicative groups, recurrences, and
mixing I, Proc. Lond. Math. Soc. (3) 104 (2012), 1045–1083.
[7] L. Eriksson, All-|S| positive-characteristic quadratic S-unit sumset expansion via logarithmicderivative S-unit coefficients and moduli-space stratification, AIRR.SCIENCE preprint
ARR-2026-5CEE5JW3P68KZV7B (2026).
[8] L. Eriksson, Unconditional all-characteristic positive-characteristic quadratic S-unit sumset
expansion via logarithmic-derivative external-support closure and exact characteristic-2
supersingular bifurcation, AIRR.SCIENCE preprint ARR-2026-00Q9GGBT8Z93ZS1Y (2026).
[9] L. Eriksson, Unconditional all-characteristic, all-genus quadratic S-unit sumset expansion on
smooth projective curves, sharp universal 2-to-1 p-adic valuation rigidity, and sub-exponential
lower bounds, AIRR.SCIENCE preprint ARR-2026-5PAS1GYBMP8SZ9Y7 (2026).
[10] J.-H. Evertse, H. P. Schlickewei, and W. M. Schmidt, Linear equations in variables which
lie in a multiplicative group, Ann. of Math. (2) 155 (2002), 807–836.
[11] G. A. Freiman, Foundations of a Structural Theory of Set Addition, Transl. Math. Monogr.
37, Amer. Math. Soc., Providence, RI, 1973 (Russian original 1966).
[12] L. H. Harper, Optimal assignments of numbers to vertices, J. Soc. Indust. Appl. Math. 12
(1964), 131–135.
[13] P. Koymans and C. Pagano, On the equation x1 + x2 = 1 in finitely generated multiplicative
groups in positive characteristic, Q. J. Math. 68 (2017), 923–934.
[14] V. F. Lev, Edge-isoperimetric problem for Cayley graphs and generalized Takagi function,
SIAM J. Discrete Math. 29 (2015), 2299–2315.
[15] R. C. Mason, Diophantine Equations over Function Fields, London Math. Soc. Lecture
Note Ser. 96, Cambridge Univ. Press, 1984.
[16] M. Rudnev, On the number of incidences between points and planes in three dimensions,
Combinatorica 38 (2018), 219–254.
[17] I. D. Shkredov, Some new results on higher energies, Trans. Moscow Math. Soc. 74 (2013),
31–63.
[18] S. A. Stepanov, The number of points of a hyperelliptic curve over a finite prime field, Izv.
Akad. Nauk SSSR Ser. Mat. 33 (1969), 1171–1181.
[19] T. Tao and V. H. Vu, Additive Combinatorics, Cambridge Stud. Adv. Math. 105, Cambridge
Univ. Press, 2006.
[20] J. F. Voloch, The equation ax + by = 1 in characteristic p, J. Number Theory 73 (1998),
195–200.

16
