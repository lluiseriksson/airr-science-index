# Nonvanishing of the Distinguished Y-Vectors, Endpoint Structure, and Comparison with Bond and Jordan's Conjecture on B_3(A'_{2n})

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2MQZZCEN24910V0J/](https://airr.science/papers/ARR-2026-2MQZZCEN24910V0J/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2MQZZCEN24910V0J/ARR-2026-2MQZZCEN24910V0J-v1.pdf](https://airr.science/papers/ARR-2026-2MQZZCEN24910V0J/ARR-2026-2MQZZCEN24910V0J-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2MQZZCEN24910V0J` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem180
- **AIRR-RATING-1.4 Screening:** 7.05/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262mqzzcen24910v0j.v1](https://n2t.net/ark:/77985/a1arr20262mqzzcen24910v0j.v1)

## How to Cite

> Lluis Eriksson (2026). Nonvanishing of the Distinguished Y-Vectors, Endpoint Structure, and Comparison with Bond and Jordan's Conjecture on B_3(A'_{2n}). AIRR.SCIENCE, ARR-2026-2MQZZCEN24910V0J (v1). https://airr.science/papers/ARR-2026-2MQZZCEN24910V0J/

```bibtex
@article{arr_2026_2mqzzcen24910v0j,
  author  = {Lluis Eriksson},
  title   = {{Nonvanishing of the Distinguished Y-Vectors, Endpoint Structure, and Comparison with Bond and Jordan's Conjecture on B_3(A'_{2n})}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2MQZZCEN24910V0J (v1)},
  url     = {https://airr.science/papers/ARR-2026-2MQZZCEN24910V0J/},
}
```

## Abstract

Let A_2n = x_1,,x_2n be the free associative algebra on 2n generators (n 2), let = 12 _i=1^n [x_i, x_i+n], and let A'_2n = A_2n/ be its symplectic quotient. In 2013, Bond and Jordan (J.\ Pure Appl.\ Algebra 217, 689-699, arXiv:1111.2316) conjectured (Conjecture~1.9) that the H_2n-module composition factors of B_3(A'_2n) = L_3(A'_2n)/L_4(A'_2n) are _(2,1^k), U_k:= _(1^k)/T_k, and Z_k/X_k for all odd 1 k n-1, remarked that this description was a theorem for 2n = 4, 6, and asserted in their proof outline that `` _k,s, and thus _k,s, is divisible by for all s 0.'' We establish four unconditional results and one explicitly conditional composition-factor comparison: enumerate Universal nonvanishing of Y^(k) (refuting Bond-Jordan's divisibility claim for all n 3). For every n 3 and every odd 1 k n-2, the explicit associative representative Y^(k) = (k+1)P_1 + P_2 of the distinguished Y_k-generator is nonzero in B_3(A'_2n). We prove this for all odd k 1 via a universal algebra homomorphism _k: A'_2n C (z_0,,z_k+1) with C = e,f,g /, obtaining (_k(Y^(k))) = -k(k+1)\,2^(k+1)/2 0, and independently at (n,k)=(3,1) via a two-term palindromic functional _y(Y^(1)) = -2. Together with exact dimensions B_3(A_6) = 16 and B_3(A'_6) = 15 in weight (1,1,0) and associative degree 4 (so = 1 = X_1[1]), this refutes Bond and Jordan's remark for 2n = 6. Nonvanishing of hook and Z_1 representatives. For all n 2, the hook generators v_k,0 (odd 1 k n-1) remain nonzero in B_3(A'_2n) by the retraction A'_2n A_n, and the associative representative of _1,0 remains nonzero in B_3(A'_2n) by retraction to A'_4 and a two-term palindromic functional giving _z(_1,0^lift) = -4. Exact vanishing identities and sign corrections. For all odd 1 k n, the image of X_k vanishes in B_3(A'_2n) via [ q_k, ] = k\, _k,0. For all odd 3 k n, we correct the primitive-form sign of _k = q_k-1^+ + (n-k+2)\,y a_k-1 and es

## Full Text

AIRR.SCIENCE · ARR-2026-2MQZZCEN24910V0J v1 [Mathematics] 19 Dec 2026

Nonvanishing of the Distinguished Y -Vectors, Endpoint Structure,
and Comparison with Bond and Jordan’s Conjecture on B3(A′2n)
Lluis Eriksson
December 2026

Abstract
A2n = C⟨x1 , . . . , x2n ⟩ be the free associative algebra on 2n generators (n ≥ 2), let ω =
PLet
n
′
[x
i=1 i , xi+n ], and let A2n = A2n /⟨ω⟩ be its symplectic quotient. In 2013, Bond and Jordan
(J. Pure Appl. Algebra 217, 689-699, arXiv:1111.2316) conjectured (Conjecture 1.9) that the
H2n -module composition factors of B3 (A′2n ) = L3 (A′2n )/L4 (A′2n ) are F(2,1k ) , Uk := F(1k ) /Tk ,
and Zk /Xk for all odd 1 ≤ k ≤ n−1, remarked that this description was a theorem for 2n = 4, 6,
and asserted in their proof outline that “ȳk,s , and thus x̄k,s , is divisible by ω for all s ≥ 0.”
We establish four unconditional results and one explicitly conditional composition-factor
comparison:
1
2

1. Universal nonvanishing of Y (k) (refuting Bond-Jordan’s divisibility claim for
all n ≥ 3). For every n ≥ 3 and every odd 1 ≤ k ≤ n − 2, the explicit associative
representative Y (k) = (k + 1)P1 + P2 of the distinguished Yk -generator is nonzero in
B3 (A′2n ). We prove this for all odd k ≥ 1 via a universal algebra homomorphism Θk :
A′2n → C ⊗ Λ(z0 , . . . , zk+1 ) with C = C⟨e, f, g⟩/⟨[f, g]⟩, obtaining ℓ(Θk (Y (k) )) = −k(k +
1) 2(k+1)/2 ̸= 0, and independently at (n, k) = (3, 1) via a two-term palindromic functional
ℓy (Y (1) ) = −2. Together with exact Q dimensions dim B3 (A6 ) = 16 and dim B3 (A′6 ) = 15
in weight (1, 1, 0) and associative degree 4 (so ker = 1 = dim X1 [1]), this refutes Bond and
Jordan’s remark for 2n = 6.
2. Nonvanishing of hook and Z1 representatives. For all n ≥ 2, the hook generators
vk,0 (odd 1 ≤ k ≤ n − 1) remain nonzero in B3 (A′2n ) by the retraction A′2n → An , and
the associative representative of z̄1,0 remains nonzero in B3 (A′2n ) by retraction to A′4 and
lift
a two-term palindromic functional giving ℓz (z̄1,0
) = −4.
3. Exact vanishing identities and sign corrections. For all odd 1 ≤ k ≤ n, the image
of Xk vanishes in B3 (A′2n ) via [b
qk , ω] = k x̄k,0 . For all odd 3 ≤ k ≤ n, we correct
+
the primitive-form sign of zk = ω ∧ qk−1
+ (n − k + 2) y ∧ ak−1 and establish the exact
+
decomposition (k − 1)zk = (2n − k + 3)(ω ∧ qk−1
) + 2(n − k + 2) dηk together with the
Feigin-Shoikhet-Jacobi identity [wk , ω] = ϕ0 (1
⊗
dη
Pn k ) ∈ Im(L3 (A2n ) ∩ ⟨ω⟩). For all even
n ≥ 2, the homogeneous Euler-primitive sum j=1 [p̃j,n , xj ω] lies in L3 (A2n ) ∩ ⟨ω⟩ because
an ∧ ω = 0.
4. Correction of the endpoint lattice for F(1n ) . Contrary to Theorem 2.6 of [2], the
primitive-form module F(1n ) does not have length 2: the submodule K = ker(dd− ) satisfies
0 ⊊ Xn ⊊ K ⊊ F(1n ) .
Finally, we record the exact comparison with Bond-Jordan Conjecture 1.9 at the level of abstract
H2n -module composition factors, explicitly noting that Yk−2 /Xk−2 ∼
= Xk−1 ∼
= Zk /Xk for every
odd 3 ≤ k ≤ n − 1. Conditional on the vanishing of all higher-s source summands (including
F(1n ) for odd n ≥ 3) and the source identifications of ȳn−1,0 and z̄k,0 , the abstract compositionfactor multiset has one additional Xn−1 for every odd n ≥ 3 (disproving Conjecture 1.9), agrees
with Conjecture 1.9 at even n ≥ 4 if Un−1 survives, and lacks Un−1 if Un−1 vanishes.

1


Table 2 separates analytical proofs, exact Z/Q script checks (9 dimension sectors), twoprime modular checks (5 larger sectors: 1 of degree 5 and 4 of degree 6, with the caveat
rankFp ≤ rankQ ), 50-digit mpmath.iv checks, and 21 subsidiary algebraic identities formalized
in Pure-Init Lean 4.36.0.

1

Introduction and Summary of Results

Let Am = C⟨x1 , . . . , xm ⟩ be the free associative algebra on m generators over C (every algebraic
statement below holds over any field of characteristic 0). Its lower central series is the descending filtration by Lie ideals L1 (Am ) = Am and Lr (Am ) = [Am , Lr−1 (Am )]. Let Mr (Am ) = Am Lr (Am )Am
be the two-sided associative ideal generated by Lr (Am ), and set Br (A) = Lr (A)/Lr+1 (A).
For m = 2n (n ≥ 2), let
n

ω :=

1X
[xi , xi+n ] ∈ L2 (A2n ),
2

A′2n := A2n /⟨ω⟩,

i=1

where ⟨ω⟩ is the two-sided associative ideal generated by ω. Building on the Feigin-Shoikhet isomorphism A2n /M3 (A2n ) ∼
= (Ωeven (C2n ), ∗) with Fedosov product a ∗ b = ab + da ∧ db [3] and the
W2n -module decomposition of B3 (A2n ) by Arbesfeld and Jordan [1], Bond and Jordan [2] constructed an action of the Hamiltonian Lie algebra H2n on each Br (A′2n ), determined A′2n /M3 (A′2n ),
B̄1 (A′2n ), and B2 (A′2n ), and stated the following conjecture (Conjecture 1.9, labeled B3thm in [2]).
Bond-Jordan Conjecture 1.9 ([2]). For every n ≥ 2, the H2n -module composition factors of
B3 (A′2n ) are
F(2,1k ) ,

Uk := F(1k ) /Tk ,

Zk /Xk

for k odd, 1 ≤ k ≤ n − 1.

In the remark following Conjecture 1.9, Bond and Jordan wrote that for 2n = 4, 6 the conjecture
is a theorem based on Magma computations. In Section 5 of [2], they also asserted that “ȳk,s , and
thus x̄k,s , is divisible by ω for all s ≥ 0,” and used Theorem 2.6 of [2] claiming that F(1n ) has
length 2.

1.1

Main Results

Throughout this paper, we distinguish three gradings: total associative degree (word length in A2n ),
polynomial coefficient degree (degree in xi for a form f (x) dxI ), and exterior form degree (length
|I| of dxI ).
P
Theorem 1.1. Let n ≥ 2, A2n = C⟨x1 , . . . , x2n ⟩, ω = 12 ni=1 [xi , xi+n ], and A′2n = A2n /⟨ω⟩.
Assuming
the Feigin-Shoikhet isomorphism [3] and the Arbesfeld-Jordan decomposition B3 (A2n ) ∼
=
Ln
G
[1]:
2i−1
)
i=1 (2,1
1. Universal nonvanishing of Y (k) (all n ≥ 3, odd 1 ≤ k ≤ n − 2). The explicit associative
lift Y (k) = (k +1)P1 +P2 defined in Section 5 satisfies Θk (Y (k) ) ∈
/ L4 (C ⊗Λ(z0 , . . . , zk+1 )) and
′
hence is nonzero in B3 (A2n ). Its translation derivatives satisfy ∂ℓ Y (k) = s(k + 2)Jk (pℓ,k+1 )
(1 ≤ ℓ ≤ k + 1) and 0 (ℓ ≥ k + 2), where s = 2(k+1)/2 . In particular, Bond and Jordan’s
assertion that ȳk,0 is divisible by ω fails for every n ≥ 3 and every odd 1 ≤ k ≤ n − 2. At
(n, k) = (3, 1), exact Q computation in weight (1, 1, 0) and total associative degree 4 yields
dim B3 (A6 ) = 16 and dim B3 (A′6 ) = 15 (with ker = 1 = dim X1 [1]), refuting the remark for
2n = 6.
2


2. Nonvanishing of hook and Z1 representatives (all n ≥ 2). The hook vector vk,0 is
nonzero in B3 (A′2n ) for every odd 1 ≤ k ≤ n − 1 (Proposition 4.1), and the associative lift
lift is nonzero in B (A′ ) for every n ≥ 2 with ℓ (z̄ lift ) = −4 (Theorem 4.3).
z̄1,0
3
z 1,0
2n
3. Exact vanishing identities (all n ≥ 2). For every odd 1 ≤ k ≤ n, the image of Xk
vanishes in B3 (A′2n ) via [b
qk , ω] = k x̄k,0 (Proposition 3.1). For every odd 3 ≤ k ≤ n, the true
+
primitive generator zk = ω ∧ qk−1
+ (n − k + 2) y ∧ ak−1 satisfies (k − 1)zk = (2n − k + 3)(ω ∧
+
+
qk−1 )+2(n−k+2) dηk where ηk = qk−1
∧yBJ ∈ Ωk−1 (C2n ) is even, and [wk , ω] = ϕ0 (1⊗dηk ) ∈
Im(L
Pn 3 (A2n ) ∩ ⟨ω⟩) (Theorem 3.4). For every even n ≥ 2, the canonical Euler-primitive sum
j=1 [p̃j,n , xj ω] lies in L3 (A2n ) ∩ ⟨ω⟩ (Proposition 3.2).
4. Refutation of the endpoint length-2 assertion for F(1n ) . For every n ≥ 2, the subspace
K := ker(dd− ) ⊆ F(1n ) is a proper intermediate H2n -submodule satisfying 0 ⊊ Xn ⊊ K ⊊
F(1n ) (Proposition 2.2).
Remark 1.2 (Distinction between source-submodule images and abstract composition factors). For
every 1 ≤ k ≤ n − 1, the symplectic de Rham operators induce H2n -module isomorphisms Yk /Xk ∼
=
Xk+1 and Zk /Xk ∼
= Xk−1 (with X0 = C). In particular, for every odd 3 ≤ k ≤ n − 1,
Yk−2 /Xk−2 ∼
= Xk−1 ∼
= Zk /Xk
as abstract H2n -modules. Thus, showing that the image of a source submodule Zk ⊂ F(1k ) vanishes
in B3 (A′2n ) does not exclude the isomorphism class Xk−1 from the composition factors of B3 (A′2n )
when Yk−2 /Xk−2 survives. Table 1 summarizes the exact resulting comparison with Bond-Jordan
Conjecture 1.9.
Table 1: Comparison of abstract H2n -module composition factors with Bond-Jordan Conjecture 1.9
(Uk := F(1k ) /Tk ). All rows for n ≥ 4 are conditional on vanishing of higher-s source summands
(including F(1n ) for odd n ≥ 3) and source identifications of ȳn−1,0 and z̄k,0 ; the n = 3 discrepancy
is confirmed unconditionally by exact Q computation at degree 4.
Regime

Source-level shift vs. [2]

Difference in abstract multiset vs. Conjecture 1.9

n=2
n=3
Odd n ≥ 5
Even n ≥ 4, Un−1 survives
Even n ≥ 4, Un−1 vanishes

None
Y1 /X1 survives
Yk /Xk (k ≤ n − 2) survive; Zk (k ≥ 3) killed
Yk /Xk (k ≤ n − 3) survive; Zk (k ≥ 3) killed
Same as above, plus Un−1 killed

None (F(2,1) , U1 , X0 )
One additional X2 (refutes 2n = 6 remark)
One additional Xn−1 (disproves Conj. 1.9)
None (all paired Yk−2 /Xk−2 ∼
= Zk /Xk cancel)
One missing Un−1

1.2

Verification Layers and Scope

Table 2 records the exact scope of each verification component. No claim in this paper relies on
floating-point arithmetic, and every Lean theorem is strictly identified as formalizing a subsidiary
algebraic, combinatorial, or lattice identity rather than the full representation theory of H2n .

2

Preliminaries, Branching, and Sign Audit

We use 1-based indices x1 , . . . , x2n in formulas (noting 0-based indices when referencing code). For
1 ≤ m ≤ 2n, define in Ω• (C2n ):
am := dx1 ∧· · ·∧dxm ,

dj ∧· · ·∧dxm (1 ≤ j ≤ m),
pj,m := (−1)j dx1 ∧· · ·∧dx

qm :=

m
X
j=1

3

xj pj,m .


Table 2: Exact separation of analytical proofs, computational certificates, and subsidiary Lean
identities.
Result / Component

Method

Exact Scope / Caveat

Image
of Xk vanishes (odd 1 ≤ k ≤ n)
P
[p̃j,n , xj ω] ∈ L3 ∩ ⟨ω⟩ (even n)

Analytical + Lean
Analytical + Python

Primitive zk , [wk , ω]

Analytical + Python + Lean

F(1n ) has length ≥ 3 (n ≥ 2)
vk,0 ̸= 0 (odd 1 ≤ k ≤ n − 1)
lift
z̄1,0
̸= 0 (n ≥ 2)

Analytical + Python
Analytical
Analytical + Python + Lean

Y (1) ̸= 0 (n = 3, k = 1)

Analytical + Python + Lean

Y (k) ̸= 0 (odd 1 ≤ k ≤ n − 2)

Analytical + Python + Lean

F(1k ) lattice logic (conditional)
Sp2n branching table
Dimension table (9 smaller rows)
Dimension table (5 larger: 1 deg 5, 4 deg 6)
Interval cross-check
Higher-s vanishing
Boundary Un−1 (even n ≥ 4)

Analytical + Lean
Analytical + Python
Exact Q (Fraction)
Exact mod p1 , p2
mpmath.iv (50 dps)
External assumption
Open

Subsidiary: assoc. Jacobi identity in Lean
Euler primitive sum checked for n = 2, 4, 6;
cyclic-vector ID relies on [2, Thm. 5.2]
Subsidiary: coeff. identity in Lean;
A′6 scaling check (2 primes); see caveat in Thm. 3.4
n = 3, k = 3 dims checked for d = 0, 1, 2
Retraction A′2n → An + [1, Prop. 5.11]
ℓz = −4; ∂ℓ = ∓6[xℓ±n , ω];
subsidiary: rev. and non-adj. in Lean
ℓy = −2; exact Q dim B3 (A6 ) = 16, B3 (A′6 ) = 15;
subsidiary: rev. and non-adj. in Lean
Θk proof all odd k; k = 1, 3, 5, 7 in Python;
subsidiary: C[1, 1, 1] / Θk algebra in Lean
Subsidiary: 4-regime finite lattice lemma in Lean
Exact Z character check for n ∈ {2, 3, 4, 5}
Sparse RREF over Q, DIFF = 0
Two primes 109 + 7, 109 + 9; rkFp ≤ rkQ
Ratios, bounds, and differences verified
Adopted from [2, Sec. 5] for Table 1
Stated as Un−1 or 0 in Table 1

P
P
Let yBJ := 12 ni=1 (xi dxi+n − xi+n dxi ) be the Liouville form with dyBJ = ω = ni=1 dxi ∧ dxi+n ,
and set y := 2yBJ so that dy = 2ω.
dj ∧ · · · ∧ dxm [2, Sec. 5], moving
Remark 2.1 (Sign audit for dqm ). With pj,m = (−1)j dx1 ∧ · · · ∧ dx
dxj past j − 1 one-forms gives
m
m
X
X
j
d
dqm =
(−1) dxj ∧ dx1 ∧ · · · ∧ dxj ∧ · · · ∧ dxm =
(−1)2j−1 am = −mam ,
j=1

j=1

+ := −q restores dq + = +ma and
rather than +mam as printed in [2, Prop., Sec. 5]. Setting qm
m
m
m
+
∂ℓ qm = −pℓ,m (1 ≤ ℓ ≤ m).

2.1

Hamiltonian Action, Tensor Field Modules, and Primitive Forms

d = span{D : deg u = d+2} (d ≥ −1),
The Lie algebra H2n = {D ∈ W2n : Dω = 0} is graded by H2n
u
L
L
≥0
−1
0
d and H >0 =
d
∼
with H2n = span{∂1 , . . . , ∂2n } and H2n = sp2n . Set H2n = d≥0 H2n
2n
d≥1 H2n . For
≥0
>0
an irreducible sp2n -module λ, pull λ back to H2n
with H2n
acting trivially, and define the restricted
coinduced module

H2n
Fλ := CoIndsp
(λ) = Homfin
U (H2n ), λ ∼
= C[x1 , . . . , x2n ] ⊗ λ,
2n
H ≥0
2n

−1
where Homfin denotes functionals supported on finitely many PBW degrees in U (H2n
). Similarly
W2n
k
Gµ := CoIndgl (µ). By Rudakov [4], Fλ is irreducible whenever λ ̸= (1 ).
2n
P
Let Λ = ιπ := ni=1 ι∂i+n ι∂i be contraction with the Poisson bivector, L := ω ∧ −, and Hα =
(n−k)α on Ωk (C2n ). For 0 ≤ k ≤ n, F(1k ) is realized inside Ωk (C2n ) as ker(Λ), the space of primitive
k-forms. By symplectic Hodge theory, the exterior derivative restricted to F(1k ) decomposes into

4


two H2n -equivariant components
d|F(1k ) = d+ + d− : F(1k ) −→ F(1k+1 ) ⊕ L F(1k−1 )


(where F(1n+1 ) = 0 and F(1−1 ) = 0; note that the full space Ωk+1 (C2n ) also contains higher Lefschetz
summands L2 (F(1k−3 ) ) ⊕ · · · , which vanish on d(F(1k ) )). For 1 ≤ k ≤ n − 1, define the H2n submodules
Xk = ker(d+ ) ∩ ker(d− ),

Yk = ker(d− ),

Zk = ker(d+ ),

Tk = Yk + Zk .

By [2, Thm. 2.5] (from [4]), the complete lattice of H2n -submodules of F(1k ) for 1 ≤ k ≤ n − 1 is
0 ⊊ Xk ⊊ Yk , Zk ⊊ Tk ⊊ F(1k ) with Yk ∩ Zk = Xk . Hence the composition factors of F(1k ) are Xk ,
Yk /Xk , Zk /Xk , and Uk := F(1k ) /Tk .

2.2

The Endpoint Module F(1n ) Has Length at Least 3

Bond and Jordan stated in [2, Thm. 2.6] that for k = n, F(1n ) has length 2 with unique proper
nonzero submodule Xn . That statement conflicts with the primitive-form model.
Proposition 2.2. For every n ≥ 2, let Xn = ker(d) ∩ F(1n ) and define the H2n -submodule K :=
ker(dd− ) ⊆ F(1n ) , where dα = L(d− α) for α ∈ F(1n ) with d− α ∈ F(1n−1 ) . Then
0 ⊊ Xn ⊊ K ⊊ F(1n ) .
In particular, F(1n ) has Jordan-Hölder length at least 3.
Proof. Because both d− and d commute with the H2n -action, K = ker(dd− ) is an H2n -submodule
containing Xn = ker(d− ). The constant form an = dx1 ∧ · · · ∧ dxn is nonzero and lies in Xn . Put
b := dx2 ∧ · · · ∧ dxn , and consider the primitive n-forms
β := x2n+1 an .

α := xn+1 an ,

(Both are primitive because no symplectic pair (dxi , dxi+n ) appears in an .) Direct differentiation
gives
dα = dxn+1 ∧ dx1 ∧ b = −dx1 ∧ dxn+1 ∧ b = −ω ∧ b,
so d− α = −b ̸= 0 (hence α ∈
/ Xn ) while dd− α = −db = 0 (hence α ∈ K). On the other hand,
dβ = −2xn+1 ω ∧ b,

d− β = −2xn+1 b,

dd− β = −2 dxn+1 ∧ b ̸= 0,

so β ∈ F(1n ) \ K. Thus every inclusion is strict.

2.3

Exact Symplectic Branching for All Odd 1 ≤ k ≤ 2n − 1

Ln
By [1, Thm. 1.8], B3 (A2n ) ∼
= i=1 G(2,12i−1 ) as a W2n -module. Extending [2, Sec. 5] (where the
restriction was stated for k ≤ n − 1 with a minor upper-limit typo (k + 1)/2 in place of (k − 1)/2)
to the full range 1 ≤ k ≤ 2n − 1:
Proposition 2.3. For every n ≥ 2 and every odd k ∈ {1, 3, . . . , 2n − 1}:
1. If 1 ≤ k ≤ n − 1, then
(k−1)/2
M


gl
k
Ressp2n
(2,
1
)
=
(2, 1k−2s ) ⊕ (1k−2s ) .
2n
s=0

5


2. If k = n (n odd), then
(n−1)/2
M


gl
n
n
Ressp2n
(2, 1n−2s ) ⊕ (1n−2s ) .
(2,
1
)
=
(1
)
⊕
2n
s=1

3. If n + 1 ≤ k ≤ 2n − 1, set m = 2n − 2 − k (odd, −1 ≤ m ≤ n − 3). Then
(

(11 )
if k = 2n − 1 (m = −1),
gl2n
k

Ressp2n (2, 1 ) =
gl2n
m+2
m
(1
) ⊕ Ressp2n (2, 1 ) if n + 1 ≤ k ≤ 2n − 3.
Every irreducible summand (2, 1r ) or (1r ) occurring for k ≥ n + 1 satisfies s = (k − r)/2 ≥ 1
and r + s ≤ n.
Proof. Part (1) is the stable-range restriction formula (Fulton-Harris p. 427, [2, Thm. 2.1]), since
(2, 1k ) has k + 1 ≤ n rows. Using the gl2n Pieri identity s(2,1k ) = ek+1 e1 − ek+2 and the symplectic
duality er = e2n−r on Sp2n :
 For (2) (k = n odd):


s(2,1n ) = en+1 e1 − en+2 = en−1 e1 − en−2 = (en−1 e1 − en ) + (en − en−2 ) = s(2,1n−2 ) + ch (1n ) ,
and applying (1) to s(2,1n−2 ) gives the stated decomposition.
 For (3), at k = 2n−1 we have s(2,12n−1 ) = e2n e1 −e2n+1 = e1 = ch((11 )). For n+1 ≤ k ≤ 2n−3
(m = 2n − 2 − k ≥ 1),

s(2,1k ) = em+1 e1 − em = (em+1 e1 − em+2 ) + (em+2 − em ) = s(2,1m ) + ch (1m+2 ) ,

with m + 2 = 2n − k ≤ n − 1. Every summand has r ≤ m + 2 = 2n − k, so 2(k − 2s) + 2s =
k + r ≤ 2n (i.e. r + s ≤ n) and s = (k − r)/2 ≥ 1.
Proposition 2.3 is independently verified over exact Z character polynomials for all
n ∈ {2, 3, 4, 5} and all odd 1 ≤ k ≤ 2n − 1 in scripts/verify zero float.py.

3

Exact Vanishing Identities

even,+
Recall the Feigin-Shoikhet surjection Ωeven (C2n ) ⊗ Ωex
(C2n ) ↠ B3 (A2n ), a ⊗ b 7→ [a, b] [3],
relying on [M3 , L2 ] ⊂ L4 and L2 ∩ M3 = L3 . For any even form u and any generator xm , [u, xm ]∗ =
2n
2 du ∧ dxm in A2n /M3 . For any exact odd form v ∈ Ωodd
ex (C ) (so v ∧ dxb is closed and exact),
define
n
X

ϕ0 (1 ⊗ v) :=
[xi , v ∧ dxi+n ] − [xi+n , v ∧ dxi ] ∈ B3 (A2n ).
i=1

(Note that changing an inner commutator lift by an element of L3 changes the outer bracket only
by an element of L4 , so ϕ0 (1 ⊗ v) is well defined in B3 (A2n ).)

6


3.1

Vanishing of the Image of Xk for All Odd 1 ≤ k ≤ n

Proposition 3.1. For every n ≥ 2 and every odd 1 ≤ k ≤ n, the distinguished cyclic vector
x̄k,0 = ϕ0 (1 ⊗ ak ) satisfies x̄k,0 ∈ Im(L3 (A2n ) ∩ ⟨ω⟩). Hence the image of Xk vanishes in B3 (A′2n ).
Proof. Since k is odd, qk+ = −qk has even exterior degree k−1 and satisfies dqk+ = kak (Remark 2.1).
Let qbk ∈ A2n be a lift of qk+ under the Feigin-Shoikhet
P isomorphism. Applying the associative Jacobi
identity [w, [a, b]] = [a, [w, b]] − [b, [w, a]] to ω = 21 ni=1 [xi , xi+n ] gives, in B3 (A2n ),
[b
qk , ω] =

n

1X
[xi , [b
qk , xi+n ]] − [xi+n , [b
qk , xi ]]
2
i=1

=

n
X


[xi , dqk+ ∧ dxi+n ] − [xi+n , dqk+ ∧ dxi ] = k ϕ0 (1 ⊗ ak ) = k x̄k,0 .

i=1

qk , ω] ∈ Im(L3 (A2n ) ∩ ⟨ω⟩). Because x̄k,0 generates the irreducible submodule Xk ,
Hence x̄k,0 = k1 [b
its image vanishes in B3 (A′2n ).

3.2

Boundary Fedosov Vanishing for Even n ≥ 2

1
n−2 (C2n ) be the canonical
Proposition 3.2. For every even n ≥ 2, let p̃j,n
Pn:= n−1 ιE (pj,n ) ∈ Ω
homogeneous Euler primitive of pj,n (where E = r=1 xr ∂r ), so that dp̃j,n = pj,n . For any FeiginShoikhet lifts pbj,n of p̃j,n and xd
j ω of xj ω, the sum

Sn :=

n
X
[b
pj,n , xd
j ω]
j=1

lies in L3 (A2n ) ∩ ⟨ω⟩ (provided xd
j ω is chosen inside ⟨ω⟩, e.g. xj ω).
Proof. Since n is even, both p̃j,n (exterior degree n − 2) and xj ω (exterior degree 2) are even forms.
Moving dxj past n − j one-forms gives pj,n ∧ dxj = (−1)j (−1)n−j an = an . Hence the Fedosov
commutator in A2n /M3 ∼
= Ωeven (C2n ) is
n
n
X
X
[p̃j,n , xj ω]∗ = 2
pj,n ∧ dxj ∧ ω = 2n an ∧ ω = 0,
j=1

j=1

because every term dxi ∧ dxi+n of ω shares the factor dxi with an = dx1 ∧ · · · ∧ dxn . By the FeiginShoikhet key lemma L2 (A2n ) ∩ M3 (A2n ) = L3 (A2n ) [3], Sn ∈ L3 (A2n ), and choosing xd
j ω = xj ω
places Sn manifestly in L3 (A2n ) ∩ ⟨ω⟩.
P
Remark 3.3. In [2, Thm. 5.2], Bond and Jordan identify nj=1 [p̃j,n , xj ω] with the distinguished
cyclic vector ȳn−1,0 (and we check the Euler-primitive Fedosov cancellation over exact integers for
n = 2, 4, 6 in scripts/verify zero float.py). We note explicitly that changing p̃j,n by a closed
form can alter the class of Sn in B3 (A2n ), because xj ω is not closed; specifying the canonical Euler
1
primitive p̃j,n = n−1
ιE (pj,n ) removes this ambiguity. In the conditional rows of Table 1, we adopt
the identification of Sn with ȳn−1,0 from [2, Thm. 5.2].

7


3.3

Primitive Generator zk and Exact Feigin-Shoikhet-Jacobi Identity (3 ≤ k ≤
n odd)

Theorem 3.4. For every n ≥ 3 and every odd 3 ≤ k ≤ n:
1. The form
+
zk := ω ∧ qk−1
+ (n − k + 2) y ∧ ak−1 ∈ Ωk (C2n )

is primitive (Λzk = 0) and satisfies dzk = (2n − k + 3) ω ∧ ak−1 ̸= 0 and Λ(dzk ) = (2n − k +
3)(n − k + 1) ak−1 ̸= 0.
+
2. Let ηk := qk−1
∧ yBJ ∈ Ωk−1 (C2n ). Then ηk is an even-degree form,
+
(k − 1) zk = (2n − k + 3)(ω ∧ qk−1
) + 2(n − k + 2) dηk ,

and for any Feigin-Shoikhet lift wk ∈ A2n of ηk , the exact form dηk satisfies

[wk , ω] = ϕ0 (1 ⊗ dηk ) ∈ Im L3 (A2n ) ∩ ⟨ω⟩ .
+
= −qk−1 has exterior degree k − 2 (odd) with
Proof. Since k ≥ 3 is odd, k − 1 ≥ 2 is even, qk−1
+
dqk−1 = (k − 1)ak−1 , and yBJ has exterior degree 1 (odd).
+
+
+
is primitive
(as qk−1
) = (n−k +2)qk−1
For (1), standard symplectic contractions give Λ(ω ∧qk−1
of exterior degree k − 2). For Λ(y ∧ ak−1 ), the terms −xi+n dxi ∧ ak−1 contain no dxi+n and are
killed by ι∂i+n , while on xj dxj+n ∧ ak−1 (1 ≤ j ≤ k − 1) moving ι∂j past dxj+n and dx1 , . . . , dxj−1
gives sign (−1)j . Thus
k−1
X
dj ∧ · · · ∧ dxk−1 = qk−1 = −q + .
Λ(y ∧ ak−1 ) =
(−1)j xj dx1 ∧ · · · ∧ dx
k−1
j=1
+
+
= 0. (Note that in [2, Sec. 5] the opposite sign
− (n − k + 2)qk−1
Hence Λzk = (n − k + 2)qk−1
occurred because of the dqm sign discrepancy in Remark 2.1.) Differentiating gives

dzk = (k − 1) ω ∧ ak−1 + 2(n − k + 2) ω ∧ ak−1 = (2n − k + 3) ω ∧ ak−1 ,
and since ak−1 is primitive of exterior degree k − 1, Λ(ω ∧ ak−1 ) = (n − k + 1)ak−1 .
+
∧ yBJ has even exterior degree (k − 2) + 1 = k − 1. By the Leibniz rule,
For (2), ηk = qk−1
+
+
+
+
2 dηk = d(qk−1
∧ y) = dqk−1
∧ y − qk−1
∧ dy = (k − 1) y ∧ ak−1 − 2 ω ∧ qk−1
,

since both ak−1 (degree k −1) and ω (degree 2) are even. Multiplying zk by (k −1) and substituting
+
(k − 1) y ∧ ak−1 = 2 dηk + 2 ω ∧ qk−1
yields

+
+
(k−1) zk = (k−1)+2(n−k+2) (ω∧qk−1
)+2(n−k+2) dηk = (2n−k+3)(ω∧qk−1
)+2(n−k+2) dηk .
Finally, since ηk is an even-degree form, it lifts to anPelement wk ∈ A2n under A2n /M3 ∼
= Ωeven (C2n ).
n
1
Applying the associative Jacobi identity to ω = 2 i=1 [xi , xi+n ] gives, in B3 (A2n ),
[wk , ω] =

n

1X
[xi , [wk , xi+n ]] − [xi+n , [wk , xi ]]
2
i=1

=

n
X


[xi , dηk ∧ dxi+n ] − [xi+n , dηk ∧ dxi ] = ϕ0 (1 ⊗ dηk ).

i=1

Here dηk is exact, so ϕ0 (1 ⊗ dηk ) is strictly within the domain of ϕ0 , and [wk , ω] lies manifestly in
L3 (A2n ) ∩ ⟨ω⟩.
8


+
Remark 3.5 (Domain note and exact (n, k) = (3, 3) scaling check). Unlike dηk , the form ω ∧ qk−1
is not closed, so ϕ0 (1 ⊗ −) cannot be applied directly to it; in [2, Thm. 5.2], the corresponding
contribution arises from ȳk,1 (which is defined using ϕ1 , ψ1 on closed forms carrying an explicit factor
of ω). Eliminating Zk /Xk inside F(1k ) for Table 1 therefore depends on the higher-s vanishing of ȳk,1 .
As a concrete scaling
P check of Theorem 3.4(2) at (n, k) = (3, 3) in scripts/verify zero float.py,
set ω2 := 2ω = 3i=1 [xi , xi+3 ], let w3 lift 4η3 = 2q2+ ∧ y, and let Φa2 ∧dx6 denote the ϕ0 -expression
built with lift4 (a, b, c, d) = [xa , xb ][xc , xd ] (which carries the factor 22 = 4 relative to dxa ∧ dxb ∧
dxc ∧ dxd ). Then [w3 , ω2 ] = 8[b
η3 , ω] and Φa2 ∧dx6 = 4 ϕ0 (1 ⊗ a2 ∧ dx6 ), while ∂3 dη3 = a2 ∧ dx6 .
Modulo the two primes 109 + 7 and 109 + 9 (with Φa2 ∧dx6 ∈
/ L4 and Φa2 ∧dx6 ∈ L4 + ⟨ω⟩), the
script verifies 2 ∂3 ([w3 , ω2 ]) ≡ 4 Φa2 ∧dx6 (mod L4 ); dividing by 16 matches the exact Jacobi identity
∂3 ([b
η3 , ω]) ≡ ϕ0 (1 ⊗ a2 ∧ dx6 ) (mod L4 ).

4

Nonvanishing of F(2,1k ) and Z1 /X1

Proposition 4.1. For every n ≥ 2 and every odd 1 ≤ k ≤ n − 1, the distinguished hook cyclic
vector vk,0 is nonzero in B3 (A′2n ), so F(2,1k ) occurs in B3 (A′2n ).
Proof. The algebra homomorphism r : A2n → An = C⟨x1 , . . . , xn ⟩ sending xi 7→ xi and xi+n 7→ 0
(1 ≤ i ≤ n) satisfies r(ω) = 0, hence descends to A′2n → An and induces B3 (A′2n ) → B3 (An ). Since
k + 1 ≤ n, the vector vk,0 = [x1 , dx1 ∧ · · · ∧ dxk+1 ] involves only x1 , . . . , xk+1 , so its image is the
corresponding vector in B3 (An ), which is nonzero by [1, Prop. 5.11] (cf. [2, Lem. 5.1]).
Lemma 4.2 (Degree-4 word-reversal criterion). Let A be a free associative algebra on an alphabet
S, and let w = s1 s2 s3 s4 be a word of length 4 with reversal rev(w) = s4 s3 s2 s1 . The linear functional
ℓw (u) := coeff w (u) + coeff rev(w) (u) vanishes identically on the degree-4 homogeneous component of
L4 (A). Moreover, if S = {x1 , . . . , x2n } and neither w nor rev(w) contains an adjacent symplectic
pair xi xi+n or xi+n xi , then ℓw also vanishes on the degree-4 component of ⟨ω⟩.
Proof. The degree-4 component of L4 (A) is spanned by 4-fold commutators [a, [b, [c, d]]] and
[[a, b], [c, d]] of length-1 letters. Under the anti-automorphism rev, any commutator satisfies
rev([u, v]) = −[rev(u), rev(v)], so every 4-fold commutator c of letters satisfies rev(c) = −c. Hence
ℓw (c) = ℓw (rev(c)) = −ℓw (c), so ℓw (c) = 0. Every monomial in the degree-4 component of ⟨ω⟩ is
a product uxi xi+n v or uxi+n xi v with deg u + deg v = 2, which contains an adjacent symplectic
pair.
Theorem 4.3. For every n ≥ 2, define the associative element
lift
z̄1,0
:=

n
X

(+)
(−) 
[xi , di ] − [xi+n , di ] ,

i=1
(+)

di

:=

n
X


[xi+n xj , xj+n ] − [xj+n xi+n , xj ] ,

j=1

(−)

di

:=

n
X


[xi xj , xj+n ] − [xj+n xi , xj ] .

j=1

lift satisfies ∂ z̄ lift = −6[x
lift
Then z̄1,0
ℓ 1,0
ℓ+n , ω] (1 ≤ ℓ ≤ n) and ∂ℓ z̄1,0 = +6[xℓ−n , ω] (n + 1 ≤ ℓ ≤ 2n), and
′
is nonzero in B3 (A2n ).
(+)

(−)

lift is a nonzero
Proof. Since [ab, c]∗ = 2 d(ab) ∧ dc, di lifts 2 d(xi+n y) and di lifts 2 d(xi y), so z̄1,0
scalar multiple of z̄1,0 in B3 (A2n ). Differentiating directly (for any n ≥ 2, using [u, 1] = 0):

9


(+)

(−)

 For
= [xi+n , xℓ+n ] and ∂ℓ di
Pn 1 ≤ ℓ ≤ n: we have ∂ℓ di
j=1 ([xj , xj+n ] − [xj+n , xj ]) = 4ω). By the Jacobi identity,
lift
∂ℓ z̄1,0
=

n
X

= [xi , xℓ+n ] + 4δiℓ ω (since


[xi , [xi+n , xℓ+n ]]−[xi+n , [xi , xℓ+n ]] −4[xℓ+n , ω] = −2[xℓ+n , ω]−4[xℓ+n , ω] = −6[xℓ+n , ω].

i=1
(+)

 For n + 1 ≤ ℓ ≤ 2n, writing r = ℓ − n ∈ {1, . . . , n}: we have ∂r+n di
(−)
and ∂r+n di = −[xi , xr ]. By the Jacobi identity,
lift
∂r+n z̄1,0
=−

n
X

= −[xi+n , xr ] + 4δir ω


[xi , [xi+n , xr ]] − [xi+n , [xi , xr ]] + 4[xr , ω] = 2[xr , ω] + 4[xr , ω] = +6[xr , ω].

i=1

This confirms the exact normalization for all n ≥ 2 (and is also checked explicitly in A4 by
scripts/verify zero float.py).
For nonvanishing, define the retraction r2 : A2n → A4 by r2 (x1 ) = x1 , r2 (x2 ) = x2 , r2 (xn+1 ) =
lift (n)) = z̄ lift (2).
x3 , r2 (xn+2 ) = x4 , and all other generators to 0. Then r2 (ω2n ) = ω4 and r2 (z̄1,0
1,0
Consider the word
wz := x1 xn+2 xn+1 x2 ,
rev(wz ) = x2 xn+1 xn+2 x1 .
For every n ≥ 2, the adjacent index differences in wz are n + 1, 1, n − 1, none of which equals
n; hence neither wz nor rev(wz ) contains an adjacent symplectic pair. By Lemma 4.2, ℓz := ℓwz
vanishes on (L4 (A4 ) + ⟨ω4 ⟩)4 .
lift (2) (with x = x
In z̄1,0
3
n+1 , x4 = xn+2 ), the only summands contributing to wz = x1 x4 x3 x2 or
rev(wz ) = x2 x3 x4 x1 are:
(+)

 (i, j) = (1, 2) in [x1 , d1 ]: [x1 , [x3 x2 , x4 ]] − [x1 , [x4 x3 , x2 ]] contributes (−1) + (−1) = −2 to
wz and 0 to rev(wz );
(+)

 (i, j) = (2, 1) in [x2 , d2 ]: [x2 , [x4 x1 , x3 ]] − [x2 , [x3 x4 , x1 ]] contributes 0 to wz and (−1) +
(−1) = −2 to rev(wz ).
lift ) = −4 ̸= 0. Thus z̄ lift ̸= 0 in B (A′ ) for
All other terms contribute 0 to both words, giving ℓz (z̄1,0
3
1,0
2n
all n ≥ 2.

5

Nonvanishing of Yk /Xk for All n ≥ 3 and Odd 1 ≤ k ≤ n − 2

In [2, Sec. 5], Bond and Jordan wrote: “Clearly ȳk,s , and thus x̄k,s , is divisible by ω for all s ≥ 0.”
We prove that this claim is false for every n ≥ 3 and every odd 1 ≤ k ≤ n − 2.

5.1

Explicit Representatives, Cyclic-Vector Identification, and 2n = 6 Counterexample

Fix n ≥ 3 and odd 1 ≤ k ≤ n − 2, and set s := 2(k+1)/2 . For each j ∈ {1, . . . , k + 1}, let
(o1 < · · · < ok ) be the ordered complement {1, . . . , k + 1} \ {j}. Define
E(i1 , . . . , i2r ) := [xi1 , xi2 ] · · · [xi2r−1 , xi2r ]


pbj,k+1,b := xo1 E(o2 , . . . , ok ), xb ,
b k+1 xb ) :=
d(q

(E(∅) := 1),

k+1
X


(−1)j xj xb E(o1 , . . . , ok−1 ), xok ,
j=1

10


and define the associative elements
P1 :=

k+1
n 

X
X
(−1)j
[xi xj , pbj,k+1,i+n ] − [xi+n xj , pbj,k+1,i ] ,
j=1

P2 :=

n 
X

i=1


b k+1 xi )] − [xi , d(q
b k+1 xi+n )] ,
[xi+n , d(q

i=1

Y

(k)

:= (k + 1)P1 + P2 .

Under the Feigin-Shoikhet product, [xa , xb ]∗ = 2 dxa ∧ dxb , so pbj,k+1,b maps to s (−1)j pj,k+1 ∧ dxb
b k+1 xb ) maps to s d(qk+1 xb ). In view of Remark 2.1
(the outer (−1)j in P1 cancels this sign) and d(q
(dqk+1 = −(k + 1)ak+1 ), for any constant k-form v write Jk (v) := ϕ0 (1 ⊗ v).
Proposition 5.1 (Cyclic-vector identification). For every n ≥ 3 and every odd 1 ≤ k ≤ n − 2, the
vector Y (k) is an sp2n -highest-weight vector of weight ρk+1 = (1k+1 ) and total associative degree
k + 3 whose translation derivatives in B3 (A2n ) satisfy
∂ℓ Y (k) = s(k + 2) Jk (pℓ,k+1 ) (1 ≤ ℓ ≤ k + 1),

∂ℓ Y (k) = 0 (k + 2 ≤ ℓ ≤ 2n).

Consequently, Y (k) is a nonzero scalar multiple of the distinguished generator ȳk,0 of Yk ⊂ F(1k ) ⊂
2n
ResW
H2n G(2,1k ) .
P
Proof. Because P1 and P2 represent s ϕ0 ( k+1
j=1 xj ⊗ pj,k+1 ) and +s ψ0 (qk+1 ) respectively, differentiating via the formulas for ∂ℓ ϕ0 and ∂ℓ ψ0 in [2, Sec. 5] yields, for 1 ≤ ℓ ≤ k + 1:
∂ℓ Y

(k)

k+1


X
= s(k + 1) Jk (pℓ,k+1 ) +
[xj , pj,k+1 ∧ dxℓ+n ] + s ψ0 (pℓ,k+1 ) + [xℓ+n , −(k + 1)ak+1 ]


j=1

= s(k + 1) Jk (pℓ,k+1 ) + s Jk (pℓ,k+1 ) + s(k + 1) αk,0,ℓ+n
= s(k + 2) Jk (pℓ,k+1 ),
where we used ψ0 (pℓ,k+1 ) = Jk (pℓ,k+1 ) ([2, Lem. 5.5]) and the hook alternating relation αk,0,m =
Pk+1
j=1 [xj , pj,k+1 ∧ dxm ] − [xm , ak+1 ] ≡ 0 (mod L4 ) ([2, Lem. 5.3], which follows because the expression is alternating in k + 2 generators of a free algebra, cf. [1, Lem. 5.1]). For k + 2 ≤ ℓ ≤ 2n,
∂ℓ qk+1 = 0 and only ±s(k + 1)αk,0,ℓ±n ≡ 0 remains.
This agrees with the exact checks in scripts/verify zero float.py (at (n, k) = (3, 1),
∂1 Y (1) = −6[x2 , ω] = 6J1 (−dx2 ), ∂2 Y (1) = 6[x1 , ω] = 6J1 (dx1 ), and ∂ℓ Y (1) = 0 for 3 ≤ ℓ ≤ 6) and
the independent exploratory mod-p check at (n, k) = (4, 3) (∂1 Y (3) ≡ 20 J3 (p1,4 ) (mod
Ln L4 ), not
part of the manifest script). Since the Arbesfeld-Jordan decomposition B3 (A2n ) ∼
= i=1 G(2,12i−1 )
has no translation-singular vectors of even total associative degree k + 3, the derivative identity
uniquely identifies Y (k) up to scalar with ȳk,0 inside F(1k ) (cf. [2, Thm. 5.2]).
Corollary 5.2 (Concrete disproof at 2n = 6). For n = 3 and k = 1, let wy := x1 xn+3 x2 x3 =
x1 x6 x2 x3 and rev(wy ) = x3 x2 x6 x1 . Neither contains an adjacent symplectic pair (the adjacent
differences in wy are n + 2, n + 1, 1, none equal to n). By Lemma 4.2, ℓy := ℓwy vanishes on
(L4 (A6 ) + ⟨ω6 ⟩)4 , and exact expansion in scripts/verify zero float.py gives
ℓy (Y (1) ) = −2 ̸= 0.

11


Furthermore, in weight (1, 1, 0) and total associative degree 4 (48 words), exact sparse Gaussian
elimination over Q yields dim B3 (A6 ) = 16 and dim B3 (A′6 ) = 15, so ker = 1 = dim X1 [1] and the
irreducible factor Y1 /X1 ∼
= X2 survives with exact dimension 1 (note that G(2,13 ) and G(2,15 ) start
in total associative degrees 5 and 7, respectively, so this degree-4 conclusion requires no higher-s
assumption). Since Conjecture 1.9 at n = 3 lists only F(2,1) , U1 , and Z1 /X1 ∼
= X0 , this unconditionally refutes the remark after Conjecture 1.9 for 2n = 6.

5.2

Universal Homomorphism Proof for All n ≥ 3 and Odd 1 ≤ k ≤ n − 2

Let C := C⟨e, f, g⟩/⟨[f, g]⟩, and let E := Λ(z0 , z1 , . . . , zk+1 ) be the exterior algebra on k + 2 odd
generators. Form the graded tensor product algebra Bk := C ⊗ E (with C in even parity and each
zr in odd parity).
For any n ≥ 3 and any odd 1 ≤ k ≤ n − 2, since k + 2 ≤ n, define an algebra homomorphism
Θk : A2n → Bk by
Θk (x1 ) = ez0 ,

Θk (xj ) = zj−1 (2 ≤ j ≤ k + 1),

Θk (xk+2 ) = f zk+1 ,

Θk (xn+k+2 ) = g,

and Θk (xm ) = 0 for all other m. Since k + 2 ≤ n, the only symplectic pair mapped to two nonzero
elements is (xk+2 , xn+k+2 ), and
1
1
Θk (ω) = [f zk+1 , g] = [f, g] zk+1 = 0.
2
2
Hence Θk descends to A′2n → Bk and induces a linear map B3 (A′2n ) → B3 (Bk ).
Let C[1, 1, 1] be the multidegree-(1, 1, 1) component of C. Because f g = gf , C[1, 1, 1] is 4dimensional with ordered basis (ef g, f eg, f ge, gef ). Let Z := z0 z1 · · · zk+1 ∈ Ek+2 (odd exterior
degree k + 2 ≥ 3).
Lemma 5.3. We have
M


L4 (Bk ) ∩ C[1, 1, 1] ⊗ E odd = span [[e, f ], g] ⊗
Er ,
r≥3
r odd

where [[e, f ], g] = ef g − f eg + f ge − gef = (1, −1, 1, −1). Consequently, the linear functional
ℓ : C[1, 1, 1] ⊗ Ek+2 → C defined by ℓ((a, b, c, d) Z) = a + b vanishes identically on L4 (Bk ) ∩
(C[1, 1, 1] ⊗ Ek+2 ).
Proof. Because Bk is graded by C-multidegree and E-degree, L4 (Bk )∩(C[1, 1, 1]⊗E odd ) is spanned
by 4-fold commutators of homogeneous elements at = ut ⊗ αt whose C-multidegrees sum to (1, 1, 1)
and whose E-parities sum to 1 (mod 2), using [u ⊗ α, v ⊗ β] = (uv − (−1)|α||β| vu) ⊗ αβ.
Since total C-degree is 3 distributed among 4 inputs, at least one input has scalar C-coefficient.
A nonzero commutator involving a scalar C-coefficient requires two odd exterior factors (giving
2αβ).
 If there is only 1 odd input (in particular in E1 ), an even scalar input is central, while the
unique odd scalar input commutes with every remaining even input and every even subbracket.
Thus the E1 component is 0.
 If there are 3 odd inputs, a nonzero bracket tree has exactly one odd-odd interaction, which
must consume the scalar input and yield an even factor 2αβ; the remaining two brackets
form an ordinary three-letter Lie commutator in C of multidegree (1, 1, 1). Since [f, g] = 0,
the Jacobi identity implies that every such commutator is a scalar multiple of [[e, f ], g] (note
[f, [e, g]] = −[[e, f ], g]).

12


Conversely, for any odd r ≥ 3 and any monomial αβγ ∈ Er factored into three odd-degree
monomials α, β, γ, we have [[eα, f ], [gβ, γ]] = 2[[e, f ], g]αβγ. Finally, ℓ((c, −c, c, −c) Z) =
c − c = 0. (All 43 · 23 = 512 parity-and-partition bracketings are also verified exhaustively in
scripts/verify zero float.py, producing only ±2(1, −1, 1, −1).)
Theorem 5.4. For every n ≥ 3 and every odd 1 ≤ k ≤ n − 2, let s := 2(k+1)/2 . In the ordered
basis (ef g, f eg, f ge, gef ) of C[1, 1, 1],

Θk (P1 ) = s 0, −k, k − 1, 1 Z,

Θk (P2 ) = s −1, 1, k, −k Z,


Θk (Y (k) ) = s −[[e, f ], g] + k(k + 1) f [g, e] Z = s −1, 1 − k(k + 1), k(k + 1) − 1, 1 Z.
Consequently, ℓ(Θk (Y (k) )) = −k(k + 1) 2(k+1)/2 ̸= 0, so Y (k) is nonzero in B3 (A′2n ).
Proof. Write u0 = ez0 , uj = zj (1 ≤ j ≤ k), uk+1 = f zk+1 , and uk+2 = g (so uj = Θk (xj+1 )
for 0 ≤ j ≤ k + 1, and uk+2 = Θk (xn+k+2 )). Only i = k + 2 contributes to P1 and P2 . Set
s′ := 2(k−1)/2 = s/2. For any distinct a, b ∈ {0, . . . , k}, at most one of ua , ub contains e, so [ua , ub ] =
2ua ub . For each j ∈ {0, . . . , k}, write the ordered complement (0, . . . , b
j, . . . , k) as (o1 , . . . , ok ) and
put zOj := zo1 · · · zok (odd exterior degree k). Then
(
s′ zO0
if j = 0,
′
Qj := uo1 E(o2 , . . . , ok ) = s uo1 · · · uok =
′
s ezOj if 1 ≤ j ≤ k.
We evaluate the j-th summand of Θk (P1 ) with sign (−1)j+1 :
 For j = 0: [Q0 , g] = 0, while [Q0 , f zk+1 ] = 2s′ f zO0 zk+1 = sf zO0 zk+1 (since k is odd). Because
z0 commutes with the even-degree product zO0 zk+1 , the second term gives

−(−1)1 [gez0 , sf zO0 zk+1 ] = s(gef − f ge)Z = s g[e, f ] Z = s(0, 0, −1, 1)Z.
 For each 1 ≤ j ≤ k: [Qj , g] = s′ [e, g]zOj and [Qj , f zk+1 ] = s′ (ef + f e)zOj zk+1 . Using
zk+1 zj zOj = zj zOj zk+1 = (−1)j Z, the j-th summand is


(−1)j+1 (−1)j s′ [f, [e, g]] − [g, ef + f e] Z = −s′ (−1, 1, −1, 1) − (−1, −1, 1, 1) Z
= −s′ (0, 2, −2, 0)Z = s(0, −1, 1, 0)Z = s f [g, e] Z.
Summing over j = 0 and the k identical terms j = 1, . . . , k gives Θk (P1 ) = s(0, −k, k − 1, 1)Z.
Next we evaluate the j-th summand of Θk (P2 ) with sign (−1)j+1 :
 For j = 0: u0 uk+1 uo1 · · · uok−1 has even exterior degree k + 1 and commutes with uok =
zk , giving 0. Meanwhile, u0 uk+2 uo1 · · · uok−1 = egz0 · · · zk−1 has odd exterior degree k, so
commuting with zk yields 2egz0 · · · zk . Thus the j = 0 summand is

(−1)1 −[f zk+1 , segz0 · · · zk ] = s(f eg − ef g)Z = s(−1, 1, 0, 0)Z,

since zk+1 passes k + 1 even generators and egf = ef g.
 For k ≥ 3 and 1 ≤ j ≤ k: o1 = 0 carries e and ok ̸= 0 carries no e. Hence the b = k + 1 term
vanishes (even exterior degree k + 1 commuting with zok ), while the b = k + 2 term gives
s(−1)j gez0 · · · zk . With sign (−1)j+1 (−1) = (−1)j , the j-th summand is

[f zk+1 , sgez0 · · · zk ] = s(f ge − gef )Z = s(0, 0, 1, −1)Z.
13


 For the single case k = 1, j = 1 (where o1 = 0, uo1 = ez0 , and s = 2):

[g, [z1 f z2 , ez0 ]]−[f z2 , [z1 g, ez0 ]] = (1, −1, 1, −1)−(1, −1, −1, 1) Z = 2(0, 0, 1, −1)Z = s(0, 0, 1, −1)Z.

Summing over j = 0 and the k identical terms j = 1, . . . , k gives Θk (P2 ) = s(−1, 1, k, −k)Z.
Combining (k + 1)Θk (P1 ) + Θk (P2 ) gives


Θk (Y (k) ) = s −1, 1 − k(k + 1), k(k + 1) − 1, 1 Z = s −[[e, f ], g] + k(k + 1) f [g, e] Z.
By Lemma 5.3, ℓ(Θk (Y (k) )) = −k(k + 1) 2(k+1)/2 ̸= 0 for every k ≥ 1. Hence Y (k) ∈
/ L4 (A2n ) +
⟨ω⟩.
Table 3 records exact evaluations verified independently in scripts/verify zero float.py
and scripts/hp check.py for k = 1, 3, 5, 7.
Table 3: Exact evaluations of Θk (Y (k) ) = s (a, b, c, d) Z and ℓ(Θk (Y (k) )) = −k(k + 1)s in C[1, 1, 1]⊗
Ek+2 , where s = 2(k+1)/2 .

6

k

s

Θk (P1 )/s

Θk (P2 )/s

Θk (Y (k) )/s

ℓ(Θk (Y (k) ))

1
3
5
7

2
4
8
16

(0, −1, 0, 1)
(0, −3, 2, 1)
(0, −5, 4, 1)
(0, −7, 6, 1)

(−1, 1, 1, −1)
(−1, 1, 3, −3)
(−1, 1, 5, −5)
(−1, 1, 7, −7)

(−1, −1, 1, 1)
(−1, −11, 11, 1)
(−1, −29, 29, 1)
(−1, −55, 55, 1)

−4
−48
−240
−896

Exact Dimension Table and Conditional Classification

Table 4 compares computed dimensions of B3 (A2n ) and B3 (A′2n ) across 14 sp2n -weight sectors
against the exact character-table prediction for B3 (A2n ) from [1, Thm. 1.8]. Nine rows marked Q
are computed by exact sparse Gaussian elimination over Q (fractions.Fraction). Five larger
rows marked P2 (one of degree 5 and four of degree 6) are computed using exact integer arithmetic
modulo the two primes 109 + 7 and 109 + 9. Because rankFp (M ) ≤ rankQ (M ) for any integer matrix
M , two-prime modular agreement is corroborating evidence consistent with the exact character
dimension of B3 (A2n ), not by itself a standalone certificate of the Q-rank.
Remark 6.1 (Conditional lattice deduction for Table 1). Assuming the vanishing of all s ≥ 1 source
summands (including F(1n ) for odd n ≥ 3) and the identifications of ȳn−1,0 (even n) and z̄k,0 (odd
3 ≤ k ≤ n − 1) from [2, Sec. 5], the submodule lattice of F(1k ) ([2, Thm. 2.5]) together with
Propositions 3.1, 3.2, 4.1 and Theorems 3.4, 4.3, 5.4 forces the kernel of πk : F(1k ) → B3 (A′2n ) to
be: Y1 at (n, k) = (2, 1); X1 at k = 1, n ≥ 3; Zk at odd 3 ≤ k ≤ n − 2 (n ≥ 5); and either Tn−1 or
F(1n−1 ) at even n ≥ 4, k = n − 1. Since the resulting surviving factors have pairwise disjoint lowest
sp2n -types ((2, 1k ) for odd k, (1k ) for odd k from Uk , (1k+1 ) for even k + 1 from Yk /Xk ∼
= Xk+1 ,
∼
and (0) from Z1 /X1 = X0 ), each surviving factor has multiplicity 1, yielding Table 1.

7

Conclusion

We have disproved Bond and Jordan’s assertion that the distinguished Yk -vectors are divisible by
ω for every n ≥ 3 and every odd 1 ≤ k ≤ n − 2, refuted the remark claiming Conjecture 1.9
14


Table 4: Dimension checks for B3 (A2n ) and B3 (A′2n ) (all 14 rows match the exact character dimension of B3 (A2n ) with DIFF = 0; Q: exact Q, P2: exact mod 109 + 7 and 109 + 9).
n

deg

sp2n -weight

words

B3 (A2n )

B3 (A′2n )

ker

Arith. / Interpretation

2
2
2
2
2
2
3
3
4
4
4
4
4
5

4
4
4
5
5
5
4
5
4
5
6
6
6
6

(2, 0)
(1, 1)
(0, 0)
(3, 0)
(2, 1)
(1, 0)
(1, 1, 0)
(1, 1, 1)
(1, 1, 0, 0)
(2, 1, 0, 0)
(3, 1, 0, 0)
(2, 1, 1, 0)
(1, 1, 1, 1)
(1, 1, 1, 1, 0)

16
24
36
25
50
100
48
180
72
170
330
840
1,440
2,160

5
8
12
5
10
20
16
36
24
34
34
76
128
192

4
6
9
4
8
15
15
32
23
32
32
70
115
180

1
2
3
1
2
5
1
4
1
2
2
6
13
12

Q: X1 killed
Q: X1 + Y1 /X1 killed
Q: Z1 /X1 survives
Q: X1 [2] killed
Q: X1 [2] + Y1 /X1 [2] killed
Q: s = 1 + Y1 [2] killed
Q: Y1 /X1 survives
Q: X3 killed, Y1 /X1 [2] survives
Q: Y1 /X1 survives
P2: Y1 /X1 [2] survives
P2: Y1 /X1 [3] survives
P2: Y1 /X1 [3] = 2 survives
P2: Y3 /X3 = 0
P2: Y3 /X3 = 1 survives

was a theorem for 2n = 6 (via both ℓy (Y (1) ) = −2 and exact Q dimensions dim B3 (A6 ) = 16,
dim B3 (A′6 ) = 15), corrected the primitive sign of zk and the length-2 assertion for F(1n ) , and
established the exact comparison with Conjecture 1.9 up to H2n -module isomorphism (Table 1). A
fully self-contained proof eliminating all higher-s source summands (including F(1n ) for odd n ≥ 3)
and resolving the boundary factor Un−1 for even n ≥ 4 remain natural targets for follow-up work.

A

Verification and Reproducibility Guide (Read-Only Referee)

All scripts and manifests are hosted in the public MIT-licensed repository bond-jordan-symplectic-b3
with LF-normalized SHA256SUMS.
1. Zero-float suite: scripts/verify zero float.py (AST-audited for zero float/complex literals, names, or division operators) writes results/verification manifest.json, checking
symplectic branching (n = 2, 3, 4, 5), all 512 parity/partition bracketings for L4 (C ⊗ E) ∩
(C[1, 1, 1] ⊗ E odd ), exact Θk evaluations (k = 1, 3, 5, 7), exact functionals ℓy (Y (1) ) = −2 and
lift ) = −4 (with vanishing on all L and ⟨ω⟩ generators), exact derivatives ∂ Y (1) and
ℓz (z̄1,0
4
ℓ
lift
∂ℓ z̄1,0 , exact primitive zk identities for (n, k) ∈ {(3, 3), (4, 3), (5, 3), (5, 5), (6, 3), (6, 5), (8, 7)},
canonical Euler-primitive Fedosov sums (n = 2, 4, 6), the (n, k) = (3, 3) two-prime scaling
check, and the first 11 rows of Table 4 (9 exact Q, 2 two-prime mod p1 , p2 ).
2. Large degree-6 sectors: scripts/verify large sectors.py computes the last 3
rows of Table 4 using exact int64 arithmetic modulo 109 + 7 and 109 + 9, writing
results/large sectors manifest.json.
3. Interval cross-check and tests: scripts/hp check.py cross-checks key ratios, bounds,
and identities in 50-digit mpmath.iv arithmetic; pytest -W error checks AST hygiene, manifest completeness, and Lean source hygiene; scripts/check tex parity.py parses Tables 3
and 4 directly against the manifests.
15


4. Pure-Init Lean 4.36.0 (subsidiary identities only): In lean/, lake build
(warningAsError=true, no Mathlib) and lake env leanchecker --fresh BondJordanB3
verify 21 subsidiary theorems with axioms contained in {propext, Quot.sound}:
 Associative Jacobi: jacobi assoc, symp jacobi sum;
 Degree-4 word reversal: palEll rev anti, palEll l4Right, palEll l4Pair;
 Symplectic non-adjacency:
wz rev no adj symp;

wy no adj symp, wy rev no adj symp, wz no adj symp,

 C[1, 1, 1] / Θk algebra: ellC vanishes on l4Gen, ellC vanishes on span, theta p1 comm identity,
theta yk decomp, ellC theta yk, ellC theta yk ne zero;
 Coefficient identities: zk coeff cancellation, zk prim coeff identity;
 Finite lattice elimination: lattice k1 n2, lattice k1 n ge 3, lattice odd 3 to n minus 2,
lattice even n ge 4.

References
[1] N. Arbesfeld and D. Jordan, New results on the lower central series quotients of a free associative algebra, J. Algebra 323 (2010), no. 6, 1813-1825, arXiv:0902.4899.
[2] B. Bond and D. Jordan, The lower central series of the symplectic quotient of a free associative
algebra, J. Pure Appl. Algebra 217 (2013), no. 4, 689-699, arXiv:1111.2316.
[3] B. Feigin and B. Shoikhet, On [A, A]/[A, [A, A]] and on a Wn -action on the consecutive commutators of free associative algebras, Math. Res. Lett. 14 (2007), no. 5, 781-795.
[4] A. N. Rudakov, Irreducible representations of infinite-dimensional Lie algebras of types S and
H, Math. USSR Izv. 9 (1975), no. 3, 465-480.

16
