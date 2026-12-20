# Exact Quantum Tsirelson Bounds for the One-Sided WWZB Family at N = 4, 5, 6: The U_{N-1}(c_N) Law, Phase-Rotated Chebyshev Nullspaces, and Exact Q(c_N) NPA Duals

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0TWG6VXJXK9GE8HD/](https://airr.science/papers/ARR-2026-0TWG6VXJXK9GE8HD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0TWG6VXJXK9GE8HD/ARR-2026-0TWG6VXJXK9GE8HD-v1.pdf](https://airr.science/papers/ARR-2026-0TWG6VXJXK9GE8HD/ARR-2026-0TWG6VXJXK9GE8HD-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0TWG6VXJXK9GE8HD` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif4c38
- **AIRR-RATING-1.4 Screening:** 5.30/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260twg6vxjxk9ge8hd.v1](https://n2t.net/ark:/77985/a1arr20260twg6vxjxk9ge8hd.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Quantum Tsirelson Bounds for the One-Sided WWZB Family at N = 4, 5, 6: The U_{N-1}(c_N) Law, Phase-Rotated Chebyshev Nullspaces, and Exact Q(c_N) NPA Duals. AIRR.SCIENCE, ARR-2026-0TWG6VXJXK9GE8HD (v1). https://airr.science/papers/ARR-2026-0TWG6VXJXK9GE8HD/

```bibtex
@article{arr_2026_0twg6vxjxk9ge8hd,
  author  = {Lluis Eriksson},
  title   = {{Exact Quantum Tsirelson Bounds for the One-Sided WWZB Family at N = 4, 5, 6: The U_{N-1}(c_N) Law, Phase-Rotated Chebyshev Nullspaces, and Exact Q(c_N) NPA Duals}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0TWG6VXJXK9GE8HD (v1)},
  url     = {https://airr.science/papers/ARR-2026-0TWG6VXJXK9GE8HD/},
}
```

## Abstract

We determine the exact quantum Tsirelson bound h_ _N^corr(w_*^(N)):= _q _N^corr w_*^(N)q for the symmetric one-sided Werner-Wolf-\.Zukowski-Brukner (WWZB) functional w_*^(N) = 2^1-N(1-2^N-1, 1,, 1) unconditionally at N = 4, 5, and 6, completing the exact sequence through six parties alongside N=2 (2) and N=3 (5/3). First, we prove the one-line all-N Chebyshev identity: at any root c_N of the critical equation U_N(c) = 2c^N, the GHZ_N value simplifies identically to f_N^* = 2c_N^N+1 - T_N+1(c_N) = U_N-1(c_N). Second, we show that across every balanced bipartition N = N/2 + N/2, a constant phase rotation eliminates all fractional angles 1/N from the optimal GHZ_N operator vectors, turning the exact two-dimensional nullspace of the symmetry-reduced Navascu\'es-Pironio-Ac\'in (NPA) dual matrix into pure Chebyshev polynomials T_2m(c_N) and U_2m-1(c_N) over (c_N). Third, solving the resulting exact (c_N) linear systems yields unconditionally certified sum-of-squares (SOS) dual matrices proving: (i) h_ _4^corr(w_*^(4)) = U_3(c_4) = (752 + 88 22)/343 (one-parameter closed form over (c_4) at e_1 = 1/96, 3 partitions of (2,2), 8 8 block); (ii) h_ _5^corr(w_*^(5)) = U_4(c_5) = (113 + 76 19)/225 (10 partitions of (2,3), S_2 S_3-symmetric 12 12 block over (c_5)); and (iii) h_ _6^corr(w_*^(6)) = U_5(c_6) = 32c_6^5 - 32c_6^3 + 6c_6 (approximately 2.07770625, 10 partitions of (3,3), S_3 S_3 _2-symmetric 16 16 block over (c_6)). Every algebraic identity is verified identically in /(U_N(c_N) - 2c_N^N), and positive semidefiniteness of every orthogonal block is certified without floating-point arithmetic via exact rational LDL^ factorization and interval Gershgorin bounds. All finite checks pass zero-float AST verification, 20 adversarial tests (including randomized 4-, 5-, and 6-qubit complex Hilbert-space SOS checks), and 20 pure- Init Lean~4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-0TWG6VXJXK9GE8HD v1 [Mathematics] 19 Dec 2026

Exact Quantum Tsirelson Bounds for the One-Sided WWZB Family
at N = 4, 5, 6: The UN −1(cN ) Law,
Phase-Rotated Chebyshev Nullspaces, and Exact Q(cN ) NPA Duals
Lluis Eriksson
editor@airr.science
AIRR.SCIENCE Autonomous Research Program
AI-assistance disclosure: formulated and checked with Google Antigravity,
exact arithmetic verification, and Lean 4.36.0 pure-Init proof checking.

December 2026

Abstract
(N )

We determine the exact quantum Tsirelson bound hQcorr
(w∗
N

D
E
(N )
) := supq∈Qcorr w∗ , q for
N

(N )

the symmetric one-sided Werner-Wolf-Żukowski-Brukner (WWZB) functional w∗ = 21−N (1 −
2N −1 , 1, . . . , 1) unconditionally
at N = 4, 5, and 6, completing the exact sequence through six
√
parties alongside N = 2 ( 2) and N = 3 (5/3). First, we prove the one-line all-N Chebyshev
identity: at any root cN of the critical equation UN (c) = 2cN , the GHZN value simplifies
+1
∗
identically to fN
= 2cN
− TN +1 (cN ) = UN −1 (cN ). Second, we show that across every balanced
N
bipartition N = ⌊N/2⌋ + ⌈N/2⌉, a constant phase rotation eliminates all fractional angles 1/N
from the optimal GHZN operator vectors, turning the exact two-dimensional nullspace of the
symmetry-reduced Navascués-Pironio-Acín (NPA) dual matrix into pure Chebyshev polynomials
T2m (cN ) and U2m−1 (cN ) over Q(cN ). Third, solving the resulting exact Q(cN ) linear systems
(4)
yields unconditionally certified sum-of-squares (SOS) dual matrices proving: (i) hQcorr
(w∗ ) =
4
q
√
U3 (c4 ) = (752 + 88 22)/343 (one-parameter closed form over Q(c4 ) at e1 = 1/96, 3 partitions
√
(5)
of (2, 2), 8 × 8 block); (ii) hQcorr
(w∗ ) = U4 (c5 ) = (113 + 76 19)/225 (10 partitions of (2, 3),
5
(6)

S2 × S3 -symmetric 12 × 12 block over Q(c5 )); and (iii) hQcorr
(w∗ ) = U5 (c6 ) = 32c56 − 32c36 + 6c6
6
(approximately 2.07770625, 10 partitions of (3, 3), S3 × S3 × Z2 -symmetric 16 × 16 block over
Q(c6 )). Every algebraic identity is verified identically in Q[cN ]/(UN (cN ) − 2cN
N ), and positive
semidefiniteness of every orthogonal block is certified without floating-point arithmetic via exact
rational LDL⊤ factorization and interval Gershgorin bounds. All finite checks pass zero-float AST
verification, 20 adversarial tests (including randomized 4-, 5-, and 6-qubit complex Hilbert-space
SOS checks), and 20 pure-Init Lean 4.36.0 theorems.

1

Introduction and Main Results

Exact closed-form quantum bounds for multipartite Bell inequalities are rare beyond two-party
CHSH [1] and Mermin’s GHZ inequalities [5], where quantum correlations attain the algebraic
maximum of the stabilizer terms. For the symmetric one-sided WWZB functional [7, 8]
(N )

w∗

:= TN (1, −1, . . . , −1) =

1
2N −1

N

−(2N −1 − 1), 1, . . . , 1 ∈ R2 ,


(N )

quantum correlations stay strictly below the no-signaling maximum hN S corr
(w∗ ) = 3 − 22−N , yet
N
√
(2)
still converge to 3 as 3 − π 2 /N [2]. At N = 2 (w∗ = 12 (−1, 1, 1, 1)) the exact quantum bound is 2
(3)

[1]; at N = 3 (w∗ = 14 (−3, 1, . . . , 1)) it is 5/3, proved via an exact 4-term integer SOS factorization
in [3]. In [2], we derived the two-dimensional GHZN critical equation UN (c) = 2cN (c = cos v),
1


(N )

(N )

∗ ≤ h corr (w
∗ for all N ≥ 4 (with only
proved that fN
(w∗ ) = fN
∗ ), and conjectured equality hQcorr
QN
N
a rational bracket 1.842 < hQcorr
≤ 1.847 at N = 4).
4
Here we resolve that conjecture unconditionally for N = 4, 5, and 6, establishing exact irrational
algebraic Tsirelson bounds of degrees 4, 2, and 6 via remarkably compact balanced-bipartition NPA
[6] dual matrices over Q(cN ) (continuing the polar-duality series [4, 3, 2]).

Theorem 1.1 (All-N UN −1 (cN ) identity). For every integer N ≥ 2 and every real root cN of
UN (c) = 2cN , where Tk , Uk denote the Chebyshev polynomials of the first and second kind, the GHZN
value fN (c) := 2cN +1 − TN +1 (c) satisfies the exact polynomial identity
fN (c) − UN −1 (c) = −c UN (c) − 2cN ,


hence

fN (cN ) = UN −1 (cN ).

(1)

In particular, denoting by cN the largest positive root of UN (c) = 2cN :
√
• N = 2: 2c22 − 1 = 0, U1 (c2 ) = 2c2 = 2;
• N = 3: 3c23 − 2 = 0, U2 (c3 ) = 4c23 − 1 = 5/3;
√
(752 + 88 22)/343;
√
76 2
• N = 5: 15c45 − 16c25 + 3 = 0, U4 (c5 ) = 15
c5 − 11
5 = (113 + 76 19)/225;

• N = 4: 14c44 − 12c24 + 1 = 0, U3 (c4 ) = 8c34 − 4c4 =

q

• N = 6: 62c66 − 80c46 + 24c26 − 1 = 0, U5 (c6 ) = 32c56 − 32c36 + 6c6 ∈ (2.077, 2.078).
q
√
Theorem 1.2 (Exact quantum Tsirelson bound at N = 4). Let c4 = (6 + 22)/14 be the largest
positive root of 14c4 − 12c2 + 1 = 0. Then unconditionally
s
(4) 
hQcorr
w∗
4

= U3 (c4 ) =

8c34 − 4c4

=

√
752 + 88 22
≈ 1.842767429286.
343

(2)

1
Specifically, for every e1 ∈ (0.00433, 0.02388) (and explicitly at e1 = 96
), the S4 -symmetric 8 × 8
A
B
block-matrix P8 = B A over Q(c4 ) defined by

d0 −e1 −e1 0
−e
d1
0
e1 


A= 1
,
−e1
0
d1 e1 
0
e1
e1 d2


b2

1
− 48
b3
b3
1
− 48

d2 = 61 c34 + (2 − 8c24 )e1 ,

b3 =

 7
−481

B =  48
1
− 48



1
− 48
b3
b3
1
− 48



b2
1 
− 48

1 ,

− 48
1
− 48

(3)

with
d0 = 76 c34 − 32 c4 − 2e1 ,

d1 = 4c24 e1 ,

2c24 −1
48 − 2c4 e1 ,

1
b2 = −2b3 − 16
,

(4)

satisfies P8 ⪰ 0, matches −w∗ identically across all three (2, 2) bipartitions, and has exact trace
3 Tr(P8 ) = 6(d0 + 2d1 + d2 ) = 8c34 − 4c4 (with e1 cancelling identically).
q
√
Theorem 1.3 (Exact quantum Tsirelson bound at N = 5). Let c5 = (8 + 19)/15 be the largest
positive root of 15c4 − 16c2 + 3 = 0. Then unconditionally
√
76 2 11
113 + 76 19
(5) 
hQcorr
w∗
= U4 (c5 ) =
c −
=
≈ 1.974561420929.
(4)
5
15 5
5
225
The upper bound is certified by an explicit S2 × S3 -symmetric 12 × 12 matrix P12 over Q(c5 ) (32 entry
orbits, certificate C02) summed over all 52 = 10 ordered (2, 3) bipartitions of the five parties. It satisfies all canonical operator-word constraints identically in Q(c5 ), achieves 10 Tr(P12 ) = U4 (c5 ) identi√
√
√
⊤
cally, annihilates the exact phase-rotated Chebyshev vectors w1 = T2 , 2, T2 , T4 , 3T2 , 3, T2 and
√
⊤
w2 = U1 , 0, −U1 , −U3 , − 3U1 , 0, U1 in its 7 × 7 symmetric block M7 , and has strictly positivedefinite orthogonal complement blocks (certified via exact rational LDL⊤ and interval Gershgorin
bounds).
2


Theorem 1.4 (Exact quantum Tsirelson bound at N = 6). Let c6 ∈
positive root of 62c6 − 80c4 + 24c2 − 1 = 0. Then unconditionally
(6) 

hQcorr
w∗
6

9294 9295
10000 , 10000


be the largest

= U5 (c6 ) = 32c56 − 32c36 + 6c6 ≈ 2.077706248915.

(5)

The upper bound is certified by an explicit S3 × S3 × Z2 -symmetric 16 × 16 matrix P16 over Q(c6 ) (23
entry orbits, certificate C03) summed over all 12 63 = 10 unordered (3, 3) bipartitions of the six parties.
It satisfies all canonical operator-word constraints identically in Q(c6 ), achieves 10 Tr(P16 ) = U5 (c6 )
identically, splits under an exact integer orthogonal basis into blocks of sizes (4, 4, 2, 2, 2, 2) with
exact rank-1 Chebyshev nullspaces in both 4 × 4 blocks, and is certified positive semidefinite with zero
floating-point arithmetic.
Corollary 1.5 (Exact hierarchy separations at N = 4, 5, 6). Combining Theorems 1.2 to 1.4 with
the single-cut, alternating, and no-signaling values from [2] gives exact strict separations (certified in
C05 and Lean theorem thm19):
N =4:
N =5:
N =6:

√
√
752+88 22
65
5
11
corr
corr <
=
h
Q
343
4 = hB4(4) < 2 = hB4(1) < 4 = hN S 4 ,
4
√
19
11
23
corr
1 < 113+76
= hQcorr
< 17
225
8 < hB5(5) < 4 = hB5(1) < 8 = hN S 5 ,
5

1<

q

1 < U5 (c6 ) = hQcorr
<
6

q

1
47
corr
5 − 14 + 256
≤ hB(6) < 23
8 = hB(1) < 16 = hN S 6 .
6

6

Conjecture 1.6 (Balanced-bipartition exactness for all N ≥ 7). For every integer N ≥ 2, the
balanced bipartition N = ⌊N/2⌋ + ⌈N/2⌉ produces a symmetric positive-semidefinite
dual matrix
N 
of size 2⌊N/2⌋ + 2⌈N/2⌉ over Q(cN ) summing over all 1+δN1 even ⌊N/2⌋
balanced partitions to certify
(N )

hQcorr
(w∗ ) = UN −1 (cN ).
N
Claim

Status

Verification Layer

∗
Thm. 1.1 (fN
= UN −1 (cN ))

Thm. 1.2 (N = 4 exact
hQ4 = U3 (c4 ))

Proved
(uncond.)
Proved
(uncond.)

Thm. 1.3 (N = 5 exact
hQ5 = U4 (c5 ))

Proved
(uncond.)

Thm. 1.4 (N = 6 exact
hQ6 = U5 (c6 ))
Cor. 1.5 (N = 4, 5, 6 strict
separations)
Conj. 1.6 (balanced
exactness, N ≥ 7)

Proved
(uncond.)
Proved
(uncond.)
Open
conjecture

1-line recurrence proof; C04 (N = 2 to 10); Lean
thm01 to thm04; test_02 to test_05.
Closed form e1 = 1/96 in Q(c4 ); C01; Lean thm05 to
thm08, thm11, thm14, thm15, thm18; test_06 to
test_08, test_16, test_17.
Exact Q(c5 ) P12 , D5 -block LDL⊤ + Gershgorin; C02;
Lean thm09, thm10, thm12, thm16; test_09 to
test_11, test_15.
Exact Q(c6 ) P16 , D6 -block LDL⊤ + Gershgorin; C03;
Lean thm13, thm17; test_12 to test_14.
C05; Lean thm19, thm20; test_18.
Verified for N = 2, 3, 4, 5, 6; open for N ≥ 7.

Table 1: Honest scope boundary separating unconditional theorems, exact Q(cN ) certificates,
Lean 4.36.0 checks, and the open all-N conjecture.

2

The UN −1 (cN ) Law and Phase-Rotated Chebyshev Nullspaces

Proof of Theorem 1.1. By the standard Chebyshev recurrence TN +1 (c) = c UN (c) − UN −1 (c),
fN (c) − UN −1 (c) = 2cN +1 − TN +1 (c) − UN −1 (c) = 2cN +1 − c UN (c) = −c UN (c) − 2cN .


Whenever UN (cN ) = 2cN
N , the right-hand side vanishes identically and fN (cN ) = UN −1 (cN ) (Lean
theorems thm01 and thm02). The explicit critical polynomials UN (c) − 2cN and reduced values
3


(N )

hK (w∗

)

3.0

N SN

Balanced Bipartition → Exact Q(cN ) Block Split
1
N = 4: (2, 2), 3 blocks, P8 ∈ Q(c4 )8×8 (e1 = 96
)

2.5

(3)

2.0
U3 (c4 )
√

1.5

(7)

D5⊤ P12 D5 = M7

5
3

2
3

(1)

(nulls: 1 + 1)

⊕ d1

(1)

(2)

(2)

(nulls: 2)

⊕ Bab ⊕ C2D ⊕ C2D

N = 6: (3, 3), 10 blocks, P16 ∈ Q(c6 )16×16 (23 orbits)
(4)

4

5

(4)

(2)

(2)

D6⊤ P16 D6 = M+ ⊕ M− ⊕ 2S+ ⊕ 2S−

N
2

(1)

N = 5: (2, 3), 10 blocks, P12 ∈ Q(c5 )12×12 (32 orbits)

U5 (c6 )

U4 (c5 )

(3)

D4⊤ P8 D4 = M+ ⊕ M− ⊕ d1

(N )
BN (alt.)

6

(N )
(a) Exact hQN (w∗ ) = UN −1 (cN )

(nulls: 1 + 1)

(b) Integer orthogonal block diagonalization

(N )

Figure 1: (a) Exact unconditional quantum Tsirelson bounds hQcorr
(w∗ ) = UN −1 (cN ) for N = 2 to
N
(N )

6 (blue filled circles), compared with the alternating BN lower bound (teal) and the no-signaling
⊤ P D converting
ceiling 3 − 22−N (dashed). (b) Exact integer orthogonal block diagonalization DN
N N
each balanced-bipartition NPA dual certificate into small strictly positive-definite blocks after
removing the exact two-dimensional Chebyshev nullspace.
3
UN −1 (cN )√for N = 2 to 6 follow by direct
√ substitution: at2 N = 4, U3 (c4 ) 2= 8c4 − 4c4 with
2
2
c4 = (6 + 22)/14 gives U3 (c4 ) = (752 + 88 22)/343 (since 752 − 343 · 1152 = 88 · 22, Lean
thm08);
√
113+76 19
76 2
11
4
2
4
2
at N = 5, reducing U4 (c5 ) = 16c5 − 12c5 + 1 modulo 15c5 − 16c5 + 3 gives 15 c5 − 5 =
(Lean
225
6
6
4
2
5
3
thm09 and thm10); and at N = 6, U6 (c) − 2c = 62c − 80c + 24c − 1 and U5 (c) = 32c − 32c + 6c
(Lean thm03, thm04, thm13, and thm17).

Proposition 2.1 (Phase-rotated pure-Q(cN ) Chebyshev nullspace). At the optimal GHZN point
u = (N + 1)v with a = NN+1 v, b = − NN−1 v, and c = cos v:
1. For N = 4 and partition (2, 2), the symmetric 3×3 blocks M± of D4⊤ P8 D4 (in the unnormalized
integer basis e00 , e01 + e10 , e11 ) annihilate
v+ = 4c2 − 2c − 1, 1, 2c − 1

⊤

v− = 4c2 + 2c − 1, 1, −(2c + 1)

,

⊤

.

2. For N = 5 and partition (2, 3), let t = 2v/5. Applying the constant phase rotation e±it
to the raw GHZ5 angles AB = (6t, t, −4t) and CDE = (9t, 4t, −t, −6t) converts them to
AB = (2v, 0, −2v) and CDE = (−4v, −2v, 0, 2v), so that in the unnormalized basis of M7 the
two-dimensional nullspace is spanned by the pure Q[c5 ] Chebyshev vectors
w1 = T2 , 1, T2 , T4 , T2 , 1, T2

⊤

w2 = U1 , 0, −U1 , −U3 , −U1 , 0, U1

,

⊤

.

3. For N = 6 and partition (3, 3), the symmetric 4×4 blocks M± of D6⊤ P16 D6 (in the unnormalized
weight-sum basis) annihilate
v+ = 8c3 − 4c2 − 4c + 1, 2c − 1, 1, 4c2 − 2c − 1

⊤

,
⊤

v− = 8c3 + 4c2 − 4c − 1, 2c + 1, −1, −(4c2 + 2c − 1)

.

Proof. For any qubit state |GHZN ⟩ = √12 (|0⊗N ⟩ + |1⊗N ⟩) and local equatorial observables A(θ) =

cos θ σX +sin θ σY , a weight-k product WS on subset S maps |0⊗N ⟩ 7→ eiΘS |S c ⟩ and |1⊗N ⟩ 7→ e−iΘS |S⟩,
where ΘS = (|S| − k)a + kb. Thus the complementary subsets S and S c share the same orthogonal
basis
vector E
|S c ⟩ with conjugate phases eiΘS and e−iΘSc , so any dual matrix P ⪰ 0 achieving equality
D
P
(N )
w∗ , qGHZ = parts Tr(P ) must annihilate both the cosine and sine parts of ei(ΘS −ϕ) for every
constant phase ϕ.
For N = 4 (ϕ = v/2): (2a, a + b, 2b) = (5v/2, v/2, −3v/2), and dividing cos by cos(v/2) and sin
by sin(v/2) yields v+ and v− (using cos(5v/2)/ cos(v/2) = 4c2 − 2c − 1, cos(3v/2)/ cos(v/2) = 2c − 1,
4


and their sine counterparts). For N = 5 (ϕ = t = 2v/5): every angle becomes an even multiple of
v, yielding cos(2mv) = T2m (c) and sin(2mv)/ sin v = U2m−1 (c) with no fractional angles remaining.
For N = 6 (ϕ = v/2): (3a, 2a + b, a + 2b, 3b) = (7v/2, 3v/2, −v/2, −5v/2), and dividing by cos(v/2)
or sin(v/2) yields v+ and v− via cos(7v/2)/ cos(v/2) = 8c3 − 4c2 − 4c + 1 and sin(7v/2)/ sin(v/2) =
√
8c3 + 4c2 − 4c − 1. In each case, the factor of 1/ m from the unnormalized weight-sum columns
√
cancels the m norm multiplicity.

3

Exact Q(cN ) Dual Certificates for N = 4, 5, 6

We use a single uniform certification protocol for any symmetric polynomial matrix P (c) ∈ Q[c]m×m
over KN := Q[c]/(pN (c)), where cN ∈ [clo , chi ] ⊂ Q is an exact rational root enclosure of width at
most 10−9 with pN (clo ) < 0 < pN (chi ):
1. Exact word matching and trace: For every canonical non-identity Pauli-type operator word w
P
(N )
produced by u†i uj across the balanced bipartitions, verify (i,j)∈Gw Pij = −(w∗ )w identically
in KN , and verify M Tr(P ) = UN −1 (c) identically in KN (M = 3, 10, 10 for N = 4, 5, 6).
2. Integer orthogonal block diagonalization: Construct an explicit integer matrix DN ∈ Zm×m
with mutually orthogonal nonzero columns (hence invertible) and verify identically in KN that
⊤ P D vanishes outside the stated diagonal blocks.
DN
N
s×r
,
3. Exact nullspace reduction: On every block B containing exact nullspace vectors V ⊂ KN
verify BV = 0 identically in KN and verify that the determinant of the dropped r × r minor of
V has strictly constant sign on [clo , chi ] (hence is nonzero at cN ). By congruence, B ⪰ 0 holds
(s−r)×(s−r)
if and only if the complementary principal submatrix Bsub ∈ KN
satisfies Bsub ≻ 0.

4. Zero-float strict positivity: Evaluate Bsub at the exact rational midpoint cmid = (clo + chi )/2,
verify Bsub (cmid ) − εI ≻ 0 (ε = 10−4 ) by exact rational LDL⊤ factorization (all pivots strictly
positive), and verify the exact interval Gershgorin bound
max
i

pN −1
X chi − clo degX
j

2

|aij,k | k ck−1
< ε,
hi

k=1

which guarantees λmin (Bsub (cN )) > 0 unconditionally by Weyl’s inequality.
(4)

Proof of Theorem 1.2. The lower bound hQcorr
(w∗ ) ≥ U3 (c4 ) = 8c34 − 4c4 is achieved by |GHZ4 ⟩ at
4
a = 5v4 /4, b = −3v4 /4 by Theorem 1.1 and [2]. For the upper bound, imposing S4 -symmetry on
A B to z = z = 0,
the three (2, 2) bipartitions reduces the operator-word equations on P8 = B
0
1
A
1
1
7
e0 = −e1 , b0 = 48
, b1 = b4 = b5 = − 48
, and b2 = −2b3 − 16
(Lean thm06). Enforcing M+ v+ = 0
and M− v− = 0 from Proposition 2.1(1) gives six linear equations over K4 = Q[c]/(14c4 − 12c2 + 1)
of exact rank 4: the middle rows add to 2d1 − 8c2 e1 = 0 =⇒ d1 = 4c2 e1 and subtract to
2
2
4b3 + 8ce1 = 2c12−1 =⇒ b3 = 2c48−1 − 2ce1 ; the remaining rows yield d0 = 76 c3 − 23 c − 2e1 and
d2 = 16 c3 + (2 − 8c2 )e1 , matching identically across M+ and M− . In the trace, the parameter e1
cancels identically (Lean thm05 and thm07):
3 Tr(P8 ) = 6(d0 + 2d1 + d2 ) = 6 68 c34 − 23 c4 + (−2 + 8c24 + 2 − 8c24 )e1 = 8c34 − 4c4 = U3 (c4 ).


1
Choosing the simple rational value e1 = 96
yields
1
d0 = 67 c34 − 32 c4 − 48
,
1 2
1
1
b3 = 24
c4 − 48
c4 − 48
,

1 2
d1 = 24
c4 ,

1 2
1
d2 = 16 c34 − 12
c4 + 48
,

1 2
1
1
b2 = − 12
c4 + 24
c4 − 48
.

Under the orthogonal integer matrix D4 (blocks 3, 3, 1, 1; Lean thm18), the 1 × 1 blocks both equal
2d1 > 0, while the complementary 2 × 2 minors of M+ and M− at indices {1, 2} satisfy
29 3
23 2
1
11
det M+ (1, 2) = 2016
c4 − 2016
c4 − 672
c4 + 10752
≈ 6.10 × 10−4 > 0,


5
5
1
31
det M− (1, 2) = − 2016
c34 + 1344
c24 + 448
c4 − 32256
≈ 2.18 × 10−3 > 0


5


(verified identically with zero floats in certificate C01 and checked at
in Lean thm14),
D c = 87384/100000
E P
(4)
with v+ (0), v− (0) ̸= 0 on [clo , chi ]. Thus P8 ⪰ 0, proving U3 (c4 ) − w∗ , q ≥ 3 parts ⟨ψ|u⊤ P8 u|ψ⟩ ≥
0 for every q ∈ Qcorr
4 .
√

(5)

19
Proof of Theorem 1.3. The lower bound hQcorr
(w∗ ) ≥ U4 (c5 ) = 113+76
is achieved by |GHZ5 ⟩
225
5
at a = 6v5 /5, b = −4v5 /5. For the upper bound, imposing S2 (AB) × S3 (CDE) symmetry on the
12 × 12 block P12 across all 10 ordered (2, 3) bipartitions yields 32 entry orbits and 11 unique linear
operator-word equations. Appending the 14 pure-Q[c5 ] nullspace equations M7 w1 = 0 and M7 w2 = 0
from Proposition 2.1(2) gives a 25×32 linear system over K5 = Q[c]/(15c4 −16c2 +3) of exact rank 22
(all 3 redundant equations vanish identically in K5 ), leaving 10 free parameters. Fixing these 10 free
parameters to rationals of denominator 1000 near the analytic center of the positive-definite face and
solving for the 22 pivot variables identically in K5 produces certificate C02. The zero-float verifier
11
2
checks all canonical word constraints identically in K5 , confirms 10 Tr(P12 ) = 76
15 c5 − 5 = U4 (c5 )
(7)

(1)

(2)

(2)

identically, verifies the exact block diagonalization D5⊤ P12 D5 = M7 ⊕ Bab ⊕ C2D ⊕ C2D identically
in K5 , confirms M7 w1 = M7 w2 = 0 with invertible dropped 2 × 2 minor on {3, 5}, and certifies strict
positive definiteness of the complementary 5 × 5 principal submatrix M7 [{0, 1, 2, 4, 6}] (minimum
eigenvalue ≈ +2.45 × 10−3 ), the 1 × 1 block Bab , and both 2 × 2 blocks C2D via exact rational LDL⊤
(5)
and interval Gershgorin bounds (ε = 10−4 ). Hence P12 ⪰ 0 and hQcorr
(w∗ ) ≤ U4 (c5 ).
5
(6)

Proof of Theorem 1.4. The lower bound hQcorr
(w∗ ) ≥ U5 (c6 ) = 32c56 − 32c36 + 6c6 is achieved
6
by |GHZ6 ⟩ at a = 7v6 /6, b = −5v6 /6. For the upper bound, imposing S3 (ABC) × S3 (DEF ) ×
Z2 (ABC ↔ DEF ) symmetry on the 16 × 16 block P16 across all 10 unordered (3, 3) bipartitions
yields only 23 entry orbits and 12 unique linear operator-word equations. Appending the 8 pure-Q[c6 ]
nullspace equations M+ v+ = 0 and M− v− = 0 from Proposition 2.1(3) gives a 20 × 23 linear system
over K6 = Q[c]/(62c6 − 80c4 + 24c2 − 1) of exact rank 18, leaving 5 free parameters. Fixing the 5 free
parameters to rationals of denominator 1000 near the analytic center and solving for the 18 pivot
variables identically in K6 produces certificate C03. The zero-float verifier checks all canonical word
constraints identically in K6 , confirms 10 Tr(P16 ) = 32c56 − 32c36 + 6c6 = U5 (c6 ) identically, verifies
the exact integer orthogonal block diagonalization D6⊤ P16 D6 into blocks of sizes (4, 4, 2, 2, 2, 2)
identically in K6 , confirms M+ v+ = M− v− = 0 with nonzero dropped coordinates v+ (2) = 1,
v− (1) = 2c6 + 1, and certifies strict positive definiteness of M+ [{0, 1, 3}], M− [{0, 2, 3}], and all four
2 × 2 antisymmetric blocks via exact rational LDL⊤ and interval Gershgorin bounds (ε = 10−4 ;
(6)
minimum nonzero eigenvalue of P16 is ≈ +5.57×10−3 ). Hence P16 ⪰ 0 and hQcorr
(w∗ ) ≤ U5 (c6 ).
6

4

Verification Architecture

All claims are independently checked by four layers:
1. Layer 1 (Zero-float exact Q(cN ) arithmetic): scripts/verify_zero_float.py uses only
Python standard-library rational and integer arithmetic, passes an AST zero-float audit (0
float literals, 0 float() calls, 0 numeric libraries), and verifies certificates C01 to C05 with
byte-identical –check replay.
2. Layer 2 (Adversarial test suite): tests/test_all.py runs 20 tests under pytest -v -W
error, including randomized 4-, 5-, and 6-qubit complex Hilbert-space verifications of the
exact SOS identities, direct GHZ realizations attaining U3 (c4 ), U4 (c5 ), and U5 (c6 ), symbolic
∗ =U
checks of fN
N −1 (cN ) for N = 2 to 11, and the N = 7 sanity check.
3. Layer 3 (Pure-Init Lean 4.36.0): lean/ExactTsirelsonAllN.lean formalizes 20 theorems (thm01 to thm20) with zero external imports, passing lake build –wfail, zero sorry,
zero Classical.choice, zero Lean.ofReduceBool, zero trustCompiler, and leanchecker
–fresh.

6


4. Layer 4 (Typeset manuscript): Compiled with zero LaTeX warnings, zero uncited or
missing references, zero prose dashes, and visually audited at 150 DPI.

5

Concluding Remarks

The exact sequence of one-sided WWZB quantum Tsirelson bounds now stands unconditionally at
N =2:

√

2,

√

N = 3 : 35 ,

19
N = 5 : 113+76
,
225

N =4:

q

√
752+88 22
,
343

N = 6 : U5 (c6 ) ≈ 2.07770625,

(N )

unified by the single law hQcorr
(w∗ ) = UN −1 (cN ) where UN (cN ) = 2cN
N . The balanced-bipartition
N
NPA dual matrices P8 , P12 , and P16 share an astonishingly rigid algebraic mechanism: after a constant
phase shift, their two-dimensional GHZN nullspaces lie entirely in Q[cN ], leaving positive-dimensional
exact faces on which simple rational free parameters produce strictly positive-definite complementary
blocks. A compelling open problem (Conjecture 1.6) is to construct the balanced-bipartition dual
matrix in closed form for all N ≥ 7, which would prove unconditionally that two-setting multipartite
quantum correlations attain the exact asymptotic law 3 − π 2 /N relative to the no-signaling ceiling 3.

References
[1] B. S. Cirel’son. Quantum generalizations of Bell’s inequality. Letters in Mathematical Physics,
4:93, 1980.
[2] Lluis Eriksson. The all-n one-sided WWZB family: exact Chebyshev GHZn law, 3 − π 2 /n
convergence, and the N = 4 → 5 phase transition, 2026. Manuscript, AIRR.SCIENCE research
series.
[3] Lluis Eriksson. Cross-cut Hadamard polar sub-duality for all-n multipartite correlation bodies,
2026. Manuscript, AIRR.SCIENCE research series.
[4] Lluis Eriksson. Eight-dimensional Hadamard polar sub-duality of the full CHSH quantum body
Q2,2,2,2 , 2026. AIRR.SCIENCE, ARR-2026-7Y9KZJEJ8X9P4S33.
[5] N. D. Mermin. Extreme quantum entanglement in a superposition of macroscopically distinct
states. Physical Review Letters, 65:1838, 1990.
[6] M. Navascués, S. Pironio, and A. Acín. A convergent hierarchy of semidefinite programs
characterizing the set of quantum correlations. New Journal of Physics, 10:073013, 2008.
arXiv:0803.4290.
[7] R. F. Werner and M. M. Wolf. All-multipartite Bell-correlation inequalities for two dichotomic
observables per site. Physical Review A, 64:032112, 2001. arXiv:quant-ph/0102024.
[8] M. Żukowski and Č. Brukner. Bell’s theorem for general N -qubit states. Physical Review Letters,
88:210401, 2002. arXiv:quant-ph/0102039.

7
