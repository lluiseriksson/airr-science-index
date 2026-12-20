# Constructive Lean 4 Kernel and Exact Zero-Float Certificates for OpenAI's Matching Matrix Multiplication Lower Bound omega_F = 9/4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4VF6YDGTVZ9F3TSX/](https://airr.science/papers/ARR-2026-4VF6YDGTVZ9F3TSX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4VF6YDGTVZ9F3TSX/ARR-2026-4VF6YDGTVZ9F3TSX-v2.pdf](https://airr.science/papers/ARR-2026-4VF6YDGTVZ9F3TSX/ARR-2026-4VF6YDGTVZ9F3TSX-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4VF6YDGTVZ9F3TSX` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** matrix multiplication exponent, omega equals nine fourths, arithmetic circuit lower bounds, Lean 4 formal verification, asymptotic spectrum of tensors, dual-number bilinearization, Strassen tight tensors, tripod harmonic rigidity
- **AIRR-RATING-1.4 Screening:** 5.57/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264vf6ydgtvz9f3tsx.v2](https://n2t.net/ark:/77985/a1arr20264vf6ydgtvz9f3tsx.v2)

## How to Cite

> Lluis Eriksson (2026). Constructive Lean 4 Kernel and Exact Zero-Float Certificates for OpenAI's Matching Matrix Multiplication Lower Bound omega_F = 9/4. AIRR.SCIENCE, ARR-2026-4VF6YDGTVZ9F3TSX (v2). https://airr.science/papers/ARR-2026-4VF6YDGTVZ9F3TSX/

```bibtex
@article{arr_2026_4vf6ydgtvz9f3tsx,
  author  = {Lluis Eriksson},
  title   = {{Constructive Lean 4 Kernel and Exact Zero-Float Certificates for OpenAI's Matching Matrix Multiplication Lower Bound omega_F = 9/4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4VF6YDGTVZ9F3TSX (v2)},
  url     = {https://airr.science/papers/ARR-2026-4VF6YDGTVZ9F3TSX/},
}
```

## Abstract

Upgrades ARR-2026-4VF6YDGTVZ9F3TSX v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/MatchingMatMulLowerBound.lean, 83/83 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_matching_mm_exact.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-4VF6YDGTVZ9F3TSX v2 · arr:version:19a01da8-0b43-424e-8709-66f47cc6b2d2

Constructive Lean 4 Kernel and Exact Zero-Float
Certificates for OpenAI’s Matching Matrix
Multiplication Lower Bound ωF = 9/4
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

09 December 2026

Abstract
An unrefereed November 24, 2026 companion preprint by OpenAI [6] proposes a matching
lower bound showing that the matrix multiplication exponent equals ωF = 9/4 over every field
F, with geometric border rank rankF (Tn ) ≥ n9/4 , at least ⌈n9/4 /2⌉ nonscalar multiplication or
division gates, dual exponent αF ≤ 2/3, and refutation of Strassen’s tight-tensor conjecture.
Rather than assuming peer-reviewed validation of its geometric CAT(0) spectral-space, Gausslift, fermionic sphere-tensor, or tensor-network compression pillars, we deliver a completely
self-contained mathematical treatment, sharpened theoretical refinements, a deep standalone zeroimport Lean 4.36.0 mechanization, and an embedded pure-stdlib zero-float certificate suite for all
discrete algebraic, dual-number circuit bilinearization, finite-field regularity, tagged-permutation,
tight-support, harmonic-star, and tripod rigidity mechanisms.
Specifically, we prove unconditionally in both prose and standalone Lean 4.36.0
(lean/MatchingMatMulLowerBound.lean,
2,612
lines,
83
public
theorems,
-DwarningAsError=true, zero sorry, zero Classical.choice, zero Lean.ofReduceBool:
26 zero-axiom none, 13 [propext], and 44 [propext, Quot.sound]): (1) a full structuralinduction proof of Lemma 2.4 over arbitrary constructive fields FieldOps F for Straight-Line
Program (DAG) arithmetic circuits with shared wires and division gates via the characteristic-free
dual-number inverse in F[X, Y ][u, v]/(u2 , v 2 ), proving rankF (Ta,b,c ) ≤ 2q under an explicit
F-regularity hypothesis; (2) a sharp finite-field regularity analysis showing that an F-regular
point always exists when |F| > deg(∆) (by Schwartz–Zippel / Combinatorial Nullstellensatz),
that over small finite fields Fq a finite extension K/Fq of degree d ≤ ⌈logq (Dden + 1)⌉ restores
rankK (Ts ) ≤ 2q and preserves Corollary 1.2’s gate bound via rankFq (Ts ), and that the
threshold |F| > deg(∆) is strictly tight via an explicit formally valid rational division circuit
(d = a200 + a00 ) admitting zero F2 -regular points among all 256/256 points of F82 yet becoming
regular over F4 = F2 [α]/(α2 + α + 1) at a00 = α; (3) an exact general-N constructive proof of
the characteristic-independent tagged-permutation reduction Tag(h, h) → 2Dw over Z via a
zero-choice finite pigeonhole inverse and general-N signed-sum product factorization; (4) necessary
and sufficient base thresholds for all three Strassen tight-support factor maps (ϕA , ϕB , ϕC ),
showing B ≥ n is sharp with explicit collisions at (B, 1) ̸= (0, 0) for every 1 ≤ B < n; (5) exact
quantitative stability and ratio-gap identities directly over Q3>0 for the tripod functional D∗ (a)
(D∗ (a) − 89 S = Φ(a)/(9H2 ) and 94 − ρ(a) = Φ(a)/(4(SH2 − P ))), proving equality rigidity, unique
1
scale-1 maximality at ( 38 , 38 , 38 ), rational asymptotic D∗ (1, 1, b) = b + 32 + 4b+2
for all b ∈ Q>0 , and
⊤
exact Hadamard orthogonality H4 H4 = 4I4 plus 1-dimensional left kernel of the 5 × 4 harmonic
star matrix of Fig. 4 of [6]; and (6) the exact dyadic crossover proving ⌈n9/4 ⌉ > 2n2 − ⌈log2 n⌉ − 1
for every n = 2k with k ≥ 4 (n ≥ 16) while failing at n = 8. All artifacts live directly inside this
archival bundle, backed by an AST-audited zero-float Python suite (AST=(0,0,0) on both src/
and tests/), 18/18 canonical OMEGA94-LB-CERT-2.0 certificates (including explicit rank-≤ 2q
bilinear pool reconstruction over Fp and F4 ), and 69/69 pytest -W error checks (60/60 live
adversarial forgery rejections).

1


1

Introduction, Contributions, and Honest Scope Calibration

Since Strassen’s 7-product algorithm for 2 × 2 matrix multiplication [9], determining the matrix
multiplication exponent ωF has stood at the center of algebraic complexity theory. On the lowerbound frontier, Bläser proved an ordinary tensor rank lower bound of 52 n2 − 3n [3], and Landsberg
and Michałek proved a border rank lower bound of 2n2 − ⌈log2 n⌉ − 1 [5], leaving the asymptotic
exponent lower bound at 2. Following the upper bound ωC ≤ 9/4 announced by OpenAI [7] and
extended to every field F by Amanov, van den Berg, and Zuiddam [2], OpenAI’s November 24, 2026
companion preprint [6] proposes the matching lower bound ωF = 9/4 over every field F, asserting
geometric border rank rankF (Tn ) ≥ n9/4 , at least ⌈n9/4 /2⌉ nonscalar multiplication or division gates
for every n ≥ 2, rectangular lower bounds rankF (Ta,b,c ) ≥ max{ab, bc, ca, (abc)3/4 }, dual exponent
αF ≤ 2/3, refutation of Sun’s proposed 217 bound at n = 28 [11], and refutation of Strassen’s
tight-tensor conjecture [10].
A companion preprint of this magnitude combines deep geometric/analytic machinery (CAT(0)
spectral spaces, valued-field Gauss lifts, fermionic sphere tensors, trivalent tensor-power compression, and list-distinctness volume bounds) with an intricate web of discrete algebraic, circuitcomplexity, combinatorial, and rational-optimization mechanisms (Corollaries 1.2–1.3, Proposition 2.3,
Lemma 2.4, Proposition 8.1, Corollary 11.1, and Sections 2.4, 3.2, 4.1, 7.4, 8.2, 9.3, and 11.3 of [6]).
Even for these discrete pillars, subtle gaps can arise if hypotheses are left implicit—most notably,
evaluating a formal rational arithmetic circuit at (A0 + uX, B0 + vY ) over F[X, Y ][u, v]/(u2 , v 2 )
in Lemma 2.4 fails at every F-rational point (A0 , B0 ) over small finite fields such as F2 unless an
explicit regularity hypothesis or base extension K/F is imposed.

1.1

Main Contributions of Version 2

This v2 release completely resolves every abstraction, regularity, and self-containment limitation of
v1 and establishes six unconditional, self-contained mathematical and formal contributions:
1. Complete Self-Contained Definitions and Embedded Archival Artifacts (Section 2):
Every mathematical object referenced anywhere in the manuscript—bilinear tensors Ta,b,c , rankF ,
rankF , ωF , αF , DAG arithmetic circuits with division, F[X, Y ][u, v]/(u2 , v 2 ), Strassen tightsupport projections (ϕA , ϕB , ϕC ), Tag(h, h), Dw , the exact 5 × 4 harmonic star matrix Mstar of
Fig. 4 of [6], D, D∗ (a), tn , and Proposition 2.3’s (M, J)—is defined explicitly, and all Lean 4,
Python, test, and audit files are embedded directly in this bundle.
2. Full DAG Mechanization of Lemma 2.4 and Sharp Finite-Field Regularity Theory (Section 3): We formalize constructive fields FieldOps F, the dual-number ring
F[X, Y ][u, v]/(u2 , v 2 ) with characteristic-free unit inverse b · b−1 = 1 (Theorem 3.1), and StraightLine Program (DAG) circuits with shared wires and division gates, proving rankF (Ta,b,c ) ≤ 2q
by structural induction under explicit F-regularity (Theorem 3.2). We then prove the exact
finite-field regularity threshold |F| > deg(∆) via Schwartz–Zippel [8] and Alon’s Combinatorial
Nullstellensatz [1], show how a finite extension K/Fq of degree d ≤ ⌈logq (Dden + 1)⌉ yields
rankK (Ts ) ≤ 2q and preserves Corollary 1.2’s gate bound over F2 through rankF2 (Ts ) (Theorem 3.3), and exhibit a sharp, Lean-verified F2 → F4 counterexample (d = a200 + a00 , 0/256
regular points in F82 , regular over F4 at a00 = α; Theorem 3.4).
3. General-N Constructive Tag(h, h) → 2Dw Reduction Over Z (Section 4): Replacing
any single-bit check, we prove by induction on arbitrary N ∈ N both a zero-choice finite
pigeonhole inverse on Fin N (Theorem 4.1), the general-N signed-sum product factorization
P
QN −1
|S| Q
S⊆[N ] (−1)
j∈S aj =
j=0 (1 − aj ) in Z (Theorem 4.2), and the complete characteristic-free
P
identity Dw (Test1 ) · s (−1)|s| Dw (Test2 ) = TagN for all N ∈ N (Theorem 4.3).
4. Complete Three-Factor Strassen Tight-Support Characterization (Section 5): We
prove injectivity for all three projection maps ϕA , ϕB , ϕC under the exact sharp thresholds B ≥ n

2


(for ϕA , ϕB ) and B 2 ≥ n (for ϕC ), paired with an explicit collision (B, 1) ̸= (0, 0) ∈ [0, n)2 for
every 1 ≤ B < n (Theorem 5.1).
5. Exact Q>0 Tripod Quantitative Stability, Rigidity, and Hadamard Star Structure
(Section 6): Working directly over constructive rationals Q and Q>0 (resolving v1’s Z-vs-Q>0
gap), we prove the exact closed-form stability identities for D∗ (a) − 89 S(a) and 94 − ρ(a), strict
equality rigidity, unique scale-1 maximality at ( 38 , 38 , 38 ), rational asymptotic D∗ (1, 1, b) = b + 32 +
1
4b+2 for all b ∈ Q>0 (Theorem 6.1), and prove that the top four rows of Fig. 4 of [6] form a 4 × 4
⊤ ) = Q · (1, 1, 1, 1, 1)⊤
Hadamard matrix H4 H4⊤ = 4I4 forcing a 1-dimensional left kernel ker(Mstar
(Theorem 6.2).
6. Exact Dyadic Landsberg–Michałek Crossover and Embedded Zero-Float Auditor
(Sections 7–8): We prove that for every dyadic n = 2k , Corollary 1.2’s bound ⌈n9/4 ⌉ strictly
exceeds 2n2 − k − 1 for all k ≥ 4 (n ≥ 16) while failing at k = 3 (n = 8; Theorem 7.1), alongside
Q-level proofs of αF ≤ 2/3 and the CAT(0) midpoint gap. Our standalone Lean 4.36.0 kernel
(83 public theorems, 0 Classical.choice) and embedded pure-stdlib zero-float Python suite
(AST=(0,0,0), 18/18 certificates with explicit rank-≤ 2q pool reconstruction, 69/69 pytest -W
error) provide complete end-to-end reproducibility.

1.2

Explicit Two-Layer Scope and Non-Claims

To prevent any ambiguity between what is proved unconditionally here and what remains inside the
unrefereed companion preprint [6], we fix the exact boundary:
• Unconditionally Proved Here (Prose + Standalone Lean 4.36.0 + Zero-Float Python):
Theorems 3.1, 3.2, 3.4, 4.1, 4.2, 4.3, 5.1, 6.1, 6.2, 7.1, and Proposition 7.2; Theorem 3.3 is
proved unconditionally in prose (with its Fermat-vanishing sharpness witnesses mechanized in
Lean 4.36.0).
• Explicit Non-Claims (Unverified Outside [6]): We do not prove or formalize the unconditional border-rank lower bound rankF (Tn ) ≥ n9/4 , nor the CAT(0) spectral-space embedding, valued-field Gauss lifts (Theorem 6.1 of [6]), strong minimum principle on tripod
faces (Section 11.2), fermionic sphere tensors (Parts I–III), trivalent tensor-power compression
(Theorem 2.1), or the ports/no-ports list-distinctness volume lower bound (Theorem 2.2). Consequently, all complexity deductions such as ωF = 9/4, q ≥ ⌈n9/4 /2⌉, αF ≤ 2/3, and Sun’s n = 256
refutation are stated explicitly as conditional on the border-rank inequality rankF (Tn ) ≥ n9/4
of [6].

2

Self-Contained Mathematical Definitions

Throughout, F denotes an arbitrary commutative field, F an algebraic closure of F, N = {0, 1, 2, . . . },
and Q>0 = {q ∈ Q : q > 0}.
Definition 2.1 (Matrix Multiplication Tensors, Rank, Border Rank, and Exponents). For positive
integers a, b, c ≥ 1, the rectangular matrix multiplication tensor Ta,b,c = ⟨a, b, c⟩ ∈ Fab ⊗ Fbc ⊗ Fca is
the trilinear tensor (equivalently, bilinear map Fa×b × Fb×c → Fa×c ) given in standard matrix bases
by
Ta,b,c =

a−1
X b−1
X c−1
X

(X, Y ) 7−→

ei,j ⊗ ej,k ⊗ ek,i ,

i=0 j=0 k=0

b−1
X
j=0

Xi,j Yj,k


0≤i<a, 0≤k<c

.

(1)

For square matrices we write Ts = Ts,s,s .
(i) The bilinear tensor rank rankF (Ta,b,c ) is the smallest integer r ≥ 0 for which there exist r rank-1
bilinear forms Lt (X)Rt (Y ) (Lt ∈ (Fa×b )∗ , Rt ∈ (Fb×c )∗ ) whose F-linear span contains all ac
output coordinates (XY )i,k simultaneously.
3


(ii) The geometric border rank rankF (Ta,b,c ) is the smallest r ≥ 0 such that Ta,b,c lies in the Zariski
closure of tensors of rank ≤ r over F (equivalently, rankF(ε) (Ta,b,c + εE1 + · · · + εd Ed ) ≤ r for
some d ≥ 0). Note rankF (T ) ≤ rankF (T ) ≤ rankK (T ) ≤ rankF (T ) for any intermediate field
F ⊆ K ⊆ F.
(iii) The matrix multiplication exponent is ωF = inf{τ ≥ 2 : rankF (Tn ) = O(nτ )}, and the rectangular
exponent is ωF (1, 1, β) = inf{τ : rankF (Tn,n,⌈nβ ⌉ ) = O(nτ )}. The dual matrix multiplication
exponent is αF = sup{β ≥ 0 : ωF (1, 1, β) = 2}.
Definition 2.2 (Straight-Line Program (DAG) Arithmetic Circuits and F-Regularity). Fix input
counts m, n ≥ 1 (e.g. m = ab, n = bc). A Straight-Line Program (DAG) arithmetic circuit
C = (g1 , . . . , gL ) over F starts with m + n input wires w0 , . . . , wm−1 (inputs A0 , . . . , Am−1 ) and
wm , . . . , wm+n−1 (inputs B0 , . . . , Bn−1 ), and appends one wire wm+n+t−1 per instruction gt ∈
{const(c), add(l, r), sub(l, r), mul(l, r), div(l, r)} with c ∈ F and earlier wire indices 0 ≤ l, r <
m + n + t − 1, together with designated output wire indices.
(i) Given an evaluation point (A0 , B0 ) ∈ Fm × Fn , we say C is F-regular at (A0 , B0 ) if every div(l, r)
instruction has well-defined denominator wire value wr (A0 , B0 ) ̸= 0 in F.
(ii) Over the truncated bivariate dual-number ring
DF (m, n) = F[X0 , . . . , Xm−1 , Y0 , . . . , Yn−1 ][u, v]/(u2 , v 2 )

(2)

(whose elements we record as quadruples f = (f00 , f10 , f01 , f11 ) storing the scalar constant
f00 ∈ F, linear form f10 (X), linear form f01 (Y ), and bilinear form f11 (X, Y )), initializing
wa = A0,a + uXa and wm+b = B0,b + vYb defines a unique evaluation of every wire whenever C
is F-regular at (A0 , B0 ).
(iii) A wire w is symbolically constant if w10 = 0, w01 = 0, and w11 = 0. A mul(l, r) gate is nonscalar
if neither wl nor wr is symbolically constant; a div(l, r) gate is nonscalar if its denominator wr
is not symbolically constant. Let q(C; A0 , B0 ) denote the number of nonscalar mul/div gates.
Definition 2.3 (Strassen Tight Support of Tn (Section 2.4 of [6], [10])). A tensor T =
P
(x,y,z)∈S cx,y,z ex ⊗ ey ⊗ ez has tight support S ⊆ I × J × K if there exist injective maps ϕA : I → Z,
ϕB : J → Z, ϕC : K → Z such that ϕA (x) + ϕB (y) + ϕC (z) = 0 for all (x, y, z) ∈ S. For Tn , with
base B ∈ Z and index sets I = J = K = [0, n)2 , the canonical tight-support projection maps are
ϕA (i, j) = i − Bj,

ϕB (j, k) = Bj − B 2 k,

ϕC (k, i) = B 2 k − i.

(3)

Definition 2.4 (Tagged Permutation Tag(h, h) and List Distinctness Dw (Section 4.1 of [6])). For
an integer h ≥ 1 and N = 2h (more generally, any N ∈ N), write [N ] = {0, . . . , N − 1}.
(i) The 0-1 list-distinctness indicator Dw on a finite list of words (u0 , . . . , uM −1 ) evaluates to 1 ∈ Z
if all M words are pairwise distinct, and 0 ∈ Z otherwise.
(ii) The tagged-permutation indicator TagN (π, x, y) (denoted Tag(h, h) when N = 2h and payloads
lie in [N ]) takes a tag map π : [N ] → [N ] and payload vectors x, y : [N ] → N, and evaluates to
1 ∈ Z if π is a bijection and xi = yπ(i) for every i ∈ [N ], and to 0 ∈ Z otherwise.
Definition 2.5 (Five-Arm Harmonic Star Matrix (Fig. 4 of [6]) and Tripod Functional D∗ ). (i)
The five-arm harmonic depth-slope matrix of Figure 4 (Section 7.4) of [6] is the exact 5 × 4
integer matrix (rows indexed by arms (z1 , z2 , z3 , a, ∞), columns indexed by the four sites)
1 −1 −1 1
−1 1 −1 1 




1 .
Mstar = −1 −1 1


 1
1
1
1
0
0
0 −4




(4)

In Section 7.4 of [6], the four-site common-label rate D ∈ Q satisfies the five-arm harmonic
comparison inequality 0 ≤ 3(1 − D) + D.
4


(ii) On a metric tripod with positive rational arm lengths a = (a1 , a2 , a3 ) ∈ Q3>0 , define the
elementary symmetric invariants S(a) = a1 + a2 + a3 , H2 (a) = a1 a2 + a2 a3 + a3 a1 , P (a) = a1 a2 a3 ,
the label-rate functional (Proposition 8.1 and Section 11.3 of [6])
−1
−1
D∗ (a) = a1 + a2 + a3 − a−1
1 + a2 + a3

−1

= S(a) −

P (a)
,
H2 (a)

(5)

the perimeter Perim(a) = 2(a1 + a2 + a3 ) = 2S(a), the wire lengths wi = 2ai , and the exponent
ratio ρ(a) = Perim(a)/D∗ (a).
(iii) In Section 9.3 of [6], the shifted three-block profile recurrence is t0 = t, tn+1 = 3tn + 1 (t, n ∈ N).
In Proposition 2.3 of [6], iterated network compression with branching factor M ≥ 2 and depth
P
r
J ∈ N produces the geometric contraction sum G(M, J) = J−1
r=0 M . In Section 3.2 of [6], the
CAT(0) midpoint quadratic inequality for distances m, a, b, d reads 4m2 ≤ 2a2 + 2b2 − d2 .

3

Dual-Number DAG Bilinearization and Finite-Field Regularity

In this section we establish the complete algebraic and complexity-theoretic foundation of Lemma 2.4
of [6], resolving both the missing DAG formalization and the finite-field regularity obstruction.

3.1

Characteristic-Free Dual-Number Inversion and DAG Rank Bound

Theorem 3.1 (Characteristic-Free Unit Inverse and Division in DF (m, n)). Let F be any commutative
field (of arbitrary characteristic, including char F = 2) and let a = (a00 , a10 , a01 , a11 ) and b =
(b00 , b10 , b01 , b11 ) lie in DF (m, n) = F[X, Y ][u, v]/(u2 , v 2 ) with b00 ̸= 0.
(i) b is a unit in DF (m, n) with exact inverse


−1
−1
−2
−1
b−1 = b−1
00 1 − u b00 b10 − v b00 b01 + uv (1 + 1) b00 b10 b01 − b00 b11


,

(6)

satisfying b · b−1 = 1 identically (in char F = 2, 1 + 1 = 0 so (b−1 )11 = b−2
00 b11 ).
(ii) The quotient f = a/b defined recursively by
f00 = b−1
00 a00 ,

f10 = b−1
00 (a10 − b10 f00 ),

−1
f01 = b−1
00 (a01 − b01 f00 ), f11 = b00 a11 − b11 f00 − b10 f01 − f10 b01


(7)

satisfies b · f = a identically in DF (m, n).
Proof. Direct expansion in DF (m, n) using u2 = v 2 = 0: for (i), writing v0 = b−1
00 , the constant
2
2
term is b00 v0 = 1, the u-term is −b00 v0 b10 + b10 v0 = 0, the v-term is −b00 v0 b01 + b01 v0 = 0, and the
uv-term is
b00 (1 + 1)v03 b10 b01 − v02 b11 + b11 v0 − b10 v02 b01 − v02 b10 b01 = (1 + 1 − 1 − 1)v02 b10 b01 + (−v0 + v0 )b11 = 0,


which requires no division by 2 and holds in every characteristic. For (ii), multiplying b by (7)
gives (bf )00 = b00 b−1
00 a00 = a00 , (bf )10 = (a10 − b10 f00 ) + b10 f00 = a10 , (bf )01 = a01 , and (bf )11 =
(a11 − b11 f00 − b10 f01 − f10 b01 ) + b11 f00 + b10 f01 + f10 b01 = a11 . Both identities are mechanized in
Dual2.mul_inv_eq_one and Dual2.mul_div_cancel.
Theorem 3.2 (Constructive DAG Bilinearization — Mechanized Lemma 2.4). Let F be any
commutative field, m, n ≥ 1, and let C = (g1 , . . . , gL ) be a Straight-Line Program (DAG) arithmetic
circuit with division gates that is F-regular at (A0 , B0 ) ∈ Fm × Fn . Let q = q(C; A0 , B0 ) be its number
of nonscalar mul/div gates. Then:
m ∗
n ∗
(i) There exists a single shared pool P = {(Lr , Rr )}K
r=1 ⊂ (F ) × (F ) of cardinality K ≤ 2q such
that for every wire w in C, its uv-bilinear component w11 (X, Y ) lies in spanF {Lr (X)Rr (Y ) :
1 ≤ r ≤ K}.

5


(ii) In particular, if m = ab, n = bc, and designated output wires of C have uv-components equal to
the entries of XY (as occurs whenever C computes (A0 + uX)(B0 + vY ) over DF (ab, bc)), then
rankF (Ta,b,c ) ≤ 2q(C; A0 , B0 ).

(8)

Proof. We proceed by induction on the number of executed gates t = 0, 1, . . . , L, maintaining a
shared pool Pt of length |Pt | ≤ 2qt such that w11 ∈ spanF (Pt ) for every wire w produced up to step
t. At t = 0, each input wire A0,a + uXa or B0,b + vYb has w11 = 0 ∈ spanF (∅) and q0 = 0. For step
t + 1 with gate gt+1 :
• If gt+1 is const(c), add(l, r), or sub(l, r), then w11 is 0, wl,11 + wr,11 , or wl,11 − wr,11 , all lying in
spanF (Pt ) with 0 new rank-1 forms and qt+1 = qt .
• If gt+1 = mul(l, r) is scalar (say wl is symbolically constant), then w11 = wl,00 wr,11 ∈ spanF (Pt )
(0 new forms). If it is nonscalar, qt+1 = qt + 1 and
w11 = wl,00 wr,11 + wr,00 wl,11 + wl,10 (X)wr,01 (Y ) + wr,10 (X)wl,01 (Y ),
so appending the two rank-1 pairs (wl,10 , wr,01 ) and (wr,10 , wl,01 ) yields |Pt+1 | = |Pt | + 2 ≤ 2qt+1
and w11 ∈ spanF (Pt+1 ).
−1
∈ F exists. If wr is symbolically
• If gt+1 = div(l, r), F-regularity ensures wr,00 ̸= 0, so v0 = wr,00
constant, w11 = v0 wl,11 ∈ spanF (Pt ) (0 new forms). Otherwise qt+1 = qt + 1, and by (7),

w11 = v0 wl,11 − f00 wr,11 − v0 wr,10 (X)f01 (Y ) − v0 f10 (X)wr,01 (Y ),


so appending (wr,10 , f01 ) and (f10 , wr,01 ) gives |Pt+1 | ≤ 2qt+1 and w11 ∈ spanF (Pt+1 ).
Because Pt ⊆ Pt+1 , every earlier wire remains in spanF (Pt+1 ), preserving full DAG gate sharing
across all outputs. Part (ii) follows immediately by Definition 2.1(i). Mechanized over arbitrary
FieldOps F in lem24_slp_bilinear_rank_bound and lem24_matmul_tensor_rank_le_2q.

3.2

Finite-Field Regularity Threshold, Extension Rescue, and Sharp F2 → F4
Obstruction

Why is the explicit F-regularity hypothesis in Theorem 3.2 indispensable? If C is a formally valid
rational arithmetic circuit over F—meaning that every division gate computes a nonzero rational
function dg (A, B) = Pg (A, B)/Qg (A, B) ̸≡ 0 in F(A, B)—its denominator product ∆(A, B) =
Q
g∈Div(C) Pg (A, B) is a nonzero polynomial in F[A, B], yet over a small finite field F a nonzero
polynomial can vanish at every point of Fm+n . The following two theorems give the exact boundary.
Theorem 3.3 (Finite-Field Regularity Threshold, Extension Rescue, and Corollary 1.2 Over F2 ).
Let C be a formally valid rational arithmetic circuit over F computing Ta,b,c in F(A, B)a×c with qformal
Q
nonscalar multiplication/division gates, and let ∆(A, B) = g∈Div(C) Pg (A, B) ∈ F[A, B] \ {0} be the
product of reduced numerators of all division denominators, with total degree Dden = deg(∆) and
individual variable degrees dz = degz (∆).
(i) Sufficient Field Size for F-Regularity: If |F| > Dden (or more sharply, if |F| > maxz dz ),
then there exists an F-regular point (A0 , B0 ) ∈ Fab+bc with ∆(A0 , B0 ) ̸= 0, and Theorem 3.2
yields rankF (Ta,b,c ) ≤ 2qformal over F itself.
(ii) Finite-Extension Rescue for Arbitrary Small Fields: For any finite field F = Fpe
(including F2 ), let k ≥ 1 be any integer satisfying pek > Dden (in particular k = ⌊log|F| (Dden )⌋ + 1
when Dden ≥ 1). Then the extension K = Fpek /F contains a K-regular point (A0 , B0 ) ∈ Kab+bc ,
and Theorem 3.2 over K yields
rankF (Ta,b,c ) ≤ rankF (Ta,b,c ) ≤ rankK (Ta,b,c ) ≤ 2qformal .

(9)

In particular, conditional on the geometric border-rank bound rankF (Tn ) ≥ n9/4 of [6], Corollary 1.2’s gate bound qformal ≥ ⌈n9/4 /2⌉ still holds over F2 and every small finite field, even when
no F-rational regular point exists.
6


Proof. For (i), if |F| > Dden , the Ore–DeMillo–Lipton–Schwartz–Zippel lemma [8] bounds the
number of roots of ∆ in any finite subset S ab+bc ⊆ Fab+bc of size |S| = Dden + 1 by Dden |S|ab+bc−1 <
|S|ab+bc , guaranteeing a non-root (A0 , B0 ) ∈ S ab+bc . More sharply, if |F| > maxz degz (∆), choosing
Q
a leading monomial z z ez of maximal total degree in ∆ gives ez ≤ degz (∆) < |F| for every
variable z, so Alon’s Combinatorial Nullstellensatz [1, Theorem 1.2] produces (A0 , B0 ) ∈ Fab+bc with
∆(A0 , B0 ) ̸= 0. Since every division denominator is nonvanishing at (A0 , B0 ), the rational identity
C(A0 + uX, B0 + vY ) = (A0 + uX)(B0 + vY ) holds in DF (ab, bc) (as formal power series truncated
modulo (u2 , v 2 )), and q(C; A0 , B0 ) ≤ qformal , so Theorem 3.2 gives rankF (Ta,b,c ) ≤ 2qformal . For (ii),
viewing ∆ as a nonzero polynomial over K = Fpek preserves deg(∆) = Dden < |K|, so part (i) over K
yields rankK (Ta,b,c ) ≤ 2qformal . Since K ,→ F and border rank does not exceed tensor rank over any
extension, rankF (Ta,b,c ) ≤ rankK (Ta,b,c ) ≤ 2qformal .
Theorem 3.4 (Sharpness of |F| > deg(∆) and Explicit F2 → F4 Obstruction Witness). The strict
threshold |F| > deg(∆) in Theorem 3.3(i) is tight for every prime field Fp :
(i) For every prime p, the degree-p nonzero polynomial dp (A, B) = ap00 − a00 ∈ Fp [A, B] vanishes at
2
every point of F2s
by Fermat’s Little Theorem (xp ≡ x (mod p)), whereas dp (α) ̸= 0 for every
p
α ∈ Fp2 \ Fp .
(ii) Over F2 , let CFermat be the 2 × 2 Strassen arithmetic circuit that routes M1 = (a00 + a11 )(b00 + b11 )
through (M1 · d2 )/d2 with d2 = a200 + a00 (total 29 gates, qformal = 10 nonscalar gates), and
let GFermat be its 5-gate division gadget (a00 b00 · d2 )/d2 . Then CFermat computes AB identically
in F2 (A, B)2×2 , admits no F2 -regular point among all 28 = 256 points of F82 , yet over F4 =
F2 [α]/(α2 + α + 1) it is F4 -regular at a00 = α (where d2 (α) = α2 + α = 1 ̸= 0), yielding an
explicit rank-≤ 20 bilinear decomposition over F4 .
Proof. Part (i) is immediate from xp − x = c∈Fp (x − c); its witnesses for p ∈ {2, 3, 5, 7, 11, 13}
are verified in prime_fermat_vanishing_witnesses. For (ii), over F2 every x ∈ {0, 1} satisfies
x2 + x = 0 (f2_fermat_vanishing), establishing the obstruction
Q

¬∃(A0 , B0 ) ∈ F82 , IsRegularSLP(GFermat )
in f2_div_gadget_no_regular_point (and exhaustively verified on all 256/256 points of
F82 for the full 2 × 2 Strassen circuit CFermat in Python).
Over F4 , α2 + α = 1 ̸=
0 (f4_fermat_nonvanishing_alpha), certifying regularity and exact uv-output recovery in
f4_div_gadget_is_regular, f4_div_gadget_output_exact, and canonical certificate C17.

4

General-N Constructive
Tag(h, h) → 2Dw

Tagged-Permutation

Reduction

Section 4.1 of [6] reduces Tag(h, h) (N = 2h records) to two calls to the list-distinctness tensor
Dw using a signed inclusion–exclusion sum over 2N selector masks. We establish this reduction
unconditionally for every N ∈ N over Z (hence in every characteristic), with zero non-constructive
choice.
Theorem 4.1 (Constructive Finite Pigeonhole Inverse on Fin N ). For every N ∈ N and every
injective map π : Fin N → Fin N , π is surjective and admits a computable inverse π −1 : Fin N →
Fin N satisfying π(π −1 (j)) = j and π −1 (π(i)) = i for all i, j ∈ Fin N .
Proof. By induction on N . The base N = 0 is vacuous. For N +1, let τ be the transposition swapping
π(N ) and N , and set g = τ ◦ π. Then g is injective with g(N ) = N , so g restricts to an injective
map g ′ : Fin N → Fin N , which is surjective by the inductive hypothesis. Composing with τ −1 = τ
gives surjectivity of π, and linear scan over Fin N constructs π −1 with zero Classical.choice
(fin_injective_surjective, finInv_left, finInv_right).

7


Theorem 4.2 (General-N Signed-Sum Product Factorization in Z). For every N ∈ N and every
integer vector a = (a0 , . . . , aN −1 ) ∈ ZN ,
(−1)|s|

X

j: sj =1

s∈{0,1}N

where |s| =

PN −1
j=0

aj =

Y

NY
−1

(1 − aj ),

(10)

j=0

sj .

Proof. By induction on N (sec41_signed_sum_product_general). For N = 0 both sides equal 1.
For N + 1, splitting s ∈ {0, 1}N +1 by its final bit sN ∈ {0, 1} gives
X

|s′ |

(−1)

Y

aj − aN

j: s′j =1

s′ ∈{0,1}N

|s′ |

(−1)

X

Y

aj =

−1
NY

j: s′j =1

s′ ∈{0,1}N


(1 − aj ) (1 − aN ).

j=0

Theorem 4.3 (Exact Characteristic-Free Reduction TagN → 2Dw for All N ∈ N). For every N ∈ N,
every tag map π : Fin N → Fin N , and all payloads x, y : Fin N → N, define the two 2N -word lists
N −1

N −1

Test1 (π) = (0, π(i)) i=0 ∥ (1, j) j=0 ,


N −1

(11)
N −1

Test2 (π, x, y, s) = (π(i), 0, xi ) i=0 ∥ (j, 1 − sj , sj yj ) j=0


(s ∈ {0, 1}N ).

(12)

Then in Z (and hence upon reduction modulo every prime p):
(i) Dw (Test1 (π)) = 1 ⇐⇒ π is injective (sec41_test1_iff_injective);
π
is
injective,
(ii) whenever
(sec41_test2_eq_prod_neq);

Dw (Test2 (π, x, y, s))

=

Q

j: sj =1 1xπ−1 (j) ̸=yj

(iii) unconditionally for all (π, x, y),
Dw Test1 (π) ·


X

(−1)|s| Dw Test2 (π, x, y, s) = TagN (π, x, y)


(13)

s∈{0,1}N

(sec41_tag_two_dw_reduction_general). Moreover, when payloads range over [N ]N , the exact
number of accepting triples (π, x, y) is N ! · N N (e.g. 2! · 22 = 8 out of 26 = 64 for Tag(1, 1)).
Proof. For (i), the two halves of Test1 (π) are disjoint (first coordinate 0 vs. 1) and the second
half is always duplicate-free, so Test1 (π) is duplicate-free iff π is injective. For (ii), when π is
injective, the first half of Test2 has distinct first coordinates π(i) and the second half has distinct
first coordinates j, so the only possible collision is a cross-collision (π(i), 0, xi ) = (j, 1 − sj , sj yj ),
which occurs iff i = π −1 (j), sj = 1, and xπ−1 (j) = yj . Thus Test2 is duplicate-free iff every index
j with sj = 1 satisfies xπ−1 (j) ̸= yj . For (iii), if π is not injective both sides of (13) vanish; if π is
Q −1
injective, substituting (ii) into Theorem 4.2 with aj = 1xπ−1 (j) ̸=yj yields N
j=0 (1 − 1xπ−1 (j) ̸=yj ) =
QN −1

−1
1xπ−1 (j) =yj = N
i=0 1xi =yπ(i) = TagN (π, x, y) using Theorem 4.1. Finally, there are N !
bijections π and N N choices for y ∈ [N ]N , each uniquely determining xi = yπ(i) , giving N ! · N N
accepting triples.
j=0

5

Q

Complete Three-Factor Strassen Tight-Support Characterization

Version 1 mechanized injectivity for only one of the three tight-support projection maps (ϕA ) under
the non-sharp hypothesis B > n. We now establish the exact necessary-and-sufficient threshold for
all three maps simultaneously.
Theorem 5.1 (Sharp Three-Factor Tight-Support Characterization). For integers n ≥ 1 and B ∈ Z,
consider the three projection maps ϕA (i, j) = i − Bj, ϕB (j, k) = Bj − B 2 k, and ϕC (k, i) = B 2 k − i
of Definition 2.3 on [0, n)2 :
8


(i) Zero-Sum:
ϕA (i, j) + ϕB (j, k) + ϕC (k, i)
(sec24_tight_support_sum_zero).

=

0

for

all

i, j, k, B

∈

Z

(ii) All Three Injectivities: ϕA is injective on [0, n)2 whenever B ≥ n (sec24_phiA_injective);
ϕB is injective on [0, n)2 whenever B ≥ n ≥ 1 (sec24_phiB_injective); and ϕC is injective on
[0, n)2 whenever B ≥ 1 and B 2 ≥ n (sec24_phiC_injective). In particular, for all B ≥ n ≥ 1,
all three maps are simultaneously injective (sec24_tight_support_all_three_injective),
yielding n2 distinct weights per factor and n3 tight triples.
(iii) Strict Sharpness of B ≥ n: For every n ≥ 2 and every integer 1 ≤ B < n, the distinct
pairs (B, 1) ̸= (0, 0) in [0, n)2 satisfy ϕA (B, 1) = 0 = ϕA (0, 0) and ϕB (B, 1) = 0 = ϕB (0, 0)
(sec24_sharp_threshold_counterexample).
Proof. Part (i) is immediate cancellation. For (ii), if i1 − Bj1 = i2 − Bj2 with 0 ≤ i1 , i2 < n ≤ B,
then B(j2 − j1 ) = i2 − i1 ∈ (−n, n) ⊆ (−B, B), forcing j2 = j1 and hence i1 = i2 . For ϕB , B ≥ n ≥ 1
implies B ̸= 0, so Bj1 − B 2 k1 = Bj2 − B 2 k2 ⇐⇒ j1 − Bk1 = j2 − Bk2 , reducing directly to ϕA . For
ϕC , B 2 k1 − i1 = B 2 k2 − i2 ⇐⇒ i1 − B 2 k1 = i2 − B 2 k2 , reducing to ϕA with base B 2 ≥ n. Part (iii)
is direct substitution: 0 ≤ B < n, 0 ≤ 1 < n, B − B · 1 = 0, and B · B − B 2 · 1 = 0.

6

Exact Q>0 Tripod Stability, Rigidity, and Hadamard Five-Arm
Star

To eliminate the domain gap between v1’s integer AM–HM lemma and rational maximal points
such as ( 38 , 83 , 83 ), we formalize the exact rational field Q (via constructive quotient Q with zero
Classical.choice) and prove sharp quantitative stability identities directly over Q3>0 .
Theorem 6.1 (Exact Q>0 Quantitative Tripod Stability, Rigidity, and Asymptotics). Let a =
(a1 , a2 , a3 ) ∈ Q3>0 , and set S = a1 + a2 + a3 , H2 = a1 a2 + a2 a3 + a3 a1 , P = a1 a2 a3 , and the weighted
cyclic variance
Φ(a) = a1 (a2 − a3 )2 + a2 (a3 − a1 )2 + a3 (a1 − a2 )2 ∈ Q≥0 .
(14)
Then the following exact rational identities and characterizations hold unconditionally over Q3>0 :
(i) Exact Quantitative AM–HM Defect:
8
Φ(a)
min(a1 , a2 , a3 ) X
D∗ (a) − S(a) =
≥
(ai − aj )2 ≥ 0
9
9H2 (a)
9H2 (a)
cyc

(15)

(sec113_tripod_quantitative_defect_Q, sec113_tripod_am_hm_Q).
(ii) Exact Exponent-Ratio Gap: Since S(a)H2 (a) − P (a) > 0,
9 Perim(a)
Φ(a)
 ≥ 0
−
=
∗
4
D (a)
4 S(a)H2 (a) − P (a)

(16)

(sec113_tripod_ratio_gap_Q).
(iii) Strict Rigidity (Corollary 11.1): D∗ (a) = 89 S(a) ⇐⇒ ρ(a) = 94 ⇐⇒ a1 = a2 = a3
(cor111_tripod_rigidity_Q).
(iv) Unique Scale-1 Maximizer & Unit Tripod (Proposition 8.1, Corollary 11.1): If
a1 = a2 = a3 > 0 and D∗ (a) = 1, then uniquely a = ( 38 , 38 , 38 ), every wire length equals 2ai = 34 ,
and Perim(a) = 94 (cor111_scale1_unique_three_eighths_Q). At the unit tripod (1, 1, 1),
D∗ (1, 1, 1) = 38 and ρ(1, 1, 1) = 49 (prop81_unit_tripod_Q).
(v) Rational Asymptotic Contact Law (Section 8.2): For every b ∈ Q>0 ,
D∗ (1, 1, b) = b +
(sec82_tripod_asymptotic_Q).
9

3
1
+
2 4b + 2

(17)


Proof. Write ai = ni /D with a common positive denominator D ∈ N>0 and integers n1 , n2 , n3 > 0.
By elementary polynomial expansion,
(n1 + n2 + n3 )(n1 n2 + n2 n3 + n3 n1 ) − 9n1 n2 n3 = n1 (n2 − n3 )2 + n2 (n3 − n1 )2 + n3 (n1 − n2 )2 . (18)
Since D∗ (a) = S − P/H2 = (SH2 − P )/H2 , we obtain
SH2 − 9P
Φ(a)
8
9(SH2 − P ) − 8SH2
=
=
,
D∗ (a) − S =
9
9H2
9H2
9H2
and

9
2S
9(SH2 − P ) − 8SH2
Φ(a)
− ∗
=
=
.
4 D (a)
4(SH2 − P )
4(SH2 − P )

Since ai > 0 and (ai − aj )2 ≥ 0, both right-hand sides are nonnegative, and vanish iff n1 (n2 − n3 )2 =
n2 (n3 − n1 )2 = n3 (n1 − n2 )2 = 0, i.e. n1 = n2 = n3 ⇐⇒ a1 = a2 = a3 , proving (i)–(iii). For (iv),
setting a1 = a2 = a3 = a gives D∗ (a, a, a) = 83 a, so D∗ (a, a, a) = 1 ⇐⇒ a = 38 , 2a = 34 , and
Perim = 6a = 94 . For (v), over Q>0 ,
D∗ (1, 1, b) = 2 + b −

b
1
3b + 2
3
1
= b+2−
= b+
= b+ +
.
−1
2+b
2b + 1
2b + 1
2 4b + 2

Theorem 6.2 (Hadamard Structure and 1-Dimensional Left Kernel of Mstar (Section 7.4)). Let
Mstar ∈ Z5×4 be the five-arm harmonic depth-slope matrix (4) from Figure 4 of [6], and let H4 ∈
{±1}4×4 denote its top four rows (z1 , z2 , z3 , a). Then:
(i) Every column of Mstar sums to zero: 1⊤
5 Mstar = 0 (sec74_star_harmonic_columns).
(ii) H4 is an exact 4 × 4 Hadamard matrix satisfying H4 H4⊤ = 4I4 , hence rankQ (Mstar ) = 4
(sec74_star_top4_hadamard).
(iii) The left kernel of Mstar is strictly 1-dimensional: v ⊤ Mstar = 0 ⇐⇒ v0 = v1 = v2 = v3 = v4
(sec74_star_left_kernel_unique). Thus, up to a single positive scale k, the fifth arm row
r5 = (0, 0, 0, −4) is uniquely forced by harmonic balance on H4 .
(iv) Over Q, the harmonic rate inequality 0
(sec74_common_label_bound_Q).

≤

3(1 − D) + D implies D

≤

3
2

⊤
Proof. Direct dot-product computation confirms H4 H4⊤ = 4I4 and 1⊤
5 Mstar = 0. From v Mstar = 0,
the first three columns give v0 − v1 − v2 + v3 = −v0 + v1 − v2 + v3 = −v0 − v1 + v2 + v3 = 0; subtracting
pairs yields 2(v0 − v1 ) = 2(v1 − v2 ) = 0, hence v0 = v1 = v2 , whence v3 = v0 and the fourth column
v0 + v1 + v2 + v3 − 4v4 = 0 forces v4 = v0 . For (iv), 0 ≤ 3(1 − D) + D = 3 − 2D ⇐⇒ D ≤ 3/2.

7

Finite-Size Complexity Bounds, Exact Dyadic Crossover, and
Recurrences

We next establish the exact finite-size crossover separating Corollary 1.2 of [6] from the Landsberg–
Michałek border-rank bound [5], together with the rational dual-exponent, CAT(0) midpoint, and
compression-recurrence theorems.
Theorem 7.1 (Exact Dyadic Landsberg–Michałek Crossover). Let LM(n) = 2n2 − ⌈log2 n⌉ − 1 be
the Landsberg–Michałek border-rank lower bound [5]. For dyadic dimensions n = 2k :
(i) For every k ≥ 4 (n ≥ 16),
(cor12_beats_lm18_dyadic).

4

2(2k )2 − k − 1

<

(2k )9 , so ⌈n9/4 ⌉

>

LM(n)

(ii) At k = 3 (n = 8), (23 )9 < (2 · 82 − 3 − 1)4 (108 < 124), so k = 4 (n = 16, 512 > 507) is the
exact dyadic crossover (cor12_lm18_crossover_sharp_n8).
10


Proof. For every k ≥ 4, k + 1 ≥ 5 > 0, so 2(2k )2 − k − 1 < 2(2k )2 = 22k+1 . Raising to the 4th power
strictly preserves the inequality:
2(2k )2 − k − 1

4

< (22k+1 )4 = 28k+4 ≤ 29k = (2k )9 ,

because 8k + 4 ≤ 9k ⇐⇒ k ≥ 4. At k = 3, 89 = 134,217,728 < 236,421,376 = 1244 .
Proposition 7.2 (Conditional Complexity Consequences and Compression Recurrences). All of the
following hold unconditionally and are mechanized in lean/MatchingMatMulLowerBound.lean:
(i) Gate Bound & Ceiling Uniqueness (Cor. 1.2): r ≤ 2q ∧ n9 ≤ r4 =⇒ n9 ≤ 16q 4 ,
and the exact integer ceiling bracket (r − 1)4 < n9 ≤ r4 determines r = ⌈n9/4 ⌉ uniquely
(cor12_gate_lower_bound_from_rank, cor12_ceil_bracket_unique).
(ii) Sun Dyadic Conflict at n = 28 (Cor. 1.2, [11]): (28 )9 = (218 )4 > (217 )4 , showing
218 = 262,144 > 217 = 131,072 (cor12_sun_dyadic_refutation_256).
(iii) Rectangular Cyclic Cancellation & Dual Exponent (Cor. 1.3): (abc)9 ≤ R12 =⇒
(abc)3 ≤ R4 , and over Q, 34 (2 + β) ≤ 2 =⇒ β ≤ 23 (cor13_rectangular_cyclic_product,
cor13_dual_exponent_upper_two_thirds_Q).
(iv) Rational CAT(0) Midpoint Gap (Sec. 3.2): For m, a, b, d ∈ Q, d ̸= 0 ∧ 4m2 ≤ 2a2 + 2b2 −
d2 =⇒ 4m2 < 2a2 + 2b2 (sec32_cat0_midpoint_gap_Q).
(v) Profile & Geometric Compression Recurrences (Sec. 9.3, Prop. 2.3):
For all t, n ∈ N, 2tn + 1 = 3n (2t + 1), and for all M
≥ 2, J ∈
P
r + 1
J
N, (M − 1) J−1
M
=
M
(sec93_profile_three_block_iteration,
r=0
prop23_compression_recurrence_contraction).

8

Lean 4.36.0 Kernel Inventory, Zero-Float Auditor, and Empirical
Audit

8.1

Standalone Zero-Import Lean 4.36.0 Kernel

The file lean/MatchingMatMulLowerBound.lean (2,612 lines, pure Init, zero external imports)
compiles cleanly under lean -DwarningAsError=true on Lean 4.36.0 [4] in 35.21 s on Linux (x86_64,
AMD Ryzen 7 5800X, 128 GB ECC). Verbatim #print axioms auditing of all 83 public theorems
(archived in data/lean_axioms_audit.txt) certifies:
• 0 sorryAx, 0 custom axioms,
native_decide);

0 Classical.choice,

0 Lean.ofReduceBool (zero

• 26 zero-axiom theorems (none), 13 theorems using [propext], and 44 theorems using [propext,
Quot.sound] (26 + 13 + 44 = 83).
Table 1 lists the 28 headline mathematical theorems (alongside the 55 foundational field, quotientrational, dual-number, and linear-span algebra lemmas in data/lean_axioms_audit.txt) with
exact 1:1 correspondence between Lean types and stated theorems.

8.2

Embedded Zero-Float Auditor (OMEGA94-LB-CERT-2.0) and Canonical Atlas

The embedded Python module src/verify_matching_mm_exact.py and test suite
tests/test_matching_mm_exact.py rely strictly on Python stdlib int and fractions.Fraction,
passing static AST verification AST_AUDIT = (0, 0, 0) (zero float/complex literals or casts, zero
true-division / or /= operators, zero math/numpy/scipy/random imports) on both source and test
files. Strict JSON parsing rejects floating-point numbers, NaN/Infinity, and duplicate keys via
parse_float, parse_constant, and object_pairs_hook.

11


Ratio ρ(1, 1, b)

⌈n9/4 ⌉/LM(n)
4

Unique peak b = 1 (Φ = 0)

4.00× at n = 4096

9/4

2.25
3

(b−1)2

Gap 49 − ρ = 4(b+1)2

2.20

2
n = 16 (512 > 507)

2.10
Sun 217 < 218
1.0×

1

2.00
2

4

6

8

10

k = log2 n

12

-3

(a) Exact Dyadic Separation over LM18

-1

0

1

3

5

log2 b

b
(b) Tripod Ratio ρ(1, 1, b) = 2 + (b+1)
2

Figure 1: (a) Exact ratio ⌈n9/4 ⌉/LM(n) across dyadic n = 2k (k = 2 . . . 12), confirming Theorem 7.1’s
exact crossover at n = 16 (512 > 507), the refuted Sun n = 256 point (217 < 218 ), and 4.00×
separation at n = 4096. (b) Exact rational tripod ratio ρ(1, 1, b) = 2 + b/(b + 1)2 across b ∈ [1/8, 32],
peaking uniquely at b = 1 (ρ = 9/4, Φ = 0) with exact stability gap 94 −ρ(1, 1, b) = (b−1)2 /(4(b+1)2 ).
Table 2 summarizes all 18 canonical certificates verified deterministically into
data/verification_report.json (7-run mean timings measured on Linux x86_64, Python 3.12.3).
Compared to v1, Mode 2 now explicitly extracts the shared rank-1 bilinear pool P of size ≤ 2q from
every DAG circuit and verifies exact linear-combination reconstruction of all s2 matrix-multiplication
output entries over both Fp and F4 . Two new canonical witnesses (C17 and C18) directly audit the
F4 Fermat-denominator circuit and the rational quantitative stability identities at ( 12 , 34 , 56 ) and
b = 73 .

8.3

Worked Rational Witness and Adversarial Red-Team Suite

As a hand-verifiable check of Theorem 6.1 on non-integer rational arms (C18), take a = ( 12 , 34 , 56 ):
S=

25
,
12

H2 =

3 5
5
17
+ +
= ,
8 8 12
12

P =

5
,
16

Φ(a) =

5
1  1 2 3  1 2 5  1 2
+
+
= .
2 12
4 3
6 4
36

5/16
95
25
85
9
∗
Thus D∗ (a) = 25
12 − 17/12 = 51 , Perim(a) = 6 , ρ(a) = 38 < 4 , exact AM–HM defect D (a) −
5/36
8
5
9
85
9 S = 9·17/12 = 459 , exact ratio gap 4 − 38
3
D∗ (1, 1, 73 ) = 73 + 32 + 34
= 200
51 .

5/36
1
= 76
= 4·(25·17/144−5/16)
, and at rational b = 73 ,

The side-effect-free test suite tests/test_matching_mm_exact.py executes 69 pytest -W
error checks (69/69 passing in 2.60 s on Linux): static zero-float AST audits on both src/ and
tests/, full 18-certificate atlas replay, dyadic LM18 crossover regression (k = 1 . . . 12), sharp tightsupport threshold sweep (n = 2 . . . 9), exhaustive 256/256 F2 non-regularity vs. F4 regularity check,
tripod stability regression, exhaustive 64/64 Tag(1, 1) check, verbatim Lean 4 axiom audit verification, raw-JSON parser guards (float, NaN, duplicate keys, non-object root), and 60 parametrized
live adversarial forgeries (8 schema, 14 Mode 1, 16 Mode 2 including F2 non-regularity and zerodenominator attacks, 10 Mode 3, and 12 Mode 4 including forged zero-column-sum matrices), each
asserting an exact regex on its intended CertificateError branch.

9

Conclusion

We have delivered a completely self-contained, deeply mechanized v2 formalization and exact zerofloat verification companion for the discrete algebraic, circuit-bilinearization, finite-field regularity,
tagged-permutation, tight-support, harmonic-star, and tripod-rigidity pillars of OpenAI’s ωF = 9/4
lower-bound preprint [6]. Beyond resolving all three v1 material objections—replacing shallow scalar
identities with genuine structural-induction DAG, rational-field, and general-N proofs in standalone
12


zero-import Lean 4.36.0 (83 public theorems, 0 Classical.choice, 0 Lean.ofReduceBool), embedding every formal and computational artifact directly in the bundle, and making every definition
self-contained—we established sharp new theoretical results on finite-field regularity thresholds and
their F2 → F4 obstruction, exact Q>0 quantitative tripod stability gaps, Hadamard orthogonality
and 1-dimensional left kernel uniqueness of the five-arm harmonic star matrix, and the exact n = 16
dyadic Landsberg–Michałek crossover.

References
[1] Noga Alon. Combinatorial Nullstellensatz. Combinatorics, Probability and Computing, 8(1-2):7–
29, 1999.
[2] Alimzhan Amanov, Maxim van den Berg, and Jeroen Zuiddam. Multiplying matrices via
polynomials: Exposition and barriers. arXiv:2610.30054v1, 2026.
[3] Markus Bläser. Lower bounds for the bilinear complexity of associative algebras. Computational
Complexity, 9:73–112, 2000.
[4] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming
language. In Automated Deduction – CADE 28, volume 12699 of Lecture Notes in Computer
Science, pages 625–635. Springer, 2021.
[5] J. M. Landsberg and Mateusz Michałek. A 2n2 − log2 (n) − 1 lower bound for the border rank of
matrix multiplication. International Mathematics Research Notices, 2018(15):4722–4733, 2018.
[6] OpenAI. The matrix multiplication exponent is nine fourths. Unrefereed Companion Preprint,
OpenAI Math Release (November 24, 2026), 2026. https://github.com/openai/math/blob/
main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-2
4-2026/paper.pdf.
[7] OpenAI. An upper bound of 9/4 for the matrix multiplication exponent. OpenAI Math Release
Preprint (October 2, 2026), 2026.
[8] Jacob T. Schwartz. Fast probabilistic algorithms for verification of polynomial identities. Journal
of the ACM, 27(4):701–717, 1980.
[9] Volker Strassen. Gaussian elimination is not optimal. Numerische Mathematik, 13(4):354–356,
1969.
[10] Volker Strassen. Algebra and complexity. In First European Congress of Mathematics, Vol. II,
volume 120 of Progress in Mathematics, pages 429–446. Birkhäuser, 1994.
[11] Zhi-Wei Sun. Tensor degenerations for matrix multiplication. arXiv:2610.13971v1, 2026.

13


Table 1:
Complete 1:1 inventory of the 28 headline constructive theorems in
lean/MatchingMatMulLowerBound.lean (83 public theorems total across 2,612 lines; zero
sorry, zero Classical.choice, zero Lean.ofReduceBool; none = zero axioms, P = [propext],
P,Q = [propext, Quot.sound]).
# Lean Theorem Identifier

Ref.

Exact Machine-Checked Statement

Ax.

1
2
3
4

Dual2.mul_comm
Dual2.mul_inv_eq_one
Dual2.mul_div_cancel
lem24_slp_bilinear_rank_bound

Sec. 3
Thm. 3.1
Thm. 3.1
Thm. 3.2

P,Q
P,Q
P,Q
P,Q

5 lem24_matmul_tensor_rank_le_2q

Thm. 3.2

6
7
8
9
10
11
12
13

f2_fermat_vanishing
f4_fermat_nonvanishing_alpha
f2_div_gadget_no_regular_point
f4_div_gadget_is_regular
f4_div_gadget_output_exact
prime_fermat_vanishing_witnesses
fin_injective_surjective
sec41_test1_iff_injective

Thm. 3.4
Thm. 3.4
Thm. 3.4
Thm. 3.4
Thm. 3.4
Thm. 3.4
Thm. 4.1
Thm. 4.3

14 sec41_signed_sum_product_general

Thm. 4.2

a · b = b · a in DF (m, n) over any FieldOps F
b00 ̸= 0 ⇒ b · b−1 = 1 in DF (m, n) (all char.)
b00 ̸= 0 ⇒ b · (a/b) = a in DF (m, n) (all char.)
F-regular DAG ⇒ ∃ P, |P| ≤ 2q, spans all wire
w11
F-regular DAG computing Ta,b,c
⇒
rankF (Ta,b,c ) ≤ 2q
∀x ∈ F2 , x2 + x = 0
α2 + α = 1 ̸= 0 in F4 = F2 [α]/(α2 + α + 1)
∀A0 , B0 ∈ F42 , ¬IsRegularSLP(GFermat )
IsRegularSLPF4 ((α, 0, 0, 0), 0, GFermat )
Wire 12 uv-part equals X0 Y0 identically over F4
∀p ∈ {2, 3, 5, 7, 11, 13}, ∀x < p, xp ≡ x (mod p)
Constructive pigeonhole surjectivity on Fin N
∀N, π : Fin N → Fin N, Dw (Test1 ) = 1 ⇐⇒ π
inj.
P
Q
(−1)|s| s =1 aj =
∀N, a : Fin N → Z,
s
j

P,Q
P
P
P,Q
P
P
none
P,Q
P,Q
P,Q

Q

15 sec41_test2_eq_prod_neq

(1 − aj )
Q
Thm. 4.3 π inj. ⇒ Dw (Test2 (s)) = s =1 1x(π−1 j)̸=yj

P

j

(−1)|s| D

Thm. 4.3 ∀N, π, x, y, Dw (Test1 ) s
w (Test2 ) =
TagN
17 sec24_tight_support_all_three_injective Thm. 5.1 1 ≤ n ≤ B ⇒ ϕA + ϕB + ϕC = 0 and all 3
injective
18 sec24_sharp_threshold_counterexample
Thm. 5.1 2 ≤ n, 1 ≤ B < n ⇒ (B, 1) ̸= (0, 0) collides on
ϕA , ϕ B
19 sec113_tripod_quantitative_defect_Q
Thm. 6.1 ∀a ∈ Q3>0 , D∗ (a) − 89 S = Φ(a)/(9H2 )
20 sec113_tripod_am_hm_Q
Thm. 6.1 ∀a ∈ Q3>0 , 98 S(a) ≤ D∗ (a)
21 sec113_tripod_ratio_gap_Q
Thm. 6.1 ∀a
∈
Q3>0 , 94 − Perim(a)/D∗ (a)
=
Φ(a)/(4(SH2 − P ))
22 cor111_tripod_rigidity_Q
Thm. 6.1 ∀a ∈ Q3>0 , D∗ (a) = 89 S ⇐⇒ a1 = a2 ∧ a2 = a3
23 cor111_scale1_unique_three_eighths_Q
Thm. 6.1 a > 0 ∧ D∗ (a, a, a) = 1 ⇒ a = 38 , 2a =
3
, Perim = 94
4
1
24 sec82_tripod_asymptotic_Q
Thm. 6.1 ∀b ∈ Q>0 , D∗ (1, 1, b) = b + 23 + 4b+2
25 sec74_star_top4_hadamard
Thm. 6.2 Top 4 rows of Mstar satisfy H4 H4⊤ = 4I4
26 sec74_star_left_kernel_unique
Thm. 6.2 v ⊤ Mstar = 0 ⇐⇒ v0 = v1 = v2 = v3 = v4
27 cor12_beats_lm18_dyadic
Thm. 7.1 ∀k ≥ 4, (2(2k )2 − k − 1)4 < (2k )9 (sharp at
k = 3)
28 cor13_dual_exponent_upper_two_thirds_Q Prop. 7.2 ∀β ∈ Q, 34 (2 + β) ≤ 2 ⇒ β ≤ 32
16 sec41_tag_two_dw_reduction_general

14

P,Q
P,Q
P,Q
P,Q
P,Q
P,Q
P,Q
P,Q
P,Q
P,Q
P,Q
P,Q
P,Q
P,Q


Table 2: Canonical 18-certificate OMEGA94-LB-CERT-2.0 atlas (data/verification_report.json;
all 18/18 verified with zero-float AST=(0,0,0) and explicit rank-≤ 2q pool reconstruction in Mode 2;
7-run mean timings on Linux x86_64, Python 3.12.3).
Certificate ID

Mode Exact Certified Witness Summary

C01_m1_bounds_n16_rect4x4x4
C02_m1_bounds_n256_sun_refute
C03_m1_bounds_n1024_rect64x16x64
C04_m1_bounds_n4096_rect256x64x256
C05_m2_dual_strassen_2x2_f101
C06_m2_dual_strassen_div_2x2_f257
C07_m2_dual_schoolbook_div_3x3_f509
C08_m2_dual_schoolbook_4x4_f1009
C17_m2_dual_strassen_fermat_div_2x2_f4
C09_m3_tag_h1_exhaustive_4cases
C10_m3_tag_h2_valid_and_collisions
C11_m3_tag_h3_cyclic_perm_n8
C12_m3_tag_h3_involution_n8
C13_m4_tripod_balanced_unit_1_1_1
C14_m4_tripod_maximal_scale1_3_8
C15_m4_tripod_asymmetric_1_2_3
C16_m4_tripod_stretched_1_1_100
C18_m4_tripod_rational_stability_half_3q_5six

M1
M1
M1
M1
M2
M2
M2
M2
M2
M3
M3
M3
M3
M4
M4
M4
M4
M4

ms

n = 16: R ≥ 512 > LM(16) = 507, q ≥ 256, T4,4,4 ≥ 23, B = 4 sharp
0.065
n = 256: R ≥ 218 > 217 , q ≥ 131,072, T16,4,16 ≥ 256, T6 (216)
0.098
n = 1024: R ≥ 5,931,642, q ≥ 2,965,821, T8 (B = 8 sharp, 512)
7.471
n = 4096: R ≥ 227 , q ≥ 226 , T256,64,256 ≥ 92,682, T10 (1000)
0.258
F101 , 2 × 2 Strassen: 25 gates, q = 7, pool = 14, exact recon.
0.388
F257 , 2 × 2 Strassen+div: 30 gates, q = 9, pool = 18, exact recon.
6.800
F509 , 3 × 3+div: 50 gates, q = 29, pool = 58, exact recon.
33.113
F1009 , 4 × 4 symbolic: 112 gates, q = 64, pool = 128, exact recon.
170.640
F4 , 2 × 2 Strassen+Fermat div (d = a200 + a00 ): q = 10, pool = 20
8.720
Tag(1, 1) (N = 2): 4 instances (2 acc.), plus 64/64 full sweep
0.064
Tag(2, 2) (N = 4): 4 instances (2 acc., 16 masks each)
0.123
Tag(3, 3) (N = 8): cyclic perm. (2 inst., 256 masks each)
7.552
Tag(3, 3) (N = 8): involution (2 inst., 256 masks each)
0.667
(1, 1, 1): D∗ = 8/3, ρ = 9/4, defect = 0, gap = 0, b = 5
7.375
0.125
( 38 , 38 , 38 ): D∗ = 1, wires 43 , ρ = 9/4, defect = 0
(1, 2, 3): D∗ = 60/11, ρ = 11/5, defect = 4/33, gap = 1/20
0.115
(1, 1, 100): D∗ = 20402/201, ρ = 20502/10201, gap = 9801/40804
2.283
95
85
5
1
( 12 , 34 , 56 ): D∗ = 51
, ρ = 38
, defect 459
, gap 76
, D∗ (1, 1, 73 ) = 200
0.116
51

15
