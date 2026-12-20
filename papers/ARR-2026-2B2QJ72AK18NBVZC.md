# Exact Wigner-Weyl L4-Duality, Universal Hermite-Zauner Mana Ceilings, Prime Uniqueness of Qutrit Saturation, and Rank-1 Householder Magic Collapse

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2B2QJ72AK18NBVZC/](https://airr.science/papers/ARR-2026-2B2QJ72AK18NBVZC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2B2QJ72AK18NBVZC/ARR-2026-2B2QJ72AK18NBVZC-v1.pdf](https://airr.science/papers/ARR-2026-2B2QJ72AK18NBVZC/ARR-2026-2B2QJ72AK18NBVZC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2B2QJ72AK18NBVZC` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Mathematics, Mathematical Physics
- **Keywords:** discrete Wigner function, mana, stabilizer Renyi entropy, Grover reflection, Hermite polynomial certificate, SIC-POVM, Strange and Norrell states, Householder reflections, Clifford fidelity, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.35/10 (6★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.25001284](https://doi.org/10.5281/zenodo.25001284) · **ARK:** [ark:/77985/a1arr20262b2qj72ak18nbvzc.v1](https://n2t.net/ark:/77985/a1arr20262b2qj72ak18nbvzc.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Wigner-Weyl L4-Duality, Universal Hermite-Zauner Mana Ceilings, Prime Uniqueness of Qutrit Saturation, and Rank-1 Householder Magic Collapse. AIRR.SCIENCE, ARR-2026-2B2QJ72AK18NBVZC (v1). https://airr.science/papers/ARR-2026-2B2QJ72AK18NBVZC/ https://doi.org/10.5281/zenodo.25001284

```bibtex
@article{arr_2026_2b2qj72ak18nbvzc,
  author  = {Lluis Eriksson},
  title   = {{Exact Wigner-Weyl L4-Duality, Universal Hermite-Zauner Mana Ceilings, Prime Uniqueness of Qutrit Saturation, and Rank-1 Householder Magic Collapse}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2B2QJ72AK18NBVZC (v1)},
  url     = {https://airr.science/papers/ARR-2026-2B2QJ72AK18NBVZC/},
  doi     = {10.5281/zenodo.25001284},
}
```

## Abstract

We establish an exact fourth-moment duality uniting Gross-Veitch discrete Wigner mana and 2-stabilizer Renyi entropy M_2 across all odd dimensions d >= 3 (prime or composite) and derive four structural consequences. First, symplectic Parseval duality on the parity-reflection cross-correlation proves d^4 sum_u W_{|psi>}(u)^4 = sum_beta |<psi|T_beta|psi>|^4 = d Xi_d(|psi>) for all pure states and ||W_U||_4^4 = 1 + ||R_U||_4^4 = d^2 Xi_{d^2}(U) for all unitaries U in U(d), independently proved via the exact 4-copy Grover reflection identity Q_4 = d^{-2} sum_u A_u^{otimes 4} = d^{-1} V_{O_4} (O_4 = J_4/2 - I_4). On mixed states, l4-duality fails generically (e.g. d^{-2} < 1 for I_d/d and 17/27 < 11/9 for diag(2/3,1/3,0)) yet admits exact SIC-symmetric mixed solutions such as the rank-2 Strange complement rho_S^perp = (I_3 - |S><S|)/2 (33/32 = 33/32). Second, combining l4-duality with an explicit Hermite quartic polynomial certificate P(x) - x = (x-a)^2(M-x)(x+2a+M)/(2a(a+M)^2) >= 0 on [0, M] yields bilateral Mana-Renyi sandwiches strictly improving Cauchy-Schwarz sqrt(d) for all odd d >= 3: Xi_d^{-1/2} <= sum_u |W_u| <= (1 + (d-1)sqrt(d+1))/d < sqrt(d). Diophantine sign-sum analysis proves saturation requires d+1 = k^2, establishing that p = 3 is the unique odd prime saturator (recovering Veitch et al.'s 5/3 ceiling with exclusive Strange (-1;8,0) and Norrell (+1;6,2) signatures) and forcing strict inequality for all primes p >= 5; the same certificate bounds average unitary gate mana strictly below log_2 d by Theta(1/d). Third, we prove the exact rank-1 phase-gate diagonal law R_{U_psi(theta)}(alpha,alpha) = 1 - (4 sin^2(theta/2)/d)(1 - |<psi|W_alpha|psi>|^2), yielding O(r/d) exponential collapse for rank-r identity perturbations (r=1 for Grover/controlled-phase, r<=2 for general C^{n-1}V), an unconditional d >= 7 Householder Haar no-go barrier, an explicit finite Haar-beating window d in {2,3,4,5} (11/9, 104/81, 151/81 on the unentangled product state |M_* M_*> with +log_2(50/29)-bit superadditive surplus, and 27032/15625), and the d=3 Hesse SIC paradox where I_3 - 2|S><S| = Pi is pure Clifford. Fourth, we prove the Universal Clifford-Fidelity Quartic Parabola ||R_U||_4^4 >= Phi_Cl(d, F) for all d >= 2. Backed by 32 standalone zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure zero-float exact-Q/cyclotomic checks, and 37 adversarial pytest tests.

## Full Text

AIRR.SCIENCE · ARR-2026-2B2QJ72AK18NBVZC v1 [Quantum Information] 8 Dec 2026

Exact Wigner–Weyl ℓ4-Duality, Universal
Hermite–Zauner
Mana Ceilings, Prime Uniqueness of Qutrit Saturation,
and Rank-1 Householder Magic Collapse
Lluis Eriksson
Independent Researcher, Eriksson Lab
https://airr.science

December 8, 2026

Abstract
Two principal operational monotones govern non-stabilizerness (quantum “magic”)
in odd-dimensional
quantum systems: Gross–Veitch discrete Wigner mana M(|ψ⟩) =
P
log2 u∈Z2 |W|ψ⟩ (u)| (an ℓ1 phase-space negativity) and the 2-stabilizer Rényi entropy
d
M2 (|ψ⟩) = − log2 Ξd (|ψ⟩) (an ℓ4 Weyl–Heisenberg characteristic norm), together with their

unitary gate counterparts Mavg (U ) = log2 (d−2 ∥WU ∥1 ) and M2 (U ) = − log2 d−2 (1 + ∥RU ∥44 ) .
Although W|ψ⟩ and ⟨ψ|Tβ |ψ⟩ (and likewise WU and RU ) have completely different entry
multisets, we establish an exact fourth-moment duality uniting them and derive four structural
consequences.
First, for every odd dimension d ≥ 3 (prime or composite) and every pure state |ψ⟩ ∈ Cd ,
symplectic
Parseval duality
on the parity-reflection cross-correlation yields the exact identity
P
P
d4 u∈Z2 W|ψ⟩ (u)4 = β∈Z2 |⟨ψ|Tβ |ψ⟩|4 = d Ξd (|ψ⟩), and for every unitary U ∈ U(d) yields
d
d
2 (U ), proved both via Choi states and via the exact 4-copy Grover
∥WU ∥44 = 1 + ∥RU ∥44 = d2 ΞdP
−1
reflection identity Q4 = d−2 u A⊗4
VO4 (O4 = 12 J4 − I4 ). For mixed states, however, the
u =d
identity does not hold universally—failing strictly on the maximally mixed state Id /d (d−2 < 1)
11
and on diag( 23 , 13 , 0) ( 17
27 < 9 )—yet surprisingly admits exact mixed-state solutions such as the
1
33
33
4
rank-2 Strange complement ρ⊥
S = 2 (I3 − |S⟩⟨S|) ( 32 = 32 ). Second, combining this ℓ -duality
2

−x)(x+2a+M )
with an explicit Hermite quartic polynomial certificate P (x) − x = (x−a) (M
≥0
2a(a+M )2
2
on [0, M ] and the Zauner–Welch bound Ξd ≥ d+1 , we prove a bilateral Mana–Rényi sandwich
p
for every odd d ≥ 3 and every pure state |ψ⟩ ∈ Cd (with ast = d(1 − Ξd )/(d − 1)):
√
√
X
√
√
d ast + 1
1 + (d − 1) d + 1
−1/2
√
Ξd (|ψ⟩)
≤
|W|ψ⟩ (u)| ≤ d
≤
< d,
d
ast + d
2
u∈Zd

√
strictly improving the universal Cauchy–Schwarz ceiling d in every odd dimension d ≥ 3.
Diophantine sign-sum analysis of equality proves that saturation requires d + 1 = k 2 to be a
perfect square, establishing that the qutrit prime p = 3 is the unique odd prime where saturation
can occur, immediately recovering Veitch et al.’s 53 ceiling in six lines with exactly two possible
sign signatures—Strange (−1; 8, 0) and Norrell (+1; 6, 2)—while
forcing strict inequality for every
p
prime p ≥ 5. The same Hermite certificate (with ag = 1 − ∥RU ∥44 /(d2 − 1)) yields the unitary
a d+1
gate-mana sandwich d(1 + ∥RU ∥44 )−1/2 ≤ d−2 ∥WU ∥1 ≤ d agg +d < d (e.g. ≤ 2.901532 < 3 at
d = 3), both sides doubly saturated by all Cliffords, alongside numerical evidence of strict global
separation between Mana-maximizing and M2 -maximizing gates in SU(3) and SU(5). Third, for
all rank-1 phase gates Uψ (θ) = I + (eiθ − 1)|ψ⟩⟨ψ| in any dimension d ≥ 2, we prove the exact
2
diagonal law RUψ (θ) (α, α) = 1 − 4 sin d(θ/2) (1 − |⟨ψ|Wα |ψ⟩|2 ), implying exponential gate-magic
16r −1
collapse M2 (U ) ≤ ln
+ O(r2 d−2 ) → 0 (for fixed r or r = o(d)) for all rank-r perturbations
2d

1


of the identity (including Grover oracles and controlled-phase gates at r = 1, and general multicontrolled Cn−1 V gates at r ≤ 2), an unconditional no-go barrier forbidding any Householder
reflection from beating the Weingarten Haar average for every odd d ≥ 7 and every n ≥ 3 qubit
system (d = 2n ≥ 8), an explicit finite Haar-beating window d ∈ {2, 3, 4, 5} exhibited by exact
104 151
reflections ( 11
9 , 81 , 81 on the unentangled product state |M⋆ ⟩ ⊗ |M⋆ ⟩ with + log2 (50/29)-bit
superadditivity, and 27032
15625 ), and the Hesse SIC paradox where maximally magical qutrit fiducials
1 2
yield Householder norms 16
9 (cos 3ϕ + 2 ) + 4 ∈ [4, 8] (pure Clifford at the Strange state!). Fourth,
we prove the universal Clifford-Fidelity Quartic Parabola ∥RU ∥44 ≥ ΦCl (d, FCl (U )) valid across
all dimensions d ≥ 2. All algebraic identities are verified in standalone zero-import Lean 4.36.0
(32 theorems, zero sorry, zero Classical.choice) and an AST-audited zero-float exact-Q and
cyclotomic suite.

1

Introduction

Two structurally distinct quantifiers sit at the center of the resource theory of non-stabilizerness
(quantum “magic”) [1, 12, 8]:
1. Discrete Wigner mana (phase-space ℓ1 -negativity): In odd Hilbert-space dimension
d ≥ 3, Gross’s discrete Wigner function Wρ (u) = d−1 Tr(ρAu ) (u ∈ Z2d ) is nonnegative on
P
all stabilizer states [5], and the mana M(ρ) := log2 u∈Z2 |Wρ (u)| is an additive, efficiently
d
computable magic monotone [12, 13, 14]. For a unitary gate U ∈ U(d), its discrete Wigner
transfer matrix WU (u, v) := d−1 Tr(Av U Au U † ) lies in the real special orthogonal group
SO(d2 ) with all row and column sums equal to +1, motivating the average gate mana
P
Mavg (U ) := log2 (d−2 ∥WU ∥1 ) (and channel mana Mmax (U ) := log2 maxu v |WU (u, v)| [13]).
2. 2-Stabilizer Rényi entropy (characteristic ℓ4 -norm): Defined across all dimensions
d ≥ 2 (both n-qubit Pauli and d-level Weyl–Heisenberg bases) by Leone, Oliviero, and
P
Hamma [10, 9], the pure-state purity and 2-SRE are Ξd (|ψ⟩) := d−1 β∈V |⟨ψ|Wβ |ψ⟩|4 and
M2 (|ψ⟩) := − log2 Ξd (|ψ⟩), while the unitary gate magic is measured via the normalized Choi
state |ΦU ⟩ = (U ⊗ I)|Φ+
d ⟩ as
Ξd2 (U ) =

1 + ∥RU ∥44
,
d2

M2 (U ) = − log2 Ξd2 (U ),

(1)

where RU (α, β) = d−1 Tr(U Wα U † Wβ† ) (α, β ̸= 0) is the (d2 −1)×(d2 −1) non-identity transfer
matrix [4].
A priori, M and M2 live in dual bases and different Lp geometries: M is an ℓ1 -norm of
the real phase-space distribution W , whereas M2 is an ℓ4 -norm of the complex characteristic
function χ(β) = Tr(ρWβ ) (or transfer matrix RU ). Moreover, for odd d ≥ 3, the entry multisets
{|WU (u, v)|} and {|RU (α, β)|} are generically completely different—for instance, at the numerical
SU(3) minimizer of ∥RU ∥44 , |RU | takes only 6 distinct moduli whereas WU takes 19 distinct real
values.
Summary of main results. We uncover an exact fourth-moment bridge between these two
worlds and establish four main theorems:
• Theorem 3.1 (Exact Wigner–Weyl ℓ4 -Duality & 4-Copy Grover Identity): For every
P
odd d ≥ 3 (prime or composite), every pure state |ψ⟩ ∈ Cd satisfies d4 u∈Z2 W|ψ⟩ (u)4 =
d
P
4
4
4
β∈Z2d |⟨ψ|Tβ |ψ⟩| = d Ξd (|ψ⟩), and every unitary U ∈ U(d) satisfies ∥WU ∥4 = 1 + ∥RU ∥4 =
d2 Ξd2 (U ). We give two self-contained proofs: a four-line symplectic Parseval proof on the
parity-reflection cross-correlation, and a 4-copy tensor proof identifying Gross’s phase-point
P
1
−1
average Q4 = d−2 u A⊗4
u with the exact Grover reflection operator d VO4 (O4 = 2 J4 − I4 ∈
O(4, Zd )) via a linear bijection to the Clifford commutant [6]. On mixed states, the identity
11
2 1
fails generically (e.g. d−2 < 1 at Id /d and 17
27 < 9 at diag( 3 , 3 , 0)), yet admits exact non-trivial
1
33
33
mixed-state solutions such as the rank-2 Strange complement ρ⊥
S = 2 (I3 − |S⟩⟨S|) ( 32 = 32 ).
2


• Theorems 4.2–4.4 & Corollary 4.3 (Universal Hermite–Zauner Mana Ceilings &
Prime Uniqueness of p = 3): Combining Theorem 3.1 with a four-line Hermite quartic
2
−x)(x+2a+M )
polynomial certificate P (x) − x = (x−a) (M
≥ 0 on [0, M ] yields exact bilateral
2a(a+M )2
Mana–Rényi sandwiches for both pure states and unitary gates in every odd dimension d ≥ 3:
√
X
1
1 + (d − 1) d + 1 √
p
< d,
≤
|W|ψ⟩ (u)| ≤
d
Ξd (|ψ⟩)
u
d
q

1 + ∥RU ∥44

≤

∥WU ∥1
ag d + 1
≤d
< d.
2
d
ag + d

Every stabilizer state and every Clifford gate doubly saturates both sides√at 1. For pure states,
the upper bound strictly beats the classical Cauchy–Schwarz ceiling d [14] in every odd
dimension d ≥ 3, and Diophantine sign-sum analysis proves that equality requires d + 1 = k 2
to be a perfect square. Hence p = 3 is the unique odd prime where saturation can occur,
immediately recovering Veitch et al.’s 53 qutrit ceiling [12] with exactly two admissible sign
signatures—Strange (−1; 8, 0) and Norrell (+1; 6, 2)—while forcing strict inequality for all
primes p ≥ 5. For unitaries, numerical Riemannian optimization also reveals strict global
separation between Mana-maximizing and M2 -maximizing gates in SU(3) and SU(5).
• Theorems 5.1 and 5.2 (Rank-1 Householder Diagonal Law, Exponential Collapse,
Finite Haar-Beating Window d ∈ {2, 3, 4, 5}, and Hesse SIC Paradox): For every
d ≥ 2 and every rank-1 phase gate Uψ (θ) = I + (eiθ − 1)|ψ⟩⟨ψ|, we prove the exact diagonal
2
law RUψ (θ) (α, α) = 1 − 4 sin d(θ/2) (1 − |⟨ψ|Wα |ψ⟩|2 ). Every rank-r perturbation of the identity
(including all Grover oracles [7] and controlled-phase gates Cn−1 V with 1 ∈ spec(V ) at r = 1,
and general multi-controlled Cn−1 V gates at r ≤ 2) therefore suffers exponential gate-magic
16r −1
collapse M2 (U ) ≤ ln
+ O(r2 d−2 ) → 0 (for fixed r or r = o(d)), and no Householder
2d
reflection I − 2|ψ⟩⟨ψ| can ever beat the Weingarten Haar average [2, 4] in any odd dimension
d ≥ 7 or any n ≥ 3 qubit system (d = 2n ≥ 8; composite even non-power-of-2 dimensions
such as d = 6 lie outside both regimes). Conversely, across the finite window d ∈ {2, 3, 4, 5},
we construct four exact closed-form Householder reflections that beat Haar: 11
9 (d = 2),
104
151
(d
=
3),
(d
=
4,
where
1
−
4/d
=
0
cancels
identically,
realized
by
the
unentangled
81
81
product state |M⋆ ⟩ ⊗ |M⋆ ⟩ with + log2 (50/29)-bit superadditive surplus over all product
2-qubit gates!), and 27032
15625 (d = 5). Meanwhile, along the 1-parameter Hesse SIC-POVM
fiducial family |ψϕ ⟩ = √12 (0, 1, −eiϕ ) in C3 (all of which have identical maximum state magic
1 2
M2 = 1 bit), Householder reflections obey ∥R∥44 = 16
9 (cos 3ϕ + 2 ) + 4 ∈ [4, 8]—becoming
a pure zero-magic Clifford gate at the maximally-mana Strange state ϕ = 0—while θ = 2π
3
3
11
phase gates obey 19
8 + 8 cos 6ϕ ∈ [2, 4 ].

• Theorem 6.1 (Universal Clifford-Fidelity Quartic Parabola): For every d ≥ 2 and
every U ∈ U(d) with Clifford gate fidelity F = FCl (U ) = maxC∈Cld d−2 | Tr(C † U )|2 , we
prove a closed-form quartic lower bound ∥RU√∥44 ≥ ΦCl (d, F ) that strictly sharpens the naive
Choi-fidelity bound d2 F 4 − 1 for all F ∈ ( 1+d2 N , 1) and is exact at F = 1.

2

Preliminaries: Weyl–Heisenberg, Gross Wigner, and Pauli Bases

Let H = Cd with d ≥ 2.
1. Odd-d Gross Weyl–Heisenberg basis (d ≥ 3 odd, V = Z2d ): Let ωd = e2πi/d , (Xd |x⟩) =
|x + 1 mod d⟩, (Zd |x⟩) = ωdx |x⟩, and let 2−1 = d+1
2 ∈ Zd . The Gross displacement operators [5]
are
−1
Ta,b := ωd2 ab Xda Zdb ,
(a, b) ∈ Z2d .
(2)

3


2−1 ⟨α,β⟩

Because Zd Xd = ωd Xd Zd , they satisfy Tα† = T−α , Tα Tβ = ωd
Tα+β , and Tα Tβ =
⟨α,β⟩
′
′
′
′
ωd Tβ Tα , where ⟨(a, b), (a , b )⟩ = ba − ab mod d is the canonical symplectic form on Z2d .
Moreover d1 Tr(Tα† Tβ ) = δα,β .
The parity operator Π := x∈Zd | − x⟩⟨x| is Hermitian, unitary (Π2 = I), and Clifford
(ΠTα Π = T−α ). The Gross phase-point operators are defined for u = (p, q) ∈ Z2d by
P

Au :=

X 2q(p−x)
1 X ⟨u,α⟩
ωd Tα = Tu ΠTu† = T2u Π =
ωd
|2p − x⟩⟨x|.
d
2
x∈Z
α∈Zd

(3)

d

Each Au is Hermitian and unitary (A†u = Au , A2u = I), with Tr(Au ) = 1, d1 Tr(Au Av ) = δu,v ,
P
and u∈Z2 Au = d I.
d

2. General Weyl–Heisenberg basis (any d ≥ 2, V = Z2d ): For arbitrary (including even)
d ≥ 2, the unitary operators Wa,b := Xda Zdb ((a, b) ∈ Z2d , agreeing with Ta,b up to scalar phases
P
when d is odd) satisfy W0 = Id , Wα Wα† = Id , d1 Tr(Wα† Wβ ) = δα,β , and α∈Z2 Wα ⊗ Wα† = d F,
d
where F is the swap operator on Cd ⊗ Cd .
3. n-Qubit Pauli basis (d = 2n , V = F2n
2 ): Wα = P1 ⊗ · · · ⊗ Pn (Pj ∈ {I, X, Y, Z}), Hermitian
1
and unitary with d Tr(Wα Wβ ) = δα,β .
Definition 2.1 (Wigner function, mana, and 2-stabilizer Rényi magic). For a density matrix ρ on
Cd (d ≥ 3 odd), its discrete Wigner function and mana [5, 12] are
Wρ (u) :=

1
Tr(ρAu ),
d

M(ρ) := log2

X

|Wρ (u)|,

(4)

u∈Z2d

satisfying u Wρ (u) = 1, u Wρ (u)2 = d−1 Tr(ρ2 ), and |Wρ (u)| ≤ d−1 . For a unitary U ∈ U(d),
its Wigner transfer matrix WU (d2 × d2 ) and non-identity Weyl–Heisenberg / Pauli transfer matrix
RU ((d2 − 1) × (d2 − 1)) have entries
P

WU (u, v) :=

P

1
Tr(Av U Au U † ) ∈ R,
d

RU (α, β) :=

1
Tr(U Wα U † Wβ† ) ∈ C.
d

(5)

For odd d, WU ∈ SO(d2 ) is real orthogonal with v WU (u, v) = u WU (u, v) = 1, ∥WU ∥22 = d2 ,
and |WU (u, v)| ≤ 1; we define the average gate mana Mavg (U ) := log2 (d−2 ∥WU ∥1 ). Across
P
all d ≥ 2, the pure-state and gate stabilizer purities are Ξd (|ψ⟩) = d−1 β∈V |⟨ψ|Wβ |ψ⟩|4 and
Ξd2 (U ) = d−2 (1 + ∥RU ∥44 ), with M2 = − log2 Ξ.
P

3

P

Exact Wigner–Weyl ℓ4 -Duality and the 4-Copy Grover Identity

We first prove that despite living in dual bases with distinct entry multisets, the ℓ4 -norm of the
Wigner representation coincides identically with the stabilizer purity for all pure states and all
unitary gates in every odd dimension, while failing generically on mixed states yet admitting
surprising SIC-symmetric mixed-state exceptions.
Theorem 3.1 (Universal Wigner–Weyl ℓ4 -Duality and 4-Copy Grover Identity). Let d ≥ 3 be any
odd integer (prime or composite).
(a) Pure-state ℓ4 -duality: For every pure state |ψ⟩ ∈ Cd ,
d4

X
u∈Z2d

W|ψ⟩ (u)4 =

X
β∈Z2d

4

⟨ψ|Tβ |ψ⟩

4

= d Ξd (|ψ⟩).

(6)


(b) Unitary ℓ4 -duality and 4-copy Grover identity: Define the 4-copy phase-point average
P
d ⊗4
Q4 := d−2 u∈Z2 A⊗4
u on (C ) . Then
d

Q4 =

1
VO ,
d 4

VO4 |x1 , x2 , x3 , x4 ⟩ = |(O4 x)1 , (O4 x)2 , (O4 x)3 , (O4 x)4 ⟩,

(7)

where O4 = 12 J4 − I4 ∈ O(4, Zd ) is the involutory Grover reflection matrix modulo d (O42 =
I4 mod d). Consequently, for every unitary gate U ∈ U(d),
∥WU ∥44 = 1 + ∥RU ∥44 = d2 Ξd2 (U ),

(8)

and the entrywise squared variance of WU around flatness d−2 equals ∥RU ∥44 identically:
X 

WU (u, v)2 −

u,v∈Z2d

1
d2

2

= ∥WU ∥44 − 1 = ∥RU ∥44 ≥ 1.

(9)

(c) Mixed-state dichotomy (generic failure vs. exact SIC-symmetric exceptions):
Identity (6) does not hold universally on mixed states: it fails strictly on the maximally mixed
P
P
state ρ = Id /d (d4 u WId /d (u)4 = d−2 < 1 = β | Tr( Idd Tβ )|4 for every odd d ≥ 3) and on
ρ = diag( 32 , 13 , 0) at d = 3:
34

Wρ (u)4 =

X
u∈Z23

X
17
11
4
Tr(ρTβ ) .
<
=
27
9
2
β∈Z3

1
Nevertheless, purity is not necessary: at d = 3, the rank-2 mixed state ρ⊥
S := 2 (I3 − |S⟩⟨S|)
1
2
√1
(purity Tr((ρ⊥
S ) ) = 2 < 1, where |S⟩ = 2 (|1⟩ − |2⟩) is the Strange state), together with all 9
of its Weyl–Heisenberg translates, satisfies (6) with exact equality:

34

X

X
33
4
Tr(ρ⊥
=
S Tβ ) .
32
2

Wρ⊥ (u)4 =

u∈Z23

S

β∈Z3

e := Π|ψ⟩. Because d is odd, u 7→ 2u is a bijection on Z2 , and by (3)
Proof. (a) Let |ψ⟩
d
e
e 2 =
we have d W|ψ⟩ (u) = ⟨ψ|Au |ψ⟩ = ⟨ψ|T2u Π|ψ⟩ = ⟨ψ|T2u |ψ⟩.
Define f (α) := |⟨ψ|Tα |ψ⟩|

P
†
e ψ|T
e † |ψ⟩⟨ψ| on Z2 . Expanding |ψ⟩⟨
e ψ|
e = d−1
e † e
Tr Tα |ψ⟩⟨
α
γ∈Z2 ⟨ψ|Tγ |ψ⟩ Tγ and using Tα Tγ Tα =
d
⟨α,γ⟩

ωd

d

Tγ , its symplectic Fourier transform at any β ∈ Z2d is
fb(β) :=

X

⟨β,α⟩

ωd

f (α) =

α∈Z2d

1 X ⟨α,γ−β⟩ e † e
ωd
⟨ψ|Tγ |ψ⟩⟨ψ|Tγ |ψ⟩
d
2
α,γ∈Zd

†
e † |ψ⟩⟨ψ|T
e
= d ⟨ψ|T
β |ψ⟩ = d ⟨ψ|(ΠTβ Π)|ψ⟩⟨ψ|Tβ |ψ⟩ = d
β

2

⟨ψ|Tβ |ψ⟩ ,

where the last step uses ΠTβ† Π = ΠT−β Π = Tβ . Applying Plancherel’s identity d2
2
b
β∈Z2d |f (β)| immediately gives

α∈Z2d |f (α)|

P

2 =

P

d2

X
u∈Z2d

4

d W|ψ⟩ (u)

= d2

X
α∈Z2d

f (α)2 =

X
β∈Z2d

d ⟨ψ|Tβ |ψ⟩2

2

= d2

X

4

⟨ψ|Tβ |ψ⟩ .

β∈Z2d

Dividing by d2 proves (6).
(b) We give both the Choi derivation and the 4-copy Grover proof. First, on Cd ⊗ Cd (product
phase space Z2d × Z2d = Z4d , distinct from Z2d2 ), the tensor-product Weyl–Heisenberg operators
Teα,β := Tα ⊗ TβT satisfy the exact same Weyl commutation relation with product symplectic form
⟨(α, β), (α′ , β ′ )⟩prod = ⟨α, α′ ⟩ − ⟨β, β ′ ⟩, product parity Π ⊗ Π, and product phase-point operators
5


T = T T Π, and (u, v) 7→ (2u, −2v) is a
Aeu,v = Au ⊗ ATv = Te2u,−2v (Π ⊗ Π) (since (T2v Π)T = ΠT2v
−2v
2
2
bijection on Zd × Zd ). Repeating the four-line Plancherel proof of part (a) verbatim on Z2d × Z2d
P
P
yields d8 u,v W|Ψ⟩ (u, v)4 = α,β |⟨Ψ|Teα,β |Ψ⟩|4 for every pure state |Ψ⟩ ∈ Cd ⊗ Cd . Applying this
to the normalized Choi state |ΦU ⟩ = (U ⊗ I)|Φ+
d ⟩, where

W|ΦU ⟩ (v, u) =

1
1
1
⟨ΦU |(Av ⊗ ATu )|ΦU ⟩ = 3 Tr(Av U Au U † ) = 2 WU (u, v)
d2
d
d

and |⟨ΦU |(Tα ⊗ TβT )|ΦU ⟩| = |RU † (α, −β)| = |RU (−β, α)| (with (α, β) = (0, 0) contributing 1 and
(α, 0), (0, β) vanishing), immediately yields
∥WU ∥44 = d8

X

W|ΦU ⟩ (v, u)4 =

u,v

X

⟨ΦU |(Tα ⊗ TβT )|ΦU ⟩

4

= 1 + ∥RU ∥44 = d2 Ξd2 (U ).

α,β∈Z2d

Independently, using (3) directly in (Cd )⊗4 ,
Q4 |x1 , x2 , x3 , x4 ⟩ =

1 X 2q(4p−(x1 +x2 +x3 +x4 ))
ω
|2p − x1 , 2p − x2 , 2p − x3 , 2p − x4 ⟩.
d2 p,q∈Z d
d

Summing over q ∈ Zd enforces 4p ≡ x1 + x2 + x3 + x4 (mod d) (with factor d), which uniquely
sets 2p ≡ 2−1 (x1 + x2 + x3 + x4 ) (mod d) since gcd(2, d) = 1, hence 2p − xi ≡ (O4 x)i (mod d) and
P
Q4 = d−1 VO4 . Writing sx := 2−1 4i=1 xi , zi := (O4 x)i = sx − xi (and similarly sy , wi = (O4 y)i ),
the linear bijection (x1 , x2 , x3 , x4 ) 7→ (u1 , u2 , u3 , u4 ; a′ ) := (z2 , x4 , z1 , x3 ; x1 + x2 − sx ) satisfies
P
u1 − u2 + u3 − u4 = 2sx − i xi ≡ 0 (mod d) and (x1 , z3 , x2 , z4 ) = (u1 + a′ , u2 + a′ , u3 + a′ , u4 + a′ ),


transforming ∥WU ∥44 = Tr U ⊗4 Q4 (U † )⊗4 Q4 term-by-term into Tr (U ⊗ Ū )⊗2 P4 (U † ⊗ U T )⊗2 P4† =
P
1 + ∥RU ∥44 , where P4 = d−2 α (Tα ⊗ T̄α )⊗2 is the 4-copy Clifford commutant projector [6]. Finally,
P
since u,v WU (u, v)2 = d2 , expanding (9) gives ∥WU ∥44 − 2 · 1 + 1 = ∥RU ∥44 ≥ 1 (where ∥RU ∥44 ≥ 1
holds by Cauchy–Schwarz on each unit-ℓ2 row of RU ).
P
(c) For ρ = Id /d, Wρ (u) = d−2 for all d2 points, giving d4 u Wρ (u)4 = d−2 , whereas Tr(ρTβ ) =
P
δβ,0 gives β | Tr(ρTβ )|4 = 1 > d−2 . For ρ = diag( 23 , 13 , 0) at d = 3: the diagonal entries of Ap,q are
(Ap,q )x,x = δx,p , so Wρ (p, q) = 13 ρp,p equals 29 for p = 0 (3 times), 19 for p = 1 (3 times), and 0 for
P
16
1
17
p = 2, giving 34 u Wρ (u)4 = 81 · 3 · ( 6561
+ 6561
) = 51
. Meanwhile Tr(ρTa,b ) = 0 for a ̸= 0,
81 = 27
P
2
17
1
1
2
2
Tr(ρT0,0 ) = 1, and | Tr(ρT0,±1 )| = | 3 + 3 ω3 | = 3 , giving β | Tr(ρTβ )|4 = 1 + 2( 13 )2 = 11
9 > 27 .
1
1
Conversely, for ρ⊥
̸ 0,
S = 2 (I3 − |S⟩⟨S|): since ⟨S|A0,0 |S⟩ = −1, ⟨S|Au |S⟩ = 2 for all 8 points u =
⊥ A ) = 1 (u =
and |⟨S|Tβ |S⟩| = 12 for all 8 nonzero β ∈ Z23 , we have Tr(ρ⊥
A
)
=
1,
Tr(ρ
̸
0),
0,0
u
S
S
4
⊥ T )| = 1 (β ̸= 0), so both sides evaluate identically to 1 + 8 · ( 1 )4 = 33 .
Tr(ρ⊥
T
)
=
1,
and
|
Tr(ρ
S 0,0
S β
4
4
32
†
By Weyl–Heisenberg covariance of Au and Tβ , all 9 translates Tγ ρ⊥
S Tγ satisfy the same exact
equality.

4

Universal Hermite–Zauner Mana Ceilings and Prime Uniqueness
of p = 3

The exact ℓ4 -duality of Theorem 3.1 connects the ℓ1 Wigner mana directly to the ℓ4 stabilizer
purity via a single elementary quartic polynomial.
Lemma 4.1 (Hermite Quartic Moment Certificate). Let M > 1 and a ∈ (0, 1). For any probability
measure µ supported on [0, M ] with Eµ [X 2 ] = 1 and Eµ [(X 2 − 1)2 ] ≥ α := (1 − a2 )(M 2 − 1), we
have
aM + 1
Eµ [X] ≤
,
(10)
a+M
with equality if and only if µ is the unique two-point measure supported on {a, M } with weights
M 2 −1
1−a2
µ({a}) = M
2 −a2 and µ({M }) = M 2 −a2 .

6


Proof. Define the even quartic polynomial P (x) := c0 + c2 x2 − c4 (x2 − 1)2 with
c0 =

2a3 M + a2 M 2 + 1
,
2a(a + M )2

c2 =

3a2 + 2aM + M 2 − 2
,
2a(a + M )2

c4 =

1
> 0.
2a(a + M )2

Direct polynomial expansion gives the exact four-factor identity
(x − a)2 (M − x) (x + 2a + M )
≥ 0
2a(a + M )2

P (x) − x =

∀x ∈ [0, M ],

(11)

with P (x) = x on [0, M ] if and only if x ∈ {a, M }. Taking expectations under µ, using Eµ [X 2 ] = 1,
c4 > 0, and Eµ [(X 2 − 1)2 ] ≥ (1 − a2 )(M 2 − 1), yields
Eµ [X] ≤ Eµ [P (X)] ≤ c0 + c2 − c4 (1 − a2 )(M 2 − 1)
2a(a + M )(aM + 1)
aM + 1
=
=
.
2a(a + M )2
a+M
Equality requires both X ∈ {a, M } µ-almost surely and Eµ [X 2 ] = 1, which uniquely determines
the two-point weights.
Applying Lemma 4.1 together with Hölder’s inequality and Theorem 3.1 immediately yields our
bilateral Mana–Rényi sandwich for pure states.
Theorem 4.2 (Universal Hermite–Zauner Pure-State Mana Sandwich). Let d ≥ 3 be any odd
2
integer and |ψ⟩ ∈ Cd any pure state with stabilizer purity Ξd = Ξd (|ψ⟩) ∈ [ d+1
, 1]. Set ast :=
q

d(1−Ξd )
∈ [0,
d−1

q

d
d+1 ]. Then:

√
√
√
√
X
d ast + 1
1 + (d − 1) d + 1
1
p
√
< d.
W|ψ⟩ (u) ≤ d
≤
≤
d
Ξd (|ψ⟩)
ast + d
u∈Z2

(12)

d

√

d+1
< 21 log2 d. Both sides of the
In logarithmic form, 12 M2 (|ψ⟩) ≤ M(|ψ⟩) ≤ log2 1+(d−1)
d
Ξd -dependent sandwich are saturated at 1 if and only if |ψ⟩ is a stabilizer state (Ξd = 1, ast = 0).


2/3 |W |4/3 ≤
Proof. For the lower bound, apply Hölder’s inequality to ∥W ∥22 =
u
u |Wu |
2/3
4/3
2
−1
4
−3
∥W ∥1 ∥W ∥4 . Since ∥W ∥2 = d
and ∥W ∥4 = d Ξd by Theorem 3.1(a), we obtain
−1/2
−3
2
−3
d ≤ ∥W ∥1 · d Ξd , i.e. ∥W ∥1 ≥ Ξd .
√
For the upper bound, define the d2 rescaled values yu := d3/2 |W|ψ⟩ (u)| ∈ [0, d] and let
√
√
P
µ be their uniform empirical measure on [0, d] (M = d). Then Eµ [Y ] = d−1/2 u |Wu |,
P
Eµ [Y 2 ] = d u Wu2 = 1, and by Theorem 3.1(a),

P

Eµ [(Y 2 − 1)2 ] = Eµ [Y 4 ] − 1 = d4

X

Wu4 − 1 = d Ξd − 1 = (1 − a2st )(d − 1).

u

√
If Ξd = 1 (ast = 0), |ψ⟩ is a stabilizer state by Gross’s Hudson theorem [5] (directly: Y ∈ {0, d}
P
P
with Wu2 = d−1 forces exactly d nonzero entries of modulus d−1 , and Wu = 1 forces all of them
P
to be +d−1 > 0, giving √|Wu | = 1 and matching both bounds). For Ξd < 1, we have ast ∈ (0, 1),
so Lemma 4.1 with M = d gives
√
√
√
X
d ast + 1
√ .
|W|ψ⟩ (u)| = d Eµ [Y ] ≤ d
a
+
d
st
2
u∈Z
d

√

d a+1
d−1
√ is strictly increasing on [0, ∞) (derivative
√
Because a 7→ a+
> 0) and Welch’s / Zauner’s
d
(a+ d)2

bound [15, 11, 3] gives Ξd (|ψ⟩) = d−1 (1 +

(d−1)2
2
4
−1
β̸=0 |⟨ψ|Tβ |ψ⟩| ) ≥ d (1 + d2 −1 ) = d+1 , we have ast ≤

P

7


q

d
d+1 . Substituting ast =

q

gives

√

q

dq

d
d+1 and rationalizing the denominator via (

√

√
d + 1+1)( d + 1−1) = d

√
√
√
√
d+ d+1
1 + (d − 1) d + 1
(d + d + 1)( d + 1 − 1)
=
.
=
√ =√
d
d
d+1+1
+ d

d2
d+1 + 1

d
d+1

√
√
√
Finally, strict sharpening over d is equivalent to (1 + (d − 1) d + 1)2 < d3 , i.e. 2(d − 1) d + 1 <
(d − 1)(d + 2); squaring both positive sides leaves (d − 1)2 (d + 2)2 − 4(d − 1)2 (d + 1) = d2 (d − 1)2 > 0
for all d ≥ 2.
The equality condition of Lemma 4.1 combined with the normalization constraint
produces an unexpected Diophantine obstruction.

u Wu = 1

P

Corollary 4.3 (Diophantine Saturation Criterion and Prime Uniqueness of Qutrits). For an odd
P
integer d ≥ 3, a pure state |ψ⟩ ∈ Cd attains the universal Hermite–Zauner ceiling u∈Z2 |W|ψ⟩ (u)| =
√
1+(d−1) d+1
if and only if:
d

d

2
(i) |ψ⟩ is a Weyl–Heisenberg SIC-POVM fiducial (Ξd (|ψ⟩) = d+1
);

(ii) its Wigner function has exactly one entry of modulus d1 (with sign s0 ∈ {±1}) and d2 − 1
entries of modulus d√1d+1 (with m+ positive and m− negative signs, m+ + m− = d2 − 1); and
(iii) d + 1 = k 2 is an even perfect square (k ≥ 2 even) with m+ − m− = (d − s0 )k.
In particular:
• Unique odd prime saturator: p = 3 is the only odd prime for which saturation can
occur. At p = 3 (k = 2), the bound evaluates to 1+2·2
= 53 (max|ψ⟩ M(|ψ⟩) = log2 (5/3)), and
3
condition (iii) admits exclusively two sign signatures: (s0 ; m+ , m− ) = (−1; 8, 0) (the Strange
state |S⟩ = √12 (|1⟩ − |2⟩)) and (+1; 6, 2) (the Norrell state |N ⟩ = √16 (−|0⟩ + 2|1⟩ − |2⟩)).
• Strict inequality for all √primes p ≥ 5: Every pure state in prime dimension p ≥ 5 satisfies
P
√
1+(p−1) p+1
< p.
u∈Z2p |W|ψ⟩ (u)| <
p
2
Proof. By Theorem 4.2 and Lemma 4.1, equality holds iff Ξd (|ψ⟩) = d+1
(condition (i)) and
q
√
√
2
1−ast
1/(d+1)
d
3/2
yu = d |Wu | ∈ {ast , d} with ast = d+1 and weight µ({ d}) = d−a2 = d2 /(d+1) = d12 . Since µ
st
√
is uniform over d2 points, exactly 1 point has |Wu | = d−1 and d2 −1 points have |Wu | = (d d + 1)−1
P
(condition (ii)). Imposing u Wu = 1 gives

s0 m+ − m−
+ √
=1
d
d d+1

√
m+ − m− = (d − s0 ) d + 1.

⇐⇒

√
Because m+ − m− ∈ Z and d − s0 ∈ {d − 1, d + 1} is a positive integer, d + 1 must be rational,
hence an integer k ≥ 2 with d + 1 = k 2 (so k is even since d is odd), proving (iii). If d = p is
an odd prime, then p = k 2 − 1 = (k − 1)(k + 1) forces k − 1 = 1, i.e. k = 2 and p = 3. At
d = 3, k = 2: s0 = −1 gives m+ − m− = 8 and m+ + m− = 8, forcing (m+ , m− ) = (8, 0); s0 = +1
gives m+ − m− = 4 and m+ + m− = 8, forcing (m+ , m− ) = (6, 2). Both signatures are realized
explicitly by |S⟩ and |N ⟩.
Applying the exact same Hermite certificate to the unitary Wigner transfer matrix WU ∈ SO(d2 )
yields a universal unitary gate-mana sandwich that breaks the trivial log2 d ceiling by a Θ(1/d)
defect in d−2 ∥WU ∥1 across every odd dimension.

8


Table 1: Odd-d
Wigner ℓ1 -norm ceilings: Hermite–Zauner pure-state
√ pure-state and unitary gate
√
1+(d−1) d+1
ceiling
vs. Cauchy–Schwarz d and numerical maxima (40 BFGS restarts), alongside
d
q

the unitary gate-mana ceiling d aa00d+1
+d (a0 =
Riemannian restarts at d = 3, 30 at d = 5).
d

d + 1 sq.?

3
5
7
9
15

Yes (22 )
No (6)
No (8)
No (10)
Yes (42 )

State max

P

|Wu |

5/3 = 1.666667 (exact)
2.113354
2.459445
—
—

d2 −2
) vs. trivial d and numerical SU(d) maxima (100
d2 −1

State Hermite–Zauner
5/3 = 1.666667

State

√

d

1.732051
2.236068
2.645751
3.000000
3.872983

√
1+4 6
5 √ ≈ 2.159592
1+12 2
≈ 2.567223
7√
1+8 10
≈ 2.922025
9

57/15 = 3.800000

Gate max ∥WdU2 ∥1

Gate Hermite UB

Trivial d

2.675220
4.431963
—
—
—

2.901532
4.929570
6.944953
8.954830
14.970666

3
5
7
9
15

Theorem 4.4 (Universal Unitary Gate-Mana Sandwich and Strict log2 d Obstruction). Let d ≥ 3
4
2
be any odd integer and
q U ∈ U(d) any unitary gate with α := ∥RU ∥4 ∈ [1, d − 1]. Setting
q

2
ag := 1 − d2α−1 ∈ 0, dd2 −2
,
−1
q

d
q

1 + ∥RU ∥44

2

+1
d dd2 −2
∥WU ∥1
ag d + 1
−1
q
≤
≤
d
≤
d
< d.
2
2
d
ag + d
d + d −2

(13)

d2 −1

In logarithmic form, 12 M2 (U ) ≤ Mavg (U ) < log2 d unconditionally for every U ∈ U(d), with
1
− O(d−2 ). Both bounds in (13) collapse simultaneously to 1 on
asymptotic gap d − d−2 ∥WU ∥1 ≥ 2d
every Clifford gate U ∈ Cld (α = d2 − 1, ag = 0).
2/3

4/3

Proof. For the lower bound, Hölder’s inequality ∥WU ∥22 ≤ ∥WU ∥1 ∥WU ∥4 combined with
∥WU ∥22 = d2 and Theorem 3.1(b) (∥WU ∥44 = 1 + ∥RU ∥44 ) gives d6 ≤ ∥WU ∥21 (1 + ∥RU ∥44 ), i.e.
d−2 ∥WU ∥1 ≥ d(1 + ∥RU ∥44 )−1/2 .
For the upper bound, set xu,v := d |WU (u, v)| ∈ [0, d] over the d4 entries of WU with uniform
empirical measure µ. Then Eµ [X] = d−3 ∥WU ∥1 , Eµ [X 2 ] = d−2 ∥WU ∥22 = 1, and by (9),
Eµ [(X 2 − 1)2 ] = Eµ [X 4 ] − 1 = ∥WU ∥44 − 1 = ∥RU ∥44 = α = (1 − a2g )(d2 − 1).
If α = d2 − 1 (ag = 0), WU is an unsigned permutation matrix (Clifford gate, as every row sums
to +1), so d−2 ∥WU ∥1 = 1, saturating both sides. Otherwise ag ∈ (0, 1) and Lemma 4.1 with
a d+1
M = d gives d−2 ∥WU ∥1 = d Eµ [X] ≤ d agg +d . Since a 7→ ad+1
a+d is strictly increasing and α ≥ 1
(Cauchy–Schwarz on RU ), substituting ag ≤ a0 :=

q

d2 −2
< 1 yields the universal strict ceiling < d.
d2 −1
a0 d+1 
1
1
0)
−4
Expanding a0 = 1 − 2(d2 −1) + O(d ) gives d 1 − a0 +d = d(d−1)(1−a
= 2d
− O(d−2 ).
d+a0

Remark 4.5 (Numerical global separation between gate Mana and M2 on SU(3) and SU(5)).
Unlike the single-qubit case where all magic monotones peak together at the Clifford double coset
Cl1 U⋆ Cl1 [4], numerical Riemannian Cayley optimization on SU(3) (100 restarts) and SU(5) (30
restarts) provides strong evidence of strict global separation between maximizing M2 (U ) and
maximizing Mavg (U ) (Figure 2(a); cf. Open Problem 8.2):
• On SU(3), minimizing ∥RU ∥44 (equivalently ∥WU ∥44 by Theorem 3.1(b)) converges unanimously
to ∥RU ∥44 ≈ 1.217393 (M2 ≈ 2.021061 bits) with d−2 ∥WU ∥1 ≈ 2.603431, whereas maximizing
d−2 ∥WU ∥1 converges unanimously to 2.675220 (Mavg ≈ 1.419658 bits) at a strictly higher
∥RU ∥44 ≈ 1.272971 (+4.57%).
• On SU(5), minimizing ∥RU ∥44 converges to 1.264226 (notably higher than 1.217393 at d =
3, underscoring the Ad(SU(d)) flatness gap of [4]) with d−2 ∥WU ∥1 ≈ 4.179914, whereas
maximizing d−2 ∥WU ∥1 reaches 4.431963 at ∥RU ∥44 ≈ 1.627006 (+28.7% separation).
9


Figure 1: (a) Exact Hermite–Hölder state corridor in d = 3 ( |Wu | vs. Ξ3 ), showing 1,800
random qutrit states, double saturation at stabilizer states (1, 1), and exact saturation of the
Hermite–Zauner ceiling at ( 12 , 53 ) by the Strange and Norrell states. (b) Universal odd-d state
√
√
d+1
ceiling 1+(d−1)
strictly
sharpening
d, highlighting prime uniqueness at p = 3 and the next
d
perfect-square composite d = 15.
P

5

Exact Rank-1 Householder Magic Theory, Finite Haar-Beating
Window, and Hesse SIC Paradox

Single-state phase gates Uψ (θ) = I + (eiθ − 1)|ψ⟩⟨ψ|—the building blocks of Grover diffusion/oracle
operators [7] and multi-controlled phase gates Cn−1 Z—offer a direct laboratory for comparing state
magic M2 (|ψ⟩) against gate magic M2 (Uψ (θ)).
Theorem 5.1 (Rank-1 Diagonal Law, Exponential Rank-r Collapse, and d ≥ 7 Haar No-Go). Let
d ≥ 2 be any dimension (with n-qubit Pauli basis when d = 2n , or Weyl–Heisenberg basis for any
d ≥ 2).
(a) Exact rank-1 diagonal law: For every pure state |ψ⟩ ∈ Cd , every θ ∈ [0, 2π), and every
non-identity basis operator Wα (α ̸= 0), the gate Uψ (θ) = I + (eiθ − 1)|ψ⟩⟨ψ| satisfies
RUψ (θ) (α, α) = 1 −


4 sin2 (θ/2) 
2
1 − ⟨ψ|Wα |ψ⟩ .
d

(14)

In particular, at d = 4 and θ = π (2-qubit Householder reflections), the constant term 1 − d4
vanishes identically, giving RI−2|ψ⟩⟨ψ| (α, α) = |⟨ψ|Wα |ψ⟩|2 for all 15 non-identity Paulis.
(b) Exponential gate-magic collapse for rank-r perturbations: For any unitary U ∈ U(d)
satisfying | Tr(U )| ≥ d − 2r with 1 ≤ r < d−1
2 (which includes every rank-r perturbation of
Id , all Grover oracles and controlled-phase gates Cn−1 V with 1 ∈ spec(V ) at r = 1, and all
general multi-controlled Cn−1 V gates with V ∈ U(2) at r ≤ 2),


4

∥RU ∥44 ≥

(d − 2r)2 − 1
,
(d2 − 1)3

M2 (U ) ≤ log2 



d2
2

4

−1)
1 + ((d−2r)
(d2 −1)3

.

(15)

16r 1
2 −2
For any fixed r (or r = o(d)), this yields M2 (U ) ≤ ln
2 · d + O(r d ) → 0. In particular, for
n
−n
n-qubit multi-controlled gates (d = 2 , r ≤ 2), M2 (U ) = O(2 ) collapses exponentially to
zero regardless of the state magic of |ψ⟩.

10


(c) Unconditional d ≥ 7 Householder Haar no-go: For every Householder reflection Uψ (π) =
I − 2|ψ⟩⟨ψ| in dimension d ≥ 4, (15) with r = 1 simplifies via (d − 2)2 − 1 = (d − 1)(d − 3)
to (and holds trivially as 0 at d = 3)
∥RUψ (π) ∥44 ≥ (d2 − 1)
For every odd d ≥ 7, (d2 −1) d−3
d+1

4


d−3
d+1

4

(16)

.

≥ 3 > 2+ d2 (d62 −4) = EU ∼U(d) [∥RU ∥44 ], and for every n ≥ 3

4

(d = 2n ≥ 8), (d2 − 1) d−3
> 4 > 3 + d2 (d242 −9) = EU ∼U(2n ) [∥RU ∥44 ]. Hence no Householder
d+1
reflection can ever match or beat the Haar average in any odd dimension d ≥ 7 or any n ≥ 3
qubit system.
Proof. (a) Write ζ := eiθ − 1, so ζ + ζ̄ = −|ζ|2 = −4 sin2 (θ/2). Expanding Uψ (θ)Wα Uψ (θ)† Wα† and
using Wα Wα† = I and cyclicity of the trace yields

1 
Tr (I + ζ|ψ⟩⟨ψ|)Wα (I + ζ̄|ψ⟩⟨ψ|)Wα†
d
ζ + ζ̄
|ζ|2
=1+
⟨ψ|Wα Wα† |ψ⟩ +
⟨ψ|Wα |ψ⟩⟨ψ|Wα† |ψ⟩
d
d

4 sin2 (θ/2) 
2
1 − ⟨ψ|Wα |ψ⟩ .
=1−
d

RUψ (θ) (α, α) =

(b) Since {Wα }α∈V is an orthogonal basis of Md (C) with Tr(Wα† Wβ ) = d δα,β , summing RU (α, α) =
P
d−1 Tr(U Wα U † Wα† ) over all α ∈ V yields 1+ α̸=0 RU (α, α) = | Tr(U )|2 (the swap-operator identity
P
P
P
†
2
2
α∈V Wα ⊗Wα = d F). Thus
α̸=0 |RU (α, α)| ≥
α̸=0 RU (α, α) = | Tr(U )| −1 ≥ (d−2r) −1 > 0.
2
Applying Jensen’s inequality (Hölder with p = 4) to the N = d − 1 diagonal entries gives


4

1 X
|RU (α, α)| ≥
∥RU ∥44 ≥
|RU (α, α)|4 ≥
N 3 α̸=0
α̸=0
X

4

(d − 2r)2 − 1
.
(d2 − 1)3

4

2 −2
Expanding (d − 2r)2 − 1 /(d2 (d2 − 1)3 ) = 1 − 16r
d + O(r d ) for fixed r (or r = o(d)) yields
16r −1
16r
2
−2
2
−2
M2 (U ) ≤ − log2 (1 − d + O(r d )) = ln 2 d + O(r d ).
2

−1
d−3
(c) For r = 1, (d−2)
= (d−1)(d−3)
(d−1)(d+1) = d+1 , giving (16). Writing d = t + 7 (t ≥ 0), exact
d2 −1
polynomial expansion yields

(d2 − 1)(d − 3)4 − 3(d + 1)4 = t6 + 30t5 + 365t4 + 2272t3 + 7296t2 + 9728t ≥ 0,
with equality 3 at d = 7; meanwhile the exact Weingarten odd-d Haar average [4] satisfies
2 + d2 (d62 −4) < 3 since d2 (d2 − 4) ≥ 49 · 45 > 6. Similarly, writing d = t + 8 (t ≥ 0),
(d2 − 1)(d − 3)4 − 4(d + 1)4 = t6 + 36t5 + 529t4 + 4016t3 + 16131t2 + 29836t + 13131 > 0,
while the n-qubit Pauli Haar average [4] satisfies 3 + d2 (d242 −9) < 4 since d2 (d2 − 9) ≥ 64 · 55 > 24.
Complementing the d ≥ 7 no-go barrier, we exhibit explicit closed-form Householder reflections
that strictly beat the Haar average across the entire finite window d ∈ {2, 3, 4, 5}—and uncover a
striking paradox on the Hesse SIC-POVM family in d = 3.
Theorem 5.2 (Finite Haar-Beating Window d ∈ {2, 3, 4, 5} and Hesse SIC Paradox).
(a) Explicit Haar-beating Householder reflections (d ∈ {2, 3, 4, 5}):
√
• d = 2 (qubit): With |M⋆ ⟩ the +1-eigenstate of U⋆ = (X + Y + Z)/ 3, I2 − 2|M⋆ ⟩⟨M⋆ | =
9
−U⋆ achieves the exact global minimum ∥R∥44 = 11
9 < 5 (Haar) [4].
11


• d = 3 (qutrit): With |T3+ ⟩ = √13 (1, ζ9 , ζ92 )T (ζ9 = e2πi/9 ), U = I3 − 2|T3+ ⟩⟨T3+ | achieves
exact
104
32
≈ 1.283951 <
≈ 2.133333 (Haar),
81
15

185
729
4
∥WU ∥4 =
≈ 1.978394 bits.
,
M2 (U ) = log2
81
185
∥RU ∥44 =

• d = 4 (2 qubits, exact cancellation 1 − 4/d = 0): With the unentangled product state
|M⋆ ⟩ ⊗ |M⋆ ⟩, the rank-1 reflection
1
1
1
UH,4 := I4 − 2|M⋆ M⋆ ⟩⟨M⋆ M⋆ | = II − √ (I ⊗ S + S ⊗ I) − S ⊗ S
2
6
2 3
√

(17)

√

(S = X + Y + Z) has Pauli transfer entries |RUH,4 | ∈ {0, 91 , 93 , 29 , 13 , 2 9 3 , 49 }, diagonal
entries 13 (6×) and 91 (9×), and achieves exact
45
151
≈ 1.864198 <
≈ 3.214286 (Haar),
81
14 

29
162
Ξ16 (UH,4 ) =
≈ 2.481869 bits.
,
M2 (UH,4 ) = log2
162
29
∥RUH,4 ∥44 =

In particular, UH,4 attains an unconditional superadditive magic surplus of log2 (50/29) ≈
+0.785875 bits over all product 2-qubit gates U1 ⊗ U2 (ceiling log2 (81/25) [4]), despite
reflecting across an unentangled product state.
• d = 5 (ququint): With the cubic phase state |ψx3 ⟩ = √15
achieves exact
∥RU ∥44 =

x3
x=0 ω5 |x⟩, U = I5 −2|ψx3 ⟩⟨ψx3 |

P4

27032
352
= 1.730048 <
≈ 2.011429 (Haar),
15625
175

∥WU ∥44 =

42657
.
15625

(b) Hesse SIC-POVM paradox (d = 3): Along the 1-parameter family of Weyl–Heisenberg
SIC-POVM fiducials |ψϕ ⟩ = √12 (0, 1, −eiϕ )T (ϕ ∈ [0, 2π
3 ]), every state has identical maximum

state magic Ξ3 (|ψϕ ⟩) = 12 (M2 = 1 bit). Yet their rank-1 phase gates obey the exact closed-form
laws
∥RI−2|ψϕ ⟩⟨ψϕ | ∥44 =

∥RI+(ω3 −1)|ψϕ ⟩⟨ψϕ | ∥44 =

16 16
8
16
1
+
cos(3ϕ) + cos(6ϕ) =
cos(3ϕ) +
3
9
9
9
2


19 3
+ cos(6ϕ) ∈
8
8


2,

11
.
4


2

+ 4 ∈ [4, 8],
(18)
(19)

In particular, at the maximally-mana Strange state ϕ = 0, the Householder reflection I3 −
2|S⟩⟨S| is a pure Clifford gate (∥R∥44 = 8, M2 = 0, Mavg = 0), whereas at ϕ = π6 the 2π
3 -phase
32
4
gate attains ∥R∥4 = 2 < 15 (beating Haar), and at the Norrell state |N ⟩ (Clifford-equivalent
P
13
5
−1
to ϕ = π3 ), I3 − 2|N ⟩⟨N | attains ∥R∥44 = 40
v |Wuv | = 3 ),
9 and 9 ∥W ∥1 = 9 (with maxu
11
7
−1
4
while I3 + (ω3 − 1)|S⟩⟨S| attains ∥R∥4 = 4 and 9 ∥W ∥1 = 3 .
Proof.
(a) Each gate has entries in an exact cyclotomic field (Q(ζ9 ) for d = 3, Q(ζ12 ) with
√
−1
3 = ζ12 + ζ12
for d = 4, and Q(ζ5 ) for d = 5), allowing exact rational evaluation of all (d2 − 1)2
entries of RU . For UH,4 , since |M⋆ ⟩⟨M⋆ | = 12 (I + √13 S) with S 2 = 3I, formula (17) holds identically,
1
2 = I , and by Theorem 5.1(a), R
2
UH,4
4
UH,4 (P, P ) = |⟨M⋆ M⋆ |P |M⋆ M⋆ ⟩| equals 3 on the 6 weight-1
1
55
Paulis and 9 on the 9 weight-2 Paulis (diagonal fourth-power sum 6 · 3−4 + 9 · 9−4 = 729
); exact
151
29
summation over all 225 entries yields ∥RUH,4 ∥44 = 151
,
Ξ
=
(1
+
)/16
=
,
and
surplus
16
81
81
162
log2 (162/29) − log2 (81/25) = log2 (50/29). Notably, 30 random BFGS restarts over CP 3 confirm
UH,4 as the numerical global minimum among all 2-qubit Householder reflections.

12


(b) For |ψϕ ⟩ = √12 (0, 1, −eiϕ )T , direct matrix evaluation of Uϕ (θ) = I3 + ζ|ψϕ ⟩⟨ψϕ | gives
1
0
0

ζ
ζ −iϕ 
Uϕ (θ) = 0 1 + 2 − 2 e  .
0 − ζ2 eiϕ 1 + ζ2




1 0 0


At ϕ = 0, ζ = −2, U0 (π) = 0 0 1 = Π, which is literally the qutrit parity Clifford operator
0 1 0
(ΠTα Π = T−α ), immediately explaining ∥R∥44 = 8 and Mavg = 0! More generally, Uϕ (π)Π =
diag(1, e−iϕ , eiϕ ) is diagonal, showing immediately that every Householder reflection Uϕ (π) is rightClifford-equivalent to a diagonal gate (hence ∥RUϕ (π) ∥44 ≥ 2(3 − 1) = 4 unconditionally). Evaluating




the 64 entries RUϕ (θ) (α, β) = 13 Tr(Uϕ (θ)Tα Uϕ (θ)† Tβ† ) in exact trigonometric form and summing
1 2
|R|4 yields (18) (factored via cos(6ϕ) = 2 cos2 (3ϕ) − 1 into 16
9 (cos 3ϕ + 2 ) + 4 ∈ [4, 8]) and (19)
3
11
π 2π π
( 19
8 + 8 cos 6ϕ ∈ [2, 4 ]). Exact cyclotomic evaluations at ϕ ∈ {0, 6 , 9 , 3 } in Q(ζ12 ) and Q(ζ9 )
40
40
11
35 11
confirm all extreme values (8, 9 , 4, 9 and 4 , 2, 16 , 4 ).

Figure 2: (a) Exact SU(3) unitary Hermite–Hölder corridor (9−1 ∥WU ∥1 vs. ∥RU ∥44 = ∥WU ∥44 − 1)
showing 400 Haar-random SU(3) gates, the three exact green benchmarks I3 + (ω3 − 1)|S⟩⟨S|
7
40 13
at ( 11
4 , 3 ), I3 − 2|N ⟩⟨N | at ( 9 , 9 ), and the pure Clifford gate I3 − 2|S⟩⟨S| = Π at (8, 1), to+
104
gether with House(|T3 ⟩) at ( 81 , 2.5365) and the numerical separation between the M2 -maximizer
(1.2174, 2.6034) and the Mana-maximizer (1.2730, 2.6752). (b) The Hesse SIC-POVM paradox
in d = 3: despite constant maximum state magic M2 (|ψϕ ⟩) ≡ 1 bit, Householder gates sweep
16
1 2
2π
19 3
11
9 (cos 3ϕ+ 2 ) +4 ∈ [4, 8] (pure Clifford at Strange!) and 3 -phase gates sweep 8 + 8 cos 6ϕ ∈ [2, 4 ].

6

The Universal Clifford-Fidelity Quartic Parabola

For pure states, stabilizer fidelity bounds M2 (|ψ⟩) via the Stabilizer-Fidelity Parabola [3]. Here we
establish the exact unitary gate analogue bounding ∥RU ∥44 in terms of the Clifford gate fidelity
Tr(C † U )
FCl (U ) := max
C∈Cld
d2

2


∈

1
, 1 .
d2


(20)

Theorem 6.1 (Universal Clifford-Fidelity Quartic Parabola). Let d ≥ 2 be any dimension (Pauli
or Weyl–Heisenberg basis) and set N := d2 − 1. For every unitary gate U ∈ U(d) with F = FCl (U )

13


2

and x̄ := d FN−1 ∈ [0, 1],

∥RU ∥44 ≥ ΦCl (d, F ) :=




1,




N x̄4 +

√

N
(1 − x̄2 )2 ,
N −1

2

√
1+ N
,
F ≤
d2
√
1+ N
.
F ≥
d2

(21)

2

x̄ −1)
Equivalently, for F ≥ 1+d2 N , ∥RU ∥44 ≥ 1 + (NN
−1 , which strictly sharpens both the naive Choi√

fidelity bound d2 F 4 − 1 and the pure diagonal bound N x̄4 for every F ∈ ( 1+d2 N , 1), and is exact at
every Clifford gate (F = 1 =⇒ ΦCl (d, 1) = N ).
Proof. Pick C ⋆ ∈ Cld attaining F = FCl (U ) and set V := (C ⋆ )† U . Because left-multiplication by a
Clifford conjugates Wβ† in RV (α, β) = d−1 Tr(U Wα U † (C ⋆ Wβ† (C ⋆ )† )), it permutes and phases the
P
columns of RU , preserving ∥RV ∥44 = ∥RU ∥44 , while α̸=0 RV (α, α) = | Tr(V )|2 − 1 = d2 F − 1 = N x̄.
For each row α ∈ V \ {0}, let uα := |RV (α, α)|2 ∈ [0, 1]. Because row α of RV has unit ℓ2 -norm,
P
2
β̸=α |RV (α, β)| = 1 − uα ; applying Cauchy–Schwarz over the N − 1 off-diagonal entries of row α
gives
X
(1 − uα )2
|RV (α, β)|4 ≥ u2α +
=: h(uα ).
N −1
β̸=0
Completing the square yields the exact identity
1
N
1
h(u) −
=
u−
N
N −1
N


2

(22)

,

which shows immediately that h is strictly convex on [0, 1], attains its unique minimum N1 at
u = N1 , and is strictly increasing on [ N1 , 1]. Summing over all N rows and applying Jensen’s
P
inequality to h yields ∥RU ∥44 ≥ N h(ū), where ū := N −1 α̸=0 uα . By Cauchy–Schwarz, ū ≥

√
2
≥ x̄2 . When F ≥ 1+d2 N , we have x̄2 ≥ N1 , so monotonicity of h on
α̸=0 |RV (α, α)|
x̄2 −1)2
[ N1 , 1] gives ∥RU ∥44 ≥ N h(ū) ≥ N h(x̄2 ) = 1 + (NN
−1 , proving (21). (In the√complementary
√
1+ N
1
range F ≤ d2 , N h(ū) ≥ N · N = 1 holds unconditionally.) For F ∈ ( 1+d2 N , 1), we have
x̄ ∈ (0, 1), so ΦCl (d, F ) − N x̄4 = NN−1 (1 − x̄2 )2 > 0; moreover, writing F = d12 · 1 + dN2 · x̄ as a strict
x̄4
convex combination of 1 and x̄ and applying strict convexity of t 7→ t4 yields F 4 < 1+N
, i.e.
d2
2
4
4
4
d F − 1 < N x̄ < ΦCl (d, F ). Finally, at F = 1, x̄ = 1 gives ΦCl (d, 1) = N = ∥RC ∥4 .

N −1

P

Remark 6.2 (Symplectic Parseval refinement). By Symplectic Parseval Duality [4], for any CliffordP
aligned gate V = C † U (C ∈ Cld ), the average squared diagonal ū(V ) := N −1 α̸=0 |RV (α, α)|2
2

† 2
−2
V (β) = d | Tr(V Wβ )| . By Jensen’s inequality
2
(V )−1 
in the proof of Theorem 6.1, the purity lower bound ∥RU ∥44 = ∥RV ∥44 ≥ N h d Π2N
holds
⋆
unconditionally for every C ∈ Cld . Moreover, at the fidelity-maximizing Clifford C we have
ū((C ⋆ )† U ) ≥ x̄2 , yielding the sharper chain
(V )−1
equals d Π2N
, where Π2 (V ) :=

∥RU ∥44

β pV (β)

P

2 and p

d2 Π2 (C † U ) − 1
≥ max N h
C∈Cld
N

!

d2 Π2 ((C ⋆ )† U ) − 1
≥ Nh
N

!

≥ ΦCl (d, F ).

Optimizing over C ∈ Cld (or evaluating at C ⋆ ) is essential for the rightmost inequality: for example,
at d = 2 with U = H and C = I, Π2 (H) = 12 yields 3 h(1/3) = 1 < 3 = ΦCl (2, 1), whereas
C = C ⋆ = H gives Π2 (I) = 1 and 3 h(1) = 3 = ΦCl (2, 1).

14


Figure 3: (a) Finite Haar-beating window d ∈ {2, 3, 4, 5} for Householder reflections (green stars:
11 104 151 27032
d−3 4
2
9 , 81 , 81 , 15625 ) versus the unconditional rank-1 barrier (d − 1)( d+1 ) forcing collapse above
both odd-d WH and n-qubit Pauli Haar averages for all d ≥ 7. (b) The Universal Clifford-Fidelity
Quartic Parabola ΦCl (d, F ) at d = 4 (2 qubits) and d = 8 (3 qubits), strictly sharpening d2 F 4 − 1
and bounding CS and CCZ.

7

Formal Lean 4.36.0 and Zero-Float Exact Verification

All algebraic, combinatorial, cyclotomic, and rational claims in this manuscript are backed by an
open-source MIT five-layer verification suite archived at https://github.com/lluiseriksson/w
igner-renyi-duality-hermite-mana-householder-magic:
1. Layer 1 — AST-audited zero-float exact-Q and cyclotomic verifier (verify_wigner_
renyi_householder.py): 16/16 passing checks (C01–C16) with 0 float, 0 complex, and 0
ast.Div nodes in the AST, explicitly verifying Ap,q = T2p,2q Π, Q4 = 13 VO4 on all 81 basis
states of (C3 )⊗4 , pure-state and unitary Wigner–Weyl ℓ4 -duality in Q(ζ3 ), Q(ζ5 ), Q(ζ9 ), mixed11
33
151
⊥ 33
state separation ( 17
27 < 9 ) alongside the exact mixed solution ρS ( 32 = 32 ), UH,4 ( 81 ) in
27032
Q(ζ12 ), cubic Householder ( 15625 ) in Q(ζ5 ), the Hesse SIC paradox, and the Hölder–Hermite
sandwich.
2. Layer 2 — Standalone zero-import Lean 4.36.0 (lean/WignerRenyiHermite
Householder.lean): 32 constructive theorems compiled with -DwarningAsError=true
and audited via #print axioms, confirming 0 sorryAx and 0 Classical.choice. Covered
results include: the O42 = I4 Grover involution and O4 ↔ P4 linear bijection (t01–t03);
11
mixed-state separation 17
27 < 9 and Wigner variance identity (t04–t06); the exact Hermite quartic polynomial identity (11), nonnegativity on [0, M ], and expectation collapse
√
1+(d−1)s
aM +1
d+s
, strict sharpening over d with
a+M (t07–t09); the closed-form identity s+1 =
d
squared gap d2 (d − 1)2 , Diophantine prime uniqueness p + 1 = k 2 ⇒ p = 3, and the
complete Strange/Norrell classification at d = 3 (t10–t15); the finite Haar-beating window
d ∈ {2, 3, 4, 5}, 2-qubit superadditive surplus 50
29 , and unconditional d ≥ 7 (odd) and d ≥ 8
(Pauli) polynomial positivity barriers (t16–t21); the Hesse SIC perfect-square factorization
and ranges (t22–t24); and the Clifford-Fidelity Quartic Parabola completed square, strict
convexity, monotonicity above N1 , and double saturation (t25–t32).
3. Layer 3 — Adversarial pytest suite (tests/test_adversarial.py): 37 independent
floating-point and exact-arithmetic tests verifying (3) across d ∈ {3, 5, 7}, random pure/mixed
states and Haar unitaries across d ∈ {3, 5, 7, 9}, all 9 translates of the exact mixed solution
33
ρ⊥
S ( 32 ), continuous Hesse SIC sweeps, rank-1 diagonal laws across arbitrary θ, rank-2
multi-controlled Cn−1 (−I2 ) gates, and all decimal entries of Table 1.
15


4. Layer 4 — Reproducible 300-DPI figure pipeline (scripts/generate_figures.py):
Deterministic generation of Figures 1–3 directly from exact formulas and seeded Monte Carlo
ensembles.
5. Layer 5 — Typesetting and integrity build (paper/main.tex, MANIFEST.json): Fourpass pdflatex+bibtex compilation verified with zero warnings and zero overfull boxes, paired
with SHA-256 verification manifests.

8

Open Problems for the Research Community

Open Problem 8.1 (Composite perfect-square saturation at d = 15). By Corollary 4.3, d = 15 =
42 − 1 is the smallest odd dimension above d = 3 where the Diophantine obstruction d + 1 = k 2
vanishes (k = 4), giving Hermite–Zauner ceiling 57
15 = 3.8. Does there exist a Weyl–Heisenberg
15
SIC-POVM fiducial in C whose Wigner function attains the two-valued distribution {1/15, 1/60}
with sign signature (s0 ; m+ , m− ) satisfying m+ −m− = 4(15−s0 ) (i.e. (−1; 144, 80) or (+1; 140, 84)),
or is d = 3 the unique odd dimension overall?
Open Problem 8.2 (Exact global ceilings of minU ∈SU(3) ∥RU ∥44 and maxU ∈SU(3) Mavg (U )). Determine the exact algebraic values and closed-form unitary extremizers for the numerical SU(3)
benchmarks ∥RU ∥44 ≈ 1.2173928906 (M2 ≈ 2.021061 bits) and 9−1 ∥WU ∥1 ≈ 2.6752202132
(Mavg ≈ 1.419658 bits), and prove unconditionally why minU ∈SU(d) ∥RU ∥44 remains bounded
strictly above 1 even as d grows (1.2174 at d = 3 vs. 1.2642 at d = 5).
Open Problem 8.3 (Sharp multi-point Mana ceilings for primes p ≥ 5). Since Corollary 4.3 rules
out two-point saturation for every prime p ≥ 5, can incorporating the linear sign-sum
constraint
√
P
1+(p−1) p+1
=
1
directly
into
a
degree-6
or
signed-moment
certificate
tighten
(e.g.
closing
W
u
u
p
√

the gap between 2.113354 and 1+45 6 ≈ 2.159592 at p = 5)?

References
[1] S. Bravyi and A. Kitaev. Universal quantum computation with ideal Clifford gates and noisy
ancillas. Physical Review A, 71(2):022316, 2005.
[2] B. Collins and P. Śniady. Integration with respect to the Haar measure on unitary, orthogonal
and symplectic group. Communications in Mathematical Physics, 264(3):773–795, 2006.
[3] L. Eriksson. Gowers U 3 uniformity as quantum stabilizer magic: The Zauner stability parabola,
exact Alltop and CCZ phase saturation, characteristic-2 vs. odd Sidon–Singer ceilings, and
octahedral subset polynomials. AIRR.SCIENCE Preprint ARR-2026-25DQCPAZNR9Z4B58,
2026.
[4] L. Eriksson. Hadamard-parity obstructions, exact quaternionic SO(3) ceilings, combinatorial
weighing-matrix gates, and Weingarten laws for unitary stabilizer magic. AIRR.SCIENCE
Preprint ARR-2026-5S6KZQGD5183JVJ5, 2026.
[5] D. Gross. Hudson’s theorem for finite-dimensional quantum systems. Journal of Mathematical
Physics, 47(12):122107, 2006.
[6] D. Gross, S. Nezami, and M. Walter. Schur–Weyl duality for the Clifford group with applications:
property testing, a robust Hudson theorem, and de Finetti representations. Communications
in Mathematical Physics, 385(3):1325–1393, 2021.
[7] L. K. Grover. A fast quantum mechanical algorithm for database search. Proceedings of the
28th Annual ACM Symposium on Theory of Computing (STOC), pages 212–219, 1996.
16


[8] M. Howard and E. Campbell. Application of a resource theory for magic states to fault-tolerant
quantum computing. Physical Review Letters, 118(9):090501, 2017.
[9] L. Leone and L. Bittel. Stabilizer entropies are monotones for magic-state resource theory.
Physical Review A, 110(4):L040403, 2024.
[10] L. Leone, S. F. E. Oliviero, and A. Hamma. Stabilizer Rényi entropy. Physical Review Letters,
128(5):050402, 2022.
[11] J. M. Renes, R. Blume-Kohout, A. J. Scott, and C. M. Caves. Symmetric informationally
complete quantum measurements. Journal of Mathematical Physics, 45(6):2171–2180, 2004.
[12] V. Veitch, S. A. H. Mousavian, D. Gottesman, and J. Emerson. The resource theory of
stabilizer quantum computation. New Journal of Physics, 16(1):013009, 2014.
[13] X. Wang, M. M. Wilde, and Y. Su. Quantifying the magic of quantum channels. New Journal
of Physics, 21(10):103002, 2019.
[14] X. Wang, M. M. Wilde, and Y. Su. Efficiently computable bounds for magic state distillation.
Physical Review Letters, 124(9):090505, 2020.
[15] G. Zauner. Quantum designs: foundations of a noncommutative design theory. International
Journal of Quantum Information, 9(1):445–507, 2011.

17
