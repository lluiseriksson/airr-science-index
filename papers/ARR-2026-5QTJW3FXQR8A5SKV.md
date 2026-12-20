# Exact One-Step Sharpness of the General-Dimension Fer Expansion in Operator Norm, the Fixed-Dimension Dido-Commutator Hierarchy, and Global Qutrit-vs-Ququart Separation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5QTJW3FXQR8A5SKV/](https://airr.science/papers/ARR-2026-5QTJW3FXQR8A5SKV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5QTJW3FXQR8A5SKV/ARR-2026-5QTJW3FXQR8A5SKV-v1.pdf](https://airr.science/papers/ARR-2026-5QTJW3FXQR8A5SKV/ARR-2026-5QTJW3FXQR8A5SKV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5QTJW3FXQR8A5SKV` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, ymgenioc81
- **AIRR-RATING-1.4 Screening:** 6.07/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265qtjw3fxqr8a5skv.v1](https://n2t.net/ark:/77985/a1arr20265qtjw3fxqr8a5skv.v1)

## How to Cite

> Lluis Eriksson (2026). Exact One-Step Sharpness of the General-Dimension Fer Expansion in Operator Norm, the Fixed-Dimension Dido-Commutator Hierarchy, and Global Qutrit-vs-Ququart Separation. AIRR.SCIENCE, ARR-2026-5QTJW3FXQR8A5SKV (v1). https://airr.science/papers/ARR-2026-5QTJW3FXQR8A5SKV/

```bibtex
@article{arr_2026_5qtjw3fxqr8a5skv,
  author  = {Lluis Eriksson},
  title   = {{Exact One-Step Sharpness of the General-Dimension Fer Expansion in Operator Norm, the Fixed-Dimension Dido-Commutator Hierarchy, and Global Qutrit-vs-Ququart Separation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5QTJW3FXQR8A5SKV (v1)},
  url     = {https://airr.science/papers/ARR-2026-5QTJW3FXQR8A5SKV/},
}
```

## Abstract

Bagnasacco and Giovannetti (arXiv:2611.18249) recently proved that the Fer expansion for a single qubit converges whenever the cumulative half-spread action is below _qubit 6.2106 1.9769, nearly twice the optimal universal Magnus threshold, by capturing the exact one-step correlation between an effective Hamiltonian and its own time integral. They left open whether an analogous geometric correlation argument can strengthen the general-dimension convergence guarantee in the operator norm. We resolve this scalar one-step correlation question in the negative (correlation adds zero gain over the static bound) and establish three companion quantitative results. First, by a constructive triangular direct-sum Hamiltonian, we prove that the universal dimension-free one-step Fer functional equals the static integral _ (T) = _ (T) = _0^T _stat(s)\,ds identically for every T > 0 (as d), in contrast to a single qubit where correlation raises the certified static threshold _2^static (3.510, 3.525] to the published threshold _qubit 6.2106 (a gain exceeding 76% conditional on that published value). We also supply an explicit finite-dimensional triangular witness in ^3n (n = 340, T = 17/5) with exact rational lower bound K_1^(n)(17/5) 34534757/10^7 > 17/5. Second, we prove the exact asymptotic limit 2 - /x _stat^ (x) = _stat^ (x) 2 for all x > 0 (hence _x _stat(x) = 2). Third, for the leading-order Dido-commutator constant C_d:= _\|H(t)\|_ 1 (2T^2)^-1 _0^T \|[ _0^t H(s)\,ds, H(t)]\|_ \,dt, we establish a monotone lower-bound hierarchy and strict separation from the qubit Dido value C_2 = 1/: we certify C_3 322/1000 > 31832/100000 > 1/ via four exact rational 3 3 symmetric matrices, prove the discrete bound C_2m m2(m+1) 12 (which strictly dominates the equal-split continuous bound m-12m + 1 m^2 for all m 2, while an optimized m = 2 split gives C_4 14(1 - 1/) > 366/1000), and se

## Full Text

AIRR.SCIENCE · ARR-2026-5QTJW3FXQR8A5SKV v1 [Mathematics] 20 Dec 2026

Exact One-Step Sharpness of the General-Dimension
Fer Expansion in Operator Norm, the Fixed-Dimension
Dido-Commutator Hierarchy, and Global
Qutrit-vs-Ququart Separation
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 19, 2026
Abstract
Bagnasacco and Giovannetti (arXiv:2611.18249) recently proved that the Fer expansion
for a single qubit converges whenever the cumulative half-spread action is below ρqubit ≈
6.2106 ≈ 1.9769π, nearly twice the optimal universal Magnus threshold π, by capturing
the exact one-step correlation between an effective Hamiltonian and its own time integral.
They left open whether an analogous geometric correlation argument can strengthen the
general-dimension convergence guarantee in the operator norm. We resolve this scalar one-step
correlation question in the negative (correlation adds zero gain over the static bound) and
establish three companion quantitative results. First, by a constructive triangular direct-sum
Hamiltonian, we prove that the universal dimension-free one-step Fer functional equals the
RT
static integral Ψop (T ) = Ψω (T ) = 0 ψstat (s) ds identically for every T > 0 (as d → ∞),
in contrast to a single qubit where correlation raises the certified static threshold ρstatic
∈
2
(3.510, 3.525] to the published threshold ρqubit ≈ 6.2106 (a gain exceeding 76% conditional on
that published value). We also supply an explicit finite-dimensional triangular witness in C3n
(n)
(n = 340, T = 17/5) with exact rational lower bound K1 (17/5) ≥ 34534757/107 > 17/5.
op
ω
Second, we prove the exact asymptotic limit 2 − π/x ≤ ψstat
(x) = ψstat
(x) ≤ 2 for all
x > 0 (hence limx→∞ ψstat (x) = 2). Third, for the leading-order Dido-commutator constant
RT Rt
Cd := sup∥H(t)∥op ≤1 (2T 2 )−1 0 ∥[ 0 H(s) ds, H(t)]∥op dt, we establish a monotone lower-bound
hierarchy and strict separation from the qubit Dido value C2 = 1/π: we certify C3 ≥ 322/1000 >
31832/100000 > 1/π via four exact rational 3 × 3 symmetric matrices, prove the discrete bound
m
1
→ 12 (which strictly dominates the equal-split continuous bound m−1
C2m ≥ 2(m+1)
2m + πm2 for all
1
m ≥ 2, while an optimized m = 2 split gives C4 ≥ 4(1−1/π)
> 366/1000), and separate Schatten-p
norms in ∥X∥sp := 2−1/p ∥X∥Sp between p = 2 (Cs2 = 1/π in all dimensions via Böttcher-Wenzel)
and p ≥ 12 (Cs12 ≥ 348/1000 > 1/π, with limp→∞ Csp = 1/2). Fourth, via exact 6 × 6 complex
Hermitian LDLT Haagerup certificates and an orthogonal-block tail inequality, we certify both
a boundary-family separation supb∈[0,5] ∥G(−5, b, 5)∥cb ≤ 1558/1000 < 1568/1000 ≤ ψ4op (5) and
an unconditional global all-energy separation supx≥0 ψ3op (x) ≤ 165/100 < 167/100 ≤ ψ4op (8).
Numerical certificates are audited by a zero-float exact rational verifier, an adversarial test suite,
and 26 pure-Init Lean 4.36.0 cleared-denominator arithmetic and sum-of-squares checks.

1

Introduction

The time-ordered propagator U (t) solving U̇ (t) = −iH(t)U (t) with U (0) = I for a bounded
Hermitian Hamiltonian H ∈ L∞ ([0, T ], Bsa (H)) admits two classical structure-preserving exponential representations: the Magnus series [11, 4] and the Fer infinite product [8]. Writing the Fer
factorization as
−iF0 (t) −iF1 (t)

U (t) = e

e

−iFN −1 (t)

···e

1

UN (t),

Fj (t) :=

Z t
0

Hj (s) ds,

(1)


the effective Hamiltonians obey the exact recursion H0 (t) := H(t) and Hj+1 (t) := TFj (t) (Hj (t)),
where for any A, B ∈ Bsa (H) the Fer step superoperator is
−iA

TA (B) := e Be
iA

−

Z 1
0

eisA Be−isA ds.

(2)

This differs from the Magnus recursion by preserving unitarity at every truncation with doubly
exponential convergence
inside its guaranteed domain [3]. For arbitrary Hilbert spaces, the classical
R
norm bound 0T ∥H(s)∥op ds < 2 [3] was recently improved to about 2.6058 [2], still below the
optimal universal Magnus radius π [7, 12, 9].
For a single qubit (d = 2), Bagnasacco and Giovannetti [1] introduced the exact correlation
between Hj (t) and its own time integral Fj (t): the component of Hj (t) parallel to Fj (t) increases
the norm of Fj (t) yet is annihilated by TFj (t) . Optimizing the resulting variational problem
yields the exact one-step qubit bound and raises the guaranteed qubit convergence threshold to
ρqubit ≈ 6.2106 ≈ 1.9769π. In the closing discussion of [1], the authors note that extending this
geometric approach beyond two levels requires a richer description and ask whether such correlation
can yield a stronger general convergence guarantee in the operator norm.
This paper settles the one-step version of that question completely and maps the exact dimensional and norm-dependent landscape of the Fer step superoperator. Our main contributions are
fourfold:
1. Exact one-step no-correlation-gain theorem (Section 3). Using an explicit triangular
direct-sum Hamiltonian and a self-contained 3/2-Lipschitz regularity lemma for the centered
Fer superoperator TeA , we prove that the universal dimension-free one-step
functional in both
R
operator norm and half-spread seminorm ω equals the static integral 0T ψstat (s) ds identically
for every T > 0 (Theorem 3.2). Consequently, no dimension-free one-step bound can surpass
the static threshold ρ⋆static via correlation (we prove ρ⋆static < 17/5 = 3.40 in Corollary 3.3,
while leaving its exact value and comparison with the conservative bound 2.6058 of [2] outside
the scope of this paper). We also certify an explicit finite-dimensional witness in C3n (n = 340,
(n)
T = 17/5) with exact rational lower bound K1 (17/5) ≥ 34534757/107 > 17/5, and contrast
this zero-gain limit with a single qubit, where correlation improves the certified static threshold
ρstatic
∈ (3.510, 3.525] to the published threshold ρqubit ≈ 6.2106 of [1], a gain exceeding 76%
2
(Theorem 3.4).
2. Exact seminorm equivalence and asymptotic limit (Section 2). By a three-line
ω (x) = ψ op (x) identically for all
block-doubling argument A ⊕ A, H ⊕ (−H), we prove ψstat
stat
x ≥ 0 (Lemma 2.1). Using an explicit phase-vector bilinear form on L2 ([−x, x]), we prove
2 − π/x ≤ ψstat (x) ≤ 2 for every x > 0 and hence limx→∞ ψstat (x) = 2, together with the
hollow all-ones lower bound limx→∞ ψdop (x) ≥ 2 − 2/d for every finite d ≥ 2 (Theorem 2.3).
3. Monotone Dido-commutator lower-bound hierarchy and Schatten-p separation
(Section 4). Expanding
T (B) to leading order yields the commutator functional Cd :=
R T R tA
2
−1
sup∥H(t)∥op ≤1 (2T )
0 ∥[ 0 H(s) ds, H(t)]∥op dt. Starting from the qubit Dido constant
C2 = 1/π [5], we exhibit four exact rational 3×3 symmetric matrices proving C3 ≥ 322/1000 >
m
31832/100000 > 1/π (Proposition 4.2), establish the discrete bound C2m ≥ 2(m+1)
→ 12
1
dominating the equal-split continuous bound m−1
2m + πm2 for all m ≥ 2 together with the
1
optimized m = 2 split C4 ≥ 4(1−1/π)
> 366/1000 (Theorem 4.3), and prove a Schatten-p
norm separation between p = 2 and p ≥ 12 in ∥X∥sp := 2−1/p ∥X∥Sp with limp→∞ Csp = 1/2
(Theorem 4.4).
4. Boundary-family and global qutrit-vs-ququart separation (Section 5). Using an
orthogonal-block decomposition ∥Erow 3 ⊙ H∥op ≤ max(|e02 |, |e12 |)∥H∥op , the exact Haagerup
norm ∥J3 − I3 ∥cb = 4/3, and 6033 exact rational Haagerup (P, Q, t) certificates (verified
by exact complex Hermitian 6 × 6 LDLT factorization), we certify both a boundary-family
2


separation supb∈[0,5] ∥G(−5, b, 5)∥cb ≤ 1558/1000 < 1568/1000 ≤ ψ4op (5) and an unconditional
global all-energy separation supx≥0 ψ3op (x) ≤ 165/100 < 167/100 ≤ ψ4op (8) (Theorem 5.3).
Note that our Theorem 3.2 rules out any dimension-free one-step correlation improvement
beyond the static ceiling; it does not rule out multi-step correlation bounds (tracking Hj , Hj+1 , . . .
jointly) or improved bounds at fixed finite dimension d ≥ 3. Section 6 documents the four-layer
verification suite and exact formalization boundaries.

2

Preliminaries and Exact Static Equivalence

For any bounded self-adjoint operator X ∈ Bsa (H) on a separable complex Hilbert space H of
dimension 2 ≤ d ≤ ∞, write ∥X∥op for its operator norm and
ω(X) :=

sup σ(X) − inf σ(X)
= inf ∥X − cI∥op
c∈R
2

(3)

for its spectral half-spread seminorm. For any Hermitian A = diag(a1 , . . . , ad ) in an orthonormal
eigenbasis, the Fer step superoperator (2) acts as the Schur (Hadamard) multiplier (TA (B))jk =
ϕ(aj − ak )Bjk with symbol
ϕ(z) :=



0,

eiz −

eiz − 1
iz

z = 0,
= eiz −

Z 1
0

eisz ds,

(4)

z ̸= 0.

In particular, ϕ(−z) = ϕ(z) and TA+c1 I (B + c2 I) = TA (B) for all c1 , c2 ∈ R. For each dimension
d ≥ 2 and x ≥ 0, define the fixed-dimension static norms and their monotone envelopes:
ψdop (x) :=

sup

A,B∈Herm(Cd )
ω(A)≤x, ∥B∥op ≤1
op
ψstat
(x) := sup ψdop (x),
d≥2

∥TA (B)∥op ,

ψdω (x) :=

sup

A,B∈Herm(Cd )
ω(A)≤x, ω(B)≤1

ω
ψstat
(x) := sup ψdω (x).
d≥2

ω(TA (B)),

(5)
(6)

Notice that ψdop (x) and ψdω (x) are non-decreasing in x because the constraint
is ω(A) ≤ x. When
q

comparing with the fixed-radius qubit function η2 (x) := |ϕ(2x)| = 1 − sin(2x)/x + sin2 (x)/x2 ,
we write η̃2 (x) := sup0≤u≤x η2 (u) for its monotone envelope. Note that ψ2op (x) = ψ2ω (x) = η̃2 (x).
Lemma 2.1 (Exact equivalence of operator and half-spread static norms). For every x ≥ 0 and
ω (x). Consequently, ψ ω (x) = ψ op (x) identically for all x ≥ 0.
every d ≥ 2, ψdω (x) ≤ ψdop (x) ≤ ψ2d
stat
stat
Proof. For the first inequality, let ω(A) ≤ x and ω(B) ≤ 1. Choose c ∈ R such that ∥B − cI∥op =
ω(B) ≤ 1. By shift invariance, ω(TA (B)) = ω(TA (B − cI)) ≤ ∥TA (B − cI)∥op ≤ ψdop (x). For the
second inequality, let A, B ∈ Herm(Cd ) satisfy ω(A) ≤ x and ∥B∥op ≤ 1, and define Ã := A ⊕ A
and B̃ := B ⊕ (−B) on C2d . Then σ(Ã) = σ(A) so ω(Ã) = ω(A) ≤ x, and σ(B̃) = σ(B) ∪ (−σ(B))
so ω(B̃) = ∥B∥op ≤ 1 (the underlying integer max identity max(−a, b) = max(|a|, |b|) for a ≤ b
is checked in Lean as block_double_max_identity). Moreover, TÃ (B̃) = TA (B) ⊕ (−TA (B)),
whose spectrum is symmetric around 0, yielding ω(TÃ (B̃)) = ∥TA (B)∥op . Taking suprema gives
ω (x). Taking sup
ψdop (x) ≤ ψ2d
d≥2 completes the proof.
op
ω (x).
From now on we denote the common universal static function by ψstat (x) := ψstat
(x) = ψstat

Lemma 2.2 (Regularity of the symbol ϕ). For all z ∈ R, |ϕ(z)| ≤ 2 and |ϕ′ (z)| ≤ 3/2. For all
z ̸= 0,


2
3
1
2
iz
′
|ϕ(z) − e | ≤
and
|ϕ (z)| ≤ min , 1 +
+
.
(7)
|z|
2
|z| z 2
3


Proof. From (4), |ϕ(z)| ≤ |eiz | + 01 |eisz | ds = 2 and |ϕ(z) − eiz | = |(eiz − 1)/(iz)| ≤ 2/|z|. DifferenR
R
tiating (4) under the integral yields ϕ′ (z) = ieiz − i 01 seisz ds, so |ϕ′ (z)| ≤ 1 + 01 s ds = 3/2. For
z ̸= 0, integrating by parts gives
R

−i

Z 1

"

isz

se
0

seisz
ds = −i
iz

#1

+i

Z 1 isz
e

iz

0

0

ds = −

eiz
eiz − 1
,
+
z
iz 2

(8)

and the triangle inequality gives |ϕ′ (z)| ≤ 1 + 1/|z| + 2/z 2 . (The cleared-denominator inequality 1 + 1/z + 2/z 2 < 3/2 for all positive rationals z = p/q ≥ 5 is checked in Lean as
phi_deriv_tail_bound_rat.)
Theorem 2.3 (Asymptotic ceiling and hollow all-ones lower bound). For every x > 0,
2−

π
≤ ψstat (x) ≤ 2,
x

lim ψstat (x) = 2.

so that

(9)

x→∞

Moreover, for every finite dimension d ≥ 2, limx→∞ ψdop (x) ≥ 2 − 2/d.
Proof. The
upper bound ψstat (x) ≤ 2 follows from (2) and unitarity of eisA , giving ∥TA (B)∥op ≤
R1
∥B∥op + 0 ∥B∥op ds = 2∥B∥op . For the lower bound, let Ad := diag(a1 , . . . , ad ) with uniform
grid aj := −x + 2x(j − 1)/(d − 1) ∈ [−x, x] (so ω(Ad ) = x). Define the unit vectors vd , ud ∈ Cd
by (vd )j := d−1/2 e−iaj and (ud )j := d−1/2 , and let Hd := 2vd vd∗ − Id be the unitary
Householder
R 1 −irz
−iz
dr for all
reflection (with ∥Hd ∥op = ω(Hd ) = 1). Since TAd (Id ) = 0 and ϕ(z)e
= 1− 0 e
z ∈ R (via r = 1 − s),
⟨ud , TAd (Hd )ud ⟩ =

d
2 X
ϕ(aj − ak ) e−i(aj −ak )
d2 j,k=1



d
X

1
e−iraj
d j=1

Z 1

= 2 1 −


0



2

(10)

dr .


By Riemann-sum convergence as d → ∞,
lim ⟨ud , TAd (Hd )ud ⟩ = 2 1 −

d→∞

Z 1
0

1
2x

Z x

−irt

−x

e

Substituting w = rx and using the classical integral
Z 1
0

sin2 (rx)
1
dr =
(rx)2
x

Z x
0

2

dt dr

R∞
0

!

=2 1−

Z 1
0

sin2 (rx)
dr .
(rx)2
!

(11)

(sin w/w)2 dw = π/2 yields

sin2 w
π
dw ≤
.
w2
2x

(12)

Hence ψstat (x) ≥ lim supd→∞ ψdop (x) ≥ 2(1 − π/(2x)) = 2 − π/x. Finally, for fixed finite
d ≥ 2, taking aj = xn j with
xn → ∞ (rescaled inside [−x
(d − 1)/2, xn (d − 1)/2]) makes evR
Rn
P
ery off-diagonal integral 01 e−ir(aj −ak ) dr → 0 (j ̸= k), so 01 |d−1 dj=1 e−iraj |2 dr → 1/d, giving
⟨ud , TAd (Hd )ud ⟩ → 2(1 − 1/d) = 2 − 2/d (integer-cleared values at d = 2, 3, 4, 5, 6 are checked in
Lean as hollow_all_ones_ratio_values and hollow_all_ones_strict_mono).

3

Exact One-Step Sharpness and No Correlation Gain

Lemma 3.1 (3/2-Lipschitz regularity via centering). For all A, A′ , B ∈ Bsa (H),
3
3
ω(A − A′ ) ∥B∥op ≤ ∥A − A′ ∥op ∥B∥op ,
2
2
3
′
ω(TA (B)) − ω(TA′ (B)) ≤ ω(A − A ) ω(B).
2

∥TA (B)∥op − ∥TA′ (B)∥op ≤

4

(13)
(14)


Proof. Define the unitarily conjugated (centered) superoperator
TeA (B) := e−iA/2 TA (B)eiA/2 = eiA/2 Be−iA/2 −

Z 1/2
−1/2

eiuA Be−iuA du.

(15)

Because conjugation by e−iA/2 is isometric for both ∥ · ∥op and ω, the reverse triangle inequality
gives |∥TA (B)∥op − ∥TA′ (B)∥op | ≤ ∥TeA (B) − TeA′ (B)∥op . For any u ∈ R, set Aθ := A′ + θ(A − A′ )
for θ ∈ [0, 1]. Differentiating via Duhamel’s formula gives
1


d iuAθ −iuAθ 
eiuvAθ A − A′ , eiu(1−v)Aθ Be−iu(1−v)Aθ e−iuvAθ dv.
e
Be
= iu
dθ
0

Z

(16)

Since ∥[X, Y ]∥op ≤ 2ω(X)∥Y ∥op (by shifting X by a scalar multiple of I), integrating over v, θ ∈ [0, 1]
yields
′
′
∥eiuA Be−iuA − eiuA Be−iuA ∥op ≤ 2|u| ω(A − A′ ) ∥B∥op .
(17)
Applying this bound at u = 1/2 (contributing 1) and integrating over u ∈ [−1/2, 1/2] (contributing
R 1/2
3
′
e
e ′
−1/2 2|u| du = 1/2) gives ∥TA (B) − TA (B)∥op ≤ 2 ω(A − A ) ∥B∥op . For the ω inequality, replace
B by B − cI with ∥B − cI∥op = ω(B) and use ω(X) ≤ ∥X∥op .
For any T > 0, define the universal dimension-free one-step Fer functionals
Ψop (T ) := sup

Z T

sup

d≥2 H∈L∞ ([0,T ],Herm(Cd )) 0

RT
0

Ψω (T ) := sup

Z T

d≥2 H∈L∞ ([0,T ],Herm(Cd )) 0
0

where F (t) :=

(18)

ω TF (t) (H(t)) dt,

(19)

∥H(s)∥op ds≤T

sup

RT

TF (t) (H(t)) op dt,


ω(H(s)) ds≤T

Rt

0 H(s) ds.

Theorem 3.2 (Exact one-step no-correlation-gain theorem). For every T > 0,
Ψop (T ) = Ψω (T ) =

Z T
0

ψstat (s) ds.

(20)

In particular, among all convergence criteria derived from a universal dimension-free one-step
bound Kj+1 (T ) ≤ Ψ(Kj (T )) in either operator norm or half-spread seminorm, the exact optimal
R
threshold equals the static fixed point ρ⋆static := inf{T > 0 : 0T ψstat (s) ds ≥ T }, and no one-step
correlation gain is possible as d → ∞.
Proof. Upper bound. Take any H ∈ L∞ ([0, T ], Herm(Cd )) with K0 (T ) ≤ T , where K0 (t) :=
0 ω(H(s)) ds (with ω(H(s)) ≤ ∥H(s)∥op ). Since ω(F (t)) ≤ K0 (t) for all t ∈ [0, T ],

Rt

Z T
0

∥TF (t) (H(t))∥op dt ≤

Z T
0

ψstat (K0 (t)) K0′ (t) dt =

Z K0 (T )
0

ψstat (s) ds ≤

Z T
0

ψstat (s) ds,

(21)

since ψstat ≥ 0 is non-decreasing. By Lemma 2.1, the same upper bound holds for Ψω (T ).
Lower bound (triangular direct sum). Fix T > 0, an integer n ≥ 1, and ε > 0. Set ∆t := T /n and
sm := (m − 1)∆t for m = 1, . . . , n. For each m ≥ 2, choose a finite dimension dm ≥ 2 and Hermitian
matrices Am , Bm ∈ Herm(Cdm ) with ω(Am ) ≤ 1, ∥Bm ∥op ≤ 1, and ∥Tsm Am (Bm )∥op ≥ ψstat (sm ) − ε.
(By the block-doubling construction of Lemma 2.1, we may simultaneously ensure ω(Bm ) =
∥Bm ∥op ≤ 1 and ω(Tsm Am (Bm )) = ∥Tsm Am (Bm )∥op .) Define the block-diagonal Hamiltonian
L
L
(m)
Hn (t) := nm=2 Hn (t) on Hn := nm=2 Cdm by



Am ,

t ∈ [0, sm ),
t ∈ [sm , sm + ∆t),
t ∈ [sm + ∆t, T ].

Hn(m) (t) := Bm ,


0,

5

(22)


(m)

Since Hn (t) is block-diagonal, ∥Hn (t)∥op = maxm ∥Hn (t)∥op ≤ 1 (shifting each Am by a scalar
R
multiple of I so ∥Am ∥op = ω(Am ) ≤ 1), and ω(Hn (t)) ≤ 1 for all t ∈ [0, T ]; hence 0T ∥Hn (t)∥op dt ≤
R
T and 0T ω(Hn (t)) dt ≤ T .
For any m ∈ {2, . . . , n} and any t = sm + τ with τ ∈ [0, ∆t), the integrated generator on block
(m)
(m)
m is Fn (t) = sm Am + τ Bm , so ω(Fn (t) − sm Am ) = τ ω(Bm ) ≤ τ . By Lemma 3.1,
3
3
∥TFn (t) (Hn (t))∥op ≥ ∥TF (m) (t) (Bm )∥op ≥ ∥Tsm Am (Bm )∥op − τ ≥ ψstat (sm ) − ε − τ.
n
2
2

(23)

Integrating over τ ∈ [0, ∆t) and summing over m = 2, . . . , n yields
Z T
0

∥TFn (t) (Hn (t))∥op dt ≥ ∆t

n
X

ψstat (sm ) − εT −

m=2

3T 2
.
4n

(24)

Because ψstat is non-decreasing and bounded by 2, ∆t nm=2 ψstat (sm ) ≥ 0T ψstat (s) ds − 2∆t.
R
Letting n → ∞ and ε → 0 yields Ψop (T ) ≥ 0T ψstat (s) ds. Applying the same construction with
R
block-doubled pairs gives Ψω (T ) ≥ 0T ψstat (s) ds.
R

P

Corollary 3.3 (Certified finite-dimensional witness beyond ρ⋆static ). At T = 17/5 = 3.40 and
n = 340 (so ∆t = 1/100), an explicit triangular direct-sum Hamiltonian (22) using 2 × 2 qubit
blocks for sm ≤ 204/100 and 3×3 symmetric Householder qutrit blocks for sm > 204/100 (dimension
P340
m=2 dm = 813, or ≤ 3n = 1020) satisfies ∥Hn (t)∥op ≤ 1, ω(Hn (t)) ≤ 1, and
Z 17/5
0

∥TFn (t) (Hn (t))∥op dt ≥

34789757
51
34534757
17
−
=
> .
7
7
10
2000
10
5

(25)

Proof. At T = 17/5 and n = 340, the penalty term 3T 2 /(4n) equals 51/2000 (Lean check:
lip_penalty_T17_5_n340). Every block lower bound ∥Tsm Am (Bm )∥op ≥ rm is certified in exact
rational interval arithmetic in scripts/verify_zero_float.py
(via exact Taylor enclosures of
p
ϕ(sm ) and ϕ(2sm ), exact rational interval enclosures of q(1 − 2q), and exact Rayleigh quotients),
P
7
7
giving ∆t 340
m=2 rm ≥ 34789757/10 . Subtracting 51/2000 leaves 34534757/10 > 17/5, a margin
of 534757/107 > 0.0534 (Lean: triangular_finite_n_beats_T).
Theorem 3.4 (Contrast with the single qubit: certified static bracket and gain). For the
monotone
RT
static
qubit static envelope η̃2 (x) := sup0≤u≤x η2 (u), the static threshold ρ2
:= inf{T > 0 : 0 η̃2 (s) ds ≥
T } satisfies the exact rational bracket
3525
3510
< ρstatic
≤
.
2
1000
1000

(26)

Conditional on the published qubit correlation threshold ρqubit ≈ 6.2106 (≥ 621/100) of [1], correlation delivers a one-step gain exceeding 76% (since 621/100 > 1.76 × 3525/1000), whereas
Theorem 3.2 shows that the universal dimension-free one-step correlation gain collapses identically
to 0%.
Proof. First, for all x ≥ 5/2, η2 (x)2 = 1 − sin(2x)/x + sin2 (x)/x2 ≤ 1 + 1/x + 1/x2 ≤ 39/25 <
(125965/100000)2 (Lean: eta2_tail_sq_le_peak_sq), so η2 (x) ≤ ehi := 125965/100000 for all
R 1/2
x ≥ 5/2. Second, writing the centered symbol ϕ̃(2u) := e−iu ϕ(2u) = eiu − −1/2 e2isu ds, we have
R 1/2

R 1/2

d
| du
ϕ̃(2u)| = |ieiu − −1/2 2ise2isu ds| ≤ 1 + −1/2 2|s| ds = 3/2. By the reverse triangle inequality,

|η2 (u) − η2 (u′ )| ≤ |ϕ̃(2u) − ϕ̃(2u′ )| ≤ 32 |u − u′ | for all u, u′ ≥ 0. Applying this 3/2-Lipschitz enclosure
together with exact rational Taylor enclosures of sin and cos on uniform grids of nlo = 6000 cells on
[0, 3510/1000] (using the analytical tail cap ehi only on cells whose left endpoint satisfies a ≥ 5/2,
with no clamp for a < 5/2) and nhi = 4500 cells on [0, 3525/1000] (crediting the peak witness
elo := 12595/10000 at xpk := 20428/10000 only on cells with left endpoint a ≥ xpk ) yields
Z 3510/1000
0

3510
η̃2 (s) ds <
1000

and
6

Z 3525/1000
0

η̃2 (s) ds >

3525
.
1000

(27)


Because η̃2 is non-decreasing, G(T ) := 0T η̃2 (s) ds − T is convex on [0, ∞) with G(0) = 0;
hence G(3510/1000) < 0 implies G(T ) < 0 for all T ∈ (0, 3510/1000], establishing ρstatic
∈
2
(3510/1000, 3525/1000]. The ratio bound 621/100 > (176/100)(3525/1000) is checked in Lean as
qubit_static_bracket_and_gain.
R

4

Dido-Commutator Lower-Bound Hierarchy and Schatten-p Separation

At small cumulative action T → 0+ , TF (t) (H(t)) = 2i [F (t), H(t)]+O(T 2 ∥H∥op ) (from expanding (2):
R
eiA Be−iA = B + i[A, B] + O(A2 ) and 01 eisA Be−isA ds = B + 2i [A, B] + O(A2 ), leaving 2i [A, B]).
This motivates the scale-invariant leading-order commutator constant
1
Cd :=
sup
2
H∈L∞ ([0,T ],Herm(Cd )) 2T

Z T Z t


0

(28)

dt.

H(s) ds, H(t)
0

op

∥H(t)∥op ≤1

The naive static bound ∥[F (t), H(t)]∥op ≤ 2∥F (t)∥op ∥H(t)∥op ≤ 2t gives Cd ≤ 1/2 for every d ≥ 2.
Moreover, Cd is non-decreasing in d, since any H ∈ L∞ ([0, T ], Herm(Cd )) embeds isometrically into
Herm(Cd+1 ) via H(t) 7→ H(t) ⊕ 0.
Proposition 4.1 (Qubit Dido constant). For d = 2, C2 = 1/π.
Proof. Identify traceless 2 × 2 Hermitian matrices with R3 via X = x · σ, so that ∥X∥op = ∥x∥2
and 12 ∥[F, H]∥op = ∥f × h∥2 . (Scalar identity components vanish inside the commutator and can
R
only reduce the traceless norm.) Writing f (t) = 0t h(s) ds with ∥h(s)∥2 ≤ 1, set r(t) := ∥f (t)∥2 ,
and define the running maximum r̃(t) := max0≤s≤t r(s). Then r̃ is non-decreasing and 1-Lipschitz
˙
with r̃(0) = 0 and x := r̃(T ) = max
q 0≤t≤T r(t). On the open set {r(t) < r̃(t)} we have r̃(t) = 0
˙
˙ 2 ; on {r(t) = r̃(t)} we have ṙ(t) = r̃(t)
and ∥f × h∥2 ≤ r(t) ≤ r̃(t) = r̃(t) 1 − r̃(t)
a.e. (and on
q

˙ 2 . By the
{r(t) = 0}, f × h = 0 and r̃˙ = 0 a.e.) and ∥f × h∥2 ≤ r(t) 1 − ṙ(t)2 = r̃(t) 1 − r̃(t)
two-dimensional Cauchy-Schwarz inequality, for every t ∈ [0, T ],
p

q

˙ 2+
r̃(t) 1 − r̃(t)

q

˙ ≤
x2 − r̃(t)2 r̃(t)

q

˙ 2 + r̃(t)
˙ 2 = x.
r̃(t)2 + x2 − r̃(t)2 1 − r̃(t)


(29)

Integrating from t = 0 to T and substituting u = r̃(t) (with r̃(0) = 0 and r̃(T ) = x) yields
Z T
0

∥f (t) × h(t)∥2 dt ≤ xT −

Z xp
0

x2 − u2 du = xT −

π 2 T2
x ≤
,
4
π

(30)

2

2
completing the square as xT − π4 x2 = Tπ − π4 (x − 2T
π ) . Equality is attained by the unit-speed
T
semicircle f (t) = π (sin(πt/T ), 1 − cos(πt/T ), 0), for which (f × ḟ )z = Tπ (1 − cos(πt/T )) ≥ 0 and
1 RT
∥f × ḟ ∥2 dt = 1/π.
T2 0

Proposition 4.2 (Strict qutrit separation C3 > C2 ). There exist four explicit real-symmetric
rational matrices A0 , A1 , A2 , A3 ∈ Sym3 (Q) with ∥Ak ∥op < 1 (certified via eight exact rational
3 × 3 LDLT factorizations of I3 ± Ak > 0) such that the four-step piecewise-constant Hamiltonian
H(t) = Ak on [k/4, (k + 1)/4) satisfies
C3 ≥
where Fk :=

3
1 X
31832
1
322
>
> = C2 ,
[Fk , Ak ] op ≥
32 k=1
1000
100000
π

Pk−1

j=0 Aj .

7

(31)


Proof. The matrices A0 , . . . , A3 and rational test vectors uk , vk ∈ Q3 (k = 1, 2, 3) are stored
in certs/fer_sharpness_certs.json. Exact verification in scripts/verify_zero_float.py
confirms: (i) I3 − Ak and I3 + Ak admit exact rational LDLT factorizations with strictly positive pivots, proving ∥Ak ∥op < 1; and (ii) for each k ∈ {1, 2, 3}, ⟨uk , [Fk , Ak ]vk ⟩ > 0 and
⟨uk , [Fk , Ak ]vk ⟩2 ≥ rk2 ∥uk ∥22 ∥vk ∥22 , hence ∥[Fk , Ak ]∥op ≥ rk .
3
X

[Fk , Ak ] op ≥ r1 + r2 + r3 ,

(32)

k=1

giving (r1 + r2 + r3 )/32 ≥ 322/1000 > 31832/100000 > 1/π using π > 314159/100000 (Lean:
pi_inv_bound_and_c3_separation).
Theorem 4.3 (Even-dimension Dido-commutator lower bounds). For every integer m ≥ 2 (d =
2m):
1. Discrete (m + 1)-step bound: C2m ≥
1/2, so limd→∞ Cd = 1/2).

m
(strictly increasing in m and converging to
2(m + 1)

m−1
1
1
+
(giving C4 ≥ 14 + 4π
> 3295/10000,
2m
πm2
1
1
C6 ≥ 13 + 9π
> 3686/10000, and C8 ≥ 38 + 16π
> 3948/10000, all strictly above 1/π and
m
1
strictly increasing in m). Moreover, 2(m+1) > m−1
2m + πm2 strictly for every m ≥ 2.

2. Equal-split continuous bound: C2m ≥

3. Optimized m = 2 split: C4 ≥

1
366
>
(exceeding the discrete m = 2 bound 1/3).
4(1 − 1/π)
1000

(Note that these establish C2 < Cd for all d ≥ 3 and strictly increasing lower bounds toward 1/2;
proving C3 < C4 or C2m < C2m+2 would require upper bounds on Cd for d ≥ 3, which remain
open.)
2
Proof. For (1), take H = m
r=1 C and define m + 1 piecewise-constant steps of equal length
L
m
∆t = 1/(m + 1): set A1 := r=1 σz , and for each k = 2, . . . , m + 1, define Ak to act as 0 on
blocks r < k − 1, as σx on block r = k − 1, and as σz on blocks r ≥ k. Clearly ∥Ak ∥op = 1 for
P
all k = 1, . . . , m + 1. For k ≥ 2, the prefix sum Fk−1 := k−1
j=1 Aj equals (k − 1)σz on block k − 1
and commutes with Ak on every other block, so ∥[Fk−1 , Ak ]∥op = ∥[(k − 1)σz , σx ]∥op = 2(k − 1)
P
(and 0 at k = 1). Summing 2 m
j=0 j = m(m + 1) (Lean: two_mul_sumRange) and dividing by
m
2(m + 1)2 gives C2m ≥ 2(m+1)
(strictly increasing in m, Lean: triangular_ratio_strict_mono,
and strictly below 1/2, Lean: triangular_ratio_lt_half). Combining with Cd ≤ 1/2 yields
limd→∞ Cd = 1/2.
For (2), partition [0, 1] into m equal subintervals Ir := [(r − 1)/m, r/m) (r = 1, . . . , m) on
L
2
H= m
r=1 C . On block r, define

L

H

(r)

(t) :=




σ z ,

h (t − (r − 1)/m),

r


0,

t ∈ [0, (r − 1)/m),
t ∈ Ir ,
t ∈ [r/m, 1],

(33)

where h1 (τ ) := (cos(πmτ ), sin(πmτ ), 0) · σ is the optimal unit-speed qubit Dido control of length
1/m on block r = 1, and hr ≡ σx for r ≥ 2. Clearly ∥H(t)∥op = 1 for all t ∈ [0, 1]. Block r = 1
1
contributes πm
2 over I1 by Proposition 4.1. On each block r ≥ 2 and t = (r − 1)/m + τ ∈ Ir ,
r−1
r−1
(r)
F (t) = m σz + τ σx , so 12 ∥[F (r) (t), σx ]∥op = r−1
m , contributing m2 over Ir . Summing over
r = 1, . . . , m yields
C2m ≥

m
X
1
r−1
1
m(m − 1)
m−1
1
+
=
+
=
+
.
2
2
2
2
πm
m
πm
2m
2m
πm2
r=2

8

(34)


πm−2(m+1)
m
1
The dominance 2(m+1)
− ( m−1
2m + πm2 ) = 2πm2 (m+1) > 0 holds for all m ≥ 2 since 2(m + 1) < πm
(Lean: discrete_dominates_equal_split_m). The equal-split bound is also strictly increasing for
all m ≥ 2, because its forward difference is πm(m+1)−2(2m+1)
> 0 (since πm(m + 1) > 3m2 + 3m >
2πm2 (m+1)2
4m + 2 for m ≥ 2).
For (3), taking m = 2 with I1 = [0, s1 ) and I2 = [s1 , 1] yields C4 ≥ s21 /π + s1 (1 − s1 ), which
1
π
1
π
∈ (0, 1). Because 4(π−1)
attains its maximum 4(1−1/π)
= 4(π−1)
at s1 = 2(1−1/π)
is decreasing in π,
evaluating at πhi := 31416/10000 > π proves C4 > 366/1000, and evaluating the equal-split lower
bounds at πhi proves C4 > 3295/10000, C6 > 3686/10000, and C8 > 3948/10000 (verified in both
scripts/verify_zero_float.py and Lean: dido_even_hierarchy_beats_inv_pi).

Theorem 4.4 (Schatten-p norm separation). Define the rescaled Schatten-p norm ∥X∥sp :=
2−1/p ∥X∥Sp for 1 ≤ p < ∞ (and ∥X∥s∞ := ∥X∥op ), which coincides with ∥X∥op on traceless qubits
√
and with ∥X∥hs := ∥X∥F / 2 at p = 2. Let
1
sup
Csp := sup
2
d≥2 H∈L∞ ([0,T ],Herm(Cd )) 2T

Z T Z t


dt

H(s) ds, H(t)
0

0

(35)

sp

∥H(t)∥sp ≤1

be the corresponding leading-order commutator constant across all finite dimensions d ≥ 2 (independent of T > 0 by scaling). Then:
1. At p = 2, Cs2 = 1/π identically across all finite dimensions d ≥ 2.
2. For every p ∈ [1, ∞) and every integer n ≥ 2, the n-step triangular direct sum yields
n(n − 1)
2

Pn

r=1 r

1/p

 2 ≤ Csp ≤

21/p
.
2

(36)

In particular, at p = 12 and n = 10, Cs12 ≥ 348/1000 > 31832/100000 > 1/π, and
limp→∞ Csp = 1/2.
Proof. For (1), recall the Böttcher-Wenzel inequality [6, 10]: for any X, Y ∈ Herm(Cd ), ∥[X, Y ]∥2F ≤
⟩F
X (for X =
2∥X∥2F ∥Y ∥2F . Applying this to Y⊥ := Y − ⟨X,Y
̸ 0, using [X, Y⊥ ] = [X, Y ]) yields the
∥X∥2F
orthogonal-projection refinement
∥[X, Y ]∥2F ≤ 2 ∥X∥2F ∥Y ∥2F − ⟨X, Y ⟩2F .

(37)


q

Since ∥Z∥2hs = ∥Z∥2F /2, this reads 12 ∥[F, H]∥hs ≤ ∥F ∥2hs ∥H∥2hs − ⟨F, H⟩2hs . Setting r(t) :=
∥F (t)∥hs , when ∥H(t)∥hs ≤ 1 we have ṙ(t) = ⟨F (t), H(t)⟩hs /r(t) wherever r(t) > 0, so
1
2 ∥[F (t), H(t)]∥hs ≤ r(t)

q

1 − ṙ(t)2

a.e.

(38)

(both sides vanish when r(t) = 0). Applying the exact running-maximum Cauchy-Schwarz proof of
Proposition 4.1 gives Cs2 ≤ 1/π, and the qubit semicircle attains equality, so Cs2 = 1/π for every
d ≥ 2.
For (2), the upper bound follows from ∥[F, H]∥sp = 2−1/p ∥[F, H]∥Sp ≤ 2−1/p · 2∥F ∥Sp ∥H∥op ≤
R
2 · 21/p ∥F ∥sp ∥H∥sp (as ∥H∥op ≤ ∥H∥Sp = 21/p ∥H∥sp ), which gives 0T 21 ∥[F (t), H(t)]∥sp dt ≤
R
21/p 0T t dt = 21/p T 2 /2. For the lower bound, take n qubit blocks on C2n and define Ak (k = 1, . . . , n)
to act as σx on block k, σz on blocks k + 1, . . . , n, and 0 on blocks 1, . . . , k − 1. Then ∥Ak ∥sp =
(n−k+1)1/p for all k = 1, . . . , n, and on block k the prefix sum is (k−1)σz , so ∥[Fk−1 , Ak ]∥sp = 2(k−1)
with equality (all other blocks commute). Setting H(t) := Ak /∥Ak ∥sp on consecutive intervals
P
P
IRk of length ∆tk := ∥Ak ∥sp gives ∥H(t)∥sp = 1, total time T = nk=1 ∥Ak ∥sp = nr=1 r1/p , and
Ik ∥[F (t), H(t)]∥sp dt = ∥[Fk−1 , Ak ]∥sp (since [Ak , Ak ] = 0). Summing over k = 1, . . . , n yields
k=1 ∥[Fk−1 , Ak ]∥sp
2 ≥
Pn
2
2
k=1 ∥Ak ∥sp

Pn

2

Pn−1

k=0 k
 =
1/p 2
2
r=1 r

Pn

9

n(n − 1)
Pn

r=1 r

 .

1/p 2

(39)


Exact rational upper bounds br satisfying b12
r ≥ r are verified in scripts/verify_zero_float.py,
confirming Cs12 ≥ 348/1000 > 31832/100000 (Lean: schatten_12_beats_inv_pi). Letting p → ∞
1
gives n−1
2n ≤ lim inf p→∞ Csp ≤ lim supp→∞ Csp ≤ 2 for every n ≥ 2; letting n → ∞ proves
limp→∞ Csp = 1/2.

5

Local and Global Qutrit-vs-Ququart Separation

By Paulsen’s characterization of Schur multipliers [13], for any d × d matrix G = (ϕ(aj − ak )), the
completely bounded Schur norm satisfies ∥G∥cb ≤ t whenever there exist Hermitian
P, Q ∈ Herm(Cd )
!
P G
with maxj Pjj ≤ t, maxj Qjj ≤ t, and the 2d × 2d block matrix
positive semidefinite.
G∗ Q
Moreover, ∥TA (B)∥op ≤ ∥G∥cb ∥B∥op for all B ∈ Herm(Cd ).
Lemma 5.1 (Orthogonal-block 3 × 3 perturbation bound). Let E = (ejk ) ∈ Herm(C3 ) have zero
diagonal. Then for every H ∈ Herm(C3 ),


∥E ⊙ H∥op ≤ min |e01 | + max(|e02 |, |e12 |), |e12 | + max(|e01 |, |e02 |), |e02 | + max(|e01 |, |e12 |) ∥H∥op .
(40)
Proof. Decompose E = E01 + Erow 3 , where E01 carries only entries (0, 1), (1, 0) and Erow 3 carries
(0, 2), (1, 2), (2, 0), (2, 1). For E01 , ∥E01 ⊙ H∥op = |e01 | |H01 | ≤ |e01 | ∥H∥op . For Erow 3 , write
h := (H02 , H12 )T ∈ C2 (so ∥h∥2 ≤ ∥H∥op ). Then Erow 3 ⊙ H is a block anti-diagonal matrix with offdiagonal block b := (e02 H02 , e12 H12 )T , whose operator norm equals ∥b∥2 ≤ max(|e02 |, |e12 |) ∥h∥2 ≤
max(|e02 |, |e12 |) ∥H∥op (Lean: orth_block_diag_scale_bound). The triangle inequality gives the
first term; permuting coordinates gives the other two.
Lemma 5.2 (Exact Haagerup norm of the hollow all-ones matrix J3 − I3 ). ∥J3 − I3 ∥cb = 4/3,
where J3 is the 3 × 3 all-ones matrix.
Proof. For the upper bound, set P = Q := I3 + 13 J3 , which has
diagonal entries 4/3 and off-diagonal
!
P
J3 − I3
entries 1/3. The 6 × 6 Hermitian block
is positive semidefinite if and only if
J3 − I3
P
both P − (J3 − I3 ) and P + (J3 − I3 ) are positive semidefinite. After clearing the denominator 3,
these quadratic forms are exact sums of squares:
4(v12 + v22 + v32 ) − 4(v1 v2 + v1 v3 + v2 v3 ) = 2 (v1 − v2 )2 + (v1 − v3 )2 + (v2 − v3 )2 ≥ 0,

(41)

4(v12 + v22 + v32 ) + 8(v1 v2 + v1 v3 + v2 v3 ) = 4(v1 + v2 + v3 )2 ≥ 0.

(42)


Both identities and nonnegativity statements are checked in Lean (j3_haagerup_minus_sos,
j3_haagerup_minus_psd, j3_haagerup_plus_sos, j3_haagerup_plus_psd). For the matching
lower bound, take the unitary Householder reflection H0 := 23 J3 − I3 (eigenvalues 1, −1, −1,
so ∥H0 ∥op = 1). Then (J3 − I3 ) ⊙ H0 = 23 (J3 − I3 ) has eigenvalues 4/3, −2/3, −2/3, giving
∥J3 − I3 ∥cb ≥ ∥(J3 − I3 ) ⊙ H0 ∥op = 4/3.
Theorem 5.3 (Certified boundary and global qutrit-vs-ququart separation). The qutrit (d = 3)
and ququart (d = 4) static operator-norm functions satisfy:
1. Boundary separation at x = 5: sup ∥G(−5, b, 5)∥cb ≤
b∈[0,5]

2. Global all-energy separation: sup ψ3op (x) ≤
x≥0

1558
1568
<
≤ ψ4op (5).
1000
1000

165
167
<
≤ ψ4op (8).
100
100

Moreover, by Theorem 2.3, even the asymptotic hollow all-ones limit 2 − 2/d strictly exceeds the
global qutrit ceiling for every d ≥ 6 (since 2 − 2/6 = 5/3 > 165/100).
10


Proof. By shift invariance and permutation symmetry of eigenvalues, any qutrit spectrum a1 ≤
a2 ≤ a3 is equivalent to (0, u, u + v) with u, v ≥ 0. Moreover, if u > v, replacing A by −A
(and shifting by u + v) maps (0, u, u + v) to (0, v, u + v) while preserving the static norm, since
T−A (B) = TA (B) (as ϕ(−z) = ϕ(z)) and ∥X∥op = ∥X∥op . Hence we may assume 0 ≤ u ≤ v. We
partition {(u, v) : 0 ≤ u ≤ v} into three regions with cutoff ucut = vcut = 15:
• Region A (u ≥ 15, v ≥ 15): Let Da := diag(eiaj ). By Lemma 2.2, E := G(0, u, u +
v) − Da (J3 − I3 )Da∗ satisfies |e01 | ≤ 2/15, |e12 | ≤ 2/15, and |e02 | ≤ 2/30. By Lemmas 5.1 and 5.2, ∥G ⊙ H∥op ≤ (4/3 + 4/15)∥H∥op = (8/5)∥H∥op < (165/100)∥H∥op (Lean:
global_d3_tail_regionA_le_165).
• Region B (0 ≤ u ≤ 15, v ≥ 15): Apply the unitary diagonal similarity D = diag(1, 1, e−iv )
(multiplying column 3 by eiv and row 3 by e−iv , leaving ∥ · ∥cb and ∥ · ∥op invariant) and
compare with the limit matrix




0
ϕ(u) e−iu


Glim (u) := ϕ(u)
0
1 .
eiu
1
0

(43)

By Lemma 2.2 and Lemma 5.1, the difference satisfies ∥E ⊙ H∥op ≤ max(2/v, 2/(u +
v))∥H∥op ≤ (2/15)∥H∥op . On [0, 15], 119 adaptive exact rational Haagerup (P, Q, t) certificates (each verified by exact complex Hermitian 6 × 6 LDLT factorization, plus the tail bound
4/3 + 2/15 = 22/15 ≤ 1485/1000 for u ≥ 15, Lean: global_d3_tail_glim_le_1485) prove
∥Glim (u)∥cb ≤ 1485/1000. Thus ∥G ⊙ H∥op ≤ (1485/1000 + 2/15)∥H∥op ≤ (165/100)∥H∥op
(Lean: global_d3_tail_regionB_le_165).
• Region C (0 ≤ u ≤ v ≤ 15): An adaptive dyadic partition of 5854 rectangles covers
{(u, v) ∈ [0, 15]2 : u ≤ v} with zero gaps (verified via exact 2D coordinate-compressed prefix
sums in scripts/verify_zero_float.py). On every rectangle, an exact rational Haagerup
(P, Q, t) certificate (verified by exact complex Hermitian 6×6 LDLT factorization shifted down
by the Gershgorin interval half-width error via Weyl’s inequality) combined with Lemmas 2.2
and 5.1 proves ∥G ⊙ H∥op ≤ (165/100)∥H∥op .
For the boundary family a = (−5, b, 5) with b ∈ [0, 5], 60 adaptive exact rational Haagerup
(P, Q, t) certificates (each verified by exact 6 × 6 complex Hermitian LDLT factorization) prove
supb∈[0,5] ∥G(−5, b, 5)∥cb ≤ 1558/1000. Finally, two explicit rational Householder reflections H =
2vv ∗ /∥v∥22 − I4 (v ∈ Q(i)4 ) with certified Rayleigh quotients at a = (−5, −192/100, 107/100, 5) and
a = (−8, −8/3, 8/3, 8) prove ψ4op (5) ≥ 1568/1000 (numerical value 1.569137) and ψ4op (8) ≥ 167/100
(numerical value 1.672122).
Remark 5.4 (Calibration of the local and global separations). Item (1) of Theorem 5.3 certifies
separation against the extremal-endpoint qutrit family a = (−5, b, 5), while Item (2) holds unconditionally over all triples (a1 , a2 , a3 ) ∈ R3 and all energies x ≥ 0. In our numerical scan, the
un-enveloped quantity maxb∈[0,x] ∥G(−x, b, x)∥cb peaks near x ≈ 4.75, b = 0 with value ≈ 1.5516,
consistent with both bounds.

6

Summary of Verified Bounds and Four-Layer Verification

Table 1 summarizes the main quantitative bounds established in this work alongside the published
benchmarks of [3, 7, 2, 1].
All computational and formal artifacts are organized into four independent verification layers:
1. Layer 1 (Zero-float exact rational verification). Our script verify_zero_float.py
(in scripts/) executes with zero floating-point AST nodes (AST=(0,0,0)), zero float tokens
in the input certificate (cert_floats=0), and zero float objects in the output summary
11


Table 1: Summary of exact and certified bounds for the Fer step superoperator and commutator
hierarchy.
Quantity

Certified Value / Bound

Source / Method

Qubit static threshold ρstatic
2
Qubit correlated ρqubit
All-d 1-step Ψop (T ), Ψω (T )
Finite-n witness (n = 340)
Asymptotic ceiling ψstat (x)
Qubit Dido constant C2
Qutrit Dido constant C3
Discrete/cont. C2m bounds
Optimized m = 2 split C4
Schatten-12 constant Cs12
Global supx≥0 ψ3op (x)
Boundary x = 5 family (d = 3)
Witnesses ψ4op (5), ψ4op (8)

(3510/1000, 3525/1000]
≈ 6.2106 (> 1.76 ρstatic
)
2
RT
ψ
(s)
ds
(0%
gain)
stat
0
(n)
K1 (17/5) ≥ 34534757/107
2 − π/x ≤ ψstat (x) ≤ 2
1/π ≈ 0.318310
≥ 322/1000 > 1/π
1
m
> m−1
≥ 2(m+1)
2m + πm2
1
≥ 4(1−1/π) > 366/1000
≥ 348/1000 > 1/π
≤ 165/100
≤ 1558/1000
≥ 1568/1000, ≥ 167/100

Theorem 3.4 (exact Q)
Published [1]
Theorem 3.2
Corollary 3.3
Theorem 2.3
Proposition 4.1
Proposition 4.2 (8 LDLT )
Theorem 4.3
Theorem 4.3
Theorem 4.4 (n = 10)
Theorem 5.3 (5973 LDLT )
Theorem 5.3 (60 LDLT )
Theorem 5.3 (exact Q(i))

(summary_floats=0), relying solely on exact Fraction and big-integer arithmetic. It independently checks the qubit static bracket (10500 exact Taylor cells with no clamp on
a < 5/2 and peak credit only for a ≥ xpk ), the four-step rational C3 witness (8 real symmetric
3 × 3 LDLT factorizations and 3 squared Rayleigh quotients), the equal-split (C4 , C6 , C8 ),
optimized m = 2 (C4 ), and discrete m/(2(m + 1)) bounds, the Schatten-12 rational power
upper bounds, all 339 active blocks of the finite-n triangular witness at T = 17/5, exact
2D coordinate-compressed coverage of [0, 15]2 ∩ {u ≤ v}, all 6033 complex Hermitian 6 × 6
LDLT certificates (with Hermiticity checks and Gershgorin/Weyl diagonal shifts), the exact
J3 − I3 identity, both d = 4 Householder witnesses against 1568/1000 and 167/100, and exact
normalized-statement linkage to 9 named Lean theorems. It supports byte-identical --check
replay against certs/verify_summary.sha256.
2. Layer 2 (Adversarial independent test suite). The suite tests/test_adversarial.py
(executed under pytest -v -W error) validates the Schur-multiplier formula directly against
matrix exponentials via 24-point Gauss-Legendre quadrature, checks block-doubling norm
equality across d ∈ {2, 3, 4, 6, 8}, reproduces the qubit static bracket and the Bagnasacco and
Giovannetti variational threshold, simulates all 339 active blocks of the finite-n triangular
witness with matrix exponentials, verifies the discrete (m + 1)-step indexing and the exact
lower bound ∥J3 − I3 ∥cb ≥ 4/3, verifies the orthogonal-block bound on 100 random Hermitian
contractions, confirms the bilinear phase-vector identity for 2 − π/x up to x = 100, runs
tampered-certificate negative controls, and replays Layer 1 --check.
3. Layer 3 (Pure-Init Lean 4.36.0 checks). The file lean/FerSharpness.lean (compiled
under lake build --wfail and freshly re-checked with lake env leanchecker --fresh on
both FerSharpness and AuditAxioms) checks 26 cleared-denominator integer/natural arithmetic, sum-of-squares, and rational-interval lemmas using strictly axioms within [propext,
Quot.sound], with zero sorry, zero Classical.choice, and zero native_decide.
4. Layer 4 (Typeset manuscript and checksum manifest). This manuscript compiles
cleanly to A4 PDF with zero warnings, overfull boxes, or underfull boxes, and all release files
(excluding build caches) are sealed by SHA256SUMS.
Formalization boundary. Our pure-Init Lean 4.36.0 module checks elementary cleareddenominator arithmetic over Z and N: exact sum-of-squares PSD proofs for P ±(J3 −I3 ), the integer
max identity underlying block doubling, the triangular summation identity, the orthogonal-block
norm-squared inequality, the rational derivative tail bound 1+1/z +2/z 2 < 3/2 for z ≥ 5, dominance
12


of m/(2(m + 1)) over (m − 1)/(2m) + 1/(πm2 ) (using the fixed rational πlo = 314159/100000), and
the rational comparison inequalities linking verifier outputs to the stated thresholds (using the
fixed rational bounds πlo = 314159/100000 and πhi = 31416/10000, without formalizing π itself).
All operator-theoretic and analytic theorems (Duhamel differentiation, spectral theorem, Paulsen’s
Schur-multiplier characterization, Böttcher-Wenzel, and Dido’s isoperimetric inequality) are proved
mathematically in Sections 2 to 5 and are not formalized in Lean.

References
[1] Lorenzo Bagnasacco and Vittorio Giovannetti. Fer expansion converges almost twice as far as
Magnus for qubits, 2026.
[2] Lorenzo Bagnasacco and Vittorio Giovannetti. Improved convergence radius of the Fer
expansion for Hermitian generators, 2026.
[3] Sergio Blanes, Fernando Casas, José A. Oteo, and José Ros. Magnus and Fer expansions for
matrix differential equations: the convergence problem. Journal of Physics A: Mathematical
and General, 31(1):259-268, 1998.
[4] Sergio Blanes, Fernando Casas, José A. Oteo, and José Ros. The Magnus expansion and some
of its applications. Physics Reports, 470(5-6):151-238, 2009.
[5] Viktor Blåsjö. The isoperimetric problem. American Mathematical Monthly, 112(6):526-566,
2005.
[6] Albrecht Böttcher and David Wenzel. The Frobenius norm and the commutator. Linear
Algebra and its Applications, 429(8-9):1864-1885, 2008.
[7] Fernando Casas. Sufficient conditions for the convergence of the Magnus expansion. Journal
of Physics A: Mathematical and Theoretical, 40(50):15001-15017, 2007.
[8] François Fer. Résolution de l’équation matricielle U̇ = pU par produit infini d’exponentielles
matricielles. Bulletin de la Classe des Sciences, Académie Royale de Belgique, 44:818-829,
1958.
[9] Gyula Lakos. Convergence estimates for the Magnus expansion II. C ∗ -algebras, 2019.
[10] Zhiqin Lu. Normal scalar curvature conjecture and its applications. Journal of Functional
Analysis, 261(5):1284-1308, 2011.
[11] Wilhelm Magnus. On the exponential solution of differential equations for a linear operator.
Communications on Pure and Applied Mathematics, 7(4):649-673, 1954.
[12] Per Christian Moan and Jitse Niesen. Convergence of the Magnus series. Foundations of
Computational Mathematics, 8(3):291-301, 2008.
[13] Vern I. Paulsen. Completely Bounded Maps and Operator Algebras, volume 78 of Cambridge
Studies in Advanced Mathematics. Cambridge University Press, Cambridge, 2002.

13
