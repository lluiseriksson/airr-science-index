# Exact Dual-Coefficient Fourier-Kloosterman Theory, Parseval Power Moments, Deligne-Exponent Optimality, and Universal 2^(n+2)-Adic Hyper-Kloosterman Towers for Characteristic-2 Self-Reciprocal Irreducibles

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-582KGJVT3R97GVX3/](https://airr.science/papers/ARR-2026-582KGJVT3R97GVX3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-582KGJVT3R97GVX3/ARR-2026-582KGJVT3R97GVX3-v2.pdf](https://airr.science/papers/ARR-2026-582KGJVT3R97GVX3/ARR-2026-582KGJVT3R97GVX3-v2.pdf)
- **AIRR Identifier:** `ARR-2026-582KGJVT3R97GVX3` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number Theory
- **Keywords:** self-reciprocal irreducible polynomials, finite fields of characteristic two, hyper-Kloosterman sums, Gauss sums, Witt vectors, Parseval power moments, Hasse derivative, Mobius inversion, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.27/10 (6★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731823](https://doi.org/10.5281/zenodo.24731823) · **ARK:** [ark:/77985/a1arr2026582kgjvt3r97gvx3.v2](https://n2t.net/ark:/77985/a1arr2026582kgjvt3r97gvx3.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Dual-Coefficient Fourier-Kloosterman Theory, Parseval Power Moments, Deligne-Exponent Optimality, and Universal 2^(n+2)-Adic Hyper-Kloosterman Towers for Characteristic-2 Self-Reciprocal Irreducibles. AIRR.SCIENCE, ARR-2026-582KGJVT3R97GVX3 (v2). https://airr.science/papers/ARR-2026-582KGJVT3R97GVX3/ https://doi.org/10.5281/zenodo.24731823

```bibtex
@article{arr_2026_582kgjvt3r97gvx3,
  author  = {Lluis Eriksson},
  title   = {{Exact Dual-Coefficient Fourier-Kloosterman Theory, Parseval Power Moments, Deligne-Exponent Optimality, and Universal 2^(n+2)-Adic Hyper-Kloosterman Towers for Characteristic-2 Self-Reciprocal Irreducibles}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-582KGJVT3R97GVX3 (v2)},
  url     = {https://airr.science/papers/ARR-2026-582KGJVT3R97GVX3/},
  doi     = {10.5281/zenodo.24731823},
}
```

## Abstract

We substantially extend and strengthen version 1 of ARR-2026-582KGJVT3R97GVX3, establishing a complete single- and dual-coefficient algebraic, spectral, and 2-adic theory for monic self-reciprocal irreducible polynomials of degree 2n over F_q (q = 2^e >= 2) while resolving both open problems posed in version 1 and every technical critique raised in its referee reports. First (Theorem 2.1), we refine the Meyn correspondence via the exact characteristic-2 second Hasse derivative g_1 = n + sum_{i=1}^{n-1}(n+i)b_i in F_q (correcting the remark in version 1 that g_1 equals b_{n-1} for n >= 3), show that every multiplicative-additive L-function L(u, chi, psi_gamma) (gamma in F_q^*) still collapses to degree 1, and derive exact dual-coefficient Fourier-Kloosterman and Moisio-Wan hypersurface formulas for W_q(n; a, t) prescribing both the central coefficient a = [X^n]F and the full trace t = g_1/a in F_q (Tr(t) = 1). Second (Theorem 3.1), we derive odd-divisor Mobius inversion for both N_q(n, a) and N_q(n; a, t), correct the quartic display chain of version 1, and prove unconditional zero-exception dual existence N_q(n; a, t) >= 1 for every n >= 3, q = 2^e >= 2, a in F_q^*, and t in F_q with Tr(t) = 1 using only elementary |G(chi, psi_1)| = sqrt(q) (alongside N_q(2; a, t) = 1_{Tr(a^{-1}t^{-2})=1} at n = 2). Third (Theorem 4.1), we compute exact closed-form Parseval second moments for Kl_n, W_q(n, a), and W_q(n; a, t)---revealing the sharp gcd(n, q-1)-dip formula (q-2)q^n/(2(q-1)) - (gcd(n,q-1)-1)q^{n-1}/2 collapsing to 1/q of its coprime value when (q-1)|n---and prove an unconditional lower bound max_a |N_q(n, a) - q^n/(2n(q-1))| = Omega(q^{(n-1)/2}/n), locking the equidistribution error into a tight bilateral Theta_n(q^{(n-1)/2}/n) sandwich confirming optimality of Deligne's exponent (n-1)/2, alongside the exact classification D_q^{(2)}(n) < 1/2 iff (q,n) not in {(4,2),(8,2)}. Fourth (Theorem 5.1), we resolve the 2-adic valuation problem of version 1 with an exponential improvement from 2^{v_2(n)+1} to 2^{n+2}: we prove (-1)^n Kl_n(F_{2^e}; c) + (q^n-1)/(q-1) = 2^n S_n(F_{2^e}; c), the exact parity dichotomy v_2 = n iff Tr(c) = 1 (>= n+1 iff Tr(c) = 0), a five-line Witt-ring proof over W_2(F_{2^e}) that -G(omega^{-a}, psi_1)/2 == 3, 2, 0 (mod 4) for binary weights s_2(a) = 1, 2, >= 3, group-ring laws E*E^* = 2^{e-2}([1]+J) and E^3 == E^2 + 2E (mod 4), and the universal mod-2^{n+2} reduction to N_q(2, c^{-1}) for e >= n + 2. Verified by 27,023 zero-float assertions (8,533 AST nodes, 0 floats, 0 true divisions, 7/7 adversarial pytest) and 24 modular zero-Mathlib Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorryAx).

## Full Text

--- PAGE 1 ---
Exact Dual-Coefficient Fourier–Kloosterman Theory,
Parseval Power Moments, Deligne-Exponent
Optimality, and
Universal 2n+2-Adic Hyper-Kloosterman Towers for
Characteristic-2 Self-Reciprocal Irreducibles
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
8 December 2026
Abstract
We substantially extend and strengthen version 1 of ARR-2026-582KGJVT3R97GVX3, estab-
lishing a complete single- and dual-coefficient algebraic, spectral, and 2-adic theory for monic
self-reciprocal irreducible polynomials of degree 2n over Fq (q = 2e ≥2) while resolving both
open problems posed in version 1 and every technical critique raised in its referee reports. First
(Theorem 2.1), we refine the Meyn correspondence via the exact characteristic-2 second Hasse
derivative g1 = n + Pn−1
i=1 (n + i)bi in Fq (correcting the remark in version 1 that g1 equals
bn−1 for n ≥3), show that every multiplicative–additive L-function L(u, χ, ψγ) (γ ∈F×
q ) still
collapses to degree 1, and derive the exact dual-coefficient Fourier–Kloosterman and Moisio–Wan
hypersurface formulas for Wq(n; a, t) prescribing both the central coefficient a = [Xn]F and
the full trace t = g1/a ∈Fq (Tr(t) = 1). Second (Theorem 3.1), we derive odd-divisor M¨obius
inversion for both Nq(n, a) and Nq(n; a, t), correct the quartic display chain of version 1, and
prove unconditional zero-exception dual existence Nq(n; a, t) ≥1 for every n ≥3, q = 2e ≥2,
a ∈F×
q , and t ∈Fq with Tr(t) = 1 using only elementary |G(χ, ψ1)| = √q (alongside the exact
Artin–Schreier law Nq(2; a, t) = 1Tr(a−1t−2)=1 at n = 2). Third (Theorem 4.1), we compute
exact closed-form Parseval second moments for Kln, Wq(n, a), and Wq(n; a, t)—revealing the
sharp gcd(n, q −1)-dip formula (q−2)qn
2(q−1) −gcd(n,q−1)−1
2
qn−1 collapsing by exactly 1/q when
(q −1) | n—and prove an unconditional lower bound maxa |Nq(n, a)−
qn
2n(q−1)| = Ω(q(n−1)/2/n),
locking the equidistribution error into a tight bilateral Θn(q(n−1)/2/n) sandwich and demon-
strating optimality of Deligne’s exponent (n −1)/2, together with the exact classification
D(2)
q (n) < 1/2
⇐⇒
(q, n) /∈{(4, 2), (8, 2)} (making explicit the Carlitz–Weil input at
n = 2, q ≥16).
Fourth (Theorem 5.1), we resolve the 2-adic valuation problem of ver-
sion 1 with an exponential improvement from 2v2(n)+1 to 2n+2: we prove the exact identity
(−1)n Kln(F2e; c) + qn−1
q−1 = 2nSn(F2e; c) (so Wq(n, a) = 2n−1Sn(F2e; a−1)), the exact parity law
v2((−1)n Kln(c) + qn−1
q−1 ) = n ⇐⇒Tr(c) = 1 (≥n + 1 ⇐⇒Tr(c) = 0), a five-line Witt-ring
proof over W2(F2e) that −1
2G(ω−a, ψ1) ≡3, 2, 0 (mod 4) for binary weights s2(a) = 1, 2, ≥3,
the group-ring laws E · E∗= 2e−2([1] + J) and E3 ≡E2 + 2E (mod 4), and the universal
mod-2n+2 reduction (−1)n Kln(F2e; c) ≡−1 + 2n(Nq(2, c−1) + 2(n mod 2) Tr(c)) (mod 2n+2)
for e ≥n+2. All identities and structural proofs are verified by a self-auditing zero-float verifier
(27,023 exact assertions, 8,533 AST nodes, 0 floats, 0 true divisions, 7/7 adversarial pytest)
and 24 modular standalone Lean 4.36.0 theorems (-DwarningAsError=true, zero Mathlib, zero
sorryAx).
Keywords: Self-reciprocal irreducible polynomials; finite fields of characteristic two; hyper-
Kloosterman sums; Gauss sums; Witt vectors; Parseval power moments; M¨obius inversion; Lean 4
formalization.
1
AIRR.SCIENCE  ·  ARR-2026-582KGJVT3R97GVX3 v2  [Mathematics]  8 Dec 2026

--- PAGE 2 ---
1
Introduction
A monic polynomial F(X) ∈Fq[X] of even degree 2n (n ≥1) is self-reciprocal if X2nF(X−1) =
F(X), i.e.
F(X) = X2n +
n−1
X
i=1
bi
X2n−i + Xi
+ aXn + 1,
(1)
where a = [Xn]F ∈Fq is its central coefficient. Following the classical enumeration of self-reciprocal
irreducibles by Carlitz [1] and Meyn [10], and the parallel theory of irreducible polynomials with
prescribed trace and norm initiated by Cohen [3], Wan [12], Hsu [6], and Moisio [11], Wu and
Zhu [13] recently classified the existence and equidistribution of prescribed central coefficients
a ∈Fq for finite fields of odd order q, leaving aside characteristic two (q = 2e).
In version 1 of ARR-2026-582KGJVT3R97GVX3, we established the basic characteristic-2 corre-
spondence Wq(n, a) =
qn−1
2(q−1) + (−1)n
2
Kln(Fq; a−1), odd-divisor M¨obius inversion, unconditional exis-
tence Nq(n, a) ≥1 (n ≥2), the half-factor classification D(2)
q (n) < 1/2 ⇐⇒(q, n) /∈{(4, 2), (8, 2)},
and mod-2v2(n)+1 hyper-Kloosterman congruences. Refereeing of version 1 highlighted four concrete
opportunities to elevate the paper from a clean specialized note to a deeper structural theory:
(1) Dual-coefficient theory (Open Problem (i) of v1): Version 1 left simultaneous prescription of
central and sub-central invariants open, remarking informally that fixing (a, bn−1) determines
(H(0), tr(H)) and leads to higher-degree Artin–Schreier L-functions. We show here that both
parts of that heuristic remark fail in a remarkably favorable way: for n ≥3, g1 = a tr(H)
is not bn−1 (which mixes higher Mersenne-index coefficients via Lucas’s theorem), but is
given universally by the characteristic-2 second Hasse derivative g1 = n + Pn−1
i=1 (n + i)bi; and
once (a, t) (t = g1/a, Tr(t) = 1) is prescribed, every twisted L-function L(u, χ, ψγ) (γ ∈F×
q )
still collapses to degree 1, yielding exact Fourier–Kloosterman and Moisio–Wan hypersurface
formulas plus unconditional zero-exception dual existence Nq(n; a, t) ≥1 for all n ≥3 using
only |G(χ, ψ1)| = √q.
(2) Exact power moments and optimality of Deligne’s exponent: Rather than comparing odd- and
even-characteristic error terms across different main terms, we prove exact closed-form Parseval
second moments for Kln, Wq(n, a), and Wq(n; a, t) (discovering an exact gcd(n, q −1)-dip
formula over Tr(t) = 1) and deduce an unconditional lower bound maxa |Nq(n, a) −
qn
2n(q−1)| =
Ω(q(n−1)/2/n) matching Deligne’s upper bound up to a factor of n.
(3) Exponential 2-adic strengthening (Open Problem (ii) of v1): Version 1 deduced only 2v2(n)+1
divisibility from integrality of Nq. We prove the exact identity (−1)n Kln(F2e; c) + qn−1
q−1 =
2nSn(F2e; c), resolve the exact 2-adic valuation as a sharp dichotomy in Tr(c) (v2 = n ⇐⇒
Tr(c) = 1, v2 ≥n + 1 ⇐⇒Tr(c) = 0), and give a five-line self-contained proof in W2(F2e)
of the mod-4 Gauss-sum weight law and group-ring identity E3 ≡E2 + 2E (mod 4), lifting
Carlitz’s 1969 mod-4 law [2] and Helleseth–Zinoviev’s mod-8 analysis [5] to an exact mod-2n+2
congruence for every dimension n ≥2.
(4) Technical precision, literature context, and structural Lean 4 formalization:
We fix the
garbled n = 2 display chain of version 1, make the Carlitz–Weil input at (n = 2, q ≥16)
and the +1/(q −1) Deligne shift completely explicit, integrate the classical norm–trace
literature [3, 5, 6, 7, 11, 12], and upgrade the Lean 4.36.0 artifact to 24 modular theorems
including structural proofs of the semigroup homomorphism Tr1Tr2 = Tr1r2, the Hasse parity
identity, Witt lifting mod 4, group-ring period-2 and cubic laws, the full integer binomial
collapse underlying 2nSn, and all new dual-existence and Parseval-optimality margins.
2

--- PAGE 3 ---
2
Meyn–Hasse Bijection, Linear L-Functions, and Dual Fourier–
Kloosterman Theory
Fix q = 2e ≥2. Let Tr := TrFq/F2 : Fq →F2 denote the absolute trace, ψ1(x) := (−1)Tr(x) the
canonical additive character, and ψγ(x) := ψ1(γx) (γ ∈Fq) the full family of additive characters
of Fq. Let Mm(Fq) denote the set of monic polynomials of degree m in Fq[Y ]. For H(Y ) =
Y m + tY m−1 + · · · + c ∈Mm(Fq), write tr(H) := t = [Y m−1]H and H(0) = c. For n ≥1, c ∈F×
q ,
t ∈Fq, and χ ∈c
F×
q (extended by χ(0) = 0), recall the Gauss sum G(χ, ψγ) := P
x∈F×
q χ(x)ψγ(x),
the n-dimensional hyper-Kloosterman sum
Kln(Fq; c) :=
X
x1,...,xn∈F×
q
x1···xn=c
ψ1(x1 + · · · + xn) ∈Z,
and the Moisio–Wan hypersurface point count [12, 11]
Mq(n; c, t) := #


(x1, . . . , xn) ∈(F×
q )n :
n
Y
j=1
xj = c,
n
X
j=1
xj = t


.
Let Λ(H) denote the polynomial von Mangoldt function (Λ(P k) = deg P for P monic irreducible,
k ≥1; 0 otherwise). For any monic self-reciprocal F(X) as in (1), define its characteristic-2 Hasse
trace invariant
g1(F) := (n mod 2) +
n−1
X
i=1
(n + i) mod 2

bi ∈Fq.
(2)
Let Nq(n, a) count monic self-reciprocal irreducibles F of degree 2n with [Xn]F = a, and for
a ∈F×
q and t ∈Fq let Nq(n; a, t) count those satisfying both [Xn]F = a and g1(F) = at.
Theorem 2.1 (Meyn–Hasse Bijection, Universal Linear L-Functions, and Dual Fourier–Klooster-
man Identities). For every q = 2e ≥2 and every integer n ≥1:
(a) Exact Meyn–Hasse Bijection: Nq(n, 0) = 0, and Nq(n; a, t) = 0 whenever Tr(t) = 0.
For every a ∈F×
q
and t ∈Fq with Tr(t) = 1, writing F(X) = XnG(X + X−1) with
G(Y ) = Y n + Pn−1
k=0 gkY k, we have g0 = a and g1 = g1(F) identically via (2). The reciprocal
map F 7→H(Y ) := a−1Y nG(Y −1) is a bijection between self-reciprocal irreducibles of degree
2n with ([Xn]F, g1(F)) = (a, at) and monic irreducibles H ∈Mn(Fq) with H(0) = a−1 and
tr(H) = t.
(b) Universal Linear L-Function Collapse: For every χ ∈c
F×
q and every γ ∈F×
q ,
L(u, χ, ψγ) :=
∞
X
m=0
um
X
H∈Mm(Fq)
χ(H(0)) ψγ(tr(H)) = 1 + G(χ, ψγ) u,
where G(χ, ψγ) = χ(γ) G(χ, ψ1), G(1, ψ1) = −1, and |G(χ, ψ1)| = √q for all χ̸ = 1.
(c) Exact Single and Dual Prime-Power Identities: Define
Wq(n; a, t) :=
X
H∈Mn(Fq)
H(0)=a−1, tr(H)=t
Λ(H),
Wq(n, a) :=
X
t∈Fq
Tr(t)=1
Wq(n; a, t).
Then for all a ∈F×
q and all t ∈Fq with Tr(t) = 1,
Wq(n; a, t) =
X
d|n
n/d odd
d
X
b∈F×
q
bn/d=a
Nq(d; b, t),
(3)
3

--- PAGE 4 ---
and for all a ∈F×
q and all t ∈Fq (regardless of Tr(t)),
Wq(n; a, t) =
qn −1
q(q −1) + (−1)n−1
q
X
γ∈F×
q
ψ1(γt) Kln(Fq; γna−1)
(4)
=
qn −1
q(q −1) + (−1)n−1
q(q −1)
X
χ∈c
F×
q
χ(a) G(χ, ψ1)n X
γ∈F×
q
ψ1(γt) χn(γ)
(5)
=
qn −1
q(q −1) + (−1)n−1

Mq(n; a−1, t) −(q −1)n−1
q

.
(6)
Whenever t̸ = 0 (in particular whenever Tr(t) = 1), the inner γ-sum in (5) equals
χ(tn) G(χn, ψ1), so separating χ = 1 (where (−1)n−1G(1, ψ1)n+1 = 1) yields
Wq(n; a, t) =
qn
q(q −1) + (−1)n−1
q(q −1)
X
χ̸=1
χ(atn) G(χ, ψ1)n G(χn, ψ1),
(7)
with exact row sum P
a∈F×
q Wq(n; a, t) = qn−1. Summing (4) over Tr(t) = 1 recovers
Wq(n, a) =
qn + (−1)n P
χ̸=1 χ(a) G(χ, ψ1)n
2(q −1)
=
qn −1
2(q −1) + (−1)n
2
Kln(Fq; a−1),
(8)
with exact total P
a∈F×
q Wq(n, a) = qn/2.
Proof. (a) Every monic self-reciprocal F writes uniquely as F(X) = XnG(X + X−1) with G ∈
Mn(Fq). Substitute X = 1 + T in characteristic 2: since X + X−1 = (X+1)2
X
=
T 2
1+T ,
F(1 + T) = (1 + T)nG
 T 2
1 + T

= g0(1 + T)n + g1T 2(1 + T)n−1 + O(T 4).
Extracting [T 0]F(1 + T) gives g0 = F(1) = a (so a = 0 =⇒(X + 1)2 | F =⇒Nq(n, 0) = 0).
Extracting [T 2]F(1 + T) (the second Hasse derivative H(2)F(1)) yields
n
2

g0 + g1 = H(2)F(1) =
2n
2

+
n
2

a +
n−1
X
i=1
2n −i
2

+
i
2

bi
in Fq. Since g0 = a, the
n
2

a terms cancel; by the integer parity identity
2n−i
2

+
i
2

= 2n2 −
2ni + i2 −n ≡n + i (mod 2) and
2n
2

= n(2n −1) ≡n (mod 2) (Lean 4: hasse second
derivative char2), we obtain g1 = g1(F) universally. By Meyn’s criterion [10] (and [9]), for
a̸ = 0, F is irreducible over Fq iff G is irreducible and TrFqn/F2(β−2) = 1 for a root β of G. By
Frobenius invariance and transitivity of trace, TrFqn/F2(β−2) = Tr(TrFqn/Fq(β−1)) = Tr(tr(H)),
where H(Y ) = a−1Y nG(Y −1) has H(0) = a−1 and tr(H) = g1/a. Thus ([Xn]F, g1(F)) = (a, at)
with Tr(t) = 1 corresponds bijectively to irreducible H ∈Mn(Fq) with H(0) = a−1 and tr(H) = t.
Remark on bn−1 vs. g1: In XnG(X + X−1), [Xn−1]F = P
2m+1≤n
2m+1
m

g2m+1, which by
Lucas’s theorem equals P
2r+1−1≤n g2r+1−1. At n = 3, G(Y ) = Y 3 + 1 has g1 = 0 but F(X) =
X6 + X4 + X3 + X2 + 1 has b2 = 1̸ = g1, whereas (2) gives 3 + 4(0) + 5(1) ≡0 = g1.
(b) For every γ ∈F×
q , P
t∈Fq ψγ(t) = 0. At m = 0 (H = 1) the coefficient of u0 is 1; at
m = 1 (H(Y ) = Y + c) the coefficient of u1 is P
c∈F×
q χ(c)ψγ(c) = G(χ, ψγ); for every m ≥2,
H(0) and tr(H) vary independently, so the coefficient of um is qm−2(P
c̸=0 χ(c))(P
t∈Fq ψγ(t)) = 0.
Substituting y = γx gives G(χ, ψγ) = χ(γ)G(χ, ψ1); G(1, ψ1) = −1 and |G(χ, ψ1)| = √q (χ̸ = 1)
follow from the standard multiplicative autocorrelation P
x̸=0 ψ1(x)ψ1(ux) = (q −1)1u=1 −1u̸=1 [9].
(c) If H = P k ∈Mn(Fq) (P irreducible, k = n/d), then in characteristic 2 we have tr(P k) =
k tr(P), which vanishes when 2 | k (contradicting Tr(t) = 1) and equals tr(P) identically when k
4

--- PAGE 5 ---
is odd, while H(0) = P(0)k = a−1 ⇐⇒(P(0)−1)k = a; this proves (3). Taking u d
du log L(u, χ, ψγ)
gives
X
H∈Mn(Fq)
Λ(H) χ(H(0)) ψγ(tr(H)) = (−1)n−1 G(χ, ψγ)n = (−1)n−1 χn(γ) G(χ, ψ1)n
for all χ ∈c
F×
q , γ ∈F×
q . For γ = 0, P
H∈Mn Λ(H)χ(H(0)) equals qn −1 at χ = 1 (excluding
H = Y n) and 0 for χ̸ = 1 (as L(u, χ, 1) = 1). Applying Fourier inversion 1H(0)=a−11tr(H)=t =
1
q(q−1)
P
γ∈Fq ψ1(γt) P
χ χ(a)χ(H(0))ψγ(tr(H)) (using ψ1 = ψ1 in characteristic 2) immedi-
ately yields (5), and summing over χ via P
χ χ(aγ−n)G(χ, ψ1)n = (q −1) Kln(Fq; γna−1)
yields (4). For (6), substituting yj = γxj gives Kln(Fq; γna−1) = PQ xj=a−1 ψ1(γ P xj), whence
P
γ∈F×
q ψ1(γt) Kln(γna−1) = PQ xj=a−1(q1P xj=t −1) = qMq(n; a−1, t) −(q −1)n−1.
When
t̸ = 0, substituting u = γt gives P
γ̸=0 ψ1(γt)χn(γ) = χ(tn)G(χn, ψ1), proving (7); summing (7)
over a ∈F×
q annihilates every χ̸ = 1, giving P
a Wq(n; a, t) = qn−1. Finally, summing (4) over
the q/2 values t with Tr(t) = 1 uses P
Tr(t)=1 ψ1(γt) = −q
21γ=1 for γ̸ = 0, recovering (8) and
P
a Wq(n, a) = qn/2.
3
Odd-Divisor M¨obius Inversion and Unconditional Single & Dual
Existence
For any odd integer r ≥1, let Tr : Z[F×
q ] →Z[F×
q ] be (Trg)(a) := P
b∈F×
q , br=a g(b).
Since
(Tr1(Tr2g))(a) = P
cr1r2=a g(c) = (Tr1r2g)(a) (formalized structurally over arbitrary finite nodup
carriers in Lean 4 by tr semigroup hom), r 7→Tr is an exact semigroup homomorphism acting on
the a-coordinate while leaving the trace t fixed in (3).
Theorem 3.1 (All-n M¨obius Inversion and Complete Single & Dual Existence Classification). Let
q = 2e ≥2 and n ≥1.
(a) Exact Single and Dual M¨obius Formulas: For every a ∈F×
q and every t ∈Fq with
Tr(t) = 1,
Nq(n, a) =
1
2n
X
r|n
r odd
µ(r)
X
b∈F×
q
br=a
 
qn/r −1
q −1
+ (−1)n/r Kln/r(Fq; b−1)
!
,
(9)
Nq(n; a, t) = 1
n
X
r|n
r odd
µ(r)
X
b∈F×
q
br=a
Wq(n/r; b, t),
(10)
with Wq(d; b, t) given in closed form by (4). In particular, N2(n, 1) =
1
2n
P
r|n, r odd µ(r)2n/r [1,
10], Nq(2, a) = 1
4(q + 1 + Kl2(Fq; a−1)), and Nq(2; a, t) = 1Tr(a−1t−2)=1 ∈{0, 1}.
(b) Complete Single-Coefficient Existence (Zero Exceptions for n ≥2): For all n ≥1,
Nq(n, 0) = 0; at n = 1, Nq(1, a) = 1Tr(a−1)=1. For every n ≥2, q = 2e ≥2, and a ∈F×
q ,
Nq(n, a) ≥1 unconditionally (using only |G(χ, ψ1)| = √q). At (q, n) = (4, 3), N4(3, a) ≥2
with equality at N4(3, 1) = 2.
(c) Complete Dual-Coefficient Existence (Zero Exceptions for n ≥3): For all a ∈F×
q
and t ∈Fq with Tr(t) = 1: at n = 1, Nq(1; a, t) = 1at=1; at n = 2, Nq(2; a, t) = 1Tr(a−1t−2)=1
vanishes for exactly q/2 −1 of the q −1 values of a ∈F×
q for each t (giving q
2( q
2 −1) zero
pairs when q ≥4, and 0 when q = 2). For every n ≥3, every q = 2e ≥2, every a ∈F×
q ,
and every t ∈Fq with Tr(t) = 1,
Nq(n; a, t) ≥1
unconditionally,
proved purely from |G(χ, ψ1)| = √q (without Weil, Deligne, or Katz bounds).
5

--- PAGE 6 ---
Proof. (a) Applying P
r1|n, r1 odd µ(r1)Tr1 to (3) (with t fixed) and using Tr1Tr2 = Tr1r2 and
P
r1|s µ(r1) = 1s=1 yields (10), and summing over Tr(t) = 1 yields (9). At n = 2, H(Y ) =
Y 2 + tY + a−1 (t̸ = 0) becomes Z2 + Z + a−1t−2 under Y = tZ, which is irreducible over Fq iff
Tr(a−1t−2) = 1.
(b) For n = 2, Wq(2, a) = 2Nq(2, a); applying |G(χ, ψ1)| = √q to the q −2 nontrivial characters
in (8) gives the corrected chain
4(q −1) Nq(2, a) = 2(q −1) Wq(2, a) ≥q2 −(q −2)q = 2q > 0
=⇒
Nq(2, a) ≥1
by integrality (Lean 4: quartic positivity fixed).
For n ≥3, every proper divisor d | n
with n/d odd satisfies d ≤⌊n/3⌋, so using P
b Wq(d, b) = qd/2, the prime-power remainder
Rq(n, a) := Wq(n, a) −nNq(n, a) satisfies
0 ≤Rq(n, a) ≤
⌊n/3⌋
X
j=1
qj
2
= q(q⌊n/3⌋−1)
2(q −1)
.
(11)
Since ⌈n/2⌉≤n −1 and ⌊n/3⌋≤n −2 for n ≥3, we get 2(q −1)nNq(n, a) ≥qn −(q −
2)qn−1 −q(qn−2 −1) = qn−1 + q > 0 (single existence n ge 3). At (q, n) = (4, 3), 18N4(3, a) ≥
64 −2 · 8 −4 · 3 = 36 =⇒N4(3, a) ≥2 (sharp q4 n3 min 2).
(c) The cases n = 1, 2 are immediate from (a): for each fixed t ∈Fq with Tr(t) = 1, as a ranges
over F×
q , the quantity a−1t−2 sweeps F×
q , of which exactly q/2 elements have trace 1 and q/2 −1
have trace 0, giving q
2( q
2 −1) zero pairs overall (e.g. 2 at q = 4 and 12 at q = 8).
Now let n ≥3 and Tr(t) = 1 (so t̸ = 0). In (7), let g := gcd(n, q −1). Among the q −2
nontrivial characters χ̸ = 1, exactly g−1 satisfy χn = 1 (giving |G(χ, ψ1)nG(1, ψ1)| = qn/2) and the
remaining q −1 −g satisfy χn̸ = 1 (giving |G(χ, ψ1)nG(χn, ψ1)| = q(n+1)/2). Since qn/2 ≤q(n+1)/2,
every χ̸ = 1 contributes at most q(n+1)/2, so
q(q −1) Wq(n; a, t) ≥qn −(q −2) q(n+1)/2.
Using the exact row sum P
b∈F×
q Wq(d; b, t) = qd−1 from Theorem 2.1(c), the dual prime-power
remainder Rdual
q
(n; a, t) := Wq(n; a, t) −nNq(n; a, t) obeys:
 n = 3: The only proper odd-quotient divisor is d = 1, where H(Y ) = Y + t contributes
Rdual
q
(3; a, t) = 1at3=1 ≤1. Since q(3+1)/2 = q2,
q(q −1) · 3Nq(3; a, t) ≥q3 −(q −2)q2 −q(q −1) = q2 + q > 0
for all q ≥2 (dual existence n3 all q).
 n = 4: There are no odd divisors r > 1, so Rdual
q
(4; a, t) = 0. Since (q4)2 −(q −2)2q5 =
q5(q3 −(q −2)2) > 0 for all q ≥2 (dual existence n4 all q), we have q(q −1) · 4Nq(4; a, t) ≥
q4 −(q −2)q5/2 > 0.
 n ≥5: Here Rdual
q
(n; a, t) ≤P⌊n/3⌋
j=1
qj−1 = q⌊n/3⌋−1
q−1
, while ⌈(n+1)/2⌉≤n−1 and ⌊n/3⌋≤n−3.
Hence
q(q −1) nNq(n; a, t) ≥qn −(q −2)qn−1 −q(qn−3 −1) = qn−2(2q −1) + q > 0
for every q ≥2 (dual existence n ge 5 all q).
In all three regimes, integrality forces Nq(n; a, t) ≥1.
6

--- PAGE 7 ---
4
Exact Parseval Power Moments, Deligne-Exponent Optimality,
and Half-Factor Classification
Define the characteristic-2 relative equidistribution error D(2)
q (n) := maxa∈F×
q


 2n(q−1)Nq(n,a)
qn
−1


.
We now prove exact closed-form second moments for Kln, Wq(n, a), and Wq(n; a, t), establish that
Deligne’s exponent (n −1)/2 is unconditionally optimal up to a factor of n for Nq(n, a), and
complete the sharp classification of D(2)
q (n) < 1/2.
Theorem 4.1 (Parseval Power Moments, Bilateral Θn(q(n−1)/2/n) Sandwich, and D(2)
q (n) < 1/2).
Let q = 2e ≥2 and n ≥1.
(a) Exact Power Moments and Dual gcd(n, q−1)-Dip Variance: Writing g := gcd(n, q−1),
X
c∈F×
q
Kln(Fq; c) = (−1)n,
X
c∈F×
q
Kln(Fq; c)2 = (q −2)qn + 1
q −1
,
(12)
X
a∈F×
q

Wq(n, a) −
qn
2(q −1)
2
= (q −2)qn
4(q −1) ,
(13)
X
a∈F×
q
X
t∈Fq

Wq(n; a, t) −qn −1
q(q −1)
2
= (q −2)qn + 1
q
,
(14)
X
a∈F×
q
X
t∈Fq
Tr(t)=1

Wq(n; a, t) −
qn
q(q −1)
2
= (q −2)qn
2(q −1) −g −1
2
qn−1.
(15)
For q ≥4, the right-hand side of (15) is bounded below by (q−2)qn−1
2(q−1)
> 0, attaining equality if
and only if (q −1) | n (a sharp factor-1/q variance collapse; Figure 1(c)).
(b) Optimal Bilateral Θn(q(n−1)/2/n) Sandwich: Let Rmax(q, n) equal 0 for n ∈{2, 4}, 3 for
n = 3, and q(q⌊n/3⌋−1)
2(q−1)
for n ≥5. For every q = 2e ≥4 and n ≥2,
√q −2
2n(q −1) qn/2 −Rmax(q, n)
n
≤max
a∈F×
q


Nq(n, a) −
qn
2n(q −1)


≤
1
2n min
q −2
q −1qn/2, nq(n−1)/2 +
1
q −1

+ Rmax(q, n)
n
. (16)
The lower bound in (16) is strictly positive and Ω(q(n−1)/2/n) for every (q = 2e ≥4, n ≥2)̸ =
(4, 3) (and at (4, 3) direct computation gives maxa |N4(3, a) −32/9| = 14/9 > 0), proving that
Deligne’s exponent (n −1)/2 cannot be improved by any ε > 0.
(c) Complete Classification of D(2)
q (n) < 1/2: Across all (q = 2e, n ≥2),
D(2)
q (n) < 1
2
⇐⇒
(q, n) /∈{(4, 2), (8, 2)},
with exact exception values D(2)
4 (2) = 1/2 and D(2)
8 (2) = 9/16. For n ≥3 this uses only
elementary |G(χ, ψ1)| = √q; for n = 2, q ≥16 it invokes the Carlitz–Weil bound | Kl2(Fq; c)| ≤
2√q [2, 8].
7

--- PAGE 8 ---
Proof. (a) From Kln(Fq; c) =
1
q−1
P
χ χ(c)G(χ, ψ1)n, summing over c ∈F×
q isolates χ = 1, giving
G(1, ψ1)n = (−1)n. By Parseval’s identity on the finite abelian group F×
q ,
X
c∈F×
q
Kln(Fq; c)2 =
1
q −1
X
χ∈c
F×
q
|G(χ, ψ1)|2n = 1 + (q −2)qn
q −1
,
proving (12). Similarly, by (8), Wq(n, a) −
qn
2(q−1) = (−1)n
2(q−1)
P
χ̸=1 χ(a)G(χ, ψ1)n, so Parseval gives
1
4(q−1)
P
χ̸=1 |G(χ, ψ1)|2n = (q−2)qn
4(q−1) , proving (13). For (14), apply Parseval in t ∈Fq to (4): for
each fixed a, P
t∈Fq(Wq(n; a, t)−qn−1
q(q−1))2 = 1
q
P
γ∈F×
q Kln(Fq; γna−1)2; summing over a ∈F×
q makes
γna−1 sweep F×
q once for each of the q −1 values of γ, yielding q−1
q
P
c Kln(c)2 = (q−2)qn+1
q
.
For (15), apply Parseval in a ∈F×
q to (7) for each fixed t with Tr(t) = 1 (so t̸ = 0 and
|χ(tn)| = 1):
X
a∈F×
q

Wq(n; a, t) −
qn
q(q −1)
2
=
1
q2(q −1)
X
χ̸=1
|G(χ, ψ1)|2n |G(χn, ψ1)|2.
Among the q −2 characters χ̸ = 1, exactly g −1 have χn = 1 (contributing qn · 1) and q −1 −g
have χn̸ = 1 (contributing qn · q). Hence the a-sum equals
qn(g −1) + (q −1 −g)q

q2(q −1)
= qn−1(q −2)q −(g −1)(q −1)

q(q −1)
.
Summing over the q/2 identical values of t with Tr(t) = 1 multiplies by q/2, giving (15). The
sharp floor (q −2)q ≥(g −1)(q −1) + (q −2) with equality iff g = q −1 is verified in Lean 4 (dual
variance tr1 lower bound).
(b) By the pigeonhole principle applied to (13), there exists a∗∈F×
q with |Wq(n, a∗)−
qn
2(q−1)|2 ≥
(q−2)qn
4(q−1)2 , i.e. |Wq(n, a∗) −
qn
2(q−1)| ≥
√q−2
2(q−1)qn/2.
Since 0 ≤Wq(n, a) −nNq(n, a) ≤Rmax(q, n)
(noting Rq(2, a) = Rq(4, a) = 0 because 2 and 4 have no odd divisors > 1, and Rq(3, a) =
P
b3=a 1Tr(b−1)=1 ≤3), the reverse triangle inequality gives the lower bound in (16).
Strict
positivity of the lower bound is trivial for n ∈{2, 4} (Rmax = 0), holds for n = 3, q ≥8 via
(q −2)q3 −36(q −1)2 = t4 + 30t3 + 300t2 + 1160t + 1308 > 0 at q = 8 + t (parseval omega margin
n3 ge8), and holds for all q ≥4, n ≥5 via (q −2)qn > (q(q⌊n/3⌋−1))2 (parseval omega margin
n ge 5). For the upper bound, (8) yields both |Wq(n, a) −
qn
2(q−1)| ≤
q−2
2(q−1)qn/2 (via |G| = √q) and


Wq(n, a) −
qn
2(q −1)


 =


(−1)n
2
Kln(Fq; a−1) −
1
2(q −1)


 ≤n
2 q(n−1)/2 +
1
2(q −1)
by Deligne’s theorem [4] (| Kln(Fq; c)| ≤nq(n−1)/2, see also [7]), where the +
1
2(q−1) shift accounts
for
qn−1
2(q−1) −
qn
2(q−1) = −
1
2(q−1). Dividing by n and adding Rmax(q, n)/n yields (16).
(c) For n ≥3, D(2)
q (n) < 1/2 follows from 2((q −2)qn/2 + q(q⌊n/3⌋−1)) < qn, which holds for
q = 2, n ≥3 (4(2⌊n/3⌋−1) < 2n), n = 3, q = t+4 ≥4 via (q2−2q+2)2−4q(q−2)2 = t4+8t3+24t2+
40t+36 ≥36 > 0 (taylor shift n3 identity), n = 4, q ≥2 (2q3−2q2−2q < q4), and n ≥5, q ≥4
(equidist half n ge 5 all q ge 4). For n = 2, D(2)
q (2) = maxc∈F×
q
|(q−1) Kl2(Fq;c)−1|
q2
evaluates
directly to D(2)
2 (2) = 0, D(2)
4 (2) = 1/2, D(2)
8 (2) = 9/16, D(2)
16 (2) = 13/32, D(2)
32 (2) = 85/256,
D(2)
64 (2) = 59/256 (Table 1); for all q = 2e ≥16, Carlitz–Weil | Kl2(Fq; c)| ≤2√q [2, 8] gives
D(2)
q (2) ≤2(q−1)√q+1
q2
< 1
2 because (q2 −2)2 −16q(q −1)2 = t4 + 48t3 + 796t2 + 4976t + 6916 > 0
at q = t + 16 (equidist half n2 all q ge 16).
8

--- PAGE 9 ---
2
3
4
5
6
7
8
Half-degree n
100
101
102
103
104
Max deviation from 
qn
2n(q −1)
(a) Optimal Bilateral Sandwich (16)
Gauss upper O(qn/2/n)
Deligne upper O(q(n −1)/2)
Exact max
a
|N16(n, a) −μ|
Parseval lower Ω(q(n −1)/2/n)
2
4
6
8
10
12
14
16
Dimension n
0.0
2.5
5.0
7.5
10.0
12.5
15.0
17.5
20.0
Guaranteed 2-adic exponent
(b) Exponential 2-Adic Tower Jump
v2 mod-2n + 2 reduction to Nq(2, c−1)
v2 Tr(c) = 0: v2 ≥n + 1
v2 Tr(c) = 1: exact v2 = n
v1 guarantee: v2(n) + 1
1
2
3
4
5
6
7
8
9
Half-degree n
0.0
0.2
0.4
0.6
0.8
1.0
VarTr = 1 / (q −2)qn
2(q −1)
(q −1) ∣n: ratio = 1/q
g = 5 dip
(c) Exact Dual Variance gcd(n, q −1) Dip
4 (q −1 = 3)
8 (q −1 = 7)
16 (q −1 = 15)
Figure 1: (a) Bilateral Θn(q(n−1)/2/n) sandwich over F16 locking the exact maximum deviation
between the Parseval lower bound and Deligne’s upper bound (Theorem 4.1(b)). (b) Exponential
jump in guaranteed 2-adic exponent for (−1)n Kln +qn−1
q−1 from v2(n)+1 (v1) to exact n (Tr(c) = 1),
≥n + 1 (Tr(c) = 0), and mod-2n+2 reduction to Nq(2, c−1) (Theorem 5.1). (c) Normalized dual
Tr(t) = 1 variance displaying the exact gcd(n, q −1) dip and factor-1/q collapse whenever (q −1) | n
(Theorem 4.1(a)).
5
Exact 2nSn Identity, Witt-Ring Mod-4 Gauss Law, and Universal
2n+2-Adic Hyper-Kloosterman Towers
We now resolve Open Problem (ii) of version 1 completely and obtain an exponential strengthening
of the 2-adic hyper-Kloosterman congruences. For q = 2e ≥2, n ≥1, and c ∈F×
q , define the trace-1
multiplicative product count
Sn(F2e; c) := #

(x1, . . . , xn) ∈(F×
q )n : x1 · · · xn = c, Tr(x1) = · · · = Tr(xn) = 1
	
∈Z≥0.
In the integral group ring Z[F×
q ], let E := P
x∈F×
q , Tr(x)=1[x], E∗:= P
x∈F×
q , Tr(x)=1[x−1], and
J := P
x∈F×
q [x], so Sn(F2e; c) is precisely the coefficient of [c] in En.
Theorem 5.1 (Exact 2nSn Identity, Witt-Ring Mod-4 Gauss Law, and Universal Mod-2n+2 Tower).
Let q = 2e ≥2, n ≥1, and c ∈F×
q .
(a) Exact 2nSn Identity and Sharp 2-Adic Valuation: Universally for all e ≥1, n ≥1, c ∈
F×
q ,
(−1)n Kln(F2e; c) + qn −1
q −1
= 2n Sn(F2e; c),
Wq(n, a) = 2n−1 Sn(F2e; a−1).
(17)
Moreover, Sn(F2e; c) ≡Tr(c) (mod 2) for every n ≥1.
Consequently, the exact 2-adic
valuation obeys the sharp dichotomy
v2

(−1)n Kln(F2e; c) + qn −1
q −1
 (
= n
if Tr(c) = 1,
≥n + 1
if Tr(c) = 0.
(18)
(b) Witt-Ring Mod-4 Gauss-Sum Weight Law: Let e ≥2, let R = W(F2e) be the ring of
Witt vectors of F2e (so R/4R = W2(F2e)), and let ω : F×
2e →R× be the Teichm¨uller character.
For every 1 ≤a ≤2e −2 with binary Hamming weight s2(a) (the number of 1-bits in a), the
algebraic integer λω−a := P
Tr(x)=1 ω(x)−a = −1
2G(ω−a, ψ1) satisfies
λω−a ≡





3
(mod 4)
if s2(a) = 1,
2
(mod 4)
if s2(a) = 2,
0
(mod 4)
if s2(a) ≥3.
(19)
9

--- PAGE 10 ---
(c) Group-Ring Laws and Universal Mod-2n+2 Reduction to Carlitz’s Kl2: For every
e ≥2, the trace-1 element E ∈Z[F×
2e] satisfies the exact identity E · E∗= 2e−2([1] + J), the
quadratic decomposition E2 = E + 2B (B := P
{x,y}, x̸=y, Tr(x)=Tr(y)=1[xy]), and the mod-4
polynomial identities
E3 ≡E2 + 2E
(mod 4),
En+2 ≡En
(mod 4)
(∀n ≥2).
(20)
Hence for every e ≥2, n ≥2, and c ∈F×
2e, Sn(F2e; c) ≡S2(F2e; c)+2(n mod 2) Tr(c) (mod 4)
with S2(F2e; c) = q+1+Kl2(F2e;c)
4
= Nq(2, c−1), yielding the universal mod-2n+2 congruence
(−1)n Kln(F2e; c) + qn −1
q −1
≡2n
Nq(2, c−1) + 2(n mod 2) Tr(c)

(mod 2n+2),
(21)
which simplifies whenever e ≥n + 2 to
(−1)n Kln(F2e; c) ≡−1 + 2n
Nq(2, c−1) + 2(n mod 2) Tr(c)

(mod 2n+2).
(22)
(d) M¨obius Odd-Prime and Mixed-Parity Towers: For every odd prime p ≥3 and k ≥1,
Klp(F2e; c) ≡qp −1
q −1 −2#{b ∈F×
q : bp = c−1, Tr(b−1) = 1}
(mod 2p),
Kl2kp(F2e; c) + q2kp −1
q −1
≡
X
bp=c−1
 
Kl2k(F2e; b−1) + q2k −1
q −1
!
(mod 2k+1p).
Proof. (a) Write ψ1(xj) = 1 −2 Tr(xj) and expand the product in Kln(F2e; c):
Kln(F2e; c) =
n
X
k=0
n
k

(−2)k Sn,k(c),
where Sn,k(c) := #{(x1, . . . , xn) ∈(F×
q )n : Q xj = c, Tr(x1) = · · · = Tr(xk) = 1}. For every
0 ≤k ≤n−1, x1, . . . , xk may be chosen freely among the q/2 elements of trace 1 and xk+1, . . . , xn−1
freely in F×
q , uniquely fixing xn = c(x1 · · · xn−1)−1 ∈F×
q ; hence Sn,k(c) = (q/2)k(q −1)n−1−k
independently of c. At k = n, Sn,n(c) = Sn(F2e; c). By the exact integer binomial identity
Pn−1
k=0
n
k

(−q)k(q −1)n−k = (−1)n(1 −qn) (Lean 4: binom kloosterman 2n identity),
Kln(F2e; c) =
1
q −1
n−1
X
k=0
n
k

(−q)k(q−1)n−k+(−2)nSn(F2e; c) = (−1)n

2nSn(F2e; c) −qn −1
q −1

,
proving (17) (and Wq(n, a) = 2n−1Sn(F2e; a−1) via (8)).
For the parity law Sn(F2e; c) ≡Tr(c) (mod 2): at n = 1, S1(c) = 1Tr(c)=1 = Tr(c).
At
n = 2, the involution (x1, x2) 7→(x2, x1) on {(x1, x2) : x1x2 = c, Tr(x1) = Tr(x2) = 1} has at
most one fixed point (c1/2, c1/2) (since squaring is a bijection on F×
2e), which lies in the set iff
Tr(c1/2) = Tr(c) = 1; thus S2(c) ≡Tr(c) (mod 2). Inductively for n ≥3,
Sn(c) =
X
Tr(x)=1
Sn−1(cx−1) ≡
X
Tr(x)=1
Tr(cx−1) = S2(c) ≡Tr(c)
(mod 2).
Combining this with (17) gives (18) (exact 2adic valuation from Sn parity).
(b) For every x ∈F×
2e, define the lifted trace T(x) := Pe−1
j=0 ω(x)2j ∈R. Since ω(x) ≡x
(mod 2) in R/2R ∼= F2e, we have T(x) ≡Tr(x) ∈{0, 1} (mod 2). Because any T ∈R congruent
to b ∈{0, 1} (mod 2) satisfies T 2 ≡b (mod 4) (cf. witt indicator square mod4), the indicator
1Tr(x)=1 lifts identically modulo 4 to
1Tr(x)=1 ≡T(x)2 =
e−1
X
j=0
ω(x)2j+1 + 2
X
0≤i<j≤e−1
ω(x)2i+2j
(mod 4R).
10

--- PAGE 11 ---
Multiplying by ω(x)−a (1 ≤a ≤2e −2) and summing over x ∈F×
2e uses the exact orthogonality
P
x∈F×
2e ω(x)k = (2e −1)1(2e−1)|k in R. Since e ≥2, 2e −1 ≡3 (mod 4) and 2(2e −1) ≡2 (mod 4).
Because the binary expansion of a modulo 2e −1 is unique:
 If s2(a) = 1 (a = 2r), a unique j satisfies 2j+1 ≡a (mod 2e −1) while no pair 2i + 2j (weight 2)
equals a, giving λω−a ≡2e −1 ≡3 (mod 4).
 If s2(a) = 2 (a = 2r + 2s, r < s), the first sum vanishes while the unique pair (i, j) = (r, s)
gives λω−a ≡2(2e −1) ≡2 (mod 4).
 If s2(a) ≥3, neither sum matches a (mod 2e −1), giving λω−a ≡0 (mod 4).
Finally, P
x̸=0 ω(x)−a = 0 implies G(ω−a, ψ1) = P
x̸=0 ω(x)−a(1 −21Tr(x)=1) = −2λω−a.
(c) In Z[F×
2e], writing Ψ := P
x̸=0 ψ1(x)[x] gives E = 1
2(J −Ψ) and ΨΨ∗= q[1] −J (from
the autocorrelation of ψ1), so 4EE∗= (J −Ψ)(J −Ψ∗) = (q −1)J + J + J + q[1] −J =
q([1] + J), yielding EE∗= 2e−2([1] + J) for e ≥2. Since x 7→x2 permutes {x : Tr(x) = 1},
E2 = P
Tr(x)=1[x2]+2B = E +2B, whence E4 = (E +2B)2 = E2 +4(EB +B2) ≡E2 (mod 4) and
En+2 ≡En (mod 4) for all n ≥2 (group ring En period2 mod4). For the cubic law E3 ≡E2+2E
(mod 4): every character χ ∈c
F×
2e lifts to ω−a in R = W(F2e); at a = 0, χ(E) = 2e−1 satisfies
(2e−1)3 −(2e−1)2 −2(2e−1) = 2e(22e−3 −2e−2 −1) ≡0 (mod 4) for all e ≥2 (noting 8 −4 −4 = 0
at e = 2), while for 1 ≤a ≤2e −2, part (b) gives χ(E) = λω−a ∈{0, 2, 3} (mod 4R), and every
residue in {0, 2, 3} (mod 4) satisfies x3 ≡x2 +2x (mod 4) (cubic mod4 from residue set). Since
q −1 is odd (invertible in R/4R), Fourier inversion in (R/4R)[F×
2e] gives E3 ≡E2 + 2E (mod 4)
in Z[F×
2e]. By induction in steps of 2 (sn mod4 parity law), En ≡E2 + 2(n mod 2)E (mod 4)
for all n ≥2. Reading off the coefficient of [c] gives Sn(c) ≡S2(c) + 2(n mod 2) Tr(c) (mod 4);
substituting into (17) gives (21), and when e ≥n + 2, 2n+2 | q implies qn−1
q−1 ≡1 (mod 2n+2)
(geomSum mod pow2 eq one, universal mod 2n2 kloosterman congruence), giving (22).
(d) Immediate by multiplying (9) at a = c−1 by 2n for n = p and n = 2kp (odd prime
kloosterman congruence, mixed parity 2kp kloosterman congruence).
6
Zero-Float Computational Verification and Modular Lean 4.36.0
Formalization
Every algebraic identity, count, moment, and congruence in Theorems 2.1–5.1 is backed by two
deterministic, independent verification artifacts:
(1) AST-audited zero-float Python verifier (scripts/verify char2 v2.py) and ad-
versarial
pytest
(tests/test char2 v2.py):
Pure standard-library int/Fraction
arithmetic, self-auditing its AST (8,533 nodes, 0 float literals, 0 float() calls, 0 true
divisions, 0 banned imports) and passing 27,023 exact assertions across Suites 1–5 (re-
port data/verification report.json, canonical SHA-256 9bcd843f973f3aaa91e9599a32754198
e302f9a297c0611e604d3cdc7f9a9642), plus 7/7 adversarial pytest tests covering out-of-sample
F128 mod-4 and 2nSn laws, the explicit n = 3 bn−1̸ = g1 counterexample, F64 bilateral
Deligne-exponent optimality, extreme (q −1) | n dual variance collapse (F4 at n = 3, 6, 9; F8
at n = 7), and Z[F×
64] cubic/period-2 laws. Table 1 lists representative certified metrics.
(2) Standalone zero-Mathlib Lean 4.36.0 formalization (lean/Char2SelfReciprocal/):
24 modular theorems across four modules compiling under -DwarningAsError=true with zero
sorryAx, zero Lean.ofReduceBool, and zero warnings (2 strictly constructive in [propext,
Quot.sound] including the abstract semigroup homomorphism tr semigroup hom, and 22
in [propext, Classical.choice, Quot.sound], audited in data/lean axioms audit.txt;
Table 2). We explicitly note that the finite-field polynomial bijection, Euler-product L-
function identity, Parseval identity over c
F×
q , and Carlitz–Weil/Deligne bounds are proved
11

--- PAGE 12 ---
Table 1: Selected exact certified data from data/verification report.json (27,023 zero-float
assertions).
Field Fq
min / max Nq(2, a)
Exact D(2)
q (2)
min Nq(3; a, t)
VarTr=1(n = 3)
Witt s2(a) weights verified
F2
1/1
0 (< 1/2)
1
0
—
F4
1/2
1/2 (exc.)
1
16/3 (g = 3 dip)
s2 = 1 (2 chars)
F8
1/3
9/16 (exc.)
2
1536/7 (g = 1)
s2 ∈{1, 2} (6 chars)
F16
3/6
13/32 (< 1/2)
4
24832/15 (g = 3 dip)
s2 ∈{1, 2, 3} (14 chars)
F32
6/11
85/256 (< 1/2)
8
491520/31 (g = 1)
s2 ∈{1..4} (30 chars)
F64
13/20
59/256 (< 1/2)
≥1 (Thm. 3.1)
(q −2)q3/(2(q −1)) −q2
s2 ∈{1..5} (62 chars)
Table 2: Summary of the 24 standalone Lean 4.36.0 theorems in lean/Char2SelfReciprocal/
(-DwarningAsError=true, zero Mathlib, zero sorryAx).
Lean Module
Count
Formalized Content
CoreAlgebra.lean
6
Abstract
finite-carrier
semigroup
homomorphism
Tr1(Tr2g) = Tr1r2g; Hasse second-derivative parity iden-
tity; Witt indicator lifting T ≡b (mod 2) =⇒T 2 ≡b
(mod 4); {0, 2, 3} (mod 4) cubic/quartic law; period-2
law E2 = E + 2B =⇒En+2 ≡En (mod 4); universal
Sn (mod 4) parity induction.
ExistenceAndDual.lean
6
Corrected quartic positivity 4(q −1)N ≥2q > 0; all-q
single existence (n ≥3); sharp N4(3, a) ≥2; unconditional
dual existence Nq(n; a, t) ≥1 for n = 3, n = 4, and all
n ≥5, q ≥2.
MomentsAndEquidist.lean
6
Strict Parseval Ω(q(n−1)/2/n) margins for n = 3, q ≥8
and all n ≥5, q ≥4; sharp dual variance floor (q −2)q ≥
(g −1)(q −1) + (q −2) with equality iff g = q −1; shifted
Taylor polynomials at q = t + 4 (n = 3) and q = t + 16
(n = 2); D(2)
q (n) < 1/2 for n ≥5, q ≥4.
TwoAdicTowers.lean
6
Full integer binomial identity Pn−1
k=0
n
k

(−q)k(q−1)n−k =
(−1)n(1 −qn); exact 2-adic valuation criterion 2n+1 |
2nS ⇐⇒2 | S; geometric sum ≡1 (mod 2m); universal
mod-2n+2 congruence reduction; odd-prime mod-2p and
mixed-parity mod-2k+1p towers.
in prose and checked exhaustively by exact integer arithmetic in Python, while the discrete
semigroup homomorphism, Hasse parity identity, Witt lifting law, group-ring mod-4 laws,
integer binomial collapse, and all existence/Parseval/equidistribution/congruence theorems
are kernel-verified in Lean 4.
7
Open Directions
Two natural questions extend the framework developed here:
(i) Mod-2n+3 hyper-Kloosterman congruences via W3(F2e): Theorem 5.1(b)–(c) lifts the
trace indicator to W2(F2e) = R/4R via T(x)2 ≡1Tr(x)=1 (mod 4), resolving Kln completely
modulo 2n+2. Extending this to W3(F2e) = R/8R (where cubic traces and Helleseth–Zinoviev
invariants [5] enter) should determine the exact mod-8 period of Sn(F2e; c) and hence Kln(F2e; c)
(mod 2n+3).
(ii) Higher Hasse derivatives and triple-coefficient prescription: Prescribing the third
Hasse invariant g2 = [Y 2]G alongside (a, g1) fixes the next elementary symmetric polynomial
of the reciprocal roots β−1; determining the minimal degree n0 at which triple prescription
admits zero exceptions over all F2e via degree-2 Artin–Schreier L-functions remains open.
12

--- PAGE 13 ---
References
[1] Leonard Carlitz. Some theorems on irreducible reciprocal polynomials over a finite field.
Journal f¨ur die reine und angewandte Mathematik, 227:212–220, 1967.
[2] Leonard Carlitz. Kloosterman sums and finite field extensions. Acta Arithmetica, 16(2):179–193,
1969.
[3] Stephen D. Cohen.
Primitive elements and polynomials with arbitrary trace.
Discrete
Mathematics, 83(1):1–7, 1990.
[4] Pierre Deligne. Applications de la formule des traces aux sommes trigonom´etriques. In
Cohomologie ´Etale (SGA 4 1
2), volume 569 of Lecture Notes in Mathematics, pages 168–232.
Springer, Berlin, 1977.
[5] Tor Helleseth and Victor Zinoviev. On Z4-linear Goethals codes and Kloosterman sums.
Designs, Codes and Cryptography, 17:269–288, 1999.
[6] Chih-Nung Hsu. The distribution of irreducible polynomials in Fq[t]. Journal of Number
Theory, 70(2):127–142, 1998.
[7] Nicholas M. Katz. Exponential Sums and Differential Equations, volume 124 of Annals of
Mathematics Studies. Princeton University Press, Princeton, NJ, 1990.
[8] Gilles Lachaud and Jacques Wolfmann. The weights of the orthogonals of the extended
quadratic binary Goppa codes. IEEE Transactions on Information Theory, 36(3):686–692,
1990.
[9] Rudolf Lidl and Harald Niederreiter. Finite Fields, volume 20 of Encyclopedia of Mathematics
and its Applications. Cambridge University Press, Cambridge, 2nd edition, 1997.
[10] Helmut Meyn. On the construction of irreducible self-reciprocal polynomials over finite fields.
Applicable Algebra in Engineering, Communication and Computing, 1(1):43–53, 1990.
[11] Marko Moisio. Kloosterman sums, Elliptic curves, and irreducible polynomials with prescribed
trace and norm. Acta Arithmetica, 132(4):329–350, 2008.
[12] Daqing Wan. Generators and irreducible polynomials over finite fields. Mathematics of
Computation, 66(219):1195–1212, 1997.
[13] Hongfeng Wu and Li Zhu. Central coefficients of self-reciprocal irreducible polynomials over
finite fields of odd order. arXiv:2611.37758v1 [math.NT], 2026.
13
