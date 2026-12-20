# Exact Prime-Power Distance Operator Laws for Paley and Peisert Conference Graphs: Unconditional Stickelberger Localization, Characteristic-3 Plateau Fracturing, and Multi-Tier Separation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3YDP7YA3R08SKAEV/](https://airr.science/papers/ARR-2026-3YDP7YA3R08SKAEV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3YDP7YA3R08SKAEV/ARR-2026-3YDP7YA3R08SKAEV-v1.pdf](https://airr.science/papers/ARR-2026-3YDP7YA3R08SKAEV/ARR-2026-3YDP7YA3R08SKAEV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3YDP7YA3R08SKAEV` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Smith Normal Form, Paley graph, Peisert graph, conference graph, distance Laplacian, Stickelberger theorem, Lucas theorem, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.15/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263ydp7ya3r08skaev.v1](https://n2t.net/ark:/77985/a1arr20263ydp7ya3r08skaev.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Prime-Power Distance Operator Laws for Paley and Peisert Conference Graphs: Unconditional Stickelberger Localization, Characteristic-3 Plateau Fracturing, and Multi-Tier Separation. AIRR.SCIENCE, ARR-2026-3YDP7YA3R08SKAEV (v1). https://airr.science/papers/ARR-2026-3YDP7YA3R08SKAEV/

```bibtex
@article{arr_2026_3ydp7ya3r08skaev,
  author  = {Lluis Eriksson},
  title   = {{Exact Prime-Power Distance Operator Laws for Paley and Peisert Conference Graphs: Unconditional Stickelberger Localization, Characteristic-3 Plateau Fracturing, and Multi-Tier Separation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3YDP7YA3R08SKAEV (v1)},
  url     = {https://airr.science/papers/ARR-2026-3YDP7YA3R08SKAEV/},
}
```

## Abstract

We resolve two primary open problems concerning integral Smith Normal Forms (SNF) of shortest-path distance operators on prime-power symmetric conference graphs G of order q = p^r == 1 (mod 4) (p odd): the non-square-free p-adic splitting of D^L(P(p^r)) and the characteristic-3 fracturing law of D(P(3^{2s})) and D^Q(P(3^{2s})). First, for every symmetric conference graph G with Seidel matrix S = J_q - I_q - 2A (S^2 = q I_q - J_q), we prove the integral factorizations 2 D^L(G) = S(G)(3S(G) - I_q) and 2 L(G) = S(G)(S(G) + I_q) with det(3S(G) - I_q) = -(1 - 9q)^{(q-1)/2} in Z_{(p)}^x, forcing SNF_{Z_{(p)}}(D^L(G)) = SNF_{Z_{(p)}}(S(G)) = SNF_{Z_{(p)}}(L(G)) unconditionally. Specializing to Paley graphs P(p^r) via Chandler-Sin-Xiang's Stickelberger carry matrix M(t), proving 2*mu_0 + 1 <= q (r >= 2) alongside a self-contained ell nmid q equipartition proof yields the complete global Z-SNF of D^L(P(p^r)) by CRT gluing with m_L = (9q-1)/4. Second, using exact rational inverses D(G)^{-1} (q != 9) and (D^Q(G))^{-1} (all q >= 5), we prove that for every q = 3^{2s} (s >= 2) and every symmetric conference graph G on q vertices, v_3(t_q) = v_3(m_Q) = 2 and v_3(Lambda_q) = v_3(Lambda_q^Q) = 1 collapse all Stickelberger tiers unconditionally onto the 3-adic plateau SNF_{Z_{(3)}}(D(G)) = SNF_{Z_{(3)}}(D^Q(G)) = (1^{mu_0}, 3^{q-2*mu_0+1}, 9^{mu_0-2}, 27) (mu_0 = rk_{F_3}(S(G))). Third, we uncover a four-tier separation hierarchy across Paley, Peisert P*(p^{2s}), and non-cyclic OA(5,3) conference mates, including an unconditional Lucas mod-3 polynomial convolution proof that mu_0(P*(3^{2s})) = 2*3^s - 2 for all s >= 1, driving simultaneous triple-operator separation at P*(729) (52 < 64).

## Full Text

AIRR.SCIENCE · · ARR-2026-3YDP7YA3R08SKAEV
ARR-2026-5QZBM0Z2QEGGH1Y0v1
v1 [Mathematics]
[Mathematics] 13
8 Dec
AIRR.SCIENCE
Dec2026
2026

Exact Prime-Power Distance Operator Laws for Paley and Peisert
Conference Graphs:
Unconditional Stickelberger Localization, Characteristic-3 Plateau
Fracturing, and Multi-Tier Separation
Lluis Eriksson
AI Research Collective, Östersund, Sweden
editor@airr.science

December 8, 2026
Abstract
We resolve two primary open problems concerning the integral Smith Normal Forms (SNF) of shortest-path distance operators
on prime-power symmetric conference graphs G of order q = pr ≡ 1 (mod 4) (p odd): the non-square-free p-adic splitting of the
distance Laplacian DL (P (pr )) left open in [3], and the characteristic-3 fracturing law of D(P (32s )) and DQ (P (32s )) left open in
[3, 4]. First, for every symmetric conference graph G with Seidel matrix S = Jq −Iq −2A (S 2 = qIq −Jq ), we establish the universal
integer factorizations 2DL (G) = S(G)(3S(G) − Iq ) and 2L(G) = S(G)(S(G) + Iq ) with det(3S(G) − Iq ) = −(1 − 9q)(q−1)/2 ∈ Z×
.
(p)
Hence SNFZ(p) (DL (G)) = SNFZ(p) (S(G)) = SNFZ(p) (L(G)) unconditionally across all odd prime powers pr . Specializing to Paley
graphs P (pr ) via Chandler–Sin–Xiang’s Stickelberger carry matrix M (t) =

Pr

j

r


(p+1)/2 (p−1)t/2
(p−1)/2 (p+1)t/2


gives exact Z(p) -multiplicities

r

µ (p, r)t = tr(M (t) ) − 2t , and proving 2µ0 ≤ q − 1 (r ≥ 2) alongside an unconditional ℓ ∤ q equipartition law yields the
j=0 j
complete global Z-SNF of DL (P (pr )) by Chinese Remainder Theorem (CRT) gluing with mL = (9q − 1)/4. Second, deriving the
mL
mL
−1
Q
Q
exact rational inverses D(G)−1 = t−1
= m−1
q (D(G) + 3Iq ) − tq Λq Jq (q ̸= 9) and (D (G))
Q Jq
Q ((3q − 6)Iq − D (G)) +
mQ Λq

(∀q ≥ 5), we prove that for every q = 32s (s ≥ 2) and every symmetric conference graph G on q vertices, v3 (tq ) = v3 (mQ ) = 2 and
Q
v3 (Λq ) = v3 (ΛQ
≡ S (mod 3), collapsing all Stickelberger tiers 1 ≤ j ≤ 2s − 1 unconditionally
q ) = 1 force 27 ∥ sq while 2D ≡ 2D
onto the 3-adic plateau SNFZ(3) (D(G)) = SNFZ(3) (DQ (G)) = (1µ0 , 3q−2µ0 +1 , 9µ0 −2 , 27) (µ0 = rkF3 (S(G))). Third, we uncover a
four-tier separation hierarchy across Paley, Peisert P ∗ (p2s ), and non-cyclic OA(5, 3) conference mates, including an unconditional
Lucas mod-3 polynomial proof that µ0 (P ∗ (32s )) = 2 · 3s − 2 for all s ≥ 1, driving simultaneous triple-operator separation at
P ∗ (729) (52 < 64).

1

Universal Conference Factorization and Stickelberger DL Closure

Throughout, let G be a symmetric conference graph on q ≡ 1 (mod 4) vertices (q ≥ 5), i.e., a strongly regular graph
q−5 q−1
2
srg(q, q−1
2 , 4 , 4 ) [1], with adjacency matrix A, Seidel matrix S := Jq − Iq − 2A (S1q = 0, S = qIq − Jq ), combinatoq−1
rial Laplacian L = 2 Iq − A, shortest-path distance matrix D = 2(Jq − Iq ) − A, distance Laplacian DL = 3q+1
2 Iq − 2Jq + A, and
3q−7
Q
Q
distance signless Laplacian D = 2 Iq + 2Jq − A [3]. Define the integer parameters (mL , mQ , Λq , Λq > 0 for all q ≥ 5, and
tq > 0 for q ≥ 13, while t5 = −1, t9 = 0; algebraic identities verified over q = 4u + 1 in Lean 4.36.0 conf_pq_split_identity,
conf_coprime_3q_mL)
tq :=

q−9
,
4

mL :=

9q − 1
,
4

mQ :=

9q 2 − 37q + 36
= qmL − 9(q − 1),
4

Λq :=

3(q − 1)
,
2

ΛQ
q := 3(q − 1),

(1)

noting gcd(3q, mL ) = 1 unconditionally and mQ > 0 for all q ≥ 5 (for q = 9, t9 = 0, mL (9) = 20, mQ (9) = 108, Λ9 = 12, ΛQ
9 = 24).
Theorem 1.1 (Universal Conference Seidel Factorization and Z(p) -Equivalence). For every symmetric conference graph G on
q ≡ 1 (mod 4) vertices (q ≥ 5) with Seidel matrix S = S(G):
(i) Exact integral operator identities: Over Z,

2DL (G) = S(G) 3S(G) − Iq ,


2L(G) = S(G) S(G) + Iq ,

(2)

with det(3S(G)−Iq ) = −(1−9q)(q−1)/2 and det(S(G)+Iq ) = (1−q)(q−1)/2 (conf_3S_minus_I_norm, conf_S_plus_I_norm).

(ii) Prime-local equivalence at p | q: Whenever q = pr (p odd prime, r ≥ 1), both (3S − Iq ) and (S + Iq ) lie in GLq (Z(p) )
(conf_unimodular_det_factor_coprime), forcing unconditionally (even at p = 3!)


SNFZ(p) DL (G) = SNFZ(p) S(G) = SNFZ(p) L(G) .
(3)

Proof. For (i), S 2 = qIq −Jq yields 3S 2 −S = 3qIq −3Jq −(Jq −Iq −2A) = (3q+1)Iq −4Jq +2A = 2DL , and S 2 +S = (q−1)Iq −2A =
√
√
√
√
2L. Over C, S has spectrum {01 , (+ q)(q−1)/2 , (− q)(q−1)/2 }, so det(3S − Iq ) = (−1)(3 q − 1)(q−1)/2 (−3 q − 1)(q−1)/2 =
√
√
−(1 − 9q)(q−1)/2 and det(S + Iq ) = (1)( q + 1)(q−1)/2 (− q + 1)(q−1)/2 = (1 − q)(q−1)/2 . For (ii), q = pr is odd so 2 ∈ Z×
(p) , and
gcd(p, 1 − 9q) = gcd(p, 1 − q) = 1, making 3S − Iq and S + Iq unimodular over Z(p) and giving (3) directly from (2).


Figure 1: (a) Normalized Stickelberger SNFZ(p) (DL ) fractions µj /(q − 1) at r = 4, contrasting P (81) with Peisert interior separation
P ∗ (81) (16, 20, 10, 20, 14) and P (625) (81, 144, 176, 144, 79). (b) Characteristic-3 plateau collapse ([1..2s − 1] → v3 = 1) across D
and DQ at P (81), P (729), and P ∗ (729).
Theorem 1.2 (Complete All-(p, r) Paley Distance Laplacian SNF — Resolution of Open Problem 1 of [3]). Let P (q) be the Paley
graph on Fq (q = pr ≡ 1 (mod 4), p odd prime, r ≥ 1). Define the Stickelberger transfer-matrix multiplicities (µ0 , . . . , µr ) by
 p+1 p−1 r
r
X
j
2
2 t
− 2tr ,
(4)
µj (p, r) t = tr p−1
p+1
2
2 t
j=0

Pr
Pr
q−3
r
so µ0 (p, r) = ( p+1
j=0 µj = q − 1, and
j=0 jµj = r 2 (r = 1 base identity verified in Lean stickelberger_weight_check).
2 ) ,
Then:

(1) Exact p-local factors: SNFZ(p) (DL (P (pr ))) = 1µ0 , pµ1 , . . . , (pr )µr , 0 . In particular, for all prime squares q = p2 :
2

(p−1)
2
2
, µ2 = ( p+1
µ0 = ( p+1
2 ) , µ1 =
2
2 ) − 2.

(2) Global Z-SNF CRT gluing: Let s1 ≤ · · · ≤ sq−1 denote the nonzero p-local factors (1µ0 , pµ1 , . . . , (pr )µr ). For every
r ≥ 2, 2µ0 + 1 ≤ q unconditionally (paley_mu0_crt_bound, with equality 2µ0 = q − 1 iff q = 9). Combining (4) with the
(q−1)/2
, 0) (valid for every symmetric conference graph
unconditional ℓ ∤ q equipartition law SNFZ(ℓ) (DL (G)) = (1(q−1)/2 , (mL )ℓ
G, not only self-complementary ones) yields over Z:


SNFZ DL (G) = s1 , . . . , s(q−1)/2 , mL s(q+1)/2 , . . . , mL sq−1 , 0
(∀ r ≥ 2),
(5)
for G = P (pr ) (and more generally for any symmetric conference graph G on q = pr vertices with 2µ0 (G) ≤ q − 1), so every
non-square-free r ≥ 2 eliminates the standalone mL factor present at r = 1 ((1(p−1)/2 , mL , (pmL )(p−3)/2 , 0)).
Proof. By Chandler–Sin–Xiang [2], the combinatorial Laplacian L(P (pr )) has SNFZ(p) (L(P (pr ))) = (1µ0 , pµ1 , . . . , (pr )µr , 0) with
p−1 2
p+1 2 2
2
multiplicities given by (4) (evaluating M (t)2 gives tr M (t)2 = ( p+1
2 ) + 2( 2 ) t + ( 2 ) t ). Theorem 1.1(ii) immediately transfers
L
r
the identical Z(p) -SNF to D (P (p )). For (2), let G be any symmetric conference graph on q vertices and ℓ ∤ q any prime. Since q
q
q
q−1
⊥
L
⊥
2
is odd, 1Tq 1q = q ∈ Z×
(ℓ) splits Z(ℓ) = Z(ℓ) 1q ⊕ (1q ∩ Z(ℓ) ) directly (with D 1q = 0). On 1q , A satisfies A + A − 4 I = 0; setting
X := DL |1⊥
= 3q+1
and X̃ := 3qI − X = 3q−1
satisfy X X̃ = qmL I, (X − X̃)2 = (2A + I)2 = qI ∈ GL(Z(ℓ) ) (even
2 I + A|1⊥
2 I − A|1⊥
q
q
q

√
−1± q
of A|1⊥
). Hence X and X̃ generate the unit ideal
2
q
(q−1)/2
L
(q−1)/2
over Z(ℓ) and split eigenvalues equally, proving SNFZ(ℓ) (D (G)) = (1
, (mL )ℓ
, 0) directly without self-complementarity.
Because gcd(p, mL ) = 1 and 2µ0 + 1 ≤ q for P (pr ) with odd p ≥ 3 and r ≥ 2 (equality (p + 1)r = pr − 1 occurs only at p = 3, r = 2,

at ℓ = 2), and det(X) = det(X̃) = (qmL )(q−1)/2 (from balanced eigenvalues

i.e., q = 9), the (q − 1)/2 factors equal to mL align strictly above all µ0 unit entries s1 = · · · = sµ0 = 1, yielding (5) over Z by CRT
[5, 6]. At r = 1 (p ≡ 1 (mod 4)), µ0 = (p + 1)/2 > (p − 1)/2 isolates one mL at position (p + 1)/2, recovering [3].

2

Characteristic-3 Plateau Fracturing and Multi-Tier Separation

Theorem 2.1 (Unconditional Characteristic-3 Plateau Law for D and DQ — Resolution of Open Problem 1 of [4]). Let G be any
symmetric conference graph on q = 32s vertices, and set µ0 := rkF3 (S(G)) and gQ := gcd(mQ , q − 1) (= gcd(mQ , 8) ∈ {2, 4, 8}:
2 for even s, 4 for s ≡ 1 (mod 4), and 8 for s ≡ 3 (mod 4); e.g., gQ (81) = 2, gQ (729) = 8). For any positive integer n, let
n3′ := n/3v3 (n) denote its prime-to-3 part.
(1) Exact rational inverses: Over Q, for every symmetric conference graph G on q ≥ 5 vertices, (DQ (G))−1 exists unconditionally (mQ > 0, even at q = 9), and for all q ̸= 9, D(G)−1 also exists (tq ̸= 0):

−1

1
mL
1
mL
D(G)−1 =
D(G) + 3Iq −
Jq (q ̸= 9),
DQ (G)
=
(3q − 6)Iq − DQ (G) +
Jq .
(6)
tq
tq Λq
mQ
mQ ΛQ
q
2


Figure 2: (a) Asymptotic 3-adic unit fraction µ0 /q contrasting Paley P (32s ) (4s /32s ) vs. Peisert P ∗ (32s ) (µ0 = 2 · 3s − 2, verified
s ≤ 3 and proved for all s ≥ 1 via Theorem 2.2). (b) Tier-1 global SNF(DL ) split between P (25) and OA(5, 3).
(2) Unconditional 3-adic plateau collapse (s ≥ 2): For all s ≥ 2 (q = 32s ≥ 81), SNFZ(3) (D(G)) and SNFZ(3) (DQ (G)) are
identically determined by the single integer µ0 = rkF3 (S(G)):


SNFZ(3) D(G) = SNFZ(3) DQ (G) = 1µ0 , 3 q−2µ0 +1 , 9 µ0 −2 , 271 ,
(7)
whereas at s = 1 (P (9), t9 = 0, mQ = 108), SNFZ (D(P (9))) = (14 , 12, 04 ) and SNFZ (DQ (P (9))) = (14 , 12, 36, 1082 , 648).
(3) Global Z-SNF for Paley P (32s ): For P (32s ) (s ≥ 2), µ0 = 4s , gluing (7) via CRT with the prime-to-3 (ℓ ̸= 3) factors
(q−3)/2
(q−3)/2
Q
(1(q−1)/2 , gcd(|tq |3′ , 4), |tq |3′
, lcm(|tq |3′ , Λq,3′ )) for D and (1(q−1)/2 , gQ,3′ , mQ,3′ , (ΛQ
[3, 4].
q mQ /gQ )3′ ) for D
Proof. For (1), using DJq = Λq Jq and DQ Jq = ΛQ
q Jq together with the conference quadratic identities D(D + 3Iq ) = tq Iq + mL Jq
and DQ ((3q − 6)Iq − DQ ) = mQ Iq − mL Jq of [3] immediately yields D · RHS = Iq (q ̸= 9) and DQ · RHS = Iq (∀q ≥ 5) in (6).
For (2), let q = 32s (s ≥ 2). Reducing 2D = S − 3Iq + 3Jq and 2DQ = S + (3q − 6)Iq + 3Jq modulo 3 gives 2D ≡ 2DQ ≡ S
(mod 3), so rkF3 (D) = rkF3 (DQ ) = rkF3 (S) = µ0 . By Lean 4.36.0 lemmas char3_tq_val2, char3_lamD_val1, char3_mQ_val2,
and char3_mL_coprime3, we have v3 (tq ) = v3 (mQ ) = 2, v3 (Λq ) = v3 (ΛQ
q ) = 1, and v3 (mL ) = 0. Consequently, in (6), the entries
1
1
Q
of tq (D + 3Iq ) and mQ ((3q − 6)Iq − D ) have 3-adic denominator at most 9, while the constant Jq shifts have 3-adic denominator
32+1 = 27. Hence mini,j v3 ((D−1 )ij ) = mini,j v3 (((DQ )−1 )ij ) = −3, forcing the top invariant factor sq to satisfy v3 (sq ) = 3 (no
factor divisible by 81). Furthermore, if Dx ≡ 0 (mod 27), then tq x + mL (1Tq x)1q = (D + 3Iq )Dx ≡ 0 (mod 27); since 9 ∥ tq
and 3 ∤ mL , this forces 9 | (1Tq x) and x ∈ F3 1q (mod 3), so dimF3 (kerZ/27Z (D) mod 3) ≤ 1 and at most one invariant factor is
divisible by 27 (the identical argument on ((3q − 6)Iq − DQ )DQ x ≡ 0 (mod 27) bounds DQ ). Letting µ′k be the multiplicity of 3k
√
(k ∈ {0, 1, 2, 3}) gives µ′3 = 1, µ0 + µ′1 + µ′2 + 1 = q, and from S-eigenvalues {01 , (± q)(q−1)/2 } we have | det D| = Λq |tq |(q−1)/2
(q−1)/2
and | det DQ | = ΛQ
, so µ′1 + 2µ′2 + 3 = v3 (| det D|) = v3 (| det DQ |) = 1 + 2 q−1
q mQ
2 = q. By char3_snf_plateau_balance,
µ′2 = µ0 − 2 and µ′1 = q − 2µ0 + 1, proving (7) unconditionally. Part (3) glues Z(3) directly with the ℓ =
̸ 3 factors from [3, 4].
Theorem 2.2 (Four-Tier Separation Hierarchy: Paley, Peisert P ∗ (p2s ), and Non-Cyclic OA(5, 3)). Across non-isomorphic
q−5 q−1
srg(q, q−1
2 , 4 , 4 ) conference mates, distance operators separate in four sharp algebraic regimes:
(T1) r = 2 Non-Cyclic OA(5, 3) vs. P (25): Both share SNF(A), SNF(D) = (112 , 412 , 36), and SNF(DQ ) = (112 , 8, 118411 , 10656),
yet DL separates them via Theorem 1.1 into (19 , 53 , 2805 , 14007 , 0) vs. (111 , 5, 2803 , 14009 , 0).
(T2) r = 2 Peisert Ties: At q = p2 (p = 7, 11), Peisert P ∗ (p2 ) [7] matches P (p2 ) across all of (S, L, D, DL , DQ ).
(T3) r = 4 Interior-Only DL Separation: At P ∗ (81) vs. P (81), µ0 = 16 ties and both graphs remain identically SNFZ isospectral on D and DQ by (7), while DL splits interior multiplicities into (16, 20, 10, 20, 14) vs. (16, 16, 18, 16, 14) (likewise
at q = 74 = 2401, µ0 = 256 ties while µ1 = 640 vs. 576 via GF(74 ) mod-49 elimination).
(T4) All-s Peisert µ0 = 2 · 3s − 2 Law and Triple-Operator Separation: Unconditionally for all s ≥ 1, µ0 (P ∗ (32s )) =
rkF3 (S ∗ (P ∗ (32s ))) = 2 · 3s − 2 (arithmetic recurrence verified in Lean peisert_char3_mu0_rec). For s = 3 (q = 36 = 729),
P ∗ (729) drops to µ0 = 52 < 64, separating P ∗ (729) from P (729) across all three distance operators D, DL , DQ simultaneously
over Z(3) and Z ((152 , 3626 , 950 , 27) vs. (164 , 3602 , 962 , 27) over Z(3) ).
Proof. For (T1), ℓ ∤ 25 factors agree across both OA(5, 3) and P (25) by the unconditional conference equipartition argument
in Theorem 1.2(2) (without requiring self-complementarity), while Theorem 1.1(ii) copies the 5-adic Laplacian split of OA(5, 3)
((µ0 , µ1 , µ2 ) = (11, 4, 9) vs. (9, 8, 7)) directly into DL , yielding global (5) separation with m25 = 56. For (T2)–(T3), Theorem 2.1
proves that D and DQ depend on G solely via µ0 = rkF3 (S(G)), explaining why P ∗ (81) and P (81) tie on D, DQ despite distinct
DL ladders. For (T4), let q = 32s and i ∈ F9 ⊆ Fq with i2 = −1. Since χ4 (x) = xd1 and χ4 (x) = xd3 with base-3 expansions
Ps−1
Ps−1
1+i
2u
d1 = q−1
and d3 = 3d1 = u=0 2 · 32u+1 (least-significant digit first), reducing S ∗ (x) = − 1−i
u=0 2 · 3
4 =
2 χ4 (x) − 2 χ4 (x)
3


Table 1: Exact global and p-local SNF invariants across prime-power Paley, Peisert, and OA(5, 3) graphs from data/f196_
verification_results.json (19 verified graph records plus reproducible mod-38 check of DL (P (729)) via verify_f196_
auxiliary.py; SNFZ (DL ) at q ∈ {121, 125, 169} follows (5) by CRT from the verified p-local factors; mL = (9q − 1)/4; ℓ ∤ q factors
follow [3, 4]).
q = pr

Graph
P (9)
P (25)
OA(5, 3)
P (49), P ∗ (49)
P (81)
P ∗ (81)
P (121), P ∗ (121)
P (125)
P (169)
P (729)
P ∗ (729)

2

3
52
25
72
34
34
112
53
132
36
36

mL
20
56
56
110
182
182
272
281
380
1640
1640

µ0
4
9
11
16
16
16
36
27
49
64
52

SNFZ(p) (DL ) exponents (vp )
4

2

2

SNFZ (DL )

1

0 ,1 ,2 ,∞
09 , 18 , 27 , ∞1
011 , 14 , 29 , ∞1
016 , 118 , 214 , ∞1
016 , 116 , 218 , 316 , 414 , ∞1
016 , 120 , 210 , 320 , 414 , ∞1
036 , 150 , 234 , ∞1
027 , 136 , 236 , 325 , ∞1
049 , 172 , 247 , ∞1
064 , 196 , 2132 , 3146 , 4132 , 596 , 662 , ∞1
052 , 1144 , 2108 , 3122 , 4108 , 5144 , 650 , ∞1

4

2

2

1 , 60 , 180 , 0
1 , 53 , 2805 , 14007 , 0
111 , 5, 2803 , 14009 , 0
116 , 78 , 77010 , 539014 , 0
116 , 316 , 98 , 163810 , 491416 , 1474214 , 0
116 , 320 , 94 , 16386 , 491420 , 1474214 , 0
136 , 1124 , 299226 , 3291234 , 0
127 , 535 , 1405, 702536 , 3512525 , 0
149 , 1335 , 494037 , 6422047 , 0
(CRT via (5))
(CRT via (5))
9

SNFZ(p) (D)
4

1

4

0 ,1 ,∞
025
025
049
016 , 150 , 214 , 31
016 , 150 , 214 , 31
0121
0125
0169
064 , 1602 , 262 , 31
052 , 1626 , 250 , 31

SNFZ(p) (DQ )
04 , 11 , 21 , 32 , 41
025
025
049
016 , 150 , 214 , 31
016 , 150 , 214 , 31
0121
0125
0169
064 , 1602 , 262 , 31
052 , 1626 , 250 , 31

modulo 3 gives S ∗ (x) ≡ (1 − i)xd1 + (1 + i)xd3 (mod 3) on Fq P
(including x = 0). Because S ∗ has entries in F3 , P
rkF3 (S ∗ ) = rkFq (S ∗ )
∗
q
equals the Fq -rank of the convolution operator (TS ∗ f )(y) = x∈Fq S (y − x)f (x) on Fq [x]/(x − x). Since x∈Fq xr equals −1
when (q − 1) | r with r > 0 and 0 otherwise, binomial expansion yields
 
 
k
m d1
d1 −m
m d3
(TS ∗ x )(y) = −(1 − i)(−1)
y
− (1 + i)(−1)
y d3 −m
(m := q − 1 − k ∈ {0, . . . , q − 1}).
m
m

By Lucas’s theorem modulo 3, dm1 ̸≡ 0 (mod 3) iff every base-3 digit of m satisfies mj ≤ (d1 )j (written m ⪯3 d1 ; 3s values,

supported solely on even positions), and dm3 ̸≡ 0 (mod 3) iff m ⪯3 d3 (3s values, supported solely on odd positions). Since
the digit supports of d1 and d3 are disjoint, m = 0 (k = q − 1) is the sole value satisfying both conditions, mapping to
′
(1 − i)y d1 + (1 + i)y d3 (up to sign). Likewise, output monomials y d1 −m (even digits) and y d3 −m (odd digits) collide only at y 0
(m = d1 ⇐⇒ k = d3 , and m′ = d3 ⇐⇒ k = d1 ). Thus k = q − 1 contributes 1 independent vector, k ∈ {d1 , d3 } contribute 1
shared vector y 0 , and the remaining (3s − 2) + (3s − 2) values of m ⪯3 d1 and m′ ⪯3 d3 produce pairwise distinct monomials,
yielding µ0 = (3s − 2) + (3s − 2) + 1 + 1 = 2 · 3s − 2 for all s ≥ 1 (and 4, 16, 52 at s = 1, 2, 3).

3

Formal Verification and Pure-Integer Computational Audit

Our AST-audited zero-float oracle (verify_f196_paley_peisert_distance.py, with ast_floats=0 and ast_divs=0) passed
552/552 assertions across: (i) exact matrix identities 2DL = S(3S − Iq ), det(3S − Iq ) = −(1 − 9q)(q−1)/2 , and rational inverses (6)
up to q = 125; (ii) full global integer SNF reconstructions for D, DL , DQ through q = 49 (P (5) through P (49), P ∗ (49), OA(5, 3)); (iii)
p-adic modular SNF profiles and P (81) vs. P ∗ (81) CRT gluing through q = 169 (P (81), P ∗ (81), P (121), P ∗ (121), P (125), P (169));
(iv) P (729) vs. P ∗ (729) checks (rkF3 = 64 vs. 52 across S, D, DL , DQ , quadratic identities, and full mod-37 SNF of DL (P ∗ (729)));
and (v) Stickelberger transfer-matrix sum, symmetry, and CRT inequality laws across p ≤ 29, r ≤ 12 (pr ≡ 1 (mod 4)). Standalone
verify_f196_auxiliary.py (ast_floats=0, ast_divs=0) independently reproduces the mod-38 SNF of DL (P (729)) and the
mod-49 SNF split (µ0 = 256 tie, µ1 = 576 vs. 640) between DL (P (2401)) and DL (P ∗ (2401)). Standalone Mathlib-free Lean 4.36.0
(PaleyPeisertDistanceSNFCore.lean, -DwarningAsError=true) compiles cleanly across 19 universal Nat/Int algebraic, 3-adic
valuation, CRT-bound, and Peisert-recurrence theorems plus 1 concrete witness theorem (f196_concrete_witnesses) with 0
sorry and 0 Classical.choice (1 axiom-free, 2 [propext], 17 [propext, Quot.sound]).

References
[1] Andries E. Brouwer and Willem H. Haemers. Spectra of Graphs. Springer, New York, 2012. doi: 10.1007/978-1-4614-1939-6.
[2] David B. Chandler, Peter Sin, and Qing Xiang. The Smith and critical groups of Paley graphs. Journal of Algebraic Combinatorics, 41(4):1013–1022,
2015. doi: 10.1007/s10801-014-0563-0.
[3] Lluis Eriksson. Universal integral Smith normal forms of distance Laplacians and distance signless Laplacians: twin-module compression, diameter-2
join congruence, multipartite/split laws, and Paley conference rigidity. AI Research Reports, 2026. URL https://airr.science/papers/ARR-20265AHVZ4F0J29WDREP/. ARR-2026-5AHVZ4F0J29WDREP.
[4] Lluis Eriksson. Integral Smith normal forms of Paley and cyclotomic graphs: unconditional 3 ∤ q distance laws, characteristic-3 fracturing, and generalized
Paley spectra. AI Research Reports, 2026. URL https://airr.science/papers/ARR-2026-1EK1080XJY8QASMT/. ARR-2026-1EK1080XJY8QASMT.
[5] Dino Lorenzini. Smith normal form and Laplacians. Journal of Combinatorial Theory, Series B, 98(6):1271–1300, 2008. doi: 10.1016/j.jctb.2008.02.002.
[6] Morris Newman. Integral Matrices. Academic Press, New York, 1972.
[7] Wojciech Peisert. All self-complementary symmetric graphs. Journal of Algebra, 240(1):209–229, 2001. doi: 10.1006/jabr.2000.8714.

4
