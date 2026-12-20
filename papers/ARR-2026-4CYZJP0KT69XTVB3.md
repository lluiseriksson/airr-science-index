# Unimodular Möbius Factorization, Exact Prime-Power vs. Composite F_q-Rank Dichotomy, Lucas Parity Jumps, and Real-Corank Laws for Mod-m Boolean Set-Intersection Matrices

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4CYZJP0KT69XTVB3/](https://airr.science/papers/ARR-2026-4CYZJP0KT69XTVB3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4CYZJP0KT69XTVB3/ARR-2026-4CYZJP0KT69XTVB3-v2.pdf](https://airr.science/papers/ARR-2026-4CYZJP0KT69XTVB3/ARR-2026-4CYZJP0KT69XTVB3-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4CYZJP0KT69XTVB3` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Mathematics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.43/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264cyzjp0kt69xtvb3.v2](https://n2t.net/ark:/77985/a1arr20264cyzjp0kt69xtvb3.v2)

## How to Cite

> Lluis Eriksson (2026). Unimodular Möbius Factorization, Exact Prime-Power vs. Composite F_q-Rank Dichotomy, Lucas Parity Jumps, and Real-Corank Laws for Mod-m Boolean Set-Intersection Matrices. AIRR.SCIENCE, ARR-2026-4CYZJP0KT69XTVB3 (v2). https://airr.science/papers/ARR-2026-4CYZJP0KT69XTVB3/

```bibtex
@article{arr_2026_4cyzjp0kt69xtvb3,
  author  = {Lluis Eriksson},
  title   = {{Unimodular Möbius Factorization, Exact Prime-Power vs. Composite F_q-Rank Dichotomy, Lucas Parity Jumps, and Real-Corank Laws for Mod-m Boolean Set-Intersection Matrices}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4CYZJP0KT69XTVB3 (v2)},
  url     = {https://airr.science/papers/ARR-2026-4CYZJP0KT69XTVB3/},
}
```

## Abstract

Upgrades ARR-2026-4CYZJP0KT69XTVB3 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/OV81_SetIntersectionRank.lean, 25/25 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_ov81_set_intersection.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-4CYZJP0KT69XTVB3 v2 [Combinatorics] · 2026-12-06

Unimodular Möbius Factorization, Exact Prime-Power vs.
Composite Fq -Rank Dichotomy, Lucas Parity Jumps, and
Real-Corank Laws for Mod-m Boolean Set-Intersection Matrices
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
n
n
For any n ≥ 0 and any subset D ⊆ {0, 1, . . . , n}, let In (D) ∈ {0, 1}2 ×2 denote the
Boolean set-intersection matrix indexed by subsets S, T ⊆ [n] with entry In (D)S,T =
1[|S ∩ T | ∈ D]. Specializing classical meet-semilattice Möbius inversion via the unimodular
subset-inclusion matrix ZA,S = 1[A ⊆ S] (det Z = 1)
congruence

Pyields the exact integral
In (D) = Z ⊤ diag(c|A| (D))Z over Z, where cj (D) = r∈D, r≤j (−1)j−r rj . This simultaneously determines the real rank, every finite-field rank rkFq , the determinant, the Sylvester
inertia, and the exact Smith normal form elementary divisors of In (D), yielding four main
theorems:
1. PSD rigidity (Theorem 2.1): among all 2n+1 Boolean matrices In (D) (n ≥ 1), In (D) is
positive semidefinite if and only if D ∈ {∅, {n}, {0, 1, . . . , n}}.
(a)

2. Even-vs.-odd real-corank dichotomy (Theorem 3.1): for periodic sets Dm = {r ≤ n : r ≡
(a)
a (mod m)} (m ≥ 2), every odd m ≥ 3 forces cj (Dm ) = 0 for all j ≡ m+2a (mod 2m)
via a sign-reversing involution, producing exponential real corank ≥ 2n /(2m) + o(2n ),
whereas every even m ≥ 2 has strictly polynomial real corank O(nJ0 (m)−1 ) governed by
an explicit (non-sharp) asymptotic non-vanishing threshold J0 (m) (with J0 (2) := 1 and
J0 (m) := max(1, ⌊ln(m − 2)/ ln(sec(π/m))⌋ + 1) for even m ≥ 4). For m ∈ {2, 3, 4, 5, 6},
exact all-n real ranks are determined completely.
3. Exact prime-power vs. composite Fq -rank dichotomy (Theorem 4.1): for any nonempty
proper periodic residue set S ⊊ Z/mZ of minimal period m0 ≥ 2 and any prime q,
e
(S)
rkFq (In (Dm )) is polynomial (O(nq −1 )) if and only if m0 = q e is a prime power of q,
and exponential (Θ(2n ) with explicit rational density) otherwise.
4. Exact mod-2pe Lucas parity jumps, p-adic Smith normal form, and real-vs.-Fp rank
lower-bound gap (Theorem 5.1): for every odd prime p, e ≥ 1, and 0 ≤ a < 2pe
Pe−1
(a)
i
e
j−a0 +⌊a/pe ⌋
(a0 = a mod pe =
i=0 di p ), every j ≥ p satisfies cj (D2pe ) ≡ (−1)
e
e
p
2j−(j mod p )−1 j mod
(mod p). Adding a single parity bit jumps rkFp from polya0
e

(0)

(0)

nomial Θ(np −1 ) at Dpe all the way to exact full rank 2n at D2pe , with asymptotic
Qe−1
density i=0 (p − di )/p for general a. We prove the universal p-adic SNF lower bound
(a)
vp (cj (Dp )) ≥ ⌊(j − 1)/(p − 1)⌋ (exact for p = 2, 3, alongside exact verified computational discoveries of sporadic extra valuation jumps for p = 5, 7) and quantify
the resulting exponential gap between the Mehlhorn–Schmidt real-rank lower bound
n − O(1) and the Fp -rank lower bound (p − 1) log2 n + Op (1) for fixed prime p as n → ∞.
The universal Möbius congruence, complete PSD rigidity classification, odd-modulus vanishing, exact m ∈ {2, 3, 4, 6} real-zero and p ∈ {2, 3} valuation laws, Lucas’s theorem, universal
prime-power collapse, and universal mod-2pe parity-jump law are machine-checked in a
standalone zero-import Lean 4.36.0 kernel (25 theorems, zero sorry) and cross-checked by a
zero-float Python verification suite.

1


1

Introduction

Set-intersection matrices lie at the intersection of extremal combinatorics, communication
complexity, and integral linear algebra. On any finite meet-semilattice, Wilf [15] and Lindström [7]
established determinant factorizations for functions of the meet S ∧ T via Möbius inversion,
and Lovász and Saks [8] systematically applied lattice Möbius factorizations to rank bounds in
communication complexity. For k-uniform hypergraphs, the inclusion and intersection matrices
Wt,k (n) were diagonalized over Z by Wilson [16], while polynomial-method rank bounds modulo
prime powers for restricted intersection problems trace back to Frankl and Wilson [4], Alon, Babai,
and Suzuki [1], Babai and Frankl [2], and Sgall [13], alongside the circuit-complexity separation
between prime-power and composite moduli established by Razborov [11], Smolensky [14],
Barrington, Beigel, and Rudich [3], and Grolmusz [5]. In communication complexity, the
(0)
Boolean disjointness matrix In ({0}) and modular inner-product matrices In (Dp ) serve as
canonical benchmarks comparing real rank, nonnegative rank, finite-field rank, and deterministic
communication complexity [10, 12, 6].
In this paper we study the full 2n × 2n Boolean set-intersection matrix
In (D)S,T := 1 |S ∩ T | ∈ D


(S, T ⊆ [n]),

for arbitrary D ⊆ {0, 1, . . . , n} (n ≥ 0), with primary focus on periodic modular families
(S)
(a)
({a})
Dm := {0 ≤ r ≤ n : r mod m ∈ S} and singleton residue classes Dm := Dm . Our starting
point is the specialization of meet-semilattice Möbius inversion [15, 7, 8] to the Boolean lattice
(P([n]), ∩) (Theorem 2.1(a)), which yields a single unimodular Z-congruence diagonalizing In (D)
simultaneously over Z, R, and every finite field Fq :
!

⊤

In (D) = Z diag c|A| (D) : A ⊆ [n] Z,


cj (D) :=

X
r∈D
r≤j

(−1)

j−r

j
,
r

where ZA,S = 1[A ⊆ S] is upper triangular with unit diagonal (det Z = 1). Because Z ∈ GL2n (Z),
every integral, real, and modular linear-algebraic invariant of In (D) reduces directly
to the
n
one-dimensional integer sequence (cj (D))0≤j≤n weighted by Pascal multiplicities j .
Building on this classical congruence foundation, we establish four sharp structural theorems:
• PSD rigidity (Theorem 2.1(b)): For every n ≥ 1, exactly 3 of the 2n+1 Boolean
matrices In (D) are positive semidefinite: D = ∅, D = {n}, and D = {0, 1, . . . , n}.
(a)

• Even-vs.-odd real-corank dichotomy (Theorem 3.1): Over R, In (Dm ) has exponential corank ≥ 2n /(2m) + o(2n ) for every odd m ≥ 3 (driven by a sign-reversing involution
at j ≡ m + 2a (mod 2m)), versus strictly polynomial corank O(nJ0 (m)−1 ) for every even
m ≥ 2 (driven by the unique dominant root ζ = −1). For m ∈ {2, 3, 4, 5, 6}, we prove
exact all-n real-rank formulas with zero sporadic zeros.
• Complete prime-power vs. composite Fq -rank dichotomy (Theorem 4.1): Working
P
e
bq e
in the quotient ring Fq [x]/(xm0 − 1) via the identity ((xu − 1)/(x − 1))q = u−1
b=0 x
(S)
proves that rkFq (In (Dm )) is polynomial if and only if the minimal period m0 of S is a
power of q, and exponential Θ(2n ) with an explicit rational asymptotic density otherwise.
• Exact mod-2pe Lucas parity jumps, p-adic SNF, and real-vs.-Fp rank lowerbound gap (Theorem 5.1): For every odd prime p, e ≥ 1, and 0 ≤ a < 2pe ,
e
Chinese remainder decomposition in Fp [x]/(x2p − 1) and Lucas’s theorem [9] deter(a)
(0)
mine cj (D2pe ) mod p in closed form for all j ≥ pe . In particular, passing from Dpe
(0)

e

to D2pe jumps rkFp from polynomial Θ(np −1 ) to exact full rank 2n for every n ≥ 0,
2


while ramification of (1 − ζp ) in Z[ζp ] bounds the p-adic Smith normal form exponents
(a)
(a)
vp (cj (Dp )) ≥ ⌊(j − 1)/(p − 1)⌋. Over Dp , this yields an exponential gap between the
Mehlhorn–Schmidt real-rank communication lower bound n − O(1) and the Fp -rank lower
bound (p − 1) log2 n + Op (1).
Notation. Throughout, [n] := {1, . . . , n} (with [0] := ∅), vp (x) denotes the p-adic valuation of
x ∈ Z \ {0} (vp (0) := +∞), and for integers a, b ≥ 0 we write a ⪯p b if every base-p digit of a is

at most the corresponding base-p digit of b. By Lucas’s theorem [9], p ∤ ab ⇐⇒ a ⪯p b.

2

Unimodular Möbius Congruence, Smith Normal Form, and
PSD Rigidity

Part (a) of the following theorem specializes classical meet-semilattice Möbius inversion [15, 7, 8]
to the Boolean intersection lattice (P([n]), ∩) for all n ≥ 0; part (b) establishes our complete
PSD rigidity classification for all n ≥ 1.
Theorem 2.1 (Unimodular Möbius factorization and PSD rigidity). Let n ≥ 0 and D ⊆
n
n
{0, 1, . . . , n}. Order the 2n subsets of [n] by nondecreasing cardinality, and let Z ∈ {0, 1}2 ×2
be the subset-inclusion matrix ZA,S := 1[A ⊆ S]. Define
cj (D) :=

X

(−1)

j−r

r∈D
r≤j

j
r

!

(0 ≤ j ≤ n).

(1)

(a) Integral congruence and invariants (all n ≥ 0): Z is upper triangular with all
diagonal entries 1 (hence Z ∈ GL2n (Z), with Z = [1] at n = 0), and
In (D) = Z ⊤ diag c|A| (D) : A ⊆ [n] Z


(2)

over Z.

Consequently, for every n ≥ 0:
!

rkR In (D) =


X
0≤j≤n
cj (D)̸=0

det In (D) =


n
Y

n
,
j

cj (D)( ) ,
n
j

rkFq In (D) =


X
0≤j≤n
q∤cj (D)



n+ , n− , n0 = 


!

(every prime q),

!

X

cj >0

j=0

n
j

!

!

n
n
n 
,
.
,
j
j
j
c <0
c =0
X

X

j

j

Furthermore, over Z, In (D) is equivalent to diag(c|A| (D)), so for every prime q its q
primary elementary divisors are precisely q vq (cj (D)) with multiplicity nj over all 0 ≤ j ≤ n

P
satisfying cj (D) ̸= 0 and vq (cj (D)) ≥ 1 (together with cj =0 nj zero diagonal entries in
SNF(In (D))).
(b) PSD rigidity (n ≥ 1): For every n ≥ 1, the symmetric matrix In (D) is positive
semidefinite (In (D) ⪰ 0) if and only if D ∈ {∅, {n}, {0, 1, . . . , n}}. (At the degenerate
boundary n = 0, {n} and {0, . . . , n} coincide, so both D = ∅ and D = {0} are PSD.)
Proof. (a) With subsets ordered by nondecreasing cardinality, A ⊆ S implies |A| ≤ |S| with
equality iff A = S, so Z is upper triangular with unit diagonal and det Z = 1 (including n = 0,
where P(∅) = {∅} and Z = [1]). For any S, T ⊆ [n], the (S, T )-entry of the right-hand side of (2)
is
!
|S∩T |
X
X
X |S ∩ T |
ZA,S c|A| (D) ZA,T =
c|A| (D) =
cj (D).
j
j=0
A⊆S∩T
A⊆[n]
3


By binomial inversion of (1), kj=0 kj cj (D) = 1[k ∈ D] for all 0 ≤ k ≤ n, proving (2). Since Z
is invertible over Z (and hence over R and every Fq ), congruence (2) preserves real rank, Fq -rank,
determinant, Sylvester inertia, and Smith normal form over Z; the q-adic elementary divisors of
a diagonal integer matrix are the prime-power factors of its nonzero diagonal entries counted
with multiplicity.
P
n
(b) From (2), every vector v ∈ R2 satisfies v ⊤ In (D)v = A⊆[n] c|A| (D) (Zv)2A . Explicitly, the


P

(A)

n

A-th column v (A) ∈ Z2 of Z −1 , defined by vS := (−1)|A|−|S| 1[S ⊆ A], satisfies (Zv (A) )B = δA,B
n
and hence (v (A) )⊤ In (D)v (A) = c|A| (D). Thus In (D) ⪰ 0 (indeed, even over Z2 ) iff cj (D) ≥ 0 for
every 0 ≤ j ≤ n. If D = ∅, all cj = 0; if D = {n}, cn = 1 and cj = 0 for j < n; if D = {0, . . . , n},
c0 = 1 and cj = 0 for j ≥ 1. Conversely, suppose n ≥ 1, D ̸= ∅, and cj (D) ≥ 0 for all 0 ≤ j ≤ n.
Let r0 := min(D) ∈ {0, . . . , n}.
≤ 1 − (r0 + 1) ≤ −1 < 0,
• If 1 ≤ r0 ≤ n − 1, then cr0 +1 (D) = 1[r0 + 1 ∈ D] − r0r+1
0
contradiction. Thus r0 ≥ 1 forces r0 = n, i.e., D = {n}.


• If r0 = 0, suppose
D ̸= {0, . . . , n} and let s := min({0, . . . , n} \ D) ≥ 1. Then cs (D) =
Ps−1
s
s−r
s
r=0 (−1)
r = (1 − 1) − 1 = −1 < 0, contradiction. Thus r0 = 0 forces D =
{0, . . . , n}.

3

Real-Rank Singularity Law and Even-vs.-Odd Modulus Dichotomy
(a)

We now specialize to periodic residue classes Dm := {0 ≤ r ≤ n : r ≡ a (mod m)} for m ≥ 2
(a)
and 0 ≤ a ≤ m − 1. Notice that cj (Dm ) depends only on (m, a, j) (independent of n ≥ j). By
discrete Fourier filtering over the m-th roots of unity ζm = e2πi/m ,
(a) 
cj Dm
=

j
r

(−1)

X

j−r

0≤r≤j
r≡a (mod m)

!

=

X
1 m−1
k
ζ −ka (ζm
− 1)j .
m k=0 m

(3)

For j ≥ 1, the k = 0 summand vanishes, while each 1 ≤ k ≤ m − 1 satisfies
k
ζm
− 1 = 2 sin

 πk 

m


exp iπ

k

m

+

1
.
2


(4)

Theorem 3.1 (Even-vs.-odd real-corank dichotomy and exact ranks for m ≤ 6). Let m ≥ 2
and 0 ≤ a ≤ m − 1.
(a)

(a) Odd modulus exponential corank: If m ≥ 3 is odd, then cj (Dm ) = 0 for every j ≥ 0
satisfying j ≡ m + 2a (mod 2m). Consequently,
corankR In (Dm ) ≥
(a) 

X
0≤j≤n
j≡m+2a (mod 2m)

n
j

!

=


 
2n
π n
.
+ O 2 cos 2m
2m

(5)

(b) Even modulus polynomial corank: Define the explicit (non-sharp) asymptotic nonvanishing threshold J0 (m) by
$

J0 (2) := 1,

J0 (m) := max 1,

(a)

ln(m − 2)
 +1
ln sec(π/m)
%

!

(even m ≥ 4).
(a)

Then cj (Dm ) ̸= 0 for every even m ≥ 2 and every integer j ≥ J0 (m) (explicitly, cj (D2 ) =
(−1)j−a 2j−1 ̸= 0 for all j ≥ 1). Consequently, every even m ≥ 2 has strictly polynomial
(a)
real corank corankR (In (Dm )) = O(nJ0 (m)−1 ).
4


(c) Exact all-n real ranks for m ∈ {2, 3, 4, 5, 6}: For every n ≥ 0 and every 0 ≤ a < m:
(a) 
rkR In (Dm
) = 2n −

a−1
X
j=0

(a) 
rkR In (Dm
) = 2n −

a−1
X
j=0

n
j

!

(m ∈ {2, 4, 6}),
!

n
−
j

X
a≤j≤n
j≡m+2a (mod 2m)

n
j

!

(m ∈ {3, 5}).

(0)

In particular, In (Dm ) has exact full real rank 2n for m ∈ {2, 4, 6} and all n ≥ 0.
Proof. (a) Suppose m ≥ 3 is odd and j ≡ m + 2a (mod 2m). Then j is odd and j ≡ 2a (mod m).
The involution r 7→ r′ :=
j −r on {0, . . . , j} satisfies r′ ≡ 2a − a = a (mod m) whenever r ≡ a
′
j
(mod m), preserves r′ = rj , and reverses sign: (−1)j−r = (−1)r = −(−1)j−r (as j is odd).
Note that r ̸= j − r because j is odd. Thus every summand in (3) pairs with its negative,
(a)
so cj (Dm ) = 0. For the binomial sum over j ≡ b (mod 2m), discrete Fourier inversion gives
P
n
1 P2m−1 −ℓb
n
ℓ
ℓ
j≡b (mod 2m) j = 2m
ℓ=0 ζ2m (1+ζ2m ) . Since |1+ζ2m | = 2 cos(πℓ/(2m)) ≤ 2 cos(π/(2m))
for every 1 ≤ ℓ ≤ 2m − 1, separating the ℓ = 0 term yields (5).
(0)
(1)
(a)
(b) For m = 2, c0 (D2 ) = 1, c0 (D2 ) = 0, and (3) gives cj (D2 ) = 12 (−1)a (−2)j =
(−1)j−a 2j−1 ̸= 0 for all j ≥ 1 = J0 (2). Now let m = 2ℓ ≥ 4 be even. The k = ℓ term in (3)
ℓ = −1, contributing (−1)a+j 2j of exact modulus 2j . Each of the remaining m − 2 ≥ 2
has ζm
k − 1| = 2 sin(πk/m) ≤ 2 cos(π/m). Hence
nonzero terms (k ∈ {1, . . . , m − 1} \ {ℓ}) has |ζm
j

(a)
m cj (Dm
) ≥ 2j − (m − 2) 2 cos(π/m)

>0

whenever (sec(π/m))j > m − 2, i.e., j > ln(m − 2)/ ln(sec(π/m)). Since every integer j ≥ J0 (m)
(a)
satisfies this strict inequality, cj (Dm ) ̸= 0 for all j ≥ J0 (m), so by Theorem 2.1(a) at most the
(a)
J0 (m) indices 0 ≤ j < J0 (m) can contribute to corankR (In (Dm )). (The bound J0 (m) is explicit
rather than sharp: for instance J0 (4) = 3 and J0 (6) = 10, whereas part (c) shows cj ̸= 0 for all
j ≥ a.)
(c) By Theorem 2.1(a) (valid for all n ≥ 0), it suffices to determine the exact zero set of

(a)
(a)
cj (Dm ). For 0 ≤ j < m, cj (Dm ) = (−1)j−a aj vanishes iff j < a. It therefore suffices to classify
all j ≥ m:
• m = 2: proved in part (b) (|cj | = 2j−1 > 0 for all j ≥ 1).
√
• m = 4: in (3), |4cj | ≥ 2j − 2( 2)j = 2j (1 − 21−j/2 ) > 0 for all j ≥ 3 (since 22j > 4 · 2j ),
and hence for all j ≥ 4.
√
√
• m = 6: the moduli of ζ6k −1 for k = 1, 2, 3, 4, 5 are 1, 3, 2, 3, 1, so |6cj | ≥ 2j −2·3j/2 −2 > 0
whenever (2j − 2)2 > 4 · 3j , which holds for every j ≥ 6 (base j = 6: 622 = 3844 > 2916 =
4 · 729, and inductively (2x − 2)2 = 4(x − 1)2 > 3(x − 2)2 for x = 2j ≥ 64).
• m = 3: equation (3) has only two nonzero terms (k = 1, 2), giving the exact closed form
(a) 

cj D3

=

π
2 j/2
3 cos
(5j − 4a)
3
6


(j ≥ 1),

(6)

which vanishes iff 5j − 4a ≡ 3 (mod 6) ⇐⇒ j ≡ 3 + 2a (mod 6). (Equivalently, pure
(a)
(a−1 mod 3)
Pascal recurrence yields cj+2 (D3 ) = −3 cj (D3
) for all j ≥ 1.)
• m = 5: the four nonzero terms (k = 1, 2, 3, 4) form two conjugate pairs with moduli
√
r1 = 2 cos(π/10) (k = 2, 3) and r2 = 2 cos(3π/10) (k = 1, 4). Using r1 /r2 = ϕ := (1+ 5)/2,
(3) gives
π

π

(a) 
5 cj D5 = 2r1j cos
(9j − 8a) + 2r2j cos
(7j − 4a) .
10
10
5


π
When j ̸≡ 5 + 2a (mod 10), the integer 9j − 8a ̸≡ 5 (mod 10), so | cos( 10
(9j − 8a))| ≥

sin(π/10) =
whenever

√

5−1
4

1
= 2ϕ
. Consequently, the first term strictly dominates the second

1
> 2r2j ⇐⇒ ϕj−1 > 2,
2ϕ
√
which holds for every j ≥ 3 (as ϕ2 = (3 + 5)/2 > 2), and in particular for every j ≥ 5.
(a)
Combining 0 ≤ j < 5 with j ≥ 5, cj (D5 ) = 0 ⇐⇒ j < a or j ≡ 5 + 2a (mod 10).
2r1j ·

4

Exact Prime-Power vs. Composite Fq -Rank Dichotomy

For any modulus m ≥ 2 and any nonempty proper subset S ⊊ Z/mZ, let m0 | m (m0 ≥ 2)
(S)
(S )
denote the minimal period of the indicator function 1S : Z/mZ → {0, 1}, so that Dm = Dm00
for S0 := S mod m0 ⊊ Z/m0 Z having no strictly smaller period.
Theorem 4.1 (Complete Fq -rank dichotomy for periodic set-intersection matrices). Let m ≥ 2,
let ∅ ⊊ S ⊊ Z/mZ have minimal period m0 ≥ 2, and let q be any prime. Write m0 = q e u with
e ≥ 0, u ≥ 1, and gcd(u, q) = 1.
(S)

(a) Prime-power collapse (u = 1, i.e., m0 = q e ): For every j ≥ q e , cj (Dm ) ≡ 0 (mod q),
so
!
e −1
qX

n
e
(S) 
rkFq In (Dm ) ≤
= O nq −1 .
(7)
j
j=0
For every singleton residue class S = {a} (0 ≤ a < q e ), Lucas’s theorem [9] gives the exact
all-n rank
!
X

n
e
(a) 
rkFq In (Dqe ) =
= Θ nq −1 .
(8)
j
a≤j≤min(n, q e −1)
a⪯q j
(S)

(b) Composite/coprime
exponential explosion (u ≥ 2): The sequence cj (Dm ) mod

q j≥qe is purely periodic of some minimal period T ≥ 1 dividing the multiplicative order of
e

x − 1 in the unit group Fq [x]/(((xu − 1)/(x − 1))q )

×

, and is not identically zero. Letting

(S)
ρm,S,q := |{j ∈ [q e , q e + T − 1] : q ∤ cj (Dm )}|/T ∈ [1/T, 1], we have the exact asymptotic

exponential rank
(S)
rkFq In (Dm
) = ρm,S,q + o(1) 2n = Θ(2n ).


(9)

Proof. Work in the quotient ring A := Fq [x]/(xm0 − 1) with S0 ⊊ Z/m0 Z of minimal period

P
m0 . Expanding (x − 1)j = jr=0 (−1)j−r rj xr shows that the coefficient of xa (0 ≤ a < m0 ) in
(a)

the canonical representative of (x − 1)j mod (xm0 − 1) is precisely cj (Dm0 ) mod q. Define the

P 0 −1
(S)
a := P
j
Fq -linear functional ℓS0 : A → Fq by ℓS0 m
a∈S0 βa ; then cj (Dm ) ≡ ℓS0 ((x−1) )
a=0 βa x
(mod q) for every j ≥ 0.
e
e
(a) If u = 1, then m0 = q e , so in Fq [x] we have xq − 1 = (x − 1)q . Hence (x − 1)j ≡ 0
e
(S)
(mod xq − 1) for every j ≥ q e , forcing cj (Dm ) ≡ 0 (mod q) for all j ≥ q e and proving (7). For

(a)
S = {a} and 0 ≤ j ≤ q e − 1, cj (Dqe ) = (−1)j−a aj is nonzero modulo q iff a ⪯q j by Lucas’s
theorem (note j = q e − 1 hasall base-q digits equal to q − 1, so a ⪯q (q e − 1) always holds,
making the leading term qen−1 always active), establishing (8).
(b) Suppose u ≥ 2 with gcd(u, q) = 1, and set g(x) := (xu − 1)/(x − 1) = 1 + x + · · · + xu−1 ∈
Fq [x]. Since g(1) = u ̸≡ 0 (mod q), g(x) is coprime to x − 1 in Fq [x]. In characteristic q,
e

e

e

xm0 − 1 = (xu − 1)q = (x − 1)q g(x)q ,
6


so the Chinese Remainder Theorem yields the ring isomorphism
A = Fq [x]/(xm0 − 1) ∼
= Fq [x]/ (x − 1)q

e


e

Ru := Fq [x]/ g(x)q .

× Ru ,


In the first factor, (x − 1)j = 0 for all j ≥ q e . In the finite ring Ru , x − 1 is invertible
(since gcd(x − 1, g(x)) = 1), so (x − 1)j is purely periodic in Ru for j ≥ 0 with period
T0 := ordRu× (x − 1) ≥ 1. Consequently, the image of (x − 1)j in A is purely periodic for all
j ≥ q e with period T0 , and hence so is the scalar sequence sj := ℓS0 ((x − 1)j ) with minimal
period T | T0 .
We claim that (sj )j≥qe is not identically zero. Suppose for contradiction that ℓS0 ((x−1)j ) = 0
for all j ≥ q e . Since x − 1 is a unit in Ru , the elements {(x − 1)j : j ≥ q e } generate the entire ideal
e
e
e
I := ((x − 1)q )/(xm0 − 1) ⊂ A as an Fq -subspace (as every xr · (x − 1)q = (1 + (x − 1))r (x − 1)q
is a linear combination of (x − 1)j for j ≥ q e ). Thus ℓS0 vanishes identically on I. In terms
P
of the reciprocal indicator polynomial PS∗0 (x) := a∈S0 xm0 −1−a (degree < m0 ), ℓS0 (f (x)) =
e
e
[xm0 −1 ](f (x)PS∗0 (x) mod (xm0 −1)). Vanishing of ℓS0 on I = ((x−1)q ) means (x−1)q PS∗0 (x) ≡ 0
e
(mod xm0 − 1), i.e., g(x)q | PS∗0 (x) in Fq [x]. Now observe the exact identity in Fq [x]:
e

e

g(x)q = (1 + x + · · · + xu−1 )q =

u−1
X

e

xbq .

b=0
e

u−1 bq
A polynomial PS∗0 (x) of degree < uq e is divisible by
if and only if PS∗0 (x) =
b=0 x
Pu−1 bqe
e
Q(x) b=0 x
with deg Q < q , which means its coefficients are periodic with period q e .
Thus S0 is periodic modulo q e < m0 , contradicting the minimality of m0 .
(S)
Hence at least one residue j0 ∈ [q e , q e + T − 1] has q ∤ cj0 (Dm ), so ρm,S,q ≥ 1/T > 0. By
P
Theorem 2.1(a) and the asymptotic identity 0≤j≤n, j≡r (mod T ) nj = (1/T + o(1))2n (valid for
every fixed T ≥ 1 and every r), summing over the ρm,S,q T active residues modulo T (with at
most q e initial terms altered) yields (9).

P

5

Exact Mod-2pe Lucas Parity Jumps, p-Adic SNF, and Realvs.-Fp Rank Lower-Bound Gap

When m = 2pe for an odd prime p, the Chinese Remainder decomposition of Theorem 4.1(b)
becomes completely explicit, producing an exact closed-form Lucas law for every residue a and
an extreme rank jump from polynomial to full rank 2n .
Theorem 5.1 (Mod-2pe Lucas parity jump, p-adic SNF, and real-vs.-Fp rank lower-bound gap).
Let p be an odd prime and e ≥ 1 (in parts (b) and (c), p may be any prime including p = 2).
(a) Exact mod-2pe Lucas law and jump to full rank (odd prime p, e ≥ 1): For
every 0 ≤ a < 2pe , write a = a0 + qa pe with 0 ≤ a0 < pe , qa ∈ {0, 1}, and base-p
P
i
e
expansion a0 = e−1
i=0 di p (0 ≤ di ≤ p − 1). Then for every integer j ≥ p , setting
e
e
j0 := j mod p ∈ {0, . . . , p − 1},
(a) 
cj D2pe ≡ (−1)j−a0 +qa 2 j−j0 −1

7

j0
a0

!

(mod p).

(10)


Consequently, for every n ≥ 0,











X

0≤j≤n
a0 ⪯p (j mod pe )
(a) 
rkFp In (D2pe ) =
X











pe ≤j≤n

a0 ⪯p

n
j

!

n
j

!

if 0 ≤ a < pe ,

if pe ≤ a < 2pe ,

(11)

(j mod pe )
(a)

e−1
Y p − di
rkFp In (D2pe )
=
.
lim
n
n→∞
2
p
i=0


(0)

(0)

In particular, at a = 0, In (D2pe ) has exact full rank rkFp (In (D2pe )) = 2n for every n ≥ 0,
(0)

e

jumping from polynomial rank Θ(np −1 ) at In (Dpe ).
(b) Universal p-adic Smith normal form growth (any prime p): For every prime p
(including p = 2), every 0 ≤ a < p, and every j ≥ 1, we prove analytically that
vp cj (Dp(a) ) ≥


j−1
,
p−1


(12)
(a)

with exact equality in (12) for every j ≥ 1 satisfying cj (Dp ) ̸= 0 when p = 2 (v2 = j − 1)
and when p = 3 (v3 = ⌊(j − 1)/2⌋). (Exact zero-float computations for 1 ≤ j ≤ 40
at a = 0 further discover sporadic strict inequalities for p ≥ 5, notably at p = 5: j ∈
{9, 10, 18, 29, 30, 38} with v5 (c9 ) = v5 (c10 ) = 3 > 2, and at p = 7: j ∈ {13, 14, 16, 27, 28}
with v7 (c13 ) = v7 (c14 ) = v7 (c16 ) = 3 > 2; see Proposition 6.1.)
(c) Exponential real-rank vs. Fp -rank lower-bound gap (any fixed prime p): Fix any
prime p and 0 ≤ a < p. There exists an explicit threshold N0 (p) ≥ a (with N0 (2) = 1,
(a)
N0 (3) = 2, N0 (5) = 4, and in general N0 (p) chosen so that cj (Dp ) ̸= 0 for all j ≥ N0 (p)
(a)
with j ̸≡ p + 2a (mod 2p)) such that rkR (In (Dp )) > 0 for all n ≥ N0 (p) (whereas rkR = 0
for n < a). As n → ∞ for fixed p, the finite-field rank lower bound on deterministic
(a)
communication complexity D(In (Dp )) ≤ n + 1 collapses logarithmically to
log2 rkFp In (Dp(a) ) = (p − 1) log2 n + Op (1),


whereas the nonnegative rank rk+ and the Mehlhorn–Schmidt real-rank lower bound [10]
satisfy
(


rk+ In (Dp(a) ) ≥ rkR In (Dp(a) ) =

2n − a
 n
2p−1
2p + op (1) 2

(p = 2, n ≥ 1),
(p ≥ 3),

and consequently


D In (Dp(a) ) ≥ log2 rkR In (Dp(a) ) = n − log2


2p 
+ op (1) = n − O(1),
2p − 1

with the asymptotic additive deficit bounded uniformly by log2 (6/5) < 0.264 bits for all
primes p.
e

e

e

e

Proof. (a) In Fp [x], x2p − 1 = (x − 1)p (x + 1)p . Because p is odd, e− (x) := 2−1 (1 − xp ) ∈
e
e
e
e
e
Fp [x] satisfies 1 − xp = −(x − 1)p ≡ 0 (mod (x − 1)p ) and 1 − xp ≡ 2 (mod (x + 1)p ),
e
so e− (x) is the exact CRT idempotent projecting onto Fp [x]/((x + 1)p ). For any j ≥ pe ,
8


e

e

(x − 1)j ≡ 0 (mod (x − 1)p ), so letting Rj (x) := (x − 1)j mod (x + 1)p (deg Rj < pe ), we have
e
in Fp [x]/(x2p − 1):
e

(x − 1)j ≡ e− (x)Rj (x) = 2−1 Rj (x) − 2−1 xp Rj (x).
(a)

e

Reading off the coefficient of xa = xa0 +qa p gives cj (D2pe ) ≡ (−1)qa 2−1 [xa0 ]Rj (x) (mod p).
P e −1 j 
j−k (x + 1)k in F [x]. Extracting
Set t := x + 1, so x − 1 = −2 + t and Rj (x) = pk=0
p
k (−2)


j−a0
[xa0 ] using kj ak0 = aj0 k−a
and
setting
u
:=
k
−
a
yields
0
0
!

j
(−2)j−a0
a0

[x ]Rj (x) =
a0

pe −1−a
X 0
u=0

!

j − a0
(−2)−u
u

in Fp .

By Lucas’s theorem, aj0 ≡ aj00 (mod p) (since a0 < pe ), which vanishes unless a0 ⪯p j0 . When
a0 ⪯p j0 , we have a0 ≤ j0 < pe , so (j − a0 ) mod p e = j0 − a0 ≤ pe − 1 − a0 ; since every u in the
0
0
sum satisfies u < pe , Lucas’s theorem gives j−a
(mod p), and the binomial theorem
≡ j0 −a
u
u
collapses the sum to


pe −1−a
X 0
u=0


!

j0 − a0
(−2)−u = (1 − 2−1 )j0 −a0 = 2−(j0 −a0 )
u

in Fp .

Multiplying by (−1)qa 2−1 aj00 (−2)j−a0 gives (10). (In lean/OV81_SetIntersectionRank.lean,
we also give a completely elementary inductive proof of (10) from the Pascal recurrence cj+1 (a) =
e
e
cj (a − 1) − cj (a), prime-power binomial divisibility p | pr , and Fermat’s little theorem 2p ≡ 2


(a)

(mod p).) Because 2 ̸≡ 0 (mod p), cj (D2pe ) ̸≡ 0 (mod p) iff a0 ⪯p j0 for all j ≥ pe (while for
(a)


j−a j

0 ≤ j < pe , cj (D2pe ) equals (−1)
a < pe and 0 if a ≥ pe ). The number of residues
a if
Q
j0 ∈ {0, . . . , pe − 1} satisfying a0 ⪯p j0 is e−1
i=0 (p − di ), yielding (11) via Theorem 2.1(a) for all

P
(0)
n ≥ 0. At a = 0, a0 = 0 ⪯p j0 holds for every j ≥ 0, so rkFp (In (D2pe )) = nj=0 nj = 2n .
(b) In the cyclotomic ring Z[ζp ], the ideal p := (1 − ζp ) is prime with pp−1 = (p), and every
k
ζp − 1 (1 ≤ k ≤ p − 1) is an associate of 1 − ζp , hence belongs to p. By (3), for every j ≥ 1,
p cj Dp(a) =


p−1
X

ζp−ka (ζpk − 1)j ∈ pj ∩ Z = p⌈j/(p−1)⌉ Z.

k=1
(a)

(a)

Dividing by p yields vp (cj (Dp )) ≥ ⌈j/(p−1)⌉−1 = ⌊(j −1)/(p−1)⌋. For p = 2, |cj (D2 )| = 2j−1
(a)
gives exact equality v2 = j − 1. For p = 3, equation (6) (or the recurrence cj+2 (D3 ) =
(a−1 mod 3)
−3 cj (D3
)) gives exact 3-adic valuation j/2 − 1 for even j and (j − 1)/2 for odd j
whenever j ̸≡ 3 + 2a (mod 6)—in both parities identically ⌊(j − 1)/2⌋.
(c) The Fp -rank asymptotic follows from Theorem 4.1(a). For rkR , Theorem 3.1(c) gives
(a)
rkR (In (D2 )) = 2n − a for p = 2 and n ≥ 1. For any fixed odd prime p ≥ 3, the dominant
conjugate pair k = (p ± 1)/2 in (3) has strictly largest modulus r1 = 2 cos(π/(2p)) and secondπ
largest modulus r2 = 2 cos(3π/(2p)) < r1 , with leading cosine cos( 2p
((2p − 1)j − 2(p − 1)a))
bounded away from zero by at least sin(π/(2p)) on all 2p − 1 residue classes j ̸≡ p + 2a (mod 2p).
Hence there is an explicit threshold N0 (p) ≥ a (for which 2r1j sin(π/(2p)) > (p − 3)r2j ) such that
(a)
cj (Dp ) ̸= 0 for every j ≥ N0 (p) with j ̸≡ p + 2a (mod 2p). By Theorem 2.1(a) and the Fourier
(a)
n
evaluation of binomial sums modulo 2p, rkR (In (Dp )) = ( 2p−1
2p + op (1))2 as n → ∞. Since
rk+ (M ) ≥ rkR (M ) and Mehlhorn–Schmidt [10] gives D(M ) ≥ log2 rkR (M ) for every Boolean
matrix M (while both log2 rkFp (M ) and log2 rkR (M ) lower-bound D(M ) ≤ n + 1), taking log2
(a)

2p
2p
yields D(In (Dp )) ≥ n − log2 ( 2p−1
) + op (1) = n − O(1) with 2p−1
≤ 65 for every odd prime
p.

9


6

Computational Verification Summary and Mechanized Lean
4.36.0 Proofs

Proposition 6.1 (Computational and mechanized verification summary). The universal algebraic
core of Sections 2–5 is formally proved in standalone Lean 4.36.0, and all finite tables, boundary
cases, and computational discoveries are independently cross-checked with zero floating-point
arithmetic:
(a) Standalone Lean 4.36.0 formalization (lean/OV81_SetIntersectionRank.lean, zero external imports, compiled with -DwarningAsError=true, zero sorryAx, zero custom axioms,
exact axiom audit in data/lean_axioms_audit.txt): formally proves 25 public theorems (23
universal all-n/all-j/all-p theorems plus 2 finite executable cross-checks), mapped 1:1 to
Sections 2–5 in Table 1.
(b) Zero-float Python verification suite (src/verify_ov81_set_intersection.py, AST audit
(0, 0, 0), digest prefix a1b8dad3b70401ba, output in data/verification_report.json, 6/6
live pytest -W error tests passed):
(a)

• Exact entrywise congruence (2) checked across all 40 full matrices In (Dm ) (20 pairs
(m, a) with m ∈ {2, 3, 4, 5, 6}, 0 ≤ a < m, for BOTH n = 4 (16 × 16) and n = 5
(32 × 32), totaling 25,600 entrywise integer identities), plus the n = 0 boundary check.
• Exact Fq -Gaussian elimination cross-checked against q∤cj nj on those 40 full matrices over q ∈ {2, 3, 5} (120 exact Fq -rank comparisons), plus 20 exact Q-Gaussian
elimination cross-checks at n = 4.
P


• Exhaustive PSD rigidity check across all 4,092 subsets D ⊆ {0, . . . , n} for 1 ≤ n ≤ 10.
• Exact real-zero census over all 16,929 triples (m, a, j) (2 ≤ m ≤ 20, 0 ≤ a < m,
0 ≤ j ≤ 80): zero sporadic zeros beyond j < a and odd-modulus j ≡ m+2a (mod 2m).
• Prime-power collapse, exact composite Fq -periods T and rational densities (Table 3),
1,700 exact mod-2pe Lucas checks across p ∈ {3, 5, 7, 11} (Table 2), and 604 nonzero
p-adic SNF valuation checks across all 0 ≤ a < p for p ∈ {2, 3, 5, 7}, 1 ≤ j ≤ 40
(confirming zero deviations for p = 2, 3 across all a, and discovering sporadic extra
valuation drops at a = 0 for p = 5: j ∈ {9, 10, 18, 29, 30, 38} and p = 7: j ∈
{13, 14, 16, 27, 28}).
Remark 6.2 (Scope of mechanization vs. analytic proofs). Table 1 details the exact boundary
between Lean-formalized theorems and analytic paper proofs. The Lean 4.36.0 kernel proves
universally (for all n, j, p, e) the Möbius factorization (2), the quadratic-form diagonal extraction
and complete PSD rigidity classification, odd-modulus vanishing, exact real-zero and valuation
laws for m ∈ {2, 3, 4, 6}, Lucas’s theorem, prime-power collapse, and the mod-2pe parity-jump
and full-rank laws. The remaining results—general even-modulus asymptotic threshold J0 (m)
and golden-ratio dominance at m = 5 (complex roots of unity), composite non-vanishing for
general u ≥ 2 (polynomial CRT in Fq [x]/(xm0 − 1)), general p-adic SNF lower bound for
p ≥ 5 (cyclotomic ramification in Z[ζp ]), and the asymptotic real-vs.-Fp rank gap—are proved
analytically in Sections 3–5.

7

Discussion and Open Directions

Three natural open problems arise from our framework:
1. Absence of sporadic real zeros for all m ≥ 2: Our zero-float census across all 16,929
(a)
triples (m, a, j) with 2 ≤ m ≤ 20 and 0 ≤ j ≤ 80 found zero sporadic zeros of cj (Dm )
10


Table 1: Exact 1:1 correspondence between paper results and the 25 standalone zero-import
Lean 4.36.0 theorems in lean/OV81_SetIntersectionRank.lean (zero sorry, zero warnings
under -DwarningAsError=true).
Paper result

Lean 4.36.0 theorem name(s)

Scope

Thm. 2.1(a)

Universal (∀n ≥ 0,
∀S, T, f )
Universal (∀n ≥ 1,
∀D, v)
Universal (∀ odd m,
∀a, j)
Universal (∀a, j,
exact zeros &
v2 , v3 values)

Thm. 5.1(a)

binom_inversion_universal, Z_upper_triangular_unit_diag,
mobius_congruence_universal
quad_form_eq_weighted_sum, quad_form_invCol_eq_cj,
psd_rigidity_classification
cjMod_pascal_recurrence, odd_modulus_involution_props,
odd_modulus_cj_zero_universal
mod2_cj_exact_universal, mod2_real_zeros_and_val_universal,
mod3_cj_recurrence_universal, mod3_real_zeros_and_val_universal,
even_m4_dominant, mod4_real_zeros_universal,
even_m6_dominant, mod6_real_zeros_universal
binom_lucas_mod_p, prime_pow_dvd_binom,
prime_power_cj_mod_p_zero, prime_power_periodic_collapse
mod2pe_lucas_universal, mod2pe_full_rank_nonzero_universal

Prop. 6.1

mobius_factorization_n4_m2_to_6, odd_real_zeros_m3_5_7_up_to_18

Thm. 2.1(b)
Thm. 3.1(a)
Thm. 3.1(b,c), 5.1(b)
(m ∈ {2, 3, 4, 6})

Thm. 4.1(a)

Universal (∀ prime p,
∀e ≥ 1, S, j ≥ pe )
Universal (∀ odd p,
∀e ≥ 1, a, j)
Finite kernel checks

(a )

(a)

Table 2: Exact Fp -rank parity jump from prime-power Dpe0 to composite D2pe at
n = 20 (220 = 1,048,576), illustrating Theorem 5.1(a). Every entry is reproduced in
data/verification_report.json.
(a )

(a)

pe

2pe

a

rkFp (I20 (Dpe0 ))

rkFp (I20 (D2pe ))

Asymptotic ρ

3
3
3
3
9
9
5
5
5
7
7
11

6
6
6
6
18
18
10
10
10
14
14
22

0
1
2
3
0
8
0
1
4
0
6
0

211
210
190
211
263,950
125,970
6,196
6,195
4,845
60,460
38,760
616,666

1,048,576
699,051
349,525
1,048,365
1,048,576
127,110
1,048,576
832,810
211,585
1,048,576
116,281
1,048,576

1
2/3
1/3
1
1
1/9
1
4/5
1/5
1
1/7
1

Jump regime
Full rank 220 (4,969×)
Exponential
Exponential
Corank 211
Full rank 220
Exact (p − d0 )(p − d1 )/p2
Full rank 220 (169×)
Exponential
Exponential
Full rank 220 (17.3×)
Exponential
Full rank 220

Table 3: Exact periodic Fq -rank parameters for composite/coprime moduli (m, q) at a = 0
(0)
(Theorem 4.1(b)): minimal period T of (cj (Dm ) mod q)j≥qe , active count per period, exact
(0)
asymptotic rank density ρm,{0},q , and exact rkFq (I20 (Dm )).
(0)

m

q

qe

u

Period T

Active /T

Exact ρ

rkFq (I20 (Dm ))

3
4
5
5
6
6
6
10
10
12
12
15
15

2
3
2
3
2
3
5
2
5
2
3
3
5

1
1
1
1
2
3
1
2
5
4
3
3
5

3
4
5
5
3
2
6
5
2
3
4
5
3

3
8
15
80
6
3
24
30
20
12
24
240
120

2/3
5/8
8/15
54/80
4/6
3/3
14/24
16/30
20/20
8/12
15/24
162/240
100/120

2/3
5/8
8/15
27/40
2/3
1
7/12
8/15
1
2/3
5/8
27/40
5/6

699,052
731,713
471,051
848,447
728,596
1,048,576
762,986
641,595
1,048,576
790,822
1,027,087
1,027,087
1,026,877

11


(a) Mod-3 vs. Mod-6 Parity Jump

(b) p-Adic SNF Exponents (p = 3, 5)

(0)

20

D6 : full rank 2n
(0)

log2 rkF3

(2)

10

D6

p = 3: exact ⌊(j − 1)/2⌋

vp (cj (Dp ))

10

15

8
6

(ρ = 1/3)

4

5

(0)
D3 : O(n2 ) (rk = 211)

2

p = 5 jumps (j = 9, 10, 18)

n
4

8

12

16

20

j
4
8
12
16
20
Real zeros cj = 0: p = 3 (j = 3, 9, 15, ◦), p = 5 (j = 5, 15, ⋄)
(0)

(0)

Figure 1: (a) Exact F3 -rank jump from polynomial O(n2 ) for In (D3 ) to full rank 2n for In (D6 )
(2)
and ρ = 1/3 for In (D6 ) (Theorem 5.1(a)). (b) Exact p-adic Smith normal form exponents
(0)
vp (cj (Dp )) for p = 3 (matching ⌊(j − 1)/2⌋ identically outside real zeros j = 3, 9, 15) and
p = 5 (outside real zeros j = 5, 15, showing sporadic jumps above ⌊(j − 1)/4⌋ at j = 9, 10, 18,
Theorem 5.1(b)).
beyond j < a and the odd-modulus involution family j ≡ m + 2a (mod 2m). Proving
the complete absence of sporadic zeros for all m ≥ 7 (sharpening the explicit non-sharp
threshold J0 (m) of Theorem 3.1(b) to j ≥ m) remains open.
2. Exact p-adic Smith normal form for p ≥ 5: While Theorem 5.1(b) proves the exact
p-adic SNF for p = 2, 3 and the universal lower bound ⌊(j − 1)/(p − 1)⌋ for all primes p,
characterizing the computationally discovered sporadic extra valuation jumps at p ≥ 5
(such as j ∈ {9, 10, 18, 29, 30, 38} for p = 5 at a = 0) in terms of p-adic logarithms of
cyclotomic units is an inviting arithmetic problem.
3. Extension to k-uniform Johnson-scheme matrices Wn,k (D): Combining Wilson’s
(S)
diagonal form [16] with our periodic Fq -rank dichotomy for Dm suggests an analogous


[n]
k−i
prime-power vs. composite threshold on [n]
k × k , where binomial weights j−i interact
with the periodic residue filter.

References
[1] Noga Alon, László Babai, and Hiroshi Suzuki. Multilinear polynomials and Frankl–RayChaudhuri–Wilson type intersection theorems. Journal of Combinatorial Theory, Series A,
58(2):165–180, 1991.
[2] László Babai and Péter Frankl. Linear Algebra Methods in Combinatorics. Department of
Computer Science, University of Chicago, preliminary version 2 edition, 1992.
[3] David A. Mix Barrington, Richard Beigel, and Steven Rudich. Representing Boolean
functions as polynomials modulo composite numbers. Computational Complexity, 4(4):367–
382, 1994.
[4] Péter Frankl and Richard M. Wilson. Intersection theorems with geometric consequences.
Combinatorica, 1(4):357–368, 1981.
[5] Vince Grolmusz. Superpolynomial size set-systems with restricted intersections mod 6 and
explicit Ramsey graphs. Combinatorica, 20(1):71–86, 2000.

12


[6] Eyal Kushilevitz and Noam Nisan. Communication Complexity. Cambridge University
Press, 1997.
[7] Bernt Lindström. Determinants on semilattices. Proceedings of the American Mathematical
Society, 20(1):207–208, 1969.
[8] László Lovász and Michael Saks. Communication complexity and combinatorial lattice
theory. Journal of Computer and System Sciences, 47(2):322–349, 1993. Preliminary version
in Proc. 29th IEEE FOCS (1988), 81–90.
[9] Édouard Lucas. Théorie des fonctions numériques simplement périodiques. American
Journal of Mathematics, 1(2–4):184–240, 289–321, 1878.
[10] Kurt Mehlhorn and Erik M. Schmidt. Las Vegas is better than determinism in VLSI and
distributed computing. In Proceedings of the 14th Annual ACM Symposium on Theory of
Computing (STOC), pages 330–337, 1982.
[11] Alexander A. Razborov. Lower bounds on the size of bounded depth circuits over a complete
basis with logical addition. Mathematical Notes of the Academy of Sciences of the USSR,
41(4):333–338, 1987.
[12] Alexander A. Razborov. On the distributional complexity of disjointness. Theoretical
Computer Science, 106(2):385–390, 1992.
[13] Jiří Sgall. Bounds on pairs of families with restricted intersections. Combinatorica, 19(4):555–
566, 1999.
[14] Roman Smolensky. Algebraic methods in the theory of lower bounds for Boolean circuit
complexity. In Proceedings of the 19th Annual ACM Symposium on Theory of Computing
(STOC), pages 77–82, 1987.
[15] Herbert S. Wilf. Hadamard determinants, Möbius functions, and the chromatic number of
a graph. Bulletin of the American Mathematical Society, 74(5):960–964, 1968.
[16] Richard M. Wilson. A diagonal form for the incidence matrices of t-subsets vs. k-subsets.
European Journal of Combinatorics, 11(6):609–615, 1990.

13
