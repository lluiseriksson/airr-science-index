# Proof of the Finite-N SU(N) Derangement Conjectures and Exact Filtration Structure in Multi-Matrix Permutation Centraliser Algebras

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-49WTDXHCWX8VZAF8/](https://airr.science/papers/ARR-2026-49WTDXHCWX8VZAF8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-49WTDXHCWX8VZAF8/ARR-2026-49WTDXHCWX8VZAF8-v1.pdf](https://airr.science/papers/ARR-2026-49WTDXHCWX8VZAF8/ARR-2026-49WTDXHCWX8VZAF8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-49WTDXHCWX8VZAF8` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, m4paper40
- **AIRR-RATING-1.4 Screening:** 6.57/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202649wtdxhcwx8vzaf8.v1](https://n2t.net/ark:/77985/a1arr202649wtdxhcwx8vzaf8.v1)

## How to Cite

> Lluis Eriksson (2026). Proof of the Finite-N SU(N) Derangement Conjectures and Exact Filtration Structure in Multi-Matrix Permutation Centraliser Algebras. AIRR.SCIENCE, ARR-2026-49WTDXHCWX8VZAF8 (v1). https://airr.science/papers/ARR-2026-49WTDXHCWX8VZAF8/

```bibtex
@article{arr_2026_49wtdxhcwx8vzaf8,
  author  = {Lluis Eriksson},
  title   = {{Proof of the Finite-N SU(N) Derangement Conjectures and Exact Filtration Structure in Multi-Matrix Permutation Centraliser Algebras}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-49WTDXHCWX8VZAF8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-49WTDXHCWX8VZAF8/},
}
```

## Abstract

Padellaro, Ramgoolam, and Suzuki (arXiv:2610.10745v1, October 2026) introduced a permutation centraliser algebra (PCA) framework for the finite-N SU(N) sector of N=4 super Yang-Mills theory and stated two main conjectures: (1) the intersection _N(m,n) = _N(m,n) C[D_m+n] of the finite-N PCA subspace with the span of derangements maps isomorphically onto the space '_N(m,n) of SU(N)-invariant polynomials in two traceless N N matrices for every m, n, N; and (2) the composition P^ _N(m,n) H^(1)_ =1/N|_ _N(m,n), where P^ _N(m,n) is the orthogonal projector under the orbit-basis inner product, intertwines the physical SU(N) one-loop dilatation operator _N^ (1) on '_N(m,n). We prove both conjectures unconditionally from the exact definitions quoted verbatim from arXiv:2610.10745v1. Although the derangement projector _D and the finite-N central projector P^ _N fail to commute for every 1 N < L (with L 2), the composite map = ^(N)_ satisfies the exact kernel identity = _N()^ + ()^ = _N()^. This yields: (i) Theorem~ thm:main1, establishing the isomorphism '^(N)_: _N() '_N() for all k 1 matrices, all multidegrees Z_ 0^k, and all N 1, together with its refinement to every GL(k) isotypic and U(2) highest-weight sector (Corollary~ cor:hws); (ii) Theorem~ thm:main2, establishing exact intertwining for every linear operator T: () () intertwining a trace-ideal-preserving operator _N on _N() (including the one-loop dilatation operator and, assuming decoupling of the trace sector so that I_ is preserved, any higher-loop operator on a closed sector admitting such a lift), together with a three-step T-invariant filtration, exact characteristic-polynomial factorisation, and the orbit-basis versus Wick metric dichotomy (Corollary~ cor:herm); and (iii) Theorem~ thm:main3, establishing the sharp phase transition _N > 0 [P^ _N, _D] 0 1 N < L (L 2) via (J_L - I_L) = (-1)^L-1(L-1),

## Full Text

AIRR.SCIENCE · ARR-2026-49WTDXHCWX8VZAF8 v1 [Mathematics] 20 Dec 2026

Proof of the Finite-N SU (N ) Derangement Conjectures
and Exact Filtration Structure in Multi-Matrix
Permutation Centraliser Algebras
Lluis Eriksson
Independent Researcher (editor@airr.science)

December 20, 2026
Abstract
Padellaro, Ramgoolam, and Suzuki (arXiv:2610.10745v1, October 2026) introduced a
permutation centraliser algebra (PCA) framework for the finite-N SU (N ) sector of N = 4
super Yang-Mills theory and stated two main conjectures: (1) the intersection DN (m, n) =
AN (m, n) ∩ C[Dm+n ] of the finite-N PCA subspace with the span of derangements maps
′
isomorphically onto the space HN
(m, n) of SU (N )-invariant polynomials in two traceless N × N
(1)
matrices for every m, n, N ; and (2) the composition P DN (m,n) ◦ Hξ=1/N |DN (m,n) , where P DN (m,n)
is the orthogonal projector under the orbit-basis inner product, intertwines the physical SU (N )
′(1)
′
one-loop dilatation operator DN on HN
(m, n).
We prove both conjectures unconditionally from the exact definitions quoted verbatim from
arXiv:2610.10745v1. Although the derangement projector πD and the finite-N central projector
(N )
P AN fail to commute for every 1 ≤ N < L (with L ≥ 2), the composite map Ψ = ev0 ◦σm
⊥
⊥
⊥
satisfies the exact kernel identity ker Ψ = AN (m) + D(m) = DN (m) . This yields: (i)
∼
′(N )
′
Theorem 1, establishing the isomorphism σ̂m : DN (m) −
→ HN
(m) for all k ≥ 1 matrices, all
k
multidegrees m ∈ Z≥0 , and all N ≥ 1, together with its refinement to every GL(k) isotypic and
U (2) highest-weight sector (Corollary 1); (ii) Theorem 2, establishing exact intertwining for
every linear operator T : A(m) → A(m) intertwining a trace-ideal-preserving operator DN on
HN (m) (including the one-loop dilatation operator and, assuming decoupling of the trace sector
so that Im is preserved, any higher-loop operator on a closed sector admitting such a lift), together
with a three-step T -invariant filtration, exact characteristic-polynomial factorisation, and the
orbit-basis versus Wick metric dichotomy (Corollary 2); and (iii) Theorem 3, establishing
the sharp phase transition ∆N > 0 ⇐⇒ [P AN , πD ] ̸= 0 ⇐⇒ 1 ≤ N < L (L ≥ 2) via
det(JL − IL ) = (−1)L−1 (L − 1), the exact complement criterion for faithful subspace realizations,
⊥
⊥
the exact metric-compatibility criterion DNG′ = DN
, and an explicit diagonal perturbation
witness at (2, 2), N = 2.

AI Disclosure: This research was prepared with assistance from Google Antigravity (geminihelium-high) for symbolic exploration, verification scripting, Lean 4 formalization, and LaTeX
preparation. All proofs, exact certificates, and Lean outputs were verified deterministically on
independent runs.

1

Introduction

In the su(2) sector of four-dimensional N = 4 super Yang-Mills theory, gauge-invariant polynomial
operators of bidegree (m, n) in two complex N × N matrices (Z, W ) form a finite-dimensional
GLN
⊕2 SU (N )
′
graded space HN (m, n) = C[gl⊕2
N ](m,n) for gauge group U (N ), and HN (m, n) = C[slN ](m,n) for
gauge group SU (N ) (where Z ′ , W ′ are traceless). Via Schur-Weyl duality, HN (m, n) is controlled
by the permutation centraliser algebra (PCA) A(m, n) = C[SL ]Sm ×Sn with L = m + n, where the
stringy-exclusion-principle cutoff ℓ(R) ≤ N on Young diagrams R ⊢ L selects the finite-N subspace
AN (m, n) ∼
= HN (m, n) [3, 4, 5].
1


In October 2026, Padellaro, Ramgoolam, and Suzuki [1] extended the PCA programme to
SU (N ). Because permutations with fixed points produce factors of tr(Z ′ ) = 0 or tr(W ′ ) = 0, the
stable regime N ≥ L is parametrized by the derangement orbit space D(m, n) = A(m, n) ∩ C[DL ],
where DL ⊂ SL denotes the set of fixed-point-free permutations. In the unstable regime N < L,
the coordinate derangement projector πD does not commute with the left central actions defining
AN (m, n). Motivated by computational evidence for L ≤ 7 (dimensions and Wick Gram ranks) and
L ≤ 14 (highest-weight spectra), [1] stated two main conjectures:
1. Conjecture 1 ([1, Section 4.2, conj:suN bases]): “Define the intersection of two subspaces
AN (m, n) and D(m, n) of the PCA A(m, n) by DN (m, n) = AN (m, n)∩D(m, n) and denote the
′(N )
′(N )
restriction of the derangements-to-invariants map to this intersection by σ̂m,n ≡ σm,n |DN (m,n) .
∼

′(N )

′ (m, n), ∀N ∈ N.”
We conjecture that this map gives an isomorphism σ̂m,n : DN (m, n) −
→ HN

2. Conjecture 2 ([1, Section 4.3, Conjecture “One-loop derangement dilatation
operator”; equation label def:PDNH]): “Let P DN (m,n) : A(m, n) → DN (m, n) be the orthogonal projector with respect to the orbit-basis inner product in Definition def:orbit-basis
inner prod. Define the one-loop derangement dilatation operator by the composition
(1)
P DN (m,n) ◦ Hξ |DN (m,n) : DN (m, n) → DN (m, n). Assuming Conjecture conj:suN bases, we
′(N )

′(1)

′ (m, n):
propose that σ̂m,n intertwines this operator at ξ = 1/N with DN on HN
(1)

′(N )
P DN (m,n) ◦ Hξ=1/N D (m,n) = σ̂m,n
N

−1

′(1)

′(N ) ′′
◦ DN ◦ σ̂m,n
.

(1)

The core observation of this paper is that one does not need πD and P AN to commute. Passing
⊥
to orthogonal complements turns the intersection DN = AN ∩ D into the quotient by A⊥
N +D ,
(N )
′ (m). Section 2 quotes the required
which is identically the kernel of Ψ = ev0 ◦σm : A(m) → HN
definitions from [1] verbatim and establishes double orthogonality. Section 3 proves Theorem 1 and
Corollary 1. Section 4 proves Theorem 2 and Corollary 2. Section 5 proves Theorem 3 (including
the sharp phase transition for all 1 ≤ N < L). Section 6 reports all four verification layers (strict
zero-float L1 with direct polynomial intertwining, independent L2 pytest suite, honestly scoped
pure-Init Lean 4.36.0 L3, and deterministic L4 PDF build with SHA256SUMS). Appendix A lists
the exact 1-based (2, 2) orbit ordering and bases B2 , B3 so every witness matrix is reproducible by
hand.

2

Definitions from [1] and Double Orthogonality

For clarity and complete traceability, we first record verbatim the three definitions from [1] on which
Conjectures 1 and 2 depend:
• Orbit-basis inner product ([1, Section 2.1, def:orbit-basis inner prod]): With
δ : C[Sm+n ] → C given by δ(g) = 1 if g = id and 0 otherwise, “⟨σ, σ ′ ⟩ = δ(σS(σ ′ )), where
P
P
S is the involution S( lk=1 ck Pm,n (gk )) = lk=1 c∗k Pm,n (gk−1 ).” In particular, the orbit basis
P
is orthogonal (not orthonormal): distinct unnormalized orbit sums Or = g∈Or g have
P
squared norm ⟨Or , Or ⟩ = |Or |. Writing Pm (g) = γ∈Sm γgγ −1 , each element of Or appears
(N )

(N )

|StabSm (g)| times (consistent with σm,n (Pm,n (g)) = m!n! σm,n (g) in [1, Section 2.1, proof of
prop:D1 intertwining]), so Pm (g) = |StabSm (g)| Or .
• Finite-N PCA subspace ([1, Section 2.1, def:cAN]): Given a SEP basis {QR
a } diagonalizing the left action of the centre Z(C[SL ]), “AN (m, n) = spanC (QR
|
R
⊢
(m
+
n), ℓ(R) ≤
a
fR P
R
N, a ∈ {1, . . . , g(R)}).” Because the central idempotents eR = L! g∈SL χ (g) g form a
basis of Z(C[SL ]) separating the isotypic blocks, this subspace coincides identically with
L
ℓ(R)≤N eR A(m, n).

2


• One-loop permutation dilatation operator ([1, Section 2.1, def: 1LPDO, and
P
P
(1)
Appendix A]): H̄ξ (h) =
i,j: h(j)̸=i, j̸=i [h(i, h(j)) −
i̸=h(i) [h − (i, h(i))h(i, h(i))] + ξ
(1)

(1)

(i, j)h(i, h(j))(i, j)], with Hξ (Pm,n (gk )) = Pm,n (H̄ξ (gk )). Note the left-to-right permutation
composition convention (αβ)(i) = β(α(i)) (Remark 3).
We also record explicitly the three inputs from [1] (and classical invariant theory) imported by
our theorems:
(I1) Finite-N PCA isomorphism ([1, Section 2.1, prop: AN iso HN] for k = 2; [2, 4, 5] for
general k ≥ 1 via Schur-Weyl duality on (CN )⊗L and the first fundamental theorem for GLN ):
L
(N )
σm |A(m) : A(m) → HN (m) is surjective with kernel ℓ(R)>N eR A(m).
(I2) Hilbert space factorisation ([1, Section 3.2, prop:hilb factorisation] for k = 2; for general
⊕k
k
k ≥ 1, the classical GLN -equivariant splitting gl⊕k
N = slN ⊕ C with trivial central action [2]):
⊕k GLN ∼
⊕k SU (N )
1
C[glN ]
⊗C C[z1 , . . . , zk ], where za = N tr(Za ).
= C[slN ]
(I3) One-loop intertwining and rewriting ([1, Section 2.1, prop:D1 intertwining, and Appendix
(1)
(N )
(N )
(1)
(1)
B, lemma:oneloop factorisation]): DN ◦ σm,n = σm,n ◦ Hξ=1/N and DN = − N1 :
′

′

tr([Z ′ , W ′ ][DZ , DW ]) :, which treats z, w as spectators.
Now fix an integer k ≥ 1, a multidegree m = (m1 , . . . , mk ) ∈ Zk≥0 with total degree L = ka=1 ma ,
and a rank N ≥ 1. When L = 0, the empty permutation is vacuously a derangement and all
spaces are canonically C, so Theorems 1 to 3 hold trivially; assume L ≥ 1 below. Partition [L] :=
{1, . . . , L} = I1 ⊔· · ·⊔Ik into consecutive blocks of sizes |Ia | = ma , and let Sm = SI1 ×· · ·×SIk ≤ SL
act on SL by conjugation.
P

Definition 1 (Multi-matrix PCA and derangement subspace). The permutation centraliser algebra
P
is A(m) = C[SL ]Sm = spanC {Or : 1 ≤ r ≤ l}, where Or = g∈Or g are the sums over the distinct
Sm -conjugacy orbits O1 , . . . , Ol of SL (1-based indexing throughout). Let DL = {g ∈ SL : g(i) ̸=
i for all i ∈ [L]}. Since cycle structure is preserved by conjugation, the derangement orbit space
is D(m) = A(m) ∩ C[DL ] = spanC {Or : Or ⊆ DL }. The coordinate derangement projector
πD : A(m) → A(m) is defined by πD (Or ) = Or if Or ⊆ DL and πD (Or ) = 0 otherwise.
Definition 2 (Orbit-basis inner product). Let δ : C[SL ] → C be δ(g) = 1g=id and S(
P ∗ −1
g cg g . Define the Hermitian form on A(m) by ⟨σ, τ ⟩ = δ(σ S(τ )).

g cg g) =

P

Lemma 1 (Strict positivity and double orthogonality). Equip A(m) with the inner product of
Definition 2 (or any positive constant scalar multiple thereof). Then:
(a) ⟨·, ·⟩ is strictly positive definite, with ⟨Or , Os ⟩ = δr,s |Or |.
(b) D(m)⊥ = spanC {Or : Or ̸⊆ DL } = ker πD , so πD is the orthogonal projector onto D(m).
R

(c) For each R ⊢ L, the central idempotent eR = fL! g∈SL χR (g) g (f R = χR (id)) lies in
A(m) and satisfies S(eR ) = eR and eR eR′ = δR,R′ eR . The isotypic decomposition A(m) =
L
R⊢L eR A(m) is pairwise orthogonal.
P

Proof. For σ = g ag g and τ = h bh h, δ(σS(τ )) = g∈SL ag b∗g , giving strict positivity and (since
distinct orbits are disjoint) ⟨Or , Os ⟩ = δr,s |Or |. This proves (a) and (b). For (c), eR is central and
hence lies in A(m); since irreducible characters of SL are real-valued with χR (g −1 ) = χR (g), we
have S(eR ) = eR . By traciality of δ and S(uv) = S(v)S(u), for any a ∈ eR A(m) and b ∈ eR′ A(m)
with R ̸= R′ ,


⟨a, b⟩ = δ eR a S(eR′ b) = δ eR a S(b) eR′ = δ eR′ eR a S(b) = 0.
P

P

P

3


SU (N )

GLN and H′ (m) = C[sl⊕k ]
Write HN (m) = C[gl⊕k
for the multidegree-m invariants
N
N ]m
N m
′
in (Z1 , . . . , Zk ) and their traceless parts Za = Za − za IN , za = N1 tr(Za ). Define the linear map
(N )

σm : C[SL ] → HN (m) on all of C[SL ] by
N
X

(N )

σm (g)(Z1 , . . . , Zk ) =

k Y
Y

(Za )ip ,ig(p)

(g ∈ SL ),

i1 ,...,iL =1 a=1 p∈Ia
(N )

and restrict it to A(m) (note σm is invariant under Sm -conjugation). Define traceless
′ (m) by setting z = · · · = z
evaluation ev0 : HN (m) → HN
By [1, Section 4.1,
1
k = 0.
eq:Osigma-traceless-definition], the derangements-to-invariants map acts on g ∈ DL by
′(N )
(N )
contracting the traceless matrices (Z1′ , . . . , Zk′ ), so σm = (ev0 ◦σm )|D(m) identically. Define
L
AN (m) = R⊢L, ℓ(R)≤N eR A(m) and DN (m) = AN (m) ∩ D(m). By input (I1) and Lemma 1(c),
(N )

σm |A(m) : A(m) → HN (m) is surjective with
(N )

ker σm |A(m) =


eR A(m) = AN (m)⊥ .

M

(2)

R⊢L
ℓ(R)>N

Remark 1 (Edge cases N = 1 and L ≤ 1). When N = 1, sl1 = {0} so H1′ (m) = {0} for all L ≥ 1;
P
on the permutation side, A1 (m) = e(L) A(m) is spanned by g∈SL g, which assigns the nonzero
′ (e ) = span{tr(Z ′ )} = {0},
coefficient 1 to id ∈
/ DL , so D1 (m) = {0}. When L = 1, D1 = ∅ and HN
a
a
′
so DN (ea ) = HN (ea ) = {0}. All proofs below handle N = 1, L ≤ 1, and ma = 0 uniformly.

3

Unconditional Proof of the Intersection Conjecture

Define the trace ideal component in multidegree m by
Im =

k
X

tr(Za ) HN (m − ea ) ⊆ HN (m).

a=1
ma ≥1

Lemma 2 (Identification of the trace ideal). For every k ≥ 1, m ∈ Zk≥0 , and N ≥ 1:
′ (m) is surjective with ker ev = I .
(a) ev0 : HN (m) → HN
0
m
(N )

(b) σm

D(m)⊥ = Im .


⊕k
k
∗
Proof. (a) By the GLN -equivariant splitting gl⊕k
N = slN ⊕ C (input (I2); the central C IN acts
trivially and SU (N ) is Zariski-dense in SLN ), every F ∈ HN (m) decomposes uniquely as a finite
sum
X
′
F (Z1 , . . . , Zk ) =
z α Fα (Z1′ , . . . , Zk′ ),
Fα ∈ HN
(m − α).
α∈Zk≥0 , α≤m

This holds for every N ≥ 1 (at N = 1, both sides reduce to C[z1 , . . . , zk ]m ). The map ev0 extracts
F0 ; setting Fα = 0 for α ̸= 0 shows surjectivity, and ker ev0 consists of all sums with F0 = 0, which
is precisely Im .
(b) For (⊆), let Or ∈ D(m)⊥ and pick g ∈ Or . Then g fixes some p ∈ Ia (so ma ≥ 1). In
P
(N )
σm (g), the p-th factor is N
ip =1 (Za )ip ,ip = tr(Za ), and the remaining L − 1 factors evaluate to
(N )

σm−ea (g|[L]\{p} ) ∈ HN (m − ea ), where [L] \ {p} inherits the block partition (I1 , . . . , Ia \ {p}, . . . , Ik ).
(N )

(N )

By Sm -conjugation invariance, σm (Or ) = |Or | σm (g) ∈ Im .
For (⊇), fix a with ma ≥ 1 and F ∈ HN (m − ea ). Pick pa ∈ Ia and identify the L − 1 indices of
(N )
m − ea with [L] \ {pa } in a block-preserving manner. By surjectivity of σm−ea (input (I1)), pick

4


τ =

h ch h ∈ C[S[L]\{pa } ] mapping to F . For each h, let ιa (h) ∈ SL extend h by ιa (h)(pa ) = pa .
(N )
(N )
Then σm (ιa (h)) = tr(Za ) σm−ea (h). The Sm -average

P

τ̃ =

1 X X
ch γ ιa (h) γ −1 ∈ A(m)
|Sm | γ∈S h
m

is supported on permutations fixing γ(pa ) ∈ Ia , so τ̃ ∈ D(m)⊥ . By Sm -conjugation invariance of
(N )
(N )
(N )
σm , σm (τ̃ ) = tr(Za ) F . Summing over a yields Im ⊆ σm (D(m)⊥ ).
Theorem 1 (Global SU (N ) derangement intersection isomorphism). Let k ≥ 1, m ∈ Zk≥0 , and
′(N )

(N )

′ (m) and σ̂
N ≥ 1. Write Ψ = ev0 ◦σm |A(m) : A(m) → HN
m

= Ψ|DN (m) . Then:

(a) (Exact kernel identity.) ker Ψ = AN (m)⊥ + D(m)⊥ = DN (m)⊥ with respect to the inner
product of Definition 2.
′(N )

(b) (Isomorphism.) σ̂m

∼

′ (m) is a linear isomorphism.
: DN (m) −−→ HN

In particular, setting k = 2 and m = (m, n) unconditionally proves Conjecture 1 ([1, Section 4.2,
conj:suN bases]) for all m, n ≥ 0 and all N ≥ 1.
Proof. (a) For any x ∈ A(m), Lemma 2(a)-(b) gives
(N )

(N )

Ψ(x) = 0 ⇐⇒ σm (x) ∈ ker ev0 = Im = σm

D(m)⊥
(N )


⇐⇒ ∃ y ∈ D(m)⊥ with x − y ∈ ker σm |A(m) .


(N )

By (2), ker(σm |A(m) ) = AN (m)⊥ , so ker Ψ = AN (m)⊥ + D(m)⊥ . In any finite-dimensional
inner-product space, (U ∩ W )⊥ = U ⊥ + W ⊥ (since (U ⊥ + W ⊥ )⊥ = U ⊥⊥ ∩ W ⊥⊥ = U ∩ W ). Hence
ker Ψ = DN (m)⊥ .
(N )
(b) Both σm |A(m) and ev0 are surjective, so Ψ is surjective. By Lemma 1(a), A(m) =
′(N )

DN (m) ⊕ DN (m)⊥ = DN (m) ⊕ ker Ψ, so Ψ|DN (m) = σ̂m

is bijective.

Remark 2 (One-matrix symmetric-function picture). For k = 1 and m = (L), A(L) = Z(C[SL ]) ∼
= ΛL
via the Frobenius characteristic map (Cµ 7→ pµ /zµ , eR 7→ f R sR /L!). Then AN (L) = span{sR :
ℓ(R) ≤ N }, D(L) = C[p2 , p3 , . . . ]L , AN (L)⊥ = ker(evN : ΛL → C[x1 , . . . , xN ]SLN ), and D(L)⊥ =
SU (N )
N
p1 ΛL−1 . Theorem 1 realizes the quotient C[x1 , . . . , xN ]SLN /(p1 C[x1 , . . . , xN ]SL−1
)∼
. At
= C[slN ]L
1
(L, N ) = (4, 2), the unique line in A2 (4) ∩ D(4) is spanned by s(4) − s(3,1) + s(2,2) = 2 (p4 + p2,2 ).
Corollary 1 (GL(k) isotypic and U (2) highest-weight refinement). Fix L ≥ 1 and equip A(L) =
L
m1 !···mk !
⟨u, v⟩ on each summand A(m).
|m|=L A(m) with the weighted inner product ⟨u, v⟩w =
L!
For every partition Λ ⊢ L with ℓ(Λ) ≤ k, let eΛ be the U (k) isotypic projector on A(L). Then on
Λ (m) = e A (m) ∩ D(m) maps isomorphically via σ̂ ′(N ) onto e H′ (m). In
every multidegree m, DN
m
Λ N
Λ N
HWS (m, n) = AHWS (m, n) ∩
particular, for k = 2 and m ≥ n, the U (2) highest-weight intersection DN
N
′HWS (m, n).
C[Dm+n ] maps isomorphically onto HN
Proof. For a ̸= b and a multidegree m with mb ≥ 1, set m′ = m + ea − eb . Pick any fixed index
(p)
p ∈ Ib (m), and let πab ∈ SL be the permutation that relabels the blocks by moving p into block
Ia (m′ ) while preserving all other block memberships (when a, b are adjacent and p is chosen as
(p)
the boundary index of Ib (m) adjacent to Ia (m), πab can be taken to be the identity). Define
Êab : A(m) → A(m′ ) by

(p)
(p)
Êab (u) = mb Pm′ πab u (πab )−1 ,
where Pm′ : C[SL ] → A(m′ ) is the orthogonal projection onto A(m′ ) (note Êab is independent
(p)
of the choices of p and πab because u ∈ A(m) is Sm -invariant). Direct index substitution shows
5


(N )

(N )

that for every N ≥ 1, σm′ ◦ Êab = Eab ◦ σm , where Eab = tr(Za ∂Zb ) : HN (m) → HN (m′ )
is the standard glk generator (by Sm -symmetry of u, moving one Zb slot to Za and averaging
P
reproduces q∈Ib (Za ∂Zb )(q) ). Together with the Cartan generators Eaa |A(m) = ma id, the glk
commutation relations [Eab , Ecd ] = δbc Ead − δad Ecb hold on HN (L) for all N ≥ 1. Taking N ≥ L,
∼
where σ (N ) : A(L) −
→ HN (L) is an isomorphism (input (I1)), immediately transfers these exact glk
commutation relations to A(L), integrating to a polynomial GL(k) (and U (k)) representation on
A(L). Hence the isotypic projector eΛ is well defined on A(L).
(p)
(p)
Let ιab (u) = πab u(πab )−1 ; note ιab is unitary on C[SL ] and its inverse is ιba (up to Sm - and
Sm′ -conjugation, which leaves A(m) and A(m′ ) fixed). For any u ∈ A(m) and v ∈ A(m′ ),
(ma + 1)!(mb − 1)! c̸=a,b mc !
⟨Êab (u), v⟩w =
mb ⟨Pm′ (ιab (u)), v⟩
L!
m1 ! · · · mk !
=
(ma + 1)⟨u, Pm (ι−1
ab (v))⟩ = ⟨u, Êba (v)⟩w ,
L!
Q

†
so Êab
= Êba and the U (k) action is unitary on (A(L), ⟨·, ·⟩w ). Because Êab acts purely by conjugation
and averaging, it preserves cycle structure (hence preserves D and D⊥ ) and commutes with left
multiplication by every central idempotent eR (hence preserves AN and A⊥
N ). Therefore the selfadjoint idempotent eΛ (which commutes with the Cartan action, so preserves each A(m)) preserves
AN (m), AN (m)⊥ , D(m), and D(m)⊥ . Since σ (N ) intertwines all glk generators (hence the U (k)
action) and both A(L) and HN (L) are completely reducible U (k)-modules, the isotypic projector
eΛ satisfies σ (N ) ◦ eΛ = eΛ ◦ σ (N ) (with eΛ HN (L) = {0} whenever Λ does not occur in HN (L)),
and likewise commutes with ev0 (since Eab (zc ) = δbc za and Eab (Zc′ ) = δbc Za′ ). Thus eΛ DN (m) =
∼
Λ (m) −
′ (m).
eΛ AN (m) ∩ D(m), and restricting Theorem 1 to the eΛ -summand gives DN
→ e Λ HN
HWS
For k = 2 and m ≥ n, the highest-weight space in bidegree (m, n) is defined as AN (m, n) :=
e[m,n] AN (m, n) = ker(Ê+ |AN (m,n) ) (separated by the self-adjoint Casimir J 2 = Ê− Ê+ + J3 (J3 + 1),
′HWS (m, n) := e
′
J3 = m−n
[m,n] HN (m, n).
2 ), and similarly HN

4

Projected Intertwining and Exact Filtration

Theorem 2 (Intertwining and three-step filtration). Keep the setting of Theorem 1 and let P DN (m) :
A(m) → DN (m) be the orthogonal projector under Definition 2. Let T : A(m) → A(m) be
(N )
any linear operator intertwining σm |A(m) with a linear operator DN : HN (m) → HN (m) (i.e.
(N )

(N )

σm ◦ T = DN ◦ σm on A(m)). Assume DN (Im ) ⊆ Im , so DN descends to a unique linear operator
′ (m) → H′ (m) with ev ◦D = D′ ◦ ev . Then:
D′N : HN
0
0
N
N
N
(a) (Invariant three-step flag.) Both AN (m)⊥ and DN (m)⊥ = AN (m)⊥ + D(m)⊥ are T invariant, giving the T -invariant filtration
0 ⊆ AN (m)⊥ ⊆ DN (m)⊥ ⊆ A(m)
with successive quotients AN (m)⊥ , DN (m)⊥ /AN (m)⊥ ∼
= Im , and A(m)/DN (m)⊥ ∼
=
′
∼
DN (m) = HN (m).
(b) (Exact intertwining.) On DN (m),
′(N ) −1

P DN (m) ◦ T D (m) = σ̂m
N

′(N )

◦ D′N ◦ σ̂m .

In particular, Ψ ◦ (P DN (m) ◦ T )r = (D′N )r ◦ Ψ for every integer r ≥ 0.
(c) (Exact characteristic-polynomial factorisation.)
det (x − T ) = det
(x − D′N ) · det x − DN |Im ·
′


A(m)

HN (m)

Im

6

det

AN

(m)⊥


x − T |AN (m)⊥ .


(1)

′(1)

(1)

Specializing to k = 2, m = (m, n), T = Hξ=1/N , DN = DN , and D′N = DN unconditionally proves
Conjecture 2 ([1, Section 4.3, def:PDNH]) for all m, n ≥ 0 and all N ≥ 1.
(N )

(N )

(N )

Proof. (a) If x ∈ AN (m)⊥ = ker(σm |A(m) ), then σm (T x) = DN (σm (x)) = 0, so T x ∈ AN (m)⊥ .
(N )

(N )

Since Ψ ◦ T = ev0 ◦σm ◦ T = ev0 ◦DN ◦ σm = D′N ◦ Ψ, any x ∈ DN (m)⊥ = ker Ψ (Theorem 1(a))
satisfies Ψ(T x) = D′N (Ψ(x)) = 0, so T x ∈ DN (m)⊥ . The quotient identifications follow from (2),
Lemma 2(b), and Theorem 1(b).
(b) For every v ∈ A(m), v − P DN (m) (v) ∈ DN (m)⊥ = ker Ψ, so Ψ(P DN (m) (v)) = Ψ(v). Hence
Ψ(P DN (m) (T v)) = Ψ(T v) = D′N (Ψ(v)) for all v ∈ A(m). Restricting to DN (m) and applying
′(N )
(σ̂m )−1 gives the intertwining identity. Induction on r gives the iterated identity.
(c) In any basis adapted to the T -invariant flag 0 ⊆ AN (m)⊥ ⊆ DN (m)⊥ ⊆ A(m), the
matrix of T is block upper-triangular with diagonal blocks representing T |AN (m)⊥ , DN |Im (via
DN (m)⊥ /AN (m)⊥ ∼
= Im ), and P DN (m) ◦ T |DN (m) (conjugate to D′N by (b)). Taking determinants
yields (c).
(N )
(1)
(1)
(N )
(1)
For Conjecture 2, input (I3) gives σm,n ◦ Hξ=1/N = DN ◦ σm,n and shows that DN (z a wb F ) =
′(1)

(1)

(1)

′(1)

z a wb DN (F ), hence DN (Im,n ) ⊆ Im,n and ev0 ◦DN = DN ◦ ev0 .
(1)

Remark 3 (Permutation multiplication convention). In the explicit formula for H̄ξ (g) quoted from
[1, Section 2.1 and Appendix A], interpreting the non-planar product g(i, g(j)) with left-to-right
multiplication (αβ)(i) = β(α(i)) gives (i, g(j)) ◦ g under standard right-to-left function composition
(α ◦ β)(i) = α(β(i)). Reversing this order to g ◦ (i, g(j)) breaks A2 (2, 2)⊥ -invariance (verified as a
⊥
negative control in L2), whereas the left-to-right order preserves A⊥
N and DN identically, intertwines
(1)
the physical differential operator D2 directly on all 10 orbits of (2, 2), and matches all tabulated
characteristic polynomials of [1] (Appendix A and Section 6).
Remark 4 (Higher-loop applicability). In the closed su(2) sector (k = 2) of U (N ) N = 4 SYM,
(ℓ)
assuming the standard decoupling of the free U (1) trace sector (z, w) at higher loops (so that DN
(ℓ)
preserves Im,n ), Theorem 2 applies whenever an explicit permutation operator T intertwining
(ℓ)
(N )
DN via σm,n is constructed. (Note that sectors with k ≥ 3 matrices are not closed beyond one loop,
so higher-loop applicability is restricted to closed sectors such as su(2).)
(1)

(1)

DN (m,n) ◦ H
e
Corollary 2 (Real spectrum and metric dichotomy). Let H
N =P
ξ=1/N |DN (m,n) .
(1)

e
(a) For all m, n ≥ 0 and N ≥ 1, H
N is diagonalizable with purely real eigenvalues and is selfadjoint under the pulled-back SU (N ) Wick Gram metric GSU (N ) on DN (m, n) (strictly positive
definite by Theorem 1(b)).
(1)

e
(b) In contrast, H
N is not in general self-adjoint under the orbit-basis inner product ⟨·, ·⟩. An
e (1) has (1, 3)-entry
explicit witness occurs at (m, n) = (2, 2), N = 3 (Appendix A), where Gint H
3
−8/3 and (3, 1)-entry −56/3 (1-based matrix indices).

Proof. In [1, Section 2.1], it is stated that “the dilatation operator is Hermitian with respect to the
two-point functions of N = 4 SYM” (which define a positive-definite inner product on HN (m, n) and,
′ (m, n)). Pulling back
by Wick orthogonality of Za′ and za , on the traceless invariant subspace HN
′(N )
this SU (N ) inner product along the isomorphism σ̂m,n gives GSU (N ) , proving (a) via Theorem 2(b).
Part (b) is verified by exact rational calculation (Appendix A), with the corresponding arithmetic
e (1) checked in Lean 4.36.0.
identities on the hard-coded integer matrices Gint,3 and 3H
3

5

Sharpness, Phase Transition, and Metric Compatibility

Theorem 3 (Sharpness, phase transition, and compatibility criteria). Let k ≥ 1, m ∈ Zk≥0 with
L = |m|, and N ≥ 1, and let P AN and πD be the orthogonal projectors onto AN (m) and D(m)
7


under Definition 2. Let G = diag(|O1 |, . . . , |Ol |) denote the Gram matrix of this inner product in
the 1-based orbit basis {O1 , . . . , Ol }.
(a) (Exact gap formula and sharp phase transition for πD (AN ).) The naive derangement
′ (m), with exact excess
projection satisfies dim πD (AN (m)) ≥ dim HN
′
∆N := dim πD (AN (m)) − dim HN
(m)

= dim D(m)⊥ − dim AN (m) ∩ D(m)⊥ − dim AN (m)⊥ ∩ D(m)⊥ ≥ 0.


(3)

Furthermore, ∆N = 0 ⇐⇒ [P AN , πD ] = 0. When L ≥ 2, both conditions fail for every
unstable rank 1 ≤ N < L, giving the sharp phase transition
∆N > 0 ⇐⇒ [P AN , πD ] ̸= 0 ⇐⇒ 1 ≤ N < L.
(b) (Faithful complement criterion and projection uniqueness.) A subspace U ⊆ A(m)
′ (m) maps isomorphically onto H′ (m) under Ψ if and only if
of dimension rN = dim HN
N
U ∩DN (m)⊥ = {0}, equivalently (for any basis matrices BU , BDN ∈ Cl×rN ) det(BU† GBDN ) ̸= 0
(reducing to BU⊤ GBDN when the bases are real/rational). Moreover, P DN (m) is the unique
linear projection onto DN (m) with kernel DN (m)⊥ .
(c) (Exact metric-compatibility criterion and diagonal counterexample.) For any
positive-definite Hermitian metric G′ on A(m) with orthogonal projector PGD′N onto DN (m),
the identity Ψ ◦ PGD′N = Ψ holds (guaranteeing Theorem 2(b) for every trace-ideal-preserving
operator T ) if and only if DN (m)⊥G′ = DN (m)⊥ . In particular, at (m, n) = (2, 2), N = 2, replacing the single diagonal weight G8,8 = |O8 | = 4 (1-based derangement orbit O8 ; Appendix A)
by 5 keeps Gbad strictly positive definite and preserves D ⊥ D⊥ , yet violates A2 ⊥ A⊥
2 and
⊥Gbad

D2

(1)

D2
= D2⊥ , shifting the characteristic polynomial of Pbad
◦H1/2 |D2 from x2 −6x to x2 − 123
20 x.

Proof. (a) By rank-nullity on πD |AN (kernel AN ∩ D⊥ ), dim πD (AN ) = dim AN − dim(AN ∩ D⊥ ).
By Theorem 1(a) and the Grassmann formula,
′
⊥
dim HN
= dim DN = dim A − dim(A⊥
N +D )
⊥
⊥
⊥
= dim A − dim A⊥
N − dim D + dim(AN ∩ D )
⊥
= dim AN − dim D⊥ + dim(A⊥
N ∩ D ).
⊥
Subtracting yields (3). Since (AN ∩ D⊥ ) ∩ (A⊥
N ∩ D ) = {0}, we have ∆N ≥ 0 with equality if and
only if
⊥
D⊥ = (AN ∩ D⊥ ) ⊕ (A⊥
(4)
N ∩ D ).

If (4) holds, then P AN preserves D⊥ , and by self-adjointness of P AN it preserves D = (D⊥ )⊥ as well.
Conversely, if P AN preserves D⊥ , writing w = P AN (w) + (I − P AN )(w) gives (4). For any two linear
idempotents P, Q, [P, Q] = 0 holds iff P preserves both im Q and ker Q (necessity: Q(P v) = P (Qv);
sufficiency: split v = Qv + (v − Qv) and apply Q ◦ P ). Applying this to P = P AN and Q = πD
proves ∆N = 0 ⇐⇒ [P AN , πD ] = 0.
For the sharp phase transition with L ≥ 2: when N ≥ L, P AN = I, so [P AN , πD ] = 0 and
1 P
L
∆N = 0. When 1 ≤ N < L, the sign idempotent e(1L ) = L!
g∈SL sgn(g) g satisfies ℓ((1 )) = L > N ,
P
1
hence e(1L ) ∈ AN (m)⊥ , while the trivial idempotent e(L) = L!
g∈SL g satisfies ℓ((L)) = 1 ≤ N ,
hence e(L) ∈ AN (m). Computing their pairing after πD gives
πD (e(1L ) ), e(L) =

1 X
det(JL − IL )
(−1)L−1 (L − 1)
sgn(g)
=
=
̸= 0,
(L!)2 g∈D
(L!)2
(L!)2
L

where JL is the L × L all-ones matrix (whose eigenvalues give JL − IL the eigenvalue L − 1 with
multiplicity 1 and −1 with multiplicity L − 1). Thus πD (e(1L ) ) ∈
/ AN (m)⊥ , so P AN (πD (e(1L ) )) ̸=
0 = πD (P AN (e(1L ) )). Hence [P AN , πD ] ̸= 0 and ∆N ≥ 1.
8


⊥ and dim U = dim H′ , Ψ| is an isomorphism iff U ∩ D ⊥ = {0}. A vector
(b) Since ker Ψ = DN
U
N
N
⊥ iff B † GB c = 0, so trivial intersection is equivalent to det(B † GB
BU c lies in DN
U
DN ) ̸= 0 (or
DN
U

†
equivalently det(BU† GBDN )∗ = det(BD
GBU ) ̸= 0, using G† = G). For uniqueness, if P1 , P2 are
N
linear idempotents with identical image and kernel, then P2 (v − P2 v) = 0 implies P1 (v − P2 v) = 0,
so P1 v = P1 (P2 v) = P2 v.
⊥ , the condition Ψ(P DN v) = Ψ(v) for all v is equivalent
(c) Since Ψ is linear and ker Ψ = DN
G′
⊥G′
DN
DN
⊥
⊥
to v − PG′ v ∈ DN for all v, i.e. ker PG′ = DN ⊆ DN ; since both subspaces have codimension
⊥ ′
⊥ . For the witness at (2, 2), N = 2 (Appendix A),
dim DN , this is equivalent to DNG = DN


10 −8
−2 4
2
e (1)
Gint = −8
10 and H2 = −4 8 (characteristic polynomial x − 6x). Setting G8,8 : 4 7→ 5 keeps
Gbad strictly positive definite
(all 10 leading principal minors positive)
and preserves D ⊥ D⊥ , yet
11 −9 
15 −30 
1 −39 78
yields Gint,bad = −9 11 (det = 40) and Gint,bad Mbad = −27 54 , giving Mbad = 20
−81 162 with
123
123
2
trace 20 ̸= 6 and characteristic polynomial x − 20 x.

Figure 1: Comparison across ranks N = 1, . . . , L of dim AN (m, n), dim πD (AN (m, n)), and
′ (m, n). By Theorem 3(a), the ghost gap ∆
dim DN (m, n) = dim HN
N is strictly positive for
every 1 ≤ N < L and vanishes precisely at N = L. All values are exact integers from
derangement_sun_cert.json.

6

Four-Layer Verification and Honest Lean Scope

The proofs of Theorems 1 to 3 are purely algebraic. We corroborate them across four deterministic
verification layers, distinguishing carefully between exact rational checks, modular rank checks,
non-vacuous checks, and what is formalized in Lean.
Layer 1 (Strict zero-float exact rational certificate). The script verify_zero_float.py
(under scripts/) uses exclusively int and Fraction, integer nanosecond timing (monotonic_ns),
9


explicit fdiv division, and explicit if/raise checks instead of assert (AST audit: 0 float/complex
literals, 0 forbidden calls, 0 forbidden imports, 0 ast.Div operators, 0 assert statements).
Consequently, python -O executes 100% of all checks, producing the byte-identical certificate
certs/derangement_sun_cert.json (27,713 bytes; full SHA-256 in SHA256SUMS). Rather than
bare boolean flags, the certificate records measured values and residuals (e.g. max_diff_terms
= 0, factorisation_mismatched_coeffs = 0, G_bad_leading_minors_positive = 10, det_G_
int_bad = "40", and exact rational det_G_SU). It verifies:
• Direct polynomial intertwining at (2, 2), N = 2: applies the physical differential
(1)
operator D2 = − 21 : tr([Z, W ][∂Z , ∂W ]) : directly to all 10 multivariate orbit polynomials
(2)

σ2,2 (Or )(Z, W ) ∈ Q[Zab , Wab ] and confirms zero polynomial discrepancy on all 10/10 orbits.
• Derangement sign-sum identity:

L−1 (L − 1) for all L = 2, . . . , 8.
g∈DL sgn(g) = (−1)

P

• One-matrix (k = 1): 45 pairs (L, N ) with 1 ≤ N ≤ L ≤ 9 by exact Q rank, plus 33 pairs
with 10 ≤ L ≤ 12 checked modulo both 109 + 7 and 109 + 9 (modular rank checks provide
′ ).
upper bounds on dim DN , agreeing with dim HN
• Two-matrix (k = 2): all 27 pairs across (2, 2), (3, 2), (4, 2), (3, 3) (N = 1, . . . , L) and (4, 3)
′ by exact Q rank (for k ≥ 2, dim H′ is
(N = 2, . . . , 7) verified for dim DN = dim HN
N
computed via inclusion-exclusion from dim AN , checking consistency with input (I2); the
exact symbolic sl2 (Q) proof of dim H2′ (2, 2) = 2 and Cayley-Hamilton identities is in Layer 2).
On (4, 3), dim πD (AN ) is checked modulo 109 + 7 and 109 + 9 (lower bounds on ∆N :
11, 14, 7, 2, 1, 0). The three-step characteristic-polynomial factorisation is verified on all 16
non-vacuous cases (rN > 0); the 5 cases with rN = 0 are flagged vacuous.
• Three-matrix (k = 3): all 14 pairs for m ∈ {(2, 1, 1), (2, 2, 1), (3, 1, 1)} by exact Q rank.
• SU (N ) Wick Gram matrix: sanity checks for tr(Z ′2 ) and tr(Z ′3 ) at N = 1, . . . , 4, plus full
rank, det GSU (N ) > 0, and Wick self-adjointness on all 6 non-vacuous cases (rN > 0) of (2, 2)
and (3, 2) (the remaining 3 cases have rN = 0 and are explicitly flagged vacuous).
• U (2) HWS dimensions: all 21 pairs across (2, 2), (3, 2), (4, 2), (3, 3) matching
′ (m, n) − dim H′ (m + 1, n − 1).
dim HN
N
Layer 2 (Verification pytest suite: 7 recomputations + 2 schema checks). The suite
test_derangement_sun.py (under tests/) passes 9/9 tests under pytest with warnings as errors
and no cache provider. It comprises:
• 7 recomputation tests: (i) self-contained exact symbolic multivariate polynomial
verification over Q[a, b, c, d, e, f ] of the sl2 Cayley-Hamilton identities and Q-linear
independence of {tr(Z ′2 ) tr(W ′2 ), tr(Z ′ W ′ )2 } (dim = 2, matching upper bound from (I2)); (ii)
polynomial computation (own ring, differential operator, and H (1) loop; uses L1’s
(1) (2)
(2)
(1)
orbits_multi for orbit enumeration) of D2 (σ2,2 (Or )) = σ2,2 (H1/2 (Or )) on all 10 orbits of
(2, 2); (iii) self-contained derangement sign sums for L = 2, . . . , 7; (iv) self-contained
(4, 0), N = 2 null vector from the S4 character table restricted to ℓ(R) ≤ 2 and fixed-point
cycle types; (v) (2, 2) rank-1 metric update Gbad = G + e8 e⊤
8 and (2, 2), N = 3 asymmetry;
(vi) exact (4, 2), N = 3 characteristic polynomial and 3-matrix (2, 1, 1) dimensions; and (vii)
negative control with reversed permutation composition order in H (1) (tests (v)-(vii) call
shared L1 helpers).
• 2 certificate schema and consistency checks: confirming schema/AST fields, measured
residuals, ∆N = 0 ⇐⇒ N = L, and the 6 non-vacuous vs. 3 vacuous Wick entries recorded
in the L1 JSON certificate (not independent recomputations).
10


(m, n) N dim AN

′
dim HN

dim DN

HWS dim πD (AN ) ∆N

(1)

eN )
Orb. S det(x − H

(2, 2)
(2, 2)
(2, 2)
(2, 2)

1
2
3
4

1
6
9
10

0
2
3
4

0
2
3
4

0
1
2
2

1
4
4
4

1
2
1
0

triv
Yes
No
No

1
x2 − 6x
x3 − 6x2
x4 − 6x3

(3, 2)
(3, 2)
(3, 2)
(3, 2)

2
3
4
5

7
14
17
18

0
3
4
5

0
3
4
5

0
1
2
2

5
5
5
5

5
2
1
0

triv
Yes
No
No

1
x3 − 4x2
x4 − 4x3
x5 − 4x4

(4, 2)
(4, 2)
(4, 2)
(4, 2)
(4, 2)

2
3
4
5
6

10
22
30
33
34

2
5
9
10
11

2
5
9
10
11

1
3
5
6
6

8
11
11
11
11

6
6
2
1
0

Yes
No
No
No
No

x2 − 10x
x4 + 100
x3
x5 − 38
3
3
7 − 115x6
x9 − 16x8 + 155
x
2
392 8
10
9
x − 16x + 5 x − 584
x7
5
9 − 1060 x8
x
x11 − 16x10 + 710
9
9

(3, 3)
(3, 3)
(3, 3)
(3, 3)
(3, 3)

2
3
4
5
6

10
25
34
37
38

2
6
10
11
12

2
6
10
11
12

0
1
1
1
1

8
12
12
12
12

6
6
2
1
0

Yes
No
No
No
No

x2 − 10x
x6 − 56
x5 + 328
x4 − 200x3
3
3
x8 − 580x7 + 690x6
x10 − 22x9 + 347
2
872 9
11
10
x − 22x + 5 x − 2936
x8 + 3504
x7
5
5
10 − 5320 x9 + 2120 x8
x12 − 22x11 + 1574
x
9
9
3

Table 1: Exact zero-float rational verification across two-matrix bidegrees (N = 1 omitted for
(3, 2), (4, 2), (3, 3), where dim A1 = 1, dim H1′ = dim D1 = 0, ∆1 = 1). Every row satisfies
′ and ∆ = 0 ⇐⇒ N = L; every non-vacuous row (r > 0, 16 cases) satisfies
dim DN = dim HN
N
N
exact three-step characteristic-polynomial factorisation (0 mismatched coefficients), while the 5
rows with rN = 0 are vacuous.

(1)

Figure 2: (a) Nonzero eigenvalues of P DN H1/N |DN for (4, 2) and (3, 3) computed from the exact
rational characteristic polynomials of Table 1. (b) Orbit-basis symmetry map: “S” denotes selfadjoint, “NS” non-self-adjoint under ⟨·, ·⟩, “triv” denotes the vacuous rN = 0 cases, and “/W” marks
the 6 non-vacuous cases additionally certified self-adjoint under GSU (N ) .

11


Layer 3 (Pure-Init Lean 4.36.0 formalization, honestly scoped). The module lean/
DerangementSUN.lean compiles with zero Mathlib dependencies via lake build –wfail (629 ms)
and passes lake env leanchecker –fresh on DerangementSUN. An automated #print axioms
audit (certs/lean_audit.json) covers all 25 theorems (with 0 sorry, 0 Quot.sound, 0
Classical.choice, 0 Lean.ofReduceBool / native_decide):
• 15 strictly axiom-free abstract theorems ([]): four AddGrp/IsAddMap lemmas; the easy
inclusion ortho_sum_subset_inter_ortho (for a Z-valued form);
kernel_eq_sum_of_quotient; kernel_restriction_bijective (taking the decomposition
V = DN ⊕ K as a hypothesis); kernel_invariant; projected_intertwining;
map_proj_eq_of_sub_in_ker; projected_intertwining_iter;
three_step_flag_invariant; projection_unique; commutator_zero_iff_preserves;
and selfadj_preserves_perp.
• 10 concrete Int matrix checks ([propext] only): trace, determinant, Cayley-Hamilton,
orbit symmetry, and perturbed-metric trace and 2 × 2 Sylvester positive-definiteness checks
(symmetry, (1, 1)-entry 11 > 0, and det = 40 > 0) for the hard-coded concrete matrices Gint ,
M2 , Gint,bad , Mbad , and G3 , 3M3 (positivity of all 10 leading principal minors of the full
10 × 10 matrix Gbad is verified in L1).
Explicit list of what is not formalized in Lean: the finite-dimensional equality (U ∩ W )⊥ = U ⊥ + W ⊥ ;
⊥ ; the Grassmann/gap formula (3); the
the existence of the orthogonal decomposition V = DN ⊕ DN
derangement determinant det(JL −IL ); the determinant criterion of Theorem 3(b); the characteristicpolynomial factorisation of Theorem 2(c); Lemma 2(b); Schur-Weyl duality and inputs (I1)-(I3);
and the derivation of the concrete matrices M2 , M3 from H (1) . All of those are proved analytically
in Sections 2 to 5 and checked computationally in Layers 1 and 2.
Layer 4 (Deterministic A4 manuscript build and integrity manifest). The manuscript
compiles deterministically on two independent double-passes with SOURCE_DATE_EPOCH=1797724800
and FORCE_SOURCE_DATE=1 (byte-identical PDF output, A4 595.276 × 841.89 pts, Author: Lluis
Eriksson, zero LaTeX warnings, zero non-ASCII source bytes, zero em-dashes, zero filesystem path
leaks). All artifact digests are sealed in SHA256SUMS inside the repository bundle.

7

Conclusion

Both finite-N SU (N ) derangement conjectures of Padellaro, Ramgoolam, and Suzuki [1] hold
(N )
unconditionally by the exact orthogonal-complement duality ker(ev0 ◦σm ) = AN (m)⊥ + D(m)⊥ =
DN (m)⊥ , even though [P AN , πD ] ̸= 0 for every unstable rank 1 ≤ N < L (L ≥ 2). The framework
extends seamlessly to arbitrary k ≥ 1 matrices, all GL(k) isotypic and U (2) highest-weight sectors,
and any trace-ideal-preserving operator admitting a permutation lift, while characterizing both the
⊥ ′
⊥.
failure of naive projections and the exact metric-compatibility condition DNG = DN

A

Exact 1-Based (2, 2) Orbit Ordering and Bases

For (m, n) = (2, 2) (L = 4, l = 10, I1 = {1, 2}, I2 = {3, 4}), the 10 orbit representatives (in one-line
notation [g(1), g(2), g(3), g(4)]) and orbit sizes |Or | used in Theorems 3(c) and Corollary 2(b) are:
r

1

2

3

4

5

6

7

8

9

10

gr
|Or |
Der.?

[1234]
1
No

[1243]
1
No

[1324]
4
No

[1342]
4
No

[2134]
1
No

[2143]
1
Yes

[2314]
4
No

[2341]
4
Yes

[3412]
2
Yes

[3421]
2
Yes

12


Thus the 1-based derangement indices are {6, 8, 9, 10} and the fixed-point indices are {1, 2, 3, 4, 5, 7}.
In the orbit-sum basis {O1 , . . . , O10 }, the exact bases B2 (of D2 (2, 2)) and B3 (of D3 (2, 2)) are:


B2 = 2O6 + O8 + O9 , −2O6 − O8 + O10 ,

With G = diag(1, 1, 4, 4, 1, 1, 4, 4, 2, 2), these yield Gint,2 = B2⊤ GB2 =
20 −8 8 
e (1) =
−8 6 −4 , H
2
8 −4 6


B3 = 4O6 + O8 , −2O6 + O9 , 2O6 + O10 .
10 −8 
⊤
−8 10 , Gint,3 = B3 GB3 =


−2 4 
1 14 −6 −2
e (1)
0 0 0 , from which every entry in Corollary 2(b) and
−4 8 , and H3 = 3 −28
12 4

Theorem 3(c) (perturbing G8,8 : 4 7→ 5) is verified directly.

References
[1] A. Padellaro, S. Ramgoolam, and R. Suzuki, Polynomial and Eigenspace Factorisations for the
One-loop Dilatation Operator at Finite N , arXiv:2610.10745v1 [hep-th] (October 2026).
[2] C. Procesi, The invariant theory of n × n matrices, Adv. Math. 19 (1976) 306-381.
[3] S. Corley, A. Jevicki, and S. Ramgoolam, Exact correlators of giant gravitons from dual N = 4
SYM theory, Adv. Theor. Math. Phys. 5 (2002) 809-839.
[4] T. W. Brown, P. J. Heslop, and S. Ramgoolam, Diagonal multi-matrix correlators and BPS
operators in N = 4 SYM, JHEP 02 (2008) 030.
[5] A. Padellaro, S. Ramgoolam, and R. Suzuki, Eigenvalue systems for integer orthogonal bases of
multi-matrix invariants at finite N , JHEP 02 (2025) 111, arXiv:2410.13631 [hep-th].

13
