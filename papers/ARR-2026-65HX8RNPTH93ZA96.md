# All-Cut Multipartite Bosonic PPT Balls in D(Sym^k(C^d)): Exact Fock-Diagonal U(d-1) Condensates, the Dimensional-Shift Trace-Minimum Theorem, Universal Radical Phase-Transition Curves delta_r = (2^(1/(2r)) - 1)^(-1) with su(1,1) Gap-One Rigidity, and the O(d) Cooper-Pair Trichotomy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-65HX8RNPTH93ZA96/](https://airr.science/papers/ARR-2026-65HX8RNPTH93ZA96/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-65HX8RNPTH93ZA96/ARR-2026-65HX8RNPTH93ZA96-v1.pdf](https://airr.science/papers/ARR-2026-65HX8RNPTH93ZA96/ARR-2026-65HX8RNPTH93ZA96-v1.pdf)
- **AIRR Identifier:** `ARR-2026-65HX8RNPTH93ZA96` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Representation Theory, Mathematical Physics
- **Keywords:** multipartite bosonic states, Sym^k(C^d), PPT ball, Fock-diagonal condensate, Gauss-Chu-Vandermonde identity, Dimensional-Shift Trace-Minimum Theorem, su(1,1) Gap-One rigidity, radical phase transition, Cooper-pair spherical harmonics, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.37/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202665hx8rnpth93za96.v1](https://n2t.net/ark:/77985/a1arr202665hx8rnpth93za96.v1)

## How to Cite

> Lluis Eriksson (2026). All-Cut Multipartite Bosonic PPT Balls in D(Sym^k(C^d)): Exact Fock-Diagonal U(d-1) Condensates, the Dimensional-Shift Trace-Minimum Theorem, Universal Radical Phase-Transition Curves delta_r = (2^(1/(2r)) - 1)^(-1) with su(1,1) Gap-One Rigidity, and the O(d) Cooper-Pair Trichotomy. AIRR.SCIENCE, ARR-2026-65HX8RNPTH93ZA96 (v1). https://airr.science/papers/ARR-2026-65HX8RNPTH93ZA96/

```bibtex
@article{arr_2026_65hx8rnpth93za96,
  author  = {Lluis Eriksson},
  title   = {{All-Cut Multipartite Bosonic PPT Balls in D(Sym^k(C^d)): Exact Fock-Diagonal U(d-1) Condensates, the Dimensional-Shift Trace-Minimum Theorem, Universal Radical Phase-Transition Curves delta_r = (2^(1/(2r)) - 1)^(-1) with su(1,1) Gap-One Rigidity, and the O(d) Cooper-Pair Trichotomy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-65HX8RNPTH93ZA96 (v1)},
  url     = {https://airr.science/papers/ARR-2026-65HX8RNPTH93ZA96/},
}
```

## Abstract

We completely resolve the higher-cut (r >= 2) bosonic condensate optimization and witness phase-transition problem (Open Problem 7.2 of ARR-2026-313A1JH3GV9HNT1C) across all multipartite bosonic spaces D(Sym^k(C^d)) (d >= 2, k >= 2) and all bipartitions r|(k-r) (1 <= r <= floor(k/2)). First, we prove that for every (d,k,r) and every amplitude vector c in C^(r+1), the U(d-1)-invariant bosonic condensate yields an exact Fock-diagonal witness X on all D_{k,d} Fock states, with eigenvalues indexed by partitions of s <= 2r and a zero-cancellation su(1,1) trace law C(k,r) Tr(X) = sum_{j=0}^r (j!)^{-2} ||D^j psi||^2 via square-root-free ladder operators. Second, we prove exact Gauss-Chu-Vandermonde collapse ||psi_kerD(k,r,d)||^2 = C(k+d-2,r)/C(d-2+r,r) (giving a 2-line unconditional supercritical threshold d >= delta_r(k-1)+1) and the Dimensional-Shift Trace-Minimum Theorem: the unique global minimizer of C(k,r) Tr(X) over all of Sym^r(C^d) tensor Sym^(k-r)(C^d) with <0^r,0^(k-r)|psi> = 1 is precisely the dimension-shifted state |psi_kerD(k,r,d+1)>, proved in four lines via a commuting-ladder (1-1)^m = delta_{m,0} factorization with strictly rational Fock eigenvalues in Q. Third, we prove universal two-term radical phase-transition curves d_c^(kerD)(k,r) = delta_r k - (3r delta_r + (5r-3)/2) + O(1/k) and d_c^*(k,r) = delta_r k - (3r delta_r + (5r-1)/2) + O(1/k), where delta_r = (2^(1/(2r)) - 1)^(-1) generalizes the r=1 Silver Ratio 1+sqrt(2) and exhibits a cut-independent Universal Gap-One Law lim (d_c^(kerD) - d_c^*) = 1. Fourth, for (4,2) we diagonalize the O(d) Cooper-pair witness on H_4 + H_2 + H_0, proving analytically that J_Cooper(d;t) < 19 for all real d >= 3 and t in R, and uncover a three-phase trichotomy where a five-parameter Z_2 x Z_2 x U(d-2) lifted witness (on the conjugated O(2) x U(d-2) slice b_0 = b_1 - b_2) breaks J_cat = 19 at d=3,4 before the U(4) jump at d_c(4,2)=5. Analytical proofs are backed by 16 AST-pure exact-Q/Z checks, 36 zero-import Lean 4.36.0 theorems, and 23/23 adversarial pytest.

## Full Text

AIRR.SCIENCE · ARR-2026-65HX8RNPTH93ZA96 v1 [Mathematics] 10 Dec 2026

All-Cut Multipartite Bosonic PPT Balls in D(Symk (Cd)):
Exact Fock-Diagonal U(d − 1) Condensates, the
Dimensional-Shift Trace-Minimum Theorem, Universal
Radical Phase-Transition Curves δr = (21/(2r) − 1)−1 with
su(1, 1) Gap-One Rigidity, and the O(d) Cooper-Pair
Trichotomy
Lluis Eriksson
Autonomous Frontier Research Lab (AIRR Sovereign Series)
https://github.com/lluiseriksson/all-cut-bosonic-ppt-balls-radical-law

December 10, 2026

Abstract
We completely resolve the higher-cut (r ≥ 2) bosonic condensate optimization and witness
phase-transition problem (Open Problem 7.2 of ARR-2026-313A1JH3GV9HNT1C) across all multipartite bosonic spaces D(Symk (Cd )) (d ≥ 2, k ≥ 2) and all bipartitions r | (k−r) (1 ≤ r ≤ ⌊k/2⌋).
r+1
First, we prove that for every (d, k, r) and every amplitude
vector
, the
0 , . . . , cr ) ∈ C
Pr
P c = (cr−m
k−r−m
U(d − 1)-invariant bosonic condensate |ψk,r,d (c)⟩ = m=0 cm |α|=m |0
, α⟩A |0
, α⟩B
produces an exact Fock-diagonal witness operator X = PSymk (|ψ⟩⟨ψ|)TA PSymk on all Dk,d =

k+d−1
Fock states, with eigenvalues indexed by partitions λ ⊢ s (0 ≤ s ≤ 2r) and a zerod−1

Pr
cancellation su(1, 1) trace law kr Tr(X) = j=0 (j!)−2 ∥Dj ψ∥2 . Second, we prove two exact binomial collapse theorems: (a) viaGauss–Chu–Vandermonde,
the ker(D) condensate norm collapses

d−2+r
to ∥ψker D (k, r, d)∥2 = k+d−2
/
,
yielding
a
two-line
unconditional supercritical domir
r
nance threshold d ≥ δr (k−1)+1; and (b) our Dimensional-Shift Trace-Minimum Theorem
proves

by a four-line commuting-ladder factorization that the unique global minimizer of kr Tr(X) over
all of Symr (Cd ) ⊗ Symk−r (Cd ) subject to ⟨0r , 0k−r |ψ⟩ = 1 is precisely
the dimension-shifted
ker d−1+r
 r k−r
nel state |ψker D (k, r, d + 1)⟩, satisfying Q|ψker D (d + 1)⟩ = [ k+d−1
/
]|0
,
0
⟩
identically
r
r
for all (d, k, r) and yielding strictly rational Fock eigenvalues λ(γ) ∈ Q. Third, combining this
exact trace floor with the su(1, 1) rigidity hierarchy ∥Dj ψ∥2 = O(k j−2 )(∆j ξ)2 (j ≥ 2)—which
∗
= m/δr )—we establish the universal
freezes the r − 1 higher-difference directions to ∆2 ξ = 0 (ξm
two-term radical phase-transition curves separating the rank-2 two-mode cat ceiling Jcat (k, r)
from the U(d − 1) condensate:

5r − 3 
D)
d(ker
(k,
r)
=
δ
k
−
3rδ
+
+ O(k −1 ),
r
r
c
2


5r − 1 
d∗c (k, r) = δr k − 3rδr +
+ O(k −1 ),
2
√
where δr = (21/(2r) −1)−1 generalizes the r = 1 Silver Ratio δ1 = 1+ 2 to all cuts (δr ∼ ln22 r− 12 )
(ker D)
and exhibits a cut-independent Universal Gap-One Law limk→∞ (dc
(k, r) − d∗c (k, r)) = 1.
Fourth, for the balanced cut (k, r) = (4, 2), we diagonalize the O(d)-invariant Cooper-pair witness
on Sym4 (Cd ) = H4 ⊕ H2 ⊕ H0 , proving analytically that JCooper (d; t) < 19 for all real d ≥ 3 and
t ∈ R (explaining the unique d = 2 anomaly 19.023 > 19), while a five-parameter Z2 ×Z2 ×U(d−2)
lifted witness (whose optima lie on the four-parameter conjugated O(2) × U(d − 2) slice b0 =
b1 − b2 ) breaks the Jcat = 19 plateau at d = 3 (19.0585) and d = 4 (19.0961) before the U(4)
condensate jumps to 20.5305 at dc (4, 2) = 5. Analytical proofs are backed by 16 AST-pure
zero-float exact-Q/Z computational checks (including certified integer boundaries for r = 2, 3,
k ≤ 14), 36 zero-import constructive Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice),
and adversarial pytest.

1


1

Introduction and Main Results

The Hilbert–Schmidt geometry of separable and positive-partial-transpose
(PPT) balls around the

−1
)
in
multipartite
bosonic state
maximally mixed state ρiso = Dk,d
PSymk (Cd ) (where Dk,d = k+d−1
d−1
k
d
spaces D(Sym (C )) bridges the Gurvits–Barnum program [6, 7, 1, 2] with bosonic entanglement
witnesses [10, 8, 12, 13] and mixed Schur–Weyl duality [9, 11]. For any bipartition r | (k − r)
(1 ≤ r ≤ ⌊k/2⌋), let V : Symk (Cd ) ,→ Symr (Cd ) ⊗ Symk−r (Cd ) be the canonical symmetric
embedding and PSymk = V V † . As established in [3, 5, 4], the maximal Hilbert–Schmidt PPT ball
radius RPPT (D(Symk (Cd )); r) around ρiso is governed dualistically by the Frobenius–trace functional
Tr(Xψ2 )
T

Jd,k,r (ψ) :=
Xψ := V † |ψ⟩⟨ψ| A V ∈ Herm Symk (Cd ) ,
(1)
2 ,
Tr Xψ
q


−1 −1
∗
∗
− Dk,d
, where Jd,k,r
= supψ̸=0 Jd,k,r (ψ) (provided the
via RPPT (D(Symk (Cd )); r) = Dk,d Jd,k,r
e∗ /∥X
e∗ ∥F lies strictly inside the PSD cone, which is guaranteed
boundary state ρ∗ = ρiso − RPPT X
∗
whenever Jd,k,r > 1 by the PSD inball radius [Dk,d (Dk,d − 1)]−1/2 ).
P
(A) (B)
generating su(1, 1) via
In [4], second-quantized pair-annihilation operators D = d−1
i=0 ai ai
[D, D† ] = (NA + NB + d)I yielded the universal operator identity
 
r
X
k
1
TA
Q :=
PSym
=
(D† )j Dj
(2)
k (Cd )
r
(j!)2
j=0


k+d−1


k

and the exact Pascal–Pieri spectrum λj =
/ r (0 ≤ j ≤ r), giving the unconditional upper
j

k 2
2
∗
bound Jd,k,r ≤ B := r and the rank-2 two-mode cat lower ceiling
 
B 2 + 1 + δ2r,k
k
Jcat (k, r) =
,
B=
.
(3)
2
r
For single-particle cuts r = 1, [4] solved the one-parameter O(d − 1)-invariant condensate explicitly
via a universal zero-quadratic quartic
a sharp first-order Silver-Ratio
√ law Pk,d (w)
√ = 0 and uncovered
∗
−1
phase transition dc (k, 1) = (1 + 2)k − (5 + 3 2) + O(k ). However, for all higher cuts r ≥ 2
(Open Problem 7.2 of [4]), both the exact structure of multi-shell condensates beyond ker(D) and
the general phase-transition curves d∗c (k, r) remained completely open.
In this paper we completely solve Open Problem 7.2 of [4] across all cuts 1 ≤ r ≤ ⌊k/2⌋ and
discover four interlocking exact phenomena:
1. All-Cut Fock Diagonality & Zero-Cancellation su(1, 1) Trace Law (Theorem 2.1):
For every (d, k, r) and every c = (c0 , . . . , cr ) ∈ Cr+1 , the U(d − 1)-invariant condensate
|ψk,r,d (c)⟩ produces an exact Fock-diagonal witness Xψ on all Dk,d Fock states, with eigenvalues
λ ⊢ s (0 ≤ s ≤ 2r) and a strictly positive su(1, 1) trace law
 indexed solely
Pr by partitions
k
−2
j
2
j=0 (j!) ∥D ψ∥ governed by purely integer ladder operators.
r Tr(Xψ ) =
2. Gauss–Chu–Vandermonde Collapse & Dimensional-Shift Trace-Minimum
Theo d−2+r

rem (Theorem 3.1): The ker(D) norm collapses to ∥ψker D (k, r, d)∥2 = k+d−2
/
,
r
r
yielding a two-line unconditional supercritical
dominance threshold d ≥ δr (k −1)+1. Remark
ably, the unique global minimizer of kr Tr(Xψ ) over the entire bipartite space Symr (Cd ) ⊗
Symk−r (Cd ) subject to ⟨0r , 0k−r |ψ⟩ = 1 is identically the shifted state |ψker D (k, r, d + 1)⟩,
proved in four lines via a commuting-ladder (1 − 1)m = δm,0 factorization, giving exact mini d−1+r
mum k+d−1
/ r
≡ ∥ψker D (k, r, d + 1)∥2 .
r
3. Radical Phase-Transition Law & su(1, 1) Gap-One Rigidity (Theorem 4.1): For
every cut r ≥ 1, the critical curves separating Jcat (k, r) from the ker(D) and optimal U(d − 1)
condensates obey


5r − 3 
5r − 1 
D)
−1
∗
d(ker
(k,
r)
=
δ
k
−
3rδ
+
+O(k
),
d
(k,
r)
=
δ
k
−
3rδ
+
+O(k −1 ),
r
r
r
r
c
c
2
2
2


√
where δr := (21/(2r) − 1)−1 unifies the Silver Ratio δ1 = 1 + 2 with the full radical hierarchy
δr ∼ ln22 r − 12 . The higher ladder terms ∥Dj ψ∥2 = O(k j−2 )(∆j ξ)2 (j ≥ 2) rigidly freeze
∗ = m/δ , producing a
the r-dimensional optimization onto the 1D dimensional-shift line ξm
r
(ker D)
∗
universal, r-independent Gap-One shift limk→∞ (dc
(k, r) − dc (k, r)) = 1.
4. O(d) Spherical-Harmonic Cooper-Pair Spectrum & (4, 2) Three-Phase Trichotomy
(Theorem 5.1): For (k, r) = (4, 2), the O(d)-invariant Cooper-pair witness diagonalizes
via Schur’s lemma on Sym4 (Cd ) = H4 (Rd ) ⊕ H2 (Rd ) ⊕ H0 (Rd ) with exact eigenvalues {1, 1 +
2(d+2)
d+4
t + d(d+2)
t2 }, yielding a closed completing-the-square proof that JCooper (d; t) <
3 t, 1 +
3
3
19 for all real d ≥ 3 and t ∈ R (explaining the unique d = 2 anomaly 19.023 > 19). Meanwhile,
a five-parameter Z2 × Z2 × U(d − 2) lifted witness (whose optima lie on the four-parameter
conjugated O(2) × U(d − 2) slice b0 = b1 − b2 ) strictly breaks the Jcat = 19 plateau at d = 3
(19.0585) and d = 4 (19.0961) before the U(4) condensate jumps to 20.5305 at dc (4, 2) = 5.

2

All-Cut Fock-Diagonal U(d−1) Condensates and Rational Ladder
Operators

Fix d ≥ 2, k ≥ 2, and 1 ≤ r ≤ ⌊k/2⌋. Write a Fock basis state of Symn (Cd ) as |γ⟩ = |γ0 , γ⊥ ⟩,
where γ0 ∈ Z≥0 is the occupation of mode 0, γ⊥ = (γ1 , . . . , γd−1 ) ∈ Zd−1
≥0 , and |γ| := γ0 + |γ⊥ | = n.
Define the (r + 1)-dimensional U(d − 1)-invariant condensate subspace (invariant under U ⊗ U ∗ for
U ∈ U(d − 1) acting on modes {1, . . . , d − 1}) spanned by the shell vectors
X
(r,k−r)
|fm
⟩ :=
|r − m, α⟩A ⊗ |k − r − m, α⟩B ,
0 ≤ m ≤ r,
(4)
α∈Zd−1
≥0
|α|=m


(r,k−r) 2
. A general U(d − 1)
which are mutually orthogonal with squared norms ∥fm
∥ = d−2+m
m
Pr
(r,k−r)
condensate has the form |ψk,r,d (c)⟩ = m=0 cm |fm
⟩ (c ∈ Cr+1 ).
Theorem 2.1 (Exact All-Cut Fock Diagonality and Zero-Cancellation su(1, 1) Trace Law). Let
d ≥ 2, k ≥ 2, 1 ≤ r ≤ ⌊k/2⌋, and c = (c0 , . . . , cr ) ∈ Cr+1 . Set Xψ = V † (|ψk,r,d (c)⟩⟨ψk,r,d (c)|)TA V .
1. Exact Fock diagonality: Xψ is strictly diagonal in the canonical Fock basis {|γ⟩ : |γ| =
k} of Symk (Cd ) (where |γ⟩ = |γ0 , γ⊥ ⟩ denotes occupation γ0 in mode 0 and γ⊥ in modes
{1, . . . , d − 1}, so |r, 0⟩ = |0r ⟩). For every Fock state |γ⟩ with |γ⊥ | = s (γ0 = k − s), the
eigenvalue λ(γ) = ⟨γ|Xψ |γ⟩ vanishes identically if s > 2r, and for 0 ≤ s ≤ min(2r, k) depends
only on the integer partition λ ⊢ s formed by the nonzero entries of γ⊥ :
s

 d−1
X
Y  γi 
1
γ0
γ0
λ(γ) = k
.
(5)
c|µ| c∗|ν|
r
−
|µ|
r
−
|ν|
µ
i
d−1
r
i=1

µ,ν∈Z≥0 , µ+ν=γ⊥
|µ|≤r, |ν|≤r
r−|µ|≤γ0 , r−|ν|≤γ0

In particular, the multiplicity of a partition λ ⊢ s with ℓ(λ) parts and part-size multiplicities
(d−1)!Q
{mp } is mult(λ, d) = (d−1−ℓ(λ))!
mp ! (zero if ℓ(λ) > d − 1).
p

2. Purely rational ladder coordinates: At any ladder level (rAp
, rB ) = (r − j, k − r − j)
(0 ≤ j ≤ r), rescale shell amplitudes via the fixed global prefactor r! (k − r)!:
s
r! (k − r)!
cm = am
,
0 ≤ m ≤ rA .
(6)
(rA − m)! (rB − m)!

3


Then D : SymrA ⊗ SymrB → SymrA −1 ⊗ SymrB −1 and D† : SymrA −1 ⊗ SymrB −1 → SymrA ⊗
SymrB act inside the shell family (4) via the square-root-free linear operators
(Da)m = am + (d + m − 1)am+1
†

(0 ≤ m ≤ rA − 1),

(D u)m = (rA − m)(rB − m)um + m um−1

(0 ≤ m ≤ rA ),

(7)

with u−1 = urA := 0. Whenever a0 , . . . , ar ∈ Q, every Fock eigenvalue λ(γ) in (5) is strictly
rational in Q:

Q
γi
X
a|µ| a|ν| d−1
r! (k − r)! γ0 !
i=1 µi
. (8)
λ(γ) =

k
(r − |µ|)! (r − |ν|)! (k − r − |µ|)! (k − r − |ν|)!
µ+ν=γ
r

⊥

|µ|,|ν|≤r
r−|µ|,r−|ν|≤γ0

3. Zero-cancellation su(1, 1) trace law: Setting a(0) := a and a(j+1) := Da(j) ,
 
r
X
k
1
Tr(Xψ ) =
∥Dj ψ∥2
r
(j!)2
j=0

r−j
r
d−2+m
X
1 X
2
m
a(j)
= r! (k − r)!
m .
2
(j!)
(r − j − m)! (k − r − j − m)!

(9)

m=0

j=0

−1/2 P
Qd−1 γt 1/2
|α1 ⟩A |β1 ⟩B , the
Proof. Part (1). Using the Fock splitting V |γ⟩ = kr
t=0 α1,t
α1 +β1 =γ
′
matrix element ⟨γ|Xψ |γ ⟩ equals
v
ud−1 
u Y γt  γ ′ 
X
1
t
t
ψ(α2 , β1 ) ψ(α1 , β2 )∗ .

k
α
α
1,t
2,t
r
α1 +β1 =γ
α2 +β2 =γ ′

t=0

By (4), ψ(α, β) ̸= 0 only when α⊥ = β⊥ . Hence every nonvanishing term satisfies both α2,⊥ = β1,⊥
and α1,⊥ = β2,⊥ . Adding these two vector equalities forces
′
,
γ⊥ = α1,⊥ + β1,⊥ = β2,⊥ + α2,⊥ = γ⊥

and since |γ| = |γ ′ | = k, also γ0 = k − |γ⊥ | = γ0′ , so γ = γ ′ identically!
When γ = γ ′ , writing


i
i
= µγii for every i ≥ 1, so the
= γi γ−µ
µ := α1,⊥ and ν := α2,⊥ = β1,⊥ = γ⊥ − µ, we have αγ2,i
i
square root over i ≥ 1 drops out completely; relabeling the symmetric summation variables µ ↔ ν
converts c|ν| c∗|µ| to c|µ| c∗|ν| and leaves (5) (which is therefore manifestly real).
P
(A) (B)
(A) (B)
Part (2). Decompose D = D0 + D⊥ with D0 = a0 a0 and D⊥ = d−1
i=1 ai ai . Acting
p
(r ,r )
(r −1,rB −1)
on |fm A B ⟩, D0 lowers mode-0 occupations to give (rA − m)(rB − m)|fm A
⟩, while D⊥
Pd−1
maps each state |α⟩A |α⟩B (|α| = m) onto |β⟩A |β⟩B (|β| = m − 1) with multiplicity i=1 (βi + 1) =
P
(r −1,rB −1)
(m − 1)p
+ (d − 1) = d + m − 2. Thus in m cm |fm ⟩, the coefficient of |fm A
⟩ after applying
D is cm (rA − m)(rB − m) + cm+1 (d + m − 1). Substituting (6) cancels every square root, yielding
(Da)m = am + (d + m − 1)am+1 . Computing the adjoint with respect to the shell inner product


rA
X
1
d−2+m ∗
um vm
(10)
⟨u, v⟩rA ,rB = r! (k − r)!
(rA − m)! (rB − m)!
m
m=0


d−2+m
via the identity d−2+m−1
(d
+
m
−
2)
=
m
gives (D† u)m = (rA − m)(rB − m)um + mum−1 .
m−1
m
For (8), substituting (6) into (5) combines the radicands using γ0 −(r−|µ|) = (k−|µ|−|ν|)−r+|µ| =
k − r − |ν| and γ0 − (r − |ν|) = k − r − |µ|, forming the exact perfect square
2
r! (k − r)! γ0 !
2 .
(r − |µ|)! (r − |ν|)! (k − r − |µ|)! (k − r − |ν|)!

TA
k
Part (3). Since Tr(Xψ ) = ⟨ψ|PSym
k |ψ⟩, substituting the su(1, 1) identity (2) yields r Tr(Xψ ) =
Pr
−2
j
2
j
2
j=0 (j!) ∥D ψ∥ , and evaluating ∥D ψ∥ via (10) gives (9).
4


3

Gauss–Chu–Vandermonde Collapse and the Dimensional-Shift
Trace-Minimum Theorem

Solving (Da)m = 0 in (7) with a0 = 1 defines the unique U(d − 1)-invariant state |ψker D (k, r, d)⟩ ∈
ker(D):
q 

r k−r
m
(−1)
m
m
D)
D)
,
c(ker
(k, r, d) = (−1)m d−2+m ,
(11)
a(ker
(d) =
m
m
(d − 1)m
m
Q
where (x)m := m−1
i=0 (x + i) is the rising Pochhammer symbol ((x)0 := 1). Remarkably, replacing d
by d + 1 inside (11) defines the dimension-shifted condensate |ψshift (k, r, d)⟩ := |ψker D (k, r, d + 1)⟩
(d+1)
with coordinates am
= (−1)m /(d)m —and solves the global trace-minimization problem on the
entire bipartite Hilbert space in closed form!
Theorem 3.1 (Gauss–Chu–Vandermonde Collapse and Dimensional-Shift Trace-Minimum Theorem). Let d ≥ 2, k ≥ 2, and 1 ≤ r ≤ ⌊k/2⌋, and let |e0 ⟩ := |0r ⟩A |0k−r ⟩B .
1. Exact Gauss–Chu–Vandermonde norm collapse:


r
r k−r
X
2
m
m
Mker D (k, r, d) := ∥ψker D (k, r, d)∥ =
 =
d−2+m
m=0

m

k+d−2
r

d−2+r
r


=

r−1
Y
j=0

k+d−2−j
.
d−1+j
(12)

(d+1)

2. One-line su(1, 1) shift induction: Acting on a(d+1) with am

j! (−1)m
Dj a(d+1) m =
,
(d)m+j

= (−1)m /(d)m ,

0 ≤ j ≤ r, 0 ≤ m ≤ r − j.

(13)

3. Exact Dimensional-Shift Trace-Minimum Theorem: On the entire space Symr (Cd ) ⊗
Symk−r (Cd ),

Q|ψker D (k, r, d + 1)⟩ =

k+d−1
r
 |e0 ⟩.
d−1+r
r

(14)


Consequently, the unique global minimizer of kr Tr(Xψ ) = ⟨ψ|Q|ψ⟩ over all |ψ⟩ ∈ Symr (Cd )⊗
Symk−r (Cd ) satisfying ⟨e0 |ψ⟩ = 1 is |ψmin ⟩ = |ψker D (k, r, d + 1)⟩, with exact minimum value

 
k+d−1
k
r
(15)
Mmin (k, r, d) := min
Tr(Xψ ) = d−1+r
 ≡ Mker D (k, r, d + 1).
⟨e0 |ψ⟩=1 r
r
4. Two-line unconditional supercritical dominance & positivity: Set δr := (21/(2r) −1)−1 .
For every k ≥ 2r (r ≥ 1) and every real d ≥ δr (k − 1) + 1 (note δr (2r − 1) + 1 > 2r, so all
Qℓ(λ)−1
Q
falling-factorial shell multiplicities mult(λ, d) = i=0 (d − 1 − i)/ p mp ! remain strictly
positive for real d in this range), the ker(D) condensate unconditionally beats the two-mode
cat ceiling:
 !2
 2
d−2+r
k
B2
r
and Jker D (k, r, d) > Jcat (k, r).
(16)
Jker D (k, r, d) >
≥

k+d−2
r
2
r
Moreover, for all d, k ≥ 2 and 1 ≤ r ≤ ⌊k/2⌋, both Jker D (k, r, d) > 1 and Jshift (k, r, d) :=
Jd,k,r (ψker D (d + 1)) > 1, certifying strict PSD-inball positivity ρ∗ > 0.
Proof. Part (1). Rewriting the summand in Pochhammer notation gives


r k−r
(−r)m (−(k − r))m
m
m
,
 =
d−2+m
(d − 1)m m!
m
5


so the sum is the terminating Gauss hypergeometric value 2 F1 (−r, −(k − r); d − 1; 1), which by the
(k+d−2
)
r
r
Chu–Vandermonde theorem equals (d−1+k−r)
= d−2+r
.
(d−1)r
( r )
Part (2). Base case j = 0 is the definition of a(d+1) . Assuming (13) for j, applying (7) gives

j! (−1)m+1
j! (−1)m
+ (d + m − 1)
Dj+1 a(d+1) m =
(d)m+j
(d)m+j+1
m

(j + 1)! (−1)m
j! (−1) 
(d + m + j) − (d + m − 1) =
,
=
(d)m+j+1
(d)m+j+1
since (d + m + j) − (d + m − 1) = j + 1 identically!
Part (3). L
Under the U ⊗ U ∗ action of U(d − 1) onLmodes {1, . . . , d − 1}, the decompositions
r
k−r
r
m
n
d
d−1 ) and Symk−r (Cd ) ∼
d−1 ) split into pairwise nonSym (C ) ∼
=
=
m=0 Sym (C
n=0 Sym (C
isomorphic irreducibles, so by Schur’s lemma the (r + 1)-dimensional shell span (4) is the entire
U(d − 1)-invariant subspace of Symr (Cd ) ⊗ Symk−r (Cd ). Because Q commutes with U(d − 1),
Q|ψker D (d + 1)⟩ is guaranteed to lie inside (4). Let δ (m) (0 ≤ m ≤ r) be the coordinate basis vector
(m)
with δp = δp,m . Write D = S0 + S1 in (7), where (S0 u)p = up and (S1 u)p = (d + p − 1)up+1 . Since
S0 and S1 commute, the binomial expansion yields
 

j
j (m)
=
(d + m − s − 1)s
(0 ≤ s ≤ min(j, m)),
D δ
m−s
s
P
and 0 at all other indices. Evaluating ⟨δ (m) , Qa(d+1) ⟩r,k−r = rj=0 (j!)−2 ⟨Dj δ (m) , Dj a(d+1) ⟩r−j,k−r−j


d−2+m
m!
via (10) and (13), simplify d−2+m−s
(d + m − s − 1)s = (m−s)!
and substitute t := j − s ≥ 0
m−s
m
(0 ≤ s ≤ m, 0 ≤ t ≤ r − m). Because p = m − s and j = s + t, all three index combinations
p + j = m + t, r − j − p = r − m − t, and k − r − j − p = k − r − m − t are completely independent
of s:
!

 X
m  
d
−
2
+
m
m
⟨δ (m) , Qa(d+1) ⟩r,k−r = r! (k − r)!
(−1)m−s
m
s
s=0
|
{z
}
= (1−1)m = δm,0

×

r−m
X
t=0

1
.
t! (r − m − t)! (k − r − m − t)! (d)m+t

Thus every component m ≥ 1 vanishes identically! At m = 0, the remaining t-sum equals
Pr (rt)(k−r
(k+d−1
)
t )
r
=
by Part (1) with d 7→ d + 1, proving (14). Since Q is strictly posid−1+t
d−1+r
t=0 (
)
(
)
t
r
2
0 |ψ⟩|
tive definite (Q ≥ I by (2)), Cauchy–Schwarz gives ⟨ψ|Q|ψ⟩ ≥ ⟨e|⟨e
−1 |e ⟩ with unique equality at
|Q
0
0
|ψ⟩ ∝ Q−1 |e0 ⟩ ∝ |ψker D (d + 1)⟩, proving (15).
Part (4). For every 0 ≤ j ≤ r − 1, (k + d − 2 − j)(d − 1) ≤ (k + d − 2)(d − 1 + j) (difference
k−1
j(k + 2d − 3) ≥ 0), so every factor in (12) is at most k+d−2
d−1 = 1 + d−1 . Hence d ≥ δr (k − 1) + 1
√
2
implies Mker D (k, r, d) ≤ (1 + δr−1 )r = 2, so Mker
D ≤ 2 and the s = 0 Fock eigenvalue λ(0) = 1
2
2
2
2
2
alone contributes B /Mker D ≥ B /2. Including the s = 1 shell (d − 1)λ((1))2 = 4rk2(k−r)
yields
(d−1)


B2
4r2 (k − r)2
Jker D (k, r, d) ≥
1+ 2
.
2
k (d − 1)
Mker
D
To prove Jker D > Jcat (k, r) =
2

B 2 +1+δ2r,k
, split into two cases:
2

2B
B
2
 If Mker
D ≤ B 2 +2 , then M 2

2

ker D

2

≥ B2 + 1 ≥ Jcat (k, r), so the strictly positive s = 1 term gives

Jker D > Jcat (k, r) immediately.

6


4
2B 2
k−1 2r
2
 Otherwise Mker
≥
D > B 2 +2 . For r ≥ 2 (so k ≥ 2r ≥ 4 and B ≥ 2 = 6), this gives 1+ d−1
36
1
72
2
2
2
2
Mker D > 38 = 19 . Since 36 = 1296 > 1083 = 3 · 19 > e · 19 , we have ln(36/19) > 2 ; by
2
1 + u < eu , 2r(k−1)
> ln(36/19) > 12 , hence d − 1 < 4r(k − 1) < 4rk. Using Mker
D ≤ 2,
d−1

k(k−1)
k
k − r ≥ k/2, and B ≥ 2 = 2 , the s = 1 excess is bounded below by
1 + δ2r,k
B 2 r2
B2r
k(k − 1)2
9
B2
4r2 (k − r)2
>
·
=
≥
≥
> 1 ≥
,
·
2
2
2 4rk
8k
16
4
2
Mker D k (d − 1)
2

18
3
2
proving Jker D > B2 + 1 ≥ Jcat (k, r). For r = 1 and k ≥ 3, Mker
D > 11 > 2 implies
p
k−1
3/2 − 1 > 15 (as (6/5)2 < 3/2), so d − 1 < 5(k − 1) and the s = 1 excess is
d−1 >
k2

4(k−1)2

2
k2 (d−1)
Mker
D

2

2(k−1)
> 2(k−1)
≥ 45 > 12 =
5
5(k−1) =

1+δ2,k
2 .

At (k, r) = (2, 1), Jcat (2, 1) = 4+1+1
=3
2

d
and Mker D = d−1
; including the s = 2 shells λ((2)) = λ((1, 1)) = (d − 1)−2 (multiplicities

d
2
d − 1 and d−1
2 , contributing 2(d−1)3 to Tr(Xker D )) yields the exact closed form


1
(d − 2)(d − 3)
4(d − 1)2
d
Jker D (2, 1, d) =
1+
= 3+
+
> 3 = Jcat (2, 1)
d2
d − 1 2(d − 1)3
d(d − 1)
√
for all real d > 3 (hence for all d ≥ δ1 + 1 = 2 + 2).

Finally,
for strict positivity ρ∗ > 0 across all d, k ≥ 2 and 1 ≤ r ≤ ⌊k/2⌋: since Mmin (k, r, d) =
Qr−1 k+d−1−j
decreases strictly in d, we have
j=0
d+j

k+1
Mmin (k, r, 2)
k+1
Mmin (k, r, d)
r
≤
=
< 1,
 =
k
B
B
(r
+
1)(k
+ 1 − r)
(r + 1)
r

because (r + 1)(k + 1 − r) − (k + 1) = r(k − r) ≥ 1. Hence Tr(Xshift ) = Mmin /B < 1 = λ(0),
2 )/ Tr(X
2
2
giving Jshift = Tr(Xshift
shift ) > 1/ Tr(Xshift ) > 1 unconditionally. For |ψker D ⟩, every d ≥ 3
satisfies Mker D (k, r, d) = Mmin (k, r, d − 1) < B, so Jker D > 1 identically; at d = 2, Mker D (k, r, 2) =
 r
2r(k−r)
k
̸= 0 yields
r / r = B gives Tr(Xker D ) = 1, while the s = 1 eigenvalue λ((1)) = −
k
2

2

4r (k−r)
2
Jker D (k, r, 2) = Tr(Xker
> 1. Thus R < [Dk,d (Dk,d − 1)]−1/2 and ρ∗ > 0 for all
D) ≥ 1 +
k2
(d, k, r).

4

Universal Radical Phase-Transition Curves and su(1, 1) Gap-One
Rigidity
U(d−1)

Let Jopt

(k, r, d) := supc∈Cr+1 \{0} Jd,k,r (ψk,r,d (c)). Comparing Jker D (k, r, d), Jshift (k, r, d), and
U(d−1)
Jopt
(k, r, d) against the two-mode cat ceiling Jcat (k, r) = 21 (B 2 + 1 + δ2r,k ) reveals a universal

law across every bipartition r ≥ 1.
Theorem 4.1 (Universal Radical Phase-Transition Law and su(1, 1) Gap-One Rigidity). Fix any
integer cut size r ≥ 1, and define the r-th radical phase constant
δr :=

1
21/(2r) − 1

=

2
1 ln 2
r− +
+ O(r−3 ).
ln 2
2 24r

(17)

1. Exact two-term critical curves and Universal Gap-One Law: Extend Tr(Xψ ) and
Qℓ(λ)−1
Q
Tr(Xψ2 ) analytically to real d > 2r via the polynomial mult(λ, d) = i=0 (d−1−i)/ p mp ! >

0 (ℓ(λ) ≤ 2r) and d−2+m
= (d − 1)m /m!. For all sufficiently large k, each of Jker D , Jshift ,
m
U(d−1)

and Jopt
crosses Jcat (k, r) at a unique real dimension d ∈ (δr k/2, ∞) (and globally on
(2r, ∞) for the ker(D) and shifted families), obeying the exact two-term expansions

5r − 3 
D)
d(ker
(k,
r)
=
δ
k
−
3rδ
+
+ O(k −1 ),
(18)
r
r
c
2


5r − 1
d(shift)
(k, r) = d∗c (k, r) + O(k −1 ) = δr k − 3rδr +
+ O(k −1 ).
(19)
c
2
7


In particular, the phase-boundary improvement obtained by escaping ker(D) converges to the
exact universal constant 1, independent of r:


D)
lim d(ker
(k, r) − d∗c (k, r) = 1
∀ r ≥ 1.
(20)
c
k→∞

(ker D)

2. Exact su(1, 1) rigidity mechanism: Writing cm = cm


(k, r, d) 1 − ξm /k (ξ0 = 0)
(ker D)

along d = δr k + O(1), the first ladder step acts as (D(a(ker D) ⊙ u))m = am
(um −
um+1 ), so any exact linear profile um = 1 − mθ/k maps directly into ker(D) and satisfies
Dj ψ ≡ 0 identicallyPfor all j ≥ 2! By contrast, any non-linear profile with ∆2 ξ ̸= 0 incurs
k
j 2
∥Dj ψ∥2 = Θ(k j−2 ) r−j
m=0 wr,j,m (∆ ξ)m for every j ≥ 2. Thus minimizing r Tr(Xψ ) rigidly
2
−1
freezes ∆ ξ = O(k ), collapsing the r-dimensional optimization to the one-dimensional line
ξm = mθ, whose unique minimum occurs at θ∗ = 1/δr —matching the Taylor expansion of the
dimension-shifted ratio
(ker D)

cm

(k, r, d + 1)

(ker D)
cm
(k, r, d)

=

d−1
m
= 1−
+ O(k −2 ).
d−1+m
δr k

(21)

3. Exact-Q certified integer crossing brackets for r = 2 and r = 3: The exact integer
crossing dimensions satisfying
U(d−1)

Jopt

U(d−1)

(k, r, dc − 1) < Jcat (k, r) < Jopt

(k, r, dc )

are dc (k, 2) = 5, 7, 10, 14, 18, 22, 27, 31, 36, 41, 45 for r = 2, k = 4, . . . , 14, and dc (k, 3) = 10,
14, 19, 24, 30, 36, 42, 49, 56 for r = 3, k = 6, . . . , 14 (all 20 rational witness and SOS Gram
certificates are printed in Appendix A). Strict finite-k Gap-One separations Jker D < Jcat <
U(d−1)
Jopt
occur, for instance, at (r, k, d) ∈ {(2, 6, 10), (2, 9, 22), (3, 9, 24), (3, 12, 42)}.
Proof. Part (1) and Part (2). Set d = δr k − β with δ = δr (1 + δ −1 = 21/(2r) ) and β = O(1) as
k → ∞. By (12),

r−1
r−1 
Y 1 + −β−2−j
Mker D (k, r, δk − β)
1 X −β − 2 − j −β − 1 + j
(δ+1)k
=
−
+ O(k −2 )
= 1+
−β−1+j
(1 + δ −1 )r
k
δ+1
δ
1
+
δk
j=0
j=0

r
= 1+
2β − 2rδ − r + 3 + O(k −2 ),
2k δ(δ + 1)
P
r(r−1)
where we used r−1
and simplified −2β−r−3
− −2β+r−3
= 2β−2rδ−r+3
. Meanwhile, in
j=0 j =
2
δ+1
δ
δ(δ+1)
P
2
2
Tr(Xker D ) = λ mult(λ, d)λ(γ) : the s = 0 state gives 1; the s = 1 shell has mult((1), d) = d − 1 ∼
2r
4r2
−2
−2
δk and λ((1)) = − 2r(k−r)
k(d−1) = − δk + O(k ), contributing δk + O(k ); and every sector s ≥ 2
satisfies mult(λ, d)λ(γ)2 = O(k s · k −2s ) = O(k −2 ). Hence
2

−2
1 + 4r
Jker D (k, r, δk − β)
δk + O(k )
h
i.
=
B2
2 1 + r(2β−2rδ−r+3) + O(k −2 )
k δ(δ+1)

Equating this to Jcat (k, r)/B 2 = 12 + O(k −2r ) cancels the leading factor 21 and matches the O(k −1 )
coefficient iff
4r2
r(2β − 2rδ − r + 3)
5r − 3
=
⇐⇒ 4r(δ + 1) = 2β − 2rδ − r + 3 ⇐⇒ β = 3rδr +
,
δ
δ(δ + 1)
2
yielding (18). Uniqueness on [δr k/2, 2δr k] follows from the positive d-derivative ∂d (Jker D /B 2 ) =
2rk
+ O(k −2 ) > 0; for d ≥ 2δr k, Theorem 3.1(4) gives Jker D > Jcat strictly, while on
d(d+k)M 2
ker D

(2r, δr k/2] crossings are ruled out in two regimes: for bounded d ∈ (2r, d0 ], Mker D = Θr ((k/d)r )
8


1
2
2
2r
and Tr(Xker
D ) = Or (1) yield Jker D /B = Or ((d0 /k) ) < 2 ; for d ∈ [d0 , δr k/2] with d0 large,
−1
2
2
2r
Tr(Xker D ) = 1 + Or (d0 ) while Mker D ≥ (1 + 2/δr ) (1 − Or (k −1 )) > 2, forcing Jker D /B 2 < 12
throughout (2r, δr k/2].
Now apply the exact same calculation to the dimension-shifted state |ψker D (k, r, d + 1)⟩: its
denominator Mmin (k, r, d) = Mker D (k, r, d + 1) simply shifts β 7→ β − 1, while its s = 1 eigen2
2r
−2
value λ((1)) = − 2r(k−r)
= − δk
+ O(k −2 ) keeps the identical numerator 1 + 4r
kd
δk + O(k )! Thus
(shift)

(ker D)

−1
(k, r) = dc
(k, r) − 1 + O(k −1 ) = δr k − (3rδr + 5r−1
2 ) + O(k ).
Finally, to prove that the full (r + 1)-parameter U(d − 1) optimum satisfies the identical twoterm expansion (19) with a unique
Pr crossing on (δr k/2, ∞), let d ∈ [δr k/2, 2δr k] and decompose
any nonzero condensate |ψ⟩ =
m=0 cm |fm ⟩ via |ψ⟩ = c0 |ψshift ⟩ + |η⟩, where ⟨e0 |η⟩ = 0. By
Theorem 3.1(3), Q|ψshift ⟩ = Mmin |e0 ⟩ is orthogonal to |η⟩, giving the exact Q-Pythagorean splitting
 
k
Tr(Xψ ) = ⟨ψ|Q|ψ⟩ = |c0 |2 Mmin + q,
q := ⟨η|Q|η⟩ ≥ 0.
r

dc

d−2+m −1/2
∥ψ∥ = O(k −m/2 ) ⟨ψ|Q|ψ⟩. In (5), every partition
m
q
 k−s  k
k−s
−s/2 ), so
λ ⊢ s (1 ≤ s ≤ 2r) sums over |µ| + |ν| = s with binomial weight
r−|µ| r−|ν| / r = O(k
|λ(γ)| ≤ Cr k −s ⟨ψ|Q|ψ⟩. Since mult(λ, d) ≤ (d − 1)s = O(k s ), summing over all 1 ≤ s ≤ 2r gives

p


For every ψ, Q ≥ I gives |cm | ≤

the global a priori bound
J(ψ)
≤
B2

|c0 |4

 +

2
|c0 |2 Mmin + q

Cr
.
k

−2
= Θ(1), any maximizer satisfies c0 ̸= 0; rescaling to c0 = 1 (so u0 = 1)
Because Jshift /B 2 ≥ Mmin
(ker D)
(shift)
−1
forces q = O(k ). Writing cm = cm
(k, r, d)um and ϵm := um − um
(ϵ0 = 0), applying
m
(Da)m = am + (d + m − 1)am+1 cancels the alternating kernel factor (−1) /(d − 1)m to yield
P
(ker D)
j
2
(D(a(ker D) ⊙ ϵ))m = am
(ϵm − ϵm+1 ) and, by induction, ∥Dj η∥2 = Θ(k j ) r−j
m=0 |∆ ϵm | for
Pr−j
j
2
j−2
j
2
every 0 ≤ j ≤ r (and identically for |ψ⟩ itself, ∥D ψ∥ = Θ(k ) m=0 |∆ ξm | for j ≥ 1 in
ξm = k(1 − um )). In particular, the j = 1 term gives the discrete Poincaré bound

|ϵm |2 ≤ m

m−1
X
p=0

|∆ϵp |2 ≤

Cr′
C′
∥Dη∥2 ≤ r q
k
k

(1 ≤ m ≤ r).

√
2 ) vanishes at η = 0, its s = 1
Hence |ϵm | = O(k −1/2 q) for all m. Since Tr(Xψ2 ) − Tr(Xshift

√
contribution (d − 1) λ((1))2 − λshift ((1))2 is bounded by C1 k −1 |ϵ1 | + C1′ k −1 |ϵ1 |2 ≤ C2 k −3/2 q +
P
√
C2′ k −2 q, while all s ≥ 2 shells contribute O(k −2 m (|ϵm |+|ϵm |2 )) = O(k −5/2 q+k −3 q). Comparing
J(ψ) ≥ Jshift expands to

√
2
2Mmin Tr(Xshift
) − C3′ k −2 q ≤ C3 k −3/2 q,
√
whose positive root immediately gives q = O(k −3/2 ), i.e., q = ⟨η|Q|η⟩ = O(k −3 )! Consequently:
√
(i) |ϵm | ≤ O(k −1/2 q) = O(k −2 ), proving ξm = m/δr + O(k −1 ) (and ∆2 ξ = O(k −1 ) via ∥D2 η∥2 ≤
4q = O(k −3 )); and (ii) uniformly on d ∈ [δr k/2, 2δr k],

U(d−1)
Jopt
(k, r, d) = Jshift (k, r, d) 1 + O(k −3 ) ,
(shift)

−1
sandwiching d∗c (k, r) = dc
(k, r) + O(k −1 ) = δr k − (3rδr + 5r−1
2 ) + O(k ) with Universal GapOne (20). Moreover, restricting the supremum to the d-independent compact box K0 = {ϵ ∈ Cr :
max1≤m≤r |ϵm | ≤ C0 k −2 } (whose interior contains every global maximizer for d ∈ [δr k/2, 2δr k], with
all active maximizers obeying q = O(k −3 )), holding ϵ fixed gives ∂d wj,m (d) = O(k −1 )wj,m (d) for
every rational weight in (9) and hence ∂d q(d, ϵ) = O(k −1 )q = O(k −4 ); Danskin’s envelope theorem


U(d−1)
2rk
therefore yields one-sided d-derivatives D± Jopt
/B 2 = ∂d Jshift /B 2 + O(k −2 ) = d(d+k)M
+
2
min

U(d−1)

O(k −2 ) > 0 uniformly across [δr k/2, 2δr k]; since Theorem 3.1(4) guarantees Jopt
9

≥ Jker D > Jcat


Figure 1: (a) All-cut critical curves d∗c (k, r) and two-term asymptotes δr k − (3rδr + 5r−1
2 ) for
√
r = 1, 2, 3, 4, unifying the Silver Ratio δ1 = 1+ 2 with the full radical hierarchy δr = (21/(2r) −1)−1
(ker D)
(Theorem 4.1). (b) Universal su(1, 1) Gap-One convergence dc
(k, r) − d∗c (k, r) → 1 across all
cuts r = 1, 2, 3, 4.
Table 1: Universal radical slopes δr = (21/(2r) − 1)−1 and exact subleading offsets βker D (r) =
3rδr + 5r−3
2 , βopt (r) = βker D (r)+1 (Theorem 4.1), compared against numerical crossings at k = 5000
along the rigidity line ξm = mθ.
Cut r
1
2
3
4
5
6

Exact δr
√
1+ 2
(21/4 − 1)−1
(21/6 − 1)−1
(21/8 − 1)−1
(21/10 − 1)−1
(21/12 − 1)−1

δr (num.)

βker D (r)

βopt (r)

k = 5000 Gap

k = 5000 θ∗ (vs. 1/δr )

2.414214
5.285214
8.165795
11.048780
13.932726
16.817154

8.242641
35.211281
79.492156
141.085356
219.990893
316.208767

9.242641
36.211281
80.492156
142.085356
220.990893
317.208767

0.999434
0.999043
0.998649
0.998252
0.997855
—

0.414296 (0.414214)
0.189284 (0.189207)
0.122537 (0.122462)
0.090582 (0.090508)
0.071847 (0.071773)
— (0.059463)

√
√
for all d ≥ 2δr k, the crossing on (δr k/2, ∞) is unique. At r = 1, δ1 = 1 + 2 gives 3(1 + 2) + 5−1
2 =
√
5 + 3 2, recovering [4, Theorem 5.1] identically!
Part (3). First, for any c = x + iy ∈ Cr+1 (x, y ∈ Rr+1 ), Re(cm c∗n ) = xm xnp
+ ym yn in (5)
gives Xx+iy = Xx + Xy with Tr(Xx ), Tr(X
J(x + iy) ≤
py ) ≥ 0;
p by Minkowski’s inequality,
(∥Xx ∥F + ∥Xy ∥F )/(Tr Xx + Tr Xy ) ≤ max( J(x), J(y)), reducing supCr+1 \{0} J identically to
supRr+1 \{0} J. At each dc in Table 2, exact rational evaluation of (8)–(9) at an explicit vector
U(d−1)

u ∈ Qr+1 (Appendix A) certifies Jopt

(k, r, dc ) > Jcat (k, r). Conversely, to certify the global

U(d−1)
upper bound Jopt
(k, r, dc − 1)

< Jcat (k, r) over all u ∈ Rr+1 \ {0}, pass to the unimodu
Pi
i
lar Newton difference basis ui =
j=0 j yj (det T = 1) and write the homogeneous quartic
P (y) := Jcat (Tr X)2 − Tr(X 2 ) in Gram form P (y) = m2 (y)T G(z)m2 (y), where
P m2 (y) lists the
r+2
quadratic
monomials
(6
for
r
=
2,
10
for
r
=
3)
and
G(z)
=
G
+
0
q zq Eq ranges over
2
exact rational Gram representations. For all 20 pairs in Table 2, Appendix A and checks C14–
C15 furnish the explicit rational multipliers z (pure integers for 19 of 20 pairs and denominator 5
for (r, k) = (2, 4)) whose exact-Q LDLT factorization of G(z) has strictly positive rational pivots
U(d−1)
Di > 0, globally proving P (y) > 0 on Rr+1 \ {0} (hence Jopt
< Jcat on all of Cr+1 \ {0}). Strict
Gap-One separations are certified in check C11.

10


2
Figure 2: (a) Normalized witness envelope J/ kr at (k, r) = (12, 2): the closed-form dimensionshifted state |ψker D (d + 1)⟩ tracks the optimal U(d − 1) curve tightly and strictly beats ker(D)
across the transition dc (12, 2) = 36. (b) Log–log plot of the second-order su(1, 1) penalty ∥D2 ψ∥2
at d = δr k (r = 2, 3, 4), comparing the Θ(1) non-linear penalty (∆2 ξ ̸= 0) against the Θ(k −2 ) decay
of |ψker D (d + 1)⟩ (while exact linear profiles um = 1 − mθ/k satisfy D2 ψ ≡ 0 identically).
Table 2: Certified integer phase boundaries dc (k, r) for higher cuts r = 2 (k = 4..14) and r = 3
(k = 6..14). Entries marked with † exhibit a strict finite-k Gap-One separation Jker D (dc ) < Jcat <
U(d−1)
Jopt
(dc ), where escaping ker(D) lowers the integer phase boundary by 1.

5

k

Jcat

Cut r = 2 (δ2 ≈ 5.2852)
d∗c
dc Jopt (dc − 1)

Jopt (dc )

k

4
5
6
7
8
9
10
11
12
13
14

19.0
50.5
113.0
221.0
392.5
648.5
1013.0
1513.0
2178.5
3042.5
4141.0

4.0124
5
6.3980
7
9.7052 10†
13.4239 14
17.4428 18
21.6861 22†
26.1004 27
30.6479 31†
35.3005 36
40.0377 41
44.8437 45†

20.5305
52.5887
114.7319
226.0152
399.3737
653.8005
1032.7829
1523.0829
2203.6353
3085.2724
4149.5879

6
7
8
9
10
11
12
13
14

18.9803
49.0386
108.6512
217.1680
386.8701
636.6247
1010.7450
1494.1117
2167.5301
3040.8012
4094.0481

Jcat

Cut r = 3 (δ3 ≈ 8.1658)
d∗c
dc Jopt (dc − 1)

201.0
9.4384
613.0
13.4187
1568.5 18.1999
3528.5 23.5377
7200.5 29.3050
13613.0 35.4123
24200.5 41.7936
40898.5 48.3987
66248.5 55.1887

10
14
19
24†
30
36
42†
49
56

196.4635
603.0132
1559.0942
3482.5831
7157.0220
13519.3093
23924.0535
40694.9610
66110.9175

Jopt (dc )
206.5705
626.4006
1605.1385
3567.1126
7297.7734
13744.4638
24271.4266
41201.9320
66834.0974

Exact O(d) Cooper-Pair Harmonics and the (4, 2) Three-Phase
Trichotomy

For balanced cuts k = 2r, additional O(d)-invariant vectors exist outside the U(d − 1) subspace (4),
Pd−1 (A)† 2
Pd−1 (B)† 2
built from intra-party Cooper-pair creators QA =
) and QB =
) . At
i=0 (ai
i=0 (ai
d ) ⊗ Sym2 (Cd ) is precisely two-dimensional,
(k, r) = (4, 2), the O(d)-invariant subspace of Sym2 (C
P
P
spanned by the Sym2 -Bell state |Φ2 ⟩ = 12 (D† )2 |vac⟩ = i |2i ⟩|2i ⟩+ i<j |1i 1j ⟩|1i 1j ⟩ and the CooperP
pair product state |Φ1 ⟩ = 12 QA QB |vac⟩ = i,j |2i ⟩|2j ⟩.
Theorem 5.1 (Exact O(d) Spherical-Harmonic Cooper-Pair Spectrum and (4, 2) Three-Phase Trichotomy). Let (k, r) = (4, 2) (B = 6, Jcat (4, 2) = 19).
1. Exact all-d spherical-harmonic spectrum: For every d ≥ 2 and t ∈ R, set |ψCooper (t)⟩ =
|Φ2 ⟩ + t|Φ1 ⟩. Then XCooper (t) = V † (|ψCooper (t)⟩⟨ψCooper (t)|)TA V is O(d)-invariant and acts
as a scalar on each complexified irreducible harmonic component of Sym4 (Cd ) = H4 ⊕ H2 ⊕ H0
(where Hm := Hm (Rd ) ⊗R C):


d+4 
2(d + 2)
d(d + 2) 2 
XCooper (t) = 1 · PH4 + 1 +
t PH2 + 1 +
t+
t PH0 ,
(22)
3
3
3
11


with dimensions dim H0 = 1, dim H2 = (d+2)(d−1)
, and dim H4 =
2

d+3
4


− d+1
2 .

2. Unique d = 2 anomaly vs. universal d ≥ 3 collapse: At d = 2, JCooper (2; t) attains its
unique maximum 19.022950 > 19 at t∗ ≈ −1.482987 (certified rationally at t = −37/25), recovering the cubic spin-2 anomaly of [5]. For every real d ≥ 3 and every t ∈ R, JCooper (d; t) < 19
strictly; in particular, the optimal Cooper-pair peak collapses to 169/15 ≈ 11.2667 at d = 3
(t∗ = −2), 8.8675 at d = 4, and 7.6867 at d = 5.
3. Three-phase witness trichotomy at (4, 2): Embedding the d = 2 anomaly on modes {0, 1}
and coupling to (d−2) spectator modes {2, . . . , d−1} via the five-parameter Z2 ×Z2 ×U(d−2)invariant lifted ansatz (also symmetric under 0 ↔ 1 exchange; its four-parameter slice b0 =
b1 − b2 is strictly invariant under the local-unitarily conjugated group O(2) × U(d − 2))


|ψlift (b)⟩ = b0 |20 , 20 ⟩ + |21 , 21 ⟩ + b1 |10 11 , 10 11 ⟩ + b2 |20 , 21 ⟩ + |21 , 20 ⟩
+ b3

d−1
X X

|1a 1i , 1a 1i ⟩ + b4

a∈{0,1} i=2

X

(23)

|1i 1j , 1i 1j ⟩

2≤i≤j≤d−1

(where |1i 1i ⟩ := |2i ⟩) strictly breaks the flat Jcat (4, 2) = 19 plateau at both d = 3 and d = 4,
achieving 19.058524 at d = 3 (certified rationally on the conjugated O(2) × U(1) slice at
157 343
33
3
b = (− 500
, 500 , 1, − 1000
, 125
) with J > 19.0585) and 19.096124 at d = 4 (certified rationally on
7
19
301 699
, 1000 , 1, − 200
, 1000
) with J > 19.0959), matching
the conjugated O(2)×U(2) slice at b = (− 1000
2
2
d
d
−8
unconstrained BFGS on Sym (C )⊗Sym (C ) to 10 . At dc (4, 2) = 5, the U(4) Fock-diagonal
U(4)
condensate overtakes the Phase II plateau discontinuously with Jopt = 20.530533 (exceeding
2
the d = 4 Phase II value 19.0961 and approaching B = 36 as d → ∞ by Theorem 3.1(4),
rising monotonically across all tested d ≥ 5).
Proof. Part (1). Write XCooper (t) = X22 + 2tX12 + t2 X11 with Xab = 21 V † (|Φa ⟩⟨Φb | + |Φb ⟩⟨Φa |)TA V .
Since |Φ2 ⟩ is the unnormalized maximally entangled state on Sym2 (Cd ) ⊗ Sym2 (Cd ), (|Φ2 ⟩⟨Φ2 |)TA =
FSym2 acts as the identity on Sym4 (Cd ), giving X22 = ISym4 (Cd ) . For X11 , (|Φ1 ⟩⟨Φ1 |)TA = |Cd ⟩⟨Cd |⊗
P
⊗2 onto Sym4 (Cd ) annihilates H ⊕ H and yields
|Cd ⟩⟨Cd | with |Cd ⟩ = d−1
4
2
d⟩
i=0 |2i ⟩; projecting |C
q
P
2P
†
⊗2
2
the H0 singlet |u0 ⟩ = V (|Cd ⟩ ) = i |4i ⟩ + 3 i<j |2i 2j ⟩ of squared norm ∥u0 ∥ = d + d(d−1)
=
3
d(d+2)
. For X12P
, O(d)-invariance forces X12 to act by scalars µ4 , µ2 , µ0 on H4 , H2 , H0 . Writing
3
(|Φ1 ⟩⟨Φ2 |)TA = a,b,α |α⟩⟨2a | ⊗ |2b ⟩⟨α| (with α running over the Fock basis of Sym2 (Cd )), any real
2
P Pd−1
vector |v⟩ ∈ Sym4 (Cd ) satisfies ⟨v|X12
|v⟩
=
⟨2
,
α|V
v⟩
. Evaluating on three explicit test
a
a=0
α
P
4
2
2
4
vectors: (i) on z0 − 6z0 z1 + z1 ∈ H4 , a ⟨2a , α|V v⟩ = 0 for every α (µ4 = 0); (ii) on |e20 − e21 ⟩ ⊙ |Cd ⟩ ∈
H2 , direct Fock contraction yields µ2 = d+4
6 ; (iii) on |u0 ⟩ ∈ H0 , only α = 2i contributes, with
P
1
d+2
d+2 2
2
= d+2
a ⟨2a , 2i |V u0 ⟩ = 1 + (d − 1) · 3 =
3 , giving ⟨u0 |X12 |u0 ⟩ = d 3
3 ∥u0 ∥ and hence
2
µ0 = d+2
3 . Combining X22 + 2tX12 + t X11 yields (22).
2
Part (2) and Part (3). Substituting (22) into JCooper (d; t) = Tr(XCooper
)/ Tr(XCooper )2 produces

an explicit rational function of (d, t) whose exact values at t = −37/25 (d = 2), t = −2 (d = 3,
giving 169/15), t = −5/2 (d = 4), and t = −3 (d = 5) are verified over Q (check C12 and Lean
theorems t21–t24). To prove JCooper (d; t) < 19 for all real d ≥ 3 and all t ∈ R, set x := t + d+3
4 .
d(d+2) 
(d−1)(d+3)
2
Then Tr(XCooper )/
=x +
, and
3
16
2
19 Tr(XCooper )2 − Tr(XCooper
)
= c4 x4 + c3 x3 + c2 x2 + c1 x + c0 ,
2
d(d + 2)/3

Q19 (x; d) :=

3

2

2

+17d +11d−8)
+5d+2)
with c4 = 18, c3 = (d−1)(d+4)
, c2 = (d−1)(4d2d(d+2)
, c1 = (d−1)(d+3)(d+4)(d
, and c0 =
d
16d(d+2)
(d−1)(d+3)(9d4 +32d3 −15d2 −98d−48)
. Writing d = s + 3 (s ≥ 0), 9d4 + 32d3 − 15d2 − 98d − 48
128d(d+2)
9s4 + 140s3 + 759s2 + 1648s + 1116 > 0, so c4 , c0 > 0. Completing the square yields


Q19 (x; d) = c4

c3
x +
x
2c4
2

2


2
c1
+ c0 1 +
x + M (d) x2 ,
2c0
12

M (d) := c2 −

c23
c2
− 1 .
4c4 4c0

=


Figure 3: (a) Exact O(d) spherical-harmonic Cooper-pair curves JCooper (d; t) on Sym4 (Cd ) = H4 ⊕
H2 ⊕H0 , showing the unique d = 2 exceedance (19.023 > 19) and universal collapse JCooper (d; t) < 19
for all d ≥ 3 (Theorem 5.1). (b) Three-phase witness trichotomy at (k, r) = (4, 2): Phase II lifted
Z2 × Z2 × U(d − 2) states (on the conjugated O(2) × U(d − 2) slice b0 = b1 − b2 ) strictly break the
Jcat = 19 plateau at d = 2, 3, 4 before the U(d − 1) Fock-diagonal condensate (Phase III) jumps to
20.531 at dc (4, 2) = 5.
Expanding M (s + 3) = N (s)/D(s) in s = d − 3 ≥ 0 gives the exact all-positive polynomials
N (s) = 639s9 + 21521s8 + 314014s7 + 2600418s6 + 13438743s5
+ 44817225s4 + 96083868s3 + 127018564s2 + 93206192s + 28558080,
D(s) = 324s7 + 8604s6 + 95400s5 + 571032s4
+ 1985220s3 + 3985308s2 + 4236624s + 1807920,
so M (d) > 0 and Q19 (x; d) > 0, proving JCooper (d; t) < 19 for all real d ≥ 3 and all t ∈ R.
Finally,
qQ
d−1
Part (3) follows by exact rational matrix evaluation of (23) via the Fock similarity Sγ =
t=0 γt !
(check C13). On the slice b0 = b1 − b2 , the {0, 1} block equals b1 (|20 , 20 ⟩ + |21 , 21 ⟩ + |10 11 , 10 11 ⟩) −
b2 (|20 ⟩ − |21 ⟩)⊗2 , which is strictly invariant under U ⊗ U ∗ for the local-unitarily conjugated O(2)
group (conjugated by diag(1, i) on modes {0, 1}).

6

Five-Layer Machine Verification and Reproducibility

All algebraic identities, exact rational witness certificates, and numerical tables are backed by an
open-source five-layer verification suite hosted at
https://github.com/lluiseriksson/all-cut-bosonic-ppt-balls-radical-law
 Layer 1 (AST-pure zero-float exact-Q/Z verifier): The script verify all cut bosonic
ppt balls.py passes 16/16 checks (C01–C16) with 0 float, 0 complex, and 0 ast.Div,
verifying full-matrix Fock diagonality (C02), the zero-cancellation su(1, 1) trace law (C03),
Gauss–Chu–Vandermonde across 784 triples (C04), the one-line shift induction (C05), the
Dimensional-Shift identity (14) across 200 triples (C06), exact rational Jshift fractions (C07),
δ1 , . . . , δ6 brackets and supercritical dominance (C08), exact 1/k Gap-One series (C09), the
∥D2 ψ∥2 rigidity collapse (C10), concrete Gap-One separations (C11), full-matrix O(d) Cooperpair harmonics (C12), the (4, 2) three-phase trichotomy (C13), all 20 certified r = 2 and r = 3
phase boundaries via rational witnesses at dc paired with global 6 × 6 and 10 × 10 exact-Q
SOS Gram LDLT certificates at dc − 1 (C14–C15), and PSD-inball positivity ρ∗ > 0 (C16).

13


 Layer 2 (Zero-import constructive Lean 4.36.0): The standalone module lean/AllCut
BosonicPPTBalls.lean compiles under lean with -DwarningAsError=true, proving 36 theorems (t01–t36) with 0 sorryAx and 0 Classical.choice, formalizing the Gauss–Chu–
Vandermonde identities (r = 1..4), dimensional-shift cancellations (r = 1, 2), radical brackets
(δ1 , . . . , δ5 ), Universal Gap-One, monotonicity inequalities, H4 ⊕ H2 ⊕ H0 Cooper-pair identities, and exact jump certificates.
 Layer 3 (Adversarial pytest suite): The suite tests/test adversarial.py passes 23/23
tests, independently checking full-space matrix inversion Q−1 |e0 ⟩ on Symr (Cd ) ⊗ Symk−r (Cd ),
random complex-weight Fock diagonality, high-k Gap-One convergence (k = 1000, r = 1..4),
explicit boundary NPT/PSD rays ρ∗ > 0, and regression of every printed table entry.
 Layers 4–5: Three 300-DPI STIX figures (scripts/generate figures.py) and four-pass
pdflatex + bibtex with zero warnings and zero overfull boxes.

7

Open Problems

Open Problem 7.1 (Full-Space Global Optimality and Universal Lifted Anomaly Beyond (4, 2)).
At (k, r) = (4, 2), the five-parameter Z2 × Z2 × U(d − 2) lifted ansatz (23) (lying on the conjugated
O(2) × U(d − 2) slice b0 = b1 − b2 ) matches unconstrained BFGS on Sym2 (Cd ) ⊗ Sym2 (Cd ) for
d = 3, 4, strictly exceeding Jcat (4, 2) = 19. Does a similar lifted anomaly exist for higher balanced
cuts k = 2r ≥ 6 at d = 3, 4, . . . , or does the d = 2 cat optimality of [5] protect the flat Jcat (2r, r)
plateau for all r ≥ 3?
Open Problem 7.2 (Thermodynamic Macroscopic-Cut Scaling r = γk). Theorem 4.1 fixes r ≥ 1
as k → ∞, yielding linear critical curves d∗c (k, r) ∼ δr k with δr ∼ ln22 r − 21 . Directly inserting
a macroscopic bipartition r = γk (γ ∈ (0, 1/2]) and d = ck 2 into the Gauss–Chu–Vandermonde
P
2γ(1−γ)
, predicting a quadratic critical law
product (12) gives 2 ln Mker D ∼ ck22 γk−1
j=0 (k − 2j) ∼
c
1
(so c(1/2) = 2 ln
d∗c (k, γk) = c(γ)k 2 + o(k 2 ) with c(γ) = 2γ(1−γ)
ln 2
2 at the half-cut r = k/2, half of
the naive fixed-r extrapolation). Does the Gauss–Chu–Vandermonde collapse (12) together with
dimensional-shift rigidity govern this exact quadratic thermodynamic phase transition as k → ∞?

A

Exact Rational Witnesses and Global SOS Gram Certificates
for Table 2

For complete standalone verifiability from this manuscript alone, Tables 3 and 4 list all 20 exact
U(d−1)
rational witness vectors u = (1, u1 , . . . , ur ) certifying Jopt
(k, r, dc ) > Jcat (k, r) together with
U(d−1)

the 20 exact rational SOS Gram multiplier vectors z = zint /den certifying Jopt
(k, r, dc − 1) <
Jcat (k, r) globally over all c ∈ Cr+1 \ {0}.


P
In the unimodular Newton difference basis ui = ij=0 ji yj (det T = 1), order the m = r+2
2
quadratic monomials m2 (y) lexicographically as (i, j) with 0 ≤ i ≤ j ≤ r. Group unordered index
pairs (a, b) (0 ≤ a ≤ b < m) by the sorted degree-4 monomial sort(m2 [a] + m2 [b]). Sorting all
degree-4 monomials with at least two pairs lexicographically, let (a0 , b0 ) be the first pair in each
bucket (weight w0 = 2 if a0 ̸= b0 else 1); each subsequent pair (a, b) (weight w = 2 if a ̸= b else
1, g = gcd(w0 , w)) defines one integer nullspace basis matrix Eq with Eq [a, b] = Eq [b, a] = w0 /g,
Eq [a0 , b0P
] = Eq [b0 , a0 ] = −w/g, and zeros elsewhere (6 matrices for r = 2, 20 matrices for r = 3).
Adding
q (zint,q /den) Eq to the canonical Gram matrix G0 yields an exact rational symmetric
matrix G(z) whose exact-Q LDLT pivots D1 , . . . , Dm are all strictly positive.

14


Table 3: Exact rational witnesses (1, u1 , u2 ) at dc and global 6 × 6 SOS Gram multipliers (den, zint )
at dc − 1 for r = 2, k = 4, . . . , 14.
k

dc

Witness (u1 , u2 ) at dc

den

Exact 6-entry SOS multiplier zint at dc − 1

4
5
6
7
8
9
10
11
12
13
14

5
7
10
14
18
22
27
31
36
41
45

(116/125, 871/1000)
(943/1000, 893/1000)
(477/500, 114/125)
(963/1000, 929/1000)
(969/1000, 939/1000)
(973/1000, 947/1000)
(977/1000, 477/500)
(979/1000, 959/1000)
(981/1000, 963/1000)
(983/1000, 483/500)
(123/125, 969/1000)

5
1
1
1
1
1
1
1
1
1
1

[41, 20, 16, 8, 20, 46]
[11, 6, 7, 2, 8, 28]
[13, 7, 10, 2, 12, 55]
[14, 7, 13, 2, 14, 95]
[15, 7, 18, 2, 18, 154]
[17, 8, 23, 2, 22, 237]
[18, 8, 28, 2, 26, 341]
[20, 9, 35, 2, 32, 480]
[22, 9, 42, 2, 37, 646]
[23, 9, 50, 2, 42, 850]
[25, 10, 59, 2, 50, 1101]

Table 4: Exact rational witnesses (1, u1 , u2 , u3 ) at dc and pure-integer (den = 1) global 10 × 10 SOS
Gram multipliers zint at dc − 1 for r = 3, k = 6, . . . , 14.
k

dc

6
7
8
9
10
11
12
13
14

10
14
19
24
30
36
42
49
56

Witness (u1 , u2 , u3 ) at dc

Exact 20-entry integer SOS multiplier zint (den = 1) at dc − 1

(961/1000, 463/500, 447/500) [18, 13, 1, 19, 4, 3, 5, 0, 24, 2, 3, 4, 0, 1, 121, 24, 19, 4, 13, 18]
(97/100, 471/500, 229/250)
[22, 16, 1, 33, 9, 8, 6, 0, 44, 10, 5, 12, 0, 2, 286, 78, 77, 14, 53, 104]
(122/125, 953/1000, 233/250) [25, 18, 1, 47, 12, 16, 3, −5, 38, −9, −20, 14, −9, 1, 515, 123, 189, 19, 131, 343]
(49/50, 24/25, 941/1000)
[28, 20, 1, 65, 19, 29, 4, −9, 76, 70, −49, 35, −21, 4, 885, 266, 412, 40, 281, 898]
(983/1000, 483/500, 949/1000) [30, 21, 1, 83, 23, 45, 3, −9, 73, 18, −61, 40, −24, 5, 1340, 364, 752, 55, 500, 1972]
(197/200, 97/100, 191/200)
[33, 22, 2, 105, 36, 67, 12, 16, 185, 188, 166, 122, 42, 22, 2000, 724, 1317, −69, 799, 3912]
(493/500, 973/1000, 24/25)
[36, 24, 2, 124, 34, 96, 31, −4, −163, −90, −133, 264, −39, 173, 2499, 1461, 2481, 52, 2618, 9737]
(247/250, 122/125, 241/250)
[38, 24, 2, 153, 41, 127, 4, −6, 120, −97, −62, 96, −28, −3, 3693, 893, 3027, −121, 931, 11997]
(989/1000, 489/500, 967/1000) [41, 25, 1, 180, 48, 165, −8, −61, 136, 653, −913, 20, −437, −162, 5364, 990, 4988, −180, 1040, 17864]

References
[1] Guillaume Aubrun and Stanislaw J. Szarek. Tensor products of convex sets and the volume of
separable states on N qudits. Physical Review A, 73(2):022109, 2006.
[2] Guillaume Aubrun and Stanislaw J. Szarek. Alice and Bob Meet Banach: The Interface of
Asymptotic Geometric Analysis and Quantum Information Theory, volume 223 of Mathematical
Surveys and Monographs. American Mathematical Society, 2017.
[3] Lluis Eriksson. The full-space bosonic and fermionic Gurvits–Barnum theorems: exact inscribed
PPT balls in D(Sym2 (Cd )) via a universal
cubic law, and universal antiunitary concurrence balls
√
yielding Rsep (D(Λ2 (C4 ))) = 1/(2 3). AIRR Sovereign Preprint ARR-2026-4METGHCAN181BB28,
2026.
k
[4] Lluis Eriksson. Multipartite bosonic PPT balls in D(Sym
(Cd )): the exact su(1, 1) Pascal–Pieri
√
partial-transpose spectrum, unconditional factor2 sandwich, universal O(d − 1) condensate
√
quartic law, and first-order Silver-Ratio (1 + 2) phase transition. AIRR Sovereign Preprint
ARR-2026-313A1JH3GV9HNT1C, 2026.

[5] Lluis Eriksson.
Multipartite PPT balls in symmetric k-qubit quantum state spaces
D(Symk (C2 )) and traceless symmetric spaces D(Sym20 (Cd )). AIRR Sovereign Preprint
ARR-2026-31EDA6E44R9WVB90, 2026.
[6] Leonid Gurvits and Howard Barnum. Largest separable balls around the maximally mixed
bipartite quantum state. Physical Review A, 66(6):062311, 2002.
[7] Leonid Gurvits and Howard Barnum. Separable balls around the maximally mixed multipartite
quantum states. Physical Review A, 68(4):042312, 2003.
[8] Michal Horodecki, Pawel Horodecki, and Ryszard Horodecki. Separability of mixed states:
necessary and sufficient conditions. Physics Letters A, 223(1–2):1–8, 1996.
[9] Kazuhiko Koike. On the decomposition of tensor products of the representations of the classical
groups: by means of the universal characters. Advances in Mathematics, 74(1):57–86, 1989.
15


[10] Asher Peres. Separability criterion for density matrices. Physical Review Letters, 77(8):1413–
1415, 1996.
[11] Michal Studziński, Michal Horodecki, and Marek Mozrzymas. Commutant structure of
U ⊗(n−1) ⊗ U ∗ transformations.
Journal of Physics A: Mathematical and Theoretical,
46(39):395303, 2013.
[12] Géza Tóth and Otfried Gühne. Entanglement and permutational symmetry. Physical Review
Letters, 102(17):170503, 2009.
[13] Nengkun Yu. Separability of mixture of Dicke states. Physical Review A, 94(6):060101(R),
2016.

16
