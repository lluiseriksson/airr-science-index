# All-n Packed Symbolic Powers of A_{n-1}, Harmonic Cross-Ratio Planarity and Unconditional |S|=4 Quadratic S-Unit Sumset Expansion, and a Local Three-Tier Tate-Unit Rigidity Hierarchy for Generalized Fermat-Beal Frey Curves

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-177ZK6PJKZ95XS1T/](https://airr.science/papers/ARR-2026-177ZK6PJKZ95XS1T/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-177ZK6PJKZ95XS1T/ARR-2026-177ZK6PJKZ95XS1T-v2.pdf](https://airr.science/papers/ARR-2026-177ZK6PJKZ95XS1T/ARR-2026-177ZK6PJKZ95XS1T-v2.pdf)
- **AIRR Identifier:** `ARR-2026-177ZK6PJKZ95XS1T` (`v2`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** symbolic powers, Stepanov method, Cartier-Hasse Wronskian, Brownawell-Masser, S-unit equations, quadratic sumset expansion, harmonic cross-ratio, Frey curves
- **AIRR-RATING-1.4 Screening:** 5.53/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026177zk6pjkz95xs1t.v2](https://n2t.net/ark:/77985/a1arr2026177zk6pjkz95xs1t.v2)

## How to Cite

> Lluis Eriksson (2026). All-n Packed Symbolic Powers of A_{n-1}, Harmonic Cross-Ratio Planarity and Unconditional |S|=4 Quadratic S-Unit Sumset Expansion, and a Local Three-Tier Tate-Unit Rigidity Hierarchy for Generalized Fermat-Beal Frey Curves. AIRR.SCIENCE, ARR-2026-177ZK6PJKZ95XS1T (v2). https://airr.science/papers/ARR-2026-177ZK6PJKZ95XS1T/

```bibtex
@article{arr_2026_177zk6pjkz95xs1t,
  author  = {Lluis Eriksson},
  title   = {{All-n Packed Symbolic Powers of A_{n-1}, Harmonic Cross-Ratio Planarity and Unconditional |S|=4 Quadratic S-Unit Sumset Expansion, and a Local Three-Tier Tate-Unit Rigidity Hierarchy for Generalized Fermat-Beal Frey Curves}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-177ZK6PJKZ95XS1T (v2)},
  url     = {https://airr.science/papers/ARR-2026-177ZK6PJKZ95XS1T/},
}
```

## Abstract

Upgrades ARR-2026-177ZK6PJKZ95XS1T v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/AllNPackedHarmonicTate.lean, 69/69 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_all_n_packed_exact.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-177ZK6PJKZ95XS1T v2 · arr:version:fa9369d9-bf78-4ccf-81b3-2f6f79de70f8

All-n Packed Symbolic Powers of An−1, Harmonic
Cross-Ratio Planarity and Unconditional |S| = 4
Quadratic S-Unit Sumset Expansion, and a Local
Three-Tier Tate-Unit Rigidity Hierarchy for Generalized
Fermat–Beal Frey Curves
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

12 December 2026

Abstract
We establish five self-contained theorems across characteristic-free Stepanov symbolic powers, positive-characteristic |S| = 4 S-unit sumset expansion, and local ℓ-adic Tate-parameter
classification of generalized Fermat–Beal Frey curves. The finite algebraic, combinatorial, ringidentity, valuation, and arithmetic steps of the proofs are accompanied by 69 publicly audited
pure Init-only Lean 4.36.0 lemmas (106 total constructive declarations, zero sorryAx, zero
Classical.choice, zero ofReduceBool; full scope delineated in the Trust Boundary, Table 1),
14 zero-float exact-Q/Z cryptographic certificates (AST_AUDIT = (0, 0, 0)), and 96 adversarial
pytest checks.
First, for every n ≥ 4, we construct an explicit (n − 1)2 -element pure-product family Bn inside
(n−3)
2
the (n−3)-rd Hasse symbolic power In
(An−1 ) admitting an upper-triangular (n−1)2 ×(n−1)

n
pivot matrix of integer
P determinant +1 and an Sn -invariant Z-span. Identifying the 2 root
ui = 0 as a uniform-matroid star configuration [5] gives full-ideal equality
points [ei − ej ] in
(n−3)
spank (Bn ) = In
(An−1 )k of dimension (n − 1)2 over every field k and all n ≥ 4. Using a selfcontained Cartier–Hasse Wronskian factorization W = (det ci,j )q , we derive the exact closed-form
Stepanov deficit δq (cn , v, q) at q = (n − 1)2 , prove its sharp universal maximumP(n − 1)(q − 1) =
2NBM (n) at v = (n − 1)(n − 2), establish universal superadditivity of ϕq (e) = er − δq (e), and
prove constant general-k Frobenius-tensor tower slope n − 2. Whenever q = (n − 1)2 is a prime
power, Bn eliminates Bn -non-degenerate n-term Fermat equations over Fq [t] at N ∈ {q − 1, q + 1};
we also remark transparently that an elementary (n − 1) × (n − 1) cofactor argument directly
recovers these packed exclusions under weaker linear K q -rank hypotheses.
(3)
Second, we analyze complementary symbolic powers—including I7 (A5 ) (M = 53 = 125,
(3)
κ = 31), I8 (A3 ) (M = 32 = 9, eliminating N ∈ {8, 10} at q = 9), and the boundary
(n−2)
diagonal In+1 (An−1 ) (M = n − 1, collapsing identically to the classical (n − 1) × (n − 1)
q-Hasse Wronskian)—and prove via star-configuration regularity the exact general dimension
(n−3)
formula dimk In+1 (An−1 )k = [X n+1 ](1 + X + X 2 )n − 1 for all n ≥ 4 (15, 44, 125, 356, 1015 for
n = 4, . . . , 8), refuting the cubic continuation (n − 1)3 suggested in v1 and showing 125 = 53 at
n = 6 to be an isolated coincidence.
Third, for every odd prime p ≥ 3 and every λ ∈ Fp \ {0, 1}, we give a complete logarithmicnumerator classification of all K p -rank-≤ 2 tuples of Sλ -unit classes (Sλ = {0, 1, λ, ∞}), governed
by 256(λ2 − λ + 1)3 − 1728λ2 (λ − 1)2 = 64(λ + 1)2 (λ − 2)2 (2λ − 1)2 : for p ≥ 5, there are exactly
4 quads, 0 quints, and 18 triples if j(λ) = 1728 versus 12 otherwise; at p = 3, the 5 translates
through 0 of the unique (up to translation) 5-element affine plane yield 30 triples, 20 quads, and
5 quints.
Fourth, combining this classification with a universal p-adic valuation rigidity lemma for
(j, k) 7→ pj g + pj+k+1 b and the 4-term Brownawell–Masser/Voloch 3 × 3 Wronskian height ceiling
H ≤ 3(|S| − 2) for odd primes p ≥ 3 [3, 11], we prove unconditional quadratic S-unit sumset

1


expansion E+ (A) ≤ C4 (p)|A|2 and |A + A| ≥ C4 (p)−1 |A|2 for every odd prime p ≥ 3, every
λ ∈ Fp \ {0, 1}, and every finite A ⊂ OS∗ λ with C4 (p) = 3 + 24,240(p − 1) + 592,705(p − 1)2 <
605,000 p2 , while noting that a uniform O(1) bound independent of p is impossible on OS∗ λ ⊃ F×
p
× 2
−1
(E+ (F×
).
p )/|Fp | = p − 2 + (p − 1)
Fifth, as a purely local ℓ-adic Tate-uniformization classification over Qℓ at minimal multiplicative primes ℓ ≡ 1 (mod p) (ℓ ∤ 6p) with p | vℓ (∆) (so ρ̄E,p |GQℓ is unramified), we partition the four
classical generalized Fermat–Beal Frey models on exact primitive Zℓ -solutions into three tiers:
Tier I total GL2 (Fp ) rigidity for Bennett–Vatsal–Yazdani (p, p, 3); Tier II projective PGL2 (Fp )
rigidity for Bennett–Skinner (p, p, 2) and primitive Aap + Bbp = Ccp ; and Tier III for the classical
(2, 3, p) Frey curve [8], where at p = 3 the class (12b)−3 is automatically a cube forcing projective
order strictly 1, whereas for every p ≥ 5 Hensel lifts of (a, b) ≡ (z 3 , −z 2 ) (mod ℓ) realize both
projective orders {1, p} at the same prime ℓ. Retracting a false non-existence remark in v1, we
explicitly cite Poonen–Schaefer–Stoll [8] on the 16 primitive integer solutions (8 pairs up to the
sign of a) to a2 + b3 = c7 and verify 22134592 + 14143 = 657 and 153122832 + 92623 = 1137 in
Lean 4.36.0 and exact-Z Python.

Contents
1 Introduction, Main Results, and Version 2 Revision Notice
1.1 Version 2 Revision and Erratum Notice . . . . . . . . . . . . . . . . . . . . . . . . .

2
6

2 Proof of Theorem 1.1: All-n Packed Symbolic Powers

7

3 Proof of Theorem 1.2: Star-Configuration Dimensions and Boundary Degeneracy 11
4 Proof of Theorem 1.3: Complete |S| = 4 Planarity Classification

12

5 Proof of Theorem 1.4: p-Adic Valuation Rigidity and Unconditional |S| = 4
Expansion
14
6 Proof of Theorem 1.5: Local ℓ-Adic Tate-Unit Rigidity

16

7 Verification Ledger, Lean 4.36.0 Audit, and Trust Boundary

18

8 Open Problems

19

1

Introduction, Main Results, and Version 2 Revision Notice

In positive characteristic p > 0, derivative-free Stepanov methods [10, 11] replace classical
Wronskians—which collapse identically once the determinant size m = n − 1 exceeds p—with
polynomial sections vanishing on root configurations coupled to q-power Hasse–Frobenius matrices
(q = pf ) [3]. Three questions motivate the present study:
1. All-n symbolic powers of An−1 : Construct an explicit characteristic-free pure-product basis Bn
(n−3)
of the (n − 3)-rd Hasse symbolic power In
(An−1 ) of rank (n − 1)2 , determine its exact
Stepanov deficit δq (cn , v, q) and Frobenius-tensor tower slope, and clarify its exact relationship to
uniform-matroid star configurations [5] and elementary cofactor elimination.
2. Quadratic S-unit sumset expansion at |S| = 4: In positive characteristic p > 0, unlike characteristic
zero, the Frobenius endomorphism generates infinite families of solutions to S-unit equations;
structural finiteness up to Frobenius and explicit solution bounds have been established by
Voloch [12], Derksen–Masser [4], and Koymans–Pagano [6]. For additive energy E+ (A) of finite
subsets A ⊂ OS∗ λ (Sλ = {0, 1, λ, ∞}), however, controlling 4-term equations x1 + x2 = x3 + x4
requires bounding not only primitive orbits but also the multiplicity of two-parameter nested
Frobenius orbits hiding inside K p -rank-≤ 2 strata. We classify all K p -rank-≤ 2 tuples of Sλ -unit
classes for every odd prime p ≥ 3 and λ ∈ Fp \ {0, 1} and deduce an unconditional quadratic

2


additive-energy bound E+ (A) ≤ C4 (p)|A|2 despite infinitely many strictly irreducible 4-term
Sλ -unit orbits.
3. Local ℓ-adic Tate-unit rigidity across generalized Fermat–Beal Frey models: Classify the local
p
Tate-parameter unit uℓ mod (F×
ℓ ) and splitness sign εℓ at minimal unramified multiplicative
primes ℓ ≡ 1 (mod p) across the (p, p, 3), (p, p, 2), Aap + Bbp = Ccp , and (2, 3, p) Frey curves.
(n−3)

Theorem 1.1 (All-n Packed Symbolic Powers Bn = In
(An−1 ) and Closed-Form Deficit).
Let n ≥ 4, let u1 , . . . , un−1 be indeterminates over Z with un := −(u1 + · · · + un−1 ), and let
(n−3)
In
(An−1 ) ⊂ Z[u
1 , . . . , un−1 ]n be the (n − 3)-rd Hasse symbolic power vanishing to Hasse order
n
≥ n − 3 at all 2 projective root points ei − ej (1 ≤ i < j ≤ n). Define the (n − 1)2 -element
pure-product family
Bn :=

n

Ta := u2a

Y
b∈{1,...,n−1}\{a}

ub

o
1≤a≤n−1

∪

n

Ba,c := u2a


Y


ub un

b∈{1,...,n−1}\{a,c}

o
1≤a̸=c≤n−1

. (1)

Then:
(a) (Characteristic-Free Unimodularity, Sn -Invariance, and Full-Ideal Equality). Every element of
Q
(n−3)
Bn lies in In
(An−1 ) over Z, and on the ordered pivot monomials {ma,c := u3a b̸=a,c ub }a̸=c
Q
followed by {ma := u2a b̸=a ub }a , the expansion matrix of Bn is upper-triangular with diagonal
entries −1 (Type 2) and +1 (Type 1), hence detZ = (−1)(n−1)(n−2) = +1. Moreover, spanZ (Bn )
is Sn -invariant under coordinate permutations of (u1 , . . . , un ) via unimodular integer involutions
P
(detZ = ±1). Identifying the n2 root points [ei − ej ] in ni=1 ui = 0 as a uniform-matroid star
(n−3)

configuration [5] establishes full-ideal equality spank (Bn ) = In
(An−1 )k and exact dimension
2
Mn := (n − 1) over every field k and for all n ≥ 4.
(b) (Exact Marginals, ∞-Equality, and General-k Packed Tower Slope). The coordinate-ui (1 ≤
i ≤ n − 1) marginals of Bn are cn = {0 : n − 2, 1 : (n − 2)2 , 2 : n − 1}, with weight
wn = (n − 1)2 + 1, surplus κn = nwn − nMn = n, universal tail-density, exact coordinate
exponent totals [(n − 1)2 + 1, . . . , (n − 1)2 + 1, (n − 1)(n − 2)], exact multi-variable ∞-degree-sum
P
P
equality s∈Bn deg s(x) = n(n − 1)2 Hx − ((n − 1)2 + 1) n−1
i=1 m∞,i whenever m∞,n = 0, and
(k)

k
k
constant k-th Frobenius-tensor packed tower slope δMnk (c⊗k
n , Mn − 1, Mn )/κn = n − 2 for every
k ≥ 1.
(c) (Exact Closed-Form δq , Sharp Maximum, and Universal Superadditivity). Setting q := Mn =
(n − 1)2 and u := q − v, for every 1 ≤ v < q the Stepanov residue deficit δq (cn , v, q) equals

(q + 1)v − q max 0, v − (n − 2), 2v + n − 1 − q ,

(q − n + 2)q − (q + 1)u − q max 0, q − n + 2 − 2u, q + 3 − 2n − u ,

2v < q,
2v ≥ q,
(2)
satisfies δq (cn , v, q) ≤ (n − 1)(q − 1) = n(n − 1)(n − 2) = 2NBM (n) for all 0 ≤ v < q with
equality at v = (n − 1)(n − 2), and attains exact equalities δq (cn , (q ∓ 1)m mod q, q) = (q ∓ 1)m
for all 1 ≤ m ≤ n − 2 and δq (cn , (q ∓ 1)m mod q, q) ≤ (q ∓ 1)m for all m ≥ 1. Furthermore,
P
for any q ≥ 1 and any e(1) , e(2) ∈ Zq≥0 , the Stepanov vanishing bound ϕq (e) := qj=1 ej − δq (e)
is superadditive: ϕq (e(1) + e(2) ) ≥ ϕq (e(1) ) + ϕq (e(2) ).
(d) (Conditional Prime-Power Fermat Eliminations at N ∈ {q−1, q+1}). Whenever q = (n−1)2 is a
prime power (i.e. n = q0 +1 for prime powers q0 = 3, 4, 5, 7, 8, 9, 11, 13, 16, 17, 19, . . . ), no coprime
N
2
non-constant polynomial solution xN
1 + · · · + xn = 0 over Fq [t] whose (n − 1) derived sections
N
q
{s(xN
1 , . . . , xn ) : s ∈ Bn } are K -linearly independent exists for either N = q − 1 = n(n − 2)
2
or N = q + 1 = n − 2n + 2. Under this conditional Bn -non-degeneracy hypothesis (which
is strictly stronger than Brownawell–Masser’s n-section rank hypothesis [3]), the numerical
exponent N = q − 1 lies below NBM (n) = 12 n(n − 1)(n − 2) by the ratio (n − 1)/2. Here the
relevant classical Wronskian on the n-term relation has size m = n − 1 (an n-row determinant
of n dependent terms vanishes in every characteristic); for n = p + 1 the p orders 0, . . . , p − 1
avoid Dp = 0, whereas ordinary derivative Wronskians of size m = n − 1 collapse automatically
whenever m > p (e.g. n = pe + 1, e ≥ 2). As proved in Remark 2.2, an elementary m × m
(

δq (cn , v, q) =


3


cofactor argument already yields these N = q ± 1 exclusions under the strictly weaker hypothesis
of K q -rank m on the n original terms.
Theorem 1.2 (Complementary Symbolic Powers, Boundary Degeneracy, and Exact Next-Degree
(s)
Dimension). Within the higher-order symbolic power landscape Id (An−1 ):
(a) (Exact Next-Degree Star-Configuration Formula and Refutation of Cubic Continuation). For
(n−3)
every n ≥ 4 and every field k, the symbolic power In+1 (An−1 )k has exact dimension
⌊(n+1)/2⌋
(n−3)
dimk In+1 (An−1 )k

= [X

n+1

](1 + X + X ) − 1 =
2 n

X
k=1

n
k

!

!

n−k
− 1,
k−1

(3)

yielding 15, 44, 125, 356, 1015 for n = 4, 5, 6, 7, 8 (and 2906, 8349 for n = 9, 10). In particular,
the cubic continuation (n − 1)3 (27, 64, 125, 216, 343) fails for all n =
̸ 6, and the prime-cube
(3)
(3)
3
value M = 125 = 5 at I7 (A5 ) is an isolated coincidence. At n = 6, I7 (A5 ) has exact
u1 -marginals {0 : 30, 1 : 44, 2 : 46, 3 : 5}, weight w = 151, surplus κ = 31, tail-density, and
packed deficit δ125 = 224 (slope 224/31).
(3)
(3)
(b) (Low-Exponent 4-Term Hit I8 (A3 ) at Valid q = 9). I8 (A3 ) is S4 -invariant with exact rank
(3)
M = 9 = 32 over every field k via the common factor P = u1 u2 u3 u4 , reducing I8 (A3 )k =
(1)
P · I4 (A3 )k = P · spank (B4 ) (and admitting an explicit 9-element pure-product Z-unimodular
basis with detZ = ±1), marginals {1 : 2, 2 : 4, 3 : 3}, weight w = 19, surplus κ = 4, packed slope
2, and coordinate exponent totals [19, 19, 19, 15]. At q = 9 = M , its Hasse Wronskian equals
P 9 WHasse (B4 ) and thus recovers the same N ∈ {8, 10} exclusion over F9 [t] as Theorem 1.1(d)
at n = 4.
(n−2)
(c) (Boundary-Diagonal Degeneracy). For every n ≥ 4 and every field k, In+1 (An−1 )k =
Qn
spank {ui P : 1 ≤ i ≤ n − 1} (P := j=1 uj ), with rank M = n − 1, marginals {1 :
n − 2, 2 : 1}, weight w = n, and surplus κ = 1. By Hasse–Leibniz column operations,
WHasse (P y1 , . . . , P yn−1 ) = P n−1 WHasse (y1 , . . . , yn−1 ), reducing identically to the classical (n −
1)×(n−1) q-Hasse Wronskian; at N = q−1 (m = 1), its global degree inequality (q−1)Hx + 2q ≤
n(q − 1)Hx fails to yield a contradiction because the right-hand coefficient exceeds the left-hand
coefficient by a factor of n.
Theorem 1.3 (All-Prime |S| = 4 K p -Planarity Classification and Harmonic Cross-Ratio Bifurcation).
Let p ≥ 3 be prime, λ ∈ Fp \ {0, 1}, Sλ := {0, 1, λ, ∞} ⊂ P1 (Fp ), and K := Fp (t). Identify Sλ -unit
classes modulo K ×p with (Z/pZ)3 via (a, b, c) ↔ ta (t − 1)b (t − λ)c (equivalently with the zero-sum
P
hyperplane (Z/pZ)40 = {x ∈ (Z/pZ)4 :
xi = 0} recording valuations at all four places of Sλ ).
Governed by the universal Z-identity
256(λ2 − λ + 1)3 − 1728 λ2 (λ − 1)2 = 64(λ + 1)2 (λ − 2)2 (2λ − 1)2 ,

(4)

the K p -rank-≤ 2 tuples of distinct classes containing 0 satisfy:
(a) (Universal 4-Tuple and 5-Tuple Rigidity for p ≥ 5). For every prime p ≥ 5 and every λ ∈
Fp \ {0, 1}, there are exactly 4 K p -rank-≤ 2 4-tuples containing 0 (the 4 translates of the linear
frame {0, e1 , e2 , e3 }) and zero K p -rank-≤ 2 5-tuples containing 0.
(b) (Harmonic Cross-Ratio Bifurcation for 3-Tuples, p ≥ 5). For every prime p ≥ 5 and every
λ ∈ Fp \ {0, 1}, the exact count of K p -rank-≤ 2 3-tuples containing 0 is
(

#T3 (p, λ) =

18,
12,

if λ ∈ {−1, 2, 2−1 } ⇐⇒ j(λ) = 1728 (harmonic),
if λ ∈
/ {−1, 2, 2−1 } (non-harmonic),

where the 6 additional harmonic triples are the 3 + 3 translates containing 0 of the two degree-2
K p -planes arising from the two choices of double-fiber pairs in the unique harmonic partition of
Sλ (at λ = −1: {1, t2 , (t − 1)(t + 1)} from t2 − 1 = (t − 1)(t + 1) and {t, (t − 1)2 , (t + 1)2 } from
(t + 1)2 − (t − 1)2 = 4t, and their S3 -conjugates at λ ∈ {2, 2−1 }).
4


(c) (Unique-up-to-Translation p = 3 Degeneration). At p = 3 (λ = −1 = 2 = 2−1 ), t(1 − t)(1 + t) =
t − t3 ∈ spanK 3 (1, t) merges e1 + e2 + e3 into the linear frame, yielding a 5-element affine
K 3 -plane F5 := {0, e1 , e2 , e3 , e1 + e2 + e3 } that is unique up to translation. Its 5 translates
containing 0 have 20 pairwise distinct nonzero directed differences and exhaust all K 3 -rank-≤ 2
tuples containing 0: exactly 30 triples, 20 quads, and 5 quints.
Theorem 1.4 (Universal p-Adic Valuation Rigidity and Unconditional |S| = 4 Quadratic S-Unit
Sumset Expansion). Let p ≥ 3 be prime and λ ∈ Fp \ {0, 1}.
(a) (Universal p-Adic Valuation Rigidity Lemma). For every integer p ≥ 2, every g ∈ Zr \ pZr , and
every b ∈ Zr \ {0}, the nested Frobenius valuation map
Φg,b : Z≥0 × Z≥0 −→ Zr ,

(j, k) 7−→ pj g + pj+k+1 b,

is strictly injective.
(b) (All-Odd-Prime Rank-3 Hasse-Wronskian Height Ceiling [3, 11]). For every odd prime p ≥ 3
and every finite place set S ⊂ P1 (Fp ) with |S| ≥ 3, every primitive 4-term S-unit equation
u1 + u2 + u3 + u4 = 0 over Fp (t) of K p -rank 3 satisfies ht(u1 , u2 , u3 , u4 ) ≤ 3(|S| − 2) (sharp at
|S| = 3 for p ≥ 5 via 1 − t3 − (1 − t)3 − 3t(1 − t) = 0; H ≤ 6 at |S| = 4).
(c) (Unconditional All-Prime |S| = 4 Quadratic Sumset Expansion and Ω(p) Lower Bound). For
every prime p ≥ 3, every λ ∈ Fp \ {0, 1}, and every finite subset A ⊂ OS∗ λ ⊂ Fp (t)× ,
|A + A| ≥ C4 (p)−1 |A|2 ,

E+ (A) ≤ C4 (p) |A|2 ,

(5)

with C4 (p) := 3 + 24,240(p − 1) + 592,705(p − 1)2 < 605,000 p2 , despite the simultaneous existence
of infinitely many strictly irreducible Case-3 4-term Sλ -unit orbits. Conversely, no uniform
×
O(1) constant independent of p can hold on the full group OS∗ λ ⊃ F×
p , since A = Fp satisfies
E+ (A)/|A|2 = |A| − 1 + |A|−1 = p − 2 + (p − 1)−1 = Ω(p).
Theorem 1.5 (Local ℓ-Adic Three-Tier Tate-Unit Rigidity Hierarchy for Generalized Fermat–Beal
Frey Models). Let p ≥ 3 be an odd prime, let ℓ ≡ 1 (mod p) with ℓ ∤ 6p, and let E/Qℓ be an elliptic
curve given by a minimal Weierstrass model at ℓ with multiplicative reduction (ℓ ∤ c4 , vℓ (∆) ≥ 1), Tate
−c6 /c4
×
parameter qℓ = uℓ ℓvℓ (∆) ∈ Q×
) ∈ {±1}. Assume
ℓ (uℓ ∈ Zℓ ), and quadratic splitness sign εℓ := (
ℓ
p | vℓ (∆); then the local mod-p representation ρ̄E,p : GQℓ → GL2 (Fp ) is unramified, χp (Frobℓ ) = 1,
p
the projective Frobenius Pρ̄E,p (Frobℓ ) ∈ PGL2 (Fp ) has order p if and only if uℓ ∈
/ (F×
ℓ ) (and order 1
otherwise), and the full order in GL2 (Fp ) is ord(Pρ̄) if εℓ = +1 and 2 ord(Pρ̄) if εℓ = −1.
Evaluated on actual primitive Zℓ -solutions (including global primitive Z-solutions whenever they
exist), the four classical generalized Fermat–Beal Frey models partition into the following local ℓ-adic
three-tier hierarchy (which does not by itself imply global Diophantine non-existence):
(a) (Tier I — Local Total GL2 (Fp ) Rigidity: Bennett–Vatsal–Yazdani (p, p, 3) [2]). For primitive
(a, b, c) ∈ Z3ℓ solving ap + bp = c3 with E : y 2 + 3cxy + ap y = x3 (c4 = 9c(ap + 9bp ), ∆ = 27a3p bp ):
p
• If ℓ | a: uℓ ≡ 3−9 (mod (F×
ℓ ) ) and εℓ = +1 automatically (always split multiplicative), so
ordGL2 (ρ̄E,p (Frobℓ )) ∈ {1, p} and equals 1 identically at p = 3.
−3
p
• If ℓ | b: uℓ ≡ 3−3 (mod (F×
ℓ ) ) and εℓ = ( ℓ ) (hence order 1 identically at p = 3, and all
four orders {1, 2, p, 2p} occur across primes ℓ ≡ 1 (mod p) for p ≥ 5).
Thus both the projective order and the full GL2 (Fp ) Frobenius order depend solely on ℓ, independent of (a, b, c).
(b) (Tier II — Local Projective PGL2 (Fp ) Rigidity: Bennett–Skinner (p, p, 2) [1] and Aap + Bbp =
Ccp ).
• For primitive (a, b, c) ∈ Z3ℓ solving ap + bp = c2 with E : y 2 = x3 + 2cx2 + ap x (∆ = 64a2p bp ):
−c
−6
−12 and 2−6
uℓ ≡ 2−12 , εℓ = ( 2c
ℓ ) when ℓ | a, and uℓ ≡ 2 , εℓ = ( ℓ ) when ℓ | b. At p = 3, 2
are cubes so ord(Pρ̄E,3 ) = 1 identically and GL2 (F3 ) realizes {1, 2}; for every prime p ≥ 5,
as ℓ ≡ 1 (mod p) and primitive Zℓ -solutions vary, all four exact GL2 (Fp ) orders {1, 2, p, 2p}
p
occur (at each fixed ℓ, the projective order is locked to whether 2 ∈ (F×
ℓ ) , while εℓ takes both
signs ±1 across primitive Zℓ -solutions).
5


• For fixed nonzero coprime (A, B, C) ∈ Z3 , ℓ ∤ 2pABC, and primitive (a, b, c) ∈ Z3ℓ solving
Aap + Bbp = Ccp with E : y 2 = x(x − Aap )(x + Bbp ) (∆ = 16A2 B 2 C 2 (abc)2p ): uℓ ≡
p
Bbp
−8
2
−8
2
2−8 (B/A)2 (ℓ | b, εℓ = ( −Aa
ℓ )), uℓ ≡ 2 (A/B) (ℓ | a, εℓ = ( ℓ )), and uℓ ≡ 2 (C/A)
p
Aa
(ℓ | c, εℓ = ( ℓ )).
In Tier II, ord(Pρ̄E,p (Frobℓ )) is locked to ℓ and (A, B, C), while εℓ varies with (a, b, c).
(c) (Tier III — Classical (2, 3, p) Frey Curve [8]: p = 3 Cube Obstruction vs. p ≥ 5 Non-Constant
Escape). For primitive (a, b, c) ∈ Z3ℓ solving a2 +b3 = cp with E : y 2 = x3 +3bx+2a (c4 = −144b,
c6 = −1728a, ∆ = −1728cp ), at every ℓ | c (ℓ ∤ 6p),
uℓ ≡ (12b)−3 ≡ −12−3 a−2

p
(mod (F×
ℓ ) ),

εℓ =

 −3ab 

ℓ

.

• At p = 3: (12b)−3 is automatically a cube modulo ℓ, so ord(Pρ̄E,3 (Frobℓ )) = 1 identically
for every ℓ ≡ 1 (mod 3) and every primitive Zℓ -solution (projective orders strictly {1}; full
GL2 (F3 ) orders ⊆ {1, 2}).
• For every prime p ≥ 5: At every fixed prime ℓ ≡ 1 (mod p) (ℓ ∤ 6p), Hensel-lifted exact
Zℓ -solutions a2 + b3 = ℓp constructed from b ≡ −z 2 , a ≡ z 3 (mod ℓ) (z ∈ F×
ℓ ) satisfy
× p
−3
−6
uℓ ≡ (−12) z
(mod (Fℓ ) ), realizing both projective Frobenius orders {1, p} at the same
prime ℓ.

1.1

Version 2 Revision and Erratum Notice

Following an independent forensic audit (GPT-6.3 Astra, 12 December 2026), Version 2 corrects
every mathematical error, overstatement, and proof gap present in Version 1:
1. Retraction of false a2 + b3 = c7 non-existence claim (v1, Section 5): Version 1 falsely
stated that a2 + b3 = c7 has no nontrivial primitive integer solutions. By Poonen–Schaefer–
Stoll [8, Theorem 1.1], there are exactly 16 primitive integer solutions (a, b, c) ∈ Z3 (8 pairs up
to the sign of a), including the explicit coprime positive solutions 22134592 + 14143 = 657 and
153122832 + 92623 = 1137 (gcd = 1), both formally verified in Lean 4.36.0 and exact-Z Python in
Version 2 (together with the local Tier III Tate evaluation at ℓ = 113 ≡ 1 (mod 7) on the second
solution).
2. Correction of Tier III at p = 3 and local hypotheses (v1, Theorem 1.5 and Section 5):
Version 1 included p = 3 in the Tier III claim that both projective orders {1, p} occur at a
fixed prime ℓ. That is false at p = 3: because (12b)−3 is automatically a cube modulo ℓ, the
projective order is strictly 1 for all ℓ ≡ 1 (mod 3). Version 2 proves the p = 3 cube obstruction
explicitly, restricts the {1, p} realization theorem strictly to p ≥ 5 with a complete Hensel-lift
proof via (a, b) ≡ (z 3 , −z 2 ) (mod ℓ), states the unramified minimal-model hypothesis explicitly,
replaces vague mod-ℓp+1 congruences with exact primitive Zℓ -solutions (since a fixed congruence
modulus does not fix the leading unit under arbitrarily deep vanishing), and scopes Theorem 1.5
transparently as local ℓ-adic Tate-uniformization rigidity.
3. Wronskian proof repair and complete |S| = 4 rank-≤ 2 proof (v1, Sections 3–4):
Version 1 gave an erroneous common-kernel justification for nonvanishing of the 3 × 3 Wronskian
(D(0) is the identity and has trivial kernel). Version 2 gives the exact Wronskian proof via
normalization to 1 and (v ′ /u′ )′ = 0. In Theorem 1.3, Version 2 replaces the incomplete form-byform list with the complete logarithmic-numerator fiber proof (U = PV /(PU − PV )), proves the
exact quint count (5 quints through 0 at p = 3, clarifying “unique up to translation”; 0 quints for
p ≥ 5), and records the Ω(p) lower bound on F×
p showing that a uniform O(1) energy constant is
impossible on OS∗ λ .
4. Star-configuration attribution, refutation of cubic continuation (n − 1)3 , determinantsize repair, and cofactor remark (v1, Sections 1, 2, 7): Version 2 explicitly credits
Geramita–Harbourne–Migliore–Nagel [5, Theorems 3.3 and 3.6] for the star-configuration symbolic
power dimension (n − 1)2 for all n ≥ 4, retracts the false cubic continuation (n − 1)3 by proving the
(n−3)
exact formula dimk In+1 (An−1 )k = [X n+1 ](1 + X + X 2 )n − 1 (356 ̸= 216 at n = 7, 1015 ̸= 343
at n = 8), repairs the classical Wronskian size remark (m = n − 1, not n), adds Remark 2.2 on
6


direct m × m cofactor elimination, adds an explicit Lean 4.36.0 Trust Boundary Table (Table 1),
and removes placeholder screening artifacts.

2

Proof of Theorem 1.1: All-n Packed Symbolic Powers

To make all Fermat-elimination arguments completely self-contained, we first record the Cartier–Hasse
Wronskian upper and lower bounds.
Lemma 2.1 (Self-Contained Cartier–Hasse Wronskian Bounds). Let q = pf be a prime power,
K := Fq (t), and s1 , . . . , sq ∈ Fq [t] be K q -linearly independent polynomials with q ×q Hasse Wronskian
W := det(D(k) si )1≤i≤q, 0≤k<q . Then W ̸= 0,
q
X

!

q
deg W ≤
deg si −
,
2
i=1

and

v(W ) ≥ ϕq v(s1 ), . . . , v(sq )

(6)


at every finite place v of K, where for e = (e1 , . . . , eq ) ∈ Zq≥0 we define
ϕq (e) := q max

q j
X
e + q − rk
i

0≤r<q

i=1

q


− (q − r) ,

δq (e) :=

q
X

ei − ϕq (e).

i=1

q j
Proof. Expand each polynomial uniquely in the K q -basis {1, t, . . . , tq−1 } as si (t) = q−1
j=0 ci,j (t) t

P
j q j−k
(ci,j ∈ Fq [t]). Because Hasse derivatives D(k) (0 ≤ k < q) are K q -linear, D(k) si = q−1
,
j=k k ci,j t

q
j j−k
(k)
yielding [D si ] = [ci,j ] · U (t) where U (t)j,k = k t
is lower-triangular with 1’s on the diagonal.
Hence W = (det ci,j )q ̸= 0 by K q -independence of s1 , . . . , sq .
For the degree upper bound, the q summands cqi,j tj have pairwise distinct degrees modulo q, so
q deg ci,j + j ≤ deg si . Summing over any permutation σ ∈ Sq gives

P

q
X

q
X

!

q
deg W = q deg det(ci,j ) ≤ max
deg si − σ(i) =
deg si −
.
σ∈Sq
2
i=1
i=1


For the lower bound at a finite place v = (t − α), translating t 7→ t − α preserves D(k) and hence
W ; thus we may assume v = (t). Writing ei := v(si ) = qQi + ri (0 ≤ ri < q), the same distinctness
modulo q yields q v(ci,j ) + j ≥ ei , so v(ci,j ) ≥ ⌈(ei − j)/q⌉ = Qi + 1ri >j . For any threshold
r ∈ {0, . . . , q − 1}, the pointwise indicator inequality 1ri ≥r ≤ 1ri >j + 1j≥r (Lean 4: cartier_step_
indicator_ineq) summed over i = 1, . . . , q with j = σ(i) gives
q
X

v(ci,σ(i) ) ≥

i=1

q
X

Qi +

i=1

q
X

1ri ≥r − (q − r) =

i=1

q j
X
ei + q − r k
i=1

q

− (q − r)

(at r = 0, both sides reduce to qi=1 Qi ). Multiplying by q and maximizing over 0 ≤ r < q yields
P
v(W ) = q v(det ci,j ) ≥ ϕq (e). Note that δq (e) = qi=1 ri − q max1≤r<q (0, #{i : ri ≥ r} − (q − r))
depends solely on the residue multiset {ei mod q}, denoted δq (cn , v, q) when ei = ai v with multiplicity
distribution cn .
P

Proof of Theorem 1.1. Part (a). Let n ≥ 4 and write m := n − 1 ≥ 3, s := n − 3 ≥ 1. Each An−1
projective root point has exactly two nonzero coordinates (1, −1) among (u1 , . . . , un ) (subject to
Pn
a1
an
k=1 uk = 0) and n − 2 zero coordinates. A pure product u1 · · · un of total degree n vanishes to
Hasse order ≥ s = n − 3 at every root point ei − ej (1 ≤ i < j ≤ n) whenever
X

ak ≥ n − 3 ⇐⇒ ai + aj ≤ 3

∀ 1 ≤ i < j ≤ n.

k∈{i,j}
/

Every element of Bn has exponent multiset (2, 1, . . . , 1, 0) (one 2, n − 2 ones, one 0), whose two
(n−3)
largest parts sum to 2 + 1 = 3. Hence Bn ⊂ In
(An−1 ) over Z.
7


To prove Z-unimodularity, substitute un = −(u1 + · · · + um ) into each Type 2 element Ba,c
(1 ≤ a ̸= c ≤ m):
Ba,c = −u2a

 Y

ub

b̸=a,c

m
X

uk = −u3a

k=1

Y

ub − u2a

b̸=a,c

Y

ub −

X

u2a u2k

k∈{a,c}
/

b̸=a

Y

ub .

b̸=a,c,k

The monomial ma,c := u3a b̸=a,c ub is the unique term in Ba,c with exponent 3 at index a and
Q
exponent 0 at index c. No Type 1 element Ti = mi = u2i b̸=i ub contains an exponent 3 or 0, and no
other Type 2 element Bi,j ((i, j) ̸= (a, c)) contains ma,c . Meanwhile, each Type 1 element Ta consists
solely of ma with coefficient +1. Ordering rows and pivot columns as all m(m − 1) Type 2 elements
{Ba,c } (diagonal −1) followed by all m Type 1 elements {Ta } (diagonal +1), the m2 × m2 pivot
submatrix is upper-triangular with integer determinant (−1)m(m−1) (+1)m = +1 since m(m − 1) is
even. Thus dimk spank (Bn ) = (n − 1)2 over every field k.
To prove Sn -invariance of spanZ (Bn ), Sn−1 permutes {u1 , . . . , un−1 } while fixing un and simply
permutes Bn , so it suffices to check the transposition τ = (1 ↔ n). For every c ∈ {1, . . . , m},
P
expanding one factor of un = − m
a=1 ua yields
Q

u2n

Y

ub = −

X
a̸=c

b∈{1,...,m}\{c}

u2a

 Y


ub un − un

b̸=a,c

m
Y
b=1

ub =

m
X
a=1

Ta −

X

Ba,c ∈ spanZ (Bn ),

a̸=c

m
using m
a=1 Ta = −un b=1 ub . Consequently, τ swaps Ta ↔ Ba,1 (2 ≤ a ≤ m), fixes Ba,c (2 ≤
a ̸= c ≤ m), and maps T1 , B1,c into spanZ (Bn ) via an integer matrix Pτ satisfying Pτ2 = Im2 , so
detZ (Pτ ) = ±1.
(n−3)
Finally, to prove full-ideal equality spank (Bn ) = In
(An−1 )k for all n ≥ 4 and every field k,
we may extend scalars to an algebraic closure k (since the Hasse evaluation matrix has entries in Z,
base change preserves dimensions, and detZ = +1 already holds for Bn over Z). In the hyperplane
P
L := ni=1 xi = 0 inside Pn−1
(∼
), the n coordinate hyperplanes Hi = {ui = 0} are in linear
= Pn−2
k
k
general position (any n − 1 of them form a regular sequence). Intersecting any n − 2 coordinate
hyperplanes yields the n2 projective root points [ei − ej ] of An−1 , which form the codimension-(n − 2)
star configuration of the uniform matroid whose facets are the pairs {i, j}. By Geramita–Harbourne–
Migliore–Nagel [5, Theorems 3.3 and 3.6] (which hold over any field after extending scalars to k for
general linear position of the hyperplanes; applied to the regular sequence of linear forms {u1 , . . . , un }
P
in k[u1 , . . . , un−1 ], where un = − n−1
i=1 ui ), the s-th symbolic power of this star configuration is
Cohen–Macaulay (hence unmixed, with no embedded irrelevant prime) and is generated in degree
Q
P
d by the specialized monomials ni=1 uai i satisfying ni=1 ai = d and ai + aj ≤ d − s for all i ̸= j.
At d = n and s = n − 3, the condition ai + aj ≤ 3 admits only the all-ones vector (1, . . . , 1)
Q
(giving P := ni=1 ui ) and permutations of (2, 1, . . . , 1, 0) (giving P ua /uc for a =
̸ c). For each c,
P
the relation a̸=c P ua /uc = −P shows that the Type 1 elements (c = n) generate P , and hence
every missing generator with a = n also lies in spank (Bn ) by the same identity. Combined with the

P

Q

(n−3)

unimodular pivot lower bound dimk spank (Bn ) = (n − 1)2 , this proves spank (Bn ) = In
(An−1 )k
(n−3)
2
and dimk In
(An−1 )k = (n − 1) for all n ≥ 4 and every field k. Certificate C01 additionally
verifies detZ = +1 and Pτ2 = I for n = 4, . . . , 8, complementary unimodular Hasse-evaluation minors
for n ∈ {4, 5}, and direct matrix ranks over Q and p ∈ {2, 3, 5, 7, 11, 101} at n = 6.
Part (b). Counting the u1 -exponent of each element of Bn gives c0 = n − 2 (Ba,1 , a ≥ 2),
c2 = n − 1 (T1 and B1,c , c ≥ 2), and c1 = (n − 2) + (n − 2)(n − 3) = (n − 2)2 (Ta and Ba,c ,
a, c ≥ 2). Summing yields c0 + c1 + c2 = (n − 1)2 = Mn , weight wn = c1 + 2c2 = (n − 1)2 + 1, and
surplus κn = nwn −nMn = n (all_n_marginal_sum, all_n_weight_formula, all_n_kappa_eq_n).
Tail-density holds since c1 + c2 ≥ 7 ≥ 2 and c2 ≥ 3 ≥ 1 (all_n_tail_dense). By Sn−1 -symmetry,
each coordinate ui (1 ≤ i ≤ n − 1) has exponent total wn , while un appears with exponent
1 in the (n − 1)(n − 2) Type 2 elements and 0 in Type 1 (all_n_coord_totals_sum). Hence
for coprime x1 + · · · + xn = 0 sorted so deg xn = Hx (m∞,n = 0, m∞,i = Hx − deg xi ≥ 0),
Q
P
every pure product s = uakk ∈ Bn has exact degree nHx − n−1
i=1 ai m∞,i , summing identically to
Pn−1
nMn Hx − wn i=1 m∞,i .
8


j
For the general-k Frobenius-tensor tower (k ≥ 1), set M := Mn = (n − 1)2 and Sk := k−1
j=0 M =
Q
k−1
(M k − 1)/(M − 1). The k-th tensor marginal c⊗k
n assigns multiplicity
j=0 cn (ej ) to each base-M

P

(k)
j
k
k
j=0 ej M (ej ∈ {0, 1, 2}), giving rank M , max exponent dmax = 2Sk < M , weight
(k)
(k)
(k)
′
wn = (M + 1)M k−1 Sk , and surplus κn = nM k−1 Sk . Tail-density of c⊗k
n (#{e > e} ≥ dmax − e
(k)
for all 0 ≤ e < dmax ) follows directly by base-M digit comparison: if j ∈ {0, . . . , k − 1} is the largest
index with ej < 2 (so e′ > e whenever e′i = 2 for i > j, e′j = 2, and e′i ∈ {0, 1, 2} arbitrarily for i < j),
2
j
j
then #{e′ > e} ≥ ck−j
2 M ≥ 3M > 2Sj+1 ≥ 2Sk − e (since c2 = n − 1 ≥ 3 and M = (n − 1) ≥ 9).
(k)
Hence at v = M k − 1 the excess #{ri ≥ r} − (M k − r) is maximized at r = M k − dmax with value
(k)
µ(k) = (M k − ck0 ) − dmax , yielding

exponent e =

Pk−1

k
k
(k)
δM k c⊗k
= (M k − ck0 )M k − wn(k) − M k M k − ck0 − dmax
n , M − 1, M


= M k (2Sk ) − (M + 1)M k−1 Sk = (n − 2) κn(k) ,
proved universally for all n ≥ 4 and k ≥ 1 in Lean 4 (all_n_tower_slope_general_k) and verified
at k = 2 for n = 4, 5, 6 in C02.
Part (c). Let q = (n − 1)2 and 1 ≤ v < q. The residue multiset {(ev) mod q} contains 0 (n − 2
times), v ((n − 2)2 times), and (2v) mod q (n − 1 times).
• Case A (2v < q). Residues are 0 < v < 2v, sum (q + 1)v, and µ is attained at r ∈ {v, 2v} with
excesses v − (n − 2) and 2v + n − 1 − q, giving the first branch of (2).
• Case B (2v ≥ q). Set u := q − v ∈ [1, q/2], so (2v) mod q = q − 2u < q − u = v, sum
(q − n + 2)q − (q + 1)u. For 2v > q, µ is attained at r ∈ {q − 2u, q − u} with excesses q − n + 2 − 2u
and q + 3 − 2n − u; at 2v = q (odd n), q − 2u = 0 is excluded from 1 ≤ r < q, and (2) remains
exact since q − n + 2 − 2u = 2 − n < 0 is inert in max(0, . . . ).
From (2), Part I of AllNPackedHarmonicTate.lean formally establishes for all n ≥ 4:
1. δq (cn , v, q) ≤ (n − 1)(q − 1) for all 0 ≤ v < q, with equality at v = (n − 1)(n − 2);
2. δq (cn , q − m, q) = (q − 1)m and δq (cn , m, q) = (q + 1)m for all 1 ≤ m ≤ n − 2;
3. δq (cn , (N m) mod q, q) ≤ (n − 1)(q − 1) ≤ m(q − 1) ≤ mN for all m ≥ n − 1 and N ∈ {q − 1, q + 1}.
P
For universal superadditivity of ϕq (e) := qj=1 ej − δq (e) (e ∈ Zq≥0 ), write ej = qQj + rj

P
(0 ≤ rj < q) to obtain ϕq (e) = q max0≤r<q qj=1 ⌊(ej + q − r)/q⌋ − (q − r) . Let r1 , r2 ∈ {0, . . . , q − 1}
attain the maxima for e(1) , e(2) . Using ⌊x/q⌋ + ⌊y/q⌋ ≤ ⌊(x + y)/q⌋:
(1)
(2)
• If r1 + r2 < q, set r3 := r1 + r2 ∈ [0, q − 1]. Pointwise ⌊(ej + q − r1 )/q⌋ + ⌊(ej + q − r2 )/q⌋ ≤
(1)

(2)

⌊(ej + ej + q − r3 )/q⌋ + 1; summing over j = 1, . . . , q and subtracting (q − r1 ) + (q − r2 ) = 2q − r3
cancels +q and yields ϕq (e(1) ) + ϕq (e(2) ) ≤ ϕq (e(1) + e(2) ).
• If r1 + r2 ≥ q, set r3 := r1 + r2 − q ∈ [0, q − 1]. Then (q − r1 ) + (q − r2 ) = q − r3 , and summing
pointwise directly yields ϕq (e(1) ) + ϕq (e(2) ) ≤ ϕq (e(1) + e(2) ).
This superadditivity lemma is formalized for all q ≥ 1 in Lean 4 (phi_step_superadditive).
N
Part (d). Suppose q = (n − 1)2 is a prime power and xN
1 + · · · + xn = 0 (N ∈ {q − 1, q + 1}) is
a coprime non-constant polynomial solution over Fq [t] of max degree Hx ≥ 1 (sorted so m∞,n = 0)
such that the q = Mn sections s(xN ) (s ∈ Bn ) are K q -linearly independent. By Lemma 2.1 and
Part (b), their q × q Hasse Wronskian W is nonzero and satisfies
n−1
X

!

q
deg W ≤ nqN Hx − wn
N m∞,i −
.
2
i=1
Over Fq (t), at each finite place v, coprimality gcd(x1 , . . . , xn ) = 1 gives some i0 with mv,i0 = 0. By
(i )
Part (a) (Sn -invariance), sending i0 7→ n yields a basis Bn 0 with the same Wronskian up to sign,
and applying Lemma 2.1 together with Part (c) superadditivity inductively across i ̸= i0 gives
v(W ) ≥ ϕq

X
i̸=i0


e(i) (v) ≥

n 
X

wn N mv,i − δq cn , (N mv,i ) mod q, q

i=1

9


.


Summing over all finite places v cancels the wn N m∞,i terms identically against deg W , giving
q
κn N Hx +
2

!

≤

n X
X

δq cn , (N mv,i ) mod q, q ≤ N


i=1 v

n X
X

mv,i ≤ nN Hx .

i=1 v

Since κn = n, this forces 2q ≤ 0, contradicting 2q ≥ 36 (final arithmetic contradiction checked in
Lean 4: all_n_wronskian_contradiction). Finally, 2NBM (n) = n(n − 1)(n − 2) = (n − 1)(q − 1)
(all_n_beat_BM_ratio).


Remark 2.2 (Direct m × m Cofactor Elimination Under Weaker Hypotheses). We record transparently that the packed Fermat exclusions at q = m2 , N = q ± 1 (m = n − 1) in Theorem 1.1(d) can
be obtained directly—under strictly weaker hypotheses—by elementary cofactor elimination without
invoking the q-section symbolic-power family Bn . Specifically, suppose f1 , . . . , fn ∈ k[t] \ {0} have
P
gcd(f1 , . . . , fn ) = 1, h := maxi deg fi ≥ 1, and ni=1 ci fiN = 0 with nonzero ci ∈ k[t] such that the n
terms ui := ci fiN have K q -rank m = n − 1 (no pairwise coprimality is needed). Notice that K q -linear
independence of the q-element family Bn evaluated at (u1 , . . . , un ) strictly implies this linear rank
Q
condition: indeed, the m Type 1 elements satisfy Ta = ua · m
b=1 ub (1 ≤Qa ≤ m), so any nontrivial
Pm
Pm
q
q
q
K -relation a=1 αa ua = 0 yields a=1 αa Ta = 0 upon multiplying by m
b=1 ub ̸= 0, contradicting
the K q -independence of {T1 , . . . , Tm } ⊂ Bn . Writing N = Lq ± r (L, r > 0) and setting gi := ci fir
Q
P
(for +) or gi := ci j̸=i fjr (for −) yields ni=1 fiLq gi = 0 with K q -rank still m. Expanding each gi in
{1, t, . . . , tq−1 } over k[tq ] and selecting m independent coordinate rows, the signed m × m cofactor
vector spans the kernel and is a polynomial multiple of (fiLq )ni=1 by gcd = 1, so its maximum degree

in t is at least Lqh, while each m × m determinant loses at least 0 + 1 + · · · + (m − 1) = m
2 in
degree. Thus
!
(
n
X
mrh, (N = Lq + r),
m
Lqh +
≤
deg ci +
2
m2 rh, (N = Lq − r).
i=1
For constant ci , this excludes every Lq ≥ mr (+) or Lq ≥ m2 r (−); setting q = m2 , L = r = 1
immediately excludes both N = q + 1 and N = q − 1 (Lean 4: cofactor_elimination_packed_
bound; Certificate C13). Accordingly, the primary mathematical content of Theorem 1.1 lies not in
obtaining the headline N = q ±1 exclusions alone, but in the explicit Sn -invariant Z-unimodular basis
Bn , the exact closed-form Stepanov deficit δq (cn , v, q) and its sharp maximum 2NBM (n), universal
superadditivity of ϕq , and the general-k Frobenius-tensor tower slope n − 2.
(a) All-n n ⊂ n

(b) Linear Growth of NBM(n)/(q − 1) = (n − 1)/2

(An − 1) vs. Brownawell–Masser

Brownawell–Masser NBM(n) = 12 n(n − 1)(n − 2)

Reduction factor NBM(n)/(q − 1) = (n − 1)/2

Fermat exponent threshold N (log scale)

(n − 3)

Prime-power q = (n − 1)2: Nelim = q − 1 = n(n − 2)
Composite n − 1 (algebraic envelope)
Eliminated gap (Nelim ≤ N < NBM)

103

102

101
4

6

8

10

12

14

16

18

20

Certified prime-power q = (n − 1)2 hits

10

Parity with NBM(n) (ratio = 1)

n = 17, q = 256
(p = 2, 8.0 × )

8

6

4

n = 5, q = 16
(p = 2, 2.0 × )

2

n = 9, q = 64
(p = 2, 4.0 × )

n = 6, q = 25
(p = 5, 2.5 × )

4

Number of Fermat terms n

n = 20, q = 361
(p = 19, 9.5 × )

6

8

10

12

14

16

18

20

Number of Fermat terms n

(n−3)

Figure 1: All-n packed symbolic powers Bn = In
(An−1 ) (Mn = (n − 1)2 ) versus the Brownawell–
1
Masser threshold NBM (n) = 2 n(n − 1)(n − 2) across n = 4, . . . , 20 (Certificates C01–C03, C13). (a)
Eliminated exponents Nelim = q − 1 = n(n − 2) (red stars at prime powers q = (n − 1)2 ). (b) Exact
linear growth of the ratio NBM (n)/(q − 1) = (n − 1)/2.

10


3

Proof of Theorem 1.2:
Boundary Degeneracy

Star-Configuration Dimensions and

Proof of Theorem 1.2. Part (a). Extending scalars to k (which preserves vector-space dimensions),
P
consider the monomial ring R := k[x1 , . . . , xn ] before imposing L := ni=1 xi = 0, and let J :=
T
1≤i<j≤n pij ⊂ R be the ideal of the codimension-(n − 2) coordinate star configuration, where
T
pij := (xr : r ∈
/ {i, j}). Its s-th symbolic power J (s) = i<j psij is a monomial ideal whose degree-d
P
basis consists of all monomials xa11 · · · xann with nr=1 ar = d and ai + aj ≤ d − s for all i =
̸ j. By
(s)
Geramita–Harbourne–Migliore–Nagel [5, Theorems 3.3 and 3.6], R/J is Cohen–Macaulay (hence
P
unmixed, with associated primes strictly {pij }). Because L = ni=1 xi lies in no associated prime
pij (each omits xi , xj ), L is a non-zerodivisor on R/J (s) , so J (s) ∩ (L) = L · J (s) . Moreover, by [5,
Theorem 3.6] applied to the specialized star configuration in R/(L) ∼
= k[u1 , . . . , un−1 ] (where the n
P
linear forms u1 , . . . , un−1 , − ui are in linear general position, so any n − 1 form a regular sequence),
the image (J (s) + (L))/(L) is saturated (no embedded irrelevant prime arises upon cutting by L)
and coincides identically with the symbolic power I (s) (An−1 )k in every degree d. This yields the
short exact sequence
·L

(s)

0 −→ (J (s) )d−1 −−→ (J (s) )d −→ Id (An−1 )k −→ 0,
(s)

and hence the characteristic-free dimension identity dimk Id (An−1 )k = dimk (J (s) )d − dimk (J (s) )d−1 .
Specialize to d = n + 1 and s = n − 3 (n ≥ 4):
• In degree d − 1 = n, the pair constraint ai + aj ≤ 3 allows only (1, . . . , 1) (1 monomial) and
permutations of (2, 1, . . . , 1, 0) (n(n − 1) monomials), so dimk (J (n−3) )n = n(n − 1) + 1.
• In degree d = n + 1, the pair constraint is ai + aj ≤ 4. No exponent can be ≥ 4 (else the remaining
n − 1 exponents sum to ≤ n − 3 and at least one of them is ≥ 1, since n + 1 ≥ 5, giving a pair
sum ≥ 5). If the largest exponent is 3, every other exponent is ≤ 1, and since the remaining
n − 1 exponents sum to n − 2, exactly one is 0 and n − 2 are 1: precisely n(n − 1) monomials.
Otherwise all exponents lie in {0, 1, 2} and sum to n + 1; the number of such vectors is the
P⌊(n+1)/2⌋ n n−k
trinomial coefficient [X n+1 ](1 + X + X 2 )n = k=1
k k−1 (counting k twos, n + 1 − 2k
(n−3)
ones, and k − 1 zeros). Thus dimk (J
)n+1 = n(n − 1) + [X n+1 ](1 + X + X 2 )n .
Subtracting immediately yields (3):
(n−3)

dimk In+1 (An−1 )k = [X n+1 ](1 + X + X 2 )n − 1.
Evaluating for n = 4, 5, 6, 7, 8, 9, 10 produces 15, 44, 125, 356, 1015, 2906, 8349, whereas (n − 1)3
produces 27, 64, 125, 216, 343, 512, 729 (Lean 4: star_cubic_continuation_refutation; Certificate C13, which also confirms direct Hasse-evaluation matrix ranks 15, 44, 125 for n = 4, 5, 6 across
p ∈ {2, 3, 5, 7, 11, 101}). Thus 125 = 53 at n = 6 is an isolated coincidence (asymptotically
√
[X n+1 ](1 + X + X 2 )n = Θ(3n / n)). At n = 6, Certificate C04 certifies via exact Z-kernel sandwich(3)
ing on the u1 -filtration V≥e := {f ∈ I7 (A5 ) : ue1 | f } that dimQ V≥e = dimFp V≥e equals 95, 51, 5 for
e = 1, 2, 3 across Q and p ∈ {2, 3, 5, 7, 11, 101}, yielding exact marginals {0 : 30, 1 : 44, 2 : 46, 3 : 5},
w = 151, κ = 31, and δ125 = 224.
P
(3)
Part (b). For I8 (A3 ), every monomial in (J (3) )8 satisfies ai + aj ≤ 5 with 4k=1 ak = 8, which
forces every ai ≥ 1 (since three exponents summing to 8 must have a pair summing to ≥ 6). Removing
(3)
(1)
the common factor P = u1 u2 u3 u4 gives I8 (A3 )k = P · I4 (A3 )k = P · spank (B4 ), immediately
(3)
confirming dimk I8 (A3 )k = 9 = 32 over every field k (and by Hasse–Leibniz column operations, its
9×9 Hasse Wronskian satisfies WHasse (P s1 , . . . , P s9 ) = P 9 WHasse (s1 , . . . , s9 ), reducing directly to B4 ).
Certificate C04 verifies exact Q-rank and extracts the explicit 9-element pure-product Z-unimodular
basis (detZ = ±1) exhibiting marginals {1 : 2, 2 : 4, 3 : 3} on u1 , u2 , u3 , weight w = 19, surplus κ = 4,
and coordinate exponent totals [19, 19, 19, 15]. By S4 -invariance and Theorem 1.1(c) superadditivity
P
of ϕ9 , we obtain 4N Hx + 36 ≤ i,v δ9 (c, (N mv,i ) mod 9, 9); since δ9 (c, (N m) mod 9, 9) ≤ N m for
all m ≥ 1 at N ∈ {8, 10} (C04), both exponents are eliminated over F9 [t] below NBM (4) = 12.
11


Part (c). Applying the star-configuration criterion at d = n + 1, s = n − 2 gives
P
ai + aj ≤ 3 with nk=1 ak = n + 1. Equivalently, by induction on m ≥ 3 (without invok(n−2)
ing [5]), every f ∈ In+1 (An−1 )k is divisible by P = u1 · · · un , leaving a linear form f /P in
(n−2)

u1 , . . . , un−1 . Thus In+1 (An−1 )k = spank {u1 P, . . . , un−1 P } with rank M = n − 1, marginals
{1 : n − 2, 2 : 1}, w = n, and κ = 1 (boundary_diagonal_invariants). By Hasse–Leibniz column operations, WHasse (P y1 , . . . , P yn−1 ) = P n−1 WHasse (y1 , . . . , yn−1 ), cancelling P n−1 identically
(boundary_diagonal_leibniz_cancel). At N = q − 1 (m = 1), the
resulting global inequality for
q
the classical (n − 1) × (n − 1) q-Hasse Wronskian is (q − 1)Hx + 2 ≤ n(q − 1)Hx , whose right-hand
coefficient exceeds the left-hand coefficient by a factor of n and therefore yields no contradiction.
(b) Exact Star-Configuration Dimension vs. Refuted (n − 1)3

1.2

n = 5, q = 16 (peak v/q = 0.75)

n = 8, q = 49 (peak v/q = 0.86)

n = 6, q = 25 (peak v/q = 0.80)

n = 12, q = 121 (peak v/q = 0.91)

0.8

0.6

0.4
Packed valley v = q − 1: δq = q − 1
(ratio 1/(n − 1) → 0)

0.2

0.4

0.6

0.8

Isolated coincidence at n = 6: 125 = 53

1015

103
356
343
216

102
44

125

15

0.0
0.0

(n − 3)

Refuted v1 cubic guess (n − 1)3

1.0

0.2

Exact dimk n + 1 (An − 1)k = [X n + 1](1 + X + X 2)n − 1

104

Vector-space dimension (log scale)

Normalized deficit δq(cn, v, q)/[(n − 1)(q − 1)]

(a) Universal Closed-Form δq Profile & Sharp Peak at (n − 2)/(n − 1)

10

1.0

1

Normalized valuation residue v/q

4

5

6

7

8

9

10

Number of coordinates n

Figure 2: Closed-form Stepanov deficit profile and exact star-configuration dimension (Certificates
C02, C04, C13). (a) Normalized deficit δq (cn , v, q)/[(n − 1)(q − 1)] versus v/q for n ∈ {5, 6, 8, 12},
peaking at v/q = (n − 2)/(n − 1) with the deep packed valley at v = q − 1. (b) Exact dimension
(n−3)
dimk In+1 (An−1 )k = [X n+1 ](1 + X + X 2 )n − 1 (15, 44, 125, 356, 1015, . . . ) versus the refuted v1
cubic guess (n − 1)3 , illustrating that 125 = 53 at n = 6 is an isolated coincidence.

4

Proof of Theorem 1.3: Complete |S| = 4 Planarity Classification

Proof of Theorem 1.3. Identity (4) is a polynomial identity in Z[λ] (harmonic_j1728_ring_
identity). Over Fp (p ≥ 3), j(λ) = 256(λ2 − λ + 1)3 /(λ2 (λ − 1)2 ) = 1728 if and only if
λ ∈ {−1, 2, 2−1 }.
Now let {1, u, v} represent three distinct Sλ -unit classes modulo K ×p whose K p -span has
dimension 2. Because {1, u, v} are K p -linearly dependent while no two lie in the same K ×p -coset,
we may rescale u and v by nonzero elements of K ×p to obtain U, V ∈ K × in the same cosets as u, v
satisfying
1 + U + V = 0.
(7)
Since U ∈ uK ×p and u ∈ OS∗ λ , at every place α ∈
/ Sλ we have vα (U ) ≡ vα (V ) ≡ 0 (mod p), and
because (f p )′ = 0 in characteristic p, the logarithmic derivatives U ′ /U = u′ /u and V ′ /V = v ′ /v have
at most simple poles supported on {0, 1, λ}. Hence the logarithmic numerators
U′
V′
,
PV (t) := t(t − 1)(t − λ)
U
V
are nonzero polynomials in Fp [t] of degree ≤ 2 < p. Differentiating (7) gives U ′ + V ′ = 0, i.e.
PU U + PV V = 0. Note that PU ̸= PV , for otherwise (U + V )PU = −PU = 0, contradicting U ∈
/ K p.
Solving the 2 × 2 linear system U + V = −1, PU U + PV V = 0 gives
PU (t) := t(t − 1)(t − λ)

U=

PV
PeV
=
,
PU − PV
PeU − PeV

V =
12

−PU
−PeU
=
,
PU − PV
PeU − PeV

(8)


where we cancelled g := gcd(PU , PV ) so that PeU , PeV , PeU − PeV are pairwise coprime polynomials of
degree ≤ 2 < p. At any finite place α ∈
/ {0, 1, λ}, any root of PeU , PeV , or PeU − PeV has multiplicity 1
or 2 < p, which cannot be divisible by p, contradicting vα (U ) ≡ vα (V ) ≡ 0 (mod p). Consequently:
• Every root of PeU , PeV , and PeU − PeV lies in {0, 1, λ}, so U, V ∈ OS∗ λ automatically!
• The rational map ϕ := −U = −PeV /(PeU − PeV ) : P1 → P1 has degree d := max(deg PeV , deg(PeU −
PeV )) ∈ {1, 2}, and its three pairwise disjoint fibers ϕ−1 (0), ϕ−1 (1), ϕ−1 (∞) are all supported on
the 4-point set Sλ = {0, 1, λ, ∞}.
We classify all such maps ϕ completely by degree d ∈ {1, 2}, recording valuation classes modulo
P
p in the zero-sum hyperplane (Z/pZ)40 = {x ∈ (Z/pZ)4 : 4i=1 xi = 0} indexed by the 4 places of
Sλ (note that {0, u, v} is a K p -rank-2 triple iff ϕ maps Sλ with three fibers of divisors D0 , D1 , D∞
supported on Sλ , yielding the 3 translations {0, D1 − D0 , D∞ − D0 }, {0, D0 − D1 , D∞ − D1 },
{0, D0 − D∞ , D1 − D∞ } containing 0):
1. Degree d = 1 (linear triples and frames). Here ϕ is a Möbius transformation sending {0, 1, ∞} to
any 3-element subset of Sλ . Omitting place j ∈ {1, 2, 3, 4} yields the linear frame with nonzero
vertices {ei − ej : i ̸= j} ⊂ (Z/pZ)40 . For every p ≥ 3, these four 3-element nonzero vertex sets are
pairwise disjoint (entries
lie in {0, 1, −1},
so equality modulo p ≥ 3 forces equality in Z4 ). Each
3
3
frame contributes 2 = 3 triples and 3 = 1 quad containing 0, giving 4 × 3 = 12 linear triples
and 4 linear quads containing 0 for every p ≥ 3 and every λ ∈ Fp \ {0, 1}.
2. Degree d = 2 (quadratic triples and harmonic cross-ratio). Since p ≥ 3, any degree-2 map
ϕ : P1 → P1 is separable and tamely ramified, hence has exactly 2 ramification points by Riemann–
Hurwitz. Each of the three disjoint fibers ϕ−1 (0), ϕ−1 (1), ϕ−1 (∞) ⊂ Sλ has cardinality 1 (a double
fiber) or 2 (a split fiber), and their cardinalities sum to at most |Sλ | = 4. The unique partition
is 1 + 1 + 2 = 4: two double fibers at an unordered pair {i, j} ⊂ Sλ and one split fiber at the
complementary pair {k, l} = Sλ \ {i, j}. Moving the two double fibers by an automorphism of P1
to 0 and ∞ puts ϕ(z) = cz 2 , so the split fiber consists of opposite points {±w}; the cross-ratio
(0, ∞; w, −w) = −1, which holds if and only if the partition {i, j} ⊔ {k, l} has cross-ratio −1, i.e.
precisely the harmonic condition λ ∈ {−1, 2, 2−1 } ⇐⇒ j(λ) = 1728!
• Case p ≥ 5: When j(λ) ̸= 1728, none of the three partitions of Sλ into pairs is harmonic, so
there are 0 quadratic triples (total: 12 triples, 4 quads, 0 quints). When j(λ) = 1728, exactly
one of the three unordered partitions {i, j} ⊔ {k, l} is harmonic (since −1, 2, 2−1 are distinct
in Fp for p ≥ 5), giving two choices of the unordered pair of double fibers ({i, j} or {k, l}).
For doubles {i, j} and singles {k, l}, the fiber divisors are 2ei , 2ej , ek + el , so the 3 translates
containing 0 have the 6 directed differences
±2(ei − ej ),

±(2ei − ek − el ),

±(2ej − ek − el ) ∈ (Z/pZ)40 .

For p ≥ 5 (where 2 ̸≡ 0, ±1 (mod p) and 1 ̸≡ −1 (mod p)), these 6 nonzero vectors are
pairwise distinct, completely disjoint from the 12 linear differences ea − eb , and completely
disjoint from the 6 vectors for the complementary choice of doubles {k, l} (whose unique ±2
entry lies at k or l). Since any two distinct rank-2 triples {0, u, v} and {0, u, w} sharing a
nonzero vertex u must lie in the same 2-dimensional plane K p + K p u (forming a rank-2 quad
{0, u, v, w}), pairwise disjointness of the quadratic nonzero vertices proves that no quadratic
triple merges into any quad or quint. Hence for p ≥ 5 and j(λ) = 1728, there are exactly
12 + 2 × 3 = 18 triples, 4 quads, and 0 quints containing 0.
• Case p = 3 (λ = −1 ≡ 2 ≡ 2−1 (mod 3)): All three partitions of S−1 into pairs are harmonic,
giving 6 choices of double-fiber pairs and 6 × 3 = 18 quadratic triples alongside the 12 linear
triples (12+18 = 30 triples total). Here t(1−t)(1+t) = t−t3 ∈ spanK 3 (1, t) merges e1 +e2 +e3
into the linear frame, producing the 5-element affine K 3 -plane F5 = {0, e1 , e2 , e3 , e1 + e2 + e3 }
(in (Z/3Z)40 : 0, e1 − e4 , e2 − e4 , e3 − e4 , e1 + e2 + e3 ). Its 5 × 4 = 20 directed differences x − y
(x ̸= y ∈ F5 ) are pairwise distinct: the 12 linear vectors ea − eb plus the 8 weight-3 vectors
±(ea + eb + ec ) (which coincide modulo 3 with ∓(2ei − ek − el )). Thus the 5 translates of F5
through 0 have pairwise disjoint 4-element nonzero vertex sets, exhausting all 5 × 42 = 30


triples, all 5 × 43 = 20 quads, and all 5 × 44 = 5 quints containing 0 (binomial count identities
checked in Lean 4: S4_planarity_counts_complete).
13


Certificates C05, C06, and C14 exhaustively confirm every count (triples, quads, and quints) across
all primes p ∈ {3, 5, 7, 11, 13, 17, 19} and all λ ∈ Fp \ {0, 1}.

5

Proof of Theorem 1.4: p-Adic Valuation Rigidity and Unconditional |S| = 4 Expansion

Proof of Theorem 1.4. Part (a). Pick a coordinate i1 with p ∤ gi1 and a coordinate i2 with bi2 ̸= 0.
Suppose Φg,b (j, k) = Φg,b (j ′ , k ′ ). At coordinate i1 ,
′

′

pj (gi1 + pk+1 bi1 ) = pj (gi1 + pk +1 bi1 ).
′

′

If j < j ′ , cancelling pj yields gi1 + pk+1 bi1 = pj −j (gi1 + pk +1 bi1 ), forcing p | gi1 , a contradiction;
symmetrically j ′ < j is impossible, so j = j ′ . At coordinate i2 , cancelling pj gi2 leaves pj+k+1 bi2 =
′
pj+k +1 bi2 ; since bi2 ̸= 0 and p ≥ 2, k = k ′ (padic_rigidity_stage1, padic_rigidity_full_
injective).
Part (b). By Möbius invariance of projective height and K p -rank, we may assume ∞ ∈ S. Let
u1 +u2 +u3 +u4 = 0 be a coprime S-polynomial solution over Fp [t] (p ≥ 3) of K p -rank 3 and max degree
H. We first verify that the 3 × 3 Hasse Wronskian W := det(D(k) ui )1≤i≤3, 0≤k≤2 is nonzero: dividing
all three sections by u1 ̸= 0, Hasse–Leibniz column operations yield W (u1 , u2 , u3 ) = u31 W (1, u, v)
with u := u2 /u1 and v := u3 /u1 still K p -linearly independent with 1. Since p ≥ 3, D(1) f = f ′ and
D(2) f = 21 f ′′ , so


1 0
0
1


W (1, u, v) = det u u′ 12 u′′  = (u′ v ′′ − v ′ u′′ ).
2
v v ′ 12 v ′′
If W = 0, then since u ∈
/ K p gives u′ ̸= 0, we obtain (v ′ /u′ )′ = (u′ v ′′ − v ′ u′′ )/(u′ )2 = 0, so
v ′ /u′ = α ∈ ker(d/dt) = K p . Then (v − αu)′ = v ′ − αu′ = 0, whence v − αu = β ∈ K p and
v = β + αu ∈ K p + K p u, contradicting K p -independence of {1, u, v}. Hence W ̸= 0, and replacing
any row by u4 = −(u1 + u2 + u3 ) preserves W up to sign.
Consider f := W/(u1 u2 u3 u4 ) ̸= 0:
• At every finite place v ∈
/ S, u1 , u2 , u3 , u4 are units and W is regular, so v(f ) ≥ 0.
• At every finite place v ∈ S, coprimality guarantees some ui0 is a unit at v. Ordering ui0 as
(k) u /u )
(1)
the fourth term, f = u−1
i
i i̸=i0 . Because D u/u has at most a simple pole and
i0 det(D
D(2) u/u has at most a double pole at v, every determinant term has pole order ≤ 0 + 1 + 2 = 3,
so v(f ) ≥ −3.
• At v = ∞, picking u4 with deg u4 = H, we have deg W ≤ deg u1 + deg u2 + deg u3 − 3, so
v∞ (f ) = deg(u1 u2 u3 u4 ) − deg W ≥ H + 3.
P
By the product formula 0 = v v(f ) ≥ −3(|S| − 1) + (H + 3), giving H ≤ 3(|S| − 2) (final degreebalance arithmetic checked in Lean 4: wronskian_rank3_height_ceiling). At |S| = 3, the identity
1 − t3 − (1 − t)3 − 3t(1 − t) = 0 (H3_sharpness_poly_identity) witnesses sharpness H = 3 for
every prime p ≥ 5; at |S| = 4, H ≤ 6.
Part (c). Fix a finite subset A ⊂ OS∗ λ and partition all additive quadruples (x1 , x2 , x3 , x4 ) ∈ A4
with x1 + x2 = x3 + x4 (normalized as 1 + u2 + u3 + u4 = 0 with u2 = x2 /x1 , u3 = −x3 /x1 ,
u4 = −x4 /x1 ):
1. Case 0 (Degenerate / reducible): x1 = x3 , x1 = x4 , or x1 + x2 = 0. At most 3|A|2 quadruples.
× 2
2. Case 1 (Purely constant solutions): All u2 , u3 , u4 ∈ F×
p . Choosing (u2 , u3 ) ∈ (Fp ) uniquely fixes
u4 = −(1 + u2 + u3 ) (at most (p − 1)2 solutions), contributing ≤ (p − 1)2 |A| ≤ (p − 1)2 |A|2 .
Every remaining non-constant irreducible solution has a unique maximal j ≥ 0 such that
j
j
j
(1, u2 , u3 , u4 ) = (1, v2p , v3p , v4p ) where (1, v2 , v3 , v4 ) is primitive (not all in K p ) and hence has
K p -rank ∈ {2, 3}.
3. Case 2 (K p -rank = 3): By Part (b) (with ∞ ∈ Sλ ), the primitive solution (1, v2 , v3 , v4 ) in OS∗ λ
satisfies ht(1, v2 , v3 , v4 ) ≤ 3(|Sλ | − 2) = 6. Clearing common denominators among the four
Sλ -units yields coprime polynomials U1 , U2 , U3 , U4 ∈ Fp [t] supported solely on {0, 1, λ} with
14


U1 + U2 + U3 + U4 = 0 and maxi deg Ui = ht(1, v2 , v3 , v4 ) ≤ 6. Each Ui is a nonzero
scalar multiple

of a monic monomial ta (t − 1)b (t − λ)c with a + b + c ≤ 6 (there are 6+3
=
84
such monic
3
2
monomials); normalizing U1 monic leaves at most 84 · (84(p − 1)) = 592,704(p − 1)2 ordered
choices for (U1 , U2 , U3 ) (with U4 = −(U1 + U2 + U3 ) uniquely forced). Fixing the first non-constant
vr (val(vr ) ̸= 0) and choosing (x1 , xr ) ∈ A2 fixes val(xr /x1 ) = pj val(vr ), uniquely determining
j ≥ 0 and (x1 , x2 , x3 , x4 ). Contribution: ≤ 592,704(p − 1)2 |A|2 .
4. Case 3 (K p -rank = 2): Two repeated pairs force cancellation (Case 0), and three identical classes
force the fourth term to vanish, leaving two irreducible subcases:
• Subcase 3a (4 distinct K p -classes): By Theorem 1.3, there are 20 (at p = 3) or 4 (for p ≥ 5)
unordered rank-≤ 2 quads {0, g1 , g2 , g3 }, giving 3! = 6 ordered assignments each (120 at p = 3;
24 for p ≥ 5). Write the primitive relation as 1 + hp1 g1 + hp2 g2 + hp3 g3 = 0 with hi ∈ OS∗ λ . By
the proof of Theorem 1.3 (where the rescaled triple relation (8) automatically has Sλ -unit
coefficients), expanding in the K p -basis {1, g1 } expresses gi = αi + βi g1 (i = 2, 3) with fixed
nonzero Sλ -units αi = γip , βi ∈ OS∗ λ ∩ K p . Equating coefficients of 1 and g1 gives the pair of
identities
1 + (γ2 h2 )p + (γ3 h3 )p = 0,
hp1 = −(β2 hp2 + β3 hp3 ).
Setting h̃i := γi hi ∈ OS∗ λ and taking p-th roots yields the 3-term Sλ -unit equation 1+h̃2 +h̃3 = 0,
while the second identity uniquely determines h1 from (h2 , h3 ) (dropping the extra requirement
that β2 hp2 + β3 hp3 be an Sλ -unit only enlarges the candidate count and therefore preserves the
upper bound). Every solution to 1 + h̃2 + h̃3 = 0 is either constant (h̃2 ∈ Fp \ {0, −1}, at
k

k

most p − 2 solutions) or of the form (h̃2 , h̃3 ) = (η2p , η3p ) (k ≥ 0) for a primitive non-constant
3-term solution (η2 , η3 ) with val(η2 ) ̸= 0. By 3-term Mason–Stothers [7] (H ≤ |Sλ | − 2 = 2,
cf. [12, 4, 6]), clearing denominators gives coprime Sλ -polynomials A + B + C = 0 of degree
≤ 2 ( 2+3
= 10 monic monomials), yielding at most 10 · 10(p − 1) = 100(p − 1) ordered
3
primitive non-constant orbits N3 (p) (and exactly N3 (3) = 60 by C07). For each constant
j
solution, u2 = (hp1 g1 )p has val(hp1 g1 ) ≡ val(g1 ) ̸≡ 0 (mod p) (since g1 ∈
/ K ×p ), so (x1 , x2 ) ∈ A2
fixes j = vp (val(x2 /x1 )) and hence all four coordinates (≤ (p − 2)|A|2 ). For each non-constant
orbit (η2 , η3 ), we have u3 = (g2 γ2−p )η2p
val(x3 /x1 ) = pj g + pj+k+1 b,

k+1

pj

, so

g := val(g2 γ2−p ) ≡ val(g2 ) ∈
/ pZ3 ,

b := val(η2 ) ̸= 0;

by Part (a), (x1 , x3 ) ∈ A2 uniquely determines (j, k) and hence (x2 , x4 ), contributing ≤ |A|2
per orbit. Total Subcase 3a: ≤ 120(1 + 60)|A|2 = 7,320|A|2 at p = 3, and ≤ 24 (p − 2) +
100(p − 1) |A|2 < 2,424(p − 1)|A|2 for p ≥ 5.
• Subcase 3b (3 distinct K p -classes, one repeated twice): By Theorem 1.3, there are 30 (at p = 3)
or at most 18 (for p ≥ 5) unordered rank-≤ 2 triples {0, a, b}, with 12 ordered assignments
per triple (360 at p = 3; ≤ 216 for p ≥ 5). Each obeys gb = α + βga with fixed nonzero
α = γ p , β = δ p ∈ OS∗ λ ∩ K p .
– If 0 repeats (1+hp1 +hp2 ga +hp3 gb = 0), equating coefficients of 1 and ga gives 1+hp1 +(γh3 )p = 0
and hp2 = −(δh3 )p , so (h1 , γh3 ) satisfies a 3-term Sλ -unit equation while the coordinate x∗
carrying gb satisfies val(x∗ /x1 ) = pj g + pj+k+1 b with g := val(gb γ −p ) ≡ val(gb ) ∈
/ pZ3 .
p
p
p
p
– If a repeats (1 + (h1 + h2 )ga + h3 gb = 0), then 1 + (γh3 ) = 0 fixes h3 = −γ −1 while
(h1 /(δh3 ))p + (h2 /(δh3 ))p + 1 = 0 is a 3-term Sλ -unit equation, and a coordinate x∗
carrying ga has val(x∗ /x1 ) = pj g + pj+k+1 b with g := val(ga (δh3 )p ) ≡ val(ga ) ∈
/ pZ3 (and
symmetrically if b repeats).
In every case, constant 3-term solutions contribute ≤ (p − 2)|A|2 (with (x1 , x∗ ) fixing j), and
each of the ≤ N3 (p) non-constant height-≤ 2 orbits has (x1 , x∗ ) ∈ A2 uniquely determining (j, k)
by Part (a) and hence all four coordinates.
Total Subcase 3b: ≤ 360(1 + 60)|A|2 = 21,960|A|2
 2
at p = 3, and ≤ 216 (p − 2) + 100(p − 1) |A| < 21,816(p − 1)|A|2 for p ≥ 5.
Summing all cases yields at p = 3: 3 + 4 + 592,704 · 4 + 7,320 + 21,960 = 2,400,103 ≤ C4 (3) =
2,419,303 (C4_p3_exact_permutation_budget), and for all p ≥ 5: 3 + (p − 1)2 + 592,704(p −
1)2 + 24,240(p − 1) = C4 (p) < 605,000 p2 (C4_bound_quadratic_ceiling). Cauchy–Schwarz gives
|A + A| ≥ |A|4 /E+ (A) ≥ C4 (p)−1 |A|2 .
15


∗
Finally, for the Ω(p) lower bound, take A := F×
p ⊂ OSλ (|A| = p − 1). In Fp , the sum 0 has
p − 1 representations a + (−a) = 0, while each of the p − 1 nonzero elements s ∈ F×
p has p − 2
representations a + (s − a) = s (a ∈
/ {0, s}). Therefore
2
2
2
E+ (F×
p ) = (p − 1) + (p − 1)(p − 2) = (p − 1) (p − 1) − (p − 1) + 1 ,


× 2
×
× −1 = p − 2 + (p − 1)−1 (F_p_star_energy_lower_bound; Cerso E+ (F×
p )/|Fp | = |Fp | − 1 + |Fp |
tificate C14). Certificates C07 and C08 verify the height-≤ 2 coupled systems and exact F3 (t)
benchmarks.
(a) |S| = 4 K p-Planarity: Triples, Quads, and Quints
35

Rank- ≤ 2 quads containing 0

30

Rank- ≤ 2 quints containing 0

Harmonic j(λ) = 1728:
+6 quadratic triples

25
20

20
18

18

15
12

10
5

5

4

4

4

Cube Box [−L, L]3 (L = 1, 2, 3)

Normalized additive energy E + (A)/|A|2

Exact count in (ℤ/pℤ)3

30

(b) Quadratic Energy Ceiling at |S| = 4 Despite ∞ Case-3 Orbits

Rank- ≤ 2 triples containing 0

Frobenius Tensor {t, 1 − t, 1 + t}⊗K

5.0

Case-3 Infinite Family Orbit (K = 2, 3, 4)

4.59

Trivial diagonal floor E + /|A|2 → 2

4.5

4.20

4.0

3.80

3.5
3.0
2.5
2.0

0
p=3
λ=2
(5 quints)

p=5
λ ∈ {2, 3, 4}
(harm.)

p=7
λ ∈ {2, 4, 6}
(harm.)

101

p=7
λ ∈ {3, 5}
(non-harm.)

102

*
×
Subset cardinality |A| in {0,
(log scale)
1, − 1, ∞} ⊂ 3 (t)

Figure 3: |S| = 4 harmonic cross-ratio bifurcation and unconditional quadratic additive energy
ceiling (Certificates C05–C08, C14). (a) Exact counts of K p -rank-≤ 2 triples, quads, and quints
containing 0 across p ∈ {3, 5, 7} (highlighting the 5 quints at p = 3 and the +6 harmonic triple jump
∗
at j(λ) = 1728 for p ≥ 5). (b) Exact normalized energy E+ (A)/|A|2 in O{0,1,−1,∞}
⊂ F3 (t)× for
cube boxes [−L, L]3 , Frobenius tensors, and Case-3 infinite orbits.

6

Proof of Theorem 1.5: Local ℓ-Adic Tate-Unit Rigidity

Proof of Theorem 1.5. Let ℓ ≡ 1 (mod p) (ℓ ∤ 6p), and let E/Qℓ be an elliptic curve defined
by a Weierstrass model with integer invariants (c4 , c6 , ∆) satisfying c34 − c26 = 1728∆, ℓ ∤ c4 ,
and v := vℓ (∆) ≥ 1. Because ℓ ∤ 6 and ℓ ∤ c4 , the model is automatically minimal at ℓ with
multiplicative reduction [9, Ch. VII]. Writing ∆ = ∆0 ℓv with ∆0 ∈ Z×
ℓ , the q-expansion j(E) =
×
c34 /∆ = qℓ−1 + 744 + 196884qℓ + . . . shows that the Tate parameter qℓ = uℓ ℓv ∈ Q×
ℓ (uℓ ∈ Zℓ )
3
satisfies uℓ ≡ ∆0 /c4 (mod ℓ). Moreover, E has split multiplicative reduction over Qℓ if and only if
−c6 /c4
2
−c6 /c4 ∈ (F×
) = +1.
ℓ ) , i.e. εℓ = (
ℓ
Assume now that p | vℓ (∆). By Tate’s uniformization [9, Ch. V], E[p] over Qℓ is an unramified
quadratic twist (by the unramified character χεℓ sending Frobℓ 7→ εℓ ) of the Kummer extension
1/p
1/p
generated by µp and qℓ . Because p | vℓ (qℓ ) and ℓ ∤ p, the extension Qℓ (µp , qℓ )/Qℓ is unramified,
so ρ̄E,p |GQℓ is unramified and ρ̄E,p (Frobℓ ) is well-defined up to conjugacy in GL2 (Fp ). Since ℓ ≡ 1
(mod p) implies µp ⊂ Qℓ (hence χp (Frobℓ ) = 1), Tate’s uniformization gives
ρ̄E,p (Frobℓ ) ∼ εℓ

1 cℓ
0 1

!

∈ GL2 (Fp ),

p ⇐⇒ u ∈ (F× )p (using p | v and Hensel’s Lemma for p-th
where cℓ = 0 ⇐⇒ qℓ ∈ (Q×
ℓ
ℓ )
ℓ
×
roots of units in Zℓ , since ℓ ∤ p). Note carefully that if one only specifies a congruence modulo
a fixed power ℓp+1 , arbitrarily deep vanishing vℓ (∆) > p would not determine the leading unit

16


∆0 mod ℓ; all formulas below therefore apply to actual primitive Zℓ -solutions (and hence to global
primitive Z-solutions whenever they exist). All underlying Z-identities are formalized in Part IV of
AllNPackedHarmonicTate.lean.
Tier I: Bennett–Vatsal–Yazdani (p, p, 3) [2]. Let (a, b, c) ∈ Z3ℓ be a primitive solution
of ap + bp = c3 , and set A := ap , B := bp , E : y 2 + 3cxy + Ay = x3 . Then c4 = 9c(9c3 −
8A) = 9c(A + 9B), c6 = −729c6 + 972c3 A − 216A2 , and ∆ = 27A3 B, with c34 − c26 = 1728∆
(bvy_pp3_weierstrass_identity).
• When ℓ | a (ℓ ∤ 6p): Primitivity gives ℓ ∤ bc, so ℓ ∤ c4 , vℓ (∆) = 3pvℓ (a) ≡ 0 (mod p), and exact
Z-identities (bvy_pp3_automatic_split_at_a, bvy_pp3_tate_const_at_a) yield
−c6 − 9c2 c4 = A(216A − 324c3 ) ≡ 0

(mod A),

c34 ≡ 39 · (27B 4 )

(mod A).

Hence −c6 /c4 ≡ (3c)2 (mod ℓ), forcing εℓ = +1 automatically, and writing a = a0 ℓvℓ (a) (a0 ∈ Z×
ℓ )
27a3p B

−9 B −3 a3p ≡ 3−9 (mod (F× )p ) since B = bp . At p = 3, 3−9 = (3−3 )3 is a
0
gives uℓ ≡ 39 ·27B
4 = 3
0
ℓ
cube, so ρ̄E,3 (Frobℓ ) = I2 identically.
• When ℓ | b (ℓ ∤ 6p): Primitivity gives ℓ ∤ ac, so ℓ ∤ c4 , vℓ (∆) = pvℓ (b) ≡ 0 (mod p), and (bvy_pp3_
split_at_b, bvy_pp3_tate_const_at_b) give

−c6 + 3c2 c4 = 108B(9B + 7A) ≡ 0

(mod B),

c34 ≡ 27 · (27A4 )

(mod B).

−3 (mod (F× )p ). For every prime
Hence −c6 /c4 ≡ −3c2 (mod ℓ), forcing εℓ = ( −3
ℓ
ℓ ), and√uℓ ≡ 3
p ≥ 5, the unique quadratic subfield of Q(ζp ) is Q( p∗ ) with p∗ := (−1)(p−1)/2 p ̸= −3 (in
particular Q(ζp ) is unramified at 3). Because [Q(ζp , 31/p ) : Q(ζp )] = p is odd, any quadratic
subfield
F ⊂ Q(ζp , 31/p ) satisfies [F · Q(ζp ) : Q(ζp )] | gcd(2, p) = 1, hence F ⊂ Q(ζp ). Therefore
√
Q( −3) ∩ Q(ζp , 31/p ) = Q, so Chebotarev guarantees all four GL2 (Fp ) orders {1, 2, p, 2p} occur
with positive density across primes ℓ ≡ 1 (mod p), while at p = 3, 3−3 is a cube and ℓ ≡ 1
(mod 3) =⇒ ( −3
ℓ ) = +1, forcing order 1 identically (C09).
Tier IIa: Bennett–Skinner (p, p, 2) [1]. For primitive (a, b, c) ∈ Z3ℓ solving ap + bp = c2 with
A := ap , B := bp , E : y 2 = x3 + 2cx2 + Ax, we have c4 = 16(4c2 − 3A), c6 = −64c(8c2 − 9A),
∆ = 64A2 B (bs_pp2_weierstrass_identity), and (bs_pp2_split_at_a–bs_pp2_tate_const_
at_b):

−c6 − 8c c4 = −192cA,

c34 ≡ 212 (64B 3 )

(mod A),

−c6 + 4c c4 = 768cB,

c34 ≡ 26 (64A3 )

(mod B),

−c
−6
−12 and 2−6
giving uℓ ≡ 2−12 , εℓ = ( 2c
ℓ ) at ℓ | a and uℓ ≡ 2 , εℓ = ( ℓ ) at ℓ | b. At p = 3, both 2
are cubes, forcing projective order 1 and GL2 (F3 ) orders {1, 2}. For any prime p ≥ 5 and any fixed
p
prime ℓ ≡ 1 (mod p) (ℓ ∤ 6p), the projective order is locked to whether 2 ∈ (F×
ℓ ) (realizing both 1
and p across primes ℓ by Chebotarev), while both signs εℓ = ±1 occur at the same prime ℓ: at ℓ | a,
taking a = ℓ and c = rp (r = 1 versus a quadratic non-residue r modulo ℓ) gives c2 − ap ≡ (r2 )p
2c
2r
p
p
2
(mod ℓ), which lifts by Hensel’s Lemma to an exact b ∈ Z×
ℓ with a + b = c while ( ℓ ) = ( ℓ )
×
2
p
p
−1
p
takes both signs ±1 (and symmetrically at ℓ | b via a = r , c = r + (2r ) ℓ , lifting b ∈ ℓZℓ with
−r
( −c
ℓ ) = ( ℓ ) = ±1). Hence all four GL2 (Fp ) orders {1, 2, p, 2p} occur as ℓ and primitive Zℓ -solutions
vary (C10).
Tier IIb: General-coefficient Aap + Bbp = Ccp . For fixed nonzero coprime (A, B, C) ∈
Z3 , ℓ ∤ 2pABC, and primitive (a, b, c) ∈ Z3ℓ solving Aap + Bbp = Ccp , set X := Aap , Y :=
Bbp , Z := X + Y = Ccp , and E : y 2 = x(x − X)(x + Y ). Then c4 = 16(X 2 + XY + Y 2 ),
c6 = 32(X − Y )(2X + Y )(X + 2Y ), ∆ = 16X 2 Y 2 Z 2 (gen_frey_weierstrass_identity), and
(gen_frey_tate_at_Y–gen_frey_tate_at_Z) give c34 ≡ 28 (16X 6 ) modulo Y and Z, plus −c6 ≡
−4Xc4 (mod Y ), −c6 ≡ 4Y c4 (mod X), −c6 ≡ 4Xc4 (mod Z). Writing b = b0 ℓvℓ (b) at ℓ | b yields

 2  b 2p
 2
16X 2 (Bbp0 )2 X 2
0
−8 B
−8 B
uℓ ≡
=
2
≡
2
28 · 16X 6
A
a
A

and symmetrically 2−8 (A/B)2 at ℓ | a and 2−8 (C/A)2 at ℓ | c (C11).
17

p
(mod (F×
ℓ ) ),


Tier III: Classical (2, 3, p) Frey Curve [8] (and Retraction of v1 Non-Existence Claim).
For primitive (a, b, c) ∈ Z3ℓ solving a2 + b3 = cp with E : y 2 = x3 + 3bx + 2a, we have c4 = −144b,
c6 = −1728a, ∆ = −1728cp (kraus_23p_weierstrass_identity), (−c6 )c4 = −3ab · 2882 (kraus_
23p_split_product), and c34 = −1728 · (1728b3 ) (kraus_23p_tate_twisted_denom). Thus at every
ℓ | c (ℓ ∤ 6p), ℓ ∤ ab gives ℓ ∤ c4 , vℓ (∆) = pvℓ (c) ≡ 0 (mod p), εℓ = ( −3ab
ℓ ), and
uℓ ≡

−1728(c/ℓvℓ (c) )p
≡ (12b)−3 ≡ −12−3 a−2
−1728 · 1728b3

p
(mod (F×
ℓ ) ).

3
• Exact p = 3 cube obstruction: When p = 3, (12b)−3 = ((12b)−1 )3 ∈ (F×
ℓ ) is automatically a cube
×
×
in Fℓ for every ℓ ≡ 1 (mod 3) (ℓ ∤ 6) and every admissible b ∈ Fℓ . Hence ord(Pρ̄E,3 (Frobℓ )) = 1
identically (never 3!), and GL2 (F3 ) orders lie in {1, 2}. Certificate C12 exhaustively confirms
projective orders strictly {1} across all 80 primes ℓ ≡ 1 (mod 3) (5 < ℓ < 1000, 18,294 admissible
pairs), and Lean 4 certifies ℓ ∈ {7, 13} (kraus_p3_all_orders_1_ell7_ell13).
• Both projective orders {1, p} for every prime p ≥ 5: Fix any prime p ≥ 5 and any prime ℓ ≡ 1
2
(mod p) (ℓ ∤ 6p). For any z ∈ F×
ℓ , choose an integer representative b ≡ −z (mod ℓ) (ℓ ∤ b) and
a0 ≡ z 3 (mod ℓ). Then a20 + b3 ≡ (z 3 )2 + (−z 2 )3 = 0 (mod ℓ) (kraus_param_curve_identity)
with derivative 2a0 ≡ 2z 3 ̸≡ 0 (mod ℓ). By Hensel’s Lemma in Zℓ , a0 lifts uniquely to an exact
2
3
p
ℓ-adic integer a ∈ Z×
ℓ solving a + b = ℓ (so c = ℓ, vℓ (∆) = p, and ∆0 = −1728). Its Tate unit
satisfies

(12b)3 ≡ 12(−z 2 )

3

= −1728 z 6

(mod ℓ) =⇒ uℓ ≡ (−12)−3 z −6

p
(mod (F×
ℓ ) )

(kraus_param_tate_sixth_power). Because p ≥ 5 implies gcd(6, p) = 1, the map z 7→ z −6 is
× p ∼
×
surjective onto the cyclic quotient F×
ℓ /(Fℓ ) = Z/pZ. Consequently, varying z ∈ Fℓ produces
p
p
exact primitive Zℓ -solutions realizing both uℓ ∈ (F×
/ (F×
ℓ ) (projective order 1) and uℓ ∈
ℓ )
(projective order p) at the same prime ℓ. For instance, at (p, ℓ) = (5, 11), z = 1 (b ≡ 10, a ≡ 1)
gives u11 ≡ 10 (102 ≡ 1, order 1) while z = 2 (b ≡ 7, a ≡ 8) gives u11 ≡ 6 (62 ≡ 3 ̸≡ 1, order 5); at
(p, ℓ) = (7, 29), z = 1 (b ≡ 28, a ≡ 1) gives u29 ≡ 17 (174 ≡ 1, order 1) while z = 2 (b ≡ 25, a ≡ 8)
gives u29 ≡ 27 (274 ≡ 16 ̸≡ 1, order 7) (Lean 4: kraus_p5_ell11_both_orders_witness,
kraus_p7_ell29_both_orders_witness; Certificate C12).
• Global primitive integer solutions to a2 + b3 = c7 (Poonen–Schaefer–Stoll [8]): Retracting the
erroneous non-existence remark in v1, Theorem 1.1 of [8] classifies all 16 primitive integer solutions
(a, b, c) ∈ Z3 (8 pairs up to the sign of a) to a2 + b3 = c7 , including the two coprime positive
integer solutions
22134592 + 14143 = 657

(gcd = 1),

153122832 + 92623 = 1137

(gcd = 1),

both formally verified in Lean 4.36.0 (pss_2007_solution_1, pss_2007_solution_2) and Certificate C12. Notably, for the second global solution, ℓ = 113 ≡ 1 (mod 7) divides c = 113 with
v113 (∆) = 7; direct evaluation yields u113 ≡ (12 · 9262)−3 ≡ 42 (mod 113), 4216 ≡ 1 (mod 113)
(projective order 1), and ε113 = ( −3·15312283·9262
) = −1 (non-split, full GL2 (F7 ) order 2; Lean 4:
113
pss_2007_solution_2_ell113_tate). This explicitly illustrates that Theorem 1.5 is a local
ℓ-adic classification rather than a global Diophantine obstruction.

7

Verification Ledger, Lean 4.36.0 Audit, and Trust Boundary

The finite algebraic, combinatorial, ring-identity, valuation, and arithmetic steps of Theorems 1.1–1.5
are accompanied by dual-layer machine verification in this v2 bundle. As delineated explicitly in
Table 1, the Lean 4.36.0 file certifies only those finite algebraic, combinatorial, and arithmetic lemmas
(not the geometric, function-field, star-configuration, or Tate-uniformization theorems themselves,
which are proved in prose in Sections 2–6):
18


(b) Local ℓ-adic Tate-Unit & Frobenius Rigidity Hierarchy

Share of verified primes ℓ ≡ 1 (mod 5) (%)

(a) Local GL2(5) Frobenius Order Spectrum (Tiers I–II)
120

Order 1 (split triv.)

Order 5 (split unip.)

Order 2 (non-split triv.)

Order 10 (non-split unip.)

100

80

60

45.0%

40.0%

Frey Family

Tate Unit uℓ
(mod p−pow)

Splitness εℓ

Local Rigidity Tier

BVY (p, p, 3)
ℓ∣a

3−9 (const.)

+1 (always)

Tier I:
Total GL2

BVY (p, p, 3)
ℓ∣b

3−3 (const.)

(−3 ∣ ℓ)

Tier I:
Total GL2

2−12, 2−6

(2c|ℓ), (−c|ℓ)

Tier II:
Projective PGL2

2−8(A/B)±2,
2−8(C/A)2

(Y|ℓ), (−X|ℓ),
(X|ℓ)

Tier II:
Projective PGL2

(−3ab ∣ ℓ)

Tier III (p ≥ 5):
{1, p}; p = 3: {1}

BS (p, p, 2)
ℓ ∣ a, ℓ ∣ b

87.5%

p

Aa + Bb = Cc
ℓ ∣ a, b, c

40.0%

40
42.5%

20

p

p

Kraus (2, 3, p)
ℓ∣c

−3

(12b)
(p = 3: cube!)

10.0%
12.5%

10.0%

Tier I: (5, 5, 3)
BVY at ℓ ∣ a
(auto-split)

Tier I: (5, 5, 3)
BVY at ℓ ∣ b
(ε = (−3|ℓ))

10.0%

0
Tier II: (5, 5, 2)
BS at ℓ ∣ a
(ε = (2c|ℓ))

Figure 4: Local ℓ-adic three-tier Tate-unit and Frobenius rigidity hierarchy across generalized
Fermat–Beal Frey models (Certificates C09–C12). (a) Local GL2 (F5 ) Frobenius order spectrum
across primes ℓ ≡ 1 (mod 5) (5 < ℓ < 1000) for Tiers I and II. (b) Structural summary across
Tiers I, II, and III, explicitly recording the Tier III p = 3 cube obstruction (strictly {1}) versus
p ≥ 5 non-constant escape ({1, p}).
• Pure Init-only Lean 4.36.0 (lean/AllNPackedHarmonicTate.lean): Compiles cleanly under
lean -DwarningAsError=true with exit code 0, 0 warnings, 69 publicly audited theorems via
#print axioms (106 total constructive theorem declarations including 37 private helpers; full
log in data/lean_axioms_audit.txt), and 0 occurrences of sorryAx, Classical.choice, or
ofReduceBool.
• Zero-float exact-Q/Z certificate suite (src/verify_all_n_packed_exact.py): Certifies all 14/14 exact certificates (C01–C14) with AST self-audit AST_AUDIT = (0, 0, 0)
(float_literals = 0, ast_Div_nodes = 0, float_calls = 0), emitting data/certificates/
MANIFEST.json and data/verification_report.json with SHA-256 digests:
MANIFEST.json SHA-256 = 30bad6e3874ae949cf5194745052bb67cd18cea6fd6c73ee1570d9f903d008e5
verification_report.json SHA-256 = 9691dc865ff4e3e7a6700c687d87572f2be475700f654a78a60e9e0127600419

• Adversarial pytest (tests/test_all_n_packed_exact.py): 96/96 checks pass, verifying all 14
certificate hashes, AST purity, Lean axiom hygiene (69 audited theorems), exact star-configuration
dimensions n = 4, . . . , 10 and direct Hasse matrix ranks, |S| = 4 triples/quads/quints for
p = 3, . . . , 19, F×
p energy lower bounds, both Poonen–Schaefer–Stoll solutions, the p = 3 Tier III
cube obstruction, and p ≥ 5 both-orders witnesses.

8

Open Problems
(n−3)

Open Problem 8.1 (Complementary Unimodular Hasse-Evaluation Minor for In
(An−1 )).
(n−3)
Theorem 1.1(a) establishes full-ideal equality spank (Bn ) = In
(An−1 )k of dimension (n − 1)2 for
all n ≥ 4 and every field k via the star-configuration theorem of Geramita–Harbourne–Migliore–
Nagel [5]. Exhibiting an explicit closed-form complementary unimodular Hasse-evaluation minor of
size 2n−2
− (n − 1)2 directly in the monomial basis (certified in C01 for n ∈ {4, 5}) remains open
n
for general n ≥ 6.
Open Problem 8.2 (Quadratic S-Unit Sumset Expansion at |S| ≥ 5 and Sharp Scaling in p).
Theorem 1.4 resolves |S| = 4 unconditionally with C4 (p) = O(p2 ) and shows via A = F×
p that any
bound on the full group OS∗ λ must grow at least as Ω(p). Does E+ (A) ≤ C|S| (p)|A|2 hold for every
finite S ⊂ P1 (Fp ) and every p > |S| − 2, or does a genuine super-quadratic S-unit family emerge at
|S| = 5? Independently, can the O(p2 ) dependence in C4 (p) be sharpened to the optimal Θ(p) on
OS∗ λ , or to O(1) on subsets intersecting each F×
p -coset in at most one element?
19


Table 1: Honest Trust Boundary for lean/AllNPackedHarmonicTate.lean (Lean 4.36.0, Init-only,
69 audited theorems).
Result Layer

Formally Certified in Lean 4.36.0

Proved in LaTeX / Checked in Exact
Python

Theorem 1.1 (Bn , δq ,
ϕq , cofactor)

All-n marginals, weight, surplus, properties
of the closed-form formula deltaClosed
(max 2NBM (n), N = q ∓ 1 bounds), universal
ϕq superadditivity, step indicator ineq., tower
slope, final arithmetic steps (Wronskian
contradiction, cofactor bound)
Exact values of [X n+1 ](1 + X + X 2 )n − 1 for
(3)
n = 4..8 and cubic refutation; I7 (A5 ),
(3)
I8 (A3 ), and boundary-diagonal invariants
j(λ) = 1728 Z-identity, p = 3 deg-0 merge,
triple/quad/quint counts, universal p-adic
valuation rigidity, H ≤ 3(|S| − 2) arithmetic,
H = 3 identity, C4 (p) < 605,000p2 , F×
p lower
bound
All 21 Weierstrass, splitness, and
Tate-denominator Z-identities; p = 3 cube
degeneration; PSS solutions
(2213459, 1414, 65) & (15312283, 9262, 113) +
ℓ = 113; parametrization (z 3 , −z 2 ); p = 3
ℓ = 7, 13 obstruction; (5, 11) & (7, 29)
witnesses

Equivalence of deltaClosed to Lemma 2.1’s
max-formula (prose + C02, n = 4..20);
unimodular detZ = +1 & Sn -involution
(n = 4..8, C01); star-configuration equality [5];
K q -independence hypothesis

Theorem 1.2 (Star
(3)
(3)
dim., I7 , I8 ,
diag.)
Theorems 1.3–1.4
(|S| = 4 planarity &
energy)

Theorem 1.5 (Local
Frey Tiers I–III &
PSS)

Regularity of L =
xi on R/J (s) [5]; direct
Hasse-evaluation matrix ranks and
u1 -filtrations (C04, C13)

P

Logarithmic-numerator fiber analysis,
Wronskian nonvanishing, Mason–Stothers
H ≤ 2 reduction; exhaustive planarity for
p = 3..19 (C05–C08, C14)
Tate uniformization over Qℓ [9],
unramifiedness under p | vℓ (∆), Hensel lifting
in Zℓ , Chebotarev density; exact local lifts
across ℓ < 1000 (C09–C12)

Table 2: Cryptographic ledger of the 14 zero-float exact-Q/Z v2 certificates (src/verify_all_n_
packed_exact.py).
ID

SHA-256 Prefix

Certified Scope

C01

0c0b3ed928c907f0

C02

093f5cac81d729e4

C03

56f4a2d19f8b618f

C04

dc4351fc28e8c5ad

C05

c4978b12c4f64ccd

C06
C07

2176d96b780951ac
3883c0a4fb90ae08

C08

b86a766c3886abe5

C09
C10
C11
C12

d17c262b1d3ade19
0b57fe40ccfd582e
d462115e7843e456
68c19cf03e6e5a28

C13

0eb9c9d432cd6c7b

C14

2e8f27681fe5d326

All-n Bn upper-triangular detZ = +1 & Sn -involution (n = 4..8); full ideal
(n = 4, 5, 6)
All-n marginals cn , closed-form δq (n = 4..20), ϕq superadditivity, k = 2 tower
slope n − 2
All-n Fermat eliminations N ∈ {q − 1, q + 1} (n = 4..20) & 6-term valid
q ∈ {25, 27}
(3)
(3)
Exact Q ranks & u1 -filtration: I7 (A5 ) (53 ), I8 (A3 ) (32 , unimod. basis,
q = 9), diag.
Exhaustive |S| = 4 K p -planarity across p ∈ {3, 5, 7}, all λ: 18 vs. 12 harmonic
bifurcation
Logarithmic-derivative j(λ) = 1728 checks across p ∈ {3, 5, 7, 11}
Height-≤ 2 coupled systems (12 at p = 3, 4 at p = 5; N3 (3) = 60 ordered), p-adic
rigidity, H = 3
O(p2 ) bound C4 (p) < 605,000 p2 , ordered p = 3 budget (2,400,103), F3 (t)
benchmarks
Tier I BVY (p, p, 3) local lifts (ℓ < 1000): total GL2 rigidity at ℓ | a, b
Tier II BS (p, p, 2) local lifts (ℓ < 1000): {1, 2} at p = 3; {1, 2, p, 2p} for p ≥ 5
Tier II primitive Aap + Bbp = Ccp local lifts across 4 families (p = 3, 5)
Tier III Kraus (2, 3, p): PSS 2007 solutions + ℓ = 113; p = 3 strictly {1}; p ≥ 5
{1, p} witnesses
Exact star-config. dims [X n+1 ](1 + X + X 2 )n − 1 (n = 4..10), Hasse matrices,
cofactor bound
Complete |S| = 4 (triples, quads, quints) for p = 3..19 & exact F×
p energy lower
bound

20


Open Problem 8.3 (Global Level-Lowering Applications of Tier I Local GL2 (Fp ) Rigidity). For
the Bennett–Vatsal–Yazdani (p, p, 3) Frey curve (Theorem 1.5(a)), every minimal multiplicative
prime ℓ | ab (ℓ ≡ 1 (mod p), ℓ ∤ 6p) locks the entire local GL2 (Fp ) Frobenius conjugacy class purely
as a function of ℓ, independent of (a, b, c). Can this local lock be integrated with Ribet level lowering
and Hecke eigenvalue congruences aℓ (f ) ≡ ±(ℓ + 1) (mod p) for weight-2 newforms f ∈ S2 (Γ0 (N ))
to simplify elimination of newform candidates at prescribed auxiliary primes ℓ ≡ 1 (mod p)?

References
[1] M. A. Bennett and C. M. Skinner. Ternary Diophantine equations via Galois representations
and modular forms. Canadian Journal of Mathematics, 56(1):23–54, 2004.
[2] M. A. Bennett, V. Vatsal, and S. Yazdani. Ternary Diophantine equations of signature (p, p, 3).
Compositio Mathematica, 140(6):1399–1416, 2004.
[3] W. D. Brownawell and D. W. Masser. Vanishing sums in function fields. Mathematical
Proceedings of the Cambridge Philosophical Society, 100(3):427–434, 1986.
[4] H. Derksen and D. W. Masser. Linear equations over multiplicative groups, recurrences, and
mixing I. Proceedings of the London Mathematical Society, 104(6):1045–1083, 2012.
[5] A. V. Geramita, B. Harbourne, J. Migliore, and U. Nagel. Matroid configurations and symbolic
powers of their ideals. Transactions of the American Mathematical Society, 369(10):7049–7066,
2017.
[6] P. Koymans and C. Pagano. On the equation x + y = 1 in finitely generated groups in positive
characteristic. arXiv:1610.08377, 2016.
[7] R. C. Mason. Diophantine Equations over Function Fields, volume 96 of London Mathematical
Society Lecture Note Series. Cambridge University Press, 1984.
[8] B. Poonen, E. F. Schaefer, and M. Stoll. Twists of X(7) and primitive solutions to x2 + y 3 = z 7 .
Duke Mathematical Journal, 137(1):103–158, 2007.
[9] J. H. Silverman. The Arithmetic of Elliptic Curves, volume 106 of Graduate Texts in Mathematics.
Springer, 2nd edition, 2009.
[10] S. A. Stepanov. The number of points of a hyperelliptic curve over a finite prime field. Izvestiya
Akademii Nauk SSSR. Seriya Matematicheskaya, 33:1171–1181, 1969.
[11] J. F. Voloch. Diagonal equations over function fields. Boletim da Sociedade Brasileira de
Matemática, 16(2):29–39, 1985.
[12] J. F. Voloch. The equation ax + by = 1 in characteristic p. Journal of Number Theory,
71(2):214–219, 1998.

21
