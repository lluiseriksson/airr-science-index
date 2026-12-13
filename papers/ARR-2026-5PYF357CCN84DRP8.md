# Exact Cyclotomic and Constructive Lean 4 Certificates for Symmetric Identities and Determinants of Legendre-Symbol Matrices

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5PYF357CCN84DRP8/](https://airr.science/papers/ARR-2026-5PYF357CCN84DRP8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5PYF357CCN84DRP8/ARR-2026-5PYF357CCN84DRP8-v1.pdf](https://airr.science/papers/ARR-2026-5PYF357CCN84DRP8/ARR-2026-5PYF357CCN84DRP8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5PYF357CCN84DRP8` (`v1`) · **Date:** `2026-11-26` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Computer and information sciences
- **Keywords:** Legendre symbol determinant, Sun Conjecture 3.2, cyclotomic field, quadratic Gauss sum, Lean 4, zero-float certificates
- **AIRR-RATING-1.4 Screening:** 2.65/10 (3★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24648920](https://doi.org/10.5281/zenodo.24648920) · **ARK:** [ark:/77985/a1arr20265pyf357ccn84drp8.v1](https://n2t.net/ark:/77985/a1arr20265pyf357ccn84drp8.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Cyclotomic and Constructive Lean 4 Certificates for Symmetric Identities and Determinants of Legendre-Symbol Matrices. AIRR.SCIENCE, ARR-2026-5PYF357CCN84DRP8 (v1). https://airr.science/papers/ARR-2026-5PYF357CCN84DRP8/ https://doi.org/10.5281/zenodo.24648920

```bibtex
@article{arr_2026_5pyf357ccn84drp8,
  author  = {Lluis Eriksson},
  title   = {{Exact Cyclotomic and Constructive Lean 4 Certificates for Symmetric Identities and Determinants of Legendre-Symbol Matrices}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5PYF357CCN84DRP8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5PYF357CCN84DRP8/},
  doi     = {10.5281/zenodo.24648920},
}
```

## Abstract

Roman Le Lan and Keqin Liu (arXiv:2611.33667v1, Nov. 2026) prove Zhi-Wei Sun's Conjecture 3.2(i), evaluating the four-parameter Legendre-symbol determinant A(x,y,z,w) for every prime p > 3 in terms of the fundamental unit eps_p and class number h_p of Q(sqrt(p)) when p = 1 (mod 4) and powers of 2 when p = 3 (mod 4). We provide an independent, unrefereed companion certification suite (LEGENDRE-DET-SYM-CERT-1.0) comprising 18 constructive Lean 4.35.0 theorems (0 sorry, 0 custom axioms, 0 Classical.choice), a strictly zero-floating-point Python verifier computing exact arithmetic in Q and Q[zeta_p] = Q[X]/(Phi_p(X)) across four verification modes (eight submodes), 16 canonical JSON certificates spanning p in [5, 229] (including h_{-23}=3 and h_{229}=3), and 38 unit and adversarial forgery tests.

## Full Text

--- Page 1 ---
Exact Cyclotomic and Constructive Lean 4 Certificates for
Symmetric Identities and Determinants of Legendre-Symbol
Matrices
Lluis Eriksson
Independent Researcher (https://github.com/lluiseriksson)
Companion Preprint to Le Lan–Liu (arXiv:2611.33667v1) — Unrefereed Formal-Verification Artifact
November 26, 2026
Abstract
Roman Le Lan and Keqin Liu ( arXiv:2611.33667v1,
Nov. 2026) prove Zhi-Wei Sun’s Conjecture 3.2(i),
evaluating the four-parameter Legendre-symbol determi-
nant A(x, y, z, w) = det

x + ( i+j
p ) + ( i
p )y + ( j
p )z +
(ij
p )w

0≤i,j≤(p−3)/2 for every prime p > 3 in terms of the
fundamental unit εp and class number hp of Q(√p) (when
p≡ 1 ( mod 4)) and pure powers of 2 (when p≡ 3 ( mod 4)).
Because their proof passes through rank-2 Schur determi-
nant updates, cyclotomic Vandermonde squares det(M)2,
Lagrange partial-fraction evaluations of four bilinear forms
α1, β1, γ1, δ1 ∈Q [ζp], and delicate rational cancellation of all
irrational ζp and √p terms, we provide an independent com-
panion certification artifact ( LEGENDRE-DET-SYM-CERT-1.0)
comprising: (i) 18 constructive theorems in Lean 4.35.0
(zero sorry, zero custom axioms, zero Classical.choice);
(ii) a zero-floating-point Python verifier computing exact
arithmetic in Q and Q[ζp] ∼= Q[X]/(Φp(X)) across four ver-
ification modes (eight submodes); and (iii) 16 canonical
JSON certificates (C01–C16) spanning p∈ [5, 229] (including
non-trivial class numbers h−23 = 3 and h229 = 3) and 38
unit/forgery tests.
1 Introduction and Scope
Determinants of matrices formed from Legendre symbols
have captivated number theorists since Chapman’s “evil
determinant” [1, 7] and Sun’s systematic conjectures relating
quadratic-residue determinants to fundamental units and
class numbers of real quadratic fields [ 5, 8, 6]. Setting v =
wx− (y + 1)(z + 1) and writing εhp
p = ap + bp
√p for p≡ 1
(mod 4), Sun’s Conjecture 3.2(i) predicts
A(x, y, z, w) =
2
p

2(p−3)/2
(pbp −2a p)x+ (a p −2b p)v

ifp≡1 (mod 4),
A(x, y, z, w) = 2(p−3)/2(v−2x) ifp≡3 (mod 4).
(1)
While Part (ii) (the i−j variant) was established by Liu, Sun,
and Wang [4], Le Lan and Liu [ 3] complete Conjecture 3.2
by proving (1) via quadratic Gauss sums τp [2], the Gen-
eralized Matrix Determinant Lemma, and partial-fraction
decomposition at roots of unityζ p =e 2πi/p.
Table 1: Constructive Lean 4.35.0 theorems in
LegendreDetSymCert.lean (18/18 built, 0 sorry,
0Classical.choice).
# Lean Theorem Group Paper Pillar [3]
1–3eq21 v *,thm11 reduction *Sec. 2.1 Eq. (2.1)→(1.3)
4–5lemma21 *,eq22 to eq24 *Sec. 2.1 Lem. 2.1 & (2.4)
6eq24 collapse p mod4 3Sec. 2.6 (p≡3 mod 4)
7–8eq25 unit *,quadratic norm *Sec. 2.6N(ε
hp
p ) =−1
9–11eq24 to eq26 *,eq26 *Sec. 2.6 (p≡1 mod 4)
12–14fundamental *,legendre *,gauss *Sec. 1 (2/p) & parity
15–16eq21 bound*,thm11 part2 *Sec. 2.1 & Thm. 1.1(ii)
17–18sec3 chapman *,vandermonde *Sec. 3F(x) & degQ 1
Scope and attribution.This manuscript is anunrefereed
companion verification preprintto [ 3]. All primary mathe-
matical discoveries and proofs belong solely to Roman Le Lan
and Keqin Liu [ 3]. Our contribution is an independent, de-
terministic, zero-floating-point audit layer: we mechanize the
universal algebraic reductions and quadratic-field cancella-
tions in Lean 4.35.0 and verify every cyclotomic step inside
exact Q[X]/(Φp(X)) across concrete prime families (while
general-prime Galois identities cited from [ 5] are checked
instance-by-instance overQ[ζ p]).
2 Constructive Lean 4 Formaliza-
tion
We formalize 18 core algebraic, determinant-lemma, and
quadratic-field theorems of [ 3] in lean/LegendreDetSymC
ert.lean under Lean 4.35.0 without Mathlib. Audited
via #print axioms, every theorem depends at most on
[propext, Quot.sound] (zero sorry, zero custom axioms,
zero Classical.choice, zero warnings). Table 1 summa-
rizes the 18 theorems.
Two formalizations deserve emphasis. First, Theorem 5
proves the cleared Eq. (2.2)-to-Eq. (2.4) algebraic expan-
sion (2p + K(c2(1 + τ) −p ))(2 −τ ) + Kc2τ2 = 4p− 2pτ +
K(2c2 + c2τ− 2p + pτ) over arbitrary integers; Theorem 6
then collapses c2 = −p directly to −2pτ(1 + 2x) (giving
H(x) = −2(p−3)/2(1 + 2x) for p≡ 3 ( mod 4)). Second, for
p≡ 1 ( mod 4), Theorems 7–11 prove from a2 −pb 2 = −1
alone that ( a + b√p)c2
p = p(−a + b√p), that the entire
non-√p component of Eq. (2.4) vanishes identically (Theo-
rem 11), and that the √p component simplifies identically
to 2((pb− 2a)x + (2b−a )) (Theorem 10), yielding Eq. (2.6)
1

--- Page 2 ---
and (1) without real approximations.
3 Zero-Float Cyclotomic Verifier Ar-
chitecture
Our standalone verifier src/legendre_det_verifier.py
is AST-audited for zero float literals, zero float() calls,
zero true division ( /, /=), and zero math/numpy imports.
Every element of the cyclotomic field Q[ζp] ∼= Q[X]/(Φp(X))
is represented as an exact length-( p− 1) vector of Python
Fractions, with exact polynomial multiplication modulo
Φp(X) = 1 + X + ··· + Xp−1, exact field inversion via the
extended Euclidean algorithm, and exact Gauss–Jordan lin-
ear solving over Q[ζp]. Input hardening includes pre-read
is file()/st size≤ 106-byte guards, lowest-terms ratio-
nal enforcement, duplicate-key rejection, non-finite constant
rejection, and recursion trapping. Four modes mirror [3]:
1. Mode 1 ( matrix_reduction_and_det_lemma ):Sub-
mode 1a computes exact Q-determinants of A(x, y, z, w),
H(0), and H(1), verifying Eq. (2.1), the unit norm
a2
p −pb 2
p = −1 (for p≡ 1 ( mod 4)), and Theorem 1.1(i)
Eq. (1). Submode 1b verifies Lemma 2.1 on explicit
invertible rational matrices A + auuT + bvvT and checks
Eq. (2.2)’s entrywise matrix identity τp(x + (i+j
p )) =
(2MM T + (xτp + 1)uuT −pvv T )i,j insideQ[ζ p].
2. Mode 2 ( cyclotomic_vandermonde_and_forms ):
Submode 2a verifies τ2
p = ( −1)(p−1)/2p (Eq. (1.5)),
checks the Galois formula Eq. (1.6) for all m∈
{1, . . . , p−1}, computes cp = Qn
k=1(1 −ζ k2
) and
det(M)2 = Q
1≤i<j≤n(ζj2
−ζ i2
)2 inside Q[ζp], and cer-
tifies Eq. (2.3) and Eq. (2.5) identically. Submode 2b
solves Ma = u and Mb = v over Q[ζp], checks the exact
polynomial Euclidean quotientsP 1 = (X+τ p)Q1 +R 1
and P2 = (X + τp − 1)Q2 + R2 in Q[ζp][X], and verifies
all four closed formsα 1, β1, γ1 =δ 1.
3. Mode 3 ( final_evaluation_and_unit_norms):Sub-
mode 3a substitutes exact cyclotomic det(M)2, cp, τp
into Eq. (2.4) at multiple rationals x and confirms ex-
act collapse into Q matching direct detQ(H(x)). Sub-
mode 3b verifies exact Pell-unit powers εhp
p = ap + bp
√p
(requiring odd hp and norm −1) and cross-checks
H(0), H(1) by direct determinant forp≤41.
4. Mode 4 ( chapman_and_sun_companion_families ):
Submode 4a certifies Section 3’s cyclotomic identity
τn
p F(x) = 2n−1 det(M1)2(2+(τpx+1)(M−1
1 u)T (M−1
1 u))
against direct detQ(F(x)) [1]. Submode 4b checks The-
orem 1.1(ii) Eq. (1.4) (the i−j variant [4]), including
ε(2−(2/p))hp
p .
4 Canonical Certificates and
Worked Witnesses
All 16 canonical certificates ( C01–C16) verify deter-
ministically via python -m src.legendre det verifier
certificates, and all 38 unit/forgery/AST tests in tests/
test_verifier.py pass in 1.60 s. Table 2 reports the live
verified metrics.
Worked Witness 1 (Four-Parameter Sun Determi-
nant at p = 17, C01).For p = 17 ( n = 8, (2 /17) = +1,
2(p−3)/2 = 128, ε17 = 4 +
√
17, h17 = 1), Eq. (2.6) gives
H(0) = 128(2 · 1 − 4) = −256 and H(1) = 128((17 − 8) +
(2 − 4)) = 896. At ( x, y, z, w) = ( 3
2 ,− 1
3 , 5
4 , 2
5 ), we have
v = 3
5 − 2
3 · 9
4 = − 9
10 , so (1) predicts 128

9 · 3
2 + 2· (− 9
10 )

=
128 · 117
10 = 7488
5 , matching exact 8 × 8 Gaussian elimination
overQand Eq. (2.1) identically.
Worked Witness 2 (Exact Cyclotomic Field Verifi-
cation at p = 13and p = 23, C05, C06, C09).Inside
Q[ζ13] ( φ(13) = 12), Mode 2a ( C05) confirms τ2
13 = 13,
c13 = 13
2 − 3
2 τ13, and det(M)2 = −132τ13(3
2 + 1
2 τ13), while
Mode 3a ( C09) evaluates Eq. (2.4) at x∈ {−2, 0, 1
2 , 1, 3}
and confirms exact collapse to H13(x) = 16 − 112x∈
{240, 16,−40,−96,−320} (Fig. 1a). For p = 23 ≡ 3
(mod 4) ( C06), the imaginary quadratic class number is
h−23 = 3, so (−1)(h−23+1)/2 = +1 flips the sign in Eq. (2.5)
to c23 = +τ23 (verified in Q[ζ23] of degree 22, along with
det(M)2 = (−23)5 =−6,436,343).
Worked Witness 3 (Higher Class Number h229 = 3
and Part (ii) Cubic Unit, C12 & C15).For p = 229 ≡
1 ( mod 4), ε229 = 15+
√
229
2 has norm 225−229
4 = −1 and
odd class number h229 = 3; Mode 3b ( C12) certifies ε3
229 =
13680+904
√
229
8 = 1710 + 113
√
229 with exact norm 1710 2 −
229 · 1132 = −1 (Fig. 2b). In C15 (p = 13, (2 /13) = −1),
Theorem 1.1(ii) invokes ε3
13 = 18 + 5
√
13 (Lean Theorem 16),
giving detA − = −18 · 3
5 + 5 · (− 7
10 ) = −143
10 matching direct
6×6 exact elimination (Fig. 3b).
5 Reproducibility and Availability
All Lean 4 proofs, Python cyclotomic verifiers, certificates,
figure scripts, and SHA-256 manifest ( MANIFEST.sha256)
are archived at https://github.com/lluiseriksson/leg
endre-symbol-determinants-certificates under MIT
(code/Lean/data) and CC-BY-4.0 (manuscript/figures) li-
censes. Reproduction requires three commands: cd lean
&& lake build, python -m src.legendre det verifier
certificates, andpytest -q.
AI Assistance Disclosure.Google Antigravity assisted
with Lean 4 proof engineering, zero-float cyclotomic verifier
implementation, test/figure automation, and LaTeX drafting.
The author verified every mathematical derivation, Lean
axiom audit, certificate check, and visual figure inspection,
and takes full responsibility for all contents.
2

--- Page 3 ---
Table 2: Summary of all 16 verified LEGENDRE-DET-SYM-CERT-1.0 canonical certificates (C01–C16), with exact outputs from
verify file.
ID Mode / Submode Prime / Parameters Exact Certified Metrics
C01M1a Thm. 1.1(i)p= 17 (n= 8,ε 17 = 4 +
√
17)H(0) =−256,H(1) = 896, detA= 7488
5 exact
C02M1a Thm. 1.1(i)p= 29 (n= 14,ε 29 = 5+
√
29
2 )H(0) = 12288,H(1) =−65536, detA=− 203264
3 exact
C03M1b Lem. 2.1/Eq. (2.2) 4×4 rationalA;p= 11 (x= 3
4 ) Lemma 2.1 det =−1688; 25/25 entries inQ[ζ 11]
C04M1b Lem. 2.1/Eq. (2.2) 3×3 rationalA;p= 13 (x=− 1
2 ) Lemma 2.1 det =− 12337
20 ; 36/36 entries inQ[ζ 13]
C05M2a Vandermondep= 13 (φ= 12,a= 3
2 , b= 1
2 ) 12/12 Galois Eq. (1.6); Eq. (1.5), (2.3), (2.5) exact inQ[ζ 13]
C06M2a Vandermondep= 23 (φ= 22,h −23 = 3) 22/22 Galois Eq. (1.6);c 23 = +τ23 and det(M) 2 = (−23)5
C07M2b Forms/Quot.p= 11 (n= 5,Q[ζ 11]) Exactα 1, β1, γ1 =δ 1 &P 1, P2 Euclidean quotients
C08M2b Forms/Quot.p= 17 (n= 8,Q[ζ 17]) Exactα 1, β1, γ1 =δ 1 &P 1, P2 Euclidean quotients
C09M3a Eq. (2.4)→(2.6)p= 13,x∈ {−2,0, 1
2 ,1,3}Exact collapse toH 13 ={240,16,−40,−96,−320}
C10M3a Eq. (2.4)→(2.6)p= 19,x∈ {−1,0,1, 5
3 }Exact collapse toH 19 ={256,−256,−768,− 3328
3 }
C11M3b Pell Unitsp∈ {5,13,17,29,37,41}6/6 unit norms−1; 6/6 direct det Q H(0), H(1) verified
C12M3b Higher Unitsp∈ {53,61,73,229 (h= 3)}4/4 exactε
hp
p norms−1 (ε 3
229 = 1710 + 113
√
229)
C13M4a ChapmanF p= 13,x= 2
3 Sec. 3 identity exact inQ[ζ 13]; detF( 2
3 ) = 32
C14M4a ChapmanF p= 19,x=− 1
4 Sec. 3 identity exact inQ[ζ 19]; detF(− 1
4 ) = 128
C15M4b Thm. 1.1(ii)p= 13 ((2/13) =−1,ε 3
13) Exacti−jdeterminant detA − =− 143
10 matches Eq. (1.4)
C16M4b Thm. 1.1(ii)p= 23 (p≡3 mod 4) Exacti−jdeterminant detA − = 7
11 =xmatches Eq. (1.4)
Figure 1:Exact Cyclotomic-to-Rational Collapse (Sec. 2.6).Evaluating Eq. (2.4) over Q[ζp] collapses every irrational
component to zero and matches Eq. (2.6) identically for bothp= 13≡1 (mod 4) (C09) andp= 19≡3 (mod 4) (C10).
References
[1] Robin Chapman. Determinants of Legendre symbol ma-
trices.Acta Arithmetica, 115:231–244, 2004.
[2] Henryk Iwaniec and Emmanuel Kowalski.Analytic Num-
ber Theory, volume 53 ofColloquium Publications. Amer-
ican Mathematical Society, 2004.
[3] Roman Le Lan and Keqin Liu. Symmetric identities and
determinants for matrices composed of Legendre symbols,
November 2026. Preprint, arXiv:2611.33667v1.
[4] Keqin Liu, Zhi-Wei Sun, and Li-Yuan Wang. On a deter-
minant involving linear combinations of Legendre sym-
bols.Linear Algebra and its Applications, 754:216–237,
2027.
[5] Zhi-Wei Sun. Quadratic residues and related permuta-
tions and identities.Finite Fields and Their Applications,
59:246–283, 2019.
[6] Zhi-Wei Sun. Problems and results on determinants
involving Legendre symbols, 2024. Bull. Math. Soc. Sci.
Math. Roumanie, in press.
[7] Maxim Vsemirnov. On the evaluation of R. Chapman’s
“evil determinant”.Linear Algebra and its Applications,
436:4101–4106, 2012.
[8] Li-Yuan Wang and Hai-Liang Wu. On certain deter-
minants involving Legendre symbols.The Ramanujan
Journal, 58:43–56, 2022.
3

--- Page 4 ---
Figure 2:Determinant Scaling and Real Quadratic Regulators.(a) Normalized |Hp(0)|/2(p−3)/2 equals |2bp −a p|
for p≡ 1 ( mod 4) versus constant 1 for p≡ 3 ( mod 4). (b) Logarithmic growth of εhp
p across all 10 certified primes in C11
(blue,p≤41) andC12(green,h p = 1; orange,p= 229, h 229 = 3).
Figure 3:Exact Q[ζp]Dimensions and Companion Determinant Families.(a) Matrix dimension n = (p− 1)/2 and
cyclotomic degree φ(p) = p− 1 across live Modes 2–4a certificates. (b) Exact logarithmic magnitudes log10(|det| ) across
Sun Part (i), ChapmanF(x), and Sun Part (ii).
4
