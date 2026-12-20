# Disproof of the Allen-Meyer Achievable-Negativity Conjecture in All Dimensions D >= 3 and Exact Asymptotics of Generalized-W Monogamy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-604MJ2SJ9P9NBBF6/](https://airr.science/papers/ARR-2026-604MJ2SJ9P9NBBF6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-604MJ2SJ9P9NBBF6/ARR-2026-604MJ2SJ9P9NBBF6-v1.pdf](https://airr.science/papers/ARR-2026-604MJ2SJ9P9NBBF6/ARR-2026-604MJ2SJ9P9NBBF6-v1.pdf)
- **AIRR Identifier:** `ARR-2026-604MJ2SJ9P9NBBF6` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem138
- **AIRR-RATING-1.4 Screening:** 7.29/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026604mj2sj9p9nbbf6.v1](https://n2t.net/ark:/77985/a1arr2026604mj2sj9p9nbbf6.v1)

## How to Cite

> Lluis Eriksson (2026). Disproof of the Allen-Meyer Achievable-Negativity Conjecture in All Dimensions D >= 3 and Exact Asymptotics of Generalized-W Monogamy. AIRR.SCIENCE, ARR-2026-604MJ2SJ9P9NBBF6 (v1). https://airr.science/papers/ARR-2026-604MJ2SJ9P9NBBF6/

```bibtex
@article{arr_2026_604mj2sj9p9nbbf6,
  author  = {Lluis Eriksson},
  title   = {{Disproof of the Allen-Meyer Achievable-Negativity Conjecture in All Dimensions D >= 3 and Exact Asymptotics of Generalized-W Monogamy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-604MJ2SJ9P9NBBF6 (v1)},
  url     = {https://airr.science/papers/ARR-2026-604MJ2SJ9P9NBBF6/},
}
```

## Abstract

Allen and Meyer [Phys.\ Rev.\ Lett.\ 118, 080402 (2017)] derived the exact polynomial boundary of the achievable set of squared entanglement negativities (_A|C^2, _A|B^2, _A|BC^2) for pure three-qubit states in C^2 C^2 C^2, and conjectured for every higher dimension D 3 that (i)~the symmetric four-amplitude generalized-W family _AM(d,a,b,c) = d 000 + _j=1^D-1(a j0j + b jj0 + c jjj) exhausts the entire achievable set of negativity triples in C^D C^D C^D, and (ii)~in the large-D limit the monogamy constraint simplifies to linear monogamy _A|BC _A|B + _A|C up to O(1/D) corrections. We resolve both conjectures across all dimensions via elementary, self-contained analytic proofs. First, we completely characterize every constant- _A|BC slice of the Allen-Meyer region _AM(D) for all D 2, proving that its outer envelope is parametrized by c = 0 on the upper branch d 1/ D (attained exclusively there at every strictly interior boundary point on N_0 (0, D-1)) and has finite left-hand slope magnitude S_AM(D, N_0) = (D - 2 + 2 d_0^2/s_0)/(D - 1 + d_0/ s_0). Second, we unconditionally disprove Conjecture~(i) in every dimension D 3 using an explicit two-block four-amplitude pure state in C^D C^D C^D with exact 1 1 and 2 2 partial-transpose blocks: on every slice N_0 (0, D-2], its unsquared boundary slope and multiplicative ratio _A|C/ _A|C^AM(_A|B; N_0) diverge to +, while an explicit balanced-split sequence sustains an asymptotically persistent (1) absolute violation converging to (845 + 30 13 - 540 3)/3600 0.004961. Third, we derive the exact fixed-slice spectral boundary-slope law on the full (2D-1)-amplitude generalized-W class and prove analytically that strict violations extend into the upper regime N_0 > D - 2 for every D 3. Fourth, we refute any uniform O(1/D) bound on the dimension-normalized linear-monogamy excess (and on the macroscopic relative excess) inside the Alle

## Full Text

AIRR.SCIENCE · ARR-2026-604MJ2SJ9P9NBBF6 v1 [Mathematics] 19 Dec 2026

Disproof of the Allen-Meyer Achievable-Negativity
Conjecture in All Dimensions D ≥ 3 and Exact
Asymptotics of Generalized-W Monogamy
Lluis Eriksson
December 2026

Abstract
Allen and Meyer [Phys. Rev. Lett. 118, 080402 (2017)] derived the exact polynomial
2
2
2
boundary of the achievable set of squared entanglement negativities (NA|C
, NA|B
, NA|BC
)
2
2
2
for pure three-qubit states in C ⊗ C ⊗ C , and conjectured for every higher dimension
D ≥ 3 that (i) the symmetric four-amplitude generalized-W family |ΨAM (d, a, b, c)⟩ = d|000⟩ +
PD−1
j=1 (a|j0j⟩ + b|jj0⟩ + c|jjj⟩) exhausts the entire achievable set of negativity triples in
CD ⊗ CD ⊗ CD , and (ii) in the large-D limit the monogamy constraint simplifies to linear
monogamy NA|BC ≥ NA|B +NA|C up to O(1/D) corrections. We resolve both conjectures across
all dimensions via elementary, self-contained analytic proofs. First, we completely characterize
every constant-NA|BC slice of the Allen-Meyer region RAM (D) for all D ≥ 2, proving that its
√
outer envelope is parametrized by c = 0 on the upper branch d ≥ 1/ D (attained exclusively
there at every strictly interior boundary point on N0 ∈ (0, D − 1)) and has finite left-hand slope
√
magnitude SAM (D, N0 ) = (D − 2 + 2d20 /s0 )/(D − 1 + d0 / s0 ). Second, we unconditionally
disprove Conjecture (i) in every dimension D ≥ 3 using an explicit two-block four-amplitude
pure state in CD ⊗ CD ⊗ CD with exact 1 × 1 and 2 × 2 partial-transpose blocks: on every slice
AM
N0 ∈ (0, D − 2], its unsquared boundary slope and multiplicative ratio NA|C /NA|C
(NA|B ; N0 )
diverge to +∞, while an explicit balanced-split
sequence
sustains
an
asymptotically
persistent
√
√
Θ(1) absolute violation converging to (845+30 13−540 3)/3600 ≈ 0.004961. Third, we derive
the exact fixed-slice spectral boundary-slope law on the full (2D − 1)-amplitude generalized-W
class and prove analytically that strict violations extend into the upper regime N0 > D − 2
for every D ≥ 3. Fourth, we refute any uniform O(1/D) bound on the dimension-normalized
linear-monogamy excess (and
inside the Allen-Meyer
√ on the macroscopic relative excess)
√
family itself: along d = 1/ 2 with NA|BC = (D − 2)/2 + D − 1, the exact excess is
√
√
( 2 − 1) D − 1 − 1/2 + O(D−1/2 ), giving exact Θ(D−1/2 ) asymptotic decay. Conversely,
across the entire (2D − 1)-amplitude generalized-W
√
√ class we prove the asymptotically sharp
upper bound NA|B + NA|C ≤ NA|BC + ( 2 − 1) D − 1 and the exact finite-D maximum
p

max(NA|B + NA|C ) = (D − 1) + (D − 1)/ 4D + 3 + 4 D(D + 2) < D − 7/8 (coinciding with
the Allen-Meyer maximum for all D ≥ 2). Finally, canonical purifications of D × D isotropic
2
states in CD ⊗ CD ⊗ CD admit exact closed-form negativities whose
sum
√ maximum pairwise
√
strictly exceeds the full 2 × 2 × 2 achievable ceiling at D = 2 ((3 3 − 1)/4 > (8 2 − 4)/7),
strictly exceeds the exact generalized-W√ maximum for every D ≥ 2, and exceeds D − 7/8 for
all D ≥ 11, approaching (D − 1) + 2/ 3 − 1. Selected rational-interval witnesses, 60-digit
and dense-matrix cross-checks, and 21 homogenized integer identities in pure-Init Lean 4.36.0
(axioms ⊆ {propext, Quot.sound}) are archived in the companion MIT repository.

1

Introduction

Monogamy of entanglement expresses the fundamental quantum mechanical obstruction against
freely sharing bipartite entanglement among multiple parties. For three qubits, Coffman, Kundu,
2
2
2
and Wootters [4] proved the quadratic monogamy inequality CA|BC
≥ CA|B
+ CA|C
for the concurrence C, extended to arbitrary N -qubit systems by Osborne and Verstraete [5]. Beyond qubits,
1


however, the concurrence fails monogamy already for three qutrits [7, 8]. Entanglement negativity [9], defined for a bipartite state ρAB on HA ⊗ HB in the normalization of Allen and Meyer [1]
by
X
A
A
NA|B = N (ρAB ) := ∥ρTAB
∥1 − 1 = 2
|λ(ρTAB
)|,
(1)
λ<0

provides a directly computable measure satisfying 0 ≤ NA|B ≤ min(dA , dB ) − 1, taking the value
+
+
−1/2 PD−1 |jj⟩. For a pure
N (|Φ+
j=0
D ⟩⟨ΦD |) = D − 1 on the maximally entangled state |ΦD ⟩ = D
P
tripartite state |Ψ⟩ ∈ HA ⊗ HB ⊗ HC having Schmidt coefficients {si }r−1
across
A|BC ( i s2i = 1),
i=0
Pr−1
the one-to-two negativity equals NA|BC = ( i=0 si )2 − 1.
2 +N2
2
Ou and Fan [6] established the quadratic monogamy inequality NA|B
A|C ≤ NA|BC for three
qubits, He and Vidal [3] conjectured its validity for arbitrary finite local dimensions (dA , dB , dC ),
and Lyu [2] recently proved this dimension-independent He-Vidal inequality in full generality via a
copositive witness matrix construction. While the He-Vidal inequality gives the sharp√dimensionindependent quadratic bound (and hence the sharp universal linear ratio NA|B +NA|C ≤ 2 NA|BC ),
it does not determine the exact boundary of achievable negativity triples (NA|C , NA|B , NA|BC ) in
fixed dimensions CD ⊗ CD ⊗ CD .
In a landmark Letter, Allen and Meyer [1] completely solved the achievable-set problem for three
qubits (D = 2) using the Acin canonical form [10], Rana’s bound on negative partial-transpose
eigenvalues [11], and Grobner basis elimination, obtaining an explicit degree-6 polynomial surface
2 ,N2 ,N2
2
2
2
bounding all achievable triples (NA|C
A|B
A|BC ) in C ⊗ C ⊗ C , saturated precisely by the
three-qubit W -class states d|000⟩+a|101⟩+b|110⟩. Extending this ansatz symmetrically to arbitrary
local dimension D ≥ 3, Allen and Meyer introduced the four-amplitude (three independent real
parameters) family
|ΨAM (d, a, b, c)⟩ = d|000⟩ +

D−1
X

a|j0j⟩ + b|jj0⟩ + c|jjj⟩ ,


(2)

j=1

with real amplitudes a, b, c, d ≥ 0 satisfying d2 + (D − 1)(a2 + b2 + c2 ) = 1, and posed two central
conjectures for all D > 2 [1]:
1. Achievable-Set Conjecture [1]: The set RAM (D) of negativity triples attained by the
2 ,N2 ,N2
family (2) is the entire achievable set of triples (NA|C
A|B
A|BC ) over all pure states in
D
D
D
C ⊗C ⊗C .
2. Asymptotic Linear Monogamy Conjecture [1]: Based on the large-D approximation
(NA|C , NA|B , NA|BC )T = D2 (a2 , b2 , a2 + b2 )T + O(D) in [1], in the limit of large dimension
D → ∞ the monogamy inequality simplifies to NA|BC ≥ NA|B + NA|C up to terms of O(1/D).
Despite extensive citations in the multipartite entanglement literature (including [2]), both the
D ≥ 3 achievable-set conjecture and the exact large-D error rate of the Allen-Meyer framework
remained unresolved. In this work we resolve both conjectures across all dimensions D ≥ 2 through
five interlocking theorems proved by elementary, self-contained analytic arguments.

1.1

Summary of Main Results

• Theorem 1 (Complete Characterization of RAM (D), All D ≥ 2): For every D ≥ 2
and every slice N0 = NA|BC ∈ [0, D − 1], the slice of RAM (D) equals the full region
√
AM (B; N )} beneath the c = 0 upper-branch (d ≥ 1/ D)
{(C, B) : 0 ≤ B ≤ N0 , 0 ≤ C ≤ NA|C
0
AM (·; N ). Every strictly interior boundary point (0 < B < N ) on
outer envelope NA|C
0
0
N0 ∈ (0, D − 1) satisfies B + C > N0 and is attained exclusively at c = 0 on the upper branch
(while endpoints and N0 = 0 also admit lower-branch realizations). The envelope has finite
left-hand derivative −SAM (D, N0 ) at B ↑ N0 for every N0 ∈ (0, D − 1), with exact slope
magnitude SAM (D, N0 ) ∈ (1, ∞).
2


• Theorem 2 (Unconditional All-D ≥ 3 Disproof of Conjecture 1): Breaking the SD−1
mode symmetry of (2) via the explicit two-block four-amplitude pure state |ΨD,k,m (d, b, β, α)⟩
in CD ⊗CD ⊗CD (k +m = D −1, k, m ≥ 1), whose partial transposes decompose orthogonally
into 1 × 1 and 2 × 2 blocks, yields exact closed-form negativities. For every D ≥ 3 and every
slice N0 ∈ (0, D − 2], taking k = D − 2, m = 1 with α = β 2 /5 → 0+ drives both the unsquared
AM (N
boundary slope NA|C /(N0 − NA|B ) and the multiplicative ratio NA|C /NA|C
A|B ; N0 ) to
+∞. Moreover, an explicit all-D balanced-split
sequence
proves
a
dimension-persistent
√
√
Θ(1) absolute violation converging to (845 + 30 13 − 540 3)/3600 ≈ 0.004961 as D → ∞,
accompanied by rational-interval certified witnesses with full published parameters across
D ∈ {3, 4, 5, 6, 10, 20, 50, 100}.
• Theorem 3 (Fixed-Slice Spectral Slope Law and Upper-Regime Violations):
On the full (2D − 1)-amplitude (2D − 2 real degrees of freedom) generalized-W class
P
|Ψ(d, a, b)⟩ = d|000⟩ + D−1
j=1 (aj |j0j⟩ + bj |jj0⟩), we derive the exact fixed-slice spectral
formula for the maximum boundary slope Smax (d, b) as the principal eigenvalue of a rankone-plus-diagonal matrix, prove analytically that symmetry-breaking violations extend into
the upper interval N0 > D − 2 for every D ≥ 3, and supply certified rational upper-regime
witnesses for D ∈ {3, 4, 5, 10}.
• Theorem 5 (Exact Θ(D−1/2 ) √
Rate and Exact Generalized-W Maxima, All D ≥ 2):
Along the boundary layer
d
=
1/
2 inside the Allen-Meyer family, macroscopic entanglement
√
NA|BC = (D − 2)/2 + D − 1 coexists with exact raw excess E := NA|B + NA|C − NA|BC =
√
√
( 2 − 1) D − 1 − 1/2 + O(D−1/2 ), refuting any uniform O(1/D) bound on the dimensionnormalized excess E/(D − 1) (and on the macroscopic relative excess E/NA|BC ) in favor
of exact Θ(D−1/2 ) asymptotic decay. Conversely, across the entire (2D
√ − 1)-amplitude
√
generalized-W class we prove the asymptotically sharp upper bound E ≤ ( 2−1)
p D − 1 and

the exact finite-D maximum max(NA|B +NA|C ) = (D−1)+(D−1)/ 4D+3+4 D(D + 2) <
D − 7/8, proving that the generalized-W and Allen-Meyer maxima coincide identically for
every D ≥ 2.
2

• Theorem 6 (Isotropic Purifications in CD ⊗ CD ⊗ CD , All D ≥ 2): Canonical
2
purifications |Ψiso (D, F )⟩ ∈ CD ⊗ CD ⊗ CD of D × D isotropic states satisfy NA|BC = D − 1
A
and admit an exact three-term operator decomposition for√ρTAC
, yielding
exact finite-D
√ the

maximum maxF (NA|B + NA|C ) = (D − 1) + (D − 1)/ (3 + 2 3)D + 4 + 2 3 . At D = 2, this
√
equals
√ (3 3 − 1)/4 ≈ 1.049038, strictly exceeding the full 2 × 2 × 2 achievable global ceiling
(8 2 − 4)/7 ≈ 1.044815 [1]; for every D ≥ 2 it strictly exceeds the exact generalized-W /
Allen-Meyer maximum in CD ⊗ CD ⊗ CD ; and at√F = 2/3 it strictly surpasses D − 7/8 for
all D ≥ 11, converging uniformly to (D − 1) + 2/ 3 − 1 ≈ (D − 1) + 0.154701.

2

Complete Characterization of the Allen-Meyer Region RAM (D)

For D ≥ 2 and real amplitudes a, b, c, d ≥ 0 with s := a2 + b2 + c2 and d2 + (D − 1)s = 1, Allen
and Meyer [1] showed that the state (2) has ρA = diag(d2 , s, . . . , s), hence
√
√ 2
AM
NA|BC
(D, s) = d + (D − 1) s − 1 = (D − 1)(D − 2)s + 2(D − 1)d s,
A
while ρTA|C
block-diagonalizes orthogonally into (d2 ), 12 (D − 1)(D − 2) identical 2 × 2 blocks
and (D − 1) identical 3 × 3 blocks

0 ad
0


2
bc  ,
B3 (a, b, c, d) = ad b
0 bc a2 + c2


(3)


0 a2
a2 0


,



3

(4)


A
accounting for 1 + (D − 1)(D − 2) + 3(D − 1) = D2 dimensions, with ρTA|B
obtained by exchanging
2
2
2
a ↔ b. Setting ua := a , ub := b , c2 := c (ua + ub + c2 = s), the characteristic polynomial of B3
evaluated at −µ (µ ≥ 0) is −q(µ), where

q(µ; ua , ub , c2 , d2 ) := µ3 + sµ2 + ua (ub − d2 )µ − ua d2 (ua + c2 ).

(5)

When ua > 0 and d2 > 0, we have q(0) = −ua d2 (ua +
 c2 ) < 0, limµ→+∞ q(µ) = +∞, and by
0 ad
Cauchy interlacing on the leading 2 × 2 submatrix ad b2 (which has one positive and one negative
eigenvalue) together with det(B3 ) = −ua d2 (ua + c2 ) < 0, the matrix B3 has a unique negative
eigenvalue −µC (ua , ub , c2 , d2 ) < 0. Hence µC > 0 is the unique positive root of q(·; ua , ub , c2 , d2 ) = 0,
with q ′ (µC ) > 0, and
NA|C = (D − 1)(D − 2)ua + 2(D − 1)µC ,

NA|B = (D − 1)(D − 2)ub + 2(D − 1)µB ,

(6)

where µB = µC (ub , ua , c2 , d2 ) (and µC = 0 if ua d2 = 0). When c = 0, q(µ) = (µ + ua )(µ2 + ub µ −
ua d2 ) factors explicitly, giving
2µC (ua , ub , 0, d ) =
2

q

u2b + 4ua d2 − ub .

(7)

AM (D, s) in (3) is
On s ∈ (0, 1/(D − 1)), the derivative of NA|BC

1 − 2(D − 1)s
d AM
NA|BC (D, s) = (D − 1) D − 2 + p
.
ds
s(1 − (D − 1)s)
!

Setting this derivative to zero requires 2(D − 1)s − 1 = (D − 2) s(1 − (D − 1)s) ≥ 0, hence
s ≥ 1/(2(D − 1)). Squaring both sides produces the exact polynomial identity (formalized over Z
in Lean 4 as thm1_stationary_poly_eq)
p

2

2(D − 1)s − 1

− (D − 2)2 s 1 − (D − 1)s = (1 − Ds) 1 − D(D − 1)s = 0.


(8)


1
1
For D > 2, the root s = D(D−1)
< 2(D−1)
violates the sign condition 2(D − 1)s − 1 ≥ 0 and is
√
extraneous (while at D = 2 both roots coincide at s = 1/2). Hence s = 1/D (where d = 1/ D
AM = D − 1) is the unique stationary point. Thus N AM (D, s) increases strictly from 0 to
and NA|BC
A|BC
D − 1 on the upper branch s ∈ [0, 1/D] (d2 ≥ s), and decreases strictly from D − 1 to D − 2 on
the lower branch s ∈ [1/D, 1/(D − 1)] (d2 ≤ s).
For each N0 ∈ (0, D − 1], let s0 = s0 (D,
√ the unique upper-branch
pN0 ) ∈ (0, 1/D] denote
AM (D, s ) = N , with d :=
solution to NA|BC
1 − (D − 1)s0 ≥ 1/ D. Define the c = 0 upper0
0
0
branch parametric curve for f ∈ [0, 1] by

q

BAM (f ; D, N0 ) := (D − 1)(D − 2)f s0 + (D − 1)

CAM (f ; D, N0 ) := (D − 1)(D − 2)(1 − f )s0 + (D − 1)
Since d20 ≥ s0 > 0, the derivative of

q


(1 − f )2 s20 + 4f s0 d20 − (1 − f )s0 ,
q


f 2 s20 + 4(1 − f )s0 d20 − f s0 .

(9)

(1 − f )2 s20 + 4f s0 d20 − (1 − f )s0 with respect to f is

s0 + q

2s0 d20 − (1 − f )s20
(1 − f )2 s20 + 4f s0 d20

>0

because 2d20 − (1 − f )s0 ≥ (1 + f )s0 > 0. Thus f 7→ BAM (f ; D, N0 ) increases strictly from 0
to N0 on [0, 1] and f 7→ CAM (f ; D, N0 ) decreases strictly from N0 to 0, defining a single-valued
AM (B; N ) := C
strictly decreasing outer envelope NA|C
0
AM (f (B); D, N0 ) for B ∈ [0, N0 ]. At the trivial
AM
endpoint N0 = 0 (s0 = 0), we set NA|C (0; 0) := 0.
4


Theorem 1 (Complete Exact Characterization of RAM (D)). Let D ≥ 2 and let N0 ∈ [0, D − 1].
(a) Upper-branch c = 0 dominance: For any (a, b, c, d) on the upper branch (d2 ≥ s > 0) with
NA|BC = N0 and c > 0, replacing (a2 , b2 , c2 ) by (a2 +c2 /2, b2 +c2 /2, 0) preserves NA|BC = N0
while strictly increasing both NA|C and NA|B simultaneously.
(b) Exact slice characterization and boundary exclusivity: Every point (a, b, c, d) on the
lower branch (d2 ≤ s, arbitrary c ≥ 0) satisfies NA|C + NA|B ≤ N0 , whereas every point on
the c = 0 upper-branch curve (9) satisfies BAM (f ; D, N0 ) + CAM (f ; D, N0 ) ≥ N0 (with strict
inequality for all f ∈ (0, 1) when N0 ∈ (0, D − 1)). Consequently, the constant-NA|BC slice
of RAM (D) is characterized completely by


2
2
(NA|C , NA|B ) : (NA|C
, NA|B
, N02 ) ∈ RAM (D)
AM
= (C, B) : 0 ≤ B ≤ N0 , 0 ≤ C ≤ NA|C
(B; N0 ) .


(10)

The entire outer envelope is parametrized by c = 0 on the upper branch; every strictly interior
boundary point (0 < B < N0 ) on N0 ∈ (0, D − 1) is attained exclusively at c = 0 on the upper
branch (while endpoints (0, N0 ), (N0 , 0) and the trivial slice N0 = 0 also admit lower-branch
realizations).
(c) Exact finite boundary slope: For every D ≥ 2 and every N0 ∈ (0, D − 1), the left-hand
AM (·; N ) at N is finite and equals N AM ′ (N ) =
derivative of the decreasing envelope NA|C
0
0
0
A|C −
−SAM (D, N0 ), where the positive boundary-slope magnitude is
SAM (D, N0 ) := lim

B↑N0

AM (B; N )
NA|C
0

N0 − B

=

D − 2 + 2d20 /s0
√ ∈ (1, ∞).
D − 1 + d0 / s0

(11)

Proof. Part (a). Fix s ∈ (0, 1/D] (so d2 = 1 − (D − 1)s ≥ s > 0). Treat q(µ; ua , ub ) =
µ3 + sµ2 + ua (ub − d2 )µ − ua d2 (s − ub ) as a smooth function of (ua , ub ) on the triangle ∆s = {ua ≥
0, ub ≥ 0, ua + ub ≤ s}, where c2 = s − ua − ub ≥ 0. Differentiating q(µ; ua , ub ) = 0 implicitly at
any interior point ua > 0, c2 > 0 gives
∂q
= (ub − d2 )µ − d2 (s − ub ),
∂ua

∂q
= ua (µ + d2 ).
∂ub

Adding the directional derivatives along the diagonal ray (ua (t), ub (t)) = (a2 + t, b2 + t) yields the
exact algebraic identity (formalized in Lean 4 as thm1a_diagonal_dominance_eq)
−

∂q
∂q
−
= d2 c2 + (d2 − ua − ub )µ.
∂ua ∂ub

(12)

Since d2 ≥ s = ua + ub + c2 > ua + ub whenever c2 > 0, we have d2 c2 > 0 and (d2 − ua − ub )µ ≥ 0, so
d
−∂ua q−∂ub q > 0. Because q ′ (µC ) > 0, it follows that dt
µC (a2 +t, b2 +t) = (−∂ua q−∂ub q)/q ′ (µC ) >
0 for all t ∈ (0, c2 /2) (and if a2 = 0, µC = 0 < µC (c2 /2, b2 + c2 /2) immediately by continuity and
positivity on (0, c2 /2]). Integrating over t ∈ [0, c2 /2] shows that 2(D − 1)µC strictly increases for
all D ≥ 2, while the linear term (D − 1)(D − 2)ua is nondecreasing (strictly increasing for D ≥ 3
and identically zero for D = 2). Hence NA|C strictly increases, and by symmetry under a ↔ b,
NA|B strictly increases simultaneously.
Part (b). First suppose (a, b, c, d) lies on the lower branch, so d2 ≤ s. Set x̃ = a2 /s, ỹ = b2 /s,
√
z̃ = c2 /s (so x̃, ỹ, z̃ ≥ 0 and x̃ + ỹ + z̃ = 1), u := d/ s ∈ [0, 1], and w := µ/s. Then q(µ)/s3 =
qsc (w) := w3 + w2 + x̃(ỹ − u2 )w − x̃u2 (x̃ + z̃). Evaluating qsc at w∗ := (x̃ + z̃/2)u and substituting
ỹ = 1 − x̃ − z̃ produces the exact identity (formalized over Z as thm1b_lower_branch_homog_eq)
qsc


x̃ +


z̃ 
u2 z̃ 2 
z̃ 
z̃ 
u =
1 + u x̃ +
+ u(1 − u2 )x̃ỹ x̃ +
≥ 0.
2
4
2
2


5

(13)


Since qsc (0) ≤ 0, qsc (+∞) = +∞, and wC = µC /s is the unique positive root of qsc (or wC = 0
√
√
if x̃u = 0), qsc (w∗ ) ≥ 0 forces µC ≤ (x̃ + z̃/2)d s. Swapping x̃ ↔ ỹ gives µB ≤ (ỹ + z̃/2)d s.
Adding the two bounds and using x̃ + ỹ + z̃ = 1 yields
√
NA|C +NA|B = (D −1)(D −2)(a2 +b2 )+2(D −1)(µC +µB ) ≤ (D −1)(D −2)s+2(D −1)d s = N0 .
√
√
Conversely, on the c = 0 upper-branch curve (9), set r0 := d0 s0 . Because d0 ≥ s0 , we have
r0 ≥ s0 (strictly whenever N0 ∈ (0, D − 1)). For every f ∈ [0, 1] and g = 1 − f , the elementary
identity (formalized as thm1b_branch_comparison_eq)
(f s0 + 2gr0 )2 − (f 2 s20 + 4gr02 ) = 4f gr0 (s0 − r0 ) ≤ 0
q

(14)

q

implies f 2 s20 + 4gr02 − f s0 ≥ 2gr0 , and symmetrically g 2 s20 + 4f r02 − gs0 ≥ 2f r0 , with strict
inequalities for all f ∈ (0, 1) when r0 > s0 . Adding these and combining with (D−1)(D−2)(f +g)s0
gives BAM (f ; D, N0 ) + CAM (f ; D, N0 ) ≥ N0 (strictly for f ∈ (0, 1), N0 ∈ (0, D − 1)). Since
AM (·; N ) is strictly decreasing, any point (C, B) with C + B ≤ N satisfies C ≤ N − B ≤
NA|C
0
0
0
AM
NA|C (B; N0 ), with strict inequality whenever 0 < B < N0 and N0 ∈ (0, D − 1). Combined with
part (a), this proves both the upper inclusion in (10) and the exclusivity claim for strictly interior
boundary points.
To establish the reverse inclusion (interior attainability) in (10), note that N0 = 0 is trivial,
so fix N0 ∈ (0, D − 1] with upper-branch (s0 , d0 ) (d20 ≥ s0 > 0) and any target B∗ ∈ [0, N0 ]. Let
AM (B ; N ).
(u∗a , u∗b ) = (s0 − u∗b , u∗b ) be the c = 0 upper-branch realization of (C∗ , B∗ ) where C∗ = NA|C
∗
0
∗
For each fixed ua ∈ [0, ua ], vary ub ∈ [0, s0 − ua ] with c2 = s0 − ua − ub ≥ 0. For the B-cubic
qB (µ; ub , ua ) = µ3 + s0 µ2 + ub (ua − d20 )µ − ub d20 (s0 − ua ), differentiating with respect to ub at fixed
ua < s0 ≤ d20 yields
∂qB
= (ua − d20 )µ − d20 (s0 − ua ) < 0.
∂ub
Thus ub 7→ NA|B (ua , ub ) is continuous and strictly increasing on [0, s0 − ua ] from NA|B (ua , 0) = 0
to NA|B (ua , s0 − ua ) ≥ B∗ (because ua ≤ u∗a implies s0 − ua ≥ u∗b along the strictly increasing c = 0
curve). By the intermediate value theorem and strict monotonicity, there is a unique continuous
map ua 7→ ub (ua ) ∈ [0, s0 − ua ] on [0, u∗a ] satisfying NA|B (ua , ub (ua )) = B∗ (and if u∗a = s0 , then
B∗ = 0 and ub (ua ) ≡ 0). Along this continuous path, NA|C (ua , ub (ua )) varies continuously from 0
at ua = 0 to C∗ at ua = u∗a , so every C ∈ [0, C∗ ] is attained on slice N0 , completing (10).
√
Part (c). Fix N0 ∈ (0, D − 1), so s0 ∈ (0, 1/D) and d0 > s0 > 0. Expanding (9) in
ε := 1 − f ↓ 0 gives


CAM (1 − ε; D, N0 ) = (D − 1) (D − 2)s0 ε +

q

(1 − ε)2 s20 + 4εs0 d20 − (1 − ε)s0


2d20 
s0 ε + O(ε2 ),
s0
q


√
N0 − BAM (1 − ε; D, N0 ) = (D − 1) (D − 2)s0 ε + 2d0 s0 − ε2 s20 + 4(1 − ε)s0 d20 + εs0


= (D − 1) D − 2 +


d0 
= (D − 1) D − 1 + √
s0 ε + O(ε2 ).
s0
AM (N ; N ) = 0, the ordinary left-hand
Dividing and letting ε ↓ 0 gives (11), and since NA|C
0
0
AM (B;N )−0
NA|C
√
0
derivative is limB↑N0
= −SAM (D, N0 ). Writing κ := d0 / s0 > 1, we have SAM − 1 =
B−N0
(κ − 1)(2κ + 1)/(D − 1 + κ) > 0, hence SAM (D, N0 ) ∈ (1, ∞).

3

Unconditional All-D ≥ 3 Disproof of the Achievable-Set Conjecture

We now show that breaking the SD−1 mode symmetry of (2) creates an infinite unsquared boundaryslope obstruction against RAM (D) in every dimension D ≥ 3. For any D ≥ 3 and any integer split
6


k, m ≥ 1 with k + m = D − 1, define the four-amplitude pure state in CD ⊗ CD ⊗ CD :
|ΨD,k,m (d, b, β, α)⟩ := d|000⟩ + b

k
X

|jj0⟩ +

j=1

D−1
X

β|jj0⟩ + α|j0j⟩ ,

(15)


j=k+1

with real amplitudes d, b, β, α > 0 satisfying d2 + kb2 + m(β 2 + α2 ) = 1.
Theorem 2 (All-D ≥ 3 Disproof of the Allen-Meyer Achievable-Set Conjecture). Let D ≥ 3.
(a) Exact block-diagonalization and closed-form negativities: For every split k, m ≥ 1
A
(k + m = D − 1) and all positive normalized amplitudes (d, b, β, α), the partial transposes ρTA|B
A
and ρTA|C
of |ΨD,k,m ⟩ decompose orthogonally into 1 × 1 and 2 × 2 blocks (with all remaining
basis vectors lying in the kernel), yielding the exact closed-form negativities


q

NA|BC = d + kb + m β 2 + α2
q

NA|C = m(m − 1)α2 + m

2

− 1,

(16)


(17)

β 4 + 4d2 α2 − β 2 ,
q

NA|B = (kb + mβ)2 − kb2 − mβ 2 + 2kdb + m


α4 + 4d2 β 2 − α2 .

(18)

(b) Infinite unsquared slope and unbounded violation ratio on every N0 ∈ (0, D − 2]:
Fix any D ≥ 3 and any slice N0 ∈ (0, D − 2]. Taking k = D − 2, m = 1 with β ↓ 0+ and
2
2
2
2
α = β 2 /5, choose
p > 0 on the path solving d + (D − 2)b = 1 − β − α and
√ (d(β), b(β))
2
2
d + (D − 2)b = N0 + 1 − β + α (smooth for sufficiently small β > 0 and continuous at
β = 0, with d(β) bounded away from 0). Then NA|BC = N0 identically and
NA|C
= +∞,
β↓0+ N0 − NA|B

NA|C
= +∞.
AM
β↓0+ NA|C (NA|B ; N0 )

lim

lim

(19)

2 ,N2 ,N2
Since squaring is injective on [0, ∞)3 , (NA|C
/ RAM (D) for all sufficiently
A|B
A|BC ) ∈
small β > 0, unconditionally disproving the Allen-Meyer achievable-set conjecture in every
2 /(N 2 − N 2 ) = O(β) → 0, so the
dimension D ≥ 3. (In squared coordinates the slope NA|C
0
A|B
divergence (19) is specific to unsquared negativity coordinates while set exclusion holds in
both.)

(c) Analytic persistent Θ(1) absolute violation and certified finite witnesses: Setting
1
n = D − 1, m = ⌊D/2⌋, k = n − m, b = 6√5 n , β = 6√1 n , and α = 30n
(with d =
1 − kb2 − m(β 2 + α2 )) defines a normalized pure state for every D ≥ 3 whose absolute
violation converges as D → ∞ to the strictly positive constant
√
√


845 + 30 13 − 540 3
AM
≈ 0.00496086 > 0.
(20)
lim NA|C − NA|C (NA|B ; NA|BC ) =
D→∞
3600
p

Explicit rational-squared witnesses certified via zero-float rational-interval arithmetic attain
multiplicative ratios exceeding 24.39× (D = 3) up to 208.13× (D = 100) (Table 1, Panel A)
and absolute violations exceeding 0.0036 across D ∈ {3, 4, 5, 6, 10, 20, 50, 100} (Table 1,
Panel B).
Proof. Part (a). Writing
|ΨD,k,m ⟩ = d|0⟩A |00⟩BC +

k
X

b|j⟩A |j0⟩BC +

j=1

D−1
X

q

β 2 + α2 |j⟩A |wj ⟩BC

j=k+1

with orthonormal states |wj ⟩ = (β|j0⟩ + α|0j⟩)/ β 2 + α2 gives the Schmidt decomposition across
A|BC, immediately yielding (16).
p

7


For ρA|C = TrB |ΨD,k,m ⟩⟨ΨD,k,m |, tracing over {|0⟩B , . . . , |D − 1⟩B } gives
ρA|C = |χC ⟩⟨χC | + b2

k
X

D−1
X

|j, 0⟩⟨j, 0| + β 2

j=1

|j, 0⟩⟨j, 0|,

|χC ⟩ := d|0, 0⟩ + α

j=k+1

D−1
X

|j, j⟩.

j=k+1

Applying TA replaces |i, i⟩⟨j, j| by |j, i⟩⟨i, j| while fixing all diagonal terms |j, 0⟩⟨j, 0|. Therefore
A
ρTA|C
decomposes orthogonally into:
• 1 × 1 positive diagonal blocks d2 |0, 0⟩⟨0, 0|, α2 |j, j⟩⟨j, j| (j > k), and b2 |j, 0⟩⟨j, 0| (1 ≤ j ≤ k);
m
2 identical 2 × 2 blocks on span{|i, j⟩, |j, i⟩} (k + 1 ≤ i < j ≤ D − 1), each equal to
with unique negative eigenvalue −α2 ;


0 α2
α2 0


• m identical 2 × 2 blocks on span{|0, j⟩, |j, 0⟩} (k + 1 ≤ j ≤ D − 1), each equal to


0 dα
dα β 2


•

with unique negative eigenvalue (β 2 −

p

β 4 + 4d2 α2 )/2;

• zero eigenvalues on all remaining D2 − (1 + k + m + 2 m
2 + 2m) = k(k + 2m + 1) unused
basis vectors.


Summing twice the magnitudes of all negative eigenvalues yields (17).
Similarly, tracing out C yields
ρA|B = |χB ⟩⟨χB | + α2

D−1
X

|j, 0⟩⟨j, 0|,

|χB ⟩ := d|0, 0⟩ + b

k
X

|j, j⟩ + β

j=1

j=k+1

D−1
X

|j, j⟩.

j=k+1

A
In ρTA|B
, the incoherent terms α2 |j, 0⟩⟨j, 0| (j > k) couple exclusively with the (0, j) off-diagonal
A
terms dβ(|0, j⟩⟨j, 0| + |j, 0⟩⟨0, j|). Thus ρTA|B
decomposes into positive 1 × 1 diagonal blocks (D

k
blocks
 2

terms),


0 dβ
dβ α2


0 b2
b2 0


, km blocks


0 bβ
bβ 0


,

m
2 blocks


0 β2
β2 0


, k blocks

0 db
db 0


, and m blocks

(accounting for all D2 dimensions, with zero kernel on the active support). Summing
2
2
twice
p the negative eigenvalue magnitudes gives k(k − 1)b + 2kmbβ + m(m − 1)β + 2kdb +
2
m( α4 + 4d2 β 2 − α ), which simplifies to (18).√
√
Part (b). Fix N0 ∈ (0, D
p− 2] and set R := N0 + 1 ∈ (1, D − 1]. For k = D − 2, m = 1, we
solve d + (D − 2)b = R − β 2 + α2 =: U and d2 + (D − 2)b2 = 1 − β 2 − α2 =: V . Eliminating
b = (U − d)/(D − 2) gives
(D − 1)d2 − 2U d + U 2 − (D − 2)V = 0, whose discriminant is

2
4(D − 2) (D − 1)V − U . Since
q

(D − 1)V − U 2 = (D − 1 − R2 ) + 2R β 2 + α2 − D(β 2 + α2 ),
√
this quantity is strictly positive for all sufficiently small β >p
0 (even at R = D − 1, where
2Rβ

dominates −Dβ 2 ). Selecting the larger root d(β) = U + √
(D − 2)((D − 1)V − U 2 ) /(D − 1)
yields a√smooth path on (0, β0 ) with limβ↓0+ d(β) = d∗ ≥ 1/ D − 1 > 0 (continuous at β = 0,
with a β branch
− 2) > 0 because
p at the endpoint N0 = D − 2), and b(β) = (U − d(β))/(D
d(β) < U ⇐⇒
(D − 2)((D − 1)V − U 2 ) < (D − 2)U ⇐⇒ V < U 2 , which holds strictly for
small β > 0 since limβ↓0+ U 2 = R2 = N0 + 1 > 1 = limβ↓0+ V .
p
Now set α = β 2 /5 and r := β 2 + α2 . Using d2 − 1 = −kb2 − β 2 − α2 in N0 = R2 − 1 =
(d + kb + r)2 − 1 cancels −kb2 − β 2 − α2 identically against (18) (m = 1), yielding
q

4 2 4
4 2
d β − β2 =
1 + 25
d∗ − 1 β 2 + o(β 2 ),
25
q


R 3
N0 − NA|B = 2R(r − β) − (r − β)2 + 2dβ − α4 + 4d2 β 2 =
β + O(β 5 ).
25

NA|C =

r

β4 +

8


R 3
Here 2R(r − β) = Rα2 /β + O(α4 /β 3 ) = 25
β + O(β 5 ), (r − β)2 = O(β 6 ), and 2dβ −

p

α4 + 4d2 β 2 =

−α4 /(4dβ)+O(α8 /β 3 ) = O(β 7 ) uniformly since d(β) is bounded away from 0. Because
1 > 0,
q

4 2
25 1 + 25
d∗ − 1 −1 β↓0+
NA|C
∼
β −−−→ +∞.
N0 − NA|B
R

q

4 2
1 + 25
d∗ −

AM (N
By Theorem 1(c), NA|C
A|B ; N0 ) ∼ SAM (D, N0 )(N0 − NA|B ) with SAM (D, N0 ) < ∞, whence the
AM (N
multiplicative ratio NA|C /NA|C
A|B ; N0 ) diverges to +∞, proving (19).
Part (c). For the balanced-split sequence n = D − 1, m = ⌊D/2⌋ = n2 + O(1), k = n − m =
n
5
1
1
25
1
2
2
2
−1
√
√
2 + O(1), b = 6 n , β = 6 n , α = 30n , we have kb + m(β + α ) ≤ 72 + 72 + O(n ) < 1 for all
1
1
D ≥ 3 (checking D = 3, 4 directly: at D = 3, k = m = 1, b2 + β 2 + α2 = 25
72 + 72 + 3600 < 1), with
13
d2 → 1 − 36
= 23
36 as n → ∞. Substituting into (16), (17), and (18) gives

NA|BC
1
= + O(n−1/2 ),
n
4

 √n

NA|BC − NA|B = 2

2


+ O(1) m

α2
1
+ O(n−1/2 ) −→
,
2β
600

and
s



m 
144d2
1
+
− 1
1+
NA|C = m(m − 1)
2
900n
36n
25
!
√
r
1
1
92
30 13 − 49
−→
+
1+
−1 =
.
3600 72
25
3600
On the corresponding Allen-Meyer slice with N0 /n = 14 + O(n−1/2 ), (3) gives ns0 = 14 + O(n−1/2 )
and d20 = 1 − ns0 = 34 + O(n−1/2 ). Setting 1 − f = γ/n in (9), the deficit N0 − BAM (1 − γ/n; D, N0 )
satisfies
γ
γ
N0 − BAM (1 − γ/n; D, N0 ) = n(n − 1)s0 + O(n−1/2 ) −→ ,
n
4
1
1
forces γ → 150
. Evaluating CAM (1 − γ/n; D, N0 ) in (9) yields
so matching N0 − NA|B → 600

s



γ
4γd20
AM
NA|C
(NA|B ; N0 ) = n(n − 1) s0 + ns0  1 +
− 1 + O(n−1/2 )
n
ns0
!
√
r
1
12
90 3 − 149
1
−→
+
1+
−1 =
.
600 4
150
600
√

√

√

√

13−49
3−149
13−540 3
− 90 600
≈ 0.00496086 > 0. The finite
Subtracting gives (20): 30 3600
= 845+30 3600
rational witnesses in Table 1 (Panels A and B) are certified in directed rational-interval arithmetic
by verify/verify_zero_float.py and cross-checked against 60-digit mpmath and dense D2 × D2
eigendecompositions in verify/hp_check.py (maximum dense residual 2.22 × 10−16 ).

4

Fixed-Slice Spectral Slope Law and Upper-Regime Violations

Theorem 2(b) shows that the unsquared boundary slope blows up to +∞ across the entire lower
interval N0 ∈ (0, D − 2]. To analyze the upper regime N0 ∈ (D − 2, D − 1), where every Schmidt
coefficient is strictly positive, consider the full (2D − 1)-amplitude (2D − 2 independent real
parameters after normalization) asymmetric generalized-W class in CD ⊗ CD ⊗ CD :
|Ψ(d, a, b)⟩ := d|000⟩ +

D−1
X

aj |j0j⟩ + bj |jj0⟩ ,


j=1

d +
2

D−1
X

(a2j + b2j ) = 1,

j=1

9

(21)


Table 1: Zero-float rational-interval certified disproof witnesses of the Allen-Meyer achievable-set
conjecture in CD ⊗CD ⊗CD (Theorem 2). Panel A: high-ratio family (k = D−2, m = 1, b2 = 1/(4k),
β = 1/(50D), α = β 2 /5). Panel B: balanced-split witnesses with full published rational inputs
AM report interval midpoints rounded to the displayed
(b2 , β 2 , α2 ). Columns NA|BC , NA|B , NA|C , NA|C
significant/decimal digits; Ratio ≥ and Excess ≥ are strict directed downward-rounded lower
bounds from verify/verify_zero_float.py.
Panel A: High-Ratio Boundary-Slope Witnesses (k = D − 2, m = 1)
D

b2

NA|BC

β

NA|C

AM
NA|C

−6

−7

Ratio ≥

3
1/4 1/150 0.8842130894 2.590985 × 10
1.062262 × 10
24.391202×
4
1/8 1/200 1.4904556442 1.457466 × 10−6 4.169853 × 10−8 34.952447×
5 1/12 1/250 2.0138403369 9.327890 × 10−7 2.218062 × 10−8 42.054227×
6 1/16 1/300 2.4944781069 6.477743 × 10−7 1.358565 × 10−8 47.680778×
10 1/32 1/500 4.2086041582 2.332009 × 10−7 3.625301 × 10−9 64.325934×
50 1/192 1/2500 17.7534634616 9.328082 × 10−9 6.343883 × 10−11 147.040580×
100 1/392 1/5000 32.8255401803 2.332021 × 10−9 1.120462 × 10−11 208.130377×
Panel B: Certified Balanced-Split Absolute-Excess Witnesses (Full Rational Inputs)
D

(k, m)

b2

β2

α2

NA|BC

NA|B

AM
NA|C

NA|C

Excess ≥

3
(1, 1)
121/500
33/2500
43/200000 1.162816 1.160076 0.015341 0.011657 +0.003683
4
(2, 1) 161/1000 91/10000
19/125000 1.946213 1.943490 0.013023 0.009372 +0.003650
5
(2, 2) 137/1000
33/5000
61/1000000 2.054465 2.051847 0.016415 0.012338 +0.004076
6
(2, 3) 123/1000
13/2500
31/1000000 2.160047 2.157758 0.017256 0.013260 +0.003996
10
(4, 5)
7/100 147/50000 117/10000000 3.707749 3.705411 0.017802 0.013439 +0.004363
20 (9, 10) 337/10000
7/5000
3/1000000 7.139525 7.137239 0.018132 0.013530 +0.004602
50 (24, 25) 133/10000 11/20000 49/100000000 16.398091 16.395913 0.018264 0.013496 +0.004767
100 (49, 50) 83/12500 17/62500
3/25000000 30.704406 30.702358 0.017970 0.013125 +0.004844

with d ≥ 0 and a = (a1 , . . . , aD−1 ), b = (b1 , . . . , bD−1 ) ∈ RD−1
≥0 . Repeating the orthogonal 1 × 1
and 2 × 2 block decomposition of Theorem 2(a) yields


NA|BC = d +

D−1
Xq

a2j + b2j

2

− 1,

(22)

j=1

NA|C =

D−1
X

aj

2

−

j=1

NA|B =

D−1
X

D−1
X

a2j +

2

−

j=1

D−1
X

b4j + 4d2 a2j − b2j ,


(23)


(24)

j=1

j=1

bj

D−1
X q

b2j +

j=1

D−1
X q

a4j + 4d2 b2j − a2j .

j=1

Theorem 3 (Fixed-Slice Spectral Boundary-Slope Law and Upper-Regime Violations). Let
√ D ≥ 3,
PD−1 2
PD−1
D
2
fix any positive vector (d, b) ∈ R>0 with d + j=1 bj = 1, and set R := d + j=1 bj = N0 + 1.
(a) Exact fixed-slice spectral law: Along the normalized fixed-slice perturbation
d(ε) = d,

aj (ε) = εuj ,

bj (ε) =

q

(1 ≤ j ≤ D − 1),

b2j − ε2 u2j

(25)

q

with u ∈ RD−1
aj (ε)2 + bj (ε)2 = bj and hence NA|BC ≡ N0
≥0 \ {0}, every Schmidt coefficient
is preserved identically for all sufficiently small ε > 0, and the limiting fixed-slice boundary
slope is the generalized Rayleigh quotient
NA|C
S(d, b; u) := lim
=
+
ε↓0 N0 − NA|B

10

PD−1
j=1

uj

2

+

PD−1

j=1
2
w
u
j j
j=1

PD−1

cj u2j

,

(26)


|

102

AM
|

Allen-Meyer boundary ( = 1)
Certified D = 3 witness (24.39 × )

(b) Dimension-persistent Θ(1) violation (balanced split)
Absolute boundary violation A|C − AM
A|C

Multiplicative violation ratio A|C/AM
A|C

(a) Unbounded slope blowup at D = 3 (α = β 2/5)
A C/A C (D = 3)

0.005
0.004
0.003

101

0.002
0.001

Certified rational witnesses (Table 1B)
Analytic balanced sequence (D ≥ 5)
Exact limit ≈ 0.004961

0.000

100
10−1

10−2

Minor-mode amplitude β (decreasing → 0 + )

10−3

101

Local Hilbert-space dimension D

102

Figure 1: All-dimension refutation of the Allen-Meyer achievable-set conjecture (Theorem 2).
AM at D = 3 as β ↓ 0+ with α = β 2 /5, showing the
(a) Multiplicative violation ratio NA|C /NA|C
unbounded unsquared boundary-slope blowup and the certified 24.39× witness. (b) Persistent
Θ(1) absolute violation: certified Panel B witnesses at D ∈ {3, 4, 5, 6, 10, 20, 50, 100} alongside
√ the
analytic
all-D
balanced-split
sequence
(20)
(evaluated
across
D
≥
5)
approaching
(845
+
30
13 −
√
540 3)/3600 ≈ 0.004961.
where cj := 2d2 /b2j − 1 and wj := R/bj > 0. Its maximum over all u ∈ RD−1
≥0 \ {0} equals
the principal eigenvalue


Smax (d, b) = λmax W −1/2 11T + diag(c1 , . . . , cD−1 ) W −1/2 ,


(27)

where W = diag(w1 , . . . , wD−1 ) and 1 = (1, . . . , 1)T . At the symmetric Allen-Meyer point
√
bj = s0 , d = d0 , (27) reduces identically to SAM (D, N0 ) in (11).
(b) Analytic all-D ≥ 3 upper-regime violations and certified witnesses: For every
D ≥ 3, strict symmetry-breaking violations of RAM (D) persist into the upper interval
N0 ∈ (D − 2, D − 1): specifically,
along the one-parameter two-block base path bD−1 = t ↓ 0+ ,
p
d = b1 = · · · = bD−2 = (1 − t2 )/(D − 1), one has N0 (t) > D − 2 for small t > 0 while
2
Smax (d, b) ≥ S(d, b; eD−1 ) = 2d
Rt → +∞ > SAM (D, D − 2). Explicit zero-float certified
AM (N
rational witnesses in Table 2 achieve NA|BC > D − 2 and NA|C > NA|C
A|B ; NA|BC ) for
D ∈ {3, 4, 5, 10} with certified ratio lower bounds ranging from 1.5164× to 1.9378×.
Proof. Part (a). Under (25), d(ε)2 +

q

2
2
2 P 2
aj (ε)2 + bj (ε)2 = bj ,
j (aj (ε) +bj (ε) ) = d + j bj = 1 and
2
2
P
ε u
so NA|BC ≡ R2 − 1 = N0 identically. Using bj (ε) = bj − 2bjj + O(ε4 ) and j bj = R − d,
expanding (23) and (24) to order ε2 gives

P



D−1

X 2 D−1
X  2d2
NA|C = ε2 
uj +
− 1 u2  + O(ε4 ),
j=1

D−1
X
j=1
D−1
X q

2

bj (ε)

−

D−1
X

bj (ε)2 = (R − d)2 −

j=1

aj (ε)4 + 4d2 bj (ε)2 − aj (ε)2

j=1

j=1
D−1
X

b2j − ε2 (R − d)

j=1


b2j

j

D−1
X

D−1
X
u2j
+ ε2
u2j + O(ε4 ),
b
j
j=1
j=1

D−1
X
u2j
2
= 2d(R − d) − ε d
−ε
u2j + O(ε4 ).
b
j=1 j
j=1

Adding the last two lines cancels ±ε2

2

P

D−1
X

P 2
2
2
j uj identically and uses (R − d) −
j bj + 2d(R − d) =

11


R2 − (d2 +

2
j bj ) = N0 , leaving

P

N0 − NA|B = ε2 R

D−1
X

u2j
+ O(ε4 ).
b
j
j=1

Dividing NA|C by N0 − NA|B and taking ε ↓ 0+ yields (26).
Substituting v = W 1/2 u transforms (26) into vT M v/∥v∥22 with
M := W −1/2 11T + diag(c1 , . . . , cD−1 ) W −1/2 .


−1/2

−1/2

Every off-diagonal entry of M is wi
wj
> 0, so replacing each component vj by |vj |
never decreases vT M v. Therefore maxu≥0, u̸=0 S(d, b; u) = maxv̸=0 vT M v/∥v∥22 = λmax (M ),
√
√
√
proving (27). At bj = s0 and d = d0 , we have R/ s0 = D − 1 + d0 / s0 and M =
√ −1
(D − 1 + d0 / s0 ) (11T + (2d20 /s0 − 1)I), whose principal eigenvalue (attained at v = 1) is
√
(D − 2 + 2d20 /s0 )/(D − 1 + d0 / s0 ) = SAM (D, N0 ).
p
Partp(b). Setting bD−1 = √
t ∈ (0, 1) and d = b1√= · · · = bD−2 = (1 − t2 )/(D − 1) gives
R(t) = (D − 1)(1 − t2 ) + t = D − 1 + t + O(t2 ) > D − 1 for all sufficiently small t > 0, hence
N0 (t) = R(t)2 − 1 ∈ (D − 2, D − 1) with N0 (t) ↓ D − 2 as t ↓ 0+ . Evaluating (26) along u = eD−1
gives
2d2
2(1 − t2 )
t↓0+
Smax (d, b) ≥ S(d, b; eD−1 ) =
=
−−−→ +∞,
R(t) t
(D − 1)R(t) t
whereas SAM (D, N0 (t)) → SAM (D, D − 2) < ∞ by Theorem 1(c). By part (a), for every sufficiently
small t > 0 and then sufficiently small ε > 0, the fixed-slice perturbed state (25) satisfies NA|BC =
AM (N
N0 (t) > D − 2 and NA|C > NA|C
A|B ; N0 (t)). The explicit upper-regime witnesses in Table 2
are certified in directed rational-interval arithmetic by verify/verify_zero_float.py.
Remark 4 (Two-block numerical crossover estimates in (D − 2, D − 1)). To explore numerically how
far into (D − 2, D − 1) two-block spectral symmetry breaking persists, define for N0 ∈ (D − 2, D − 1)
3
2
the admissible (k = D − 2, m = 1)
√ two-block base set A2 (D, N0 ) := {(d, b, t) ∈ R>0 : d + (D −
2
2
2)b + t = 1, d + (D − 2)b + t = N0 + 1} and the two-block spectral supremum
(2)
Smax
(D, N0 ) :=

sup

Smax d, (b, . . . , b, t) .


(d,b,t)∈A2 (D,N0 )

By symmetry across the D − 2 equal modes, Smax (d, (b, . . . , b, t)) equals the principal eigenvalue of
1
R

(Dp
− 3)b + 2d2 /b
(D − 2)bt

p

!

(D − 2)bt
.
2d2 /t

Numerical 60-digit optimization in verify/hp_check.py (reported in the rightmost column of
(2)
Table 2 and Figure 2) indicates that Smax (D, N0 ) > SAM (D, N0 ) persists up to an empirical
(2)
two-block crossover N∗ (D) ∈ (D − 2, D − 1) (a continuous pitchfork at the symmetric point
t = b0 for D = 3, and an interior asymmetric peak t < b0 for D ∈ {4, 5, 6, 10}). These crossover
values are numerical estimates on A2 (D, N0 ) rather than proved global phase boundaries.

5

Exact Θ(D−1/2 ) Asymptotics and Exact Generalized-W Maxima

Allen and Meyer [1] approximated the negativities of (2) by (NA|C , NA|B , NA|BC )T = D2 (a2 , b2 , a2 +
b2 )T + O(D), concluding that in the large-D limit the monogamy constraint simplifies to NA|BC ≥
NA|B + NA|C up to O(1/D) corrections. Because normalization forces a2 + b2 = (1 − d2 )/(D − 1) =
√
O(1/D), the√leading term is actually O(D) rather than O(D2 ), and the subleading term 2(D−1)d s
scales as Θ( D) whenever d = Θ(1). To make the asymptotics completely precise, we distinguish
the raw excess E := NA|B + NA|C − NA|BC , the dimension-normalized excess E/(D − 1), and the
relative excess E/NA|BC .
12


Table 2: Upper-regime (N0 > D−2) symmetry-breaking violations (Theorem 3). Columns 2 to 8 are
exact rational-interval certified witnesses from verify/verify_zero_float.py (k = D − 2, m = 1;
Ratio ≥ is a strict directed lower bound). The rightmost column reports the numerical two-block
(2)
spectral crossover estimate N∗ (D) on A2 (D, N0 ) from verify/hp_check.py (Remark 4).
α2

NA|BC

NA|C

AM
NA|C

3
1/4
1/50
1/10000
4 11/50 1/100
1/20000
5
9/50 1/200
1/40000
10 21/200 1/1000 1/1000000

1.238364
2.168112
3.073122
8.136604

0.00630513
0.00449103
0.00339628
0.00027906

0.00415784
0.00255396
0.00175259
0.00014729

b2

(2) (D, N )/S (D, N )
Two-block slope ratio Smax
0 AM
0

D

β2

(2)

Ratio ≥ N∗ (D) (num.)
1.5164×
1.7584×
1.9378×
1.8946×

1.871543
2.745217
3.643436
8.367871

Two-block boundary-slope advantage beyond N0 = D − 2
D=3
D=4
D=5
D = 10
Symmetric Allen-Meyer slope ( = 1)

101

100

0.0

0.1

0.2

0.3

0.4

0.5

0.6

0.7

Slice offset N0 − (D − 2) in upper regime (D − 2, D − 1)

0.8

(2)

Figure 2: Two-block boundary-slope advantage Smax (D, N0 )/SAM (D, N0 ) in the upper regime
N0 ∈ (D − 2, D − 1) (Theorem 3 and Remark 4). As N0 ↓ D − 2, the ratio diverges to +∞
analytically for every D ≥ 3; numerical optimization on A2 (D, N0 ) tracks the advantage up to
(2)
N∗ (D) (Table 2).
Theorem 5 (Exact Θ(D−1/2 ) Rate and Exact Generalized-W Monogamy Maxima). Let D ≥ 2,
and set E := NA|B + NA|C − NA|BC .
convergence):
(a) Exact Θ(D−1/2 ) boundary-layer excess (refuting uniform O(1/D)
√
1
Inside the symmetric Allen-Meyer family (2) (c = 0), setting d = 1/ 2 and a = b = 2√D−1
√
yields macroscopic entanglement NA|BC = D−2
2 + D − 1 together with the exact raw excess
√
√
√
√
8D − 7 − 2 D − 1 − 1
1
= ( 2 − 1) D − 1 − + O(D−1/2 ).
(28)
E=
2
2
√

2−1
E
Consequently, both the dimension-normalized excess D−1
= √D−1
+ O(D−1 ) and the macro√

2−1)
scopic relative excess N E = 2(√D−1
+ O(D−1 ) obey exact Θ(D−1/2 ) asymptotic decay
A|BC
as D → ∞, refuting any uniform O(1/D) bound on E/(D − 1) (or on E/NA|BC across
macroscopic slices NA|BC = Θ(D)) even inside RAM (D).

(b) Asymptotically sharp universal excess bound across the full generalized-W class:
For every state |Ψ(d, a, b)⟩ in the (2D − 1)-amplitude asymmetric generalized-W class (21),
p
√
√
√
√
E ≤ 2( 2 − 1) d 1 − d2 D − 1 ≤ ( 2 − 1) D − 1,
(29)
√

2−1
E
so supgen-W (D) D−1
= √D−1
+ O(D−1 ), matching (28) to the asymptotically sharp leading
√
constant 2 − 1.

13


(c) Exact finite-D maximum of NA|B + NA|C across generalized-W and Allen-Meyer:
For every D ≥ 2, the maximum pairwise negativity sum over the full (2D − 1)-amplitude
generalized-W class (21) coincides identically with the maximum over the symmetric AllenMeyer region RAM (D) and equals
D−1
7
p
< D− .
8
gen-W (D)
RAM (D)
4D + 3 + 4 D(D + 2)
(30)
15
In particular, maxgen-W (D) (NA|B + NA|C ) = D − 78 − 64D
+ O(D−2 ) ↑ D − 78 as D → ∞.
max

NA|B +NA|C = max

NA|B +NA|C = (D−1)+


1
Proof. Part (a). Substituting d2 = 1/2 and a2 = b2 = s/2 = 4(D−1)
into (3) and (7) gives
√
√
√

D−2
D−2
1
2
2
NA|BC = 2 + D − 1 and NA|B +NA|C = 2 +(D−1) s + 8sd −s = D−2
2 + 2 ( 8D − 7−1)
(equal to 0 at D = 2 and strictly positive for all D ≥ 3). Subtracting NA|BC yields (28). Note
√
that along fixed-bulk sequences d = c0 / D (c0 ≥ 1 fixed, D ≥ c20 ) one obtains E = O(1) and
E/(D−1) = O(1/D)
√ a = 0 or b = 0 one has E ≡ 0), whereas along embedded three-qubit
√(and along
states (a1 = b1 = t/ 2, d = 1 − t2 , other amplitudes 0) the relative ratio (NA|B +NA|C )/NA|BC →
√
2 as t ↓ 0 independently of D. Thus uniform large-D convergence to linear monogamy is naturally
governed by the dimension-normalized excess E/(D − 1) (which vanishes uniformly as Θ(D−1/2 )
by parts (a) and (b)) or by macroscopic slices NA|BC = Θ(D).

Part (b). Let tj :=
d+

P

j tj

2

a2j + b2j ≥ 0 for j = 1, . . . , D − 1, so d2 +

P

2

D−1
X

2

−1=

NA|B + NA|C =

q

j tj

aj

−

j=1 tj = 1 and NA|BC =
P
2
j tj + 2d
j tj . Summing (23) and (24) gives

PD−1 2

P

+

D−1
X

j=1

bj

2

−

j=1

D−1
X

t2j +

j=1

D−1
X q

b4j + 4d2 a2j +

q


a4j + 4d2 b2j − t2j . (31)

j=1

First, by the Euclidean triangle (Minkowski) inequality in R2 applied to (aj , bj )T (pairwise core
formalized in Lean 4 as thm4b_minkowski_core),
D−1
X

aj

2

+

D−1
X

j=1

bj

2

=

j=1

D−1
X
j=1

aj
bj

! 2

≤

D−1
X

tj

2

(32)

.

j=1

2

q

Second, for each j with sj = t2j = a2j + b2j > 0, consider gj (x) := (sj − x)2 + 4d2 x on x ∈ [0, sj ].
When d = 0, gj (x) = sj − x is affine on [0, sj ] and gj (a2j ) + gj (b2j ) = sj = t2j . When d > 0,
gj′′ (x) =

4d2 (sj − d2 )
(sj − x)2 + 4d2 x

3/2 .

If tj ≤ d (sj ≤ d2 ), then gj′′ ≤ 0 so gj is concave and gj (a2j ) + gj (b2j ) ≤ 2gj (sj /2) =

q

t4j + 8d2 t2j .

If tj > d (sj > d2 ), then gj′′ > 0 so gj is convex and gj (a2j ) + gj (b2j ) ≤ gj (0) + gj (sj ) = t2j + 2dtj
(which also holds at d = 0). Defining
ϕ1 (d, t), 0 ≤ t ≤ d,
2dt,
t > d,

(33)

ϕ1 (d, tj ) − 2dtj .

(34)

(

ϕ1 (d, t) :=

p

t4 + 8d2 t2 − t

2

(0 ≤ t ≤ d),

ϕ(d, t) :=

we obtain from (31) and (32) the master inequality
NA|B + NA|C ≤

D−1
X
j=1

tj

2

−

D−1
X
j=1

t2j +

D−1
X

ϕ(d, tj ) = NA|BC +

X


j: tj ≤d

j=1

√
√
√
√
2
2
2
2
2 implies
For all t, d ≥ 0, (2 2 d +
t2√+ 8d2 −
t ≤ 2 2 d,
√
√ t) = 8d + 4 2 dt + t ≥ t + 8d P
hence ϕ1 (d, t) − 2dt ≤ 2( 2 − 1)dt. Applying Cauchy-Schwarz D−1
D − 1 1 − d2 and
j=1 tj ≤
√
2d 1 − d2 ≤ 1 yields (29).
14


Part (c). Let n := D − 1 ≥ 1. Applying Cauchy-Schwarz
NA|B + NA|C ≤

Pn

j=1 tj

n
X


2

≤n

2
j=1 tj to (34) yields

Pn

(n − 1)t2j + ϕ(d, tj ) .

(35)


j=1

Define nonnegative weights pj := t2j + d2 /n (1 ≤ j ≤ n), which satisfy nj=1 pj = nj=1 t2j + d2 = 1.
For any index j with tj = 0, the summand in (35) is 0 ≤ npj . For any index j with tj > 0, set
rj := d/tj ≥ 0 and form the ratio Qn (rj ) := (n − 1)t2j + ϕ(d, tj ) /pj :
P

P

• If rj < 1 (tj > d), then ϕ(d, tj ) = 2dtj and
Qn (rj ) =

n(n − 1 + 2rj )
n(rj − 1)2
=
n
−
≤ n.
n + rj2
n + rj2
q

• If rj ≥ 1 (tj ≤ d), then ϕ(d, tj ) = t2j ( 1 + 8rj2 − 1) and setting w :=

q

1 + 8rj2 ∈ [3, ∞) (so

rj2 = (w2 − 1)/8) gives
Qn (rj ) =

8n(n − 2 + w)
n(n − 2 + w)
=: hn (w).
=
2
n + (w − 1)/8
8n − 1 + w2

Differentiating hn (w) gives
8n w
h′n (w) = −

2 + 2(n − 2)w − (8n − 1)


(8n − 1 + w2 )2

,

whose
unique positive root is w∗ = 2 − n + (n + 1)(n + 3) = 3 − D + D(D + 2) > 3 (since
p
D(D + 2) > D). Hence hn increases strictly on [3, w∗ ] and decreases strictly on [w∗ , ∞),
2 = 2w 2 + 2(n − 2)w = 2w (n − 2 + w )
attaining its unique maximum at wp
∗ . Using 8n− 1 + w∗ p
∗
∗p
∗
∗

and the algebraic identity D+1+ D(D + 2) 3−D+ D(D + 2) = 4D+3+4 D(D + 2),
we obtain
p

hn (w∗ ) =

p

D−1
4n
4(D − 1)
p
p
= (D − 1) +
> n = D − 1.
=
w∗
3 − D + D(D + 2)
4D + 3 + 4 D(D + 2)

Because nj=1 pj = 1, taking the weighted sum in (35) proves NA|B + NA|C ≤ hn (w∗ ) across
the entire generalized-W class
√ (21). Equality
p holds identically at the symmetric c = 0 AllenMeyer point aj = bj = t/ 2 with d/t = (w∗2 − 1)/8 > 1 (which lies on the upper branch
d > t), and by Theorem 1(b) no c > 0 or lower-branch point in RAM (D) can exceed the c = 0
upper-branch envelope. Therefore both maxima in (30) coincide
p and equal hn (w∗ ). Finally, since
2
D(D + 2) > (D + 1/2) for all D ≥ 2, we have 4D + 3 + 4 D(D + 2) > 8D + 5 > 8(D − 1),
D−1
√
so
< 18 , establishing the strict ceiling < D − 7/8 and the asymptotic expansion
P

4D+3+4

D(D+2)

15
D − 78 − 64D
+ O(D−2 ). (An independent concavity-discriminant and three-square SOS proof of
the strict ceiling < D − 7/8, including the concavity certificate (64d4 + 16d2 t2 + t4 )2 − (12d2 +
t2 )2 t2 (t2 + 8d2 ) = 4096d8 + 896d6 t2 + 48d4 t4 > 0, is additionally formalized over Z in Lean 4.)

6

2

Isotropic Purifications in CD ⊗ CD ⊗ CD and Comparison with
Generalized-W Ceilings

2
2
2
Whereas Lyu’s proof of the He-Vidal quadratic monogamy inequality NA|B
+ NA|C
≤ NA|BC
[2]
holds independently of the auxiliary dimensions dB , dC , we now derive exact closed-form negativities
2
for canonical purifications of D × D isotropic states in CD ⊗ CD ⊗ CD and compare their pairwise

15


√
1
Table 3: Exact boundary-layer linear-monogamy excess at d = 1/ 2, a = b = 2√D−1
(Theorem 5(a)), certified by verify/verify_zero_float.py. Both E/(D − 1) and E/NA|BC obey exact
√
√
Θ(D−1/2 ) asymptotic decay rather than O(1/D), with E/ D − 1 ↑ 2 − 1 ≈ 0.414214.
D

NA|BC

Raw excess E

√
E/ D − 1

E/(D − 1)

E/NA|BC

3
4
5
10
50
200
1000

1.914214
2.732051
3.500000
7.000000
31.000000
113.106736
530.606961

0.147339
0.267949
0.372281
0.772002
2.412114
5.349466
12.594828

0.104185
0.154701
0.186141
0.257334
0.344588
0.379214
0.398483

0.073670
0.089316
0.093070
0.085778
0.049227
0.026882
0.012607

0.076971
0.098076
0.106366
0.110286
0.077810
0.047296
0.023737

negativity sum against the full 2 × 2 × 2 achievable ceiling (at D = 2) and against the exact
generalized-W / Allen-Meyer maxima of Theorem 5(c) (for all D ≥ 2).
For any D ≥ 2 and F ∈ [1/D, 1], set q := (1 − F )/(D2 − 1) and consider the D × D isotropic
state
+
+
+ 
+
+
ρAB (F ) = F |Φ+
D ⟩⟨ΦD | + q ID2 − |ΦD ⟩⟨ΦD | = (F − q)|ΦD ⟩⟨ΦD | + q ID2 .
2
Its canonical purification on HA ⊗ HB ⊗ (HC1 ⊗ HC2 ) ∼
= CD ⊗ CD ⊗ CD is
√
√
+
+
+
|Ψiso (D, F )⟩ := α0 |Φ+
α0 := F − q,
D ⟩AB |ΦD ⟩C1 C2 + β0 |ΦD ⟩AC1 |ΦD ⟩BC2 ,

√
β0 := D q.
(36)

Theorem 6 (Exact Isotropic Purification Negativities and All-D Separation). Let D ≥ 2 and
F ∈ [1/D, 1] with q = (1 − F )/(D2 − 1).
(a) Exact three-term operator decomposition and closed-form negativities: The pu2
rification |Ψiso (D, F )⟩ on CD ⊗ CD ⊗ CD satisfies ρA = ID /D (hence NA|BC = D − 1),
NA|B = DF − 1, and
NA|C = D(D − 2)(D + 1)q +

q

1 + 2D2 q − D2 (3D2 − 4)q 2 − (1 − D2 q).

(37)

2 ⊗ C2 ⊗ C4 : At D = 2,
(b) Breakdown of the full 2 × 2 × 2 Allen-Meyer bound in C√
NA|B + NA|C attains its unique maximum on [1/2, 1] at F∗ = (5 + 3)/8 ≈ 0.841506, giving
√
√
3 3−1
8 2−4
NA|BC = 1,
NA|B +NA|C =
≈ 1.0490381057 >
≈ 1.0448154999, (38)
4
7

strictly exceeding both the 2 × 2 × 2 maximally entangled slice bound NA|B + NA|C ≤ 1 and
√
the full 2 × 2 × 2 achievable global maximum (8 2 − 4)/7 [1].
(c) Exact all-D ≥ 2 maximum and separation from generalized-W ceilings: For every
D2 −1√
D ≥ 2, NA|B + NA|C attains its unique global maximum on [1/D, 1] at F∗ = 1 − D(3D+2
,
3)
equal to
max

NA|B + NA|C = (D − 1) +


F ∈[1/D,1]


D−1
√ > max NA|B + NA|C . (39)
(3 + 2 3)D + 4 + 2 3 gen-W (D)

√

Moreover, at F = 2/3 the isotropic sum strictly exceeds the universal generalized-W ceiling
D − 7/8 for all D ≥ 11, and obeys the exact asymptotic limit
2
1
NA|B + NA|C − (D − 1) = √ − 1 ≈ 0.1547005384 > = 0.125,
D→∞ F ∈[1/D,1]
8
3
"

lim

#

max


attained at F → 2/3.
16

(40)


√
p
PD−1
√
√
+
Proof. Part (a). Applying ρAB (F ) = ( F − q)|Φ+
i,j=0 |ij⟩AB |ij⟩C1 C2
D ⟩⟨ΦD | + q IAB to
produces (36), so TrC1 C2 |Ψiso ⟩⟨Ψiso | = ρAB (F ), ρA = ρB = ID /D, and NA|BC = D−1. The partial
transpose ρAB (F )TA = FD−q F + qID2 has eigenvalue q + FD−q > 0 on Sym2 (CD ) and nonpositive
eigenvalue
1−F
−F
F −q
(D + 1)q − F
DF − 1
q−
=
= D−1
=−
≤0
D
D
D
D(D − 1)
DF −1
(zero at F = 1/D) on Λ2 (CD ) (dimension D(D −1)/2), giving NA|B = 2· D(D−1)
= DF −1.
· D(D−1)
2
Now trace out B from |Ψiso ⟩⟨Ψiso | and apply TA . Define the 2D unit vectors in HA ⊗HC1 ⊗HC2 :

X
1 D−1
|vi ⟩ := √
|i, k, k⟩,
D k=0

X
1 D−1
|ui ⟩ := (FAC1 ⊗ IC2 )|vi ⟩ = √
|k, i, k⟩
D k=0

(0 ≤ i ≤ D − 1).

1
Direct contraction gives ⟨vi |vj ⟩ = δij , ⟨ui |uj ⟩ = δij , ⟨vi |uj ⟩ = D
δij , and the exact three-term
operator identity
A
ρTAC
=

X
X

α02 D−1
α0 β0 D−1
|vi ⟩⟨vi | +
|vi ⟩⟨ui | + |ui ⟩⟨vi | + q (FAC1 ⊗ IC2 ).
D i=0
D i=0

(41)

The D two-dimensional subspaces Wi := span{|vi ⟩, |ui ⟩} are pairwise orthogonal and each is
A
invariant under both FAC1 ⊗ IC2 (which swaps |vi ⟩ ↔ |ui ⟩) and ρTAC
, carrying identical 2 × 2
LD−1
⊥
⊥
restrictions with eigenvalues λ+ ≥ λ− . On W := ( i=0 Wi ) , the first two terms of (41) vanish
A
identically, so ρTAC
|W ⊥ = q(FAC1 ⊗ IC2 )|W ⊥ . Since Wi = span{|vi ⟩ + |ui ⟩} ⊕ span{|vi ⟩ − |ui ⟩}
contributes one symmetric and one antisymmetric vector per i, the complement W ⊥ carries
blockwise eigenvalues (which merge to 0 at F = 1, q = 0):
2

• +q on Sym2 (AC1 ) ⊗ C2 ∩ W ⊥ , of dimension D (D+1)
− D = D(D−1)(D+2)
;
2
2


2

• −q on Λ2 (AC1 ) ⊗ C2 ∩ W ⊥ , of dimension D (D−1)
− D = D(D−2)(D+1)
.
2
2


A
A 2
Using Tr(ρTAC
) = 1 and Tr (ρTAC
) = Tr(ρ2AC ) = Tr(ρ2B ) = 1/D determines λ+ , λ− (each of
multiplicity D):


1
− Dq,
D
1
1
D(λ2+ + λ2− ) + D(D2 − 2)q 2 =
=⇒ λ2+ + λ2− = 2 − (D2 − 2)q 2 .
D
D
D(λ+ + λ− ) + D2 q = 1 =⇒ λ+ + λ− =

Hence (λ+ − λ− )2 = 2(λ2+ + λ2− ) − (λ+ + λ− )2 = D12 + 2q − (3D2 − 4)q 2 , and the product identity
λ+ λ− = −q(1 − (D2 − 1)q) = −qF ≤ 0 (formalized in Lean 4 as thm5_isotropic_det_eq)
guarantees λ− ≤ 0 ≤ λ+ for all F ∈ [0, 1]. Summing twice the magnitudes of all nonpositive
eigenvalues gives NA|C = 2D(−λ− ) + D(D − 2)(D + 1)q, proving (37).
√

3√
Part (b). Specializing part (c) below to D = 2 gives F∗ = 1 − 2(6+2
= 5+8 3 and NA|B +
3)
√

√

1√
NA|C = 1 + 10+6
= 3 43−1 , while Theorem 5(c) at D = 2 gives 8 72−4 . The strict separation
3√
√
√
√
√
(3 3 − 1)/4 > (8 2 − 4)/7 reduces to 21 3 + 9 > 32 2, then 378 3 > 644, and finally
3782 · 3 = 428652 > 414736 = 6442 (thm5_d2_beats_am2_cert; the rational witness F = 21/25
already yields NA|B + NA|C ≈ 1.049034 > 1.044816 in verify_zero_float.py). Since RAM (2) is
the entire achievable set in C2 ⊗ C2 ⊗ C2 [1], this proves a strict enlargement from C2 ⊗ C2 ⊗ C2
to C2 ⊗ C2 ⊗ C4 .


)
1
Part (c). Setting y := Dq = D(1−F
∈ 0, D+1
and using DF − 1 + D(D − 2)(D + 1)q − (1 −
D2 −1
D2 q) = (D − 1) − 1 − y, (37) simplifies identically to

NA|B + NA|C − (D − 1) =

q

1 + 2Dy − (3D2 − 4)y 2 − 1 − y =: ψD (y).
17


1
Because 1 + 2Dy − (3D2 − 4)y 2 > 0 on 0, D+1
and its second derivative is −2(3D2 − 4) < 0, ψD is
p


1
′ (y) = 0 gives D − (3D 2 − 4)y =
strictly concave on 0, D+1
. Setting ψD
1 + 2Dy − (3D2 − 4)y 2 ,
which squares to

(D2 − 1) 3(3D2 − 4)y 2 − 6Dy + 1 = 0.


Its unique root satisfying D − (3D2 − 4)y > 0 is
√

3D − 2 3
1 
1
√
∈
0,
,
y∗ =
=
3(3D2 − 4)
D+1
3D + 2 3
2

D −1√
giving F∗ = 1 − D(3D+2
. At y = y∗ , the radicand is a perfect square:
3)

1 + 2Dy∗ − (3D

2

√
3D + 16
√
=
(3D + 2 3)2

12D
− 4)y∗2 =

2 + 16

!2
√
2 3D + 4
√
,
3D + 2 3

√

3+1
√
and subtracting 1 + y∗ = 3D+2
yields
3D+2 3

√
(2 3 − 3)(D − 1)
D−1
√
√
√ ,
ψD (y∗ ) =
=
3D + 2 3
(3 + 2 3)D + 4 + 2 3
proving the closed-form equality in (39). To prove strict separation from the exact generalized-W
maximum (30) for every D ≥ 2, comparepdenominators: since 4D(D + 2) − (2D + 1)2 = 4D − 1 > 0
(thm5_allD_sqrt_lower_sq), we have D(D + 2) > D + 1/2, so
q
√
√
4D + 3 + 4 D(D + 2) > 8D + 5 > (3 + 2 3)D + 4 + 2 3

(∀D ≥ 2),

√
√
√
because
the
last
inequality
is
(5
−
2
3)D
>
2
3
−
1,
which
holds
at
D
=
2
via
10
−
4
3 >
√
2
2 3 − 1 ⇐⇒ 11 = 121 > 108 = 36 · 3 (thm5_allD_denom_const_cert) and hence for all D ≥ 2.
(Note that for D ≥ 3, this establishes strict separation between the isotropic purification family in
2
CD ⊗ CD ⊗ CD and the generalized-W / Allen-Meyer classes in CD ⊗ CD ⊗ CD , rather than over
all unrestricted pure states in CD ⊗ CD ⊗ CD .)
Next, at F = 2/3 (q = 3(D12 −1) ), collecting the rational terms of NA|B + NA|C − (D − 7/8)
2

4

2

+8D−27
−20D +9
gives L(D) = − 27D
< 0, while the radical argument is R∗ (D) = 12D
. Comparing
24(D2 −1)
9(D2 −1)2
2
R∗ (D) with L(D) yields the exact identity (formalized universally for all D ≥ 11 in Lean 4 as
thm5_f23_beats_genW_all_D11)

R∗ (D) − L(D)2 =

13D2 − 144D + 51
13(D − 11)2 + 142(D − 11) + 40
=
>0
192(D2 − 1)
192(D2 − 1)

(∀D ≥ 11),

proving NA|B + NA|C > D − 7/8 at F = 2/3 for all D ≥ 11. Finally, taking D → ∞ in (39)
immediately gives (40), since 3+21√3 = √23 − 1 > 18 (verified by 162 = 256 > 243 = 92 · 3,
thm5_asymptotic_beats_genW_cert), with F∗ → 2/3. (Writing x := 1 − F ∈ [0, 1 − 1/D], the


2
∈ 0, D21−1
radicand difference 1 + 2Dy − (3D2 − 4)y 2 − (1 + 2x − 3x2 ) = 2x(1−x)
+ x
D2 −1 √ (D2 −1)2
p
√
implies uniform O(D−1 ) convergence across all x ∈ [0, 1 − 1/D] via | a − b| ≤ |a − b|.)

7

Conclusion

We have resolved both higher-dimensional conjectures of the Allen-Meyer achievable-negativity
framework [1] across all local dimensions D ≥ 2 through self-contained analytic proofs. Theorem 1
gives the complete constant-NA|BC slice characterization of RAM (D), establishing the c = 0 upperbranch parametrization, interior exclusivity, and finite boundary-slope magnitude SAM (D, N0 ).
18


Table 4: Comparison of exact maximum pairwise negativity excess max(NA|B + NA|C ) − (D − 1)
between the generalized-W / Allen-Meyer class in CD ⊗ CD ⊗ CD (Theorem 5(c), bounded strictly
2
by 1/8 = 0.125)√
and canonical isotropic purifications |Ψiso (D, F )⟩ ∈ CD ⊗ CD ⊗ CD (Theorem 6(c),
approaching 2/ 3 − 1 ≈ 0.154701). Columns 2 to 5 are 60-digit mpmath evaluations of the exact
closed forms (30) and (39) from verify/hp_check.py; columns 6 to 7 are rational-fidelity directed
lower bounds from verify/verify_zero_float.py.
D

gen-W /AM −(D−1) F∗ (opt.)

2
3
4
5
10
50
200
1000

+0.044815
+0.065591
+0.077728
+0.085719
+0.103665
+0.120405
+0.123834
+0.124766

Iso max −(D−1) Gap (Iso − AM)

0.841506
0.786052
0.757503
0.740036
0.704161
0.674321
0.668588
0.667051

+0.049038
+0.074470
+0.090035
+0.100541
+0.124818
+0.148184
+0.153043
+0.154368

+0.004223
+0.008879
+0.012306
+0.014823
+0.021152
+0.027780
+0.029209
+0.029602

(a) Exact Θ(√ D ) excess refuting O(1/D) rate

21/25
4/5
3/4
3/4
2/3
2/3
2/3
2/3

+0.04903417
+0.07418449
+0.08995677
+0.10040679
+0.12297771
+0.14810821
+0.15303864
+0.15436739

(b) Isotropic (D × D × D 2) vs generalized-W (D × D × D)
0.16

max(A|B + A|C) − (D − 1)

(A|B + A|C − A|BC)/√ D − 1

0.4

0.14

0.3

Boundary layer (d = 1/√ 2 )
Fixed-bulk scaling (d = 2/√ D , D ≥ 5)
Sharp universal ceiling √ 2 − 1

0.2
0.1
0.0

Cert. F ∈ Q Cert. Iso −(D−1) ≥

0.12
0.10
0.08

Isotropic purification (D × D × D 2)
Allen-Meyer / generalized-W (D × D × D)
2/√ 3 − 1 ≈ 0.154701
Generalized-W ceiling 1/8 = 0.125

0.06
0.04

101

102

Local Hilbert-space dimension D

103

101

102

Local Hilbert-space dimension D

103

Figure 3: Large-dimension asymptotics and isotropic-vs-generalized-W
comparison (Theorems
√5
√
and 6). (a) Raw linear-monogamy excess scaled by 1/ D − 1 √
along the boundary layer d = 1/ 2,
converging to the asymptotically
sharp generalized-W ceiling 2 − 1 ≈ 0.414214, contrasted with
√
fixed-bulk scaling d = 2/ D (D ≥ 5). (b) Exact maximum excess max(NA|B + NA|C ) − (D − 1)
comparing the generalized-W / Allen-Meyer class in CD ⊗ CD ⊗√CD (strictly bounded by 1/8)
2
against isotropic purifications in CD ⊗ CD ⊗ CD (approaching 2/ 3 − 1 ≈ 0.154701).
Theorem 2 unconditionally disproves the achievable-set conjecture in every dimension D ≥ 3 by
breaking SD−1 mode symmetry: our two-block four-amplitude family drives both the unsquared
AM to +∞ on every slice N ∈ (0, D − 2], and an
boundary slope and the violation ratio NA|C /NA|C
0
explicit balanced-split
sequence proves a dimension-persistent Θ(1) absolute violation converging
√
√
to (845 + 30 13 − 540 3)/3600 ≈ 0.004961. Theorem 3 establishes the exact fixed-slice spectral
boundary-slope law on the full (2D − 1)-amplitude generalized-W class and proves analytically
that strict violations extend into the upper regime N0 > D − 2 for every D ≥ 3. Theorem 5 refutes
any uniform O(1/D) bound
on the dimension-normalized excess (and on the macroscopic relative
√
−1/2
excess) via the d = 1/ 2 boundary layer (exhibiting exact
√ Θ(D √ ) asymptotic decay), proves
the matching asymptotically sharp upper bound
p E ≤ ( 2− 1) D − 1, and derives the exact
finite-D maximum (D − 1) + (D − 1)/ 4D + 3 + 4 D(D + 2) < D − 7/8 shared identically by the
generalized-W and Allen-Meyer classes. Finally, Theorem 6 derives the exact finite-D maximum
2
for canonical isotropic purifications in CD ⊗ CD ⊗ CD , demonstrating strict violation of the full
2 × 2 × 2 achievable bound at D = 2 and strict separation above the generalized-W / Allen-Meyer
maximum for every D ≥ 2 (and above D − 7/8 for all D ≥ 11).
19


A

Reproducibility, Verification Architecture, and Exact Scope
Separation

All five theorems in this paper are proved analytically in the main text without logical dependence
on software. To provide independent computational cross-checks and machine-checked verification of
selected algebraic cores and rational witnesses, all verification scripts, manifests, figures, and Lean 4
sources are publicly archived under the MIT license at https://github.com/lluiseriksson/
allen-meyer-negativity-resolution. Table 5 delineates the exact scope and limitations of
each auxiliary verification layer.
Conventions. The AST audit tuple (0, 0, 0) checked by tests/test_all.py on verify/verify_
zero_float.py denotes zero floating-point literals, zero calls to float or complex or floatingpoint math functions, and zero imports of floating-point numerical libraries (numpy, scipy, mpmath,
decimal, cmath, statistics). In the Lean 4 layer, polynomial identities and positivity inequalities
over R are homogenized over Z by clearing common denominators q =
̸ 0; passing from Z to Q
divides by the corresponding positive even power of q, and passing to R follows from polynomial
continuity and density of Q in R. Real-analytic square roots, partial-transpose spectra, and interval
bisections are checked in the Python layers rather than Lean 4.
Table 5: Exact verification coverage across the four auxiliary verification layers of the companion
repository https://github.com/lluiseriksson/allen-meyer-negativity-resolution.
Layer / Script

Arithmetic / Engine

Exact Scope Verified

verify/
verify_zero_float.py

Pure int, isqrt,
Fraction; AST
(0, 0, 0)

Exact Q identities of Thm. 1; directed-rounding
rational-interval certifications of all Table 1 (Panels A and B),
Table 2 (Cols. 2 to 8), Table 3, and Table 4 (Cols. 6 to 7)
entries, plus the analytic Θ(1) limit (20); quadratic
discriminant for D ∈ [2, 500]; SOS identity; exact rational
separation for D ∈ {2, . . . , 10} and F = 2/3 exceeding
D − 7/8 for D ≥ 11.

verify/hp_check.py

60-digit mpmath +
numpy dense
eigvalsh

Independent 60-digit recomputation of Table 1 witnesses and
the analytic balanced-split sequence (20) across all integers
D ∈ [5, 100]; direct dense D2 × D2 partial-transpose
cross-check of Thm. 2(a) for D ∈ {3, 4, 5, 6} (max error
2.22 × 10−16 ); direct dense D3 × D3 cross-check of Thm. 6(a)
for D ∈ {2, 3, 4} (max error 4.44 × 10−16 ); Table 2 numerical
(2)
two-block estimates N∗ (D); Table 4 (Cols. 2 to 5) 60-digit
evaluations of (30) and (39).

tests/test_all.py

pytest -W error

AST (0, 0, 0) audit of verify_zero_float.py; execution of
all verifiers; adversarial negative controls (150 Haar-random
3-qubit states satisfying the 2 × 2 × 2 Allen-Meyer bound;
c > 0 upper-branch shrinkage and lower-branch
NA|B + NA|C ≤ N0 ; block-formula breakdown under
non-orthogonal perturbation); automated TeX-to-manifest cell
parity check via verify/check_tex_parity.py.

lean/AllenMeyer
Negativity/Core.lean

Lean 4.36.0
pure-Init, -Dwarning
AsError=true

21 machine-checked homogenized theorems over Int with zero
sorry/admit/native_decide and standard axioms
⊆ {propext, Quot.sound} (verified by AuditAxioms.lean):
Thm. 1 stationary polynomial (8) and identities (12), (13),
(14); Thm. 5(b) Minkowski core; Thm. 5(c) concavity
certificate (48d4 t4 ), universal all-D ≥ 2 quadratic positivity,
and 3-square SOS positivity; Thm. 6 determinant identity
λ+ λ− = −qF , integer separation certificates for D = 2,
all-D ≥ 2 denominators, F = 2/3 (D ≥ 11), and D → ∞.

20


Reproduction commands. Starting from the repository root, all verification layers and figures
reproduce deterministically via:
python verify/verify_zero_float.py
python verify/hp_check.py
python verify/check_tex_parity.py
python figures/make_figures.py
pytest -W error tests/test_all.py
cd lean && lake build && lake env lean AuditAxioms.lean

References
[1] G. W. Allen and D. A. Meyer, Polynomial Monogamy Relations for Entanglement Negativity,
Phys. Rev. Lett. 118, 080402 (2017); arXiv:1502.04807.
[2] L. Lyu, Quantum Negativity Is Monogamous, arXiv:2611.40361 (2026).
[3] H. He and G. Vidal, Disentangling theorem and monogamy for entanglement negativity, Phys.
Rev. A 91, 012339 (2015).
[4] V. Coffman, J. Kundu, and W. K. Wootters, Distributed entanglement, Phys. Rev. A 61,
052306 (2000).
[5] T. J. Osborne and F. Verstraete, General Monogamy Inequality for Bipartite Qubit Entanglement, Phys. Rev. Lett. 96, 220503 (2006).
[6] Y.-C. Ou and H. Fan, Monogamy inequality in terms of negativity for three-qubit states, Phys.
Rev. A 75, 062308 (2007).
[7] Y.-C. Ou, Violation of monogamy inequality for higher-dimensional objects, Phys. Rev. A 75,
034305 (2007).
[8] J. S. Kim, A. Das, and B. C. Sanders, Entanglement monogamy of multipartite higherdimensional quantum systems using convex-roof extended negativity, Phys. Rev. A 79, 012329
(2009).
[9] G. Vidal and R. F. Werner, Computable measure of entanglement, Phys. Rev. A 65, 032314
(2002).
[10] A. Acin, A. Andrianov, L. Costa, E. Jane, J. I. Latorre, and R. Tarrach, Generalized Schmidt
Decomposition and Classification of Three-Quantum-Bit States, Phys. Rev. Lett. 85, 1560
(2000).
[11] S. Rana, Negative eigenvalues of partial transposition of arbitrary bipartite states, Phys. Rev.
A 87, 054301 (2013).

21
