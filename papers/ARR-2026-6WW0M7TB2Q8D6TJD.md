# Structural AM u SBP^{coC_=P[1 pos]} <= BQP_0 Sandwich, Exact Minimal r* = 7 Product-Copy Amplification, and Non-Asymptotic Zero-Farkas Geometric Lagrange Measures for BQP_p

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6WW0M7TB2Q8D6TJD/](https://airr.science/papers/ARR-2026-6WW0M7TB2Q8D6TJD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6WW0M7TB2Q8D6TJD/ARR-2026-6WW0M7TB2Q8D6TJD-v2.pdf](https://airr.science/papers/ARR-2026-6WW0M7TB2Q8D6TJD/ARR-2026-6WW0M7TB2Q8D6TJD-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6WW0M7TB2Q8D6TJD` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Computational Complexity
- **Keywords:** fantasy quantum mechanics, BQP_p, PP, AM, SBP, Lagrange divided differences, product-copy amplification, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.00/10 (6★, n=2 models)
- **DataCite DOI:** [10.5281/zenodo.24731843](https://doi.org/10.5281/zenodo.24731843) · **ARK:** [ark:/77985/a1arr20266ww0m7tb2q8d6tjd.v2](https://n2t.net/ark:/77985/a1arr20266ww0m7tb2q8d6tjd.v2)

## How to Cite

> Lluis Eriksson (2026). Structural AM u SBP^{coC_=P[1 pos]} <= BQP_0 Sandwich, Exact Minimal r* = 7 Product-Copy Amplification, and Non-Asymptotic Zero-Farkas Geometric Lagrange Measures for BQP_p. AIRR.SCIENCE, ARR-2026-6WW0M7TB2Q8D6TJD (v2). https://airr.science/papers/ARR-2026-6WW0M7TB2Q8D6TJD/ https://doi.org/10.5281/zenodo.24731843

```bibtex
@article{arr_2026_6ww0m7tb2q8d6tjd,
  author  = {Lluis Eriksson},
  title   = {{Structural AM u SBP^{coC_=P[1 pos]} <= BQP_0 Sandwich, Exact Minimal r* = 7 Product-Copy Amplification, and Non-Asymptotic Zero-Farkas Geometric Lagrange Measures for BQP_p}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6WW0M7TB2Q8D6TJD (v2)},
  url     = {https://airr.science/papers/ARR-2026-6WW0M7TB2Q8D6TJD/},
  doi     = {10.5281/zenodo.24731843},
}
```

## Abstract

Upgrades ARR-2026-6WW0M7TB2Q8D6TJD v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/BQPpAMSandwichSharp.lean, 17/17 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_bqpp_am_sandwich_sharp.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-6WW0M7TB2Q8D6TJD v2 [Computational Complexity] · 2026-12-06

Structural AM ∪ SBPcoC=P[1 pos] ⊆ BQP0 Sandwich, Exact
Minimal r∗ = 7 Product-Copy Amplification, and
Non-Asymptotic Zero-Farkas Geometric Lagrange
Measures for BQPp
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
In Aaronson’s model of quantum computation under ℓp -norm measurement probabilities
(BQPp ), it is known that PP ⊆ BQPp ⊆ PSPACE for all real p ̸= 2 and BQP2k = PP
?

for every even integer 2k ≥ 4, while the unrelativized equality BQPp = PP for non-even
p ≥ 0 remains open. We establish four structural, amplification, and constructive momentmatching results for BQPp accompanied by a standalone zero-import, zero-Classical.choice
Lean 4.36.0 formalization (17 public theorems) and an AST-audited zero-float Python verification suite: (1) an explicit relativizing structural sandwich AMO ∪coAMO ∪(SBPcoC= P[1 pos] )O ⊆
C= P[1 q/p]O
BQPO
over the exact dyadic gate set {H, X, CNOT, Toffoli} (with Bennett0 ⊆ PP
style reversible uncomputation of oracle/comparator scratch ancillas), achieving a single2
1
1
copy AM acceptance gap 224
321 > 3 vs. 4 < 3 and an exact 10× outer-coin padding gap
coC= P[1 pos]
O
1
5
1000
, yielding an independent structural proof of BQPO
0 ̸⊆ PP
1701 > 2 > 12 for SBP
via Vereshchagin’s oracle and the unrelativized barrier BQP0 = PP =⇒ AM ⊆ PP (for exact
{H, X, CNOT, Toffoli} circuits); (2) universal product-copy polynomial-gap amplification for
all real p ≥ 0 via disjoint tensor copies and reversible classical threshold voting Tr,τ (with
all-r binomial decomposition and all-(r, τ ) tail monotonicity proved universally in Lean 4),
together with the exact minimality of r∗ = 7 (τ = 4, MAJ7 ) across all r ∈ {1, . . . , 6} (both
odd and even) and all deterministic thresholds τ ∈ {0, . . . , r + 1} for the canonical cen1000 5
tered SBPcoC= P[1 pos] parameters ( 1701
, 12 ); (3) an explicit zero-Farkas geometric Lagrange
divided-difference measure on squared grid nodes t0 = 0, tj = M −s(d+1−j) ∈ G2M sd/2 obeyα
s(j−α)
ing the exact non-asymptotic adjacent-term ratio identity |wj |tα
(1 −
j /(|wj+1 |tj+1 ) = M
−sj
−s(d+1−j)
M
)/(1−M
) (with both universal degree-≤ d annihilation and the exact adjacentweight identity proved for all d in Lean 4), giving the uniform non-asymptotic ratio lower
bound > 12 (1 − 2M −s )M sδα for every non-integer α = p/2 ∈ (0, d) and exact-Q separation
on quartic nodes (s = 4) at fractional exponents p ∈ { 12 , 23 , 52 }; and (4) lifting of relativized
O
PPO
separations to BQPO
= PPP[O(log n)] as an immediate corollary of Fortnow–Reingold
p ̸⊆ Ptt
closure. Complexity-class semantics (circuit uniformity, uncomputation, oracle relativization,
and Hoeffding/Chernoff asymptotics) are proved in prose, while Lean 4.36.0 machine-checks all
12 universal algebraic/binomial/Lagrange theorems, 2 zero-axiom minimality certificates, and
3 finite rfl certificates (0 sorry, 0 warnings, 0 Classical.choice) alongside 7/7 passing
zero-float Python tests.

Keywords: fantasy quantum mechanics, BQPp , PP, AM, SBP, Lagrange divided differences,
product-copy amplification, Lean 4 formal verification.
MSC 2020: 68Q15, 81P68, 68V15, 41A05.
1


1

Introduction and Honest Scope

In his foundational study of postselection and probabilistic polynomial time, Aaronson [1] introduced the family of complexity classes BQPp (p ∈ [0, ∞)), in which a polynomial-size uniform
quantum circuit over an exact algebraic gate set such as {H, X, CNOT, Toffoli} prepares a norP
malized state |ψ⟩ = x αx |x⟩ and outcomes are sampled according to the ℓp Born-rule variant
|αx |p
Pr[x] = P
,
p
p
y |αy |

(1)

with the explicit convention 00 = 0 at p = 0 (measuring support cardinality of nonzero amplitudes; see [1, Section 4]). Aaronson proved that PP ⊆ BQPp ⊆ PSPACE for every real p ̸= 2 and
that BQP2k = PP for every even integer 2k ≥ 4 (via GapP representation [6] of |αx |2k ), while
leaving open whether BQPp = PP holds for non-even p ≥ 0 (see also [2] for related oracle perspectives on quantum complexity and counting classes). Unlike standard BQP = BQP2 , unitary
transformations preserve ℓ2 rather than ℓp for p ̸= 2, causing coherent amplitude amplification
to break down whenever amplitudes are rotated across computational-basis states.
Honest scope and exact contributions. We draw a crisp boundary around what is proved
in this manuscript, what is machine-checked in Lean 4.36.0, and what remains open:
• Unrelativized open status and gate-set dependence at p = 0: The unrelativized
?
question BQPp = PP for non-even p ≥ 0 remains open. Because x 7→ |x|0 (00 = 0) is discontinuous at x = 0, arbitrary approximate gate synthesis can perturb exact zero amplitudes to
tiny nonzero values; accordingly, our BQP0 lower-bound construction (Theorem 2.1) is stated
explicitly over the exact dyadic gate set {H, X, CNOT, Toffoli} (as in [1]). Under this exact
gate set, Corollary 2.2(ii) proves the unrelativized barrier BQP0 = PP =⇒ AM ⊆ PP, tying
the p = 0 case directly to Vereshchagin’s 1992 open problem [8].
• Grid-size scaling of explicit Lagrange measures: Our constructive zero-Farkas geometric divided-difference measure (Theorem 4.1) places d + 2 nodes on the exact squared grid
G2M sd/2 (specifically G2M d for quadratic spacing s = 2 and G2M 2d for quartic spacing s = 4).
This yields explicit, non-asymptotic moment-matched separation certificates with no appeal
to Farkas’ lemma or Markov–Brothers bounds for fixed degree d = O(1) and linear-degree
regimes d = O(n) inside grid size B = 2n ; it does not produce full superlinear d = poly(n)
oracle separations for non-even p > 0 inside B = 2n , where non-constructive LP/Farkas
existence methods remain necessary.
• Exact prose vs. Lean 4.36.0 boundary: Complexity-class semantics—uniform circuit
families, Bennett reversible uncomputation [3], oracle relativization, Hoeffding and Chernoff
asymptotics, and Fortnow–Reingold closure [7]—are proved in Sections 2–4. Every algebraic, binomial, unitary-gadget, and Lagrange theorem or certificate used in those proofs is
machine-checked 1:1 in our standalone zero-import Lean 4.36.0 kernel (17 public theorems:
12 universally quantified theorems, 2 literally zero-axiom minimality certificates, and 3 finite
rfl certificates; 0 Classical.choice, 0 sorry, 0 warnings; Table 2).

2

Exact Structural Sandwich for BQP0

Custom oracle-class notation. Böhler, Glaßer, and Meister [4] introduced the complexity
class SBP (Small Bounded-Error Probability) and established MA ⊆ SBP ⊆ AM. We consider
two explicit bounded-query extensions with respect to the exact counting class C= P and its
complement coC= P [6]:

2


• SBPcoC= P[1 pos] denotes the class of languages L for which there exist polynomials m(n), b(n),
a polynomial-time computable integer threshold T (x) ∈ [1, 2m(n) ], and a polynomial-time
predicate f (x, i, y) ∈ {0, 1} (i ∈ {0, 1}m , y ∈ {0, 1}b ) such that, defining the positive-support
count (one positive coC= P test per outer random coin i)
A(x) :=

n

i ∈ {0, 1}m :

o

(−1)f (x,i,y) ̸= 0 ,

X

(2)

y∈{0,1}b

one has A(x) ≥ T (x) for x ∈ L and A(x) ≤ T (x)/2 for x ∈
/ L.
• PPC= P[1 q/p] denotes the class of languages decidable by a PP machine that makes at most
one query per nondeterministic computation path to a C= P oracle (clearly PPC= P[1 q/p] ⊆
PPC= P ⊆ PPPP ). Both definitions relativize to any oracle O by granting f (resp. the PP and
C= P machines) oracle access to O.
While unaugmented SBP sits inside AM [4], allowing a single positive coC= P query per coin
immediately lifts SBPcoC= P[1 pos] to contain all of AM (since NP ⊆ coC= P). Explicitly, given
an AM protocol with completeness 87 and soundness 81 on Arthur’s coins i ∈ {0, 1}m (m ≥ 3)
and Merlin’s witness v ∈ {0, 1}b with predicate V (x, i, v) ∈ {0, 1}, introducing two padding bits
c ∈ {0, 1, 2, 3} and setting
g(x, i, c, v) :=




0

V (x, i, v)



1

if c = 0,
if c = 1,
if c ∈ {2, 3}

(3)

yields the exact Hadamard sum
X

X

(−1)g(x,i,c,v) = 2b + 2b −2#{v : V (x, i, v) = 1} −2b+1 = −2 #{v : V (x, i, v) = 1},


c∈{0,1,2,3} v∈{0,1}b

(4)

which is nonzero if and only if ∃v ∈ {0, 1}b , V (x, i, v) = 1.

The 3-gate CSWAP-Hadamard scaling gadget WK . For a control qubit ctrl and K fresh
Q
ancilla pairs (At , Bt ) initialized in |00⟩, define WK = K
t=1 (HAt CSWAPctrl,At ,Bt HAt ), where
CSWAPctrl,a,b = CNOTb,a Toffolictrl,a,b CNOTb,a . On ctrl = 0, H 2 = I leaves |00⟩⊗K intact
(support size 1); on ctrl = 1, each pair maps |00⟩ 7→ H|0⟩|0⟩ 7→ |0⟩H|0⟩ 7→ |+⟩|+⟩, expanding
into 4K basis states of equal amplitude 2−K . Hence for any p ≥ 0, WK multiplies | · |p -mass on
ctrl = 1 by exactly 4K · 2−pK = 2(2−p)K (in particular, 4K at p = 0), certified for K = 1 via pure
rfl in Lean 4 (cswap_hadamard_w1_zero_axiom_cert).
Theorem 2.1 (Exact Structural Sandwich for BQP0 ). For every oracle O, the following relativizing inclusions hold over the exact dyadic gate set {H, X, CNOT, Toffoli} under Aaronson’s
00 = 0 convention:
O

C= P[1 q/p]
AMO ∪ coAMO ∪ (SBPcoC= P[1 pos] )O ⊆ BQPO
.
0 ⊆ PP

(5)

Specifically:
(i) Single-copy AMO gap: For AMO with completeness 87 and soundness 18 on m ≥ 3 coins
and b-bit witnesses, setting Nref = 38 · 2m ∈ Z and K = ⌈(b + 11)/2⌉ (or conservatively
K = m + b + 11) yields a single-copy BQPO
0 circuit whose acceptance probability satisfies
224
2
7/8
=
>
−8
0
7/8 + 3/8 + 2
321
3
1/8
1
1
Pr[accept] ≤
=
<
0
1/8 + 3/8
4
3

Pr[accept] ≥

3

(x ∈ L),
(6)
(x ∈
/ L).


(ii) Exact 10× outer-coin padding for (SBPcoC= P[1 pos] )O : Padding the outer coin register i ∈
{0, 1}m by 4 auxiliary coin qubits j ∈ {0, . . . , 15} and the inner witness register by 1 parity bit
y0 ∈ {0, 1} yields scaled count A′ (x) = 10A(x), exact integer threshold Nref = 7T (x) < 2m+4 ,
1000
and unconditional K = ⌈(m + b + 13)/2⌉ achieving single-copy gap Pr0 [accept] ≥ 1701
> 12
5
(YES) vs. Pr0 [accept] ≤ 12
< 21 (NO) for every T (x) ∈ [1, 2m ], which amplifies strictly past
2 1
∗
( 3 , 3 ) in r = 7 copies by Theorem 3.1.
Proof. We construct an explicit uniform circuit family over {H, X, CNOT, Toffoli} (plus standard
reversible oracle XOR-queries |q, a⟩ 7→ |q, a ⊕ O(q)⟩) and verify both lower and upper inclusions.
Part (i): AMO ∪ coAMO ⊆ BQPO
0 . Allocate registers
(br, i, cv, work, out_p, flag, amp_ctrl, A1 . . . AK , B1 . . . BK ),
all initialized to |0⟩, where br is 1 qubit, i has m qubits, cv = (c, v) has b + 2 qubits, work is a
poly(n)-qubit scratch register for reversible evaluation of g O (and comparator/Toffoli ancillas),
and out_p, flag, amp_ctrl are single qubits.
1. Apply H to br, H ⊗m to i, and H ⊗(b+2) to cv.
2. Bennett-uncomputed diagonal phase [3]: Controlled on br = 1, run the reversible classical circuit for g O (x, i, c, v) in (3) using work (with reversible oracle XOR-queries) to XOR
g O (x, i, c, v) into out_p; apply the diagonal phase gate Z = HXH to out_p; then run the
exact inverse of the forward evaluation to uncompute out_p and every oracle/scratch qubit
in work identically back to |0⟩ ⊗ |0w ⟩. Because work and out_p return cleanly to |0w ⟩|0⟩ on
every basis state (1, i, c, v) (and are untouched on br = 0), they factor out cleanly in tensor
product with zero residual entanglement.
3. Apply H ⊗(b+2) to cv. On br = 0, H 2 = I deterministically restores cv = 0b+2 ; on br = 1,
by (4), the amplitude of (1, i, 0b+2 ) is −2−(b+1) #{v : V O (x, i, v) = 1}, which is nonzero if and
only if ∃v, V O (x, i, v) = 1.
4. Using work as clean ancillas and uncomputing them back to |0w ⟩ immediately afterward,
compute flag ← flag ⊕ [br = 1 ∧ cv = 0b+2 ] via a multi-controlled Toffoli ladder.
5. Similarly, compute amp_ctrl ← flag ⊕ [br = 0 ∧ i < Nref ] via an O(m)-gate reversible integer
comparator on i ∈ {0, . . . , 2m − 1}, uncomputing all comparator scratch ancillas back to |0w ⟩.
(Since flag = 1 occurs only when br = 1, the two clauses are disjoint.)
6. Apply WK controlled on amp_ctrl to (A1 . . . AK , B1 . . . BK ) and measure flag.
Under 00 = 0, every nonzero state on (br = 1, cv = 0b+2 ) has flag = amp_ctrl = 1 and expands
under WK into 4K distinct nonzero basis states regardless of its nonzero amplitude magnitude,
so the exact accepting | · |0 -mass is Macc = A(x) · 4K . On the rejecting side (flag = 0), the Nref
states with (br = 0, i < Nref , cv = 0b+2 ) have amp_ctrl = 1 and contribute Mref = Nref · 4K ,
while all remaining unamplified basis states (br = 0, i ≥ Nref , cv = 0b+2 , and br = 1, cv ̸= 0b+2 ;
all with work = 0w , out_p = 0) contribute at most Mgarb ≤ 2m + 2m+b+2 < 2m+b+3 . Choosing
K = ⌈(b + 11)/2⌉ gives 4K = 22K ≥ 2b+11 , so Mgarb ≤ 2−8 · 2m · 4K . With Nref = 83 · 2m ∈ Z
(m ≥ 3), dividing by 4K yields the exact bounds (6) (formalized universally in Lean 4 as am_
bqp0_single_copy_gap). Applying X to flag adds coAMO .
Part (ii): (SBPcoC= P[1 pos] )O ⊆ BQPO
0 via 10× outer-coin padding. Given m(n), b(n),
m
threshold T (x) ∈ [1, 2 ], and predicate f O (x, i, y) ∈ {0, 1}, we scale the outer coin space rather
than the inner witness sum: pad the outer coin register i ∈ {0, 1}m by 4 auxiliary coin qubits
′
j ∈ {0, 1}4 = {0, . . . , 15} to form i′ = (i, j) ∈ {0, 1}m (m′ = m + 4), and pad the inner register
′
y ∈ {0, 1}b by 1 parity bit y0 ∈ {0, 1} to form y ′ = (y0 , y) ∈ {0, 1}b (b′ = b + 1 ≥ 1). Define the
extended predicate
(

f O (x, i, y) if j < 10,
′O
f x, (i, j), (y0 , y) :=
(7)
y0
if j ≥ 10.
4


′

f (x,(i,j),(y0 ,y)) =
For every i ∈ {0, 1}m and each of the 10 indices j ∈ {0, . . . , 9},
y0 ,y (−1)
P
2 y (−1)f (x,i,y) , which is nonzero iff i is positive; for each of the 6 indices j ∈ {10, . . . , 15},
P
y0 = (1 − 1)2b = 0 identically. Hence the padded positive-support count is identically
y0 ,y (−1)
′
A (x) = 10A(x), with scaled threshold T ′ (x) = 10T (x) and exact positive integer reference count

P

′

7
T ′ (x) ∈ [1, 7 · 2m ] ⊂ [1, 2m − 1].
Nref := 7 T (x) = 10

Now run the exact same circuit architecture as Part (i) on the padded registers
(br, i′ , y ′ , work, out_p, flag, amp_ctrl, A1 . . . AK , B1 . . . BK ) :
′

′

′O

′

′

apply H ⊗H ⊗m ⊗H ⊗b to (br, i′ , y ′ ), apply the Bennett-uncomputed diagonal phase (−1)f (x,i ,y )
′
′
controlled on br = 1, apply H ⊗b to y ′ , set flag ← [br = 1 ∧ y ′ = 0b ] and amp_ctrl ← flag ⊕ [br =
0 ∧ i′ < Nref ] (uncomputing all ancillas in work), and apply WK controlled on amp_ctrl. The
accepting mass is Macc = 10A(x) · 4K , the amplified rejecting mass is Mref = 7T (x) · 4K , and the
′
′
′
′
′
unamplified garbage mass satisfies Mgarb ≤ 2m + 2m +b ≤ 2m +b +1 . To absorb Mgarb even when
T (x) = 1 ≪ 2m , choose the polynomial parameter
K =
′

′


m′ + b′ + 8
2
′


=


m + b + 13
.
2


′

Then 4K = 22K ≥ 2m +b +8 = 128 · 2m +b +1 > 100 Mgarb , so G := Mgarb /4K satisfies 100G ≤ 1 ≤
T (x) (equivalently 1000G ≤ T ′ (x)) unconditionally for all T (x) ∈ [1, 2m ]. Consequently:
x ∈ L (A ≥ T ) =⇒ Pr[accept] ≥
0

10T
1000
1
=
> ,
1
1701
2
10T + 7T + 100 T

5T
5
1
=
<
0
5T + 7T
12
2
(formalized universally in Lean 4 as sbp_10x_padding_exact_gap). Applying r∗ = 7 disjoint
copies with reversible classical MAJ7 via Theorem 3.1 amplifies strictly past ( 23 , 13 ), completing
(SBPcoC= P[1 pos] )O ⊆ BQPO
0.
x∈
/ L (2A ≤ T ) =⇒ Pr[accept] ≤

O

C= P[1 q/p]
Upper inclusion: BQPO
. Let C be a BQPO
0 ⊆ PP
0 circuit on q = poly(n) qubits over
{H, X, CNOT, Toffoli} containing h = poly(n) Hadamard gates, with output bit flag(z) ∈ {0, 1}.
Let Macc = |{z ∈ {0, 1}q : αz ̸= 0 ∧ flag(z) = 1}|, Mrej = |{z ∈ {0, 1}q : αz ̸= 0 ∧ flag(z) = 0}|,
and Z0 = 2q − Macc − Mrej . By the BQP0 promise, Macc ≥ 2Mrej (Macc > Mrej ) for x ∈ L
and Mrej ≥ 2Macc (Macc < Mrej ) for x ∈
/ L (since Macc + Mrej ≥ 1). Because every gate is in
{H, X, CNOT, Toffoli}, the rescaled amplitude 2h/2 αz ∈ Z is a GapPO function of (x, z) [6], so
O
deciding αz = 0 is a single C= PO query. Our PPC= P[1 q/p] machine guesses z ∈ {0, 1}q uniformly
across 2q paths, makes 1 query to C= PO on whether 2h/2 αz = 0, and then spawns 2 equal-depth
leaves: (a) if αz ̸= 0, both leaves accept when flag(z) = 1 and both reject when flag(z) = 0;
(b) if αz = 0, one leaf accepts and one rejects. Across all 2q+1 leaves, Nacc = 2Macc + Z0 and
Nrej = 2Mrej + Z0 , so Nacc − Nrej = 2(Macc − Mrej ). Thus Nacc > 21 · 2q+1 = 2q if and only if
O
Macc > Mrej , deciding L in PPC= P[1 q/p] .

Corollary 2.2 (Structural Oracle Separation and Unrelativized Barrier). Over the exact dyadic
gate set {H, X, CNOT, Toffoli} under 00 = 0:
(i) Combining Theorem 2.1 with Vereshchagin’s oracle O satisfying AMO ̸⊆ PPO [8] yields an
O
immediate structural proof of BQPO
0 ̸⊆ PP independent of polynomial-degree lower bounds.
(ii) Unrelativized, BQP0 = PP =⇒ AM ⊆ PP. Thus settling Aaronson’s 2005 question in the
affirmative at p = 0 (for exact {H, X, CNOT, Toffoli} circuits) is at least as hard as proving
AM ⊆ PP.
5


(a) Relativizing Structural Sandwich and Unrelativized Barrier for BQP0
AM ∪ coAM
(1 copy:

⊆

224
vs. 14 )
321

SBPcoC= P[1 pos]

⊆

(10× pad; r∗ =7 minimal)

⊆

BQP0
(00 = 0, exact dyadic)

PPC= P[1 q/p]
⊆ PPC= P ⊆ PPPP

O

PP[O(log n)] ⊆ BQP ; Vereshchagin oracle: AMO ̸⊆ PPO =⇒ BQPO ̸⊆ PPP
PP = PPP
0
0
tt = P
tt
Unrelativized structural barrier (over {H, X, CNOT, Toffoli}): BQP0 = PP =⇒ AM ⊆ PP

−2(d+1−j)
(d = 3)
(b) Zero-Farkas Geometric Lagrange Weights |wj |tα
j on tj = M

Even p = 4 (α = 2): exact cancellation j = 2, 3

Non-even p = 3 (α = 32 ): unique peak j ∗ = 2
peak 1

M −1

+1

M −1

−1

M −2

M −4

M −2

j
1

2

3

j

4

1

Pd+1

Analytic floor 2047
≈ 31.984; eval. > 32 (M =64)
64

j=0

2

3

4

wj t2j ≡ 0 (BQP2m = PP)

Figure 1: (a) Relativizing structural sandwich for BQP0 (Theorem 2.1) and its Vereshchagin /
Fortnow–Reingold consequences (Corollaries 2.2 and 4.3). (b) Geometric Lagrange term magnitudes |wj |tαj from the exact identity (10): every non-even α ∈ (m − 1, m) exhibits unique peak
dominance at j ∗ = m (left), whereas every integer α = m ≤ d produces leading-order oppositesign twin peaks at j = m, m + 1 of ratio (1 − M −sm )/(1 − M −s(d+1−m) ) = 1 + O(M −s ) whose
P
full sum cancels identically ( wj tm
j = 0, right).
For completeness and 1:1 alignment with our Lean 4 formalization, we also record two elementary algebraic propositions used across Aaronson’s BQPp framework [1]:
Proposition 2.3 (3:1 Reference-Threshold Gap and Even-2k Gaussian-Norm Closure).
(i) Generic 3:1 reference-threshold gap: Capturing the algebraic core of [1, Prop. 3.2], let
Macc , Mref , Mgarb ∈ N satisfy Mref ≥ 1 and 100Mgarb ≤ Mref . If Macc ≥ 3Mref , then
Macc
Macc
2
1
300
1
Macc +Mref +Mgarb ≥ 401 > 3 ; if 3Macc ≤ Mref , then Macc +Mref +Mgarb ≤ 4 < 3 .
(ii) Even-integer Gaussian-norm multiplicativity (BQP2k = PP algebraic core): For all
a, b, c, d ∈ N, the Brahmagupta–Fibonacci identity (ac + bd)2 + |ad − bc|2 = (a2 + b2 )(c2 + d2 )
holds identically. Consequently, for any dyadic Gaussian-integer amplitude α = 2−s (u + iv)
(u, v ∈ Z) and every integer k ≥ 1, the rescaled 2k-th power |2s α|2k = (u2 + v 2 )k ∈ Z≥0 is
a nonnegative integer polynomial of degree 2k in the real and imaginary parts, placing total
accepting | · |2k -mass in GapP and yielding Aaronson’s collapse BQP2k = PP [1, 6].
Proof. (i) If Macc ≥ 3Mref and 100Mgarb ≤ Mref , then 2(Macc + Mref + Mgarb ) ≤ 2Macc +
202
3
300
100 Mref < 2Macc + 3Mref ≤ 3Macc (with tight bound 3+1+1/100 = 401 ). If 3Macc ≤ Mref , then
3Macc ≤ Mref < Macc + Mref + Mgarb (tight bound 41 ); this is formalized universally as aaronson_
prop32_exact_gap. (ii) Expanding both sides gives (ac)2 + 2abcd + (bd)2 + (ad)2 − 2abcd + (bc)2 =
(a2 + b2 )(c2 + d2 ), formalized over N as gaussian_norm_even_2k_closure. Inducting on k yields
|(u + iv)k |2 = (u2 + v 2 )k .

6


3

Universal Product-Copy Amplification and Exact Minimality
of r∗ = 7

Because unitary gates preserve ℓ2 rather than ℓp (p ̸= 2), coherent amplitude amplification fails
in BQPp . However, running r disjoint copies in tensor product and applying a reversible classical
permutation on the computational basis preserves | · |p -masses multiplicatively for every real
p ≥ 0.
Theorem 3.1 (Universal All-p Product-Copy Amplification and Exact r∗ = 7 Minimality).
P
Let C be a BQPp circuit (p ∈ [0, ∞)) preparing |ψ⟩ = z αz |z⟩ with total accepting | · |p -mass
P
P
A = z:out(z)=1 |αz |p , rejecting mass R = z:out(z)=0 |αz |p , and single-copy acceptance probability
q = A/(A + R).
(i) Exact product-copy binomial law (all p ≥ 0, all r, τ ∈ N): Preparing |ψ⟩⊗r ⊗ |0⟩vote ⊗
|0w ⟩work on r disjoint copy registers together with a clean output ancilla vote and scratch
register work, and applying a Bennett-uncomputed reversible classical bijection Ur,τ that maps
|z1 , . . . , zr ⟩|0⟩vote |0w ⟩work 7−→ |z1 , . . . , zr ⟩ Tr,τ (out(z1 ), . . . , out(zr )) vote |0w ⟩work ,
where Tr,τ (u1 , . . . , ur ) := 1[ rj=1 uj ≥ τ ] (specializing to odd majority MAJr at τ = (r +
1)/2), yields exact acceptance probability on vote
P

Mr,τ (q) =

r  k r−k
k=τ k A R
(A + R)r

Pr

=

r
X
k=τ

!

r k
q (1 − q)r−k ,
k

(8)

which is monotonically nondecreasing in q for every (r, τ ). Consequently, given polynomialtime computable promise thresholds 0 ≤ q− (n) < q+ (n) ≤ 1 with inverse-polynomial gap
q+ − q− ≥ 1/poly(n), setting τ = ⌈r(q+ + q− )/2⌉ (or MAJr whenever q+ > 21 > q− )
amplifies the acceptance gap to (1 − 2−poly(n) , 2−poly(n) ) using r = O((q+ − q− )−2 poly(n))
copies for every real p ≥ 0.
(ii) Exact minimality of r∗ = 7 (τ = 4) for canonical centered SBPcoC= P[1 pos] parame7 ′
ters: For the canonical 10×-padded SBP parameters of Theorem 2.1(ii) (Nref = 10
T = 7T ,
1000
5
−3
′
K
Mgarb ≤ 10 T · 4 ), the single-copy promise bounds are q+ ≥ 1701 (YES) and q− ≤ 12
(NO). Across every r ∈ {1, 2, 3, 4, 5, 6} (both odd and even) and every deterministic thresh1000
5
old τ ∈ {0, 1, . . . , r + 1}, Tr,τ fails to satisfy both Mr,τ ( 1701
) > 23 and Mr,τ ( 12
) < 13 . In
particular, odd majority at r = 5 fails both thresholds simultaneously:


M5,3

1000
1701


662
2
<
< ,
1000
3


M5,3

5
12


>

346
1
> ,
1000
3

whereas r∗ = 7 with unique passing threshold τ = 4 (MAJ7 ) clears both strictly (exact value
M7,4 (5/12) = 2,890,625/8,957,952 = 11,562,500/127 ≈ 0.32269):


M7,4

1000
1701


686
2
>
> ,
1000
3


M7,4

5
12


<

323
1
< .
1000
3

Proof. (i) On r disjoint registers, the tensor-product amplitude of (z1 , . . . , zr ) is rj=1 αzj , whose
Q
Q
p-th power satisfies | rj=1 αzj |p = rj=1 |αzj |p for every real p > 0, and also at p = 0 since
a product of scalars is nonzero if and only if every factor is nonzero (00 = 0). Because Tr,τ
is many-to-one, we implement it reversibly via Bennett’s compute–copy–uncompute method [3]
using an O(r)-gate binary adder tree in work, XORing the threshold bit into the clean ancilla
vote and uncomputing work back to |0w ⟩; the resulting operator Ur,τ is a permutation matrix
on the full computational basis and therefore preserves the multiset of amplitude magnitudes
P
without interference. Grouping basis tuples (z1 , . . . , zr ) by Hamming weight k = rj=1 out(zj )
Q

7


gives accepting | · |p -mass rk=τ kr Ak Rr−k and total mass rk=0 kr Ak Rr−k = (A + R)r (proved
inductively for all r ∈ N in Lean 4 as product_copy_binomial_invariance and binomTail_add_
prefix), yielding (8). Monotonicity of Mr,τ (q) in q for all (r, τ ) is proved universally in Lean 4
(binom_tail_monotone). Given poly-time computable promise endpoints (q+ , q− ) with q+ −q− ≥
1/poly(n), setting τ = ⌈r(q+ + q− )/2⌉ and applying Hoeffding’s inequality to the Bin(r, q) tail
Mr,τ (q) gives failure probability ≤ exp(−r(q+ −q− )2 /2) ≤ 2−poly(n) for r = O((q+ −q− )−2 poly(n)).
5
1000
(YES) and q− ≤ 12
(ii) By Theorem 2.1(ii), the 10×-padded SBP circuit satisfies q+ ≥ 1701
(NO). Exact integer evaluation over all 33 pairs (r, τ ) with 1 ≤ r ≤ 6 and 0 ≤ τ ≤ r + 1
2
5
1
proves that none satisfies both Mr,τ ( 1000
1701 ) > 3 and Mr,τ ( 12 ) < 3 (certified with zero axioms in
Lean 4 as sbp_r_le_6_all_thresholds_insufficient, alongside sbp_r5_insufficient_exact
for the double failure of MAJ5 ). Combining universal monotonicity (binom_tail_monotone) with
2 · 17017 < 3 maj7 (1000, 701) and 3 maj7 (5, 7) < 127 proves end-to-end strict ( 23 , 13 ) separation for
every 10×-padded instance (sbp_bqp0_r7_amplification and sbp_10x_r7_end_to_end).
P


P


Remark 3.2 (Sensitivity to Shifted Reference Parameters and Exponential-Gap Obstruction).
Two clarifications sharpen Theorem 3.1:
(a) Non-centered reference thresholds: Theorem 3.1(ii) proves exact r∗ = 7 minimality over all
7 ′
deterministic thresholds τ for the canonical centered parameters Nref = 10
T (which place 21
symmetrically between q+ and q− so odd majority applies). For a general factor-2 SBP gap
(q+ = (1 + c)−1 vs. q− = (1 + 2c)−1 in the negligible-garbage limit, odds ratio 2), numerical
inversion shows that any r ≤ 5 requires odds ratio ≥ 2.0857 > 2 and is impossible for every
(c, τ ), whereas tuning a biased non-majority reference parameter specifically for even r = 6
97
and asymmetric threshold τ = 3 (e.g., c = 100
, where the required odds ratio is 1.9829 < 2)
2 1
barely clears ( 3 , 3 ) in the negligible-garbage limit.
(b) Polynomial vs. exponential gaps: Theorem 3.1(i) shows that every inverse-polynomial gap
ε = 1/poly(n) amplifies universally in BQPp via r = O(ε−2 poly(n)) disjoint tensor copies,
whereas exponentially small gaps ε = 2−n would require r = Ω(4n ) disjoint copies and
cannot be compressed by coherent Grover iterations because unitary rotations preserve ℓ2
rather than ℓp (p ̸= 2).

4

Non-Asymptotic Zero-Farkas Geometric Lagrange Measures

O
In the polynomial method for separating BQPO
p from PP at non-even p > 0, one seeks two probability distributions (µ+ , µ− ) supported on the squared grid GB = {(2k/B)2 : k ∈ {0, . . . , B/2}}
that match all polynomial moments Eµ+ [tr ] = Eµ− [tr ] for r = 0, 1, . . . , d while separating
fα (t) = tα (α = p/2) by a large multiplicative ratio. Rather than appealing non-constructively
to Farkas’ lemma, we construct a closed-form divided-difference measure on G2M sd/2 whose exact
adjacent-term ratio obeys a completely elementary, non-asymptotic identity. As noted in Section 1, because B = 2M sd/2 grows exponentially in d, this explicit construction gives zero-Farkas
moment-matched separation certificates for fixed degree d = O(1) and linear degree d = O(n)
inside B = 2n , while superlinear d = poly(n) inside B = 2n still requires non-constructive
LP/Farkas existence proofs.

Theorem 4.1 (Exact Non-Asymptotic Zero-Farkas Geometric Lagrange Separation). Fix any
degree d ≥ 1, integer base M ≥ 2, and even integer s ≥ 2 (take s = 2 for odd integers p, or s = 4
for half-integers p = k/2). Define d + 2 exact squared-grid nodes on G2M sd/2 by
t0 = 0,

tj = M

−s(d+1−j)

=

with Lagrange divided-difference weights wj =

2M (s/2)(j−1)
2M (s/2)d

!2

(j = 1, . . . , d + 1),

−1 (0 ≤ j ≤ d + 1). Then:
i̸=j (tj − ti )

Q

8

(9)


d+1
r
(i) Exact moment matching and even-integer cancellation:
j=0 wj tj = 0 identically
P
P
for all r = 0, 1, . . . , d; in particular, Z := wj >0 wj = wj <0 (−wj ) > 0, so for either

P

(σ)

(σ)

sign choice σ ∈ {+1, −1} the probability distributions µ+ = Z1 σwj >0 (σwj )δtj and µ− =
1 P
σwj <0 (−σwj )δtj match all moments up to degree d, and at every even exponent p = 2m
Z
(α = m ≤ d), fα (t) = tm vanishes identically against w.
P

(ii) Exact non-asymptotic adjacent-term ratio identity: For every real α > 0 and every
j ∈ {1, . . . , d},
|wj | tαj
1 − M −sj
s(j−α)
.
(10)
=
M
·
|wj+1 | tαj+1
1 − M −s(d+1−j)
(iii) Uniform non-asymptotic peak dominance and separation: For every non-integer
α = p/2 ∈ (0, d) \ Z, let m = ⌈α⌉ ∈ {1, . . . , d}, δα = min(α − (m − 1), m − α) > 0, and set
(σ) (σ)
σ = sgn(wm ) ∈ {+1, −1} with (µ+ , µ− ) = (µ+ , µ− ). Then the single node j ∗ = m strictly
dominates every other term whenever M sδα > (1 − M −s )−1 , and for all M ≥ 2,
Eµ+ [tα ]
1 − 2M −s sδα
>
M .
α
Eµ− [t ]
2

(11)

· 64 = 2047
In particular, taking s = 2, M = 64 gives the uniform analytic floor 1−2/4096
2
64 =
1
31.984375 > 20 for every odd integer p = 2m−1 ≤ 2d−1 (δα = 2 ), and taking s = 4, M = 64
4

gives exact-Q separation with uniform analytic floor 1−2/64
· 64 > 31.999 > 20 for every
2
half-integer p = k/2 (k odd, ⌈k/4⌉ ≤ d, δα ≥ 41 ).
Proof. (i) On any d + 2 pairwise-distinct nodes t0 , . . . , td+1 , the (d + 1)-st divided difference
Pd+1
j=0 wj P (tj ) vanishes identically for every polynomial P of degree at most d (proved universally
over exact rationals for arbitrary d ∈ N in Lean 4 as lagrange_divided_diff_annihilator,
via the partial-fraction recursion L(1; x0 , x1 , . . . ) = (L(1; x0 , . . . ) − L(1; x1 , . . . ))/(x0 − x1 ) and
P
P
r−1−u u
t ). The r = 0 case yields wj >0 wj =
head-factor cancellation tr − xr0 = (t − x0 ) r−1
u=0 x0
(σ) (σ)
wj <0 (−wj ) = Z > 0, making (µ+ , µ− ) valid probability distributions matching all moments

P

up to d.
Q
(ii) For 1 ≤ j ≤ d + 1, factor the larger node out of every difference in |wj |−1 = i̸=j |tj − ti |:

−1

|wj |

= tj 

j−1
Y



tj 1 − M

−s(j−i)  

= tjj 

d+1
Y



ti 1 − M

−s(i−j) 

i=j+1

i=1



d+1
Y



ti  Pj−1 (M s ) Pd+1−j (M s ),

i=j+1

where Pk (q) := ku=1 (1 − q −u ) (P0 (q) = 1). Taking the quotient |wj+1 |−1 /|wj |−1 for 1 ≤ j ≤ d
Q
cancels d+1
i=j+2 ti and yields
Q

tj+1
Pj (M s ) Pd−j (M s )
|wj |
1 − M −sj
j+1
sj
= j
·
=
M
·
|wj+1 |
1 − M −s(d+1−j)
tj · tj+1 Pj−1 (M s ) Pd+1−j (M s )
(formalized universally for all d, q = M s , j ∈ {1, . . . , d} in integer cross-multiplied form in
Lean 4 as lagrange_adjacent_weight_ratio_exact). Multiplying by (tj /tj+1 )α = M −sα establishes (10).
(iii) Set aj := |wj |tαj (a0 = 0 since α > 0) and q := M s ≥ 4. Because 1 − q −1 ≤ (1 − q −j )/(1 −
q −(d+1−j) ) ≤ (1 − q −1 )−1 for all 1 ≤ j ≤ d, (10) yields sharp one-step contractions away from
j ∗ = m in both directions:
9


Table 1: Summary of exact-Q and 14-qubit statevector Python verification (verify_bqpp_am_
sandwich_sharp.py, AST 0/0/0, pytest 7/7 under -W error) with transparent alignment to
Lean 4.36.0 counterparts. The 14-qubit counting-validation test (Row 1) is kept strictly separate
from the AM ( 78 , 81 ) promise gap (Row 2), and uniform analytic floors are distinguished from
evaluated ratios.
Verification suite

Exact coverage verified

Key certified values

Lean 4 counterpart

14q counting validation
AM ( 78 , 18 ) promise gap
SBP 10× outer padding
SBP r∗ = 7 minimality
Odd-p Lagrange (s = 2)
Frac.-p Lagrange (s = 4)
W1 , Prop. 2.3, Prop. 4.2

m=2, b=1, K=3, Nref =1 (214 amps; 3/4 pos. coins)
Exact Q gap (m ≥ 3, Nref = 83 2m )
All 16 masks (m=2, b=1); T =1 K-scaling
All 33 (r ≤ 6, τ ) odd+even pairs; 3-copy p=0..4
36 adj-ratio checks; 9 M =64 certs (d ≤ 4)
8 exact-Q M =64 certs (p ∈ { 12 , 32 , 25 }, d ≤ 3)
3q W1 ; 3:1 gap; 245 even-2k; 20 grid cases

2
1
K
(N =0..4)
YES = 192
277 > 3 , NO = 0 < 3 ; N · 4
2
1
1
YES ≥ 224
321 > 3 , NO ≤ 4 < 3
1000
1
5
′
A = 10A exact; 1701 > 2 > 12
0/33 pass; r=7, τ =4: > 0.686, 2890625
8957952 < 0.323
Analytic floor 2047
64 > 31.984; all 9 eval. > 32
Analytic floor > 31.999; all 8 eval. > 32
1
2
2
22−p scaling; 300
401 vs. 4 ; 16Rd < B

Circuit validation (prose Thm. 2.1)
am_bqp0_single_copy_gap (univ.)
sbp_10x_padding_exact_gap (univ.)
sbp_r_le_6_all_thresholds_insufficient
Universal Thm. 4.1(i,ii) + 5 rfl
Universal Thm. 4.1(i,ii) + 5 rfl
cswap_hadamard_w1_zero_axiom_cert + 3 univ.

• Below m: For j = m − 1, am−1 /am ≤ q −δα /(1 − q −1 ). For each additional step j ≤ m − 2,
j − α ≤ −1, so aj /aj+1 ≤ q −1 /(1 − q −1 ) ≤ 31 . Summing the geometric series gives
∞
q −1
q −δα X
aj ≤ am ·
1 − q −1 r=0 1 − q −1
j=1

m−1
X

!r

= am ·

q −δα
.
1 − 2q −1

• Above m: Inverting (10) gives am+1 /am ≤ q −δα /(1 − q −1 ), and for each additional step
j ≥ m + 1, α − j ≤ −1, so aj+1 /aj ≤ q −1 /(1 − q −1 ). Summing the identical geometric series
Pd+1
q −δα
aj ≤ am · 1−2q
yields j=m+1
−1 .
With σ = sgn(wm ), the peak am lies on the µ+ side (Z Eµ+ [tα ] ≥ am ), while Z Eµ− [tα ] =
−δα

2q
< j̸=m aj ≤ 1−2q
−1 am (strict because the infinite geometric tail is strictly positive). Taking the quotient yields (11), and substituting (s, M ) = (2, 64) and (4, 64) gives
2047
64 = 31.984375 and > 31.999, respectively.

P

σwj <0 aj

P

We also record the elementary grid-resolution inequality used in the p = 0 case of Markov–
Brothers polynomial-method lower bounds on GB :
Proposition 4.2 (Grid-Resolution Contradiction Bound for p =
√ 0 Polynomial Methods). For
2
2
all integers R ≥ 1, d ≥ 1, and B ∈ N, if 25Rd ≤ B (e.g., B ≥ 5 R d), then the strict inequality
16Rd2 < B 2 holds.
Proof. Since R ≥ 1 and d ≥ 1, we have Rd2 ≥ 1, so 16Rd2 < 25Rd2 ≤ B 2 ; formalized universally
in Lean 4 as case2_p0_grid_contradiction.
Corollary 4.3 (Immediate Lifting via Fortnow–Reingold Closure). As an immediate corollary
O
O
of Fortnow and Reingold’s relativizing closure theorem PPP[O(log n)] = PPP
= PPO [7], Coroltt
O
O
PP = PPP[O(log n)] for Vereshchagin’s oracle
lary 2.2(i) automatically strengthens to BQPO
0 ̸⊆ Ptt
O
O
O, and any relativized separation BQPp ̸⊆ PP is equivalent to
PP
BQPO
p ̸⊆ Ptt

5

O

O

= PPP[O(log n)] .

(12)

Lean 4.36.0 Formalization and Zero-Float Verification Audit

All 17 public algebraic, binomial, Lagrange, and unitary-gadget results are formalized in a standalone zero-import Lean 4.36.0 [5] file (BQPpAMSandwichSharp.lean, 1,603 lines), compiled with
lean -DwarningAsError=true (EXIT 0, 0 sorry, 0 warnings, 0 custom axioms). The complete verbatim compiler output of #print axioms is bundled in data/lean_axioms_audit.txt
and summarized 1:1 in Table 2. Every theorem in Table 2 corresponds to an explicitly stated
and proved Theorem, Proposition, or gadget in Sections 2–4, and zero theorems depend on
Classical.choice or Lean.ofReduceBool.
10


Table 2: Complete 17-theorem Lean 4.36.0 axiom audit (verbatim from bundled data/lean_
axioms_audit.txt; -DwarningAsError=true, EXIT 0, 0 sorry, 0 Classical.choice, 0
Lean.ofReduceBool). Scope column distinguishes universally quantified theorems from finite
exact certificates.
Lean 4 Theorem (BQPpAMSandwich.*)

Manuscript target

Scope

Exact #print axioms

sbp_r5_insufficient_exact
sbp_r_le_6_all_thresholds_insufficient
explicit_lagrange_moment_matching_and_ratio_certs
explicit_fractional_p_lagrange_certs
cswap_hadamard_w1_zero_axiom_cert
am_bqp0_single_copy_gap
sbp_10x_padding_exact_gap
aaronson_prop32_exact_gap
gaussian_norm_even_2k_closure
product_copy_binomial_invariance
binomTail_add_prefix
binom_tail_monotone
sbp_bqp0_r7_amplification
sbp_10x_r7_end_to_end
lagrange_divided_diff_annihilator
lagrange_adjacent_weight_ratio_exact
case2_p0_grid_contradiction

Thm. 3.1(ii) MAJ5 double failure
Thm. 3.1(ii) all r ≤ 6, τ fail; (7, 4) passes
Thm. 4.1(iii) 5 odd-p certs (M =64)
Thm. 4.1(iii) 5 frac.-p certs (M =64)
Sec. 2 3-qubit W1 unitary
Thm. 2.1(i) single-copy AM gap
Thm. 2.1(ii) 10× outer-coin padding
300
vs. 14 )
Prop. 2.3(i) 3:1 gap ( 401
Prop. 2.3(ii) Brahmagupta–Fibonacci
P r  k r−knorm
Thm. 3.1(i) (A + R)r =
k A R
Thm. 3.1(i) tail–prefix binomial split
Thm. 3.1(i) monotonicity of Mr,τ (q)
Thm. 3.1(ii) SBP r∗ = 7 gap
Thm. 2.1(ii) + Thm. 3.1(ii) end-to-end
Thm. 4.1(i) degree-≤ d annihilator
Thm. 4.1(ii) exact adj. weight ratio
Prop. 4.2 25Rd2 ≤ B 2 ⇒ 16Rd2 < B 2

Finite exact
Finite exact
Finite rfl
Finite rfl
Finite rfl
Universal (∀M, A, R, G)
Universal (∀M, T, A, G)
Universal (∀Macc , Mref , G)
Universal (∀a, b, c, d)
Universal (∀A, R, r)
Universal (∀a, b, r, τ )
Universal (∀ai , bi , r, τ )
Universal (∀T, A, R, G)
Universal (∀T, A, G)
Universal (∀d, P, x)
Universal (∀d, q, j)
Universal (∀R, d, B)

no axioms (empty)
no axioms (empty)
[propext]
[propext]
[propext]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]

Theorem 5.1 (Constructive Zero-Classical.choice Lean 4.36.0 Kernel). All 17 public theorems in BQPpAMSandwichSharp.lean compile under Lean 4.36.0 with -DwarningAsError=true,
zero sorry, zero warnings, and zero Classical.choice dependencies:
(i) Zero axioms (empty axiom set, 2 certificates): sbp_r5_insufficient_exact and sbp_
r_le_6_all_thresholds_insufficient;
(ii) [propext] only (3 finite rfl certificates): explicit_lagrange_moment_matching_and_
ratio_certs (5 odd-p M = 64 cases), explicit_fractional_p_lagrange_certs (5 fractionalp M = 64 cases), and cswap_hadamard_w1_zero_axiom_cert (3-qubit W1 unitary);
(iii) [propext, Quot.sound] only (12 universally quantified theorems): am_bqp0_
single_copy_gap, sbp_10x_padding_exact_gap, aaronson_prop32_exact_gap, gaussian_norm_
even_2k_closure, product_copy_binomial_invariance, binomTail_add_prefix, binom_tail_
monotone, sbp_bqp0_r7_amplification, sbp_10x_r7_end_to_end, lagrange_divided_diff_
annihilator, lagrange_adjacent_weight_ratio_exact, and case2_p0_grid_contradiction.
Deterministic zero-float Python verification. The companion pure-stdlib verifier verify_
bqpp_am_sandwich_sharp.py (Table 1, python -W error and pytest -W error 7/7 passing, writing data/verification_report.json) passes its self-parsing AST audit with 0 float literals, 0
float() calls, and 0 ast.Div nodes. In the 14-qubit statevector simulator, the diagonal phase
oracle, multi-controlled X, and integer comparator are implemented as exact-integer statevector equivalents to Bennett-uncomputed {H, X, CNOT, Toffoli} subcircuits. The deterministic
verification digest is
CERT_SHA256 = 935efe451e07a9f69b09dfa0e02a9c8398f790eda3c45af46febe2e0e8eae054.

References
[1] Scott Aaronson. Quantum computing, postselection, and probabilistic polynomial-time. Proceedings of the Royal Society A, 461(2063):3473–3482, 2005.
[2] Scott Aaronson. BQP and the polynomial hierarchy. In Proceedings of the 42nd Annual ACM
Symposium on Theory of Computing (STOC), pages 141–150. ACM, 2010.
[3] Charles H. Bennett. Logical reversibility of computation. IBM Journal of Research and
Development, 17(6):525–532, 1973.
11


[4] Elmar Böhler, Christian Glaßer, and Daniel Meister. Error-bounded probabilistic computations between MA and AM. Journal of Computer and System Sciences, 72(6):1043–1076,
2006.
[5] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming
language. In Automated Deduction – CADE 28, volume 12699 of Lecture Notes in Computer
Science, pages 625–635. Springer, 2021.
[6] Stephen A. Fenner, Lance Fortnow, and Stuart A. Kurtz. Gap-definable counting classes.
Journal of Computer and System Sciences, 48(1):116–148, 1994.
[7] Lance Fortnow and Nick Reingold. PP is closed under truth-table reductions. Information
and Computation, 124(1):1–6, 1996.
[8] Nikolai K. Vereshchagin. On the power of PP. In Proceedings of the 7th Annual IEEE
Conference on Structure in Complexity Theory, pages 138–143, 1992.

12
