# Complete Characteristic-2 Theory for Self-Reciprocal Irreducible Central Coefficients: Exact All-n Mobius Inversion, Square-Root Equidistribution Classification, and Universal Hyper-Kloosterman Congruences

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-582KGJVT3R97GVX3/](https://airr.science/papers/ARR-2026-582KGJVT3R97GVX3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-582KGJVT3R97GVX3/versions/v1/paper.pdf](https://airr.science/papers/ARR-2026-582KGJVT3R97GVX3/versions/v1/paper.pdf)
- **AIRR Identifier:** `ARR-2026-582KGJVT3R97GVX3` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number Theory
- **Keywords:** self-reciprocal irreducible polynomials, characteristic two, hyper-Kloosterman sums, Gauss sums, linear L-functions, Mobius inversion, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.88/10 (4★, n=4 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026582kgjvt3r97gvx3.v1](https://n2t.net/ark:/77985/a1arr2026582kgjvt3r97gvx3.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Characteristic-2 Theory for Self-Reciprocal Irreducible Central Coefficients: Exact All-n Mobius Inversion, Square-Root Equidistribution Classification, and Universal Hyper-Kloosterman Congruences. AIRR.SCIENCE, ARR-2026-582KGJVT3R97GVX3 (v1). https://airr.science/papers/ARR-2026-582KGJVT3R97GVX3/

```bibtex
@article{arr_2026_582kgjvt3r97gvx3,
  author  = {Lluis Eriksson},
  title   = {{Complete Characteristic-2 Theory for Self-Reciprocal Irreducible Central Coefficients: Exact All-n Mobius Inversion, Square-Root Equidistribution Classification, and Universal Hyper-Kloosterman Congruences}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-582KGJVT3R97GVX3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-582KGJVT3R97GVX3/},
}
```

## Abstract

In 'Central coefficients of self-reciprocal irreducible polynomials over finite fields of odd order' (arXiv:2611.37758v1), Wu and Zhu completely classified the existence and equidistribution of monic self-reciprocal irreducible polynomials of degree 2n with prescribed central coefficient a in F_q for odd q, proving an error term O_q(q^{3n/4}) (relative error < 1/2 for n >= 16, q >= 5) and leaving finite existence exceptions up to degree 8, while explicitly omitting characteristic two (q = 2^e). We establish the complete, closed-form characteristic-2 theory across every (q = 2^e, n >= 1, a in F_q), showing that the problem undergoes a dramatic algebraic collapse. First (Theorem 2.1), we prove an exact norm-trace bijection identifying self-reciprocal irreducibles of degree 2n and central coefficient a in F_q^* with monic irreducibles H in M_n(F_q) having H(0) = a^{-1} and Tr_{F_q/F_2}(tr(H)) = 1. For every multiplicative character chi and canonical additive character psi_1(x) = (-1)^{Tr(x)}, the associated L-series collapses identically to a linear polynomial L(u, chi, psi_1) = 1 + G(chi, psi_1)u, yielding the exact weighted prime-power identity W_q(n, a) = (q^n - 1)/(2(q - 1)) + ((-1)^n/2) Kl_n(F_q; a^{-1}) in terms of the n-dimensional hyper-Kloosterman sum Kl_n. Second (Theorem 3.1), exploiting the exact Dirichlet convolution homomorphism of odd-power root sums on Z[F_q^*], we derive an unconditional all-n Mobius inversion formula for N_q(n, a) generalizing Carlitz-Meyn (q = 2), quartics (n = 2), and sextics (n = 3), and prove that N_q(n, a) >= 1 for every n >= 2, q = 2^e >= 2, and a in F_q^* with zero exceptions, zero finite-field tables, and zero Weil bounds (using only elementary |G(chi, psi_1)| = sqrt(q)). Third (Theorem 4.1), we prove square-root equidistribution |N_q(n, a) - q^n/(2n(q - 1))| = O_q(q^{n/2}/n) and establish the exact if-and-only-if classification of the half-factor relative error bound D_q^{(2)}(n) < 1/2 across the entire (q = 2^e, n >= 2) plane: it holds if and only if (q, n) not in {(4, 2), (8, 2)} (where D_4^{(2)}(2) = 1/2 and D_8^{(2)}(2) = 9/16). Fourth (Theorem 5.1), we deduce three universal exact hyper-Kloosterman congruence towers: (i) a universal all-even-n 2-adic congruence Kl_n(F_{2^e}; c) == -(q^n - 1)/(q - 1) (mod 2^{v_2(n)+1}) (in particular Kl_n == -1 mod 2^{v_2(n)+1} whenever e >= v_2(n) + 1), (ii) a mixed-parity mod-2^{k+1}p congruence linking Kl_{2^k p} and Kl_{2^k}, and (iii) a universal composite mod-2n Mobius congruence for all n >= 1. All algebraic inequalities, congruence deductions, and finite-field witnesses are machine-checked in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, 26 theorems, zero sorry, zero Classical.choice) and an AST-audited zero-float Python verifier.

## Full Text

Complete Characteristic-2 Theory for Self-Reciprocal
Irreducible Central
Coeﬀicients: Exact All-n Möbius Inversion,
Square-Root Equidistribution
Classification, and Universal Hyper-Kloosterman
Congruences
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
30 November 2026
AIRR: ARR-2026-582KGJVT3R97GVX3 v1 [math.NT] 30 Nov 2026 airr.science
Abstract
In Central coeﬀicients of self-reciprocal irreducible polynomials over finite fields of odd order
(arXiv:2611.37758v1), Wu and Zhu completely classified the existence and equidistribution
of monic self-reciprocal irreducible polynomials of degree 2n with prescribed central coeﬀicient
a 2 Fq for odd q, proving an error term Oq (q3n/4) (relative error < 1/2 for n  16, q  5)
and leaving finite existence exceptions up to degree 8, while explicitly omitting characteristic
two (q = 2e). We establish the complete, closed-form characteristic-2 theory across every
(q = 2e,n  1,a 2 Fq ), showing that the problem undergoes a dramatic algebraic collapse.
First (Theorem 2.1), we prove an exact norm–trace bijection identifying self-reciprocal
irreducibles of degree 2n and central coeﬀicient a 2 F× q with monic irreducibles H 2 Mn(Fq )
having H(0) = a−1 and TrFq /F2 (tr(H)) = 1. For every multiplicative character χ 2 cF×q and
canonical additive character ψ1(x) = (1)Tr(x), the associated L-series collapses identically to
a linear polynomial L(u,χ,ψ1) = 1+G(χ,ψ1) u, yielding the exact weighted prime-power iden-
tity Wq (n,a) = qn −1 2(q−1) + (−1)n 2 Kln(Fq ; a−1) in terms of the n-dimensional hyper-Kloosterman
sum Kln. Second (Theorem 3.1), exploiting the exact Dirichlet convolution homomorphism
of odd-power root sums on Z[F× q ], we derive an unconditional all-n Möbius inversion for-
mula for Nq (n,a) generalizing Carlitz–Meyn (q = 2), quartics (n = 2), and sextics (n = 3),
and prove that Nq (n,a)  1 for every n  2, q = 2e  2, and a 2 F× q with zero exceptions,
zero finite-field tables, and zero Weil bounds (using only elementary jG(χ,ψ1)j = pq). Third
(Theorem 4.1), we prove square-root equidistribution jNq (n,a) qn 2n(q−1) j = Oq (qn/2/n)—a full
qn/4 sharper than the odd-q bound—and establish the exact if-and-only-if classification
of the half-factor relative error bound D(2) q (n) < 1/2 across the entire (q = 2e,n  2) plane:
it holds if and only if (q,n) /2 f(4, 2), (8, 2)g (where D(2) 4 (2) = 1/2 and D(2) 8 (2) = 9/16).
Fourth (Theorem 5.1), we deduce three universal exact hyper-Kloosterman congruence towers:
(i) a universal all-even-n 2-adic congruence Kln(F2e ; c)   qn −1 q−1 (mod 2v2 (n)+1) (in particular
Kln(F2e ; c)  1 (mod 2v2 (n)+1) whenever e  v2(n) + 1, generalizing Carlitz’s 1969 mod-4
law to every even dimension n), (ii) a mixed-parity mod-2k+1p congruence linking Kl2k p and
Kl2k , and (iii) a universal composite mod-2n Möbius congruence for all n  1. All alge-
braic inequalities, congruence deductions, and finite-field witnesses are machine-checked in
standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, 26 theorems, zero sorry,
zero Classical.choice) and an AST-audited zero-float Python verifier.
1

Keywords: Self-reciprocal irreducible polynomials; finite fields of characteristic two; hyper-
Kloosterman sums; Gauss sums; linear L-functions; Möbius inversion; Lean 4 formalization.
1 Introduction
A monic polynomial F (X) 2 Fq[X] of even degree 2n (n  1) is self-reciprocal if X 2nF (X −1) =
F (X), equivalently
F (X) = X 2n +
n−1X
i=1
bi

X 2n−i + Xi + aXn + 1,
where a 2 Fq is its central coeﬀicient. Let Nq(n,a) denote the number of monic self-reciprocal
irreducible polynomials of degree 2n over Fq with central coeﬀicient a. Following the classical
enumeration of self-reciprocal irreducibles by Carlitz [1] and Meyn [6], Wu and Zhu [7] recently
resolved the existence and asymptotic equidistribution of prescribed central coeﬀicients a 2 Fq
for finite fields of odd order q: using quadratic-character Artin–Schreier decompositions, elliptic-
curve bounds, and bilinear character-sum estimates, they showed that finite existence exceptions
persist up to degree 8 (n = 4 over F3 misses a = 1), established the equidistribution error Oq(q3n/4)
around qn−1 2n , and proved explicit relative error < 1/2 for n  16 (q  5). They explicitly left
aside characteristic two (q = 2e), remarking only that F (1) = a excludes a = 0.
We demonstrate that in characteristic two the entire problem undergoes a complete structural
collapse, yielding exact closed-form identities, sharper square-root equidistribution, and universal
hyper-Kloosterman congruences across all q = 2e  2 and all n  1:
• Linear L-function collapse (Section 2): Every multiplicative–additive twist L(u,χ,ψ1)
over F2e terminates at degree 1 (L(u,χ,ψ1) = 1 + G(χ,ψ1) u), yielding an exact identity
between the weighted prime-power count Wq(n,a) and the n-dimensional hyper-Kloosterman
sum Kln(Fq; a−1) (Theorem 2.1).
• All-n Möbius inversion & zero-exception existence (Section 3): Inverting the odd-
divisor root-sum convolution yields an exact closed-form formula for Nq(n,a) for every n  1,
and elementary Gauss-sum magnitudes jG(χ,ψ1)j = pq alone prove Nq(n,a)  1 for all
n  2, q = 2e  2, a 2 F× q with zero exceptions and zero Weil bounds (Theorem 3.1).
• Square-root equidistribution & exact if-and-only-if classification (Section 4): The
equidistribution error drops by a full factor qn/4 to Oq(qn/2/n) around the shifted main term
qn
2n(q−1) , and the half-factor bound D(2) q (n) < 1/2 holds for all (q = 2e,n  2) if and only if
(q,n) /2 f(4, 2), (8, 2)g (Theorem 4.1).
• Universal hyper-Kloosterman congruences (Section 5): Every even n  2 obeys
Kln(F2e ; c)   qn−1 q−1 (mod 2v2(n)+1) ( 1 when e  v2(n) + 1), alongside exact mixed-
parity mod-2k+1p and universal composite mod-2n congruences (Theorem 5.1).
2 Exact Norm–Trace Bijection and Linear L-Function Collapse
Fix q = 2e  2. Let Tr := TrFq /F2 : Fq ! F2 denote the absolute trace, ψ1(x) := (1)Tr(x)
the canonical additive character of Fq, and Mm(Fq) the set of monic polynomials of degree m
in Fq[Y ]. For H(Y ) = Ym + tYm−1 +    + c 2 Mm(Fq), write tr(H) := t = [Ym−1]H (so
tr(Y + c) = c at m = 1) and H(0) = c. For every n  1 and c 2 F× q , recall the n-dimensional
hyper-Kloosterman sum
Kln(Fq; c) :=
X
x1,...,xn∈F× q
x1···xn=c
ψ1(x1 +    + xn) 2 Z,
2

and for each multiplicative character χ 2 cF×q (extended by χ(0) = 0), the Gauss sum G(χ,ψ1) :=P
c∈F× q χ(c)ψ1(c). Let Λ(H) denote the polynomial von Mangoldt function: Λ(H) = deg P if
H = Pk (P monic irreducible, k  1), and Λ(H) = 0 otherwise.
Theorem 2.1 (Norm–Trace Bijection, Linear L-Function Collapse, and Exact Hyper-Klooster-
man Identity). For every q = 2e  2 and every integer n  1:
(a) Exact Bijection: Nq(n, 0) = 0. For every a 2 F× q , the map F (X) = XnG(X + X −1) 7!
H(Y ) := a−1YnG(Y −1) is a bijection between monic self-reciprocal irreducible polynomials
F 2 Fq[X] of degree 2n with central coeﬀicient a and monic irreducible polynomials H 2
Mn(Fq) satisfying H(0) = a−1 and Tr(tr(H)) = 1.
(b) Linear L-Function Collapse: For every χ 2 cF×q , the formal L-series collapses identically
to a degree-1 polynomial:
L(u,χ,ψ1) :=
∞X
m=0
um X
H∈Mm(Fq )
χ(H(0)) ψ1(tr(H)) = 1 + G(χ,ψ1) u,
where G(1,ψ1) = 1 and jG(χ,ψ1)j = pq for every χ 6= 1.
(c) Exact Hyper-Kloosterman Identity: Defining the weighted prime-power count
Wq(n,a) :=
X
H∈Mn(Fq )
H(0)=a−1, Tr(tr(H))=1
Λ(H) =
X
d|n
n/d odd
d
X
b∈F× q
bn/d=a
Nq(d,b),
we have for every q = 2e  2, n  1, and a 2 F× q :
Wq(n,a) =
qn + (1)nP χ̸=1 χ(a) G(χ,ψ1)n
2(q  1) = qn  1 2(q  1) + (1)n 2 Kln(Fq; a−1), (1)
and summing over a 2 F× q gives the exact trace-free total P a∈F× q Wq(n,a) = qn/2.
Proof. (a) Every monic self-reciprocal F (X) = X 2n + Pn−1 i=1 bi(X 2n−i + Xi) + aXn + 1 2 Fq[X]
writes uniquely as F (X) = XnG(X + X −1) for a monic G(Y ) = Yn +    + g1Y + g0 2 Mn(Fq).
In characteristic 2, substituting X = 1 yields X + X −1 = 0 and F (1) = 1 + Pn−1 i=1 2bi + a + 1 = a,
so g0 = G(0) = a. If a = 0, then Y j G(Y ) and hence (X + 1)2 j F (X), giving Nq(n, 0) = 0.
Now assume a 6= 0. By Meyn [6] (and Lidl–Niederreiter [5]), F (X) = XnG(X + X −1) is
irreducible over Fq iff G(Y ) is irreducible over Fq and, for a root β 2 F× qn of G, the quadratic
X 2 + βX + 1 is irreducible over Fqn . Setting Z := X/β, this quadratic becomes the Artin–
Schreier polynomial Z2 + Z + β−2, which is irreducible over Fqn iff TrFqn /F2 (β−2) = 1. By
Frobenius invariance of absolute trace in characteristic 2 and transitivity of trace,
TrFqn /F2 (β−2) = TrFqn /F2 (β−1) = TrFq /F2  TrFqn /Fq (β−1)  .
Since the reciprocal polynomial H(Y ) := a−1YnG(Y −1) 2 Mn(Fq) has roots β−1 and preserves
irreducibility, we have TrFqn /Fq (β−1) = tr(H) = g1/a and H(0) = a−1, establishing the exact
bijection.
(b) For m = 0, the unique monic polynomial is H = 1 (H(0) = 1, tr(1) = 0), contributing 1.
For m = 1, H(Y ) = Y + c has H(0) = tr(H) = c, contributing P c∈F× q χ(c)ψ1(c) = G(χ,ψ1).
For every m  2, the constant term c = H(0) and trace coeﬀicient t = tr(H) are independent
coordinates in Fq (with qm−2 choices for the remaining middle coeﬀicients), so
X
H∈Mm(Fq )
χ(H(0)) ψ1(tr(H)) = qm−2
X
c∈F× q
χ(c)
X
t∈Fq
ψ1(t)

= 0
3

for every character χ 2 cF×q (including χ = 1, because P t∈Fq ψ1(t) = 0). Thus L(u,χ,ψ1) =
1 + G(χ,ψ1)u identically. Next, G(1,ψ1) = P c∈F× q ψ1(c) = ψ1(0) = 1. For any u 2 F× q , the
multiplicative autocorrelation of ψ1 satisfies
A(u) :=
X
x∈F× q
ψ1(x) ψ1(ux) =
X
x∈Fq
ψ1

(1 + u)x

 1 = (q  1) 1u=1  1u̸=1.
Hence for every χ 6= 1, jG(χ,ψ1)j2 = P u∈F× q χ(u)A(u) = (q 1)P u̸=1 χ(u) = (q 1)(1) = q,
so jG(χ,ψ1)j = pq.
(c) If H = Pk 2 Mn(Fq) (P monic irreducible of degree d = n/k), then in characteristic 2
we have tr(Pk) = k tr(P ), which vanishes identically whenever 2 j k (giving Tr(0) = 0 6= 1) and
equals tr(P ) whenever k = n/d is odd; moreover H(0) = P (0)k = a−1 () (P (0)−1)n/d = a.
By part (a), this yields the divisor-sum representation of Wq(n,a).
Taking u d du log L(u,χ,ψ1) on the Euler product Q P (1  χ(P (0))ψ1(tr(P ))udeg P )−1 = 1 +
G(χ,ψ1)u equates coeﬀicients of un:
X
H∈Mn(Fq )
Λ(H) χ(H(0)) ψ1(tr(H)) = (1)n−1 G(χ,ψ1)n (8n  1, 8χ).
For the untwisted sum (ψ  1), unique factorization gives P H∈Mn Λ(H) = qn, and the only
prime power with H(0) = 0 is H = Yn (Λ(Yn) = 1), so P H∈Mn,H(0)̸=0 Λ(H) = qn  1; for
χ 6= 1, L(u,χ, 1) = 1 (since P c∈F× q χ(c) = 0 at m = 1 and P H∈Mm χ(H(0)) = 0 for m  2),
giving P H∈Mn Λ(H)χ(H(0)) = 0. Since 1Tr(tr(H))=1 = 1 2 (1  ψ1(tr(H))) and 1H(0)=a−1 = 1
q−1
P
χχ(a)χ(H(0)),
Wq(n,a) = 1 2(q  1) X
χ∈ cF× q
χ(a)
X
H∈Mn
Λ(H)χ(H(0))

1  ψ1(tr(H))

=
(qn  1) + (1)nP χχ(a)G(χ,ψ1)n
2(q  1) .
Separating χ = 1 (where (1)nG(1,ψ1)n = (1)n(1)n = 1) gives the first equality of (1), while
orthogonality P χ∈ cF× q χ(a)G(χ,ψ1)n = (q  1) Kln(Fq; a−1) gives the second. Finally, summing
the first equality over a 2 F× q cancels every χ 6= 1, leaving P a∈F× q Wq(n,a) = (q−1)qn 2(q−1) = qn/2.
Characteristic-2 Algebraic Collapse (Theorem 2.1)
Self-reciprocal irred. F (X) of deg 2n, [X n]F = a ̸= 0
⇐⇒ H ∈ Mn(Fq ) irred., H(0) = a−1, Tr(tr(H)) = 1
Linear L-Function: L(u,χ,ψ1) = 1 + G(χ,ψ1) u
([um] = 0 ∀m ≥ 2; |G(χ,ψ1)| = √q for χ ̸= 1)
Wq (n,a) = qn − 1 2(q − 1) + (−1)n 2 Kln(Fq ; a−1)
=⇒ All-n Möbius Nq (n,a) & mod-2v2 (n)+1 / mod-2n towers
Exact Half-Factor Classification D(2) q (n) < 1 2 (Theorem 4.1)
n ≥ 5
n = 4
n = 3
n = 2
q = 2 q = 4 q = 8 q = 16 q ≥ 32
D(2) q (n) < 1 2 unconditionally
∀ n ≥ 3, ∀ q = 2e ≥ 2 (elementary |G| = √q alone)
D = 0 D = 1 2 D = 9 16 D< 1 2 ( 13 32 , 85 256 , ... )
Figure 1: Left: The characteristic-2 algebraic collapse turning self-reciprocal central coeﬀicients
into exact hyper-Kloosterman identities via linear L-functions. Right: Complete exact classifi-
cation of D(2) q (n) < 1/2 across the infinite plane (q = 2e,n  2): only the two quartic points
(q,n) 2 f(4, 2), (8, 2)g fail strict < 1/2 (Theorem 4.1).
4

3 Exact All-n Möbius Inversion and Zero-Exception Existence
For any positive odd integer r, define the linear operator Tr : Z[F× q ] ! Z[F× q ] by
(Trg)(a) :=
X
b∈F× q
br =a
g(b).
Observe that for any two odd integers r1,r2  1,

Tr1 (Tr2 g)

(a) =
X
br1 =a
X
cr2 =b
g(c) =
X
cr1r2 =a
g(c) = (Tr1r2 g)(a),
so r 7! Tr is an exact semigroup homomorphism on odd positive integers. Inverting the divisor
sum in Theorem 2.1(c) yields an exact closed-form formula for Nq(n,a) in every degree 2n,
together with an unconditional zero-exception existence theorem requiring neither Weil bounds
nor finite-field casework.
Theorem 3.1 (All-n Odd-Divisor Möbius Inversion and Zero-Exception Existence). Let q =
2e  2 and n  1.
(a) Exact All-n Closed Formula: For every n  1 and every a 2 F× q ,
Nq(n,a) = 1 2n X r|n
r odd
µ(r)
X
b∈F× q
br =a
 
qn/r  1
q  1 + (1)n/r Kln/r(Fq; b−1)
!
. (2)
In particular:
• (q = 2, Carlitz–Meyn [1, 6]): N2(n, 1) = 1 2n P r|n,r odd µ(r) 2n/r;
• (n = 2, quartics): Nq(2,a) = 1 4  q + 1 + Kl2(Fq; a−1)  ;
• (n = 3, sextics): Nq(3,a) = 1 6  q2 + q + 1  Kl3(Fq; a−1)  2 P b3=a 1Tr(b−1)=1  .
(b) Complete Existence Classification: For every n  1, Nq(n, 0) = 0. At n = 1, Nq(1,a) =
1Tr(a−1)=1 (realizing exactly q/2 values). For every n  2, every q = 2e  2, and every
a 2 F× q ,
Nq(n,a)  1 unconditionally.
At (q,n) = (4, 3), the elementary bound sharpens to N4(3,a)  2, attained with equality at
N4(3, 1) = 2.
Proof. (a) Setting f (d,a) := dNq(d,a), Theorem 2.1(c) reads Wq(n,a) = P r|n,r odd(Trf (n/r, ))(a).
Applying P r1|n,r1 odd µ(r1)Tr1 to both sides and using Tr1 Tr2 = Tr1r2 gives
X
r1|n
r1 odd
µ(r1)

Tr1 Wq(n/r1, )

(a) =
X
s|n
s odd
X
r1|s
µ(r1)

Tsf (n/s, )

(a) = f (n,a) = nNq(n,a).
Substituting (1) yields (2). For q = 2 (a = 1), Kld(F2; 1) = (1)d, so 2d−1 1 + (1)d(1)d = 2d.
At n = 2, r = 1 is the sole odd divisor; at n = 3, r 2 f1, 3g with Wq(1,b) = Nq(1,b) = 1Tr(b−1)=1.
(b) The cases a = 0 and n = 1 follow immediately from Theorem 2.1(a) (since H(Y ) = Y +a−1
is automatically irreducible). For n = 2, Wq(2,a) = 2Nq(2,a); applying jG(χ,ψ1)j = pq to the
q  2 nontrivial characters in (1) gives
2(q  1)  2Nq(2,a)  q2  (q  2)q = 2q > 2(q  1) =) Nq(2,a)  1
5

(quartic_positivity_all_q), without invoking Weil’s bound.
For n  3, every proper divisor d j n with n/d odd satisfies d  bn/3c. Using the non-
negativity of Nq(d,b) and the exact total P b∈F× q Wq(d,b) = qd/2 from Theorem 2.1(c), the total
prime-power remainder Rq(n,a) := Wq(n,a)  nNq(n,a) satisfies
0  Rq(n,a) =
X
d|n,d≤⌊n/3⌋
n/d odd
d
X
bn/d=a
Nq(d,b) 
⌊n/3⌋X
j=1
qj
2 = q

q⌊n/3⌋  1 
2(q  1) (3)
(geom_sum_pow_identity). Combining (1) and (3) with jG(χ,ψ1)jn = qn/2  q⌈n/2⌉ yields
2(q  1) nNq(n,a)  qn  (q  2)q⌈n/2⌉  q  q⌊n/3⌋  1  .
Since dn/2e  n  1 and bn/3c  n  2 for every n  3, the right-hand side is at least qn 
(q  2)qn−1  (qn−1  q) = qn−1 + q > 0 (positivity_n_ge_3_margin, positivity_n_ge_3_all_
q), forcing Nq(n,a)  1 unconditionally. Finally, at (q,n) = (4, 3) where q3/2 = 8, we obtain
18N4(3,a)  64  2  8  4  3 = 36 =) N4(3,a)  2 (sharp_q4_n3_min_2), which is attained at
a = 1 since N4(3, 1) = 2 (cert_exact_F4_n2_n3_counts).
4 Square-Root Equidistribution and Exact Half-Factor Classifi-
cation
Define the characteristic-2 relative equidistribution error around the shifted main term qn 2n(q−1) :
D(2) q (n) := max
a∈F× q


 2n(q  1) Nq(n,a) qn  1 


.
In odd characteristic, Wu and Zhu [7] obtained an Oq(q3n/4) error term and proved relative error
< 1/2 for n  16 (q  5). In characteristic 2, we achieve a full qn/4 improvement and classify the
exact validity of D(2) q (n) < 1/2 across the entire (q = 2e,n  2) plane.
Theorem 4.1 (Square-Root Equidistribution and Complete Classification of D(2) q (n) < 1/2).
Let q = 2e  2 and n  2.
(a) Uniform Square-Root Bound: For every a 2 F× q ,


Nq(n,a)  qn 2n(q  1) 


  q  2 2n(q  1) qn/2 + q  q⌊n/3⌋  1  2n(q  1) , (4)
and combining with Deligne’s bound [3] j Kln(Fq; c)j  nq(n−1)/2 replaces the first term by
1
2n min
q−2
q−1 qn/2, nq(n−1)/2 + 1 q−1  .
(b) Complete Exact If-and-Only-If Classification: Across all pairs (q = 2e,n  2),
D(2) q (n) < 1 2 () (q,n) /2 f(4, 2), (8, 2)g,
where the two sole exceptions have exact values D(2) 4 (2) = 1 2 (attained at a = 1, N4(2, 1) =
2) and D(2) 8 (2) = 9 16 (attained where Kl2(F8; a−1) = 5, N8(2,a) = 1). Consequently,
Nq(n,a) > qn 4n(q−1) for every (q = 2e,n  2) /2 f(4, 2), (8, 2)g and every a 2 F× q .
6

Proof. (a) Immediately from (1) and (3), since jWq(n,a) qn 2(q−1) j  q−2 2(q−1) qn/2 by jG(χ,ψ1)j = pq
and also jWq(n,a)  qn 2(q−1) j = j (−1)n 2 Kln(Fq; a−1)  1 2(q−1) j  n 2 q(n−1)/2 + 1 2(q−1) by Deligne’s
theorem [3].
(b) Case 1: n  3 (all q = 2e  2, zero Weil/Deligne bounds needed). By (4), D(2) q (n) < 1/2
follows from 2

(q  2)qn/2 + q(q⌊n/3⌋  1)  <qn, which we verify in four exhaustive subcases (all
machine-checked in Lean 4):
• q = 2,n  3 (equidist_half_q2_all_n_ge_3): q  2 = 0 and bn/3c  n  2 give 4(2⌊n/3⌋ 
1)  4  2n−2  4 < 2n.
• n = 3,q  4 (taylor_shift_n3_identity, equidist_half_n3_all_q_ge_4): moving 2q(q 
1) to the right and squaring gives 4(q  2)2q3 < (q3  2q(q  1))2, which after factoring out
q2 > 0 and setting q = t + 4 (t  0) is the exact positive-coeﬀicient identity
(q2  2q + 2)2  4q(q  2)2 = t4 + 8t3 + 24t2 + 40t + 36  36 > 0.
• n = 4,q  2 (equidist_half_n4_all_q_ge_2): 2

(q  2)q2 + q(q  1)  = 2q3  2q2  2q <q4.
• n  5,q  4 (equidist_half_n_ge_5_all_q_ge_4): since dn/2e  n  2 and bn/3c  n  3,
we have 2

(q  2)q⌈n/2⌉ + q(q⌊n/3⌋  1)   2(q  1)qn−2  2q < 2qn−1 <qn.
Case 2: n = 2 (quartics, all q = 2e  2). From Theorem 3.1(a), 4(q  1)Nq(2,a)  q2 =
(q  1) Kl2(Fq; a−1)  1, so D(2) q (2) = maxc∈F× q |(q−1) Kl2(Fq ;c)−1| q2 . Direct exact computation (kernel-
verified in Lean 4 by cert_exact_quartic_D_classification_F2_F4_F8_F16, Table 1) gives
D(2) 2 (2) = 0 < 1 2 , D(2) 4 (2) = 8 16 = 1 2 , D(2) 8 (2) = 36 64 = 9 16 > 1 2 , D(2) 16 (2) = 104 256 = 13 32 < 1 2 .
For every q = 2e  16, the classical Carlitz–Weil bound [2, 4] j Kl2(Fq; c)j  2pq gives D(2) q (2) 
2(q−1)√q+1
q2 . The strict inequality 2(q−1)√q+1 q2 < 1 2 is equivalent to 4(q  1)pq < q2  2, i.e.
16q(q  1)2 < (q2  2)2. Substituting q = t + 16 (t  0) yields the exact positive-coeﬀicient
polynomial identity
(q2  2)2  16q(q  1)2 = t4 + 48t3 + 796t2 + 4976t + 6916  6916 > 0
(taylor_shift_quartic_q16_identity, equidist_half_n2_all_q_ge_16). Finally, D(2) q (n) <
1/2 directly implies Nq(n,a) > qn 4n(q−1) (equidist_half_lower_bound).
Table 1: Exact quartic (n = 2) classification of D(2) q (2) over F2,..., F32 (left) and structural
contrast between odd characteristic [7] and characteristic two (right).
Field Fq min / max Nq(2,a) min / max Kl2(Fq; c) Exact D(2) q (2) Status Characteristic Contrast
F2 1/1 1/1 0 < 1/2 Odd q: exceptions up to n = 4 (F3)
F4 1/2 1/3 1/2 Exception Char 2: 0 exceptions for all n  2
F8 1/3 5/3 9/16 Exception Odd q: error Oq(q3n/4), D< 1/2 for n  16
F16 3/6 5/7 13/32 < 1/2 Char 2: error Oq(qn/2/n) (qn/4 sharper)
F32 6/11 9/11 85/256 < 1/2 Char 2: D(2) q (n) < 1/2 () (q,n) /2 f(4, 2), (8, 2)g
5 Universal All-n Hyper-Kloosterman Congruences
Carlitz [2] proved that Kl2(F2e ; c)  1 (mod 4) for every e  2 and c 2 F× 2e . Combining
Theorem 2.1(c) and Theorem 3.1(a) immediately promotes this classical mod-4 law into three
infinite congruence families covering every dimension n  1, where v2(n) denotes the 2-adic
valuation of n.
7

Theorem 5.1 (Universal 2v2(n)+1, Mixed-Parity Mod-2k+1p, and Composite Mod-2n Congru-
ences). Let q = 2e  2 and c 2 F× q .
(a) Universal All-n 2-Adic Congruence: For every integer n  1 with k := v2(n),
(1)n Kln(F2e ; c) + qn  1 q  1  0 (mod 2k+1).
In particular, for every even n  2 (not merely powers of 2) and every e  v2(n) + 1,
Kln(F2e ; c)  1 (mod 2v2(n)+1).
(b) Odd-Prime and Mixed-Parity Towers: For every odd prime p  3,
Klp(F2e ; c)  qp  1 q  1  2  #  b 2 F× q : bp = c−1, Tr(b−1) = 1 	 (mod 2p).
More generally, for every k  1 and every odd prime p  3, the even composite dimension
n = 2kp obeys the exact mod-2k+1p link
Kl2k p(F2e ; c) + q2k p  1 q  1  X
b∈F× q
bp=c−1
 
Kl2k (F2e ; b−1) + q2k  1 q  1 ! (mod 2k+1p).
(c) Universal Composite Mod-2n Congruence: For every integer n  1,
X
r|n
r odd
µ(r)
X
b∈F× q
br =c−1
 
qn/r  1
q  1 + (1)n/r Kln/r(F2e ; b−1)
!
 0 (mod 2n).
Proof. (a) Write n = 2km with m  1 odd. In the divisor sum of Theorem 2.1(c),
Wq(n,c−1) = X
d|n
n/d odd
d
X
bn/d=c−1
Nq(d,b),
every divisor d j n with n/d odd satisfies v2(d) = v2(n) = k, hence 2k j d. Thus Wq(n,c−1) = 2kM
for an integer M 2 Z. Multiplying (1) by 2 gives 2k+1M = qn−1 q−1 + (1)n Kln(F2e ; c), proving
the first congruence (universal_v2_kloosterman_congruence). When n is even (k  1) and
e  k +1, we have 2k+1 j q, so qn−1 q−1 = Pn−1 j=0 qj  1 (mod 2k+1) (geomSum0_mod_eq_one), whence
Kln(F2e ; c)  1 (mod 2k+1) (universal_v2_kloosterman_minus_one).
(b)–(c) Multiplying the exact Möbius inversion identity (2) at a = c−1 by 2n expresses the left-
hand side of (c) as the exact integer 2nNq(n,c−1)  0 (mod 2n). Specializing (c) to n = p (odd
divisors r 2 f1,pg) gives (b)’s odd-prime congruence (odd_prime_kloosterman_congruence);
specializing to n = 2kp (k  1, odd divisors r 2 f1,pg, both n and n/p = 2k even) gives the exact
mod-2k+1p congruence (mixed_parity_2kp_kloosterman_congruence).
6 Machine Verification in Lean 4.36.0 and Exact Pure-Z Python
To guarantee full reproducibility and eliminate arithmetic or sign errors, the algebraic core and
finite-field witnesses are verified by two deterministic, independent artifacts:
8

(1) Standalone zero-dependency Lean 4.36.0 (lean/Char2SelfReciprocal
KloostermanSharp.lean): Compiles cleanly under lean -DwarningAsError=true
with exit code 0, zero sorry, zero Classical.choice, and zero custom axioms across
all 26 exported theorems (Table 2). While the characteristic-2 polynomial bijection,
Euler-product L-function identity, and Carlitz–Weil/Deligne bounds are proved in prose
above (and checked exhaustively in Python), all pure-integer positivity bounds, shifted
Taylor polynomials (n = 3 at q = t + 4 and n = 2 at q = t + 16), all-n 2v2(n)+1 / odd-prime
/ mixed-parity congruence deductions, and exact executable F2, F4, F8, F16 certifications are
kernel-verified in Lean 4.
(2) AST-audited zero-float Python verifier (src/verify_char2_self_reciprocal_
sharp.py): Pure standard library using only exact integers and fractions.Fraction, with
automated AST audit confirming float_consts = 0, float_calls = 0, and div_ops = 0.
Running pytest tests/test_char2_self_reciprocal_sharp.py passes 4/4 tests (12 full
polynomial-bijection families, 72 exact Wq and 72 direct Möbius Nq identities, 57 integer au-
tocorrelations, 912 universal 2v2(n)+1 and 912 composite mod-2n congruences across F2..F32
for all n = 1..16, 228 mixed-parity congruences, and 176 equidistribution pairs plus ex-
act D(2) q (2)), sealed in data/char2_self_reciprocal_sharp_certs.json with canonical
SHA-256 digest
25395ffb942f1dddb3a3b627508b7eff360eeb754e20db8bc29a8670e41aa049.
Table 2: Summary of the 26 machine-checked theorems in lean/Char2SelfReciprocal
KloostermanSharp.lean (lean -DwarningAsError=true, exit 0, zero sorry, zero
Classical.choice).
Lean Theorem Group (Count) Mathematical Content Certified Axioms Used
Part I: Positivity (5 theorems) quartic_positivity_all_q, geom_sum_pow_identity, positivity_n_ge_3_margin, [propext, Quot.sound]
positivity_n_ge_3_all_q, sharp_q4_n3_min_2 (N4(3,a)  2)
Part II: D(2) q (n) < 1 2 (8 theorems) taylor_shift_n3_identity, equidist_half_n3_all_q_ge_4, equidist_half_n4_all_q_ge_2, [propext, Quot.sound]
equidist_half_n_ge_5_all_q_ge_4, equidist_half_q2_all_n_ge_3, equidist_half_lower_bound,
taylor_shift_quartic_q16_identity, equidist_half_n2_all_q_ge_16 (q  16)
Part III: Congruences (7 theorems) universal_v2_kloosterman_congruence, geomSum0_mod_eq_one ([propext]), [propext] /
universal_v2_kloosterman_minus_one, pow2_kloosterman_congruence, pow2_kloosterman_minus_one, [propext, Quot.sound]
odd_prime_kloosterman_congruence, mixed_parity_2kp_kloosterman_congruence ([propext])
Part IV: F2e Certificates (6 theorems) cert_autocorr_F2_F4_F8_F16, cert_pow2_congruences_F4_F8_F16, [propext] only
cert_odd_prime_congruences_F4_F8_F16, cert_exact_F4_n2_n3_counts,
cert_exact_quartic_D_classification_F2_F4_F8_F16, cert_mixed_n6_mod12_and_v2_F4_F8_F16
7 Open Frontier
Two natural questions arise beyond Theorems 2.1–5.1:
(i) Simultaneous central and sub-central coeﬀicients in characteristic 2: Prescrib-
ing both the central coeﬀicient a = [Xn]F and the adjacent symmetric coeﬀicient bn−1 =
[Xn−1]F = [Xn+1]F fixes both H(0) and tr(H) completely (rather than only Tr(tr(H))),
leading to Kloosterman-type twists with higher-degree Artin–Schreier L-functions.
(ii) Sharp 2-adic valuations of Kln(F2e ; c) + 1: Theorem 5.1(a) guarantees v2(Kln(F2e ; c) +
1)  v2(n) + 1 for all even n and e  v2(n) + 1; determining the exact 2-adic valuation
distribution as a function of Tr(c) and v2(n) remains open for n  4.
References
[1] Leonard Carlitz. Some theorems on irreducible reciprocal polynomials over a finite field.
Journal für die reine und angewandte Mathematik, 227:212–220, 1967.
9

[2] Leonard Carlitz. Kloosterman sums and finite field extensions. Acta Arithmetica, 16(2):179–
193, 1969.
[3] Pierre Deligne. Applications de la formule des traces aux sommes trigonométriques. In
Cohomologie Étale (SGA 4 1 2 ), volume 569 of Lecture Notes in Mathematics, pages 168–232.
Springer, Berlin, 1977.
[4] Gilles Lachaud and Jacques Wolfmann. The weights of the orthogonals of the extended
quadratic binary Goppa codes. IEEE Transactions on Information Theory, 36(3):686–692,
1990.
[5] Rudolf Lidl and Harald Niederreiter. Finite Fields, volume 20 of Encyclopedia of Mathematics
and its Applications. Cambridge University Press, Cambridge, 2nd edition, 1997.
[6] Helmut Meyn. On the construction of irreducible self-reciprocal polynomials over finite fields.
Applicable Algebra in Engineering, Communication and Computing, 1(1):43–53, 1990.
[7] Hongfeng Wu and Li Zhu. Central coeﬀicients of self-reciprocal irreducible polynomials over
finite fields of odd order. arXiv:2611.37758v1 [math.NT], 2026.
10
