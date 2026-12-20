# Gauge-Twisted SU(d) Quantum Max-Cut: Non-Abelian Loop-Gas Dominance in Qubits, Bipartite Anti-Diamagnetic Breakdown in Qudits, and Chiral Flux Rigidity on K_4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7237W7WBAV8XPS9F/](https://airr.science/papers/ARR-2026-7237W7WBAV8XPS9F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7237W7WBAV8XPS9F/ARR-2026-7237W7WBAV8XPS9F-v1.pdf](https://airr.science/papers/ARR-2026-7237W7WBAV8XPS9F/ARR-2026-7237W7WBAV8XPS9F-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7237W7WBAV8XPS9F` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Information, Combinatorics, Spectral Graph Theory
- **Keywords:** Quantum Max-Cut, gauge-twisted Heisenberg model, loop-gas representation, Temperley-Lieb algebra, diamagnetic inequality, bipartite rigidity, chiral flux phase, Perron-Frobenius theory, Schur-Weyl duality, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.50/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267237w7wbav8xps9f.v1](https://n2t.net/ark:/77985/a1arr20267237w7wbav8xps9f.v1)

## How to Cite

> Lluis Eriksson (2026). Gauge-Twisted SU(d) Quantum Max-Cut: Non-Abelian Loop-Gas Dominance in Qubits, Bipartite Anti-Diamagnetic Breakdown in Qudits, and Chiral Flux Rigidity on K_4. AIRR.SCIENCE, ARR-2026-7237W7WBAV8XPS9F (v1). https://airr.science/papers/ARR-2026-7237W7WBAV8XPS9F/

```bibtex
@article{arr_2026_7237w7wbav8xps9f,
  author  = {Lluis Eriksson},
  title   = {{Gauge-Twisted SU(d) Quantum Max-Cut: Non-Abelian Loop-Gas Dominance in Qubits, Bipartite Anti-Diamagnetic Breakdown in Qudits, and Chiral Flux Rigidity on K_4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7237W7WBAV8XPS9F (v1)},
  url     = {https://airr.science/papers/ARR-2026-7237W7WBAV8XPS9F/},
}
```

## Abstract

We introduce and analyze Gauge-Twisted SU(d) Quantum Max-Cut: given a positively edge-weighted simple graph G=(V,E,w) and a unitary gauge connection U = {U_e in PSU(d)}_{e in E}, define the gauge-covariant antiferromagnetic swap Hamiltonian H_G^U:= sum_{e=(u,v)} w_e (I - SWAP_e^{U_e})/2 on (C^d)^{otimes V}, where SWAP_e^{U_e}(x_u otimes y_v):= (U_e^* y_v) otimes (U_e x_u). While diamagnetic inequalities dictate that gauge flux raises ferromagnetic ground-state energies (lambda_min), the antiferromagnetic maximum eigenvalue QMC_d(G; U):= lambda_max(H_G^U) displays a sharp structural phase transition between qubits (d=2) and qudits (d >= 3). We prove five exact theorems: (1) Universal Non-Abelian Loop-Gas Dominance in d=2 (Theorem 2.1): for every positively weighted graph G, every (possibly non-abelian) connection U in SU(2)^E, every k >= 1, and every beta > 0, Tr((H_G^U)^k) <= Tr((H_G^{sigma_z})^k), Tr(exp(beta H_G^U)) <= Tr(exp(beta H_G^{sigma_z})), and lambda_max(H_G^U) <= lambda_max(H_G^{sigma_z}), proved via Temperley-Lieb cup factorization E_e = eps U_e^T in SU(2) and simultaneous loop saturation by E(i sigma_z) = -i sigma_x; (2) Non-Abelian Bipartite Dichotomy and Asymptotic 2x Complete-Graph Law in d=2 (Theorem 2.2): for every connected positively weighted graph G, max_{U in SU(2)^E} QMC_2(G; U) > QMC_2(G; I) iff G is non-bipartite (combining loop-gas dominance with Wielandt's theorem via an explicit (2r+1)-step odd-cycle swap loop), and on K_n, max_U QMC_2(K_n; U) = floor(n^2/4), doubling untwisted QMC_2(K_n; I) ~ n^2/8 asymptotically; (3) Color-Triangle Z_2 Cohomological Obstruction in d >= 3 (Theorem 3.1): abelian connections satisfy QMC_d(G; U) <= lambda_max(H_G^{MF}), and whereas H_G^{MF} = H_G^{sigma_z} is realized in d=2, for every d >= 3 the Z_2 coboundary contradiction (s_0 s_1)(s_1 s_2)(s_2 s_0) = 1 != (-1)^3 forbids realizing P_e^{MF} by any diagonal unitary on any 3 colors; (4) Infinite Bipartite Anti-Diamagnetic Breakdown in d >= 3 (Theorem 4.1): for every odd d >= 3 on the bipartite even cycle C_{d+1}, QMC_d(C_{d+1}; I) = d + cos(2*pi/(d+1)) (via Schur-Weyl conjugation duality and the Caputo-Liggett-Richthammer theorem), whereas a single-color pi-flux attains d - 1 + 2*cos(pi/(d+1)) via an explicit Slater-antisymmetrized eigenvector, yielding strict gain 2*cos(pi/(d+1))*(1 - cos(pi/(d+1))) > 0; bipartite breakdown also holds in even dimension d=4 on C_6 ((7+sqrt(13))/2 < QMC_4(C_6; pi-flux)); (5) Exact Chiral Flux Rigidity on K_4 for d=3 (Theorem 5.1): in the 6-dimensional antisymmetrized (1,1,2) octahedral block H_6(t_1,t_2,t_3) = 3 I_6 + M(t_1,t_2,t_3), an exact antipodal particle-hole involution S conj(M) S = -M forces symmetric spectrum {+-mu_1, +-mu_2, +-mu_3} with sum mu_j^2 = 3, proving lambda_max(H_6) <= 3 + sqrt(3) with equality iff (t_1,t_2,t_3) = +-(pi/2, -pi/2, pi/2) (mod 2*pi). Across the entire 81-dimensional Hilbert space (C^3)^{otimes 4}, this strictly beats all 4^3 = 64 real projective diagonal (Z_2^2)^3 gauges: 4 = QMC_3(K_4; I) < (7+sqrt(5))/2 = max_{(Z_2^2)^3} QMC_3(K_4) < 3 + sqrt(3) = QMC_3(K_4; chiral) < 5 = lambda_max(H_{K_4}^{MF}). All finite algebraic, combinatorial, Gaussian-integer, Z[sqrt(2)], cleared-denominator, and 6x6 chiral-octahedron kernel witnesses (22 theorems, zero sorry, zero Mathlib, core axioms only) are formally checked in Lean 4.36.0, complemented by an AST-audited zero-float SymPy verification suite covering all finite-graph spectral, Young-seminormal, and Sturm root-counting certificates.

## Full Text

AIRR.SCIENCE · ARR-2026-7237W7WBAV8XPS9F v1 [Mathematics] 6 Dec 2026

Gauge-Twisted SU(d) Quantum Max-Cut:
Non-Abelian Loop-Gas Dominance in Qubits, Bipartite
Anti-Diamagnetic Breakdown in Qudits, and Chiral
Flux Rigidity on K4
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
We introduce and analyze Gauge-Twisted SU(d) Quantum Max-Cut: given a positively edgeweighted simple graph G = (V, E, w) and a unitary gauge connection U = {Ue ∈ PSU(d)}e∈E ,
define the gauge-covariant antiferromagnetic swap Hamiltonian on (Cd )⊗V by
U
HG
:=

X
e=(u,v)∈E

we

e
I − SWAPU
e
,
2

∗
e
SWAPU
e (xu ⊗ yv ) := (Ue yv ) ⊗ (Ue xu ).

While diamagnetic inequalities dictate that gauge flux raises ferromagnetic ground-state energies
U
(λmin ), the antiferromagnetic maximum eigenvalue QMCd (G; U) := λmax (HG
) displays a sharp
structural phase transition between qubits (d = 2) and qudits (d ≥ 3). We prove five exact
theorems:
1. Universal Non-Abelian Loop-Gas Dominance in d = 2 (Theorem 2.1): For every
positively weighted graph G, every (possibly non-abelian) connection U ∈ SU(2)E , every
integer k ≥ 1, and every β > 0,


σz k
U k
Tr (HG
) ≤ Tr (HG
) ,

σz 
U
Tr eβHG ≤ Tr eβHG ,


σz
U
λmax HG
≤ λmax HG
,

proved via Temperley–Lieb cup factorization Ee = ϵUeT ∈ SU(2) and simultaneous loop
saturation by the symmetric cup E(iσz ) = −iσx .
2. Non-Abelian Bipartite Dichotomy and Asymptotic 2× Complete-Graph Law
in d = 2 (Theorem 2.2): For every connected positively weighted graph G, one has
maxU ∈SU(2)E QMC2 (G; U) > QMC2 (G; I) if and only if G is non-bipartite (combining
loop-gas dominance with Wielandt’s theorem via an explicit (2r + 1)-step odd-cycle configuration loop). On Kn , maxU QMC2 (Kn ; U) = ⌊n2 /4⌋, exactly doubling the untwisted
QMC2 (Kn ; I) ∼ n2 /8 asymptotically.
3. Color-Triangle Z2 Cohomological Obstruction in d ≥ 3 (Theorem 3.1): For every
MF
MF
d ≥ 2, abelian connections satisfy QMCd (G; U) ≤ λmax (HG
), where HG
is the universal
σz
MF
sign-free swap Hamiltonian. Whereas HG = HG is always gauge-realizable in d = 2,
for every d ≥ 3 the Z2 color-triangle obstruction (s0 s1 )(s1 s2 )(s2 s0 ) = 1 ̸= (−1)3 forbids
MF
realizing HG
by any abelian connection on any 3-color sector.
4. Infinite Bipartite Anti-Diamagnetic Breakdown in d ≥ 3 (Theorem 4.1): Shattering the d = 2 bipartite rigidity, for every
odd d ≥ 3 on the bipartite even cycle Cd+1 ,

2π
untwisted QMCd (Cd+1 ; I) = d + cos d+1
(via Schur–Weyl duality and the Caputo–Liggett–

π
Richthammer theorem), whereas a single-color π-flux attains d−1+2 cos d+1
via an explicit


π
π
Slater-antisymmetrized eigenvector, yielding strict gain 2 cos d+1 1 − cos d+1
> 0. Bi√

partite breakdown also holds in even dimension d = 4 on C6 ( 7+2 13 < QMC4 (C6 ; π-flux)).
5. Exact Chiral Flux Rigidity on K4 for d = 3 (Theorem 5.1): In the 6-dimensional
antisymmetrized (1, 1, 2) octahedral block H6 (t1 , t2 , t3 ) = 3I6 + M (t1 , t2 , t3 ) of K4 , an exact

1


antipodal
√ forces symmetric spectrum {±µ1 , ±µ2 , ±µ3 }
P 2particle-hole involution SM S = −M
µj = 3, proving λmax (H6 ) ≤ 3 + 3 with equality if and only if (t1 , t2 , t3 ) ≡
with
±( π2 , − π2 , π2 ) (mod 2π) (chiral ±π/2 tetrahedral face flux). Across the entire 81-dimensional
Hilbert space (C3 )⊗4 , this
strictly beats all 43 = 64 real projective diagonal (Z22 )3 gauges:
√
√
7+ 5
4 = QMC3 (K4 ; I) < 2 = max(Z22 )3 QMC3 (K4 ) < 3 + 3 = QMC3 (K4 ; chiral) < 5 =
MF
λmax (HK
).
4
√
All finite algebraic, combinatorial, Gaussian-integer, Z[ 2], cleared-denominator, and 6 × 6
chiral-octahedron kernel witnesses (22 theorems, zero sorry, zero Mathlib dependencies, core
axioms only) are formally checked in Lean 4.36.0, complemented by an AST-audited zero-float
exact SymPy verification suite covering all finite-graph spectral, Young-seminormal, and Sturm
root-counting certificates.

MSC 2020: 82B20, 81P45, 05C50, 15A42, 20C30.
Keywords: Quantum Max-Cut, gauge-twisted Heisenberg model, loop-gas representation,
Temperley–Lieb algebra, diamagnetic inequality, bipartite rigidity, chiral flux phase, Perron–
Frobenius theory.

1

Introduction

The SU(d) Quantum Max-Cut problem (QMCd ) asks for the maximum eigenvalue of the antiferromagnetic swap Hamiltonian
I
HG
:=

X

we Pe− ,

Pe− :=

e=(u,v)∈E

I − SWAPe
,
2

acting on the n-qudit Hilbert space (Cd )⊗V of a positively edge-weighted simple graph G = (V, E, w)
with we > 0 [6, 2, 4]. In parallel, equipping graphs and simplicial complexes with unitary gauge
connections U = {Ue ∈ U(d)}e∈E has revealed dramatic spectral phenomena in connection
Laplacians, flux phases, and curved trickling-down expanders [7, 9, 5].
This paper merges these two frameworks by introducing Gauge-Twisted SU(d) Quantum
Max-Cut.
Definition 1.1 (Gauge-twisted swap and SU(d) Quantum Max-Cut). Let G = (V, E, w) be a
simple graph on n = |V | vertices with positive edge weights we > 0, oriented arbitrarily on each
∗
edge e = (u, v) ∈ E. Given a unitary connection U = {Ue ∈ U(d)}e∈E (with U(v,u) = U(u,v)
), define
d ⊗V acting on sites u, v by
e
the gauge-twisted swap operator SWAPU
e on (C )
∗
∗
e
SWAPU
e (xu ⊗ yv ) := (Ue yv ) ⊗ (Ue xu ) = (Iu ⊗ Ue ) SWAPe (Iu ⊗ Ue )(xu ⊗ yv ),

(1)

and the identity on V \ {u, v}. The gauge-twisted antisymmetric projector and Gauge-Twisted
SU(d) Quantum Max-Cut Hamiltonian are
PeUe ,− :=

e
I − SWAPU
e
,
2

U
HG
:=

X

we PeUe ,− ,

U
QMCd (G; U) := λmax HG
.


(2)

e∈E

Three basic structural properties follow immediately from (1):
U depends only
(i) Projective invariance: Replacing Ue by eiϕ Ue leaves Ue∗ ⊗ Ue unchanged, so HG
on the projective class [Ue ] ∈ PSU(d) = U(d)/U(1) (hence we may always lift Ue ∈ SU(d)).
U
(ii) Local gauge covariance: For any local unitary gauge g = (gv )v∈V ∈ U(d)V , conjugating HG
N
U depends only
by v∈V gv transforms U(u,v) 7→ gv U(u,v) gu∗ . Consequently, the spectrum of HG
on the conjugacy classes of cycle holonomies; in particular, fixing any spanning tree T ⊂ E,
we may gauge-transform Ue = Id for all e ∈ T , leaving β1 (G) = |E| − n + c(G) non-tree gauge
variables.

2


Ue 2
Ue ∗
(iii) Positive semidefiniteness and local monogamy: Because (SWAP
e ) = I and (SWAPe ) =
d n−2
Ue
U
,−
U
e
SWAPe , each Pe
is an orthogonal projector of rank 2 d
, so HG ≥ 0. Moreover, since
any star K1,∆ is a tree, local star-monogamy bounds are gauge-invariant.
U ), diamagnetic positivity holds trivially:
For the ferromagnetic ground state λmin (HG
U
I
λmin (HG ) ≥ 0 = λmin (HG ) (achieved by any product state |ψ⟩⊗n ). For the antiferromagU ), however, gauge flux acts anti-diamagnetically by
netic maximum QMCd (G; U) := λmax (HG
defrustrating geometric and fermionic sign obstructions, revealing a striking dimensional chasm
between d = 2 and d ≥ 3. Table 1 and Figure 1 summarize our five main theorems.

Table 1: Summary of exact Gauge-Twisted SU(d) Quantum Max-Cut laws proved in this work.
Dimension

Graph / Class

d=2
d=2
d=2
d=2
d≥3
Odd d ≥ 3
Even d = 4
d=3

E

Any weighted G, any U ∈ SU(2)
Connected G (bipartite dichotomy)
Complete graph Kn (n ≥ 2)
K3 , C5 , Diamond
Any G, any abelian U
Bipartite even cycle Cd+1
Bipartite cycle C6
Complete graph K4

Untwisted QMCd (G; I) vs. Twisted QMCd (G; U)

Reference

σz
σz k
U k
)
) ), λmax ≤ λmax (HG
Tr((HG
) ) ≤ Tr((HG

Thm. 2.1
Thm. 2.2(a)
Thm. 2.2(b)
Sec. 2
Thm. 3.1
Thm. 4.1(a)
Thm. 4.1(b)
Thm. 5.1

maxSU(2)E QMC2 (G; U) > QMC2 (G; I) ⇐⇒ G non-bipartite
n(n+2)
(even) / (n−1)(n+3)
(odd) → ⌊n2 /4⌋ (2× asymp.)
8
√8
√
√
3
4+ 5
K3 : 2 → 2; C5 : 2 → 2 + 2; Diamond: 3 → 2 + 2
MF
QMCd (G; U) ≤ λmax (HG
), PeMF unachievable by diagonal Ue
2π
π
d + cos d+1
< d − 1 + 2 cos d+1
(breaks bipartite rigidity)
√
7+ 13
≈
5.3028
<
QMC
(C
;
diag(1,
1, −1, −1))
6
4
2
√
√
4 < 7+2 5 (all 64 (Z22 )3 ) < 3 + 3 (chiral ± π2 ) < 5 (MF)

QMC2 (Kn )
13

λmax on K4 (d = 3)
σz -gauge ⌊n2 /4⌋

10

chiral gap

6

√
7+ 5
(all Z2 )
2

4 (untwisted)

Untwisted ∼ n2 /8

2

MF
5 (HK
)
√4
3 + 3 (chiral ± π2 )

3
4
5
6
7 n
(a) Qubits (d = 2): 2× gain on Kn

(b) Qutrits (d = 3): Chiral flux on K4

Figure 1: (a) In qubits (d = 2), the constant σz -gauge universally maximizes all power traces and
λmax over all non-abelian SU(2)E connections, asymptotically doubling QMC2 (Kn ) from n2 /8 to
MF (5) from the
⌊n2 /4⌋. (b) In qutrits (d = 3) on K4 , a Z2 color-triangle obstruction separates HK
4
√
unique time-reversal-breaking chiral ± π2 optimum (3 + 3), which in turn strictly beats every real
√

Z2 diagonal gauge ( 7+2 5 ) and the untwisted baseline (4).

2

Qubits (d = 2): Universal Non-Abelian Loop-Gas Dominance
and Bipartite Dichotomy

In dimension d = 2, the gauge-twisted antisymmetric projector PeUe ,− has rank 1 on C2 ⊗ C2
and admits a Temperley–Lieb cup–cap factorization [11, 1] with SU(2) parallel transport. This
produces a non-abelian dominance inequality governing not only λmax , but every positive power
trace and the thermal partition function at all temperatures.
Theorem 2.1 (Universal Non-Abelian Loop-Gas Dominance in d = 2). Let G = (V, E, w) be
any simple graph with positive edge weights we > 0, let U = {Ue ∈ SU(2)}e∈E be any (possibly
σz
non-abelian) unitary connection, and let HG
denote the Hamiltonian with constant connection

3


Ue ≡ iσz ∈ SU(2) (equivalently Ue ≡ σz in PSU(2)), namely
σz
HG
=

X

we

e=(u,v)∈E

I + Xu Xv + Yu Yv − Zu Zv
.
4

Then for every integer k ≥ 1 and every inverse temperature β > 0,


U
Tr HG

k 


σz
≤ Tr HG

k 

U

Tr eβHG

,


σz

U
λmax HG

≤ Tr eβHG ,


σz
.
≤ λmax HG


(3)

!

P
0 1
Proof. Let ϵ :=
∈ SU(2), so the two-qubit singlet is |Ψ− ⟩ = √12 1a,b=0 ϵab |a, b⟩. For any
−1 0
Ue ∈ SU(2), Definition 1.1 gives

PeUe ,− = (Iu ⊗ Ue ) |Ψ− ⟩⟨Ψ− | (Iu ⊗ Ue∗ ) = |se ⟩⟨se |,
where |se ⟩ := √12

a,b=0 (Ee )ab |a, b⟩ with the 2 × 2 cup matrix

P1

Ee := ϵ UeT ∈ SU(2).
Indeed, since ϵ ∈ SU(2) and UeT ∈ SU(2), their product Ee lies in SU(2), and the matrix entries of
PeUe ,− on sites (u, v) are
1
(Ee )au ,av (Ee )bu ,bv .
2

PeUe ,− au ,av ; bu ,bv =


(4)

U )k over all edge words e = (e , . . . , e ) ∈ E k :
Now expand Tr (HG
1
k


U
Tr HG

k 

=

 U ,− U ,−
e
e

we1 · · · wek Tr Pe1 1 Pe2 2

X

Ue ,−

· · · Pe k k


.

e=(e1 ,...,ek )∈E k
Ue ,−

Ue ,−

Fix a word e = (e1 , . . . , ek ). By (4), the trace Tr(Pe1 1 · · · Pek k ) is the tensor contraction of a
closed 2-regular loop diagram on V × (Z/kZ) (the Temperley–Lieb / Aizenman–Nachtergaele loop
gas [1]), decomposing into L(e) disjoint closed loops γ1 , . . . , γL(e) . Each edge insertion er creates
one “cup” contraction (Eer )au ,av (pointing forward in the trace index) and one “cap” contraction
(Eer )bu ,bv (pointing backward). Following any closed loop γ around the cylinder, each vertical
site wire connects a cup index to a cap index; consequently, γ traverses an even number 2ℓγ of
horizontal arcs alternating strictly between cups (contributing Eer if crossed u → v or EeTr if crossed
v → u) and caps (contributing Eer or Ee∗r ). Since SU(2) is closed under transposition, entrywise
conjugation, adjoint, and multiplication, the ordered holonomy product Wγ around γ lies in SU(2)
(in particular, | Tr(Wγ )| ≤ 2; if a site v ∈ V is untouched by e, its trivial vertical loop contributes
Tr(I2 ) = 2). Therefore, for every word e ∈ E k ,
 U ,−
e

Tr Pe1 1

Ue ,−

· · · Pe k k

L(e)


= 2−k

Y

Tr(Wγj ) ≤ 2L(e)−k .

(5)

j=1

!

Finally, evaluate the same contraction for the constant connection Ue ≡ iσz =
Its cup matrix is

i 0
0 −i

∈ SU(2).

!

E(iσz ) = ϵ (iσz )

T

=

0 −i
−i 0

= −iσx ,

which is symmetric (E T = E) and satisfies E E = (−iσx )(+iσx ) = +I2 (and E ∗ = E). Consequently, regardless of the crossing direction on any cup or cap, every cup–cap pair along every loop
4


γ multiplies to (−iσx )(+iσx ) = +I2 , so Wγ = (+I2 )ℓγ = +I2 and Tr(Wγ ) = +2 simultaneously on
every loop of every word e ∈ E k . Thus


Tr Peiσ1 z ,− · · · Peiσk z ,−


= 2L(e)−k ≥

 U ,−
e

Tr Pe1 1

Ue ,−

· · · Pek k


.

Multiplying by we1 · · · wek > 0, summing over e ∈ E k , and applying the triangle inequality (noting
U )k ) ≥ 0 while individual word traces need not be real) gives
Tr((HG


U
Tr HG

k 

=

k
Y

we1 · · · wek Tr

X

X


PeUrer ,−


r=1

e∈E k

≤

PeUrer ,−

k
Y

we1 · · · wek Tr


σz
≤ Tr HG

k 

,

r=1

e∈E k

k

β
k
proving the first inequality of (3). Expanding eβH = ∞
k=0 k! H yields the partition-function
U
inequality for all β > 0, and because HG ≥ 0, taking k-th roots and letting k → ∞ gives
σz
U ) = lim
U k 1/k ≤ λ
λmax (HG
max (HG ).
k→∞ (Tr((HG ) ))

P

Theorem 2.2 (Non-Abelian Bipartite Dichotomy and 2× Complete-Graph Enhancement in d = 2).
Let G = (V, E, w) be a connected simple graph on n ≥ 2 vertices with positive edge weights we > 0.
(a) Exact Bipartite Dichotomy:
max

U ∈SU(2)E

QMC2 (G; U) > QMC2 (G; I)

⇐⇒

G is non-bipartite.

In particular, on every bipartite graph G = (A⊔B, E, w), the untwisted Hamiltonian maximizes
U
U ) over all non-abelian connections U ∈ SU(2)E .
both Tr(eβHG ) and λmax (HG
(b) Exact Complete-Graph Law: For every unweighted complete graph Kn (n ≥ 2),
$

max

U ∈SU(2)E(Kn )

QMC2 (Kn ; U) = λmax HKn

σz 

=

%

n2
,
4

whereas QMC2 (Kn ; I) = n(n+2)
for even n and (n−1)(n+3)
for odd n. Hence gauge twisting
8
8
strictly increases QMC2 (Kn ) for all n ≥ 3 and achieves an exact asymptotic 2× enhancement,
matching the classical MaxCut(Kn ) = ⌊n2 /4⌋.
(v)

Proof. Proof of (a). If G = (A ⊔ B, E, w) is bipartite, let ZB := v∈B σz (the Marshall–Lieb–
Mattis bipartite sublattice rotation [8]). Every edge (u, v) ∈ E has one endpoint in A and one in
σz
σz
∗ = I ⊗ I while Z SWAP
∗
I ∗
B, so ZB (Iu ⊗ Iv )ZB
u
v
B
(u,v) ZB = SWAP(u,v) , hence ZB HG ZB = HG . By
N

U

σz

I

U) ≤ λ
I
E
Theorem 2.1, Tr(eβHG ) ≤ Tr(eβHG ) = Tr(eβHG ) and λmax (HG
max (HG ) for all U ∈ SU(2) .
Conversely, suppose G is connected and non-bipartite, and let C = (v0 , v1 , . . . , v2r , v0 ) (r ≥ 1)
P
be an odd cycle in G. For any coloring c ∈ {0, . . . , d − 1}V , write CutG (c) := e=(u,v)∈E:cu ̸=cv we
I and H σz commute with total magnetization N = P
for its weighted cut value. Both HG
1
v∈V |1⟩⟨1|v ,
G
decomposing into occupation sectors Hm = span{|z⟩ : |z| = m} for m ∈ {0, 1, . . . , n}. On the trivial
I ) since E ̸= ∅). Fix any m ∈ {1, . . . , n − 1}.
sectors m ∈ {0, n}, both operators vanish (0 < λmax (HG
In the computational basis of Hm :
σz
1
I|
• Both HG
Hm and HG |Hm have identical strictly positive diagonal entries 2 CutG (z) > 0
(since G is connected and 1 ≤ m ≤ n − 1);
• Every off-diagonal transition z → z ′ along an edge e = (u, v) with zu ̸= zv has matrix entry
σz
1
I|
− 21 we in HG
Hm and + 2 we > 0 in HG |Hm .
σz
Because G is connected, the m-particle exchange graph on Hm is connected, so HG
|Hm is an
irreducible non-negative matrix. We claim that Hm contains a closed odd-length cycle of adjacent
swaps along C. Indeed, since 1 ≤ m ≤ n − 1, choose a configuration z (0) ∈ Hm having p ≥ 1

5


particles and q ≥ 1 holes on the 2r + 1 vertices of C (e.g., place a particle at v0 , a hole at v1 , and
distribute the remaining m − 1 particles arbitrarily on V \ {v0 , v1 }), and arrange them contiguously
on C with particles at {v0 , . . . , vp−1 } and holes at {vp , . . . , v2r }. Now execute the following closed
loop of adjacent swaps on C:
1. Slide the particle at vp−1 right across all q holes to v2r (q swaps);
2. Shift each remaining particle vp−2 , . . . , v0 one step right to vp−1 , . . . , v1 (p − 1 swaps);
3. Move the particle at v2r across the wrap edge (v2r , v0 ) to v0 (1 swap).
This returns exactly to z (0) in q + (p − 1) + 1 = p + q = 2r + 1 (odd) swaps! Along this
σz
I|
2r+1 =
odd cycle, the product of off-diagonal sign ratios between HG
Hm and HG |Hm is (−1)
−1 ̸= +1. By Wielandt’s theorem [12] (the equality condition of Perron–Frobenius), equality
σz
σz
I|
I
iθ
∗
λmax (HG
Hm ) = λmax (HG |Hm ) =: ρ > 0 would require HG |Hm = e D(HG |Hm )D for some
iθ
diagonal unitary D and e ∈ U(1); comparing the identical strictly positive diagonal entries
1
iθ
2 CutG (z) > 0 forces e = +1, which is contradicted by the odd-cycle sign product −1. Hence
σz
I|
λmax (HG
Hm ) < λmax (HG |Hm ) strictly for every m ∈ {1, . . . , n − 1}. Taking the maximum over
σz
m yields QMC2 (G; I) < λmax (HG
) = maxU ∈SU(2)E QMC2 (G; U).
P
Proof of (b). Let S = (Sx , Sy , Sz ) = 12 nv=1 ⃗σv be the total spin operator on (C2 )⊗n . Using
P
P
n
2
2
2
i<j (Xi Xj + Yi Yj ) = 2(S − Sz ) − nI and
i<j Zi Zj = 2Sz − 2 I, we obtain
1
σz
=
HK
n
4


n(n − 1)
n 
I + 2(S2 − Sz2 ) − nI − 2Sz2 − I
2
2


1
=
4

n2 − 2n
I + 2S2 − 4Sz2 .
2
!

Since the joint spectrum of (S2 , Sz ) satisfies S2 ≤ n2 ( n2 + 1) and |Sz | ≥ 0 (for even n) or |Sz | ≥ 12
(for odd n), with equality attained in the symmetric Dicke state |S = n2 , Sz = 0⟩ (n even) or
|S = n2 , Sz = 21 ⟩ (n odd), we obtain
σz 

λmax HKn



2
2
2
 1 n −2n + n +2n = n ,
4
2
2
4
=

 1 n2 −2n
n2 +2n
n2 −1
4

2

+

2

−1 =

4

2

2

n even,
,

n odd,

$

=

%

n2
.
4

I = 1 n(n−1) I − (2S2 − 3n I) = n +2n−4S is maximized at minimal spin S = 0
By contrast, HK
4
2
2
8
n


(n even, giving n(n+2)
) or S = 12 (n odd, giving (n−1)(n+3)
). Theorem 2.1 concludes the proof.
8
8
σz
Remark 2.3 (Explicit small non-bipartite benchmarks
in d = 2). Exact SymPy evaluation of HG
√
√
√
confirms QMC2 (K3 ) : 23 → 2, QMC2 (C5 ) : 4+2 5 → 2 + 2, and QMC2 (Diamond) : 3 → 2 + 2.

3

Qudits (d ≥ 3): The Color-Triangle Z2 Obstruction

σz
Why does the universal dominance of HG
break down once d ≥ 3? Define on (Cd )⊗V the
MF in the computational basis {|c , . . . , c ⟩ :
universal sign-free (Marshall) swap Hamiltonian HG
1
n
cv ∈ {0, . . . , d − 1}} by setting, on each edge e = (u, v):


1


2,

c′ = c and cu ̸= cv ,
⟨c′ |PeMF |c⟩ := + 21 , c′ = τuv (c) and cu ̸= cv ,


0,
otherwise,

MF
HG
:=

X

we PeMF .

e∈E

Theorem 3.1 (Abelian Kato–Simon Bound and Color-Triangle Z2 Cohomological Obstruction).
Let G = (V, E, w) be any positively weighted simple graph and let d ≥ 2.
(a) For every diagonal (abelian) unitary connection U = {diag(eiϕ0 (e) , . . . , eiϕd−1 (e) )}e∈E ,
MF
QMCd (G; U) ≤ λmax HG
.


(6)

MF = H σz is realized by the constant unitary connection U ≡ σ . For
(b) For d = 2, HG
e
z
G
every d ≥ 3, however, no diagonal unitary Ue can realize PeMF on any three distinct colors

6


{a, b, c} ⊂ {0, . . . , d − 1}: the off-diagonal swap sign on pair (a, b) is −ei(ϕa −ϕb ) , and setting
−ei(ϕa −ϕb ) = −ei(ϕb −ϕc ) = −ei(ϕc −ϕa ) = +1 yields the Z2 coboundary contradiction
1 = ei(ϕa −ϕb ) ei(ϕb −ϕc ) ei(ϕc −ϕa ) = (−1)3 = −1.
Proof. For a diagonal connection Ue = diag(eiϕ0 (e) , . . . , eiϕd−1 (e) ), Definition 1.1 acts on computational basis states |c⟩ by preserving occupation numbers: if cu = cv , then PeUe ,− |c⟩ = 0; if cu ̸= cv ,
then
1
1
PeUe ,− |c⟩ = |c⟩ − ei(ϕcu (e)−ϕcv (e)) |τuv (c)⟩.
2
2
U equals that of H MF , while every off-diagonal entry satisfies
Hence every diagonal entry of HG
G
′
U
′
MF
|⟨c |HG |c⟩| = ⟨c |HG |c⟩. By the triangle inequality (discrete Kato–Simon inequality [10]), for
every unit vector |ψ⟩,
U
MF
MF 
⟨ψ|HG
|ψ⟩ ≤ ⟨|ψ||HG
||ψ|⟩ ≤ λmax HG
,

proving (a). Part (b) follows immediately by multiplying the three phase conditions around the
triangle of colors {a, b, c}.

4

Bipartite Anti-Diamagnetic Breakdown in Qudits (d ≥ 3)

Theorem 2.2(a) showed that in d = 2, bipartite graphs are completely rigid under all SU(2) gauge
connections. We now prove that this bipartite rigidity shatters in every odd dimension d ≥ 3 (with
exact closed-form eigenvalues on Cd+1 ), and also breaks in even dimension d = 4 on C6 .
Theorem 4.1 (Infinite Bipartite Anti-Diamagnetic Breakdown in d ≥ 3). (a) All odd d ≥ 3
on the bipartite cycle Cd+1 : Let d ≥ 3 be odd and set n := d + 1 (even), so the cycle Cn
is bipartite. Then:
2π
QMCd (Cd+1 ; I) = d + cos
,
d+1


π
QMCd (Cd+1 ; Uwrap = diag(1, . . . , 1, −1)) ≥ d − 1 + 2 cos
,
d+1


(7)
(8)

with strict bipartite anti-diamagnetic gain
π
π
1 − cos
> 0.
d+1
d+1
√
√
√
2
π
Explicitly: C4 (d = 3): 3 < 2+ 2; C6 (d = 5): 11
<
4+
3;
C
(d
=
7):
7+
8
2
2 < 6+2 cos 8 .
(b) Even dimension d = 4 on the bipartite cycle C6 : Equipping the wrap edge (5, 0) of
C6 with Uwrap = diag(1, 1, −1, −1) yields an explicit rational vector in the antisymmetrized
√
(1, 1, 2, 2) sector whose Rayleigh quotient strictly exceeds QMC4 (C6 ; I) = 7+2 13 ≈ 5.30278.


QMCd (Cd+1 ; π-flux) − QMCd (Cd+1 ; I) ≥ 2 cos


Proof. Proof of (a). First we establish (7). By Schur–Weyl duality on (Cd )⊗n (n = d + 1),
P
e
the untwisted Hamiltonian HCI n = e∈E(Cn ) I−SWAP
decomposes over partitions λ ⊢ n with
2
ℓ(λ) ≤ d. By Young-diagram conjugation duality λ ↔ λ′ (which negates every transposition
SWAPe 7→ −SWAPe [4]),


λmax HCI n λ




I − SWAPe 
= |E(Cn )| − λmin 
.
2
′
λ
e∈E(C )
X

n

Because ℓ(λ) ≤ n − 1, the conjugate partition λ′ is never the trivial partition (n) (it has at least
two rows). By the Caputo–Liggett–Richthammer theorem proving Aldous’s spectral gap conjecture
P
e
[3], the minimum spectral gap of the interchange process e I−SWAP
over all nontrivial irreps
2
′
λ ̸= (n) of Sn is attained in the standard (n − 1)-dimensional representation λ′ = (n − 1, 1), where
7


it equals 12 λ2 (LCn ) (half the algebraic connectivity of the combinatorial Laplacian LCn ). Since
λ2 (LCn ) = 2 − 2 cos( 2π
n ), we obtain
2π
1
2 − 2 cos
QMCd (Cn ; I) = n −
2
n


2π
= d + cos
.
d+1


Now equip Cn (n = d + 1 even, d ≥ 3 odd) with the gauge Ue = Id on edges (0, 1), . . . , (n −
2, n − 1) and U(n−1,0) = diag(1, . . . , 1, −1) (assigning phase −1 to the last color ∗ and +1 to colors
0, 1, . . . , d − 2). Restrict to the occupation sector (1, . . . , 1, 2) containing one particle of each of the
m := d − 1 = n − 2 unique colors {0, . . . , d − 2} and two particles of color ∗. Since the gauge acts
identically
as +1 on {0, . . . , d − 2}, total antisymmetrization over {0, . . . , d − 2} defines an invariant
n
2 -dimensional subspace Vanti spanned by orthonormal Slater basis states |i, j⟩ (0 ≤ i < j ≤ n − 1),
where i, j are the positions of the two ∗ particles and the m = n − 2 unique colors occupy V \ {i, j}
in increasing order of site index.
Let us compute the action of HCπn on |i, j⟩ across each edge (u, v) of Cn :
• If {u, v} = {i, j} (both ∗): P(u,v) |i, j⟩ = 0.
• If {u, v} ∩ {i, j} = ∅ (two unique colors): any transposition of two distinct fermions in a
Slater determinant gives sign −1, and the gauge phase between unique colors is +1, so
P(u,v) |i, j⟩ = +|i, j⟩.
• If exactly one of u, v lies in {i, j}: the diagonal term is + 12 |i, j⟩, and the off-diagonal swap
moves the ∗ particle across one unique color to a new pair |i′ , j ′ ⟩ with coefficient − 12 η(u,v) . For
every non-wrap edge (u, u + 1), swapping a ∗ particle with an adjacent unique color preserves
the relative order of all m unique colors, so η(u,u+1) = +1. On the wrap edge (n − 1, 0),
however, moving a unique color from site 0 to site n − 1 (or vice versa) cyclically shifts
the m = n − 2 unique colors by one position, incurring the Slater sign (−1)m−1 = (−1)n−3 .
Because d is odd, n − 3 = d − 2 is odd, so (−1)n−3 = −1! Crucially, the π-flux gauge factor
eiπ = −1 on color ∗ multiplies this Slater sign to give η(n−1,0) = (−1)(−1) = +1!
Thus every adjacent swap in Vanti has uniform off-diagonal matrix element − 21 , and every state
|i, j⟩ has identical diagonal entry n − 2 (if i, j are adjacent on Cn : (n − 3) · 1 + 2 · 12 + 1 · 0 = n − 2;
if non-adjacent: (n − 4) · 1 + 4 · 12 = n − 2).
Now define the explicit non-zero vector |ψ⟩ ∈ Vanti by
ψi,j := (−1)i+j sin


π(j − i)
n


(0 ≤ i < j ≤ n − 1).

Check (HCπn ψ)i,j in all three cases (writing δ := j − i ∈ {1, . . . , n − 1}):
1. Non-adjacent (2 ≤ δ ≤ n − 2): For 1 ≤ i < j ≤ n − 2, the four sorted neighbors are
(i ± 1, j) and (i, j ± 1), two with separation δ − 1 and two with δ + 1. When i = 0 (resp.
j = n − 1), moving across the wrap edge produces the sorted neighbor (j, n − 1) (resp. (0, i))
′
′
with separation n − 1 − δ; because n is even, (−1)i +j = −(−1)i+j still flips parity and
sin π(n−1−δ)
= sin π(δ+1)
n
n . Thus in every subcase,
(HCπn ψ)i,j = (n − 2)ψi,j + (−1)i+j ·


= n − 2 + 2 cos

π(δ − 1)
π(δ + 1)
1
2 sin
+ 2 sin
2
n
n


π
ψi,j .
n


2. Adjacent non-wrap (δ = 1, j = i + 1): The two neighbors are (i − 1, i + 1) and (i, i + 2)
for 1 ≤ i ≤ n − 3, (0, 2) and (1, n − 1) for i = 0, and (n − 3, n − 1) and (0, n − 2) for
i = n − 2; in all cases both neighbors have opposite parity and separation δ ′ ∈ {2, n − 2}
with sin π(n−2)
= sin 2π
n
n . Since sin(0) = 0, the two missing δ − 1 = 0 terms vanish identically,
1
2π
giving 2 · 2 sin n = 2 cos πn sin πn and hence the exact same eigenvalue n − 2 + 2 cos πn .
3. Adjacent wrap (δ = n − 1, (i, j) = (0, n − 1)): The two neighbors are (0, n − 2) and (1, n − 1),
′
′
both with δ ′ = n − 2 and (−1)i +j = −(−1)n−1 (opposite parity). Since sin(π) = 0,
π(n−1)
π
sin π(n−2)
= sin 2π
, giving the exact same eigenvalue n − 2 + 2 cos πn .
n
n = 2 cos n sin
n
8


π
2 π
Hence HCπn |ψ⟩ = (d − 1 + 2 cos d+1
)|ψ⟩, proving (8). Subtracting (7) via cos 2π
n = 2 cos n − 1 gives
π
π
π
1
2 cos n (1 − cos n ) > 0 (since n ≥ 4 =⇒ cos n ∈ [ √2 , 1)).

Proof of (b). For d = 4 on C6 , by Schur–Weyl duality the spectrum of HCI 6 on (C4 )⊗6
is the union of its spectra over the 9 Specht modules S λ of S6 with ℓ(λ) ≤ 4 (dimensions
P
≤ 16, verified with λ⊢6 (dim S λ )2 = 720). Exact rational Young seminormal form and
Sturm
√
7+ 13
root-counting in scripts/verify_gauge_twisted_qmc.py certify QMC4 (C6 ; I) =
(with
2
√

7+ 13
minimal polynomial λ2 − 7λ + 9 = 0 and all other eigenvalues strictly below 53
).
10 <
2
Under U(5,0) = diag(1, 1, −1, −1), restricting to the 90-dimensional subspace of sector (1, 1, 2, 2)
antisymmetrized in colors {0, 1}, exact rational power iteration constructs an explicit exact rational
T
v
vector v ∈ Q90 satisfying q := v vHT 90
∈ Q with 2q − 7 > 0 and (2q − 7)2 > 13, certifying
v
√

QMC4 (C6 ; π-flux) ≥ q > 7+2 13 with zero floating-point arithmetic.

5

Exact Chiral Flux Rigidity on K4 for Qutrits (d = 3)

In d = 2, Theorem 2.1 showed that the real Z2 connection Ue ≡ σz is always globally optimal.
In d = 3 on K4 , the color-triangle obstruction (Theorem 3.1) creates a far richer phenomenon:
time-reversal symmetry must be broken. A unique (up to complex conjugation) chiral tetrahedral
flux ±π/2 per triangular face strictly beats every real Z2 diagonal gauge.
Theorem 5.1 (Exact Chiral Flux Rigidity on K4 for d = 3). Consider the unweighted complete
graph K4 with d = 3 (qutrits). Fix the spanning tree T = {(0, 1), (0, 2), (0, 3)} with Ue = I3 on T ,
and consider the one-color U(1)3 gauge family
U(1,2) = diag(1, 1, eit1 ),

U(1,3) = diag(1, 1, eit2 ),

U(2,3) = diag(1, 1, eit3 )

(t1 , t2 , t3 ∈ R).

U to the subspace of
Let H6 (t1 , t2 , t3 ) = 3I6 + M (t1 , t2 , t3 ) denote the 6 × 6 restriction of HK
4
occupation sector (1, 1, 2) antisymmetrized in colors {0, 1} (indexed by the 6 pairs of color-2 sites
in order (0, 1), (0, 2), (0, 3), (1, 2), (1, 3), (2, 3), forming the line graph L(K4 ) = Octahedron). Then:
(a) Antipodal Particle-Hole Antisymmetry: Let S be the real symmetric orthogonal involution Sk,5−k = (1, −1, 1, 1, −1, 1)k (S = S T , S 2 = I6 ). For all (t1 , t2 , t3 ) ∈ R3 ,

S M (t1 , t2 , t3 ) S = −M (t1 , t2 , t3 ).

(9)

Consequently, the spectrum of M (t1 , t2 , t3 ) is symmetric, {±µ1 , ±µ2 , ±µ3 }, with exact characteristic polynomial
det(λI6 − M ) = λ6 − 3λ4 + c2 (t1 , t2 , t3 )λ2 + c0 (t1 , t2 , t3 ),

(10)

where c2 (t1 , t2 , t3 ) = 23 + 12 cos(t1 + t3 ) + cos(t1 − t2 ) + cos(t2 − t3 ) ≥ 0.
3
(b) Unique
√ Chiral Global Optimum on H6 : For all (t1 , t2 , t3 ) ∈ R , λmax (H6 (t1 , t2 , t3 )) ≤
3 + 3, with equality if and only if


(t1 , t2 , t3 ) ≡


π π π
,− ,
2
2 2


π π π
− , ,−
2 2
2


or


(mod 2π),

corresponding to uniform chiral flux ± π2 through all four triangular faces of K4 , where the
characteristic polynomial collapses to det(λI6 − H6 ) = (λ − 3)4 (λ2 − 6λ + 6).
(c) Strict Separation Over All 64 Real Projective Diagonal (Z22 )3 Gauges: For every real
Z2 choice t1 , t2 , t3 ∈ {0, π}, the sign-product obstruction cos(t1 + t3 ) cos(t1 − t2 ) cos(t2 − t3 ) =
+1 forces c2 ≥ 1. Across the entire 81-dimensional Hilbert space (C3 )⊗4 and all 43 = 64
projective diagonal (Z22 )3 gauges on E(K4 ) \ T ,
√
7+ 5
4 = QMC3 (K4 ; I) <
= max QMC3 (K4 ; U)
2
U ∈(Z22 )3
√
MF 
< 3 + 3 = QMC3 (K4 ; chiral) < 5 = λmax HK
.
4
9


Proof. Write zk := eitk (k = 1, 2, 3) on the unit circle (z̄k = zk−1 ). Each of the 6 basis states
|i, j⟩ of H6 has 1 edge between the two color-2 sites (contributing 0), 1 edge between the two
antisymmetrized unique colors {0, 1} (contributing +1), and 4 mixed edges (each contributing + 12
diagonally), so every diagonal entry of H6 equals 1 + 4 · 12 = 3. Applying Definition 1.1 directly
and tracking the Slater sign flip whenever a unique color jumps past the other unique color gives
the exact 6 × 6 Hermitian matrix 2M (z1 , z2 , z3 ):
0
−z̄1 z̄2
−1
1
0
−z1
0
−z̄3 −1
0
1 


 z
0
0
−1
1 
 2 −z3

2M (z1 , z2 , z3 ) = 
.
 −1 −1
0
0
−z̄3 −z̄2 


 1
0
−1 −z3
0
−z̄1 
0
1
1
−z2 −z1
0




Direct entrywise matrix multiplication verifies (9): S M (z1 , z2 , z3 ) S = −M (z1 , z2 , z3 ) identically
in (z1 , z2 , z3 ). Because M is Hermitian, M = M T has the exact same spectrum as M , while
SM T S = −M implies that M and −M are unitarily similar; hence the eigenvalues of M come
in exact opposite pairs {±µ1 , ±µ2 , ±µ3 } (µ1 ≥ µ2 ≥ µ3 ≥ 0), forcing all odd powers of λ in
det(λI6 − M ) to vanish identically.
Next, every row of 2M has exactly 4 unit-modulus entries, so Tr((2M )2 ) = 24, i.e. Tr(M 2 ) = 6.
Therefore
2(µ21 + µ22 + µ23 ) = Tr(M 2 ) = 6 =⇒ µ21 + µ22 + µ23 = 3,
√
4
which proves both the
√ coefficient −3 of√λ in (10) and the sharp universal upper bound µ21 ≤ 3,
i.e. λmax (H6 ) ≤ 3 + 3. Equality µ1 = 3 holds if and only if µ2 = µ3 = 0, which (since µj ≥ 0) is
equivalent to vanishing of the elementary symmetric sum c2 = µ21 µ22 + µ21 µ23 + µ22 µ23 = 0. Symbolic
expansion of the λ2 -coefficient of det(λI6 − M ) (machine-checked in SymPy) gives
c2 (t1 , t2 , t3 ) =


3 1
+
cos(t1 + t3 ) + cos(t1 − t2 ) + cos(t2 − t3 ) .
2 2

Thus c2 = 0 ⇐⇒ cos(t1 +t3 ) = cos(t1 −t2 ) = cos(t2 −t3 ) = −1 ⇐⇒ t1 −t2 ≡ t2 −t3 ≡ t1 +t3 ≡ π
(mod 2π). Adding t1 − t2 ≡ π and t2 − t3 ≡ π yields t1 − t3 ≡ 0, and adding t1 + t3 ≡ π gives
2t1 ≡ π (mod 2π), whose unique solutions modulo 2π are (t1 , t2 , t3 ) ≡ ±( π2 , − π2 , π2 ). At both chiral
points, (2M )3 = 12(2M ) (verified in Lean 4), giving det(λI6 − H6 ) = (λ − 3)4 (λ2 − 6λ + 6) and
confirming (a) and (b).
For (c), when t1 , t2 , t3 ∈ {0, π} with signs sk = eitk ∈ {±1}, we have (s1 s3 )(s1 s2 )(s2 s3 ) =
(s1 s2 s3 )2 = +1, so at most two of the three cosines equal −1 and c2 ≥ 32 + 12 (−1 − 1 + 1) = 1.
Across the full 81-dimensional Hilbert space (C3 )⊗4 , exhaustive zero-float polynomial division
and Sturm root-counting over all occupation sectors of all 64 projective diagonal (Z22 )3 gauges
(reduced via S3 color orbits in scripts/verify_gauge_twisted_qmc.py) divides√out every factor
of x2 − 7x + 11 (attained on (I3 , I3 , I3 , I3 , I3 , diag(1, 1, −1)) with largest root 7+2 5 ) and certifies
√

7+ 5
that every remaining eigenvalue lies strictly below 461
100 <
2 , establishing the exact equality
√

max(Z2 )3 QMC3 (K4 ; U) = 7+2 5 with zero gap. By the same zero-float procedure across all 15
2
nontrivial occupation sectors (plus the 3 monochromatic zero sectors, total dimension 81) of the
chiral gauge (t1 , t2 , t3 ) = ( π2 , − π2 , π2 ), dividing out x2 −6x+6 certifies that every remaining eigenvalue
√
lies strictly below 47
< 3 + 3, establishing the global 81-dimensional equality QMC3 (K4 ; chiral) =
10
√
3 + 3. Finally, QMC3 (K4 ; I) = 6 − 12 λ2 (LK4 ) = 4 (by Caputo–Liggett–Richthammer). For
MF , every computational basis state |c⟩ has non-negative row sum P ⟨c′ |H MF |c⟩ = Cut (c) ≤
HK
K4
c′
K4
4
Max-3-Cut(K4 ) = 5, with constant row sum 5 on the 12-dimensional (2, 1, 1) occupation sector
MF ) = 5.
(where the all-ones vector is an exact eigenvector of eigenvalue 5), proving λmax (HK
4
Remark 5.2 (Exploratory SU(3)E(K4 ) numerical check on K4 ). Exploratory numerical Riemannian
gradient ascent (outside the zero-float verification repository) over non-abelian connections U ∈
10


√
SU(3)E(K4 ) in the full 81-dimensional Hilbert space consistently converges to λmax = 3 + 3
without exceeding it, suggesting that the chiral ± π2 flux may be the global optimum over all of
SU(3)E(K4 ) ; proving or disproving this non-abelian upper bound on K4 (d = 3) remains Open
Problem 7.1 below.

6

Formal Verification and Reproducibility Scope

We separate explicitly what is formally verified in the Lean 4.36.0 kernel from what is verified by
exact symbolic computation and hand proof:
1. Standalone Lean 4.36.0 Kernel Suite: The files lean/GaugeTwistedQMC.lean and lean/
AuditAxioms.lean compile via lean -DwarningAsError=true with zero Mathlib dependencies,
zero sorry, zero floating-point arithmetic, and exclusively standard core axioms (propext,
Classical.choice, Quot.sound). Across 22 exported theorems, this suite formally proves:
• The SU(2) trace bound (Tr W )2 ≤ 4(|a|2 + |b|2 ), symplectic invariance U ϵU T = (det U )ϵ,
symmetry and positivity of E(iσz ) = −iσx (E T = E, E Ē = +I2 ), and skew-symmetry of
E(I2 ) = ϵ;
• Exact Kn formulas ⌊n2 /4⌋, strict 2× enhancement over untwisted QMC2 (Kn ; I) for all
n ≥ 3, and the Wielandt odd-cycle loop length q + (p − 1) + 1 = 2r + 1;
• The Z2 color-triangle obstruction (s0 s1 )(s1 s2 )(s2 s0 ) = 1 ̸= −1, the trigonometric gain
2k−1 = −1, and exact
identity 2c − 1 − (2c2 − 1) = 2c(1 − c) >√0, the Slater
√ wrap sign (−1)
π
kernel verification of (2HC4 )ψ = (4 + 2 2)ψ in Z[ 2];
• Exact kernel verification on the 6 × 6 chiral K4 matrix 2Mchiral over Z[i]: Hermiticity,
S 2 = I6 , S2M S = −2M , Tr((2M )2 ) = 24, minimal polynomial (2M )3 = 12(2M ), the
symmetric-spectrum bound µ21 ≤ 3D, the Z2√sign-product obstruction s1 s3 + s1 s2 + s2 s3 ≥
√
−1, and the strict radical hierarchy 4 < 7+2 5 < 3 + 3 < 5.
2. AST-Audited Zero-Float SymPy Suite (scripts/verify_gauge_twisted_qmc.py, tests/
test_gauge_twisted_qmc.py): Passes static AST audit (ZERO_FLOAT_AST_CLEAN) and 5/5
pytest checks, verifying: symbolic SU(2) cup factorization; exact K4 power-trace dominance for
k = 1, . . . , 4 against Pauli and 2T connections; symbolic bipartite equivalence ZB HCI 4 ZB = HCσz4
with arbitrary weights; exact K3 , K4 , K5 , C5 , Diamond (d = 2) eigenvalues; exact analytic
eigenvectors on C4 (d √
= 3), C6 (d = 5), C8 (d = 7); exact rational Young seminormal verification
7+ 13
of QMC4 (C6 ; I) = 2 and exact integer Rayleigh witness for C6 (d = 4); exact symbolic K4
(d = 3) antisymmetry and c2 (t1 , t2 , t3 ) formula; and zero-gap Sturm root-counting across all 81
dimensions of (C3 )⊗4 for all 64 projective diagonal (Z22 )3 gauges and the chiral ± π2 gauge.

7

Open Problems for Future Research

Open Problem 7.1 (Non-abelian vs. abelian optimality in d ≥ 3). In d = 2, Theorem 2.1 proves
that the abelian σz -connection dominates every non-abelian SU(2)E connection on every positively
weighted graph. In d ≥ 3, does there exist any positively weighted graph G for which a genuinely
MF ))?
non-abelian connection U ∈ SU(d)E √
strictly exceeds maxabelian QMCd (G; U) (or even λmax (HG
E(K
)
4
Conversely, is QMC3 (K4 ; U) ≤ 3 + 3 for every non-abelian U ∈ SU(3)
?
Open Problem 7.2 (Exact bipartite breakdown law for all even d ≥ 4). Theorem 4.1(a)
proves closed-form bipartite breakdown on Cd+1 for every odd d ≥ 3, and Theorem 4.1(b)
certifies breakdown in even dimension d = 4 on C6 . Does Cd+2 (with a balanced two-color πflux diag(1, . . . , 1, −1, . . . , −1)) exhibit strict bipartite anti-diamagnetic breakdown for every even
d ≥ 4?
Open Problem 7.3 (Chiral flux rigidity on Kn for d = n − 1 and higher-dimensional simplicial
complexes). On Kn with d = n − 1, untwisted QMCn−1 (Kn ; I) = n(n−2)
2  (by Caputo–Liggett–
Richthammer), while the antisymmetrized (1n−2 , 2) sector acts on the n2 -dimensional line graph
11


L(Kn ) (Johnson graph J(n, 2)). What is the exact global optimum over U(1)E(Kn ) for n ≥ 5,
and does time-reversal-breaking chiral flux remain strictly superior to all real Z2 gauges for every
n ≥ 4?
Acknowledgments and AI Disclosure. This work was conducted within the AIRR.SCIENCE
autonomous research framework. Exploratory computation, proof drafting, Lean 4 formalization,
and exact verification scripts were developed with the assistance of Google Antigravity, with every
formal identity machine-checked independently by the Lean 4.36.0 kernel and zero-float SymPy
test suite.

References
[1] M. Aizenman and B. Nachtergaele, Geometric aspects of quantum spin states, Comm. Math. Phys. 164
(1994), no. 1, 17–63.
[2] A. Anshu, D. Gosset, and K. Morenz, Beyond product state approximations for a quantum analogue
of Max Cut, in: 15th Conference on the Theory of Quantum Computation, Communication and
Cryptography (TQC 2020), LIPIcs 158, Schloss Dagstuhl, 2020, pp. 7:1–7:15.
[3] P. Caputo, T. M. Liggett, and T. Richthammer, Proof of Aldous’ spectral gap conjecture, J. Amer.
Math. Soc. 23 (2010), no. 3, 831–851.
[4] L. Eriksson, Schur–Weyl SU(d) Quantum Max-Cut: Aldous Conjugation Duality, Free-Fermion Breakdown, Exact Qutrit Closed Forms, and Littlewood–Richardson Dimensional Plateaus, AIRR.SCIENCE
Archive ARR-2026-00S7WT4NEK9VE9T0, 2026.
[5] L. Eriksson, Curved Gauge-Covariant Trickling-Down on Simplicial Complexes: Exact HolonomyTwisted Garland Duality, Breaking Oppenheim’s 1/2 Barrier, Equiangular Tight Frame Extremality,
and Dimensional Contraction, AIRR.SCIENCE Archive ARR-2026-6D5YJWNQWP8TSVGE, 2026.
[6] S. Gharibian and O. Parekh, Almost optimal classical approximation algorithms for a quantum generalization of Max-Cut, in: APPROX/RANDOM 2019, LIPIcs 145, Schloss Dagstuhl, 2019, pp. 31:1–31:17.
[7] E. H. Lieb, Flux phase of the half-filled band, Phys. Rev. Lett. 73 (1994), no. 16, 2158–2161.
[8] E. H. Lieb and D. Mattis, Ordering energy levels of interacting spin systems, J. Math. Phys. 3 (1962),
no. 4, 749–751.
[9] N. Macris and B. Nachtergaele, On the flux phase conjecture at half-filling: an improved proof, J. Stat.
Phys. 85 (1996), no. 5–6, 745–761.
[10] B. Simon, Kato’s inequality and the comparison of semigroups, J. Funct. Anal. 32 (1979), no. 1, 97–101.
[11] B. Tóth, Improved lower bound on the thermodynamic pressure of the spin 1/2 Heisenberg ferromagnet,
Lett. Math. Phys. 28 (1993), no. 1, 75–84.
[12] H. Wielandt, Unzerlegbare, nicht negative Matrizen, Math. Z. 52 (1950), 642–648.

12
