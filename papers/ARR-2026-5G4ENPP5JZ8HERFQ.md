# Explicit Polynomial All-Temperature Classical and Full-GNS Quantum Spectral Gaps for Finite Abelian Quantum Double Vertex Gibbs Samplers

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5G4ENPP5JZ8HERFQ/](https://airr.science/papers/ARR-2026-5G4ENPP5JZ8HERFQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5G4ENPP5JZ8HERFQ/ARR-2026-5G4ENPP5JZ8HERFQ-v1.pdf](https://airr.science/papers/ARR-2026-5G4ENPP5JZ8HERFQ/ARR-2026-5G4ENPP5JZ8HERFQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5G4ENPP5JZ8HERFQ` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, ymgenioc77
- **AIRR-RATING-1.4 Screening:** 5.40/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265g4enpp5jz8herfq.v1](https://n2t.net/ark:/77985/a1arr20265g4enpp5jz8herfq.v1)

## How to Cite

> Lluis Eriksson (2026). Explicit Polynomial All-Temperature Classical and Full-GNS Quantum Spectral Gaps for Finite Abelian Quantum Double Vertex Gibbs Samplers. AIRR.SCIENCE, ARR-2026-5G4ENPP5JZ8HERFQ (v1). https://airr.science/papers/ARR-2026-5G4ENPP5JZ8HERFQ/

```bibtex
@article{arr_2026_5g4enpp5jz8herfq,
  author  = {Lluis Eriksson},
  title   = {{Explicit Polynomial All-Temperature Classical and Full-GNS Quantum Spectral Gaps for Finite Abelian Quantum Double Vertex Gibbs Samplers}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5G4ENPP5JZ8HERFQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-5G4ENPP5JZ8HERFQ/},
}
```

## Abstract

Hayakawa, Southwell, Leditto, Chen, and Hsieh (arXiv:2609.39802, 2026) introduced the double localization framework and established volume-uniform full-GNS spectral gaps for Davies quantum Gibbs samplers of Kitaev finite-group quantum double vertex Hamiltonians H_ = -J _v V() A_v on finite simple cubic graphs of girth at least six (6), proving a general-group threshold t = e^ J - 1 < 2/3 and a computer-assisted S_3 threshold t 2. We prove a completely self-contained, explicit polynomial all-temperature spectral gap lower bound, both classically and in the full-GNS quantum sense, for every nontrivial finite Abelian group of order G = | | 2 and every finite inverse temperature [0,) (R:= 1 + t = e^ J), on every finite simple graph = (V, E) with E and maximum degree at most three (with no girth or cubicity assumption). Specifically, the unit-rate single-edge label heat-bath generator satisfies \[ () 1288\, G B^2 (1 + 18 B)\, R^7 124,580,908\, G^4 R^13, B:= 16 G R^2, \] uniformly in |V()| and over all boundary pinnings (with the sharper coefficient 22,413,312 for integer t 0). The classical proof uses no spectral independence, no shattering, and no high-dimensional expansion: it combines (1) an exact cohomology block-diagonalization with the summed-character twist bound _0(K_C, A) _1(T_C)/(8 R^2), (2) a finite-tree star comparison _1(T) (G(|V(T)|-1)^2 R^5)^-1, and (3) greedy block renormalization of any degree- 3 spanning tree with Dobrushin contraction 459/2048 < 1/2. Directly diagonalizing the translation families of the normalized Davies generator K_, from arXiv:2609.39802 in the Abelian Fourier basis yields K_, = CI and the explicit volume-uniform full-GNS quantum gap \[ _GNS(K_,) \! \ 13,\, ()3 G^2 \ 173,742,724\, G^6 R^13 \] for every nontrivial finite Abelian, every finite 0, and every max-degree-3 graph (no girth restriction and no compactness consta

## Full Text

AIRR.SCIENCE · ARR-2026-5G4ENPP5JZ8HERFQ v1 [Mathematics] 19 Dec 2026

Explicit Polynomial All-Temperature Classical and
Full-GNS Quantum Spectral Gaps for Finite Abelian
Quantum Double Vertex Gibbs Samplers
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026
Abstract
Hayakawa, Southwell, Leditto, Chen, and Hsieh (arXiv:2609.39802, 2026) introduced the
double localization framework and established volume-uniform full-GNS spectral gaps for
Davies quantum Gibbs samplers of Kitaev finite-group quantum double vertex Hamiltonians
P
(3)
HG = −J v∈V (G) Av on finite simple cubic graphs of girth at least six (G ∈ G≥6 ), proving a
general-group threshold t = eβJ − 1 < 2/3 and a computer-assisted S3 threshold t ≤ 2. We
prove a completely self-contained, explicit polynomial all-temperature spectral gap lower bound,
both classically and in the full-GNS quantum sense, for every nontrivial finite Abelian group Γ
of order G = |Γ| ≥ 2 and every finite inverse temperature β ∈ [0, ∞) (R := 1 + t = eβJ ), on
every finite simple graph G = (V, E) with E ̸= ∅ and maximum degree at most three (with no
girth or cubicity assumption). Specifically, the unit-rate single-edge label heat-bath generator
satisfies
gap(Klab ) ≥

1
1
≥
,
288 GB 2 (1 + 18B) R7
24,580,908 G4 R13

B := ⌈16GR2 ⌉,

uniformly in |V (G)| and over all boundary pinnings (with the sharper coefficient 22,413,312
for integer t ≥ 0). The classical proof uses no spectral independence, no shattering, and no
high-dimensional expansion: it combines (1) an exact cohomology block-diagonalization with
the summed-character twist bound λ0 (KC,A ) ≥ λ1 (TC )/(8R2 ), (2) a finite-tree star comparison
λ1 (T ) ≥ (G(|V (T )|−1)2 R5 )−1 , and (3) greedy block renormalization of any degree-≤ 3 spanning
tree with Dobrushin contraction ≤ 459/2048 < 1/2. Directly diagonalizing the translation
families of the normalized Davies generator KG,β from arXiv:2609.39802 in the Abelian Fourier
basis yields ker KG,β = CI and the explicit volume-uniform full-GNS quantum gap


1 gap(Klab )
1
gapGNS (KG,β ) ≥ min ,
≥
3
3G2
73,742,724 G6 R13
for every nontrivial finite Abelian Γ, every finite β ≥ 0, and every max-degree-3 graph (no
girth restriction and no compactness constants; 67,239,936 for integer t ≥ 0). On any fixed
connected graph G containing a cycle with Γ = Z2 , we also establish the matching temperature
scaling gap(Klab ) = ΘG (R−2 ).

1

Introduction and Main Results

Let Γ be a nontrivial finite Abelian group of order G = |Γ| ≥ 2, written multiplicatively with
identity 1. Let G = (V, E) be a finite simple oriented graph with E ̸= ∅ and maximum degree
b is one-dimensional (d = 1), and Γ
b ∼
∆(G) ≤ 3. Every irreducible representation λ ∈ Γ
= Γ as
λ
Abelian groups. Fix J > 0 and β ∈ [0, ∞), and write
t := eβJ − 1 ∈ [0, ∞),

R := 1 + t = eβJ ∈ [1, ∞),
1

θ :=

t
∈ [0, 1).
G+t


For the Kitaev quantum double vertex Hamiltonian HG = −J v∈V (G) Av studied in Hayakawa,
bE }
Southwell, Leditto, Chen, and Hsieh [1], the Abelian Fourier (irrep) basis {|λ⟩ : λ ∈ Γ
Q
ε(v,e)
diagonalizes every vertex projector Av with eigenvalue 1σv (λ)=1 , where σv (λ) := e∋v λe
(ε(v, e) = +1 if e enters v and −1 if e leaves v; reversing the orientation convention replaces σv by
P
σv−1 and leaves 1σv =1 unchanged). Thus E(λ) = −J v∈V (G) 1σv (λ)=1 , and because eβJAv = I +tAv ,
b E is
the classical label measure µlab on Γ
P

µlab (λ) =


1 Y
1 + t 1σv (λ)=1 ,
Z v∈V (G)

(1)

b E for every finite t ≥ 0 (and extends verbatim to arbitrary
which is strictly positive on all of Γ
finite simple graphs with E =
̸ ∅). The unit-rate continuous-time single-edge heat-bath (Glauber)
generator on L2 (µlab ) is
X

Klab :=
I − Elab
,
(2)
e
e∈E(G)

with Dirichlet form ⟨f, Klab f ⟩µlab = e∈E Eµlab [Vare (f )]. At t = 0, µlab is the uniform product
measure, the coordinate conditional expectations commute, and gap(Klab ) = 1.
Our main result proves a completely self-contained, volume-uniform, explicit polynomial alltemperature spectral gap in both G−1 and R−1 = e−βJ , classically and in the full-GNS quantum
sense, for every nontrivial finite Abelian group Γ.
P

Theorem 1.1 (Explicit polynomial all-temperature Abelian classical and quantum gaps). Let Γ
be any nontrivial finite Abelian group of order G = |Γ| ≥ 2, let t = eβJ − 1 ∈ [0, ∞), and write
R := 1 + t and B := ⌈16GR2 ⌉.
(i) Uniform Polynomial Classical Gap (No Girth Assumption): On every finite simple
b E\C on any
graph G = (V, E) with E ̸= ∅ and ∆(G) ≤ 3, and for every boundary pinning η ∈ Γ
P
η
nonempty edge subset C ⊆ E, the conditioned unit-rate heat-bath generator KC := e∈C (I −Eηe )
on L2 (µηC ) satisfies
gap(KηC ) ≥

1
288 GB 2 (1 + 18B) R7

≥

1
> 0,
24,580,908 G4 R13

(3)

uniformly in |V (G)| and in η. When 16GR2 ∈ Z (in particular, for every integer t ≥ 0), the
constant 24,580,908 sharpens to 22,413,312. (Taking C = E gives the identical lower bound for
gap(Klab ).)
(ii) Explicit Full-GNS Quantum Davies Gap (No Girth Assumption): Let KG,β = −LG,β
P
be the positive Heisenberg-picture Davies quantum Gibbs sampler of HG = −J v∈V (G) Av
constructed in [1, Section 5.3, eqs. (18)–(20)] from the three bare edge coupling families
{Lg }g∈Γ , {Rg }g∈Γ , and {Qh = |h⟩⟨h|}h∈Γ (where for Abelian Γ, Rg = Lg−1 so {Lg } and
1
{Rg } coincide as collections while being counted separately, each coupling carrying weight 3G
)
and their Bohr-frequency jump components A(ω) (satisfying [HG , A(ω)] = ωA(ω), i.e. ω is
final energy minus initial energy) with transition-rate function γβ (ω) = 1+e1 βω and Lindblad
dissipator 12 {A† A, X} − A† XA. On every finite simple graph G = (V, E) with E ̸= ∅ and
∆(G) ≤ 3, and for every finite β ∈ [0, ∞), one has ker KG,β = CI and
1 gap(Klab )
gapGNS (KG,β ) ≥ min ,
3
3G2


≥

1
> 0,
73,742,724 G6 R13

(4)

uniformly in |V (G)| (with the sharper constant 67,239,936 when 16GR2 ∈ Z).
(iii) Matching Fixed-Graph Temperature Scaling (Γ = Z2 ): On any fixed finite connected
simple graph G = (V, E) with N = |V |, m = |E| ≥ 1, and Γ = Z2 , one has gap(Klab ) ≥
(m2m+2 R2 )−1 . If in addition G contains a cycle, then gap(Klab ) ≤ (2N −1 + 3)R−2 , hence
gap(Klab ) = ΘG (R−2 ) as R → ∞.
2


Remark 1.2 (Relation to the double localization bound of [1]). For cubic graphs of girth at least six
(3)
(G ∈ G≥6 ) and any compact interval [0, β∗ ] (R∗ = eβ∗ J ), part (i) also plugs directly into the abstract
assembly theorem [1, Theorem 1] via [1, Proposition 20, Lemmas 21–23, Claim 25, Proposition 26,
Lemma 27, Proposition 28, Lemma 16, and Proposition 10] (following the same finite-interval
assembly argument noted in the proof of Corollary 30 there, without invoking its S3 -specific certificate). In particular, the compression factor ccmp = (3G2 R∗2 (1 + R∗2 ))−1 of Proposition 20 satisfies
the explicit polynomial lower bound ccmp ≥ (6G2 R∗4 )−1 , giving aΓ,β∗ ≥ (147,485,448 G6 R∗17 )−1 for
the compressed classical gap. The direct Fourier-basis proof of Theorem 1.1(ii) eliminates both the
girth ≥ 6 hypothesis and the unquantified compactness constants gloc,∗ , cSch,∗ .

2

Cohomology Block-Diagonalization and Twist-Sector Bound

Distinct connected components of the free-edge subgraph (V (C), C) have disjoint vertex supports,
so µηC factorizes as a product measure over connected components and KηC is the corresponding
tensor sum of component generators (isolated vertices contribute constant factors and no generator
terms). Hence gap(KηC ) equals the minimum of the spectral gaps over the nonempty connected
components of C. Assume without loss of generality that C is connected with m := |C| ≥ 1 edges
Q
−ε(v,e)
b
touching N := |V (C)| ∈ [2, m + 1] vertices. For each v ∈ V (C), set αv := e∈E\C, e∋v ηe
∈ Γ,
and define
Y
wv (x) := 1 + t 1x=αv ∈ [1, R],
σv (λ) :=
λε(v,e)
.
(5)
e
e∈C, e∋v

Then µηC (λ) ∝ v∈V (C) wv (σv (λ)) (incompatible targets v αv ̸= 1 are permitted since every wv
is strictly positive). Because each edge in C contributes opposite powers to its two endpoints, the
b C → D := Γ
b V (C) := {σ ∈ Γ
b V (C) : Q
homomorphism Φ : Γ
v∈V (C) σv = 1} given by Φ(λ) := σ(λ) is
0
well-defined. Choose any spanning tree TC ⊆ C (|E(TC )| = N − 1) and let QC := C \ TC (|QC | =
b QC and σ ∈ D, successively peeling leaves of TC uniquely
m − N + 1). Given z := (λe )e∈QC ∈ Γ
solves for every tree-edge label (the final root equation follows from global product conservation,
b Comparing cardinalities (|D| |Γ
b QC | = GN −1 Gm−N +1 = Gm ) shows
requiring no division in Γ).
that λ 7→ (σ, z) is a bijection under which
Q

Q

b QC ),
µηC (σ, z) = ν(σ) ⊗ Unif(Γ

ν(σ) :=

1 Y
wv (σv ).
Zν v∈V (C)

(6)

b QC ,
Lemma 2.1 (Cohomology block-diagonalization and twist bound). For each character A ∈ Γ
2
define the Hermitian operator KC,A on L (ν) via
d

EC,A (g, g) :=

h
i
1 X X
2
Eσ∼ν pe (σ, δ) g(σ) − χA,e (δ) g(σ e,δ ) ,
2 e=(u,v)∈C

(7)

δ∈b
Γ

−1

)wv (σv δ)
uδ
where σ e,δ multiplies σv by δ and σu by δ −1 , pe (σ, δ) := P wu (σ
∈
w (σ γ −1 )w (σ γ)
γ∈Γ

u

u

v

v

 1

, 1 , and
GR2

b

χA,e (δ) equals 1 for e ∈ TC and equals the e-component character of A at δ for e ∈ QC . Let λ1 (TC )
denote the spectral gap of the tree-only chain KTC ,1 on L2 (ν). Then:
η
(i) KηC ∼
= A KC,A , so gap(KC ) = min λ1 (KC,1 ), minA̸=1 λ0 (KC,A ) (with the convention min ∅ =
+∞ when QC = ∅).

L


(ii) For every tree TC with N ≥ 2, λ1 (TC ) ≤ 1.
(TC )
(iii) Consequently, gap(KηC ) ≥ λ18R
2 .

b QC ,
Proof. Part (i): Expanding f (σ, z) = A gA (σ)ψA (z) in the orthonormal Fourier basis of Γ
e,δ
shifting λe 7→ λe δ multiplies ψA (z) by χA,e (δ) and acts on σ as σ , while pe (σ, δ) does not
P

3


depend on z and satisfies detailed balance ν(σ)pe (σ, δ) = ν(σ e,δ )pe (σ e,δ , δ −1 ). Parseval yields
P
P
EC (f, f ) = A EC,A (gA , gA ) and Varµη (f ) = Varν (g1 ) + A̸=1 ∥gA ∥22 . (If QC = ∅, only the trivial
C
sector A = 1 appears.)
Part (ii): Choose any tree edge a ∈ TC and a nonconstant mean-zero function g depending only
on the tree-edge coordinate λa (fixing z in the bijection above; full support guarantees Varν (g) > 0).
For every b ∈ TC \ {a}, (I − Eb )g = 0, so ETC ,1 (g, g) = Eν [Vara (g)] ≤ Varν (g), proving λ1 (TC ) ≤ 1.
(TC )
Part (iii): In the trivial sector, adding chord terms gives λ1 (KC,1 ) ≥ λ1 (TC ) ≥ λ18R
(since
2
1
b
R ≥ 1). For any nontrivial sector A ̸= 1, pick e0 ∈ QC such that χ := χA,e0 : Γ → S is nontrivial.
P
P
Since δ∈bΓ χ(δ) = 0, we have δ∈bΓ |1 − χ(δ)|2 = 2G. Decompose any g ∈ L2 (ν) as g = c + g̃ with

b applying |a + b|2 ≥ 1 |a|2 − |b|2 (equivalent to |a + 2b|2 ≥ 0)
c := Eν [g] and g̃ ⊥ 1. For each δ ∈ Γ,
2
with a = c(1 − χ(δ)) and b = g̃(σ) − χ(δ)g̃(σ e0 ,δ ), together with |b|2 ≤ 2|g̃(σ)|2 + 2|g̃(σ e0 ,δ )|2 , gives

g(σ) − χ(δ)g(σ e0 ,δ )

2

1
≥ |1 − χ(δ)|2 |c|2 − 2|g̃(σ)|2 − 2|g̃(σ e0 ,δ )|2 .
2

b Using pe (σ, δ) ≥ 1 2
Multiply by 12 pe0 (σ, δ), take expectations over σ ∼ ν, and sum over all δ ∈ Γ.
0
GR
P
for the |c|2 term, stochasticity δ∈bΓ pe0 (σ, δ) = 1 for the |g̃(σ)|2 term, and detailed balance
ν(σ)pe0 (σ, δ) = ν(σ e0 ,δ )pe0 (σ e0 ,δ , δ −1 ) followed by stochasticity for the shifted term yields

Ee0 ,A (g, g) ≥

|c|2
|c|2 X
2
2
|1
−
χ(δ)|
−
2∥g̃∥
=
− 2∥g̃∥22 .
2
4GR2
2R2
δ∈b
Γ

C)
Setting ε := λ1 (T
∈ (0, 41 ] (valid by part (ii)) and combining EC,A (g, g) ≥ ETC ,A (g, g) + ε Ee0 ,A (g, g)
4
with ETC ,A (g, g) = ETC ,1 (g̃, g̃) ≥ λ1 (TC )∥g̃∥22 gives

EC,A (g, g) ≥ λ1 (TC ) − 2ε ∥g̃∥22 +


3

ε
λ1 (TC )
λ1 (TC ) 2 λ1 (TC )
|c|2 =
∥g̃∥22 +
|c| ≥
∥g∥22 .
2
2R
2
8R2
8R2

Polynomial All-Temperature Tree Gap via Block Renormalization

We first prove a polynomial finite-tree bound with zero logarithmic exponent via star comparison,
and then lift it uniformly to arbitrary max-degree-3 trees by greedy block renormalization.
Lemma 3.1 (Finite-tree star comparison). For every finite tree T on N ≥ 2 vertices, every
finite Abelian group Γ of order G ≥ 2, every pinning (giving arbitrary vertex weights wv (x) =
1 + t 1x=αv ∈ [1, R]), and every t ≥ 0,
λ1 (T ) ≥

1
.
G(N − 1)2 R5

(8)

V (T )

b
Proof. Fix a root r ∈ V (T ) and parametrize D = Γ
by the N − 1 non-root defects σ −r ,
0
Q
−1
b V (T )\{r} with single-site marginals
with σr = v̸=r σv . Let π be the product measure on Γ
r (σr )
proportional to wv , so that ν(σ) = w
v̸=r Eν [Varv,r (g)], where
Eπ [wr ] π(σ −r ). Let Estar (g, g) :=
Varv,r (g) resamples σv and compensates σr given all other vertices. For any complex-valued
g ∈ L2 (ν), writing c := Eπ [g] and using 1 ≤ wr ≤ R plus Efron–Stein variance tensorization on π
(obtained by summing the real and imaginary parts) yields

P

Varν (g) ≤ Eν |g − c|2 ≤


≤R

X


R
R X 
Varπ (g) ≤
Eπ Varπ,v (g)
Eπ [wr ]
Eπ [wr ] v̸=r


Eν Varv,r (g) = R Estar (g, g),

v̸=r

4


where the last inequality uses inf h∈C x πv (x)|g − h|2 ≤ inf h∈C x πv (x)wr (x, y)|g − h|2 (since
wr ≥ 1 pointwise) for every y = σ −{v,r} .
Next, route every star transition (σ, σ ′ ) that shifts σv 7→ σv δ and σr 7→ σr δ −1 (δ ̸= 1; identity
increments contribute zero) along the unique path Pv = (v = u0 , u1 , . . . , uℓ = r) (ℓ ≤ N − 1) in T
by moving δ −1 one edge at a time: after step i along ei = (ui , ui+1 ), the state x(i+1) differs from
σ only at the two vertices v and ui+1 (carrying σv δ and σui+1 δ −1 ). Hence ν(σ)/ν(x(i+1) ) ≤ R2 .
1
Using pstar (σ, δ) ≤ 1, pei (x(i+1) → x(i) ) ≥ GR
2 , and detailed balance gives
P

P

ν(σ) pstar (σ, δ) ≤ R2 ν(x(i+1) ) ≤ GR4 ν(x(i) ) pei (x(i) → x(i+1) ).
For fixed (v, x(i) , x(i+1) ), the transition determines δ and thus uniquely recovers σ. Summing over
v ̸= r (at most N − 1 choices) and applying Cauchy–Schwarz along each path of length at most
N − 1 yields Estar (g, g) ≤ G(N − 1)2 R4 ET,1 (g, g). Combining with Varν (g) ≤ R Estar (g, g) proves
(8).
Lemma 3.2 (Uniform polynomial tree gap by greedy block renormalization). Let T be any finite
tree on N ≥ 2 vertices with ∆(T ) ≤ 3, and set B := ⌈16GR2 ⌉. Under any pinning and any
t ∈ [0, ∞),
1
λ1 (T ) ≥
.
(9)
2
36 GB (1 + 18B) R5
Proof. If N < B, Lemma 3.1 gives λ1 (T ) ≥ (G(B − 1)2 R5 )−1 , which is strictly stronger than (9).
Assume now N ≥ B. Root T at a leaf (degree 1), so every vertex has at most 2 children. Construct
a partition of V (T ) into connected blocks U1 , . . . , UM greedily: while the remaining tree has at least
B vertices, pick a deepest vertex u whose remaining subtree Tu has |V (Tu )| ≥ B and extract Tu as
a block. Each child subtree of u has size at most B − 1, so B ≤ |V (Tu )| ≤ 1 + 2(B − 1) = 2B − 1.
If a nonempty residual tree of size at most B − 1 remains at the end, merge it into any extracted
block adjacent to it, yielding a block of size at most (2B − 1) + (B − 1) = 3B − 2 < 3B. Thus
every block satisfies B ≤ |Ui | ≤ 3B − 2.
Contracting each block Ui to a vertex yields a coarse tree T whose edges are the interblock
edges Ecut ⊆ E(T ) (parallel edges cannot arise since T is a tree). Write Ii ⊆ E(T ) for the internal
edges of Ui , Y := (λe )e∈Ecut , and k := |Ecut |. If k = 0 (i.e. M = 1), then VarY (E[f | Y ]) = 0 and
Lemma 3.1 applied to the single block U1 of size |U1 | ≤ 3B − 2 gives Varν (f ) ≤ 9GB 2 R5 ET,1 (f, f ),
stronger than (9). Assume now k ≥ 1. Since ∆(T ) ≤ 3 and |Ui | < 3B, we have ∆(T ) ≤ 9B, so
every coarse edge shares a block with at most 2(9B − 1) < 18B other coarse edges.
Summing out the internal defects of a block Ui of size bi = |Ui | ≥ B yields an effective vertex
weight via the exact product-convolution identity: the normalized unrestricted vertex law is
wv (x)
1−θ
G+t = G + θ 1x=αv , and since convolution with the uniform law U returns U , the bi -fold group
convolution of such laws equals
i
1 − θbi
1h
+ θbi 1x=αUi =
1 + θbi G 1x=αUi − 1 ,
G
G

where αUi := v∈Ui αv . Dropping the configuration-independent factor G−1 , every effective coarse
G
block weight lies in [1 − a, 1 + a] with a := GθB . Since θ = 1 − G+t
≤ 1 − R1 (as G + t ≤ GR), we
have θB ≤ e−B/R ≤ e−16GR and a ≤ Ge−16GR < 41 .
We claim that for any probability measure P on a finite set and any two perturbed probability
measures µr (x) = Zr−1 P (x)(1 + ηr (x)) (r = 1, 2) with |ηr (x)| ≤ δ < 1, one has ∥µ1 − µ2 ∥TV ≤ δ.
Indeed, set S := {x : µ1 (x) ≥ µ2 (x)} and s := P (S) ∈ [0, 1]. Because u/(u + v) is increasing in u
and decreasing in v,
Q

µ1 (S) ≤

(1 + δ)s
,
(1 + δ)s + (1 − δ)(1 − s)

µ2 (S) ≥

5

(1 − δ)s
.
(1 − δ)s + (1 + δ)(1 − s)


Writing the two denominators as 1 ± δ(2s − 1) and subtracting yields
∥µ1 − µ2 ∥TV = µ1 (S) − µ2 (S) ≤
2

4δs(1 − s)
≤ δ,
1 − δ 2 + 4δ 2 s(1 − s)

2

δ(1−δ )(1−2s)
since δ − 1−δ24δs(1−s)
= 1−δ
2 +4δ 2 s(1−s) ≥ 0. Define the off-diagonal Dobrushin influence matrix
+4δ 2 s(1−s)
D by setting De′ ,e to be the maximum total variation distance between the conditional laws of e′
given two configurations of Y−e′ that differ only at e. In the coarse conditional distribution of
e′ = {i, j}, the unchanged endpoint weight is absorbed into the reference law P , while changing
the label of an adjacent cut edge e alters only one endpoint factor in [1 − a, 1 + a]; thus De′ ,e ≤ a
for adjacent e′ ̸= e and De′ ,e = 0 otherwise. Because adjacency is symmetric, both the maximum
row sum and the maximum column sum of D are bounded by 18Ba.
Using ex ≥ x3 /6 at x = 16GR (with GR ≥ 2) and B ≤ 16GR2 + 1 ≤ 17GR2 gives

18Ba ≤ 18 · 17GR2 ·

1836
1836
459
1
6G
=
≤
=
< .
(16GR)3
4096 GR
8192
2048
2

(When t = 0, a = 0 identically; when k = 1, gap(KT ) = 1 > 12 directly.) For any k ≥ 1, let PT
be the discrete-time random-scan heat-bath transition matrix on Y , so KT = k(I − PT ). From
any two configurations differing at a single edge e, updating a uniformly random cut edge with
maximal coupling leaves them equal if e is chosen (probability 1/k) and creates a disagreement at
a neighbor e′ ̸= e with probability at most De′ ,e /k, contracting expected Hamming distance by at
most
1 − 18Ba
1 1 X
De′ ,e ≤ 1 −
1− +
.
k k e′ ̸=e
k
For any nonconstant eigenfunction PT f = ξf , the maximal Hamming-Lipschitz quotient Lip(f ) > 0
is attained on a pair of configurations differing at a single edge e; applying the coupling gives
|ξ| Lip(f ) ≤ 1− 1−18Ba
Lip(f ), hence gap(KT ) = k(1−ξmax ) ≥ 1−18Ba > 12 (cf. [2, Theorems 13.1
k
and 14.6]).
Finally, lift gap(KT ) ≥ 12 to ET,1 for any f ∈ L2 (ν). By the law of total variance, conditional
independence of the blocks given Y , and the coarse Poincaré inequality,
Varν (f ) = EY [Var(f | Y )] + VarY (E[f | Y ]) ≤

M
X

E[VarIi (f )] + 2

i=1

X


E Vare (E[f | Y ]) .

e={i,j}∈Ecut

For each coarse edge e = {i, j}, conditioning on Y−e decouples all other blocks from (Ii , Ij , e), so
conditional Jensen yields E[Vare (E[f | Y ])] ≤ E[VarIi ∪Ij ∪{e} (f )]. Applying Lemma 3.1 conditionally
on the complementary edge labels (where each local subtree inherits modified vertex targets αv with
weights in [1, R]) and integrating over the outer variables gives, since |Ui | ≤ 3B and |Ui ∪ Uj | ≤ 6B,
the estimates E[VarIi (f )] ≤ 9GB 2 R5 EIi (f, f ) and E[VarIi ∪Ij ∪{e} (f )] ≤ 36GB 2 R5 EIi ∪Ij ∪{e} (f, f ).
Because ∆(T ) ≤ 9B, each internal edge appears with total coefficient at most (9+2·9B·36)GB 2 R5 =
(9 + 648B)GB 2 R5 < 36(1 + 18B)GB 2 R5 , and each interblock edge appears once with coefficient
72GB 2 R5 ≤ 36(1 + 18B)GB 2 R5 . Summing proves (9).

4

Proof of Theorem 1.1 and Quantitative Values

Proof of Theorem 1.1. Part (i). Combining Lemma 2.1(iii) and Lemma 3.2 gives gap(KηC ) ≥
−1
288GB 2 (1 + 18B)R7
. For all G ≥ 2 and real R ≥ 1, set x := GR2 ≥ 2. Then B = ⌈16x⌉ ≤
33
16x + 1 ≤ 2 x and 1 + 18B ≤ 19B (since B ≥ 1), yielding
288 GB 2 (1 + 18B) R7 ≤ 288 · 19 ·

 33 3

6

2

G4 R13 = 24,580,908 G4 R13 .


Whenever 16GR2 ∈ Z (in particular, for every integer t ≥ 0), B = 16GR2 and the coefficient
sharpens to 288 · 19 · 163 = 22,413,312.
Part (ii). Write KG,β = K L+R +K Q , where K L+R = e∈E (KeL +KeR ) is the contribution of the left
P
and right translation families {Lg,e }g∈Γ , {Rg,e }g∈Γ and K Q = e∈E KeQ is the contribution of the
P
group-basis projectors {Qh,e = |h⟩⟨h|}h∈Γ . In the Abelian Fourier basis |λ⟩ := G−1/2 h∈Γ λ(h)|h⟩
(tensorized over E), the density matrix ρβ ∝ e−βHG is diagonal with eigenvalues µlab (λ), so the
matrix units {|λ⟩⟨µ|} are mutually orthogonal in the GNS inner product ⟨X, Y ⟩GNS := Tr(ρβ X † Y ).
Let D := span{|λ⟩⟨λ|} denote the diagonal observable subspace and D⊥ its GNS-orthogonal
complement (spanned by all off-diagonal matrix units).
First, Lg,e and Rg,e = Lg−1 ,e are diagonal in the Fourier basis with eigenvalues λe (g) and λe (g).
Hence they commute with HG , carry Bohr frequency ω = 0 with γβ (0) = 12 , and act on every
matrix unit |λ⟩⟨µ| by
P

(KeL + KeR ) |λ⟩⟨µ| =


i
1
1 1 Xh
·
1 − λe (g)µe (g) + 1 − λe (g)µe (g) |λ⟩⟨µ| = 1λe ̸=µe |λ⟩⟨µ|
3G 2 g∈Γ
3

by character orthogonality. Summing over e ∈ E shows that K L+R vanishes on D and has
eigenvalue 13 |{e ∈ E : λe ̸= µe }| ≥ 13 on every off-diagonal matrix unit in D⊥ .
Second, in the Fourier basis, ⟨λ′ |Qh,e |λ⟩ = δλ′−e ,λ−e G1 λ′e (h)λe (h). For any Bohr frequency ω
and any basis states α, β, λ, character orthogonality
X

⟨α|Qh,e (ω)† Qh,e (ω)|β⟩ =

h∈Γ

X

⟨α|Qh,e (ω)† |λ⟩⟨λ|Qh,e (ω)|β⟩ =

h∈Γ

P

h∈Γ αe (h)βe (h) = G δαe ,βe yields

δα,β
b : E(γe , α−e ) − E(α) = ω} ,
{γe ∈ Γ
G
δα,β
δα−e ,λ−e 1E(λ)−E(α)=ω .
G

Therefore KeQ (D) ⊆ D. Because each Qh,e is Hermitian, Qh,e (ω)† = Qh,e (−ω), ρβ Qh,e (ω)ρ−1
β =
−βω
βω
Q
Q
⊥
e
Qh,e (ω), and γβ (−ω) = e γβ (ω), the operator Ke is GNS-self-adjoint (hence Ke (D ) ⊆ D⊥ ).
Q
Moreover, e−sKe (s ≥ 0) is a unital completely positive ρβ -preserving semigroup, so Kadison–
Schwarz implies KeQ ⪰GNS 0.
Consequently, KG,β leaves both D and D⊥ invariant. On D⊥ , KG,β = K L+R + K Q ⪰GNS
P
L+R
K
⪰GNS 31 I. On D, identifying X = λ f (λ)|λ⟩⟨λ| with f ∈ L2 (µlab ), the two identities
above show that KeQ acts as the single-edge reversible Markov generator with jump rate
′


1
1
e−βE(λ )
′
E(λ
)
−
E(λ)
=
qe (λ, λ ) =
γ
β
′
3G2
3G2 e−βE(λ) + e−βE(λ )
′

for every λ′ =
̸ λ agreeing with λ off e. Comparing denominators with the heat-bath transition probP
′
ability pe (λ → λ′ ) = e−βE(λ ) / γ∈bΓ e−βE(γ,λ−e ) gives qe (λ, λ′ ) ≥ (3G2 )−1 pe (λ → λ′ ) pointwise,
so ⟨f, K Q f ⟩GNS ≥ (3G2 )−1 ⟨f, Klab f ⟩µlab ≥ (3G2 )−1 gap(Klab ) Varµlab (f ). Combining D ∩ (CI)⊥
and D⊥ yields ker KG,β = CI and


gapGNS (KG,β ) ≥ min

1 gap(Klab )
,
3
3G2


≥

1
,
73,742,724 G6 R13

where the final inequality applies part (i) and notes 3 · 24,580,908 = 73,742,724 (and 3 · 22,413,312 =
67,239,936 when 16GR2 ∈ Z; in both cases the second term is strictly smaller than 1/3).
c2 additively with F2 = {0, 1}, and write d(x) := |{v ∈ V (G) : σv (x) = 1}| for
Part (iii). Identify Z
−1 RN −d(x) .
the number of vertex defects of x ∈ FE
2 , so µlab (x) = Z
Lower bound. View each x ∈ FE
2 as a spanning subgraph of G; its odd-degree vertices are
precisely its defects. Decompose the edges of x into edge-disjoint open trails pairing the odd-degree
vertices and closed trails (e.g. by joining all odd-degree vertices to an auxiliary vertex and splitting

7


an Euler circuit at that vertex). Deleting the edges of these trails sequentially (open trails first,
then closed trails) produces a path γx from x to 0 of length ℓx ≤ m. If D0 is the odd-vertex set
immediately before deleting a trail starting at a, then after deleting any prefix ending at b′ the
odd-vertex set is the symmetric difference D0 △{a}△{b′ } (all intermediate visits cancel modulo
two, even with repeated visits). For each open trail, a ∈ D0 (earlier completed open trails removed
only their own paired endpoints), so every prefix has at most |D0 | defects and completion removes
two; after all open trails, the remaining subgraph is Eulerian, so every prefix of each closed trail
has at most two defects and completion restores zero defects. Hence d(z) ≤ d(x) + 2 for every
z ∈ γx . For every consecutive pair (z, z ′ ) along γx , the conductance satisfies
Q(z, z ′ ) := µlab (z) p(z → z ′ ) =


µlab (z) µlab (z ′ )
1
1
≥
min
µlab (z), µlab (z ′ ) ≥
µlab (x).
µlab (z) + µlab (z ′ )
2
2R2

m
By Cauchy–Schwarz along γx and |FE
2|=2 ,

Varµlab (f ) ≤

X

µlab (x) |f (x)−f (0)|2 ≤ 2mR2 ·2m

X

Q(z, z ′ ) |f (z)−f (z ′ )|2 = m 2m+2 R2 E(f, f ),

z,z ′

x∈FE
2

proving gap(Klab ) ≥ (m 2m+2 R2 )−1 .
Upper bound. If G contains a cycle, pick a non-bridge edge e on the cycle and let f (λ) := (−1)λe .
Flipping all edges of the cycle preserves every vertex parity and reverses f , so Eµlab [f ] = 0 and
Varµlab (f ) = 1. Only the update at e contributes to ⟨f, Klab f ⟩µlab = Eµlab [Vare (f )]. On the
defect-free sector (d = 0), flipping e creates exactly two defects, giving conditional variance
V (G)
4R2
≤ 4R−2 . By the cohomology bijection (6), every σ ∈ F2
of even Hamming weight
(1+R2 )2
d(σ) = 2j has the same fiber cardinality 2m−N +1 and weight proportional to R−2j , so
N  −2j
j≥1 2j R
µlab (d > 0) = P
≤ (2N −1 − 1)R−2 .
N  −2j
R
j≥0 2j

P

Since conditional variance is at most 1 pointwise, gap(Klab ) ≤ 4R−2 + (2N −1 − 1)R−2 = (2N −1 +
3)R−2 .

Table 1: Exact integer ceiling upper bounds on − log2 (gap(Klab )) (computed strictly in Q)
from Theorem 1.1(i), writing Dexact := 288GB 2 (1 + 18B)R7 with B := ⌈16GR2 ⌉ and Duniv :=
24,580,908 G4 R13 . (At t = 0, the true gap is 1.)
G

t

B

⌈log2 Dexact ⌉

⌈log2 Duniv ⌉

2
2
2
2
4
4
4
4
8
8
8
8

0
10
50
100
0
10
50
100
0
10
50
100

32
3,872
83,232
326,432
64
7,744
166,464
652,864
128
15,488
332,928
1,305,728

29
74
103
115
33
78
107
119
37
82
111
123

29
74
103
116
33
78
107
120
37
82
111
124

Remark 4.1 (Auxiliary internal consistency checks). Every proof step of Theorem 1.1 is selfcontained (with [1] specifying the Davies model normalization and [2] cited for background on
the coupling argument proved directly in Lemma 3.2) and does not rely on computation. As
internal consistency checks, the accompanying repository provides: (1) a zero-float exact-Q script
8


verifying the arithmetic constants 24,580,908, 22,413,312, 73,742,724, 67,239,936, 459/2048 < 1/2,
the sharp TV identity, the block-lifting multiplicities, and all twelve rows of Table 1; (2) a pytest
suite testing cohomology block-diagonalization for Z2 , Z3 , Z4 , the star bound (8), greedy block
partitions on 200 random degree-≤ 3 trees, the full 64 × 64 GNS Davies generator on C3 for Z2 ,
and the t = 0, m = 1, and fixed-graph ΘG (R−2 ) bounds; and (3) a pure-Init Lean 4.36.0 file
checking the elementary algebraic, Dobrushin, block-size, and coefficient inequalities (verified with
leanchecker –fresh).

5

Open Problems

Theorem 1.1 establishes volume-uniform polynomial lower bounds gap(Klab ) = Ω(G−4 R−13 ) and
gapGNS (KG,β ) = Ω(G−6 R−13 ) for every nontrivial finite Abelian group on max-degree-3 graphs,
together with the matching fixed-graph scaling gap(Klab ) = ΘG (R−2 ) for Γ = Z2 on fixed connected
graphs containing a cycle. Three open directions remain: (1) tightening the volume-uniform
temperature exponent from R−13 toward R−2 (and the group-order exponent from G−4 / G−6 ), (2)
proving a polynomial-in-R−1 all-temperature spectral gap for non-Abelian finite groups Γ (where
the Peter–Weyl blocks have dλ > 1), and (3) extending polynomial-in-R−1 temperature scaling to
general finite-group full 2D quantum double models with plaquette operators Av +Bp , strengthening
existing thermodynamic-limit gap results such as [3] (for the 2D toric code, exponential-in-β volumeindependent bounds are already known).

References
[1] R. Hayakawa, A. Southwell, C. M. G. Leditto, K.-C. Chen, and M.-H. Hsieh, Double Localization
for Quantum Gibbs Sampler Gaps: From an Abstract Framework to Finite-Group Models,
arXiv:2609.39802 (2026).
[2] D. A. Levin and Y. Peres, Markov Chains and Mixing Times, 2nd ed., AMS, Providence, RI
(2017).
[3] A. Lucia, D. Pérez-García, and A. Pérez-Hernández, Thermalization in Kitaev’s quantum double
models via tensor network techniques, Forum Math. Sigma 11 (2023), e107 (arXiv:2107.01628).

9
