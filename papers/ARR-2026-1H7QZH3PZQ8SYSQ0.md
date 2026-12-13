# Constructive Quark Confinement, Four-Line Ginibre Domination, and All-Coupling Variational Free-Energy Enclosures for Symanzik-Improved (Luscher-Weisz, Iwasaki, and DBW2) Lattice Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1H7QZH3PZQ8SYSQ0/](https://airr.science/papers/ARR-2026-1H7QZH3PZQ8SYSQ0/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1H7QZH3PZQ8SYSQ0/ARR-2026-1H7QZH3PZQ8SYSQ0-v1.pdf](https://airr.science/papers/ARR-2026-1H7QZH3PZQ8SYSQ0/ARR-2026-1H7QZH3PZQ8SYSQ0-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1H7QZH3PZQ8SYSQ0` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills theory, Symanzik-improved action, Luscher-Weisz action, Iwasaki action, DBW2 action, Ginibre inequality, Weighted-Kraft area law, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.30/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24655135](https://doi.org/10.5281/zenodo.24655135) · **ARK:** [ark:/77985/a1arr20261h7qzh3pzq8sysq0.v1](https://n2t.net/ark:/77985/a1arr20261h7qzh3pzq8sysq0.v1)

## How to Cite

> Lluis Eriksson (2026). Constructive Quark Confinement, Four-Line Ginibre Domination, and All-Coupling Variational Free-Energy Enclosures for Symanzik-Improved (Luscher-Weisz, Iwasaki, and DBW2) Lattice Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-1H7QZH3PZQ8SYSQ0 (v1). https://airr.science/papers/ARR-2026-1H7QZH3PZQ8SYSQ0/ https://doi.org/10.5281/zenodo.24655135

```bibtex
@article{arr_2026_1h7qzh3pzq8sysq0,
  author  = {Lluis Eriksson},
  title   = {{Constructive Quark Confinement, Four-Line Ginibre Domination, and All-Coupling Variational Free-Energy Enclosures for Symanzik-Improved (Luscher-Weisz, Iwasaki, and DBW2) Lattice Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1H7QZH3PZQ8SYSQ0 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1H7QZH3PZQ8SYSQ0/},
  doi     = {10.5281/zenodo.24655135},
}
```

## Abstract

Symanzik-improved 1x1 plaquette plus 1x2 rectangle lattice gauge actions—including tree-level Luscher-Weisz (c_0 = 5/3, c_1 = -1/12), Iwasaki (c_0 = 3.648, c_1 = -0.331), and DBW2 (c_0 = 12.2688, c_1 = -1.4086)—carry a negative rectangle coupling beta_R = c_1 beta < 0 that breaks standard one-slice Osterwalder-Seiler reflection positivity. We establish three self-contained, cluster-expansion-free, reflection-positivity-free non-perturbative theorems in d >= 3 dimensions: (1) Four-line Ginibre Z_2 domination for arbitrary signed (beta_P, beta_R) in R^2 paired with a mixed (1x1, 1x2) prefix-free Weighted-Kraft queue-closure encoding certifying strictly positive SU(2) Wilson-loop area-law string tensions for LW, Iwasaki, and DBW2 in 3D and 4D; (2) All-coupling coupled-pair Peter-Weyl free-energy upper bounds (1/d) ln Z_pair(d beta_P / 2, d beta_R) paired with plaquette-ladder and axial-gauge Gibbs-Bogoliubov lower bounds for general SU(N); and (3) Exact equivalence between strict global stability of the coupled-pair exponent at (I_2, I_2) and the continuum normalization c_0 + 8 c_1 > 0, matching both beta_P + 2 beta_R and -(3/d) ln beta at all couplings, verified by 24 160-digit interval certificates and a zero-axiom Lean 4.36.0 kernel.

## Full Text

AIRR.SCIENCE · ARR-2026-1H7QZH3PZQ8SYSQ0 v1 [Mathematical Physics] 29 Nov 2026
CONSTRUCTIVE QUARK CONFINEMENT, FOUR-LINE GINIBRE
DOMINATION, AND ALL-COUPLING VARIATIONAL FREE-ENERGY
ENCLOSURES FOR SYMANZIK-IMPROVED (LÜSCHER–WEISZ, IWASAKI,
AND DBW2) LATTICE YANG–MILLS THEORY
LLUÍS ERIKSSON
Abstract. Symanzik-improved 1×1 plaquette plus 1×2 rectangle lattice gauge actions—including
the tree-level Lüscher–Weisz (c0 =
5
3, c1 = −1
12), Iwasaki (c0 = 3.648, c1 = −0.331), and DBW2
(c0 = 12.2688, c1 = −1.4086) actions used throughout modern lattice QCD—carry a negative rectan-
gle coupling βR = c1β < 0 that breaks standard one-slice Osterwalder–Seiler reflection positivity.
We establish three self-contained, cluster-expansion-free, reflection-positivity-free non-perturbative
theorems for d-dimensional (d ≥3) Symanzik lattice Yang–Mills theory:
(1) Four-line Ginibre Z2 domination and mixed (1 × 1, 1 × 2) Weighted-Kraft area law:
For
SU(2) and arbitrary signed couplings (βP , βR)
∈
R2, |⟨1
2 Tr WC⟩Sym,SU(2)(βP , βR)|
≤
⟨σC⟩Sym,Z2(|βP |, |βR|).
Encoding spanning tile surfaces S∗= SP ⊔SR (with exact link-
incidence degrees NP (d) = 2(d −1), NR(d) = 6(d −1) and homological area nP + 2nR ≥RT)
via a prefix-free Weighted-Kraft queue-closure code certifies a strictly positive Wilson-loop
string tension σSU(2)
Sym (βP , βR) ≥−ln max(tanh |βP |/ρ4
P ,
√
tanh |βR|/ρ6
R) > 0 for Lüscher–
Weisz, Iwasaki, and DBW2 in 3D and 4D.
(2) All-coupling coupled-pair Peter–Weyl upper bound and variational lower bounds: Using d-way
axial-gauge Hölder decomposition and even/odd pair Cauchy–Schwarz factorization, we prove
lim supL→∞f Sym
Td
L (SU(N), βP , βR) ≤1
d ln Zpair(SU(N); d
2βP , dβR) for all (βP , βR) ∈R2, paired
with exact plaquette-ladder and axial-gauge Gibbs–Bogoliubov lower bounds.
(3) Exact stability equivalence with continuum normalization c0 + 8c1
=
1 and one-loop
matching:
For SU(2), the integrand exponent E(W1, W2) of the coupled-pair integral
ZSU(2)
pair
(˜βP , ˜βR) = ∑∞
n=1 n2( 2
˜βP In(˜βP ))2( sgn( ˜βR)n−1
| ˜βR|
In(2|˜βR|)) attains its unique strict global
maximum at (I2, I2) precisely when c0 +8c1 > 0, matching both the classical energy βP +2βR
(with βR < 0) and the exact one-loop −3
d ln β scaling of the lower bound across all couplings
β > 0. Twenty-four 160-digit zero-quadrature mpmath.iv certificates and a standalone zero-
import, zero-axiom Lean 4.36.0 kernel (SymanzikConfinementCerts.lean) verify all bounds.
1. Introduction and Honest Scope
To suppress O(a2) discretization artifacts in lattice gauge theory [12, 10], Symanzik-improved
gauge actions augment the elementary 1 × 1 plaquette sum with planar 1 × 2 rectangular loops:
SSym(U; βP , βR) := βP
N
X
p∈P
Re Tr(Up) + βR
N
X
r∈R
Re Tr(Ur),
ZSym
Λ
(βP , βR) :=
Z
SU(N)|E(Λ)| eSSym(U;βP ,βR) dU,
(1)
where dU := Q
b∈E(Λ) dUb denotes the product normalized Haar measure on SU(N)|E(Λ)| (and
similarly for ZSym
Td
L
on the periodic torus), and where βP = c0β > 0 and βR = c1β ≤0 satisfy
the tree-level continuum normalization c0 + 8c1 = 1 (since each plaquette plane hosts two 1 × 2
rectangle orientations of area 2, contributing 2 × 22 = 8 to the F 2
µν coeﬀicient). Three landmark
actions dominate modern lattice Yang–Mills and QCD simulations:
Date: November 29, 2026.
Independent Researcher, Östersund, Sweden | https://airr.science/papers/ARR-2026-1H7QZH3PZQ8SYSQ0/


2
LLUÍS ERIKSSON
• Tree-level Symanzik / Lüscher–Weisz (LW) [6]: c0 = 5
3, c1 = −1
12;
• Iwasaki (RG-improved) [3, 4]: c0 = 3.648 = 456
125, c1 = −0.331 = −331
1000;
• DBW2 (Doubly Blocked Wilson 2) [11, 1]: c0 = 12.2688 = 7668
625 , c1 = −1.4086 = −7043
5000.
As proved by Lüscher and Weisz [5], the negative rectangle coupling βR < 0 breaks standard
one-slice Osterwalder–Seiler reflection positivity [8, 9], creating an obstacle for reflection-positivity-
based analytic bounds.
In this paper, we bypass reflection positivity and cluster expansions completely to prove three self-
contained non-perturbative theorems covering LW, Iwasaki, DBW2, and arbitrary (βP , βR) ∈R2:
• Constructive quark confinement for SU(2) Symanzik actions with βR < 0 (Section 2): Four-
line Ginibre domination [2, 7] bounds |⟨1
2 Tr WC⟩Sym,SU(2)(βP , βR)| by the ferromagnetic
Z2 expectation at (|βP |, |βR|), and a mixed (1 × 1, 1 × 2) prefix-free Weighted-Kraft queue-
closure encoding certifies strictly positive Wilson-loop area laws for LW, Iwasaki, and DBW2
in 3D and 4D.
• All-coupling coupled-pair Peter–Weyl upper bound and variational lower bounds (Section 3):
Axial-gauge d-way Hölder decomposition reduces the 1×1+1×2 action to independent 1D
nearest-neighbor plaquette chains, whose even/odd Cauchy–Schwarz factorization yields an
exact zero-quadrature upper bound 1
d ln Zpair( d
2βP , dβR) for all (βP , βR) ∈R2, paired with
plaquette-ladder and axial-gauge Gibbs–Bogoliubov lower bounds.
• Exact stability equivalence and O(1) all-coupling enclosure gap (Section 3–4): The strict
stability condition ˜βP > 4|˜βR| of Zpair is identically c0 + 8c1 > 0, ensuring that upper and
lower bounds match both βP +2βR (with βR < 0) and the exact one-loop −3
d ln β coeﬀicient
as β →∞(verified to 160 digits across 24 benchmarks and in zero-axiom Lean 4.36.0).
Remark 1.1 (Honest Scope and Non-Claims). All theorems hold for fixed-lattice (a = 1) Symanzik
lattice Yang–Mills theory. Theorems 3.1 and 3.2 hold at all couplings β > 0, whereas the con-
structive Wilson-loop area law in Theorem 2.1 holds for SU(2) in the small-β constructive region
(where FP , FR < 1 and α < 1, e.g. β ≤3.9 × 10−4 for 3D LW and β ≤6.5 × 10−5 for 4D LW), well
below the weak-coupling scaling window. This paper does not prove existence of a 4D continuum
limit or continuum mass gap and does not claim any resolution of the Clay Millennium Yang–Mills
Existence and Mass Gap Problem.
2. Four-Line Ginibre Domination and Mixed (1 × 1, 1 × 2) Weighted-Kraft Area Law
Fix d ≥3 and either the free-boundary hypercube ΛL−1 := {0, . . . , L −1}d (L ≥4) or the
periodic torus Td
L := (Z/LZ)d (L ≥4). Let P be the set of unoriented 1 × 1 elementary plaquettes
and R the set of unoriented 1 × 2 planar rectangles. On Td
L, |P(Td
L)| =
d
2

Ld and |R(Td
L)| =
2
d
2

Ld = d(d −1)Ld. Every link b ∈E(Td
L) belongs to exactly
NP (d) := 2(d −1) elementary plaquettes,
NR(d) := 6(d −1) planar 1 × 2 rectangles
(2)
(in each of the d −1 coordinate planes containing b, there are 2 rectangles having b as a short
side and 4 rectangles having b as half of a long side, totaling 6(d −1), matching the incidence
double-count 6|R(Td
L)| = 6d(d −1)Ld = dLd · NR(d); on ΛL−1 every link belongs to at most NP (d)
plaquettes and at most NR(d) rectangles).
For (ρP , ρR) ∈(0, 1)2, define the three mixed odd-subset branching polynomials
FP (ρP , ρR) := ρP
2
h
(1 + ρP )NP −1(1 + ρR)NR −(1 −ρP )NP −1(1 −ρR)NR
i
,
FR(ρP , ρR) := ρR
2
h
(1 + ρP )NP (1 + ρR)NR−1 −(1 −ρP )NP (1 −ρR)NR−1i
,
FC(ρP , ρR) := 1
2
h
(1 + ρP )NP (1 + ρR)NR −(1 −ρP )NP (1 −ρR)NR
i
.
(3)


CONFINEMENT AND FREE-ENERGY ENCLOSURES FOR SYMANZIK YANG–MILLS THEORY
3
Let C = CR,T denote an oriented R × T rectangular Wilson loop in the (1, 2)-plane (taking 1 ≤
R, T ≤L −2 on ΛL−1, or 1 ≤R, T ≤⌊L/2⌋on Td
L), with holonomy WC(U) := Q
b∈C Ub and Z2
loop product σC := Q
b∈C σb.
Theorem 2.1 (Reflection-Positivity-Free Constructive Quark Confinement for Symanzik SU(2)
Actions). Let d ≥3, (βP , βR) ∈R2 be arbitrary signed couplings (including βR < 0), and C = CR,T
be any rectangular Wilson loop as above on ΛL−1 or Td
L.
(1) (Four-line Ginibre Z2 domination for all (βP , βR) ∈R2)


 1
2 Tr WC

Sym,SU(2)(βP , βR)


 ≤⟨σC⟩Sym,Z2
|βP |, |βR|

.
(4)
(2) (Mixed (1×1, 1×2) Weighted-Kraft area law) Let tP := tanh |βP | and tR := tanh |βR|. For
any (ρP , ρR) ∈(0, 1)2 obeying FP (ρP , ρR) ≤1 and FR(ρP , ρR) ≤1, set
α(βP , βR; ρP , ρR) := max
 
tP
ρ4
P
,
s
tR
ρ6
R
!
.
Whenever α < 1, we have uniformly in volume L,


 1
2 Tr WCR,T

Sym,SU(2)(βP , βR)


 ≤
FC(ρP , ρR)
2(R+T) αRT .
(5)
Consequently, the lower Wilson-loop string tension obeys the strictly positive lower bound
σSU(2)
Sym (βP , βR) := lim inf
R,T→∞lim inf
L→∞
−ln


⟨1
2 Tr WCR,T ⟩Sym,SU(2)


RT
≥−ln α > 0.
(6)
Proof. (1) Substitute Ub 7→σbUb (σb ∈{−1, +1}) in the SU(2) expectation and average over
uniform σ ∈{−1, +1}|E|. By Haar invariance, setting Jp(U) := βP
2 Tr(Up) ∈[−|βP |, |βP |] and
Jr(U) := βR
2 Tr(Ur) ∈[−|βR|, |βR|] gives

 1
2 Tr WC

Sym,SU(2) =
R
dU ( 1
2 Tr WC(U)) ZZ2(J(U)) ⟨σC⟩Z2(J(U))
R
dU ZZ2(J(U))
,
where ZZ2(J) :=
R
dσ exp(P
p Jpσp + P
r Jrσr) and ⟨σC⟩Z2(J) := ZZ2(J)−1 R
dσ σC exp(P
p Jpσp +
P
r Jrσr). For any fixed U (writing J = J(U) and |β| = (|βP |, |βR|)), duplicate variables σ, τ ∈
{±1}|E| and substitute σb = ηbτb (so σC = ηCτC, σp = ηpτp, σr = ηrτr). For both signs ε ∈{−1, +1},
ZZ2(J) ZZ2(|β|)
⟨σC⟩Z2(|β|) −ε ⟨σC⟩Z2(J)

=
Z
dη (1 −ε ηC)
Z
dτ τC exp

X
p∈P
Kp(η) τp +
X
r∈R
Kr(η) τr

≥0,
because 1 −ε ηC ∈{0, 2}, Kp(η) := |βP | + Jpηp ≥0, Kr(η) := |βR| + Jrηr ≥0, and every monomial
in the Taylor expansion over τ satisfies
R
dτ τC
Q
p τ kp
p
Q
r τ kr
r
∈{0, 1}. Thus |⟨σC⟩Z2(J(U))| ≤
⟨σC⟩Z2(|β|) pointwise in U; using | 1
2 Tr WC(U)| ≤1 and integrating over U proves (4).
(2) Expand e|βP |σp = cosh |βP |(1 + tP σp) and e|βR|σr = cosh |βR|(1 + tRσr), and integrate over σ:
⟨σC⟩Sym,Z2(|βP |, |βR|) =
P
S=SP ⊔SR: ∂S=C t|SP |
P
t|SR|
R
P
S′=S′
P ⊔S′
R: ∂S′=0 t
|S′
P |
P
t
|S′
R|
R
,
where ∂S = C (mod 2) means every link b ∈C belongs to an odd number of tiles in S and every
link b /∈C belongs to an even number. Split S = S∗⊔S′ where S∗is the union of all link-connected


4
LLUÍS ERIKSSON
tile components of S that meet at least one link of C (so ∂S∗= C and ∂S′ = 0).
Dropping
disjointness between S∗and S′ (all terms are positive) cancels the denominator identically:
⟨σC⟩Sym,Z2(|βP |, |βR|) ≤
X
S∗=SP ⊔SR: ∂S∗=C
all components meet C
t|SP |
P
t|SR|
R
.
(7)
We establish two exact combinatorial bounds for every such S∗:
• Homological area lower bound |SP | + 2|SR| ≥RT: Project S∗onto the (1, 2)-plane. Every
(1, 2)-plaquette covers 1 unit square of T2
L1,L2 (or Λ(1,2)
L−1), every (1, 2)-rectangle covers 2 unit
squares, and tiles not parallel to (1, 2) cover 0. Summing degS∗(b) ≡1b∈C (mod 2) over
all 2-directed links at fixed (x1, x2) (and 1-directed links at fixed (x1, x2)) shows that the
mod-2 covering multiplicity jumps by 1 precisely across the boundary C = ∂([0, R] × [0, T])
and is constant on the interior and exterior regions. On free-BC ΛL−1 (R, T ≤L −2), the
exterior parity is 0, so every unit square in [0, R) × [0, T) is covered an odd (hence ≥1)
number of times, giving |SP | + 2|SR| ≥RT. On Td
L with R, T ≤⌊L/2⌋, either the interior
[0, R) × [0, T) (area RT) or the complement (area L2 −RT ≥3RT ≥RT) has odd parity,
so |SP | + 2|SR| ≥min(RT, L2 −RT) = RT.
• Mixed Weighted-Kraft queue-closure inequality: Explore S∗deterministically via a FIFO
link queue Q initialized with all 2(R + T) links of C (marked seen, with no parent tile).
While Q is non-empty, pop the front link b:
– If b ∈C, record the pair (A(P)
b
, A(R)
b
) ⊆P(b) × R(b) of all tiles of S∗incident on b
(|A(P)
b
| + |A(R)
b
| odd), with weight ρ
|A(P )
b
|
P
ρ
|A(R)
b
|
R
(summing over all odd subsets to at
most FC(ρP , ρR)).
– If b /∈C, b was pushed to Q by an already-discovered parent tile τparent(b) ∈S∗
(either a plaquette or a rectangle). Record the pair (A(P)
b
, A(R)
b
) of subsets A(P)
b
⊆
P(b) \ {τparent(b)} and A(R)
b
⊆R(b) \ {τparent(b)} comprising all tiles of S∗incident
on b other than τparent(b) (including any tiles already discovered at earlier links), so
|A(P)
b
| + |A(R)
b
| = degS∗(b) −1 is strictly odd since degS∗(b) is even: if τparent(b) is a
plaquette, assign weight ρ
|A(P )
b
|+1
P
ρ
|A(R)
b
|
R
(outgoing sum ≤FP (ρP , ρR) ≤1); if τparent(b)
is a rectangle, assign weight ρ
|A(P )
b
|
P
ρ
|A(R)
b
|+1
R
(outgoing sum ≤FR(ρP , ρR) ≤1).
For every newly discovered tile τ ∈S∗at b, push each of its unseen boundary links to Q with
parent τ. Because every connected component of S∗meets C, every link b ∈E(S∗) is pushed
and popped exactly once, and Q empties precisely when S∗is completely reconstructed.
Thus the transcript is injective and prefix-free, with exact product weight
W(π(S∗)) =
Y
b∈E(S∗)
ρ
degSP (b)
P
ρ
degSR(b)
R
= ρ4|SP |
P
ρ6|SR|
R
(since every plaquette has 4 distinct links and every 1 × 2 rectangle has 6 distinct links
for L ≥4). By the tree cylinder-set Kraft inequality (with 2(R + T) boundary nodes of
outgoing weight ≤FC and all interior nodes of outgoing weight ≤1),
X
S∗: ∂S∗=C
all components meet C
ρ4|SP |
P
ρ6|SR|
R
≤
FC(ρP , ρR)
2(R+T).
Since tP ≤αρ4
P , tR ≤α2ρ6
R, α < 1, and |SP | + 2|SR| ≥RT, we have
t|SP |
P
t|SR|
R
≤α|SP |+2|SR|ρ4|SP |
P
ρ6|SR|
R
≤αRT ρ4|SP |
P
ρ6|SR|
R
.


CONFINEMENT AND FREE-ENERGY ENCLOSURES FOR SYMANZIK YANG–MILLS THEORY
5
Substituting into (7) and (4) proves (5), and taking −(RT)−1 ln(·) as L →∞then R, T →∞
proves (6).
□
3. All-Coupling Free-Energy Enclosures, Coupled-Pair Peter–Weyl Bound, and
Stability Equivalence
We now construct sharp, all-coupling (∀β > 0) lower and upper free-energy enclosures for
Symanzik actions normalized per 1 × 1 plaquette,
fSym
Td
L (SU(N), βP , βR) := |P(Td
L)|−1 ln ZSym
Td
L (βP , βR),
f Sym
ΛL−1 := |P(ΛL−1)|−1 ln ZSym
ΛL−1.
Define Z1(SU(N), h) :=
R
SU(N) eh Re Tr U dU, the Peter–Weyl character coeﬀicients cλ(α) :=
1
dλ
R
SU(N) e
α
N Re Tr Uχλ(U) dU for λ ∈\
SU(N) (with c0(SU(N), α) = Z1(SU(N), α/N) for the triv-
ial representation), uN(h) :=
1
N ∂h ln Z1(SU(N), h), u1(SU(N), α) := uN(α/N), and ΛN(h) :=
Nh uN(h) −ln Z1(SU(N), h), together with the coupled-pair two-group partition function
Zpair(SU(N); ˜βP , ˜βR) :=
Z
SU(N)2 exp
 ˜βP
N
Re Tr W1 + Re Tr W2

+ 2˜βR
N Re Tr(W1W2)
!
dW1 dW2.
(8)
Theorem 3.1 (All-Coupling Symanzik Free-Energy Enclosures for General SU(N)). For every
d ≥2, N ≥2, and arbitrary signed couplings (βP , βR) ∈R2:
(1) (Exact periodic–free boundary comparison) For every L ≥3,


fSym
Td
L (SU(N), βP , βR) −

1 −1
L
2
fSym
ΛL−1(SU(N), βP , βR)


 ≤2|βP | + 6|βR|
L
.
(9)
(2) (All-coupling coupled-pair Peter–Weyl upper bound)
lim sup
L→∞
fSym
Td
L (SU(N), βP , βR) ≤fSym,hi
d
(SU(N), βP , βR) := 1
d ln Zpair

SU(N); d
2βP , dβR

, (10)
where Zpair(SU(N); ˜βP , ˜βR) = P
λ∈\
SU(N) d2
λ cλ(˜βP )2 cλ(2˜βR). For SU(2) (˜βP > 0, ˜βR̸ = 0),
this admits the exact zero-quadrature Bessel series
ZSU(2)
pair (˜βP , ˜βR) =
∞
X
n=1
n2
 2
˜βP
In(˜βP )
2 
sgn(˜βR)n−1
|˜βR|
In(2|˜βR|)
!
.
(11)
(3) (Plaquette-ladder and axial-gauge Gibbs–Bogoliubov lower bounds)
lim inf
L→∞fSym
Td
L (SU(N), βP , βR) ≥max

sup
α∈R
fplad
d
(βP , βR; α), sup
h≥0
faxGB
d
(βP , βR; h)

,
(12)
where
fplad
d
(βP , βR; α) := 2
d
h
(βP −α) u1(α) + ln c0(SU(N), α) + 2βR u1(α)2i
,
faxGB
d
(βP , βR; h) := βP
2
duN(h)2 + d −2
d
uN(h)4

−2
dΛN(h)
+ βR
2
duN(h)2 + 2
duN(h)4 + 2(d −2)
d
uN(h)6

.
Proof. (1) Inside ΛL−1 ⊂Td
L, there are
d
2

(L −1)2Ld−2 non-wrapping plaquettes and 2
d
2

(L −
2)(L −1)Ld−2 non-wrapping 1 × 2 rectangles, so |∆P| =
d
2

(2L −1)Ld−2 ≤2
L|P(Td
L)| and |∆R| =
2
d
2

(3L −2)Ld−2 ≤6
L|P(Td
L)|. Bounding each wrapping term by |βP | or |βR| proves (9).


6
LLUÍS ERIKSSON
(2) On ΛL−1, decompose SP = 1
2
Pd
α=1 SP,α (every plaquette appears in two axial families) and
SR = Pd
α=1 Slong
R,α (every 1 × 2 rectangle has a unique long axis α). Thus SSym = 1
d
Pd
α=1( d
2SP,α +
d Slong
R,α ), and d-way Hölder’s inequality yields
ZSym
ΛL−1(βP , βR) ≤
d
Y
α=1


Z
exp

˜βP
X
p∈Pα
1
N Re Tr Up + ˜βR
X
r∈Rlong
α
1
N Re Tr Ur

dU


1/d
,
with ˜βP :=
d
2βP , ˜βR := dβR.
In the α-th integral, fix axial gauge U(x;α) = IN and change
variables to W(x;µ) := U(x;µ)U −1
(x+ˆα;µ) (µ̸ = α). Then every (α, µ)-plaquette is W(x;µ) and every
2 × 1 rectangle with long axis α is U(x;µ)U −1
(x+2ˆα;µ) = W(x;µ)W(x+ˆα;µ), factorizing the α-th integral
into (d −1)Ld−2(L −1) independent 1D chains of length L −1 with chain action H1D(W) =
PL−2
t=0
˜βP
N Re Tr Wt + PL−3
t=0
˜βR
N Re Tr(WtWt+1). Splitting into even pairs (W2m, W2m+1) and odd
pairs (W2m+1, W2m+2) via Cauchy–Schwarz (H1D = 1
2Heven + 1
2Hodd up to O(1) chain-endpoint
terms) bounds each chain integral by Zpair(˜βP , ˜βR)(L−1)/2eO(1). Since |Pα| = 2
d|P(ΛL−1)|, there are
1
d|P(ΛL−1)|(1 + O(L−1)) pairs in total, yielding (10) via (9). Expanding the three class-invariant
weights in (8) in Peter–Weyl characters P
λ dλcλχλ and applying the exact convolution identity
R
SU(N)2 χλ1(W1)χλ2(W2)χλ3(W1W2) dW1dW2 = d−1
λ1 δλ1,λ2δλ3,λ∗
1 (where λ∗
1 is the conjugate repre-
sentation) yields Zpair = P
λ d2
λcλ(˜βP )2cλ∗(2˜βR) = P
λ d2
λcλ(˜βP )2cλ(2˜βR), since cλ∗(γ) = cλ(γ)
by Re Tr(W) = Re Tr(W −1) and χλ∗(W) = χλ(W −1). Specializing to SU(2) (dj = 2j + 1 = n,
cj(α) = 2
αIn(α), cj(−α) = (−1)n−1cj(α)) proves (11).
(3) For fplad
d
, fix axial gauge U(x;1) = IN on ΛL−1 and take the exact independent-plaquette trial
density dµα ∝exp( α
N
P
p∈P1 Re Tr Wp) dW (leaving the base-slice links U(0,x⊥;µ) uniform Haar). Ev-
ery plaquette in P1 (fraction 2
d) has mean u1(α), while every spatial plaquette and every spatial 1×2
rectangle has mean 0 by independence of the uniform Haar base-slice links U(0,x⊥;µ). Each temporal
2×1 rectangle (long axis 1, fraction 2
d) is WtWt+1 with mean u1(α)2. Each temporal 1×2 rectangle
(short axis 1, long axis µ ≥2, fraction 2
d) has holonomy U(x1,x⊥;µ)W(x1,x⊥+ˆµ;µ)U −1
(x1,x⊥;µ)W(x1,x⊥;µ);
by Schur’s lemma
R
SU(N) gW ′g−1 dg = Tr W ′
N
IN and charge-conjugation invariance E[Im Tr W] = 0,
its expectation is also u1(α)2. Applying Gibbs’ variational inequality gives fplad
d
. For faxGB
d
, fix
U(x;1) = IN and take the product trial density ρh(U) = Q
b∈Efree Z1(SU(N), h)−1eh Re Tr Ub (with
|Efree|/|P(ΛL−1)| = 2
d + O(L−1)): temporal 1 × 1 plaquettes and 2 × 1 rectangles have 2 free links
(uN(h)2, fraction 2
d each), spatial 1 × 1 plaquettes and temporal 1 × 2 rectangles have 4 free links
(uN(h)4, fractions d−2
d
and 2
d), and spatial 1×2 rectangles have 6 free links (uN(h)6, fraction 2(d−2)
d
).
Gibbs’ variational principle and (9) prove (12).
□
Theorem 3.2 (Exact Stability Equivalence with c0 + 8c1 = 1 and One-Loop Matching for SU(2)).
Let βP = c0β and βR = c1β with c0 > 0, c1 ≤0, and β > 0, and set ˜βP = d
2βP , ˜βR = dβR. Then
the coupled-pair exponent E(W1, W2) :=
˜βP
2 (Tr W1 + Tr W2) + ˜βR Tr(W1W2) on SU(2)2 attains
its unique strict global maximum 2˜βP + 2˜βR = d(βP + 2βR) at (W1, W2) = (I2, I2) with strictly
negative-definite Hessian if and only if
˜βP > 4|˜βR|
⇐⇒
c0 + 8c1 > 0.
(13)


CONFINEMENT AND FREE-ENERGY ENCLOSURES FOR SYMANZIK YANG–MILLS THEORY
7
In particular, for every continuum-normalized Symanzik action (c0+8c1 = 1: Wilson, LW, Iwasaki,
and DBW2), both upper and lower bounds in Theorem 3.1 satisfy
sup
h≥0
faxGB
d
(βP , βR; h) = (βP +2βR)−3
d ln β+O(1),
f Sym,hi
d
(βP , βR) = (βP +2βR)−3
d ln β+O(1)
(14)
as β →∞, so the enclosure gap fSym,hi
d
−suph≥0 faxGB
d
remains uniformly O(1) bounded at all
couplings.
Proof. Write Wj = cos θj I2 + i sin θj (nj · σ) (θj ∈[0, π], |nj| = 1). Then 1
2 Tr Wj = cos θj and
1
2 Tr(W1W2) = cos θ1 cos θ2−(n1·n2) sin θ1 sin θ2. Because ˜βR ≤0, maximizing over n1·n2 ∈[−1, 1]
picks n1 · n2 = +1, giving 1
2 Tr(W1W2) = cos(θ1 + θ2) and
max
n1,n2 E(W1, W2) = ˜βP (cos θ1 + cos θ2) + 2˜βR cos(θ1 + θ2).
If θ1 + θ2 > π, the reflection (θ1, θ2) 7→(π −θ1, π −θ2) preserves cos(θ1 + θ2) while reversing
cos θ1 + cos θ2 < 0 to −(cos θ1 + cos θ2) > 0, strictly increasing the right-hand side since ˜βP > 0.
Hence any global maximizer satisfies θ1 + θ2 ≤π, where cos( θ1+θ2
2
) ≥0 and
cos θ1 + cos θ2 = 2 cos
θ1 + θ2
2

cos
θ1 −θ2
2

≤2 cos
θ1 + θ2
2

,
with strict inequality whenever θ1̸ = θ2 and θ1 + θ2 < π. Writing c := cos( θ1+θ2
2
) ∈[0, 1] and
cos(θ1 + θ2) = 2c2 −1, this reduces to maximizing the quadratic g(c) := 4˜βRc2 + 2˜βP c −2˜βR over
c ∈[0, 1]. Since ˜βR ≤0, g is concave with g′(1) = 2(˜βP + 4˜βR) = 2(˜βP −4|˜βR|) = d(c0 + 8c1)β.
When g′(1) > 0, g is strictly increasing on [0, 1] (in particular g(0) = −2˜βR < g(1) rules out the
degenerate boundary θ1 + θ2 = π), so (I2, I2) is the unique strict global maximizer. Expanding
Wj = exp(iaj · σ) around (I2, I2) (so Tr Wj = 2 −|aj|2 + O(|aj|4) and Tr(W1W2) = 2 −|a1 + a2|2 +
O(|a|4)) gives E = 2(˜βP + ˜βR) −1
2(˜βP + 2˜βR)(|a1|2 + |a2|2) −2˜βR(a1 · a2) + O(|a|4), whose Hessian
eigenvalues (with respect to (a1, a2) ∈R6) are −˜βP < 0 (antisymmetric mode a1 = −a2) and
−(˜βP +4˜βR) = −d
2(c0+8c1)β (symmetric mode a1 = a2), proving (13). When c0+8c1 = 1, Laplace’s
method on the 6-dimensional manifold SU(2)2 around (I2, I2) yields Zpair = Θ(β−3)ed(βP +2βR),
giving 1
d ln Zpair = (βP + 2βR) −3
d ln β + O(1). Likewise, setting h = κβ in faxGB
d
with u2(h) =
1 −3
4h + O(h−2) and Λ2(h) = 3
2 ln h + O(1) (and noting βP + 3βR = (c0 + 3c1)β = (1 −5c1)β > 0)
gives suph≥0 faxGB
d
(βP , βR; h) = (βP + 2βR) −3
d ln β + O(1), proving (14).
□
4. Certified 160-Digit Benchmarks and Zero-Axiom Lean 4 Audit
Tables 1–2 and Figure 1 report 24 rigorously certified benchmarks computed by certify_
symanzik_confinement.py at 160-digit mpmath.iv precision with zero black-box special functions,
zero numerical quadrature (modified Bessel functions via Maclaurin series + geometric tail bounds;
ZSU(2)
pair
via truncated alternating Peter–Weyl sums with explicit factorial-exponential tail bounds),
and direct mp.floor/mp.ceil outward integer rounding at scale 1012.
Remark 4.1 (Scope of Mechanical Verification in Zero-Axiom Lean 4.36.0). The standalone zero-
import Lean 4.36.0 module SymanzikConfinementCerts.lean (src/lean/) compiles cleanly under
lean -DwarningAsError=true with exit code 0 and 0 axioms (not even propext, Quot.sound,
or Classical.choice), proving five theorems: symanzik_action_normalizations (exact ratio-
nal verification of c0 + 8c1 = 1 for LW, Iwasaki, and DBW2), incidence_counts_verified
(NP (d)
=
2(d −1),
NR(d)
=
6(d −1),
and 6d(d −1)
=
dNR(d) for d
∈
{3, 4}),
table1_confinement_certified (F hi
P , F hi
R , αhi < 1, σlo
Sym > 0, and −ln α ≥1 −α across all
12 rows), table2_enclosures_certified (0 < f lo
d < f hi
d < βP + 2βR and exact gap arithmetic


8
LLUÍS ERIKSSON
(a) 4D Symanzik Confinement σlo
Sym
10−6.0 10−5.5 10−5.0 10−4.5 10−4.0
0
0.25
0.50
0.75
1.00
4D LW
4D Iwasaki
4D DBW2
Coupling β (βR = c1β < 0)
String tension LB σlo
Sym
(b) 4D Free-Energy Enclosures (β = 4.0)
0
10
20
30
40
LW
Iwasaki
DBW2
Certified [flo
4 , fhi
4 ]
Classical βP + 2βR
Symanzik action (c0 + 8c1 = 1)
Free energy fSym
4
Figure 1. Certified 160-digit non-perturbative bounds from Tables 1–2. (a) Con-
structive 4D SU(2) Wilson-loop area-law string-tension lower bounds σlo
Sym > 0 for
LW, Iwasaki, and DBW2 actions with βR < 0 (Theorem 2.1). (b) Tight 4D free-
energy enclosures [flo
4 , f hi
4 ] at β = 4.0 strictly below the classical vacuum energy
βP + 2βR (e.g. DBW2 relative width 3.7%, Theorems 3.1–3.2).
Table 1. Twelve 160-digit constructive quark-confinement area-law certificates for
3D and 4D SU(2) Lüscher–Weisz, Iwasaki, and DBW2 lattice Yang–Mills theory
(βR = c1β < 0, Theorem 2.1). Witnesses (ρP , ρR) are exact rationals with denomina-
tor 104; upper bounds (F hi
P , F hi
R , αhi) are rounded strictly upward and string-tension
lower bounds σlo
Sym strictly downward.
Action
d
β
ρP
ρR
F hi
P
F hi
R
αhi (UB)
σlo
Sym (LB)
LW
3
1.0 × 10−4
0.1443
0.1835
0.8124
0.9985
0.467199
0.761001
LW
3
3.0 × 10−4
0.1649
0.1787
0.9329
0.9990
0.876187
0.132176
LW
4
2.0 × 10−5
0.0911
0.1359
0.6961
0.9972
0.514359
0.664834
LW
4
5.0 × 10−5
0.1044
0.1327
0.8057
0.9983
0.873538
0.135204
Iwasaki
3
3.0 × 10−5
0.1260
0.1879
0.7067
0.9983
0.475001
0.744438
Iwasaki
3
9.0 × 10−5
0.1443
0.1835
0.8124
0.9985
0.883339
0.124047
Iwasaki
4
5.0 × 10−6
0.0793
0.1389
0.6018
0.9985
0.480057
0.733851
Iwasaki
4
1.5 × 10−5
0.0911
0.1359
0.6961
0.9972
0.887772
0.119040
DBW2
3
8.0 × 10−6
0.1260
0.1879
0.7067
0.9983
0.506010
0.681200
DBW2
3
2.2 × 10−5
0.1349
0.1858
0.7584
0.9992
0.867897
0.141682
DBW2
4
1.0 × 10−6
0.0739
0.1402
0.5583
0.9971
0.430676
0.842401
DBW2
4
3.5 × 10−6
0.0850
0.1374
0.6467
0.9969
0.855988
0.155498
across all 12 rows), and all_24_symanzik_benchmarks_passed. All transcendental interval eval-
uations are certified at 160-digit precision in certify_symanzik_confinement.py and indepen-
dently cross-checked at 50–120-digit precision alongside exact Lean and LaTeX table parity in
test_symanzik_confinement.py (4/4 tests passing).
5. Discussion
Combining four-line Ginibre Z2 domination with mixed (1×1, 1×2) Weighted-Kraft queue-closure
encoding yields a completely reflection-positivity-free, cluster-expansion-free proof of Wilson-loop
area-law confinement for Lüscher–Weisz, Iwasaki, and DBW2 SU(2) lattice Yang–Mills theory de-
spite their negative rectangle couplings βR < 0.
Simultaneously, the coupled-pair Peter–Weyl
upper bound 1
d ln Zpair( d
2βP , dβR) reveals an unexpected structural link between the Symanzik con-
tinuum normalization c0 +8c1 = 1 and the strict global stability of the 1D axial-gauge pair integral,
matching both the classical vacuum energy βP + 2βR and exact one-loop −3
d ln β asymptotics at


CONFINEMENT AND FREE-ENERGY ENCLOSURES FOR SYMANZIK YANG–MILLS THEORY
9
Table
2. Twelve
160-digit
all-coupling
free-energy
enclosures
flo
d
≤
fSym
d
(SU(2), βP , βR) ≤fhi
d
< βP + 2βR across 3D and 4D LW, Iwasaki, and
DBW2 actions (Theorems 3.1–3.2). Lower bounds use the plaquette-ladder (plad,
parameter a) or axial-gauge Gibbs–Bogoliubov (axGB, parameter h) witness and are
rounded strictly downward; coupled-pair Peter–Weyl upper bounds fhi
d = 1
d ln Zpair
and gaps fhi
d −flo
d are rounded strictly upward.
Action
d
β
LB
Witness
f lo
d (LB)
f hi
d (UB)
βP + 2βR
Gap
LW
3
1.0
plad
a = 1.549
0.204693
0.432754
1.5000
0.2281
LW
3
4.0
axGB
h = 9.9397
2.778475
3.735359
6.0000
0.9569
LW
4
1.0
plad
a = 1.549
0.153520
0.532135
1.5000
0.3787
LW
4
4.0
axGB
h = 15.3830
3.272361
4.097749
6.0000
0.8254
Iwasaki
3
1.0
plad
a = 2.909
0.749413
1.469141
2.9860
0.7198
Iwasaki
3
4.0
axGB
h = 20.1549
8.063822
9.235012
11.9440
1.1712
Iwasaki
4
1.0
axGB
h = 6.4766
0.853151
1.673023
2.9860
0.8199
Iwasaki
4
4.0
axGB
h = 30.5618
8.727479
9.714429
11.9440
0.9870
DBW2
3
1.0
axGB
h = 15.1698
5.849995
7.154358
9.4516
1.3044
DBW2
3
4.0
axGB
h = 63.4835
32.803185
34.361090
37.8064
1.5580
DBW2
4
1.0
axGB
h = 23.0167
6.444446
7.555769
9.4516
1.1114
DBW2
4
4.0
axGB
h = 95.4516
33.749512
35.035018
37.8064
1.2856
all couplings. Extending Zpair to SU(3) via Weyl–Toeplitz characters and incorporating 1 × 1 × 1
parallelogram (chair) loops are natural next directions.
References
1. P. de Forcrand, M. García Pérez, T. Hashimoto, S. Hioki, H. Matsufuru, O. Miyamura, A. Nakamura, I.-O.
Stamatescu, T. Takaishi, and T. Umeda, Renormalization group flow of SU(3) lattice gauge theory: Numerical
studies in a two coupling space, Nuclear Physics B 577 (2000), no. 1–2, 263–278.
2. J. Ginibre, General formulation of Griﬀiths’ inequalities, Communications in Mathematical Physics 16 (1970),
no. 4, 310–328.
3. Y. Iwasaki, Renormalization group analysis of lattice theories and improved lattice action: Two-dimensional
nonlinear O(N) sigma model, Nuclear Physics B 258 (1985), 141–156.
4.
, Renormalization group analysis of lattice theories and improved lattice action. II. Four-dimensional
non-Abelian SU(N) gauge model, arXiv:1111.7054, 2011.
5. M. Lüscher and P. Weisz, Definition and general properties of the transfer matrix in continuum limit improved
lattice gauge theories, Nuclear Physics B 240 (1984), no. 3, 349–361.
6.
, On-shell improved lattice gauge theories, Communications in Mathematical Physics 97 (1985), no. 1–2,
59–77.
7. G. Mack and V. B. Petkova, Comparison of lattice gauge theories with gauge groups Z2 and SU(2), Annals of
Physics 123 (1979), no. 2, 442–467.
8. K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2, 440–471.
9. E. Seiler, Gauge theories as a problem of constructive quantum field theory and statistical mechanics, Lecture
Notes in Physics, vol. 159, Springer, Berlin, 1982.
10. K. Symanzik, Continuum limit and improved action in lattice theories (I). Principles and φ4 theory, Nuclear
Physics B 226 (1983), no. 1, 187–204.
11. T. Takaishi, Heavy quark potential and effective actions on blocked configurations, Physical Review D 54 (1996),
no. 1, 1050–1056.
12. K. G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-1H7QZH3PZQ8SYSQ0/
