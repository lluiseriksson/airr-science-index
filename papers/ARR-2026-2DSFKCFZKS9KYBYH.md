# Walsh-Hadamard Diagonalization over F_p, Exact Modular Haemers Minrank, and Exponential Lovasz-Theta Separation for Mod-p Hamming Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2DSFKCFZKS9KYBYH/](https://airr.science/papers/ARR-2026-2DSFKCFZKS9KYBYH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2DSFKCFZKS9KYBYH/ARR-2026-2DSFKCFZKS9KYBYH-v2.pdf](https://airr.science/papers/ARR-2026-2DSFKCFZKS9KYBYH/ARR-2026-2DSFKCFZKS9KYBYH-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2DSFKCFZKS9KYBYH` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** Mathematics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.67/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262dsfkcfzks9kybyh.v2](https://n2t.net/ark:/77985/a1arr20262dsfkcfzks9kybyh.v2)

## How to Cite

> Lluis Eriksson (2026). Walsh-Hadamard Diagonalization over F_p, Exact Modular Haemers Minrank, and Exponential Lovasz-Theta Separation for Mod-p Hamming Graphs. AIRR.SCIENCE, ARR-2026-2DSFKCFZKS9KYBYH (v2). https://airr.science/papers/ARR-2026-2DSFKCFZKS9KYBYH/

```bibtex
@article{arr_2026_2dsfkcfzks9kybyh,
  author  = {Lluis Eriksson},
  title   = {{Walsh-Hadamard Diagonalization over F_p, Exact Modular Haemers Minrank, and Exponential Lovasz-Theta Separation for Mod-p Hamming Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2DSFKCFZKS9KYBYH (v2)},
  url     = {https://airr.science/papers/ARR-2026-2DSFKCFZKS9KYBYH/},
}
```

## Abstract

Upgrades ARR-2026-2DSFKCFZKS9KYBYH v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/ModPHammingCapacity.lean, 15/15 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_mod_p_hamming_capacity.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-2DSFKCFZKS9KYBYH v2 [Combinatorics] · 2026-12-05

Walsh–Hadamard Diagonalization over Fp, Exact
Modular Haemers Minrank, and Exponential
Lovász-Theta Separation for Mod-p Hamming Graphs
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 5, 2026

Abstract
For an odd prime p and integer n ≥ 1, let Gn,p be the mod-p Hamming Cayley graph
on Fn2 in which distinct vertices x, y ∈ Fn2 are adjacent if and only if dH (x, y) ≡ 0 (mod p).
We determine the exact Shannon capacity Θ(Gn,p ), exact Fp -Haemers minrank RFp (Gn,p ),
and exact independence number α(Gn,p ) for every odd prime p ≥ 3 and every dimension
n ≡ 0, −1 (mod p) (i.e., both n = mp and n = mp − 1 for every m ≥ 1), while establishing
an explicit non-asymptotic exponential separation from the Lovász theta function ϑ(Gn,p ).
Our main results, backed by a standalone zero-import, zero-Classical.choice Lean 4.36.0
formalization of 15 public theorems (2 zero-axiom, 1 using [propext], 12 using [propext,
Quot.sound]) and a 100%-live zero-float Python suite (AST (0,0,0), 8/8 tests passing pytest
-W error), are:
1. Formalized Finite-Graph Haemers Rank Bound over Arbitrary Fields: We
mechanize strong-product supermultiplicativity, Kronecker-product fitting preservation,
linear independence of fitting-matrix rows, and constructive Schur-complement rank
elimination (linearly indep fitting bound) proving |S| ≤ d for every independent set S
whenever a fitting matrix over an abstract field FieldOps F admits a rank-d factorization
(and unconditionally over Z/pZ for Gn,p via our zero-hypothesis Lean proof of Fermat’s
Little Theorem). Combined with Fekete’s lemma and Kronecker rank multiplicativity
(cited in prose), this establishes α(G) ≤ Θ(G) ≤ RF (G).
2. Walsh–Hadamard Diagonalization over Fp and Exact Modular Rank: Since
p is odd, the Walsh–Hadamard matrix Hn is invertible over Fp (Hn2 = 2n I, orthog(n,p)
onality mechanized in Lean) and diagonalizes the Fermat fitting matrix Mxy
=
p−1
p
p
1 − dH (x, y)
∈ Fp . Using t − 1 = −(1 − t) in Fp [t], we prove that every Walsh
eigenvalue of weight k ≥ p vanishes identically, while weights 0 ≤ k ≤ min(n, p − 1)
obey a periodic Lucas polynomial law fbp (k; n) mod p. For p | n, antipodal invariance
forces all odd-weight eigenvalues to vanish; for p ∤ n, we uncover sporadic non-divisible
modular rank drops on explicit residue classes for p ∈ {7, 11, 13} (certified by full
2n -point Fp FWHT up to N = 65536 and exact modular evaluation).
3. True-Twin Isomorphism and Exact Five-Term Capacity Collapse for n = mp
and n = mp − 1: We prove and mechanize the exact graph isomorphism Gmp,p ∼
=
Gmp−1,p ⊠ K2 . Pairing the antipodal rank ceiling with the even-weight independent
code Ep−1 = {x ∈ Fmp
: |x| even, |x| ≤ p − 1} and its twin projection collapses five
2

1


invariants to exact equality for every odd prime p ≥ 3 and every m ≥ 1:

(p−1)/2 
X

mp
α(Gmp,p ) = Θ(Gmp,p ) = RFp (Gmp,p ) = rankFp M (mp,p) =
,
2j
j=0

α(Gmp−1,p ) = Θ(Gmp−1,p ) = RFp (Gmp−1,p ) = rankFp M (mp−1,p)

p−1 
X
mp − 1
=
= Θ(Gmp,p ).
k
k=0

As direct corollaries, every even-weight eigenvalue fbp (2j; mp) is nonzero modulo p and
Zp (p − 1) = ∅ holds for every odd prime p.
4. Explicit Non-Asymptotic Exponential ϑ Separation and Mod-12 Phase Law:
For every odd prime p ≥ 3 and every n ≥ 1, exact Krawtchouk eigenvalues and Lovász
vertex-transitive duality (after certifying λ̄min
lower
 < 0)πyield the explicit finite-n
Pp−1 
bound ϑ(Gn,p ) ≥ ϑLB (Gn,p ) ≥ 1+ 1−cosn ( πp ) secn ( 2p
) versus Θ(Gn,p ) ≤ k=0 nk =
Op (np−1 ). At p = 3, we derive λ̄min (G3m,3 ) = −2·36q+r−1 (m = 4q +r), distinguish the
first crossover (n = 32 and n = 33, both with exact Θ = 529 < 599.647 ≤ ϑLB , followed
by temporary mod-12 dips at n ∈ {34, . . . , 40, 47, 48}) from permanent separation,
and certify end-to-end in Lean 4 (exact p3 all n ge 49 separation) that ϑLB (Gn,3 ) >
1 + n + n2 ≥ rankF3 (M (n,3) ) ≥ Θ(Gn,3 ) holds for every integer n ≥ 49.

1

Introduction

The Shannon capacity of a finite simple graph G, introduced by Shannon [13] as the zero-error
capacity of a discrete memoryless channel, is defined by
Θ(G) := sup α G⊠k

1/k

= lim α G⊠k
k→∞

k≥1

1/k

,

where G⊠k denotes the k-fold strong graph product and α(·) is the independence number.
Determining Θ(G) is notoriously difficult: even Θ(C7 ) remains open despite intensive work [11].
Two landmark algebraic upper bounds control Θ(G) from above.
√ Lovász [9] introduced the

semidefinite theta function ϑ(G) (establishing Θ(C5 ) = ϑ(C5 ) = 5 and Θ(KG(n, k)) = n−1
k−1 ;
see also Delsarte [4] and Schrijver [12] for its equivalence to the Delsarte linear programming bound
on association schemes). Almost simultaneously, Haemers [7, 8] introduced the minrank bound
RF (G) over any field F, proving Θ(G) ≤ RF (G) and refuting Lovász’s conjecture that Θ = ϑ by
showing that the complement S of the 27-vertex Schläfli graph (srg(27, 10, 1, 5), whose adjacency
matrix A satisfies rankR (A − I) = 7 via the multiplicity-20 eigenvalue 1, whereas the Schläfli
graph S = srg(27, 16, 10, 8) itself has Θ(S) = ϑ(S) = 3) obeys Θ(S) ≤ RR (S) ≤ 7 < 9 = ϑ(S).
Building on the modular polynomial rank method of Frankl and Wilson [6] (and the survey
of Deza and Frankl [5], as well as Babai–Frankl [2], Peeters [10], Codenotti–Gerace–Resta [3],
and Wigderson–Zuiddam [14]), Alon [1] used modular polynomial rank bounds over Fp on
Johnson-scheme intersection graphs to separate the Shannon capacity of a disjoint union from
the sum of capacities and to exhibit strong gaps between modular rank bounds and ϑ.
In this work, we analyze the full binary hypercube analogue: the mod-p Hamming Cayley
graph Gn,p on Fn2 (adjacent iff dH (x, y) ≡ 0 (mod p) for an odd prime p). Unlike fixed-weight
Johnson slices, the full hypercube Fn2 admits a direct invertible Walsh–Hadamard diagonalization
over Fp itself (because 2n ̸≡ 0 (mod p)). This yields four results:
 An exact generating-function proof via tp − 1 = −(1 − t)p ∈ Fp [t] giving the exact Fp -rank
of the Fermat fitting matrix M (n,p) for all n ≥ 1 and all odd primes p, exposing both
systematic antipodal rank halving when p | n and sporadic non-divisible Lucas rank drops
on explicit residue classes at p ∈ {7, 11, 13}.

2


 An exact true-twin graph isomorphism Gmp,p ∼
= Gmp−1,p ⊠ K2 (mechanized in Lean 4) that,
paired with the antipodal Walsh bound and the even-weight code Ep−1 , collapses all five
invariants α = Θ = RFp = rankFp (M ) across both residue classes n = mp and n = mp − 1,
while proving Zp (p − 1) = ∅ for every odd prime p.
 A closed-form real Krawtchouk spectral
analysis establishing the explicit finite-n lower

π
bound ϑ(Gn,p ) ≥ 1 + 1 − cosn ( πp ) secn ( 2p
) for every odd prime p ≥ 3 and every n ≥ 1
(with a direct comparison to the Delsarte–Krawtchouk LP), together with an exact mod-12
phase law at p = 3 certifying the first crossovers at n = 32, 33, all temporary dips in [34, 48],
and permanent strict separation for every integer n ≥ 49 end-to-end in Lean 4.36.0.
 A complete standalone zero-import, zero-Classical.choice Lean 4.36.0 formalization (15
public theorems) and 100%-live zero-float Python suite (AST (0,0,0), 8/8 live tests) matching
every table and threshold 1:1.

2

Strong-Product Supermultiplicativity and Haemers Minrank

For two finite simple undirected graphs G = (V, EG ) and H = (W, EH ), their strong product
G ⊠ H has vertex set V × W with distinct (u1 , u2 ) ̸= (v1 , v2 ) adjacent iff (u1 = v1 or u1 ∼G v1 )
and (u2 = v2 or u2 ∼H v2 ). Given any field F, a matrix M ∈ FV ×V fits G if Mvv ̸= 0 for all
v ∈ V and Muv = 0 for all distinct non-adjacent pairs u ̸∼G v. P
A matrix M ∈ FV ×V has rank at
most d if and only if it admits a rank-d factorization Muv = dj=1 Luj Rjv with L ∈ FV ×d and
R ∈ Fd×V . The Haemers minrank over F is RF (G) := min{rankF (M ) : M ∈ FV ×V fits G}.
Theorem 2.1 (Supermultiplicativity and Haemers rank theorem [13, 7]). Let G, H be finite
simple graphs and F an arbitrary field.
1. If I ⊆ V (G) and J ⊆ V (H) are independent sets, then I × J is independent in G ⊠ H;
hence α(G ⊠ H) ≥ α(G) α(H) and Θ(G) = limk→∞ α(G⊠k )1/k exists.
2. If M ∈ FV ×V fits G and N ∈ FW ×W fits H, then M ⊗ N fits G ⊠ H. Moreover, for every
−1 M )
independent set S ⊆ V (G), the normalized submatrix (Muu
uv u,v∈S is the identity matrix
δuv , the rows {Mv,· : v ∈ S} are linearly independent over F, and whenever M admits a
rank-d factorization over F, |S| ≤ d. Consequently, α(G⊠k ) ≤ rankF (M ⊗k ) = rankF (M )k
for all k ≥ 1, whence
α(G) ≤ Θ(G) ≤ RF (G) ≤ rankF (M ).
Proof. (1) If (u1 , u2 ), (v1 , v2 ) ∈ I × J were adjacent in G ⊠ H, then at least one coordinate would
be distinct, say u1 ̸= v1 ; strong-product adjacency would then force u1 ∼G v1 , contradicting
independence of I (mechanized with 0 axioms in Lean theorem strong product supermultiplicative).
Fekete’s lemma (classical, cited in prose) then yields existence of Θ(G).
(2) For (v, w) ∈ V × W , (M ⊗ N )(v,w),(v,w) = Mvv Nww ̸= 0 since F has no zero divisors; for
distinct non-adjacent (u1 , u2 ) ̸∼G⊠H (v1 , v2 ), at least one coordinate is distinct and non-adjacent,
giving (M ⊗ N )(u1 ,u2 ),(v1 ,v2 ) = 0 (mechanized with 0 axioms over FieldOps F in kronecker fits
−1 M
strong product). For any independent set S ⊆ V (G), Muu
uv = δuv for all u, v ∈ S, immediately
implying linear independence of the rows {Mv,· : v ∈ S} (mechanized in fitting diagonal
rows linearly independent).
P
To prove |S| ≤ d directly from a rank-d factorization Muv = dj=1 Luj Rjv , we induct on d.
If d = 0, the empty sum is 0, contradicting Muu ̸= 0 if S ̸= ∅. For d + 1 and S = {u0 } ∪ S ′ , since
Mu0 u0 ̸= 0, there exists an index j0 with Lu0 j0 ̸= 0. Setting cu := −Luj0 L−1
u0 j0 and eliminating
column j0 via L′uj := Luj + cu Lu0 j (j ̸= j0 ) leaves
X
L′uj Rjv = Muv + cu Mu0 v = Muv
for all u, v ∈ S ′ ,
j̸=j0

3


because u0 ∈
/ S ′ and S is independent so Mu0 v = 0. The induction hypothesis gives |S ′ | ≤ d,
hence |S| ≤ d+1 (mechanized over arbitrary FieldOps F in linearly indep fitting bound). Iterating
Kronecker products and applying Kronecker rank multiplicativity rankF (M ⊗k ) = rankF (M )k
(classical linear algebra) gives α(G⊠k ) ≤ rankF (M )k , and taking k-th roots yields Θ(G) ≤
rankF (M ).

3

Walsh–Hadamard Diagonalization over Fp , Twin Isomorphism,
and Exact Capacity Collapse

Fix an odd prime p ≥ 3 and n ≥ 1. For x ∈ Fn2 , write |x| for its Hamming weight, dH (x, y) =
|x ⊕ y|, and x̄ = 1 ⊕ x for its antipodal complement. Define the 2n × 2n Fermat matrix M (n,p)
over Fp by
(n,p)
:= 1 − dH (x, y)p−1 ∈ Fp ,
Mxy


P
and the Krawtchouk polynomials Kr (k; n) := [tr ] (1 + t)n−k (1 − t)k = rj=0 (−1)j kj n−k
r−j .
Theorem 3.1 (Walsh–Hadamard Fp -diagonalization, twin isomorphism, and exact capacity
collapse). Let p ≥ 3 be an odd prime and n ≥ 1.
1. (Unconditional Fermat fitting and Fp -diagonalization.) M (n,p) fits
 Gn,p over Fp . Because
2n ̸≡ 0 (mod p), the Walsh–Hadamard matrix Hn = (−1)⟨u,v⟩ u,v∈Fn satisfies Hn2 = 2n I
2

(hence is invertible over Fp ) and diagonalizes M (n,p) with eigenvalues depending only on
k = |u| (multiplicity nk ):
fbp (k; n) ≡

X

Kr (k; n)

(mod p).

0≤r≤n
p|r

2. ((1 − t)p -annihilation and Lucas eigenvalue law.) For every k ≥ p, fbp (k; n) ≡ 0 (mod p)
identically. For 0 ≤ k ≤ min(n, p − 1),
min(n−k, p−1−k) 


n−k
(−1)j 2n−k−j
j

X

fbp (k; n) ≡

j=0

(mod p).

Consequently,
rankFp M (n,p)


X

=

0≤k≤min(n,p−1)
fbp (k;n)̸≡0 (mod p)

 
p−1  
X
n
n
≤
,
k
k
k=0

and for n ≥ p the vanishing weight set Zp (n) := {0 ≤ k ≤ p − 1 : fbp (k; n) ≡ 0 (mod p)}
depends only on n mod p.
3. (True-twin isomorphism, antipodal vanishing, and exact five-term collapse for n = mp and
n = mp − 1.) Whenever p | n (writing n = mp with m ≥ 1):
(a) True-twin isomorphism: Gmp,p ∼
= Gmp−1,p ⊠ K2 via the bijection φ(u, 0) = (0, u) and
mp−1
φ(u, 1) = (1, ū) (for u ∈ F2
).
(mp,p)

(b) Antipodal vanishing: Mx̄,y

(mp,p)

= Mx,y

4

and fbp (k; mp) ≡ 0 (mod p) for every odd k.


(c) Five-term capacity collapse on two residue classes: Pairing the antipodal rank ceiling
with the even-weight independent code Ep−1 := {x ∈ Fmp
2 : |x| even, |x| ≤ p − 1} and
its twin projection Bp−1 := π1 (φ−1 (Ep−1 )) ⊆ Fmp−1
collapses
all five invariants to
2
exact equality for every m ≥ 1:
α(Gmp,p ) = Θ(Gmp,p ) = RFp (Gmp,p ) = rankFp M

(mp,p)


(p−1)/2 

=

X
j=0

α(Gmp−1,p ) = Θ(Gmp−1,p ) = RFp (Gmp−1,p ) = rankFp M

p−1 
X
mp − 1
=
= Θ(Gmp,p ).
k

(mp−1,p)


mp
,
2j


k=0

As direct corollaries of this sandwich, every even-weight Walsh eigenvalue fbp (2j; mp)
(0 ≤ 2j ≤ p − 1) is nonzero modulo p, and Zp (p − 1) = ∅ holds for every odd prime p.
4. (Exact p = 3 formula and sporadic non-divisible drops for p ∈ {7, 11, 13}.) For p = 3 and
every n ≥ 2,
(


1 + n2
if 3 | n (exact Θ(Gn,3 )),
(n,3)

rankF3 M
=
n
1+n+ 2
if 3 ∤ n (exact Θ(Gn,3 ) for n ≡ 2 (mod 3)).
For p = 5, Z5 (r) = ∅ for all r ̸≡ 0 (mod 5). Beginning at p = 7, sporadic non-divisible
modular rank drops occur on explicit residue
classes: at p = 7 and n ≡ 3 (mod 7),

k = 4 ∈ Z7 (3) reduces rankF7 (M (n,7) ) by n4 (e.g., from 848 to 638 at n = 10); at p = 11,

Z11 (3) = {6} and Z11 (4) = Z11 (6) = {8} (e.g., reducing rankF11 (M (14,11) ) by 14
6 = 3003);
and at p = 13, Z13 (3) = Z13 (7) = {9} and Z13 (4) = {6} (e.g., reducing rankF13 (M (16,13) )
by 16
9 = 11440).
Proof. (1) By Fermat’s Little Theorem (proved unconditionally in Lean theorem fermat little
(n,p)
pow mod prime), Mxx
= 1 − 0 = 1 ̸= 0, while x ̸∼ y ⇐⇒ p ∤ dH (x, y) =⇒ dH (x, y)p−1 ≡
(n,p)
(n,p)
1 =⇒ Mxy = 0 (Lean theorem mod p fermat matrix fits graph). Because Mxy = fp (x ⊕ y)
with fp (w) := 1 − |w|p−1 ∈ Fp , M (n,p) is a Cayley matrix on Fn2 . For any u ∈ Fn2 , the Walsh
vector χu (x) = (−1)⟨u,x⟩ ∈ {±1} ⊂ Fp satisfies
X
X

M (n,p) χu (x) =
fp (w)(−1)⟨u,x⊕w⟩ = χu (x)
fp (w)(−1)⟨u,w⟩ .
w∈Fn
2

w∈Fn
2

Because Hn2 = 2n I (mechanized over Fn2 in Lean theorem walsh hadamard orthogonality) and 2 ̸≡ 0
bp (u) =
(mod
matrix Hn is invertible over Fp , so Hn M (n,p) Hn−1 is diagonal with
P p), the
P entries f⟨u,w⟩
⟨u,w⟩
(−1)
. Grouping w of weight r by j = | supp(u) ∩ supp(w)| yields |w|=r (−1)
=


Pp||w|
r
k n−k
j
j=0 (−1) j r−j = Kr (k; n) for |u| = k, proving (1).
Pn
r
(2) For fixed 0 ≤ k ≤ n, consider Qk (t) := (1 + t)n−k (1 − t)k =
r=0 Kr (k; n)t ∈
Fp [t]. Reducing Qk (t) modulo tp − 1 folds every tr to tr mod p , so [t0 ] Qk (t) mod (tp − 1) =
P
p
p
p
b
p|r Kr (k; n) = fp (k; n) ∈ Fp . In characteristic p, t − 1 = (t − 1) = −(1 − t) (as p is odd).
Hence for every k ≥ p, (1 − t)p | Qk (t), forcing Qk (t) ≡ 0 (mod tp − 1) and fbp (k; n) ≡ 0 (mod p).
For 0 ≤ k ≤ min(n, p − 1), substituting 1 + t = 2 − (1 − t) gives
Qk (t) =

n−k
X
j=0


n − k n−k−j
2
(−1)j (1 − t)k+j .
j

Every term with k +j ≥ p vanishes modulo tp −1, while every surviving term has degree k +j < p
and contributes only its constant term [t0 ](1 − t)k+j = 1. Summing over 0 ≤ j ≤ min(n − k, p −
5


1 − k) proves the formula. Since Hn M (n,p) Hn−1 is diagonal, rankFp (M (n,p) ) is the exact count of
Pp−1−k n−k
j p−1−k−j mod p;
nonzero diagonal entries. Factoring out 2n−p+1 ∈ F×
p leaves
j=0
j (−1) 2

by Lucas’s theorem, for j < p, n−k
mod p depends only on (n − k) mod p, so Zp (n) is periodic
j
modulo p for n ≥ p.
(3) Assume n = mp with m ≥ 1. (a) Define φ : Fmp−1
× F2 → Fmp
by φ(u, 0) = (0, u)
2
2
and φ(u, 1) = (1, ū). Clearly φ is a bijection. For distinct (u, a) ̸= (v, b): if a = b, then
dH (φ(u, a), φ(v, a)) = dH (u, v) (complementation preserves Hamming distance), so adjacency
matches u ∼Gmp−1,p v. If a ̸= b, then dH (φ(u, 0), φ(v, 1)) = 1 + dH (u, v̄) = 1 + ((mp − 1) −
dH (u, v)) = mp − dH (u, v), which is divisible by p iff p | dH (u, v), i.e., u = v or u ∼Gmp−1,p v.
Hence φ is a graph isomorphism Gmp,p ∼
= Gmp−1,p ⊠ K2 (mechanized in Lean theorem mod p twin
isomorphism).
(b) For all x, y ∈ Fmp
2 , dH (x̄, y) = mp − dH (x, y) ≡ −dH (x, y) (mod p). Since p − 1 is
even, dH (x̄, y)p−1 ≡ dH (x, y)p−1 (mod p) (Lean theorem antipodal complement invariance mod p),
so fp (w̄) = fp (w). Reindexing w 7→ w̄ in the Walsh transform yields fbp (u) = (−1)|u| fbp (u)
(mod p); for odd |u|, 2fbp (u) ≡ 0 (mod p) forces fbp (u) ≡ 0 (mod p) (mechanized on the
full Walsh transform over Fn2 in Lean theorem antipodal odd walsh character vanishes). Hence
P(p−1)/2 mp
rankFp (M (mp,p) ) ≤ j=0
2j .
(c) Consider Ep−1 = {x ∈ Fmp
2 : |x| even, |x| ≤ p − 1}. Since mp ≥ p > p − 1, |Ep−1 | =
P(p−1)/2 mp
j=0
2j . For any distinct x, y ∈ Ep−1 , dH (x, y) = |x| + |y| − 2|x ∩ y| is even and satisfies
0 < dH (x, y) ≤ 2p − 2 < 2p; since the only positive multiple of p below 2p is the odd integer p,
p ∤ dH (x, y), proving Ep−1 is independent in Gmp,p (mechanized directly via IsIndepSet in Lean
theorem even weight code is independent mod p). By Theorem 2.1,
(p−1)/2 

X
j=0

mp
2j


= |Ep−1 | ≤ α(Gmp,p ) ≤ Θ(Gmp,p )

≤ RFp (Gmp,p ) ≤ rankFp M

(mp,p)


(p−1)/2 

≤

X
j=0


mp
,
2j

collapsing all five invariants for Gmp,p and forcing fbp (2j; mp) ̸≡ 0 (mod p) for all 0 ≤ 2j ≤ p − 1.
Now, since Gmp,p ∼
= Gmp−1,p ⊠ K2 , for any independent set I of Gmp−1,p ⊠ K2 its firstcoordinate projection π1 (I) ⊆ Fmp−1
is injective (because (u, 0) ∼ (u, 1)) and independent
2
in Gmp−1,p ; thus Bp−1 := π1 (φ−1
(E
))is an independent
p−1


set of Gmp−1,p of size |Ep−1 |. By
mp−1
mp
mp−1
mp−1
Pascal’s identity, mp
=
and
=
+
for 1 ≤ j ≤ (p − 1)/2, summing
0
0
2j
2j−1
2j
P(p−1)/2 mp Pp−1 mp−1
to j=0
. Combining this with Theorem 3.1(2) gives
k=0
2j =
k

p−1 
X
mp − 1
k=0

k

= |Bp−1 | ≤ α(Gmp−1,p ) ≤ Θ(Gmp−1,p )

≤ RFp (Gmp−1,p ) ≤ rankFp M

(mp−1,p)


p−1 
X
mp − 1
≤
,
k
k=0

collapsing all five invariants for Gmp−1,p as well and forcing fbp (k; mp − 1) ̸≡ 0 (mod p) for every
0 ≤ k ≤ p − 1, i.e., Zp (p − 1) = ∅ for every odd prime p.
(4) For p = 3 and n ≥ 2: fb3 (2; n) ≡ 2n−2 ̸≡ 0; fb3 (1; n) ≡ 2n−2 (2 − (n − 1)) ≡ −n · 2n−2
(mod 3), which vanishes iff 3 | n; and fb3 (0; n) ≡ 2n−2 (2n2 + 2n + 1) (mod 3), which evaluates to
1, 2, 1 ̸≡ 0 (mod 3) for n ≡ 0, 1, 2 (mod 3). For p = 7, k = 4: factoring out 2n−6 gives 4 − 2(n −
4)+ n−4
≡ 4(n−3)2 (mod 7), whose unique root modulo 7 is the double root n ≡ 3 (mod 7). All
2
remaining residue classes 0 ≤ r < p for p ∈ {5, 7, 11, 13} are verified by exact modular evaluation
6


(fhat formula mod p, checked at n = p + r and n = 2p + r to confirm mod-p periodicity), and the
flagship instances (p, n) ∈ {(3, 2..12), (5, 4..12), (7, 6..12), (11, 11), (11, 14), (13, 13), (13, 16)} are
independently verified by full 2n -point Fp FWHT in Section 6.

4

Real Krawtchouk Spectrum, Explicit Lower Bound, and Exponential Lovász-Theta Separation

Theorem 4.1 (Exact real Krawtchouk spectrum and explicit exponential Lovász-ϑ separation).
Let p ≥ 3 be an odd prime and n ≥ 1, and let ωp := e2πi/p .

1. (Exact real eigenvalues.) The adjacency eigenvalues of Gn,p (multiplicity nk , 0 ≤ k ≤ n)
and its complement Gn,p (1 ≤ k ≤ n) are exact integers given by
p−1

λk (Gn,p ) =

1X
(1 + ωpj )n−k (1 − ωpj )k − 1,
p

p−1

λ̄k (Gn,p ) = −

j=0

1X
(1 + ωpj )n−k (1 − ωpj )k .
p
j=1

2. (Explicit non-asymptotic exponential Lovász-ϑ lower bound for every odd prime p.) For
every odd prime p ≥ 3 and every integer n ≥ 1, the complement degree satisfies d¯ ≥ n ≥ 1
and the minimum
eigenvalue satisfies
λ̄min := min1≤k≤n λ̄k < 0, with |λ̄k | ≤
n complement

p−1 n
p−1
π
π
n
¯
and d ≥ p 2 1 − cos ( p ) . Consequently, Lovász’s vertex-transitive
p 2 cos( 2p )
duality and ratio bound [9, Theorems 8–9] yield the explicit finite-n bound
 
 

d¯
n π
n π
sec
,
ϑ(Gn,p ) ≥ ϑLB (Gn,p ) := 1 +
≥ 1 + 1 − cos
p
2p
−λ̄min
whereas Θ(Gn,p ) ≤ RFp (Gn,p ) ≤

Pp−1

n
k=0 k


= Op (np−1 ).

3. (Exact mod-12 phase law, crossovers, dips, and permanent separation at p = 3.) For √
p=3
and every n ≥ 3, the universal bound specializes to ϑLB (Gn,3 ) ≥ 1+(2n −1)/3n/2 > (2/ 3)n .
Moreover, for every n = 3m ≥ 6 with m = 4q + r (r ∈ {0, 1, 2, 3}), the complement degree
is d¯ = 23 (23m − (−1)m ) and the exact minimum eigenvalue of G3m,3 is achieved at weight
k ∗ = 3m − r with closed-form value
λ̄min G3m,3


2
= − · 3(3m−r)/2 = −2 · 36q+r−1 ,
3

yielding ϑLB (G3m,3 ) = ϑLB (G3m−1,3 ) = 1 + (23m − (−1)m )/3(3m−r)/2 . Exact Z[ω] integer
arithmetic certifies:
 First crossover: ϑLB (Gn,3 ) > rankF3 (M (n,3) ) first occurs at n = 32 (Θ(G32,3 ) =
rankF3 = 529 < 599.647 ≤ ϑLB , exact Θ by Theorem 3.1(3c)), and first occurs within
the 3 | n family at n = 33 (Θ(G33,3 ) = 529 < 599.647 ≤ ϑLB );
 Temporary mod-12 dips: between n = 32 and n = 48, ϑLB ≤ rankF3 temporarily
recurs precisely at n ∈ {34, 35, 36, 37, 38, 39, 40, 47, 48} (among multiples of 3, at
n ∈ {36, 39, 48});
 Permanent crossover for all n ≥ 49: mechanized end-to-end in Lean 4 theorem exact p3
all n ge 49 separation, which combines exact Z[ω] certification at n = 49 (1329.826 >
1226) with the Z[ω] norm bound and induction for all n ≥ 50
 (exact p3 permanent
n
separation inequality) to prove ϑ(Gn,3 ) ≥ ϑLB (Gn,3 ) > 1+n+ 2 ≥ rankF3 (M (n,3) ) ≥
Θ(Gn,3 ) for every integer n ≥ 49.

7


Proof. (1) As in Theorem
3.1(1), the real Walsh–Hadamard characters diagonalize A(Gn,p ) with
P
eigenvalues λk = p|r Kr (k; n) − 1. By roots-of-unity multisection on (1 + t)n−k (1 − t)k =
Pn
r
r=0 Kr (k; n)t ,
p−1
X
1X
Kr (k; n) =
(1 + ωpj )n−k (1 − ωpj )k ,
p
p|r

j=0

giving λk . For k ≥ 1, the j = 0 term is 2n−k · 0k = 0, and A(Gn,p ) = J − I − A(Gn,p ) has
eigenvalues λ̄k = −1 − λk , yielding the stated formula.
(2) First we verify λ̄min < 0. Because p ≥ 3, 1 ̸≡ 0 (mod p), so every vertex of Gn,p
is adjacent to all n vertices at Hamming distance 1; hence d¯ ≥ n P
≥ 1. Since
A(Gn,p ) is

n
n
¯
symmetric with zero diagonal, its eigenvalues sum to tr(A(Gn,p )) = d + k=1 k λ̄k = 0, forcing
¯ n − 1) < 0.
λ̄min ≤ −d/(2
Next, for every 1 ≤ j ≤ p − 1, |1 + e2πij/p | = 2| cos(πj/p)| and |1 − e2πij/p | = 2| sin(πj/p)|.
1
Since j ∈ {1, . . . , p − 1} and p is odd, min( pj , 1 − pj ) ≥ p1 and | pj − 12 | ≥ 2p
, giving
|1 + ωpj |

 
 
π
π
< 2 cos
≤ 2 cos
p
2p

|1 − ωpj |

and


= 2 cos

j
1
− π
p 2


 
π
.
≤ 2 cos
2p

n
π
By the triangle inequality, |λ̄k | ≤ p−1
for all k ≥ 1, and
p 2 cos( 2p )

 
p−1
π
p−1 n 1X
p−1 n
2 −
2 1 − cosn
.
d¯ = 2n − 1 − λ0 =
(1 + ωpj )n ≥
p
p
p
p
j=1

Because Gn,p is vertex-transitive and λ̄min < 0, Lovász [9, Theorems 8–9] gives ϑ(Gn,p ) ≤
¯
2n (−λ̄min )
and ϑ(Gn,p ) = 2n /ϑ(Gn,p ) ≥ 1 + −λ̄d . Substituting the lower bound on d¯ and upper
¯ λ̄
d−
min

min

n
bound on −λ̄min cancels the common factor p−1
p 2 and yields the stated explicit finite-n lower
bound.
√
(3) At p = 3, cos(π/3) = 12 and sec(π/6) = 2/ 3, so part (2) gives ϑLB (Gn,3 ) ≥ 1 + (2n −
√
√
1)/3n/2 > (2/ 3)n for every n ≥ 1. Moreover, 1+ω3 = eiπ/3 and 1−ω3 = 3 e−iπ/6 . Specializing
to n = 3m ≥ 6 and writing k = 3m − g (0 ≤ g ≤ 3m − 1) gives


2 (3m−g)/2
(g − m)π
λ̄3m−g = − · 3
cos
.
3
2

Writing m = 4q + r with r ∈ {0, 1, 2, 3}, we have cos((g − m)π/2) = +1 iff g ≡ r (mod 4), and
cos((g − m)π/2) ∈ {0, −1} for all 0 ≤ g < r. Because 3(3m−g)/2 strictly decreases in g, the unique
minimum of λ̄3m−g occurs at g = r (k ∗ = 3m − r), giving λ̄min = − 23 · 3(3m−r)/2 = −2 · 36q+r−1
(as 3m − r = 12q + 2r is even), while d¯ = 23 (23m − (−1)m ). By the twin isomorphism G3m,3 ∼
=
G3m−1,3 ⊠ K2 (Theorem 3.1(3a)), G3m,3 is the 2-blowup of G3m−1,3 (each vertex duplicated into
non-adjacent twins, doubling both d¯ and λ̄min ), so ϑLB (G3m−1,3 ) = ϑLB (G3m,3 ).
In the Eisenstein ring Z[ω] (ω 2 + ω + 1 = 0), the algebraic norm N (a + bω) = a2 −
ab + b2 is multiplicative with N (1 + ω) = 1, N (1 − ω) = 3, and trace Tr(a + bω) = 2a − b
satisfies Tr(z)2 + 3b2 = 4N (z) =⇒ Tr(z)2 ≤ 4N (z). Hence 9 λ̄2k ≤ 4 · 3k ≤ 4 · 3n and
3d¯ ≥ 2 · 2n − 2 for every n ≥ 3 and 1 ≤ k ≤ n. Combined with the Lean 4 induction
3n (1 + n + n2 )2 < 4n for all n ≥ 50 (exact p3 permanent separation inequality) and exact Z[ω]
certification at n = 49 (exact p3 n32 n33 n49 separation), Lean 4 theorem
exact p3 all n ge 49

n
¯
separation proves λ̄min (Gn,3 ) < 0 and d + (−λ̄min ) > (1 + n + 2 )(−λ̄min ) for every integer
n ≥ 49.
Remark 4.2 (Comparison with the Delsarte–Krawtchouk linear programming bound). Since
Gn,p is a union of distance relations {r : 1 ≤ r ≤ n, p | r} in the binary Hamming association
8


Table 1: Complete Lucas vanishing-weight sets Zp (r) = {0 ≤ k < p : fbp (k; n) ≡ 0 (mod p)} for
n ≡ r (mod p) (n ≥ p) across p ∈ {3, 5, 7, 11, 13}, verified by exact modular formula evaluation
(fhat formula mod p, checked at n = p + r and n = 2p + r). Note that Zp (0) is always the full
odd set (antipodal halving) and Zp (p − 1) = ∅ holds for every odd prime p by Theorem 3.1(3c);
sporadic non-divisible drops are established on the listed residue classes for p ∈ {7, 11, 13}.
p

Zp (0) (antipodal, p | n)

Nonempty Zp (r) (r ̸= 0)

Sporadic rank drop

3
5
7
11
13

{1}
{1, 3}
{1, 3, 5}
{1, 3, 5, 7, 9}
{1, 3, 5, 7, 9, 11}

none
none
r = 3 : {4}
r = 3 : {6}, r ∈ {4, 6} : {8}
r ∈ {3, 7} : {9}, r = 4 : {6}

—
— 
− n4 

− n6 , − n8 
− n9 , − n6

Table 2: Flagship exact Fp full-2n FWHT rank verifications across all five primes p ∈
{3, 5, 7, 11, 13} (every individual Walsh eigenvalue matched against fhat formula mod p, and crosschecked against direct Fp Gaussian elimination for all 11 pairs with N ≤ 128 and explicit codes
Ep−1 , Bp−1 when p | n). Boldface highlights sporadic non-divisible modular rank drops.
(p, n) n mod p N = 2n
(3, 6)
(3, 9)
(5, 5)
(5, 10)
(7, 7)
(7, 10)
(11, 11)
(11, 14)
(13, 13)
(13, 16)

0
0
0
0
0
3
0
3
0
3

64
512
32
1024
128
1024
2048
16384
8192
65536

P

n
k


k<p

rankFp (M (n,p) )

22
46
31
386
127
848
2047
15914
8191
64839

Drop Phenomenon

16
6
37
9
16
15
256
130
64
63
638
210
1024
1023
12911
3003
4096
4095
53399 11440

antipodal (Θ = 16, Gauss + FWHT)
antipodal (Θ = 37, FWHT)
antipodal (Θ = 16, Gauss + FWHT)
antipodal (Θ = 256, FWHT)
antipodal (Θ = 64, Gauss
 + FWHT)
sporadic (k = 4, − 10
, FWHT)
4
antipodal (Θ = 1024, FWHT)

sporadic (k = 6, − 14
, FWHT)
6
antipodal (Θ = 4096, FWHT)

sporadic (k = 9, − 16
, FWHT)
9

scheme H(n, 2), Lovász’s ϑ(Gn,p ) coincides with the Delsarte linear programming bound [4, 12]:
(
n
X
ϑ(Gn,p ) = max 1 +
ar : ar = 0 whenever p | r,
r=1

1+

n
X
r=1

Kr (k; n)

ar
≥ 0 for all 0 ≤ k ≤ n
n

)

r

(where Schrijver’s refinement ϑ′ (Gn,p ) additionally imposes ar ≥ 0). Our unweighted eigenvalue
¯
ratio bound ϑLB (Gn,p ) = 1+ d/(−
λ̄min ) corresponds to the single-parameter uniform feasible dual
choice assigning equal weight to every non-edge p ∤ r. Consequently, ϑLB (Gn,p ) ≤ ϑ′ (Gn,p ) ≤
ϑ(Gn,p ), and the full Krawtchouk LP ϑ(Gn,p ) can exceed RFp (Gn,p ) at smaller dimensions n
than the unweighted threshold n = 32 certified here.

5

Exact Computations, Sporadic Drops, and Mod-12 Phase
Behavior

Tables 1–3 summarize our exact zero-float verifications, and Figure 1 illustrates the exponential
separation and modular rank drops. Every entry in Tables 1–3 and Figure 1 is recomputed live
by pytest -W error in < 2 s (zero floats, AST (0,0,0)).

9


Table 3: Exact Z[ω] integer-arithmetic certification of the mod-12 phase gap n − k ∗ , F3 -Haemers
¯
rank, and unweighted eigenvalue lower
 bound ϑLB = 1 + d/(−†λ̄min ) ≤ ϑ(Gn,3 ). Superscript
3m
∗ denotes exact Θ(G
(3 | n), and superscript denotes exact Θ(G3m−1,3 ) =
3m,3 ) = 1 + 2
Θ(G3m,3 ) via the twin isomorphism G3m,3 ∼
= G3m−1,3 ⊠ K2 . Boldface marks strict crossover
ϑLB > rankF3 (M ), first reached at n = 32, 33, dipping temporarily at n ∈ {34, . . . , 40, 47, 48},
and permanent for all n ≥ 49.
n n mod 12 n−k∗ rankF3
6
9
12
18
21
24
27
30
32
33
36

6

6
9
0
6
9
0
3
6
8
9
0

2
3
0
2
3
0
1
2
3
3
0

∗

ϑLB

Ratio Sep?

16
8.000 0.50×
37∗
20.000 0.54×
67∗
6.617 0.10×
154∗
40.954 0.27×
211∗ 107.546 0.51×
277∗
32.569 0.12×
352∗
85.184 0.24×
436∗ 225.492 0.52×
529† 599.647 1.13×
529∗ 599.647 1.13×
631∗ 178.376 0.28×

no
no
no
no
no
no
no
no
yes
yes
no

n n mod 12 n−k∗ rankF3
39
42
45
47
48
49
51
54
57
60

3
6
9
11
0
1
3
6
9
0

∗ Exact Θ(G

1
2
3
0
0
0
1
2
3
0

Ratio

Sep?

742
474.005 0.64×
862∗ 1262.347 1.46×
991∗ 3364.593 3.40×
1129†
997.620 0.88×
1129∗
997.620 0.88×
1226 1329.826 1.08×
1276∗ 2658.653 2.08×
1432∗ 7088.076 4.95×
1597∗ 18899.871 11.83×
1771∗ 5600.665 3.16×

no
yes
yes
no
no
yes
yes
yes
yes
yes

3m,3 ) (3 | n);

ϑLB

∗

† exact Θ(G

3m−1,3 ) via twin iso.

Formal Verification and Reproducibility

Our theorems and numerical tables are backed by two standalone, independently executable
verification artifacts. Classical background theorems cited in prose—Fekete’s lemma, Kronecker
rank multiplicativity rankF (M ⊗k ) = rankF (M )k , the polynomial-ring multisection identity in
Fp [t], and Lovász’s spectral duality [9, Theorems 8–9]—are explicitly delineated from the 15
theorems mechanized directly in Lean 4.36.0 (Table 4).
1. Standalone Lean 4.36.0 formalization (lean/ModPHammingCapacity.lean, toolchain
leanprover/lean4:v4.36.0, verbatim axiom log data/lean axioms audit.txt): compiles cleanly
under lean -DwarningAsError=true with 0 imports, 0 sorry, 0 warnings, and 0 uses of
Classical.choice. All 15 public theorems and their exact axioms are listed in Table 4.
2. 100%-live

zero-float Python verifier and pytest suite (src/verify mod p
hamming capacity.py, tests/test mod p hamming capacity.py, pinned report data/verification
report.json with sha256 16 = 6a8bb62245a0bbfa): passes automated AST audit with (0, 0, 0)
float literals, banned imports, or true-divisions. Executing pytest -W error recomputes live
in ≈ 1.9 s (8/8 passing): 11 direct Fp Gaussian eliminations (N ≤ 128), 31 full 2n -point Fp
FWHT transforms across all five primes p ∈ {3, 5, 7, 11, 13} up to N = 65536, the complete
Lucas vanishing table for p ∈ {3, 5, 7, 11, 13}, 6 explicit even-weight independent codes
Ep−1 paired with their 6 twin-projected codes Bp−1 , 4 exhaustive true-twin isomorphism
checks, and the exact Z[ω] integer spectrum for 3 ≤ n ≤ 60 (verifying the closed form
−2 · 36q+r−1 , exact twin spectral pairing, all temporary dips, and permanent separation),
asserting full dictionary equality live == pinned and exact 15-theorem Lean axiom-log
consistency.

References
[1] Noga Alon. The Shannon capacity of a union. Combinatorica, 18(3):301–310, 1998.
[2] László Babai and Peter Frankl. Linear Algebra Methods in Combinatorics. Department of
Computer Science, University of Chicago, 1992. Preliminary version 2.

10


(a) Exponential ϑLB vs. exact quadratic Θ(G3m,3 )

(b) Modular rank ratio rankFp (M )/

n = 57 (11.83×)

Teal: p | n antipodal

ϑLB (G3m,3 ) (solid, mod-12)


Θ(G3m,3 ) = 1 + 3m
(dashed)
2

Rank / poly ceiling

log10 (value)

4

n = 33 (1.13×)

3
2
1
0

1.00

P

k<p

n
k


Red∗ : sporadic p ∤ n
−3003
−210

0.75

−130
−63

−1023

0.50
0.25
0

6

12

18

24

30

36

42

48

54

(3, 6) (5, 10) (7, 7) (11, 11)(7, 10)∗(11, 14)∗

60

Dimension n = 3m

Figure 1: (a) Base-10 logarithm of the exact Z[ω] eigenvalue lower bound ϑLB
 (G3m,3 ) ≤ ϑ(G3m,3 )
(solid blue) versus exact quadratic Shannon capacity Θ(G3m,3 ) = 1 + 3m
(dashed orange) for
2
n = 3m ∈ [6, 60], displaying the exact mod-12 sawtooth phase law of Theorem 4.1(3), first
3 | n crossover at n = 33 (1.13×), temporary
dips at n ∈ {36, 39, 48}, and 11.83× separation
P
at n = 57. (b) Ratio rankFp (M (n,p) )/ k<p nk illustrating antipodal p | n halving (teal) and
sporadic non-divisible Lucas drops at (7, 10) (−210) and (11, 14) (−3003, red), all certified by
full Fp FWHT.
[3] Bruno Codenotti, Ivan Gerace, and Giovanni Resta. Some remarks on the Shannon capacity
of odd cycles. Ars Combinatoria, 66:243–257, 2003.
[4] Philippe Delsarte. An algebraic approach to the association schemes of coding theory.
Philips Research Reports Supplements, 10:vi+97, 1973.
[5] Michel Deza and Peter Frankl. Erdős–Ko–Rado theorem — 22 years later. SIAM Journal
on Algebraic and Discrete Methods, 4(4):419–431, 1983.
[6] Peter Frankl and Richard M. Wilson. Intersection theorems with geometric consequences.
Combinatorica, 1(4):357–368, 1981.
[7] Willem H. Haemers. On some problems of Lovász concerning the Shannon capacity of a
graph. IEEE Transactions on Information Theory, 25(2):231–232, 1979.
[8] Willem H. Haemers. An upper bound for the Shannon capacity of a graph. In Algebraic
Methods in Graph Theory, Vol. I, volume 25 of Colloquia Mathematica Societatis János
Bolyai, pages 267–272. North-Holland, Amsterdam, 1981.
[9] László Lovász. On the Shannon capacity of a graph. IEEE Transactions on Information
Theory, 25(1):1–7, 1979.
[10] René Peeters. Orthogonal representations over finite fields and the chromatic number of
graphs. Combinatorica, 16(3):417–431, 1996.
[11] Sven C. Polak and Alexander Schrijver. New lower bound on the Shannon capacity of C7
from circular graphs. Information Processing Letters, 143:37–40, 2019.
[12] Alexander Schrijver. A comparison of the Delsarte and Lovász bounds. IEEE Transactions
on Information Theory, 25(4):425–429, 1979.
[13] Claude E. Shannon. The zero error capacity of a noisy channel. IRE Transactions on
Information Theory, 2(3):8–19, 1956.
[14] Avi Wigderson and Jeroen Zuiddam. Asymptotic spectra: theory, applications and extensions. Monograph draft, Institute for Advanced Study, Princeton, 2023.

11


Table 4:

Complete 1:1 map of all 15 public theorems in standalone zero-import

lean/ModPHammingCapacity.lean (compiled under Lean 4.36.0 with -DwarningAsError=true, 0 sorry, 0

warnings, 0 Classical.choice) and their exact axiom sets from data/lean axioms audit.txt.
Lean 4 theorem (ModPHammingCapacity.*)

Paper claim

Exact axioms

strong product supermultiplicative
kronecker fits strong product
fitting diagonal rows linearly independent
linearly indep fitting bound
fermat little pow mod prime
mod p fermat matrix fits graph
haemers mod p indep bound
even weight code is independent mod p
mod p twin isomorphism
walsh hadamard orthogonality
antipodal complement invariance mod p
antipodal odd walsh character vanishes
exact p3 permanent separation inequality
exact p3 n32 n33 n49 separation
exact p3 all n ge 49 separation

Thm 2.1(1)
Thm 2.1(2)
Thm 2.1(2), row indep.
Thm 2.1(2), |S| ≤ d
Fermat’s Little Thm
Thm 3.1(1), Z/pZ fit
Thm 2.1(2)+3.1(1)
Thm 3.1(3c), IsIndepSet
Thm 3.1(3a), twin iso.
Thm 3.1(1), Hn2 = 2n I
Thm 3.1(3b), antipodal
Thm 3.1(3b), full FWHT
Thm 4.1(3), n ≥ 50
Thm 4.1(3), n = 32, 33, 49
Thm 4.1(3), all n ≥ 49

none
none
[propext]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]

12
