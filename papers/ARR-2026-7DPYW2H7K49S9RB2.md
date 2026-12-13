# Universal N-Fold Factorization, the Dual Bohr-Bochner Chiral Rectification Law, Driven Optical Bloch Curvature, and Goldilocks Over-Dephasing Windows for Non-Detailed-Balance Lindblad Semigroups

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7DPYW2H7K49S9RB2/](https://airr.science/papers/ARR-2026-7DPYW2H7K49S9RB2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7DPYW2H7K49S9RB2/ARR-2026-7DPYW2H7K49S9RB2-v1.pdf](https://airr.science/papers/ARR-2026-7DPYW2H7K49S9RB2/ARR-2026-7DPYW2H7K49S9RB2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7DPYW2H7K49S9RB2` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** Bakry-Emery curvature, Lindblad semigroups, chiral curvature rectification, Cauchy-Bochner kernel, Bohr spectrum, Optical Bloch equations, Goldilocks over-dephasing window, quantum Zeno deficit, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.15/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267dpyw2h7k49s9rb2.v1](https://n2t.net/ark:/77985/a1arr20267dpyw2h7k49s9rb2.v1)

## How to Cite

> Lluis Eriksson (2026). Universal N-Fold Factorization, the Dual Bohr-Bochner Chiral Rectification Law, Driven Optical Bloch Curvature, and Goldilocks Over-Dephasing Windows for Non-Detailed-Balance Lindblad Semigroups. AIRR.SCIENCE, ARR-2026-7DPYW2H7K49S9RB2 (v1). https://airr.science/papers/ARR-2026-7DPYW2H7K49S9RB2/

```bibtex
@article{arr_2026_7dpyw2h7k49s9rb2,
  author  = {Lluis Eriksson},
  title   = {{Universal N-Fold Factorization, the Dual Bohr-Bochner Chiral Rectification Law, Driven Optical Bloch Curvature, and Goldilocks Over-Dephasing Windows for Non-Detailed-Balance Lindblad Semigroups}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7DPYW2H7K49S9RB2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7DPYW2H7K49S9RB2/},
}
```

## Abstract

We establish four exact structural theorems governing the completely bounded Bakry-Emery Ricci curvature kappa_cb(L_H) of driven, non-detailed-balance finite-dimensional Gorini-Kossakowski-Sudarshan-Lindblad (GKSL) semigroups L_H(X) = i[H,X] + L_0(X) on M_N(C), resolving both open problems raised in ARR-2026-6CP940BKE88ET8R2 and opening the non-unital thermal regime. First (Universal N-Fold Factorization), for any GKSL generator on M_N(C) (unital or non-unital, Hermitian or non-Hermitian jumps), the commutator map Phi satisfies Phi^* Phi = I_{N(N^2-1)} + N mu^* mu with exact singular values {1, N} and multiplicities (N(N^2-2), N), yielding simultaneous congruences G_1 = Phi^*(G_1_tilde x I_N)Phi and G_2^coh = Phi^*(G_2^coh_tilde x I_N)Phi, where G_1_hat = (1/2) sum g_a c_a c_a^*, G_1_tilde = G_1_hat^T, G_2^coh_hat = (1/2)[D_H, G_1_hat], and G_2^coh_tilde = (G_2^coh_hat)^T. Consequently, S_full = G_1^{-1/2} G_2^coh G_1^{-1/2} has exact N-fold spectral multiplicity and reduces unconditionally to the (N^2-1)-dimensional hyperbolic commutator S_tilde = -sinh((1/2) ad_{log G_1_hat})(D_H). Second (Dual Bohr-Bochner Chiral Rectification Law), via dual invariant-subspace compression and Cauchy interlacing we prove the sharp universal ceiling R_chiral(L_0, H) <= min(2 b(H), m(G_1_hat) - 1) <= N(N-1), strictly improving the naive trace bound N^2 - 2 for all N >= 3, forcing universal two-band rigidity (R_chiral <= 2 in every dimension N >= 2) and universal two-scale achirality (m(G_1_hat) <= 2 => R_chiral = 1), and attained exactly at finite positive rates by detailed-balance Hermitian jumps via the Cauchy-Bochner kernel A_{pq} = (1 + (i/2)(mu_q - mu_p))^{-1} > 0. Explicit all-rational Q(i) witnesses achieve R = 2, 3, 4, 6, 12, including a direct 24x24 anharmonic qutrit (H = diag(0, 1, 5)) with exact R = 6 and a depolarizing-boosted positive-curvature qutrit diode (R > 5/2, numerically 2.674) flipping sign from kappa_cb(+5H) > +2 to kappa_cb(-5H) < -1. Third (Driven Optical Bloch Equations), we derive the exact U(1)-adapted 6x6 block reduction of driven thermal amplitude damping plus dephasing, proving exact Bohr-Bloch detuning invariance (dG_2/dDelta = 0), the closed-form gamma_phi = 0 Rabi positivity threshold Omega_crit^2(gamma_down, gamma_up), the exact T = 0 phase structure including both an undriven dephasing discontinuity kappa_cb(gamma_down, 0, gamma_phi, 0) = min(gamma_down/2, 2 gamma_phi) (gamma_phi > 0) vs gamma_down/2 (gamma_phi = 0) and the discontinuous Rabi catastrophe kappa_cb = -inf for all Omega != 0, gamma_phi >= 0, and an exact three-tier T -> 0+ critical-exponent hierarchy (-Omega^2/gamma_up, -|Omega|sqrt(gamma_phi/gamma_up), and -|Omega|(gamma_down/gamma_up)^{1/4} via exact 3x3 (+) 3x3 decoupling, uniquely attained at the AM-GM optimal dephasing rate gamma_phi^* = (1/2)sqrt(gamma_down gamma_up)). Fourth (Goldilocks Over-Dephasing Windows and Universal Zeno Tail Law on K_N(gamma)), for driven complete-graph semigroups K_N(gamma) + i[h(J_N - I_N),.] we prove analytically for all N >= 2 the exact SU(N) immunity plateau 1/2 + 1/N^2, exact two-point spectrum {1/2+1/N^2, 3/2}, P_0 W P_0 = 0, exact h-independent slope c_1(N) = (N^2+2)/(2 N^2 (N+1)), exact second-order coherent penalty c_2^coh(N) = N^3(N+2)/(4(N-1)(N+1)^2), global sub-plateau bound on [0,1), and exact gamma -> inf Zeno tail law kappa_cb(K_N(gamma), h) = kappa_inf(N,h) + c_+(N,h)/gamma + O(gamma^{-2}) with kappa_inf(N,h) = 1/2 + 1/N - N^3/(2(N+2)) h^2 and strictly positive c_+(N,h) = (N^3(N^2-2N+4)/(2(N+2)^2)) h^2 + (N^7(3N-2)/(8(N+2)^3)) h^4 > 0, proving unconditionally that the global maximum always lies strictly in gamma_*(N,h) in (1, inf) for every N >= 2 and every h != 0. Dual-verified by 32 standalone zero-Mathlib Lean 4.36.0 theorems and 6 AST-audited zero-float exact Q(i) Python suites.

## Full Text

AIRR.SCIENCE · ARR-2026-7DPYW2H7K49S9RB2 v1 [math-ph] 8 Dec 2026

Universal N -Fold Factorization, the Dual
Bohr–Bochner Chiral Rectification Law, Driven
Optical Bloch Curvature, and Goldilocks
Over-Dephasing Windows for Non-Detailed-Balance
Lindblad Semigroups
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026

Abstract
We establish four exact structural theorems governing the completely bounded Bakry–
Émery Ricci curvature κcb (LH ) of driven, non-detailed-balance finite-dimensional Gorini–
Kossakowski–Sudarshan–Lindblad (GKSL) semigroups LH (X) = i[H, X]+L0 (X) on MN (C),
resolving both open problems raised in [7] and opening the non-unital thermal regime.
First (Universal N -Fold Factorization), for any GKSL generator on MN (C)—unital or
non-unital, with arbitrary Hermitian or non-Hermitian jump operators {Lα }—the canonical
commutator operator Φ : MN (C)0 ⊗ CN → MN (C)0 ⊗ CN (basis-independently identified
with HomC (MN (C)0 , CN ) via the Hilbert–Schmidt inner product) satisfies the exact identity
Φ∗ Φ = IN (N 2 −1) + N µ∗ µ, yielding exact singular values {1, N } with multiplicities (N (N 2 −
e 1 ⊗ IN )Φ and Gcoh = Φ∗ (G
e coh ⊗ IN )Φ.
2), N ) and simultaneous congruences G1 = Φ∗ (G
2
2
P
∗
b1 = 1
e
b T b coh =
Here G
α gα cα cα is the dissipator covariance matrix on MN (C)0 , G1 = G1 , G2
2
1
1
T
2
coh
coh
T
b
e
b ) = [G
e 1 , D ]. Consequently, the full N (N − 1)-dimensional
= (G
2
H
2 [DH , G1 ], and G2
2
−1/2
−1/2
normalized coherent operator Sfull = G1 Gcoh
has exact N -fold spectral multiplicity
2 G1
2
and reduces unconditionally to the (N − 1)-dimensional hyperbolic commutator Se =
b −1/2 G
b coh G
b −1/2 = − sinh( 1 ad
G
2
1
1
2
b1 )(DH ).
log G
Second (Dual Bohr–Bochner Chiral Rectification Law), via dual invariant-subspace compression and Cauchy interlacing we prove the sharp universal bound

b 1 ) − 1 ≤ N (N − 1),
Rchiral (L0 , H) ≤ min 2b(H), m(G
where b(H) = #{|Ei − Ej | > 0} counts the distinct positive Bohr transition frequencies of
b 1 ) = | spec(G
b 1 )| counts the distinct dissipator covariance scales. This strictly
H and m(G
improves the naive traceless dimension bound N 2 − 2 for every N ≥ 3, forces universal
two-band rigidity (Rchiral ≤ 2 for every two-band H in any dimension N ≥ 2) and universal
b 1 ) ≤ 2, Se =
two-scale achirality (m(G
̸ 0 ⇒ Rchiral = 1), and is attained exactly at finite
positive rates by detailed-balance Hermitian jumps via the strictly positive-definite Cauchy–
−1
R∞
Bochner kernel Apq = 1 + 2i (µq − µp )
= 2 0 e−2t ei(µp −µq )t dt. Explicit all-rational
Q(i) realizations achieve R = 2, 3, 4, 6, 12, including a direct 24 × 24 anharmonic qutrit
(H = diag(0, 1, 5)) with exact R = 6 and a depolarizing-boosted positive-curvature qutrit
diode (R > 5/2, numerically 2.674) flipping sign from κcb (+5H) > +2 to κcb (−5H) < −1.
Third (Driven Optical Bloch Equations), we derive the exact U (1)-adapted 6 × 6 block
reduction of driven thermal amplitude damping plus dephasing, proving exact Bohr–Bloch detuning invariance (∂∆ G2 ≡ 0), the closed-form γϕ = 0 Rabi positivity threshold Ω2crit (γ↓ , γ↑ ),
the exact zero-temperature phase structure—including both an undriven dephasing discontiγ
γ
nuity κcb (γ↓ , 0, γϕ , 0) = min( 2↓ , 2γϕ ) (γϕ > 0) vs. 2↓ (γϕ = 0) and the discontinuous Rabi
+
catastrophe κcb ≡ −∞ for all Ω ̸= 0, γϕ ≥ 0—and an exact
p three-tier T → 0 critical2
exponent hierarchy: −Ω /γ↑ (γϕ = 0, exponent −1), −|Ω| γϕ /γ↑ (fixed γϕ > 0, exponent

1


−1/2), and −|Ω|(γ↓ /γ↑ )1/4 (exponent −1/4) attained uniquely by the AM–GM thermal
√
geometric-mean dephasing rate γϕ∗ = 12 γ↓ γ↑ .
Fourth (Goldilocks Over-Dephasing Windows and Universal Zeno Tail Law on KN (γ)), for
driven complete-graph semigroups KN (γ)+i[h(JN −IN ), ·] we prove analytically for all N ≥ 2
the exact SU (N ) immunity plateau κcb (KN (1), h) = 12 + N12 , the exact operator identities
1
3
G1 (1) = 2N
(IdN +N µ∗ µ) and G2 (1) = 4N
IdN + 14 µ∗ µ (exact two-point spectrum { 12 + N12 , 23 }),
2
exact vanishing P0 W P0 = 0, the exact h-independent positive slope c1 (N ) = 2NN2 (N+2+1) , the
3

N (N +2)
exact second-order coherent penalty ccoh
2 (N ) = 4(N −1)(N +1)2 , the global sub-plateau bound
κcb (KN (γ), h) < 12 + N12 on γ ∈ [0, 1), and the exact γ → ∞ Zeno tail law κcb (KN (γ), h) =
N3
2
κ∞ (N, h) + c+ (N,h)
+ O(γ −2 ) with finite limit κ∞ (N, h) = 12 + N1 − 2(N
γ
+2) h and strictly
3

2

7

−2N +4) 2
(3N −2) 4
positive approach-from-above coefficient c+ (N, h) = N (N
h + N8(N
2(N +2)2
+2)3 h > 0,
proving unconditionally that for every N ≥ 2 and every finite h ̸= 0 the global optimum
satisfies γ∗ (N, h) ∈ (1, ∞). Scalar/polynomial identities are machine-checked by 32 standalone
zero-Mathlib Lean 4.36.0 theorems, full-matrix factorizations and finite-dimensional witnesses
are certified by 6 AST-audited zero-float Q(i) suites, and all floating-point benchmarks are
reproduced by a companion script.

Keywords: Bakry–Émery curvature, Lindblad semigroups, chiral curvature rectification,
Cauchy–Bochner kernel, Bohr spectrum, Optical Bloch equations, quantum Zeno deficit, formal
verification.
MSC 2020: 81S22, 46L57, 47D07, 15A42, 81Q10.

1

Introduction and Main Results

The noncommutative Bakry–Émery curvature-dimension criterion CDcb (κ, ∞) [1, 2, 3, 4, 5, 6]
provides a sharp algebraic certificate for exponential gradient decay, spectral gaps, and (under
detailed balance) modified logarithmic Sobolev inequalities (MLSI) for finite-dimensional quantum
Markov semigroups Pt = etL on MN (C). In a recent study of driven, non-detailed-balance
GKSL semigroups LH = DH + L0 with coherent drift DH (X) = i[H, X] [7], we established
the Lie-derivative decomposition Γ2 (LH ) = Γ2 (L0 ) + Γcoh
2 , the four-regime Hörmander escape
trichotomy, a quaternionic Herm3 (H) reduction forcing a universal chiral rectification ceiling
Rchiral ≤ 2 for driven Pauli qubit semigroups, and the Coherent Quantum Zeno Curvature Deficit
at large dephasing γ → ∞.
Two open problems raised explicitly in [7]—together with the natural extension to non-unital
thermal open quantum systems—motivate three central questions:
(Q1) Higher-dimensional chiral rectification (N ≥ 3, Open Problem 1 of [7]): Does
the qubit quaternionic ceiling Rchiral ≤ 2 persist in higher dimensions, or can qutrit/qudit
GKSL generators strictly surpass 2, and what is the exact sharp ceiling R∗ (N )?
(Q2) Non-unital driven thermal semigroups: How does κcb (LH ) behave for the canonical
non-unital physical model of open quantum dynamics—the driven Optical Bloch Equations
combining thermal amplitude damping (γ↓ σ− , γ↑ σ+ ), pure dephasing (γϕ σz ), Rabi drive
(Ωσx ), and detuning (∆σz )—especially in the zero-temperature limit γ↑ → 0+ ?
(Q3) Finite-γ optimal dephasing windows (Open Problem 2 of [7]): For driven dephased
graph semigroups KN (γ) + i[h(JN − IN ), ·] interpolating between γ = 0 (unprotected
coherences), γ = 1 (the SU (N )-invariant depolarizing point), and γ → ∞ (coherent Zeno
collapse), where does the finite-γ global curvature maximum γ∗ (N, h) lie and does it pin to
γ = 1 at large drive |h|?
In this paper we answer all three questions completely and in closed form. Remarkably,
(Q1) is unlocked by a universal structural theorem valid for every GKSL generator on MN (C)
2


(unital or non-unital, Hermitian or non-Hermitian jumps), which collapses the full N (N 2 −
1)-dimensional completely bounded coherent curvature problem to an (N 2 − 1)-dimensional
hyperbolic commutator and exposes an exact duality between the Bohr transition spectrum of
H and the covariance spectrum of the dissipator.

1.1

Setup and Exact Bilinear Forms

Let MN (C) be the C ∗ -algebra of N × N complex matrices (N ≥ 2) equipped with the Hilbert–
Schmidt inner product ⟨A, B⟩HS = Tr(A∗ B), and let MN (C)0 = {X ∈ MN (C) : Tr(X) = 0}
denote the (N 2 −1)-dimensional traceless subspace. A general Heisenberg-picture GKSL generator
takes the form
LH (X) = DH (X)+L0 (X),

DH (X) = i[H, X],

L0 (X) =

M
X


gα L∗α XLα − 12 {L∗α Lα , X} ,

α=1

(1)
with H = H ∗ ∈ MN (C), positive rates gα > 0, and arbitrary (not necessarily Hermitian or
traceless) jump operators Lα ∈ MN (C). Note that LH (IN ) = 0 unconditionally.
Definition 1.1 (Carré du Champ and Iterated Carré du Champ). The operator-valued carré
du champ Γ and iterated carré du champ Γ2 associated with LH are the sesquilinear maps
MN (C) × MN (C) → MN (C) defined by
Γ(X, Y ) =

M

1
1X
gα [Lα , X]∗ [Lα , Y ],
LH (X ∗ Y ) − LH (X ∗ )Y − X ∗ LH (Y ) =
2
2 α=1

(2)


1
LH (Γ(X, Y )) − Γ(LH (X), Y ) − Γ(X, LH (Y )) .
(3)
2
Because DH = i adH is a ∗-derivation of MN (C), the Leibniz rule applied to (2)–(3) immediately yields the exact additive splitting Γ2 (LH ) = Γ2 (L0 ) + Γcoh
(valid for arbitrary non-unital,
2
non-Hermitian {Lα } with the exact 14 prefactor [7]):

Γ2 (LH )(X, Y ) =

Γcoh
2 (X, Y ) =

M


1X
gα [Lα , X]∗ [i[H, Lα ], Y ] + [i[H, Lα ], X]∗ [Lα , Y ] .
4 α=1

(4)

Fix a Hilbert–Schmidt orthonormal basis {Ba }da=1 (d = N 2 − 1) of MN (C)0 . The completely
bounded curvature condition CDcb (κ, ∞) is equivalent to the dN × dN block-matrix inequality G2 (LH ) ≥ κ G1 , where G1 = [Γ(Ba , Bb )]da,b=1 and G2 (LH ) = [Γ2 (LH )(Ba , Bb )]da,b=1 are
Hermitian matrices on MN (C)0 ⊗ CN ∼
= CdN . We set
κcb (LH ) := sup κ ∈ R : G2 (LH ) ≥ κ G1 ∈ [−∞, +∞).

(5)


(k)

(k)

As established in [7], CDcb (κ, ∞) implies the unconditional gradient decay Γ(Pt X) ≤ e−2κt Pt (Γ(X))
(k)
(k)
(k)
for all k ≥ 1 via the monotonicity of F (s) = e−2κs Ps (Γ(Pt−s X)) (F ′ (s) = 2e−2κs Ps ((Γ2 −
(k)
κΓ)(Pt−s X)) ≥ 0), and hence the spectral gap bound Re λ ≥ κ for every nonzero eigenvalue λ of
−LH whenever {Lα }′ = CIN .

1.2

Summary of Main Theorems

α)
We denote by L◦α := Lα − Tr(L
with
N IN ∈ MN (C)0 the traceless part of each jump operator,
P
coordinate column vector cα ∈ Cd defined by cα,p := ⟨Bp , L◦α ⟩HS so that L◦α = dp=1 cα,p Bp .
b 1 ∈ Herm+ (Cd ) and its transpose
Define the (N 2 − 1) × (N 2 − 1) dissipator covariance matrix G
e 1 := G
b T ∈ Herm+ (Cd ) by
G
1

b 1 :=
G

M
1X
gα cα c∗α ,
2 α=1

e 1 := G
bT =
G
1

3

M
1X
gα cα cTα ,
2 α=1

(6)


1
b 1 )pq = 1
e
b
e
so that (G
α gα cα,p cα,q and (G1 )pq = 2
α gα cα,p cα,q . Note that G1 and G1 are
2
b 1 ) = m(G
e 1 ).
Hermitian matrices with identical spectra and identical distinct-eigenvalue count m(G

P

P

• Theorem 2.2 (Universal N -Fold Factorization): For every GKSL generator (1) on
MN (C), the commutator operator Φ : MN (C)0 ⊗ CN → MN (C)0 ⊗ CN with block entries
Φb,a = [Bb , Ba ] satisfies Φ∗ Φ = IdN + N µ∗ µ (exact singular values {1, N } with multiplicities
(N (N 2 − 2), N )) and simultaneously factors
e 1 ⊗ IN )Φ,
G1 = Φ∗ (G

e coh = (G
b coh )T = 1 [G
e 1 , D T ],
G
2
2
H
2

e coh ⊗ IN )Φ,
Gcoh
= Φ∗ (G
2
2

b coh = 1 [DH , G
b 1 > 0, the full
b 1 ] and (DH )pq = ⟨Bp , i[H, Bq ]⟩HS . Hence, whenever G
where G
2
2
−1/2

N (N 2 − 1)-dimensional normalized coherent operator Sfull = G1
e ⊕N , where
N -fold spectral multiplicity spec(Sfull ) = spec(S)
1
−1/2 b coh b −1/2
=
G2 G1

b
Se := G
1

2

−1/2

b
G
1

1/2

b
DH G
1

1/2

−1/2 

b DH G
b
−G
1
1

−1/2

has exact

Gcoh
2 G1

= − sinh 12 adlog Gb (DH ).


1

b1 > 0
• Theorem 3.1 (Dual Bohr–Bochner Chiral Rectification Law): Whenever G
e
and S ̸= 0, the chiral rectification ratio Rchiral := max λmax /(−λmin ), (−λmin )/λmax of Sfull
satisfies the universal sharp dual bound
b 1 ) − 1 ≤ N (N − 1),
Rchiral (L0 , H) ≤ min 2b(H), m(G


strictly beating N 2 − 2 by N − 2 for all N ≥ 3. Every integer r ∈ {1, . . . , 2b(H)} is
attained exactly at finite positive rates by detailed-balance Hermitian jumps via the Cauchy–
−1
> 0, yielding explicit all-rational Q(i) witnesses for
Bochner kernel Apq = 1 + 2i (µq − µp )
R = 2, 3, 4, 6, 12 and a positive-curvature 24 × 24 qutrit diode (R > 5/2, numerically 2.674)
flipping sign from κcb (+5H) > +2 to κcb (−5H) < −1.
• Theorem 4.1 (Driven Optical Bloch Curvature & Three-Tier T → 0+ Crossover):
For the 5-parameter Optical Bloch generator LOB , G1 and G2 reduce explicitly to a U (1)adapted 6 × 6 system with exact detuning invariance (∂∆ G2 ≡ 0), closed-form γϕ = 0
Rabi threshold Ω2crit (γ↓ , γ↑ ), exact zero-temperature phase structure (κcb (γ↓ , 0, γϕ , 0) =
γ
γ
min( 2↓ , 2γϕ ) for γϕ > 0 vs. 2↓ for γϕ = 0, and κcb ≡ −∞ for all Ω ̸= 0, γϕ ≥ 0), and the
−1/2

three-tier T → 0+ critical-exponent hierarchy γ↑−1 (γϕ = 0) vs. γ↑
√
(unique AM–GM optimal dephasing γϕ∗ = 12 γ↓ γ↑ ).

−1/4

(fixed γϕ > 0) vs. γ↑

• Theorem 5.1 (Goldilocks Over-Dephasing Window on KN (γ)): For KN (γ)+i[h(JN −
1
IN ), ·] we prove for all N ≥ 2 the exact operator identities G1 (1) = 2N
(IdN + N µ∗ µ) and
3
G2 (1) = 4N
IdN + 14 µ∗ µ (exact two-point spectrum { 12 + N12 , 32 }), P0 W P0 = 0, the exact
2
h-independent positive slope c1 (N ) = 2NN2 (N+2+1) , the exact second-order coherent penalty
3

N (N +2)
1
1
ccoh
2 (N ) = 4(N −1)(N +1)2 , and the global bound κcb (KN (γ), h) ≤ κcb (KN (γ), 0) < 2 + N 2 on
γ ∈ [0, 1), establishing unconditionally that the global peak satisfies γ∗ (N, h) > 1 for every
N ≥ 2 and every finite h ̸= 0.

2

Universal N -Fold Factorization of Driven Completely Bounded
Curvature

Let {Ba }da=1 (d = N 2 − 1) be an orthonormal basis of MN (C)0 under ⟨A, B⟩HS = Tr(A∗ B).
Define the linear commutator operator Φ : MN (C)0 ⊗ CN → MN (C)0 ⊗ CN and the contraction
4


map µ : MN (C)0 ⊗ CN → CN by
Φv b :=


d
X

[Bb , Ba ] |va ⟩ ∈ CN

(1 ≤ b ≤ d),

µ(v) :=

a=1

d
X

Ba |va ⟩ ∈ CN ,

(7)

a=1

for every vector v = (|v1 ⟩, . . . , |vd ⟩)T ∈ (CN )d ∼
Φ is simply
= MN (C)0 ⊗ CN . Basis-independently,
P
N
the canonical evaluation map MN (C)0 ⊗ C → HomC (MN (C)0 , CN ) sending a Ba ⊗ |va ⟩ to the
P
linear map L 7→ a [L, Ba ]|va ⟩, expressed in the orthonormal basis {Bb } of MN (C)0 ; changing
orthonormal bases conjugates Φ by U ⊗ IN for a unitary U ∈ U (d) and leaves Φ∗ Φ and µ∗ µ
invariant.
Lemma 2.1 (Exact Singular Value Spectrum of Φ). For every N ≥ 2 and every Hilbert–Schmidt
2 −1
orthonormal basis {Ba }N
a=1 of MN (C)0 ,
Φ∗ Φ = IN (N 2 −1) + N µ∗ µ ≥ IN (N 2 −1) .

(8)

2

In particular, Φ is bijective on CN (N −1) and its singular values are precisely 1 (with multiplicity
N (N 2 − 2) on ker µ) and N (with multiplicity N on (ker µ)⊥ = im(µ∗ )).
Proof. Adjoin B0 := N −1/2 IN to {Ba }da=1 to form an orthonormal basis of MN (C), and let
{Eij }N
i,j=1 be the standard matrix-unit orthonormal basis of MN (C). Because [B0 , Ba ] = 0,
unitary invariance of the sum over orthonormal bases of MN (C) yields, for every 1 ≤ a, b ≤ d,
(Φ∗ Φ)a,b =

d
X

[Bc , Ba ]∗ [Bc , Bb ] =

c=1

=

N
X

d
X

N
X

[Bc , Ba ]∗ [Bc , Bb ] =

c=0

[Eij , Ba ]∗ [Eij , Bb ]

i,j=1

(Ba∗ Eji − Eji Ba∗ )(Eij Bb − Bb Eij )

i,j=1

= Ba∗

X


Eji Eij Bb − Ba∗

i,j

X


Eji Bb Eij −

X

i,j


Eji Ba∗ Eij Bb +

i,j

X

Eji (Ba∗ Bb )Eij .

i,j

Using the two elementary completeness identities i,j Eji Eij = N IN and i,j Eji XEij =
Tr(X)IN , together with Tr(Ba∗ ) = Tr(Bb ) = 0 and Tr(Ba∗ Bb ) = δab , the middle two terms vanish
and we obtain

(Φ∗ Φ)a,b = N Ba∗ Bb + δab IN = IdN + N µ∗ µ a,b .
P

P

−1 )I . Hence µ is surjective onto
∗
Next, µµ∗ = da=1 Ba Ba∗ = N
N
i,j=1 Eij Eji − B0 B0 = (N − N
CN , ker µ has dimension N (N 2 − 1) − N = N (N 2 − 2), and on (ker µ)⊥ = im(µ∗ ) (dimension
N ) the operator IdN + N µ∗ µ acts as multiplication by 1 + N (N − N −1 ) = N 2 . Taking square
roots gives singular values {1, N } with exact multiplicities (N (N 2 − 2), N ) (scalar identities
verified in Lean 4, thm01–thm02; full matrices certified in Q(i) for N = 2, 3 in Suite 1 of
verify_zero_float.py).

P

P

Theorem 2.2 (Universal N -Fold Tensor Factorization). Let LH = DH + L0 be any finiteb 1 = 1 P gα cα c∗ and G
e1 = G
bT
dimensional GKSL generator (1) on MN (C) (N ≥ 2). Let G
α
α
1
2
d×d
be as in (6), and let DH ∈ C
be the skew-Hermitian matrix representing DH = i adH in
∗ = −D ). Then:
{Bp }dp=1 , namely (DH )pq = ⟨Bp , i[H, Bq ]⟩HS (DH
H
(i) The dN × dN completely bounded Gram and coherent Bakry–Émery matrices factor simultaneously as


e 1 ⊗ IN Φ,
e coh ⊗ IN Φ,
G1 = Φ∗ G
Gcoh
= Φ∗ G
(9)
2
2
b coh ∈ Herm(Cd ) and its transpose G
e coh := (G
b coh )T ∈ Herm(Cd ) satisfy
where G
2
2
2
b coh =
G
2

M

1X
1
b 1 ],
gα (DH cα )c∗α + cα (DH cα )∗ = [DH , G
4 α=1
2

5

e coh =
G
2

1 e
T
[G1 , DH
]. (10)
2


b 1 > 0 (equivalently span {L◦ } = MN (C)0 ), G1 is strictly positive definite,
(ii) Whenever G
C
α
−1/2
−1/2
and the normalized coherent curvature operator Sfull = G1 Gcoh
has exact N -fold
2 G1
e ⊕N , where
spectral multiplicity spec(Sfull ) = spec(S)


1 b −1/2
b 1/2 − G
b 1/2 DH G
b −1/2 = − sinh 1 ad
G1 D H G
(DH ).
1
1
1
b
2
log
G
1
2
(11)
b 1 = Q diag(e2α1 , . . . , e2αd ) Q∗ , Se has exact matrix entries
In the eigenbasis G
−1/2 b coh b −1/2
G2 G1

b
Se := G
1

=

e pq = − sinh(αp − αq ) (Q∗ DH Q)pq ,
(Q∗ SQ)

e = 0.
Tr(S)

(12)

Proof. Expand L◦α = dp=1 cα,p Bp with cα,p = ⟨Bp , L◦α ⟩HS . Since scalar multiples of IN commute
with every Ba , any vector v = (|va ⟩)da=1 ∈ CdN satisfies
P

d
X

[Lα , Ba ] |va ⟩ =

a=1

d
X

cα,p

p=1

d
X

[Bp , Ba ] |va ⟩ =

a=1

d
X

cα,p (Φv)p .

p=1

Taking the squared CN -norm and summing with weights 21 gα yields
d
M
X
2
1X
cα,p (Φv)p N
gα
⟨v, G1 v⟩ =
2 α=1
C
p=1
d  X
X
1 M

=

p,q=1

2 α=1


e 1 ⊗ IN )Φv⟩,
gα cα,p cα,q ⟨(Φv)p , (Φv)q ⟩CN = ⟨Φv, (G

e 1 ⊗ IN )Φ. Similarly, DH (Lα ) = i[H, L◦ ] =
proving G1 = Φ∗ (G
α
vector DH cα , so substituting into (4) gives
d  X
X
1 M

⟨v, Gcoh
2 v⟩ =

p,q=1

4 α=1

p=1 (DH cα )p Bp has expansion

Pd

gα cα,p (DH cα )q + (DH cα )p cα,q


⟨(Φv)p , (Φv)q ⟩CN

e coh ⊗ IN )Φv⟩,
= ⟨Φv, (G
2
e coh )pq = 1
where (G
α gα (cα,p (DH cα )q + (DH cα )p cα,q ). Transposing (p, q) 7→ (q, p) yields
2
4
1P
coh
coh
T
b1 + G
b 1 ] since
b
e
b 1 D ∗ ) = 1 [DH , G
G2 = (G2 ) = 4 α gα ((DH cα )c∗α + cα (DH cα )∗ ) = 12 (DH G
H
2
1
1
∗
coh
T
T
T
T
T
e
b D −D G
b
e
DH = −DH , and taking the transpose back gives G
= 2 (G
2
1 H
H 1 ) = 2 [G1 , DH ].
e 1 > 0 ⇐⇒ G
b 1 > 0, and Sfull is
For (ii), since Φ is invertible by Lemma 2.1, G1 > 0 ⇐⇒ G
coh = Φ−1 (G
e −1 G
e coh ⊗ IN )Φ. Because transposition preserves the spectrum of
similar to G−1
2
1 G2
1
−1/2 e coh e −1/2
e
b −1/2 G
b coh G
b −1/2 , Sfull and Se ⊗ IN have
any Hermitian matrix and sends G1 G
to Se = G
2 G1
2
1
1
−1/2
1 b −1/2
e
b
b
b
identical spectra. Finally, S = 2 G1 (DH G1 − G1 DH )G1 , whose (p, q) entry in the eigenbasis
b 1 = Q diag(e2αp ) Q∗ is 1 (e−αp +αq − eαp −αq )(Q∗ DH Q)pq = − sinh(αp − αq )(Q∗ DH Q)pq , with
G
2
e = 0.
vanishing diagonal and hence Tr(S)
P

Remark 2.3 (Unifying Qubit Quaternionic Reduction and Higher Dimensions). At N = 2,
Theorem 2.2 generalizes the quaternionic Herm3 (H) Kramers multiplicity-2 reduction of [7] from
Pauli semigroups to arbitrary (including non-unital, non-Hermitian) qubit GKSL generators,
and extends it to exact multiplicity N in every dimension N ≥ 2. Only G1 and Gcoh
factor
2
as Φ∗ (· ⊗ IN )Φ; the dissipative curvature G2 (L0 ) mixes the two tensor factors via double
commutators [Lα , [Lβ , X]].

6


3

The Dual Bohr–Bochner Chiral Rectification Law

Theorem 2.2 reduces the chiral rectification ratio Rchiral (L0 , H) of any full-rank GKSL semigroup
e Write
on MN (C) to a pure spectral problem on the (N 2 − 1)-dimensional Hermitian matrix S.
Λ := −iDH = adH (a Hermitian operator on MN (C)0 whose eigenvalues are the pairwise Bohr
P
b 1 > 0, so that DH = iΛ and
differences Ej − Ek of H = j Ej |j⟩⟨j|) and G := G
Se =


i −1/2
i
G
ΛG1/2 − G1/2 ΛG−1/2 = G−1/2 [Λ, G] G−1/2 .
2
2

(13)

Let b(H) := #{|Ej − Ek | > 0 : Ej , Ek ∈ spec(H)} be the number of distinct positive
Bohr transition frequencies of H, so that Λ has precisely 2b(H) + 1 distinct eigenvalues
b 1 ) := | spec(G
b 1 )|
{−ωb(H) , . . . , −ω1 , 0, ω1 , . . . , ωb(H) } (for non-scalar H, b(H) ≥ 1). Let m(G
b1.
be the number of distinct positive eigenvalues of G
Theorem 3.1 (Dual Spectral-Multiplicity Chiral Rectification Bound and Exact Cauchy–Bochner
b1 > 0
Realization). Let LH = DH + L0 be a full-rank GKSL generator on MN (C) (N ≥ 2) with G
e
and S ̸= 0.
(i) Universal Dual Upper Bound: The chiral rectification ratio satisfies
b 1 ) − 1 ≤ N (N − 1).
Rchiral (L0 , H) ≤ min 2b(H), m(G


(14)

For every N ≥ 3, the global ceiling N (N − 1) is strictly sharper than the naive traceless
dimension bound N 2 − 2 by N − 2 ≥ 1.
(ii) Universal Corollaries:
• Two-Band Rigidity: For any two-band Hamiltonian (b(H) = 1, i.e., H has two distinct
eigenvalues) in any dimension N ≥ 2, Rchiral (L0 , H) ≤ 2 unconditionally.
b 1 has at most two distinct eigenvalues (m(G
b 1 ) ≤ 2) and
• Two-Scale Achirality: If G
e
b
S ̸= 0 (which requires m(G1 ) = 2), then Rchiral (L0 , H) = 1 (strictly achiral spectrum
b 1 ] ̸= 0.
λmax = −λmin ) for every Hamiltonian H ∈ Herm(MN (C)) with [adH , G

(iii) Exact Finite-Rate Sharpness via the Cauchy–Bochner Kernel: For every N ≥ 2,
every non-scalar H ∈ Herm(MN (C)), and every integer r ∈ {1, . . . , 2b(H)}, there exists
an explicit finite-rate, detailed-balance (Hermitian-jump) full-rank GKSL generator L0 on
MN (C) attaining Rchiral (L0 , H) = r exactly. Specifically, let S = {µ1 , . . . , µk } ⊆ spec(Λ) be
any conjugation-symmetric (S = −S) subset of size k = r + 1 (taking 0 ∈ S when r is even
and 0 ∈
/ S when r is odd), with orthonormal eigenvectors {e1 , . . . , ek } ⊂ MN (C)0 paired by
adjoints (ep̄ = e∗p for µp̄ = −µp ). Then the k × k Cauchy–Bochner matrix
∞
1
Apq :=
=
2
e−2t ei(µp −µq )t dt
1 + 2i (µq − µp )
0

Z

(1 ≤ p, q ≤ k)

(15)

is strictly positive definite, transforms to a purely real symmetric positive-definite matrix Areal
in the Hermitian basis of su(N ) (with all-rational entries in Q whenever spec(H) ⊂ Q), and
b 1 |S = A and identity rates
defines Hermitian jump operators via Areal = L diag(d)LT (with G
2
on the Λ-eigenvector orthogonal complement) whose full N (N − 1)-dimensional coherent
operator Sfull has exact spectrum {−r (mult N ), 0 (mult (d − r − 1)N ), +1 (mult rN )},
achieving Rchiral = r exactly.
e assume λmax (S)
e ≥
Proof. Proof of (i): By replacing H with −H if necessary (sending Se 7→ −S),
d
e > 0 so Rchiral = λmax (S)/(−λ
e
e
e
−λmin (S)
min (S)). Let v ∈ C be a unit eigenvector of S with
eigenvalue λmax > 0.

7


First bound (Rchiral ≤ 2b(H)): Set x := G−1/2 v ∈ Cd . Let {Pµ }µ∈spec(Λ) be the 2b(H) + 1
orthogonal spectral projections of Λ, and form the Λ-invariant subspace
Vx := spanC {Pµ x : µ ∈ spec(Λ)},

k := dim Vx ≤ 2b(H) + 1.

e = i ⟨x, (ΛG − GΛ)x⟩ = 0,
Here k ≥ 2, since if k = 1 then x is an eigenvector of Λ and ⟨v, Sv⟩
2
d×k
contradicting λmax > 0. Choose a basis U ∈ C
of Vx consisting of nonzero projections Pµ x;
then ΛU = U L for a real diagonal matrix L ∈ Rk×k , and C := U ∗ GU ∈ Herm+ (Ck ) is strictly
positive definite. Define the k-dimensional subspace W := G1/2 (Vx ) ⊂ Cd , which contains
v = G1/2 x and has orthonormal basis matrix Q := G1/2 U C −1/2 ∈ Cd×k (Q∗ Q = Ik ). The
e ∈ Herm(Ck ) satisfies
compression B := Q∗ SQ

B = C −1/2 U ∗ G1/2

i


G−1/2 (ΛG − GΛ)G−1/2 G1/2 U C −1/2

2

i −1/2
i
= C
(LC − CL)C −1/2 = C −1/2 LC 1/2 − C 1/2 LC −1/2 .
2
2

e =
Therefore Tr(B) = 2i (Tr(L) − Tr(L)) = 0. Since v ∈ W is a unit vector, λmax (B) ≥ ⟨v, Sv⟩
e By the trace-zero pigeonhole inequality (Lean thm04), the remaining k − 1 eigenvalues
λmax (S).
of B sum to −λmax (B), so λmin (B) ≤ −λmax (B)/(k − 1). By Cauchy’s interlacing theorem for
Hermitian compressions,
e ≤ λmin (B) ≤ −
λmin (S)

e
λmax (B)
λmax (S)
≤ −
k−1
2b(H)

=⇒

e
λmax (S)
e
−λmin (S)

≤ 2b(H).

b 1 )−1): Dually, let {Rγ }
b
Second bound (Rchiral ≤ m(G
γ∈spec(G) be the m := m(G1 ) orthogonal
spectral projections of G, and form the G-invariant subspace

Uv := spanC {Rγ v : γ ∈ spec(G)},

b 1 ).
ℓ := dim Uv ≤ m(G

e = i (γ −1/2 γ 1/2 −
Here ℓ ≥ 2, because if ℓ = 1 then v is a G-eigenvector, which implies ⟨v, Sv⟩
2
1/2
−1/2
)⟨v, Λv⟩ = 0, contradicting λmax > 0. Because Uv is G-invariant, we may choose
γ γ
Q′ ∈ Cd×ℓ to be an orthonormal eigenbasis of G|Uv (formed by normalizing the nonzero
projections Rγ v), so G±1/2 Q′ = Q′ D±1/2 for a positive diagonal matrix D ∈ Rℓ×ℓ . Setting
e ′ is
Λ′ := (Q′ )∗ ΛQ′ ∈ Herm(Cℓ ), the compression B ′ := (Q′ )∗ SQ

B′ =

i
Tr(B ′ ) = (Tr(Λ′ ) − Tr(Λ′ )) = 0.
2


i −1/2 ′ 1/2
D
Λ D − D1/2 Λ′ D−1/2 ,
2

Since v ∈ Uv , the identical Cauchy-interlacing and pigeonhole argument gives
e
λmax (S)
e
−λmin (S)

b 1 ) − 1.
≤ ℓ − 1 ≤ m(G

Finally, an N ×N Hermitian matrix H has at most N2 = N (N −1)/2 distinct positive differences
|Ej −Ek |, so 2b(H) ≤ N (N −1), and (N 2 −2)−N (N −1) = N −2 ≥ 1 for all N ≥ 3 (Lean thm05,
thm12). Part (ii) is immediate from (14).
Proof of (iii): Let S = {µ1 , . . . , µk } be distinct real numbers with S = −S, and define Apq
by (15). Clearly Aqp =R (1 − 2i (µp − µq ))−1 = Apq , so A is Hermitian. Using the Laplace–Fourier
identity (1 + iτ )−1 = 0∞ e−s e−iτ s ds with s = 2t and τ = (µq − µp )/2, for any nonzero z ∈ Ck ,


∗

z Az =

k
X
p,q=1

zp Apq zq = 2

Z ∞

e
0

8

−2t

k
X
p=1

2

zp e−iµp t dt > 0,


Table 1: Exact zero-float Q(i) Cauchy–Bochner witnesses and the positive-curvature 24 × 24
qutrit chiral curvature diode (certified by verify_zero_float.py, Suites 2 and 5; spectra
e 1 |S = A, cf. (16); decimal estimates reproduced by
reported in the +H ↔ −H orientation G
scripts/reproduce_numerics.py).
System

N

H spectrum

b(H)

k

Certified Rchiral

Certified spectrum / property

Qubit (2-band)
Qutrit (2-band)
Qutrit (no Cartan)
Harmonic qutrit
Anharmonic qutrit
Harmonic ququart
Golomb ququart
Boosted qutrit diode

2
3
3
3
3
4
4
3

(0, 1)
(0, 0, 1)
(0, 1, 2)
(0, 1, 2)
(0, 1, 5)
(0, 1, 2, 3)
(0, 1, 4, 6)
(0, 1, 5)

1
1
2
2
3
3
6
3

3
3
4
5
7
7
13
8

=2
=2
=3
=4
=6
=6
= 12
> 52 (≈ 2.674)

{−1×4 , +2×2 } (matches [7])
Two-band rigidity (R ≤ 2 for all N )
Even-k Hermitian realization (0 ∈
/ S)
{−1×12 , 0×9 , +4×3 }
Full 24 × 24 direct GKSL: {−1×18 , 0×3 , +6×3 }
{−1×24 , 0×32 , +6×4 }
Strict beat over N 2 − 2 = 14: {−1×48 , 0×8 , +12×4 }
κ0 > 3, κcb (+5H) > +2, κcb (−5H) < −1

because the exponential functions {t 7→ e−iµp t }kp=1 with distinct frequencies µp are linearly
independent on [0, ∞). Hence A > 0 strictly!
b 1 |S = A in the Λ-eigenbasis {e1 , . . . , ek } (where DH = iΛ = i diag(µ1 , . . . , µk )).
Next, set G
By (10),
b coh )pq = 1 [DH , A]pq = i (µp − µq )Apq = − i (µq − µp )Apq .
(G
2
2
2
2
Subtracting from A entrywise gives the exact rank-1 identity (with zero sign ambiguity!)


b coh )pq = 1 + i (µq − µp ) Apq = 1
(A − G
2
2

=⇒

b coh = Jk = |1⟩⟨1|,
A−G
2

(16)

where 1 = (1, . . . , 1)T ∈ Ck . Conjugating by A−1/2 yields
e S = A−1/2 G
b coh A−1/2 = Ik − A−1/2 |1⟩⟨1|A−1/2 ,
S|
2
e S has +1 as an eigenvalue of multiplicity
which is a rank-1 negative perturbation of +Ik ! Hence S|
e S ) = 0, necessarily λ− = −r = −(k −1),
k −1 = r, and a single negative eigenvalue λ− ; since Tr(S|
−1
giving Rchiral = r/1 = r exactly (with ⟨1, A 1⟩ = r + 1; spectrum verified in Lean thm11).
e 1 |S = A, i.e., G
b 1 |S = AT = A, flips the sign of Se to {−1×r , +r}.)
(Equivalently, setting G
Finally, because S = −S, the conjugation-pair map p 7→ p̄ satisfies
Ap̄,q̄ = Apq√. Pass√
ing from {e0 , e+ , e− } to the Hermitian su(N ) basis {e0 , (e+ + e− )/ 2, −i(e+ − e− )/ 2} via
1
, . . . ) produces Areal = U AU ∗ satisfying Areal = Areal , hence strictly
U = diag(1, √12 1i −i
b 1 = I on the Λ-eigenbasis orthogonal
positive definite and purely real symmetric. Setting G
e
complement contributes only 0 eigenvalues to S, leaving
the extreme eigenvalues {−r, +1} un√
touched. Rescaling the µ = 0 component by w0 = 2 (which commutes with
√ Λ and replaces Jk
by |w⟩⟨w| without altering the spectrum {−r, +1, . . . , +1}) eliminates every 2 factor, rendering
Areal ∈ Sym+
k (Q) 100% rational whenever spec(H) ⊂ Q.

Remark 3.2 (Weyl–Heisenberg Qutrit Symmetry Obstruction). Theorem 3.1(i) also illuminates
pure Weyl–Heisenberg (WH) qutrit channels La,b = X a Z b (N = 3, 8 jumps). Detailed-balance
b 1 ) ≤ 4 and hence
(conjugate-pair symmetric) WH channels enforce ga,b = g−a,−b , limiting m(G
Rchiral ≤ 3 automatically (numerical optimization in scripts/reproduce_numerics.py reaches
b 1 ) to 8, allowing pure
≈ 1.91). Breaking conjugate-pair symmetry (ga,b ̸= g−a,−b ) raises m(G
asymmetric WH qutrit channels to break the qubit ceiling 2 (numerical optimization reaches
≈ 2.35 > 2). Full details of the exact Q(i) 24 × 24 Hermitian-jump anharmonic qutrit witness
(R = 6) and its depolarizing-boosted positive-curvature diode (c = 1/2, exact Q(i) certificate
R > 5/2 > 2, κ0 > 3, κcb (+5H) > +2, κcb (−5H) < −1) are summarized in Table 1 and plotted
in Figure 1.
9


(b) Explicit 24 × 24 Qutrit Chiral Curvature Diode

(a) Dual Bohr–Bochner Chiral Rectification Hierarchy
5

Naive trace bound N 2 − 2
Harmonic ladder 2(N − 1)

Chiral rectification ratio Rchiral

20

Strict gap N − 2
for all N ≥ 3

Completely bounded curvature κcb(tH)

Bohr–Bochner ceiling N(N − 1) (Golomb)
Universal 2-band ceiling R = 2
Exact ℚ(i) Cauchy–Bochner witnesses
Positive-κ0 qutrit diode (R = 2.674 > 2)

15

Anharmonic qutrit
R = 6 (exact)

10

Golomb ququart
R = 12 (exact)

5

κcb(+5H) = +2.27 > 0

0

−5
κcb(−5H) = −1.07 < 0

−10

−15

−20
Pure R = 6: 5.7 × slope
asymmetry (−6 vs −1)

−25

Boosted qutrit diode (c = 1/2, R = 2.674 > 2)
Pure Cauchy–Bochner qutrit (R = 6 exact)

0
2

3

4

5

−8

Hilbert-space dimension N

−6

−4

−2

0

2

4

6

8

Drive amplitude t (for H = t diag(0, 1, 5))

Figure 1: Dual Bohr–Bochner Chiral Rectification Hierarchy and Explicit 24 × 24
Qutrit Diode. (a) Exact comparison of the naive trace bound N 2 −2, our strictly sharper Bohr–
Bochner ceiling N (N − 1) (attained by Golomb-ruler anharmonic spectra), the harmonic ladder
ceiling 2(N − 1), the universal two-band ceiling R = 2, and exact Q(i) Cauchy–Bochner witnesses
(R = 2, 3, 4, 6, 12). (b) Completely bounded curvature κcb (tH) of the directly constructed
24 × 24 Hermitian-jump qutrit generator (H = t diag(0, 1, 5)): pure Cauchy–Bochner (R = 6
exact, exhibiting coherent healing at t = +0.5 and 5.7× slope asymmetry) and the depolarizingboosted (c = 1/2, R > 5/2, numerically 2.674) positive-curvature diode flipping sign from
κcb (+5H) = +2.27 > 0 to κcb (−5H) = −1.07 < 0.

4

Driven Optical Bloch Equations: Non-Unital Curvature and
the Three-Tier T → 0+ Crossover

We now analyze the canonical non-unital physical model of a driven two-level open quantum
system (resonance fluorescence, superconducting transmon, and NMR): the 5-parameter Optical
Bloch generator on M2 (C),
LOB (X) = i[Ωσx + ∆σz , X] + γ↓ Dσ− (X) + γ↑ Dσ+ (X) + γϕ Dσz (X),

(17)

where σ− = |0⟩⟨1|, σ+ = |1⟩⟨0|, σz = |0⟩⟨0| − |1⟩⟨1|, γ↓ > 0, γ↑ ≥ 0, γϕ ≥ 0, and Ω, ∆ ∈ R.
Here γ↑ /γ↓ = e−βω0 encodes the Boltzmann factor of the thermal bath at inverse temperature
β = 1/(kB T ), with T → 0+ corresponding to γ↑ → 0+ at fixed γ↓ > 0.
Theorem 4.1 (Exact Driven Optical Bloch Curvature and Three-Tier T → 0+ Hierarchy). Let
LOB be the Optical Bloch generator (17) with γ↓ > 0, γ↑ ≥ 0, γϕ ≥ 0, and Ω, ∆ ∈ R.
(i) Exact U (1)-Adapted 6 × 6 Block Reduction and Bohr–Bloch Detuning Invariance:
In the ordered basis {(σ+ , |0⟩), (σ+ , |1⟩), (σ− , |0⟩), (σ− , |1⟩), (σz , |0⟩), (σz , |1⟩)} of M2 (C)0 ⊗C2 ,
the Gram matrix G1 splits as 2 × 2 ⊕ 1 × 1 ⊕ 1 × 1 ⊕ 2 × 2:
 γ↓
2





G1 = 




+ 2γϕ
0
0
0
0
−γ↓

0

γ↓
2

0
0
0
0

0
0

γ↑
2

0
0
0

0
0 −γ↓
0
0
0 

0
0
0 

,
γ↑

+
2γ
γ
0
ϕ
↑
2

γ↑
2γ↑
0 
0
0
2γ↓


(18)

whose {0, 5} and {3, 4} block determinants are exactly 4γ↓ γϕ and 4γ↑ γϕ . The matrix G2 (LOB )
is identically independent of the detuning ∆:
∂G2 (LOB )
≡ 0
∂∆

=⇒

κcb (γ↓ , γ↑ , γϕ , Ω, ∆) ≡ κcb (γ↓ , γ↑ , γϕ , Ω, 0),
10

(19)


and its nonzero entries are given explicitly by (writing Σ := γ↓ + 8γϕ + γ↑ ):
 (γ↓ +4γϕ )2 +γ↓ γ↑
4




G2 = 




∗
0

iΩ(γ↓ −2γϕ )
2
γ↓ Σ
4

∗
∗
∗

0
0

0

γ↑ Σ
4

0
0
0

∗
0
0

−

iΩ(γ↓ −γ↑ )
2

0
iΩ(2γϕ −γ↑ )
2
(γ↑ +4γϕ )2 +γ↓ γ↑
4

∗
∗

−iΩ(2γϕ − γ↑ )
0
0
γ↑ (γ↓ +γ↑ )
2

γ↑ (3γ↓ + γ↑ )
0

γ (γ↓ +γ↑ )
2



− ↓

0
0




.

−iΩ(γ↓ − 2γϕ )


(20)

0
γ↓ (γ↓ + 3γ↑ )

All five Rabi couplings vanish simultaneously if and only if γ↓ = γ↑ = 2γϕ (the SU (2)invariant depolarizing point, where κcb ≡ 32 γ↓ for all Ω, ∆ ∈ R). Moreover, because the 4 × 4
principal submatrix on {1, 2, 4, 5} is diagonal, the positivity phase boundary G2 > 0 reduces
algebraically to a 2 × 2 Schur complement S2 (γ↓ , γ↑ , γϕ , Ω) > 0 on {0, 3}.
(ii) Exact Closed-Form Curvature and Positivity Threshold at γϕ = 0: For pure thermal
1 2 2
amplitude damping (γϕ = 0) with γ↓ ≥ γ↑ > 0, det(G2 − κG1 ) = 64
γ↓ γ↑ P1 (κ)P2 (κ), where
P1 (κ) = 4γ↓ γ↑ κ2 − 4(γ↓ + γ↑ )(γ↓ γ↑ − Ω2 )κ + γ↓ γ↑ (γ↓ + γ↑ )2 − 2Ω2 (3γ↓2 + 2γ↓ γ↑ + γ↑2 ), (21)
and P2 (κ) = P1 (κ)|γ↓ ↔γ↑ . The discriminant of P1 is the exact sum of squares ∆(P1 ) =
16Ω2 Ω2 (γ↓ + γ↑ )2 + 4γ↓3 γ↑ ≥ 0, yielding the closed-form curvature
q

κcb (γ↓ , γ↑ , 0, Ω) =

(γ↓ + γ↑ )(γ↓ γ↑ − Ω2 ) − |Ω| Ω2 (γ↓ + γ↑ )2 + 4γ↓3 γ↑

,

(22)

γ↓ γ↑ (γ↓ + γ↑ )2
.
2 3γ↓2 + 2γ↓ γ↑ + γ↑2

(23)

2γ↓ γ↑

and the exact Rabi positivity threshold
κcb (γ↓ , γ↑ , 0, Ω) > 0 ⇐⇒ Ω2 < Ω2crit (γ↓ , γ↑ ) :=

(iii) Zero-Temperature (T = 0) Phase Structure — Undriven Dephasing Discontinuity
and Rabi Catastrophe: At γ↑ = 0:
κcb (γ↓ , 0, γϕ , 0) =

 γ↓



(γϕ = 0),



min γ↓ , 2γϕ

(γϕ > 0),

2

2

κcb (γ↓ , 0, γϕ , Ω) = −∞

(∀Ω ̸= 0, ∀γϕ ≥ 0).

(24)
In particular, even at Ω = 0, switching on infinitesimal pure dephasing produces a sharp
γ
boundary discontinuity limγϕ →0+ κcb (γ↓ , 0, γϕ , 0) = 0 ̸= 2↓ = κcb (γ↓ , 0, 0, 0), and any nonzero
Rabi drive collapses κcb instantaneously to −∞ regardless of γϕ .
(iv) Three-Tier T → 0+ Critical-Exponent Hierarchy and AM–GM Optimal Dephasing: Fix γ↓ > 0 and Ω ̸= 0. As γ↑ → 0+ , pure dephasing induces a three-tier
critical-exponent crossover:

κcb (γ↓ , γ↑ , γϕ , Ω)

∼

γ↑ →0+


Ω2



−


γ↑



r

γ

−|Ω|

(γϕ = 0, exponent − 1),
ϕ


γ↑






γ↓ 1/4


−|Ω|

γ↑

(fixed γϕ > 0, exponent − 12 ),

(25)


√
optimal γϕ∗ = 12 γ↓ γ↑ , exponent − 41 .
q

In particular, at low temperature over-dephasing (γϕ → ∞) degrades curvature as −|Ω| γϕ /γ↑ ,
producing a finite Goldilocks pure-dephasing window γϕ∗ (γ↓ , γ↑ , Ω) ∈ (0, ∞) that can flip
curvature from negative to strictly positive and back to negative as γϕ increases.
11


Proof. (i) Direct evaluation of (2)–(3) on {σ+ , σ− , σz } yields (18) and (20) (certified in exact
Q(i) in Suite 3 of verify_zero_float.py). Detuning invariance (19) follows immediately
from (4): with σ− = |0⟩⟨1|, σ+ = |1⟩⟨0|, and σz = |0⟩⟨0| − |1⟩⟨1|, we have [σz , σ± ] = ∓2σ±
and [σz , σz ] = 0, so every term i[∆σz , Lα ] is a purely imaginary scalar multiple of Lα , giving
[Lα , X]∗ [i[∆σz , Lα ], Y ] + [i[∆σz , Lα ], X]∗ [Lα , Y ] = (∓2i∆ ± 2i∆)[Lα , X]∗ [Lα , Y ] = 0 identically.
The block determinants 4γ↓ γϕ and 4γ↑ γϕ and SU (2)-immunity condition are verified in Lean 4
(thm13–thm14).
(ii) At γϕ = 0, ker G1 = span{kA , kD } with kA = (2, 0, 0, 0, 0, 1)T and kD = (0, 0, 0, −2, 1, 0)T ,
on which G2 is strictly positive definite for γ↓ , γ↑ > 0. Expanding det(G2 − κG1 ) gives
1 2 2
2
2
2
64 γ↓ γ↑ P1 (κ)P2 (κ) with P1 in (21). The discriminant identity ∆(P1 ) = 16Ω (Ω (γ↓ + γ↑ ) +
3
2
2
2
4γ↓ γ↑ ) ≥ 0 and the dominance P2 (0) − P1 (0) = 4Ω (γ↓ − γ↑ ) ≥ 0 (for γ↓ ≥ γ↑ ) are proved in
Lean 4 (thm15–thm18), establishing (22) and (23).
(iii) Set γ↑ = 0 in (18)–(20). At Ω = 0, G1 and G2 are simultaneously block-diagonal on
{0, 5} ⊕ {1} ⊕ {2} ⊕ {3} ⊕ {4}: indices {2, 4} are identically zero in both G1 and G2 ; index {1}
γ
gives (G2 )1,1 /(G1 )1,1 = (γ↓ + 8γϕ )/2 ≥ γ↓ /2; on {0, 5}, G2 − 2↓ G1 = diag(γ↓ γϕ + 4γϕ2 , 0) ≥ 0
with exact zero eigenvalue on (0, 1)T (Lean thm21), yielding minimum generalized eigenvalue
γ↓
2
2 ; and on index {3}, (G1 )3,3 = 2γϕ while (G2 )3,3 = 4γϕ . When γϕ = 0, index {3} vanishes
γ↓
in both matrices so κcb = 2 ; when γϕ > 0, index {3} contributes the generalized eigenvalue
γ
4γϕ2 /(2γϕ ) = 2γϕ , giving κcb (γ↓ , 0, γϕ , 0) = min( 2↓ , 2γϕ ) (certified in exact Q(i) in Suite 3 at
γϕ = 1/10 ⇒ κcb = 1/5 and γϕ = 1/2 ⇒ κcb = 1/2). For Ω ̸= 0: when γϕ > 0, e2 ∈ ker G1 has
(G2 )2,2 = 0 and (G2 )2,3 = iΩγϕ ̸= 0, giving {2, 3} minor −Ω2 γϕ2 < 0 for all κ ∈ R; when γϕ = 0,
e3 ∈ ker G1 has (G2 )3,3 = 0 and (G2 )3,0 = 2i Ωγ↓ =
̸ 0, giving {3, 0} minor − 14 Ω2 γ↓2 < 0 for all
κ ∈ R (Lean thm19). Hence κcb = −∞ unconditionally whenever Ω ̸= 0.
(iv) For γϕ = 0, expanding (22) as γ↑ → 0+ yields κcb = −Ω2 /γ↑ + O(1). For fixed γϕ > 0 as
γ
γ↑ → 0+ , the O(γ↑ ) subspace of G1 is spanned by e2 (λ = γ↑ /2) and ṽ4 = e4 − 2γ↑ϕ e3 + O(γ↑2 )
−1/2

(λ = 2γ↑ + O(γ↑2 )). In M = G1

−1/2

G2 G1

, e2 couples to e3 (λ ∼ 2γϕ ) with leading entry

q

−1
iΩ γϕ /γ↑ , while ṽ4 couples orthogonally to the {0, 5} block (where (G−1
1 )0,0 = (2γϕ ) ) with

q

−1/2

leading norm |Ω| γϕ /γ↑ (both blocks orthogonal at leading order O(γ↑

)), yielding κcb =

q

−|Ω| γϕ /γ↑ + O(1).
√
Now set γ↑ = ε2 γ↓ and γϕ = cεγ↓ with fixed c > 0 and ε → 0+ (so γϕ / γ↓ γ↑ = c and
ε−1/2 = (γ↓ /γ↑ )1/4 ). Diagonalizing the 2 × 2 blocks G1,A ({0, 5}) and G1,D ({3, 4}) in (18)
through O(ε) produces six orthonormal G1 -eigenvectors partitioned into heavy O(1), medium
O(ε), and light O(ε2 ) scales:
√ (2, 0, 0, 0, 0, 1)T + O(ε2 ),
wA = √15 (1, 0, 0, 0, 0, −2)T + 258cε
5

λ(wA ) = 25 γ↓ + O(ε),

ε
ṽ3 = e3 + 2c
e4 + O(ε2 ),

λ(ṽ3 ) = 2cεγ↓ + O(ε2 ),

e2 = (0, 0, 1, 0, 0, 0)T ,

λ(e2 ) = 21 ε2 γ↓ ,

e1 = (0, 1, 0, 0, 0, 0)T ,

λ(e1 ) = 21 γ↓ ,

√ (1, 0, 0, 0, 0, −2)T + O(ε2 ),
ũA = √15 (2, 0, 0, 0, 0, 1)T − 258cε
5

λ(ũA ) = 58 cεγ↓ + O(ε2 ),

ε
ṽ4 = e4 − 2c
e3 + O(ε2 ),

λ(ṽ4 ) = 2ε2 γ↓ + O(ε3 ).

Crucially, because G2 in (20) is Hermitian, (G2 )5,3 = (G2 )3,5 = +iΩ(γ↓ − 2γϕ ), so the O(1)
coupling between the two medium modes ũA and ṽ3 cancels identically:

1   iΩγ↓ 
⟨ũA , G2 ṽ3 ⟩ = √ 2 −
+ (+iΩγ↓ ) + O(ε) = O(ε),
2
5
−1/2

−1/2

contributing only O(1) (not O(ε−1 )) in M = G1 G2 G1 . Computing all remaining entries
of M in the ordered orthonormal basis {wA , ṽ3 , e2 } ⊕ {e1 , ũA , ṽ4 } yields exact leading-order
12


decoupling into two identical disjoint 3 × 3 tridiagonal blocks M = ε−1/2 (T ⊕ T ) + O(1), where


 0


T =  iΩ
 √
2 c
0

iΩ
− √
2 c
0
√
iΩ c



0



√ 
.
−iΩ c



(26)

0

√

Indeed, ⟨wA , G2 ṽ3 ⟩ = √15 (− 2i Ωγ↓ − 2iΩγ↓ ) + O(ε) = − 25 iΩγ↓ + O(ε), which divided by
q
√
5
√ ε−1/2 ; similarly ⟨ṽ3 , G2 e2 ⟩ = −iΩcεγ↓ + O(ε2 ) divided by
5cε γ↓ gives − 2iΩ
2 γ↓ · 2cεγ↓ =
c
q
√ −1/2
iΩγ
1 2
2cεγ↓ · 2 ε γ↓ gives −iΩ c ε
; and identically in the second block ⟨e1 , G2 ũA ⟩ = − √5↓ +O(ε)
q

4iΩcεγ
1
8
iΩ
√ −1/2 , while ⟨ũA , G2 ṽ4 ⟩ = − √ ↓ + O(ε2 ) divided by
2 γ↓ · 5 cεγ↓ gives − 2 c ε
5
q
q
√ −1/2
8
1
2
cεγ
·
2ε
γ
gives
−iΩ
c
ε
.
Both
blocks
T
have
exact
eigenvalues
0
and
±|Ω|
c + 4c
, so
↓
↓
5

divided by

 γ 1/4
1
√
↓
κcb (γ↓ , γ↑ , c γ↓ γ↑ , Ω) = −|Ω|
c+
+ O(1) = −|Ω|
γ↑
4c
r

s

γϕ
γ↓
+
+ O(1).
γ↑
4γϕ

1
By AM–GM (Lean thm20: (4γϕ2 + γ↓ γ↑ )2 − 16γ↓ γ↑ γϕ2 = (4γϕ2 − γ↓ γ↑ )2 ≥ 0), c + 4c
≥ 1 with unique
√
equality at c = 12 , i.e., γϕ∗ = 12 γ↓ γ↑ , giving the exact optimal envelope −|Ω|(γ↓ /γ↑ )1/4 .

Remark 4.2 (Goldilocks Rescue and Non-Unital Tilted-Dephasing Chirality). At moderate
temperature (γ↓ = 1, γ↑ = 1/4, Ω = 1), pure dephasing produces a full sign-flip rescue: κcb (γϕ =
0) < 0 (≈ −5.077), rising to κcb (γϕ = 1/2) > + 12 (peak ≈ +0.529 at γϕ∗ ≈ 0.583), and collapsing
back to negative curvature κcb (γϕ = 5) < 0 (≈ −0.115; inset of Figure 2(a); exact Q(i) inertia
certificates in Suite 3 and decimal values in scripts/reproduce_numerics.py). Moreover,
tilting the dephasing axis to L3 = 35 σz + 45 σx breaks the U (1) symmetry of (17) and induces
genuine non-unital chiral curvature rectification: for H = σy + σz at γ↓ = 1, γ↑ = γϕ = 1/2,
7
> κcb (−H) (numerically −0.585 vs. −0.887).
exact Q(i) inertia certifies κcb (+H) > − 10

5

Goldilocks Over-Dephasing Windows on Driven CompleteGraph Semigroups KN (γ)

We now resolve Open Problem 2 of [7] completely for all N ≥ 2 by characterizing the finite-γ
optimal dephasing window of the driven complete-graph Davies–dephasing family on MN (C):
LKN (γ),h (X) = i h(JN − IN ), X +


N
γ X
1 X
DEii (X),
DEij (X) +
N i̸=j
N i=1

(27)

where JN = i,j Eij is the all-ones matrix, γ ≥ 0 is the dephasing strength, and h ∈ R is the
coherent hopping amplitude. At γ = 1, LKN (1),0 simplifies identically to the SU (N )-invariant
P

depolarizing generator Ldep (X) = Tr(X)
N IN − X.
Theorem 5.1 (Universal Goldilocks Over-Dephasing Law on KN (γ) for All N ≥ 2). For the
driven complete-graph semigroup (27) on MN (C) (N ≥ 2):
(i) Exact N = 2 Master Cubic Polynomial: At N = 2, det(G2 (LK2 (γ),h ) − κG1 (γ)) =
c PK2 (γ, h; κ)2 , where the exact cubic factor is
PK2 (γ, h; κ) = 16γκ3 − 4(6γ 2 + 8γ + 1)κ2 + 4(2γ 3 + 9γ 2 + 6γ + 1)κ
− (2γ + 1)3 + 4h2 (γ − 1)2 (2γ + 3 − 4κ).
13

(28)


(a) Optical Bloch T → 0 + Three-Tier Critical Exponents
10

(b) Universal Goldilocks Over-Dephasing Window on KN(γ)
1.0

γϕ = 0: −κcb ∼ Ω2/γ ↑ (exp. −1)

6

−κcb ∼ Ω(γ ↓ /γ ↑ )

1/4

Completely bounded curvature κcb(KN(γ), h)

γϕ* = 12 √ γ ↓ γ ↑ :

(exp. −1/4)

104

102

Rescue window (γ ↑ = 1/4)

100

0

κcb

Curvature blowup magnitude −κcb

γϕ = 1: −κcb ∼ Ω√ γϕ/γ ↑ (exp. −1/2)

10

−2
−4

−2

0

10

−6

1

2

10

−5

γϕ

3

4

10

Strict over-dephasing
peaks γ * (N, h) > 1

0.8

0.6

0.4

0.2

0.0

−0.2

SU(N) immune point γ = 1
K2(γ), plateau 12 + 14 = 0.750, peak γ * = 2.098

−0.4

K3(γ), plateau 12 + 19 = 0.611, peak γ * = 1.359

Coherent Zeno
deficit (γ ≫ 1)

1 = 0.562, peak γ = 1.190
K4(γ), plateau 12 + 16
*

5

−4

10

−3

10

−2

10

1

−1

2

3

4

5

6

Dephasing rate γ (at drive h = 1/2)

Thermal excitation rate γ ↑ (γ ↓ = 1, Ω = 1)

Figure 2: Optical Bloch Three-Tier T → 0+ Crossover and Universal KN (γ) Goldilocks
Over-Dephasing Window. (a) Log–log scaling of −κcb vs. thermal excitation rate γ↑
at γ↓ = 1, Ω = 1, verifying the three exact critical exponents −1 (γϕ = 0), −1/2 (fixed
√
γϕ = 1), and −1/4 (AM–GM optimal γϕ∗ = 12 γ↓ γ↑ ). Inset: Goldilocks sign-flip rescue at
∗
γ↑ = 1/4 (positive shaded window around γϕ ≈ 0.583). (b) Driven complete-graph semigroups
KN (γ) + i[h(JN − IN ), ·] at h = 1/2 for N = 2, 3, 4: circles mark the SU (N )-immune plateaus
1
1
2 + N 2 at γ = 1, stars mark the strictly over-dephased global Goldilocks optima γ∗ (N, h) > 1
(computed via golden-section search, matching Table 2), and large γ exhibits coherent Zeno
collapse.
Around γ = 1 + δ, its smallest root expands as
κcb K2 (1 + δ), h =


3 1
32h2 + 3 2
+ δ−
δ + O(δ 3 ),
4 4
36

(29)

yielding the exact large-|h| Goldilocks over-dephasing peak γ∗ (2, h) = 1+ 2(32h92 +3) +O(h−4 ) >
9
−4 ) > 0 above 3 .
1 with curvature enhancement 16(32h
2 +3) + O(h
4

(ii) Exact Operator Identities and Two-Point Spectrum at γ = 1: For every N ≥ 2 and
every h ∈ R, Gcoh
2 (KN (γ), h) = h(1 − γ)C0 vanishes identically at γ = 1, and

1
IdN + N µ∗ µ ,
2N

G1 (1) =

G2 (KN (1), h) =

3
1
IdN + µ∗ µ.
4N
4

(30)

Consequently, the generalized curvature operator M0 = G1 (1)−1 G2 (KN (1), h) has the exact
two-point spectrum
spec(M0 ) =

n1

2

+

o
1
3
∗
2
(mult
N
on
im
µ
),
(mult
N
(N
−
2)
on
ker
µ)
,
N2
2

with spectral gap ∆N := 32 −
h ∈ R.

1
1
2 + N2


(31)

2

= NN−1
> 0, so κcb (KN (1), h) = 12 + N12 for all
2

(iii) Exact General-N Perturbation Laws and Unconditional Global Over-Dephasing
Window: Let P0 be the G1 (1)-orthogonal spectral projection onto the N -dimensional ground

14


eigenspace im(µ∗ ) of M0 , and let W := G1 (1)−1 C0 . Then for every N ≥ 2:
N −1
(N + γ) IN ,
2

N − 1
2
2
N
(N
−
N
+
3)
+
2N
(N
−
1)γ
+
(N
+
2)γ
IN ,
µG2 (KN (γ), 0)µ∗ =
4N 2
P0 W P0 = 0 (for every Hermitian H),
N (3N − 2)
N (N − 2)
µC0 G1 (1)−1 C0 µ∗ =
IN +
JN .
8
8
µG1 (γ)µ∗ =

(32)
(33)
(34)
(35)

Consequently, for every N ≥ 2 and every h ∈ R,
N2 + 2
∂κcb (KN (γ), h)
= c1 (N ) :=
> 0,
∂γ
2N 2 (N + 1)
γ=1
−1
2
ccoh
2 (N ) := λmax ∆N P0 W P0


=

(36)

N 3 (N + 2)
.
4(N − 1)(N + 1)2

(37)

Furthermore, for every N ≥ 2 and every h ∈ R:
(a) On the under-dephased interval γ ∈ [0, 1),
1 1 (γ − 1) (N + 2)γ + N (N − 1)
κcb (KN (γ), h) ≤ κcb (KN (γ), 0) ≤ + 2 +
2 N
2N 2 (N + γ)


<

1 1
+
.
2 N2
(38)

(b) As γ → ∞, the curvature converges to the exact finite Zeno limit
κ∞ (N, h) := lim κcb (KN (γ), h) =
γ→∞

1
N3
1
+
−
h2 ,
2 N
2(N + 2)

(39)

approached strictly from above for every h ̸= 0 according to the exact O(γ −1 ) tail law
c+ (N, h)
+ O(γ −2 ),
γ
N 3 (N 2 − 2N + 4) 2 N 7 (3N − 2) 4
h +
h > 0.
c+ (N, h) :=
2(N + 2)2
8(N + 2)3

κcb (KN (γ), h) = κ∞ (N, h) +

(40)

Hence, for every N ≥ 2 and every finite drive h ̸= 0, the global curvature maximum on
[0, ∞) never occurs on [0, 1], never pins to γ = 1, and never escapes to γ = ∞, but is always
attained at a finite strictly over-dephased optimum γ∗ (N, h) ∈ (1, ∞), obeying at large |h|:
(N − 1)(N + 1)(N 2 + 2)
+ O(h−4 ),
N 5 (N + 2) h2
1
1  (N − 1)(N 2 + 2)2
+ 2 =
+ O(h−4 ),
κcb (KN (γ∗ ), h) −
2 N
4N 7 (N + 2) h2
γ∗ (N, h) = 1 +

(41)
(42)

3

N
2
before approaching the finite Zeno limit κ∞ (N, h) = 12 + N1 − 2(N
+2) h (which turns negative

for |h| >

q

(N +2)2
N4

by the Coherent Quantum Zeno Deficit [7]).

Proof. (i) At N = 2, E00 = (I + σz )/2 and E11 = (I − σz )/2 give γ2 (DE00 + DE11 ) = γ4 Dσz , while
1
1
2 (DE01 + DE10 ) = 2 (Dσ− + Dσ+ ). Hence LK2 (γ),h coincides with the Optical Bloch generator (17)
at (γ↓ , γ↑ , γϕ , Ω, ∆) = ( 12 , 12 , γ4 , h, 0). Substituting into (18)–(20) yields (28), whose γ = 1
factorization PK2 (1, h; κ) = (4κ − 3)(2κ − 3)2 , cleared-denominator degree-7 Taylor identity
2 +3)d2
363 PK2 (1 + d, h; 27+9d−(32h
) = d3 Q(d, h), and quadratic square-completion optimality are
36
formally proved in Lean 4 (thm22–thm25).
15


(ii) For any traceless X, Y ∈ MN (C)0 , Ldep (X) = −X and Ldep (Y ) = −Y . Substituting
directly into (2) and (3) gives the exact operator identities

1  Tr(X ∗ Y )
1 ∗
Tr(X ∗ Y ) 
IN − X ∗ Y + 2X ∗ Y =
X Y +
IN ,
2
N
2
N

1
1 ∗
3 Tr(X ∗ Y ) 
Γ2 (Ldep )(X, Y ) = Ldep (Γdep (X, Y )) + 2Γdep (X, Y ) =
X Y +
IN .
2
4
N

Γdep (X, Y ) =

Evaluating on v = (|va ⟩)da=1 in any orthonormal basis {Ba } of MN (C)0 yields ⟨v, G1 (1)v⟩ =
1
1
1
3
2
2
2
2
2 (∥µv∥ + N ∥v∥ ) and ⟨v, G2 (1)v⟩ = 4 (∥µv∥ + N ∥v∥ ), proving (30) unconditionally for all
e 1 (1) = 1 Id , so G1 (1) = 1 Φ∗ Φ has eigenvalues 1 on ker µ and N on
N ≥ 2! (In particular, G
2N
2N
2N
2
)
3
∗ ), where µ∗ µ = N 2 −1 I, M
im(µ∗ ).) On ker µ, M0 = G1 (1)−1 G2 (1) acts as 3/(4N
=
;
on
im(µ
0
2
N
1/(2N )
3

acts as 4N
1

2

+ N4N−1
2

+ N2N−1
2N

2

1
1
= N2N+2
2 = 2 + N 2 (Lean thm03, thm26), proving (31).

(iii) Every vector in im(µ∗ ) has the form v|u⟩ = µ∗ |u⟩ = (Ba∗ |u⟩)da=1 for |u⟩ ∈ CN . Using
the completeness of {Ba } ∪ {N −1/2 IN } and {Eij }, for any operator L ∈ MN (C) the linear
P
commutator evaluation DL (v) := da=1 [L, Ba ]|va ⟩ satisfies the one-line contraction identity
DL (µ∗ |u⟩) =

N
X

[L, Eij ]Eji |u⟩ =

i,j=1

N
X

(LEii −Eij LEji )|u⟩ = (N L−Tr(L)IN )|u⟩ = N L◦ |u⟩.

i,j=1

(43)
We now evaluate all four identities (32)–(35) directly from (43):
P
1. Proof of (32) and (33): For LKN (γ),0 = Ldep + (γ − 1)Ldiag where Ldiag = N1 N
k=1 DEkk ,
1
◦ =E
applying (43) to L = Ekk (Ekk
−
I
)
gives
kk
N N
∗
µGdiag
1 µ =

N
N 

1 X
N X
2
1
N −1
2
◦ 2
N (Ekk ) =
Ekk − Ekk + 2 IN =
IN .
2N k=1
2 k=1
N
N
2
2

2

Combining with µG1 (1)µ∗ = N2 µµ∗ = N 2−1 IN yields µG1 (γ)µ∗ = N 2−1 IN + (γ − 1) N 2−1 IN =
γ−1
N −1
Tr X
2 (N +γ)IN , proving (32). For (33), decompose LKN (γ),0 (X) = −X + N IN + N (diag(X)−
X), so on off-diagonal Eij (i ̸= j), L(Eij ) = −λoff Eij with λoff = 1 + γ−1
N , while on traceless
 γ−1
P
Tr(X ∗ Y )
1
∗
diagonal Ba , L(Ba ) = −Ba . Writing Γγ (X, Y ) = 2 X Y + N IN + 2N k [Ekk , X]∗ [Ekk , Y ]
and evaluating 12 (L(Γγ (Ba , Bb )) − Γγ (LBa , Bb ) − Γγ (Ba , LBb )) contracted with µ∗ on the matrixP
P
unit basis {Eij (i ̸= j), Cartan} via i̸=j Eji Eij = (N − 1)IN and Cartan Ba∗ Ba = NN−1 IN :
−1
• From Γdep : 12 a,b Ba L(Γdep (Ba , Bb )) + (λa + λb )Γdep (Ba , Bb ) Bb∗ yields N
(N 3 − N 2 +
4N 2

∗
∗
3N ) + (N 2 − 1)(γ − 1) IN (plus the γ−1
N (diag(X Y ) − X Y ) term from L(Γdep )).


P

• Combining the diag(Ba∗ Bb ) − Ba∗ Bb action with Γdiag (where [Ekk , Eij ] = (δki − δkj )Eij gives
Γdiag (Eij , Eij ) = N1 Ejj for i ̸= j and 0 on Cartan diagonals) yields the exact quadratic
polynomial in γ:
µG2 (KN (γ), 0)µ∗ =


N − 1
2
2
N
(N
−
N
+
3)
+
2N
(N
−
1)γ
+
(N
+
2)γ
IN ,
4N 2

independently verified in exact Q(i) for N = 2, 3 in Suite 4 and for N = 4, 5 in scripts/reproduce_numerics.
Dividing (33) by (32) gives the exact Rayleigh quotient on P0 :
RP0 (γ) −

1

2

+

1  N (N 2 − N + 3) + 2N (N − 1)γ + (N + 2)γ 2 − (N 2 + 2)(N + γ)
=
N2
2N 2 (N + γ)

(γ − 1) (N + 2)γ + N (N − 1)
=
,
2N 2 (N + γ)
16


which is strictly negative for all N ≥ 2 and all γ ∈ [0, 1) (Lean thm06) and has exact derivative
2
(N −1)
at γ = 1 equal to c1 (N ) = (N +2)+N
= 2NN2 (N+2+1) > 0 (Lean thm07)!
2N 2 (N +1)
2. Proof of (34) (P0 W P0 = 0 for every Hermitian H): Since Gcoh
2 (KN (1), h) = 0, we have
C0 = −Gcoh
(L
,
H).
Applying
(43)
to
both
E
and
i[H,
E
]
(which
is already traceless)
diag
kk
kk
2
N
inside (4) gives, for any |u⟩, |w⟩ ∈ C ,
⟨µ∗ u, C0 µ∗ w⟩ = −
=−

N 

1 X
◦
◦
⟨N Ekk
u, N i[H, Ekk ]w⟩ + ⟨N i[H, Ekk ]u, N Ekk
w⟩
4N k=1
N
N X
◦
⟨u, {Ekk
, i[H, Ekk ]}w⟩.
4 k=1

1
◦ =E
Since Ekk
kk − N IN and
N
X

k=1 [H, Ekk ] = [H, IN ] = 0,

PN

◦
{Ekk
, i[H, Ekk ]} = i

k=1

=i

N
X

Ekk (HEkk − Ekk H) + (HEkk − Ekk H)Ekk


k=1
N
X

(Ekk HEkk − Ekk HEkk ) = 0!

k=1

Hence µC0 µ∗ = 0 identically for every Hermitian H ∈ Herm(MN (C)), proving P0 W P0 = 0.
∗
3. Proof of (35) and ccoh
2 (N ): Because P0 W P0 = 0, the vector C0 µ |u⟩ lies entirely in ker µ,
−1
−1
on which G1 (1) acts as multiplication by 2N . Thus ⟨u, µC0 G1 (1) C0 µ∗ u⟩ = 2N ∥C0 µ∗ u∥2 .
By (4) and (43), the a-th component of C0 µ∗ |u⟩ is
(C0 µ∗ |u⟩)a = −

N 

1X
◦
[Ekk , Ba ]∗ (i[H, Ekk ]) + [i[H, Ekk ], Ba ]∗ Ekk
|u⟩.
4 k=1

By Lemma 2.1’s completeness identity
X, Y ∈ MN (C) satisfy
d
X

Pd

∗
a=1 Ba U Ba

= Tr(U )IN − N1 U , any two traceless

[X, Ba ][Y, Ba ]∗ = N XY ∗ + Tr(XY ∗ )IN .

a=1

Set Ak := i[H, Ekk ] = i j̸=k (Ejk − Ekj ) for H = JN − IN ; each Ak is Hermitian, traceless, and
P
◦ , B ], expanding 16 Pd (C µ∗ )∗ (C µ∗ )
zero-diagonal with N
, Ba ] = [Ekk
a
0
0
a
a
k=1 Ak = 0. Since [Ekk
a=1
P
◦ A = PN E A = −i(J − I ), S ∗ =
yields four sums, evaluated using S := N
E
N
N
k=1 kk k
k=1 kk k
PN
◦ = i(J − I ), and (J − I )2 = I + (N − 2)J :
A
E
N
N
N
N
N
N
k
k=1
kk
P

◦ , E ◦ ) term: Using
◦
◦
(a) (Ekk
δkm − N1 , this equals N k Ak Ekk Ak +
mm
k Ak = 0 and Tr(Ekk Emm ) =
P
P
P
2
k Ak . Direct index summation gives Ak Ekk Ak = P p,q̸=k Epq , so
k Ak Ekk Ak = IN +
(N − 2)JN , and A2k = (N − 1)Ekk + Ak Ekk Ak , so k A2k = N IN + (N − 2)JN . Total:
2N IN + (N + 1)(N − 2)JN .

P

P

∗
◦ A )(
◦
(b) (Ak , Am ) term: The N -part is N ( k Ekk
k
m Am Emm ) = N SSP= N IN + N (N − 2)JN .
P
◦ = 0, the trace part is 2N
◦ 2
Since Tr(Ak Am ) = 2N δkm −2 and k Ekk
k (Ekk ) = 2(N −1)IN .
Total: (3N − 2)IN + N (N − 2)JN .

P

P

◦ , A ) and (A , E ◦ ): Both trace parts vanish because Tr(E ◦ A ) = 0.
(c) Cross terms (Ekk
m
kk m
Pk mm◦ 2
P
◦ A )2 = N ((S ∗ )2 + S 2 ) = −2N I −
The N -parts evaluate to N ( k Ak Ekk
) + N ( k Ekk
N
k
2N (N − 2)JN .

17


Summing (a)+(b)+(c), the IN coefficients give 2N + (3N − 2) − 2N = 3N − 2 and the JN
coefficients give ((N + 1) + N − 2N )(N − 2) = N − 2. Multiplying by 2N/16 = N/8 yields
N (N − 2)
N (3N − 2)
IN +
JN ,
8
8
which is (35) for every N ≥ 2 (and additionally certified in exact Q(i) for N = 2, 3 in Suite 4).
Because N ≥ 2 =⇒ N (N8−2) ≥ 0, the largest eigenvalue of µC0 G1 (1)−1 C0 µ∗ is attained on the
−2)
+2)
all-ones vector 1 ∈ CN and equals N (3N
+ N N (N8−2) = N (N −1)(N
(with the (N − 1)-fold
8
8
N (3N −2)
orthogonal eigenvalue
). Since Q0 = I − P0 is a single eigenspace of M0 with gap
8
2
N 2 −1
∗
∆N = N 2 , and µG1 (1)µ = N 2−1 IN , the largest eigenvalue of the second-order Rayleigh–
2
Schrödinger penalty ∆−1
N P0 W P0 is
µC0 G1 (1)−1 C0 µ∗ =

N (N −1)(N +2)
N 3 (N + 2)
coh
c2 (N ) = N 2 −1 8 N 2 −1 =
4(N − 1)(N + 1)2
· 2
N2

(Lean thm09, thm28).
4. Proof of the Global Sub-Plateau Bound (38), Exact Zeno Limit (39)–(40), and Unconditional Existence of γ∗ (N, h) ∈ (1, ∞): First, consider entrywise complex conjugation
σ(X) := X, which is a genuine ∗-automorphism of MN (C) (σ(X ∗ Y ) = σ(X)∗ σ(Y )). Because the jump operators Eij and the Hamiltonian H = JN − IN have purely real entries,
σ(LKN (γ),0 (X)) = LKN (γ),0 (σ(X)) whereas σ(i[hH, X]) = −i[hH, σ(X)]. Thus LKN (γ),−h =
σ ◦ LKN (γ),+h ◦ σ, so in any real orthonormal basis of MN (C)0 , G1 (−h) = G1 (+h) and
G2 (−h) = G2 (+h), which share the exact same eigenvalues: κcb (KN (γ), −h) = κcb (KN (γ), +h).
0 )v⟩
Because κcb (KN (γ), h) = inf ∥v∥=1 ⟨v,(G2 (γ,0)+h(1−γ)C
is the infimum of affine functions of h,
⟨v,G1 (γ)v⟩
it is concave in h, so
κcb (KN (γ), h) =


1
κcb (KN (γ), +h) + κcb (KN (γ), −h) ≤ κcb (KN (γ), 0) ≤ RP0 (γ).
2

By (32)–(33) and Lean thm06, RP0 (γ) < 21 + N12 for all γ ∈ [0, 1), proving (38).
(0)

Second, to establish (39)–(40) for every N ≥ 2, write G1 (γ) = G1 + γGdiag
and G2 (γ, h) =
1
N
2
A0 + γA1 + γ A2 + h(1 − γ)C0 , and decompose MN (C)0 ⊗ C = Vc ⊕ R ⊕ Koff orthogonally,
where Vc := Cartan ⊗ CN (dim N (N − 1)), R := span{Eij ⊗ |j⟩ : i =
̸ j} (dim N (N − 1)), and
2
Koff := span{Eij ⊗ |m⟩ : i ̸= j, m ̸= j} (dim N (N − 1) ).
(a) Block structure: Because [Ekk , D] = 0 and LKN (γ),0 (D) = −D for every traceless diagonal
D ∈ Cartan, we have Gdiag
1 |Vc = A2 |Vc = A1 |Vc = C0 |Vc = 0, and Vc decouples completely
from Koff in G1 (γ) and G2 (γ, h). On Vc , direct evaluation of Γ0 and Γ2 (KN (0), 0) on
diagonal traceless matrices gives
G1,c =

1
1
IVc + µ∗c µc ,
2N
2

A0,c =

3
1
IVc + µ∗c µc ,
4N
4

1
1
◦ )2 = N −1 I . Hence A
where µc := µ|Vc satisfies µc µ∗c = k (Ekk
0,c ≥ ( 2 + N )G1,c on Vc
N
N
∗
◦
with equality if and only if w ∈ im(µc ) = span{Emm ⊗ |m⟩ : m = 1, . . . , N } (and eigenvalue
3
2 on ker µc ). On each fiber Ri := span{Eij ⊗ |j⟩ : j ̸= i} of R, [Ekk , Eij ] = (δki − δkj )Eij
and Ldiag (Eij ) = − N1 Eij yield

P

1
1
(IN −1 + JN −1 ),
A2 |Ri =
(3IN −1 + JN −1 ),
2N
4N 2

4N 2 
1
A2 |−1
IN −1 −
JN −1 ,
Ri =
3
N +2

Gdiag
1 |Ri =

1
while on Koff we have Gdiag
1 |Koff = A2 |Koff = 0 and A1 |Koff = N 2 IKoff > 0. Thus all eigenvalues supported on R ⊕ Koff diverge as +Θ(γ), and the γ → ∞ limit of κcb (KN (γ), h) is governed by the Schur complement Meff (h) := A0,c − h2 Sc on Vc , where Sc := C0,cR A−1
2,R C0,Rc .

18


(m) ⊗
(b) Exact operator identity and sharp Cauchy–Schwarz bound for Sc : For any w = N
m=1 D
(m)
(m)
(m)
(m)
|m⟩ ∈ Vc with D(m) = diag(d1 , . . . , dN ) traceless, set bim := dm − di (so bii = 0,
P
P
2
2
2
i,m |bim | = ∥w∥ + N ∥µc w∥ = 2N ⟨w, G1,c w⟩) and ai :=
m̸=i bim . Using (4) with

P

(m)

(m)

[Ekk , D(m) ] = 0 and [i[H, Ekk ], D(m) ] = i p̸=k (dk − dp )(Epk + Ekp ) gives ⟨w, C0 (Eij ⊗
P
i
|j⟩)⟩ = − 4N
(ai + bij ) for every i ̸= j, with fiber sum j̸=i (ai + bij ) = N ai . Evaluating

1 P P
N2
2
2 collapses exactly to
⟨w, Sc w⟩ = 12
i
j̸=i |ai + bij | − N +2 |ai |
P

⟨w, Sc w⟩ =

N
3N + 2 X
N
⟨w, G1,c w⟩ +
|ai |2 .
6
12(N + 2) i=1
2

2
By Cauchy–Schwarz, |ai |2 =
m̸=i bim ≤ (N − 1)
m̸=i |bim | , so summing over i yields
P
2
i |ai | ≤ 2N (N − 1)⟨w, G1,c w⟩ and hence (Lean thm31)

P

⟨w, Sc w⟩ ≤

N

6

+

P

N3
2N (N − 1)(3N + 2) 
⟨w, G1,c w⟩ =
⟨w, G1,c w⟩,
12(N + 2)
2(N + 2)

with equality if and only if bim is independent of m ̸= i for every i. Combining A0,c ≥
N3
( 12 + N1 )G1,c and Sc ≤ 2(N
+2) G1,c yields the exact γ → ∞ Zeno limit (39), attained on the
◦
unique ground state line Cv∗ (v∗ := N
m=1 Emm ⊗ |m⟩) for every N ≥ 3 and h ̸= 0 (since
P
◦
w = m cm Emm
̸ i for all i iff
⊗ |m⟩ ∈ im(µ∗c ) has bim = cm , which is independent of m =
c1 = · · · = cN ), and on all of Vc at N = 2.

P

(c) Exact O(γ −1 ) approach from above: At N = 2, substituting κ = 1 − h2 into (28) cancels the
γ 3 term identically and gives PK2 (γ, h; 1 − h2 ) = −8h2 (1 + h2 )γ 2 + O(γ) < 0 (Lean thm32)
2
2)
while ∂κ PK2 = 8γ 3 + O(γ 2 ) > 0, immediately yielding κcb (K2 (γ), h) = (1 − h2 ) + h (1+h
+
γ
−2
O(γ ), which matches (40) at N = 2. For every N ≥ 3 and h ̸= 0, the ground state
v∗ of Meff (h) is non-degenerate and satisfies the exact splitting µ∗ |1⟩ = v∗ + wR , where
P
wR := i̸=j Eij ⊗ |j⟩ ∈ R (∥wR ∥2 = N (N − 1), ∥v∗ ∥2 = N − 1, ⟨v∗ , G1,c v∗ ⟩ = N 2−1 ).
+2
1
w , Gdiag
Direct evaluation gives C0 v∗ = 4i wR , A2 wR = N
1 wR = 2 wR , ⟨wR , A1 wR ⟩ =
4N 2 R
(0)

N −1
2
2N ∥wR ∥ ,

−1
−1
and real projections PR G1 v∗ = N2N
wR and PR A0 v∗ = N4N
wR (whose
∗
∗
real inner products with iwR vanish identically). Moreover, ⟨µ 1, C0 µ 1⟩ = 0 forces
2
−1)
−1)
⟨wR , C0 wR ⟩ = 0, and subtracting ∥PVc C0 µ∗ 1∥2 = N (N
and ∥PR C0 µ∗ 1∥2 = N (N
16
16
+2)
from ∥C0 µ∗ 1∥2 = N (N −1)(N
(proved in Step 3) gives by Pythagoras ∥PKoff C0 wR ∥2 =
16
N (N −1)
1
∥wR ∥2 . Expanding the 3-block Schur complement (Vc , R, Koff ) through O(γ −1 )
= 16
16
on v∗ therefore yields


N3 2
2N 5
1
N 2 2
2 N −1
h +
h
−
κ
(N,
h)
−
h
∞
N +2
(N + 2)2
2N
2
16
N 3 (N 2 − 2N + 4) 2 N 7 (3N − 2) 4
=
h +
h >0
2(N + 2)2
8(N + 2)3

c+ (N, h) =

(Lean thm31), proving (40) for every N ≥ 2 and every h ̸= 0.
Because c1 (N ) > 0 gives supγ>1 κcb (KN (γ), h) > 12 + N12 ≥ supγ∈[0,1] κcb (KN (γ), h) and
c+ (N, h) > 0 gives supγ>1 κcb (KN (γ), h) > κ∞ (N, h), the continuous function γ 7→ κcb (KN (γ), h)
on [0, ∞) unconditionally attains its global maximum at a finite strictly over-dephased point
2
γ∗ (N, h) ∈ (1, ∞) for every N ≥ 2 and every h ̸= 0. Maximizing e0 + c1 (N )δ − (ccoh
2 (N )h +
2
3
cdiss
2 (N ))δ + O(δ ) over δ > 0 yields (41)–(42) (Lean thm29–thm30).

19


Table 2: Exact universal Goldilocks over-dephasing parameters for KN (γ) + i[h(JN − IN ), ·]
(proved analytically for all N ≥ 2 in Theorem 5.1; N = 2, 3 additionally certified in exact Q(i)
via Suite 4; golden-section peaks at h = 1/2 reproduced by scripts/reproduce_numerics.py).
2

2

3

N

Plateau 12 + N12

Gap NN−1
2

Slope c1 (N ) = 2NN2 (N+2+1)

N (N +2)
Penalty ccoh
2 (N ) = 4(N −1)(N +1)2

Peak γ∗ (N, h = 12 )

2
3
4
5

3/4 = 0.75000
11/18 = 0.61111
9/16 = 0.56250
27/50 = 0.54000

3/4
8/9
15/16
24/25

1/4 = 0.25000
11/72 = 0.15278
9/80 = 0.11250
9/100 = 0.09000

8/9 = 0.88889
135/128 = 1.05469
32/25 = 1.28000
875/576 = 1.51910

2.098 (κcb = 0.8343 > 0.7500)
1.359 (κcb = 0.6348 > 0.6111)
1.190 (κcb = 0.5725 > 0.5625)
1.122 (κcb = 0.5453 > 0.5400)

6

Verification Architecture and Open Frontiers

All computational and formal artifacts are archived in our public MIT repository (https://
github.com/lluiseriksson/bohr-bochner-chiral-optical-bloch-curvature) with a clean
three-layer separation of scope:
Layer 1: Standalone Zero-Mathlib Lean 4.36.0 (lean/BohrBochnerOpticalBlochCurvature.
lean): 32 theorems (thm01–thm32) importing only Init, compiled with -DwarningAsError=
true (0 sorry, 0 warnings, 0 custom axioms). This layer formally certifies the cleareddenominator integer, polynomial, and inequality identities underlying Theorems 2.2–
5.1: singular-value accounting (thm01–thm02), the KN (1) ground eigenvalue ratio
(thm03), the trace-zero pigeonhole bound and strict gap N (N − 1) < N 2 − 2 (thm04–
thm05, thm12), the exact general-N Rayleigh negativity on [0, 1), slope/penalty
derivations, and Zeno Cauchy–Schwarz/tail positivity identities (thm06–thm07, thm09,
thm26–thm32), Cauchy–Bochner positivity and spectrum (thm08, thm10–thm11), Optical Bloch determinants, γϕ = 0 discriminant sum of squares, T = 0 undriven discontinuity and Rabi catastrophe, and AM–GM optimal dephasing (thm13–thm21), and
the genuine degree-7 polynomial Taylor factorization 363 PK2 (1 + d, h; k) = d3 Q(d, h)
plus quadratic square-completion optimality and N = 2 Zeno approach-from-above
(thm22–thm25, thm32).
Layer 2: AST-Audited Zero-Float Exact Q(i) Matrix Suite (verify/verify_zero_
float.py): 6 self-contained suites operating over exact Gaussian rationals Q(i) with
exact Hermitian Bunch–Kaufman LDL∗ inertia pivoting and 0 floating-point literals,
calls, or numeric library imports (ZERO_FLOAT_AST_CLEAN). This layer certifies the
e 1 ⊗ IN )Φ, Gcoh = Φ∗ (G
e coh ⊗ IN )Φ,
full-matrix operator factorizations G1 = Φ∗ (G
2
2
1
coh
∗
∗
∗
b
b
b
G2 = 2 (DH G1 + G1 DH ), and Φ Φ = I + N µ µ (N = 2, 3, Suite 1); all Cauchy–
Bochner realizations R = 2, 3, 4, 6, 12 (Suite 2); Optical Bloch detuning invariance,
T = 0 discontinuity (κcb = 1/5 at γϕ = 1/10), T = 0 catastrophe, γϕ = 0 threshold
9/68, Goldilocks rescue, and tilted-dephasing chirality (Suite 3); K2 , K3 exact µcontractions (32)–(35), two-point spectrum, c1 (N ), ccoh
2 (N ), and Goldilocks beats
(Suite 4); and the direct 24 × 24 Hermitian-jump anharmonic qutrit (R = 6 exact)
and boosted positive-curvature diode (R > 5/2, κcb (+5H) > +2, κcb (−5H) <
−1, Suite 5), generating the deterministic SHA-256 certificate verify/c27_exact_
certificate.json:
1aea21c7f9f1d34c1bbe6b4862c499a5dcd25330147a8e708d9ca33d5b54c046.

Layer 3: Reproducible Floating-Point Benchmarks (scripts/reproduce_numerics.py
and scripts/generate_figures.py): reproduces every decimal estimate in Tables 1–
2, Remarks 3.2 and 4.2 (including Weyl–Heisenberg N = 3 numerical optimization
and K2 –K5 golden-section peaks), and Figures 1–2.

20


Open Frontiers. Three compelling directions emerge directly from our results:
(1) Non-Tracial KMS/GNS Driven Entropic Curvature: Extend the exact T → 0+ three-tier
critical-exponent hierarchy of Theorem 4.1 from operator-valued Bakry–Émery curvature
CDcb (κ, ∞) to the non-tracial Carlen–Maas Wasserstein–2 / KMS gradient-flow curvature
of driven Optical Bloch semigroups.
(2) Full-Dissipator Chiral Curvature Diode Ceiling: While Theorem 3.1 proves the sharp coherent
ceiling Rchiral (L0 , H) = N (N − 1), determining the maximum chiral ratio achievable under
the simultaneous constraint of strictly positive undriven curvature κcb (L0 ) > 0 (where our
depolarizing-boosted qutrit already certifies R > 5/2 > 2, numerically 2.674) remains an
intriguing convex-geometry problem.
(3) General Symmetric Graphs G(γ): Extend Theorem 5.1’s closed-form Goldilocks law c1 (N ),
ccoh
2 (N ) to general Cayley and distance-regular graphs (e.g. hypercubes Qn (γ) and Weyl–
Heisenberg tori Z2N ), where the SU (N ) immunity point splits into multi-scale dephasing
manifolds.

References
[1] D. Bakry and M. Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture
Notes in Math. 1123 (1985), 177–206.
[2] E. A. Carlen and J. Maas, Gradient flow and entropy inequalities for quantum Markov
semigroups with detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[3] C. Rouzé and N. Datta, Concentration of quantum states from quantum functional and
transportation cost inequalities, J. Math. Phys. 60 (2019), 012202.
[4] M. Junge and Q. Zeng, Noncommutative martingale deviation and Poincaré type inequalities
with applications, Probab. Theory Relat. Fields 161 (2015), 449–507.
[5] M. Brannan, L. Gao, and M. Junge, Complete logarithmic Sobolev inequalities via Ricci
curvature bounded below, Adv. Math. 394 (2022), 108129.
[6] H. Li, Complete Bakry–Émery Ricci curvature bounds for finite-dimensional quantum Markov
semigroups, Commun. Math. Phys. (2024).
[7] L. Eriksson, Quaternionic Reduction, Chiral Curvature Rectification, the Hörmander Escape Trichotomy, and the Coherent Quantum Zeno Curvature Deficit for Driven Lindblad
Semigroups, AIRR ARR-2026-6CP940BKE88ET8R2 (2026), https://airr.science/
papers/ARR-2026-6CP940BKE88ET8R2/.

21
