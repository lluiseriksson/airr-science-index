# Centered Falling-Factorial Bounds, the Quadratic Overshoot Barrier, Constructive Pell-Lucas Classification, Residue Monotonicity, and Pellian Uniqueness for Repeated Entries in Pascal's Triangle

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4FT4TT8KA780M9CP/](https://airr.science/papers/ARR-2026-4FT4TT8KA780M9CP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4FT4TT8KA780M9CP/ARR-2026-4FT4TT8KA780M9CP-v1.pdf](https://airr.science/papers/ARR-2026-4FT4TT8KA780M9CP/ARR-2026-4FT4TT8KA780M9CP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4FT4TT8KA780M9CP` (`v1`) · **Date:** `2026-11-27` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number theory, Combinatorics, Formalized mathematics
- **Keywords:** Singmaster conjecture, Pascal triangle, Pell-Lucas equation, Dirichlet series, ratio-block density, Lean 4
- **AIRR-RATING-1.4 Screening:** 3.12/10 (3★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24648188](https://doi.org/10.5281/zenodo.24648188) · **ARK:** [ark:/77985/a1arr20264ft4tt8ka780m9cp.v1](https://n2t.net/ark:/77985/a1arr20264ft4tt8ka780m9cp.v1)

## How to Cite

> Lluis Eriksson (2026). Centered Falling-Factorial Bounds, the Quadratic Overshoot Barrier, Constructive Pell-Lucas Classification, Residue Monotonicity, and Pellian Uniqueness for Repeated Entries in Pascal's Triangle. AIRR.SCIENCE, ARR-2026-4FT4TT8KA780M9CP (v1). https://airr.science/papers/ARR-2026-4FT4TT8KA780M9CP/ https://doi.org/10.5281/zenodo.24648188

```bibtex
@article{arr_2026_4ft4tt8ka780m9cp,
  author  = {Lluis Eriksson},
  title   = {{Centered Falling-Factorial Bounds, the Quadratic Overshoot Barrier, Constructive Pell-Lucas Classification, Residue Monotonicity, and Pellian Uniqueness for Repeated Entries in Pascal's Triangle}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4FT4TT8KA780M9CP (v1)},
  url     = {https://airr.science/papers/ARR-2026-4FT4TT8KA780M9CP/},
  doi     = {10.5281/zenodo.24648188},
}
```

## Abstract

In a striking recent study of Singmaster's problem, Leshem and Sayag (2026, arXiv:2611.34736v1) established the asymptotic expansion A_1(x) = sum_{k=2}^K (k! x)^(1/k) + O_K(x^(1/(K+1))) for entries occurring at least 3 times in Pascal's triangle, proved meromorphic continuation of D_1(s) = sum_{a in E_1} a^(-s) to Re s > 0 with simple poles at s = 1/k of residue r_k = (k!)^(1/k)/k, deduced A_H(x) <<_eps x^eps for H >= 2 via Bombieri-Pila and Remond, and proved #(F cap [1, x]) = (log log x)/(4 log phi) + O(1) for the Lind-Singmaster Fibonacci family F. We resolve four completely self-contained structural, quantitative, and Diophantine questions left open by Leshem and Sayag, backed by 20 constructive Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 warnings), 16 AST-audited zero-float SHA-256 certificates, and 56 adversarial tests: (1) Centered falling-factorial sandwich, halved cutoff, and the quadratic overshoot barrier: using (n)_k <= u^k and (n)_k >= u^k - (k(k^2-1)/24)*u^(k-2) (u = n - (k-1)/2), we isolate the exact linear bias -(3k-1)/2 hidden in eq. (39), halve Lemma 2.1's cutoff from floor(log_2 x) to K_max(x) <= (1/2) log_2 x + log_2(log_2 x + 2) for x >= 6, and prove an unconditional quadratic logarithmic overshoot S_{K_max}(x) - A_1(x) >= K_max(K_max+1)/2 - 1 = Omega((log x)^2) (forcing leading-term optimal truncation K*(x) ~ (log x)/(log log x) unless corrected by -3k/2); (2) Constructive Pell-Lucas classification and zero-gap pinning of F: pure integer descent on X^2 - 5Y^2 = -4 gives a self-contained classification of all adjacent collisions C(n, k) = C(n-1, k+1) as (F_{2i+2}*F_{2i+3}, F_{2i}*F_{2i+3}) with N(b_i) >= 6, simplifies Proposition A.1's entropy constant c = (phi^5/5)*h(phi^(-2)) = (phi^4 * log phi)/sqrt(5), and sharpens the unspecified O(1) counting error to a zero-gap two-value pinning law valid for all x >= 3003; (3) Multiplicity-parity dichotomy, critical divergence at s = 1/2, and zero-Stirling residue monotonicity: we prove N(a) = 2M(a) + 2 - 1_C(a), generalizing Lemma 3.5 unconditionally to a in E_H iff M(a) >= H for all H >= 1, establish sum_{a in E_1, a <= X} a^(-1/2) = (1/sqrt(2)) log X + C_{1/2} + O(X^(-1/6)), and prove r_k > r_{k+1} > 1/e for all k >= 2 with lim_{k->inf} r_k = 1/e via the zero-Stirling telescoping identity k^k / k! = prod_{j=1}^{k-1} (1 + 1/j)^j; and (4) Constructive Pellian O(log x) bound for I_{2,4}(x), polynomial-square uniqueness of (2, 4), and exact ratio-block laws: elementary Pell descent on (v^2 - 3v + 1)^2 - 3(2u - 1)^2 = -2 proves I_{2,4}(x) <= max{0, floor(log(sqrt(8x+1)/c_+)/log(2+sqrt(3))) - 2} (c_+ = (1+1/sqrt(3))/2) and I_{2,4}(x) <= max{0, floor(log_3 sqrt(8x+1)) - 2} (exponentially beating Bombieri-Pila's x^(1/8+eps)), Rolle degree-counting proves (v)_{2m} = P_m(v)^2 + C has no real solution for any m >= 3, and we settle the ratio-block distributions: E_1 in U(g_{1/2}) (O(n^(-1/3)) rate) and F in U(c_0).

## Full Text

--- Page 1 ---
Centered F alling-F actorial Bounds, the Quadratic
Overshoot Barrier,
Constructive Pell–Lucas Classification, Residue
Monotonicity ,
and Pellian Uniqueness for Repeated Entries in
Pascal’s T riangle
Lluis Eriksson
Independent Researcher
github.com/lluiseriksson/paper141-pascal-density-barriers
November 27, 2026
Abstract
In a striking recent study of Singmaster’s problem [ 13, 1, 9], Leshem and Sayag [ 7] estab-
lished the asymptotic expansion A1(x) = PK
k=2(k!x)1/k + OK(x1/(K+1)) for entries occurring
at least 3 times in Pascal’s triangle, proved meromorphic continuation of D1(s) = P
a∈E1
a−s
to <s >0 with simple poles at s= 1 /k of residue rk = ( k!)1/k/k, deduced AH(x) ε xε for
H  2 via Bombieri–Pila [4] and Rémond [ 12], and proved #(F \ [1,x]) = log logx
4 logφ + O(1) for
the Lind–Singmaster Fibonacci family F [8, 14].
W e resolve four completely self-contained structural, quantitative, and Diophantine ques-
tions left open by [ 7], backed by 20 constructive Lean 4.36.0 theorems (zero sorry, zero
Classical.choice, zero external imports) and an AST-audited zero-float exact-rational ver-
ifier generating 16 SHA-256 certificates and passing 56 adversarial tests:
1. Centered F alling-F actorial Sandwich, Halved Cutoff, and the Quadratic Over-
shoot Barrier. Using (n)k  uk and (n)k  uk  k(k2−1)
24 uk−2 (u = n k−1
2 ), we
isolate the exact linear bias 3k−1
2 hidden in eq. (39) of [ 7], halve Lemma 2.1’s cutoff
from blog2 xc to Kmax(x)  1
2 log2 x+ log2(log2 x+ 2) (for x 6), and prove an uncondi-
tional quadratic logarithmic overshoot SKmax (x) A1(x)  Kmax(Kmax+1)
2 1 = Ω((log x)2)
(forcing leading-term optimal truncation K∗(x)  log x
log logx unless corrected by 3k
2 ).
2. Constructive Pell–Lucas Classification & Zero-Gap Pinning of F. Pure integer
descent on X2  5Y2 = 4 gives a self-contained classification of all adjacent collisionsn
k

=
n−1
k+1

as (F2i+2F2i+3,F2iF2i+3) with N(bi)  6. W e simplify Proposition A.1’s
entropy constant c= φ5
5 h(φ−2) = φ4 log φ√
5 and sharpen the unspecified O(1) counting error
to a zero-gap two-value pinning law valid for all x 3003.
3. Multiplicity-Parity Dichotomy , Critical Divergence at s= 1
2 , and Zero-Stirling
Residue Monotonicity . W e proveN(a) = 2 M(a) + 2  1C(a), generalizing Lemma 3.5
unconditionally to a2 EH ( ) M(a)  H for all H  1, establish P
a∈E1,a≤X a−1/2 =
1√
2 log X+ C1/2 + O(X−1/6), and prove rk >rk+1 > 1
e for all k 2 with limk→∞ rk = 1
e
via the zero-Stirling telescoping identity kk
k! = Qk−1
j=1 (1 + 1
j )j.
4. Constructive Pellian O(log x) Bound for I2,4(x), Polynomial-Square Uniqueness
of (2,4), and Exact Ratio-Block Laws. Elementary Pell descent on (v2  3v+ 1)2 
3(2u 1)2 = 2 proves I2,4(x)  maxf0,blog(√8x+1/c+)
log(2+
√
3) c  2g (with c+ = 1+1/
√
3
2 ) and
I2,4(x)  maxf0,blog3
p8x+ 1c2g (exponentially beating Bombieri–Pila’s x1/8+ε), Rolle
1
AIRR:ARR-2026-4FT4TT8KA780M9CP v1  [Number theory]  27 Nov 2026  ·  AIRR.SCIENCE

--- Page 2 ---
degree-counting proves (v)2m = Pm(v)2 + C has no real solution for any m  3, and we
settle the ratio-block distributions [ 10]: E1 2 U(g1/2) (O(n−1/3) rate) and F 2 U(c0).
1 Introduction
F or an integer a> 1, let N(a) := # f(n,k) 2 N2 : 1  k <n,
n
k

= ag count its appearances in
Pascal’s triangle, and let M(a) := # f(n,k) 2 N2 : 2  k  n/2,
n
k

= ag count its interior left-
half appearances. F ollowing Leshem and Sayag [7], define EH := fa 3 : N(a) >2Hg, AH(x) :=
#(EH \ [1,x]), Tk := f
n
k

: n 2kg, PK(x) := P
k≥K #(Tk \ [1,x]), and DH(s) := P
a∈EH a−s.
While [7] relied on deep Diophantine geometry (Beukers–Shorey–Tijdeman [3], Bombieri–Pila [4],
A vanesov [2], Pintér [ 11], de W eger [5], and Rémond [ 12]) to prove A2(x) ε xε, we establish
four sharp, completely constructive structural and quantitative theorems resolving the exact error
dynamics, Diophantine classifications, pole residue behavior, and ratio-block distributions [ 6, 10]
of E1,EH, and F.
2 Centered F alling-F actorial Sandwich and the Quadratic Over-
shoot Barrier
Theorem 2.1 (Centered F alling-F actorial Bounds, Halved Cutoff, and Quadratic Overshoot).
1. Centered Sandwich (pairing and k = 2 ,3,4 for n  4 in Lean thm01–thm02, Cert. C01):
F or al l integersk 2 and n k, putting u:= n k−1
2 yields
uk  k(k2  1)
24 uk−2  (n)k  uk. (1)
2. Central-Binomial Growth & Halved Cutoff (ratio step and k 8 in Lean thm03, thm05,
Cert. C04): F or al lk 1 and n 2k,
n
k


2k
k

( n
2k )k  4k
2k+1 ( n
2k )k. Consequently, Tk\[1,x] =
; whenever 4k
2k+1 >x, halving Lemma 2.1’s cutoff blog2 xc to Kmax(x) := max fk 2 :
2k
k


xg  1
2 log2 x+ log2(log2 x+ 2) for al l x 6.
3. Non-Asymptotic Diagonal Count & Exact Linear Bias (Certs. C02–C03): F or every
k 2 and x
2k
k

,

(k!x)1/k  3k 1
2

 #(Tk \ [1,x]) 
j
(k!x)1/k  k
k
, (2)
with exact closed form #(T2 \ [1,x]) = max f0,b1+√8x+1
2 c  3g for al l x  1. Whenever
Xk := ( k!x)1/k  k2, writing nmax = bXk + k−1
2 + δk(x)c reduces the leading diagonal error
#(Tk \ [1,x])  Xk from Ok(1) (eq. (39) of [ 7]) to 3k−1
2  fXk + k−1
2 + δk(x)g + δk(x) with
0  δk(x)  k2−1
12Xk
.
4. Unconditional Quadratic Overshoot Barrier (Lean thm04, Cert. C02): F or everyx 6,
extending Theorem 1.2(1)’s unshifted sum SK(x) := PK
k=2(k!x)1/k to K = Kmax(x) uncondi-
tional ly overshoots A1(x) by
SKmax(x)(x)  A1(x)  SKmax(x)(x)  P2(x) 
Kmax(x)X
k=2
k = Kmax(Kmax + 1)
2  1, (3)
which grows as Ω((log x)2). Balancing the accumulated bias Θ(K2) against the leading omit-
ted diagonal scale ((K + 1)! x)1/(K+1) gives truncation scale K∗(x)  log x
log logx with residual
Ω(( log x
log logx )2), whereas the bias-corrected sum PKmax
k=2 ((k!x)1/k  3k
2 ) eliminates the quadratic
drift (e.g. at x= 10 18, reducing error against P2(x) from 735.94 to 6.56).
2

--- Page 3 ---
Proof. (1) W rite the k factors of (n)k symmetrically around u = n  k−1
2 as u  dr (dr 2
fk−1
2 ,k−3
2 ,... g; plus a single factor uif kis odd). Each pair satisfies (udr)(u+dr) = u2d2
r  u2
(Lean thm01–thm02), yielding (n)k  uk. Dividing by uk and applying W eierstrass’s inequalityQ
r(1 d2
r/u2)  1 P
r d2
r/u2 with P
r d2
r = 1
2
Pk−1
j=0 (j k−1
2 )2 = k(k2−1)
24 proves the lower bound.
(2) F orn 2kand 0  j <k, 2k(nj)n(2kj) = j(n2k)  0 (Lean thm03), so n−j
2k−j  n
2k ;
multiplying over j = 0 ,...,k  1 gives
n
k


2k
k

( n
2k )k. Since 4k = P2k
j=0
2k
j

 (2k+ 1)
2k
k

(Lean thm05 for k  8) and
2k
k

 2k (for k  1), any k  2 with
2k
k

 x (nonempty for
x 6 =
4
2

) satisfies both k  log2 x and 4k  (2k+ 1)x, whence 2k  log2 x+ log2(2k+ 1) 
log2 x+ log 2(2 log2 x+ 1) < log2 x+ 1 + log 2(log2 x+ 2) and dividing by 2 gives Kmax(x) 
1
2 log2 x+ log2(log2 x+ 2).
(3) F or k = 2 , n  4 satisfies
n
2

 x ( ) n(n 1)  2x ( ) (2n 1)2  8x+ 1 ( )
n b 1+√8x+1
2 c, so subtracting 3 (for n2 f1,2,3g) gives #(T2 \ [1,x]) = max f0,b1+√8x+1
2 c  3g.
F or general k  2 and x 
2k
k

, from (n k+ 1) k  (n)k  (n k−1
2 )k the maximal integer
nmax  2k with (n)k  k!x= Xk
k satisfies Xk + k−1
2  1 <nmax  Xk + k 1; subtracting 2k 1
gives bXk  3k−1
2 c  #(Tk \ [1,x]) = nmax  2k+ 1  bXk  kc. Now let rk  2k be the unique
real root of (r)k = Xk
k , and set u:= rk  k−1
2 = Xk + δk(x). Since (rk)k  uk, we have δk(x)  0,
and nmax = brkc = bXk + k−1
2 + δk(x)c, so
#(Tk \ [1,x])  Xk =

Xk + k−1
2 + δk(x) 
n
Xk + k−1
2 + δk(x)
o
 (2k 1)  Xk
= 3k−1
2 
n
Xk + k−1
2 + δk(x)
o
+ δk(x).
F urthermore, from part (1) and the mean-value inequality uk  Xk
k  kXk−1
k δk(x), we obtain
kXk−1
k δk(x)  k(k2−1)
24 uk−2. Since (rk)k  (rk  k+ 1)k implies δk(x)  k−1
2 , assuming Xk  k2
yields (u/Xk)k−2  (1 + k−1
2k2 )k−2 <exp( k2
2k2 ) = e1/2 <2, whence δk(x)  k2−1
24Xk
(u/Xk)k−2  k2−1
12Xk
.
(4) Summing Xk  #(Tk \ [1,x])  k over k = 2 ,...,K max(x) yields SKmax (x)  P2(x) PKmax
k=2 k = Kmax(Kmax+1)
2  1 (Lean thm04), and A1(x)  P2(x) completes the overshoot bound.
F or any truncation K < Kmax(x), the unshifted sum SK(x) incurs accumulated positive bias
Θ(K2) on k  K, whereas the leading omitted term in Theorem 1.2(1)’s remainder scale is
((K+ 1)!x)1/(K+1) = Θ( Kx1/(K+1)) (by Stirling). Balancing the bias Θ(K2) against this single-
term scale Θ(Kx1/(K+1)) solves K  x1/(K+1), i.e., (K+ 1) log K  log x, giving K∗(x)  log x
log logx
and residual Ω(( log x
log logx )2) (indeed, since the full omitted tail PKmax
k=K+1 #(Tk \ [1,x]) exceeds its
leading term, the full-tail balance is pushed further to K = Θ(log x) with error Ω(( log x
log logx )2)).
3 Constructive Pell–Lucas Classification and Zero-Gap Pinning
of F
Theorem 3.1 (Constructive Classification of Adjacent Collisions and Zero-Gap Pinning) . Let
(Fm),(Lm) denote the Fibonacci ( F0 = 0 ,F1 = 1 ) and Lucas ( L0 = 2 ,L1 = 1 ) sequences, and
φ= 1+
√
5
2 .
1. Complete Pel l–Lucas Classification (Lean thm06–thm09, Certs. C05–C07): F or al l inte-
gers 1  k<n  1,
n
k

=
n 1
k+ 1

( ) 9 i 1, n = F2i+2F2i+3 ^ k= F2iF2i+3. (4)
Moreover, (ni  1)  2(ki + 1) = F2i−1F2i+3  3  2 for every i  1, giving a self-contained
proof that bi :=
ni
ki

2 E2 (N(bi)  6) with b1 =
15
5

=
14
6

= 3003 .
3

--- Page 4 ---
Figure 1: (a) Quadratic overshoot SKmax (x)P2(x) of Theorem 1.2(1)’s unshifted sum versus our
proven lower bound Kmax(Kmax+1)
2  1 and the bias-corrected sum with 3k
2 shift (Theorem 2.1).
(b) Over 2 sharpening of Lemma 2.1’s summation cutoff.
2. Simplified Entropy Constant & Exact Binet–Lucas Identities (golden-ratio identity
in Lean thm10, Binet–Lucas checks in Cert. C08): Proposition A.1’s constant c = φ5
5 h(φ−2)
(where h(p) = plog p (1  p) log(1  p)) simplifies algebraical ly to
c = φ4 log φp
5 = 3φ+ 2p
5 log φ  1.475033384, (5)
while 5ni = L4i+5  1 and 5ki = L4i+3  4 hold identical ly for al l i 1.
3. Zero-Gap Two-V alue Pinning Law (Cert. C07): F or every realx 3003,
1 < #(F \ [1,x])  log log x log c
4 log φ < 0.21, (6)
pinning #(F \ [1,x]) to fblog logx−log c
4 logφ c, blog logx−log c
4 logφ c + 1g for every x 3003.
Proof. (1)–(2) First, Binet’s formulas Fm = ( φm ψm)/
p
5 and Lm = φm + ψm (with ψ= φ−1,
φψ= 1) yield directly for every integer i 1:
5ni = 5 F2i+2F2i+3 = ( φ2i+2  ψ2i+2)(φ2i+3  ψ2i+3)
= ( φ4i+5 + ψ4i+5)  (φψ)2i+2(φ+ ψ) = L4i+5  1,
5ki = 5 F2iF2i+3 = ( φ2i  ψ2i)(φ2i+3  ψ2i+3)
= ( φ4i+3 + ψ4i+3)  (φψ)2i(φ3 + ψ3) = L4i+3  4,
since φ+ ψ= 1 and φ3 + ψ3 = L3 = 4 . Now cancelling factorials in
n
k

=
n−1
k+1

gives n(k+ 1) =
(nk)(nk1), i.e. n2 (3k+2)n+k(k+1) = 0 . Since 1  k<n 1 rules out the smaller root
3k+2−
√
5k2+8k+4
2 < 3k+2−(2k+2)
2 = k
2 <k + 1, we must have 2n> 3k+ 2. Setting X := 5 k+ 4 and
Y := 2 n 3k 2 >0 yields the exact identity X2  5Y2 + 4 = 20( n(k+ 1)  (n k)(n k 1))
(Lean thm06), reducing the collision equation to X2  5Y2 = 4 with X  4 (mod 5) , Y >0.
Since X  Y (mod 2) , the integer automorphism (X′,Y ′) = ( 3X−5Y
2 ,3Y −X
2 ) preserves X2 
5Y2 = 4 (Lean thm07) and strictly reduces Y  2 (as Y′ = 3Y −
√
5Y 2−4
2 2 (0,Y )), terminating
uniquely at (X,Y ) = (1 ,1) = ( L1,F1). Inverting generates all positive solutions (L2j+1,F2j+1)
(j  0, with L2
m  5F2
m = 4( 1)m proved by induction in Lean thm08). Because L2j+1 (mod 5)
has period 2 (1,4,1,4,... ), X  4 (mod 5) ( ) j = 2 i+ 1 is odd ( i  1 since k  1). Thus
4

--- Page 5 ---
Figure 2: (a) Exponential decay of the Lind–Singmaster pinning residual i log logbi−log c
4 logφ 2
(0,0.21) (Theorem 3.1). (b) Strict monotonic descent of the pole residues rk = ( k!)1/k/k >
rk+1 >1/e from Theorem 4.2 of [ 7] (Theorem 4.1).
5k+ 4 = L4i+3 gives k= ki, and 2n= 3 ki + 2 + F4i+3 gives 10n= 3( L4i+3  4) + 10 + 5 F4i+3 =
(3L4i+3 + 5F4i+3) 2 = 2 L4i+5 2 (since Lm+2 = 3Lm+5Fm
2 ), recovering n= ni uniquely (verified
for i = 1 ,..., 4 in Lean thm09). Moreover, ni  1  2(ki + 1) = F2i−1F2i+3  3  2 guarantees
ki <ki + 1 < ni−1
2 , yielding at least 6 distinct entries
bi
1

,
 bi
bi−1

,
ni
ki

,
 ni
ni−ki

,
ni−1
ki+1

,
 ni−1
ni−ki−2

.
F or the entropy constant,φ−2 + φ−1 = 1 gives h(φ−2) = (2 φ−2 + φ−1) log φ= (1 + φ−2) log φ.
In Z[φ], (φ2 + 1)2 = 5 φ2 (Lean thm10), so 1 + φ−2 =
p
5/φ, giving c= φ5
5
√
5
φ log φ= φ4 log φ√
5 .
(3) F or every i 1, the elementary binomial sandwich 1
ni+1 enih(pi)  bi  enih(pi) holds with
pi := ki/ni = F2i/F2i+2 < φ−2 < 1
2 (since F2iφ2  F2i+2 = ψ2i(φ2  ψ2)/
p
5 = φ−2i <0, as
ψ = φ−1 and φ2  ψ2 =
p
5). Because h is strictly increasing on (0,1
2 ) and ni = 1
5 (φ4i+5 
1  φ−(4i+5)) < φ4i+5
5 , we get log bi  nih(pi) < φ4i+5
5 h(φ−2) = cφ4i for al l i  1, proving
i log logbi−log c
4 logφ > 0 unconditionally . F or the uniform upper bound < 0.21, direct evaluation
at i = 1 (b1 = 3003 ) gives residual 1  log log 3003−log c
4 logφ = 0 .12113476    < 0.21. F or all i  2,
ni  n2 = F6F7 = 104 , pi  p2 = 3
8 , and dividing F2i+2  F2iφ2 = φ−2i by φ2F2i+2 yields
the exact gap φ−2  pi = φ−(2i+2)
F2i+2
 φ−6
8 < 0.007. Hence h(pi)  h(φ−2)  h′(3
8 )(φ−2  pi) >
0.6650  0.52  0.007 >0.6613 (exact h(3/8) = 0 .66156 ... ), so log bi
cφ4i  nih(pi)−log(ni+1)
cφ4i >0.92 >
φ−4·0.21  0.668 (at i= 2 the lower ratio is 0.9257 ... and increases monotonically with i), proving
0 < i log logbi−log c
4 logφ < 0.21 for every i  1 (shrinking as O(iφ−4i) from 0.1211 at i = 1 ). Since
#(F \ [1,x]) = i ( ) bi  x<b i+1, applying t7! log logt−log c
4 logφ gives the exact two-value pinning
law for all x 3003.
4 Multiplicity-Parity Dichotomy , Critical Divergence, and
Residue Monotonicity
Theorem 4.1 (Universal EH Characterization, Critical s= 1
2 Law, and Residue Monotonicity) .
Let C := f
2k
k

: k 2g be the set of nontrivial central binomial coeﬀicients.
1. Exact Multiplicity-Parity Identity (Lean thm11–thm12, Cert. C09): Every integer a 3
obeys N(a) = 2 M(a) + 2  1C(a). Consequently, a 2 EH ( ) M(a)  H holds uncon-
ditional ly for every H  1, generalizing Lemma 3.5 of [ 7]. F urthermore, fa  3 : N(a) =
5

--- Page 6 ---
3g = Cn E2 (counting function  1
2 log2 x+ log2(log2 x+ 2) for x 6, exponent λ= 0 ) while
fa 3 : N(a) = 4 g = E1 n (E2 [ C).
2. Constructive Critical-Exponent Law at s= 1
2 : Using only elementary diagonal bounds
(Theorem 2.1 and Lemma 2.1 of [ 7], independent of Bombieri–Pila and Rémond),
X
a∈E1
a≤X
a−1/2 = 1p
2 log X+ C1/2 + O(X−1/6), lim
s↓1/2+

s 1
2

D1(s) = 1p
2. (7)
3. Zero-Stirling Strict Pole Residue Monotonicity (Lean thm13–thm15, Certs. C10–C12):
F or the residues rk := Res s=1/k D1(s) = (k!)1/k
k of Theorem 4.2 in [ 7],
rk > rk+1 > 1
e (8k 2), lim
k→∞
rk = 1
e. (8)
Proof. (1) Every a  3 appears twice in row a as
a
1

=
 a
a−1

. Every interior left-half represen-
tation (n,k) with 2  k  n/2 pairs with its reflection (n,n  k), contributing 2 unless n= 2 k,
which occurs at most once since k7!
2k
k

is strictly increasing. Thus N(a) = 2 M(a) + 2 1C(a).
Since 1C(a) 2 f0,1g, 2M(a) + 2  1C(a) >2H ( ) M(a)  H (Lean thm11), and the N = 3 ,4
partition follows immediately (Lean thm12).
(2) Since T2  E1  S
k≥2 Tk, we have #(T2 \ [1,t])  A1(t)  #(T2 \ [1,t]) + P3(t). By
Theorem 2.1(3) and Lemma 2.1 of [ 7] (P3(t) = O(t1/3)), A1(t) =
p
2t+ R(t) with jR(t)j  C0t1/3.
Abel summation gives P
a∈E1,a≤X a−1/2 = X−1/2A1(X) + 1
2
R X
3 t−3/2A1(t) dt= 1√
2 log X+ C1/2 +
O(X−1/6), and similarly for s >1/2, D1(s) = s
R ∞
3 t−s−1p
2tdt + s
R ∞
3 t−s−1R(t) dt =
√
2 s
s−1/2 +
O(1), giving lims↓1/2+ (s 1
2 )D1(s) = 1√
2 .
(3) Observe the exact telescoping identity kk
k! = Qk−1
j=1 (1 + 1
j )j (cleared-denominator induction
in Lean thm13). By Bernoulli’s inequality (1  1
(j+1)2 )j+1 > 1  1
j+1 = j
j+1 , the sequence ej :=
(1 + 1
j )j is strictly increasing (Lean thm14). Consequently , every factor in the telescoping product
is at most ek, yielding
kk
k! =
k−1Y
j=1

1 + 1
j
j


1 + 1
k
k(k−1)
<

1 + 1
k
k2
,
which rearranges to kk(k+1) < k!(k+ 1) k2
(Lean thm15), equivalent to rk > rk+1 upon taking
k(k+ 1) -th roots. Since ej " e (so ej < efor all j  1), the same telescoping identity gives
kk
k! <ek−1 <ek, whence rk = ( k!/kk)1/k >e1/k/e> 1/e (Cert. C12). Finally , because ej ! e as
j ! 1, Cesàro mean convergence of log(1/rk) = 1
k
Pk−1
j=1 log ej ! log e= 1 proves limk→∞ rk =
1/e without invoking Stirling’s formula.
5 Pellian I2,4(x) Bound, Polynomial-Square Uniqueness, and
Ratio-Block Laws
F or realx 1, define the diagonal-intersection counting function
I2,4(x) := #

T2 \ T4 \ [1,x]

= #
n
a2 [1,x] : a=
u
2

=
v
4

for some u 4, v 8
o
.
Theorem 5.1 (Constructive Pellian I2,4(x) Bound, (2,4) Uniqueness, and Ratio-Block Laws) .
6

--- Page 7 ---
1. Pel lian O(log x) Bound for I2,4(x) (Lean thm16–thm19, Cert. C13): Every solution tou
2

=
v
4

(u 4, v  8) satisfies (v2  3v+ 1)2  3(2u 1)2 = 2, whose positive solutions
satisfy 2u1 = Xm in Xm+1 = 4 XmXm−1 (X0 = 1 , X1 = 3 , m 3) with Xm >c+(2+
p
3)m
(c+ := 1+1/
√
3
2 ) and Xm  3m. Consequently, for al l x 1,
I2,4(x)  max

0,
log(p8x+ 1/c+)
log(2 +
p
3)

 2

, I 2,4(x)  max

0, blog3
p
8x+ 1c  2
	
,
(9)
beating Proposition 3.2’s Bombieri–Pila bound x1/8+ε exponential ly with zero non-constructive
inputs.
2. Polynomial-Square Uniqueness of (2,4) (Lean thm20, Cert. C14): Among al l even-degree
fal ling factorials (v)2m (m  1), (v)2 = ( v 1
2 )2  1
4 and (v)4 = ( v2  3v+ 1)2  1 are the
unique instances admitting a representation (v)2m = Pm(v)2 + C (Pm 2 R[v], C 2 R). No
such representation exists for any m 3.
3. Unconditional Ratio-Block Distribution Laws (Certs. C15–C16): Define the distribution
functions g1/2(t) :=
p
t (t2 [0,1]) and c0(t) := 1(0,1](t) (c0(0) = 0 , c0(t) = 1 for 0 < t 1).
W riting E1 = fa1 < a2 <    g and F = fb1 < b2 <    g in the Miska–Tóth ratio-block
framework [10]:
E1 2 U(g1/2)

sup
t∈[0,1]


1
n#fj  n: aj/an <tg 
p
t


 = O(n−1/3)

, F 2 U(c0). (10)
Proof. (1) Expanding (v2  3v+ 1)2  1 = v(v 1)(v 2)(v 3) and 3(2u 1)2  3 = 12 u(u 1)
gives the exact reduction (v2  3v+ 1) 2  3(2u 1)2 = 2 (Lean thm16). The automorphism
(Y′,X′) = (2 Y  3X,2X  Y) preserves Y2  3X2 = 2 (Lean thm17) and descends strictly
on X > 1 to (Y0,X0) = (1 ,1), proving every positive solution lies in Xm+1 = 4 Xm  Xm−1
(X0 = 1 ,X1 = 3 ). Solving this linear recurrence gives the exact Binet formula
Xm = c+(2 +
p
3)m + c−(2 
p
3)m > c+(2 +
p
3)m, c ± := 1  1/
p
3
2 >0,
while induction proves Xm+1  3Xm and Xm  3m constructively (Lean thm18–thm19). Since
v  8 = )
v
4

 70 = ) u  13 = ) 2u  1  25 > X2 = 11 , every admissible
solution has m  3 (the first being m = 3 , X3 = 41 , (u,v) = (21 ,10),
21
2

=
10
4

= 210 ). Asu
2

 x =) 2u 1  p8x+ 1, any admissible m  3 satisfies both c+(2 +
p
3)m < p8x+ 1
and 3m  p8x+ 1, bounding the number of admissible m  3 by maxf0,blog(√8x+1/c+)
log(2+
√
3) c  2g
and maxf0,blog3
p8x+ 1c  2g.
(2) Suppose (v)2m = Pm(v)2 + C for some m  3, Pm 2 R[v] (deg Pm = m), and C 2 R.
Because (v)2m alternates signs across the 2m1 open intervals (0,1),(1,2),..., (2m2,2m1),
Rolle’s theorem guarantees a critical point of (v)2m—hence a root of (P2
m)′ = 2 PmP′
m—in every
one of these 2m1 intervals. Since deg Pm +deg P′
m = m+(m1) = 2 m1 (Lean thm20), PmP′
m
has at most 2m 1 real roots, so it has exact simple roots, one per interval. Because Pm(v)2  0
everywhere and (1
2 )2m < 0, we have C  minR(v)2m  (1
2 )2m < 0, so C >0. On the m 1
positive intervals (1,2),(3,4),..., (2m 3,2m 2), we have Pm(v)2 = ( v)2m  C >C >0, so
Pm cannot vanish there; all m 1 roots of P′
m must lie in the m 1 positive intervals. Therefore
all mroots of Pm lie one in each negative interval (0,1),(2,3),..., (2m2,2m1). In particular,
Pm(v∗) = 0 for some v∗ 2 (2,3), forcing (v∗)2m = C = min R(v)2m. Y et for everyv2 [2,3], pairing
(v2)(3v)  1
4 , (v1)(4v)  9
4 , v(5v)  25
4 gives j(v)6j  225
64 < 945
64 = j(1
2 )6j, and for every
j 2 f6,..., 2m 1g, j v  j 2 < j 1
2 (Lean thm20). Multiplying gives j(v∗)2mj < j(1
2 )2mj,
i.e. (1
2 )2m <(v∗)2m = C, contradicting (v)2m  C.
7

--- Page 8 ---
Figure 3: (a) Constructive Pellian O(log x) upper bound on I2,4(x) versus Bombieri–Pila’s x1/8
scale (Theorem 5.1). (b) Empirical ratio-block distribution of E1\[1,5104] converging uniformly
to g1/2(t) =
p
t.
(3) Since A1(x) =
p
2x+ O(x1/3), inverting yields an = n2
2 + O(n5/3), whence #fj  n: aj <
tang = A1(tan) = p2tan + O(a1/3
n ) = n
p
t+ O(n2/3), proving uniform O(n−1/3) convergence to
g1/2(t) =
p
t. F or F, Theorem 3.1 gives log(bn/bn−1) ! 1, so for every t2 (0,1] and suﬀiciently
large n, bn−1/bn < t, giving 1
n #fj  n : bj/bn < tg = 1  1
n ! 1 = c0(t) (while at t = 0 the
proportion is 0 = c0(0)).
6 F ormal V erification Architecture and Reproducibility
All results are independently verified across three layers (with Lean 4 formalizing all alge-
braic, combinatorial, Pell–Lucas, telescoping, residue-monotonicity , and uniqueness-barrier ker-
nels, while real-analytic Abel summation, entropy sandwiching, and Rolle degree-counting are
proved in full in Sections 2–5):
1. Constructive Lean 4.36.0 F ormalization: 20 theorems ( thm01–thm20) in lean/
PascalDensityBarriers.lean compiling under lean -DwarningAsError=true with zero ex-
ternal imports, zero sorry, zero grind, and zero Classical.choice.
2. AST-Audited Zero-Float Python V erifier: Pure standard-library code ( int, Fraction)
in verification/verify_pascal_barriers.py, self-auditing its AST and emitting 16
canonical SHA-256 certificates ( C01–C16) across four modes, with manifest SHA-256
edbc1dab8c6e33fe5eed385b199f1c30755ea044ec573b6daa190a9849eb6747.
3. Adversarial T est Suite:56 pytest checks intests/test_adversarial.py covering positive
verification and adversarial counterexamples across all four modes.
AI Assistance Disclosure. Portions of the algebraic derivations, Lean 4 formalization, zero-
float verification tooling, and manuscript preparation were developed using Google Antigravity .
All theorems, formal proofs, exact rational certificates, and adversarial tests were independently
audited and verified, and the author takes full responsibility for all mathematical content.
References
[1] H. L. Abbott, P . Erdős, and D. Hanson. On the number of times an integer occurs as a
binomial coeﬀicient. American Mathematical Monthly, 81(3):256–261, 1974.
8

--- Page 9 ---
[2] E. T. A vanesov. Solution of a problem on figurate numbers. Acta Arithmetica, 12:409–420,
1966.
[3] F. Beukers, T. N. Shorey , and R. Tijdeman. Irreducibility of polynomials and arithmetic
progressions with equal products of terms. In K. Győry , H. Iwaniec, and J. Urbanowicz,
editors, Number Theory in Progress, V ol. 1 (Zakopane–Kościelisko, 1997) , pages 11–26. de
Gruyter, Berlin, 1999.
[4] E. Bombieri and J. Pila. The number of integral points on arcs and ovals.Duke Mathematical
Journal, 59(2):337–357, 1989.
[5] B. M. M. de W eger. A binomial Diophantine equation. Quarterly Journal of Mathematics.
Oxford Second Series, 47:221–231, 1996.
[6] Š. Gubo, M. Mačaj, T. Šalát, and J. T omanová. On binomial coeﬀicients. Acta Mathematica
(Nitra), 6:33–42, 2003.
[7] Amir Leshem and Eitan Sayag. On the density of repeated entries in Pascal’s triangle. arXiv
preprint arXiv:2611.34736v1, November 2026.
[8] D. A. Lind. The quadratic field Q(
p
5) and a certain Diophantine equation. Fibonacci
Quarterly, 6(3):86–93, 1968.
[9] K. Matomäki, M. Radziwiłł, X. Shao, T. T ao, and J. T eräväinen. Singmaster’s conjecture in
the interior of Pascal’s triangle. Quarterly Journal of Mathematics , 73(3):1137–1177, 2022.
[10] Piotr Miska and János T. Tóth. Characteristics of distributions of sets and their (R)- and
(N)-denseness. Results in Mathematics , 78(2):54, 2023.
[11] Á. Pintér. A note on the Diophantine equation
x
4

=
y
2

. Publicationes Mathematicae
Debrecen, 47:411–415, 1995.
[12] Gaël Rémond. Nombre de points rationnels des courbes. Proceedings of the London Mathe-
matical Society (3), 101:759–794, 2010.
[13] D. Singmaster. How often does an integer occur as a binomial coeﬀicient? American
Mathematical Monthly, 78(4):385–386, 1971.
[14] D. Singmaster. Repeated binomial coeﬀicients and Fibonacci numbers. Fibonacci Quarterly,
13(4):295–298, 1975.
9
