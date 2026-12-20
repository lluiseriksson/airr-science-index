# Complete Resolution of the Brough-Eick Conjecture on H(4,(m1,m2,m3,1)) and S(3,(m1,m2,m3)) in Characteristic 2

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7EJEQSYZG8825VYJ/](https://airr.science/papers/ARR-2026-7EJEQSYZG8825VYJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7EJEQSYZG8825VYJ/ARR-2026-7EJEQSYZG8825VYJ-v1.pdf](https://airr.science/papers/ARR-2026-7EJEQSYZG8825VYJ/ARR-2026-7EJEQSYZG8825VYJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7EJEQSYZG8825VYJ` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem175
- **AIRR-RATING-1.4 Screening:** 7.55/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267ejeqsyzg8825vyj.v1](https://n2t.net/ark:/77985/a1arr20267ejeqsyzg8825vyj.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of the Brough-Eick Conjecture on H(4,(m1,m2,m3,1)) and S(3,(m1,m2,m3)) in Characteristic 2. AIRR.SCIENCE, ARR-2026-7EJEQSYZG8825VYJ (v1). https://airr.science/papers/ARR-2026-7EJEQSYZG8825VYJ/

```bibtex
@article{arr_2026_7ejeqsyzg8825vyj,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of the Brough-Eick Conjecture on H(4,(m1,m2,m3,1)) and S(3,(m1,m2,m3)) in Characteristic 2}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7EJEQSYZG8825VYJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-7EJEQSYZG8825VYJ/},
}
```

## Abstract

Let be any field of characteristic 2 (finite, infinite, imperfect, or algebraically closed), let = \1,2,3, \, and let H(4,m) and S(3,m') denote the graded Hamiltonian and special Lie algebras of Cartan type over with the standard pairing 1'=3, 2'=4, 3'=1, 4'=2 on H(4,m). In 2015, Brough and Eick (arXiv:1510.02289, Section~1) conjectured that H(4,(m_1,m_2,m_3,1)) S(3,(m_1,m_2,m_3)) in characteristic 2. We give a complete, unconditional classification over every field of characteristic 2 and for all (m_1,m_2,m_3) ^3: \[ H(4,(m_1,m_2,m_3,1)) S(3,(m_1,m_2,m_3)) 1 \m_1, m_3\. \] For the positive family (1 \m_1,m_3\), we exhibit an explicit, elementary Lie algebra isomorphism: H(4,(m_1,m_2,1,1)) S(3,(m_1,m_2,1)) valid for all m_1,m_2 and every field of characteristic 2, extending to m_1 = 1 via the symplectic involution swapping X_1 and X_3. For the negative family (m_1,m_3 2), we prove that the basis-independent isomorphism invariant \[ _6(L):= _ _ \x L (_L(x)) 6 \ \] satisfies _6(S(3,(m_1,m_2,m_3))) 3 for all (m_1,m_2,m_3) ^3, whereas _6(H(4,(m_1,m_2,m_3,1))) = 2 if m_2 = 1 and _6(H(4,(m_1,m_2,m_3,1))) = 1 if m_2 2. Consequently, the conjecture fails for every triple with m_1, m_3 2 over every field of characteristic 2. The minimal counterexample occurs at dimension 62, namely H(4,(2,1,2,1)) S(3,(2,1,2)), which splits dimension 62 between isomorphic pairs such as H(4,(2,2,1,1)) S(3,(2,2,1)) and non-isomorphic pairs. The proof is elementary and self-contained apart from the standard spanning description and dimension of S(3,m) and H(4,m) recalled from~ BE15. It combines a differential-algebra identity for with Poincar\'e duality on the divided-power algebra A(4,m), an analysis of codimension-1 subalgebras of an 8-dimensional subalgebra of H_0(4,m), and explicit 3 3 minors of a 10 4 linear matrix. Supporting finite exact-arithmetic checks, symbolic differential-algebra c

## Full Text

AIRR.SCIENCE · ARR-2026-7EJEQSYZG8825VYJ v1 [Mathematics] 20 Dec 2026

Complete Resolution of the Brough-Eick Conjecture on
H(4, (m1, m2, m3, 1)) and S(3, (m1, m2, m3)) in Characteristic 2
Lluis Eriksson
editor@airr.science

December 19, 2026
Abstract
Let F be any field of characteristic 2 (finite, infinite, imperfect, or algebraically closed),
let N = {1, 2, 3, . . .}, and let H(4, m) and S(3, m′ ) denote the graded Hamiltonian and special Lie algebras of Cartan type over F with the standard pairing 1′ = 3, 2′ = 4, 3′ = 1,
4′ = 2 on H(4, m). In 2015, Brough and Eick (arXiv:1510.02289, Section 1) conjectured that
H(4, (m1 , m2 , m3 , 1)) ∼
= S(3, (m1 , m2 , m3 )) in characteristic 2. We give a complete, unconditional classification over every field F of characteristic 2 and for all (m1 , m2 , m3 ) ∈ N3 :
H(4, (m1 , m2 , m3 , 1)) ∼
= S(3, (m1 , m2 , m3 )) ⇐⇒ 1 ∈ {m1 , m3 }.
For the positive family (1 ∈ {m1 , m3 }), we exhibit an explicit, elementary Lie algebra isomor∼
phism Φ : H(4, (m1 , m2 , 1, 1)) −
→ S(3, (m1 , m2 , 1)) valid for all m1 , m2 ∈ N and every field
F of characteristic 2, extending to m1 = 1 via the symplectic involution swapping X1 and
X3 . For the negative family (m1 , m3 ≥ 2), we prove that the basis-independent isomorphism
invariant

ρ6 (L) := dimF spanF x ∈ L | rk(adL (x)) ≤ 6
satisfies ρ6 (S(3, (m1 , m2 , m3 )))
≥
3 for all (m1 , m2 , m3 )
∈
N3 , whereas
ρ6 (H(4, (m1 , m2 , m3 , 1))) = 2 if m2 = 1 and ρ6 (H(4, (m1 , m2 , m3 , 1))) = 1 if m2 ≥ 2.
Consequently, the conjecture fails for every triple with m1 , m3 ≥ 2 over every field
F of characteristic 2. The minimal counterexample occurs at dimension 62, namely
H(4, (2, 1, 2, 1)) ∼
̸ S(3, (2, 1, 2)), which splits dimension 62 between isomorphic pairs such
=
as H(4, (2, 2, 1, 1)) ∼
= S(3, (2, 2, 1)) and non-isomorphic pairs. The proof is elementary and
self-contained apart from the standard spanning description and dimension of S(3, m) and
H(4, m) recalled from [1]. It combines a differential-algebra identity for Φ with Poincaré
duality on the divided-power algebra A(4, m), an analysis of codimension-1 subalgebras of an
8-dimensional subalgebra of H0 (4, m), and explicit 3 × 3 minors of a 10 × 4 linear matrix.
Supporting finite exact-arithmetic checks, symbolic differential-algebra checks, and selected
Pure-Init Lean 4.36.0 lemmas (axioms contained in {propext, Quot.sound}, with the exact
caveats and scope summarized in Appendix A) accompany the paper.

1

Introduction

The classification of finite-dimensional simple Lie algebras over algebraically closed fields of characteristic p ≥ 5 (Premet and Strade [5], Strade [7]) partitions them into classical, Cartan, and
Melikian types, with no unexpected isomorphisms between distinct Cartan families of different
rank. In characteristic 2, this rigidity breaks down substantially [2, 3, 4, 7]: the graded Lie
algebras of Cartan type W (n, m), S(n, m), H(n, m), and K(n, m) acquire additional ideals and
exceptional isomorphisms not present in larger characteristics.
In their study of graded Cartan-type Lie algebras in characteristic 2, Brough and Eick [1]
determined the simple constituents and several isomorphisms for types W , S, and H. Ob∼ S(3, (1, 1, 1)) (dimension 14) and
serving computationally via GAP that H(4, (1, 1, 1, 1)) =
∼
H(4, (2, 1, 1, 1)) = S(3, (2, 1, 1)) (dimension 30), they stated the following conjecture.
1


Conjecture 1.1 (Brough and Eick [1], Section 1). Let F be a field of characteristic 2 and let
m1 , m2 , m3 ∈ N. Then
H(4, (m1 , m2 , m3 , 1)) ∼
= S(3, (m1 , m2 , m3 )).
Note that the two algebras always have the same dimension:
dimF H(4, (m1 , m2 , m3 , 1)) = 2m1 +m2 +m3 +1 − 2 = 2 2m1 +m2 +m3 − 1 = dimF S(3, (m1 , m2 , m3 )).


Moreover, both algebras are simple over every field of characteristic 2 (by [6, Theorem 3.5, Ch. 4]
for S(3, m) and [1, Theorem 4] for H(4, m)).

1.1

Main Result and Exact Scope

Throughout this paper, F denotes an arbitrary field of characteristic 2 (finite, infinite, imperfect,
or algebraically closed), N = {1, 2, 3, . . .} denotes the set of positive integers, and H(4, m) uses
the standard symplectic pairing 1′ = 3, 2′ = 4, 3′ = 1, 4′ = 2 of [1]. All algebras are defined over
F using the truncated divided-power algebra A(n, m) specified verbatim in Section 2.
Theorem 1.2 (Complete Classification). Let F be any field of characteristic 2 and let
m1 , m2 , m3 ∈ N. Let H = H(4, (m1 , m2 , m3 , 1)) (with pairing 1′ = 3, 2′ = 4, 3′ = 1, 4′ = 2) and
S = S(3, (m1 , m2 , m3 )) over F. Then:
(a) H ∼
= S as Lie algebras over F if and only if 1 ∈ {m1 , m3 }.
(b) When m3 = 1, writing any element of A(4, (m1 , m2 , 1, 1)) uniquely as f = p + qX3 + rX4 +
sX3 X4 with p, q, r, s ∈ A(2, (m1 , m2 )), the F-linear map
Φ(DH (f )) = q + X3 D2 (p) D1 + r + X3 D1 (p) D2 + s + X3 (D1 (q) + D2 (r)) D3


∼

is a Lie algebra isomorphism H(4, (m1 , m2 , 1, 1)) −
→ S(3, (m1 , m2 , 1)) over F. When
m1 = 1, the symplectic swap X1 ↔ X3 yields H(4, (1, m2 , m3 , 1)) ∼
= H(4, (m3 , m2 , 1, 1)) ∼
=
S(3, (m3 , m2 , 1)) ∼
S(3,
(1,
m
,
m
)).
=
2
3
(c) For any finite-dimensional Lie algebra L over F, define the isomorphism invariant
ρ6 (L) := dimF spanF x ∈ L | rk(adL (x)) ≤ 6 .


Then ρ6 (S(3, (m1 , m2 , m3 ))) ≥ 3 for every (m1 , m2 , m3 ) ∈ N3 , whereas for all m1 , m3 ≥ 2
and every m2 ∈ N,
(

2 if m2 = 1,
ρ6 H(4, (m1 , m2 , m3 , 1)) =
1 if m2 ≥ 2.
∼
In particular, H =
̸ S whenever m1 , m3 ≥ 2, and Conjecture 1.1 is false. Moreover, for
′
′
m1 , m3 , m , m , m′ ≥ 2, H(4, (m1 , 1, m3 , 1)) ∼
̸ H(4, (m′ , m′ , m′ , 1)) whenever the two al=
1

2

3

1

2

3

gebras have equal dimension (i.e., m1 + m3 + 1 = m′1 + m′2 + m′3 ).

The geometric reason behind the dichotomy is transparent. In H(4, (m1 , m2 , m3 , 1)), the
fourth height is fixed at m4 = 1. The condition 1 ∈ {m1 , m3 } holds precisely when the algebra
possesses a second height-1 variable lying in the other symplectic pair from X4 (a Lagrangian pair
of height-1 variables: {X1 , X4 } or {X3 , X4 }). When m2 = 1 with m1 , m3 ≥ 2, the two height-1
variables {X2 , X4 } form a symplectic pair rather than a Lagrangian pair, and the isomorphism
breaks down immediately. At dimension 62, this produces a sharp split: H(4, (3, 1, 1, 1)) ∼
=
∼
∼
S(3, (3, 1, 1)) and H(4, (2, 2, 1, 1)) = S(3, (2, 2, 1)) hold, whereas H(4, (2, 1, 2, 1)) =
̸ S(3, (2, 1, 2))
is the unique minimal counterexample to Conjecture 1.1.
Remark 1.3 (Independence of the field and pairing). All theorems and proofs hold over every field
F of characteristic 2, without requiring F = F2 , perfection, or algebraic closure. The convention
for the symplectic pairing on H(4, m) follows [1] verbatim: 1′ = 3, 2′ = 4, 3′ = 1, 4′ = 2. If one
instead wrote the pairing as {1, 2} and {3, 4}, the condition 1 ∈ {m1 , m3 } would translate to the
invariant condition that m contains a Lagrangian pair of entries equal to 1 (i.e., 1 ∈ {m1 , m2 }
when m4 = 1).
2


2

Preliminaries

We recall the exact definitions from [1] and [6], specialized to char(F) = 2. Let n ∈ N and
m = (m1 , . . . , mn ) ∈ Nn , and set τi = 2mi − 1 for 1 ≤ i ≤ n and τ = (τ1 , . . . , τn ). Note that every
τi is odd. Write ε1 , . . . , εn for the standard basis vectors of Zn , and for a = (a1 , . . . , an ) ∈ Zn≥0
write |a| = a1 + · · · + an .
Definition 2.1 (Divided-power algebra A(n, m) in characteristic 2). Let F be any field of characteristic 2. The truncated divided-power algebra A(n, m) is the commutative associative F-algebra
with basis {X a | 0 ≤ a ≤ τ } (componentwise order), unit 1 = X 0 , and multiplication
X X =
a

where

b

( a+b
a

X a+b

0

if a + b ≤ τ,
otherwise,


Q
(k)
a+b
i
= ni=1 aia+b
is reduced modulo 2. We write Xi = X εi and Xi = X kεi .
a
i

i
By Lucas’s theorem, for ai , bi ≥ 0, aia+b
≡ 1 (mod 2) if and only if the binary expansions of
i
ai and bi are disjoint (i.e., ai & bi = 0 in bitwise notation). In particular, three properties hold
over every field F of characteristic 2:


(P1) For every 1 ≤ i ≤ n and every 0 ≤ a ≤ τ , Xi X a = X a+εi if ai is even (note ai ≤ τi − 1
automatically since τi is odd), and Xi X a = 0 if ai is odd. In particular, Xi2 = 0.
(P2) Since every τi = 2mi − 1 consists exclusively of 1-bits in binary,
0 ≤ a ≤ τ . Hence X a X b has coefficient δa+b,τ at X τ .

τ
a ≡ 1 (mod 2) for every

(P3) The special partial derivations Dj : A(n, m) → A(n, m) defined by Dj (X a ) = X a−εj if
aj ≥ 1 and Dj (X a ) = 0 if aj = 0 are pairwise commuting F-derivations satisfying the
Leibniz rule Dj (f g) = Dj (f )g +f Dj (g). Moreover, Dj (f ) = 0 if and only if every monomial
in supp(f ) has aj = 0.
j=1 fj Dj with fj ∈ A(n, m) and bracket

The Witt algebra W (n, m) consists of all derivations
n
hX
i=1

fi Di ,

n
X
j=1

i

gj Dj =

n X
n
X

Pn


fi Di (gj ) + gi Di (fj ) Dj .

j=1 i=1

Here A(n, m) is Z-graded by total degree |a|: A(n, m) =
L
by W (n, m)k = nj=1 A(n, m)k+1 Dj .

L|τ |

s=0 A(n, m)s , and W (n, m) is Z-graded

Definition 2.2 (Special algebra S(n, m) and Hamiltonian algebra H(n, m) in characteristic 2).
Let F be any field of characteristic 2.
1. For n ≥ 2 and m ∈ Nn , define div( nj=1 fj Dj ) = nj=1 Dj (fj ) and Dij (f ) = Dj (f )Di +
Di (f )Dj for 1 ≤ i < j ≤ n. The special algebra S(n, m) is the derived subalgebra (ker div)′ ,
which equals spanF {Dij (X a ) | 1 ≤ i < j ≤ n, 0 ≤ a ≤ τ } and has dimension (n −
1)(dimF A(n, m) − 1) (see [1]).
P

P

2. For n = 2r even and m ∈ Nn , set j ′ = j + r for 1 ≤ j ≤ r and j ′ = j − r for r < j ≤ n. In
characteristic 2, the sign σ(j) = ±1 equals 1 for all j. Define
DH : A(n, m) → W (n, m),

DH (f ) =

n
X

Dj (f )Dj ′ .

j=1

Then ker DH = F · 1, and the Hamiltonian algebra H(n, m) = (im DH )′ has basis {ha :=
DH (X a ) | 0 < a < τ } and dimension dimF A(n, m) − 2. For all f, g ∈ A(n, m), the Lie
bracket satisfies [DH (f ), DH (g)] = DH ({f, g}), where the Poisson bracket in characteristic
2 is
n
{f, g} =

X
j=1

3

Dj (f )Dj ′ (g).


Note that {f, g} = {g, f } and {f, f } = 0 identically in characteristic 2 (for every f, g ∈
A(n, m), pairing terms j and j ′ gives Dj (f )Dj ′ (f ) + Dj ′ (f )Dj (f ) = 0). Also, S(3, m) inherits the
grading S(3, m)k = S(3, m) ∩ W (3, m)k , and H(4, m) inherits the grading H(4, m)k = spanF {ha |
0 < a < τ, |a| = k + 2} for −1 ≤ k ≤ |τ | − 3.

3

The Positive Family: Explicit Isomorphism for 1 ∈ {m1 , m3 }

Throughout this section, let F be any field of characteristic 2.
Proposition 3.1 (Symplectic swap symmetry). For any m1 , m2 , m3 , m4 ∈ N, swapping the
variables X1 and X3 induces a Lie algebra isomorphism
∼

Σ13 : H(4, (m1 , m2 , m3 , m4 )) −
→ H(4, (m3 , m2 , m1 , m4 ))
over every field F of characteristic 2.
Proof. Define σ : A(4, (m1 , m2 , m3 , m4 )) → A(4, (m3 , m2 , m1 , m4 )) by σ(X (a1 ,a2 ,a3 ,a4 ) ) =
X (a3 ,a2 ,a1 ,a4 ) . This is an F-algebra isomorphism preserving the truncation limits 0 < a < τ
and conjugating the derivations as σ ◦ Dj = Dπ(j) ◦ σ, where π = (1 3) is the transposition swapping 1 and 3. Because π commutes with the pairing involution j 7→ j ′ (since 1′ = 3, 3′ = 1,
2′ = 4, 4′ = 2), we have
σ({f, g}) =

4
X

Dπ(j) (σ(f ))Dπ(j ′ ) (σ(g)) =

j=1

4
X

Dπ(j) (σ(f ))Dπ(j)′ (σ(g)) = {σ(f ), σ(g)}.

j=1

Thus DH (f ) 7→ DH (σ(f )) is a Lie algebra isomorphism.
Theorem 3.2 (Explicit isomorphism for m3 = 1). Let F be any field of characteristic 2 and let
m1 , m2 ∈ N. Set A = A(2, (m1 , m2 )), τ1 = 2m1 − 1, τ2 = 2m2 − 1, H = H(4, (m1 , m2 , 1, 1)), and
S = S(3, (m1 , m2 , 1)). Identify A(4, (m1 , m2 , 1, 1)) = A ⊗F A(2, (1, 1)) and A(3, (m1 , m2 , 1)) =
A ⊗F A(1, (1)), so every element f ∈ A(4, (m1 , m2 , 1, 1)) has a unique decomposition
f = p + qX3 + rX4 + sX3 X4 ,

p, q, r, s ∈ A,

with DH (f ) ∈ H corresponding uniquely to the subspace V ⊂ A4 defined by p ∈
(zero constant term) and s ∈
W (3, (m1 , m2 , 1)) by

L

a<(τ1 ,τ2 ) Aa

(zero

(τ ) (τ )
X1 1 X2 2

L

|a|≥1 Aa

coefficient). Define Φ : H →

Φ(DH (f )) = q + X3 D2 (p) D1 + r + X3 D1 (p) D2 + s + X3 (D1 (q) + D2 (r)) D3 .


(1)

∼

Then Φ is a Lie algebra isomorphism H −
→ S over F.
Proof. We verify four facts directly, using only X32 = X42 = 0, the commuting derivations D1 , D2 ,
and char(F) = 2.
Step 1: im(Φ) ⊆ S. Rewrite (1) as the sum of four terms:
Φ(DH (f )) = D12 (pX3 ) + D13 (qX3 ) + D23 (rX3 ) + sD3 .
Check each term: D12 (pX3 ) = X3 D2 (p)D1 + X3 D1 (p)D2 , D13 (qX3 ) = qD1 + X3 D1 (q)D3 , and
D23 (rX3 ) = rD2 + X3 D2 (r)D3 , whose sum matches (1) identically. The first three terms lie in S
by definition of S(3, (m1 , m2 , 1)). For the fourth term, it suffices to check every basis monomial
(a ) (a )
(a +1) (a )
s = X1 1 X2 2 with (a1 , a2 ) < (τ1 , τ2 ): if a1 < τ1 , then sD3 = D13 (X1 1 X2 2 ) ∈ S; if a2 < τ2 ,
(a ) (a +1)
then sD3 = D23 (X1 1 X2 2 ) ∈ S. Thus Φ(H) ⊆ S.
Step 2: Φ is a bijection. Suppose Φ(DH (f )) = 0 in W (3, (m1 , m2 , 1)) for f = (p, q, r, s) ∈ V .
Taking the X30 -parts of the coefficients of D1 , D2 , D3 yields q = r = s = 0. Taking the X31 -parts
4


of the coefficients of D1 , D2 yields D2 (p) = D1 (p) = 0. By property (P3), every monomial in
supp(p) has a1 = a2 = 0, so p ∈ F · 1; since (p, q, r, s) ∈ V has zero constant term, p = 0.
Hence Φ is injective. Since dimF H = 2m1 +m2 +2 − 2 = 2(2m1 +m2 +1 − 1) = dimF S, Φ is a linear
isomorphism onto S.
Step 3: Closure of V modulo constants under the Poisson bracket. Let f = (p, q, r, s) and
g = (P, Q, R, S) lie in V . Denote D1 , D2 by subscripts 1, 2 for brevity. Using X32 = X42 = 0 and
char(F) = 2:
D1 (f )D3 (g) = (p1 + q1 X3 + r1 X4 + s1 X3 X4 )(Q + SX4 )
= p1 Q + q1 QX3 + (p1 S + r1 Q)X4 + (q1 S + s1 Q)X3 X4 ,
D2 (f )D4 (g) = (p2 + q2 X3 + r2 X4 + s2 X3 X4 )(R + SX3 )
= p2 R + (p2 S + q2 R)X3 + r2 RX4 + (r2 S + s2 R)X3 X4 .
Symmetrizing over (f, g) gives {f, g} = (u0 , u3 , u4 , u34 ), where:
u0 = p1 Q + qP1 + p2 R + rP2 ,

(2)

u3 = (q1 Q + qQ1 ) + (p2 S + sP2 ) + (q2 R + rQ2 ),

(3)

u4 = (r2 R + rR2 ) + (p1 S + sP1 ) + (r1 Q + qR1 ),

(4)

u34 = D1 (qS + sQ) + D2 (rS + sR).

(5)

(τ )

(τ )

Notice that u34 ∈ im D1 + im D2 , so its X1 1 X2 2 coefficient is automatically 0. While u0
may have a nonzero constant term u0 (0, 0) (for example {X1 , X3 } = 1), replacing u0 by ũ0 =
^
u0 − u0 (0, 0) yields the unique representative {f,
g} = (ũ0 , u3 , u4 , u34 ) ∈ V of DH ({f, g}) ∈ H,
without changing DH ({f, g}) (since DH (1) = 0) or D1 (u0 ), D2 (u0 ) (since D1 (1) = D2 (1) = 0).
Step 4: Φ preserves the Lie bracket. Write Φ(DH (f )) = (v1 + w1 X3 )D1 + (v2 + w2 X3 )D2 +
(v3 + w3 X3 )D3 with
v1 = q,

v2 = r,

v3 = s,

w1 = p2 ,

w2 = p1 ,

w3 = q1 + r2 ,

W1 = P2 ,

W2 = P1 ,

W3 = Q1 + R2 .

and analogously for g with capitals (Vi , Wi ):
V1 = Q,

V2 = R,

V3 = S,

Using X32 = 0, the bracket [Φ(DH (f )), Φ(DH (g))] has Dk -component ck + dk X3 (k = 1, 2, 3),
where
ck = (v1 Vk,1 + v2 Vk,2 + v3 Wk ) + (V1 vk,1 + V2 vk,2 + V3 wk ),
dk = (v1 Wk,1 + w1 Vk,1 + v2 Wk,2 + w2 Vk,2 + w3 Wk )
+ (V1 wk,1 + W1 vk,1 + V2 wk,2 + W2 vk,2 + W3 wk ).
We verify c1 = u3 , c2 = u4 , c3 = u34 , d1 = D2 (u0 ), d2 = D1 (u0 ), and d3 = D1 (u3 ) + D2 (u4 ) in
characteristic 2:
• c1 = (qQ1 + rQ2 + sP2 ) + (Qq1 + Rq2 + Sp2 ) = u3 .
• c2 = (qR1 + rR2 + sP1 ) + (Qr1 + Rr2 + Sp1 ) = u4 .
• c3 = qS1 +rS2 +s(Q1 +R2 ) + Qs1 +Rs2 +S(q1 +r2 ) = D1 (qS +sQ)+D2 (rS +sR) = u34 .


• d1 : using W1,1 = P12 and W1,2 = P22 , expand
d1 = qP12 + p2 Q1 + rP22 + p1 Q2 + (q1 + r2 )P2
+ Qp12 + P2 q1 + Rp22 + P1 q2 + (Q1 + R2 )p2 .
In characteristic 2, the pairs p2 Q1 + Q1 p2 and q1 P2 + P2 q1 cancel, leaving
d1 = (p12 Q + p1 Q2 + q2 P1 + qP12 ) + (p22 R + p2 R2 + r2 P2 + rP22 ) = D2 (u0 ).
5


• d2 : symmetrically (exchanging indices 1 ↔ 2, q ↔ r, Q ↔ R),
d2 = (p11 Q + p1 Q1 + q1 P1 + qP11 ) + (p12 R + p2 R1 + r1 P2 + rP12 ) = D1 (u0 ).
• d3 : since div(Φ(DH (f ))) = div(Φ(DH (g))) = 0 and ker div is a Lie subalgebra of
W (3, (m1 , m2 , 1)), the divergence of [Φ(DH (f )), Φ(DH (g))] is 0. Its X30 -component gives
d3 + D1 (c1 ) + D2 (c2 ) = 0, so d3 = D1 (c1 ) + D2 (c2 ) = D1 (u3 ) + D2 (u4 ).
(The identity d3 = D1 (u3 ) + D2 (u4 ) also holds directly as a differential polynomial over F2 without appealing to div; both checks are confirmed symbolically in scripts/hp_check.py.) Since
^
Φ(DH ({f, g})) = Φ(DH ({f,
g})) has components (u3 , u4 , u34 , D2 (ũ0 ), D1 (ũ0 ), D1 (u3 ) + D2 (u4 ))
and Dj (ũ0 ) = Dj (u0 ) (j = 1, 2), we conclude that Φ([DH (f ), DH (g)]) = [Φ(DH (f )), Φ(DH (g))]
for all f, g ∈ V , i.e., for all elements of H.

Corollary 3.3. If F is any field of characteristic 2 and m1 , m2 , m3 ∈ N satisfy 1 ∈ {m1 , m3 },
then H(4, (m1 , m2 , m3 , 1)) ∼
= S(3, (m1 , m2 , m3 )).
Proof. If m3 = 1, this is Theorem 3.2. If m1 = 1, Proposition 3.1 gives H(4, (1, m2 , m3 , 1)) ∼
=
H(4, (m3 , m2 , 1, 1)), Theorem 3.2 gives H(4, (m3 , m2 , 1, 1)) ∼
= S(3, (m3 , m2 , 1)), and coordinate
∼ S(3, (1, m2 , m3 )).
permutation X1 ↔ X3 gives S(3, (m3 , m2 , 1)) =

4

The Negative Family: Exact Determination of ρ6 for m1 , m3 ≥ 2

Throughout this section, let F be any field of characteristic 2, and let L be a finite-dimensional
Lie algebra over F. The quantity
ρ6 (L) := dimF spanF x ∈ L | rk(adL (x)) ≤ 6


is manifestly invariant under Lie algebra isomorphism over F.

4.1

Lower Bound on ρ6 (S(3, m))

Proposition 4.1. Let F be any field of characteristic 2 and let m = (m1 , m2 , m3 ) ∈ N3 . Then
ρ6 (S(3, m)) ≥ 3.
Proof. Set τ = (2m1 − 1, 2m2 − 1, 2m3 − 1) and M = |τ | − 2 ≥ 1. Consider the standard
L
grading S =
k≥−1 Sk with Sk = S ∩ W (3, m)k . An element of W (3, m)M +1 has the form
P
P
u = 3i=1 ci X τ Di , whose divergence is 3i=1 ci X τ −εi . Since X τ −ε1 , X τ −ε2 , X τ −ε3 are linearly
independent, ker div ∩W (3, m)M +1 = 0, and clearly W (3, m)k = 0 for all k > M + 1. Hence
Sk = 0 for all k > M .
In degree M , the three elements
D12 (X τ ) = X τ −ε2 D1 + X τ −ε1 D2 ,
D13 (X τ ) = X τ −ε3 D1 + X τ −ε1 D3 ,
D23 (X τ ) = X τ −ε3 D2 + X τ −ε2 D3
lie in SM . They are linearly independent over F: if c12 D12 (X τ ) + c13 D13 (X τ ) + c23 D23 (X τ ) = 0,
inspecting the coefficients of X τ −ε2 D1 , X τ −ε3 D1 , and X τ −ε3 D2 gives c12 = c13 = c23 = 0.
Moreover, SM = spanF {D12 (X τ ), D13 (X τ ), D23 (X τ )}: every generator Dij (X a ) of S(3, m) is
homogeneous of degree |a| − 2 ≤ |τ | − 2 = M , with equality only when a = τ . Thus dimF SM = 3.
For any x ∈ SM , grading forces [x, Sk ] ⊆ SM +k = 0 for all k ≥ 1. Hence
im(adS (x)) = [x, S−1 ] + [x, S0 ] ⊆ [x, S−1 ] + SM .
Since dimF S−1 ≤ dimF W (3, m)−1 = 3 and dimF SM = 3, we obtain rk(adS (x)) ≤ 3 + 3 = 6 for
every x ∈ SM . Therefore SM ⊆ {x ∈ S | rk(adS (x)) ≤ 6}, and ρ6 (S) ≥ dimF SM = 3.
6


4.2

Graded Reduction and Poincaré Duality on H(4, m)

For the remainder of this section, fix m = (m1 , m2 , m3 , m4 ) ∈ N4 with m1 , m3 ≥ 2, set τi = 2mi −1,
T = |τ | = τ1 + τ2 + τ3 + τ4 ≥ 8, and write H = H(4, m). Note that m4 = 1 is our main case,
though every lemma below except Lemma 4.4(b) holds for arbitrary m4 ∈ N as well.
−3
Lemma 4.2 (Lowest-degree rank inequality). Let H = Tk=−1
Hk be the standard grading of
H(4, m), and let x ∈ H \ {0} have lowest nonzero homogeneous component xs ∈ Hs−2 (1 ≤ s ≤
T − 1). Then rk(adH (x)) ≥ rk(adH (xs )).

L

Proof. Let v1 , . . . , vt be a basis of im(adH (xs )) consisting of homogeneous elements (which exists
because adH (xs ) is homogeneous of degree s − 2). Choose homogeneous y1 , . . . , yt ∈ H with
yr ∈ Hkr and [xs , yr ] = vr ∈ Hkr +s−2 . Then [x, yr ] = vr + (terms of degree > kr + s − 2). If
Pt
of kr + s − 2 among those r with
r=1 αr [x, yr ] = 0 with some αr ̸= 0, let d be the minimum
P
αr ̸= 0. The homogeneous component of degree d is kr +s−2=d αr vr = 0, contradicting linear
independence of v1 , . . . , vt .
For any f ∈ A(4, m)s with 2 ≤ s ≤ T − 2, define
r1 (f ) := dimF spanF {D1 (f ), D2 (f ), D3 (f ), D4 (f )},

r0 (f ) := dimF DH (f ), H0 .


Note that DH is injective on A(4, m)d for every 1 ≤ d ≤ T − 1, so r1 (f ) = dimF [DH (f ), H−1 ]
(since {f, Xi } = Di′ (f )) and r0 (f ) = dimF {{f, g} | g ∈ A(4, m)2 }.
Lemma 4.3 (Poincaré duality for adjoint ranks). Define the bilinear form ⟨u, v⟩ := [X τ ](uv) on
A(4, m) (the coefficient of X τ in uv). Then:
(i) ⟨·, ·⟩ restricts to a nondegenerate pairing A(4, m)d × A(4, m)T −d → F for every 0 ≤ d ≤ T .
(ii) For all f, b, g ∈ A(4, m), ⟨{f, b}, g⟩ = ⟨b, {g, f }⟩.
(iii) For every f ∈ A(4, m)s with 2 ≤ s ≤ T − 2,
dimF [DH (f ), HT −s−1 ] = r1 (f ),
and hence rk(adH (DH (f ))) ≥ 2r1 (f ).
(iv) For every f ∈ A(4, m)s with 2 ≤ s ≤ T − 3,
dimF [DH (f ), HT −s−2 ] = r0 (f ),
and hence rk(adH (DH (f ))) ≥ 2r1 (f ) + 2r0 (f ).
Proof. (i) follows directly from property (P2): ⟨X a , X b ⟩ = δa+b,τ , so the bases {X a : |a| = d} and
{X τ −a : |a| = d} are dual.
(ii) For any u ∈ A(4, m) and 1 ≤ j ≤ 4, ⟨Dj (u), 1⟩ = [X τ ](Dj (u)) = 0 because Dj (X a )
never has j-th exponent τj . By the Leibniz rule, ⟨Dj (u), v⟩ = ⟨u, Dj (v)⟩ for all u, v ∈ A(4, m) in
characteristic 2. Therefore,
⟨{f, b}, g⟩ =

4
X

⟨Dj ′ (b), gDj (f )⟩ =

j=1

4
X

⟨b, Dj ′ (g)Dj (f ) + gDj ′ Dj (f )⟩.

j=1

Pairing j with j ′ , the terms g(Dj ′ Dj (f ) + Dj Dj ′ (f )) = 2gDj Dj ′ (f ) vanish in characteristic 2,
P
leaving 4j=1 ⟨b, Dj (f )Dj ′ (g)⟩ = ⟨b, {f, g}⟩ = ⟨b, {g, f }⟩.
(iii) Consider the linear maps L1 : A(4, m)T −s+1 → A(4, m)T −1 , b 7→ {f, b}, and R1 :
A(4, m)1 → A(4, m)s−1 , g 7→ {g, f }. By (i) and (ii), L1 and R1 are adjoint with respect to the nondegenerate pairings on (AT −1 , A1 ) and (AT −s+1 , As−1 ), so dimF im(L1 ) = dimF im(R1 ) = r1 (f ).
7


Since 2 ≤ s ≤ T − 2, both T − s + 1 and T − 1 lie in {1, . . . , T − 1}, where DH is injective, so
dimF [DH (f ), HT −s−1 ] = r1 (f ). The target degrees s − 1 and T − 1 are distinct since s ≤ T − 2,
giving rk(adH (DH (f ))) ≥ r1 (f ) + r1 (f ) = 2r1 (f ).
(iv) Identical argument for L0 : A(4, m)T −s → A(4, m)T −2 and R0 : A(4, m)2 → A(4, m)s ,
valid since 2 ≤ s ≤ T − 3 puts both T − s and T − 2 in {1, . . . , T − 1}. Now the four target degrees
s − 1 < s < T − 2 < T − 1 are pairwise distinct, yielding rk(adH (DH (f ))) ≥ 2r1 (f ) + 2r0 (f ).

4.3

Top Degree s = T − 1 and Lowest Degree s = 1

Lemma 4.4 (Top degree dichotomy). Let x =
F of characteristic 2.

i=1 ci hτ −εi ∈ HT −3 (s = T − 1) over any field

P4

(a) If ck ̸= 0 for some k ∈ {1, 2, 3, 4} with mk ≥ 2, then dimF [x, H−1 ] = 4 and dimF [x, H0 ] = 4,
so rk(adH (x)) ≥ 8.
(b) For m1 , m3 ≥ 2 and m4 = 1, every x ∈ spanF {hτ −εi | mi = 1} satisfies rk(adH (x)) ≤ 6.
Proof. (a) Fix k with ck ̸= 0 and mk ≥ 2 (so τk ≥ 3 is odd).
P
P
First, [x, hεj ′ ] = 4i=1 ci hτ −εi −εj (setting ha = 0 if aj < 0). Suppose 4j=1 λj [x, hεj ′ ] = 0.
Since τk ≥ 3, the exponent τ − 2εk is valid and occurs only in [x, hεk′ ] with coefficient ck ; thus
λk ck = 0, so λk = 0. Then for every j ̸= k, the exponent τ − εk − εj is valid and occurs with
coefficient λj ck + λk cj = λj ck = 0, so λj = 0. Hence dimF [x, H−1 ] = 4.
Second, we show [x, H0 ] = HT −3 (dimension 4). Since mk ≥ 2, the element h2εk lies in H0 ,
and
[x, h2εk ] =

4
X

ci DH Xk Dk′ (X τ −εi ) .


i=1

Here Xk multiplies X τ −εi −εk′ , whose k-th exponent is τk (odd) for i ̸= k and τk −1 (even) for i = k
(as k ̸= k ′ ). By property (P1), only i = k survives, giving [x, h2εk ] = ck hτ −εk′ , so hτ −εk′ ∈ [x, H0 ].

Next,

[x, hεk +εk′ ] =

4
X

ci (τk − δik ) + (τk′ − δik′ ) hτ −εi = ck hτ −εk + ck′ hτ −εk′


i=1

(since τk , τk′ are odd), so hτ −εk ∈ [x, H0 ]. Finally, for each j ∈
/ {k, k ′ }, hεk +εj ′ ∈ H0 satisfies
[x, hεk +εj ′ ] =

4
X

ci DH Xk Dj (X τ −εi ) + Xj ′ Dk′ (X τ −εi ) = ck hτ −εj + cj ′ hτ −εk′


i=1

by property (P1), because Xk Dj (X τ −εi ) survives iff i = k and Xj ′ Dk′ (X τ −εi ) survives iff i =
j ′ . Since hτ −εk′ ∈ [x, H0 ] and ck ̸= 0, we obtain hτ −εj ∈ [x, H0 ] for both j ∈
/ {k, k ′ }. Thus
dimF [x, H0 ] = 4. As HT −4 and HT −3 are distinct graded pieces, rk(adH (x)) ≥ 4 + 4 = 8.
(b) Let x ∈ spanF {hτ −εi | mi = 1}. Clearly [x, Hk ] = 0 for all k ≥ 1 since Hk = 0 for
k > T − 3, so im(adH (x)) = [x, H−1 ] + [x, H0 ].
• If m2 ≥ 2, then x = c4 hτ −ε4 . Here [x, hε2 ] = c4 hτ −2ε4 = 0 (since τ4 = 1),
so dimF [x, H−1 ] ≤ 3. For H0 , using τ1 , τ2 , τ3 odd and D4 (X τ −ε4 ) = 0, we obtain
(2)
(2)
(2)
{X τ −ε4 , X1 } = {X τ −ε4 , X3 } = {X τ −ε4 , X2 } = {X τ −ε4 , X1 X3 } = {X τ −ε4 , X1 X2 } =
{X τ −ε4 , X2 X3 } = 0, while {X τ −ε4 , X2 X4 } = X τ −ε4 , {X τ −ε4 , X1 X4 } = X τ −ε3 , and
{X τ −ε4 , X3 X4 } = X τ −ε1 . Thus [x, H0 ] ⊆ spanF {hτ −ε1 , hτ −ε3 , hτ −ε4 }, dimension ≤ 3, giving
rk(adH (x)) ≤ 3 + 3 = 6.
• If m2 = 1, then x = c2 hτ −ε2 + c4 hτ −ε4 . Here [x, hε4 ] = c4 hτ −ε2 −ε4 and [x, hε2 ] = c2 hτ −ε2 −ε4
are proportional (since τ2 = τ4 = 1), so dimF [x, H−1 ] ≤ 3. On the 8-element basis of
(2)
(2)
H0 , the same parity check gives {x, X1 } = {x, X3 } = {x, X1 X3 } = 0, {x, X2 X4 } = x,
8


{x, X1 X2 } = c2 X τ −ε3 , {x, X1 X4 } = c4 X τ −ε3 , {x, X2 X3 } = c2 X τ −ε1 , and {x, X3 X4 } =
c4 X τ −ε1 . Thus [x, H0 ] ⊆ spanF {x, hτ −ε1 , hτ −ε3 }, dimension ≤ 3, giving rk(adH (x)) ≤
3 + 3 = 6.
Lemma 4.5 (Lowest degree s = 1). If m1 , m3 ≥ 2 and 0 ̸= x = DH (f ) ∈ H−1 (f ∈ A(4, m)1 ),
then rk(adH (x)) ≥ 7.
Proof. Write f = 4j=1 cj Xj and pick k with ck ̸= 0. For each of the 7 nonempty subsets
Q
U ⊆ {1, 2, 3, 4} \ {k ′ }, define bU = Xk′ j∈U Xj . Because every τj ≥ 1 and τ1 , τ3 ≥ 3, each bU
satisfies 0 < bU < τ , so hbU ∈ H. Then
P

{f, bU } =

4
X

ci Di′ (bU ) = ck

i=1

Y

Xj + Xk′ · terms independent of Xk′ .


j∈U

Notice every exponent in {f, bU } lies in {0, 1} and the total degree is |U | ≥ 1, so neither 1 nor
P
P
X τ occurs (since τ1 , τ3 ≥ 3). If U µU [x, hbU ] = 0 in H, then U µU {f, bU } = 0 in A(4, m).
P
Q
Taking the ak′ = 0 projection gives ck U µU j∈U Xj = 0, hence µU = 0 for all U . Thus
rk(adH (x)) ≥ 7.

4.4

The Subalgebra g ≤ H0 and Ruling Out r1 (f ) ≤ 2

Since m1 , m3 ≥ 2, the 8 elements
e = h2ε1 ,
a1 = hε1 +ε2 ,

f0 = h2ε3 ,

h1 = hε1 +ε3 ,

a2 = hε1 +ε4 ,

h2 = hε2 +ε4 ,

b1 = hε2 +ε3 ,

b2 = hε3 +ε4

all lie in H0 and span an 8-dimensional Lie subalgebra g ⊆ H0 . Its nonzero brackets (symmetric
in characteristic 2) are precisely:
[e, f0 ] = h1 ,

[e, b1 ] = a1 ,

[e, b2 ] = a2 ,

[h1 , u] = [h2 , u] = u (u ∈ {a1 , a2 , b1 , b2 }),

[f0 , a1 ] = b1 ,

[f0 , a2 ] = b2 ,

[a1 , b2 ] = [a2 , b1 ] = h1 + h2 .

In particular, g′ := [g, g] = spanF {h1 , h2 , a1 , a2 , b1 , b2 } has dimension 6.
Lemma 4.6 (Codimension-1 subalgebras of g). Over any field F of characteristic 2, every subalgebra K ⊆ g of codimension at most 1 contains g′ .
Proof. If K = g this is trivial. Otherwise write K = ker(φ) for a nonzero F-linear functional
φ : g → F.
First suppose φ(a1 ) ̸= 0; rescaling φ, assume φ(a1 ) = 1, and set ŷ = y + φ(y)a1 ∈ K for all
y ∈ g. Since [e, a1 ] = [a1 , b1 ] = 0 and [e, b1 ] = a1 , we have
[ê, b̂1 ] = [e, b1 ] + φ(b1 )[e, a1 ] + φ(e)[a1 , b1 ] = a1 ∈ K,
contradicting φ(a1 ) = 1. Thus φ(a1 ) = 0. The exact same identity gives φ(a2 ) = 0 (from
[ê, b̂2 ] = a2 ), φ(b1 ) = 0 (from [fˆ0 , â1 ] = b1 ), and φ(b2 ) = 0 (from [fˆ0 , â2 ] = b2 ).
Hence a1 , a2 , b1 , b2 ∈ K, so [a1 , b2 ] = h1 + h2 ∈ K, yielding φ(h1 ) = φ(h2 ) =: γ. If γ ̸= 0, then
e + γ −1 φ(e)h1 ∈ K and f0 + γ −1 φ(f0 )h1 ∈ K. Since [h1 , e] = [h1 , f0 ] = 0, their bracket is [e, f0 ] =
h1 ∈ K, contradicting φ(h1 ) = γ ̸= 0. Thus φ(h1 ) = φ(h2 ) = 0, and g′ ⊆ ker(φ) = K.
Lemma 4.7 (Structure of g′ -invariants in A(4, m)s ). Let 0 ̸= f =
(2 ≤ s ≤ T − 2) satisfy {f, g} = 0 for all g ∈ g′ . Then r1 (f ) = 4.

P

|a|=s αa X

a

∈ A(4, m)s

Proof. First, {f, X1 X3 } = a (a1 + a3 )αa X a = 0 and {f, X2 X4 } = a (a2 + a4 )αa X a = 0 imply
that every a ∈ supp(f ) satisfies a1 ≡ a3 (mod 2) and a2 ≡ a4 (mod 2).
Second, we show αa = 0 for every all-even a ∈ [0, τ ] with |a| = s ≥ 2. Pick any index k with
ak ≥ 2, and choose the off-diagonal pair as follows:
P

P

9


• k = 1: use {f, X2 X3 } = X2 D1 (f ) + X3 D4 (f ) at c = a − ε1 + ε2 (parity (1, 1, 0, 0));
• k = 2: use {f, X1 X4 } = X1 D2 (f ) + X4 D3 (f ) at c = a − ε2 + ε1 (parity (1, 1, 0, 0));
• k = 3: use {f, X1 X2 } = X1 D4 (f ) + X2 D3 (f ) at c = a − ε3 + ε2 (parity (0, 1, 1, 0));
• k = 4: use {f, X1 X2 } = X1 D4 (f ) + X2 D3 (f ) at c = a − ε4 + ε1 (parity (1, 0, 0, 1)).
In each case, since all τr are odd and ar are even, we have ar ≤ τr − 1, so 0 ≤ c ≤ τ is valid; by
property (P1) and the parity condition a1 ≡ a3 , a2 ≡ a4 (mod 2), only one term contributes to
X c with coefficient αa . Thus αa = 0.
Third, for every all-even b with |b| = s − 2 and b + (1, 1, 1, 1) ≤ τ , set c = b + ε2 + ε3 ∈ [0, τ ]
(parity (0, 1, 1, 0)). In {f, X2 X3 } = X2 D1 (f ) + X3 D4 (f ), the coefficient of X c is αb+ε1 +ε3 +
αb+ε2 +ε4 = 0, so αb+ε1 +ε3 = αb+ε2 +ε4 =: db . Every a ∈ [0, τ ] with parity (1, 0, 1, 0) or (0, 1, 0, 1)
has this form since b ≤ τ − (1, 1, 1, 1) holds automatically for even b ≤ τ .
Combining the three steps,
f=

αa X a +

X
|a|=s
a≡(1,1,1,1) (mod 2)

db X b+ε1 +ε3 + X b+ε2 +ε4 .

X


|b|=s−2
b≡(0,0,0,0) (mod 2)

Now we prove that D1 (f ), D2 (f ), D3 (f ), D4 (f ) are linearly independent over F by splitting into
two cases (note that differentiating a positive even coordinate of a db -pair produces Hammingweight-3 terms, so the full supports of the four derivatives can overlap; we isolate disjoint sectors
explicitly):
• Case A: Some db ̸= 0. Project each Dj (f ) onto the subspace of A(4, m)s−1 spanned by
monomials whose exponent vector modulo 2 has Hamming weight 1. Differentiating any
all-odd monomial X a produces a monomial of parity weight 3, and differentiating a positive even coordinate br ≥ 2 of X b+ε1 +ε3 or X b+ε2 +ε4 flips an even coordinate to odd
while leaving both odd coordinates intact, also producing parity weight 3. Thus the only
Hamming-weight-1 contributions come from differentiating the odd coordinates of the db pairs, yielding:
πwt 1 (D1 f ) =

X

db X b+ε3

(parity (0, 0, 1, 0)),

db X b+ε4

(parity (0, 0, 0, 1)),

db X b+ε1

(parity (1, 0, 0, 0)),

db X b+ε2

(parity (0, 1, 0, 0)).

b

πwt 1 (D2 f ) =

X
b

πwt 1 (D3 f ) =

X
b

πwt 1 (D4 f ) =

X
b

Since some db ̸= 0, all four projections are nonzero, and they lie in the four pairwise
P
distinct parity sectors of Hamming weight 1. Hence if 4j=1 µj Dj (f ) = 0, applying πwt 1
gives µ1 = µ2 = µ3 = µ4 = 0.
• Case B: db = 0 for all b. Then f = a≡(1,1,1,1) αa X a with some αa ̸= 0. Each Dj (f )
is nonzero (since every aj is odd, hence ≥ 1) and is supported exclusively in the single Hamming-weight-3 parity sector obtained from (1, 1, 1, 1) by setting coordinate j to
0: namely (0, 1, 1, 1), (1, 0, 1, 1), (1, 1, 0, 1), and (1, 1, 1, 0). These four parity sectors are
pairwise distinct, so D1 (f ), D2 (f ), D3 (f ), D4 (f ) are linearly independent.
P

In both cases, r1 (f ) = 4.
Corollary 4.8 (Universal bound r0 (f ) ≥ 2 whenever r1 (f ) ≤ 3). Let m1 , m3 ≥ 2, let 2 ≤ s ≤
T − 2, and let 0 ̸= f ∈ A(4, m)s satisfy r1 (f ) ≤ 3. Then r0 (f ) ≥ 2.
10


Proof. Suppose r0 (f ) ≤ 1. Then dimF (g·f ) ≤ r0 (f ) ≤ 1, so the annihilator K = {g ∈ g | {g, f } =
0} is a subalgebra of g of codimension at most 1. By Lemma 4.6, g′ ⊆ K. By Lemma 4.7,
r1 (f ) = 4, contradicting r1 (f ) ≤ 3.

4.5

The Remaining Cases: r1 (f ) = 1, and r1 (f ) = 2 at s = T − 2

Lemma 4.9 (Rank-1 derivative case). Let m1 , m3 ≥ 2, let 2 ≤ s ≤ T −2, and let 0 ̸= f ∈ A(4, m)s
satisfy r1 (f ) = 1. Then rk(adH (DH (f ))) ≥ 7.
Proof. Since r1 (f ) = 1, there exist 0 ̸= u ∈ A(4, m)s−1 and 0 ̸= λ = (λ1 , λ2 , λ3 , λ4 ) ∈ F4 such that
Dj (f ) = λj u for all 1 ≤ j ≤ 4. Let N Z = {j | λj ̸= 0} and Z = {j | λj = 0}. By property (P3),
every j ∈ Z satisfies aj = 0 for all a ∈ supp(f ) and all a ∈ supp(u).
(s)
Case 1: |N Z| = 1, say N Z = {k}. Then aj = 0 for all j ̸= k, so f = cXk with c ∈ F×
and 2 ≤ s ≤ τk (hence mk ≥ 2). We exhibit 7 explicit basis elements hb ∈ H whose brackets
(s)
(s−1)
{Xk , b} = Xk
Dk′ (b) are 7 distinct nonzero monomials in A(4, m) strictly between degrees 0
and T :
• If k ∈ {1, 3}, then k ′ ∈ {1, 3} has τk′ ≥ 3; let {u1 , u2 } = {2, 4} (with τu1 , τu2 ≥ 1). Take b
from the seven monomials
Xk′ Xu1 ,

Xk′ Xu2 ,

Xk′ Xu1 Xu2 ,

(2)

Xk′ ,

• If k ∈ {2, 4}, then τk′ ≥ 1 and τ1 , τ3
(2)
(2)
(2)
(2)
{X1 , X3 , X1 X3 , X1 , X1 X3 , X3 , X1 X3 }.

(2)

Xk′ Xu1 ,
≥

3.

(2)

(2)

Xk′ Xu1 Xu2 .

Xk′ Xu2 ,
Take b

=

Xk′ q for q

∈

In both subcases, every b satisfies 0 < b < τ , and Dk′ (b) yields 7 distinct nonzero monomials
(s−1)
independent of Xk . Multiplying by Xk
(where 1 ≤ s − 1 ≤ τk − 1) yields 7 distinct basis
elements of H, so rk(adH (DH (f ))) ≥ 7.
Case 2: |N Z| ≥ 2. First, we show s ≤ T − 3. Pick any monomial X b with b ∈ supp(u) (so
|b| = s − 1). For every active index i ∈ N Z, we have u = λ−1
i Di (f ), so bi ≤ τi − 1 (since Di lowers
the i-th exponent by 1 and every exponent of f is at most τi ). For every inactive index i ∈ Z,
we have bi = 0 ≤ τi − 1 (since τi ≥ 1). Summing over i = 1, 2, 3, 4 gives
s − 1 = |b| =

4
X
i=1

bi ≤

4
X

(τi − 1) = T − 4,

i=1

and therefore s ≤ T − 3.
Second, we show r0 (f ) ≥ 3. Pick k ∈ N Z such that mk′ ≥ 2; such k exists because otherwise
mk′ = 1 for all k ∈ N Z, which (since m1 , m3 ≥ 2) forces N Z ⊆ {2, 4} and |N Z| ≥ 2, hence
N Z = {2, 4} and m2 = m4 = 1, leaving f = cX2 X4 (s = 2) which has r1 (f ) = 2, a contradiction.
P
For any g ∈ A(4, m)2 , we have {f, g} = ℓ(g)u where ℓ(g) = 4j=1 λj Dj ′ (g) ∈ A(4, m)1 . Let
L1 = ℓ(A(4, m)2 ) ⊆ A(4, m)1 . Taking g = Xk′ Xj (j ̸= k ′ ) gives ℓ(g) = λk Xj + λj ′ Xk′ , and taking
(2)
g = Xk′ (valid since mk′ ≥ 2) gives ℓ(g) = λk Xk′ . Because λk ̸= 0, these four linear forms span
all of A(4, m)1 , so dimF L1 = 4.
P
Next, bound the kernel Ku = {ℓ = 4j=1 µj Xj ∈ A(4, m)1 | ℓu = 0}. Since Di Dj (f ) =
Dj Di (f ), we have λj Di (u) = λi Dj (u) for all i, j. Setting v = λ−1
k Dk (u) ∈ A(4, m)s−2 gives
P4
Dj (u) = λj v for all 1 ≤ j ≤ 4. For any ℓ = j=1 µj Xj ∈ Ku , the product rule Dj (Xi u) =
δij u + Xi Dj (u) (valid in A(4, m) in characteristic 2) yields
0 = Dj (ℓu) = µj u + ℓDj (u) = µj u + λj (ℓv)

(1 ≤ j ≤ 4).

If ℓv = 0, then µj = 0 for all j (as u ̸= 0), so ℓ = 0. Otherwise ℓv ̸= 0, and comparing
coefficients with any j ∈ N Z shows ℓv = cu for some c ∈ F× , forcing µj = cλj for all j. Hence
P
Ku ⊆ F · 4j=1 λj Xj , so dimF Ku ≤ 1.
Therefore r0 (f ) = dimF (L1 u) = dimF L1 − dimF (L1 ∩ Ku ) ≥ 4 − 1 = 3. Since s ≤ T − 3,
Lemma 4.3(iv) gives rk(adH (DH (f ))) ≥ 2(1) + 2(3) = 8 > 6.
11


Lemma 4.10 (Degree s = T − 2 with r1 (f ) = 2). Let m1 , m3 ≥ 2 and let 0 ̸= f ∈ A(4, m)T −2
satisfy r1 (f ) = 2. Then m2 = m4 = 1, f = cX τ −ε2 −ε4 for some c ∈ F× , r0 (f ) = 4, and
rk(adH (DH (f ))) ≥ 8.
Proof. Write f in the complementary basis of A(4, m)T −2 :
f=

qij X τ −εi −εj +

X

X

qkk X τ −2εk ,

k:mk ≥2

1≤i<j≤4

setting qji = qij and qkk = 0 whenever mk = 1. Any vector λ = (λ1 , λ2 , λ3 , λ4 ) ∈ F4 satisfying
P4
j=1 λj Dj (f ) = 0 must annihilate the coefficients of every monomial in A(4, m)T −3 . In particular, collecting the coefficients of the monomials X τ −εi −εj −εk (1 ≤ i < j < k ≤ 4) and X τ −εi −2εj
(i ̸= j, mj ≥ 2) (and omitting the triple-deficit rows X τ −3εj for mj ≥ 2, which are not needed
below) gives M (Q)λT = 0, where:
q23
q24

q
 34

 0

q12
M (Q) = 
q
 13

q14

q33

 0
0


q13
q14
0
q34
q11
0
0
0
q33
0

q12
0
q14
q24
0
q11
0
q13
q23
q34

0
q12 

q13 


q23 

0
,
0

q11 


0

0
q33


q22 q12 0
0


extra rows for m2 ≥ 2 :  0 q23 q22 0 
0 q24 0 q22




(and analogously three extra rows for m4 ≥ 2, obtained by exchanging indices 2 and 4). Since
ker(D∗ (f )) ⊆ ker M (Q), we have rk(M (Q)) ≤ r1 (f ). Assume r1 (f ) = 2, so rk(M (Q)) ≤ 2 and
every 3 × 3 minor of M (Q) vanishes over F (with char(F) = 2). Indexing rows 0, . . . , 12 and
columns 0, . . . , 3 from 0:
3 = 0 =⇒ q
1. Rows (4, 5, 6), columns (1, 2, 3) give det = q11
11 = 0.
3 = 0 =⇒ q
2. Rows (7, 8, 9), columns (0, 1, 3) give det = q33
33 = 0.
3 = 0 =⇒ q
3. If m2 ≥ 2, rows (10, 11, 12), columns (0, 2, 3) give det = q22
22 = 0. (Symmetrically q44 = 0 if m4 ≥ 2.)
3 = 0 =⇒
4. With q11 = q22 = q33 = q44 = 0: rows (5, 0, 2), columns (0, 1, 3) give det = q13
q13 = 0.
3 = 0 =⇒ q
5. With q13 = 0: rows (4, 0, 1), columns (0, 2, 3) give det = q12
12 = 0; rows (6, 1, 2),
3
columns (0, 1, 2) give det = q14 = 0 =⇒ q14 = 0.
3 = 0 =⇒ q
6. With q12 = q14 = 0: rows (8, 0, 3), columns (0, 2, 3) give det = q23
23 = 0; rows
3
(9, 2, 3), columns (0, 1, 2) give det = q34 = 0 =⇒ q34 = 0.

7. Only q24 can be nonzero, so f = q24 X τ −ε2 −ε4 with q24 ̸= 0. If m2 ≥ 2, rows (12, 1, 3),
3 = 0, a contradiction. Symmetrically m = 1.
columns (0, 1, 2) give det = q24
4
Hence m2 = m4 = 1 and f = cX τ −ε2 −ε4 (c ∈ F× ). Since the exponents of X2 and X4 in f are 0,
property (P1) implies that the four elements
{f, X2 X3 } = cX τ −ε1 −ε4 ,

{f, X4 X3 } = cX τ −ε1 −ε2 ,

{f, X2 X1 } = cX τ −ε3 −ε4 ,

{f, X4 X1 } = cX τ −ε2 −ε3

12


are four distinct nonzero monomials in A(4, m)T −2 , giving r0 (f ) ≥ 4. Moreover, the remaining
(2)
(2)
(2)
(2)
four basis elements X1 , X3 , X1 X3 , X2 X4 of A(4, m)2 (recall m2 = m4 = 1, so X2 , X4 do not
exist) all satisfy {f, g} = 0: since τ1 , τ3 are odd and the X2 , X4 exponents of f are 0, property (P1)
gives X1 D3 (f ) = X3 D1 (f ) = 0, {f, X1 X3 } = (τ1 + τ3 )f = 0, and {f, X2 X4 } = (0 + 0)f = 0.
Hence r0 (f ) = 4. Since the target degrees T − 3, T − 2, T − 1 of [DH (f ), H−1 ], [DH (f ), H0 ],
and [DH (f ), H1 ] are pairwise distinct, Lemma 4.3(iii) yields rk(adH (DH (f ))) ≥ 2r1 (f ) + r0 (f ) ≥
4 + 4 = 8.

4.6

Proof of Theorem 1.2

Proof of Theorem 1.2. Part (b) is proved in Theorem 3.2 and Proposition 3.1, establishing the
“if” direction of part (a).
For part (c) and the “only if” direction of part (a), let m1 , m3 ≥ 2 and let H =
H(4, (m1 , m2 , m3 , 1)) over any field F of characteristic 2. We claim that


x ∈ H | rk(adH (x)) ≤ 6 = spanF {hτ −εi | mi = 1}.

The inclusion ⊇ is Lemma 4.4(b). Conversely, let 0 ̸= x ∈ H satisfy rk(adH (x)) ≤ 6, and let
xs = DH (f ) ∈ Hs−2 (f ∈ A(4, m)s , 1 ≤ s ≤ T −1) be its lowest nonzero homogeneous component.
By Lemma 4.2, rk(adH (xs )) ≤ 6.
• s = 1 is impossible by Lemma 4.5 (rk ≥ 7).
• Suppose 2 ≤ s ≤ T − 2. By property (P3) and DH (f ) ̸= 0, we have r1 (f ) ≥ 1.
– If r1 (f ) = 4, Lemma 4.3(iii) gives rk(adH (xs )) ≥ 8.
– If r1 (f ) = 3, Corollary 4.8 gives r0 (f ) ≥ 2; since the target degrees s − 1 < s < T − 1
are distinct, Lemma 4.3(iii) gives rk(adH (xs )) ≥ 2(3) + 2 = 8.
– If r1 (f ) = 2 and s ≤ T − 3, Corollary 4.8 gives r0 (f ) ≥ 2, and Lemma 4.3(iv) gives
rk(adH (xs )) ≥ 2(2) + 2(2) = 8.
– If r1 (f ) = 2 and s = T − 2, Lemma 4.10 gives rk(adH (xs )) ≥ 8.
– If r1 (f ) = 1, Lemma 4.9 gives rk(adH (xs )) ≥ 7.
Thus every case with 2 ≤ s ≤ T − 2 contradicts rk(adH (xs )) ≤ 6.
• Therefore s = T − 1, so x = xT −1 ∈ HT −3 . By Lemma 4.4(a), x ∈ spanF {hτ −εi | mi = 1}.
Hence ρ6 (H) = |{i ∈ {1, 2, 3, 4} | mi = 1}|, which equals 2 if m2 = 1 and 1 if m2 ≥ 2. By
Proposition 4.1, ρ6 (S(3, (m1 , m2 , m3 ))) ≥ 3 > ρ6 (H), so H =
̸∼ S.

5

Computational Summary

Table 1 records the exact finite checks executed by scripts/verify_zero_float.py (zero
floating-point operations, AST audit (0, 0, 0), byte-identical manifest replay). These checks serve
strictly as independent verification alongside the general all-(m1 , m2 , m3 ), all-field proofs in Sections 3 and 4.

6

Conclusion

We have completely resolved the 2015 conjecture of Brough and Eick [1] over every field F of
characteristic 2 (finite, infinite, imperfect, or algebraically closed) and for all (m1 , m2 , m3 ) ∈ N3 ,
using the standard symplectic pairing 1′ = 3, 2′ = 4, 3′ = 1, 4′ = 2 of [1]. The isomorphism
H(4, (m1 , m2 , m3 , 1)) ∼
= S(3, (m1 , m2 , m3 )) holds if and only if 1 ∈ {m1 , m3 }. For 1 ∈ {m1 , m3 },
13


Table 1: Exact computational verification of small and boundary cases over F2 .
H(4, m)

Comparison algebra

dim

Pairs / combos checked

H(4, (1, 1, 1, 1))
H(4, (2, 1, 1, 1))
H(4, (1, 2, 1, 1))
H(4, (3, 1, 1, 1))
H(4, (1, 3, 1, 1))
H(4, (2, 2, 1, 1))
H(4, (1, 1, 2, 1))
H(4, (1, 2, 2, 1))

S(3, (1, 1, 1))
S(3, (2, 1, 1))
S(3, (1, 2, 1))
S(3, (3, 1, 1))
S(3, (1, 3, 1))
S(3, (2, 2, 1))
H(4, (2, 1, 1, 1))
H(4, (2, 2, 1, 1))

14
30
30
62
62
62
30
62

91 bracket pairs
435 bracket pairs
435 bracket pairs
1891 bracket pairs
1891 bracket pairs
1891 bracket pairs
435 swap pairs
1891 swap pairs

H(4, (2, 1, 2, 1))
H(4, (2, 2, 2, 1))
H(4, (3, 1, 2, 1))

S(3, (2, 1, 2))
S(3, (2, 2, 2))
S(3, (3, 1, 2))

62
126
126

15 top; 255 deg T − 2
15 top; 511 deg T − 2
15 top; all r1 = 1

Status / ρ6
Isomorphic (Φ)
Isomorphic (Φ)
Isomorphic (Φ)
Isomorphic (Φ)
Isomorphic (Φ)
Isomorphic (Φ)
Isomorphic (Σ13 )
Isomorphic (Σ13 )
Non-iso (ρ6 : 2 vs ≥ 3)
Non-iso (ρ6 : 1 vs ≥ 3)
Non-iso (ρ6 : 2 vs ≥ 3)

the explicit map Φ of Theorem 3.2 (composed with Proposition 3.1 when m1 = 1) gives a
direct isomorphism; for m1 , m3 ≥ 2, the intrinsic adjoint-rank invariant ρ6 strictly separates
H(4, (m1 , m2 , m3 , 1)) (ρ6 = 2 if m2 = 1, ρ6 = 1 if m2 ≥ 2) from S(3, (m1 , m2 , m3 )) (ρ6 ≥ 3). The
minimal counterexample is the 62-dimensional pair H(4, (2, 1, 2, 1)) ∼
̸ S(3, (2, 1, 2)).
=

A

Artifact Inventory, Verification Commands, and Lean Scope

This appendix provides a self-contained inventory of every verification artifact in
the
accompanying
MIT-licensed
repository
https://github.com/lluiseriksson/
brough-eick-cartan-isomorphism so that all claims can be audited independently. (No
git commit SHA is hardcoded inside this manuscript; the mathematical proofs in Sections 3
and 4 stand independently of the computational checks below.)

A.1

Scripts, Tests, and Commands

A.2

Scope of Pure-Init Lean 4.36.0 Formalization

The Lean module lean/BroughEick.lean formalizes the combinatorial, algebraic-template, and
finite-certificate lemmas summarized in Table 3. It does not formalize the full divided-power
algebra A(n, m) or infinite families of Lie algebras H(4, m) and S(3, m) inside Lean; the complete general proofs of Theorems 1.2 and 3.2, Proposition 4.1, and Lemmas 4.2, 4.3, 4.4, 4.5,
4.7, 4.9, and 4.10 are given in full mathematical detail in Sections 3 and 4. All axioms reported by lean/AuditAxioms.lean are contained in {propext, Quot.sound}. (Specifically, the
12 arithmetic and finite-type theorems use {propext, Quot.sound}, and the 13 ring, field, parity,
and Φ theorems use {propext} only.) Note that Table 3 summarizes the formal statements in
lean/BroughEick.lean; exact formal hypotheses appear directly in the Lean source file.
Remark A.1 (Finite-check scope). All computational checks in Table 1 are performed over F2 (plus
sparse 1- and 2-variable checks of M (Q) over F4 ). The exhaustive checks of rk(adH (x)) at degree
s = T − 2 cover all 255 nonzero F2 -vectors for H(4, (2, 1, 2, 1)) and all 511 nonzero F2 -vectors
for H(4, (2, 2, 2, 1)); the full proof for arbitrary (m1 , m2 , m3 ) and every field F of characteristic 2
rests on the analytic lemmas in Section 4.

References
[1] T. Brough and B. Eick, Graded Lie algebras of Cartan type in characteristic 2,
arXiv:1510.02289 (2015).
14


Table 2: Verification scripts and exact commands (all line endings LF via .gitattributes).
File

Command

Verified scope

scripts/verify_zero_float.py

python3
scripts/verify_zero_float.py
–check

scripts/hp_check.py

python3 scripts/hp_check.py

tests/test_all.py

pytest -v -W error
tests/test_all.py

scripts/check_tex_parity.py

python3
scripts/check_tex_parity.py

lean/

cd lean && lake build BroughEick
AuditAxioms && lake env
leanchecker –fresh BroughEick

SHA256SUMS

sha256sum -c SHA256SUMS

Zero-float AST audit (0, 0, 0); exact F2 /F4
checks in Table 1; 255 codim-1 functionals
on g; 255/511 F2 and sparse F4 checks on
M (Q); Poincaré duality on all basis
elements of (2, 1, 2, 1), (2, 2, 2, 1), (3, 1, 2, 1);
g′ -invariant dims; byte-identical replay of
results/verification_manifest.json.
SymPy mod-2 differential-algebra
verification of all 6 bracket and 2
divergence components of Φ; 9 symbolic
3 × 3 minors of M (Q) mod 2; 50-digit
mpmath dimension consistency check.
8 automated unit/regression tests covering
AST audit, manifest replay, Φ, Σ13 , g,
M (Q), Stop /Htop , and hp_check.py.
Automated consistency check of Table 1
entries and theorem counts against
results/verification_manifest.json and
lean/BroughEick.lean.
Pure-Init Lean 4.36.0
(-DwarningAsError=true), zero Mathlib,
zero sorry, zero Classical.choice, zero
native_decide.
LF-normalized SHA-256 checksums for all
tracked repository artifacts.

[2] G. Brown, Families of simple Lie algebras of characteristic two, Comm. Algebra 23 (1995),
no. 3, 941-954.
[3] I. Kaplansky, Some simple Lie algebras of characteristic 2, in Lie Algebras and Related Topics,
Lecture Notes in Math. 933, Springer, Berlin, 1982, pp. 127-129.
[4] L. Lin, Nonalternating Hamiltonian algebra P (n, m) of characteristic two, Comm. Algebra
21 (1993), no. 2, 399-411.
[5] A. Premet and H. Strade, Classification of finite dimensional simple Lie algebras in prime
characteristics, in Representations of Algebraic Groups, Quantum Groups, and Lie Algebras,
Contemp. Math. 413, Amer. Math. Soc., Providence, RI, 2006, pp. 185-214.
[6] H. Strade and R. Farnsteiner, Modular Lie Algebras and Their Representations, Monographs
and Textbooks in Pure and Applied Mathematics 116, Marcel Dekker, New York, 1988.
[7] H. Strade, Simple Lie Algebras over Fields of Positive Characteristic. I. Structure Theory, de
Gruyter Expositions in Mathematics 38, Walter de Gruyter, Berlin, 2004.

15


Table 3: Summary of the 25 audited theorems in lean/BroughEick.lean (Pure-Init Lean
4.36.0).
Theorem name

Summary of formal statement (with
hypotheses)

Axioms

dim_eq_all

∀m1 , m2 , m3 ∈ N,
2(2m1 +m2 +m3 − 1) = 2m1 +m2 +m3 +1 − 2
Pairing on Fin 4 is an involution
Swap 1 ↔ 3 on Fin 4 is an involution
Swap 1 ↔ 3 commutes with pairing
r1 ≥ 4 ⇒ 2r1 ≥ 8
r1 = 3 ∧ r0 ≥ 1 ⇒ 2r1 + r0 ≥ 7
r1 = 2 ∧ r0 ≥ 3 ⇒ 2r1 + r0 ≥ 7
r1 = 2 ∧ r0 ≥ 2 ⇒ 2r1 + 2r0 ≥ 8
r1 = 1 ∧ r0 ≥ 3 ⇒ 2r1 + 2r0 ≥ 8
For t0 , t2 ≥ 3,
Pt1 , t3 ≥ 1, nzCount ≥ 2 ⇒
maxDegNZ ≤
ti − 3
P
For t0 , t2 ≥ 3, t1 , t3 ≥ 1, each ti ≤
tj − 3
For m1 , m3 ≥ 2, |{i : mi = 1}| is 2 (m2 = 1)
or 1 (m2 ≥ 2), both < 3
The 8 parity vectors in F42 (4 of wt. 3, 4 of
wt. 1) used in Lemma 4.7 are distinct
det3 = a3 for lower-tri template over
Char2Ring (matches q11 , q33 , q22 , q13 , q12 , q14 )
det3 = a3 for upper-tri template over
Char2Ring (matches transposes of the above)
0 a 0
det3 = a3 for a 0 0 over Char2Ring
0 b a
(matches q23 and q24 )

0 0 a
det3 = a3 for a 0 b over Char2Ring (matches
0 a 0
q34 after row swap (1, 2) and col swap (0, 1))
Assuming IsCodim1Subalg over Char2Field,
φ(a1 ) = 0
Assuming IsCodim1Subalg over Char2Field,
φ(a2 ) = 0
Assuming IsCodim1Subalg over Char2Field,
φ(b1 ) = 0
Assuming IsCodim1Subalg over Char2Field,
φ(b2 ) = 0
Assuming IsCodim1Subalg over Char2Field,
φ vanishes on all 6 basis elements of g′
All 14 images of Φ on H(4, (1, 1, 1, 1)) are
div-free (decide)
All 14 × 14 brackets preserved by Φ on
(1, 1, 1, 1) (decide)
All 14 images of Φ on (1, 1, 1, 1) have unique
pivot bits (decide)

propext, Quot.sound

sympPair_involutive
swap13_involutive
swap13_preserves_pairing
rank_bound_r1_ge4
rank_bound_r1_eq3
rank_bound_r1_eq2_top
rank_bound_r1_eq2_low
rank_bound_r1_eq1_low
r1_eq1_deg_bound_ge2
r1_eq1_single_var_bound
rho6_separation
parity_sectors_injective
det3_lower_tri
det3_upper_tri
det3_q23_block
det3_q34_block
g_codim1_a1_zero
g_codim1_a2_zero
g_codim1_b1_zero
g_codim1_b2_zero
g_codim1_contains_derived
phi1111_div_free
phi1111_preserves_brackets
phi1111_lin_indep

16

propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext
propext
propext
propext
propext
propext
propext
propext
propext
propext
propext
propext
propext
