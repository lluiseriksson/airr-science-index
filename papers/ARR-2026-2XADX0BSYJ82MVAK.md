# Resolution of the Roga-Fannes-Zyczkowski Renyi-2 Additivity Conjectures and Refutation of Map-Entropy-Ratio Additivity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2XADX0BSYJ82MVAK/](https://airr.science/papers/ARR-2026-2XADX0BSYJ82MVAK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2XADX0BSYJ82MVAK/ARR-2026-2XADX0BSYJ82MVAK-v1.pdf](https://airr.science/papers/ARR-2026-2XADX0BSYJ82MVAK/ARR-2026-2XADX0BSYJ82MVAK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2XADX0BSYJ82MVAK` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem135rfzv2
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262xadx0bsyj82mvak.v1](https://n2t.net/ark:/77985/a1arr20262xadx0bsyj82mvak.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution of the Roga-Fannes-Zyczkowski Renyi-2 Additivity Conjectures and Refutation of Map-Entropy-Ratio Additivity. AIRR.SCIENCE, ARR-2026-2XADX0BSYJ82MVAK (v1). https://airr.science/papers/ARR-2026-2XADX0BSYJ82MVAK/

```bibtex
@article{arr_2026_2xadx0bsyj82mvak,
  author  = {Lluis Eriksson},
  title   = {{Resolution of the Roga-Fannes-Zyczkowski Renyi-2 Additivity Conjectures and Refutation of Map-Entropy-Ratio Additivity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2XADX0BSYJ82MVAK (v1)},
  url     = {https://airr.science/papers/ARR-2026-2XADX0BSYJ82MVAK/},
}
```

## Abstract

We resolve the R\'enyi-2 near-unitary and region-R_n additivity conjectures proposed by Roga, \.Zyczkowski, and Fannes (Int.\ J.\ Quantum Inf.\ 9, 1031 to 1045, 2011; arXiv:1101.4105, where authors appear as Roga, Fannes, and \.Zyczkowski) across all dimensions n 2, and we refute the dimension-independent and asymptotic map-entropy-ratio additivity conjecture for every R\'enyi order q [1, ]. First, for any quantum channel _1: _d_1(C) _d_1'(C) (d_1 2) with maximal output purity _2(_1) = e^-S_2^ (_1), we introduce the off-diagonal purity contraction gap \[ (_1):= _|u_1 |u_2,\; \|u_1\|=\|u_2\|=1 (1 - \| _1(|u_1 u_2|)\|_2^2 _2(_1)) [0, 1]. \] Theorem~ thm:rigidity proves an exact rigidity characterization: (_1) = 0 if and only if there exist a two-dimensional subspace W C^d_1, a density matrix _E with (_E^2) = _2(_1), and an isometry V: W (_E) C^d_1' such that _1|_W() = V(_E)V^, forcing d_1' 2 (_E). We also establish an entanglement purity contraction inequality, a self-contained proof of the complete 1 2 bound \|(_1 _m)(Z)\|_2 _2(_1)\,\|Z\|_1, universal monotonicity S_q^ (_1 _2) \S_q^ (_1), S_q^ (_2)\ (implying global additivity whenever _2(_1) = 1), and exact closed-form values of (_1) for depolarizing, Werner-Holevo, complete dephasing, noisy dephasing, and unital qubit Pauli channels. Second, Theorem~ thm:near-unitary establishes a dimension-free near-isometry R\'enyi-2 additivity theorem: whenever (_1) > 0, every channel _2: _d_2(C) _d_2'(C) (d_2' d_2) satisfying _U isom \| _2 - \|_ (_1)/16 obeys exact additivity S_2^ (_1 _2) = S_2^ (_1) + S_2^ (_2). In particular, every channel with output dimension d_1' 3 either satisfies _2(_1) = 1 or admits a dimension-free near-isometry additivity ball of radius (_1)/16. Third, to cover arbitrary channels in all dimensions without any gap hypothesis (including channels with (_1) = 0 and _2(_1) <

## Full Text

AIRR.SCIENCE · ARR-2026-2XADX0BSYJ82MVAK v1 [Mathematics] 19 Dec 2026

Resolution of the Roga-Fannes-Zyczkowski Rényi-2
Additivity Conjectures and Refutation of
Map-Entropy-Ratio Additivity
Lluis Eriksson
December 2026

Abstract
We resolve the Rényi-2 near-unitary and region-Rn additivity conjectures proposed by
Roga, Życzkowski, and Fannes (Int. J. Quantum Inf. 9, 1031 to 1045, 2011; arXiv:1101.4105,
where authors appear as Roga, Fannes, and Życzkowski) across all dimensions n ≥ 2, and we
refute the dimension-independent and asymptotic map-entropy-ratio additivity conjecture
for every Rényi order q ∈ [1, ∞].
First, for any quantum channel Φ1 : Md1 (C) → Md′1 (C) (d1 ≥ 2) with maximal output
min
purity ν2 (Φ1 ) = e−S2 (Φ1 ) , we introduce the off-diagonal purity contraction gap


∥Φ1 (|u1 ⟩⟨u2 |)∥22
γ(Φ1 ) :=
inf
1−
∈ [0, 1].
ν2 (Φ1 )
|u1 ⟩⊥|u2 ⟩, ∥u1 ∥=∥u2 ∥=1
Theorem 1 proves an exact rigidity characterization: γ(Φ1 ) = 0 if and only if there exist a two2
dimensional subspace W ⊆ Cd1 , a density matrix σE with Tr(σE
) = ν2 (Φ1 ), and an isometry
d′1
V : W ⊗ supp(σE ) ,→ C such that Φ1 |W (ρ) = V (ρ ⊗ σE )V † , forcing d′1 ≥ 2 rank(σE ).
We also establish an entanglement purity contraction
p inequality, a self-contained proof
of the complete 1 → 2 bound ∥(Φ1 ⊗ idm )(Z)∥2 ≤ ν2 (Φ1 ) ∥Z∥1 , universal monotonicity
Sqmin (Φ1 ⊗Φ2 ) ≥ max{Sqmin (Φ1 ), Sqmin (Φ2 )} (implying global additivity whenever ν2 (Φ1 ) = 1),
and exact closed-form values of γ(Φ1 ) for depolarizing, Werner-Holevo, complete dephasing,
noisy dephasing, and unital qubit Pauli channels.
Second, Theorem 2 establishes a dimension-free near-isometry Rényi-2 additivity theorem: whenever γ(Φ1 ) > 0, every channel Φ2 : Md2 (C) → Md′2 (C) (d′2 ≥ d2 ) satisfying
inf U isom ∥Φ2 −U∥⋄ ≤ γ(Φ1 )/16 obeys exact additivity S2min (Φ1 ⊗Φ2 ) = S2min (Φ1 )+S2min (Φ2 ).
In particular, every channel with output dimension d′1 ≤ 3 either satisfies ν2 (Φ1 ) = 1 or
admits a dimension-free near-isometry additivity ball of radius γ(Φ1 )/16.
Third, to cover arbitrary channels in all dimensions without any gap hypothesis (including
channels with γ(Φ1 ) = 0 and ν2 (Φ1 ) < 1), Theorem 3 proves via complementary channels
that for any finite-dimensional channels Φ, Ψ, if Ψ admits a Kraus representation {Kj }j≥0
with dominant Kraus deficit t := Tr(I − K0† K0 ) ≤ 1/7, then S2min (Φ ⊗ Ψ) = S2min (Φ) +
S2min (Ψ). This yields two unconditional all-dimension consequences: (i) for every channel
Φ1 : Md1 (C) → Md′1 (C), Rényi-2 additivity holds for every Φ2 with inf U isom ∥Φ2 − U ∥⋄ ≤
2/(7d1 ); and (ii) for every integer n ≥ 2 and every pair of square channels (Φ1 , Φ2 ) on
Mn (C) lying in the symmetric Roga-Fannes-Życzkowski region Rn (and in particular on the
inner linear wedge Wn ⊂ Rn given by S2map (Φ2 ) ≤ αn S2map (Φ1 )), exact Rényi-2 additivity
S2min (Φ1 ⊗ Φ2 ) = S2min (Φ1 ) + S2min (Φ2 ) holds unconditionally. We also derive a companion
Choi-to-diamond bridge showing when Theorem 2’s dimension-free criterion alone certifies
Rn .
Fourth, Theorem 4 refutes any dimension-independent bound or vanishing-ratio criterion
on Sqmap (Φ2 )/Sqmap (Φ1 ) for every q ∈ [1, ∞]: after reducing any rectangular non-additive
e (n) , Φ
e (n) )
pair to a common square dimension d, padded tensor lifting produces channels (Φ
1
2
on Mn (C) for every integer n ≥ d that preserve the exact additivity deficit ∆q > 0 of
e (n) )/S map (Φ
e (n) ) = Θ(1/ log n) → 0 as
the original rectangular pair while achieving Sqmap (Φ
q
2
1

1


(3)

(3)

n → ∞. For the qutrit Werner-Holevo channel ΦWH (with Ψ1 = Ψ2 = ΦWH , d = 3), the
e (n) ) > S map (Φ
e (n) ) for every
lifted family moreover has strict map-entropy separation S5map (Φ
1
5
2
n ≥ 2d = 6, and we supply a self-contained global optimization proof establishing the exact
optimized deficits ∆5 = 41 log(86/81) ≈ 0.014975 and ∆∞ = log(4/3) ≈ 0.287682.
All new proofs in the manuscript are self-contained; the existence of non-additive base
pairs for every q ∈ [1, ∞] in Theorem 4 invokes the established constructions of Hastings,
Hayden-Winter, and Grudka-Horodecki-Pankowski, while the explicit Werner-Holevo base
pair for q ∈ (q∗ , ∞] is treated self-containedly. Author-supplied exact-rational Python scripts,
65-digit numerical audits, adversarial tests, and 34 pure-Init Lean 4.36.0 cleared-denominator
theorems are provided in an accompanying MIT repository for auxiliary verification.

1

Introduction

The additivity of the minimal output Rényi-q entropy of quantum channels,
Sqmin (Φ1 ⊗ Φ2 ) = Sqmin (Φ1 ) + Sqmin (Φ2 ),

(1)

1
where Sq (ρ) := 1−q
log Tr(ρq ) for q ∈ (1, ∞), S1 (ρ) := − Tr(ρ log ρ), S∞ (ρ) := − log ∥ρ∥∞ ,
and Sqmin (Φ) := min∥ϕ∥=1 Sq (Φ(|ϕ⟩⟨ϕ|)), is a foundational problem in quantum information
theory. Universal additivity fails for every q ≥ 1, as established by Werner and Holevo [5] for
q > q∗ ≈ 4.782311, Hayden and Winter [11] for all q > 1, Grudka, Horodecki, and Pankowski [13]
constructively for all q > 2, and Hastings [12] for q = 1 (see also [14, 15, 16]). On the positive
side, additivity holds for broad channel families, including identity channels [2], all qubit channels
at q = 2 [3], unital qubit channels for all q ≥ 1 [4], depolarizing channels for all q ≥ 1 [7],
entanglement-breaking channels (q = 1 by Shor [6] and all q ≥ 1 by King [8]), and Werner-Holevo
channels paired with arbitrary channels at q = 2 [9].
In [1], Roga, Życzkowski, and Fannes (listed as Roga, Fannes, and Życzkowski on arXiv)
analyzed additivity through the interplay between Sqmin (Φ) and the map entropy, defined as the
entropy of the normalized Choi-Jamiołkowski state

Sqmap (Φ) := Sq J(Φ) ,


+
J(Φ) := (Φ ⊗ idn ) |Φ+
n ⟩⟨Φn | ,

(2)


n
n
n
map is always additive and depolarizing
√1
where |Φ+
n ⟩ := n
i=1 |i⟩ ⊗ |i⟩ ∈ C ⊗ C . Because Sq
channels minimize S2map at fixed S2min , they showed in Section 4 of [1] that no maximally
entangled input state can violate Rényi-2 additivity whenever two channels Φ1 , Φ2 on Mn (C)
(n ≥ 2) lie in the symmetric region Rn defined by

P

1−

n2 + 1 −S map (Φ1 )
−S2map (Φ1 )−S2map (Φ2 )
−S2map (Φ2 )
2
e
−
e
≤
e
,
n2

(3)

which contains the inner linear wedge Wn of pairs satisfying
S2map (Φ2 ) ≤ αn S2map (Φ1 ),

1
n2 (n2 + 2)
αn :=
log 2 2
2 log n
n (n + 1) + 1

!

(n ≥ 2).

(4)

Motivated by this exclusion of maximally entangled witnesses, [1] advanced three closely related
proposals (not numbered as formal conjectures in the original text, and carefully distinguished
here by their exact scope in [1]):
(P1) Near-unitary additivity ([1], Abstract): For any finite-dimensional channel Φ1 , there
exists a class (meaningfully, an open neighborhood, rather than merely a set of pure-output
channels) of channels Φ2 sufficiently close to a unitary map such that minimal output
entropy additivity holds for Φ1 ⊗ Φ2 . Note that the Abstract of [1] does not restrict the
Rényi order; in this paper we resolve the full neighborhood statement for Rényi order
q = 2 unconditionally in all dimensions.
2


(P2) Rényi-2 region Rn and wedge additivity ([1], Section 4, Implications on minimal
output entropy): For every n ≥ 2 and every pair of channels (Φ1 , Φ2 ) on Mn (C) belonging
to Rn in (3) (in particular, every pair on the inner linear wedge Wn ⊂ Rn of (4)), additivity
S2min (Φ1 ⊗ Φ2 ) = S2min (Φ1 ) + S2min (Φ2 ) holds over all pure bipartite inputs, not merely
maximally entangled ones.
(P3) Map-entropy-ratio heuristic ([1], Section 1 and Section 6, Conclusions): In Section 6, [1] explicitly noted that their Rényi-2 boundary argument does not transfer directly
to von Neumann entropy, yet informally conjectured that for channels on Mn (C) with
S1map (Φ1 ) ≫ S1map (Φ2 ), additivity S1min (Φ1 ⊗ Φ2 ) = S1min (Φ1 ) + S1min (Φ2 ) holds. We
examine the precise mathematical generalization of this heuristic to every Rényi order
q ∈ [1, ∞]: does a dimension-independent small ratio Sqmap (Φ2 )/Sqmap (Φ1 ) ≤ c, or a
vanishing ratio Sqmap (Φ2 )/Sqmap (Φ1 ) → 0 as n → ∞, guarantee additivity?
Our main contributions resolve all three questions sharply:
• Off-diagonal purity contraction and dimension-free near-isometry Rényi-2 additivity (Theorems 1 and 2): We introduce the spectral invariant γ(Φ1 ) ∈ [0, 1], characterize
γ(Φ1 ) = 0 completely by isometric tensor factorization on a two-dimensional subspace, and
prove a dimension-free near-isometry additivity ball of radius γ(Φ1 )/16 whenever γ(Φ1 ) > 0.
This gives a constant-radius neighborhood independent of input and output dimensions
whenever γ(Φ1 ) = Ω(1).
• Unconditional all-dimension Rényi-2 resolution of (P1) and (P2) (Theorem 3):
Via a complementary-channel perturbation theorem requiring only dominant Kraus deficit
t = Tr(I − K0† K0 ) ≤ 1/7 (with zero gap hypothesis on Φ1 ), we prove both an unconditional
near-isometry radius 2/(7d1 ) for every channel Φ1 (covering all zero-gap channels with
γ(Φ1 ) = 0 and ν2 (Φ1 ) < 1) and full unconditional Rényi-2 additivity across the entire
symmetric region Rn , and hence on its inner linear wedge Wn ⊂ Rn of (4), for every integer
n ≥ 2.
• Refutation of dimension-independent and asymptotic map-entropy-ratio additivity for all q ∈ [1, ∞] (Theorem 4): Using rectangular-to-square embedding and padded tene (n) , Φ
e (n) ) on Mn (C) (for
sor lifting, we prove that for every q ∈ [1, ∞] there exist channels (Φ
1
2
e (n) )/S map (Φ
e (n) ) =
all n ≥ d) maintaining a constant additivity deficit ∆q > 0 while Sqmap (Φ
q
2
1
Θ(1/ log n) → 0. This contrasts sharply with the O(1/(n2 log n)) slope αn of the inner wedge
Wn ⊂ Rn : on either branch of Rn , the channel with the smaller map entropy is forced into a
vanishing neighborhood of U (n), and every pair in Rn is unconditionally additive at q = 2.

1.1

Notation and Conventions

Let Md (C) denote the algebra of d × d complex matrices, Dd (X) := Tr(X) Idd the completely
depolarizing channel, and idd the identity channel. A quantum channel Φ : Md (C) → Md′ (C)
is a completely positive trace-preserving (CPTP) linear map. We denote Schatten p-norms by
∥X∥p := (Tr |X|p )1/p (p ∈ [1, ∞]), and the diamond norm of a linear map E : Md (C) → Md′ (C)
by
∥E∥⋄ := sup sup ∥(E ⊗ idm )(Z)∥1 .
m≥1 ∥Z∥1 ≤1

We adopt the moment convention for maximal output Rényi quantities: for finite q ∈ (1, ∞),
min (Φ)

νq (Φ) := max Tr Φ(|ϕ⟩⟨ϕ|)q = e−(q−1)Sq


∥ϕ∥=1

3

,


so that νq (Φ) = ∥Φ∥q1→q (differing by the exponent q from the induced 1 → q norm convention);
min
in particular, ν2 (Φ) = max∥ϕ∥=1 ∥Φ(|ϕ⟩⟨ϕ|)∥22 = e−S2 (Φ) ∈ [1/d′ , 1]. At the endpoint q = ∞,
we define
min
ν∞ (Φ) := max Φ(|ϕ⟩⟨ϕ|) ∞ = e−S∞ (Φ) .
∥ϕ∥=1

All logarithms are natural (log = ln), with the convention 0 log 0 = 0.

2

Off-Diagonal Purity Contraction and Rigidity

Lemma 1 (Block PSD Hilbert-Schmidt Inequality and Equality Rigidity). Let M =

A B
B† C

!

∈

M2m (C) be positive semidefinite, with A, B, C ∈ Mm (C). Then:
(a) ∥B∥22 ≤ ∥A∥2 ∥C∥2 .
(b) If Tr(A) = Tr(C) = 1 and ∥B∥22 = ∥A∥2 ∥C∥2 , then there exists a partial isometry
K : supp(C) → supp(A) (satisfying KK † = Psupp(A) and K † K = Psupp(C) ) such that
C = K † AK and B = AK.
Proof. (a) Since M ≥ 0, evaluating ⟨(tx, y), M (tx, y)⟩ ≥ 0 for all x, y ∈ Cm and t ∈ C yields
|⟨x, By⟩|2 ≤ ⟨x, Ax⟩⟨y, Cy⟩. Hence ker(C) ⊆ ker(B) and ran(B) ⊆ supp(A). Writing A−1/2 for
the Moore-Penrose pseudoinverse of A1/2 on supp(A), the linear map K0 (C 1/2 y) := A−1/2 By is
contractive on supp(C). Extending K0 by zero on ker(C) produces K ∈ Mm (C) with ∥K∥∞ ≤ 1,
ker(K) ⊇ ker(C), ran(K) ⊆ supp(A), and B = A1/2 KC 1/2 .

† A1/2 . Because 0 ≤ KK † ≤ I , we have 0 ≤ X ≤ A, so Tr X(A−X) ≥ 0
Set X := A1/2 KK
m

and Tr (A − X)A ≥ 0, yielding
∥K † AK∥22 = Tr K † AKK † AK = Tr(X 2 ) ≤ Tr(XA) ≤ Tr(A2 ) = ∥A∥22 .


(5)

By the Hilbert-Schmidt Cauchy-Schwarz inequality,
∥B∥22 = Tr(B † B) = Tr C 1/2 K † AKC 1/2 = Tr (K † AK)C ≤ ∥K † AK∥2 ∥C∥2 ≤ ∥A∥2 ∥C∥2 . (6)


(b) Suppose
equality holds in (6) with Tr(A) = Tr(C) = 1 (so A, C ̸= 0). Equality in (5) gives

Tr (A − X)A = 0. Since A − X ≥ 0 and A ≥ 0, we obtain A1/2 (A − X)A1/2 = 0, hence X = A
on supp(A) and X = 0 = A on ker(A). Thus A1/2 (Im − KK † )A1/2 = 0, forcing KK † = Psupp(A) .
Equality in Cauchy-Schwarz in (6) gives C = αK † AK for some α > 0. Taking traces gives
1 = Tr(C) = α Tr(K † AK) = α Tr(AKK † ) = α Tr(A) = α,
so C = K † AK. Because ker(K) ⊇ ker(C) and rank(K) = rank(KK † ) = rank(A) = rank(C), K
is a partial isometry from supp(C) onto supp(A) with K † K = Psupp(C) . Finally, K † A1/2 K ≥ 0
satisfies (K † A1/2 K)2 = K † A1/2 (KK † )A1/2 K = K † AK = C, so C 1/2 = K † A1/2 K and B =
A1/2 KC 1/2 = A1/2 (KK † )A1/2 K = AK.
Definition 1 (Off-Diagonal Purity Contraction Gap). For any quantum channel Φ1 : Md1 (C) →
Md′1 (C) with d1 ≥ 2, define
γ(Φ1 ) :=

inf

|u1 ⟩⊥|u2 ⟩
∥u1 ∥=∥u2 ∥=1

∥Φ1 (|u1 ⟩⟨u2 |)∥22
1−
ν2 (Φ1 )

!

.

(7)

Theorem 1 (Exact Rigidity, Entanglement Contraction, Complete 1 → 2 Bound, Global
Additivity at ν2 = 1, and Canonical Gaps). Let Φ1 : Md1 (C) → Md′1 (C) be a quantum channel
(d1 ≥ 2).
4


(a) Bounds and exact rigidity: γ(Φ1 ) ∈ [0, 1], and γ(Φ1 ) = 0 if and only if there exist a
two-dimensional subspace W ⊆ Cd1 , a density matrix σE on an auxiliary space HE with
2 ) = ν (Φ ), and an isometry V : W ⊗ supp(σ ) ,→ Cd′1 such that
Tr(σE
2
1
E
Φ1 (ρ) = V (ρ ⊗ σE )V †

for all ρ ∈ B(W ).

(8)

In particular, γ(Φ1 ) = 0 forces d′1 ≥ 2 rank(σE ). At the opposite extreme, γ(Φ1 ) = 1 holds
if and only if Φ1 is a constant-output replacement channel Φ1 (X) = Tr(X)σ0 .
(b) Entanglement purity contraction: For every bipartite pure state |χ⟩ on Cd1 ⊗ Cd2
P
P
√
with Schmidt decomposition |χ⟩ = ra=1 pa |ua ⟩|va ⟩ (pa > 0, a pa = 1), writing ∆1 :=
ν2 (Φ1 ) − ∥Φ1 (|u1 ⟩⟨u1 |)∥22 ≥ 0,


2
(Φ1 ⊗ idd2 )(|χ⟩⟨χ|) 2 ≤ ν2 (Φ1 )

1 − γ(Φ1 ) 1 −

r
X

p2a


!

− p21 ∆1 .

(9)

a=1

(c) Complete 1 → 2 norm bound (cf. [10]): For every m ≥ 1 and every operator
Z ∈ B(Cd1 ⊗ Cm ) (not necessarily Hermitian),
(Φ1 ⊗ idm )(Z) 2 ≤

q

ν2 (Φ1 ) ∥Z∥1 .

(10)

(d) Universal monotonicity and global additivity at ν2 (Φ1 ) = 1 (extending [2]): For
every quantum channel Φ2 and every q ∈ [1, ∞],
Sqmin (Φ1 ⊗ Φ2 ) ≥ max Sqmin (Φ1 ), Sqmin (Φ2 ) .


(11)

Consequently, whenever ν2 (Φ1 ) = 1 (equivalently Sqmin (Φ1 ) = 0 for any and hence all
q ∈ [1, ∞]), exact additivity Sqmin (Φ1 ⊗ Φ2 ) = Sqmin (Φ2 ) = Sqmin (Φ1 ) + Sqmin (Φ2 ) holds for
every channel Φ2 and every q ∈ [1, ∞].
(e) Exact closed-form canonical gaps:
(n)

(i) Depolarizing channel Λλ (X) = λX + (1 − λ) Tr(X) Inn (λ ∈ [− n21−1 , 1), n ≥ 2):
(n) 

γ Λλ

=

1 − λ2
.
1 + (n − 1)λ2

(n)

1
(ii) Werner-Holevo channel ΦWH (X) = n−1
(Tr(X)In − X T ) (n ≥ 3):
(n) 

γ ΦWH =

n−2
1
≥ .
n−1
2

(iii) Complete dephasing ∆n (X) = nk=1 |k⟩⟨k|X|k⟩⟨k| and noisy dephasing ∆n,p :=
(1 − p)∆n + pDn (n ≥ 2, p ∈ [0, 1]):
P

1
γ(∆n ) = ,
2

γ(∆n,p ) = 1 −

n(1 − p)2
1
 ≥ .
2
2
2 1 + (n − 1)(1 − p)

r·⃗
σ
(iv) Unital qubit Pauli channel Φ⃗λ I+⃗
= I+(λ1 r1 ,λ22 r2 ,λ3 r3 )·⃗σ (where complete positivity
2
is supplied by the channel hypothesis and axes are ordered so |λ1 | ≤ |λ2 | ≤ |λ3 | ≤ 1):


γ(Φ⃗λ ) =

5

1 − λ22
.
1 + λ23


!

|u1 ⟩⟨u1 | |u1 ⟩⟨u2 |
Proof. (a) For any orthonormal pair |u1 ⟩ ⊥ |u2 ⟩, the block matrix
is positive
|u2 ⟩⟨u1 | |u2 ⟩⟨u2 |
semidefinite. Applying id2 ⊗Φ1 preserves positivity, so Lemma 1(a) yields
∥Φ1 (|u1 ⟩⟨u2 |)∥22 ≤ ∥Φ1 (|u1 ⟩⟨u1 |)∥2 ∥Φ1 (|u2 ⟩⟨u2 |)∥2 ≤ ν2 (Φ1 ),
proving γ(Φ1 ) ∈ [0, 1].
If (8) holds on W = span{|u1 ⟩, |u2 ⟩}, then ∥Φ1 (|u1 ⟩⟨u2 |)∥22 = ∥V (|u1 ⟩⟨u2 | ⊗ σE )V † ∥22 =
∥σE ∥22 = ν2 (Φ1 ), so γ(Φ1 ) = 0.
Conversely, assume γ(Φ1 ) = 0. By compactness of the Stiefel manifold of orthonormal pairs in
Cd1 , the infimum is attained at some |u1 ⟩ ⊥ |u2 ⟩. Put W := span{|u1 ⟩, |u2 ⟩}, A := Φ1 (|u1 ⟩⟨u1 |),
C := Φ1 (|u2 ⟩⟨u2 |), andpB := Φ1 (|u1 ⟩⟨u2 |). Then ν2 (Φ1 ) = ∥B∥22 ≤ ∥A∥2 ∥C∥2 ≤ ν2 (Φ1 ),
forcing ∥A∥2 = ∥C∥2 = ν2 (Φ1 ) and equality in Lemma 1(b), which yields a partial isometry
K : supp(C) → supp(A) with C = K † AK and B = AK.
To establish supp(A) ⊥ supp(C), consider |uθ,ϕ ⟩ := cos θ |u1 ⟩ + eiϕ sin θ |u2 ⟩ ∈ W , whose
image is σ(θ, ϕ) := cos2 θ A + sin2 θ C + cos θ sin θ (e−iϕ B + eiϕ B † ). Averaging Tr(σ(θ, ϕ)2 ) over
ϕ ∈ [0, 2π) eliminates all e±iϕ and e±2iϕ harmonics and gives
1
2π

Z 2π
0

Tr σ(θ, ϕ)2 dϕ = cos4 θ + sin4 θ + 2 cos2 θ sin2 θ ν2 (Φ1 ) + 2 cos2 θ sin2 θ Tr(AC).


Since Tr(σ(θ, ϕ)2 ) ≤ ν2 (Φ1 ) for all (θ, ϕ) and A, C ≥ 0, setting θ = π/4 forces Tr(AC) = 0,
′
hence supp(A) ⊥ supp(C). Let HE := supp(A), σE := A|HE , and define V : W ⊗ HE → Cd1
by V (|u1 ⟩ ⊗ |ψ⟩) := |ψ⟩ and V (|u2 ⟩ ⊗ |ψ⟩) := K † |ψ⟩. Because KK † = Psupp(A) and supp(C) ⊥
supp(A), V is an isometry, and direct evaluation on |ua ⟩⟨ub | (a, b ∈ {1, 2}) verifies (8). In
particular, d′1 ≥ dim(W ⊗ HE ) = 2 rank(σE ).
Finally, γ(Φ1 ) = 1 holds if and only if Φ1 (|u1 ⟩⟨u2 |) = 0 for every orthonormal pair |u1 ⟩ ⊥ |u2 ⟩.
Applying this to the rotated orthonormal pair √12 (|u1 ⟩ ± |u2 ⟩) yields Φ1 (|u1 ⟩⟨u1 | − |u2 ⟩⟨u2 |) = 0,
so Φ1 maps all pure states to a single state σ0 and vanishes on all traceless operators.
P
√
(b) Expanding (Φ1 ⊗ idd2 )(|χ⟩⟨χ|) = ra,b=1 pa pb Φ1 (|ua ⟩⟨ub |) ⊗ |va ⟩⟨vb | and using orthonormality of {|va ⟩} gives
r
X
X
2
2
2
(Φ1 ⊗ idd2 )(|χ⟩⟨χ|) 2 = p1 ∥Φ1 (|u1 ⟩⟨u1 |)∥2 +
p2a ∥Φ1 (|ua ⟩⟨ua |)∥22 +
pa pb ∥Φ1 (|ua ⟩⟨ub |)∥22
a=2
a̸=b
r
X
X
≤ p21 (ν2 (Φ1 ) − ∆1 ) +
p2a ν2 (Φ1 ) +
pa pb (1 − γ(Φ1 ))ν2 (Φ1 )
a=2
a̸=b
!
r


X
2
= ν2 (Φ1 ) 1 − γ(Φ1 ) 1 −
pa
− p21 ∆1 .
a=1

(c) Let Z =

d1
m
sk > 0,
k sk |xk ⟩⟨yk | be the singular value decomposition of Z ∈ B(C ⊗C ) with !

P

∥xk ∥ = ∥yk ∥ = 1, and ∥Z∥1 =

k sk .

P

Applying id2 ⊗Φ1 ⊗ idm to

|xk ⟩⟨xk | |xk ⟩⟨yk |
|yk ⟩⟨xk | |yk ⟩⟨yk |

≥ 0,

Lemma 1(a) and (9) (with γ(Φ1 ), ∆1 ≥ 0) yield
∥(Φ1 ⊗ idm )(|xk ⟩⟨yk |)∥2 ≤

q

∥(Φ1 ⊗ idm )(|xk ⟩⟨xk |)∥2 ∥(Φ1 ⊗ idm )(|yk ⟩⟨yk |)∥2 ≤

q

ν2 (Φ1 ).

Summing via the triangle inequality proves (10). (This reproduces Watrous’s complete 1 → 2
norm stability [10] directly from Lemma 1.)
P
P
(d) Let Φ1 (X) = α Kα XKα† be a Kraus decomposition with α Kα† Kα = Id1 . For any pure
bipartite state |χ⟩AB ∈ Cd1 ⊗ Cd2 , set |ψα ⟩A′ B := (Kα ⊗ Id2 )|χ⟩AB and pα := ∥|ψα ⟩∥2 ≥ 0. Then
P
P
√
†
α pα = ⟨χ|( α Kα Kα ⊗ Id2 )|χ⟩ = 1, and writing |ψ̂α ⟩ := |ψα ⟩/ pα whenever pα > 0,
(Φ1 ⊗ Φ2 )(|χ⟩⟨χ|) =

X
α:pα >0

6

pα (idd′1 ⊗Φ2 ) |ψ̂α ⟩⟨ψ̂α | .


For q = 1, concavity of S1 ; for q ∈ (1, ∞), convexity of ρ 7→ ∥ρ∥qq = Tr(ρq ) (since ∥ · ∥q is a norm
and t 7→ tq is convex and non-decreasing on [0, ∞)); and for q = ∞, convexity of ∥ · ∥∞ each give
Sq (Φ1 ⊗ Φ2 )(|χ⟩⟨χ|) ≥ min Sq (idd′1 ⊗Φ2 )(|ψ̂α ⟩⟨ψ̂α |) .


α:pα >0

′

Let V2 : Cd2 → Cd2 ⊗ HE2 be a Stinespring isometry for Φ2 with complementary channel
Φc2 (Y ) := Trd′2 (V2 Y V2† ). Since (Id′1 ⊗ V2 )|ψ̂α ⟩ is pure, (idd′1 ⊗Φ2 )(|ψ̂α ⟩⟨ψ̂α |) has the same nonzero

spectrum as Φc2 (ρB,α ), where ρB,α := TrA′ (|ψ̂α ⟩⟨ψ̂α |). Applying the same convexity/concavity of
Sq over pure decompositions of ρB,α gives
Sq (idd′1 ⊗Φ2 )(|ψ̂α ⟩⟨ψ̂α |) = Sq Φc2 (ρB,α ) ≥ min Sq Φc2 (|ϕ⟩⟨ϕ|) = Sqmin (Φ2 ).


∥ϕ∥=1

Swapping Φ1 and Φ2 establishes (11). When ν2 (Φ1 ) = 1, Sqmin (Φ1 ) = 0, so Sqmin (Φ2 ) ≤
Sqmin (Φ1 ⊗ Φ2 ) ≤ Sqmin (Φ1 ) + Sqmin (Φ2 ) = Sqmin (Φ2 ).
(n)

(n)

(e) (i) For Λλ , every pure state has output purity ν2 (Λλ ) = (1 + (n − 1)λ2 )/n, while
(n)
1−λ2
nλ2
Λλ (|u1 ⟩⟨u2 |) = λ|u1 ⟩⟨u2 | for |u1 ⟩ ⊥ |u2 ⟩, giving γ = 1 − 1+(n−1)λ
2 = 1+(n−1)λ2 .
(n)

1
1
(ii) For ΦWH (n ≥ 3), every pure state outputs n−1
(In − |ū1 ⟩⟨ū1 |) of purity n−1
= ν2 , while
(n)

1
n−2
1
1
1
|ū2 ⟩⟨ū1 | has squared norm (n−1)
ΦWH (|u1 ⟩⟨u2 |) = − n−1
2 , yielding γ = 1 − n−1 = n−1 ≥ 2 .
(iii) For ∆n , ν2 (∆n ) = 1. Given |u1 ⟩ ⊥ |u2 ⟩, put xk := |⟨k|u1 ⟩|2 and yk := |⟨k|u2 ⟩|2 . Since
P := |u1 ⟩⟨u1 | + |u2 ⟩⟨u2 | ≤ In , we have xk + yk = ⟨k|P |k⟩ ≤ 1 for every k, and therefore by
AM-GM,

∥∆n (|u1 ⟩⟨u2 |)∥22 =

n
X

x k yk ≤

k=1

n
n
1X
1X
1
(xk + yk )2 ≤
(xk + yk ) = ,
4 k=1
4 k=1
2

with equality at |u1,2 ⟩ = √12 (|1⟩ ± |2⟩). Thus γ(∆n ) = 1/2. For ∆n,p = (1 − p)∆n + pDn ,
2
2
ν2 (∆n,p ) = (1 − p + np )2 + (n − 1) np 2 = 1+(n−1)(1−p)
(attained at |k⟩), while ∆n,p (|u1 ⟩⟨u2 |) =
n
(1−p)2
(1 − p)∆n (|u1 ⟩⟨u2 |) has maximum squared norm
, yielding the stated formula (≥ 1/2
2
2
2
because n(1 − p) ≤ 1 + (n − 1)(1 − p) ).
1+λ2

(iv) For Φ⃗λ , ν2 (Φ⃗λ ) = max∥⃗r∥=1 12 (1 + j λ2j rj2 ) = 2 3 . For any orthonormal |u1 ⟩ ⊥ |u2 ⟩
in C2 , writing |u1 ⟩⟨u2 | = 12 (⃗a + i⃗b) · ⃗σ with {⃗a, ⃗b, ⃗r} an orthonormal basis of R3 (where ⃗r is the
Bloch vector of |u1 ⟩⟨u1 |) yields
P

∥Φ⃗λ (|u1 ⟩⟨u2 |)∥22 =


1
1
λ2 + λ23
∥Λ⃗a∥2 + ∥Λ⃗b∥2 = λ21 + λ22 + λ23 − ∥Λ⃗r∥2 ≤ 2
,
2
2
2
λ2 +λ2

1−λ2

3

3

2
3
2
with equality at ⃗r = (1, 0, 0). Hence γ(Φ⃗λ ) = 1 − 1+λ
2 = 1+λ2 .

3

Dimension-Free Near-Isometry Rényi-2 Additivity

Lemma 2 (Sphere-Gradient Estimate). Let Φ1 : Md1 (C) → Md′1 (C) be a quantum channel, let
|u1 ⟩ ∈ Cd1 be a unit vector, and let |w⟩ ∈ Cd1 be any vector orthogonal to |u1 ⟩ (possibly zero).
Put σ11 := Φ1 (|u1 ⟩⟨u1 |) and ∆1 := ν2 (Φ1 ) − ∥σ11 ∥22 ≥ 0. Then
√
q

5
(12)
Tr σ11 Φ1 (|u1 ⟩⟨w|) ≤
∥w∥ ν2 (Φ1 ) ∆1 .
2
Proof. If |w⟩ = 0, both sides vanish. Otherwise, by homogeneity we may rescale so ∥w∥ = 1,
and multiplying |w⟩ by a phase eiα , we may assume g := Tr(σ11 Φ1 (|u1 ⟩⟨w|)) ≥ 0. For θ ∈ R,
set |uθ ⟩ := cos θ |u1 ⟩ + sin θ |w⟩, A := σ11 , C := Φ1 (|w⟩⟨w|), B := Φ1 (|u1 ⟩⟨w|), and
σ(θ) := Φ1 (|uθ ⟩⟨uθ |) =

A+C
A−C
B + B†
+
cos(2θ) +
sin(2θ).
2
2
2
7


Define f (θ) := Tr(σ(θ)2 ) ≤ ν2 (Φ1 ). Direct differentiation yields f (0) = ν2 (Φ1 ) − ∆1 , f ′ (0) =
2 Tr(A(B + B † )) = 4g, and
f ′′ (θ) = 2∥σ ′ (θ)∥22 + 2 Tr σ(θ)σ ′′ (θ) ≥ 2 Tr σ(θ)σ ′′ (θ) ,


†

where σ ′′ (θ) = −4 X1 cos(2θ) + X2 sin(2θ) with X1 := A−C
and X2 := B+B
2
2 . Since A, C ≥ 0
1
2
2
2
implies Tr(AC) ≥ 0, we have ∥X1 ∥2 = 4 (∥A∥2 + ∥C∥2 − 2 Tr(AC)) ≤ 12 ν2 (Φ1 ), while Lemma 1(a)
gives ∥X2 ∥22 ≤ ∥B∥22 ≤ ∥A∥2 ∥C∥2 ≤ ν2 (Φ1 ). By Cauchy-Schwarz,


q
3
ν2 (Φ1 ) = 2 6 ν2 (Φ1 ).
2
√
p
Combining this with ∥σ(θ)∥2 ≤ ν2 (Φ1 ) gives f ′′ (θ) ≥ −4 6 ν2 (Φ1 ) > −10 ν2 (Φ1 ) (as 96 < 100)
for all θ ∈ R. By Taylor’s theorem, for every θ ∈ R,
r

q

∥σ ′′ (θ)∥2 ≤ 4 ∥X1 ∥22 + ∥X2 ∥22 ≤ 4

ν2 (Φ1 ) ≥ f (θ) ≥ ν2 (Φ1 ) − ∆1 + 4gθ − 5ν2 (Φ1 )θ2 ,
so the quadratic 5ν2 (Φ1 )θ2 − 4gθ + ∆1 is everywhere nonnegative. Its discriminant satisfies
16g 2 − 20ν2 (Φ1 )∆1 ≤ 0, which yields (12).
Theorem 2 (Dimension-Free Near-Isometry Rényi-2 Additivity). Let Φ1 : Md1 (C) → Md′1 (C)
be a quantum channel (d1 ≥ 2) with γ := γ(Φ1 ) > 0. Then for every finite-dimensional quantum
channel Φ2 : Md2 (C) → Md′2 (C) with d′2 ≥ d2 satisfying
inf

′
U :Cd2 →Cd2
U † U =Id2

∥Φ2 − U ∥⋄ ≤

γ
,
16

U(Y ) := U Y U † ,

(13)

exact Rényi-2 minimal output entropy additivity holds:
S2min (Φ1 ⊗ Φ2 ) = S2min (Φ1 ) + S2min (Φ2 ).

(14)

Remark 1 (Choice of Radius Constant). The denominator 16 in (13) is chosen for clean binary
arithmetic; as the proof below shows, any denominator c ≥ 13 (for example γ/13, where
1
3
3
1
14
49
13 + 169 < 4 and 13 + 169 < 2 ) already keeps every damping margin strictly positive. Crucially,
the radius γ(Φ1 )/16 depends only on γ(Φ1 ) and not on d1 , d′1 , d2 , d′2 . When d′2 < d2 , no isometry
′
U : Cd2 → Cd2 exists, so the hypothesis d′2 ≥ d2 is necessary for the infimum in (13) to be
nonempty.
′

Proof. Set ν1 := ν2 (Φ1 ) > 0. By compactness of the Stiefel manifold of isometries U : Cd2 → Cd2
(d′2 ≥ d2 ), choose an isometry U achieving ϵ := ∥E∥⋄ ≤ γ/16, where E := Φ2 − U is Hermitianpreserving and trace-annihilating. Note ϵ ≤ γ/16 ≤ 1/16.
For any unit vector |v⟩ ∈ Cd2 , put τ := Φ2 (|v⟩⟨v|), ρ := U |v⟩⟨v|U † , and η := τ − ρ = E(|v⟩⟨v|).
Because η is traceless Hermitian with ∥η∥1 ≤ ϵ, its Jordan decomposition η = η+ − η− satisfies
Tr(η+ ) = Tr(η− ) = 12 ∥η∥1 ≤ 2ϵ , hence ∥η∥∞ ≤ 2ϵ . Therefore

ϵ
1 − ⟨U v|τ |U v⟩ = Tr ρ(η− − η+ ) ≤ Tr(η− ) ≤ ,
2

so the largest eigenvalue of τ satisfies µ1 (τ ) ≥ 1 − 2ϵ , giving


∥τ ∥22 ≥ µ1 (τ )2 ≥ 1 −

ϵ 2
≥ 1 − ϵ,
2

hence 1 − ∥τ ∥22 ≤ ϵ and ν2 (Φ2 ) ≥ 1 − ϵ.

(15)

P
√
Let |χ⟩ = ra=1 pa |ua ⟩|va ⟩ ∈ Cd1 ⊗ Cd2 be an arbitrary pure bipartite state in Schmidt form
P
with p1 ≥ p2 ≥ · · · ≥ pr > 0 and ra=1 pa = 1. Set δ := 1 − p1 ∈ [0, 1), Ω := (Φ1 ⊗ Φ2 )(|χ⟩⟨χ|),
Ω0 := (Φ1 ⊗ U)(|χ⟩⟨χ|), and E := (Φ1 ⊗ E)(|χ⟩⟨χ|), so Ω = Ω0 + E. We show ∥Ω∥22 ≤ ν1 ν2 (Φ2 ).

8


Case 2 (δ > 1/4). Because pa ≤ p1 for all a, 1− ra=1 p2a ≥ 1−p1 ra=1 pa = δ > 1/4. Since U is

isometric, Theorem 1(b) yields ∥Ω0 ∥22 ≤ ν1 (1 − γ/4). Writing E = (Φ1 ⊗ idd′2 ) (idd1 ⊗E)(|χ⟩⟨χ|) ,
√
√
√
Theorem 1(c) yields ∥E∥2 ≤ ν1 ∥(idd1 ⊗E)(|χ⟩⟨χ|)∥1 ≤ ϵ ν1 . Using ∥Ω0 ∥2 ≤ ν1 and (15),
P

P

∥Ω∥22 − ν1 ν2 (Φ2 ) = ∥Ω0 ∥22 + 2 Re Tr(Ω0 E) + ∥E∥22 − ν1 ν2 (Φ2 )
 γ


γ
≤ ν1 1 − + 2ϵ + ϵ2 − ν1 (1 − ϵ) = ν1 − + 3ϵ + ϵ2 .
4
4
Since ϵ ≤ γ/16 and γ ≤ 1, we have ϵ2 ≤ γ/256 and thus
−

 64
15
γ
48
1 
γ=−
+ 3ϵ + ϵ2 ≤ −
+
+
γ < 0.
4
256 256 256
256

Case 1 (δ ≤ 1/4, so p1 ≥ 3/4). If δ = 0, then |χ⟩ is a product state and ∥Ω∥22 ≤ ν1 ν2 (Φ2 )
P
√
trivially. Assume 0 < δ ≤ 1/4. Put |χ1 ⟩ := |u1 ⟩|v1 ⟩ and |χ⊥ ⟩ := √1δ ra=2 pa |ua ⟩|va ⟩, so
√
√
|χ⊥ ⟩ ⊥ |χ1 ⟩ is a unit vector and |χ⟩ = p1 |χ1 ⟩ + δ|χ⊥ ⟩. Decompose |χ⟩⟨χ| = p1 |χ1 ⟩⟨χ1 | + R,
where in the orthonormal basis {|χ1 ⟩, |χ⊥ ⟩},
√0
p1 δ

R=
The eigenvalues of R are 21 δ ±

√

√

!

p1 δ
.
δ

4δ − 3δ 2 , of opposite signs, so its exact trace norm is


√
4δ − 3δ 2 ≤ 2 δ.
(16)

√
Split R = Rcross + Rtail , with Rcross := p1 δ |χ1 ⟩⟨χ⊥ | + |χ⊥ ⟩⟨χ1 | and Rtail := δ|χ⊥ ⟩⟨χ⊥ |.
Define σab := Φ1 (|ua ⟩⟨ub |), ∆1 := ν1 − ∥σ11 ∥22 ≥ 0, ρ1 := U |v1 ⟩⟨v1 |U † , τ11 := Φ2 (|v1 ⟩⟨v1 |),
η1 := τ11 − ρ1 = E(|v1 ⟩⟨v1 |), and t1 := 1 − ∥τ11 ∥22 ∈ [0, ϵ] by (15). Set
∥R∥1 =

Ω0,1 := p1 σ11 ⊗ ρ1 ,

p

Ω0,R := (Φ1 ⊗ U)(R),

E1 := p1 σ11 ⊗ η1 ,

ER := (Φ1 ⊗ E)(R),

so Ω0 = Ω0,1 + Ω0,R , E = E1 + ER , and Ω0,1 + E1 = p1 σ11 ⊗ τ11 . Note the exact identity
2 Re Tr(Ω0,1 E1 )+∥E1 ∥22 = p21 ∥σ11 ∥22 2 Tr(ρ1 η1 )+∥η1 ∥22 = p21 ∥σ11 ∥22 ∥τ11 ∥22 −1 = −p21 (ν1 −∆1 )t1 .


Expanding ∥Ω∥22 = ∥(Ω0 + E1 ) + ER ∥22 yields the exact six-term identity
∥Ω∥22 = ∥Ω0 ∥22 −p21 (ν1 − ∆1 )t1 + 2 Re Tr(Ω0,R E1 ) + 2 Re Tr (Ω0,1 + E1 )ER
| {z } |

{z

(I)

}

(II)

|

{z

(III)

}

|

{z

}

(IV)

+ 2 Re Tr(Ω0,R ER ) + ∥ER ∥22 .
|

{z

}

(V)


(17)

| {z }
(VI)

Term (I). Since ra=2 p2a ≤ ( ra=2 pa )2 = δ 2 , we have 1 − ra=1 p2a ≥ 1 − (1 − δ)2 − δ 2 =
2δ(1 − δ) ≥ 23 δ for δ ≤ 1/4. Theorem 1(b) gives (I) ≤ ν1 1 − 23 γδ − p21 ∆1 .
Term (II) combined with the target ν1 ν2 (Φ2 ). Since ν2 (Φ2 ) ≥ ∥τ11 ∥22 = 1 − t1 , 1 − p21 =
δ(2 − δ) ≤ 2δ, p21 ≤ 1, and t1 ≤ ϵ,
P

P

P

ν1 + (II) − ν1 ν2 (Φ2 ) ≤ ν1 − p21 (ν1 − ∆1 )t1 − ν1 (1 − t1 ) = (1 − p21 )ν1 t1 + p21 ∆1 t1 ≤ 2ϵδν1 + ϵ∆1 .
Term (III). Split Ω0,R = (Φ1 ⊗ U)(Rcross ) + (Φ1 ⊗ U)(Rtail ). For the cross part,
3/2

2 Re Tr (Φ1 ⊗ U)(Rcross ) E1 = 4p1 Re Tr σ11 Φ1 (|u1 ⟩⟨w̃|) ,


9


where |w̃⟩ :=
ϵ/2,

Pr

a=2

√

pa ⟨U va |η1 |U v1 ⟩ |ua ⟩ ⊥ |u1 ⟩. Using orthonormality of {|ua ⟩} and ∥η1 ∥∞ ≤
∥|w̃⟩∥2 =

r
X

pa |⟨U va |η1 |U v1 ⟩|2 ≤ δ∥η1 ∥2∞ ≤

a=2

ϵ2 δ
,
4

√ √
3/2
so Lemma 2 (valid also if |w̃⟩ = 0) gives 4p1 | Re Tr(σ11 Φ1 (|u1 ⟩⟨w̃|))| ≤ 5 ϵ ν1 ∆1 δ. For the
√
√
tail part, Cauchy-Schwarz with ∥σ11 ⊗ η1 ∥2 ≤ ϵ ν1 and ∥(Φ1 ⊗ U)(δ|χ⊥ ⟩⟨χ⊥ |)∥2 ≤ δ ν1 yields
at most 2ϵδν1 .
Term (IV). Split ER = (Φ1 ⊗ E)(Rcross ) + (Φ1 ⊗ E)(Rtail ). For the cross part,
3/2

2 Re Tr (Ω0,1 + E1 )(Φ1 ⊗ E)(Rcross ) = 4p1 Re Tr σ11 Φ1 (|u1 ⟩⟨ŵ|) ,


Pr √
where |ŵ⟩ :=
≤ 1
a=2 pa ca |ua ⟩ ⊥ |u1 ⟩ and ca := Tr τ11 E(|v1 ⟩⟨va |) . Since ∥τ11 ∥
√∞
and ∥|v1 ⟩⟨va |∥1 = 1, Hölder’s inequality
√ gives
√ |ca | ≤ ∥E∥⋄ = ϵ, hence ∥|ŵ⟩∥ ≤ ϵ δ. By
Lemma 2, this cross term is at most 2 5 ϵ ν1 ∆1 δ. For the tail part, Theorem 1(c) yields
√
∥(Φ1 ⊗ E)(δ|χ⊥ ⟩⟨χ⊥ |)∥2 ≤ δϵ ν1 , giving at most 2ϵδν1 .
√
√
Terms (V) and (VI). By Theorem 1(c) and (16), ∥Ω0,R ∥2 ≤ 2 δν1 and ∥ER ∥2 ≤ 2ϵ δν1 , so
|(V)| ≤ 8ϵδν1 and (VI) ≤ 4ϵ2 δν1 .
√ √
Combining all six terms. Applying AM-GM to 3 5 ϵ ν1 ∆1 δ ≤ 14 ∆1 + 45ϵ2 δν1 and summing
all bounds into (17) gives


∥Ω∥22 − ν1 ν2 (Φ2 ) ≤ − p21 − ϵ −

3

1
111
1
∆1 − γ − 14ϵ − 49ϵ2 δν1 ≤ − ∆1 −
γδν1 ≤ 0.
4
2
4
256

Product states achieve equality, completing the proof.
Corollary 1 (Low-Output-Dimension Channels (d′1 ≤ 3) and Factorized Channels).
(a) Let Φ1 : Md1 (C) → Md′1 (C) be any quantum channel with d1 ≥ 2 and d′1 ≤ 3. Then either
ν2 (Φ1 ) = 1 (globally additive with every Φ2 for all q ∈ [1, ∞] by Theorem 1(d)), or else
γ(Φ1 ) > 0, in which case Theorem 2 gives a dimension-free Rényi-2 additivity ball of radius
γ(Φ1 )/16. (For d1 = d′1 = 2, Rényi-2 additivity with an arbitrary partner Φ2 was already
established by King [3]; the new content here is the general non-unital qutrit output case
d′1 = 3 and rectangular channels with d′1 ≤ 3.)
(b) If Φ1 = idk ⊗Ψ1 (k ≥ 1) where Ψ1 has γ(Ψ1 ) > 0, then even though γ(Φ1 ) = 0 whenever
k ≥ 2, Rényi-2 additivity holds for every Φ2 (d′2 ≥ d2 ) with inf U isom ∥Φ2 −U∥⋄ ≤ γ(Ψ1 )/16.
Proof. (a) If γ(Φ1 ) = 0, Theorem 1(a) forces 2 rank(σE ) ≤ d′1 ≤ 3, hence rank(σE ) = 1 and
2 ) = 1. (b) When k ≥ 2, choosing an optimal pure input |ϕ⟩ of Ψ and
ν2 (Φ1 ) = Tr(σE
1
orthogonal unit vectors |e1 ⟩ ⊥ |e2 ⟩ in Ck yields ∥(idk ⊗Ψ1 )(|e1 , ϕ⟩⟨e2 , ϕ|)∥22 = ∥Ψ1 (|ϕ⟩⟨ϕ|)∥22 =
ν2 (Ψ1 ) = ν2 (Φ1 ), so γ(Φ1 ) = 0. Nevertheless, Theorem 1(d) removes idk : S2min (idk ⊗Ψ1 ⊗ Φ2 ) =
S2min (Ψ1 ⊗ Φ2 ) and S2min (idk ⊗Ψ1 ) = S2min (Ψ1 ), so Theorem 2 applied to (Ψ1 , Φ2 ) yields the
conclusion.

4

Unconditional All-Dimension Rényi-2 Resolution of the RFZ
Region Rn and Near-Isometry Neighborhoods

Theorem 2 leaves uncovered channels with γ(Φ1 ) = 0 and ν2 (Φ1 ) < 1 that do not globally factorize
as idk ⊗Ψ1 (for example, in prime dimension n = 5, Φ(X) = V (P XP ⊗ I22 )V † + Tr((I − P )X) I55
where P projects onto a two-dimensional subspace W and V : W ⊗ C2 ,→ C5 is an isometry,
which satisfies ν2 (Φ) = 1/2 and γ(Φ) = 0). In this section we close this gap completely via
a complementary-channel argument that requires no spectral-gap assumption on Φ1 , thereby
proving unconditional Rényi-2 additivity across the entire symmetric region Rn for every integer
10


n ≥ 2, as well as an unconditional near-isometry neighborhood of radius 2/(7d1 ) for every
channel Φ1 .
Lemma 3 (Hermitian-Preserving Diamond Norm and Pure-State Trace Distance).
(a) For any Hermitian-preserving linear map E : Mn (C) → Mn (C),
∥E∥⋄ = sup

sup

m≥1 ∥|χ⟩∥=1

(E ⊗ idm )(|χ⟩⟨χ|) 1 .

(b) For any density matrix σ and any pure state |ψ⟩⟨ψ| with F 2 := ⟨ψ|σ|ψ⟩,
p

σ − |ψ⟩⟨ψ| 1 ≤ 2 1 − F 2 .
Proof. (a) For any Z ∈ B(Cn ⊗ Cm ) with ∥Z∥1 ≤ 1, the Hermitian dilation Ze := 12

0 Z
Z† 0

!

on

e 1 = ∥(E ⊗ idm )(Z)∥1 . Expanding
e 1 = ∥Z∥1 ≤ 1 and ∥(E ⊗ id2m )(Z)∥
Cn ⊗ (Cm ⊕ Cm ) has ∥Z∥
P
P
e
Z = k µk |χk ⟩⟨χk | with k |µk | ≤ 1 and applying the triangle inequality gives the upper bound;
the reverse bound is immediate because pure projectors have trace norm 1.
(b) Let |Ψσ ⟩ ∈ H ⊗ H′ purify σ. If F = 0, the bound is ∥σ − |ψ⟩⟨ψ|∥1 ≤ 2. If F > 0, define
the unit vector |e⟩ := F −1 (⟨ψ| ⊗ IH′ )|Ψσ ⟩ ∈ H′ , so ⟨Ψσ |(|ψ⟩ ⊗ |e⟩) = F . Contractivity of the
trace norm under partial trace over H′ gives
p

∥σ − |ψ⟩⟨ψ|∥1 ≤ |Ψσ ⟩⟨Ψσ | − |ψ, e⟩⟨ψ, e| 1 = 2 1 − F 2 ,
since |a⟩⟨a| − |b⟩⟨b| is Hermitian of rank at most two with nonzero eigenvalues ± 1 − |⟨a|b⟩|2
when F < 1 (and vanishes when F = 1).
p

Theorem 3 (Unconditional Complementary-Channel Additivity, All-Dimension Resolution of
Rn , and Choi-to-Diamond Bridge).
(a) Unconditional t ≤ 1/7 complementary-channel criterion: Let Φ : Md1 (C) →
Md′1 (C) and Ψ : Md2 (C) → Md′2 (C) be arbitrary finite-dimensional quantum channels.
2 −1
Suppose Ψ admits a Kraus representation {Kj }rj=0
satisfying

1
t := Tr Id2 − K0† K0 ≤ .
7

(18)

Then exact Rényi-2 additivity holds with no gap assumption on Φ:
S2min (Φ ⊗ Ψ) = S2min (Φ) + S2min (Ψ).

(19)

(b) Unconditional near-isometry neighborhood for every finite-dimensional channel:
For every quantum channel Φ1 : Md1 (C) → Md′1 (C) (including channels with γ(Φ1 ) = 0)
and every quantum channel Φ2 : Md2 (C) → Md′2 (C) (d′2 ≥ d2 ) satisfying
inf

′
U :Cd2 →Cd2
†
U U =Id2

∥Φ2 − U ∥⋄ ≤

2
,
7d1

exact Rényi-2 additivity S2min (Φ1 ⊗ Φ2 ) = S2min (Φ1 ) + S2min (Φ2 ) holds.

11

(20)


(c) Unconditional resolution of the entire symmetric RFZ region Rn and inner
wedge for all n ≥ 2: Let n ≥ 2 and let Φ1 , Φ2 : Mn (C) → Mn (C) be any two quantum
map
channels, with xi := e−S2 (Φi ) ∈ [1/n2 , 1]. On the ordered branch x1 ≤ x2 , (Φ1 , Φ2 ) ∈ Rn
holds if and only if
η2 := 1 − x2 ≤ η∗ (n, x1 ) :=

n2 − 1
1
1 − x1
≤
η
(n)
:=
< 2.
max
n2 + 1 + n2 x1
n2 (n2 + 2)
n

(21)

Moreover, the boundary s 7→ f (s) := − log 1 − η∗ (n, e−s ) is concave on [0, 2 log n], so the
inner linear wedge Wn of (4) is contained in the ordered branch of Rn (that is, Wn ⊂ Rn ,
and not conversely). For every integer n ≥ 2 and every pair (Φ1 , Φ2 ) ∈ Rn (on either
symmetric branch), the smaller-map-entropy channel satisfies


t ≤ tmax (n) := n

1−

1 − 2ηmax (n)
1
< ,
2
7

p

(22)

and therefore exact Rényi-2 additivity S2min (Φ1 ⊗ Φ2 ) = S2min (Φ1 ) + S2min (Φ2 ) holds unconditionally across all of Rn for every n ≥ 2.
(d) Companion Choi-to-diamond bridge for Theorem 2: For any square channel
map
Φ2 : Mn (C) → Mn (C) with η := 1 − e−S2 (Φ2 ) ≤ 1/2,
s

inf

U ∈U (n)

∥Φ2 − U ∥⋄ ≤ 2 n

1−

√

1 − 2η
√
≤ 2 nη.
2

(23)

In particular, the dimension-free
p perturbation bound of Theorem 2 alone independently
certifies Rn whenever γ(Φ1 ) ≥ 512/n (under which the reverse branch x2 ≤ x1 of Rn is
(n)
empty), with exact criterion thresholds n ≥ 512 (γ = 1), n ≥ 514 (γ = n−2
n−1 , as for ΦWH ),
and n ≥ 2048 (γ = 1/2).
Proof. (a) Let A := Φc and B := Ψc be the complementary channels of Φ and Ψ associated
with their Kraus representations (with B(Y )jk := Tr(Kj Y Kk† ) for 0 ≤ j, k ≤ r2 − 1). Because a
channel and its complement produce outputs with identical nonzero spectra on every pure input,
ν2 (A) = ν2 (Φ), ν2 (B) = ν2 (Ψ), and ν2 (A ⊗ B) = ν2 (Φ ⊗ Ψ).
Fix any pure bipartite state ω = |χ⟩⟨χ| on Cd1 ⊗Cd2 with reduced density matrices ρ = Tr2 (ω)
and σ = Tr1 (ω). Put
a := A(ρ),

b := B(σ),

ν := ν2 (A),

α := ν − ∥a∥22 ≥ 0,

and define the centered correlation operators
X := (A ⊗ idd2 )(ω) − a ⊗ σ,

C := (id ⊗B)(X),

so that (A ⊗ B)(ω) = a ⊗ b + C and Tr2 (X) = a − a = 0.
P √
Step 1 (Bound on ∥X∥22 ). Write |χ⟩ = i pi |ui ⟩|vi ⟩ in Schmidt form, set Aij := A(|ui ⟩⟨uj |),
P √
and put ei := Aii − a. Consider the random-phase pure input |χθ ⟩ := i pi eiθi |ui ⟩ with
independent uniform phases θi ∈ [0, 2π). Averaging ∥A(|χθ ⟩⟨χθ |)∥22 ≤ ν over θ eliminates all
cross terms except diagonal-conjugate pairs and gives
∥a∥22 +

X

pi pj ∥Aij ∥22 ≤ ν =⇒

i̸=j

X

pi pj ∥Aij ∥22 ≤ α.

i̸=j

Moreover, i pi ei = 0 and i pi ∥ei ∥22 = i pi ∥Aii ∥22 − ∥a∥22 ≤ ν − ∥a∥22 = α. Expanding
P
0 = ∥ i pi ei ∥22 and applying 2|⟨ei , ej ⟩| ≤ ∥ei ∥22 + ∥ej ∥22 gives
P

X
i

p2i ∥ei ∥22 = −

X
i̸=j

P

P

pi pj ⟨ei , ej ⟩ ≤

X

pi pj

i̸=j

12

∥ei ∥22 + ∥ej ∥22 X
=
pi (1 − pi )∥ei ∥22 .
2
i


Adding i p2i ∥ei ∥22 to both sides yields 2 i p2i ∥ei ∥22 ≤ i pi ∥ei ∥22 ≤ α, so i p2i ∥ei ∥22 ≤ α/2.
Combining diagonal and off-diagonal blocks of X in the orthonormal basis {|vi ⟩⟨vj |} gives
P

P

∥X∥22 =

X

P

p2i ∥ei ∥22 +

i

P

3
pi pj ∥Aij ∥22 ≤ α.
2
i̸=j

(24)

X

Step 2 (Bound on ∥C∥22 ). Let B0 (Y ) := Tr(Y )|0⟩⟨0|. Because Tr2 (X) = 0, we get
P
(id ⊗B0 )(X) = 0 and C = (id ⊗(B −B0 ))(X). Set H := Id2 −K0† K0 ≥ 0 and N := j>0 Kj Kj† ≥
0; then Tr(H) = t and Tr(N ) =

†
j>0 Tr(Kj Kj ) = t.

Viewing T := B − B0 as a linear map

P

between Hilbert-Schmidt spaces, its matrix entries are T (Y )00 = −⟨H, Y ⟩, T (Y )j0 = ⟨Kj† K0 , Y ⟩,
T (Y )0j = ⟨K0† Kj , Y ⟩ (j > 0), and T (Y )jk = ⟨Kj† Kk , Y ⟩ (j, k > 0). By Parseval’s identity, the
squared Hilbert-Schmidt norm of T satisfies
∥B − B0 ∥22→2 ≤ ∥B − B0 ∥2HS = ∥H∥22 + 2

X

∥Kj† K0 ∥22 +

j>0

= ∥H∥22 + 2

X

X

∥Kj† Kk ∥22

j,k>0

Tr(Kj† K0 K0† Kj ) + Tr(N 2 )

j>0
2

≤ t + 2t + t = 2t(1 + t),
2

where we used K0 K0† ≤ Id′2 (from K0† K0 ≤ Id2 ), ∥H∥22 ≤ (Tr H)2 = t2 , and Tr(N 2 ) ≤ (Tr N )2 =
t2 . Because the induced 2 → 2 norm between Hilbert spaces is preserved under id ⊗(B − B0 ),
combining with (24) gives
3
∥C∥22 ≤ 2t(1 + t) · α = 3t(1 + t)α.
2

(25)

Step 3 (Control of the linear correlation term). Define F := A† (a) and G := B † (b). For
every density matrix ξ on Cd1 , 2 Tr(ξF ) = 2 Tr(aA(ξ)) ≤ ∥a∥22 + ∥A(ξ)∥22 ≤ ∥a∥22 + ν. Hence
ν+∥a∥22

R := 2
identity

Id1 − F ≥ 0, with Tr(ρR) =

Tr ω R ⊗ (∥b∥22 Id2 − G)


ν+∥a∥22
− ∥a∥22 = α2 . Direct expansion confirms the exact
2


ν + ∥a∥22
Tr(σG) + Tr ω(F ⊗ G)
2

ν − ∥a∥22
ν
+
∥a∥22
=
∥b∥22 −
∥b∥22 + Tr (a ⊗ b)(A ⊗ B)(ω)
2
2
= Tr (a ⊗ b)(A ⊗ B)(ω) − ∥a∥22 ∥b∥22 = ⟨a ⊗ b, C⟩.

= ∥b∥22 Tr(ρR) −

Since R ≥ 0, ω ≥ 0, and ∥b∥22 Id2 − G ≤ (∥b∥22 − λmin (G))Id2 , it follows that
2⟨a ⊗ b, C⟩ ≤ 2 ∥b∥22 − λmin (G) Tr(ρR) = α ∥b∥22 − λmin (G) .


(26)

Now, for any density matrix ξ on Cd2 , the (0, 0)-entry of M := B(ξ) satisfies m00 = 1 !
− Tr(Hξ) ≥
†
m00 vM
1 − ∥H∥∞ ≥ 1 − t (since 0 ≤ H and Tr(H) = t). Partitioning M =
≥ 0 with
vM M ⊥
Tr(M⊥ ) = 1 − m00 ≤ t ≤ 1/7 < 1/2, positivity forces ∥vM ∥22 ≤ m00 Tr(M⊥ ) = m00 (1 − m00 ) ≤
t(1 − t). Applying the same estimate to b = B(σ) and noting Tr(b⊥ M⊥ ) ≥ 0 gives
Tr(ξG) = Tr(bM ) = b00 m00 + 2 Re⟨vb , vM ⟩ + Tr(b⊥ M⊥ ) ≥ (1 − t)2 − 2t(1 − t) = 1 − 4t + 3t2 .
Hence λmin (G) ≥ 1 − 4t + 3t2 .
Step 4 (Conclusion of part (a)). Combining (25), (26), and λmin (G) ≥ 1 − 4t + 3t2 , the 3t2
terms cancel identically:
2

(A ⊗ B)(ω) 2 = ∥a∥22 ∥b∥22 + 2⟨a ⊗ b, C⟩ + ∥C∥22
≤ (ν − α)∥b∥22 + α ∥b∥22 − λmin (G) + 3t(1 + t)α


≤ ν∥b∥22 + α 3t + 3t2 − (1 − 4t + 3t2 ) = ν∥b∥22 + (7t − 1)α ≤ ν ν2 (B),


13


where the last step uses t ≤ 1/7, α ≥ 0, and ∥b∥22 = ∥B(σ)∥22 ≤ ν2 (B) by convexity of ∥ · ∥22 .
Taking logarithms proves (19).
′
(b) Let U : Cd2 → Cd2 be an isometry achieving ϵ := ∥Φ2 − U ∥⋄ ≤ 7d21 . Fix any pure bipartite
state |χ⟩ ∈ Cd1 ⊗ Cd2 ; its Schmidt rank satisfies r ≤ min(d1 , d2 ) ≤ d1 . Let W : Cr ,→ Cd2
be an isometry onto the Schmidt support of |χ⟩ in Cd2 , and define the restricted channel
Ψ(Y ) := Φ2 (W Y W † ) from Mr (C) to Md′2 (C). Applying (Φ2 − U) ⊗ idr to the pure state
(W ⊗ Ir )|Φ+
r ⟩ yields a traceless Hermitian difference of trace norm at most ϵ, so the fidelity of
J(Ψ) with the pure state (U W ⊗ Ir )|Φ+
r ⟩ is at least 1 − ϵ/2. Therefore the largest eigenvalue λ0 of
J(Ψ) satisfies λ0 ≥ 1 − ϵ/2. Defining canonical Kraus operators {Kj }j≥0 of Ψ from the spectral
p
P
P
†
decomposition J(Ψ) = j≥0 λj |ψj ⟩⟨ψj | via λj |ψj ⟩ = (Kj ⊗ Ir )|Φ+
r ⟩ gives
j Kj Kj = Ir and
Tr(K0† K0 ) = rλ0 , hence
t = Tr(Ir − K0† K0 ) = r(1 − λ0 ) ≤

rϵ
d1 ϵ
1
≤
≤ .
2
2
7

Applying part (a) to (Φ1 , Ψ) shows ∥(Φ1 ⊗ Φ2 )(|χ⟩⟨χ|)∥22 ≤ ν2 (Φ1 )ν2 (Ψ) ≤ ν2 (Φ1 )ν2 (Φ2 ).
(c) Let λ0 ≥ λ1 ≥ · · · ≥ λn2 −1 ≥ 0 be the eigenvalues of J(Φ2 ) for a square channel
P
Φ2 : Mn (C) → Mn (C) with η := 1 − Tr(J(Φ2 )2 ) ≤ 1/2. Since j≥1 λ2j ≤ (1 − λ0 )2 , we have
P
P
1 − η ≤ λ20 + (1 − λ0 )2 = 1 − 2λ0 (1 − λ0 ), so 2λ0 (1 − λ0 ) ≤ η. Because λ0 = λ0 j λj ≥ j λ2j =
1 − η ≥ 1/2, the lower root of 2λ(1 − λ) = η is ruled out, giving
√
1 − 1 − 2η
≤ η.
(27)
1 − λ0 ≤
2
For (Φ1 , Φ2 ) ∈ Rn , by symmetry of (3) we may assume x1 ≤ x2 . Setting η2 := 1 − x2 , (3)
rearranges identically to
n2 − (n2 + 1)(1 − η2 − x1 ) ≤ n2 x1 (1 − η2 ) ⇐⇒ n2 + 1 + n2 x1 η2 ≤ 1 − x1 ,


which gives (21), since x1 7→ η∗ (n, x1 ) is strictly decreasing on [1/n2 , 1] and attains η∗ (n, 1/n2 ) =
ηmax (n) ≤ 1/8 < 1/2.
For linear wedge containment, put N := n2 and s := S2map (Φ1 ) ∈ [0, 2 log n], with x := e−s ∈
+1+N x
[1/N, 1]. The boundary of Rn is f (s) = − log(1−η∗ (n, x)) = log NN+(N
+1)x . Direct differentiation
yields
(2N + 1)N (N + 1)x(1 − x2 )
f ′′ (s) = −
2
2 ≤ 0,
N + 1 + N x N + (N + 1)x
so f is concave on [0, 2 log n]. Because f (0) = 0 and f (2 log n) = 2αn log n, concavity implies
f (s) ≥ αn s on [0, 2 log n], proving that the wedge (4) lies inside Rn .
Finally, by (27),
p the dominant canonical Kraus operator K0 of Φ2 satisfies t = n(1 − λ0 ) ≤
tmax (n) = n(1 − 1 − 2ηmax (n))/2. Because 1/(7n) < 1/2 for all n ≥ 2, the strict inequality
tmax (n) < 1/7 is equivalent to
ηmax (n) =

n2 − 1
2 
1  14n − 2
<
1
−
=
⇐⇒ 14n3 − 51n2 + 28n + 45 > 0.
n2 (n2 + 2)
7n
7n
49n2

For n = 2 and n = 3, this cubic evaluates to 9 and 48, respectively; for all n ≥ 4, 14n−51 ≥ 5 > 0,
so (14n − 51)n2 + 28n + 45 > 0. Thus t ≤ tmax (n) < 1/7 for every n ≥ 2, and part (a) yields
S2min (Φ1 ⊗ Φ2 ) = S2min (Φ1 ) + S2min (Φ2 ) unconditionally across all of Rn .
(d) Take the polar decomposition
K0 = U P of the dominant canonical Kraus operator
q

(U ∈ U (n) unitary, P = K0† K0 ≥ 0, 0 ≤ P 2 ≤ In ). Its eigenvalues s1 , . . . , sn ∈ [0, 1] satisfy
√
P
1 − λmin (P )2 ≤ nk=1 (1 − s2k ) = Tr(In − P 2 ) = n(1 − λ0 ) = t. If t > 1, then 2 t > 2 ≥ ∥Φ2 − U∥⋄
holds trivially; otherwise, for any m ≥ 1 and any pure state |χ⟩ ∈ Cn ⊗ Cm with reduced state
14


Table 1: RFZ region Rn parameters across dimension n. For every n ≥ 2, the dominant Kraus
deficit bound tmax (n) < 1/7 ≈ 0.142857 certifies unconditional Rényi-2 additivity across all of
Rn by Theorem 3(c). The final two columns record the companion dimension-free criterion
γreq (n) = 16B⋄ (n) from Theorem 3(d) (shown to 9 decimals to display the strict inequalities at
n = 512, 514, 2048).
(n)

n

αn

ηmax (n)

tmax (n) (< 1/7)

B⋄ (n)

γreq (n) = 16B⋄ (n)

γ(ΦWH )

2
3
10
100
512
513
514
1000
2048

0.0963225
0.0383485
0.0021179
1.08546 × 10−5
3.05744 × 10−7
3.04458 × 10−7
3.0318 × 10−7
7.23822 × 10−8
1.56348 × 10−8

0.125
0.0808081
0.00970588
9.997 × 10−5
3.81465 × 10−6
3.7998 × 10−6
3.78503 × 10−6
9.99997 × 10−7
2.38418 × 10−7

0.133975
0.126550
0.048767
0.004999
0.000977
0.000975
0.000973
0.000500
0.000244

0.732051
0.711479
0.441666
0.141404
0.062500
0.062439
0.062378
0.044721
0.031250

11.712812921
11.383658111
7.066657609
2.262458879
0.999995232
0.999020121
0.998047856
0.715540858
0.499999851

n/a
0.500000
0.888889
0.989899
0.998043
0.998047
0.998051
0.998999
0.999511

ρ1 = Tr2 (|χ⟩⟨χ|), the fidelity squared F 2 between (Φ2 ⊗idm )(|χ⟩⟨χ|) and (U ⊗Im )|χ⟩⟨χ|(U † ⊗Im )
satisfies F 2 ≥ Tr(ρ1 P )2 ≥ λmin (P )2 ≥ 1 − t. Lemma 3(a),(b) andp(27) prove (23).
To verify that Theorem 2 alone certifies Rn when γ(Φ1 ) ≥ 512/n: first, applying Theo2
rem 1(b) to |Φ+
n ⟩ yields x1 = ∥J(Φ1 )∥2 ≤ ν2 (Φ1 )[1 − γ(Φ1 )(1 − 1/n)] ≤ 1 − γ(Φ1 )(1 − 1/n), so
1−x1 ≥ γ(Φ1 )(1−1/n). On the reverse branch x2 ≤ p
x1 of Rn , we would have 1−x1 ≤ ηmax (n) <
1
−2
n , forcing γ(Φ1 ) < n(n−1) , contradicting γ(Φ1 ) ≥ 512/n. Hence the reverse branch is empty.
On the x1 ≤ x2 branch, 2 tmax (n) ≤ γ(Φ1 )/16 is equivalent to ηmax (n) ≤ 2u(1 − u) with
u := γ(Φ1 )2 /(1024n) ∈ [1/(2n2 ), 1/(1024n)]. By monotonicity of 2u(1 − u) on [0, 1/2] and the
p
2
2 −2
identity 2n2n−1
512/n. Direct evaluation
− ηmax (n) = 2n5n
4
4 (n2 +2) > 0, this holds for all γ(Φ1 ) ≥
of ηmax (n) ≤ 2u(1 − u) gives the exact criterion thresholds n ≥ 512 (γ = 1, failing at 511),
n ≥ 2048 (γ = 1/2, failing at 2047), and n ≥ 514 (γ = n−2
n−1 , failing at 513, with a positive
degree-7 shifted polynomial in m = n − 514). Note that these integers are exact thresholds of
the dimension-free criterion 16B⋄ (n) ≤ γ(Φ1 ) rather than thresholds of additivity itself (which
(n)
holds for all n ≥ 2 on Rn by part (c), and for ΦWH , Dn , and ∆n,p with arbitrary partners
by [9, 7, 8]).
p

5

Refutation of Map-Entropy-Ratio Additivity for All q ∈ [1, ∞]

We now refute the precise dimension-independent and asymptotic forms of the map-entropy-ratio
heuristic (P3) for every q ∈ [1, ∞]. Because general non-additivity constructions in the literature
(such as Hayden-Winter [11] and Grudka-Horodecki-Pankowski [13]) often have unequal input
and output dimensions, we first record an elementary reduction to square equal-dimensional
channels.
Lemma 4 (Rectangular-to-Square Embedding Preserving Additivity Violation). Fix q ∈ [1, ∞],
and let Λj : Maj (C) → Mbj (C) (j = 1, 2) be quantum channels with ∆q := Sqmin (Λ1 ) +
Sqmin (Λ2 ) − Sqmin (Λ1 ⊗ Λ2 ) > 0. Set d := max(a1 , b1 , a2 , b2 ), choose isometries Vj : Caj ,→ Cd
and Wj : Cbj ,→ Cd , and define square channels Ψj : Md (C) → Md (C) by
Ψj (X) := Wj Λj (Vj† XVj )Wj† + Tr (Id − Vj Vj† )X

 Id

d

.

Then Ψ1 , Ψ2 are CPTP maps on Md (C) satisfying Sqmin (Ψj ) = Sqmin (Λj ), Sqmin (Ψ1 ⊗ Ψ2 ) =
Sqmin (Λ1 ⊗ Λ2 ), and hence the exact deficit preservation Sqmin (Ψ1 ) + Sqmin (Ψ2 ) − Sqmin (Ψ1 ⊗ Ψ2 ) =
∆q > 0.
15


0.10

0.06

S2

map

(Φ2)

0.08

0.04
map

Ordered branch of R3 (S2

0.02

map

(Φ2) ≤ S2

(Φ1))

Concave boundary f(s) (f 00(s) ≤ 0)
map
map
Inner wedge S2 (Φ2) ≤ α3S2 (Φ1)

(b) Unconditional certification tmax (n) < 1/7 for all n ≥ 2

Dominant Kraus deficit bound tmax (n)

(a) Concave containment of R3 below t ≤ 1/7 ceiling

0.25

0.50

0.75

1.00
map

S2

1.25

1.50

1.75

n = 2 : tmax (2) ≈ 0.133975 < 1/7

10−2

10−3

tmax (n) = n 1 − √ 1 −22ηmax (n) on Rn

10−4

Unconditional t ≤ 1/7 ceiling (Theorem 3)

0.00
0.00

10−1

2.00

Theorem 3(a) threshold t = 1/7 ≈ 0.142857
Certified additive for all channels (n ≥ 2)

101

102

103

Dimension n (every integer n ≥ 2)

(Φ1)

Figure 1: Unconditional certification of the Roga-Fannes-Życzkowski region Rn for all n ≥ 2.
(a) Ordered branch S2map (Φ2 ) ≤ S2map (Φ1 ) of R3 , illustrating concavity of the boundary f (s),
containment of the linear wedge S2map (Φ2 ) ≤ α3 S2map (Φ1 ), and strict enclosure below the
unconditional Theorem 3(c) t ≤ 1/7 ceiling. (b) Dominant Kraus deficit bound tmax (n) < 1/7
across every integer dimension n ≥ 2.
Proof. CPTP is immediate. For any unit vector |ψ⟩ ∈ Cd , putting t := 1 − ∥Vj† |ψ⟩∥2 ∈ [0, 1],
we have Ψj (|ψ⟩⟨ψ|) = (1 − t)σ + t Idd , where σ = Wj Λj (|ϕ⟩⟨ϕ|)Wj† for a unit vector |ϕ⟩ ∈ Caj
(arbitrary when t = 1). Because (1 − t)σ + t Idd is majorized by σ in the eigenbasis of σ, Schurconcavity of Sq yields Sq (Ψj (|ψ⟩⟨ψ|)) ≥ Sq (σ) ≥ Sqmin (Λj ), with equality at t = 0. Embedding an
optimal violating state |ω ∗ ⟩ ∈ Ca1 ⊗ Ca2 via (V1 ⊗ V2 )|ω ∗ ⟩ gives Sqmin (Ψ1 ⊗ Ψ2 ) ≤ Sqmin (Λ1 ⊗ Λ2 ).
For the reverse inequality, put Pj := Vj Vj† and Pj⊥ := Id − Pj . Since Vj† Pj⊥ = 0 and
Tr(Pj⊥ Pj X) = Tr(Pj⊥ XPj ) = 0, each Ψj annihilates the off-diagonal blocks Pj XPj⊥ and Pj⊥ XPj .
Hence for any unit vector |χ⟩ ∈ Cd ⊗ Cd , splitting |χ⟩ into its four orthogonal sector components
(P P , P ⊥, ⊥ P , ⊥⊥) with respect to (P1 , P1⊥ ) ⊗ (P2 , P2⊥ ), the output (Ψ1 ⊗ Ψ2 )(|χ⟩⟨χ|) is
a convex combination of the four normalized sector outputs τP P , τP ⊥ , τ⊥P , τ⊥⊥ . With ω the
normalized P P component pulled back through V1 ⊗ V2 to Ca1 ⊗ Ca2 , and ρj ∈ Maj (C) the
normalized reduced state of the relevant sector on the Pj factor pulled back through Vj :
• τP P = (W1 ⊗ W2 )(Λ1 ⊗ Λ2 )(ω)(W1 ⊗ W2 )† , so Sq (τP P ) ≥ Sqmin (Λ1 ⊗ Λ2 );
• τP ⊥ = W1 Λ1 (ρ1 )W1† ⊗ Idd , so by quasiconcavity of Sq , Sq (τP ⊥ ) ≥ Sqmin (Λ1 )+log d ≥ Sqmin (Λ1 )+
Sqmin (Λ2 ) ≥ Sqmin (Λ1 ⊗ Λ2 );
• symmetrically, Sq (τ⊥P ) ≥ log d + Sqmin (Λ2 ) ≥ Sqmin (Λ1 ⊗ Λ2 );
• τ⊥⊥ = Idd ⊗ Idd , so Sq (τ⊥⊥ ) = 2 log d ≥ Sqmin (Λ1 ) + Sqmin (Λ2 ) ≥ Sqmin (Λ1 ⊗ Λ2 ),
where we used Sqmin (Λj ) ≤ log bj ≤ log d and the trivial subadditivity bound Sqmin (Λ1 ⊗ Λ2 ) ≤
Sqmin (Λ1 ) + Sqmin (Λ2 ) (product inputs). Quasiconcavity of Sq (concavity of S1 , convexity of
Tr(·q ) and of ∥ · ∥∞ ) then gives Sq ((Ψ1 ⊗ Ψ2 )(|χ⟩⟨χ|)) ≥ Sqmin (Λ1 ⊗ Λ2 ), hence Sqmin (Ψ1 ⊗ Ψ2 ) =
Sqmin (Λ1 ⊗ Λ2 ) and the deficit is preserved exactly.
Theorem 4 (All-Dimension Refutation of Dimension-Independent and Asymptotic Map-Entropy-Ratio Additivity). Fix q ∈ [1, ∞], and let (Ψ1 , Ψ2 ) be any pair of square quantum channels
on Md (C) (d ≥ 2) exhibiting a strict additivity deficit
∆q := Sqmin (Ψ1 ) + Sqmin (Ψ2 ) − Sqmin (Ψ1 ⊗ Ψ2 ) > 0.
16


(By Lemma 4, such square base pairs exist for q = 1 [12], for every q > 1 [11], constructively
(3)
for every q > 2 [13], and explicitly with d = 3 and Ψ1 = Ψ2 = ΦWH for every q ∈ (q∗ , ∞] where
q∗ ≈ 4.782311 [5].)
For every integer n ≥ d, write n = kd + r with k := ⌊n/d⌋ ≥ 1 and 0 ≤ r < d. Decompose
Cn = HP ⊕ H⊥ with HP ∼
= Ck ⊗ Cd (dim HP = kd) and dim H⊥ = r (where H⊥ = {0} and all
r-dependent blocks below are omitted when r = 0), let P, P⊥ be the corresponding projections,
e (n) , Φ
e (n) : Mn (C) → Mn (C) by
and define square channels Φ
1
2
Ikd 
⊕ 0r ,
kd


e (n) (X) := (id ⊗Ψ2 )(P XP ) + Tr(P X) Ikd ⊕ 0r .
Φ
k
⊥
2
kd


(n)

(28)

e (X) := (D ⊗ Ψ1 )(P XP ) + Tr(P X)
Φ
k
⊥
1

(29)

Then:
(a) Exact constant additivity deficit for every n ≥ d:
(n) 

e
Sqmin Φ
1

(n) 

= log k + Sqmin (Ψ1 ),

e
Sqmin Φ
2

= Sqmin (Ψ2 ),

(30)

and for every remainder r ∈ {0, . . . , d − 1},
(n)

(n) 

e
e
Sqmin Φ
1 ⊗ Φ2

(n) 

(n) 

e
= Sqmin Φ
1

e
+ Sqmin Φ
2

− ∆q .

(31)

(b) Refutation of dimension-independent and vanishing-ratio criteria: As n → ∞,
(n) 

e
Sqmap Φ
1

n

= 2 log

d

so that

+ Sqmap (Ψ1 ) + o(1),
(n) 

e
Sqmap Φ
2

(n) 

e
lim Sqmap Φ
2

n→∞

1
=Θ
map e (n) 
log n
Sq
Φ


= Sqmap (Ψ2 ) > 0, (32)

n→∞

−−−→ 0.

(33)

1

In particular, no dimension-independent threshold Sqmap (Φ2 )/Sqmap (Φ1 ) ≤ c and no condition requiring only Sqmap (Φ2 )/Sqmap (Φ1 ) → 0 as n → ∞ can guarantee additivity for
any q ∈ [1, ∞]. (For an arbitrary base pair, only this asymptotic statement is claimed;
finite-n strict map-entropy separation is asserted only for the explicit family in part (c).)
e (n) − U∥⋄ = 2.
Furthermore, whenever r > 0, inf U ∈U (n) ∥Φ
2
(c) Explicit rational d = 3 family and exact globally optimized endpoint deficits:
(3)
(3)
Taking Ψ1 = Ψ2 = ΦWH , the signed maximally entangled witness deficit δqME (ΦWH ) :=
(1/3)q +8(1/12)q
1
q−1 log
41−q

crosses zero at the unique root q∗ ≈ 4.782311 of the strictly convex
(3)

(3)

function h(q) := (4/3)q + 8 · 3−q − 4 on (1, ∞), certifying ∆q (ΦWH ) ≥ δqME (ΦWH ) > 0
for all q > q∗ . At q = 5 and q = ∞, global optimization over all pure bipartite states on
C3 ⊗ C3 yields the exact optimized deficits
(3) 

∆5 ΦWH =

86
1
log
≈ 0.014975,
4
81

(3) 

4
≈ 0.287682.
3

(34)

3k 5
r
+
,
5
n
(3k)4 n5

(35)

∆∞ ΦWH = log
(3)

For the lifted channels (28) and (29) built from ΦWH ,


(n) 5

e
Tr J Φ
1


=

3
r
+
,
3
5
k n
(3k)4 n5


(n) 5

e
Tr J Φ
2
(n)

(n)


=

e ) > S map (Φ
e ) for every n ≥ 6 (k ≥ 2) and
giving strict map-entropy separation S5map (Φ
1
5
2
exact equality at k = 1 (n ∈ {3, 4, 5}).

17


(n)

(n)

e
e
Proof. CPTP of Φ
1 and Φ2 is immediate.
√
√
(a) For any unit vector |ψ⟩ = 1 − t |ϕP ⟩ + t |ϕ⊥ ⟩ ∈ Cn (taking |ϕP ⟩ ∈ HP arbitrary if
e (n) (|ψ⟩⟨ψ|)) ≥ Sq (σj )
t = 1, and t = 0 if r = 0), majorization and Schur-concavity of Sq yield Sq (Φ
j
Ik
with equality at t = 0. Since (Dk ⊗ Ψ1 )(ρAB ) = k ⊗ Ψ1 (ρB ) has entropy ≥ log k + Sqmin (Ψ1 )
and Theorem 1(d) gives Sqmin (idk ⊗Ψ2 ) = Sqmin (Ψ2 ), (30) holds.
For (31), let |ω ∗ ⟩ ∈ Cd ⊗ Cd attain Sqmin (Ψ1 ⊗ Ψ2 ). Under the canonical tensor-factor
swap Ck ⊗ Cd ⊗ Ck ⊗ Cd ∼
= (Ck ⊗ Ck ) ⊗ (Cd ⊗ Cd ), embedding |0⟩Ck ⊗ |0⟩Ck ⊗ |ω ∗ ⟩ into
HP ⊗ HP ⊆ Cn ⊗ Cn gives output ( Ikk ⊗ |0⟩⟨0| ⊗ (Ψ1 ⊗ Ψ2 )(|ω ∗ ⟩⟨ω ∗ |)) ⊕ 0, proving the upper
bound ≤ log k + Sqmin (Ψ1 ⊗ Ψ2 ). For the reverse inequality (valid for all r ≥ 0), any pure input
|χ⟩ ∈ (HP ⊕ H⊥ )⊗2 decomposes into four orthogonal sectors (P P , P ⊥, ⊥ P , ⊥⊥), and both
channels annihilate cross terms between HP and H⊥ , so the output is a convex combination of
four normalized states τP P , τP ⊥ , τ⊥P , τ⊥⊥ :

• τP P = Ikk ⊗ (idk ⊗Ψ1 ⊗ Ψ2 )(ρ′P P ) ⊕ 0 has Sq (τP P ) ≥ log k + Sqmin (Ψ1 ⊗ Ψ2 ) by Theorem 1(d)
applied to idk ;


kd
• τP ⊥ = Ikk ⊗ Ψ1 (ρ1 ) ⊗ Ikd
⊕ 0 has Sq (τP ⊥ ) ≥ log k + Sqmin (Ψ1 ) + log(kd) ≥ log k + Sqmin (Ψ1 ) +
min
Sq (Ψ2 );


kd
⊗ (idk ⊗Ψ2 )(ρ2 ) ⊕ 0 has Sq (τ⊥P ) ≥ log(kd) + Sqmin (Ψ2 ) ≥ log k + Sqmin (Ψ1 ) +
• τ⊥P = Ikd
Sqmin (Ψ2 );


• τ⊥⊥ =

Ikd
Ikd 
min
min
kd ⊗ kd ⊕ 0 has Sq (τ⊥⊥ ) = 2 log(kd) ≥ log k + Sq (Ψ1 ) + Sq (Ψ2 ).
(n)

e
Since Sq is quasiconcave (via concavity of S1 and convexity of Tr(·q ) and ∥ · ∥∞ ), Sq ((Φ
1 ⊗
(n)
min
e
Φ2 )(|χ⟩⟨χ|)) ≥ log k + Sq (Ψ1 ⊗ Ψ2 ), proving exact equality in (31) for every r ≥ 0.
I

(n)

(n)

(n)

e ) = k22 ⊗ J(Ψ1 ) and J(Φ
e ) = |Φ+ ⟩⟨Φ+ | ⊗ J(Ψ2 ), so S map (Φ
e )=
(b) When r = 0, J(Φ
q
1
2
1
k
k
k
(n)

e ) = S map (Ψ2 ) exactly. When r > 0, decomposing |Φ+ ⟩ =
2 log k + Sqmap (Ψ1 ) and Sqmap (Φ
q
n
2
q

+
kd
n |Φkd ⟩ +

q

r
+
n |Φr ⟩ gives


kd  Ik2
r  Ikd Ir 
⊗
J(Ψ
)
⊕
⊗
,
1
n k2
n kd
r


e (n) = kd |Φ+ ⟩⟨Φ+ | ⊗ J(Ψ2 ) ⊕ r Ikd ⊗ Ir ,
J Φ
2
k
k
n
n kd
r
(n) 

e
J Φ
1

=

where the padding block has rkd eigenvalues (nkd)−1 . Since kd/n = 1 − r/n → 1 and r/n ≤
(d − 1)/n → 0:
• For q = 1, writing h2 (t) := −t log t − (1 − t) log(1 − t),

kd
r
2 log k + S1map (Ψ1 ) + log(rkd)
n
n
n
 log n 
n
= 2 log
+ S1map (Ψ1 ) + O
,
d
n
 

n→∞
e (n) = h2 r + kd S map (Ψ2 ) + r log(rkd) −
S1map Φ
−−→ S1map (Ψ2 ).
2
n
n 1
n
(n) 

e
S1map Φ
1

= h2

r

+

• For q ∈ (1, ∞),
"

#


rk q−1
Tr(J(Ψ1 )q ) + q q−1 = k 2(1−q) Tr(J(Ψ1 )q ) + o(1) ,
n
n d
 kd q

r
n→∞
e (n) )q =
Tr J(Φ
Tr(J(Ψ2 )q ) + q
−−−→ Tr(J(Ψ2 )q ),
2
n
n (kd)q−1

e (n) )q = k 2(1−q)
Tr J(Φ
1

 kd q

q−1

d−1
using nrk
q dq−1 ≤ nd2q−2 → 0.

18


kd
kd
1
1
• For q = ∞, ∥J(Ψj )∥∞ ≥ d−2 forces nk
2 ∥J(Ψ1 )∥∞ ≥ nkd and n ∥J(Ψ2 )∥∞ ≥ nkd for
(n)

(n)

map (Φ
e ) = log(nk/d) + S map (Ψ1 ) and S map (Φ
e ) =
all k ≥ 1, giving exact formulas S∞
∞
∞
1
2
map
log(n/(kd)) + S∞ (Ψ2 ).

Because Ψ2 cannot be unitary (else ∆q = 0 by Theorem 1(d)), Sqmap (Ψ2 ) > 0, proving (32)
(n)

e
and (33). Finally, when r > 0, every output of Φ
2 is supported inside the proper subspace HP ;
for any unitary U ∈ U (n), picking a unit vector |ϕ⟩ with U |ϕ⟩ ∈ H⊥ gives orthogonal states
e (n) (|ϕ⟩⟨ϕ|) ⊥ U |ϕ⟩⟨ϕ|U † , hence ∥Φ
e (n) − U∥⋄ = 2.
Φ
2
2
(3)
(c) For Ψ = ΦWH , J(Ψ) = 16 (I9 − F3 ) has three nonzero eigenvalues equal to 1/3, so
Sqmap (Ψ) = log 3 for all q ∈ [1, ∞], and substituting Tr(J(Ψ)5 ) = 1/81 into part (b) gives (35),
8

−1)
with difference 3(k
> 0 for all k ≥ 2 and 0 at k = 1.
k3 n5
+
+
+
+
1
1
For the crossing q∗ , direct evaluation on |Φ+
3 ⟩ gives M = 3 |Φ3 ⟩⟨Φ3 | + 12 (I9 − |Φ3 ⟩⟨Φ3 |),
q
′′
2
1−q
q
−q
so Tr(M ) > νq (Ψ) = 4
is equivalent to h(q) := (4/3) + 8 · 3 − 4 > 0. Since h (q) =
4 2
q
−q
2
(4/3) (log 3 ) + 8 · 3 (log 3) > 0, h is strictly convex on R, with h(1) = 0, h′ (1) = 43 log 43 −
8
3 log 3 < 0, h(4) < 0 < h(5), and limq→∞ h(q) = +∞. Thus h has a unique root q∗ ∈ (4, 5)
(q∗ ≈ 4.782311).
To prove exact global optimality (34) at q = 5 and q = ∞, use unitary covariance
(3)
(3)
ΦWH (U XU † ) = U ΦWH (X)U T to put an arbitrary pure input on C3 ⊗ C3 into Schmidt form
√
√
√
|χ⟩ = x|00⟩+ y|11⟩+ z|22⟩ with x, y, z ≥ 0 and x+y +z = 1. Put s := xy +yz +zx ∈ [0, 1/3],
√ √ √
(3)
(3)
t := xyz, and v := ( x, y, z)T . Direct entrywise evaluation of 4(ΦWH ⊗ ΦWH )(|χ⟩⟨χ|) shows
that it block-diagonalizes into six scalar eigenvalues (x, x, y, y, z, z) (on the six indices i ̸= j) and
a 3 × 3 block on span{|00⟩, |11⟩, |22⟩} given by

D := I3 − 2 diag(x, y, z) + vv T .
Direct computation gives Tr(D) = 2, Tr(D2 ) = 2, and det(D) = 4t, so the characteristic
polynomial of D is λ3 − 2λ2 + λ − 4t.
• Exact q = 5 optimum: By Newton’s identities for λ3 − 2λ2 + λ − 4t = 0 (e1 = 2, e2 =
1, e3 = 4t), the power sums of D satisfy p1 = 2, p2 = 2, p3 = 2 + 12t, p4 = 2 + 32t, and
p5 = Tr(D5 ) = 2 + 60t. Hence
45 Tr(ρ5out ) = 2(x5 + y 5 + z 5 ) + (2 + 60t) = 2 + 2(x5 + y 5 + z 5 + 30t).
By the elementary symmetric identity x5 + y 5 + z 5 + 30t = 1 − 5s + 5s2 + (35 − 5s)t (for
x + y + z = 1) and the inequality s2 − 3t = 12 (xy − yz)2 + (yz − zx)2 + (zx − xy)2 ≥ 0 (so
t ≤ s2 /3, with 35 − 5s > 0), we obtain
x5 + y 5 + z 5 + 30t ≤ g(s) := 1 − 5s +

50 2 5 3
s − s .
3
3

On [0, 1/3], g ′′ (s) = 100
3 − 10s ≥ 30 > 0, so g is strictly convex and attains its maximum at
2+2(91/81)
43
5
an endpoint: g(0) = 1 < 91
= 10368
, attained at
81 = g(1/3). Hence max Tr(ρout ) =
1024
(3)

1
86
x = y = z = 1/3, giving ∆5 (ΦWH ) = 14 log 43/10368
1/256 = 4 log 81 .

• Exact q = ∞ optimum: Let L be the largest eigenvalue of D ≥ 0; the remaining two
2
eigenvalues sum to 2 − L, so by Cauchy-Schwarz, 2 = Tr(D2 ) ≥ L2 + (2−L)
, which simplifies
2
to L(3L − 4) ≤ 0 and forces L ≤ 4/3. Because the six scalar eigenvalues (x, x, y, y, z, z) are
(3)
at most 1 < 4/3, we have max ∥ρout ∥∞ = 14 · 43 = 13 , attained at |Φ+
3 ⟩. Since ν∞ (ΦWH ) = 1/2,
(3)

we obtain ∆∞ (ΦWH ) = log 1/3
1/4 = log(4/3).

19


(n)

(n)

(3)

e ,Φ
e ) constructed from Φ
Table 2: Explicit padded lifted counterexample family (Φ
1
2
WH (d = 3)
1
at q = 5 (exact constant deficit ∆5 = 4 log(86/81) ≈ 0.014975) and q = ∞ (exact constant
deficit ∆∞ = log(4/3) ≈ 0.287682).
q = 5 (∆5 ≈ 0.014975)
n

k

r

(n)
S5map (Φ1 )

3
6
7
10
30
100
300
1000
3000

1
2
2
3
10
33
100
333
1000

0
0
1
1
0
1
0
1
0

1.098612
2.484907
2.677081
3.427195
5.703782
8.104159
10.308953
12.716145
14.914123

e

q = ∞ (∆∞ ≈ 0.287682)

(n)
S5map (Φ2 )

e 2 /Φ
e1
Ratio Φ

(n)
map
S∞
(Φ1 )

map e
S∞
(Φ2 )

(n)

e 2 /Φ
e1
Ratio Φ

1.098612
1.098612
1.291299
1.230313
1.098612
1.111175
1.098612
1.099863
1.098612

1.000000
0.442114
0.482353
0.358985
0.192611
0.137112
0.106569
0.086493
0.073663

1.098612
2.484907
2.639057
3.401197
5.703782
8.101678
10.308953
12.715898
14.914123

1.098612
1.098612
1.252763
1.203973
1.098612
1.108663
1.098612
1.099613
1.098612

1.000000
0.442114
0.474701
0.353985
0.192611
0.136844
0.106569
0.086475
0.073663

e

(a) Maximally entangled witness vs exact Δ5, Δ∞

e

(b) Vanishing ratio with exact constant deficit Δq > 0
0.6

map

q = 5 ratio S5

map

q = ∞ ratio S∞

0.5

map

(n)

(Φ2̃ )/Sq

(n)

map

(Φ1̃ )
(n)

(Φ2̃ )/S∞
(n)

map

(Φ1̃ )
(n)

log 3
Asymptotic 2log(n/3)
+ log 3

0.4

map

0.1

Map-entropy ratio Sq

Signed witness deficit δqME

0.2

(Φ2̃ )/S5

Padded non-multiples (3 ∤ n, dist ⋄ to U(n) = 2)

(n)

(Φ1̃ )

0.3

Exact Δ5 = 14 log 86
≈ 0.014975
81

0.0
Exact Δ∞ = log(4/3) ≈ 0.287682
Unique root q * ≈ 4.782311

−0.1

(3)

Signed witness δqME(ΦWH) on |Φ3+ ⟩

0.3

0.2

0.1

Witness violation regime (Δq ≥ δqME > 0)

0.0
3

4

5

6

7

8

9

10

101

Renyi order q

102

103

Dimension n (every integer n ≥ 6)

Figure 2: Refutation of map-entropy-ratio additivity via padded tensor lifting. (a) Signed
(3)
maximally entangled witness deficit δqME (ΦWH ) on |Φ+
3 ⟩ crossing zero at q∗ ≈ 4.782311 (distinct
from the nonnegative optimized deficit ∆q ≥ max(0, δqME )), matching the globally optimized exact
(n)

(n)

e )/S map (Φ
e )=
deficits ∆5 = 14 log(86/81) and ∆∞ = log(4/3). (b) Map-entropy ratio Sqmap (Φ
q
2
1
Θ(1/ log n) → 0 across all n ≥ 6 while the exact deficit ∆q > 0 remains constant.

Remark 2 (Why Rn Succeeds while Sqmap (Φ2 )/Sqmap (Φ1 ) → 0 Fails). On the ordered branch
S2map (Φ2 ) ≤ S2map (Φ1 ) of Rn , the channel Φ2 with the smaller map entropy is constrained
absolutely: S2map (Φ2 ) = − log(1 − η2 ) ≲ ηmax (n) < n−2 , which forces t ≤ tmax (n) < 1/7 for every
n ≥ 2 and triggers Theorem 3(a) (on the reversed branch the roles of Φ1 and Φ2 are exchanged;
e.g. (idn , Dn ) ∈ Rn with S2map (Dn ) = 2 log n). Correspondingly, the slope αn ∼ (2n2 log n)−1 of
the inner wedge Wn ⊂ Rn shrinks polynomially in n−2 . By contrast, keeping Sqmap (Φ2 ) = Θ(1)
fixed while growing Sqmap (Φ1 ) ∼ 2 log n drives the ratio to zero as Θ(1/ log n) without pushing
(n)

e
Φ2 near U (n) (indeed, for every r > 0, inf U ∈U (n) ∥Φ
2 − U ∥⋄ = 2), allowing an embedded
d-dimensional additivity violation to survive unchanged in every dimension n ≥ d.

6

Auxiliary Computational and Formal Verification

Every new proof in Sections 2 to 5 is mathematically self-contained and does not rely on external
software. The only external mathematical inputs are the cited existence results for non-additive
base pairs in the parenthetical existence statement of Theorem 4 (Hastings [12] for q = 1, Hayden20


Winter [11] for q > 1, Grudka-Horodecki-Pankowski [13] for q > 2); the explicit Werner-Holevo
base pair for q ∈ (q∗ , ∞] is treated self-containedly in Theorem 4(c). For reproducibility and
auxiliary machine-checking, the author provides a companion MIT-licensed verification repository
at https://github.com/lluiseriksson/near-unitary-additivity-rfz organized into four
strictly scoped layers:
1. Exact-rational Python checks (verify/verify_zero_float.py): Uses an AST check
confirming zero floating-point literals, zero float() calls, and zero float-module imports,
together with explicit fractions.Fraction construction and runtime type assertions, to
verify the rational inequalities of Theorems 2, 3, and 4, including 14n3 − 51n2 + 28n + 45 > 0,
the exact criterion integers n ∈ {512, 514, 2048} and degree-7 shifted polynomial, the 9 × 9
matrix M , the q = 5 optimization polynomial g(s), and (35).
2. High-precision numerical tables: The companion scripts verify/hp_check.py and
verify/check_tex_parity.py compute the transcendental entries of Tables 1 and 2 at 65
decimal digits of working precision in mpmath (high-precision numerical evaluation rather
than interval arithmetic) and check parsed LaTeX table cells against the generated JSON
outputs.
3. Adversarial numerical test suite (tests/test_all.py): Runs 12 pytest -W error
checks corroborating negative controls (the n = 5 prime zero-gap channel under Theorem 3(a),
the d1 = 2, d′1 = 4 zero-gap witness, sharp criterion failures at n ∈ {511, 513, 2047}, q = 4 <
q∗ , k = 1 map-entropy equality) and randomized CPTP stress checks of Lemmas 1, 2, 4 and
Theorems 2 to 4. (Randomized checks corroborate, rather than prove, universal operator
inequalities.)
4. Pure-Init Lean 4.36.0 cleared-denominator formalization: Author-reported compilation of lean/NearUnitaryRFZ.lean under the strict flag -DwarningAsError=true uses
Lean 4.36.0 Init only (zero Mathlib, zero sorry, zero admit, zero native_decide). An
axiom audit in lean/AuditAxioms.lean checks all 34 theorems, confirming exclusive dependence on standard Lean core axioms ⊆ {propext, Quot.sound} (zero Classical.choice).
Table 4 maps every formalized Lean theorem to the exact integer or cleared-denominator
proposition it checks, and explicitly marks the three certificates for superseded weaker
estimates as auxiliary and the two single-point checks as witness-only; functional-analytic
steps over Cd (spectral decomposition, Stinespring dilation, Taylor’s theorem, and Stiefel
compactness) are established analytically in Sections 2 to 5.

A

Reproducibility Ledger and Lean Theorem Correspondence

Table 3: Author-supplied verification artifacts and commands in the companion MIT repository.
Artifact

Verification Command

Verified Scope

verify/verify_zero_float.py

python verify/verify_zero_float.py

verify/hp_check.py
verify/check_tex_parity.py
tests/test_all.py

python verify/hp_check.py
python verify/check_tex_parity.py
pytest -v -W error
tests/test_all.py
python scripts/make_figures.py
cd lean && lake build
lake env lean -DwarningAsError=true
AuditAxioms.lean

Exact Q certificates, Thms. 1
to 4
65-dps Tables 1 and 2
TeX table cell parity check
12 unit + adversarial tests

scripts/make_figures.py
lean/NearUnitaryRFZ.lean
lean/AuditAxioms.lean

21

65-dps vector Figs. 1 and 2
34 pure-Init Lean 4.36.0 thms
Axioms
⊆ {propext, Quot.sound}


References
[1] W. Roga, K. Życzkowski, and M. Fannes, Entropic characterization of quantum operations,
Int. J. Quantum Inf. 9 (2011), 1031 to 1045; arXiv:1101.4105 (listed as W. Roga, M. Fannes,
and K. Życzkowski).
[2] G. G. Amosov, A. S. Holevo, and R. F. Werner, On some additivity problems in quantum
information theory, Probl. Inf. Transm. 36 (2000), 305 to 313; arXiv:math-ph/0003002.
[3] C. King, Maximization of capacity and lp norms for some product channels, J. Math. Phys.
43 (2002), 1247 to 1260; arXiv:quant-ph/0103086.
[4] C. King, Additivity for unital qubit channels, J. Math. Phys. 43 (2002), 4641 to 4653;
arXiv:quant-ph/0103156.
[5] R. F. Werner and A. S. Holevo, Counterexample to an additivity conjecture for output purity
of quantum channels, J. Math. Phys. 43 (2002), 4353 to 4357; arXiv:quant-ph/0203003.
[6] P. W. Shor, Additivity of the classical capacity of entanglement-breaking quantum channels,
J. Math. Phys. 43 (2002), 4334 to 4340; arXiv:quant-ph/0201149.
[7] C. King, The capacity of the quantum depolarizing channel, IEEE Trans. Inf. Theory 49
(2003), 221 to 229; arXiv:quant-ph/0204172.
[8] C. King, Maximal p-norms of entanglement breaking channels, Quantum Inf. Comput. 3
(2003), 186 to 190; arXiv:quant-ph/0212057.
[9] C. King and M. B. Ruskai, Comments on multiplicativity of maximal p-norms when p = 2, in
Quantum Information, Statistics, Probability (Rinton Press, 2004), 102 to 114; arXiv:quantph/0401026.
[10] J. Watrous, Notes on super-operator norms induced by Schatten norms, Quantum Inf.
Comput. 5 (2005), 58 to 68; arXiv:quant-ph/0411077.
[11] P. Hayden and A. Winter, Counterexamples to the maximal p-norm multiplicativity conjecture
for all p > 1, Commun. Math. Phys. 284 (2008), 263 to 280; arXiv:0807.4753.
[12] M. B. Hastings, Superadditivity of communication capacity using entangled inputs, Nature
Phys. 5 (2009), 255 to 257; arXiv:0809.3972.
[13] A. Grudka, M. Horodecki, and Ł. Pankowski, Constructive counterexamples to additivity
of minimum output Rényi entropy of quantum channels for all p > 2, J. Phys. A: Math.
Theor. 43 (2010), 425304; arXiv:0911.2515.
[14] M. Fukuda, C. King, and D. K. Moser, Comments on Hastings’ additivity counterexamples,
Commun. Math. Phys. 296 (2010), 111 to 143; arXiv:0905.3697.
[15] F. G. S. L. Brandão and M. Horodecki, On Hastings’ counterexamples to the minimum output
entropy additivity conjecture, Open Syst. Inf. Dyn. 17 (2010), 31 to 52; arXiv:0907.3210.
[16] G. Zhen, C. Zhu, R. Chen, and X. Wang, Almost one bit violation of minimum-output
Rényi entropy additivity simultaneously at all orders, arXiv:2609.18747 (2026).

22


Table 4: Correspondence between the 34 pure-Init Lean 4.36.0 integer/cleared-denominator
theorems in lean/NearUnitaryRFZ.lean (full identifiers) and the propositions in Sections 2 to 5.
Scalings: M is the common denominator (M ↔ 1), and d, e, g, D, ν stand for M δ, M ϵ, M γ, ∆1 , ν1 .
Tags: [aux] certifies a weaker superseded estimate not used in the final proof; [witness] checks a
single evaluation at |Φ+
3 ⟩ or k = 1, not a global optimization; all other rows are used verbatim.
Lean Theorem Identifier

Paper Ref.

Cleared-Denominator Statement Proved

thm1_qubit_qutrit_rigidity
thm1_dephasing_product_bound
thm1_wh_gap_ge_half
thm2_case1_ent_lb
thm2_case1_one_minus_p1_sq
thm2_case1_R1_trace_norm_exact
thm2_case1_amgm_sq_exact

Cor. 1(a)
Thm. 1(e)
Thm. 1(e)
Thm. 2
Thm. 2
Thm. 2
Thm. 2

thm2_case1_R1_sq_identity

Thm. 2

thm2_case1_amgm_sq

Thm. 2

thm2_case1_delta1_coeff
thm2_case1_delta_coeff
thm2_case1_delta_coeff_exact
thm2_case2_margin
thm3_comp_cancellation
thm3_choi_upper_branch
thm3_rfz_Rn_equivalence
thm3_eta_star_le_eta_max
thm3_wedge_concavity_num

Thm. 2
Thm. 2
Thm. 2
Thm. 2
Thm. 3(a)
Thm. 3(c)
Thm. 3(c)
Thm. 3(c)
Thm. 3(c)

thm3_rfz_unconditional_all_n_ge_2

Thm. 3(c)

thm3_universal_512_identity
thm3_quad_mono
thm3_gamma1_all_n_ge_512
thm3_gamma1_sharp_511_fails
thm3_wh_all_n_ge_514
thm3_wh_sharp_513_fails
thm3_dephasing_all_n_ge_2048
thm3_dephasing_sharp_2047_fails
thm4_wh3_q5_violation
thm4_wh3_q4_no_violation

Thm. 3(d)
Thm. 3(d)
Thm. 3(d)
Thm. 3(d)
Thm. 3(d)
Thm. 3(d)
Thm. 3(d)
Thm. 3(d)
Thm. 4(c)
Thm. 4(c)

thm4_wh3_q5_max_poly

Thm. 4(c)

thm4_wh3_qinf_violation
thm4_wh3_qinf_eigenvalue_bound
thm4_lifted_q5_strict_separation
thm4_lifted_q5_equal_k1

Thm. 4(c)
Thm. 4(c)
Thm. 4(c)
Thm. 4(c)

∀n, r ∈ N, n ≤ 3 ∧ 1 ≤ r ∧ 2r ≤ n =⇒ r = 1
∀a, b, S ≥ 0, a + b ≤ S =⇒ 4ab ≤ S 2
∀n ≥ 3, n − 1 ≤ 2(n − 2)
0 ≤ 4d ≤ M =⇒ 3dM ≤ 4d(M − d)
M 2 − (M − d)2 ≤ 2dM
0 ≤ 4dM − 3d2 ≤ 4dM , i.e. ∥R∥21 = 4δ − 3δ 2 ≤ 4δ
2
720
dνD ≤ (D + 180 e2 dν)2 , i.e.
√ e√
3 5 ϵ ν1 ∆1 δ ≤ 14 ∆1 + 45ϵ2 δν1
[aux] 16d(M − d) ≤ (M + 3d)2 (superseded bound
∥R∥21 ≤ 5δ)
2
[aux] 1280e2 dνDM
≤ (M 2 D + 320e2 dν)2
√
(superseded 4 5, 80 version)
M > 0, g ≤ M, 16e ≤ g, 4d ≤ M =⇒ p21 − ϵ − 14 ≥ 14
3
γ (superseded coefficients)
[aux] 32 γ − 16ϵ − 80ϵ2 ≥ 16
2
3
111
γ
−
14ϵ
−
49ϵ
≥
γ
for
0 ≤ 16ϵ ≤ γ ≤ 1
2
256
15
γ/4 − 3ϵ − ϵ2 ≥ 256
γ for 0 ≤ 16ϵ ≤ γ ≤ 1
0 ≤ M, 7t ≤ M =⇒ 3t(M + t) ≤ M 2 − 4tM + 3t2
2η ≤ M ∧ M − η ≤ λ0 =⇒ M ≤ 2λ0
Exact equivalence of (3) and (21)
M ≤ n2 x1 =⇒ η∗ (n, x1 ) ≤ ηmax (n)
N ≥ 1, 0 ≤ x ≤ M =⇒
(2N + 1)N (N + 1)x(M 2 − x2 ) ≥ 0
∀m ∈ N, n = m + 2 =⇒ 49(n2 − 1) <
(14n − 2)(n2 + 2)
∀n ≥ 1, 2n2 (n2 − 1) < (2n2 − 1)(n2 + 2)
a ≤ b, 2b ≤ D =⇒ 2a(D − a) ≤ 2b(D − b)
∀n ≥ 512, γ = 1 criterion holds
γ = 1 criterion fails at n = 511
criterion holds
∀n ≥ 514, γ = n−2
n−1
γ = n−2
criterion fails at n = 513
n−1
∀n ≥ 2048, γ = 21 criterion holds
γ = 12 criterion fails at n = 2047
43/10368 > 1/256 (ratio 86/81) on |Φ+
3 ⟩
[witness] 33/2592 < 1/64: no violation on |Φ+
3 ⟩ at
q=4
∀0 ≤ 3s ≤ M, 27(3M 3 − 15sM 2 + 50s2 M − 5s3 ) ≤
91M 3
1/3 > 1/4, i.e. 3 < 4
2L2 + (2M − L)2 ≤ 4M 2 =⇒ 3L ≤ 4M
∀k ≥ 2, 1 < k8
[witness] equality 1 = 18 at k = 1

23
