# Non-Commutative Schrijver Theory on the Quantum Birkhoff Polytope: Geodesic Log-Convexity, Comonotonic Congruence Trace-Log Duality, and Symplectic Spherical 2-Design Phase Separation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3CBHQHXKXX9VPRWM/](https://airr.science/papers/ARR-2026-3CBHQHXKXX9VPRWM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3CBHQHXKXX9VPRWM/ARR-2026-3CBHQHXKXX9VPRWM-v1.pdf](https://airr.science/papers/ARR-2026-3CBHQHXKXX9VPRWM/ARR-2026-3CBHQHXKXX9VPRWM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3CBHQHXKXX9VPRWM` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Combinatorics, Operator Theory
- **Keywords:** mixed discriminant, quantum Birkhoff polytope, Schrijver inequality, Bethe permanent, Kubo-Ando geometric mean, operator monotonicity, spherical 2-designs, SIC-POVM, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.60/10 (5★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263cbhqhxkxx9vprwm.v1](https://n2t.net/ark:/77985/a1arr20263cbhqhxkxx9vprwm.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Commutative Schrijver Theory on the Quantum Birkhoff Polytope: Geodesic Log-Convexity, Comonotonic Congruence Trace-Log Duality, and Symplectic Spherical 2-Design Phase Separation. AIRR.SCIENCE, ARR-2026-3CBHQHXKXX9VPRWM (v1). https://airr.science/papers/ARR-2026-3CBHQHXKXX9VPRWM/

```bibtex
@article{arr_2026_3cbhqhxkxx9vprwm,
  author  = {Lluis Eriksson},
  title   = {{Non-Commutative Schrijver Theory on the Quantum Birkhoff Polytope: Geodesic Log-Convexity, Comonotonic Congruence Trace-Log Duality, and Symplectic Spherical 2-Design Phase Separation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3CBHQHXKXX9VPRWM (v1)},
  url     = {https://airr.science/papers/ARR-2026-3CBHQHXKXX9VPRWM/},
}
```

## Abstract

We develop the analytical, operator-theoretic, and geometric foundations of non-commutative Schrijver and Bethe-Schrijver theory for mixed discriminants D_n(A_1,...,A_n) on the quantum Birkhoff polytope Q_n(C) across all dimensions n >= 2. We prove five self-contained theorems: (1) Riemannian geodesic log-convexity D_n(X_1 #_t Y_1,...,X_n #_t Y_n) <= D_n(X)^{1-t} D_n(Y)^t under Kubo-Ando geometric means for all n >= 1; (2) an all-n comonotonic congruence trace-log inequality tr(Q log(GMG)) <= tr(Q(log M + log G^2)) via exterior powers and Lowner operator monotonicity, automatically satisfied by (Q, Q(I_n-Q)) for every density matrix Q in D_n(C), yielding a Quantum Schrijver to Quantum Bethe Free Energy bridge and a variational duality for Gurvits's operator capacity; (3) the universal Weierstrass Loewner sandwich A_k <= M_k <= I_n and tr(M_k) >= 2, all-n balanced mixed-rank projection bounds, and an exact Q_3 support-irregularity capacity obstruction Cap((1/2)P) = 25/32 < 1; (4) global Q_3(C) Quantum Schrijver with constant 4/3 via a trace-completing shift and 27 Re tr(XYZ) <= tr((X+Y+Z)^3), together with the sharper 2/3-exponent Bethe-Schrijver bound D_3(A) >= (prod Psi_3(lambda(A_k)))^{2/3}; and (5) exact all-n rank-2 boundary classification D_n(P) = 1 + sum_{|S|>=2} |det(V_{S,S})|^2 >= 1, the universal symplectic spherical 2-design wall 5/3 across n=4 and all n >= 6 via explicit algebraic generators {4,6,7,9}, the exact global rank-2 floor 7/4 on Q_3(C), and the rational cyclic skew-Paley breaking 421/256 < 5/3 at n=5. All 29 core algebraic and combinatorial lemmas are formalized in Init-only Lean 4.36.0 (-DwarningAsError=true, zero sorryAx, zero Classical.choice) and verified alongside an AST-audited zero-float symbolic suite.

## Full Text

Non-Commutative Schrijver Theory on the Quantum
Birkhoff Polytope:
Geodesic Log-Convexity, Comonotonic Congruence
Trace-Log Duality,
and Symplectic Spherical 2-Design Rank-2 Bounds
Lluís Eriksson
December 8, 2026

Abstract
Q
Alexander Schrijver’s 1998 permanental inequality per(A ◦ (Jn − A)) ≥ i,j (1 − Aij ) on
the Birkhoff polytope Bn and Leonid Gurvits’s 2011 Bethe–Schrijver inequality per(A) ≥
Q
1−Aij
occupy a central position at the intersection of permanent theory, real-stable
i,j (1 − Aij )
polynomials, and statistical physics. Motivated by lifting this framework
Pnto the quantum
Birkhoff polytope Qn (C) = {A = (A1 , . . . , An ) : Ak ∈ H+
,
tr(A
)
=
1,
k
n
k=1 Ak = In } of
doubly stochastic tuples of positive semidefinite matrices, we investigate the non-commutative
Schrijver and Bethe–Schrijver inequalities for mixed discriminants Dn (A1 , . . . , An ) and establish
five self-contained structural theorems spanning all dimensions n ≥ 2:
1. Riemannian Geodesic Log-Convexity of Mixed Discriminants (Theorem 1.2):
For all n ≥ 1, all Xk , Yk ∈ H++
n , and all t ∈ [0, 1], Dn (X1 #t Y1 , . . . , Xn #t Yn ) ≤
Dn (X1 , . . . , Xn )1−t Dn (Y1 , . . . , Yn )t , where X#t Y is the Kubo–Ando weighted geometric mean.
2. Comonotonic Congruence Trace-Log Inequality and Bethe–Schrijver Scaling
Duality (Theorem 1.3): Using Abel layer-cake decomposition, exterior-power functoVk
riality
(GM G), and Löwner’s operator monotonicity of log, we give a seven-line all-n
proof that tr(Q log(GM G)) ≤ tr(Q(log M + log G2 )) whenever Q, M ∈ H++
commute and
n
are comonotonic and G ∈ H++
n . Since qi + qj ≤ tr(Q) = 1 holds for every density matrix
Q ∈ Dn (C), the pair (Q, Q(In − Q)) is automatically comonotonic for all n ≥ 2, yielding
an unconditional all-n operator-scaling bridge from Quantum Schrijver to the Quantum
Bethe Free Energy lower bound log Dn (A) ≥ FBethe (A; Q) as well as a variational duality
for Gurvits’s operator capacity.
3. Universal Weierstrass Sandwich, Balanced Projections, and Exponential CapacityBarrier Obstruction (Theorem 1.4): For all n ≥ 2 and all A ∈ Qn (C), Mk =
Ak (In − Ak )/ det(In − Q
Ak ) satisfies Ak ⪯ Mk ⪯ In and tr(Mk ) ≥ 2 (proved via an exact
merging induction for (1 − pj ) ≤ e2 (p)). We prove Quantum Schrijver and Quantum
Bethe–Schrijver for all-n balanced mixed-rank projection tuples Aj = kj−1 Pj ∈ Qn (C),
and we prove a sharp exponential non-commutative capacity obstruction: unlike Bn where
rank-2 supports are automatically 2-regular, on our spherical 2-design rank-2 boundary
tuples in Qn (C) (n ≥ 6), Gurvits’s exact truncated degree-2 capacity bound satisfies
2
Qn
1
( i=1 g(min(2, i))) Cap(P ) = 2 Cap( 12 P ) ≤ (n+2)
2n+1 ≤ 2 < 1 (decaying exponentially to 0
5
while Dn (P ) = 3 > 1).
4. Global Q3 (C) Quantum Schrijver and 23 -Exponent Bethe–Schrijver Theorems
(Theorem 1.5): For all A ∈ Q3 (C), we prove D3 (A1 (I3 −A1 ), A2 (I3 −A2 ), A3 (I3 −A3 )) ≥
Q3
4
k=1 det(I3 − Ak ) via a trace-completing shift and the universal three-matrix PSD trace
3
inequality 27 Re tr(XY Z) ≤ tr((X + Y + Z)3 ), together with the sharper global Bethe–
Q3
Schrijver bound D3 (A) ≥ ( k=1 Ψ3 (λ(Ak )))2/3 .

1


5. Rank-2 Boundary Limits and Symplectic Spherical 2-Design Bounds Across All
n ≥ 3 (Theorem 1.6): Via the implicit function theorem and Perron–Frobenius invertibility, we construct exact
P rank-2 Qn (C) limits around any orthonormal basis satisfying
Dn (P1 , . . . , Pn ) = 1 + |S|≥2 | det(VS,S )|2 ≥ 1 for every zero-diagonal unit-column matrix
V with irreducible |V |2 . While all non-negative classical V obey Dn (P ) ≥ 2, quantum
phase cancellation breaks p
2 across every dimension n ≥ 3: balanced symplectic rank-2
matrices Vjk = det(zj , zk )/ n/2 satisfy Dn (P ) ≥ 53 with equality if and only if the Bloch
vectors form a spherical 2-design on S 2 . Constructing explicit algebraic generators
for
√
n ∈ {4, 6, 7, 9} (including the n = 4 SIC-POVM tetrahedron and an explicit Q( 7) design
e Q det(In − Ak ) ≤ 5 < 7 < 2 for n = 4 and all n ≥ 6.
at n = 7) proves inf Qn (C) Dn (A)/
3
4
On Q3 (C), every rank-2 tuple satisfies D3 (P ) ≥ 74 with sharp infimum 74 . At the unique
non-2-design dimension n = 5, the rational cyclic skew-symmetric Paley matrix V = 12 S5
5
breaks strictly below 53 to 421
256 = 1.64453125 < 3 .
All core scalar, algebraic, and combinatorial lemmas are machine-verified in a standalone constructive Init-only Lean 4.36.0 development (30 theorems, zero sorryAx, zero Classical.choice,
-DwarningAsError=true) and an AST-audited zero-float symbolic suite.

1

Introduction and Main Results

1.1

From Classical Schrijver–Bethe Theory to the Quantum Birkhoff Polytope

Let Hn denote the real Euclidean space of n × n complex Hermitian matrices, H+
n ⊂ Hn the cone
+ the open cone of positive definite matrices. For
of positive semidefinite matrices, and H++
⊂
H
n
n
A1 , . . . , An ∈ Hn , the mixed discriminant is the multilinear polarization of the determinant,
n
X
∂n
det
x k Ak
Dn (A1 , . . . , An ) :=
∂x1 · · · ∂xn x=0
k=1



!

=

X

(−1)n−|S| det

∅̸=S⊆[n]


X

Ak  .

(1)

k∈S

When each Ak = diag(ak,1 , . . . , ak,n ) is diagonal, Dn (A1 , . . . , An ) reduces identically to the matrix
permanent per(ak,j ). The natural non-commutative analogue of the Birkhoff polytope Bn of n × n
doubly stochastic matrices is the quantum Birkhoff polytope (the convex compact set of doubly
stochastic n-tuples of density operators, cf. [2, 5, 6]):
(

Qn (C) :=

n
A = (A1 , . . . , An ) ∈ (H+
n)

: tr(Ak ) = 1 (1 ≤ k ≤ n),

n
X

)

Ak = In .

(2)

k=1

We write Dn (C) := {Q ∈ H+
n : tr(Q) = 1} for the set of n × n quantum density matrices.

In 1989, Bapat [2] conjectured the non-commutative van der Waerden inequality Dn (A1 , . . . , An ) ≥
n!/nn for all A ∈ Qn (C), which Gurvits [6, 7] proved via capacity preservation of H-stable polyP
nomials pA (x) = det( nk=1 xk Ak ). In the classical commutative setting A ∈ Bn , however, two
strictly deeper structural inequalities hold:
• Schrijver’s continuous permanental inequality (1998) [16]: For every A = (aij ) ∈ Bn ,
eij = aij (1 − aij ),
setting a
n
Y

e ≥
per(A)

(1 − aij ).

(3)

i,j=1

• Gurvits’s Bethe–Schrijver inequality (2011) [8]: Using KKT duality on the Bethe free
energy functional together with (3), Gurvits proved that for every A ∈ Bn ,
per(A) ≥

n
Y

(1 − aij )1−aij ,

(4)

i,j=1

and more generally log per(A) ≥ maxQ∈Bn i,j Qij log(Aij /Qij ) + (1 − Qij ) log(1 − Qij )
for
√ every entrywise positive A (later complemented by the tight upper bound per(A) ≤
( 2)n Bethe(A) of Anari and Rezaei [1]).
P

2


Because (1 − aij )1−aij is strictly log-convex in aij around 1/n, (4) automatically upgrades van
der Waerden’s bound to an O(1)-exponent quantitative stability law on Bn . By contrast, in the
non-commutative setting Qn (C), recent quantitative Bapat–Gurvits stability bounds [4] obtained
P
via the single-step capacity drop only yield an O(1/n)-exponent in nk=1 ∥Ak − n1 In ∥2F , leaving
the non-commutative lifts of (3) and (4) completely open.
For A = (A1 , . . . , An ) ∈ Qn (C), define the spectral Bethe–Schrijver functional
Ψn (λ(Ak )) :=

n
Y

1 − λi (Ak )

1−λi (Ak )


= exp tr (In − Ak ) log(In − Ak ) ,

(5)

i=1
n
with the convention 00 = 1, and for any n-tuple A = (A1 , . . . , An ) ∈ (H++
n ) and Q =
(Q1 , . . . , Qn ) ∈ Qn (C), define the Quantum Bethe Free Energy

FBethe (A; Q) :=

n h
X

i

tr Qk (log Ak − log Qk ) + tr (In − Qk ) log(In − Qk ) .


(6)

k=1

This motivates two central non-commutative conjectures:
Conjecture 1.1 (Quantum Schrijver and Quantum Bethe–Schrijver Conjectures). For every
n ≥ 2 and every A = (A1 , . . . , An ) ∈ Qn (C):
Dn A1 (In − A1 ), . . . , An (In − An ) ≥


Dn (A1 , . . . , An ) ≥

n
Y
k=1
n
Y

det(In − Ak ),

(7)

Ψn (λ(Ak )).

(8)

k=1

1.2

Summary of Main Theorems

We develop the analytical, operator-theoretic, and geometric foundations of non-commutative
Schrijver theory on Qn (C) across all dimensions n ≥ 2. Every proof in this paper is completely
self-contained.
Theorem 1.2 (Riemannian Geodesic Log-Convexity of Mixed Discriminants). Let n ≥ 1. For ev1/2
−1/2
−1/2
1/2
ery X1 , . . . , Xn , Y1 , . . . , Yn ∈ H++
and every t ∈ [0, 1], let Xk #t Yk := Xk (Xk Yk Xk )t Xk
n
be the Kubo–Ando weighted geometric mean [10]. Then
Dn X1 #t Y1 , . . . , Xn #t Yn


≤ Dn (X1 , . . . , Xn )1−t Dn (Y1 , . . . , Yn )t .

(9)

In particular,
for every A ∈ Qn (C) with 0 ≺ Ak ≺ In , the map s 7→ log Dn A1 (In −A1 )s , . . . , An (In −

An )s is convex on R.
In classical Bethe–Schrijver theory, Gurvits [8] passes from (3) to (4) via diagonal scaling
aij = eαi +βj qij (1 − qij ). In the non-commutative setting, the natural operator-scaling relation is
congruence Ak = eαk G Qk (In − Qk ) G with G ∈ H++
n , where G fails to commute with Qk . Our
second main theorem resolves this non-commutativity obstacle in full generality via an exact
exterior-power trace-logarithm inequality.
Theorem 1.3 (Comonotonic Congruence Trace-Log Inequality and Scaling Duality).
(a) (Comonotonic Congruence Inequality) Let n ≥ 1, let Q, M ∈ H++
be commuting positive
n
definite matrices that are comonotonic (meaning (qi − qj )(mi − mj ) ≥ 0 for all eigenvalue
pairs in a common eigenbasis), and let G ∈ H++
n . Then
tr Q log(GM G) ≤ tr Q(log M + log(G2 )) .


3

(10)


(b) (Universal Density-Matrix Specialization) For every n ≥ 2, every density matrix Q ∈ Dn (C)
with Q ≻ 0, and every G ∈ H++
n , the pair (Q, Q(In − Q)) is comonotonic because qi + qj ≤
tr(Q) = 1, and consequently
tr Q log(G Q(In − Q) G) ≤ tr Q log(Q(In − Q)) + tr Q log(G2 ) ,


(11)

εK
with exact equality for all Q ∈ D2 (C) and all G ∈ H++
2 . Moreover, along G(ε) = e
(K ∈ Hn ), G = In is a critical point with exact second-variation Hessian

h
i
d2
εK
εK 
tr
Q
log(e
M
e
)
−
tr
Q(log
M
+
2εK)
dε2 ε=0

mi + mj
1−
2L(mi , mj )

qi − qj
=2
|Kij | (mi + mj )
mi − mj
1≤i<j≤n
X

2

!

≤ 0,

(12)

where L(a, b) = (a − b)/(log a − log b) is the logarithmic mean (with L(a, a) = a).
n
(c) (Quantum Schrijver =⇒ Quantum Bethe Free Energy Bridge) If A = (A1 , . . . , An ) ∈ (H++
n )
α
++
admits a Quantum Schrijver scaling Ak = e k G Qk (In − Qk ) G with αk ∈ R, G ∈ Hn , and
Q ∈ Qn (C), then

log Dn (A1 , . . . , An ) ≥ FBethe (A; Q) + log

Dn (Q1 (In − Q1 ), . . . , Qn (In − Qn ))
Qn
.
k=1 det(In − Qk )

(13)

(d) (Operator-Capacity Variational Duality) For all A1 , . . . , An ∈ H++
n , defining Cap(A) :=
Pn
Qn
inf x∈Rn++ det( k=1 xk Ak )/ k=1 xk , we have
log Cap(A1 , . . . , An ) ≥

sup

n
X

tr Qk (log Ak − log Qk ) ,

(14)


Q∈Qn (C) k=1

and at any operator-Sinkhorn congruence scaling Ak = eαk GQSink
G with G ∈ H++
and
n
k
Sink
α
∗
e
k
Q
∈ Qn (C) (obtained from an invertible scaling Ak = e C Qk C via the polar decomposie k U ∗ ∈ Qn (C)), the non-commutative deficit satisfies
tion C = GU by setting QSink
:= U Q
k
log Cap(A) −

n
X

tr QSink
(log Ak − log QSink
)
k
k


k=1

=

n h
X

i

tr QSink
(log QSink
+ log G2 ) − tr QSink
log(GQSink
G)
k
k
k
k


≥ 0,

k=1

which vanishes whenever [G, QSink
] = 0 for all k (in particular on Bn , recovering exact
k
classical Sinkhorn duality).
For any A ∈ Qn (C) with det(In − Ak ) > 0, define the renormalized Schrijver matrices
Mk :=

Ak (In − Ak )
,
det(In − Ak )

Wk := In − Mk

(1 ≤ k ≤ n),

(15)

so that (7) is equivalent to Dn (M1 , . . . , Mn ) ≥ 1. Let g(k) := ((k − 1)/k)k−1 for integer k ≥ 2,
with g(1) := 1.
Theorem 1.4 (Weierstrass Loewner Sandwich, Balanced Projections, and Capacity Barrier).
(a) (Universal Loewner Sandwich) For all n ≥ 2 and every A ∈ Qn (C) with det(In − Ak ) > 0
(i.e. λmax (Ak ) < 1),
Ak ⪯ M k ⪯ I n ,
0 ⪯ W k ⪯ I n − Ak ,

tr(Mk ) ≥ 2,

tr(Wk ) ≤ n − 2,

n
X
k=1

4

Wk ⪯ (n − 1)In .

(16)


(b) (All-n Balanced Mixed-Rank Projections) For all n ≥ 2 and every tuple A ∈ Qn (C) of the
form Aj = k1j Pj , where each Pj ∈ H+
n is an orthogonal projection of rank kj ∈ {1, . . . , n},
both (7) and (8) hold unconditionally:
Dn A1 (In − A1 ), . . . , An (In − An ) ≥


n
Y

det(In − Aj ),

j=1

Dn (A1 , . . . , An ) ≥

n
Y

g(kj ) =

j=1

n
Y

Ψn (λ(Aj )).

j=1

(c) (Exponential Non-Commutative Support-Irregularity and Gurvits Capacity Obstruction) On
the classical polytope Bn , every tuple A ∈ Bn whose rows all have support size 2 necessarily has
P
2-regular support ( nk=1 Pk = 2In ), forcing Cap( 12 P ) = 1, Gurvits’s exact truncated degree-2
Qn
bound ( i=1 g(min(2, i))) Cap(P ) = 2 Cap( 12 P ) = 2, and per(P ) ≥ 2. In sharp contrast, on
every spherical 2-design rank-2 boundary tuple P = (P1 , . . . , Pn ) of Theorem 1.6(b) (n = 4 and
P
all n ≥ 6), non-commutativity breaks 2-regularity to spec( nk=1 Pk ) = {1 + n2 , 1 + n2 , 1, . . . , 1},
P
yielding Cap( 12 P ) ≤ det( 12 nk=1 Pk ) = (n + 2)2 /2n+2 . Hence for every n ≥ 6, Gurvits’s exact
truncated degree-2 capacity bound collapses exponentially below 1:
n
Y

(n + 2)2
1
5
≤
< 1 <
= Dn (P1 , . . . , Pn ),
n+1
2
2
3
i=1
(17)
1
1
with exact equality 2 Cap( 2 Poct ) = 2 at the n = 6 octahedron design. Thus even the full
truncated form of Gurvits’s degree-bounded capacity inequality cannot establish Quantum
Schrijver on rank-2 tuples for n ≥ 6.
!


g(min(2, i)) Cap(P1 , . . . , Pn ) = 2 Cap 21 P


≤

Bypassing the capacity obstruction via direct tracial multilinear cancellation and a universal
three-matrix PSD trace inequality, we resolve both inequalities in Conjecture 1.1 globally on all of
Q3 (C) with strictly sharper constants and exponents.
Theorem 1.5 (Global Q3 (C) Quantum Schrijver and 23 -Exponent Bethe–Schrijver). For every
A = (A1 , A2 , A3 ) ∈ Q3 (C):
(a) (Global Quantum Schrijver on Q3 (C))
D3 A1 (I3 − A1 ), A2 (I3 − A2 ), A3 (I3 − A3 ) ≥


3
4 Y
det(I3 − Ak ).
3 k=1

(18)

(b) (Sharper 23 -Exponent Quantum Bethe–Schrijver on Q3 (C))
D3 (A1 , A2 , A3 ) ≥

3
Y

!2/3

Ψ3 (λ(Ak ))

k=1

≥

3
Y

Ψ3 (λ(Ak )),

(19)

k=1

with exact equality in the first inequality at both the permutation vertices Ak = ek e∗k and the
balanced derangement tuple Ak = 12 (I3 − ek e∗k ) (where both sides equal 14 , whereas the weaker
product bound equals 81 at the derangement tuple).
Finally, we uncover a striking all-n non-commutative phase separation between the classical
Birkhoff polytope Bn and Qn (C) on the rank-2 boundary, governed by symplectic geometry on
the Bloch sphere S 2 and spherical 2-designs.
Theorem 1.6 (Rank-2 Boundary Limits Around an Orthonormal Basis and Symplectic Spherical
2-Designs).
5


(a) (Rank-2 Boundary Limits Around an Orthonormal Basis) Let n ≥ 2 and let V = [v1 · · · vn ] ∈
Cn×n have zero diagonal (Vkk = 0) and unit columns (∥vk ∥2 = 1) such that the stochastic
matrix Bkj := |Vjk |2 is irreducible (strongly connected). Then there exists a smooth rank2 family A(ε) ∈ Qn (C) for all sufficiently small ε > 0 such that Mk (ε) = Ak (ε)(In −
Ak (ε))/ det(In − Ak (ε)) = supp(Ak (ε)) → Pk := ek e∗k + vk vk∗ as ε → 0+ , and
Dn A1 (ε)(In − A1 (ε)), . . . , An (ε)(In − An (ε))
Qn
lim
= Dn (P1 , . . . , Pn )
+
ε→0
k=1 det(In − Ak (ε))


=1+

X

det(VS,S )

2

≥ 1.

(20)

S⊆[n]
|S|≥2

In particular, Quantum Schrijver (7) holds unconditionally for every rank-2 boundary limit
of the form Pk = ek e∗k + vk vk∗ around an orthonormal basis in every dimension n ≥ 2.
(b) (Symplectic Spherical 2-Design Wall 53 Across n = 4 and All n ≥ 6) Let n ≥ 3 and let
z1 , . . . , zn ∈ C2 be unit spinors with Bloch vectors ⃗rk ∈ S 2 ⊂ R3 (zk zk∗ = 12 (I2 + ⃗rk · ⃗σ ))
P
satisfying pnk=1 ⃗rk = 0 and no two proportional. Define the rank-2 symplectic matrix Vjk :=
det(zj , zk )/ n/2. Then V satisfies the hypotheses of (a), every principal minor of order ≥ 3
P
vanishes identically, and with M := n1 nk=1 ⃗rk ⃗rkT ,
Dn (P1 , . . . , Pn ) = 1 +


1
5
1 + tr(M 2 ) ≥ ,
2
3

(21)

with exact equality Dn (P1 , . . . , Pn ) = 53 if and only if {⃗r1 , . . . , ⃗rn } is a spherical 2-design on S 2
(M = 13 I3 ). Explicitly constructing disjoint rotated unions from four algebraic generators—the
√
n = 4 SIC-POVM regular√tetrahedron,
the n = 6 octahedron, an explicit Q( 7) 2-design at
√
n = 7, and an explicit Q( 2, 3) 2-design at n = 9—proves that for n = 4 and every integer
n ≥ 6,

Dn A1 (In − A1 ), . . . , An (In − An )
5
7
Qn
≤
inf
<
< 2.
(22)
3
4
A∈Qn (C)
k=1 det(In − Ak )
(c) (Exact Global Rank-2 Floor 74 on Q3 (C), Closed-Form Q3 (R) Family, and n = 5 Rational
Paley Breaking Below 53 ) Every rank-2 tuple A = (A1 , A2 , A3 ) ∈ Q3 (C) (interior or boundary)
satisfies D3 (P1 , P2 , P3 ) ≥ 74 , and this floor L3 = 74 < 2 is sharp, approached explicitly by the
closed-form interior rank-2 family A(t) ∈ Q3 (R) (t ∈ (0, 23 )) whose exact Schrijver ratio is
7
R(t) = (7 − 18t + 12t2 )/(4(1 − t)3 ) (yielding R( 16 ) = 234
125 = 1.872 < 2 and limt→0+ R(t) = 4 ).
Moreover, at the unique dimension n = 5 where spherical 2-designs on S 2 fail to exist [14],
the pure-rational cyclic skew-symmetric Paley matrix V = 12 S5 ∈ Q5×5 breaks strictly below 53 :
D5 (P1 , . . . , P5 ) = 1 +

5
5
421
5
+
=
= 1.64453125 < .
8 256
256
3

(23)

Table 1 summarizes the resulting sharp hierarchy of Quantum Schrijver constants across
dimensions and contrasts it with the classical Birkhoff polytope Bn .

2

Riemannian Geodesic Log-Convexity of Mixed Discriminants

We begin by proving Theorem 1.2. Recall Bapat’s rank-1 identity [2]: for any vectors w1 , . . . , wn ∈
Cn ,
∂n
Dn (w1 w1∗ , . . . , wn wn∗ ) =
det(W diag(x1 , . . . , xn )W ∗ )
∂x1 · · · ∂xn x=0
(24)
2
2
= | det W | = | det(w1 , . . . , wn )| ,
where W = [w1 · · · wn ] ∈ Cn×n .
6


Table 1: Summary of proved Quantum Schrijver bounds on Qn (C) versus classical rank-2 Birkhoff
Bn walls.
Dimension / Regime

Classical Bn

Proved on Qn (C)

Exact Witness / Method

n = 2 (all Q2 )
n = 3 (all Q3 / rank-2)
n = 4 (rank-2 / Q4 )
n = 5 (rank-2 / Q5 )

=2
≥ 2 [16]
≥ 2 (rank-2)
≥ 2 (rank-2)

= 2 (exact)
≥ 4/3 (global); = 7/4 (rank-2)
≤ 5/3 < 52/27 < 2
≤ 421/256 < 5/3

A2 = I2 − A1 =⇒ M1 = M2 = I2
Thm 1.5(a); Thm 1.6(c) exact rank-2
SIC-POVM tetrahedron on S 2 (Thm 1.6b)
Rational skew-Paley V = 21 S5 (Thm 1.6c)

All n ≥ 6 (rank-2)
All n ≥ 2 (balanced proj.)
All n ≥ 2 (basis rank-2 limits)

≥ 2 (rank-2)
≥ 1 [7]
≥2

≤ 5/3 < 7/4 < 2
≥ 1 (global)
≥ 1 (global)

{4, 6, 7, 9} 2-design unions; Cap ≤ 2n+1
Gurvits degree-bounded capacity (Thm 1.4b)
Principal-minor formula (20) (Thm 1.6a)

(n+2)2

Proof of Theorem 1.2. Fix X1 , . . . , Xn , Y1 , . . . , Yn ∈ H++
and t ∈ [0, 1]. For each k ∈ {1, . . . , n},
n
−1/2
−1/2
the matrix Xk Yk Xk
is Hermitian positive definite, hence admits a spectral decomposition
−1/2

Xk

−1/2

Yk Xk

= Uk Λk Uk∗ ,
1/2

where Uk ∈ U (n) is unitary and Λk = diag(λk,1 , . . . , λk,n ) with λk,i > 0. Setting Sk := Xk Uk ∈
GLn (C) and denoting its columns by sk,1 , . . . , sk,n ∈ Cn , we simultaneously factorize Xk , Yk , and
the Kubo–Ando geodesic Xk #t Yk :
Xk = Sk Sk∗ =

n
X

sk,i s∗k,i ,

i=1
1/2

1/2

Yk = Xk Uk Λk Uk∗ Xk

= Sk Λk Sk∗ =

n
X

λk,i sk,i s∗k,i ,

i=1
1/2

−1/2

Xk #t Yk = Xk (Xk

−1/2 t

1/2

) Xk

Yk Xk

= Sk Λtk Sk∗ =

n
X

λtk,i sk,i s∗k,i .

i=1

Expanding Dn (X1 #t Y1 , . . . , Xn #t Yn ) by multilinearity and applying (24), every multi-index
I = (i1 , . . . , in ) ∈ [n]n carries the nonnegative weight wI := | det(s1,i1 , . . . , sn,in )|2 ≥ 0 and the
Q
positive factor ΠI := nk=1 λk,ik > 0:
Dn (X1 #t Y1 , . . . , Xn #t Yn ) =

X

wI ΠtI =

I∈[n]n

X

wI1−t (wI ΠI )t .

I∈[n]n

For t ∈ {0, 1}, (9) is an equality. For t ∈ (0, 1), applying Hölder’s inequality with conjugate
1
and q = 1t yields
exponents p = 1−t

I∈[n]n

wI1−t (wI ΠI )t ≤ 

t

1−t 


X

X
I∈[n]n

wI 

X


wI ΠI  = Dn (X1 , . . . , Xn )1−t Dn (Y1 , . . . , Yn )t .

I∈[n]n

Finally, for A ∈ Qn (C) with 0 ≺ Ak ≺ In and any s1 , s2 ∈ R, the matrices Xk = Ak (In − Ak )s1
and Yk = Ak (In − Ak )s2 commute, so Xk #t Yk = Ak (In − Ak )(1−t)s1 +ts2 . Applying (9) and taking
logarithms gives convexity of s 7→ log Dn (A1 (In − A1 )s , . . . , An (In − An )s ).
Remark 2.1. Theorem 1.2 is the non-commutative quantum Hölder counterpart to the classical
1
t
Hölder inequality for permanents, per(X ◦(1−t) ◦ Y ◦t ) ≤ per(X)1−t per(Y
p) . In particular, for t = 2
it yields the geometric-mean dominance Dn (X1 #Y1 , . . . , Xn #Yn ) ≤ Dn (X)Dn (Y ), illustrated
in Figure 1(a) for an exact non-commuting rational triple in H++
(D3 (X) = 86, D3 (Y ) = 25974,
3
2
D3 (X#Y ) = 1204, gap D3 (X)D3 (Y ) − D3 (X#Y ) = 784148).

7


3

Comonotonic Congruence Trace-Log Inequality and Bethe–
Schrijver Duality

We now prove Theorem 1.3. The core inequality (10) is an exact non-commutative trace-logarithm
bound whose proof requires only seven lines via exterior powers and Löwner’s theorem [13]
(cf. [3, 9]).
Proof of Theorem 1.3. Part (a). Since Q, M ∈ H++
commute and are comonotonic, there exists
n
n
an orthonormal basis {e1 , . . . , en } of C in which both matrices are simultaneously diagonal with
monotonically non-increasing eigenvalues:
Q=

n
X

qi ei e∗i ,

M=

i=1

n
X

mi ei e∗i ,

q1 ≥ q2 ≥ · · · ≥ qn > 0,

m1 ≥ m2 ≥ · · · ≥ mn > 0.

i=1

For each k ∈ {1, . . . , n}, let Pk := ki=1 ei e∗i be the orthogonal projection onto span{e1 , . . . , ek }.
By Abel summation (layer-cake decomposition), setting qn+1 := 0,
P

Q =

n−1
X

(qk − qk+1 )Pk + qn In ,

qk − qk+1 ≥ 0.

(25)

k=1

For k = n (Pn = In ), the multiplicative determinant identity gives exact equality:
tr In log(GM G) = log det(GM G) = log det M + log det(G2 ) = tr In (log M + log G2 ) .


Now fix k ∈ {1, . . . , n − 1} and pass to the k-th exterior power k Cn , equipped with the induced
inner product in which {ei1 ∧ · · · ∧ eik : 1 ≤ i1 < · · · < ik ≤ n} is an orthonormal basis. The
V
operator k M is diagonal in this basis with eigenvalues mi1 · · · mik ≤ m1 · · · mk , so
V

k
^

k
Y

M ⪯

i=1

!

mi IVk Cn .

V V
V
V
V
By functoriality of k ( k (XY Z) = ( k X)( k Y )( k Z)) and conjugation by the Hermitian
Vk

positive definite operator
k
^

G,

k
^

(GM G) =

!

G

k
^

!

M

k
^

!

G

⪯

k
Y

mi

! k
^

(G2 ).

i=1

By Löwner’s theorem [13], the scalar logarithm is operator monotone on positive definite operators
V
of any finite dimension; applying log on k Cn yields
log

k
^

!

(GM G)

⪯

k
X
i=1

!

log mi IVk Cn + log

k
^

!

(G ) .
2

(26)

For any X ∈ H++
, writing
X = eY with Y = log X ∈ Hn , the one-parameter group identity
n V

Vk tY
V
V
k
(e ) = exp t d (Y ) implies log( k X) = d k (log X), where the Lie-algebra derivation acts
on decomposable vectors by
d

k
^

(Y )(u1 ∧ · · · ∧ uk ) =

k
X

u1 ∧ · · · ∧ (Y ur ) ∧ · · · ∧ uk .

r=1

Evaluating the quadratic form of d
*

vk , log

k
^

Vk

!

X vk

(log X) at the unit vector vk := e1 ∧ · · · ∧ ek gives
+

=

k
X

⟨ei , (log X)ei ⟩ = tr(Pk log X).

i=1

8


Evaluating (26) at vk therefore yields tr(Pk log(GM G)) ≤ tr(Pk log M ) + tr(Pk log G2 ) for every
k ∈ {1, . . . , n}. Summing against the nonnegative weights qk − qk+1 in (25) proves (10).
Part (b). Let Q ∈ Dn (C) with Q ≻ 0 and eigenvalues q1 ≥ · · · ≥ qn > 0 (
M = Q(In − Q) with eigenvalues mi = qi (1 − qi ). For every pair i, j ∈ [n],

i=1 qi = 1), and set

Pn

mi − mj = qi (1 − qi ) − qj (1 − qj ) = (qi − qj )(1 − qi − qj ).

(27)

For i ̸= j, since qi + qj ≤ nℓ=1 qℓ = 1, we have 1 − qi − qj ≥ 0, so (qi − qj )(mi − mj ) =
(qi − qj )2 (1 − qi − qj ) ≥ 0. Hence (Q, M ) is comonotonic and (11) follows immediately from (10).
When n = 2, q1 + q2 = 1 forces m1 = m2 = q1 q2 , so M = q1 q2 I2 , GM G = q1 q2 G2 , and both sides
of (11) coincide identically.
To establish the exact second-variation formula (12), work in the common eigenbasis of
Q = diag(qi ) and M = diag(mi ), and expand X(ε) := eεK M eεK = M + εE1 + ε2 E2 + O(ε3 ) where
E1 = KM + M K (so (E1 )ij = (mi + mj )Kij ) and 2E2 = KR2 M + 2KM K + M K 2 (so (2E
) =
 2 ii
P
∞
2
−1
−1
dt and
(t + 1) In − (tIn + X)
j |Kij | (2mi + 2mj )). Using the resolvent integral log X = 0
the Neumann expansion (tIn + M + εE1 + ε2 E2 )−1 = Rt − εRt E1 Rt + ε2 (Rt E1 Rt E1 Rt − Rt E2 Rt ) +
3 ) with R := (tI + M )−1 = diag((t + m )−1 ), integrating term-by-term over t ∈ (0, ∞) via
O(ε
t
n
i
R∞
R
−2 dt = m−1 and ∞ (t + m )−2 (t + m )−1 dt = − log[2] (m , m , m ) yields
(t
+
m
)
i
i
j
i
j
i
i
0
0
P

n
n
 X
(E1 )ii X
d
qi
2qi Kii = tr(Q · 2K),
tr Q log X(ε) =
=
dε 0
mi
i=1
i=1

confirming criticality at ε = 0, and
n
n
X
 X
d2
qi
(2E
)
+
2
qi log[2] (mi , mj , mi )|(E1 )ij |2 ,
tr
Q
log
X(ε)
=
2
ii
dε2 0
m
i
i,j=1
i=1
1
where log[2] (a, b, a) = ( a1 − L(a,b)
)/(a − b) for a ̸= b and − 2a12 for a = b. For diagonal terms i = j,
qi
1
2
2
2
mi (4mi |Kii | ) + 2qi (− 2m2 )(2mi ) |Kii | = 0. Symmetrizing each unordered off-diagonal pair i < j,
i

the coefficient of |Kij |2 equals
qi
qj
2(mi + mj )
+
mi mj
= 2(mi + mj )

!



qj
qi
mi − mj



qi − qj

+ 2(mi + mj )2 
−
mi − mj
(mi − mj )L(mi , mj )

qi − qj
qi − qj
− 2(mi + mj )2
mi − mj
(mi − mj )L(mi , mj )

qi − qj
= 2(mi + mj )
mi − mj

mi + mj
1−
.
2L(mi , mj )
!

1 s 1−s
Since L(a, b) ≤ a+b
ds ≤ 01 (sa + (1 − s)b) ds), the parenthetical factor
2 for all a, b > 0 (as 0 a b
is ≤ 0, and comonotonicity (qi − qj )/(mi − mj ) ≥ 0 makes every summand ≤ 0.

R

R

Part (c). Suppose Ak = eαk GMk G with Mk = Qk (In − Qk ), G ∈ H++
n , and Q ∈ Qn (C). By
2
congruence invariance Dn (GM1 G, . . . , GMn G) = (det G) Dn (M1 , . . . , Mn ) and multilinearity,
log Dn (A1 , . . . , An ) =

n
X

αk + 2 log det G + log Dn (M1 , . . . , Mn ).

(28)

k=1

On the other hand, applying (11) to each Qk ∈ Dn (C) and summing over k = 1, . . . , n using
P
tr(Qk ) = 1 and nk=1 Qk = In gives
n
X
k=1

tr Qk log Ak


=

n
X
k=1

αk +

n
X

tr Qk log(GMk G) ≤


k=1

n
X
k=1

9

αk +

n
X
k=1

tr(Qk log Mk ) + 2 log det G.


Rearranging yields nk=1 αk + 2 log det G ≥ nk=1 tr(Qk (log Ak − log Mk )). Since Qk commutes
with In − Qk , we have log Mk = log Qk + log(In − Qk ), and substituting into (28) gives
P

P

log Dn (A) ≥

n
X

tr Qk (log Ak − log Qk − log(In − Qk ))


k=1
n
X

+

Dn (M )
k=1 det(In − Qk )

tr log(In − Qk ) + log Qn

k=1

Dn (Q1 (In − Q1 ), . . . , Qn (In − Qn ))
Qn
,
k=1 det(In − Qk )

= FBethe (A; Q) + log
which is (13).

Part (d). Let DUm (X∥Y ) := tr(X(log X − log Y )) denote the Umegaki quantum relative entropy
on H++
joint convexity theorem [12] (subadditivity under the partial trace of a
n . By Lieb’s L
P
block-diagonal state k Qk 7→ k Qk ), for every Q ∈ Qn (C) and every x ∈ Rn++ ,
n
X

DUm (Qk ∥ xk Ak ) ≥ DUm

k=1

n
X

Qk

k=1

= DUm In

n
X

!

x k Ak

k=1
n
X

!

= − log det

x k Ak

k=1

n
X

!

x k Ak .

k=1

Since nk=1 tr(Qk log(xk Ak )) = nk=1 log xk + nk=1 tr(Qk log Ak ), negating both sides and taking
the infimum over x ∈ Rn++ yields (14). Finally, by Gurvits’s operator-Sinkhorn theorem [5],
e k C ∗ with C ∈ GLn (C)
every strictly positive tuple admits an operator scaling Ak = eαk C Q
e ∈ Qn (C); writing the polar decomposition C = GU with G = (CC ∗ )1/2 ∈ H++ and
and Q
n
e k U ∗ ∈ Qn (C) yields the congruence form Ak = eαk GQSink G,
U ∈ U (n) and setting QSink
:=
U
Q
k
k
P
for which log Cap(A) = nk=1 αk + 2 log det G. Applying (10) with M = QSink
yields the stated
k
non-commutative deficit, which vanishes whenever [G, QSink
] = 0 for all k (in particular on the
k
classical Birkhoff polytope Bn ).
P

P

P

Figure 1(b) illustrates the sharp contrast between density matrices Q ∈ D4 (C) (zero violations
of (11) across all samples) and unconstrained positive contractions with tr(Q) > 1 (where
anti-comonotonic pairs qi + qj > 1 cause immediate sign flips).

4

Universal Loewner Sandwich, Balanced Projections, and the
Capacity Barrier

We prove Theorem 1.4 via an elementary merging induction and Gurvits’s degree-bounded capacity
theorem [7, 11].
Lemma 4.1 (Exact Merging Inequality). For every n ≥ 2 and every probability vector p =
P
(p1 , . . . , pn ) ∈ ∆n−1 (pi ≥ 0, ni=1 pi = 1),
n
Y

(1 − pj ) ≤ e2 (p) :=

j=1

and for every i ∈ [n],

X

(29)

pi pj ,

1≤i<j≤n

Y

(1 − pj ) ≥ pi .

(30)

j̸=i

Proof. Inequality (30) is the standard Weierstrass product inequality: by induction on m,
P
Q
P
ur ) ≥ 1 − m
r=1 ur for all ur ∈ [0, 1], so
j̸=i (1 − pj ) ≥ 1 −
j̸=i pj = pi .
10

r=1 (1−

Qm


(b) Comonotonic Congruence Wall (Theorem 2, M = Q(I − Q))

(a) Riemannian Geodesic Log-Convexity (Theorem 1)
log D3(X1#tY1,

9

(1

− t)log D3(X) + tlog D3(Y)

250

Jensen / Hölder geodesic gap

⋅

Sample count (n = 4)

8
log D3( )

Density Q ∈ 4(ℂ) (tr Q = 1: 0/600 > 0)
Unconstrained Q (tr Q > 1: sign flips)
Theorem 2 universal upper wall (0)

… , X3#tY3)

7
6

t = 12 : D3 = 1204
DX DY

5

− DG2 = 784148

200
150
100
50

4
0.0

0.2

0.4

0.6

0.8

Riemannian geodesic parameter t ∈ [0, 1]

0

1.0

−2.5

−2.0

−1.5

−1.0

−0.5

0.0

0.5

Δ(Q, G) = tr(Qlog(GMG)) − tr(Q(log M + log G 2))

1.0

Figure 1: (a) Exact non-commuting n = 3 Riemannian geodesic t 7→ log D3 (X1 #t Y1 , . . . , X3 #t Y3 )
strictly below its linear secant (Theorem 1.2). (b) Histogram of the congruence trace-log gap
∆(Q, G) for M = Q(I4 −Q): every density matrix Q ∈ D4 (C) satisfies ∆(Q, G) ≤ 0 (Theorem 1.3b),
whereas removing tr(Q) = 1 breaks comonotonicity and produces positive values.
To prove (29) by induction on n ≥ 2: for n = 2, p1 +p2 = 1 gives (1−p1 )(1−p2 ) = p2 p1 = e2 (p)
with exact equality. For n ≥ 3, consider the merged vector p′ = (p1 , . . . , pn−2 , pn−1 + pn , 0) ∈ ∆n−1
Q
and let R := n−2
j=1 (1 − pj ) ∈ [0, 1]. Then
e2 (p) − e2 (p′ ) = pn−1 pn ,
whereas (1 − pn−1 )(1 − pn ) − (1 − (pn−1 + pn )) = pn−1 pn , hence
n
Y

(1 − pj ) −

j=1

Rearranging gives e2 (p)−

n
Y

(1 − p′j ) = pn−1 pn R ≤ pn−1 pn = e2 (p) − e2 (p′ ).

j=1

Qn−1
′
′
j=1 (1−pj ) ≥ e2 (p )− j=1 (1−pj ) ≥ 0 by the inductive hypothesis.

Qn

Proof of Theorem 1.4. Part (a). Fix A ∈ Qn (C) with det(In − Ak ) > 0. In the eigenbasis of Ak
P
with eigenvalues p1 , . . . , pn ∈ [0, 1) ( i pi = 1), the matrix Mk = Ak (In − Ak )/ det(In − Ak ) has
eigenvalues
pi (1 − pi )
pi
µk,i = Qn
= Q
.
(1
−
p
)
(1
− pj )
j
j=1
j̸=i
Since 0 < j̸=i (1 − pj ) ≤ 1, we have µk,i ≥ pi , proving Ak ⪯ Mk . By (30), µk,i ≤ 1, proving
Mk ⪯ In . Consequently Wk = In − Mk satisfies 0 ⪯ Wk ⪯ In − Ak , and summing over k = 1, . . . , n
P
P
P
P
gives nk=1 Wk ⪯ nk=1 (In −Ak ) = (n−1)In . Finally, using ni=1 pi (1−pi ) = 1− ni=1 p2i = 2e2 (p)
and (29),
Pn
pi (1 − pi )
2e2 (p)
tr(Mk ) = Qi=1
= Qn
≥ 2,
n
j=1 (1 − pj )
j=1 (1 − pj )
Q

and hence tr(Wk ) = n − tr(Mk ) ≤ n − 2.
Part (b). Suppose Aj = k1j Pj ∈ Qn (C), where Pj2 = Pj = Pj∗ has rank kj ∈ {1, . . . , n}. The
P
polynomial pA (x) := det( nj=1 xj Aj ) is homogeneous of degree n, H-stable (having no zeros in
{Im(xj ) > 0}n because Aj ⪰ 0), and has individual degree degxj (pA ) ≤ rank(Aj ) = kj in each
P
variable xj . Because A ∈ Qn (C), we have Cap(pA ) = 1: at u = 0 (x = 1), S(1) := nj=1 Aj = In
Pn
P
P
and ∂uj [log det( r=1 eur Ar ) − nr=1 ur ] u=0 = tr(Aj ) − 1 = 0, while u 7→ log det( nj=1 euj Aj ) −
Pn
Pn
P
n
uj
⟨α,u⟩ is a sum of exponentials with
j=1 uj is convex on R (since det( j=1 e Aj ) =
α cα e
11


nonnegative coefficients cα ≥ 0, its logarithm is convex by Hölder’s inequality), hence attains its
global minimum 0 at u = 0.
By Gurvits’s exact truncated degree-bounded capacity theorem [7, Theorem 1.1] (see also [11]),
for every H-stable homogeneous polynomial p of degree n with nonnegative coefficients and
individual degrees degxj (p) ≤ kj ,
n
n
Y
Y

∂np
(0) ≥ Cap(p)
g min(ki , i) ≥ Cap(p)
g(kj ),
∂x1 · · · ∂xn
i=1
j=1

where the second inequality follows because k 7→ g(k) = ((k − 1)/k)k−1 is strictly decreasing on
Z≥1 . Applying this to pA immediately gives
n
Y

Dn (A1 , . . . , An ) ≥

g(kj ) =

j=1

n
Y
j=1

1
1−
kj

!kj −1

=

n
Y

Ψn (λ(Aj )).

j=1

For Quantum Schrijver, if some kj = 1 then both sides of (7) vanish (equality 0 = 0). If kj ≥ 2 for
all j, then Aj (In − Aj ) = k1j (1 − k1j )Pj = (1 − k1j )Aj and det(In − Aj ) = (1 − k1j )kj , so Mj = g(k1j ) Aj .
By multilinearity,


Dn (M1 , . . . , Mn ) = 

n
Y





g(kj )−1  Dn (A1 , . . . , An ) ≥ 

j=1

n
Y



g(kj )−1  

j=1

n
Y



g(kj ) = 1.

j=1

Part (c). On Bn , if every row of A ∈ Bn has support size 2, then its support 0–1 matrix P has
2n ones; no column can have fewer than 2 ones (otherwise its single nonzero entry would equal
P
1, forcing a row of support size 1), so every column has sum exactly 2, whence nk=1 Pk = 2In ,
Q
Cap( 12 P ) = 1, Gurvits’s truncated bound gives ( ni=1 g(min(2, i))) Cap(P ) = 21−n · 2n Cap( 12 P ) =
2, and per(P ) ≥ 2 (as P is a disjoint union of even cycles).
Now let n ≥ 6 and let P = (P1 , . . . , Pn ) (Pk = ek e∗k + vk vk∗ ) be any spherical 2-design rank-2
boundary tuple of Theorem 1.6(b), with V = √1 Z T JZ ∈ Cn×n where Z = [z1 · · · zn ] ∈ C2×n .
n/2

Since {⃗r1 , . . . , ⃗rn } is a spherical 1-design!( nk=1 ⃗rk = 0), we have ZZ ∗ =
0 1
is unitary,
⃗rk · ⃗σ ) = n2 I2 , and because J =
−1 0
P

VV∗ =

Pn 1
∗
k=1 zk zk =
k=1 2 (I2 +

Pn

2 T
Z J(ZZ ∗ )J ∗ Z = Z T Z = Z ∗ Z,
n

whose nonzero eigenvalues coincide with those of ZZ ∗ = n2 I2 . Thus V V ∗ has eigenvalues n2
P
P
(multiplicity 2) and 0 (multiplicity n − 2), so nk=1 Pk = In + nk=1 vk vk∗ = In + V V ∗ has spectrum
{1 + n2 , 1 + n2 , 1, . . . , 1}. Evaluating the capacity infimum at x = (1, . . . , 1) gives


Cap
Since

1
2P


n
1X
≤ det
Pk
2 k=1

i=1 g(min(2, i)) = g(1)g(2)

Qn

n
Y

!

=


n+2
4

1
2

2  n−2

=

(n + 2)2
.
2n+2

n−1 = 2−(n−1) and Cap(P ) = 2n Cap( 1 P ), multiplying gives
2

!


g(min(2, i)) Cap(P1 , . . . , Pn ) = 2 Cap 21 P

i=1


≤

(n + 2)2
< 1
2n+1

(∀ n ≥ 6),

where (n + 2)2 < 2n+1 holds for all n ≥ 6 by induction (base case n = 6: 64 < 128, verified
in Lean 4 as thm_capacity_barrier_all_n_ge_6). At n = 6 (the regular octahedron), vertex
P
transitivity of the octahedral group implies that the gradient of det( 6k=1 xk Pk ) at x = 1 is
constant across all coordinates, so x = 1 is the unique capacity minimizer and 2 Cap( 12 Poct ) = 12
holds with exact equality, while D6 (Poct ) = 53 > 1.
12


5

Global Q3 (C) Quantum Schrijver and Sharper Bethe–Schrijver

To prove Theorem 1.5(a), we first isolate a clean universal three-matrix PSD trace inequality.
Lemma 5.1 (Universal Three-Matrix PSD Trace Inequality). For every n ≥ 1 and every
X, Y, Z ∈ H+
n,

27 Re tr(XY Z) ≤ tr (X + Y + Z)3 .
(31)
Proof. By Cauchy–Schwarz for the Hilbert–Schmidt inner product ⟨U, V ⟩ = tr(U ∗ V ) applied to
U = XY 1/2 and V = ZY 1/2 ,
| tr(XY Z)| = | tr(Y 1/2 ZXY 1/2 )| ≤ ∥XY 1/2 ∥F ∥ZY 1/2 ∥F ≤


1
tr(X 2 Y ) + tr(Z 2 Y ) .
2

Summing this bound over the three cyclic permutations of (X, Y, Z) gives
6| tr(XY Z)| ≤ tr(X 2 Y + Y 2 X + Y 2 Z + Z 2 Y + Z 2 X + X 2 Z).

(32)

Next, by the non-commutative Hölder inequality for Schatten 3-norms and scalar AM–GM,
| tr(XY Z)| ≤ ∥X∥3 ∥Y ∥3 ∥Z∥3 ≤


1
tr(X 3 ) + tr(Y 3 ) + tr(Z 3 ) .
3

(33)

Expanding tr((X + Y + Z)3 ) using cyclicity of the trace yields
tr (X+Y +Z)3


= tr(X 3 +Y 3 +Z 3 )+3 tr(X 2 Y +Y 2 X+Y 2 Z+Z 2 Y +Z 2 X+X 2 Z)+6 Re tr(XY Z).

Substituting (33) into the first term (≥ 3 Re tr(XY Z)) and (32) into the second term (≥
18 Re tr(XY Z)) gives tr((X + Y + Z)3 ) ≥ (3 + 18 + 6) Re tr(XY Z) = 27 Re tr(XY Z).
Proof of Theorem 1.5. Part (a). If det(I3 −Ak ) = 0 for some k, both sides of (18) are nonnegative
and the RHS vanishes, so (18) holds trivially. Assume det(I3 − Ak ) > 0 for k = 1, 2, 3, and form
Mk = Ak (I3 − Ak )/ det(I3 − Ak ) and Wk = I3 − Mk . By Theorem 1.4(a) for n = 3, we have
0 ⪯ Wk ⪯ I3 ,

tr(Wk ) ≤ 1,

S := W1 + W2 + W3 ⪯ 2I3 .

Hence tr(S) ≤ 3 < 6, so 6 − tr(S) ≥ 3 > 0. Define the trace-completing shift
ck := Wk +
W

1 − tr(Wk )
(2I3 − S)
6 − tr(S)

(k = 1, 2, 3).

ck ⪰ Wk ⪰ 0. Moreover, tr(2I3 − S) = 6 − tr(S)
Since 1 − tr(Wk ) ≥ 0 and 2I3 − S ⪰ 0, we have W
ck ) = 1, whence W
ck ⪯ I3 and I3 − W
ck ⪰ 0. Summing over k = 1, 2, 3 gives
gives tr(W
c1 + W
c2 + W
c3 = S +
Sb := W

3 − tr(S)
(2I3 − S) ⪯ S + (2I3 − S) = 2I3 ,
6 − tr(S)

b = 3. By monotonicity of the mixed discriminant on H+ (Mk = I3 − Wk ⪰ I3 − W
ck ⪰ 0),
with tr(S)
3
c1 , I3 − W
c2 , I3 − W
c3 ).
D3 (M1 , M2 , M3 ) ≥ D3 (I3 − W
c1 , I3 − W
c2 , I3 − W
c3 ) by multilinearity using D3 (I3 , I3 , I3 ) = 6, D3 (X, I3 , I3 ) =
Now expand D3 (I3 − W
2 tr(X), D3 (X, Y, I3 ) = tr(X) tr(Y ) − tr(XY ), and the 3 × 3 identity

D3 (X, Y, Z) = tr(X) tr(Y ) tr(Z) − tr(X) tr(Y Z) − tr(Y ) tr(ZX) − tr(Z) tr(XY ) + 2 Re tr(XY Z).

13


cj ):
ck ) = 1 produces an exact cancellation of all pairwise trace terms tr(W
ci W
Substituting tr(W
c1 , I3 − W
c2 , I3 − W
c3 ) = 6 − 2
D3 (I3 − W

3
X

1+

− 1−


1≤i<j≤3

k=1


cj )
ci W
1 − tr(W

X

X

c3 )
c2 W
cj ) + 2 Re tr(W
c1 W
ci W
tr(W


1≤i<j≤3

c3 ).
c2 W
c1 W
= 2 − 2 Re tr(W
c1 W
c2 W
c3 ) ≤ 2 tr(Sb3 ). Let a, b, c ∈ [0, 2] be the eigenvalues of S;
b they
By Lemma 5.1, 2 Re tr(W
27
satisfy a + b + c = 3. By the exact cubic identity (also verified in Lean 4 as thm_cubic_sum_le_9),
assuming without loss of generality a ≥ 1 so that e2 (a, b, c) − 2 = (2 − a)(a − 1) + bc ≥ 0,

9 − (a3 + b3 + c3 ) = 3(2 − a)(2 − b)(2 − c) + 3 e2 (a, b, c) − 2 ≥ 0.


4
Hence tr(Sb3 ) ≤ 9, yielding D3 (M1 , M2 , M3 ) ≥ 2 − 2·9
27 = 3 , which proves (18).

Part (b). For any A = (A1 , A2 , A3 ) ∈ Q3 (C), since Ai + Aj = I3 − Ak for {i, j, k} = {1, 2, 3}, the
inclusion-exclusion formula (1) yields
3
X

3
X

3

1X
D3 (A1 , A2 , A3 ) = 1 −
det(I3 − Ak ) +
det(Ak ) =
3f λ(Ak ) ,
3 k=1
k=1
k=1

where for p = (p1 , p2 , p3 ) ∈ ∆2 with elementary symmetric polynomials e1 = 1, e2 = p1 p2 + p2 p3 +
p3 p1 , e3 = p1 p2 p3 ,
3f (p) := 1 − 3 det(I3 − diag(p)) + 3 det(diag(p)) = 1 − 3(e2 − e3 ) + 3e3 = 1 − 3e2 + 6e3 .
We claim that 3f (p) ≥ Ψ3 (p)2 for every p ∈ ∆2 . Assuming the claim, the arithmetic-geometric
mean inequality immediately gives
3
1X
D3 (A1 , A2 , A3 ) =
3f (λ(Ak )) ≥
3 k=1

≥

3
Y

3
Y

3f (λ(Ak ))

k=1

!2/3

Ψ3 (λ(Ak ))

!1/3

≥

k=1

3
Y

Ψ3 (λ(Ak )),

k=1

since Ψ3 (p) ∈ [0, 1] on ∆2 .
To prove 3f (p) ≥ Ψ3 (p)2 on ∆2 , order p1 ≥ p2 ≥ p3 ≥ 0 and split into two cases:
Case 1: p1 ≤ 12 . Then e2 ∈ [ 14 , 31 ]. Consider g(x) := 2(1 − x) log(1 − x) − x2 on [0, 1). Since
2
2x
′′
g (x) = 1−x
− 2 = 1−x
≥ 0, g is convex on [0, 12 ] and therefore lies below its chord joining (0, 0)
to ( 12 , − log 2 − 41 ):
1
2(1 − x) log(1 − x) ≤ x − 2 log 2 +
x
2
2

Summing over x = p1 , p2 , p3 and using


h

i

∀ x ∈ 0, 12 .

P 2
pi = 1 − 2e2 gives

1
log Ψ3 (p) ≤ (1 − 2e2 ) − 2 log 2 +
2
2


=

1
1 1
− 2 log 2 − 2e2 =⇒ Ψ3 (p)2 ≤ e 2 −2e2 .
2
4

On the other hand, Schur’s degree-3 inequality 9e3 ≥ 4e1 e2 − e31 = 4e2 − 1 yields
2
1 − e2
3f (p) = 1 − 3e2 + 6e3 ≥ 1 − 3e2 + (4e2 − 1) =
.
3
3
14


1

2
Because e2 7→ 14 e 2 −2e2 is convex while e2 7→ 1−e
is affine on [ 14 , 13 ], it suffices to check the
3
two endpoints: at e2 = 14 both equal 14 , and at e2 = 13 , using e1/6 > 1 + 16 = 76 , we have
1 −1/6
3
< 14
< 92 = 1−1/3
4e
3 .
Case 2: p1 > 12 . Set s := 1 − p1 = p2 + p3 ∈ [0, 12 ) and u := p2 p3 ∈ [0, s2 /4]. Then
e2 = s(1 − s) + u and e3 = (1 − s)u, so

3f (p) = 1 − 3s(1 − s) + 3(1 − 2s)u ≥ 1 − 3s(1 − s)
because 1 − 2s > 0 and u ≥ 0. Meanwhile, since x 7→ (1 − x) log(1 − x) is convex, fixing p2 + p3 = s
maximizes (1 − p2 ) log(1 − p2 ) + (1 − p3 ) log(1 − p3 ) at the boundary {p2 , p3 } = {s, 0} (u = 0),
giving Ψ3 (p)2 ≤ s2s (1 − s)2(1−s) . Applying weighted AM–GM with weights (s, 1 − s) to (s, 1 − s)
yields ss (1 − s)1−s ≤ s2 + (1 − s)2 = 1 − 2s(1 − s), and squaring both sides gives the exact algebraic
identity
Ψ3 (p)2 ≤ 1 − 2s(1 − s)

2

= 1 − 3s(1 − s) − s(1 − s)(1 − 2s)2 ≤ 1 − 3s(1 − s) ≤ 3f (p).

2.2

(a) 3(ℂ) Quantum Schrijver Landscape (Thm 4a & 5c)

2.0

18t + 12t
Exact 3(ℝ) family R(t) = 7 −4(1
− t)
Classical Birkhoff B3 floor (2)
Exact rank-2 3(ℂ) floor (L3 = 7/4)
Proved global 3(ℂ) floor (4/3, Thm 4a)
Non-commutative phase gap (7/4, 2)
3

1.8
1.6

t = 16 : R = 234
= 1.872 < 2
125

1.4
0.00

(b) Sharper 23 -Exponent Bethe–Schrijver Proof (Thm 4b)

2

Value on boundary edge (1 − s, s, 0)

Quantum Schrijver ratio D3(A)/̃ ∏det(I3 − Ak)

Equality holds at (1, 0, 0) and (0, 21 , 21 ), establishing (19).

0.05

0.10

0.15

0.20

0.25

Interior family parameter t ∈ [0, 1/3]

− s, s, 0) = 1 − 3s(1 − s)

1.0

3f(1

0.9

Ψ3(1 − s, s, 0)2 = s2s(1 − s)2(1 − s)

AM-GM barrier (1 − 2s(1 − s))2

0.8
0.7
0.6
0.5
0.4
0.3

0.30

Exact equality at (0, 12 , 12 ): 14 = 14

0.0

0.1

0.2

0.3

0.4

Tail weight s = 1 − p1 ∈ [0, 1/2]

0.5

Figure 2: (a) The Q3 (C) Quantum Schrijver landscape: proved global floor 43 (Theorem 1.5a),
exact rank-2 floor L3 = 74 , closed-form interior family R(t) = (7 − 18t + 12t2 )/(4(1 − t)3 ) passing
1
through 234
125 = 1.872 < 2 at t = 6 , and classical B3 wall 2. (b) Exact analytical Case 2 barrier of
Theorem 1.5b along the boundary (1 − s, s, 0).

6

Rank-2 Boundary Classification and Symplectic Spherical 2Designs

We now prove Theorem 1.6. Observe first that for any rank-2 density matrix Ak ∈ Dn (C)
with nonzero eigenvalues λk , 1 − λk ∈ (0, 1) and spectral projection Pk = supp(Ak ), we have
det(In − Ak ) = (1 − λk )λk and Ak (In − Ak ) = λk (1 − λk )Pk , hence
Mk =

Ak (In − Ak )
= Pk
det(In − Ak )

(rank(Ak ) = 2).

(34)

Proof of Theorem 1.6. Part (a). Let V = [v1 · · · vn ] ∈ Cn×n have Vkk = 0, ∥vk ∥2 = 1, and
irreducible row-stochastic matrix Bkj := |Vjk |2 . By the Perron–Frobenius theorem, B admits a
P
unique strictly positive left stationary vector c = (c1 , . . . , cn )T ∈ Rn++ ( nk=1 ck = 1) satisfying
Pn
2
linear map L := B T − In restricts to a bijection from
k=1 ck |Vjk | = cj for every j ∈ [n], and the
Pn
n
the zero-sum hyperplane H0 := {d ∈ R : k=1 dk = 0} onto H0 .
15


∗ for all
Choose vectors w1 , . . . , wn ∈ Cn with (wk )k = 0 and (wi )∗j + (wj )i = − nk=1 ck Vik Vjk
P
i=
̸ j (for instance, set (wi )j := − 12 nk=1 ck Vjk Vik∗ for i =
̸ j). For small ε > 0 and d ∈ H0 near 0,
set ck (ε, d) := ck + εdk > 0, define the unit vectors uk (ε) := (ek + εwk )/∥ek + εwk ∥2 , and form
the rank-2 positive semidefinite matrices

P

bk (ε, d) := 1 − εck (ε, d) uk (ε)uk (ε)∗ + εck (ε, d) vk v ∗ .
B
k


bk (ε, d)) = 1 identically, and expanding S(ε, d) :=
By construction, tr(B
ε gives cancellation of the entire O(ε) term:

• Diagonal (j, j) at O(ε): −cj +

Pn

k=1 ck |Vjk |

• Off-diagonal (i, j) at O(ε): (wi )∗j + (wj )i +

k=1 Bk (ε, d) in powers of

Pn

b

2 = 0;
∗
k=1 ck Vik Vjk = 0.

Pn

Therefore, since uk (ε)uk (ε)∗ = (1 + ε2 ∥wk ∥22 )−1 (ek + εwk )(ek + εwk )∗ is real-analytic in ε and
independent of d, the sum S(ε, d) = In + ε2 R(ε, d) has a real-analytic remainder R(ε, d) ∈ Hn near
(0, 0) with tr(R(ε, d)) = ε−2 (tr S(ε, d) − n) ≡ 0, and its leading term at ε = 0 depends affinely on
d:
R(0, d) = R(0, 0) +

n
X

∗
dm (vm vm
− em e∗m ),

Rkk (0, d) = Rkk (0, 0) + (B T − In )d k .


m=1

bk (ε, d)S(ε, d)−1/2
Conjugating by S(ε, d)−1/2 produces rank-2 PSD matrices Ak (ε, d) := S(ε, d)−1/2 B
Pn
satisfying k=1 Ak (ε, d) = In identically. Expanding S(ε, d)−1 = In − ε2 R(0, d) + O(ε3 ) and
bk (ε, d) = ek e∗ + O(ε) with tr(B
bk (ε, d)) ≡ 1 gives
B
k
bk (ε, d) = 1−ε2 tr R(0, d)ek e∗ +O(ε3 ) = 1−ε2 Rkk (0, d)+O(ε3 ),
tr Ak (ε, d) = tr S(ε, d)−1 B
k


so Fk (ε, d) := ε−2 (tr(Ak (ε, d)) − 1) extends smoothly across ε = 0 to F (0, d) = −Rdiag (0, 0) −
P
(B T − In )d with nk=1 Fk (ε, d) ≡ 0. Since Dd F (0, d) = −(B T − In )|H0 is an isomorphism on H0 ,
the implicit function theorem guarantees a unique smooth curve d(ε) ∈ H0 for all sufficiently small
ε > 0 such that Fk (ε, d(ε)) ≡ 0, i.e. A(ε) := A(ε, d(ε)) ∈ Qn (C) with rank(Ak (ε)) = 2. Because
S(ε, d(ε))−1/2 = In + O(ε2 ) and uk (ε) → ek , the support projection Mk (ε) = Pk (ε) = supp(Ak (ε))
converges to Pk = ek e∗k + vk vk∗ .
Finally, expanding Dn (e1 e∗1 + v1 v1∗ , . . . , en e∗n + vn vn∗ ) by multilinearity over all subsets S ⊆ [n]
(selecting vk vk∗ for k ∈ S and ek e∗k for k ∈
/ S) and applying (24): for any S ⊆ [n], the determinant
of the matrix with columns {vk : k ∈ S} and {ek : k ∈
/ S} has modulus | det(VS,S )|. Since S = ∅
2
contributes | det(In )| = 1 and every |S| = 1 term vanishes (Vkk = 0), we obtain (20).
Part (b). Given unit spinors z1 , . . . , zn ∈ C2 with Bloch vectors ⃗rk ∈ S 2 ( nk=1 ⃗rk = 0), the
1−⃗
rj ·⃗
rk
symplectic 2-form det(zj , zk ) = zj,1 zk,2 − zj,2 zk,1 satisfies | det(zj , zk )|2 = 1 − |⟨zj , zk ⟩|2 =
.
2
Hence
n
n
X
1X
n
(1 − ⃗rj · ⃗rk ) =
(1 ≤ k ≤ n),
| det(zj , zk )|2 =
2 j=1
2
j=1
P

so Vjk := det(zj , zk )/ n/2 has Vkk = 0, unit columns, symmetric doubly stochastic |Vjk |2 =
(1 − ⃗rj · ⃗rk )/n, and irreducibility (since no two spinors are proportional, |V!jk |2 > 0 for all j ̸= k).
0 1
Moreover, V = √1 Z T JZ where Z = [z1 · · · zn ] ∈ C2×n and J =
, so rank(V ) = 2 and
n/2
−1 0
every principal minor of order |S| ≥ 3 vanishes identically. By (20),
p

Dn (P1 , . . . , Pn ) = 1 +

X

|Vjk |2 |Vkj |2 = 1 +

1≤j<k≤n



n
1 X
(1 − ⃗rj · ⃗rk )2
2n2 j,k=1



n
n
X
X
2

1
1
= 1 + 2 n2 − 2
⃗rj +
(⃗rj · ⃗rk )2  = 1 + 1 + tr(M 2 ) ,
2n
2
j=1
j,k=1

16


n
1
rj ∥2 = 1. By Cauchy–Schwarz on the three
where M := n1 nj=1 ⃗rj ⃗rjT ∈ H+
j=1 ∥⃗
3 has tr(M ) = n
eigenvalues of M , tr(M 2 ) ≥ 13 (tr M )2 = 13 , with equality if and only if M = 13 I3 (the spherical
2-design condition), proving (21).
To establish (22) constructively for n = 4 and all n ≥ 6, observe that a disjoint union of rotated
P
P
spherical 2-designs on S 2 is again a spherical 2-design (as both ⃗rk = 0 and ⃗rk ⃗rkT = n3 I3 are
additive and SO(3)-invariant). We exhibit four explicit algebraic generators:

P

P

• n = 4 (SIC-POVM tetrahedron [15]): ⃗rk ∈ √13 {(1, 1, 1), (1, −1, −1), (−1, 1, −1), (−1, −1, 1)}
(corresponding to spinors z0 = (1, 0)T , zr = ( √13 ,

q

2 r T
2πi/3 ).
3ω ) , ω = e

• n = 6 (regular octahedron): ⃗rk ∈ {±e1 , ±e2 , ±e3 }.
√
• n = 7 (explicitqQ( 7) design): one north √pole (0, 0, 1) plus
two horizontal equilateral
√
−1+ 7
−1− 7
2
triangles of radii 1 − zℓ at latitudes z1 =
and z2 =
(roots of 6z 2 + 2z − 1 = 0,
6
6
giving 1 + 3(z1 + z2 ) = 0 and 1 + 3(z12 + z22 ) = 73 ).
√ √
• n = 9 (explicit Q( 2, 3) design): three horizontal equilateral triangles at latitudes
P
P
P
P
z ∈ {0, + √12 , − √12 } (giving z = 0 and z 2 = x2 = y 2 = 3 = 39 ).
Since every integer n ≥ 6 can be written as n = 4a + 6b + 7c + 9d with a, b, c, d ∈ Z≥0 (base cases
{6, 7, 8, 9} cover all residues mod 4, verified constructively in Lean 4 as thm_all_n_ge_6_semigroup),
applying a generic SO(3) rotation to each component so all points are distinct yields an explicit
spherical 2-design of size n for n = 4 and all n ≥ 6, establishing (22).
Part (c). Let A = (A1 , A2 , A3 ) ∈ Q3 (C) be any tuple whose three matrices each have rank 2
(interior or boundary, with arbitrary supports). By (34), Mk = Pk = supp(Ak ) = I3 − wk wk∗ where
wk ∈ C3 is a unit kernel vector of Ak (∥wk ∥2 = 1). Since Ak ⪯ Pk , summing over k = 1, 2, 3 gives
P
P1 + P2 + P3 ⪰ A1 + A2 + A3 = I3 , hence the positive semidefinite sum Gw := 3k=1 wk wk∗ satisfies
Gw = 3I3 −(P1 +P2 +P3 ) ⪯ 2I3 . Let Γ := (⟨wi , wj ⟩)1≤i,j≤3 ∈ H+
3 be the Gram matrix of w1 , w2 , w3 ,
writing gij := ⟨wi , wj ⟩ (so gii = 1). Because Γ and Gw share the same spectrum, Γ ⪯ 2I3 , i.e.
2I3 − Γ ∈ H+
3 . Applying the exact multilinear expansion from the proof of Theorem 1.5(a) directly
c
ck ) = 1) gives
to Wk = wk wk∗ (which already satisfy tr(W
D3 (P1 , P2 , P3 ) = 2 − 2 Re tr (w1 w1∗ )(w2 w2∗ )(w3 w3∗ ) = 2 − 2 Re(g12 g23 g31 ).


Set t := Re(g12 g23 g31 ). If t ≤ 0 then D3 (P1 , P2 , P3 ) ≥ 2 > 74 . If t > 0, put s := t1/3 > 0, so that
|g12 g23 g31 | ≥ t = s3 . Since 2I3 − Γ ∈ H+
3 has all diagonal entries equal to 1 and off-diagonal entries
−gij , its determinant is nonnegative; applying AM–GM yields
0 ≤ det(2I3 − Γ) = 1 − |g12 |2 + |g23 |2 + |g31 |2 − 2t


≤ 1 − 3|g12 g23 g31 |2/3 − 2t ≤ 1 − 3s2 − 2s3 = (1 − 2s)(1 + s)2 .
Since (1 + s)2 > 0, this forces s ≤ 12 , hence t = s3 ≤ 81 and therefore D3 (P1 , P2 , P3 ) = 2 − 2t ≥
2 − 41 = 74 universally for every rank-2 tuple in Q3 (C) (the cubic factorization is verified in Lean 4
as thm_q3_rank2_cubic_factor). Explicitly, sharpness L3 = 74 is achieved on Q3 (R) by the
1
2−3t
closed-form interior family for any t ∈ (0, 23 ): set ct := 3(1−t)
, st := 3(1−t)
, and in R3 define for
θk = 2πk
3 (k = 0, 1, 2):
uk (t) :=

√

ct ,

√

st cos θk ,

T
√
st sin θk ,

wk := (0, − sin θk , cos θk )T ,

Ak (t) := (1 − t)uk (t)uk (t)T + twk wkT .
Direct computation verifies uk (t) ⊥ wk , ∥uk (t)∥ = ∥wk ∥ = 1, tr(Ak (t)) = 1, and
identically for all t ∈ (0, 23 ), with exact Quantum Schrijver ratio
R(t) = D3 u0 uT0 + w0 w0T , u1 uT1 + w1 w1T , u2 uT2 + w2 w2T
17


=

k=0 Ak (t) = I3

P2

7 − 18t + 12t2
,
4(1 − t)3


234
giving R( 61 ) = 125
= 1.872 < 2 and limt→0+ R(t) = 74 .
Finally, for n = 5, let S5 ∈ {0, ±1}5×5 be the cyclic skew-symmetric Paley matrix with
(S5 )jk = +1 if (j − k) mod 5 ∈ {1, 2} and −1 if (j − k) mod 5 ∈ {3, 4}, and set V := 12 S5 . Then
Vkk = 0, ∥vk ∥2 = 1, |V |2 = 14 (J5 − I5 ) is doubly stochastic, and because V T = −V , every odd-order

principal minor (|S| ∈ {1, 3, 5}) vanishes identically. The 52 = 10 pairs contribute 10 · ( 14 )2 = 58 .
Each of the five 4 × 4 principal submatrices of S5 is cyclically congruent to S5 [{0, 1, 2, 3}],
1
whose Pfaffian is s01 s23 − s02 s13 + s03 s12 = 1 − 1 − 1 = −1, so det(VS,S ) = (± 41 )2 = 16
and
1
5
5
421
5
2
| det(VS,S )| = 256 . Summing in (20) gives D5 (P ) = 1 + 8 + 256 = 256 < 3 .

Exact rank-2 Quantum Schrijver limit Dn(P)

(a) Non-Commutative Phase Separation Across n (Thm 5)

(b) Bloch-Sphere Generators of Wall
5
3

Classical Bn rank-2 wall (2)
Equatorial rank-2 (7/4, all n ≥ 3)
Spherical 2-designs (5/3, n = 4 & all n ≥ 6)
Simplex-cone Ln (L = , crosses 2 at n = 5)
Exact n = 5 Paley V = S : <
Higher-rank phase cancellation (n = 5, 6, 7)

2.1

4

2.0

52
27

1
2

5

5
3

421
256

1

1.9
0

1.8
1.7
1.6

SIC-POVM (n = 4)

421
256

5/3

1.5
2

3

4

−1
−1

Paley
(n = 5 )

5

6

Dimension n

7

8

9

10

−1
0

0

1

n = 4 SIC-POVM tetrahedron

1

n = 7 ℚ(√ 7 ) 2-design

Figure 3: (a) Exact rank-2 Quantum Schrijver boundary values across dimensions n = 2, . . . , 10:
classical Birkhoff wall 2, equatorial rank-2 curve 74 , universal symplectic spherical 2-design wall
5
3 for n = 4 and all n ≥ 6, simplex-cone curve Ln (crossing 2 at n = 5), exact rational n = 5
5
Paley witness 421
256 < 3 , and numerical higher-rank complex phase minima (1.6284, 1.6170, 1.5995
√
at n = 5, 6, 7). (b) Bloch-sphere geometry of the n = 4 SIC-POVM tetrahedron and n = 7 Q( 7)
spherical 2-design.

7

Formal Verification, Exact Symbolic Certificates, and Numerical Evidence

To eliminate any possibility of algebraic error, we machine-verified all algebraic cores and exact
witnesses across two independent tracks:
1. Constructive Init-only Lean 4.36.0 Formalization (lean/QuantumSchrijver.lean):
Compiled with lean -DwarningAsError=true using zero Mathlib imports, zero sorryAx, zero
Classical.choice, and zero native_decide. Across 30 formally verified scalar, algebraic,
and combinatorial theorems (certifying the auxiliary algebraic identities and discrete witnesses
underlying the analytic proofs, rather than the operator-theoretic theorems themselves), the
development certifies the merging step and base case of Lemma 4.1, the Weierstrass step, the
density-matrix comonotonicity factorization (27) and n = 2 vanishing gap, the cubic trace
P
ceiling 3i=1 λ3i ≤ 9 and 43 global Q3 floor, the cubic Gram factorization (1 − 2s)(1 + s)2 closing
the global rank-2 floor L3 = 74 , Schur’s degree-3 inequality and both algebraic barriers of
Theorem 1.5(b), the Cauchy–Schwarz Bloch-design floor 53 , all four algebraic spherical 2-design
generators {4, 6, 7, 9}, the semigroup theorem ∀n ≥ 6, ∃a, b, c, d ∈ N, 4a + 6b + 7c + 9d = n,
5
the rational n = 5 Paley Pfaffian and bound 421
256 < 3 , the exponential all-n ≥ 6 capacity
barrier (n + 2)2 < 2n+1 (with exact value 12 at n = 6), and the AM–GM core of Lemma 5.1.
18


2. AST-Audited Zero-Float Symbolic Suite (verify_zero_float.py): Audited by Python’s
ast module to contain zero floating-point
√ literals
√ and zero
√ float/complex casts, verifying
all five suites over exact fields Q, Q(i), Q( 2), Q( 3), Q( 7): exact non-commuting n = 2, 3
25 25 25
Kubo–Ando geometric-mean gaps, exact Q3 capacity 25
32 and cyclic Euler gradient ( 4 , 4 , 4 ),
exact 2-design properties and direct mixed-discriminant evaluation D4 (Ptet ) = 53 , exact
31-subset Ryser evaluation D5 (PPaley ) = 421
256 , and exact symbolic derivation of R(t) =
2
3
(7 − 18t + 12t )/(4(1 − t) ) for the closed-form Q3 (R) family.
Beyond our proved theorems, we conducted exploratory numerical stress-testing on Q4 (C) using
an exact 35-dimensional sequential contraction parameterization (achieving constraint residual
< 2 × 10−15 without Sinkhorn boundary noise). Across 1,500 random multi-scale trials and multistart BFGS runs on the strict interior of Q4 (C), we observed zero violations of Conjecture 1.1: the
Q
Quantum Bethe–Schrijver ratio D4 (A)/ Ψ4 (λ(Ak )) achieved minimum 1.0000243 ≥ 1. For the
Quantum Schrijver ratio, strict-interior BFGS stalled at 1.76145 (just above the block-direct-sum
value 74 of A(3) ⊕ I1 and above our proved rank-2 SIC-POVM boundary value 53 = 1.66667),
reflecting the fact that interior smooth optimization does not easily traverse singular rank-2
boundary faces where det(I4 − Ak ) → 0. Direct optimization of the exact boundary formula (20)
over zero-diagonal unit-column matrices V ∈ Cn×n accurately recovers 74 at n = 3 and 53 at n = 4,
and yields 1.62837 (n = 5), 1.61697 (n = 6), and 1.59951 (n = 7), all strictly above 1.

8

Open Problems

Our results bring sharp focus to three concrete open problems in non-commutative permanent
theory:
Open Problem 8.1 (Global All-n Quantum Schrijver and Quantum Bethe–Schrijver Inequalities).
Prove (or refute for some n ≥ 4) Conjecture 1.1 for all n ≥ 4 and all A ∈ Qn (C). By Theorem 1.4(c),
any all-n proof of (7) for n ≥ 6 must go beyond Gurvits’s truncated degree-bounded capacity
inequality; by Theorem 1.3(c), combining (7) with an existence and variational characterization of
the Quantum Schrijver scaling Ak = eαk GQk (In − Qk )G would simultaneously establish the full
Quantum Bethe Free Energy lower bound log Dn (A) ≥ FBethe (A; Q) and upgrade Bapat–Gurvits
stability from O(1/n) to an O(1) exponent across all n.
Open Problem 8.2 (Sharp Global Constant on Q3 (C) and Asymptotic Rank-2 Floor). Close the interQ
val [ 43 , 74 ] in Theorem 1.5(a) by determining whether inf A∈Q3 (C) D3 (Ak (I3 − Ak ))/ det(I3 − Ak ) =

P
7
2
4 . More generally, determine the exact asymptotic infimum lim inf n→∞ inf V 1+ |S|≥2 | det(VS,S )|
over irreducible zero-diagonal unit-column matrices V ∈ Cn×n : does complex phase cancellation
drive this limit all the way down to 1, or does a universal strictly-greater-than-1 floor persist?
Open Problem 8.3 (Quantum Anari–Rezaei Upper Bound). Does the non-commutative analogue
of the Anari–Rezaei theorem [1],
√

Dn (A1 , . . . , An ) ≤ ( 2)n sup exp FBethe (A; Q) ,
Q∈Qn (C)

hold for all n ≥ 1 and all A1 , . . . , An ∈ H++
n ? Our preliminary probes on Q3 , Q4 , Q5 found zero
violations, with equality attained at direct sums of 2 × 2 balanced blocks.

References
[1] Nima Anari and Alireza Rezaei. A tight analysis of Bethe approximation for permanent.
Proceedings of the 60th Annual IEEE Symposium on Foundations of Computer Science
(FOCS), pages 1434–1445, 2019.
[2] Ravindra B. Bapat. Mixed discriminants of positive semidefinite matrices. Linear Algebra
and its Applications, 126:107–124, 1989.
19


[3] Rajendra Bhatia. Positive Definite Matrices. Princeton University Press, 2007.
[4] Lluís Eriksson. Quantitative non-commutative stability of Bapat–Gurvits’s mixed discriminant
theorem, universal U (r) exterior-gauge invariance, and exact Laguerre convexity phase
transitions of the Marcus–Spielman–Srivastava polynomial. AIRR Sovereign Preprint Archive,
2026. Record ARR-2026-4D93M3C01B8KFVAJ.
[5] Leonid Gurvits. Classical complexity and quantum entanglement. Journal of Computer and
System Sciences, 69(3):448–484, 2004.
[6] Leonid Gurvits. Hyperbolic polynomials approach to van der Waerden/Schrijver–Valiant like
conjectures: sharper bounds, simpler proofs and algorithmic applications. Proceedings of the
38th Annual ACM Symposium on Theory of Computing (STOC), pages 417–426, 2006.
[7] Leonid Gurvits. Van der Waerden/Schrijver–Valiant like conjectures and stable (aka hyperbolic) homogeneous polynomials: one theorem for all. Electronic Journal of Combinatorics,
15(1):R66, 2008.
[8] Leonid Gurvits. Unleashing the power of Schrijver’s permanental inequality with the help
of the Bethe approximation. Electronic Colloquium on Computational Complexity (ECCC),
18:Report No. 169, 2011. arXiv:1106.2844.
[9] Fumio Hiai and Dénes Petz. The Golden–Thompson trace inequality is complemented. Linear
Algebra and its Applications, 181:153–185, 1993.
[10] Fumio Kubo and Tsuyoshi Ando. Means of positive linear operators. Mathematische Annalen,
246(3):205–224, 1980.
[11] Monique Laurent and Alexander Schrijver. On Leonid Gurvits’s proof for permanents.
American Mathematical Monthly, 117(10):903–911, 2010.
[12] Elliott H. Lieb. Convex trace functions and the Wigner–Yanase–Dyson conjecture. Advances
in Mathematics, 11(3):267–288, 1973.
[13] Karl Löwner. Über monotone Matrixfunktionen. Mathematische Zeitschrift, 38:177–216,
1934.
[14] Yoshio Mimura. A construction of spherical 2-design. Graphs and Combinatorics, 6(4):369–372,
1990.
[15] Joseph M. Renes, Robin Blume-Kohout, Andrew J. Scott, and Carlton M. Caves. Symmetric informationally complete quantum measurements. Journal of Mathematical Physics,
45(6):2171–2180, 2004.
[16] Alexander Schrijver. Counting 1-factors in regular bipartite graphs. Journal of Combinatorial
Theory, Series B, 72(1):122–135, 1998.

20
