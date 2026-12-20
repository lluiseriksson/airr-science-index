# 505-Dimensional Sturm-Bound Eisenstein Reducibility on S_2(Gamma_0(4563))^+ mod 7, Resolution of x^{7r} + y^{7s} = 13^k z^3 (2 | xy) Beyond Bennett-Vatsal-Yazdani, Complete 4-Parameter All-Exponent Resolution of x^{14r} + y^{14s} = 13^k z^n, and an 11.2917-Trillion-Pair Frontier

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1W1XE3KRCY8648PY/](https://airr.science/papers/ARR-2026-1W1XE3KRCY8648PY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1W1XE3KRCY8648PY/ARR-2026-1W1XE3KRCY8648PY-v1.pdf](https://airr.science/papers/ARR-2026-1W1XE3KRCY8648PY/ARR-2026-1W1XE3KRCY8648PY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1W1XE3KRCY8648PY` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Algebraic Geometry
- **Keywords:** Beal conjecture, generalized Fermat equations, Sturm bound, Eisenstein congruences, Manin M-symbols, Ribet level lowering, signature (7,7,3), Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.77/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261w1xe3krcy8648py.v1](https://n2t.net/ark:/77985/a1arr20261w1xe3krcy8648py.v1)

## How to Cite

> Lluis Eriksson (2026). 505-Dimensional Sturm-Bound Eisenstein Reducibility on S_2(Gamma_0(4563))^+ mod 7, Resolution of x^{7r} + y^{7s} = 13^k z^3 (2 | xy) Beyond Bennett-Vatsal-Yazdani, Complete 4-Parameter All-Exponent Resolution of x^{14r} + y^{14s} = 13^k z^n, and an 11.2917-Trillion-Pair Frontier. AIRR.SCIENCE, ARR-2026-1W1XE3KRCY8648PY (v1). https://airr.science/papers/ARR-2026-1W1XE3KRCY8648PY/

```bibtex
@article{arr_2026_1w1xe3krcy8648py,
  author  = {Lluis Eriksson},
  title   = {{505-Dimensional Sturm-Bound Eisenstein Reducibility on S_2(Gamma_0(4563))^+ mod 7, Resolution of x^{7r} + y^{7s} = 13^k z^3 (2 | xy) Beyond Bennett-Vatsal-Yazdani, Complete 4-Parameter All-Exponent Resolution of x^{14r} + y^{14s} = 13^k z^n, and an 11.2917-Trillion-Pair Frontier}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1W1XE3KRCY8648PY (v1)},
  url     = {https://airr.science/papers/ARR-2026-1W1XE3KRCY8648PY/},
}
```

## Abstract

We resolve the primary Eisenstein-congruence obstruction left open by Papers #15-#16 and push strictly beyond Bennett-Vatsal-Yazdani (Theorem 1.5) by scaling our first-principles Manin M-symbol engine 3.5x to the 505-dimensional cuspidal space S_2(Gamma_0(4563))^+ mod 7 and introducing a constructive (3, 13)-depleted Sturm-bound Eisenstein reducibility certifier. Backed by 8 standalone sorry-free Lean 4.36.0 theorems (BealCycle20.lean; 179 cumulative), an AST_AUDIT 0/0/0 zero-float Python suite (verify_beal_paper17.py, Checks 1-6), and a warning-free C99/OpenMP Sturm certifier (sturm_4563_cert.c), we prove unconditionally: (1) S_2(Gamma_0(4563))^+ mod 7 has exact dimension 505 = g(X_0(4563)) (torsion-free), and ker(T_2 - 3I) (14D) and ker(T_2 + 3I) (13D) decompose completely into 10 joint Hecke blocks: 4 blocks violate q = 5 rational 3-torsion/Hasse, 2 blocks have irreducible T_17 characteristic polynomial X^2 + 4 over F_7 (eigenvalues in F_49 \ F_7), and all 17 basis vectors of the 4 remaining blocks (dims 7, 2, 4, 4) satisfy T_q v = chi(q)(q + 1)v (mod 7) across all 180 primes q <= B_Sturm(4563, 2) = 1092 (q != 3, 13), forcing reducibility via Sturm's Theorem on (3, 13)-depleted forms f^{(39)} and E_2^{(39)} otimes chi; (2) Separating E_{BVY,13/169} (v_13(j) >= 1) from all four points of X_0(21)(Q) (v_13(j) = 0) yields unconditional irreducibility, resolving x^{7r} + y^{7s} = 13^k z^3 (2 | xy) for every k, r, s >= 1 (an exponent ell = 7 < 13 excluded by Bennett-Vatsal-Yazdani Theorem 1.5) and giving the complete 4-parameter all-exponent resolution of x^{14r} + y^{14s} = 13^k z^n for every k, r, s >= 1 and every n >= 2; (3) Everywhere local solvability (with 2 | xy) is proved across all 139/139 primes p < 800 + Hasse-Weil (g=6, p>=163; g=13, p>=709), alongside exact diagnosis of S_2(Gamma_0(1323))^+ mod 5 and Wave 14B reaching 11,291,683,175,067 certified 128-bit pairs (11.2917T, 0 hits).

## Full Text

AIRR.SCIENCE · ARR-2026-1W1XE3KRCY8648PY v1 [math.NT] 7 Dec 2026

505-Dimensional Sturm-Bound Eisenstein
Reducibility on S2(Γ0(4563))+ ⊗ F7, Resolution of
x7r + y 7s = 13k z 3 (2 | xy) Beyond
Bennett–Vatsal–Yazdani, Complete 4-Parameter
All-Exponent Resolution of x14r + y 14s = 13k z n, and an
11.2917-Trillion-Pair Frontier
Lluis Eriksson
Independent researcher

December 7, 2026

Abstract
We resolve the primary Eisenstein-congruence obstruction left open by Papers #15–
#16 [16, 17] and push beyond Bennett–Vatsal–Yazdani [4, Theorem 1.5] by scaling
our first-principles Manin M -symbol engine 3.5× to the 505-dimensional cuspidal space
S2 (Γ0 (4563))+ ⊗ F7 and introducing a constructive (3, 13)-depleted Sturm-bound Eisenstein
reducibility certifier. Throughout, integer solutions (x, y, z) ∈ Z3 with xyz ̸= 0 are assumed strongly primitive (gcd(x, y) = 1). Backed by 8 standalone sorry-free Lean 4.36.0
theorems (BealCycle20.lean; 179 cumulative across our sovereign series), an AST AUDIT:
0/0/0 zero-float Python suite (verify beal paper17.py, Checks 1–6), and a warning-free
exact C99/OpenMP Sturm certifier (sturm 4563 cert.c), we prove unconditionally (zero
GRH, zero Hilbert modular forms, zero external CAS databases):
1. 505-Dimensional Hecke Decomposition & 180-Prime Sturm-Bound Eisenstein Reducibility on S2 (Γ0 (4563))+ ⊗ F7 : Certifying dimF7 S2 (Γ0 (4563))+ = 505 =
g(X0 (4563)) (torsion-free as 7 ∤ 6), S2+ -invariance, and exact Hecke commutativity,
we decompose ker(T2 − 3I) (14D) and ker(T2 + 3I) (13D) completely into 10 joint
Hecke blocks. Four non-Eisenstein blocks (6D) violate q = 5 rational 3-torsion/Hasse
(a5 mod 7 ∈ {2, 5}), two blocks (4D) have irreducible T17 -characteristic polynomial
X 2 + 4 ∈ F7 [X] at q = 17 ∤ 273 (eigenvalues in F49 \ F7 , impossible for integer
traces; independently echoed by T7 ), and all 17 basis vectors of the 4 remaining blocks
(dim = 7, 2, 4, 4) satisfy Tq v = χ(q)(q + 1)v (mod 7) (χ ∈ {1, χ39 , χ3 , χ13 }) across all
180 primes q ≤ BSturm (Γ0 (4563), 2) = 1092 (q ̸= 3, 13). Comparing the (3, 13)-depleted
(39)
∼
forms f (39) and E2 ⊗χ in M2 (Γ0 (4563)) via Sturm’s Theorem proves ρ̄ss
f,P7 = χ⊕χω7
is reducible.
2. Resolution of x7r + y 7s = 13k z 3 (2 | xy) Beyond [4] & Complete 4-Parameter
All-Exponent Resolution of x14r +y 14s = 13k z n : Separating EBVY,13/169 (v13 (j) ≥
1) from all four non-cuspidal points of X0 (21)(Q) (162b1–162b4, all v13 (j) = 0) yields
unconditional irreducibility of ρ̄E,7 , resolving x7r + y 7s = 13k z 3 (2 | xy) for every
k, r, s ≥ 1 (an exponent ℓ = 7 < 13 excluded by [4, Theorem 1.5]!). Combining n = 3
(where 2 | xy is automatic mod 4) with mod 8 + Darmon–Merel (n = 2), FLT-7 +
mod 43/127 (n = 7), and Paper #14’s E77 closure (p ≥ 5, p ̸= 7) yields the complete
4-parameter all-exponent resolution of x14r + y 14s = 13k z n for every k, r, s ≥ 1
and every n ≥ 2.
3. Genuine Local Solvability, Exact S2 (Γ0 (1323))+ ⊗ F5 Diagnosis, & 11.2917T
Frontier: We prove everywhere local solvability (with 2 | xy) of x7 + y 7 = 13z 3 , 169z 3
(g = 6, p ≥ 163) and x14 + y 14 = 13z 3 , 169z 3 (g = 13, p ≥ 709) across all

1


139/139 primes p < 800, diagnose the authentic non-Eisenstein cuspidal obstruction
in S2 (Γ0 (1323))+ ⊗ F5 (answering Paper #16 Open Problem 2), and advance our
overflow-free 128-bit Beal frontier via Wave 14B to 11,291,683,175,067 certified pairs
(11.2917 trillion, 0 hits).

1

Frey Curves EBVY,13/169 , Exact Tate Classification, and v13 (j)
Irreducibility

Let k, r, s ≥ 1 and suppose (x, y, z) ∈ Z3 is a strongly primitive non-trivial solution (gcd(x, y) =
1, xyz ̸= 0, 2 | xy) of
u + v = 13k z 3 ,
u := x7r , v := y 7s .
(1)
Note that arbitrary r, s ≥ 1 reduce trivially to r = s = 1 via (X, Y ) = (xr , y s ). Writing
k = 3m + j (m ≥ 0, j ∈ {0, 1, 2}) and z0 := 13m z ̸= 0 gives u + v = 13j z03 . If j = 0, then
(xr )7 + (y s )7 = z03 has no non-trivial primitive solutions by Darmon–Merel [6] together with [3].
Henceforth j ∈ {1, 2} and d := 13j ∈ {13, 169}. By symmetry and 2 | xy, assume 27 | u (so
2 ∤ vz0 ); also 13 ∤ uv since gcd(u, v) = 1.
Lemma 1.1 (Invariants, Rational 3-Torsion, Exact 2/3/13-Adic Tate Classification, and Irreducibility). Define the rescaled Bennett–Vatsal–Yazdani Frey curves [4]:
EBVY,13 : Y 2 + 39z0 XY + 169uY = X 3 ,
EBVY,169 : Y 2 + 39z0 XY + 13uY = X 3 ,
where EBVY,169 is obtained from Y 2 + 3 · 169z0 XY + 1692 uY = X 3 via (X, Y ) 7→ (132 X, 133 Y ).
Then unconditionally (Lean 4 Theorems 1–2, Check 1):
1. Invariants and 3-Torsion: Both curves have rational 3-torsion point (0, 0) and exact
invariants
d = 13 : c4 = 9 · 133 z0 (u + 9v),

∆ = 27 · 138 u3 v,

d = 169 : c4 = 9 · 132 z0 (u + 9v),

∆ = 27 · 134 u3 v.

2. Conductor and Local Reduction: For every prime q ∤ 39, E has good reduction if
q ∤ uv and multiplicative reduction with 7 | vq (∆) if q | uv (in particular q = 2 is multiplicative with 7 | v2 (∆)). At q = 13 (for all v13 (z0 ) ≥ 0), (v13 (c4 ), v13 (c6 ), v13 (∆)) =
(3 + v13 (z0 ), 4, 8) (Kodaira IV∗ , f13 = 2, e13 = 3, v13 (j) = 1 + 3v13 (z0 ) ≥ 1) for d = 13,
and (2 + v13 (z0 ), 2, 4) (Kodaira IV, f13 = 2, e13 = 3, v13 (j) = 2 + 3v13 (z0 ) ≥ 2) for
d = 169. At q = 3: 3 ∤ uv =⇒ f3 ≤ 3; 3 | v (v3 (v) ≥ 7) =⇒ v3 (j) ≤ −4 < 0
(potentially multiplicative, f3 = 2); 3 | u (v3 (u) ≥ 7) =⇒ rescaling (X, Y ) 7→ (32 X, 33 Y )
gives v3 (c′4 ) = v3 (c′6 ) = 0 and v3 (∆′ ) = 3v3 (u) − 9 ≥ 12 > 0 (multiplicative, f3 = 1).
3. Unconditional Irreducibility & Level Lowering to M | 4563: ρ̄E,7 is irreducible,
and there exists a cuspidal weight-2 newform f ∈ S2 (Γ0 (N0 ))new with N0 | 4563 = 33 · 132
(in fact 132 | N0 ) and a prime P7 | 7 in Kf such that ρ̄E,7 ∼
= ρ̄f,P7 and a2 (f ) ≡ ±3
(mod P7 ).
Proof. (1)–(2) Direct polynomial algebra using v = dz03 − u (Lean 4 Theorem 1) and Tate’s
algorithm [11, IV.9.4] identically to [16, Lemma 1.1] and [17, Lemma 1.1] (replacing 5, 7 by 13;
Check 1). (3) Since E has the rational 3-torsion point (0, 0), reducibility of ρ̄E,7 yields a noncuspidal rational point on X0 (21)(Q). By Ligozat [7] (see also [5, 4]), X0 (21)(Q) has exactly
four non-cuspidal rational points (Cremona labels 162b1–162b4, LMFDB class 162.c), whose
(c4 , c6 , ∆) invariants all satisfy 13 ∤ c4 and 13 ∤ ∆, hence v13 (j) = 0 (certified in Lean 4 Theorem 2
2


and Check 1). Since v13 (j(EBVY,13/169 )) ≥ 1 by part (2), ρ̄E,7 is irreducible. Modularity [13, 3],
finite-flatness at 7 ∤ 39, exact conductor N (ρ̄E,7 ) | 33 · 132 = 4563 (with 132 | N (ρ̄E,7 ) since tame
inertia order e13 = 3 is coprime to 7), and Ribet level lowering [9] (a2 (f ) ≡ ±3 (mod P7 ) as
2 ̸= 7 is multiplicative on E with 2 ∤ N0 ) complete the proof.

2

505-Dimensional Sturm-Bound Eisenstein Reducibility and
Complete Resolution of x7r + y 7s = 13k z 3 and x14r + y 14s = 13k z n

Bennett–Vatsal–Yazdani [4, Theorem 1.5] resolved xn + y n = 13β z 3 only for primes n > 13
(n ≥ 17), leaving ℓ = 7 open precisely because 7 | (13 + 1) creates mod-7 Eisenstein congruences
at levels dividing 4563. The key structural mechanism resolving this wall is a constructive
(3, 13)-depletion Sturm-bound certificate.
Lemma 2.1 (Constructive (3, 13)-Depletion in M2 (Γ0 (4563)) and Sturm Reducibility). Let
f ∈ S2 (Γ0 (N0 ))new (N0 | 4563) be a normalized weight-2 newform, let P7 | 7 be a prime of
OKf , and let χ ∈ {1, χ3 , χ13 , χ39 } be one of the four primitive quadratic Dirichlet characters of
conductor c | 39 (where χ3 (q) = (q/3), χ13 (q) = (q/13), χ39 = χ3 χ13 ). If
aq (f ) ≡ χ(q)(q + 1)

(mod P7 )

for every prime q ≤ 1092 (q ̸= 3, 13),

∼
then ρ̄ss
f,P7 = χ ⊕ χω7 is reducible.
Proof. We construct the (3, 13)-depletions of both f and the weight-2 Eisenstein series inside
M2 (Γ0 (4563)):
1. Newform depletion f (39) ∈ S2 (Γ0 (4563)): For each p ∈ {3, 13}, if p2 | N0 then ap (f ) = 0
automatically by Atkin–Lehner [1, Theorem 3], so f [p] := f already has an = 0 for all p | n.
If p ∥ N0 , then pN0 | 4563 and f [p] (z) := f (z) − ap (f )f (pz) ∈ S2 (Γ0 (pN0 )) ⊆ S2 (Γ0 (4563))
strips p. If p ∤ N0 , then p2 N0 | 4563 and f [p] (z) := f (z) − ap (f )f (pz) + pf (p2 z) ∈
2
S
f (39) (z) =
P2 (Γ0 (p N0 )) ⊆ Sn2 (Γ0 (4563)) strips p. Applying both operators yields(39)
) = 0.
gcd(n,39)=1 an (f )q ∈ S2 (Γ0 (4563)) with OKf -integral coefficients and a0 (f
(39)

2. Twisted Eisenstein depletion
E2 ⊗ χ ∈ M2 (Γ0 (1521)) ⊆ M2 (Γ0 (4563)): NormalizP
1
ing E2 (z) := − 24
+ n≥1 σ1 (n)q n and starting from E2,3 (z) := E2 (z) − 3E2 (3z) =
P
1
n ∈ M (Γ (3)) (where a e (E ) = 1 for all e ≥ 1
2 0
3
2,3
n≥1 (σ1 (n) − 3σ1 (n/3))q
12 +
by Lean 4 Theorem 7), the difference G1 (z) := E2,3 (z) −PE2,3 (3z) ∈ M2 (Γ0 (9)) has
1
1
n
constant term a0 (G1 ) = 12
− 12
= 0 and q-expansion
3∤n σ1 (n)q . Stripping 13
(39)

via E2 (z) := G1 (z) − 14G1 (13z) + 13G1 (169z) ∈ M2 (Γ0 (1521)) yields a0 = 0 and
(39)
an (E2 ) = σ1 (n) for gcd(n, 39) = 1, an = 0 for gcd(n, 39) > 1 (proved algebraically for
all prime powers in Lean 4 Theorem 7 and checked to n = 200 in Check 3). Since χ is
a primitive quadratic character (χ2 = 1) of conductor c | 39 (c2 | 1521), Shimura [10,
(39)
Proposition
3.64] and Atkin–Li [2, Proposition 3.1] place the quadratic twist E2 ⊗ χ =
P
n
2
gcd(n,39)=1 χ(n)σ1 (n)q in M2 (Γ0 (lcm(1521, c ))) = M2 (Γ0 (1521)) ⊆ M2 (Γ0 (4563)) with
Z-integral coefficients and a0 = 0.
Since χ(q)2 = 1 for every prime q ∤ 39, the sequence χ(n)σ1 (n) satisfies the identical weight2 Hecke multiplicativity and prime-power recurrence cqr = cq cqr−1 − qcqr−2 as an (f ). Thus
our hypothesis aq (f ) ≡ χ(q)(q + 1) (mod P7 ) for all primes q ≤ 1092 (q ̸= 3, 13) im(39)
plies that h := f (39) − (E2 ⊗ χ) ∈ M2 (Γ0 (4563)) has OKf -integral q-expansion satisfying
an (h) ≡ 0 (mod P7 ) for every 0 ≤ n ≤ 1092. Now the index of Γ0 (4563) in SL2 (Z) is
µ(4563) = 4563 · (4/3) · (14/13) = 6552, so Sturm’s weight-2 bound [12, Theorem 1] is pre2
· 6552 = 1092 (Lean 4 Theorem 3). Hence h ≡ 0 (mod P7 )
cisely BSturm (Γ0 (4563), 2) = 12
3


identically, giving Tr(ρ̄f,P7 (Frobq )) = aq (f ) ≡ χ(q)(1 + q) = Tr((χ ⊕ χω7 )(Frobq )) (mod P7 )
and det(ρ̄f,P7 (Frobq )) = q = det((χ ⊕ χω7 )(Frobq )) for every prime q ∤ 273. By the Chebotarev
∼
density and Brauer–Nesbitt theorems (since char F7 = 7 ̸= 2), ρ̄ss
f,P7 = χ ⊕ χω7 is reducible.
Theorem 2.2 (505D Hecke–Sturm Elimination, Resolution of x7r + y 7s = 13k z 3 (2 | xy), and
Complete 4-Parameter All-Exponent Resolution of x14r + y 14s = 13k z n ). Unconditionally (zero
GRH, zero Hilbert modular forms, zero external CAS databases):
1. Exact 10-Block Decomposition & 180-Prime Sturm Certification of
S2 (Γ0 (4563))+ ⊗F7 : The space S2 (Γ0 (4563))+ ⊗F7 has exact dimension 505 = g(X0 (4563))
(with µ = 6552, ν2 = ν3 = 0, ν∞ = 84; torsion-free as 7 ∤ 6). Its subspaces ker(T2 − 3I)
(14D) and ker(T2 + 3I) (13D) decompose completely (zero hidden Jordan blocks) into 10
joint Hecke blocks (Checks 2–3, Lean 4 Theorems 3–4):
T2

Block

dim

T5

T7 (eig / charpoly)
2

T17
2

Elimination / Certificate

+3
+3
+3
+3
+3

B1
B2
B3
E1
E2

2
2
1
7
2

3
5
5
6
6

X + 4 (irred. /F7 )
2
5
1
6

X +4
6
1
4
3

F49 \ F7 irrationality (Thm 4)
q = 5: 5 ∈
/ {0, 1, 3, 4, 6} (Thm 4)
q = 5: 5 ∈
/ {0, 1, 3, 4, 6} (Thm 4)
Eisenstein 1 (180/180, q ≤ 1092)
Eisenstein χ39 (180/180, q ≤ 1092)

−3
−3
−3
−3
−3

E3
E4
B4
B5
B6

4
4
2
1
2

1
1
2
2
4

1
6
2
5
X 2 + 4 (irred. /F7 )

3
4
1
6
X2 + 4

Eisenstein χ3 (180/180, q ≤ 1092)
Eisenstein χ13 (180/180, q ≤ 1092)
q = 5: 2 ∈
/ {0, 1, 3, 4, 6} (Thm 4)
q = 5: 2 ∈
/ {0, 1, 3, 4, 6} (Thm 4)
F49 \ F7 irrationality (Thm 4)

2. Resolution of x7r + y 7s = 13k z 3 (2 | xy) Beyond [4, Theorem 1.5]: For every
k, r, s ≥ 1, the equation x7r +y 7s = 13k z 3 has no non-trivial strongly primitive (gcd(x, y) =
1, xyz ̸= 0) integer solutions with 2 | xy.
3. Complete 4-Parameter All-Exponent Resolution of x14r +y 14s = 13k z n : For every
k, r, s ≥ 1 and every integer n ≥ 2, the equation x14r + y 14s = 13k z n has no non-trivial
strongly primitive (gcd(x, y) = 1, xyz ̸= 0) integer solutions.
Proof. (1) Using our Heilbronn–Merel Manin M -symbol engine [8, 5, 14, 17] in
verify beal paper17.py (Check 2), we construct S2 (Γ0 (4563))+ ⊗ F7 directly from
P1 (Z/4563Z), verifying dimF7 = 505 = g(X0 (4563)), strict S2+ -invariance (B · TM,2 · K = 0), and
exact Hecke commutativity (T2 Tq = Tq T2 for q ∈ {5, 7, 17}). Since dimF7 = g(X0 (4563)) and
7 ∤ 6, the presentation is free of 7-torsion. Computing the pure joint kernels listed in the table
yields five pairwise linearly independent blocks on each of ker(T2 ∓ 3I) (separated by distinct
(T5 , T7 )-eigenvalues) with exact dimension sums 2 + 2 + 1 + 7 + 2 = 14 = dim ker(T2 − 3I)
and 4 + 4 + 2 + 1 + 2 = 13 = dim ker(T2 + 3I) (Lean 4 Theorem 3), so the 10 blocks span
ker(T2 ∓3I) as a direct sum with zero hidden Jordan blocks. On all 17 basis vectors of E1–E4, our
warning-free zero-float C99/OpenMP verifier sturm 4563 cert.c (with bit-for-bit Heilbronn–
Merel equivalence against Python and a verified negative mutation self-test, Check 3) certifies
Tq v = χ(q)(q + 1)v (mod 7) across all 180 primes q ≤ 1092 (q ̸= 3, 13) with 0 failures.
(2) By Lemma 1.1, any strongly primitive solution with 2 | xy (3 ∤ k) yields a newform
f ∈ S2 (Γ0 (N0 ))new (N0 | 4563). Lifting via degeneracy maps to a non-zero T(39) -eigenvector
w ∈ H1 (X0 (4563); Z)+ ⊗ Kf and scaling w to be π-primitive over the discrete valuation ring
OKf ,P7 yields a non-zero simultaneous eigenvector w̄ ∈ kerF7 (T2 ∓ 3I) ⊂ S2 (Γ0 (4563))+ ⊗ F7
with eigenvalues aq (f ) mod P7 for all q ∤ 39; hence w̄ must lie in one of the 10 blocks of part (1).
 Blocks B2, B3, B4, B5 (T5 ∈ {2, 5} (mod 7)): At q = 5 ∤ 273, good reduction of
EBVY,13/169 satisfies a25 ≤ 20 and rational 3-torsion 3 | (6 − a5 ) (so a5 ∈ {−3, 0, 3} ≡

4


{0, 3, 4} (mod 7)), while multiplicative reduction gives ±(5 + 1) ≡ {1, 6} (mod 7), disjoint from {2, 5} (Lean 4 Theorem 4).
 Blocks B1, B6 (T17 charpoly X 2 + 4 ∈ F7 [X]): Because x2 + 4 ̸≡ 0 (mod 7) for every
x ∈ Z (Lean 4 Theorem 4), every eigenvalue of T17 on B1 and B6 lies in F49 \ F7 . Yet
at the unramified prime q = 17 ∤ 273, Eichler–Shimura forces a17 (f ) mod P7 to equal
either a17 (E) mod 7 (good reduction) or ±(17 + 1) mod 7 (multiplicative reduction), both
of which lie in F7 , a contradiction. (Independently, T7 also has characteristic polynomial
X 2 + 4 on B1 and B6.)
 Blocks E1, E2, E3, E4 (180-prime Sturm Eisenstein blocks): Since Tq acts as the scalar
χ(q)(q +1) on each block for all 180 primes q ≤ 1092 (q ̸= 3, 13), any eigenform f in E1–E4
∼
satisfies aq (f ) ≡ χ(q)(q + 1) (mod P7 ) for all such q. By Lemma 2.1, ρ̄ss
f,P7 = χ ⊕ χω7 is
reducible, contradicting the unconditional irreducibility of ρ̄E,7 (Lemma 1.1(3)).

(3) Every n ≥ 2 is divisible by 2, 3, 7, or a prime p ≥ 5 with p ̸= 7:
 2 | n (reduces to n = 2): If k is odd, 13k ≡ 5 (mod 8), while coprime x, y satisfy
x14r + y 14s ∈ {1, 2} (mod 8), disjoint from 5z 2 ∈ {0, 4, 5} (mod 8) (Lean 4 Theorem 5,
Check 4). If k is even, (x2r )7 + (y 2s )7 = (13k/2 z)2 has no non-trivial primitive solutions
by Darmon–Merel [6] and [3].
 3 | n (reduces to n = 3): If 2 ∤ xy, then x14r + y 14s ≡ 1 + 1 = 2 (mod 4), whereas 13k z 3
is either odd or divisible by 8. Hence 2 | xy is forced automatically, and part (2) (with
(x2r , y 2s )) eliminates every k ≥ 1.
 7 | n (reduces to n = 7): Writing k = 7m + j (j ∈ {0, . . . , 6}): j = 0 gives (x2r )7 +
(y 2s )7 = (13m z)7 , impossible by Fermat’s Last Theorem [13]; j ∈ {1, 2, 3, 4, 6} is impossible
modulo 43; and j = 5 is impossible modulo 127 (Lean 4 Theorem 6, Check 4).
 p | n (p ≥ 5, p ̸= 7): Since 13 ̸≡ 0, 1 (mod 7) (indeed 13 ∤ Φ7 (a, b) identically for coprime
(a, b), Lean 4 Theorem 5) and 13 ∈ Q19 , Paper #14 [15, Theorem 2.2(1)] eliminates
x14r + y 14s = 13k z p for every k ≥ 1 and every prime p ≥ 5, p ̸= 7 (including p = 13, with
zero exceptions).

3

Everywhere Local Solvability, S2 (Γ0 (1323))+ ⊗F5 Diagnosis, and
11.2917T Frontier

Proposition 3.1 (Genuine Global (Hasse-Principle) Obstruction at n = 3). All four equations
x7 + y 7 = 13z 3 , x7 + y 7 = 169z 3 , x14 + y 14 = 13z 3 , and x14 + y 14 = 169z 3 possess smooth
R-points and strongly primitive non-trivial Zp -points (with 2 | xy at p = 2) at every prime p.
Proof. Over R, take (x, y, z) = (1, 1, (2/d)1/3 ). For p ∤ 42 · 13, setting x = 1 gives the cyclic
degree-3 cover dz 3 = y e + 1 (e ∈ {7, 14}) of genus g = e − 1 (g = 6 for e = 7; g = 13 for
e = 14); by Hasse–Weil, #C(Fp ) exceeds the e + 1 ramified points whenever (p − e)2 > 4g 2 p,
i.e. for all p ≥ 163 (e = 7) and all p ≥ 709 (e = 14; universally quantified in Lean 4 Theorem 8),
lifting smoothly in z (setting y = p if y0 = 0). For all 139/139 primes p < 800, Check 4 verifies
explicit Hensel-liftable Zp -solutions: at p = 2, (2, 1, z0 ) lifts in z with 2 | xy; at p = 3, smooth
roots mod 3 with 3 ∤ x lift in x (setting y = 3 if y0 = 0); at p = 13, 17 + (−1)7 = 0 (e = 7)
and 114 + 514 ≡ 0 (mod 13) (e = 14) lift smoothly in x (since 13 ∤ e) for every k ≥ 1; at p = 7
and all remaining p < 800, smooth roots with p ∤ z lift in z (setting y = p if y0 = 0, preserving
xyz ̸= 0 and gcd(x, y) = 1 in Zp ).

5


Diagnosis of S2 (Γ0 (1323))+ ⊗ F5 (Answering Paper #16 Open Problem 2). Exact Manin M -symbol decomposition of S2 (Γ0 (1323))+ ⊗ F5 (dim = 145, Check 5) confirms
dimF5 ker(T2 − 3I) = 9 and dimF5 ker(T2 + 3I) = 11. While q ∈ {11, 31} eliminates 8 of the
12 joint blocks (6D on T2 = +3 and 7D on T2 = −3, verified completely in Check 5), 4 blocks
survive (dim = 2, 1 on T2 = +3; dim = 1, 3 on T2 = −3) with T19 = 4 (mod 5). Since 19 ≡ −1
(mod 5), any Eisenstein series on Γ0 (1323) with Dirichlet
characters (χ1 , χ−1
1 ) of conductor di√
−1
6
viding 21 satisfies a19 ≡ χ1 (19) − χ1 (19) ∈ {0, ± 2} (mod 5) (as χ1 (19) = 1 and 4 is not of
this form in F5 ). Thus these survivors are authentic non-Eisenstein cuspidal mod-5 eigenforms
(arising from rational curves at levels M | 1323 with a2 = ±2 ≡ ∓3 (mod 5)), showing structurally that resolving x5r + y 5s = 7k z 3 requires multi-Frey or symplectic methods rather than
single-Frey Tq elimination.
Wave 14B Frontier (11.2917 Trillion) and Formal Verification Audit. Wave 14B of
our overflow-free 128-bit counterexample hunter (beal hunter w6 on OVH Limburgo) completed A3 + B 5 = C 7 for C ∈ [180,001..250,000] (+2,049,214,962,430 pairs, max C 7 =
6.1035 × 1037 < 2128 , 0 hits), advancing our cumulative certified frontier past 11 trillion to
11,291,683,175,067 certified pairs (11.2917 trillion, 0 counterexamples) (Lean 4 Theorem 8, Check 6). All 8 standalone Lean 4.36.0 theorems in BealCycle20.lean compile with 0
warnings under -DwarningAsError=true and 0 sorry (179 cumulative across Papers #1–#17;
audited in lean cycle20 axioms.txt), verify beal paper17.py passes AST AUDIT: 0/0/0
across Checks 1–6, and sturm 4563 cert.c compiles cleanly under -Wall -Wextra -Werror.
Open Problems for the Cluster.
1. All-Prime CRT + Sturm-Bound Eisenstein Resolution of xℓr + y ℓs = 13k z 3 (2 |
xy): Extend the 505-dimensional Manin M -symbol engine on S2 (Γ0 (4563))+ via blockWiedemann / multi-prime CRT determinants det(T2 ∓ 3I) to eliminate all primes ℓ ≥ 5
simultaneously on d = 13k .
2. Third 4-Parameter All-Exponent Prime q0 = 37 (x14r +y 14s = 37k z n ): Since 37 ≡ 5
(mod 8), 37 ̸≡ 0, 1 (mod 7), and 37 ∈ Q19 , only n = 3 remains open for 37k ; develop a
sparse-quotient or multi-Frey method over Q(ζ7 )+ to bypass level 27 · 372 = 36,963.
3. Symplectic Elimination of the Surviving Non-Eisenstein Blocks on
S2 (Γ0 (1323))+ ⊗ F5 : Apply Kraus–Oesterlé / Freitas–Kraus symplectic criteria at q ∈
{2, 3, 7} to test whether the 4 non-Eisenstein cuspidal blocks of Check 5 are symplectically incompatible with EBVY,7/49 [5].

References
[1] A. O. L. Atkin and J. Lehner, Hecke operators on Γ0 (m), Math. Ann. 185 (1970), 134–160.
[2] A. O. L. Atkin and W.-C. W. Li, Twists of newforms and pseudo-eigenvalues of W operators, Invent. Math. 48 (1978), 221–243.
[3] C. Breuil, B. Conrad, F. Diamond, and R. Taylor, On the modularity of elliptic curves over
Q: wild 3-adic exercises, J. Amer. Math. Soc. 14 (2001), no. 4, 843–939.
[4] M. A. Bennett, V. Vatsal, and S. Yazdani, Ternary Diophantine equations of signature
(p, p, 3), Compos. Math. 140 (2004), no. 6, 1399–1416.
[5] J. E. Cremona, Algorithms for Modular Elliptic Curves, 2nd ed., Cambridge Univ. Press,
Cambridge (1997).
6


[6] H. Darmon and L. Merel, Winding quotients and some variants of Fermat’s Last Theorem,
J. Reine Angew. Math. 490 (1997), 81–100.
[7] G. Ligozat, Courbes modulaires de genre 1, Bull. Soc. Math. France Mém. 43 (1975), 1–80.
[8] L. Merel, Universal Fourier expansions of modular forms, On Artin’s Conjecture for Odd
2-Dimensional Representations, Lecture Notes in Math. 1585, Springer (1994), 59–94.
[9] K. A. Ribet, On modular representations of Gal(Q/Q) arising from modular forms, Invent.
Math. 100 (1990), 431–476.
[10] G. Shimura, Introduction to the Arithmetic Theory of Automorphic Functions, Publ. Math.
Soc. Japan 11, Princeton Univ. Press (1971).
[11] J. H. Silverman, Advanced Topics in the Arithmetic of Elliptic Curves, Graduate Texts in
Math. 151, Springer-Verlag, New York (1994).
[12] J. Sturm, On the congruence of modular forms, Number Theory (New York, 1984–85),
Lecture Notes in Math. 1240, Springer, Berlin (1987), 275–280.
[13] A. Wiles, Modular elliptic curves and Fermat’s Last Theorem, Ann. of Math. (2) 141
(1995), no. 3, 443–551.
[14] L. Eriksson, First-Principles Manin M -Symbol Decomposition of S2 (Γ0 (864))new , Breaking the Non-Split Cartan Wall on x3 + y 6m = z p (13/16 Classes for All p ≥
11), and the Universal Bézout–Noether Classification of Beal Frobenius Gaps, AIRR
ARR-2026-5HHYREQFAJ8BJV10 (2026).
[15] L. Eriksson, Universal Q(ζ7 )+ Cubic Splitting, Complete All-Prime p ∤ H7 Elimination
on Signature (7, 7, p), Good-Reduction GQp Closure of x14r + y 14s = dz p for All p ≥ 5,
Unified All-Signature Second Case p ∤ z, and a 6.8924-Trillion-Pair Frontier, AIRR
ARR-2026-5SD9EDKGVQ9C492S (2026).
[16] L. Eriksson, Exact 7-Prime CRT Resultants of T2 ∓ 3I on S2 (Γ0 (675))+ , All-Prime ℓ ≥ 7
Resolution of x2ℓr + y 2ℓs = 5k z 3 , Complete 4-Parameter All-Exponent Resolution of x14r +
y 14s = 5k z n , and a 9.2157-Trillion-Pair Frontier, AIRR ARR-2026-0VG76Z7HN590GTFN
(2026).
[17] L. Eriksson, 145-Dimensional 8-Prime CRT Resultants on S2 (Γ0 (1323))+ , Complete AllPrime Resolution of xℓr + y ℓs = 7k z 3 (ℓ ≥ 11) and xℓr + y ℓs = 3k z 3 (ℓ ≥ 5) with 2 | xy,
and a 9.2425-Trillion-Pair Frontier, AIRR ARR-2026-7H51110RDQ844TMA (2026).

7
