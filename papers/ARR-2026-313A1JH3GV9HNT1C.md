# Multipartite Bosonic PPT Balls in D(Sym^k(C^d)): The Exact su(1,1) Pascal-Pieri Partial-Transpose Spectrum, Unconditional Factor-sqrt(2) Sandwich, Universal O(d-1) Condensate Quartic Law, and First-Order Silver-Ratio (1+sqrt(2)) Phase Transition

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-313A1JH3GV9HNT1C/](https://airr.science/papers/ARR-2026-313A1JH3GV9HNT1C/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-313A1JH3GV9HNT1C/ARR-2026-313A1JH3GV9HNT1C-v1.pdf](https://airr.science/papers/ARR-2026-313A1JH3GV9HNT1C/ARR-2026-313A1JH3GV9HNT1C-v1.pdf)
- **AIRR Identifier:** `ARR-2026-313A1JH3GV9HNT1C` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Representation Theory, Mathematical Physics
- **Keywords:** multipartite bosonic states, Sym^k(C^d), PPT ball, su(1,1) Lie algebra, Pascal-Pieri spectrum, Chu-Vandermonde identity, Gurvits-Barnum theorem, O(d-1) condensate, universal quartic law, Silver Ratio phase transition, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.57/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026313a1jh3gv9hnt1c.v1](https://n2t.net/ark:/77985/a1arr2026313a1jh3gv9hnt1c.v1)

## How to Cite

> Lluis Eriksson (2026). Multipartite Bosonic PPT Balls in D(Sym^k(C^d)): The Exact su(1,1) Pascal-Pieri Partial-Transpose Spectrum, Unconditional Factor-sqrt(2) Sandwich, Universal O(d-1) Condensate Quartic Law, and First-Order Silver-Ratio (1+sqrt(2)) Phase Transition. AIRR.SCIENCE, ARR-2026-313A1JH3GV9HNT1C (v1). https://airr.science/papers/ARR-2026-313A1JH3GV9HNT1C/

```bibtex
@article{arr_2026_313a1jh3gv9hnt1c,
  author  = {Lluis Eriksson},
  title   = {{Multipartite Bosonic PPT Balls in D(Sym^k(C^d)): The Exact su(1,1) Pascal-Pieri Partial-Transpose Spectrum, Unconditional Factor-sqrt(2) Sandwich, Universal O(d-1) Condensate Quartic Law, and First-Order Silver-Ratio (1+sqrt(2)) Phase Transition}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-313A1JH3GV9HNT1C (v1)},
  url     = {https://airr.science/papers/ARR-2026-313A1JH3GV9HNT1C/},
}
```

## Abstract

We establish the exact Hilbert-Schmidt geometry of positive-partial-transpose (PPT) balls around the maximally mixed state rho_iso = D_{k,d}^{-1} P_{Sym^k(C^d)} (D_{k,d} = C(k+d-1, d-1)) across all multipartite bosonic spaces D(Sym^k(C^d)) (d >= 2, k >= 2) and all bipartitions r|(k-r) (1 <= r <= floor(k/2)). First, using second-quantized bosonic pair-annihilation operators D = sum_i a_i^(A) a_i^(B) satisfying [D, D^dag] = (N_A + N_B + d)I, we prove C(k,r) P_{Sym^k(C^d)}^{T_A} = sum_{m=0}^r (m!)^{-2} (D^dag)^m D^m and deduce the exact universal Pascal-Pieri spectrum lambda_j = C(k+d-1, j)/C(k, r) with Weyl multiplicity dim V_{(k-r-j,0,...,0,-(r-j))} via two applications of Chu-Vandermonde, specializing at r=1 to P^{T_1} = (1/k)(I + B^dag B) with BB^dag = (k+d-2)I. Second, we prove an unconditional two-sided factor-sqrt(2) sandwich on R_PPT(D(Sym^k(C^d)); r) for all (d,k,r) and construct an explicit r-particle ker(D) condensate proving exact large-d saturation R_PPT = (C(k,r) D_{k,d})^{-1}(1 + O(r(k-r)/d)) for every bipartition. Third, for 1|(k-1) cuts, the one-parameter O(d-1) condensate yields a Fock-diagonal operator governed by the universal zero-quadratic quartic law P_{k,d}(w) = 2d(d-1)w^4 - 2d(dk-d-2k+1)w^3 - k(k-1)(dk-2k+2)w - k^2(k-1)^2 = 0 (unifying k=2 cubic and k>=3 quartic), strictly escaping ker(B) for all (d,k) != (2,2) with analytical rho_* > 0 for all d,k >= 2. Fourth, comparing this condensate against the 2-mode cat ceiling J_cat(k,1) = (k^2+1)/2 (k >= 3; 3 at k=2) uncovers a sharp first-order witness-family Silver-Ratio phase transition d_c^*(k) = (1+sqrt(2))k - (5+3*sqrt(2)) + O(1/k) with global uniqueness for large k and two-sided exact-Q certificates for all k=2..14. Backed by 16 AST-pure exact-Q/Z checks, 36 zero-import Lean 4.36.0 theorems, and 25/25 adversarial pytest.

## Full Text

AIRR.SCIENCE · ARR-2026-313A1JH3GV9HNT1C v1 [Mathematics] 10 Dec 2026

Multipartite Bosonic PPT Balls in D(Symk (Cd)): The
Exact su(1, 1) Pascal–Pieri
√ Partial-Transpose Spectrum,
Unconditional Factor- 2 Sandwich, Universal O(d − 1)
Condensate Quartic
√ Law, and First-Order Silver-Ratio
(1 + 2) Phase Transition
Lluis Eriksson
December 10, 2026
Abstract
We establish the exact Hilbert–Schmidt geometry of positive-partial-transpose
(PPT) balls

−1
around the maximally mixed state ρiso = Dk,d
PSymk (Cd ) (Dk,d = k+d−1
)
across
all
multipartite
d−1
k
d
bosonic spaces D(Sym (C )) (d ≥ 2, k ≥ 2) and all bipartitions r | (k − r) (1 ≤ r ≤ ⌊k/2⌋). First,
Pd−1 (A) (B)
using second-quantized bosonic annihilation operators D := i=0 ai ai satisfying the su(1, 1)
commutation law [D, D† ] = (NA + NB + d) I, we prove the exact universal operator identity
 
r
X
k
1
TA
PSym
=
(D† )m Dm
k (Cd )
2
r
(m!)
m=0
via a single-mode Chu–Vandermonde identity, and deduce in four lines (via a second Chu–
Vandermonde summation) the exact universal Pascal–Pieri partial-transpose spectrum λj =
 k
k+d−1
/ r with Weyl multiplicity dim V(k−r−j, 0,...,0, −(r−j)) (j = 0, . . . , r). At r = 1, this
j
T1
1
†
†
collapses to PSym
= (k + d − 2) ISymk−2 (Cd ) . Second, combining
k (Cd ) = k (I + B B) with BB

−1
the universal minimal eigenvalue λmin = kr
with rank-2 binomial cat witnesses yields an
√
unconditional two-sided factor- 2 sandwich on RPPT (D(Symk (Cd )); r) for all (d, k, r); moreover,
an explicit r-particle ker(D) condensate witness proves exact large-d asymptotic saturation across
every bipartition:

 r(k − r) 

1
RPPT D(Symk (Cd )); r = k
1+O
(d → ∞).
d
r Dk,d

Third, for 1 | (k − 1) cuts, the one-parameter O(d − 1)-invariant condensate |ψk,d (w)⟩ =
Pd−1
w
k−2
|0⟩|0k−1 ⟩ + √k−1
i⟩ yields a Fock-diagonal operator XS governed by the universal
i=1 |i⟩|0
zero-quadratic quartic law
Pk,d (w) := 2d(d − 1)w4 − 2d(dk − d − 2k + 1)w3 − k(k − 1)(dk − 2k + 2)w − k 2 (k − 1)2 = 0,
which factors at k = 2 into 2(w − 1)(d(d − 1)w3 + 2dw2 + 2dw + 2), strictly escapes ker(B) for
all (d, k) ̸= (2, 2), guarantees strict positivity ρ∗ > 0 analytically for all d, k ≥ 2, and matches
unconstrained global BFGS to 10−8 on tested cases. Fourth, comparing the O(d − 1) condensate
2
against the 2-mode cat family Jcat (k, 1) = k 2+1 (k ≥ 3; 3 at k = 2) uncovers a sharp first-order
√
witness phase transition in the (k, d) plane governed by the Silver Ratio δS = 1 + 2:
√
√
d∗c (k) = (1 + 2) k − (5 + 3 2) + O(k −1 ),
separating rank-2 cat dominance (d < d∗c (k)) from rank-d condensate dominance (d > d∗c (k),
saturating J → k 2 as d → ∞), while full-space global optimality of this two-phase envelope
remains open. All algebraic cores are certified across five independent layers, including 16
AST-pure exact-Q/Z checks, 36 zero-import constructive Lean 4.36.0 theorems (0 sorryAx, 0
Classical.choice), and 25 adversarial pytest tests.

1


1

Introduction

Determining the largest positive-partial-transpose (PPT) [1, 2] or separable Hilbert–Schmidt ball
centered at the maximally mixed state is a foundational problem of quantum information geometry
[3, 4, 5], with deep connections to bosonic and permutationally symmetric entanglement [6, 7, 8, 9].
For two-particle bosonic systems D(Sym2 (Cd )) (d ≥ 2), the exact full-space PPT ball radius
Rfull (d) was recently determined via a universal cubic law [10], while for k-qubit symmetric states
D(Symk (C2 )) (d = 2, k ≥ 2), the exact Pascal–Clebsch–Gordan partial-transpose spectrum, su(2)
spin-covariance bounds, exponential all-cuts collapse, and the (4, 2) spin-2 cubic anomaly were
established in [11].
In this paper, we unify and extend both regimes to the full two-parameter familyof multipartite
k-boson d-mode state spaces D(Symk (Cd )) (d ≥ 2, k ≥ 2, dimension Dk,d = k+d−1
d−1 ) across every
k
d
bipartition r | (k − r) (1 ≤ r ≤ ⌊k/2⌋). Let Vk,r : Sym (C ) ,→ HA ⊗ HB (HA = Symr (Cd ),
†
HB = Symk−r (Cd )) be the canonical isometric embedding and PSymk (Cd ) = Vk,r Vk,r
. For any unit
†
witness |ψ⟩ ∈ HA ⊗ HB , set XS (ψ) := Vk,r
((|ψ⟩⟨ψ|)TA )Vk,r and

Jd,k,r (ψ) :=

∥XS (ψ)∥2F

2 ,

Tr XS (ψ)

RPPT D(Symk (Cd )); r


=

1
q

−1
Dk,d sup∥ψ∥=1 Jd,k,r (ψ) − Dk,d

whenever the tangent boundary operator ρ∗ = ρiso − κ∗ X0∗ (κ∗ = D

, (1)

Tr XS∗
Tr XS∗
∗
∗
I)
∗ ∥2 , X0 = XS − D
∥X
k,d
k,d
0 F

is positive semidefinite.
Note that whenever a witness achieves Jd,k,r (ψ) > 1, the resulting upperq
−1 −1
bound radius [Dk,d J − Dk,d
] is strictly smaller than the PSD inradius [Dk,d (Dk,d − 1)]−1/2 of

D(Symk (Cd )), automatically guaranteeing ρ∗ > 0!
Our four main results are:
(A) (B)

1. Section 2: Using second-quantized bosonic operators D = d−1
generating su(1, 1),
i=0 ai ai
 TA
Pr
1
† )m D m and the exact universal Pascal–Pieri specwe prove kr PSym
=
(D
k
m=0 (m!)2
(Cd )
P

trum λj = k+d−1
/ kr with Weyl multiplicity dim V(k−r−j, 0,...,0, −(r−j)) via two elementary
j
applications of Chu–Vandermonde (Theorem 2.1).
√
2. Section 3: We prove an unconditional two-sided factor- 2 sandwich on RPPT (D(Symk (Cd )); r)
for all (d, k, r), and construct an explicit r-particle ker(D) condensate witness proving exact
−1 −1
asymptotic closure RPPT (D(Symk (Cd )); r) = kr
Dk,d (1 + O(r(k − r)/d)) as d → ∞ for every
k ≥ 2 and every cut r (Theorem 3.1).


3. Section 4: For 1 | (k − 1) cuts, we introduce the one-parameter O(d − 1) condensate |ψk,d (w)⟩,
prove its exact Fock-diagonal three-branch spectrum and universal zero-quadratic quartic law
Pk,d (w) = 0 (unifying the k = 2 cubic law of [10] with k ≥ 3), prove strict escape from ker(B)
for all (d, k) ̸= (2, 2), and prove ρ∗ > 0 analytically for all d, k ≥ 2 (Theorem 4.1).
4. Section 5: Comparing the O(d − 1) condensate against the 2-mode cat witness establishes
√a
sharp first-order phase transition in the (k, d) plane
governed
by
the
Silver
Ratio
δ
=
1
+
2,
S
√
√
∗
−1
with exact two-term critical curve dc (k) = (1 + 2)k − (5 + 3 2) + O(k ) (Theorem 5.1).

2

Universal su(1, 1) Partial-Transpose Identity and Exact Pascal–
Pieri Spectrum

Label the orthonormal Fock basis of Symn (Cd ) by occupation multi-indices n = (n0 , . . . , nd−1 ) ∈ Zd≥0
P
Qd−1
n
with |n| := d−1
i=0 ni = n, writing n! :=
i=0 ni ! and n := n!/n!. Under the canonical embedding
Vk,r : Symk (Cd ) ,→ Symr (Cd ) ⊗ Symk−r (Cd ),
v 
s
u r k−r
u α β
r!(k − r)!
t
⟨α, β|Vk,r |n⟩ = δα+β, n
= δα+β, n
k

k!

n

2

n!
.
α! β!

(2)


(A)

(B)
p
d
on
p≥0 Sym (C ) and ai
(A) (A)†
(B) (B)†
(A) (B)†
q
d
FB = q≥0 Sym (C ) ([ai , aj ] = δij , [ai , aj ] = δij , [ai , aj ] = 0), number operators
P (A)† (A)
P (B)† (B)
NA = i ai ai and NB = i ai ai , and the SU(d)-invariant pair-annihilation contraction

Introduce the standard bosonic annihilation operators ai

on FA =

L

L

D :=

d−1
X

(A) (B)

ai ai

: Symp (Cd ) ⊗ Symq (Cd ) −→ Symp−1 (Cd ) ⊗ Symq−1 (Cd ).

(3)

i=0

Theorem 2.1 (Universal su(1, 1) Operator Identity and Exact Pascal–Pieri Spectrum). For every
d ≥ 2, k ≥ 2, and bipartition 1 ≤ r ≤ ⌊k/2⌋:
1. Exact su(1, 1) algebra and operator identity: The operators D, D† , and H := NA +NB +d I
obey the su(1, 1) commutation relations [D, D† ] = H, [H, D† ] = 2D† , [H, D] = −2D, and the
TA
partial transpose PSym
on Symr (Cd ) ⊗ Symk−r (Cd ) satisfies
k
(Cd )
r
X
k
1
TA
PSym
=
(D† )m Dm .
k
d
2
(C
)
r
(m!)
m=0

!

(4)

TA
is positive definite with exact
2. Exact Pascal–Pieri spectrum: The operator PSym
k
(Cd )
spectrum
TA
spec PSym
k
(Cd )


=




λ =
 j

k+d−1
j
k
r

with multiplicity µj (d, k, r) : j = 0, 1, . . . , r




,

(5)



k−r−j+d−2 r−j+d−2
where µj (d, k, r) = dim V(k−r−j, 0,...,0, −(r−j)) = k+d−1−2j
(with d − 2
d−1
d−2
d−2
middle zeros, i.e., the two-entry tuple (k − r − j, −(r − j)) at d = 2). In particular,
−1
TA
∼ V(k−r, 0,...,0, −r) .
λmin (PSym
) = kr
on the minimal eigenspace ker(D) =
k
(Cd )


T1
= k1 (I + B † B),
3. Second-quantization splitting at r = 1: For r = 1 (1 | (k − 1)), PSym
k
(Cd )

where B : Cd ⊗ Symk−1 (Cd ) → Symk−2 (Cd ) acts by B( i |i⟩|ui ⟩) =
P
(k + d − 2) ISymk−2 (Cd ) . Moreover, for any |ψ⟩ = d−1
i=0 |i⟩|ui ⟩,
P

XS (ψ) =

i ai |ui ⟩ and obeys BB

P

X †
1 d−1
a |ui ⟩⟨uj |ai .
k i,j=0 j

† =

(6)

Proof. Part (1). Direct bosonic commutation gives
[D, D† ] =
=

d−1
X
i=0
d−1
X

(A) (A)† (B) (B)†
(A)† (A) (B)† (B) 
ai ai
− ai ai ai ai

ai ai
(A)

ni

(B)

+ ni

+ 1 = NA + NB + d I = H,


i=0

and [H, D† ] = 2D† , [H, D] = −2D follow because D† raises NA + NB by 2. For (4), (2) yields the
exact Fock matrix element
d−1
Y
k
k
(αi + βi′ )!
TA
′
q
⟨α′ , β ′ |
PSym
PSymk |α′ , β⟩ = δα′ +β, α+β′
.
k |α, β⟩ = ⟨α, β |
r
r
αi ! βi ! α′ ! β ′ !
i=0

!

!

i

On the other hand, expanding Dm = m!
1
(D† )m Dm , giving
(m!)2

(A) (B) ui
1 Q
2
|u|=m u!
i (ai ai ) , the factors (m!)

P

q

i

cancel in

d−1
αi ! βi ! αi′ ! βi′ !
YX
1
† m m
′
⟨α′ , β ′ |
(D
)
D
|α,
β⟩
=
δ
,
′
α +β, α+β
(m!)2
(αi − pi )! (αi′ − pi )! pi ! (βi − αi + pi )!
m=0
i=0 pi
r
X

3


where pi = αi − ui = αi′ − vi ranges over max(0, αi − βir
) ≤ pi ≤ min(αi , αi′ ) and βi − ui = βi′ − vi =
βi − αi + pi (using αi′ + βi = αi + βi′ ). Pulling out
Chu–Vandermonde:
min(αi , α′i )

X
pi =max(0, αi −βi )

which multiplies

r

αi
pi

!

βi′
βi − αi + pi

!

=

α′i ! βi !
αi ! βi′ ! , the inner sum over pi is precisely

αi + βi′
βi

!

=

(αi + βi′ )!
,
βi ! αi′ !

′
α′i ! βi !
√ (αi +βi )!′ ′ identically in every mode i, proving (4).
αi ! βi′ ! to yield
αi ! βi ! αi ! βi !
⊗r
⊗(k−r)

Part (2). Under the twisted SU(d) action U ⊗ U
(cf. mixed Schur–Weyl duality and
partially transposed Brauer algebras [12, 13]), the Pieri rule gives the multiplicity-free decomposition
L
Symr (Cd ) ⊗ Symk−r (Cd ) ∼
= rj=0 V(k−r−j, 0,...,0, −(r−j)) , whose Weyl dimension is dim V(p,0,...,0,−q) =
p+q+d−1 p+d−2 q+d−2
[14]. Because D† is SU(d)-invariant and injective on Symr−j ⊗ Symk−r−j
d−1
d−2
d−2
(since [D, D† ] = H > 0), each isotypic block equals (D† )j ker(D|r−j, k−r−j ). Pick any nonzero
v0 ∈ ker(D|r−j, k−r−j ); then Hv0 = H0 v0 with H0 = (r − j) + (k − r − j) + d = k − 2j + d. By
induction on p ≥ 1,
D, (D† )p v0 =


p−1
X

p−1
X

s=0

s=0

(D† )p−1−s H(D† )s v0 =


(H0 + 2s) (D† )p−1 v0 = p(H0 + p − 1)(D† )p−1 v0 .

Since Dv0 = 0, repeated application gives Dm (D† )j v0 = 0 for all m > j, while for every 0 ≤ m ≤ j,
j!
(H0 + j − 1)!
j
(D ) D (D ) v0 =
(D† )j v0 = (m!)2
(j − m)! (H0 + j − m − 1)!
m

!

† m

m

† j

k−j+d−1
(D† )j v0 ,
m
!

since H0 + j − 1 = k − j + d − 1. Substituting into (4) and applying Chu–Vandermonde a second
time gives the exact eigenvalue on (D† )j ker(D):
!

j

!

X j
k
λj =
r
m
m=0

k−j+d−1
m

!

=

j
X
m=0

j
j−m

!

k−j+d−1
m

!

k+d−1
,
j
!

=

establishing (5) in four lines!
†
Part (3). At r = 1, Vk,1
(|i⟩|u⟩) = √1k a†i |u⟩, so D = B under Sym0 (Cd ) ∼
= C, (4) simplifies to

Pd−1 †
†
i=0 ai ai =
i=0 (ai ai + 1) = (k − 2 + d) ISymk−2 , and projecting
P
†
(|ψ⟩⟨ψ|)T1 = i,j |j⟩⟨i| ⊗ |ui ⟩⟨uj | by Vk,1
(·)Vk,1 gives (6) directly.
T1
†
† =
kPSym
k = I + B B, BB

3

Pd−1

√
Unconditional Factor- 2 Sandwich and Exact All-Cut Asymptotics as d → ∞
−1

TA
A striking consequence of Theorem 2.1 is that the minimal eigenvalue λmin (PSym
) = kr
is
k
(Cd )
completely independent of d, yielding both an unconditional universal lower bound on RPPT and an
explicit r-particle ker(D) condensate witness that saturates it asymptotically across every bipartition
as d → ∞.
√
Theorem 3.1 (Unconditional Factor- 2 Sandwich and Exact
All-Cut Large-d Saturation). For every


d ≥ 2, k ≥ 2, and bipartition 1 ≤ r ≤ ⌊k/2⌋, set B := kr , δ := δ2r,k ∈ {0, 1}, and Dk,d := k+d−1
d−1 .
Then:
√
1. Unconditional two-sided factor- 2 sandwich: Every unit |ψ⟩ ∈ Symr (Cd ) ⊗ Symk−r (Cd )
obeys Jd,k,r (ψ) ≤ B 2 , whereas the embedded 2-mode cat witness |ψcat ⟩ = √12 (|0r ⟩|1k−r ⟩ +

4


TA
4
Figure 1: (a) Exact universal Pascal–Pieri spectrum λj = d+3
j / 2 of PSym4 (Cd ) (2 | 2 cut) across
d = 2, 3, 4, 5 with Weyl multiplicities (Theorem 2.1). (b) Tightening of the two-sided sandwich ratio
Rub /Rlb → 1 as d √
→ ∞ for 1 | (k − 1) cuts (k = 2, . . . , 5, using Rub = min(Rcat , Rcond )), bounded
universally below 2 (Theorems 3.1–5.1).


2

|1r ⟩|0k−r ⟩) achieves Jcat (k, r) = B +1+δ
> 1 with strictly positive boundary state ρ∗ > 0.
2
Consequently,
1
Dk,d

q

−1
B 2 − Dk,d

≤ RPPT D(Symk (Cd )); r


1

≤
Dk,d

q

−1
1
2
2 (B + 1 + δ) − Dk,d

where the ratio of the upper bound to the lower bound is strictly bounded by

√

,

(7)

2 for all (d, k, r).

2. Exact all-cut r-particle ker(D) condensate and d → ∞ closure: For every d ≥ r + 1,
define the orthonormal excited-subset basis states (0 ≤ m ≤ r)
|ϕm ⟩ := q

1
d−1
m

X

|0r−m i1 · · · im ⟩ ⊗ |0k−r−m i1 · · · im ⟩,

1≤i1 <···<im ≤d−1

and the normalized state
v
u

r
X
u r k−r
1
ker D
(−1)m t m d−1m |ϕm ⟩,
|ψk,r,d
⟩ := p
Zk,r,d m=0
m


Zk,r,d :=

r  k−r
m
m
.
d−1
m=0
m
r
X

(8)

ker D ⟩ = 0 identically, Tr X (ψ ker D ) = B −1 , ⟨0k |X (ψ ker D )|0k ⟩ = Z −1 , and hence
Then D|ψk,r,d
S
S
k,r,d
k,r,d
k,r,d

B2
ker D 
≤ Jd,k,r ψk,r,d
≤ sup Jd,k,r (ψ) ≤ B 2 .
2
Zk,r,d
∥ψ∥=1

(9)

In particular, whenever Zk,r,d < B (which holds for all sufficiently large d), ρ∗ > 0 holds
automatically, and for every fixed k ≥ 2 and 1 ≤ r ≤ ⌊k/2⌋,
RPPT D(Symk (Cd )); r


=

1
k
r

Dk,d


 r(k − r) 

1+O

d

(d → ∞).

(10)

Proof. Part (1). Since X(ψ) = (|ψ⟩⟨ψ|)TA has ∥X(ψ)∥F = ∥|ψ⟩⟨ψ|∥F = 1 and compression by Vk,r
TA
−1 , whence
is contractive, ∥XS (ψ)∥F ≤ 1. By Theorem 2.1(2), Tr XS (ψ) = ⟨ψ|PSym
k |ψ⟩ ≥ λmin = B
Jd,k,r (ψ) ≤ B 2 , proving the lower bound in (7) (note B ≥ 2 =⇒ Rlb < [Dk,d (Dk,d − 1)]−1/2 , so the
lower-bound ball lies strictly inside D(Symk (Cd ))). For the upper bound, embedding the 2-mode
5


cat witness |ψcat ⟩ into modes {0, 1} ⊂ {0, . . . , d − 1} produces the same nonzero block XS (ψcat )
1+δ
B 2 +1+δ
as in d = 2 [11], with Tr XS = B −1 and ∥XS ∥2F = 12 + 2B
> 1 (since
2 , giving Jcat (k, r) =
2
D

B 2 −1

B ≥ 2); hence ρ∗ > 0 lies strictly inside the PSD inball. Finally, (Rcat /Rlb )2 = Dk,d (Bk,d
2 +1+δ)/2−1 =
2(Dk,d B 2 −1)
≤ 2 holds because Dk,d (1 + δ) ≥ Dk,d ≥ 3 > 1.
Dk,d (B 2 +1+δ)−2
P
(A) (B)
(A) (B)
Part (2). Decompose D = a0 a0 + d−1
on |ϕm ⟩ (0 ≤ m ≤ r).
i=1 ai ai
p

(A) (B)

First, a0 a0
(r−1, k−r−1)
lowers both mode-0 occupations by 1, mapping |ϕm ⟩ to (r − m)(k − r − m) |ϕm
⟩ (for
Pd−1 (A) (B)
m < r, and 0 for m = r). Second, for m ≥ 1, i=1 ai ai removes one of the m distinct excited
modes; each (m − 1)-subset of {1, . . . , d − 1} is reached
from exactly (d − 1) − (m − 1) = d − m
q
supersets of size m, yielding coefficient (d − m)
Writing cm = (−1)m

q

p
(r−1, k−r−1)
d−1  d−1
= m(d − m) on |ϕm−1
⟩.
m−1 / m

r  k−r d−1
m
m / m , we verify the exact cancellation for every m = 1, . . . , r:

q

q

cm m(d − m) + cm−1 (r − m + 1)(k − r − m + 1) = 0,
( r )( k−r )
(mr )(k−r
ker D ⟩ = 0, so
m )
m(d−m) = m−1d−1m−1 (r −m+1)(k −r −m+1) identically! Thus D|ψk,r,d
d−1
(m)
(m−1)
Theorem 2.1(1)–(2) gives Tr XS = B −1 . Next, since only the m = 0 term |0r ⟩|0k−r ⟩ has total mode-0
†
ker D )|0k ⟩ =
occupation k (and ⟨0k |Vk,r
(|0r ⟩⟨0r | ⊗ |0k−r ⟩⟨0k−r |)Vk,r |0k ⟩ = 1), we obtain ⟨0k |XS (ψk,r,d
−1
−2
c20 /Zk,r,d = Zk,r,d
, whence ∥XS ∥2F ≥ Zk,r,d
and (9) follows immediately. As d → ∞ with (k, r) fixed,
because

2r(k−r)
−2
2
2
2
Zk,r,d = 1 + r(k−r)
+ O(d−2 )), proving (10).
d−1 + O(d ), so B /Zk,r,d = B (1 −
d

4

Universal O(d − 1) Condensate Quartic Law for 1 | (k − 1) Cuts

For r = 1 (1 | (k − 1) cuts), unconstrained complex optimization on Cd ⊗ Symk−1 (Cd ) reveals that
whenever d crosses a sharp threshold dc (k), the global maximizer of Jd,k,1 breaks away from the
2-mode cat state into an O(d − 1)-invariant condensate that generalizes the k = 2 diagonal family
diag(1, u, . . . , u) of [10] to arbitrary particle number k ≥ 2:
|ψk,d (w)⟩ := |0⟩ ⊗ |0k−1 ⟩ + √

X
w d−1
|i⟩ ⊗ |0k−2 i⟩
k − 1 i=1

(w ∈ R).

(11)

Theorem 4.1 (Universal O(d − 1) Condensate Quartic Law and Strict ker(B) Escape). For every
d ≥ 2, k ≥ 2, and w ∈ R, consider the unnormalized witness (11) (note Jd,k,1 is scale-invariant).
Then:
1. Exact Fock-diagonal three-branch spectrum: XS (ψk,d (w)) is strictly diagonal in the
orthonormal Fock basis of Symk (Cd ) with exact spectrum
(

spec XS (ψk,d (w)) =


1 (×1),

2w
(× d − 1),
k

2w2
(× d(d−1)
),
2
k(k − 1)

)

0 (rest)

,

(12)

k−2 ij⟩}
supported respectively on |0k ⟩, {|0k−1 i⟩}d−1
1≤i≤j≤d−1 , yielding
i=1 , and {|0

Jcond (k, d; w) =

2d(d − 1)w4 + 4(d − 1)(k − 1)2 w2 + k 2 (k − 1)2

2 .

d(d − 1)w2 + 2(d − 1)(k − 1)w + k(k − 1)

(13)

2. Universal zero-quadratic quartic law and k = 2 cubic unification: The derivative is
∂
Jcond (k, d; w) =
∂w

4(d − 1)(k − 1) Pk,d (w)

3 ,

d(d − 1)w2 + 2(d − 1)(k − 1)w + k(k − 1)

(14)

where
Pk,d (w) := 2d(d − 1)w4 − 2d(dk − d − 2k + 1)w3 − k(k − 1)(dk − 2k + 2)w − k 2 (k − 1)2 . (15)
6


At k = 2, P2,d (w) factors identically as 2(w − 1) d(d − 1)w3 + 2dw2 + 2dw + 2 , recovering the
exact full-space 2-boson cubic law of [10].


3. Unique negative global maximizer, strict ker(B) escape, and universal positivity
ρ∗ > 0: For every real d ≥ 2 and integer k ≥ 2, Pk,d (−t) is strictly increasing on t ∈ [0, ∞)
with a unique negative root w∗ (k, d) < 0 maximizing Jcond (k, d; w) over R. Moreover, at the
unique ker(B) point w0 := − k−1
d−1 (where B|ψk,d (w0 )⟩ = 0),
 k − 1

Pk,d −

=

d−1


(k − 1)2 2 2
d k − 2d2 k + 2d2 − 2dk − k 2 + 2k ≥ 0,
3
(d − 1)

(16)

with equality if and only if (d, k) = (2, 2); thus w0 < w∗ (k, d) < 0 holds strictly for all
(d, k) ̸= (2, 2) (the condensate optimum always escapes ker(B) with Tr XS > k1 ). Finally,
∗
Jcond
(k, d) := Jcond (k, d; w∗ (k, d)) > Jcond (k, d; 0) = 1 for all d, k ≥ 2, guaranteeing ρ∗ > 0
analytically and the constructive upper bound
RPPT D(Symk (Cd )); 1 ≤ Rcond (k, d) :=

1


q

−1
∗
Dk,d Jcond
(k, d) − Dk,d

.

(17)

w
Proof. Part (1). Write |u0 ⟩ = |0k−1 ⟩ and |ui ⟩ = √k−1
|0k−2 i⟩ (1 ≤ i ≤ d − 1) in (6). Using the
√
√
exact bosonic creation actions a†0 |0k−1 ⟩ = k|0k ⟩, a†i |0k−1 ⟩ = |0k−1 i⟩, a†0 |0k−2 i⟩ = k − 1|0k−1 i⟩,
√
a†i |0k−2 i⟩ = 2|0k−2 i2 ⟩, and a†j |0k−2 i⟩ = |0k−2 ij⟩ (1 ≤ i ̸= j ≤ d − 1), we evaluate the three blocks

of XS = k1

P

†
†
†
a,b (ab |ua ⟩)(aa |ub ⟩) :

√
√
• (a, b) = (0, 0) yields k1 ( k|0k ⟩)( k⟨0k |) = |0k ⟩⟨0k | (eigenvalue 1, multiplicity 1).
√

w
• (a, b) = (0, i) and (i, 0) (1 ≤ i ≤ d − 1) each yield k1 |0k−1 i⟩ √k−1
k − 1⟨0k−1 i| , summing to
2w Pd−1 k−1
i⟩⟨0k−1 i| (eigenvalue 2w
i=1 |0
k
k , multiplicity d − 1).

• (a, b) = (i, j) (1 ≤ i, j ≤ d − 1) satisfies a†j |ui ⟩ = a†i |uj ⟩ identically, contributing
2w2
k−2 i2 ⟩⟨0k−2 i2 |
k(k−1) |0

for i = j (d − 1 states) and

unordered pair 1 ≤ i < j ≤ d − 1 (

d−1
2

w2
k(k−1)

· 2|0k−2 ij⟩⟨0k−2 ij| for each
2

2w
states), i.e., uniform eigenvalue k(k−1)
with total

multiplicity (d − 1) + d−1
= d(d−1)
!
2
2


Summing traces and squared eigenvalues gives (12)–(13).
Part (2). Quotient-rule differentiation of (13) yields (14)–(15) directly (notice the w2 term
cancels identically!). Substituting k = 2 into (15) gives 2d(d − 1)w4 − 2d(d − 3)w3 − 4(d − 1)w − 4 =
2(w − 1)(d(d − 1)w3 + 2dw2 + 2dw + 2).
Part (3). Define the scaled trace and Frobenius-norm functions
d(d − 1)w2 + 2(d − 1)(k − 1)w + k(k − 1)
,
k(k − 1)
2d(d − 1)w4 + 4(d − 1)(k − 1)2 w2 + k 2 (k − 1)2
N2 (w) :=
,
k 2 (k − 1)2
T (w) :=

so that Jcond (k, d; w) = N2 (w)/T (w)2 . First note that k(k −1)T (w) has strictly negative discriminant
4(d − 1)2 (k − 1)2 − 4d(d − 1)k(k − 1) = −4(d − 1)(k − 1)(d + k − 1) < 0, so T (w) > 0 everywhere on
R; flipping w 7→ −w for w > 0 preserves N2 while strictly decreasing T , so any global maximizer
satisfies w < 0. Setting t = −w ≥ 0,
Pk,d (−t) = 2d(d − 1)t4 + 2d (d − 2)k − (d − 1) t3 + k(k − 1) (d − 2)k + 2 t − k 2 (k − 1)2 .


7


Figure 2: (a) Universal quartic condensate curves J3,d (w) for d = 2, 3, 4, 5 showing strict escape from
2
the ker(B) point w0 = − d−1
(×) and strict exceedance of Jcat (3, 1) = 5 for all d ≥ 3 (Theorem 4.1).
(b) First-order witness transition at k = 4: the 2-mode cat wins for d ∈ {2, 3, 4}, while the O(d − 1)
condensate jumps strictly above 8.5 at dc (4) = 5 (9.033 > 8.5 > 8.144) and converges to k 2 = 16 as
d → ∞.
For any real d ≥ 2 and integer k ≥ 2, if (d − 2)k − (d − 1) ≥ 0 (which holds for all d ≥ 3), every
t-term has a nonnegative coefficient (with t4 , t > 0), so Pk,d (−t) is strictly increasing on [0, ∞). If
(d − 2)k − (d − 1) < 0 (forcing d ∈ [2, 3) and (d − 2)k − (d − 1) ≥ −(d − 1)), then

d
Pk,d (−t) ≥ 8d(d − 1)t3 − 6d(d − 1)t2 + k(k − 1) (d − 2)k + 2
dt

= 2d(d − 1)t2 (4t − 3) + k(k − 1) (d − 2)k + 2 ,

whose minimum on [0, ∞) occurs at t = 12 with value − 21 d(d − 1) + k(k − 1)((d − 2)k + 2) > −3 + 4 =
1 > 0. Thus for every real d ≥ 2 and integer k ≥ 2, Pk,d (−t) rises strictly from −k 2 (k − 1)2 < 0 at
t = 0 to +∞, giving a unique negative root w∗ (k, d) < 0 where ∂w Jcond changes sign from + to −
(global maximum).
√
k−2 ⟩ = 0, and substituting w = w into
√w0
At w0 = − k−1
0
d−1 , B|ψk,d (w0 )⟩ = ( k − 1 + (d − 1) k−1 )|0
(15) gives (16). Writing x = d − 2 ≥ 0 and y = k − 2 ≥ 0, the polynomial factor expands with strictly
positive coefficients:
d2 k 2 − 2d2 k + 2d2 − 2dk − k 2 + 2k = x2 y 2 + 2x2 y + 2x2 + 4xy 2 + 6xy + 4x + 3y 2 + 2y ≥ 0,
vanishing iff x = y = 0, i.e., (d, k) = (2, 2)! Since Pk,d (w0 ) > 0 > Pk,d (0) and Pk,d (w) is strictly
decreasing on (−∞, 0], we conclude w0 < w∗ (k, d) < 0 for all (d, k) ̸= (2, 2). Finally, Jcond (k, d; 0) = 1
∗
and ∂w Jcond (k, d; 0) = − 4(d−1)
< 0 force Jcond
(k, d) > 1, so Rcond (k, d) < [Dk,d (Dk,d − 1)]−1/2 lies
k
strictly inside the PSD inball, proving ρ∗ > 0 for all d, k ≥ 2.

5

First-Order Silver-Ratio (1 +
Plane

√

2) Phase Transition in the (k, d)

Table 1 reveals a crisp phase competition across the (k, d) plane: for fixed k ≥ 3, the 2-mode rank-2
2
cat witness (Jcat (k, 1) = k 2+1 ) dominates at small d, until d crosses a sharp critical curve d∗c (k)
where the rank-d O(d − 1) condensate overtakes it in a first-order jump and climbs monotonically
toward the absolute ceiling k 2 .
Theorem 5.1 (Exact Silver-Ratio Critical Curve in the (k, d) Plane). Treat d ∈ [2, ∞) as a
∗
continuous parameter in Jcond
(k, d) := maxw<0 Jcond (k, d; w) (Theorem 4.1), and set Jcat (k, 1) = 3
k2 +1
(k = 2) and 2 (k ≥ 3). Then:
8


Table 1: Representative 1 | (k − 1) PPT bounds in D(Symk (Cd )) (k = 2, . . . , 5): unique negative
∗
quartic root w∗ , condensate value Jcond
(k, d) versus 2-mode cat value Jcat (k, 1), winning witness
class, unconditional lower√bound Rlb (Theorem 3.1), best constructive upper bound Rub , and
∗
sandwich ratio Rub /Rlb < 2. Unconstrained complex BFGS matches max(Jcat , Jcond
) to 10−8 on
(3, 3), (3, 4), (4, 3) (and real BFGS on (3, 5)).
(k, d)

Dk,d

w∗ (k, d)

∗
Jcond
(k, d)

Jcat (k, 1)

Winner

Rlb

Rub

Rub /Rlb

(2, 2)
(2, 3)
(2, 4)
(2, 5)
(3, 2)
(3, 3)
(3, 4)
(3, 5)
(4, 2)
(4, 3)
(4, 4)
(4, 5)
(4, 6)
(5, 6)
(5, 7)

3
6
10
15
4
10
20
35
5
15
35
70
126
252
462

−1.000000
−0.442493
−0.299379
−0.228326
−1.732051
−0.857551
−0.588302
−0.450932
−2.449490
−1.255678
−0.868211
−0.667892
−0.543975
−0.719865
−0.608457

3.000000
3.053622
3.219257
3.342531
4.665064
5.233058
5.797982
6.229707
5.823429
7.032628
8.144306
9.033157
9.747895
12.766368
13.760254

3.0
3.0
3.0
3.0
5.0
5.0
5.0
5.0
8.5
8.5
8.5
8.5
8.5
13.0
13.0

Cat
Cond
Cond
Cond
Cat
Cond
Cond
Cond
Cat
Cat
Cat
Cond
Cond
Cat
Cond

0.174078
0.085126
0.050637
0.033615
0.084515
0.033520
0.016713
0.009539
0.050315
0.016701
0.007149
0.003573
0.001985
0.000794
0.000433

0.204124
0.098091
0.056621
0.036834
0.114708
0.044138
0.020855
0.011474
0.069421
0.022957
0.009816
0.004757
0.002543
0.001101
0.000584

1.1726
1.1523
1.1182
1.0958
1.3572
1.3168
1.2478
1.2028
1.3797
1.3745
1.3731
1.3313
1.2814
1.3869
1.3479

1. Closed-form ker(B) lower bound and unconditional supercritical dominance: At
w0 = − k−1
d−1 ,
k 2 (d − 1)3 + 2(k − 1)2 2(d − 1)2 + d
k − 1
:= Jcond k, d; −
=
d−1
(d − 1)(d + k − 2)2


cond
Jker
B (k, d)

d→∞

−−−→ k 2 .

(18)
√
∗
cond (k, d) >
For every k ≥ 3 and every d ≥ (1 + 2)(k − 1) + 1, we have Jcond
(k, d) > Jker
B
k2 +1
=
J
(k,
1)
unconditionally
(while
d
→
7
sup
J
(ψ)
is
nondecreasing
in
integer d
cat
d,k,r
∥ψ∥=1
2
d
d+1
by isometric inclusion C ,→ C ).
2. Exact two-term Silver-Ratio asymptotics: For all sufficiently large k, the equation
∗
Jcond
(k, d) = Jcat (k, 1) admits a unique real solution d∗c (k) ∈ (2, ∞) obeying the exact two-term
expansion
√
√
d∗c (k) = δS k − (5 + 3 2) + O(k −1 ),
δS := 1 + 2 ≈ 2.41421356,
(19)
√
with subleading shift
−(5 + 3 2) ≈ −9.24264069, and optimal condensate parameter
√
∗
w∗ (k, dc (k)) = −( 2 − 1) + O(k −1 ).
3. Certified integer phase boundary (k = 2, . . . , 14): Across k = 2, . . . , 14, the inte∗
ger threshold dc (k) := ⌈d∗c (k)⌉ where Jcond
(k, d) first exceeds Jcat (k, 1) equals 3, 3, 5, 7, 9, 11,
∗
∗
13, 15, 17, 20, 22, 24, 26 (Table 2). In particular, for k = 4, Jcond
(4, 4) < 17
2 < Jcond (4, 5)
is certified over Q via the rational root brackets w∗ (4, 4) ∈ (−0.868212, −0.868210) and
w∗ (4, 5) ∈ (−0.667893, −0.667891).
Proof. Part (1). Direct substitution of w0 = − k−1
d) ̸= w0 for all
d−1 into (13) yields (18). Since w∗ (k,√
∗
cond (k, d). Whenever d − 1 ≥ (1 + 2)(k − 1), set
(d, k) ̸= (2, 2) (Theorem
4.1(3)),
J
(k,
d)
>
J
cond
ker B
√
d−1
d−1
s
s := k−1
≥ 1 + 2; then d+k−2
= s+1
≥ √12 and
cond
Jker
B (k, d) −

 s2
k2 + 1
1  4(k − 1)s 1
> k2
−
+
− .
2
(s + 1)2 2
(s + 1)2
2

2

2

s
1
9
1
1
s
1
9
1
2
If s ≥ 3, then (s+1)
2 − 2 ≥ 16 − 2 = 16 , so k ( (s+1)2 − 2 ) ≥ 16 > 2 already for k ≥ 3. If
√
2
4(k−1)s
s
1
3
3
1
2
1 + 2 ≤ s < 3, then (s+1)
2 − 2 ≥ 0 and (s+1)2 ≥ 8 · 16 = 2 > 2 (since s/(s + 1) decreases on s ≥ 1).

9


√
cond (k, d) > k2 +1 holds unconditionally for every k ≥ 3 and every d ≥ (1 + 2)(k − 1) + 1.
Thus Jker
B
2
Monotonicity of d 7→ sup∥ψ∥=1 Jd,k,r (ψ) follows immediately from extending any unit witness on Cd
by zeros to Cd+1 .
Part (2). We first establish a uniform subcritical upper bound ruling out solutions below the
Silver-Ratio neighborhood. For every real d ≥ 2 and integer k ≥ 2, the quadratic T (−t) = 1 −
2
2(d−1)t
k−1
d+k−1
+ d(d−1)t
k
dk .
k(k−1) attains its global minimum on R at tmin = d with exact value Tmin (k, d) =
Since 0 < t∗ = −w∗ (k, d) ≤ k−1
d−1 (Theorem 4.1(3)),
N2 (−t∗ ) ≤ 1 +

 d + 1 2
4(k − 1)2 2d(k − 1)2
4
4
,
+
≤
1
+
+
=
(d − 1)k 2
(d − 1)3 k 2
d − 1 (d − 1)2
d−1

yielding the unconditional upper bound
∗
Jcond
(k, d) ≤

 d + 1 2

d−1

d2 k 2
(d + k − 1)2

(∀ d ≥ 2, k ≥ 2).

(20)

√
2
∗
Fix any sufficiently small η ∈ (0, 1). For 2 ≤ d ≤ k, (20) gives Jcond
(k, d) ≤ 9k < k 2+1 for all k ≥ 19.
√
δS −η
d
2
−1/2 ) and
−1
For k ≤ d ≤ (δS − η)k, we have ( d+1
d−1 ) = 1 + O(k
d+k−1 ≤ δS −η+1 + O(k ), which lies
2

∗
S
strictly below δSδ+1
= √12 by a positive constant depending only on η, so Jcond
(k, d) < k 2+1 uniformly
2

∗
on [2, (δS − η)k] for all sufficiently large k. Meanwhile, Part (1) already proves Jcond
(k, d) > k 2+1
for all d ≥ δS (k − 1) + 1.
It remains to analyze the window |d/k − δS | ≤ η. Set ε := k −1 → 0+ , fix any constant β ∈ R,
and write d = αk + β and w = −t with α ∈ [δS − η, δS + η]. Dividing Pk,d (−t) = 0 by k 4 gives a
smooth polynomial equation G(α, ε, t) = 0 in (α, ε, t):


G(α, ε, t) = αt − 1 + ε (β − α − 2)t + 2α2 t3 + 2


+ O(ε2 ) = 0.

At ε = 0, G(α, 0, α−1 ) = 0 and ∂t G(α, 0, α−1 ) = α > 0, so by the implicit function theorem there
is a unique smooth branch t(α, ε) = α1 − α+β
ε + O(ε2 ) on [δS − η, δS + η] × [0, ε0 ]. Substituting
α2
d = αk + β and w = −t(α, ε) into Jcond (k, d; w)/k 2 yields a smooth expansion in (α, ε):
∗
Jcond
(k, αk + β)
α2
2α(3α + β + 2)
=
+
ε + O(ε2 ).
(21)
2
2
k
(α + 1)
(α + 1)3
√
∗
Fixing β := −(5+3 2) (so 3δS +β+2 = 0), the equation H(α, ε) := Jcond
(k, αk+β)/k 2 −( 12 + 12 ε2 ) = 0
S
satisfies H(δS , 0) = 0, ∂ε H(δS , 0) = 0, and ∂α H(δS , 0) = (δS2δ+1)
3 > 0. By the implicit function
theorem (choosing η small enough that ∂α H > 0 on [δS − η, δS + η] × [0, ε0 ]), H(α, ε)√= 0 has a unique
solution α(ε) = δS + O(ε2 ), establishing global uniqueness
of d∗c (k) = δS k − (5 + 3 2) + O(k −1 ) on
√
−1
∗
−1
(2, ∞) and w∗ (k, dc (k)) = −δS + O(k ) = −( 2 − 1) + O(k −1 ).
Part (3). Across all k = 2, . . . , 14, each integer threshold dc (k) in Table 2 is certified on both sides
over Q (Layer 1, check C14): at d = dc (k), explicit rational evaluation yields Jcond (k, dc (k); wcert ) >
∗
Jcat (k, 1); at dlo = dc (k) − 1 (k = 3, . . . , 14; while Jcond
(2, 2) = 3 = Jcat (2, 1) is exact), a rational
root bracket [wL , wH ] satisfying Pk,dlo (wL ) > 0 > Pk,dlo (wH ) and wH < − k−1
dlo (strictly left of
∗
the minimum of T , where both N2 and T decrease on w < 0) rigorously certifies Jcond
(k, dlo ) ≤
2
N2 (wL )/T (wH ) < Jcat (k, 1). In particular, for (4, 4) → (4, 5), w∗ (4, 4) ∈ (−0.868212, −0.868210)
and w∗ (4, 5) ∈ (−0.667893, −0.667891) are also machine-checked in Lean 4.36.0 (t35–t36).

6

Five-Layer Independent Verification

All algebraic identities, exact rational certificates, and numerical checks are independently verified
across five layers in the companion MIT repository:
10


Figure 3: (a) First-order phase diagram in the (k, d) plane separating the 2-mode cat phase (rank 2,
blue) from the O(d − 1) condensate phase (rank d, orange), showing the exact critical
curve d∗c√
(k),
√
∗
the integer phase boundary dc (k) = ⌈dc (k)⌉, and the Silver-Ratio
asymptote
(1
+
2)k
−
(5
+
3
2)
√
∗ (k) − (1 + 2)k to the exact subleading limit
(Theorem
5.1).
(b)
Convergence
of
the
residual
d
c
√
−(5 + 3 2) ≈ −9.24264 at rate O(k −1 ).
Table 2: Exact Silver-Ratio phase boundary d∗c (k) and integer threshold dc (k) = ⌈d∗c (k)⌉ for
k = 2, . . . , 14 (Theorem 5.1):
ceiling Jcat (k, 1), real crossing d∗c (k), integer crossing dc (k),
√ 2-mode cat √
two-term asymptote (1 + 2)k − (5 + 3 2), optimal quartic root w∗ (k, dc ), and condensate value
∗
Jcond
(k, dc ) > Jcat (k, 1).
k

Jcat (k, 1)

d∗c (k)

dc (k)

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
13
14

3.0
5.0
8.5
13.0
18.5
25.0
32.5
41.0
50.5
61.0
72.5
85.0
98.5

2.7010
2.6404
4.3736
6.2206
8.1985
10.2717
12.4134
14.6056
16.8357
19.0948
21.3768
23.6768
25.9916

3
3
5
7
9
11
13
15
17
20
22
24
26

(1 +

√

√
2)k − (5 + 3 2)

w∗ (k, dc )

∗
(k, dc )
Jcond

−4.4142
−2.0000
+0.4142
+2.8284
+5.2426
+7.6569
+10.0711
+12.4853
+14.8995
+17.3137
+19.7279
+22.1421
+24.5563

−0.442493
−0.857551
−0.667892
−0.608457
−0.579363
−0.562206
−0.550950
−0.543030
−0.537172
−0.505662
−0.504779
−0.504088
−0.503539

3.05362
5.23306
9.03316
13.76025
19.38079
25.89197
33.29318
41.58417
50.76476
62.53378
73.63874
85.63339
98.51758

https://github.com/lluiseriksson/multipartite-bosonic-ppt-balls-silver-ratio
• Layer 1 (AST-Pure Exact-Q/Z Verifier): verify_multipartite_bosonic_ppt_
balls.py passes 16/16 exact rational/integer checks (C01–C16) with 0 float literals, 0 complex
literals, and 0 ast.Div nodes.
• Layer 2 (Zero-Import Constructive Lean 4.36.0): lean/MultipartiteBosonic
PPTBalls.lean proves 36 standalone theorems (t01–t36) under -DwarningAsError=true
with 0 sorryAx and 0 Classical.choice, formalizing the finite/polynomial cores: the su(1, 1)
commutator ladder√step, Chu–Vandermonde identities, Pascal–Pieri Weyl dimension/trace
checks, the factor- 2 sandwich and PSD-inball positivity criterion, the ker(D) recurrence,
the k = 2 cubic factorization of Pk,d , strict quartic monotonicity,√the positive (d − 2, k − 2)
expansion proving ker(B) escape for all (d, k) ̸= (2, 2), exact Q( 2) Silver-Ratio equations,
and rational root/phase-jump certificates for (3, 3..5) and (4, 4) → (4, 5).
• Layer 3 (Adversarial pytest): tests/test_adversarial.py passes 25/25 tests verifying
11


the exact su(1, 1) matrix identity and Pascal–Pieri spectrum (d = 2..4, k = 2..6), r = 2
ker(D) condensate matrices, Fock-diagonal condensate spectra and strictly NPT boundary
rays, unconstrained complex BFGS (8 Gaussian restarts, gtol = 10−8 , maxiter = 250), every
printed decimal of Tables 1–2, and Lean source integrity.
• Layer 4 & Layer 5: scripts/generate_figures.py generates Figures 1–3 at 300 DPI;
four-pass pdflatex and bibtex compile with 0 overfull boxes and 0 warnings.

7

Open Problems

Open Problem 7.1 (Exact Global Optimality of the Two-Phase 1 | (k−1) Envelope). Unconstrained
∗
complex BFGS on Cd ⊗ Symk−1 (Cd ) matches max(Jcat (k, 1), Jcond
(k, d)) to 10−8 across (3, 3), (3, 4),
(4, 3) (and real BFGS on (3, 5)). Does the exact two-phase identity
∗
sup Jd,k,1 (ψ) = max Jcat (k, 1), Jcond
(k, d)


∥ψ∥=1

hold globally for all d ≥ 2 and k ≥ 2, establishing an exact first-order PPT-ball phase transition
across the entire (k, d) plane?
Open Problem 7.2 (Optimal Finite-d O(d − 1) Condensates and Critical Curves for Higher Cuts

ker D ⟩ saturates k 2 as d → ∞
r ≥ 2). Theorem 3.1(2) proves that the explicit ker(D) condensate |ψk,r,d
r
for every r ≥ 1 (already beating Jcat (4, 2) = 19 at d = 5 with J ≈ 19.0118). Optimizing the r
amplitudes (c1 , . . . , cr ) freely (allowing escape from ker(D), as at r = 1) yields an r-parameter
algebraic family; what is the exact asymptotic critical curve d∗c (k, r) where this higher-cut condensate
overtakes Jcat (k, r) for general r ≥ 2?

References
[1] Asher Peres. Separability criterion for density matrices. Physical Review Letters, 77(8):1413–1415,
1996.
[2] Michał Horodecki, Paweł Horodecki, and Ryszard Horodecki. Separability of mixed states:
Necessary and sufficient conditions. Physics Letters A, 223(1–2):1–8, 1996.
[3] Karol Życzkowski, Paweł Horodecki, Anna Sanpera, and Maciej Lewenstein. Volume of the set
of separable states. Physical Review A, 58(2):883–892, 1998.
[4] Leonid Gurvits and Howard Barnum. Largest separable balls around the maximally mixed
bipartite quantum state. Physical Review A, 66(6):062311, 2002.
[5] Leonid Gurvits and Howard Barnum. Separable balls around the maximally mixed multipartite
quantum states. Physical Review A, 68(4):042312, 2003.
[6] Kai Eckert, John Schliemann, Dagmar Bruß, and Maciej Lewenstein. Quantum correlations in
systems of indistinguishable particles. Annals of Physics, 299(1):88–127, 2002.
[7] Géza Tóth and Otfried Gühne. Entanglement and permutational symmetry. Physical Review
Letters, 102(17):170503, 2009.
[8] Géza Tóth and Otfried Gühne. Separability criteria and entanglement witnesses for symmetric
quantum states. Applied Physics B, 98(4):617–622, 2010.
[9] Nengkun Yu. Separability of mixture of Dicke states. Physical Review A, 94(6):060101, 2016.
[10] Lluis Eriksson. The full-space bosonic and fermionic Gurvits–Barnum theorems: Exact inscribed
PPT balls in D(Sym2 (Cd )) via a universal cubic law, and universal antiunitary concurrence
1
balls yielding rsep (D(λ2 (C4 ))) = 2√
. AIRR Preprint ARR-2026-4METGHCAN181BB28, 2026.
3
12


[11] Lluis Eriksson. Multipartite PPT balls in symmetric k-qubit quantum state spaces D(Symk (C2 ))
and traceless symmetric spaces D(Sym20 (Cd )). AIRR Preprint ARR-2026-31EDA6E44R9WVB90,
2026.
[12] Kazuhiko Koike. On the decomposition of tensor products of the representations of the classical
groups: By means of the universal characters. Advances in Mathematics, 74(1):57–86, 1989.
[13] Michał Studziński, Michał Horodecki, and Marek Mozrzymas. Commutant structuring for swaps
on multiqudit systems. Journal of Physics A: Mathematical and Theoretical, 46(39):395303,
2013.
[14] William Fulton and Joe Harris. Representation Theory: A First Course. Springer, New York,
1991.

13
