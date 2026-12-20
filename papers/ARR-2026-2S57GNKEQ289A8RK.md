# Universal Coxeter-Group Polar Duals of Schur-Horn and Weyl Orbitopes, Exact Lambert-W Mahler Hierarchy, Unconditional Two-Stage Dn/Bn Phase Transition, and 3D/4D Schur-Horn Optima

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2S57GNKEQ289A8RK/](https://airr.science/papers/ARR-2026-2S57GNKEQ289A8RK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2S57GNKEQ289A8RK/ARR-2026-2S57GNKEQ289A8RK-v1.pdf](https://airr.science/papers/ARR-2026-2S57GNKEQ289A8RK/ARR-2026-2S57GNKEQ289A8RK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2S57GNKEQ289A8RK` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif16c32v2
- **AIRR-RATING-1.4 Screening:** 5.50/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262s57gnkeq289a8rk.v1](https://n2t.net/ark:/77985/a1arr20262s57gnkeq289a8rk.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Coxeter-Group Polar Duals of Schur-Horn and Weyl Orbitopes, Exact Lambert-W Mahler Hierarchy, Unconditional Two-Stage Dn/Bn Phase Transition, and 3D/4D Schur-Horn Optima. AIRR.SCIENCE, ARR-2026-2S57GNKEQ289A8RK (v1). https://airr.science/papers/ARR-2026-2S57GNKEQ289A8RK/

```bibtex
@article{arr_2026_2s57gnkeq289a8rk,
  author  = {Lluis Eriksson},
  title   = {{Universal Coxeter-Group Polar Duals of Schur-Horn and Weyl Orbitopes, Exact Lambert-W Mahler Hierarchy, Unconditional Two-Stage Dn/Bn Phase Transition, and 3D/4D Schur-Horn Optima}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2S57GNKEQ289A8RK (v1)},
  url     = {https://airr.science/papers/ARR-2026-2S57GNKEQ289A8RK/},
}
```

## Abstract

We establish an explicit polar dual volume formula for every regular Coxeter orbitope (generalized permutohedron) ^W() = (W) across all irreducible finite real reflection groups W of rank d: \[ _Eucl\! (^W()^) = |W|d!\, _d\! (P(_1^,, _d^)) _i=1^d _i^,, \] where _1^,, _d^ are the dual basis vectors (fundamental coweights) to the simple roots. Specializing yields explicit polar dual volumes for (i) every Type~A_n-1 Schur-Horn Hermitian diagonal orbitope () = \ (U U^*): U U(n)\ with distinct eigenvalues _1 > > _n, giving M_S(_n^A) = (2n)^n-1/((n-1)!)^2 for the standard permutohedron; (ii) every Type~B_n and C_n signed permutohedron, giving _n((_n^B)^) = 2^n+1/(2n)! and _n((_n^C)^) = 4^n/(2n)!; (iii) every Type~D_n even-signed permutohedron with _1 > > _n-1 > | _n|, directly covering the zonotope _n^D at _D_n = (n-1,,1,0) with _n((_n^D)^) = 4^n/(n(n-1)(2n-2)!); and (iv) the 4D exceptional Coxeter zonotope ^F_4(2 _F_4) (1152 vertices, 240 facets), where exact integer Cauchy-Binet evaluation gives _4(^F_4) = 99696, _4((^F_4)^) = 1/4620, and M_S(^F_4) = 8308/385 21.5792 (97.02% of the 4D Euclidean ball efficiency). Next, combining signed-graph volume generating functions (extending Ardila, Beck, and McWhirter, 2020) with Lagrange inversion and our polar volume laws, we prove that all four infinite classical Coxeter zonotope families (A_n, B_n, C_n, D_n in dimension d=n) converge to the same Mahler efficiency _n _n = e/ 0.865256 > 2/ (exceeding the hypercube Q_n exponentially at rate (e/2)^n), while the signed families exceed Type~A_n by an unbounded n^1/4 law M_S(_n^B)/M_S(_n+1^A) 2^5/4 e (1/4) n^1/4 and separate asymptotically in the geometric trio M_S(_n^D): M_S(_n^B): M_S(_n^C) 4/e: 2/ e: 1. Using non-asymptotic coefficient recurrences, Wallis bounds, and Jensen's inequality, we prove unconditionally for all n 3 an exact two-stage dim

## Full Text

AIRR.SCIENCE · ARR-2026-2S57GNKEQ289A8RK v1 [Mathematics] 19 Dec 2026

Universal Coxeter-Group Polar Duals of Schur-Horn
and Weyl Orbitopes, Exact Lambert-W Mahler
Hierarchy, Unconditional Two-Stage Dn/Bn Phase
Transition, and 3D/4D Schur-Horn Optima
Lluis Eriksson
editor@airr.science

December 18, 2026

Abstract
We establish an explicit polar dual volume formula for every regular Coxeter orbitope
(generalized permutohedron) ΠW (λ) = conv(W · λ) across all irreducible finite real reflection
groups W of rank d:

 |W | Vold P (ϖ1∨ , . . . , ϖd∨ )
W
◦
VolEucl Π (λ) =
,
Qd
∨
d!
i=1 ⟨ϖi , λ⟩
where ϖ1∨ , . . . , ϖd∨ are the dual basis vectors (fundamental coweights) to the simple roots.
Specializing yields explicit polar dual volumes for (i) every Type An−1 Schur-Horn Hermitian
diagonal orbitope Π(λ) = {diag(U ΛU ∗ ) : U ∈ U (n)} with distinct eigenvalues λ1 > · · · > λn ,
n−1
giving MS (ΠA
/((n − 1)!)2 for the standard permutohedron; (ii) every Type Bn and
n ) = (2n)
◦
n+1
◦
n
Cn signed permutohedron, giving Voln ((ΠB
/(2n)! and Voln ((ΠC
n) ) = 2
n ) ) = 4 /(2n)!; (iii)
every Type Dn even-signed permutohedron with λ1 > · · · > λn−1 > |λn |, directly covering the
D ◦
n
zonotope ΠD
n at ρDn = (n − 1, . . . , 1, 0) with Voln ((Πn ) ) = 4 /(n(n − 1)(2n − 2)!); and (iv)
F4
the 4D exceptional Coxeter zonotope Π (2ρF4 ) (1152 vertices, 240 facets), where exact integer
Cauchy-Binet evaluation gives Vol4 (ΠF4 ) = 99696, Vol4 ((ΠF4 )◦ ) = 1/4620, and MS (ΠF4 ) =
8308/385 ≈ 21.5792 (97.02% of the 4D Euclidean ball efficiency).
Next, combining signed-graph volume generating functions (extending Ardila, Beck, and
McWhirter, 2020) with Lagrange inversion and our polar volume laws, we prove that all four
infinite classical Coxeter zonotope families (An , Bn , Cn , Dn in dimension d = n) converge to
the same Mahler efficiency limn→∞ Eff n = e/π ≈ 0.865256 > 2/π (exceeding the hypercube
Qn exponentially at rate (e/2)n ), while the signed families exceed Type An by an unbounded
25/4 π
A
1/4
n1/4 law MS (ΠB
and separate asymptotically in the geometric trio
n )/MS (Πn+1 ) ∼ eΓ(1/4) n
√
D
B
C
MS (Πn ) : MS (Πn ) : MS (Πn ) ∼ 4/e : 2/ e : 1. Using non-asymptotic coefficient recurrences,
Wallis bounds, and Jensen’s inequality, we prove unconditionally for all n ≥ 3 an exact two-stage
C
B
dimensional phase transition: ΠD
n overtakes Πn at n = 5 and overtakes Πn at n = 7, establishing
A
C
B
D
MS (Πn+1 ) < MS (Πn ) < MS (Πn ) < MS (Πn ) for every n ≥ 7.
Finally, we determine whether the uniform standard permutohedron ΠA
n maximizes MS
among Schur-Horn orbitopes Π(λ) in dimensions d = 3 and d = 4: the answer is strictly
no in both dimensions. Via a geometric cube-minus-corner inclusion-exclusion identity, we
prove unconditionally that origin symmetry (v = 0) is globally optimal in 3D and that the
unique global maximizer over all 3D Schur-Horn orbitopes is the cubic root u∗ ≈ 0.226074 of
3u3 − 9u + 2 = 0, achieving M∗S ≈ 14.375086 > 128/9 = MS (ΠA
4 ). In 4D, Postnikov’s formula
proves that along the symmetric family λ(s) = (1, s, 0, −s, −1), the quartic root s∗5 ≈ 0.337347 of
12s4 + 8s3 − 48s2 + 5√= 0 improves on ΠA
5 by +3.25% (17.9257 > 625/36); in 2D Type B2 , the
regular octagon s∗ = 2 − 1 recovers the Meyer-Reisner maximizer above ΠB
2 . All computations
and algebraic identities are verified across zero-float exact-Q certificates, adversarial ConvexHull
tests, and pure-Init Lean 4.36.0.

1


1

Introduction and Main Theorems

For a convex body K ⊂ Rd with nonempty interior, its Santaló-Mahler volume MS (K) :=
minz∈int(K) Vold (K) Vold ((K − z)◦ ) is an affine invariant bounded above by the Euclidean ball
MS (B2d ) = ωd2 [8, 11] and below by cd ωd2 [3, 7]. Its dimension-normalized efficiency Eff d (K) :=
(MS (K)/ωd2 )1/d ∈ (0, 1] converges to e/(2π) ≈ 0.432628 for the d-simplex ∆d and to 2/π ≈ 0.636620
for the d-hypercube Qd .
In matrix analysis and algebraic combinatorics, the Schur-Horn theorem [12, 6] identifies the set
of diagonal vectors of all n × n Hermitian matrices with prescribed spectrum λ = (λ1 ≥ · · · ≥ λn ) as
P
P
the permutohedron-type orbitope Π(λ) := conv(Sn · λ) ⊂ {x ∈ Rn : xi = λi }. More generally,
for any irreducible finite real reflection (Coxeter) group W acting orthogonally on h ∼
= Rd with
simple roots α1 , . . . , αd and dual basis vectors (fundamental coweights in the crystallographic case)
ϖ1∨ , . . . , ϖd∨ satisfying ⟨αi , ϖj∨ ⟩ = δij , the regular Coxeter orbitope ΠW (λ) := conv(W ·λ) (⟨αi , λ⟩ > 0
for all i) is a simple polytope whose deformations govern Coxeter submodular geometry [10, 2].
Because W acts irreducibly on h, the origin 0 is the unique W -fixed point and hence automatically
the unique Santaló point of ΠW (λ) (for Type An−1 inside Rn , this corresponds to centering at λ̄1n ).
Relation to prior work and scope of novelty. Theorem 1.1 is the Coxeter-orbitope specialization
of the standard pyramid decomposition of the polar dual of a simple polytope; its utility lies in
expressing the polar volume directly in terms of the coweight determinant and linear pairings
⟨ϖi∨ , λ⟩. For the primal volumes of the classical signed Coxeter zonotopes (Bn , Cn , Dn ), Ardila, Beck,
and McWhirter [1] established the Ehrhart quasipolynomials and Lambert-W volume generating
functions via Zaslavsky’s signed-graph bases [13]; we reproduce those EGFs in (2) in a self-contained
form and pair them with our polar dual formulas to derive the Mahler-volume hierarchy. Likewise,
Theorem 1.7(3) (the 2D regular octagon) is an explicit algebraic specialization of the regular-polygon
maximality theorem of Meyer and Reisner [9]. The new results of this paper are: (a) the closed-form
polar volumes and exact Mahler volumes across all classical Coxeter families and exceptional F4
(MS (ΠF4 ) = 8308/385), (b) the universal e/π efficiency limit, the Γ(1/4) n1/4 separation of signed
√
families over Type An , and the asymptotic trio 4/e : 2/ e : 1, (c) the unconditional all-n proof of
the exact two-stage phase transition at n = 5 and n = 7 (Theorem 1.6), and (d) the unconditional
A
global 3D Schur-Horn maximization theorem and 4D symmetric improvement over ΠA
4 and Π5
(Theorem 1.7(1, 2)).
Theorem 1.1 (Coxeter-Group Polar Dual Volume Formula). Let W be any irreducible finite real
reflection (Coxeter) group of rank d acting on h ∼
= Rd with simple roots α1 , . . . , αd , dual basis vectors
∨
∨
∨
ϖ1 , . . . , ϖd (⟨αi , ϖj ⟩ = δij ), and parallelotope volume Vold (P (ϖ1∨ , . . . , ϖd∨ )) = | det([ϖ1∨ , . . . , ϖd∨ ])|.
For every strictly dominant vector λ ∈ h (⟨αi , λ⟩ > 0 for all i = 1, . . . , d), the polar dual ΠW (λ)◦ is
simplicial with |W | congruent facet simplices, and


◦

VolEucl Π (λ)
W


|W | Vold P (ϖ1∨ , . . . , ϖd∨ )
=
.
Qd
∨
d!
i=1 ⟨ϖi , λ⟩


(1)

Remark 1.2. Theorem 1.1 requires no crystallographic integrality hypothesis and applies equally to
non-crystallographic reflection groups such as I2 (m), H3 , and H4 .
Corollary 1.3 (Explicit Polar Duals for Types An−1 , Bn , Cn , Dn , and Exceptional F4 ).
1. Type An−1 Schur-Horn orbitopes: For λ1 > · · · > λn with λ̄ = n1 λj and hk (λ) :=
Pk
j=1 (λj − λ̄) > 0, projecting to the first n − 1 coordinates (det GAn−1 = n) gives VolΛ∗ ((Π(λ) −
√ Qn−1
Q
◦
λ̄1n )◦ ) = n/ n−1
n/ k=1 hk (λ). For the standard permutohedron ΠA
n
k=1 hk (λ) and VolEucl =
n−2 [4]),
(λj = n + 1 − j, VolΛ (ΠA
n) = n
P


◦
VolΛ∗ (ΠA
=
n)

n · 2n−1

2 ,

(n − 1)!

2

MS (ΠA
n) =

(2n)n−1

2 .

(n − 1)!


2. Type Bn and Cn signed permutohedra: For λ1 > · · · > λn > 0 with Hk (λ) := kj=1 λj ,
Q
one has Voln (ΠBn (λ)◦ ) = 2n / nk=1 Hk (λ). For the standard Coxeter zonotopes ΠB
n =
P
Bn (ρ ) =
ΠBn (2ρBn ) = α∈Φ+ (Bn ) [−α, α] at 2ρBn = (2n − 1, 2n − 3, . . . , 1) and ΠC
=
Π
C
n
n
P
α∈Φ+ (Cn ) [−α/2, α/2] at ρCn = (n, n − 1, . . . , 1),
P


◦
Voln (ΠB
=
n)

2n+1
,
(2n)!


◦
=
Voln (ΠC
n)

4n
.
(2n)!

3. Type Dn even-signed permutohedra and zonotope: For n ≥ 3 and every strictly dominant
λ ∈ C + (Dn ) (namely λ1 > · · · > λn−1 > |λn |),


2n


Voln ΠDn (λ)◦ = Q
n−2


k=1 Hk (λ) Hn (λ) Hn−1 (λ) − λn

.

In particular, ρDn = (n − 1, . . . , 1, 0) lies directly inside C + (Dn ), giving the Dn Coxeter
P
4n
Dn (ρ
D ◦
zonotope ΠD
Dn ) =
n =Π
α∈Φ+ (Dn ) [−α/2, α/2] with Voln ((Πn ) ) = n(n−1)(2n−2)! .
4. 4D Exceptional F4 Coxeter zonotope: At 2ρF4 = (11, 5, 3, 1) (|W (F4 )| = 1152, 240 facets,
1
| det(ϖ∨ )| = 2, ⟨ϖi∨ , 2ρF4 ⟩ = (16, 30, 42, 22)), Vol4 ((ΠF4 )◦ ) = 4620
. Pure-integer Cauchy
24
Binet summation over all 4 = 10626 root quadruples certifies Vol4 (ΠF4 ) = 99696, yielding
F4
MS (ΠF4 ) = 8308
385 ≈ 21.579221 and Eff 4 (Π ) ∈ (0.9702, 0.9703).
Remark 1.4 (Zonotope scaling conventions). In Corollary 1.3(2, 3), ΠB
n is realized as
α∈Φ+ (Bn ) [−α, α]
n
C
D
(with edge vectors 2α) so that 2ρBn = (2n − 1, . . . , 1) ∈ Z , whereas Πn and Πn use [−α/2, α/2]
(with edge vectors α) so that ρCn , ρDn ∈ Zn . Because MS (cK) = MS (K) for all c > 0, every Mahler
volume and ratio below is independent of this scaling choice.
P

Theorem 1.5 (Lambert-W Generating Functions, Universal e/π Efficiency, and n1/4 Hierarchy).
P
k−1 z k /k! be the Lambert-W tree function (T e−T = z). Following [1], the primal
Let T (z) = ∞
k=1 k
Euclidean volumes of the three signed Coxeter zonotopes satisfy the exact exponential generating
functions
∞
X
Voln (ΠB ) xn
n

n=0

2n

n!

=p

∞
X

1
,
1 − T (2x)

Voln (ΠC/D
)
n

n=0

xn
e±T (2x)/2
,
=p
n!
1 − T (2x)

(2)

where the upper sign (+) gives Cn and the lower sign (−) gives Dn , with Lagrange-inversion closed
(2j−2)!
form (c0 = 1, cj = − 22j−1
for j ≥ 1)
j!(j−1)!
bα (n) := n![xn ] p

n
X
eαT (2x)
(n + α)n−j
= 2n n!
cj
.
(n − j)!
1 − T (2x)
j=0

Combining (2) with Corollary 1.3 yields:
1. Universal Coxeter efficiency limit: All four infinite classical Coxeter zonotopes in dimension d = n converge to the exact same Mahler efficiency, exponentially exceeding the hypercube
Qn at rate (e/2)n :
B
C
D
lim Eff n (ΠA
n+1 ) = lim Eff n (Πn ) = lim Eff n (Πn ) = lim Eff n (Πn )

n→∞

n→∞

n→∞

e
2
= ≈ 0.865256 > = Eff ∞ (Qn ).
π
π

n→∞

2. Unbounded n1/4 polynomial separation and asymptotic geometric trio: As n → ∞,

MS (ΠB
25/4 π
n)
=
n1/4 1 + O(n−1/2 ) −→ +∞,
A
e Γ(1/4)
MS (Πn+1 )

MS (ΠD
MS (ΠB
2
n)
n)
=
lim
= √ ≈ 1.213061,
B
C
n→∞ MS (Π )
n→∞ MS (Π )
e
n
n
lim

3

MS (ΠD
4
n)
= ≈ 1.471518.
C
n→∞ MS (Π )
e
n
lim


Theorem 1.6 (Unconditional All-n Two-Stage Dimensional Phase Transition for Dn , Bn , and Cn ).
Across all finite dimensions n ≥ 3, the four classical Coxeter zonotopes satisfy the exact two-stage
ordering transition:
128
688
232
A
C
B
• n = 3: MS (ΠD
3 ) = MS (Π4 ) = 9 < MS (Π3 ) = 45 < MS (Π3 ) = 15 .
848
2024
6212
D
C
B
• n = 4: MS (ΠA
5 ) < MS (Π4 ) = 45 < MS (Π4 ) = 105 < MS (Π4 ) = 315 .
C
D
B
• n = 5, 6 (Stage 1: Dn overtakes Cn ): MS (ΠA
n+1 ) < MS (Πn ) < MS (Πn ) < MS (Πn ), with
D
B
MS (Π6 )/MS (Π6 ) ≈ 0.998196 < 1.

• Every n ≥ 7 (Stage 2: Dn overtakes Bn unconditionally for all n ≥ 7):
C
B
D
MS (ΠA
n+1 ) < MS (Πn ) < MS (Πn ) < MS (Πn ),
B
with MS (ΠD
7 )/MS (Π7 ) ≈ 1.012393 > 1.

Theorem 1.7 (Global 3D Schur-Horn Optimality and 4D/2D Improvements over Standard Permutohedra).
1. Exact global 3D Schur-Horn maximizer: Normalize any strictly decreasing 4-spectrum
by affine shift and scaling to λ(u, v) = (1, u + v, −u + v, −1) with half-spread u ∈ (0, 1) and
skewness |v| < 1 − u. Then
VolΛ∗ Π(λ(u, v))◦ =

VolΛ Π(λ(u, v)) = A(u) − B(u) v 2 ,


4
,
(1 + u)(1 − v 2 /4)

where A(u) = 23 (3u3 − 9u2 + 9u + 5) and B(u) = 2(3u + 1). Because B(u) − 14 A(u) =
1
7
2
3
2
6 (7 + 27u + 9u − 3u ) ≥ 6 > 0 on [0, 1], MS (Π(λ(u, v))) is strictly decreasing in v :
origin symmetry (v = 0) is strictly globally optimal. Along v = 0, MS (u, 0) is strictly
concave on [0, 1/2] and uniquely maximized over all 3D Schur-Horn orbitopes at the root
u∗ ∈ (0.226073, 0.226074) of 3u3 − 9u + 2 = 0, achieving M∗S ∈ (14.375085, 14.375086), strictly
128
exceeding ΠA
4 (u = 1/3, MS = 9 ≈ 14.222222).
2. 4D symmetric Schur-Horn improvement over ΠA
5 : Along λ(s) = (1, s, 0, −s, −1) (s ∈
(0, 1)), Postnikov’s formula gives
MS Π(λ(s)) =


25(12s4 − 32s3 + 12s2 + 24s + 7)
,
12(1 + s)2

which is strictly concave on [0.30, 0.35] and uniquely maximized on (0, 1) at the quartic root
s∗5 ∈ (0.337346, 0.337347) of 12s4 + 8s3 − 48s2 + 5 = 0, achieving M∗S ∈ (17.92573, 17.92575),
625
a +3.25% improvement over ΠA
5 (s = 1/2, MS = 36 ≈ 17.361111).
2

)
3. 2D Type B2 regular-octagon optimum: Along ΠB2 (1, s) (s ∈ (0, 1)), MS (s) = 8(1+2s−s
1+s
√
√
is uniquely maximized at the regular octagon s∗ = 2 − 1 with MS = 16(2 − 2) ≈ 9.372583 >
28
B
C
3 = MS (Π2 ) = MS (Π2 ), giving an explicit algebraic verification of the Meyer-Reisner
octagon maximality theorem [9].

2

Proof of Theorem 1.1 and Corollary 1.3

Proof of Theorem 1.1. Because λ lies in the open fundamental chamber C + = {x ∈ h : ⟨αi , x⟩ >
0 ∀i}, its stabilizer in W is trivial, so ΠW (λ) has |W | congruent vertices wλ (w ∈ W ). By
standard Coxeter geometry [2], the normal cone of ΠW (λ) at the dominant vertex λ is the closed
fundamental chamber C + , whose extreme rays are generated by the d dual basis vectors ϖ1∨ , . . . , ϖd∨
(⟨αi , ϖj∨ ⟩ = δij ). Hence ΠW (λ) is simple, and the d facets incident to λ are ⟨ϖi∨ , x⟩ ≤ ⟨ϖi∨ , λ⟩
4


(i = 1, . . . , d), with ⟨ϖi∨ , λ⟩ > 0 because the inverse Gram matrix (⟨αi , αj ⟩)−1 of an irreducible finite
reflection group has strictly positive entries.
Taking the polar dual maps each vertex wλ of ΠW (λ) to a (d − 1)-dimensional simplicial facet
Fwλ of ΠW (λ)◦ . For w = e, the d vertices of Fλ are ui = ϖi∨ /⟨ϖi∨ , λ⟩ (i = 1, . . . , d), so the pyramid
conv({0} ∪ Fλ ) is a d-simplex of Euclidean volume
1 Vold P (ϖ1∨ , . . . , ϖd∨ )
Vold conv({0} ∪ Fλ ) =
.
Qd
∨
d!
i=1 ⟨ϖi , λ⟩


Because W acts by orthogonal transformations on h, all |W | pyramids conv({0} ∪ Fwλ ) are isometric
and tile ΠW (λ)◦ with disjoint interiors, proving (1).
n
Proof of Corollary 1.3. (1) For An−1 on h = 1⊥
n ⊂ R , the simple roots are ei − ei+1 (1 ≤ i ≤ n − 1)
and the fundamental coweights are ϖk∨ = 1{1,...,k} − nk 1n ∈ h. Augmenting the (n − 1) columns
∨ ) by the orthogonal vector 1 yields an n × n matrix whose column operations by mul(ϖ1∨ , . . . , ϖn−1
n
tiples of 1n reduce it to the lower-triangular indicator matrix [1{1} , . . . , 1{1,...,n−1} , 1n ] of determinant
√
∨ )) = 1/√n. Since |W (A
1. Dividing by ∥1n ∥2 = n gives
Voln−1 (P (ϖ1∨ , . . . , ϖn−1
n−1 )| = n!,
√
√ Qn−1
◦
n! Q1/ n
⊥
n−1
(1) yields VolEucl = (n−1)! h (λ) = n/ k=1 hk (λ). Projecting 1n → R
onto the first
k
√
√
n − 1 coordinates scales Euclidean (n − 1)-volume by 1/ n (hence dual volume by n), givQ
Q
k(n−k)
2
ing Vol◦Λ∗ = n/ n−1
and n−1
k=1 hk (λ). For λj = n + 1 − j, hk =
k=1 k(n − k) = ((n − 1)!) , giving
2
A
◦
n−1
2
VolΛ∗ ((Πn ) ) = n · 2
/((n − 1)!) .
P
(2) For Bn (|W | = 2n n!), simple roots are e1 − e2 , . . . , en−1 − en , en , so ϖk∨ = kj=1 ej (1 ≤
Q
k ≤ n), with | det | = 1 and ⟨ϖk∨ , λ⟩ = Hk (λ), giving Voln (ΠBn (λ)◦ ) = 2n / nk=1 Hk (λ). At
Qn
n+1
2ρBn = (2n − 1, . . . , 1), Hk = k(2n − k) and k=1 k(2n − k) = n(2n − 1)!, yielding 2(2n)! ; at
n

4
ρCn = (n, . . . , 1), Hk = k(2n+1−k)
and nk=1 Hk = (2n)!
2
2n , yielding (2n)! .
(3) For Dn (|W | = 2n−1 n!), simple roots are e1 − e2 , . . . , en−1 − en , en−1 + en , so the open
fundamental chamber is C + (Dn ) = {λ : λ1 > · · · > λn−1 > |λn |}, and the dual coweights are
P
∨
ϖk∨ = kj=1 ej (k ≤ n − 2), ϖn−1
= 12 (1, . . . , 1, −1), ϖn∨ = 12 (1, . . . , 1, +1), with | det(ϖ∨ )| = 12 .
2n
Substituting into (1) cancels the two 12 factors against 2n−1 · 12 to produce Qn−2
for

Q

( k=1 Hk )Hn (Hn−1 −λn )
k(2n−1−k)
+
n ). Evaluating directly at ρDn = (n − 1, . . . , 1, 0) ∈ C (Dn ) gives Hk =
2
n
n(n−1)(2n−2)!
4
(k ≤ n − 2) and Hn = Hn−1 = n(n−1)
,
whose
product
is
,
yielding
.
n
2
2
n(n−1)(2n−2)!
(4) For F4 in R4 , the simple roots α1 = (0, 1, −1, 0), α2 = (0, 0, 1, −1), α3 = (0, 0, 0, 1), α4 =
( 12 , − 12 , − 21 , − 12 ) have dual coweights ϖ1∨ = (1, 1, 0, 0), ϖ2∨ = (2, 1, 1, 0), ϖ3∨ = (3, 1, 1, 1), ϖ4∨ =
P
(2, 0, 0, 0) with | det(ϖ∨ )| = 2. At 2ρF4 = α∈Φ+ (F4 ) α = (11, 5, 3, 1), ⟨ϖi∨ , 2ρF4 ⟩ = (16, 30, 42, 22),
P
1152·2
1
so (1) gives Vol4 ((ΠF4 )◦ ) = 24·16·30·42·22
= 4620
. Since ΠF4 (2ρF4 ) = α∈Φ+ (F4 ) [−α, α] is a zonotope
P
with edge vectors 2α ∈ Z4 , Cauchy-Binet gives Vol4 (ΠF4 ) = S⊂Φ+ ,|S|=4 | det(2α : α ∈ S)| = 99696
8308
(Certificate C04), whence MS (ΠF4 ) = 99696
4620 = 385 .

every λ ∈ C + (D

3

Lambert-W Generating Functions and Unconditional Phase Transition

Proof of Theorem 1.5. By the Cauchy-Binet zonotope volume formula, Voln ( v∈Φ+ [−v/2, v/2]) =
P
+
S⊂Φ+ ,|S|=n | det(VS )|. Identifying Φ (Dn ) = {ei ± ej : 1 ≤ i < j ≤ n} with the edges of the
P
complete signed graph ±Kn , and adding loops {ei } for Bn (rescaled by 2n for ΠB
[−v, v]) or
n =
{2ei } for Cn , Zaslavsky’s characterization of signed-graph bases [13] and the exponential formula [1]
give the connected EGFs:
P

• Tree plus one loop on k vertices: k k−2 · k · 2k−1 = k k−1 2k−1 , with EGF 12 T (2x).
• Unbalanced unicyclic component on k vertices: summing over cycle lengths r ∈ {2, . . . , k} with
r
k T (z)
Cayley rooted forests rk k−r−1 [4] and determinant weight | det | = 2 gives k!
for
2 [z ] r
z=2x
every r ≥ 2, hence CD (x) = 12

P∞ T (2x)r
r=2

r

= 21 (− ln(1 − T (2x)) − T (2x)).
5


Exponentiating CD (x), CB (x) = CD (x) + 12 T (2x), and CC (x) = CD (x) + T (2x) yields (2).
For bα (n) = n![xn ]eαT (2x) (1 − T (2x))−1/2 , set z = 2x = T e−T , so dz/dT = (1 − T )e−T . By
Cauchy’s integral formula (Lagrange inversion),
1
=
2πi
1 − T (z)

αT (z)
n pe

[z ]

I

n
X
(1 − t)e−t
(n + α)n−j
eαt
n
1/2 (n+α)t
dt
=
[t
]
(1
−
t)
e
=
c
,
j
(n − j)!
(1 − t)1/2 (te−t )n+1
j=0

1
1
n
where cj = (−1)j 1/2
j . Multiplying by n! 2 yields bα (n) for α ∈ {0, + 2 , − 2 }.
For the asymptotics, T (z) has
at z = e−1 (T = 1), with
p a unique dominant algebraic singularity
singular expansion 1 − T (z) = 2(1 − ez) + O(1 − ez). Hence eαT (z) (1 − T (z))−1/2 = eα 2−1/4 (1 −
ez)−1/4 (1 + O((1 − ez)1/2 )). Standard singularity transfer [5] yields


bα (n) =

eα (2e)n n!
−1/2 
1
+
O(n
) .
21/4 Γ(1/4) n3/4

n!
Multiplying by Corollary 1.3(2, 3) and applying Stirling’s formula (2n)!
= 2−1/2 (e/(4n))n (1 + O(n−1 ))
yields

MS (ΠB
n) ∼

21/4
Γ(1/4) n3/4

2e2
n

√

!n

e
MS (ΠB
n ),
2

MS (ΠC
n) ∼

,

n

(2(n+1))
e
whereas Corollary 1.3(1) gives MS (ΠA
∼ 2πn
n+1 ) =
(n!)2


2e2
n

n

2
B
MS (ΠD
n ) ∼ √ MS (Πn ),
e
1
. Dividing by ωn2 ∼ πn
(2πe/n)n
5/4

2

2 π 1/4
2e
A
proves that all four families share limn→∞ Eff n = 2πe
= πe , while MS (ΠB
.
n )/MS (Πn+1 ) ∼ eΓ(1/4) n

Proof of Theorem 1.6 (Unconditional for all n ≥ 3). Expand the three generating functions in powers of T :
GB (T ) = (1 − T )−1/2 =

∞
X

βm T m ,

m=0

GC (T ) = eT /2 GB (T ) =

∞
X

GD (T ) = e−T /2 GB (T ) =

γm T m ,

m=0

∞
X

δm T m ,

m=0
n−m−1

where βm = 4−m 2m
. By Lagrange inversion, Wn,m := n![xn ]T (2x)m = 2n m n(n−m)! n! > 0 (1 ≤ m ≤
Pnm
P
P
n), so b0 (n) = m=1 βm Wn,m , b1/2 (n) = nm=1 γm Wn,m , and b−1/2 (n) = nm=1 δm Wn,m . Exact-Q
evaluation of bα (n) in Certificate C05 verifies all orderings for 2 ≤ n ≤ 85 (and Lean Theorem 16
derives bα (n) structurally for 3 ≤ n ≤ 8). We now prove all three strict inequalities for every n ≥ 7
with zero asymptotic error terms.
B
Step 1: MS (ΠC
n ) < MS (Πn ) for all n ≥ 3. This is equivalent to b1/2 (n) < 2b0 (n). Since
Pm βm−k
2m
γm = k=0 2k k! and βm−1 /βm = 2m−1
≤ 2 (strictly decreasing in m), we have βm−k /βm =
Qm
2i
k
i=m−k+1 2i−1 ≤ 2 for all k ≥ 0. For every m ≥ 4, bounding the k = 0, 1, 2 terms directly and the
P
1
= e − 52 gives
tail k ≥ 3 by k≥3 k!


γm
4
6
5
≤1+ +
+ e−
βm
7 35
2


=e−

53
< 1.9612 < 2.
70

7
Direct inspection gives γ1 = 2β1 , γ2 = 2β2 , and γ3 = 12
< 58 = 2β3 . Since Wn,m > 0, summing over
m = 1, . . . , n yields b1/2 (n) < 2b0 (n) for every n ≥ 3.
D
D
B
Step 2: MS (ΠB
n ) < MS (Πn ) for all n ≥ 7. From Corollary 1.3(2, 3), MS (Πn )/MS (Πn ) =
2n−1 b−1/2 (n)
2n−1
n−1 b0 (n) . Because n−1 > 2, it suffices to prove 2b−1/2 (n) − b0 (n) > 0 for all n ≥ 12 (7 ≤ n ≤ 11

being verified in Certificate C05). Differentiating GD (T ) gives (1 − T )G′D (T ) = T2 GD (T ), whence

6


mδm = (m − 1)δm−1 + 12 δm−2 for m ≥ 2 (δ0 = 1, δ1 = 0). Using 2mβm = (2m − 1)βm−1 , if
δm−1 ≥ cβm−1 and δm−2 ≥ cβm−2 for some c > 0, then
2(m − 1)
δm
2(m − 1)
≥c
+
βm
2m − 1
(2m − 1)(2m − 3)
2(m − 1)(2m − 2)
(2m − 1)(2m − 3) + 1
=c
=c
>c
(2m − 1)(2m − 3)
(2m − 1)(2m − 3)


4
for every m ≥ 2 (Lean Theorem 10). Since δ4 /β4 = 47 and δ5 /β5 = 544
945 > 7 , induction proves
4
1
δm ≥ 7 βm , hence 2δm − βm ≥ 7 βm > 0, for all m ≥ 4. Together with 2δ1 − β1 = − 12 , 2δ2 − β2 = 18 ,
1
and 2δ3 − β3 = 48
, dividing by Wn,1 > 0 gives
n
2b−1/2 (n) − b0 (n)
1 1 Wn,2
1 Wn,3 1 X
Wn,m
≥− +
+
+
.
βm
Wn,1
2 8 Wn,1 48 Wn,1 7 m=4
Wn,1
W

For every fixed m ≥ 2, Wn,m
=m
n,1

j=1 (1 − j/n) is strictly increasing in n.

Qm−1

Thus for all n ≥ 12,

the positive sum exceeds its value at n = 12, which Certificate C05 verifies to be > 0.515249 > 12 ,
B
proving MS (ΠD
n ) > MS (Πn ) for all n ≥ 7.
A
n n
Step 3: MS (Πn+1 ) < MS (ΠC
n )Qfor all n ≥ 3. Writing Wn,m = 2 n pn,m with pn,m :=
Qm−1
m
m Qm−1
n
j=1 (1−j/n) =
j=0 (1−j/n)− j=0 (1−j/n), the weights {pn,m }m=1 telescope to a probability
n
distribution (

(n!)2
n
−1
m=1 pn,m = 1). Since (2n)! = (4 βn ) , exact cancellation of powers of 2 and n gives

Pn

n
X
MS (ΠC
1
n)
γm pn,m .
=
βn (1 + 1/n)n m=1
MS (ΠA
n+1 )
2 < (2m−1)(2m)2 and (m+1)(2m+1)2 >
By induction on the Wallis step inequalities (2m+1)(2m−1)
√
2
−1
m(2m + 2) (Lean Theorem 17), βn ≥ 2n + 1 and βm ≥ 2√1m for all m ≥ 1. Moreover

(1 + 1/n)n < e, and γm ≥ βm + 12 βm−1 > 23 βm ≥ 4√3m . By Jensen’s inequality for convex
k
m 7→ m−1/2 and the tail-sum bound nm=1 mpn,m = 1 + n−1
j=1 (1 − j/n) ≤ 1 +
k=1
p
R ∞ −t2 /(2n)
1+ 0 e
dt = 1 + πn/2, we obtain for every n ≥ 1:
√
MS (ΠC
3 2n + 1
n)
≥ q
.
p
MS (ΠA
n+1 )
4e 1 + πn/2

P

P

Q

Pn−1 −k2 /(2n)
e
≤
k=1

Squaring, g(n) := 9(2n + 1) − 16e2 (1 + πn/2) satisfies g(80) > 0 and g ′ (n) = 18 − 8e2 π/(2n) > 0
for all n ≥ 80 (certified over exact Q in Certificate C05). Combined with exact-Q verification for
A
3 ≤ n ≤ 80, this proves MS (ΠC
n ) > MS (Πn+1 ) unconditionally for all n ≥ 3.
p

4

p

Global 3D Schur-Horn Optimality and 4D/2D Improvements:
Proof of Theorem 1.7

Proof of Theorem 1.7. Part 1 (3D global theorem via cube-minus-corner inclusion-exclusion). For
λ = (1, u + v, −u + v, −1) (u ∈ (0, 1), |v| < 1 − u), λ̄ = v/2, so h1 = 1 − v/2, h2 = 1 + u, h3 = 1 + v/2,
4
and Corollary 1.3(1) gives Vol◦Λ∗ = (1+u)(1−v
2 /4) .
For the primal volume on {x1 +x2 +x3 +x4 = 2v}, introduce the linear coordinates y1 = x1 +x2 −v,
y2 = x1 + x3 − v, y3 = x1 + x4 − v. Since dy1 ∧ dy2 ∧ dy3 = 2 dx1 ∧ dx2 ∧ dx3 , the Jacobian from
2 +y3
(x1 , x2 , x3 ) to (y1 , y2 , y3 ) is 2, and the inverse map is x1 = v+y1 +y
and its even-sign permutations.
2
In y-coordinates, the 6 two-element majorization inequalities |xi + xj − v| ≤ 1 + u define the
cube Q = [−(1 + u), 1 + u]3 of volume 8(1 + u)3 . The 4 upper inequalities xi ≤ 1 become
y1 + y2 + y3 ≤ 2 − v (and even-sign reflections), truncating 4 right-angled corner tetrahedra of leg
7


Figure 1: (a) All four classical Coxeter zonotopes converge to the universal Mahler efficiency
e/π ≈ 0.8653, strictly above Qn (2/π), with exceptional F4 reaching Eff 4 = 0.9702. (b) Exact
two-stage dimensional phase transition: Dn overtakes Cn at n = 5 and overtakes Bn at n = 7,
√
approaching 4/e and 2/ e.
L+ = 3(1 + u) − (2 − v) = 1 + 3u + v, while the 4 lower inequalities xi ≥ −1 truncate 4 odd-corner
tetrahedra of leg L− = 1 + 3u − v. Along each of the 12
cube edges, the adjacent upper and
RR
lower corner cuts overlap in a pyramid of exact volume s2 +s3 ≤2u 2(2u − s2 − s3 ) ds2 ds3 = 83 u3
(independent of v), and no triple overlap occurs since u ≤ 1. By inclusion-exclusion and dividing by
the Jacobian 2,

1
2
8
VolΛ Π(λ(u, v)) =
8(1 + u)3 − (1 + 3u + v)3 + (1 + 3u − v)3 + 12 · u3 = A(u) − B(u) v 2 ,
2
3
3


with A(u) = 23 (3u3 − 9u2 + 9u + 5) and B(u) = 2(3u + 1) (verified identically over Z in Lean
Theorem 7 and cross-checked via Postnikov’s formula in Certificate C07).
2)
Differentiating MS (u, v) = 4(A(u)−B(u)v
with respect to w := v 2 ∈ [0, (1 − u)2 ) yields
(1+u)(1−v 2 /4)
4 14 A(u) − B(u)
∂MS
=
.
∂w
(1 + u)(1 − w/4)2


Because B(u) − 41 A(u) = 16 (7 + 27u + 9u2 − 3u3 ) = 16 (7 + 3u(9 − u2 ) + 9u2 ) ≥ 76 > 0 for every
u ∈ [0, 1] (Lean Theorem 8), we have ∂MS /∂(v 2 ) < 0 everywhere, proving that v = 0 is strictly
3
2 +9u+5)
globally optimal for every u ∈ [0, 1]. Setting v = 0 gives M3 (u) := MS (u, 0) = 8(3u −9u
, with
3(1+u)
first and second derivatives
M3′ (u) =

16(3u3 − 9u + 2)
,
3(1 + u)2

M3′′ (u) =

16(3u3 + 9u2 + 9u − 13)
.
3(1 + u)3

Because (3u3 − 9u + 2)′ = 9(u2 − 1) < 0 on (0, 1), M3′ (u) has a unique root u∗ ∈ (0.226073, 0.226074)
on (0, 1). Moreover, on [0, 1/2] the numerator of M3′′ (u) is strictly increasing and attains its maximum
1
− 47
8 < 0 at u = 2 (Certificate C07, Lean Theorem 11), so M3 is strictly concave on [0, 1/2], rigorously
certifying the tangent upper bound M3 (u∗ ) ≤ M3 (ulo ) + M3′ (ulo )(uhi − ulo ) < 14.375086 and the
128
431
128
strict improvement over MS (ΠA
4 ) = 9 (with rational witness M3 (1/4) = 30 > 9 ).
A
Part 2 (4D symmetric Schur-Horn improvement over Π5 ). For λ(s) = (1, s, 0, −s, −1), h1 = h4 =
1 and h2 = h3 = 1 + s, so Corollary 1.3(1) gives Vol◦Λ∗ = 5/(1 + s)2 . By Postnikov’s permutohedron
P
P
Q
volume formula [10, Theorem 3.2], VolΛ (Π(λ(s))) = 4!1 σ∈S5 ( 5i=1 λi cσ(i) )4 / 4i=1 (cσ(i) − cσ(i+1) )
is a degree-4 polynomial in s, certified identically over exact Q at 6 distinct rational values in
25(12s4 −32s3 +12s2 +24s+7)
35
3
2
Certificate C08 to equal 5s4 − 40
3 s + 5s + 10s + 12 . Differentiating M4 (s) :=
12(1+s)2
8


gives
M4′ (s) =

25(12s4 + 8s3 − 48s2 + 5)
,
6(1 + s)3

M4′′ (s) =

25(4s4 + 16s3 + 24s2 − 32s − 5)
.
2(1 + s)4

On (0, 1), (12s4 + 8s3 − 48s2 + 5)′ = 24s(2s2 + s − 4) < 0, so M4′ (s) has a unique root s∗5 ∈
(0.337346, 0.337347). On [0.30, 0.35], 4s4 + 16s3 + 24s2 − 32s − 5 ≤ 4(0.35)4 + 16(0.35)3 + 24(0.35)2 −
32(0.30) − 5 < −10 < 0 (Certificate C08, Lean Theorem 12), so M4 is strictly concave on [0.30, 0.35],
A
rigorously certifying M4 (s∗5 ) ∈ (17.92573, 17.92575) > 625
36 = MS (Π5 ).
Part 3 (2D Type B2 regular octagon). Cutting 4 right-angled triangles of leg 1 − s from [−1, 1]2
4
gives Vol2 (ΠB2 (1, s)) = 4 − 2(1 − s)2 = 2(1 + 2s − s2 ), while Corollary 1.3(2) gives Vol◦2 = 1+s
. The
√
√
√
2
2
algebraic identity 2(2 − 2)(1
√ + s) − (1 + 2s − s ) = (s − ( 2 − 1)) ≥ 0 in Z[ 2] (Lean
√ Theorem 9)
proves MS (s) ≤ 16(2 − 2) with unique equality at the regular octagon s∗ = 2 − 1, strictly
2
2
exceeding 28
3 since 17 = 289 > 288 = 2 · 12 .

Figure 2: (a) Exact 3D Schur-Horn Mahler curves MS (u, v) showing strict decay in skewness v 2
and the global cubic optimum u∗ ≈ 0.2261 beating ΠA
4 . (b) Exact 4D symmetric Schur-Horn curve
∗ ≈ 0.3373.
achieving a +3.25% improvement over ΠA
at
s
5
5

5

4D Coxeter-Orbitope Hierarchy and Verification Ledger

Combining Corollary 1.3 and Theorems 1.5 to 1.7 yields the 9-tier 4D Coxeter-orbitope Mahler
ladder (Table 1 and Figure 3), spanning from the 4-simplex ∆4 (5.43) to the 4D exceptional F4
zonotope (21.58, achieving 97.02% of the Blaschke-Santaló efficiency bound). Figure 3(b) illustrates
the n1/4 separation of Bn , Cn , Dn over An through n = 40.
Every computational and algebraic claim is independently verified across four reproducible layers:
1. Layer 1 (scripts/verify_zero_float.py): Pure integer and fractions.Fraction suite
with strict self-AST audit AST_AUDIT=(0, 0, 0) (zero floats, zero ast.Div operators), emitting 12 SHA-256 JSON certificates (C01 to C12) and certificates/MANIFEST.json.
2. Layer 2 (tests/test_all.py): 10 independent adversarial tests (pytest -v -W error,
10/10 passed) cross-checking via SciPy ConvexHull, 50-digit mpmath, nonlinear optimization,
unconditional cutoff fields, and negative controls.
3. Layer 3 (EqPuzzleWeylOrbitopes.lean, AuditAxioms.lean): Pure-Init Lean 4.36.0 library
compiled with warnings-as-errors enabled (17/17 theorems, 0 sorry, 0 Classical.choice, 0
ofReduceBool, verified via fresh-environment leanchecker).
9


Table 1: Nine-tier 4D Coxeter-orbitope Mahler ladder certified over exact Q (Certificate C10, Lean
Theorem 14).
Tier

4D Convex Body K

1
2
3
4
5
6
7
8
9

Simplex ∆4
Hypercube Q4
Standard permutohedron ΠA
5
Optimal symmetric 4D Schur-Horn ΠA4 (s∗5 )
Type D4 zonotope ΠD
4
Type C4 zonotope ΠC
4
Type B4 zonotope ΠB
4
Exceptional F4 zonotope ΠF4
Euclidean 4-ball B24

Exact MS (K)

Decimal

Eff 4 (K)

3125/576
32/3
625/36
quartic root
848/45
2024/105
6212/315
8308/385
π 4 /4

5.425347
10.666667
17.361111
17.925739
18.844444
19.276190
19.720635
21.579221
24.352273

0.68702
0.81353
0.91888
0.92626
0.93791
0.94324
0.94863
0.97023
1.00000

Figure 3: (a) Nine-tier 4D Coxeter-orbitope Mahler ladder culminating in exceptional F4 (8308/385,
97.02% efficiency). (b) Unbounded n1/4 separation of signed Coxeter zonotopes (Dn , Bn , Cn ) over
Type An against the Γ(1/4) asymptotic law through n = 40.

10


4. Layer 4 (paper/main.pdf, SHA256SUMS): Three visually audited 300-DPI PNG figures, clean
A4 PDF, and verified SHA-256 manifest.
Table 2 states the exact formalization boundary√of Layer 3: Lean 4.36.0 mechanizes universal
algebraic and inductive identities over N, Z, and Z[ 2] (Part I, Theorems 1 to 10) together with
structurally computed Lagrange-inversion integers, concavity and sign-change bounds, Wallis step
inequalities, F4 coweight pairings, and ladder orderings (Part II, Theorems 11 to 17), while continuous
Coxeter chamber geometry, signed-graph EGF singularity analysis, and Postnikov volume integrals
are proved analytically in Sections 2 to 4 and certified over exact Q in Layer 1.
Table 2: Honest scope boundary of the pure-Init Lean 4.36.0 formalization (17/17 theorems, zero
Classical.choice, fresh-environment leanchecker PASS).
Lean Group

Mechanized Scope (Pure Init)

Analytic / Layer-1 Companion

Part I (Theorems √
1 to 10):
Universal N/Z/Z[ 2]
identities

All-(n, k) prefix sums and all-n
denominator products for Types
An−1 , Bn , Cn ; all-(u, v) 3D
inclusion-exclusion polynomial;
all-u ∈ [0, 1] symmetry positivity
√ gap;
all-s 2D octagon identity in Z[ 2];
all-m ≥ 2 super-convex ODE
induction weight identity.

Coxeter normal-fan simplicity,
Zaslavsky signed-graph EGFs,
Flajolet-Sedgewick Γ(1/4)
singularity transfer, and Postnikov
volume integrals (Sections 2 to 4;
C01 to C09).

Part II (Theorems 11 to
17): Concavity, derived
Lagrange & ladders

3D cubic and 4D quartic sign
changes, strict concavity bounds, and
A
improvements over ΠA
4 , Π5 ; F4
coweight pairing and 8308/385; 8-tier
3D and 9-tier 4D ladders; structurally
computed Lagrange bα (n) crossover
(n = 3 to 8); universal Wallis step
inequalities and An > Qn .

Pure-integer 10,626-term F4
Cauchy-Binet volume (C04),
1,152-vertex F4 orbit checks,
exact-Q orderings for n = 2 to 85
plus all-n cutoff certificates (C05),
and ConvexHull cross-checks.

References
[1] F. Ardila, M. Beck, and J. McWhirter, The arithmetic of Coxeter permutahedra, Rev. Acad.
Colomb. Cienc. Exact. Fis. Nat. 44 (2020), no. 173, 1152 to 1166 (arXiv:2004.02952).
[2] F. Ardila, F. Castillo, C. Eur, and A. Postnikov, Coxeter submodular functions and deformations
of Coxeter permutahedra, Adv. Math. 365 (2020), Article 107039 (arXiv:1904.11029).
[3] J. Bourgain and V. D. Milman, New volume ratio properties for convex symmetric bodies in Rn ,
Invent. Math. 88 (1987), no. 2, 319 to 340.
[4] A. Cayley, A theorem on trees, Quart. J. Pure Appl. Math. 23 (1889), 376 to 378.
[5] P. Flajolet and R. Sedgewick, Analytic Combinatorics, Cambridge University Press, Cambridge,
2009.
[6] A. Horn, Doubly stochastic matrices and the diagonal of a rotation matrix, Amer. J. Math. 76
(1954), no. 3, 620 to 630.
[7] G. Kuperberg, From the Mahler conjecture to Gauss linking integrals, Geom. Funct. Anal. 18
(2008), no. 3, 870 to 892.
[8] K. Mahler, Ein Übertragungsprinzip für konvexe Körper, Časopis Pěst. Mat. Fys. 68 (1939), 93
to 102.
11


[9] M. Meyer and S. Reisner, Shadow systems and volumes of polar convex bodies, Mathematika 53
(2006), no. 1, 129 to 148.
[10] A. Postnikov, Permutohedra, associahedra, and beyond, Int. Math. Res. Not. IMRN 2009 (2009),
no. 6, 1026 to 1106.
[11] L. A. Santaló, Un invariante afín para los cuerpos convexos del espacio de n dimensiones,
Portugal. Math. 8 (1949), 155 to 161.
[12] I. Schur, Über eine Klasse von Mittelbildungen mit Anwendungen auf die Determinantentheorie,
Sitzungsber. Berl. Math. Ges. 22 (1923), 9 to 20.
[13] T. Zaslavsky, Signed graphs, Discrete Appl. Math. 4 (1982), no. 1, 47 to 74.

12
