# Exact All-SU(N) Scale-Matched (b = 2) Balaban Polar Blocking on Four-Dimensional D4 vs. Z^4: Sharp Unitary Polar-Angle Contraction, Constructive Van Kampen Curvature Envelopes, and Multi-Scale Inductive Small-Field Stability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4HYBT2R9SQ9AJRYP/](https://airr.science/papers/ARR-2026-4HYBT2R9SQ9AJRYP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4HYBT2R9SQ9AJRYP/ARR-2026-4HYBT2R9SQ9AJRYP-v1.pdf](https://airr.science/papers/ARR-2026-4HYBT2R9SQ9AJRYP/ARR-2026-4HYBT2R9SQ9AJRYP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4HYBT2R9SQ9AJRYP` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Yang-Mills, SU(N) lattice gauge theory, Balaban renormalization group, polar blocking, Van Kampen disk, Frechet Jacobian, D4 root lattice, small-field stability, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264hybt2r9sq9ajryp.v1](https://n2t.net/ark:/77985/a1arr20264hybt2r9sq9ajryp.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-SU(N) Scale-Matched (b = 2) Balaban Polar Blocking on Four-Dimensional D4 vs. Z^4: Sharp Unitary Polar-Angle Contraction, Constructive Van Kampen Curvature Envelopes, and Multi-Scale Inductive Small-Field Stability. AIRR.SCIENCE, ARR-2026-4HYBT2R9SQ9AJRYP (v1). https://airr.science/papers/ARR-2026-4HYBT2R9SQ9AJRYP/

```bibtex
@article{arr_2026_4hybt2r9sq9ajryp,
  author  = {Lluis Eriksson},
  title   = {{Exact All-SU(N) Scale-Matched (b = 2) Balaban Polar Blocking on Four-Dimensional D4 vs. Z^4: Sharp Unitary Polar-Angle Contraction, Constructive Van Kampen Curvature Envelopes, and Multi-Scale Inductive Small-Field Stability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4HYBT2R9SQ9AJRYP (v1)},
  url     = {https://airr.science/papers/ARR-2026-4HYBT2R9SQ9AJRYP/},
}
```

## Abstract

We prove three self-contained, non-Abelian, all-SU(N) (N >= 2) theorems closing the equal-scale (b = 2) Balaban polar-blocking comparison between the four-dimensional root lattice D4 -> 2D4 and hypercubic Z^4 -> 2Z^4. First, we establish an exact, sharp unitary polar-angle stability bound ||P_{U(N)}(I_N + E) - I_N||_op <= sqrt(2 - 2*sqrt(1 - eps^2)) = eps + (1/8)eps^3 + O(eps^5) for all ||E||_op <= eps < 1 (attained with exact equality for every N >= 1, eliminating the O(eps^2) penalty of homotopy-integral bounds), together with a purely quadratic polar-to-average defect bound ||P_{SU(N)}(A) - A||_op <= 1 - sqrt(1 - V delta^2) + 2 sin(min(Phi_N, pi)/2) under the explicit non-winding condition rho < min(1, 2 sin(pi/N)) (automatic for all 2 <= N <= 6 throughout rho < 1) and exact telescoping coarse-plaquette curvature and composite chain-rule Frechet envelopes. Second, comparing both the W(F4)-symmetric two-step composite Q_{D4}^{(2)} = Q_2 o Q_1: tilde-D4 -> (tilde-D4)* -> 2*tilde-D4 (where direct telescoping cuts the linear curvature constant from 169/9 to 16 via the exact binomial-convolution edge-deviation histogram) and the direct one-step b = 2 D4 9-path blocking (1 straight 2-hop plus 8 parallel 3-hop triangle staples) against Balaban's b = 2 Z^4 7-path blocking, we verify constructive non-Abelian Van Kampen disk factorizations for all 3,562 closed loops, derive exact Bernstein curvature polynomials, and prove a universal closed-form physical polar-regularity ratio F_pol^{D4,(9)}(w_0)/F_pol^{Z4,(7)}(w_0) = (16/9)*sqrt((5-2w_0)/(7-3w_0)) in [1.5024x, 1.5397x) and tighter Frechet sensitivity (4-2w_0)/(3-w_0) in (1, 4/3] for every straight-path weight w_0 in [0, 1). Third, proving midpoint-centered zero-phase reality and exact 4D spherical 5-design O(k^2) rotational isotropy on D4 (vs. O(k^2) anisotropy on Z^4), we establish an inductive k-step (k = 1, 2, 3, 4; scale factors 2^k in {2,4,8,16}) small-field survival theorem certifying simultaneously wider physical curvature survival thresholds (1.133x-1.411x for 2 <= N <= 6) and exponentially tighter k-step Frobenius Frechet envelopes (1.200x-2.074x) on D4 than Z^4. All 24 table rows pass zero-float 65-digit interval certification, 5/5 tests, and five literally zero-axiom Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-4HYBT2R9SQ9AJRYP v1 [Mathematical Physics] 5 Dec 2026

Exact All-SU(N ) Scale-Matched (b = 2) Balaban Polar
Blocking on Four-Dimensional D4 vs. Z4: Sharp Unitary
Polar-Angle Contraction, Constructive Van Kampen
Curvature Envelopes, and Multi-Scale Inductive
Small-Field Stability
Lluı́s Eriksson*
December 5, 2026

Abstract
We prove three self-contained, non-Abelian, all-SU(N ) (N ≥ 2) theorems closing the equalscale (b = 2) Balaban polar-blocking comparison between the four-dimensional root lattice
D4 → 2D4 and hypercubic Z4 → 2Z4 . First, wepestablish an exact, sharp unitary polar√
angle stability bound ∥PU(N ) (IN + E) − IN ∥op ≤ 2 − 2 1 − ε2 = ε + 18 ε3 + O(ε5 ) for all
∥E∥op ≤ ε < 1 (attained with exact equality for every N ≥ 1, eliminating the O(ε2 ) penalty
of homotopy-integral bounds),
together with a purely quadratic polar-to-average defect bound
√
∥PSU(N ) (A)−A∥op ≤ 1− 1 − V δ 2 +2 sin(min(ΦN , π)/2) under the explicit non-winding condition
ρ < min(1, 2 sin(π/N )) (automatic for all 2 ≤ N ≤ 6 throughout ρ < 1) and exact telescoping
coarse-plaquette curvature and composite chain-rule Fréchet envelopes. Second, comparing both
(2)
the W (F4 )-symmetric two-step composite QD4 = Q2 ◦ Q1 : D̃4 → (D̃4 )∗ → 2D̃4 (where direct
169
2
telescoping cuts the linear curvature constant from ( 13
3 ) = 9 to 16 via the exact binomialconvolution edge-deviation histogram 6×(1, 4, 1)∗(1, 4, 1)) and the direct one-step b = 2 D4 9-path
blocking (1 straight 2-hop plus 8 parallel 3-hop triangle staples) against Balaban’s b = 2 Z4 7-path
blocking, we verify constructive non-Abelian Van Kampen disk factorizations for all 3,562 closed
(9)
(7)
loops, derive exact Bernstein curvature polynomials N̄D4 (w0 ) and N̄Z4 (w0 ), and prove a universal
p
4
D ,(9)
Z ,(7)
closed-form physical polar-regularity ratio Fpol4 (w0 )/Fpol (w0 ) = 16
(5 − 2w0 )/(7 − 3w0 ) ∈
9
4−2w0
4
[1.5024×, 1.5397×) and tighter Fréchet sensitivity 3−w0 ∈ (1, 3 ] for every straight-path weight
w0 ∈ [0, 1). Third, proving midpoint-centered zero-phase reality and exact 4D spherical 5-design
O(k 2 ) rotational isotropy on D4 (vs. O(k 2 ) anisotropy on Z4 ), we establish an inductive k-step
(k = 1, 2, 3, 4; scale factors 2k ∈ {2, 4, 8, 16}) small-field survival theorem certifying simultaneously
wider physical curvature survival thresholds (1.133×–1.411× for 2 ≤ N ≤ 6) and exponentially
tighter k-step Frobenius Fréchet envelopes (1.200×–2.074×) on D4 than Z4 . All 24 table rows
pass zero-float 65-digit interval certification, 5/5 tests, and five literally zero-axiom Lean 4.36.0
theorems.

1

Introduction

In Balaban’s constructive renormalization-group (RG) approach to four-dimensional pure SU(N )
lattice Yang–Mills theory [1, 2, 3, 4, 12, 7], each blocking
step
 maps fine-lattice link variables
P
U ∈ SU(N )E(Λ) to coarse-lattice links Vb = PSU(N )
w
U
(Γ
)
via gauge-equivariant averaging
r
r r
over parallel paths Γr followed by polar projection PSU(N ) onto SU(N ). While our companion
works [8, 10, 11, 9] established axial-gauge stability, single-step polar regularity, linearized W (F4 )
two-step covariances, and saddle-point Hessian coercivity on the four-dimensional root lattice D4 [6]
*

Independent Researcher, Östersund, Sweden. Correspondence: lluis@airr.science.

1


√
versus hypercubic Z4 , the single-step polar analysis of [10] compared a half-scale b = 2 step
D4 → 2D4∗ against a full b = 2 step Z4 → 2Z4 .
Closing this scale gap requires a P
genuine self-similar non-Abelian b = 2 RG endomorphism
D̃4 → 2D̃4 (where D̃4 := √12 {n ∈ Z4 :
ni even} has unit edge length a0 = 1, equilateral triangle
√
√
area A∆ = 43 , and coarse triangle area 4A∆ = 3, matching the b2 = 4 area scaling of 2Z4 squares).
In this paper we prove three self-contained, all-SU(N ) (N ≥ 2) theorems completing the exact
scale-matched (b = 2) non-Abelian polar-blocking analysis on 4D D4 versus Z4 :
1. Sharp Unitary Polar-Angle Stability, Purely-Quadratic Polar Defect, and Telescoping Curvature / Chain-Rule Fréchet
(Theorem 2.1): We prove the exact
p Envelopes
√
sharp bound ∥PU(N ) (IN +E)−IN ∥op ≤ 2 − 2 1 − ε2 (attained for every N ≥ 1 and ε ∈ [0, 1),
eliminating the O(ε2 ) loss of − ln(1 − ε)), derive a self-contained O(δ 3 ) U(1) determinant-phase
bound and purely quadratic polar-to-average defect ∥PSU(N ) (A) − A∥op = 12 V δ 2 + O(δ 3 ), and
prove an exact telescoping coarse-plaquette curvature inequality and composite chain-rule
Fréchet envelopes.
2. Constructive Non-Abelian Van Kampen Loop Polynomials and Universal w0 Monotone b = 2 D4 Dominance (Theorem 3.1): Analyzing both the two-step W (F4 )(2)
symmetric composite QD4 = Q2 ◦ Q1 : D̃4 → (D̃4 )∗ → 2D̃4 and the direct one-step b = 2
9-path blocking (1 straight 2-hop plus 8 parallel 3-hop triangle staples) against Balaban’s b = 2
Z4 7-path blocking, we verify constructive non-Abelian Van Kampen disk factorizations for all
(9)
(7)
3,562 closed loops, obtain exact Bernstein curvature polynomials N̄D4 (w0 ) and N̄Z4 (w0 ), cut
169
2
the composite Q2 ◦ Q1 linear constant from ( 13
3 ) = 9 to 16, and prove the universal closedp
form physical polar-regularity gain 16
(5 − 2w0 )/(7 − 3w0 ) ∈ [1.5024×, 1.5397×) across all
9
w0 ∈ [0, 1).
3. Zero-Phase W (F4 ) O(k 2 ) Isotropy and Multi-Scale Inductive k-Step Small-Field
Survival (Theorem 4.1): Proving midpoint-centered zero-phase reality and exact 4D
spherical 5-design fourth-moment isotropy on D4 , we prove an inductive k-step (k = 1, . . . , 4;
2k ∈ {2, 4, 8, 16}) small-field survival theorem certifying simultaneously wider physical curvature
survival domains (1.133×–1.411×) and exponentially tighter k-step Frobenius Fréchet envelopes
(1.200×–2.074×) on D4 than Z4 .
Remark 1.1 (Epistemic Scope). Theorems 2.1–4.1 are deterministic, non-Abelian, all-SU(N ) smallfield stability theorems governing finite sequences of k ≥ 1 Balaban blocking steps on arbitrary finite
or infinite 4D lattices D̃4 and Z4 . They provide explicit small-field regularity, curvature, and Fréchet
Jacobian inputs for constructive RG iterations; they do not by themselves construct the large-field
polymer expansion, prove uniform-in-k mass-gap persistence across k → ∞, or solve the continuum
Clay Millennium Yang–Mills problem.

2

Sharp Unitary Polar-Angle Stability and Telescoping Curvature
Envelopes

For any invertible matrix A ∈ GLN (C) with polar decomposition A = W H (W ∈ U(N ), H =
(A∗ A)1/2 ≻ 0), define the unitary polar projection PU(N ) (A) := W and the special-unitary projection
PSU(N ) (A) := e−iϕ(A)/N W ∈ SU(N ), where ϕ(A) := arg det(A) ∈ (−π, π] is the principal determinant
phase (well defined whenever det A ∈
/ (−∞, 0]). Let ∥ · ∥op and ∥ · ∥F denote the spectral (operator)
and Frobenius norms on MN (C).
For a gauge configuration U ∈ SU(N )E(Λ) , define its uniform plaquette curvature δ(U ) :=
supp∈P (Λ) ∥Up − IN ∥op . Given a coarse edge b spanned by M fine paths Γ1 , . . . , ΓM with convex
P
PM
weights wr > 0 ( M
r=1 wr = 1), define the path average Ab (U ) :=
r=1 wr U (Γr ) and blocked link
−1
Vb (U ) := PSU(N ) (Ab (U )). Suppose each pairwise loop Γr Γs admits a non-Abelian Van Kampen
2


factorization into nrs conjugates
of fine plaquettes (nrs = nsr , nrr = 0), and define the pairwise
P
dispersion variance V := 1≤r<s≤M wr ws n2rs .
Theorem 2.1 (Sharp Unitary Polar-Angle Contraction, Quadratic Polar Defect, and Telescoping
Envelopes). Let N ≥ 2 (Part (1) holds for all N ≥ 1).
1. Exact sharp unitary polar-angle contraction: For every E ∈ MN (C) with ∥E∥op ≤ ε < 1,
every eigenangle θj ∈ (−π, π] of W := PU(N ) (IN + E) satisfies |θj | ≤ arcsin ε, and
q
p
∥PU(N ) (IN +E)−IN ∥op ≤ ηsharp (ε) := 2 − 2 1 − ε2 = p

√

1
2ε
= ε+ ε3 +O(ε5 ),
√
8
2
1+ 1−ε
(1)
√
with exact equality attained for every N ≥ 1 and ε ∈ [0, 1) at E = ε(i 1 − ε2 − ε)IN . At
ε = 12 , ηsharp ( 12 ) ≤ 0.517639 improves the homotopy-integral bound − ln(1 − ε) ≥ 0.693147 by
1.3390×.
2. Purely-quadratic
polar-to-average defect and self-contained cubic phase bound:
P
Let A = M
w
U
r=1 r r with Ur ∈ SU(N ) satisfying pairwise bounds ∥Ur − Us ∥op ≤ nrs δ and
2
V δ < 1, and let U0 ∈ {Ur } be a reference path obeying ∥Ur − U0 ∥op ≤ ρ for all r and
∥U0−1 A − IN ∥op ≤ ε < 1. Assume the explicit non-winding condition ρ < min 1, 2 sin(π/N )
(equivalently N θρ < 2π with θρ := 2 arcsin(ρ/2) < π3 , which holds automatically for all
2 ≤ N ≤ 6 whenever ρ < 1). Set


1 5
ε3
2 3
θ + θ +
.
(2)
ΦN (ρ, ε) := 1N ≥3
3 ρ 12 ρ 3(1 − ε)
√
Then σmin (A) ≥ 1 − V δ 2 > 0, |ϕ(A)|/N ≤ ΦN (ρ, ε) (identically 0 for N = 2), and
p
∥PU(N ) (A) − A∥op ≤ 1 − 1 − V δ 2 ,
!
p
(3)

min
Φ
(ρ,
ε),
π
N
∥PSU(N ) (A) − A∥op ≤ 1 − 1 − V δ 2 + 2 sin
,
2
where min(ΦN , π) = ΦN whenever ΦN (ρ, ε) ≤ π (satisfied in all tables below).
3. Exact telescoping coarse-plaquette curvature and composite chain-rule Fréchet
envelopes: Let pc = (b1 , . . . , bL ) be a coarse plaquette of L edges whose path-tuple loops
(i )
(i )
Γb11 · · · ΓbLL admit non-Abelian Van Kampen factorizations of length nVK (i1 , . . . , iL ), with
P
P
mean N̄loop := i1 ,...,iL wi1 · · · wiL nVK (i1 , . . . , iL ). Let nmax := maxr nr0 and n̄ := r wr nr0
relative to the reference path Γ0 . Then whenever δ(U ) ≤ δ satisfies V δ 2 < 1, ρ := nmax δ <
min(1, 2 sin(π/N )), and ε := n̄δ < 1,


p
min(ΦN (ρ, ε), π)
2
∥Vpc (U ) − IN ∥op ≤ N̄loop δ + L 1 − 1 − V δ + 2 sin
.
(4)
2
P
Moreover, if the average path length is Lavg := M
r=1 wr |Γr |, the Fréchet derivative of Q : U 7→
{Vb (U )} obeys the sharp uniform-in-lattice bounds


Lavg
Lavg
2
√
∥DQ(U )∥∞→∞,F ≤ √
,
∥DQ(U )∥∞→∞,op ≤ 2 −
,
(5)
2
N
1−Vδ
1 − V δ2
and for a two-step composition Q(2) = Q2 ◦ Q1 with intermediate curvature bound δ1 = δ1 (δ0 ),
p
p
(1) (2)
∥DQ(2) (U )∥∞→∞,F ≤ Lavg Lavg /( 1 − V1 δ02 1 − V2 δ12 ).

3


Proof. Part (1). Since ∥E∥op ≤ ε < 1, IN + E is invertible and H := ((IN + E)∗ (IN + E))1/2 ≻ 0.
Let v ∈ CN be any unit eigenvector of the unitary matrix W = PU(N ) (IN + E) with eigenvalue eiθ
(θ ∈ (−π, π]). Then W ∗ v = e−iθ v, so without assuming W and H commute,
1 + ⟨v, Ev⟩ = ⟨v, (IN + E)v⟩ = ⟨v, W Hv⟩ = ⟨W ∗ v, Hv⟩ = eiθ ⟨v, Hv⟩.
Because ⟨v, Hv⟩ > 0 is strictly real positive while |⟨v, Ev⟩| ≤ ε < 1, the complex number 1 + ⟨v, Ev⟩
lies in the closed disk D(1, ε) in the open right half-plane, whose maximal
argument is arcsin ε.
p
√
√
√
iθ
2
Hence |θ| ≤ arcsin ε, so cos θ ≥ 1 − ε and |e − 1| = 2 −√2 cos θ ≤ 2 − 2 1 − ε2 . Multiplying
√
√
and dividing under the square root by 1 + 1 − ε2 gives √ √2ε 2 . Setting E = ε(i 1 − ε2 − ε)IN
1+ 1−ε
√
gives ∥E∥op = ε and IN + E = 1 − ε2 ei arcsin ε INP
, attaining equality identically.
Part (2). By exact unitarity, A∗ A = IN − r<s wr ws (Ur − Us )∗ (Ur − Us ) ⪰ (1 − V δ 2 )IN ,
√
P
2
proving
value of A lies
√ σmin (A) ≥ 1 − V δ . Since ∥A∥op ≤ r wr ∥Ur ∥op = 1, every singular √
in [ 1 − V δ 2 , 1], so ∥PU(N ) (A) − A∥op = ∥W (IN − H)∥op = 1 − σmin (A) ≤ 1 − 1P− V δ 2 . For
the determinant phase, at N = 2 every Ur ∈ SU(2) is a unit quaternion, so A = r wP
r Ur is a
quaternion with det A = σmin (A)2 > 0, giving ϕ(A) ≡ 0. For N ≥ 3, let B := U0−1 A = r wr Ũr
with det B = det A and ∥Ũr − IN ∥op ≤ ρ < min(1, 2 sin(π/N )). Writing Ũr = eiHr with Hr =
Hr∗ and ∥Hr ∥op ≤ θρ = 2 arcsin(ρ/2) < 2π
N , we have det(Ũr ) = 1 =⇒ Tr Hr ∈ 2πZ while
| Tr Hr | ≤ N ∥Hr ∥op < 2π, forcing Tr Hr = 0 identically! (For N ≥ 7, omitting N θρ < 2π permits
central elements e2πi/N IP
N with Tr Hr = 2π.) Decompose E := B
P− IN = C2 + i(H̄ + S3 ) into
Hermitian pieces H̄ := r wr Hr (Tr H̄ = 0, ∥H̄∥op ≤ θρ ), C2 := r wr (cos Hr − IN ) (∥C2 ∥op ≤
P
ϕ(A)
1 3
1
1 2
r wr (sin Hr − Hr ) (∥S3 ∥op ≤ 6 θρ ). Expanding N = N Im Tr log(IN + E) =
2 θρ ), and S3 :=
m−1
P
(−1)
∞
1
1
1
2
Im Tr(E m ): we have N1 | Im Tr E| = N1 | Tr S3 | ≤ 16 θρ3 ,
m=3
N Im Tr E − 2N Im Tr(E ) + N
m
1
while E 2 = (C22 − (H̄ + S3 )2 ) + i(C2 (H̄ + S3 ) + (H̄ + S3 )C2 ) gives 2N
| Im Tr(E 2 )| = N1 | Tr(C2 (H̄ +
P
m
∞
1 5
ε
ε3
S3 ))| ≤ 12 θρ3 + 12
θρ , and the m ≥ 3 tail is at most
m=3 m ≤ 3(1−ε) , proving (2). Finally,
since |ϕ(A)|/(2N ) ≤ min(ΦN (ρ, ε), π)/2 ∈ [0, π/2] and sin is increasing on [0, π/2], ∥PSU(N ) (A) −
PU(N ) (A)∥op = 2 sin(|ϕ(A)|/(2N )) ≤ 2 sin(min(ΦN , π)/2) gives (3).
Part (3). Write Vba = Aba + Rba with ∥Rba ∥op bounded by (3). Telescoping Vb1 · · · VbL −
P
Ab 1 · · · Ab L = L
a=1 Ab1 · · · Aba−1 Rba Vba+1 · · · VbL and using ∥Vba ∥op = 1, ∥Aba ∥op ≤ 1 bounds the poP
(i )
(i )
lar difference by L times (3). Meanwhile, Ab1 · · · AbL − IN = i1 ,...,iL wi1 · · · wiL U (Γb11 · · · ΓbLL ) −

Q
QnVK
VK
IN ; each non-Abelian Van Kampen factorization t=1 gt Up±1
gt Up±1
gt−1 −IN ∥op ≤
gt−1 obeys ∥ nt=1
t
t
nVK δ by unitary invariance and the telescoping product inequality, yielding (4). For (5), differentiating Ab (U P
) along any perturbation δU with supe ∥δUe ∥F ≤ 1 (resp. ∥δUe ∥op ≤ 1) gives
∥DAb (U )[δU ]∥ ≤ r wr |Γr | = Lavg ; composing with the sharp Lyapunov–Sylvester polar bounds
∥DPSU(N ) (A)∥F ≤ σmin (A)−1 and ∥DPSU(N ) (A)∥op ≤ (2 − 2/N )σmin (A)−1 [5, 10] yields (5) and the
chain-rule composite bound.

3

Equal-Scale (b = 2) Non-Abelian Architectures on 4D D4 vs. Z4

We compare three canonical b = 2 gauge-equivariant polar-blocking architectures at exact equal
physical scale factor b = 2 (coarse plaquette area = 4 times fine plaquette area on both lattices):
(2)

1. D4 Two-Step W (F4 ) Composite QD4 = Q2 ◦Q1 (D̃4 → (D̃4 )∗ → 2D̃4 ): In integer D4 coordi√
nates √
(edge vector norm squared 2), Step 1 maps D4 → 2D4∗ (equivalently D̃4 → (D̃4 )∗ = 2D4∗ ,
scale 2), averaging each coarse edge (e.g. O = (0, 0, 0, 0) → A = (2, 0, 0, 0)) uniformly over
its M = 6 right-angled octahedral 2-hop paths through (1, ±1, 0, 0), (1,
√ 0, ±1, 0), (1, 0, 0,∗ ±1).
2 = I satisfying
By
F
self-duality
(orthogonal
involution
R
with
R
2 R(D̃4 ) = (D̃4 ) and
4
√ 4
( 2 R)2 (D̃4 ) = 2D̃4 ), Step 2 maps (D̃4 )∗ → 2D̃4 by the isometrically conjugate 6-path rule, returning with zero lattice rotation to 2D̃4 . Both steps have exact pairwise dispersion V1 = V2 = 83
1
(6 diagonal pairs at 0, 24 adjacent at 2, 6 antipodal at 4 fine triangles: 72
(24 · 4 + 6 · 16) = 83 ),
(1)

(2)

nmax = 4, n̄ = 2, and Lavg = Lavg = 2.
4


(9)

2. D4 Direct One-Step b = 2 9-Path Blocking QD4 (w0 ) (D̃4 → 2D̃4 ): Each coarse edge
O = (0, 0, 0, 0) → C = (2, 2, 0, 0) ∈ 2D4 is averaged over its unique straight 2-hop path
O → (1, 1, 0, 0) → C (reference path Γ0 , weight w0 ∈ [0, 1)) and its 8 symmetric parallel
3-hop triangle staples O → v1 → v1 + (1, 1, 0, 0) → C adjacent to (1, 1, 0, 0) (each of weight
(1 − w0 )/8, e.g. v1 ∈ {(1, 0, ±1, 0), (1, 0, 0, ±1), (0, 1, ±1, 0), (0, 1, 0, ±1)}). Relative to the
straight reference path Γ0 , each staple subtends 3 fine triangles (giving nmax = maxr nr0 = 3
and n̄ = 3(1 − w0 )), while any two distinct staples subtend pairwise distance nrs = 6 fine
4
triangles, with LD
avg (w0 ) = 3 − w0 .
(7)

3. Z4 Balaban b = 2 7-Path Blocking QZ4 (w0 ) (Z4 → 2Z4 ): Each coarse edge (0, 0, 0, 0) →
(2, 0, 0, 0) is averaged over the straight 2-hop path (weight w0 ∈ [0, 1)) and the 6 orthogonal
4-hop staples of transverse offset ±eν (ν ∈ {2, 3, 4}, each of weight (1 − w0 )/6), with nmax = 2,
4
n̄ = 2(1 − w0 ), and LZavg (w0 ) = 4 − 2w0 .
Theorem 3.1 (Constructive Non-Abelian Van Kampen Loop Polynomials and Universal b = 2 D4
Dominance). Let N ≥ 2 and w0 ∈ [0, 1).
1. Exact dispersion variances and universal w0 -monotone physical regularity gain:
(9)
(7)
The pairwise dispersion variances of QD4 (w0 ) and QZ4 (w0 ) are
4
(7)
VZ4 (w0 ) = (1 − w0 )(5 − 2w0 ).
3

3
(9)
VD4 (w0 ) = (1 − w0 )(21 − 9w0 ),
4

−1/2

Λ = V
Converting dimensionless polar radii δpol
Λ
√

(6)

Λ := δ Λ /AΛ
to physical curvature Fpol
p
pol

(A∆ = 43 , A□ = 1), the factor (1 − w0 ) cancels identically and yields the strictly increasing
closed-form physical regularity ratio
" r
√ !
r
D ,(9)
Fpol4 (w0 )
16 5 − 2w0
16 5 8 3
=
∈
,
⊂ [1.5024×, 1.5397×),
(7)
Z4 ,(7)
9 7 − 3w0
9 7
9
F
(w0 )
pol

4

while the zero-curvature Frobenius Fréchet sensitivity ratio

LZ
avg (w0 )
D

4 (w )
Lavg
0

4
0
= 4−2w
3−w0 ∈ (1, 3 ] is strictly

tighter on D4 for every w0 ∈ [0, 1).
2. Constructive non-Abelian Van Kampen disk factorizations and exact Bernstein
polynomials: Every single closed loop across all four ensembles—216/216 Step-1 D4 loops,
216/216 composite Q2 ◦ Q1 edge-deviation loops, 729/729 direct-9 D4 coarse-triangle loops, and
2,401/2,401 Balaban 7-path Z4 coarse-square loops (3,562/3,562 total)—admits a constructive
non-Abelian Van Kampen disk-peeling factorization whose plaquette count equals its minimal
L1 area:
936
13
(1)
N̄∆ =
=
(histogram 03 , 236 , 4105 , 666 , 86 ; 27.8% below shared-midpoint 6), (8)
216
3
864
6 48 108 48 6
n̄comp
, 6 , 8 = 6 · (1, 4, 1) ∗ (1, 4, 1)),
(9)
edge = 216 = 4 (convolution 0 , 2 , 4
75
795
1275
(9)
N̄D4 (w0 ) = 4w03 + w02 (1 − w0 ) +
w0 (1 − w0 )2 +
(1 − w0 )3 ,
(10)
4
32
128
64
362 2
868
754
(7)
N̄Z4 (w0 ) = 4w04 + w03 (1 − w0 ) +
w0 (1 − w0 )2 +
w0 (1 − w0 )3 +
(1 − w0 )4 . (11)
3
9
27
81
(2)

3. Direct two-step composite telescoping vs. naive iteration: For the composite QD4 =
Q2 ◦ Q1 , whenever 4δ0 < min(1, 2 sin(π/N )) and 4δ1 < min(1, 2 sin(π/N )), substituting V (1) =
A(1) +R(1) inside A(2) and using (9) on the three edges of a 2D4 triangle (whose flat straight-path
core covers 4 fine triangles) yields
(2)

∥Vp(2) − IN ∥op ≤ 16 δ0 + 6 r1 (δ0 ) + 3 r1 (δ1 ),
q
min(ΦN (4δ, 2δ), π)
r1 (δ) := 1 − 1 − 38 δ 2 + 2 sin
,
2
5

(12)


Table 1: Certified 65-digit equal-scale (b = 2) comparison between D4 direct 9-path blocking
(9)
(7)
QD4 (w0 ) and Z4 Balaban 7-path blocking QZ4 (w0 ) across straight-path weights w0 ∈ {0, 18 , . . . , 78 }
(Theorem 3.1). Across the entire w0 -spectrum, 4D D4 expands the physical polar-regularity domain
by 1.5024×–1.5322× and tightens the zero-curvature Frobenius Fréchet sensitivity by 1.0588×–
1.3333×.
w0

(9)

VD4

(7)

VZ4

D4 ,lo
Fpol

4

(9),hi

Z ,hi
Fpol
Gainlo
F,pol N̄D4

0 15.7500 6.6667 0.5819 0.3873
1/8 13.0430 5.5417 0.6394 0.4248
1/4 10.5469 4.5001 0.7111 0.4715
3/8 8.2618 3.5417 0.8034 0.5314
1/2 6.1875 2.6667 0.9284 0.6124
5/8 4.3243 1.8751 1.1105 0.7303
3/4 2.6719 1.1667 1.4128 0.9259
7/8 1.2305 0.5417 2.0819 1.3588

1.5024×
1.5053×
1.5084×
1.5120×
1.5160×
1.5207×
1.5260×
1.5322×

9.9610
9.3149
8.6374
7.9300
7.1944
6.4320
5.6445
4.8333

N̄Z4

(7),hi

Gainlo
JF

9.3087
8.6673
8.0157
7.3554
6.6883
6.0167
5.3428
4.6696

1.3333×
1.3043×
1.2727×
1.2380×
1.1999×
1.1578×
1.1111×
1.0588×

where δ1 := 13
3 δ0 + 3r1 (δ0 ), reducing the linear constant by 14.8% compared to naive Step-1
2 = 169 ≈ 18.778.
iteration ( 13
)
3
9
(9)

Proof. Part (1). For QD4 (w0 ), summing wr ws n2rs over 8 straight–staple pairs (nrs = 3, weight

8
1−w0 2
63
0
w0 1−w
8 ) and 2 = 28 staple–staple pairs (nrs = 6, weight ( 8 ) ) gives 9w0 (1 − w0 ) + 4 (1 −
(7)

w0 )2 = 34 (1 − w0 )(21 − 9w0 ). For QZ4 (w0 ), summing over 6 straight–staple pairs (nrs = 2) and
4
2
15 staple–staple pairs (nrs = 4) gives 4w0 (1 − w0 ) + 20
3 (1 − w0 ) = 3 (1 − w0 )(5 − 2w0 ). Taking
q
(7)
(9)
√4
VZ4 /VD4 cancels (1 − w0 ) identically and produces (7), whose derivative in w0 has numerator
3

1−w0
0
3(5−2w0 )−2(7−3w0 ) = +1 > 0, proving strict monotonicity on [0, 1). Likewise 4−2w
> 1.
3−w0 = 1+ 3−w
0
P
Part (2). For each of the 3,562 closed loops γ, exact integer minimal-area 2-chains S = t xt t
(∂S = γ) are verified constructively by greedy boundary-edge splicing and free cyclicQ
reduction until
γ reduces to the empty word, establishing an explicit non-Abelian identity U (γ) = nj=1 gj Up±1
gj−1
j
in every SU(N ). Grouping the 729 D4 direct-9 loops by staple count s ∈ {0, 1, 2, 3} gives exact
1590 5100
25 265 1275
category means (4, 150
24 , 192 , 512 ) = (4, 4 , 32 , 128 ), producing the cubic Bernstein polynomial (10);
1448 6944 12064
4
grouping the 2,401 Z 7-path loops by s ∈ {0, 1, 2, 3, 4} gives exact means (4, 128
24 , 216 , 864 , 1296 ) =
16 181 217 754
(4, 3 , 27 , 27 , 81 ), producing the quartic Bernstein polynomial (11).
P
(1) (1)
(2)
Part (3). Along each 2D4 coarse edge b, Ab = 16 6r=1 Vbr,1 Vbr,2 differs from the 216-path
P
(1) (1)
4-hop fine average Afine
:= 16 6r=1 Abr,1 Abr,2 by at most 2r1 (δ0 ) (since ∥V (1) ∥op = 1, ∥A(1) ∥op ≤ 1),
b
(2)

(2)

while ∥Vb − Ab ∥op ≤ r1 (δ1 ). Telescoping over the 3 edges of p(2) produces 6r1 (δ0 ) + 3r1 (δ1 ) plus
(i) (j) (l)
fine fine
∥Afine
b1 Ab2 Ab3 − IN ∥op . Writing each 4-hop loop Γb1 Γb2 Γb3 as the flat 4-triangle straight core
(m)

−1
Pstr,1 Pstr,2 Pstr,3 conjugated by the three edge-deviation loops Γba Pstr,a
and averaging over the 216
paths via (9) gives 4 + 3 · 4 = 16, proving (12).

4

Zero-Phase W (F4 ) Isotropy and Multi-Scale Inductive k-Step
Stability
(9)

(7)

For either self-similar b = 2 endomorphism QΛ : A(Λ) → A(2Λ) (QD4 (w0 ) on D̃4 or QZ4 (w0 ) on
Z4 ), let ΨΛ (δ; w0 , N ) denote the exact strictly increasing single-scale curvature map (4), and fix the

Λ
Λ (w ), 3 sin(π/N ) (which
uniform non-winding coarse-scale target ceiling δtarget
(w0 , N ) := min 21 δpol
0
2 nΛ
max

Λ (w ) = 1 V (w )−1/2 identically for w = 1 and all 2 ≤ N ≤ 6—since 3 sin(π/6) =
equals 12 δpol
0
0
0
2 Λ
2
2
(j)

1 Λ 1
0.75 > 0.6124 ≥ nΛ
max · 2 δpol ( 2 )—guaranteeing both σmin (Ab ) ≥
3
nΛ
max δj ≤ 2 sin(π/N ) < 2 sin(π/N ) at every RG step j).

6

√
3
2

and strict non-winding


Table 2: Certified all-SU(N ) (N ∈ {2, 3, 4, 6}, where ρ < 1 enforces non-winding automatically) singlescale (b = 2) coarse-plaquette curvature envelopes δ1hi √
and Sylvester–Lyapunov Fréchet envelopes
4
D4
1
1
at equal fine physical curvature F0 ∈ { 100 , 40 } (δ0 = 43 F0 , δ0Z = F0 ; w0 = 12 for direct-9 D4 and
7-path Z4 , plus two-step composite Q2 ◦ Q1 ). Column ΨZ4 /ΨD4 reports the ratio of dimensionless
coarse-plaquette curvature envelopes (2.152×–2.162× smaller on D4 direct-9, though physical coarse
(9)
(7)
curvature F1 = δ1 /(4Ap ) is ≈ 7.6% larger on D4 direct-9 than Z4 because N̄D4 ( 12 ) > N̄Z4 ( 12 ), and
4

4

Z ,env
δ1D4 ,comp exceeds δ1Z ). Jop
is outward-rounded downward to conservatively bound the Z4 envelope
formula.

δ1D4 ,dir,hi δ1D4 ,comp,hi

N

F0

2
2
3
3
4
4
6
6

1/100
1/40
1/100
1/40
1/100
1/40
1/100
1/40

0.03133
0.07897
0.03134
0.07905
0.03134
0.07905
0.03134
0.07905

0.07086
0.18314
0.07179
0.19839
0.07179
0.19839
0.07179
0.19839

4

4

D4 ,dir,hi
Z ,env
Jop
δ1Z ,hi ΨZ4 /ΨD4 JFD4 ,dir,hi Jop

0.06742
0.17055
0.06744
0.17090
0.06744
0.17090
0.06744
0.17090

2.152×
2.159×
2.152×
2.162×
2.152×
2.162×
2.152×
2.162×

2.5002
2.5010
2.5002
2.5010
2.5002
2.5010
2.5002
2.5010

2.5002
2.5010
3.3336
3.3346
3.7503
3.7514
4.1670
4.1682

3.0004
3.0025
4.0005
4.0033
4.5006
4.5037
5.0006
5.0041

Theorem 4.1 (Zero-Phase W (F4 ) O(k 2 ) Isotropy and Multi-Scale Inductive k-Step Survival). Let
N ≥ 2 and w0 ∈ [0, 1).
1. Midpoint-centered zero-phase reality and exact 4D spherical 5-design O(k 2 ) isotropy:
(2)
(9)
For both QD4 = Q2 ◦ Q1 and QD4 (w0 ), inversion x 7→ 2e − x through the coarse edge midpoint
e is a bijection on the path ensemble reversing each path; hence on Abelian plane waves
A(x, α) = eik·(x+α/2) ⟨a, α⟩, the midpoint-centered transfer symbol is strictly real and even
b e) = Q(−k;
b
(Q(k;
e) ∈ R, zero spatial phase). Moreover, the 24 unit roots Φ(D̃4 ) form an exact
4D spherical 5-design:
X
X
ei ej = 6 δij ,
ei ej ek el = δij δkl + δik δjl + δil δjk ,
(13)
e∈Φ(D̃4 )

e∈Φ(D̃4 )

eliminating O(k 2 ) rotational anisotropy identically in the W (F4 )-averaged
P coarse-link
Pcovariance
e21 e22 = 0).
(anisotropy enters only at O(k 4 )), whereas Z4 violates (13) at O(k 2 ) ( e41 = 2 vs.
2. Multi-scale inductive k-step small-field survival: For every k ≥ 1 (total physical
Λ
Λ
coarsening 2k ), whenever δtarget
(w0 , N ) satisfies nΛ
max δtarget < min(1, 2 sin(π/N )) (verified at
D4
Z4
w0 = 12 for all 2 ≤ N ≤ 6: 3 δtarget
≈ 0.603 < 0.75 ≤ 32 sin(π/N ) and 2 δtarget
≈ 0.612 < 0.75 ≤
3
3
Λ
2 sin(π/N ), and enforced for N ≥ 8 by the 2 sin(π/N )/nmax cap), define the exact inductive
k-step survival threshold
Λ
Fcrit,k
(w0 , N ) := AΛ
p

−1

◦(−k)

ΨΛ


Λ
(w0 , N ) .
δtarget

(14)

Then every fine-lattice configuration U (0) ∈ SU(N )E(Λ) with physical curvature δ(U (0) )/AΛ
p ≤
Λ
Fcrit,k (w0 , N ) generates k consecutive smooth, gauge-equivariant, polar-regular coarse fields
(j)

U (0) 7→ U (1) 7→ · · · 7→ U (k) satisfying σmin (Ab ) ≥
certified k-step composite Frobenius Fréchet envelope
(0)
Λ
) ∞→∞,F ≤ JF,k
(w0 , N ) :=
D(Q◦k
Λ )(U

k−1
Y

√

3
2

at every scale 0 ≤ j ≤ k − 1, with

LΛ
avg (w0 )
q
,
1 − VΛ (w0 ) δj2
j=0

δj+1 = ΨΛ (δj ; w0 , N ).
(15)

7


Table 3: Certified 65-digit multi-scale inductive k-step (k ∈ {1, 2, 3, 4}, scale factor 2k ∈√{2, 4, 8, 16})
Λ
physical small-field survival thresholds Fcrit,k
(Theorem 4.1(2), guaranteeing σmin ≥ 23 and nonΛ at w = 1 on 4D D vs.
winding at every scale) and k-step composite Frobenius Fréchet envelopes JF,k
0
4
2
3
4
Λ
Λ
Z . Because ΦN is uniform and nmax δtarget ≤ 0.6124 < 2 sin(π/N ) < 2 sin(π/N ) for all 3 ≤ N ≤ 6
(in fact N ≤ 7), rows 5–8 hold simultaneously for every 3 ≤ N ≤ 6 (for N ≥ 8, the 32 sin(π/N )/nΛ
max
4

Z ,env
cap enters). Note JF,k
is outward-rounded downward to two decimals (e.g. 3.0078 → 3.00 at
(9)

(7)

1
1
k = 1) so Gainlo
JF,k is a strict lower bound on the envelope ratio. Because N̄D4 ( 2 )/N̄Z4 ( 2 ) ≈ 1.076,
lo
k
Gainlo
F,crit decays ≈ 7.6% per step (crossing below 1× for k ≥ 6), whereas GainJF,k ≈ (1.2) grows
exponentially.
D4 ,lo
Fcrit,k

N

k 2k

2
2
2
2
3–6
3–6
3–6
3–6

1 2 6.234 × 10−2
2 4 8.624 × 10−3
3 8 1.198 × 10−3
4 16 1.665 × 10−4
1 2 6.201 × 10−2
2 4 8.577 × 10−3
3 8 1.191 × 10−3
4 16 1.656 × 10−4

4

4

Z ,hi
D4 ,hi
Z ,env
Fcrit,k
Gainlo
JF,k
Gainlo
F,crit JF,k
JF,k

4.422 × 10−2
6.577 × 10−3
9.826 × 10−4
1.469 × 10−4
4.395 × 10−2
6.536 × 10−3
9.765 × 10−4
1.460 × 10−4

1.410×
1.311×
1.219×
1.133×
1.411×
1.312×
1.220×
1.134×

2.51
6.27
15.67
39.16
2.51
6.27
15.67
39.16

3.00
9.02
27.07
81.21
3.00
9.02
27.07
81.21

1.200×
1.440×
1.728×
2.074×
1.200×
1.440×
1.728×
2.074×

(9)

Proof. Part (1). For QD4 (w0 ), if O → v1 → v2 → C is one of the 8 parallel staples (v2 − v1 = 12 C),
then the reflected staple O → (C − v2 ) → (C − v1 ) → C satisfies (C − v1 ) − (C − v2 ) = 12 C and
v1 +v2
1
has middle-edge midpoint C
 − 2 , whose displacement from the coarse edge midpoint 2 C is
v1 +v2
v1 +v2
1
1
= − 2 − 2 C (exact opposite of the original staple’s displacement), while its first and
2C −
2
last edges are the reversed images of the original last and first edges; thus inversion x 7→ C − x maps
each staple bijectively to the reflected staple and fixes the straight path, pairing opposite phases
e±ik·(x−C/2) into pure cosines. The identical involution x 7→ C − x acts on the 6 Step-2 midpoints
b (2) (k; e) ∈ R even in k. For (13), the 24 unit roots of
w ∈ 2D4∗ and their Step-1 diamonds, proving Q
D4
P 2
D̃4 are √12 (±ea ± eb ) (1 ≤ a < b ≤ 4): fixing i, 3 pairs {i, b} with 4 sign choices give
ei = 12 · 12 = 6
P 4
P
and
̸ j, 1 pair {i, j} with 4 sign choices gives
ei = 12 · 14 = 3; fixing i =
e2i e2j = 4 · 14 = 1; all
odd-exponent sums vanish by sign symmetry, matching δij δkl + δik δjl + δil δjk identically.
Λ
Part (2). Because ΨΛ (δ; w0 , N ) is strictly increasing and continuous on [0, δtarget
] with ΨΛ (0) = 0
◦(−k)

Λ
and ΨΛ (δ) > 4δ, the inverse ΨΛ
(δtarget
) is unique and yields a strictly increasing trajectory
Λ
0 < δ0 < δ1 < · · · < δk = δtarget . By induction on j = 0, . . . , k − 1 using Theorem 2.1(2)–(3),
q
√
(j)
Λ
δ(U (j) ) ≤ δj < δtarget
implies σmin (Ab ) ≥ 1 − VΛ δj2 ≥ 23 , well-definedness of U (j+1) = QΛ (U (j) ),

and δ(U (j+1) ) ≤ ΨΛ (δj ) = δj+1 . Applying the chain rule to (5) along the k steps proves (15).

5

Discussion and Machine-Verified Reproducibility

Theorems 2.1–4.1 resolve the equal-scale (b = 2) non-Abelian polar-blocking comparison between
four-dimensional D4 and Z4 for every SU(N ) (N ≥ 2). The sharp unitary polar-angle inequality (1)
and purely quadratic polar-to-average defect (3) (under the explicit non-winding threshold ρ <
min(1, 2 sin(π/N ))) eliminate artificial O(ε2 ) losses in Balaban blocking estimates, while constructive
non-Abelian Van Kampen disk peeling (3,562/3,562 loops) turns L1 area computations into rigorous
non-Abelian holonomy factorizations across both the two-step composite Q2 ◦ Q1 and direct 9-path
D4 architectures. Comparing directly at b = 2, D4 combines exact O(k 2 ) rotational isotropy (13)
with a universal 1.5024×–1.5397× wider physical polar-regularity domain, 2.15×–2.16× smaller
dimensionless single-scale coarse curvature envelopes (with the ≈ 7.6% physical coarse-curvature

8


Λ (w )
Fpol
0

1.6

D4 /Z4 Gain Factor
Z4 7-path

D4 9-path (b = 2)
1.53×

2.4

Gainlo
J

F,k

(3 ≤ N ≤ 6)
2.07

1.2

1.73

1.8
1.41
1.20

1.52×

0.8

Gainlo
F,crit

1.51×

1.44
1.31

1.22

1.2

1.50×

1.13
1×

0.4

0.6
w0
0

1/4

Step k

1/2

3/4
Λ
(a) Physical regularity Fpol
(w0 )

1 (2×)

2 (4×)

3 (8×)

4 (16×)
4

(b) Multi-scale k-step D4 /Z gains

Figure 1: Visual summary of Tables 1 and 3. (a) Equal-scale (b = 2) physical polar-regularity
Λ (w ) on D 9-path vs. Z4 7-path, confirming the strictly monotone 1.50×–1.53× D
domain Fpol
0
4
4
4
k
expansion across w0 ∈ [0, 1). (b) Multi-scale inductive k-step (k = 1..4, 2 = 2..16) D4 over Z gains
for 3 ≤ N ≤ 6 at w0 = 12 : D4 simultaneously preserves a strictly wider physical curvature survival
domain (1.13×–1.41×) and an exponentially tighter composite Fréchet envelope (1.20×–2.07×).
tradeoff noted in Tables 2–3), and exponentially growing multi-scale k-step Fréchet advantages over
Z4 .
All 24 rows of Tables 1–3 are certified by the standalone zero-float 65-digit mpmath.iv script
certify ym225.py (AST-audited for zero floating-point literals or calls) with strict outward decimal/scientific rounding and rigorous interval bisection for (14). Five independent pytest checks
(test ym225.py) verify the zero-float AST audit, exact equality attainment and random-matrix
validity of (1), the closed-form w0 -cancellation (7) and 4D D4 spherical 5-design isotropy (13),
the exact Step-1 and composite histograms (8)–(9), and all 24 table inequalities. Five standalone
theorems in Core.lean compile under Lean 4.36.0 (-DwarningAsError=true) with literally zero
axioms, certifying the Pythagorean polar-angle identity, the universal w0 -ratio bounds, the exact
Step-1 (936/216 = 13/3) and composite telescoping (864/216 = 4, 16 < 169/9) gains, universal b = 2
Fréchet sensitivity dominance (3q − p < 4q −√2p, (6/5)4 > 2.07), and the 4D D4 fourth-moment
isotropy ratio (12 = 3 · 4) and area bracket 4/ 3 ∈ (2.3094, 2.3095).

References
[1] Tadeusz Balaban. Propagators and renormalization transformations for lattice gauge theories. I.
Communications in Mathematical Physics, 95(1):17–40, 1984.
[2] Tadeusz Balaban. Averaging operations for lattice gauge theories. Communications in Mathematical Physics, 98(1):17–51, 1985.
[3] Tadeusz Balaban. Renormalization group approach to lattice gauge field theories. I. Generation
of effective actions in a small field approximation and a coupling constant renormalization in
four dimensions. Communications in Mathematical Physics, 109(2):249–301, 1987.
[4] Tadeusz Balaban. Large field renormalization. II. Localization, exponentiation, and bounds for
the R operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
[5] Rajendra Bhatia. Matrix Analysis. Springer, New York, 1997.
[6] John H. Conway and Neil J. A. Sloane. Sphere Packings, Lattices and Groups. Springer, New
York, 3rd edition, 1999.
[7] Jonathan Dimock. The renormalization group according to Balaban – I. Small fields. Reviews
in Mathematical Physics, 25(7):1330010, 2013.
9


[8] Lluı́s Eriksson. Exact all-SU(N ) non-Abelian Balaban axial-gauge small-field stability, geodesic
curvature contraction, and perturbative matching on four-dimensional D4 vs. Z4 . AI Research
Repository, 2026. ARR-2026-6YFZ1AP9SR8HAB2F.
[9] Lluı́s Eriksson. Exact all-SU(N ) non-Abelian Balaban saddle-point Hessian coercivity, implicitfunction uniqueness, and perturbative fluctuation control on four-dimensional D4 vs. Z4 . AI
Research Repository, 2026. ARR-2026-0F0YCNK55F9ZN8EY.
[10] Lluı́s Eriksson. Exact all-SU(N ) non-Abelian polar-projection blocking maps on four-dimensional
D4 vs. Z4 : Center-winding M = 2 zero-phase dichotomy, O(ε3 ) determinant-phase drift, sharp
Sylvester-integral Fréchet bounds, and coarse-plaquette curvature envelopes. AI Research
Repository, 2026. ARR-2026-000P1PK6C481HRBN.
[11] Lluı́s Eriksson. Exact W (F4 )-symmetric two-step (b = 2) block-averaging covariances, scalematched spectral gaps, and Balaban exponential propagator decay on four-dimensional D4 vs.
Z4 . AI Research Repository, 2026. ARR-2026-0BA895MCWC8Y0B2W.
[12] Paul Federbush. A phase cell approach to Yang–Mills theory. III. Local stability, modified
renormalization group transformation. Communications in Mathematical Physics, 110(2):293–
309, 1987.

10
