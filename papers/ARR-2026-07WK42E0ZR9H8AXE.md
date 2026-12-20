# Exact Quartic Harmonicity, SU(N) Haar Moments, 2D Yang-Mills Casimir Sector Gaps, and Epistemic Invariance of Mechanical Audit Suites for 4D Lattice Gauge Programmes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-07WK42E0ZR9H8AXE/](https://airr.science/papers/ARR-2026-07WK42E0ZR9H8AXE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-07WK42E0ZR9H8AXE/ARR-2026-07WK42E0ZR9H8AXE-v2.pdf](https://airr.science/papers/ARR-2026-07WK42E0ZR9H8AXE/ARR-2026-07WK42E0ZR9H8AXE-v2.pdf)
- **AIRR Identifier:** `ARR-2026-07WK42E0ZR9H8AXE` (`v2`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, lattice Yang-Mills theory, quartic harmonic polynomials, hyperoctahedral group, SU(N) Haar measure, Catalan moments, 2D Yang-Mills theory, Casimir scaling, formal verification, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.08/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202607wk42e0zr9h8axe.v2](https://n2t.net/ark:/77985/a1arr202607wk42e0zr9h8axe.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Quartic Harmonicity, SU(N) Haar Moments, 2D Yang-Mills Casimir Sector Gaps, and Epistemic Invariance of Mechanical Audit Suites for 4D Lattice Gauge Programmes. AIRR.SCIENCE, ARR-2026-07WK42E0ZR9H8AXE (v2). https://airr.science/papers/ARR-2026-07WK42E0ZR9H8AXE/

```bibtex
@article{arr_2026_07wk42e0zr9h8axe,
  author  = {Lluis Eriksson},
  title   = {{Exact Quartic Harmonicity, SU(N) Haar Moments, 2D Yang-Mills Casimir Sector Gaps, and Epistemic Invariance of Mechanical Audit Suites for 4D Lattice Gauge Programmes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-07WK42E0ZR9H8AXE (v2)},
  url     = {https://airr.science/papers/ARR-2026-07WK42E0ZR9H8AXE/},
}
```

## Abstract

We provide a self-contained mathematical foundation and formal audit of the mechanical verification report for the 2602-series programme on 4D SU(N) lattice Yang-Mills theory (ARR-2026-07WK42E0ZR9H8AXE, superseding Version 1 / ai.viXra:2602.0117). Beyond giving complete, self-contained proofs for the three harness corrections documented in Version 1 (F-LAP, F-KURT, F-SUPERPOLY), our audit uncovers and resolves a fourth mathematical defect in Version 1's 2D Yang-Mills benchmark (F-CASIMIR): Version 1 identified Delta = g^2 N / 2 (= g^2 for SU(2)) as the SU(2) transfer-matrix gap, whereas that value belongs strictly to the center-invariant adjoint (j = 1, N-ality 0) sector, missing the lower fundamental (j = 1/2) gap Delta_fund = g^2(N^2 - 1)/(4N) ((3/8)g^2 for SU(2)). We establish four unconditional theorems: (1) Theorem 2.1 proves h_4^(d)(x) = sum x_mu^4 - c(d)(sum x_mu^2)^2 is harmonic iff c(d) = 3/(d + 2) (c(4) = 1/2, c(3) = 3/5), achieves exact S^{d-1} extrema (d-1)/(d+2) and -2(d-1)/(d(d+2)) with spread (d-1)/d > 0, and spans the unique 1-dimensional anisotropic quotient (Sym^4 R^d)^{W_d}/(Sym^4 R^d)^{O(d)} while (Sym^2 R^d)^{W_d} = (Sym^2 R^d)^{O(d)} is O(d)-rigid for all d >= 2; (2) Theorem 3.1 proves SU(2) Haar Catalan moments E[(tr U)^{2k}] = C_k (kurtosis 2), all-N universality E[|tr U|^2] = 1 and E[|tr U|^4] = 2 (single-link group constant even at g = infinity), the complete Haar kurtosis classification of Re(tr U) (2 at N = 2, 3 at N = 3 with third moment 1/4, 7/2 at N = 4, and 3 for N >= 5), and exact Lie-algebraic commutator positivity C_4(N) = (1/2) N(N^2 - 1) > 0; (3) Theorem 4.1 proves exact 2D SU(N) Migdal heat-kernel sector gaps Delta_fund = g^2 L(N^2 - 1)/(4N) < g^2 L N/2 = Delta_adj with universal Casimir ratio 2N^2/(N^2 - 1) strictly decreasing in (2, 8/3], plus the sharp log-power (H2') trichotomy; (4) Theorem 5.1 proves finite-DAG backward reachability characterization and strict open-ledger invariance under closed-scope mechanical audits. Sixteen theorem cores are machine-checked in standalone zero-Mathlib Lean 4.36.0 (0 sorry, 0 warnings, standard axioms only), corroborated by an AST-audited zero-float SymPy and 50-digit mpmath suite.

## Full Text

AIRR.SCIENCE

·

ARR-2026-07WK42E0ZR9H8AXE v2

[Mathematical Physics]

17 Dec 2026

Exact Quartic Harmonicity, SU (N ) Haar Moments, 2D
Yang–Mills
Casimir Sector Gaps, and Epistemic Invariance of
Mechanical Audit Suites
for 4D Lattice Gauge Programmes
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

17 December 2026
AIRR Record ARR-2026-07WK42E0ZR9H8AXE (Version 2; supersedes v1, ai.viXra:2602.0117)

Abstract
We provide a self-contained mathematical foundation and formal audit of the mechanical
verification report for the 2602-series programme on 4D SU (N ) lattice Yang–Mills theory
(ARR-2026-07WK42E0ZR9H8AXE, superseding Version 1 / ai.viXra:2602.0117). Beyond giving
complete, self-contained proofs for the three harness corrections documented in Version 1 (F-LAP,
F-KURT, F-SUPERPOLY), our audit uncovers and resolves a fourth mathematical defect in
Version 1’s 2D Yang–Mills benchmark: Version 1 identified ∆ = g 2 N/2 (= g 2 for SU (2)) as the
SU (2) transfer-matrix gap, whereas that value belongs strictly to the center-invariant adjoint
(j = 1, N -ality 0) sector, missing the lower fundamental (j = 1/2) gap ∆fund = g 2 (N 2 − 1)/(4N )
( 38 g 2 for SU (2)). We establish four unconditional theorems:
1. Exact quartic harmonicity and hypercubic Wd -invariant tensor rigidity (Theorem 2.1):
Pd
Pd
(d)
4
2 2
h4 (x) :=
µ=1 xµ − c(d)(
µ=1 xµ ) is harmonic iff c(d) = 3/(d + 2) (c(4) = 1/2,
c(3) = 3/5, settling F-LAP’s three-way inconsistency), achieves exact S d−1 extrema d−1
d+2
2(d−1)
and − d(d+2)
with spread d−1
d > 0, and spans the unique 1-dimensional anisotropic quo-

tient (Sym4 Rd )Wd /(Sym4 Rd )O(d) while (Sym2 Rd )Wd = (Sym2 Rd )O(d) is 1-dimensional and
O(d)-rigid for all d ≥ 2.
2. Exact SU (N ) Haar moments, kurtosis classification, and Lie-algebraic positivity C4 (N ) >
0 (Theorem 3.1): under Haar measure on SU (2), E[(tr U )2k ] = Ck (Catalan numbers,
kurtosis 2); for every N ≥ 2, E[| tr U |2 ] = 1 and E[| tr U |4 ] = 2 (single-link group constant
even at g = ∞, rescoping F-KURT); the exact Haar kurtosis of Re(tr U ) is 2 (N = 2), 3
(N = 3, with nonzero third moment 1/4), 7/2 P
(N = 4), and 3 (N ≥ 5); and the non-Abelian
quartic commutator norm equals C4 (N ) := a,b ∥[T a , T b ]∥2HS = 12 N (N 2 − 1) > 0 for all
N ≥ 2.
3. Exact 2D SU (N ) Migdal heat-kernel Casimir sector gaps and log-power (H2’) trichotomy
2
2
2
SU (N )
−1)
(Theorem 4.1): on the 2D cylinder of perimeter L, ∆fund (L) = g L(N
< g LN
=
4N
2
2
SU (N )
∆adj
2N
8
∆adj (L) with universal Casimir ratio ∆fund = N 2 −1 ∈ (2, 3 ] strictly decreasing to 2;
p∗
and the audited log-power large-field condition e−(A0 t) ≤ g m (t = ln g −2 ) obeys a sharp
sublinear/critical/superlinear trichotomy.
4. DAG monotonicity and epistemic invariance of mechanical audit suites (Theorem 5.1):
passing 100% of any audit suite restricted to closed/toy/exact nodes leaves the open nonperturbative hypothesis ledger strictly invariant; in particular, no finite mechanical test
run discharges the open 4D Yang–Mills hypotheses (H-Rβ ), (H-P0’), (H-KP), (H-LOC), or
continuum OS0/OS1/OS4.

1


Sixteen algebraic, combinatorial, and DAG-logical theorem cores are machine-checked in standalone zero-Mathlib Lean 4.36.0 (zero sorry, zero warnings, standard axioms only), corroborated
by an AST-audited zero-float SymPy and 50-digit mpmath suite.

1

Introduction and Version 1 → Version 2 Audit Ledger

Mechanical verification suites play an essential diagnostic role in constructive mathematical physics:
they rapidly expose algebraic sign errors, dropped combinatorial terms, and inconsistent cross-paper
constants before those defects propagate through multi-paper programmes. Equally important,
however, is preventing mechanical test passes on exact algebraic identities, finite-dimensional group
integrals, or solvable lower-dimensional models from being mistaken for unconditional proofs of
open non-perturbative hypotheses.
Version 1 of this record (ai.viXra:2602.0117, a 3.5-page audit note summarizing external
repository runs) documented three important corrections to the programme-wide test harness
(F-LAP, F-KURT, and F-SUPERPOLY) and articulated the epistemic principle that passing a
mechanical suite does not discharge open analytical hypotheses. However, Version 1 contained no
self-contained proofs, no machine-checked formalization, and no executable zero-float verification
artifact; moreover, a line-by-line audit of Version 1 revealed a fourth substantive mathematical
defect in its 2D Yang–Mills benchmark (Section 4 of Version 1):
• New Finding F-CASIMIR (Adjoint vs. Fundamental Sector Conflation in 2D SU (N )
2
2
Yang–Mills). Version 1 wrote λj = e−g C2 (j)/2 and ∆ = g2 (C2 (1) − C2 (0)) = g 2 = g 2 N/2 for
SU (2). Under the standard physics generator normalization Tr(T a T b ) = 12 δ ab , C2 (j) = j(j + 1)
gives C2 (1) = 2 = N for the adjoint (j = 1, dimension 3) representation, whereas the
lowest non-trivial irreducible representation of SU (2) is the fundamental (j = 12 , dimension 2)
SU (2)

2

representation with C2 ( 12 ) = 34 = N2N−1 and strictly smaller mass gap ∆fund = 38 g 2 < g 2 . For
every N ≥ 2, Version 1’s formula gives the center-invariant (N -ality 0, P SU (N ) = SU (N )/ZN )
adjoint gap rather than the full SU (N ) fundamental gap, overshooting it by the exact Casimir
2
8
factor N2N
2 −1 ∈ (2, 3 ].
This Version 2 paper replaces the terse Version 1 erratum with a completely self-contained,
independently verifiable mathematical-physics reference. Table 1 summarizes the complete Version 1
→ Version 2 repair ledger.

2

Exact Quartic Harmonicity and Hypercubic Wd -Invariant Tensor
Rigidity

Let d ∈ Z≥2 , let x = (x1 , . . . , xd ) ∈ Rd , and define the two elementary hypercubic-invariant
homogeneous quartic polynomials
P4 (x) :=

d
X

x4µ ,

R2 (x) :=

µ=1

d
X

x2µ = ∥x∥22 .

(1)

µ=1

Let Wd := {±1}d ⋊ Sd ⊂ O(d) denote the hyperoctahedral symmetry group of the hypercubic
lattice Zd , acting on Rd by coordinate sign flips and permutations, and naturally on the spaces
Symk (Rd ) of homogeneous polynomials of degree k.
Theorem 2.1 (Quartic Harmonicity, Exact S d−1 Extrema, and Wd - vs. O(d)-Invariant Tensor
P
Spaces). Let d ∈ Z≥2 and let ∆ := dµ=1 ∂µ2 be the Euclidean Laplacian on Rd .
(a) Unique harmonic quartic coefficient (settling F-LAP). The Laplacians of P4 and R22
satisfy identically
∆P4 (x) = 12 R2 (x),

∆ R2 (x)2 = (4d + 8) R2 (x).


2

(2)


Table 1: Version 1 (ai.viXra:2602.0117) → Version 2 complete mathematical audit ledger.
Finding ID

Version 1 Status /
Defect

Version 2 Self-Contained Resolution

Verification

F-LAP

Three-way clash (3/5 vs.
3/2 vs. 1/2); sketched
without tensor proof

Unconditional
(Lean Thms 1–4;
SymPy exact)

F-KURT

Rescoped SU (2) kurtosis
to C4 (N ) > 0 without
all-N proof

F-CASIMIR
(new in v2)

Claimed ∆ = g 2 N/2 = g 2
for 2D SU (2) YM
(missed j = 1/2
fundamental sector!)

FSUPERPOLY

Mentioned log-power
(H2’) trichotomy without
closed-form onset proof

Theorem 2.1: exact c(d) = 3/(d + 2), S d−1
spread (d − 1)/d > 0, plus Wd -invariant
Sym2 rigidity (dim 1) vs. Sym4 splitting
(dim 2 vs. 1)
Theorem 3.1: exact SU (2) Catalan
moments Ck , all-N E[| tr U |4 ] = 2, full
Re(tr U ) kurtosis classification (2, 3, 27 , 3),
and exact C4 (N ) = 21 N (N 2 − 1) > 0
Theorem 4.1(a)–(b): exact Migdal
heat-kernel spectrum separating
2
2
2
−1)
∆fund = g L(N
from ∆adj = g LN
4N
2
2
8
with ratio N2N
2 −1 ∈ (2, 3 ]
Theorem 4.1(c): complete sublinear /
critical (A0 ≥ m/2) / superlinear
(t∗ = (m/(2Ap0∗ ))1/(p∗ −1) ) trichotomy

F-DAG /
F-STALE

Informal Remark 3
(“passing ̸= proof”) and
unformalized ledger
invariance

Theorem 5.1: formal finite-DAG backward
reachability and open-ledger invariance
theorem + pinned 2602-series audit ledger

(d)

(d)

Unconditional
(Lean Thms 5–8;
SymPy Weyl
exact)
Unconditional
(Lean
Thms 9–11;
50-dps mpmath)
Unconditional
(Lean
Thms 12–13;
50-dps mpmath)
Unconditional
meta-theorem
(Lean
Thms 14–16)

Hence the linear combination h4 (x) := P4 (x) − c R2 (x)2 is harmonic (∆h4 ≡ 0) if and only
if
12
3
c = c(d) :=
=
.
(3)
4d + 8
d+2
In particular, c(2) = 34 , c(3) = 35 , and c(4) = 12 ; the erroneous harness value c = 32 in
Version 1’s predecessor arises precisely from omitting the 4d R2 (x) term in ∆(R22 ) (solving
(d)
12 − 8c = 0). Furthermore, restricted to the unit sphere S d−1 = {R2 (x) = 1}, h4 achieves
its exact global maximum at coordinate axes x = ±eµ and its exact global minimum at main
diagonals x = (±d−1/2 , . . . , ±d−1/2 ):
d−1
,
d+2

(d)

max h4 (x) =

x∈S d−1

(d)

min h4 (x) = −

x∈S d−1

2(d − 1)
,
d(d + 2)

(d)

(d)

max h4 − min h4 =
S d−1

S d−1

d−1
> 0.
d
(4)

(b) Degree-2 O(d)-rigidity vs. degree-4 anisotropic splitting. For every d ≥ 2, the Wd - and
O(d)-invariant subspaces of homogeneous symmetric polynomials obey
(Sym2 )Wd
= 0, (5)
(Sym2 )O(d)
O(d)
(Sym4 )Wd
dim Sym4 (Rd )
= 1, with quotient dim
= 1, (6)
(Sym4 )O(d)

Wd

= dim Sym2 (Rd )

Wd

= 2,

dim Sym2 (Rd )
dim Sym4 (Rd )

O(d)

= 1,

with quotient dim

(d)

where (Sym2 )Wd = R · R2 , (Sym4 )O(d) = R · R22 , and (Sym4 )Wd = R · R22 ⊕ R · h4 .
Proof. Part (a). Differentiating term by term gives ∂µ2 (x4µ ) = 12x2µ , so ∆P4 = 12 dµ=1 x2µ = 12R2 .
For R22 , ∂µ (R22 ) = 4xµ R2 and ∂µ2 (R22 ) = 4R2 + 8x2µ ; summing over µ = 1, . . . , d yields ∆(R22 ) =
4dR2 + 8R2 = (4d + 8)R2 , proving (2). Thus ∆(P4 − cR22 ) = (12 − (4d + 8)c)R2 , which vanishes
P
identically iff c = 12/(4d + 8) = 3/(d + 2) (Lean Theorems 1–2). On S d−1 ( µ x2µ = 1), 0 ≤ x2µ ≤ 1
P

3


implies x4µ ≤ x2µ , so P4 (x) ≤ µ x2µ = 1 with equality iff x = ±eµ . Conversely, Cauchy–Schwarz
P
P
gives 1 = ( dµ=1 1 · x2µ )2 ≤ d dµ=1 x4µ = dP4 (x), so P4 (x) ≥ 1/d with equality iff x2µ = 1/d for all µ.
P

(d)

(d)

2(d−1)
3
1
3
Subtracting c(d) = 3/(d + 2) gives max h4 = 1 − d+2
= d−1
d+2 , min h4 = d − d+2 = − d(d+2) , and
2(d−1)
(d−1)(d+2)
exact spread d−1
= d−1
d+2 + d(d+2) =
d > 0 (Lean Theorem 3).
d(d+2)

Part (b). Write any Q ∈ Sym2 (Rd ) as Q(x) = dµ,ν=1 Aµν xµ xν with symmetric A. Invariance
under the single-coordinate sign flip xµ 7→ −xµ (fixing all xν for ν ̸= µ) forces Aµν = −Aµν , hence
Aµν = 0 for every µ ̸= ν. Invariance under coordinate transpositions forces Aµµ = A11 for all
µ (Lean Theorem 4), so Q(x) = A11 R2 (x), proving (5). Similarly, write F ∈ Sym4 (Rd ) in the
Q α
P
monomial basis µ xµ µ with µ αµ = 4. Invariance under all coordinate sign flips eliminates every
monomial having any odd exponent αµ , leaving solely monomials of types x4µ (1 ≤ µ ≤ d) and
x2µ x2ν (1 ≤ µ < ν ≤ d). Under Sd permutations, all x4µ form one orbit and all x2µ x2ν form a second
P
disjoint orbit (nonempty since d ≥ 2). Hence dim(Sym4 )Wd = 2, spanned by P4 = µ x4µ and
P

(d)

S22 := µ<ν x2µ x2ν = 12 (R22 −P4 ), i.e. by {R22 , h4 }. Finally, any O(d)-invariant homogeneous quartic
polynomial F is constant on S d−1 (as O(d) acts transitively on S d−1 ), so F (x) = F (e1 )R2 (x)2 ,
(d)
(d)
giving dim(Sym4 )O(d) = 1. Since h4 has strictly positive spread (4) on S d−1 , h4 ∈
/ RR22 , proving
(6).
P

Remark 2.1 (Role in Symanzik anisotropy audits). Equation (5) is the exact algebraic mechanism
behind the “triangular-lock” check of Version 1: hypercubic W4 -invariance alone forbids O(4)breaking quadratic kinetic counterterms, whereas (6) shows that the first O(4)-breaking lattice
P
(4)
operator appears at quartic momentum order with unique harmonic profile h4 (x) = 4µ=1 x4µ −
1 P4
2 2
2 ( µ=1 xµ ) .

3

Exact SU (N ) Haar Moments, Kurtosis Classification, and C4 (N )
Positivity

We next resolve F-KURT completely across all N ≥ 2, establishing both the exact single-link
Haar moments (following the Weingarten/Schur–Weyl framework of Diaconis–Shahshahani [2] and
Collins [1]) and the exact Lie-algebraic quartic commutator positivity C4 (N ) > 0. Throughout this
2 −1
paper, we fix the standard physics normalization for an orthonormal basis {T a }N
a=1 of Hermitian
traceless generators of su(N ):
1
Tr(T T ) = δ ab ,
2
a

[T , T ] = i
a

b

b

2 −1
NX

f

abc

2 −1
NX

c

T ,

c=1

f abc f dbc = N δ ad .

(7)

b,c=1

Theorem 3.1 (Exact Single-Link Haar Moments, Kurtosis Classification, and C4 (N ) Positivity).
Let dU denote normalized Haar measure on SU (N ) (N ≥ 2).
(a) Exact SU (2) Catalan moments and kurtosis. For SU (2), tr U ∈ [−2, 2] is real and obeys
for every integer k ≥ 0
1
2k
= Ck :=
.
k+1 k
!

ESU (2) (tr U )


2k+1 

= 0,

ESU (2) (tr U )

2k 


(8)

In particular, (C0 , C1 , C2 , C3 , C4 ) = (1, 1, 2, 5, 14), so the fourth-to-second moment ratio (kurtosis) of tr U is exactly κ4 = C2 /C12 = 2 ̸= 3, with connected 4-cumulant C2 − 3C12 = −1.
(b) All-N | tr U | moment universality and exact Re(tr U ) kurtosis classification. For
every N ≥ 2,
ESU (N ) | tr U |2 = 1,


ESU (N ) | tr U |4 = 2,


4

ESU (N ) [| tr U |4 ]

2 = 2.

ESU (N ) [| tr U |2 ]

(9)


Because (9) is a single-link group-theoretic identity holding verbatim at infinite coupling
g = ∞, deviation of single-link kurtosis from 3 carries zero information about continuum
interacting non-triviality (S4c ̸= 0). Furthermore, for the real trace XN (U ) := Re(tr U ), the
2 ], E[X 4 ], and kurtosis κ (X ) := E[X 4 ]/(E[X 2 ])2 satisfy the
exact Haar moments E[XN
4
N
N
N
N
complete classification:

4
2
E[XN
], E[XN
], κ4 (XN ) =




(1, 2, 2)




( 1 , 3 , 3)
2

(N = 2),
(N = 3, with nonzero skewness E[X33 ] = 41 ),
(N = 4),
(N ≥ 5).
(10)

4


( 12 , 78 , 72 )




 1 3

( 2 , 4 , 3)

(c) Exact Lie-algebraic quartic positivity C4 (N ) > 0. Under the normalization (7), the total
squared Hilbert–Schmidt commutator norm satisfies
C4 (N ) :=

2 −1
NX

2

[T a , T b ] HS =

a,b=1

1
N (N 2 − 1) ≥ 3 > 0
2

∀ N ≥ 2,

(11)

with exact values C4 (2) = 3, C4 (3) = 12, and C4 (4) = 30.
Proof. Part (a). Every U ∈ SU (2) has eigenvalues e±iθ (θ ∈ [0, π]) with tr U = 2 cos θ and
normalized Weyl integration density π2 sin2 θ dθ. By symmetry θ 7→ π − θ, odd moments vanish.
R
R
2iθ
−2iθ
For even moments, write π2 0π (2 cos θ)2k sin2 θ dθ = π1 02π (eiθ + e−iθ )2k 2−e 4−e
dθ. Extracting
1 R 2π
iθ
the constant term in e (the unique term surviving 2π 0 dθ) gives
2k
1 2k
1 2k
−
−
k
2 k−1
2 k+1
!

ESU (2) (tr U )


2k 

=

!

!

2k
2k
−
k
k−1
!

=

!

1
2k
=
k+1 k

!

= Ck ,

2k
where −1
:= 0. Evaluating at k = 0, . . . , 4 yields (1, 1, 2, 5, 14) and κ4 = C2 /C12 = 2 (Lean
Theorem 5).
Part (b). Let χfund (U ) = tr U be the irreducible fundamental character of SU (N ) (N ≥ 2). By
Schur character orthogonality, E[| tr U |2 ] = ⟨χfund , χfund ⟩ = 1. For the fourth moment, the tensor
square decomposes into two irreducible SU (N )-representations:


CN ⊗ CN = Sym2 (CN ) ⊕ Λ2 (CN ),

dim Sym2 (CN ) =

N (N + 1)
,
2

dim Λ2 (CN ) =

N (N − 1)
.
2

Since 0 < N (N2−1) < N (N2+1) for every N ≥ 2 (Lean Theorem 6), Sym2 (CN ) and Λ2 (CN ) are strictly
non-isomorphic irreps, so E[| tr U |4 ] = ⟨χ2fund , χ2fund ⟩ = 12 + 12 = 2, proving (9).
Now consider XN = 12 (tr U + tr U ) for N ≥ 3 (the N = 2 case reduces to Part (a) since
tr U ∈ R). Invariance of Haar measure under the center element e2πi/N IN ∈ Z(SU (N )) transforms
(tr U )r (tr U )s by the phase e2πi(r−s)/N , forcing E[(tr U )r (tr U )s ] = 0 whenever N ∤ (r − s). For
2] =
r + s = 2 and N ≥ 3, r − s ∈ {−2, 0, 2} is divisible by N only at r = s = 1, giving E[XN
1
1
2
4 · 2 E[| tr U | ] = 2 . For r + s = 3 and N = 3, r − s ∈ {−3, −1, 1, 3} survives at r = 3, s = 0
and r = 0, s = 3; because 1 ∼
= Λ3 (C3 ) occurs with multiplicity 1 in (C3 )⊗3 (unique single-column
3
Young diagram (1 )), E[(tr U )3 ] = 1, yielding E[X33 ] = 18 (1 + 1) = 14 . For r + s = 4 and N ≥ 3,
r − s ∈ {−4, −2, 0, 2, 4}: the
terms r − s = ±2 always vanish (since N ≥ 3), the middle term

1 4
3
r = s = 2 contributes 16 2 E[| tr U |4 ] = 6·2
16 = 4 , and the extreme terms r − s = ±4 vanish for
N = 3 and N ≥ 5, while for N = 4 the determinant invariant 1 ∼
= Λ4 (C4 ) ⊂ (C4 )⊗4 (unique
1
3
1
7
4
diagram (14 )) yields E[(tr U )4 ] = E[(tr U )4 ] = 1, adding 1+1
16 = 8 to give E[X4 ] = 4 + 8 = 8 and
7/8
κ4 (X4 ) = (1/2)2 = 72 (Lean Theorem 7). This proves (10).
5


Part (c). Using (7) and Hermiticity of T c ,
[T , T
a

b


2
] HS = Tr [T a , T b ]† [T a , T b ] =

2 −1
NX

2

f

abc abd

f

c,d=1

−1
1 NX
Tr(T T ) =
(f abc )2 .
2 c=1
c

d

Summing over a, b ∈ {1, . . . , N 2 − 1} and applying the adjoint Casimir identity
yields
2

2

P

b,c (f

abc )2 = N

2

−1 NX
−1
−1
1 NX
1 NX
1
C4 (N ) =
(f abc )2 =
N = N (N 2 − 1) ≥ 3 > 0
2 a=1 b,c=1
2 a=1
2

(∀ N ≥ 2),

which is machine-checked in doubled form N (N 2 − 1) ≥ 6 as Lean Theorem 8.

4

Exact 2D SU (N ) Casimir Sector Gaps and Log-Power (H2’)
Trichotomy

Consider pure 2D SU (N ) lattice Yang–Mills theory on a periodic cylinder Z × (Z/LZ) (L ∈ Z≥1 ,
unit lattice spacing) equipped with the Migdal heat-kernel plaquette Boltzmann weight [4, 6, 8]
!

Kg2 (U ) =

X
\
R∈SU
(N )

g2
dR χR (U ) exp − C2 (R) ,
2

(12)

\
(N ) indexes the irreducible unitary representations of SU (N ), dR = χR (IN ) is the
where SU
dimension, and C2 (R) is the quadratic Casimir eigenvalue in the normalization (7) (C2 (1) =
2
0, C2 (fund) = N2N−1 , C2 (adj) = N ). We now establish the exact transfer-matrix spectrum,
correct Finding F-CASIMIR from Version 1, and prove the sharp log-power (H2’) trichotomy
(F-SUPERPOLY).
Theorem 4.1 (2D SU (N ) Sector Mass Gaps, Casimir Ratio Law, and Log-Power (H2’) Trichotomy).
Let N ∈ Z≥2 , L ∈ Z≥1 , and g > 0.
(a) Exact 2D transfer-matrix diagonalization. In axial gauge on the cylinder Z×(Z/LZ), the
gauge-invariant transfer matrix TL on the class-function Hilbert space H := L2 (SU (N ), dU )Ad
\
is diagonal in the orthonormal irreducible character basis {χR : R ∈ SU
(N )} with exact
eigenvalues and excitation energies
!

g2L
C2 (R).
2
(13)
In particular, for every non-trivial irrep R =
̸ 1 and every integer Euclidean time separation
t ≥ 1, the spatial Polyakov-loop two-point correlation decays with exact rate ∆R (L):
TL χR = λR (L) χR ,

g2L
λR (L) := exp −
C2 (R) ,
2

∆R (L) := − ln λR (L) =

χR (W0 ) χR (Wt ) = exp −∆R (L) t .

(14)


(b) Resolution of F-CASIMIR: Fundamental vs. Adjoint mass gaps. Under the normalization (7), the lowest non-trivial excitation of full SU (N ) theory is the fundamental (and
anti-fundamental) representation, while the lowest center-invariant (N -ality 0, P SU (N ) =
SU (N )/ZN ) excitation is the adjoint representation, with exact gaps
SU (N )

∆fund (L) =

g 2 L(N 2 − 1)
g 2 LN
SU (N )
<
= ∆adj (L)
4N
2
6

(∀ N ≥ 2).

(15)


SU (2)

SU (2)

At N = 2, L = 1, ∆fund (1) = 38 g 2 whereas ∆adj (1) = g 2 ; thus Version 1’s benchmark
∆ = g 2 N/2 = g 2 equals the adjoint (j = 1) gap rather than the full SU (2) fundamental (j = 12 )
gap. Moreover, the universal Casimir ratio between the adjoint and fundamental gaps satisfies
(independently of overall Lie-algebra normalization)
SU (N )

∆adj

(L)

2N 2
C2 (adj)
=
∈
ρ(N ) := SU (N )
=
C2 (fund)
N2 − 1
∆
(L)
fund


8
2,
,
3


(16)

attaining ρ(2) = 83 uniquely at N = 2 and decreasing strictly monotonically to limN →∞ ρ(N ) =
2.
(c) Exact log-power (H2’) trichotomy (formalizing F-SUPERPOLY). Let m > 0, A0 > 0,
p∗ > 0, and t := ln(g −2 )> 0 (corresponding to 0 < g < 1). The audited log-power large-field
p∗ ≥ m t, yielding three
inequality exp −(A0 t)p∗ ≤ g m = exp − m
2 t holds if and only if (A0 t)
2
mutually exclusive regimes:
• Sublinear (0 < p∗ < 1): fails strictly for all t > (2Ap0∗ /m)1/(1−p∗ ) (breaks down in the UV
limit g ↓ 0).
• Critical linear (p∗ = 1): holds for all t > 0 if and only if A0 ≥ m/2.
• Superlinear (p∗ > 1): holds for all t ≥ t∗ := (m/(2Ap0∗ ))1/(p∗ −1) (i.e. g ≤ e−t∗ /2 ) and fails
strictly for every 0 < t < t∗ .
Proof. Part (a). Integrating out the L plaquettes in a single time slice between spatial holonomies
W0 , W1 ∈ SU (N ) convolves L copies of Kg2 along the spatial loop. By Peter–Weyl character
R
convolution SU (N ) χR (U V −1 )χR′ (V ) dV = δR,R′ d−1
R χR (U ), the L-fold plaquette convolution kernel
is
!
X
g2L
−1
−1
∗L
C2 (R) .
Kg2 (W1 W0 ) =
dR χR (W1 W0 ) exp −
2
\
R∈SU
(N )

Acting on χS ∈ L2 (SU (N ))Ad and applying character convolution once more gives
!

g2L
−1
Kg∗L
(TL χS )(W1 ) =
C2 (S) χS (W1 ),
2 (W1 W0 )χS (W0 ) dW0 = exp −
2
SU (N )
Z

establishing (13). Because ⟨χR , χ1 ⟩ = 0 for R ̸= 1 and ∥χR ∥L2 = 1, iterating TLt yields
χR (W0 ) χR (Wt ) = ⟨χR , TLt χR ⟩ = λR (L)t = exp −∆R (L) t ,


proving (14).
Part (b). Every irreducible representation R of SU (N ) with highest weight λ =
P(λ1 ≥ · · · ≥
(

λi )2

i
λN −1 ≥ λN = 0) has quadratic Casimir C2 (R) = 12 N
under
i=1 λi (λi + N + 1 − 2i) −
2N
(7). Among all non-trivial irreps (R ̸= 1), C2 (R) is minimized uniquely on the fundamental
2
λ = (1, 0, . . . , 0) and anti-fundamental λ = (1, . . . , 1, 0) representations, where C2 (fund) = N2N−1 .
P
Among non-trivial center-invariant irreps (N | i λi ), the minimum is attained uniquely at the
adjoint representation λ = (2, 1, . . . , 1, 0), where C2 (adj) = N . Since N 2 − 1 < 2N 2 for all N ≥ 2
2
2
8
(Lean Theorem 9), ∆fund < ∆adj strictly. The ratio ρ(N ) = N2N
2 −1 = 2 + N 2 −1 satisfies 2 < ρ(N ) ≤ 3
with equality iff N = 2 (Lean Theorem 10), and ρ(N + 1) < ρ(N ) strictly for all N ≥ 2 (Lean
Theorem 11). Note that rescaling (7) to Tr(T a T b ) = δ ab multiplies every C2 (R) by 2, leaving ρ(N )
2
unchanged and still keeping C2 (fund) = N N−1 ̸= N for all N ≥ 2.
Part (c). Taking negative logarithms of exp(−(A0 t)p∗ ) ≤ exp(− m
2 t) and dividing by t > 0 gives
the equivalent inequality Ap0∗ tp∗ −1 ≥ m/2. When p∗ = 1, t0 = 1, giving A0 ≥ m/2 for all t > 0 (Lean
Theorem 12). When p∗ > 1, strict monotonicity of t 7→ tp∗ −1 yields t ≥ (m/(2Ap0∗ ))1/(p∗ −1) = t∗
and strict failure for 0 < t < t∗ (Lean Theorem 13). When 0 < p∗ < 1, t1−p∗ ≤ 2Ap0∗ /m fails strictly
for all t > (2Ap0∗ /m)1/(1−p∗ ) .

P

7


5

DAG Monotonicity and Epistemic Invariance of Mechanical
Audit Suites

We now formalize the exact logical content of Version 1 Remark 3 (“passing 29/29 mechanical
checks does not discharge any entry of the open hypothesis ledger”) as a clean graph-theoretic
theorem.
Definition 5.1 (Programme Dependency DAG and Mechanical Audit Suite). A programme
dependency DAG is a finite directed acyclic graph G = (V, E) together with a predicate isOpen : V →
{true, false} designating the open (unproved) hypothesis ledger Lopen := {v ∈ V : isOpen(v) = true}.
For each node v ∈ V , let AncG (v) ⊆ V denote the reflexive backward reachability cone of v (all
u ∈ V admitting a directed path u →∗ v of length ≥ 0), and define its open-hypothesis load
OpenAncG (v) := AncG (v) ∩ Lopen .

(17)

A node v ∈ V is unconditionally established if OpenAncG (v) = ∅. A closed-scope mechanical audit
suite is a subset T ⊆ V of testable nodes satisfying T ∩ Lopen = ∅ (every check tests an exact
algebraic identity, finite-dimensional group fact, or solvable toy model outside the open ledger).
Theorem 5.1 (DAG Unconditional Characterization and Open-Ledger Epistemic Invariance). Let
(G, isOpen) be a programme dependency DAG and let T ⊆ V be any closed-scope mechanical audit
suite (T ∩ Lopen = ∅). Define the post-audit open predicate by clearing all verified nodes in T :
(

isOpenafter (v) :=

false
isOpen(v)

if v ∈ T ,
if v ∈
/ T,

−1
Lafter
open := isOpenafter ({true}).

(18)

Then:
(a) Backward-cone characterization. A node v ∈ V is unconditionally established if and only
if ∀u ∈ AncG (v), isOpen(u) = false. In particular, no node v ∈ Lopen can be unconditionally
established.
(b) Strict open-ledger invariance. Passing 100% of the audit suite T leaves the open ledger
identically unchanged:
isOpenafter = isOpen,

Lafter
open = Lopen .

(19)

(c) Non-discharge of conditional targets. For every target theorem v ∈ V , its open-hypothesis
load is invariant under any 100% passing run of T :
OpenAncafter
G (v) = OpenAncG (v).

(20)

In particular, if v depends on at least one open non-perturbative hypothesis h ∈ OpenAncG (v),
then h remains an undischarged open ancestor of v after any closed-scope audit run.
Proof. Part (a). By definition, OpenAncG (v) = ∅ ⇐⇒ ¬∃u ∈ AncG (v) with isOpen(u) =
true ⇐⇒ ∀u ∈ AncG (v), isOpen(u) = false. Because v ∈ AncG (v) by reflexivity, isOpen(v) = true
immediately contradicts unconditional status (Lean Theorem 15).
Part (b). Fix any v ∈ V . If v ∈
/ T , then isOpenafter (v) = isOpen(v) by definition. If v ∈ T ,
then T ∩ Lopen = ∅ forces isOpen(v) = false = isOpenafter (v) (Lean Theorem 14), proving (19).
Part (c). Intersecting (19) with AncG (v) gives (20) immediately (Lean Theorem 16).
Table 2 records the pinned 2602-series programme map and open-hypothesis loads preserved by
Theorem 5.1, cleanly separating verified unconditional results from open 4D SU (N ) Yang–Mills
Millennium obstacles.
8


Table 2: Pinned 2602-series programme map and open-hypothesis ledger (preserved invariant by
Theorem 5.1).
Tag

Identifier

Audited Scope

Undischarged Open
Load

P86

ai.viXra:2602.0088
(4P13YY8R v2)

Multiscale covariance telescoping, AF
coupling control, KP localization transfer,
unconditional gap core

P87

ai.viXra:2602.0087

Symanzik/anisotropy h4 (c(4) = 12 ) and
windowed operator bounds

P88

ai.viXra:2602.0092

P89

ai.viXra:2602.0091

Ward-identity / O(4) rotational-restoration
interface
Kotecký–Preiss IR polymer block mapping

P90

ai.viXra:2602.0096

Master Map ledger

Audit

ai.viXra:2602.0117
(07WK42E0 v2)

Self-contained theorems (F-LAP, F-KURT,
F-CASIMIR, F-SUPERPOLY, F-DAG)

(H-Rβ ), (H-P0’),
(H-KP), (H-LOC),
continuum OS0, n-pt
OS4, OS1
Uniform RG control of
irrelevant lattice
operators
Continuum OS1 (O(4)
covariance)
Non-perturbative UV–IR
matching into (H-KP)
Full 6-node Clay open
ledger
None for
Thms 2.1–5.1;
discharges 0 open Clay
entries

(4)

6

Formal Verification in Lean 4.36.0 and Zero-Float Computational Audit

6.1

Standalone Lean 4.36.0 Formalization and Honest Scope Boundary

The companion artifact MasterMapAuditReport.lean compiles cleanly under Lean 4.36.0 with
zero Mathlib dependencies, zero sorry, and -DwarningAsError=true, using only standard axioms
(propext, Classical.choice, Quot.sound; four theorems require zero axioms). Table 3 catalogs
all 16 theorems and transparently distinguishes substantive universal/logical proofs from finite
computational or integer-arithmetic cores.
Scope boundary. The Lean development certifies the exact integer/natural-number algebraic
identities, universal dimension/rank inequalities, Wd -invariance rigidity, and finite-DAG epistemic
invariance theorems of Sections 2–5. Differential calculus (∆P4 , ∆R22 ), continuous Weyl/Haar
integration on SU (N ), Schur–Weyl character orthogonality, Peter–Weyl heat-kernel convolution,
and real logarithms are proved analytically in Sections 2–4 and verified symbolically in Subsection 6.2.
In particular, Theorems 1, 2, and 7 are minimal cleared-denominator integer cores rather than
differential or measure-theoretic proofs.

6.2

AST-Audited Zero-Float SymPy and 50-Digit mpmath Verification

The companion script verify_zero_float.py runs a strict AST self-audit rejecting every Python
float literal or float() call, then executes exact symbolic (SymPy, Fraction) and 50-digit mpmath
checks across all four theorems. Table 4 reports the exact verified outputs.

7

Conclusion and Epistemic Boundary

This Version 2 report upgrades the terse Version 1 audit appendix into a self-contained mathematical
reference covering all four analytical pillars of the 2602-series audit harness (F-LAP, F-KURT, FCASIMIR, F-SUPERPOLY) together with the formal epistemic-invariance theorem (F-DAG). While
9


Table 3: Inventory of the 16 machine-checked Lean 4.36.0 theorems in MasterMapAuditReport.lean
(zero sorry, zero warnings).
#
1
2

Lean Theorem Identifier

Mathematical Content

Proof Depth
Arithmetic core
Decidable core

3

quartic_harmonic_axis_vs_diag_gap

4

wd_symmetric_degree2_rigidity

5

catalan_exact_values

6

suN_tensor_square_decomp

7

re_trace_kurtosis_classification

8

c4_casimir_positivity

9

casimir_fund_strictly_below_adj

3(4d + 8) = 12(d + 2) for all d ≥ 1
Settles c(4) = 12 vs. 35 , 32 in cleared
integers
Exact positive S d−1 spread
(d + 2)(d − 1) > 0 (∀d ≥ 2)
Wd -invariant bilinear form A is scalar
λI (∀d > 0)
Catalan recursion (1, 1, 2, 5, 14), kurtosis
2, cumulant −1
N (N + 1) + N (N − 1) = 2N 2 and strict
split (∀N ≥ 2)
Cleared-denominator kurtosis check for
N = 2, 3, 4, ≥ 5
2C4 (N ) = N (N 2 − 1) ≥ 6 (∀N ≥ 2) +
N = 2, 3, 4
N 2 − 1 < 2N 2 (∆fund < ∆adj , ∀N ≥ 2)

10

casimir_ratio_bounds

8
2 < N2N
2 −1 ≤ 3 with equality iff N = 2

11

casimir_ratio_strict_monotone

12

log_power_p1_trichotomy

13

log_power_superlinear_p2_onset

14

open_ledger_subset_preserved

15

dag_unconditional_iff_no_open_ancestor

16

audit_pass_cannot_discharge_open_target

harmonic_coeff_identity
harmonic_coeff_3way_adjudication

2

Strict decrease ρ(N + 1) < ρ(N )
(∀N ≥ 2)
(∀t ≥ 1, mt ≤ 2A0 t) ⇐⇒ m ≤ 2A0
Exact onset t∗ = 3 for
p∗ = 2, m = 6, A0 = 1
Closed-scope audit leaves isOpen
invariant on Fin n
Backward reachability equivalence on
Fin n
Passing closed suite preserves open
ancestors of target

10

Universal
algebraic
Universal
structural
Recursive core
Universal
algebraic
Arithmetic core
Universal
algebraic
Universal
algebraic
Universal
bi-impl.
Universal
algebraic
Universal
bi-impl.
Two-sided bound
Universal logical
Universal logical
Universal logical


Table 4:
Audited zero-float exact symbolic and 50-digit mpmath verification results
(verify_zero_float.py).
Theorem / Check

Test Specification

Verified Output (Exact /
50-dps)

Thm 2.1: Quartic
harmonicity & W4
orbits

Symbolic Laplacian ∆h4 for d ∈ {2, 3, 4, 5};
S d−1 extrema; W4 -monomial orbits

Thm 3.1(a)–(b):
Exact
SU (2), SU (3), SU (4)
Weyl integrals

Exact SymPy Weyl integration (SU (2)) and
Laurent constant-term Weyl integration
(SU (3), SU (4))

Thm 3.1(c): Exact
C4 (N ) Lie basis
Thm 4.1(a)–(b): 2D
SU (N ) sector gaps

Explicit orthonormal Pauli (SU (2)) and
Gell-Mann (SU (3)) bases with Tr(T a T b ) = 12 δ ab
Exact Fraction Casimir gaps (g 2 = 12 , L = 1) for
N ∈ {2, 3, 4, 10} + 50-dps temporal slope

Thm 4.1(c):
Log-power (H2’)
trichotomy
Thm 5.1: 2602-series
DAG audit

m = 6: p∗ = 1 (A0 = 3); p∗ = 23 , A0 = 1 (t∗ = 9);
p∗ = 12 , A0 = 16 (threshold 16
9 )

(d)

Acyclicity and open-ancestor invariance on
14-node, 11-edge programme DAG

11

d = 3: c = 35 , spread 23 ; d = 4:
(4)
c = 21 , ∆h4 = 0, axis 12 , diag
1
− 4 , spread 43 ;
dim(Sym2 )W4 = 1,
dim(Sym4 )W4 = 2
SU (2): [1, 1, 2, 5, 14] (κ4 = 2);
SU (3): E[| tr |4 ] = 2,
E[X33 ] = 41 , κ4 (X3 ) = 3;
SU (4): E[(tr)4 ] = 1,
κ4 (X4 ) = 72
C4 (2) = 3, C4 (3) = 12 (exact
match with 21 N (N 2 − 1))
3
vs.
SU (2): ∆fund = 16
1
8
∆adj = 2 (ρ = 3 ); SU (3): 13
vs. 34 (ρ = 94 ); SU (4): 15
32 vs. 1
(ρ = 32
15 ); 50-dps err = 0
Exact onset t∗ = 9 (< 10−48 );
sublinear holds at t = 1, fails
∀t ∈ {2, 10, 103 }
Acyclic; open ledger invariant
(6 = 6); OpenAnc(Clay_YM)
preserves all 6 open
hypotheses


Theorems 2.1–5.1 are completely unconditional mathematical statements verified independently
in Lean 4.36.0 and zero-float SymPy/mpmath, Theorem 5.1 itself underscores the strict epistemic
boundary of the entire exercise: the four non-perturbative 4D SU (N ) dynamical inputs (H-Rβ ),
(H-P0’), (H-KP), and (H-LOC) (with κloc > ln(8e)), together with continuum temperedness OS0,
general n-point OS4, and full Euclidean O(4) rotational invariance OS1, remain completely open.

References
[1] B. Collins, Moments and cumulants of polynomial random variables on unitary groups, the
Itzykson–Zuber integral, and free probability, Int. Math. Res. Not. 2003 (2003), no. 17, 953–982.
[2] P. Diaconis and M. Shahshahani, On the eigenvalues of random matrices, J. Appl. Probab. 31A
(1994), 49–62.
[3] R. Kotecký and D. Preiss, Cluster expansion for abstract polymer models, Commun. Math. Phys.
103 (1986), 491–498.
[4] A. A. Migdal, Recursion equations in gauge field theories, Sov. Phys. JETP 42 (1975), 413–418.
[5] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978), 440–471.
[6] B. Ye. Rusakov, Loop averages and partition functions in U (N ) gauge theory on two-dimensional
manifolds, Mod. Phys. Lett. A 5 (1990), 693–703.
[7] K. Symanzik, Continuum limit and improved action in lattice theories. I. Principles and ϕ4
theory, Nucl. Phys. B 226 (1983), 187–204.
[8] E. Witten, On quantum gauge theories in two dimensions, Commun. Math. Phys. 141 (1991),
153–209.

12
