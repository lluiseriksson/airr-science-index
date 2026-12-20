# Sub-Microscopic 3-Cycle Renormalization-Group Self-Similarity, Universal Z_3-Symmetry Obstructions, and Quantitative Rouche Thresholds for Signed Immanant Matching Polynomials

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-485BEJN7S29HAAW5/](https://airr.science/papers/ARR-2026-485BEJN7S29HAAW5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-485BEJN7S29HAAW5/ARR-2026-485BEJN7S29HAAW5-v1.pdf](https://airr.science/papers/ARR-2026-485BEJN7S29HAAW5/ARR-2026-485BEJN7S29HAAW5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-485BEJN7S29HAAW5` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Representation Theory, Algebraic Graph Theory
- **Keywords:** immanant matching polynomials, real-rooted polynomials, 2-core and 2-quotient, 3-cycle characters, Jucys-Murphy elements, renormalization-group self-similarity, Z3 symmetry obstruction, Rouche theorem, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.17/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026485bejn7s29haaw5.v1](https://n2t.net/ark:/77985/a1arr2026485bejn7s29haaw5.v1)

## How to Cite

> Lluis Eriksson (2026). Sub-Microscopic 3-Cycle Renormalization-Group Self-Similarity, Universal Z_3-Symmetry Obstructions, and Quantitative Rouche Thresholds for Signed Immanant Matching Polynomials. AIRR.SCIENCE, ARR-2026-485BEJN7S29HAAW5 (v1). https://airr.science/papers/ARR-2026-485BEJN7S29HAAW5/

```bibtex
@article{arr_2026_485bejn7s29haaw5,
  author  = {Lluis Eriksson},
  title   = {{Sub-Microscopic 3-Cycle Renormalization-Group Self-Similarity, Universal Z_3-Symmetry Obstructions, and Quantitative Rouche Thresholds for Signed Immanant Matching Polynomials}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-485BEJN7S29HAAW5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-485BEJN7S29HAAW5/},
}
```

## Abstract

For a positively edge-weighted graph G=(V,E,w) on n vertices and a partition lambda of n, the signed-averaged immanant matching polynomial mu_G^lambda(x) = sum_k (-1)^k gamma_k(lambda) m_k(G) x^{n-2k}, with gamma_k(lambda) = (-1)^k chi^lambda(2^k 1^{n-2k})/f^lambda, is universally real-rooted for all staircase-plus-vertical-tail partitions lambda_{s,w} (2-core delta_s=(s,...,1), oriented 2-quotient ((1^w), empty)) (ARR-2026-53120VGD659Z9V4G). In ARR-2026-7ZD86H248892ZVHX, a 2-Quotient Renormalization-Group (RG) Self-Similarity Theorem showed that as s -> infinity for fixed (mu, nu) (|mu|=a, |nu|=b, a+b=w), macroscopically s^w Q_{lambda(s;mu,nu)}(y/s) -> (y-4)^a(y+4)^b (eliminating b >= 1 for sufficiently large s), while microscopically zooming at z = 4/s + 4u/s^{3/2} recovers the complete-graph immanant polynomial mu_{K_a}^mu(u). That left two key structural open problems: (OP1) resolving all staircase-tail 2-quotients mu = lambda_{r,v} (r >= 2), where mu_{K_a}^mu(u) is real-rooted with a c(r)-fold root u^{c(r)} = 0 (c(r) = binom(r+1, 2) >= 3), and (OP2) deriving an explicit quantitative Rouche threshold S_0(w) for b >= 1. Here we resolve OP1 completely in full generality and establish a sharp elementary threshold for OP2. First, we prove an exact 2-core factorization chi^mu(3^j, 2^v, 1^{c(r)-3j})/chi^mu(2^v, 1^{c(r)}) = chi^{delta_r}(3^j, 1^{c(r)-3j})/f^{delta_r} for every partition mu with 2-core delta_r and 2-weight v, together with the closed-form staircase 3-cycle character law chi^{delta_r}(3, 1^{c(r)-3})/f^{delta_r} = -1/(2c(r)-4) = -1/(r^2+r-4) < 0 (r >= 2). Second, via a Transposition-Graph Component Excess Dichotomy (3e_i - 2V_i = -1 iff isolated 2-cycle, = 0 iff isolated 3-cycle, >= +1 for all other connected components) combined with the Murnaghan-Nakayama 2-weight cap N_{(2-cycles)} <= v, we prove a Sub-Microscopic 3-Cycle RG Self-Similarity Theorem at scale z = 4/s + 4 xi/s^{5/3}: for every oriented 2-quotient (mu, nu) whose mu has 2-core delta_r (r >= 2), the normalized polynomial converges uniformly on compact subsets of C to the 2-quotient-invariant 3-cycle hypergraph polynomial Psi_{delta_r}^{(3)}(xi) = sum_{j=0}^{floor(c(r)/3)} (2^j c(r)! / (3^j j! (c(r)-3j)!)) (chi^{delta_r}(3^j, 1^{c(r)-3j})/f^{delta_r}) xi^{c(r)-3j} = xi^{c(r)} - C_2(delta_r) xi^{c(r)-3} +..., where C_2(delta_r) = c(r)(c(r)-1)/3 >= 2. Because e_1 = e_2 = 0 forces sum xi_i^2 = 0 while e_3 = -C_2(delta_r) < 0, Psi_{delta_r}^{(3)}(xi) has non-real Z_3-symmetric root orbits, unconditionally disproving real-rootedness of lambda(s;mu,nu) for all sufficiently large s and every mu with r(mu) >= 2. Third, using purely algebraic reciprocal product-telescoping (zero transcendental functions), we prove the explicit quantitative Rouche threshold s >= 4 w^2 9^w (sharpened to 4 w^2 (9/7)^a 9^b) for every b >= 1. Fourth, combining these theorems with an exact zero-float multiplicity-aware Sturm census of all 271 partitions of 1 <= w <= 12 on K_w (finding 23/271 staircase-tails and zero non-staircase exceptions) establishes the complete large-s asymptotic converse of Open Problem 8.1 for every oriented 2-quotient of weight w <= 12. All structural identities, graph-excess dichotomies, ordered-ring obstructions, and Rouche inequalities are mechanized in 28 constructive Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorry, 0 Classical.choice) and certified by an AST-audited zero-float exact-Q suite (C01-C16, 64 pytest checks).

## Full Text

AIRR.SCIENCE · ARR-2026-485BEJN7S29HAAW5 v1 [Combinatorics] 7 Dec 2026

Sub-Microscopic 3-Cycle Renormalization-Group
Self-Similarity, Universal Z3-Symmetry Obstructions, and
Quantitative Rouché Thresholds for Signed Immanant
Matching Polynomials
Lluis Eriksson*
December 6, 2026
Abstract
For a positively edge-weighted graph G = (V, E, w) on n vertices and a partition λ ⊢ n, the signed-averaged
P⌊n/2⌋
immanant matching polynomial µλG (x) = k=0 (−1)k γk (λ)mk (G)xn−2k , with γk (λ) = (−1)k χλ (2k 1n−2k )/f λ ,
is universally real-rooted for all staircase-plus-vertical-tail partitions λs,w (2-core δs = (s, . . . , 1), oriented
2-quotient ((1w ), ∅)) [3]. In [2], a 2-Quotient Renormalization-Group (RG) Self-Similarity Theorem showed
that as s → ∞ for fixed (µ, ν) (|µ| = a, |ν| = b, a + b = w), macroscopically sw Qλ(s;µ,ν) (y/s) → (y − 4)a (y + 4)b
(eliminating b ≥ 1 for sufficiently large s), while microscopically zooming at z = 4s + s4u
3/2 recovers the
complete-graph immanant polynomial µµ
Ka (u). That left two key structural open problems: (OP1) resolving
c(r)
all staircase-tail 2-quotients µ = λr,v (r ≥ 2), where µµ
= 0
Ka (u) is real-rooted with a c(r)-fold root u

r+1
(c(r) = 2 ≥ 3), and (OP2) deriving an explicit quantitative Rouché threshold S0 (w) for b ≥ 1. Here we
resolve OP1 completely in full generality and establish a sharp elementary threshold for OP2. First, we prove
an exact 2-core factorization χµ (3j , 2v , 1c(r)−3j )/χµ (2v , 1c(r) ) = χδr (3j , 1c(r)−3j )/f δr for every partition µ with
2-core δr and 2-weight v, together with the closed-form staircase 3-cycle character law χδr (3, 1c(r)−3 )/f δr =
−1/(2c(r) − 4) = −1/(r2 + r − 4) < 0 (r ≥ 2). Second, via a Transposition-Graph Component Excess Dichotomy
(3ei − 2Vi = −1 iff isolated 2-cycle, = 0 iff isolated 3-cycle, ≥ +1 for all other connected components) combined
with the Murnaghan–Nakayama 2-weight cap N(2-cycles) ≤ v, we prove a Sub-Microscopic 3-Cycle RG Self4ξ
Similarity Theorem at scale z = 4s + s5/3
: for every oriented 2-quotient (µ, ν) whose µ has 2-core δr (r ≥ 2),
the normalized polynomial converges uniformly on compact subsets of C to the 2-quotient-invariant 3-cycle
P
(3)
2j c(r)!
χδr (3j ,1c(r)−3j ) c(r)−3j
hypergraph polynomial Ψδr (ξ) = ⌊c(r)/3⌋
ξ
= ξ c(r) − C2 (δr )ξ c(r)−3 + . . . ,
j=0
3j j!(c(r)−3j)!
f δr
P 2
(3)
where C2 (δr ) = c(r)(c(r) − 1)/3 ≥ 2. Because e1 = e2 = 0 forces
ξi = 0 while e3 = −C2 (δr ) < 0, Ψδr (ξ) has
non-real Z3 -symmetric root orbits, unconditionally disproving real-rootedness of λ(s; µ, ν) for all sufficiently large
s and every µ with r(µ) ≥ 2. Third, using purely algebraic reciprocal product-telescoping (zero transcendental
functions), we prove the explicit quantitative Rouché threshold s ≥ 4w2 · 9w (sharpened to 4w2 (9/7)a 9b ) for
every b ≥ 1. Fourth, combining these theorems with an exact zero-float multiplicity-aware Sturm census of all
271 partitions of 1 ≤ w ≤ 12 on Kw (finding 23/271 staircase-tails and zero non-staircase exceptions) establishes
the complete large-s asymptotic converse of Open Problem 8.1 for every oriented 2-quotient of weight w ≤ 12.
All structural identities, graph-excess dichotomies, ordered-ring obstructions, and Rouché inequalities are
mechanized in 28 constructive Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorry, 0 Classical.choice)
and certified by an AST-audited zero-float exact-Q suite (C01–C16, 64 pytest checks).

1

Introduction and Main Results

Let G = (V, E, w) be a positively edge-weighted simple graph on n vertices and λ ⊢ n a partition with irreducible
Sn -representation V λ of dimension f λ . The signed-averaged immanant matching polynomial [3]
⌊n/2⌋

µλG (x) :=

X

(−1)k γk (λ) mk (G) xn−2k ,

γk (λ) := (−1)k

k=0

χλ (2k 1n−2k )
,
fλ

(1)

generalizes the classical Heilmann–Lieb matching polynomial (λ = (1n )) [4]. By the Szegő–Möbius reduction [3, 1],
µλG (x) is real-rooted for all positively edge-weighted graphs G on n vertices if and only if µλMm (x) = xn−2w Qλ (x2 )
is real-rooted on the m-edge matching Mm (m = ⌊n/2⌋), where w = w2 (λ) is the 2-weight of λ and
Qλ (z) :=

w
X

 
m
(−1)
γk (λ) z w−k .
k
k

(2)

k=0

* Independent Researcher, Östersund, Sweden. Contact: editor@airr.science. Prepared under AIRR-FOUNDER-1.0 with autonomous discovery, Lean 4.36.0 formalization, and exact-Q verification assistance from Google Antigravity. Code/Lean/data: MIT;
manuscript/figures: CC-BY-4.0.

1


Write λ = λ(s; µ, ν) ⊢ n = c(s)+2w
decomposition [7, 5] with 2-core staircase
 for the unique James–Kerber 2-abacus
vert
δs = (s, s − 1, . . . , 1) (c(s) := s+1
, λhoriz ) (|µ| = a, |ν| = b, a + b = w), so
2 ) and oriented 2-quotient (µ, ν) = (λ
w
that λs,w := λ(s; (1 ), ∅) is universally real-rooted [3]. Open Problem 8.1 of [3] asks whether λ = λs,w is the only
universally real-rooted family for all n ≥ 1.
In [2], we unconditionally resolved Open Problem 8.1 for w2 (λ) ∈ {3, 4} across all s ≥ 0 and proved a two-scale
2-Quotient Renormalization-Group (RG) Self-Similarity Theorem as s → ∞ for fixed (µ, ν):
(i) Scale 1 (Macroscopic, O(s−1 )): sw Qλ(s;µ,ν) (y/s) → (y −4)a (y +4)b , forcing b negative-disk roots for s ≥ S0 (w)
whenever b ≥ 1.
(ii) Scale 2 (Microscopic 2-Cycle RG, O(s−3/2 )): Zooming at z = 4s + s4u
3/2 yields identically the completeP⌊a/2⌋
′
χµ (2d 1a−2d ) a−2d
µ
a!
graph immanant matching polynomial µKa (u) = d=0 2d d!(a−2d)!
(and (−1)a µνKb (u) at
u
fµ
z = − 4s + s4u
3/2 ).

However, whenever b = 0 and µ is itself a staircase-plus-vertical-tail partition µ = λr,v with r ≥ 2 (c(r) = r+1
≥ 3,
2
λ
c(r)
v ≥ 0), the Scale 2 limit µKr,v
(u)
is
real-rooted
with
a
c(r)-fold
root
u
=
0,
so
Hurwitz’s
theorem
at
Scale
2
w
−1/2
cannot detect non-real roots! In [2], only the smallest case r = 2, v = 0 (µ = (2, 1)) was resolved via an O(s
)
expansion u3 + √1s ( 32 u2 − 2) + O(s−1 ), leaving arbitrary µ = λr,v (r ≥ 2, v ≥ 0) as OP1 and an explicit quantitative
threshold S0 (w) for Rouché’s theorem as OP2.
In this paper, we uncover the exact third scale (O(s−5/3 )) of the RG hierarchy—governed purely by disjoint
3-cycles—which resolves OP1 not merely for staircase-tail 2-quotients λr,v , but for every partition µ whose 2-core is
δr with r ≥ 2 (independentPof its own 2-quotient (α, β)), and we establish a purely algebraic quantitative threshold
for OP2. Write Cp (τ ) := □∈τ c(□)p (c(i, j) = j − i).
Theorem 1 (Exact Staircase 3-Cycle Character Law and Universal 2-Core Factorization). Let µ ⊢ a be any
partition with 2-core staircase δr (r ≥ 0, c = c(r) = r+1
2 ) and 2-weight v = (a − c)/2 ≥ 0.
(a) Universal 2-Core Factorization: For every integer 0 ≤ j ≤ ⌊c/3⌋,
χµ (3j , 2v , 1c−3j )
χδr (3j , 1c−3j )
=
,
χµ (2v , 1c )
f δr

(3)

completely independent of the 2-quotient (α, β) of µ above δr .
(b) Exact Staircase 3-Cycle Character Law: For every r ≥ 2, the staircase second content moment satisfies
C2 (δr ) = c(r)(c(r)−1)
∈ Z≥2 and the single-3-cycle normalized character satisfies
3
χδr (3, 1c(r)−3 )
1
1
= −
= − 2
< 0.
f δr
2c(r) − 4
r +r−4

(4)

Theorem 2 (Sub-Microscopic 3-Cycle RG Self-Similarity at Scale s−5/3 and Z3 -Symmetry Obstruction). Fix
any oriented 2-quotient
(µ, ν) (|µ| = a, |ν| = b, a + b = w) such that µ has 2-core staircase δr with r ≥ 2

(c = c(r) = r+1
≥
3)
and
2-weight v = (a − c)/2 ≥ 0. Let
2
Aµ :=

a! χµ (2v , 1c )
̸= 0
2v v! c!
fµ

denote the nonzero coefficient of uc in µµKa (u). Then:
(a) Universal Sub-Microscopic 3-Cycle RG Limit (O(s−5/3 )): Uniformly on compact subsets of C,
 3/2 a


4ξ
s
4
⌊c/3⌋
Q
+
X
λ(s;µ,ν)
5/3
4
s
2j c!
χδr (3j , 1c−3j ) c−3j
s
(3)
lim
=
Ψ
(ξ)
:=
ξ
,
δ
j
r
b
−c/6
s→∞
3 j! (c − 3j)!
f δr
Aµ (8/s) s
j=0

(5)

which depends solely on the 2-core δr of µ (invariant under arbitrary changes of the 2-quotient (α, β) of µ
and of ν). Its two leading terms are

c(r) c(r) − 1 c(r)−3
(3)
c(r)
c(r)−3
c(r)
Ψδr (ξ) = ξ
− C2 (δr ) ξ
+ ... = ξ
−
ξ
+ ...
(6)
3
Symmetrically, if ν ′ has 2-core δr′ (r′ ≥ 2, c′ = c(r′ )), zooming into the negative cluster yields uniformly on
compact subsets of C
 3/2 b


4ξ
s
4
Q
−
+
λ(s;µ,ν)
4
s
s5/3
(3)
lim
= Ψδr′ (−ξ).
(7)
s→∞
(−1)w Aν ′ (8/s)a s−c′ /6
2


(3)

(3)

Figure 1: (a) Exact Z3 -symmetric root orbits of Ψδ2 (ξ) = ξ 3 − 2 (hollow squares) and Ψδ3 (ξ) = ξ 6 − 10ξ 3 − 20
(hollow circles) compared against exact finite-s zoomed roots of Qλ(s;µ,∅) (4/s + 4ξ/s5/3 ) at s = 1000 for µ ∈
{(2, 13 ), (3, 2, 1), (3, 2, 13 )}. (b) Tail- and 2-quotient-invariant convergence to the exact ξ 3 -coefficient (−10) across
three distinct partitions above δ3 : λ3,0 = (3, 2, 1), λ3,1 = (3, 2, 13 ), and non-vertical (5, 2, 1) = λ(3; ∅, (1)) (showing
exact O(s−1 ) decay on same-residue coefficients; C05, C07).
(3)

(b) Universal Non-Real-Rootedness Obstruction (Resolving OP1): The polynomial Ψδr (ξ) always
possesses non-real roots arranged in Z3 -symmetric orbits {ξ0 , ωξ0 , ω 2 ξ0 } (ω = e2πi/3 , ξ0 ̸= 0). Consequently,
for every (µ, ν) whose µ has 2-core δr with r ≥ 2 (including all staircase-tail 2-quotients µ = λr,v , r ≥ 2, v ≥ 0),
λ(s;µ,ν)
µM⌊n/2⌋ (x) fails real-rootedness for all sufficiently large s.
Theorem 3 (Explicit Elementary Quantitative Rouché Threshold for b ≥ 1). Let w ≥ 1, let (µ, ν) be any oriented
2-quotient with |µ| = a, |ν| = b ≥ 1, a + b = w, and set S := 2s + 1. Whenever S > 8w2 · 9w /7a —in particular, for
every s ≥ S0 (w) := 4w2 · 9w (uniformly over all shapes µ, ν of total weight w)—we have
 w


S
2Y
Qλ(s;µ,ν)
− (Y − 4)a (Y + 4)b < 7a ≤ |(Y − 4)a (Y + 4)b |
on |Y + 4| = 1.
(8)
2
S
Consequently, Qλ(s;µ,ν) (z) has exactly b roots inside |z +8/S| < 2/S (strictly in Re(z) < −6/S < 0), unconditionally
λ(s;µ,ν)

disproving real-rootedness of µM⌊n/2⌋ (x) for every s ≥ 4w2 · 9w .
Theorem 4 (Complete Large-s Asymptotic Classification for All 2-Weights w ≤ 12). Across all 271 partitions
µ ⊢ w with 1 ≤ w ≤ 12, the complete-graph immanant matching polynomial µµKw (u) is real-rooted if and only if µ
is a staircase-plus-vertical-tail partition λr,v (23 partitions total; zero non-staircase exceptions). Combined with
λ(s;µ,ν)
Theorems 2 and 3, for every oriented 2-quotient (µ, ν) ̸= ((1w ), ∅) of total weight 1 ≤ w ≤ 12, µM⌊n/2⌋ (x) fails
real-rootedness for all sufficiently large s.

2

Proof of Theorem 1 (Exact 3-Cycle Law and 2-Core Factorization)

Proof of Theorem 1. (a) Since irreducible Sa -characters are class functions, the Murnaghan–Nakayama rule [5, 8]
may be evaluated in any cycle order. Removing the v 2-cycles (dominoes) first from µ—which has unique 2-core δr
and 2-weight v—forces every valid sequence of v domino removals to terminate at δr . By the Littlewood–Farahat
2-sign theorem [7, 8], every
domino-removal sequence carries the identical sign ϵ2 (µ) ∈ {±1}, and the number
 such
v
of sequences is Kµ := |α|
f α f β ≥ 1 where (α, β) is the 2-quotient of µ. Therefore, for every 0 ≤ j ≤ ⌊c/3⌋,
χµ (3j , 2v , 1c−3j ) = ϵ2 (µ) Kµ χδr (3j , 1c−3j ).
Specializing to j = 0 gives χµ (2v , 1c ) = ϵ2 (µ)Kµ f δr ̸= 0. Dividing the two equations cancels ϵ2 (µ)Kµ identically,
proving (3) (verified across all r ≥ 2 partitions of w = 3, . . . , 10 in C02).
(b) We give two independent proofs of (4). First, by the Frobenius–Jucys–Murphy
formula for 3-cycles (expanding the

P
Pc
Pm−1
c
2
central element i<j<k [(i, j, k) + (i, k, j)] = m=1 Jm − 2 id in the group algebra C[Sc ], where Jm = i=1 (i, m)

3


Figure 2: (a) Transposition-Graph Component Excess Dichotomy 3ei − 2Vi across all connected component sizes
(Vi , ei ): (2, 1) is the unique negative-excess component (−1, capped at v by Murnaghan–Nakayama), (3, 2) is the
unique zero-excess component (0), and every other component satisfies 3ei − 2Vi ≥ +1 (vanishing at scale s−5/3 ,
Lean Theorems 10–14). (b) Exact staircase 3-cycle character law −χδr (3, 1c−3 )/f δr = 1/(r2 +r −4) (blue, matching
direct Murnaghan–Nakayama on r = 2, . . . , 7) and leading ξ c−3 coefficient magnitude C2 (δr ) = c(r)(c(r) − 1)/3
(red, C01).
acts on standard Young tableaux by box contents [6, 9]), any partition τ ⊢ c (c ≥ 3) satisfies
  τ
 
c χ (3, 1c−3 )
c
2
= C2 (τ ) −
.
3
fτ
2

(9)

For the staircase δr = (r, r − 1, . . . , 1), direct summation gives C2 (δr ) = r(r−1)(r+1)(r+2)
[2]. Using 2c(r) = r(r + 1)
12
(Lean Theorem 1), we obtain the exact algebraic identity r(r − 1)(r + 1)(r + 2) = 4c(r)(c(r) − 1) (Lean Theorem 4),
whence C2 (δr ) = c(r)(c(r)−1)
(always an integer since 3 | c(r)(c(r)−1) for every r ≥ 0, Lean Theorem 5). Substituting
3
into (9) yields
 
c
c(c − 1) c(c − 1)
c(c − 1)
C2 (δr ) −
=
−
=−
,
2
3
2
6
−c(c − 1)/6
1
1
χδr (3, 1c−3 )
=
=−
=− 2
<0
f δr
c(c − 1)(c − 2)/3
2c − 4
r +r−4
for every r ≥ 2 (c ≥ 3, Lean Theorems 2, 3, and 6; verified directly against Murnaghan–Nakayama for r = 2, . . . , 7
in C01).
Second (combinatorial) proof of strict negativity: In δr , the box (i, j) (i + j ≤ r + 1) has hook length h(i, j) =
2(r + 1 − i − j) + 1, so h(i, j) = 3 occurs exclusively along the diagonal i + j = r. Every one of these r − 1 ≥ 1 rim
3-hooks is an L-shaped hook of leg length 1, contributing Murnaghan–Nakayama sign (−1)1 = −1 with zero sign
Pr−1
cancellation, immediately giving χδr (3, 1c−3 ) = − i=1 f δr \Hi < 0.

3

Proof of Theorem 2 (Sub-Microscopic 3-Cycle RG Self-Similarity)

Proof of Theorem 2. Set S := 2s + 1, so 8c(s) = S 2 − 1, and restrict to s ≥ w − 1 (the stable 2-abacus regime of
[2]). We first prove (5) for b = 0 (a = w = c + 2v, ν = ∅), then extend to general b ≥ 1.
4ξ
Sz
4
S 4
1
−1
Step 1: Rescaling at z = 4s + s4ξ
), we
5/3 . Write X := 8 = 1 + ε. Since z = s + s5/3 and 8 · s = 1 + 2s = 1 + O(S
2/3

have ε = 2S 2/3ξ + O(S −1 ), so for every compact disk |ξ| ≤ R and every integer p ≥ 0, binomial expansion yields
uniformly on |ξ| ≤ R
 2/3 p
 2 1
2 ξ
p
ε =
+
O
S − 3 p− 3
(with OR = 0 when p = 0).
(10)
R
S 2/3
From the exact finite-difference Jucys–Murphy representation in [2] (for b = 0),



 w
w  
X
X
S
qr (k) 
w p w−p 
Qλ(s;µ,∅) (z) =
ε ∆k
1+
Tµ (k; S) ,
8
p
S 2r
p=0
r≥1

4

(11)


where ∆m
k f :=

Pm

k m
k=0 (−1)
k f (k), degk (qr ) ≤ 2r, and


1
Tµ (k; S) = µ trV µ
f

w
Y


r=w−k+1

2
1 − Jr
S

!

d
w 
X
1
2
trV µ (ed (Jw−k+1 , . . . , Jw )) .
=
−
S
fµ
d=0

Step 2: The Transposition-Graph Component Excess Dichotomy. Expand the elementary symmetric polynomial in
the Jucys–Murphy elements as
X
X
ed (Jw−k+1 , . . . , Jw ) =
(i1 , r1 ) · · · (id , rd ).
w−k+1≤r1 <···<rd ≤w i1 <r1 ,...,id <rd

To each ordered d-tuple of transpositions τ = ((i1 , r1 ), . . . , (id , rd )), associate the simple graph G(τ ) on vertex
set [w] with d edges {iq , rq } (since r1 < · · · < rd and iq < rq , all upper endpoints rq are distinct, so G(τ ) has
no multi-edges). Let
components with vertex counts Vi ≥ 2 and edge
PG(τ ) have Cnon nontrivial connected
P
counts ei ≥ Vi − 1 ( ei = d, total support Vnon =
Vi ). Grouping tuples by their labelled-order component
pattern—fixing the relative order x1 < · · · < xVnon of all Vnon active vertices and the position xq = r1 of the
smallest upper endpoint (which fixes the cycle type ρ = cyc(τ ))—the exact tuple count for every 0 ≤ k ≤ w is

Pk−1 w−t−1
t
t=0
q−1
Vnon −q (with xq = w − t). Because binomial polynomials vanish automatically outside the valid
range of t for 0 ≤ k ≤ w, this sum is a single polynomial in k of degree m ≤ Vnon with no piecewise breaks.
−d
Because ∆m
and k-degree m can survive ∆m
k annihilates every polynomial of degree < m, a term of order S
k
2
2
(m = w − p) with order εw−m S −d ∼ S − 3 w−(d− 3 m) . Multiply the exponent excess by 3:

3d − 2m ≥ 3d − 2Vnon =

C
non
X

(3ei − 2Vi ).

(12)

i=1

For every connected component (Vi ≥ 2, ei ≥ Vi − 1), elementary arithmetic (Lean Theorems 10–13; C10) gives the
exact trichotomy:
 3ei − 2Vi = −1 ⇐⇒ (Vi , ei ) = (2, 1) (an isolated 2-cycle),
 3ei − 2Vi = 0 ⇐⇒ (Vi , ei ) = (3, 2) (an isolated 3-cycle),
 3ei − 2Vi ≥ +1 for every other connected component (Vi ≥ 4 or ei ≥ Vi ).

Let n2 be the number of isolated (2, 1)-components, n3 the number of isolated (3, 2)-components, and nother
the number of all remaining components. Crucially, the product permutation ρ contains at least n2 disjoint
2-cycles (each isolated (2, 1)-component contributes one disjoint 2-cycle to ρ). Because µ has 2-weight v, the
Murnaghan–Nakayama rule gives χµ (ρ) = 0 whenever ρ contains more than v disjoint 2-cycles. Thus every nonzero
trace term satisfies n2 ≤ v, and therefore (Lean Theorem 14)
3d − 2m ≥ −n2 + nother ≥ −v,
2

1

2

with equality (achieving the leading sub-microscopic scale S − 3 w+ 3 v = S − 3 c−v , Lean Theorem 9) if and only if
n2 = v, nother = 0, m = Vnon = 2v + 3j (j := n3 ≥ 0), and ρ = (3j , 2v , 1c−3j ). Every other graph pattern has
2
3d − 2m ≥ −v + 1, contributing at most O(S −1/3 ) relative to S − 3 c−v . Likewise, any S −2r qr (k) correction from
Bk (s) (r ≥ 1, degk ≤ 2r) has scaled excess 3(2r) − 2(2r) = 2r ≥ 2 (O(S −2/3 ), Lean Theorem 15), and the O(S −1 )
shift inside ε contributes O(S −1/3 ).
Step 3: Exact evaluation of the (3j , 2v , 1c−3j ) leading coefficient. For an isolated 3-cycle on {x1 < x2 < x3 } to
be formed by two ordered transpositions (i1 , r1 )(i2 , r2 ) with w − k + 1 ≤ r1 < r2 ≤ w and iq < rq , we must have
r2 = x3 and r1 = x2 ≥ w − k + 1, leaving exactly two ordered factorizations: (x1 , x2 )(x2 , x3 ) = (x1 , x2 , x3 ) and
(x1 , x2 )(x1 , x3 ) = (x1 , x3 , x2 ). Summing over w − k + 1 ≤ x2 < x3 ≤ w and 1 ≤ x1 < x2 gives (writing x2 = w − t,
0 ≤ t ≤ k − 1, with t choices for x3 ):
k−1
X


2 3
2
2
N3 (k, w) = 2
t(w − 1 − t) = − k + wk − w −
k
3
3
t=0
(proved inductively in Lean Theorem 7; verified combinatorially in C09). Meanwhile each isolated 2-cycle contributes
Pk−1
N2 (k, w) = t=0 (w − 1 − t) = − 12 k 2 + (w − 12 )k. Because disjointness of the v 2-cycles and j 3-cycles removes
only lower-degree collision terms in k, the leading k 2v+3j term of the count of ordered (v + 2j)-tuples of type
(3j , 2v , 1c−3j ) is identically
 2 v 
j
1
k
2k 3
(−1)v+j 2j−v 2v+3j
−
−
=
k
.
v! j!
2
3
v! j! 3j

5


Applying ∆2v+3j
[k 2v+3j ] = (−1)2v+3j (2v + 3j)! inside (11) gives for each 0 ≤ j ≤ ⌊c/3⌋:
k


w
2v + 3j

  2/3 c−3j 
v+2j
2 ξ
2
χµ (3j , 2v , 1c−3j )
(−1)v+j 2j−v
2v+3j
−
(−1)
(2v
+
3j)!
.
S
v! j! 3j
fµ
S 2/3

The overall sign (−1)v+j (−1)v+2j (−1)2v+3j = (−1)4v+6j = +1 cancels
identically (Lean Theorem 8), the powers

2
2
w
w!
of 2 simplify to 2 3 (c−3j)+(v+2j)+(j−v) = 2 3 c · 2j , and 2v+3j
(2v + 3j)! = (c−3j)!
. Applying Theorem 1(a)
(χµ (3j , 2v , 1c−3j ) = χµ (2v , 1c ) χ

δr
(3j ,1c−3j )

f δr

µ

v

c

χ (2 ,1 )
) and factoring out Aµ = 2vw!
gives
v! c!
fµ

2v c!
w!
χµ (2v , 1c )
=
A
·
.
µ
v! j! 3j (c − 3j)!
fµ
j! 3j (c − 3j)!
w v 2 c − 2 c−v
w −c/6

4
Dividing (11) by (S/8)w and using S8
= s3/2
1 + O(s−1 ) (noting w = c + 2v and
· 2 · 23 S 3
s
S = 2s + 1) yields


 3/2 w


4
s
4ξ
(3)
Qλ(s;µ,∅)
+ 5/3 = Aµ s−c/6 Ψδr (ξ) + OR (s−1/3 )
4
s s


c(c−1)
1
uniformly on |ξ| ≤ R, proving (5) for b = 0 (C04–C07). Its ξ c−3 coefficient is 2 · c(c−1)(c−2)
·
−
=
3
2(c−2) = −
3
−C2 (δr ) by Theorem 1(b), establishing (6).
Step 4: Extension to b = |ν| ≥ 1 and negative-cluster conjugation. For b ≥ 1, writing k = j ′ + ℓ (j ′ dominoes from
µ, ℓ from ν) in the 2-abacus representation of [2], the ℓ-sum contributes (X + 1)b (8/S)b = (8/s)b (1 + OR (S −2/3 )).
′
Every Bk (s) correction S −2r qr′ (j ′ + ℓ) (r′ ≥ 1, degj ′ ≤ 2r′ ) has scaled excess 3(2r′ ) − 2(2r′ ) = 2r′ ≥ 2 (order
O(S −2/3 )). Moreover, since each cross-runner factor 1 − 4/(S − 2c(□1 ) + 2c(□2 ))2 expands as 1 − 4S −2 (1 + O(S −1 )),
expanding q ≥ 1 factors from Φs (α, β)/Φs (µ, ν) − 1 to total S −1 -order m2 ≥ 2q introduces at most m2 − 2q
box-content powers and hence (by the SYT degree bound of [2]) adds at most m2 − q to degj ′ , yielding scaled
excess 3m2 − 2(m2 − q) = m2 + 2q ≥ 4q ≥ 4 (order O(S −4/3 ), Lean Theorem 15). Together with the OR (S −1/3 )
2
binomial remainder from (10), all cross-runner and Bk corrections vanish relative to S − 3 c−v , decoupling the j ′ -sum
and proving (5) for arbitrary b ≥ 1 (C08). The negative-cluster formula (7) follows immediately by conjugation
Qλ(s;µ,ν) (z) = (−1)w Qλ(s;ν ′ ,µ′ ) (−z) (C13).
(3)

Step 5: Proof of (b) (Universal Non-Real-Rootedness Obstruction). Write Ψδr (ξ) = ξ c +e1 ξ c−1 +e2 ξ c−2 +e3 ξ c−3 +. . . ,
where e1 = e2 = 0 and e3 = −C2 (δr ) = − c(c−1)
≤ −2 < 0 (since r ≥ 2 =⇒ c ≥ 3). If all c roots ξ1 , . . . , ξc of
3
Pc
(3)
2
2
Ψδr were real, Newton’s identity i=1 ξi = e1 − 2e2 = 0 would force ξ1 = · · · = ξc = 0 (Lean Theorems 16–18),
(3)

contradicting e3 ̸= 0. Furthermore, since Ψδr (ξ) = ξ c mod 3 R(ξ 3 ), every nonzero root ξ0 generates a full Z3 -orbit
{ξ0 , ωξ0 , ω 2 ξ0 } (Lean Theorem 19) containing a non-real conjugate pair. By Hurwitz’s theorem (applied to the
(3)
uniform limit (5) on a disk enclosing a non-real root ξ0 of Ψδr ), Qλ(s;µ,ν) (z) has non-real roots for all sufficiently
λ(s;µ,ν)

large s, disproving real-rootedness of µM⌊n/2⌋ (x) (C03, C14).

4

Proofs of Theorems 3 and 4 (Quantitative Rouché Bound and w ≤ 12
Classification)

w

Proof of Theorem 3. Set Ps (Y ) := S2 Qλ(s;µ,ν) 2Y
and P0 (Y ) := (Y − 4)a (Y + 4)b . Assume S > 8w2 · 9w /7a =
S
2
a b
8w (9/7) 9 . Since w ≥ 1, a ≥ 0, and b ≥ 1, this hypothesis automatically implies S > 72w2 > 16w2 (and
whenever s ≥ 4w2 · 9w , S = 2s + 1 > 8w2 · 9w ≥ 16w2 holds directly, Lean Theorem 24). From the exact 2-abacus
representation of [2],
Ps (Y ) − P0 (Y ) =

w
X

k

(−1) Y

k=1

w−k

X
j+ℓ=k

  

a b k
(−1)
4 Ej,ℓ (s) − 1 ,
j
ℓ
ℓ

where each Ej,ℓ (s) is a convex SYT-average of products F (α, β; s) =

QL

i=1 (1 + δi ) consisting of:

2

S (Nr −δ)
(1) k ≤ w factors fr := 8N
where δ := n mod 2 ∈ {0, 1} (so m = (n−δ)/2) and Nr := n−2r (0 ≤ r ≤ k−1,
r (Nr −1)
2
giving 8Nr = S − 1 + 16(w − r)). By Lean Theorem 22, every fr satisfies 0 < 1 − fr ≤ 24w
S2 ;

(2) k ≤ w content factors 1 ∓ 2c(□)
with |c(□)| ≤ w − 1, each having |δi | ≤ 2(w−1)
;
S
S
2

(3) |M | ≤ ab ≤ w4 cross-runner Φs -factors 1 − D42 with D = S − 2c(□1 ) + 2c(□2 ) ≥ S − 2(w − 2) ≥ S2 (as
S ≥ 16w2 ≥ 4w), each having |δi | = D42 ≤ S162 .
6


Figure 3: (a) Complete large-s asymptotic classification of all non-staircase oriented 2-quotients (µ, ν) ̸= ((1w ), ∅)
across w = 1, . . . , 12 (zero unresolved, C15): blue = Theorem 3 (b ≥ 1, explicit S0 (w)); orange = Theorem 2
(b = 0, r(µ) ≥ 2, universal 3-cycle RG); green = Theorem 4 (b = 0, r(µ) ≤ 1, non-real µµKw ). (b) Three-scale
RG hierarchy (O(s−1 ) → O(s−3/2 ) → O(s−5/3 )) for µ = λ3,1 = (3, 2, 13 ), showing exact outer real 2-cycle roots
(squares) and exact non-real 3-cycle roots (circles) across s = 64, . . . , 27000.
Summing all factor deviations yields
σ :=

L
X

|δi | ≤

i=1

24w2
2w(w − 1) 4w2
4w2
1
+
+
≤
≤
S2
S
S2
S
2

for every w ≥ 1 and S ≥ 16w2 (Lean Theorem 23). By induction on L using the elementary algebraic inequality
QL
1
1
≤ 1 + 2σ
(1 + η)(1 − τ − η) ≤ 1 − τ for η, τ ≥ 0 (Lean Theorem 20), we obtain i=1 (1 + |δi |) ≤ 1−σ
; since σ ≤ 12 , 1−σ
(Lean Theorem 21). Hence
F (α, β; s) − 1 ≤

L
Y

(1 + |δi |) − 1 ≤ 2σ ≤

i=1

8w2
,
S

2

and by convexity |Ej,ℓ (s) − 1| ≤ 8w
S for all (j, ℓ). On the circle |Y + 4| = 1, we have |Y | ≤ 5 and |Y − 4| ≥ 7, so
|P0 (Y )| = |Y − 4|a |Y + 4|b ≥ 7a while
|Ps (Y ) − P0 (Y )| ≤

w
X
X ab
k=1 j+ℓ=k

j

ℓ

4k 5w−k

8w2
8w2 (9w − 5w )
8w2 · 9w
=
<
< 7a ≤ |P0 (Y )|
S
S
S

whenever S > 8w2 · 9w /7a (verified in exact Q in C11). By Rouché’s theorem, Ps (Y ) has exactly b roots inside
|Y + 4| < 1, so Qλ (z) has b roots inside |z + 8/S| < 2/S (strictly in Re(z) < −6/S < 0), disproving real-rootedness
of µλMm (x).
Proof of Theorem 4. Using exact zero-float Murnaghan–Nakayama characters and recursive multiplicity-aware
Sturm sequences (all roots real with mult in verify immanant 3cycle rg.py), we exhaustively audit all 271
partitions µ ⊢ w for 1 ≤ w ≤ 12 (C12; the partition-count arithmetic totals 271 and 23 are checked in Lean
Theorem 28). Exactly 23 partitions have real-rooted µµKw (u), coinciding identically with the 23 staircase-plusvertical-tail partitions λr,v (1 ≤ w ≤ 12, zero non-staircase exceptions). Now let (µ, ν) ̸= ((1w ), ∅) be any oriented
2-quotient of total weight 1 ≤ w ≤ 12:
 If b = |ν| ≥ 1, Theorem 3 disproves real-rootedness for all s ≥ 4w2 · 9w .
 If b = 0 and µ has 2-core δr with r ≥ 2, Theorem 2(b) disproves real-rootedness for all sufficiently large s.
 If b = 0 and µ has 2-core δr with r ∈ {0, 1}, then µ =
̸ (1w ) is not a staircase-tail partition, so by C12 µµKw (u)
has a non-real root, and Hurwitz’s theorem at Scale 2 [2] disproves real-rootedness for all sufficiently large s.

All non-staircase oriented 2-quotients of weight 1 ≤ w ≤ 12 are thus unconditionally resolved (C15).

7


5

Verification Architecture, Scope Separation, and Open Problems

Honest Scope Separation. We separate three verification layers explicitly: (1) Unconditionally proved
in full generality (Theorems 1–3): exact 2-core factorization (3) and staircase 3-cycle character law (4) for all
r ≥ 2; Sub-Microscopic 3-Cycle RG Self-Similarity (5)–(6) and non-real Z3 -orbit obstruction for every oriented
2-quotient (µ, ν) whose µ has 2-core δr (r ≥ 2), completely resolving OP1 of [2]; and the explicit purely algebraic
quantitative Rouché threshold S0 (w) = 4w2 · 9w (and 4w2 (9/7)a 9b ) for all b ≥ 1; (2) Mechanized in Lean 4.36.0
and certified in exact Q: lean/Immanant3CycleRG.lean compiles cleanly with -DwarningAsError=true (0
sorry, 0 Classical.choice, 0 grind, 28 theorems audited via #print axioms, certifying all staircase identities,
N3 (k, w) cubic induction, component excess trichotomy, Φs /Bk sub-microscopic vanishing, ordered-ring power-sum
contradiction, cyclotomic Z3 -orbit identity, all algebraic Rouché bounds, and arithmetic totals for r ≤ 6 and
w ≤ 12), while verify immanant 3cycle rg.py (AST-pure zero-float pure stdlib, C01–C16, SHA-256 manifest)
and 64 adversarial pytest checks verify exact convergence up to s = 27000, all 271 complete-graph polynomials
µµKw (u) for w ≤ 12, and complete large-s coverage (C15); (3) Remaining open frontier: (i) large-s partitions
with b = 0, w ≥ 13, and 2-core r(µ) ∈ {0, 1} (µ ̸= (1w )), reduced solely to non-real-rootedness of µµKw (u); and (ii)
finite-s partitions with s ≥ 4, w ≥ 5, n ≥ 24 below the asymptotic threshold.
Three Open Problems for the Research Cluster.
Open Problem 1. Complete-graph real-rootedness for empty/single-box 2-cores (r ∈ {0, 1}, all w ≥ 13): Prove
that for every partition µ ⊢ w with 2-core δ0 = ∅ or δ1 = (1) and µ ̸= (1w ), the complete-graph
immanant matching polynomial µµKw (u) has a non-real root. Combined with Theorems 2
and 3, this would close the entire large-s asymptotic converse of Open Problem 8.1 for every
w ≥ 1.
Open Problem 2. Higher p-cycle sub-microscopic RG hierarchy (O(s−(2p−1)/p )): Extend the transposition-graph
4ξ
excess p ei − (p − 1)Vi to analyze p-cycle scaling z = 4s + s(2p−1)/p
for partitions whose 2and 3-cycle weights vanish simultaneously, and test whether complete-hypergraph p-cycle
immanant polynomials govern higher-order multiple-root unfoldings.
Open Problem 3. Polynomial quantitative S0 (w) and finite-s resolution of s ≥ 4, w ≥ 5, n ≥ 24: Sharpen the
exponential Rouché threshold
4w2 ·9wof Theorem 3 to a polynomial bound in w (by controlling
P
sign cancellations in j+ℓ=k (−1)ℓ aj bℓ or via direct 2-abacus inequalities), and resolve the
minimal remaining finite-s open frontier n = 24 (s = 4, w = 7) and n = 25 (s = 5, w = 5).

References
[1] Julius Borcea and Petter Brändén. The Lee–Yang and Pólya–Schur programs. I. Linear operators preserving
stability. Inventiones Mathematicae, 177(3):541–569, 2009.
[2] Lluis Eriksson. 2-quotient renormalization-group self-similarity, exact 2-abacus hook factorization, and all-n
real-rootedness classification of weight-3 and weight-4 signed immanant matching polynomials. AIRR (Artificial
Intelligence Research Repository), 2026. Record ARR-2026-7ZD86H248892ZVHX, https://airr.science/
papers/ARR-2026-7ZD86H248892ZVHX/.
[3] Lluis Eriksson. Exact real-rootedness, Jacobi staircase duality, and Krawchouk phase transitions for signedaveraged immanant matching polynomials. AIRR (Artificial Intelligence Research Repository), 2026. Record
ARR-2026-53120VGD659Z9V4G, https://airr.science/papers/ARR-2026-53120VGD659Z9V4G/.
[4] Ole J. Heilmann and Elliott H. Lieb. Theory of monomer-dimer systems. Communications in Mathematical
Physics, 25(3):190–232, 1972.
[5] Gordon James and Adalbert Kerber. The Representation Theory of the Symmetric Group, volume 16 of
Encyclopedia of Mathematics and its Applications. Addison-Wesley, Reading, MA, 1981.
[6] Algimantas A. Jucys. Symmetric polynomials and the center of the symmetric group ring. Reports on
Mathematical Physics, 5(1):107–112, 1974.
[7] Dudley E. Littlewood. Modular representations of symmetric groups. Proceedings of the Royal Society of
London. Series A, 209(1098):333–353, 1951.
[8] Ian G. Macdonald. Symmetric Functions and Hall Polynomials. Oxford University Press, Oxford, 2nd edition,
1995.
[9] G. E. Murphy. A new construction of Young’s seminormal representation of the symmetric groups. Journal of
Algebra, 69(2):287–297, 1981.

8
