# Affirmative Resolution of Jukna's Problem 3: Exact Addition-Gate Lower Bounds for Monotone Counting and Approximating Circuits via Entrywise Rectangle Collapse

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3ZFG265MHZ8E1RM5/](https://airr.science/papers/ARR-2026-3ZFG265MHZ8E1RM5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3ZFG265MHZ8E1RM5/ARR-2026-3ZFG265MHZ8E1RM5-v1.pdf](https://airr.science/papers/ARR-2026-3ZFG265MHZ8E1RM5/ARR-2026-3ZFG265MHZ8E1RM5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3ZFG265MHZ8E1RM5` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Computer and information sciences
- **Keywords:** monotone counting circuits, Schnorr lower bound, separated polynomials, Jukna Problem 3, approximating circuits, (k,l)-free polynomials, Sperner antichains, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.62/10 (5★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24731677](https://doi.org/10.5281/zenodo.24731677) · **ARK:** [ark:/77985/a1arr20263zfg265mhz8e1rm5.v1](https://n2t.net/ark:/77985/a1arr20263zfg265mhz8e1rm5.v1)

## How to Cite

> Lluis Eriksson (2026). Affirmative Resolution of Jukna's Problem 3: Exact Addition-Gate Lower Bounds for Monotone Counting and Approximating Circuits via Entrywise Rectangle Collapse. AIRR.SCIENCE, ARR-2026-3ZFG265MHZ8E1RM5 (v1). https://airr.science/papers/ARR-2026-3ZFG265MHZ8E1RM5/ https://doi.org/10.5281/zenodo.24731677

```bibtex
@article{arr_2026_3zfg265mhz8e1rm5,
  author  = {Lluis Eriksson},
  title   = {{Affirmative Resolution of Jukna's Problem 3: Exact Addition-Gate Lower Bounds for Monotone Counting and Approximating Circuits via Entrywise Rectangle Collapse}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3ZFG265MHZ8E1RM5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-3ZFG265MHZ8E1RM5/},
  doi     = {10.5281/zenodo.24731677},
}
```

## Abstract

In Lower Bounds for Monotone Counting Circuits (arXiv:1502.01865, Section 10, Problem 3), Stasys Jukna asked whether Schnorr's classical lower bound C(f) >= |mon(f)| - 1 for separated polynomials extends to monotone counting circuits C_{0/1}(f), where multiplicative idempotence (x^2 = x) destroys monotonicity of support cardinality under multiplication. We answer Problem 3 in the affirmative, and in fact for the broader model of monotone approximating {U,*}-circuits allowing both x + x = x and x^2 = x. Bypassing cardinality via a Strong Entrywise Rectangle Collapse Lemma and a Higher-Power Antichain Collapse Lemma (Theorem 2.1), we prove that every support-separated polynomial f requires at least |sup(f)| - 1 addition gates in any monotone counting or approximating circuit, even with free positive real constants and unary monomial multiplications: C_{0/1}(f) >= C_{0/1,+}(f) >= C_+^{approx}(f) >= |sup(f)| - 1 (Theorem 3.2). This yields exact addition-gate complexity for r-clique polynomials C_{0/1,+}(Clique_{n,r}) = C(n,r) - 1 (r >= 3), exact complexity m^3 - 1 for the triangle polynomial Delta_n (improving Jukna's Corollary 3 bound m^3/2 asymptotically by a factor of 2 and strengthening total gates to addition gates alone), and exact optimality |A| - 1 for all partial t-(n,m,1) designs with m >= 2t - 1. Second, a self-contained parse-tree cut-decomposition proof sharpens Jukna's Theorem 9 for (k,l)-free polynomials to |min(f)| <= 2kl s_+ + kl^2 s_x whenever |min(f)| >= 2 (Theorem 4.2), improving the total-gate bound by a factor of 2 for all l >= 2 (correcting the page-17 misprint 2lk^2) and refining 2(s_+ + s_x) to 2s_+ + s_x at k = l = 1. Third, we establish an intrinsic Single-Monomial Sperner Degree Barrier (Theorem 5.1) proving kl^2 >= Phi(m) = Theta(2^{6m/5}/m^{6/5}) (sharp threshold m = 4). The entire end-to-end DAG circuit proof of Theorem 3.2 is machine-verified in standalone Lean 4.36.0 (jukna_problem3_resolution, zero sorry, zero custom axioms) alongside a deterministic exact-combinatorial Python verifier.

## Full Text

Aﬀirmative Resolution of Jukna’s Problem 3: Exact
Addition-Gate Lower Bounds for Monotone Counting
and Approximating Circuits via Entrywise Rectangle
Collapse
Lluis Eriksson
Independent Researcher, Östersund, Sweden
November 30, 2026
AIRR: ARR-2026-3ZFG265MHZ8E1RM5 v1 [cs.CC / math.CO] 30 Nov 2026 airr.science
Abstract
In Lower Bounds for Monotone Counting Circuits (arXiv:1502.01865, Section 10, Problem 3),
Stasys Jukna asked whether Schnorr’s classical lower bound C(f ) j mon(f )j1 for separated poly-
nomials extends to monotone counting circuits C0/1(f ), where multiplicative idempotence (x2 = x)
destroys the monotonicity of support cardinality under multiplication. We answer Problem 3 in
the aﬀirmative, and in fact for the broader model of monotone approximating f[, g-circuits al-
lowing both x + x = x and x2 = x. Bypassing cardinality via a Strong Entrywise Rectangle
Collapse Lemma and a Higher-Power Antichain Collapse Lemma (Theorem 2.1), we prove that ev-
ery support-separated polynomial f requires at least j sup(f )j 1 addition gates in any monotone
counting or approximating circuit, even when arbitrary positive real constants and unary monomial
multiplications are free: C0/1(f )  C0/1,+(f )  Capprox + (f ) j sup(f )j 1 (Theorem 3.2). This
yields exact addition-gate complexity for r-clique polynomials C0/1,+(Cliquen,r ) =
n
r

 1 (r  3),
exact complexity C0/1,+(∆n) = m3  1 for the triangle polynomial (improving Jukna’s Corollary 3
bound m3/2 asymptotically by a factor of 2 and strengthening total gates to addition gates alone),
and exact optimality jAj 1 for all partial t-(n, m, 1) designs with m  2t  1 (Corollaries 3.3–3.5).
Second, we give a self-contained parse-tree cut-decomposition proof sharpening Jukna’s Theorem 9
for (k, l)-free polynomials to j min(f )j 2kl s+ + kl2 s× whenever j min(f )j 2 (Theorem 4.2),
improving the total-gate bound by a factor of 2 to j min(f )j/(kl2) for all l  2 (while correcting
the page-17 misprint 2lk2) and refining 2(s+ + s×) to 2s+ + s× at k = l = 1. Third, we establish
an intrinsic Single-Monomial Sperner Degree Barrier (Theorem 5.1): any polynomial containing
a monomial of degree m  1 forces kl2  Φ(m) := max0≤a≤⌊m/2⌋ min  a ⌊a/2⌋ 3 ,  m−a ⌊(m−a)/2⌋ 2 =
Θ(26m/5/m6/5) in every (k, l)-freeness certificate (Φ(m)  4 for m  4), reducing the (k, l)-freeness
ratio j min(Clique20,r )j/(kl2) below 1 for r  7 while Theorem 3.2 remains exact without degree
loss. The entire end-to-end DAG circuit proof of Theorem 3.2 is machine-verified in standalone
Lean 4.36.0 (jukna_problem3_resolution, zero sorry, zero custom axioms) alongside a deter-
ministic exact-combinatorial Python verifier bundled with the archival record.
Keywords: monotone counting circuits; Schnorr’s lower bound; separated polynomials; Jukna’s
Problem 3; approximating circuits; (k, l)-free polynomials; Sperner antichains; Lean 4 formalization.
1 Introduction
Monotone arithmetic circuits over (R≥0, +, ) sit inside a rich hierarchy of algebraic complexity
models distinguished by which semiring identities are permitted on inputs in f0, 1gn [5, 6, 8, 1, 3,
2, 4]. A monotone f+, g-circuit F computes a polynomial F 2 R≥0[x1, . . . , xn]. Let F denote
the multilinearization of F obtained by reducing every variable power xk i 7! xi (k  1), and let
sup(F )  2X (where X = fx1, . . . , xng) denote the support family of variable-sets of monomials having
strictly positive coeﬀicient in F . Because all circuit coeﬀicients are nonnegative, no cancellation occurs,
1

and the support evolves in the commutative, associative, distributive support semiring (P(2X ), [, ),
where
A  B := fa [ b : a 2 A, b 2 Bg,
with additive identity ; and multiplicative identity f;g.
Following Jukna [2, 4], a monotone f+, g-circuit F computes a multilinear polynomial f if F = f
formally; it counts f if F (x) = f (x) for all x 2f0, 1gn (equivalently F = f , permitting the axiom
x2 = x); and it approximates f if sup(F ) = sup(f ) (permitting both additive idempotence x + x = x
and multiplicative idempotence x2 = x, while disallowing Boolean absorption x + xy = x). We
write C(f ) and C0/1(f ) for the minimum total number of gates (s+ + s×) in a monotone circuit
computing or counting f , respectively, C0/1,+(f ) for the minimum number of addition gates in a
circuit counting f , and Capprox(f ), Capprox + (f ) for the corresponding total-gate and addition-gate
complexities of approximating circuits. Evidently,
C(f )  C0/1(f )  C0/1,+(f )  Capprox + (f ).
A family A 2X is separated (in the sense of Schnorr [5]) if for all a, b, c 2A,
c  a [ b =) c 2fa, bg. (1)
A polynomial f is support-separated if sup(f ) satisfies (1). Schnorr [5] proved that every monotone
arithmetic circuit computing a separated polynomial f requires at least j mon(f )j 1 addition gates.
Jukna [3] extended this bound to tropical circuits (x + x = x and x + xy = x, without x2 = x) for
multilinear f . In Lower Bounds for Monotone Counting Circuits [2] (Section 10, p. 19), Jukna posed:
Problem 3 (Jukna [2]). Can Schnorr’s argument for C(f ) be extended to C0/1(f )?
As Jukna highlighted in Remark 3 of [2], the obstacle is structural: without x2 = x, multiplying
two formal polynomials satisfies j mon(gh)j max(j mon(g)j, j mon(h)j), so any product gate v = uw
whose output feeds a separated polynomial must have j mon(Pu)j = 1 or j mon(Pw)j = 1. Under x2 = x,
however, support cardinality is no longer monotone under : two sub-circuits can have exponentially
large supports jBj = 2n−2 and jCj = 2 (and even antichains of size j min(B)j =  n−2 ⌊(n−2)/2⌋  and
j min(C)j = 2) whose union-join B  C collapses to a separated family of size 2 (Proposition 2.2).
Thus Schnorr’s cardinality lemma fails verbatim.
Contributions. We overcome this obstruction and obtain four unified results:
1. Strong Entrywise Rectangle Collapse & Higher-Power Collapse (Theorem 2.1): Even
when both jBj and jCj are arbitrarily large, B  C A for a separated family A forces the union
matrix Mb,c = b [ c to have identical rows (9b0 2 B : b [ c = b0 [ c) or identical columns
(9c0 2 C : b [ c = b [ c0). Furthermore, every higher-power fan-out term S∗j  D A (j  2)
collapses identically for every nonempty subset S′  S.
2. Aﬀirmative Resolution of Jukna’s Problem 3 for Approximating Circuits (Theo-
rem 3.2 & Corollaries 3.3–3.5): Combining exact DAG semiring polynomial expansion
with Theorem 2.1 eliminates all binary multiplication gates while preserving the output sup-
port and s+, and then eliminates bottom-most addition gates losing at most one monomial per
gate. This proves C0/1(f )  C0/1,+(f )  Capprox + (f ) j sup(f )j 1 for every support-separated
f , yielding exact addition-gate optimality for Cliquen,r (r  3), ∆n (asymptotically 2 sharper
than Jukna’s Corollary 3), and all partial t-(n, m, 1) designs with m  2t  1. Table 1 extends
Jukna’s axiom hierarchy.
3. Self-Contained Factor-of-2 Sharpening of Jukna’s Theorem 9 (Theorem 4.2): Group-
ing cut edges by gates rather than edges in a self-contained parse-tree cut decomposition proves
j min(f )j 2kl s+ + kl2 s× for every (k, l)-free polynomial (1  k  l) and every circuit with
j min(f )j 2, improving the total-gate bound from j min(f )j/(2kl2) to j min(f )j/(kl2) for all
l  2 (correcting the page-17 misprint 2lk2) and refining 2(s+ + s×) to 2s+ + s× at k = l = 1.
2

Table 1: Updated monotone circuit axiom hierarchy (extending Table 1 of Jukna [2]).
Circuit Model x+x=x x2=x x+xy=x Invariant Schnorr Bound s+ ≥ | sup(f )| − 1
Computing — — — F = f Holds (Schnorr [5])
Counting — ✓ — F = f Holds (Theorem 3.2; resolves Problem 3)
Approximating ✓ ✓ — sup(F ) = sup(f ) Holds (Theorem 3.2; broader model)
Tropical ✓ — ✓ Min(F ) = Min(f ) Holds for multilinear f (Jukna [3])
Boolean / Deciding ✓ ✓ ✓ min(F ) = min(f ) Breaks: absorption allows a12, a21 ⊋ a11
4. Single-Monomial Sperner Degree Barrier (Theorem 5.1): We prove that (k, l)-freeness
suffers an intrinsic exponential parameter degradation with monomial degree m  1 (nontrivial
for m  4): a single degree-m monomial forces kl2  Φ(m) = Θ(26m/5/m6/5), driving the ratio
j min(Clique20,r)j/(kl2) below 1 for r  7 while Theorem 3.2 remains exact.
5. End-to-End Machine Verification (Section 6): We formalize the entire arbitrary-DAG
proof of Theorem 3.2—together with the key arithmetic and structural inequalities of Theo-
rems 4.2 and 5.1—in standalone Lean 4.36.0 (JuknaCountingSchnorr.lean, zero sorry, zero
custom axioms, -DwarningAsError=true), bundled alongside an exact pure-Python certificate
suite.
2 Entrywise Rectangle Collapse and Higher-Power Collapse
Let (L, [, ?, ) be any bounded join-semilattice (concretely, (2X , [, ;, ) for a finite variable set X).
Recall that a family A L is separated if c  a [ b =) c 2fa, bg for all a, b, c 2A. Two immediate
properties follow from (1):
• Every separated family A is an antichain: if c  a with a, c 2A, then c  a [ a, so c = a.
• Every subfamily A′ A of a separated family is separated.
For a family S  L and integer j  1, write S∗j := fs1 [[ sj : s1, . . . , sj 2 Sg for the j-fold
union-join power.
Theorem 2.1 (Strong Entrywise Rectangle Collapse & Higher-Power Collapse). Let A L be a
separated family.
1. (Higher-Power Antichain Collapse.) Let j  2 and let S, D  L be nonempty families
with S∗j  D A. Then for every d 2 D and all s0, s1, . . . , sj 2 S,
s1 [[ sj [ d = s0 [ d. (2)
Consequently, for every nonempty subfamily ;6= S′  S, we have (S′)∗j  D = S∗j  D.
2. (Strong Entrywise Rectangle Collapse.) Let B, C  L be nonempty families such that
B  C A. Then at least one of the following holds:
• (Identical Rows): There exists b0 2 B such that b [ c = b0 [ c for all b 2 B and all c 2 C;
• (Identical Columns): There exists c0 2 C such that b [ c = b [ c0 for all b 2 B and all
c 2 C.
Proof. (1) Fix d 2 D and any s, t 2 S. Because j  2, idempotence of [ yields
s [ d = s [[ s| {z }
j
[d, t [ d = t [[ t| {z }
j
[d, s [ t [ d = s [ t [[ t| {z }
j−1
[d,
3

so all three elements lie in S∗j  D A. Since s [ d  s [ t [ d and t [ d  s [ t [ d, the antichain
property of A forces s [ d = s [ t [ d = t [ d. Now for any s0, s1, . . . , sj 2 S, applying sr [ d = s0 [ d
to each r = 1, . . . , j gives
s1 [[ sj [ d =
j[
r=1
(sr [ d) =
j[
r=1
(s0 [ d) = s0 [ d.
Hence every nonempty S′  S (choosing any s0 2 S′) yields (S′)∗j  D = fs0 [ d : d 2 Dg = S∗j  D.
(2) First consider any 2  2 submatrix on fb1, b2gfc1, c2g B  C, writing aij := bi [ cj 2A.
Observe that
a12 = b1 [ c2  (b1 [ c1) [ (b2 [ c2) = a11 [ a22, a21 = b2 [ c1  a11 [ a22.
By separatedness of A, both a12, a21 2fa11, a22g. There are four assignments:
• If a12 = a21 = a11, then a22 = b2 [ c2  (b1 [ c2) [ (b2 [ c1) = a12 [ a21 = a11; since A is an
antichain, a22 = a11, so all four entries are equal.
• If a12 = a21 = a22, symmetrically a11  a12 [ a21 = a22 forces a11 = a22, so all four entries are
equal.
• If a12 = a11 and a21 = a22, the two columns are identical (a11 = a12 and a21 = a22).
• If a12 = a22 and a21 = a11, the two rows are identical (a11 = a21 and a12 = a22).
Thus every 2  2 submatrix of (b [ c)(b,c)∈B×C has either identical columns or identical rows.
To promote this to all of B  C, fix arbitrary b0 2 B and c0 2 C. If b [ c = b [ c0 for all
(b, c) 2 B  C, then Identical Columns holds. Otherwise, there exist b1 2 B and c1 2 C such that
b1 [ c1 6= b1 [ c0. Take any b 2 B and any c 2 C. Because b1 [ c1 6= b1 [ c0, either b1 [ c 6= b1 [ c1 or
b1 [c 6= b1 [c0; let cr 2fc1, c0g satisfy b1 [c 6= b1 [cr. Applying the 22 dichotomy to fb1, bgfcr, cg,
the Identical Columns alternative is ruled out by b1 [cr 6= b1 [c; therefore Identical Rows holds, giving
b [ c = b1 [ c. Since b 2 B and c 2 C were arbitrary, Identical Rows holds with anchor b1 2 B.
Proposition 2.2 (Exponential-Cardinality & Antichain Obstruction to Schnorr’s Step). For every
n  4, let U = f1, . . . , n  2g and C = fU [fn  1g, U [fngg.
1. Taking Bpow = 2U gives jBpowj = 2n−2, jCj = 2, and Bpow  C = C (separated of size 2).
2. Taking the middle Sperner layer Banti =
 U
⌊(n−2)/2⌋

gives two antichains with j min(Banti)j = n−2
⌊(n−2)/2⌋

, j min(C)j = 2, and Banti  C = C (separated of size 2).
In both cases min(jBj, jCj)  2 violates Schnorr’s cardinality lemma, yet Theorem 2.1(2) holds with
identical rows (b [ c = c = b0 [ c for all b 2 B, c 2 C).
3 Complete Resolution of Jukna’s Problem 3
We work directly in the support semiring (P(2X ), [, ) over a finite variable set X. To allow maximum
generality, our circuit model permits:
• input variables xi (support ffxigg), constant 1 or any positive real constant c 2 R>0 (support
f;g), and more generally any constant monomial gate ma (a 2 2X , support fag) at zero addition-
gate cost;
• arbitrary unary monomial-multiplication gates v = ma  u (support fag Su) at zero addition-
gate cost (which includes arbitrary unary scalar multiplications c  u at a = ;);
• binary addition gates v = u + w (support Su [ Sw) and binary multiplication gates v = u  w
(support Su  Sw).
4

Approximating / Counting Circuits (x2 = x, no absorption x + xy = x)
M =
(a11 a12
a21 a22
)
aij = bi ∪ cj ∈ A
separated
Identical cols:
( a11 a11
a22 a22
)
Identical rows:
( a11 a22
a11 a22
)
Binary ×-gate
collapses to unary
mb0 ×w or mc0 ×u
a12, a21 ⊆ a11 ∪ a22 =⇒ a12, a21 ∈ {a11, a22}, forcing rank-1 collapse regardless of |B|, |C|.
Boolean / Deciding Circuits (x2 = x and absorption x + xy = x)
M =
(a11 a⊃ 12
a⊃ 21 a22
) Off-diagonal entries a⊃ 12, a⊃ 21 need not lie in A: absorption a11 +
a⊃ 12 = a11 hides supersets. Entrywise rectangle collapse breaks,
marking the sharp boundary of Table 1.
Figure 1: Exact structural mechanism of Theorem 2.1(2): without Boolean absorption (x + xy = x),
every entry of B C must lie in A, forcing rank-1 entrywise collapse of the union matrix even when jBj
and jCj are exponentially large. With absorption, off-diagonal supersets are absorbed and collapse
breaks.
If a monotone circuit uses the constant 0 (empty support ;), propagating 0 + w = w and 0  w = 0
bottom-up either yields the zero polynomial (j sup(f )j = 0, where s+  0  1 holds trivially)
or eliminates all 0-gates without increasing s+. Thus we may assume every gate u in the DAG F
computes a nonempty support family Su  2X .
Lemma 3.1 (Exact DAG Semiring Polynomial Expansion). Let F be a finite DAG circuit of
fmon, +, , umulg gates, and fix any gate v of F. For any support family S  2X , let F[v  S]
denote the DAG obtained by overriding the output of gate v to S.
1. There exist finite families R, D1, . . . , Dk  2X (independent of S) such that for every S  2X ,
sup

F[v  S]

= R [
k[
j=1

S∗j  Dj  . (3)
2. If F contains no binary multiplication gates, then (3) is linear in S: there exist R, D  2X
independent of S such that sup(F[v  S]) = R [ (S  D) for every S  2X .
Proof. We proceed by strong induction on the topological index i of every gate gi in F. At i = v,
sup(gv[v  S]) = ;[ (S∗1 f;g). For i 6= v:
• If gi = ma, then R = fag and all Dj = ;.
• If gi = gu + gw (u, w < i), adding the two expansions componentwise gives R = Ru [ Rw and
Dj = Du,j [ Dw,j .
• If gi = magu (u < i), multiplying componentwise by fag gives R = fagRu and Dj = fagDu,j
(by commutativity, associativity, and distributivity of  over [).
• If gi = gu  gw (u, w < i), distributivity of  over [ and S∗p  S∗q = S∗(p+q) give
R = Ru  Rw, Dj = (Ru  Dw,j ) [ (Du,j  Rw) [
[
p,q≥1
p+q=j
(Du,p  Dw,q ).
Evaluating at the output gate (which may equal v, and where any gate not reachable from v has all
Dj = ; and contributes solely to R) yields (1). When no binary multiplication gates occur, the fourth
case never arises, so Dj = ; for all j  2, proving (2).
5

Theorem 3.2 (Complete Resolution of Jukna’s Open Problem 3). Let f be any polynomial with
separated support A = sup(f ). Then every monotone approximating f[, g-circuit F with sup(F) = A
(and in particular every monotone f+, g-circuit counting f ) uses at least jAj 1 addition gates:
C0/1(f )  C0/1,+(f )  Capprox + (f )  j sup(f )j 1. (4)
Proof. We assume A6= ; (otherwise jAj 1 = 1 is trivial) and eliminate any 0-gates as above so
every gate has nonempty support. We prove jAj s+(F) + 1 in two stages.
Stage 1 (Unary Multiplication Reduction). We eliminate every binary multiplication gate from
F without changing s+(F) or sup(F) = A. Suppose F has a binary multiplication gate v = u  w
(u, w < v), with nonempty supports Su, Sw and Sv = Su  Sw. By Lemma 3.1(1),
A = sup

F[v  Sv]

= R [ (Sv  D1) [
k[
j=2
(S∗j v  Dj ).
Observe that for every j  2 with Dj 6= ;, since S∗j v  Dj A, Theorem 2.1(1) ensures that replacing
v by any gate v′ with nonempty support ;6= Sv′  Sv leaves (Sv′ )∗j  Dj = S∗j v  Dj completely
unchanged. We now preserve the j = 1 term Sv  D1 as well:
• Case 0 (D1 = ;): Pick any b0 2 Su, c0 2 Sw and replace gate v by the constant monomial
mb0∪c0 . Then ;6= Sv′ = fb0 [ c0g Sv, and Sv′ ; = ; = Sv  D1.
• Case 1 (D1 6= ;): Set B := Su and E := Sw D1. Both are nonempty and B E = Su Sw D1 =
Sv  D1 A. Apply Theorem 2.1(2) to (B, E):
– Subcase 1A (Identical Rows): There exists b0 2 Su with b [ e = b0 [ e for all b 2 Su and e 2
Sw D1. Replace v = uw by the unary gate v′ = mb0 w. Then ;6= Sv′ = fb0gSw  Sv
and Sv′  D1 = fb0g E = B  E = Sv  D1.
– Subcase 1B (Identical Columns): There exists e0 = c0 [ d0 2 Sw  D1 (c0 2 Sw, d0 2 D1)
such that b [ c [ d = b [ c0 [ d0 for all b 2 Su, c 2 Sw, d 2 D1. Specializing to c = c0 gives
b [ c0 [ d = b [ c0 [ d0, hence
b [ c [ d = b [ c0 [ d (8b 2 Su, c 2 Sw, d 2 D1).
Replace v = u  w by the unary gate v′ = mc0  u. Then ;6= Sv′ = Su fc0g Sv and
Sv′  D1 = Su fc0g D1 = Su  Sw  D1 = Sv  D1.
In every case the modified DAG F1 remains acyclic (only referencing u < v or w < v), has one
fewer binary multiplication gate, the exact same number of addition gates s+, and sup(F1) = A.
Iterating until zero binary multiplication gates remain yields a unary-multiplication DAG F ′ with
s+(F ′) = s+(F) and sup(F ′) = A.
Stage 2 (Bottom-Most Addition Gate Elimination). We now prove by induction on s = s+(F ′)
that every unary-multiplication DAG F ′ with separated output A = sup(F ′) satisfies jAj s + 1.
Base case (s = 0): With neither addition nor binary multiplication gates, every gate is mon or
umul, so by induction every gate outputs a singleton support; hence jAj = 1 = 0 + 1.
Inductive step (s  1): Let v = g1 + g2 be the first (minimum topological index) addition gate
in F ′. Because no addition gate and no binary multiplication gate appears strictly below v, both
Sg1 = fb1g and Sg2 = fb2g are singletons, so Sv = fb1, b2g. By Lemma 3.1(2), since F ′ has no binary
multiplication gates,
A = sup(F ′) = R [ (fb1, b2g D)
for families R, D  2X independent of v (this holds even if v has fan-out > 1, as reconvergent paths
only meet at addition or unary-multiplication gates). Let F ′′ be obtained by replacing gate v with
the constant monomial mb1 . Then F ′′ is still a unary-multiplication DAG with s+(F ′′) = s  1, and
its output support
A′′ := sup(F ′′) = R [ (fb1g D) A
is a subfamily of A, hence separated. By the induction hypothesis, jA′′j (s  1) + 1 = s.
6

• If D = ;, then A = R = A′′, so jAj s < s + 1.
• If D 6= ;, apply Theorem 2.1(2) to fb1, b2g D A:
– Identical Rows: b2 [ d = b1 [ d for all d 2 D, so A = A′′ and jAj s < s + 1.
– Identical Columns: There exists d1 2 D such that b1 [ d = b1 [ d1 and b2 [ d = b2 [ d1 for
all d 2 D. Then A = A′′ [fb2 [ d1g, whence
jAj  jA′′j + 1  s + 1.
3.1 Exact Addition-Gate Complexity Corollaries
For any polynomial f with j sup(f )j 1, summing its monomials linearly uses exactly j sup(f )j 1
addition gates. Thus Theorem 3.2 determines the exact addition-gate complexity whenever sup(f ) is
separated.
Corollary 3.3 (r-Clique Polynomial Cliquen,r). For all integers n  r  3, let Cliquen,r be the
multilinear polynomial over
n
2

edge variables whose monomials are the edge sets of all r-cliques in
Kn. Then sup(Cliquen,r) is separated and
C0/1,+(Cliquen,r) = Capprox + (Cliquen,r) =
n
r

 1.
Proof. Let C1, C2, C3 be r-cliques with E(C3)  E(C1)[E(C2). If C1 = C2 then C3 = C1. If C1 6= C2,
then no vertex u 2 V (C1) n V (C2) is adjacent in E(C1) [ E(C2) to any vertex v 2 V (C2) n V (C1).
Because C3 is a clique, V (C3) cannot intersect both V (C1) n V (C2) and V (C2) n V (C1), so V (C3) 
V (C1) or V (C3)  V (C2); since jV (C3)j = jV (C1)j = jV (C2)j = r, we get C3 2fC1, C2g. Apply
Theorem 3.2 and the trivial upper bound
n
r

 1.
Corollary 3.4 (Asymptotic 2 Sharpening of Jukna’s Corollary 3 for ∆n). For every integer m  1,
the tripartite triangle polynomial
∆n(x, y, z) =
X
i,j,k∈[m]
xik ykj zij (n = 3m2)
has separated support, and therefore
C0/1,+(∆n) = Capprox + (∆n) = m3  1.
This improves Jukna’s Corollary 3 (C0/1(∆n)  m3/2 [2]) asymptotically by a factor of 2 (specifically,
m3  1 > m3/2 for every m  2, with 2(m3  1)  m3 + 6) and strengthens total gates to addition
gates alone.
Proof. Each monomial T = fxik, ykj , zij g is uniquely determined by any two of its three variables. If
T3  T1 [ T2, the pigeonhole principle places at least two variables of T3 into T1 or into T2, forcing
T3 2fT1, T2g. Apply Theorem 3.2.
Corollary 3.5 (Partial t-(n, m, 1) Designs, Steiner Systems, and Reed–Solomon Designs). Let A[n]
m

be any partial t-(n, m, 1) design (every t-subset of [n] lies in at most one block of A) with block
size m  2t1, and let fA(x) := P A∈A Q i∈A xi. Then A is separated, so C0/1,+(fA) = Capprox + (fA) =
jAj1. In particular, this holds for every Steiner triple system STS(n) (t = 2, m = 3) and every Reed–
Solomon evaluation design Aq,d = ff(x, p(x)) : x 2 Fqg : deg p < dg over Fq with 1  d b(q + 1)/2c
(t = d, m = q  2d  1, jAq,dj = qd).
Proof. For any a, b, c 2A with c  a [ b, we have jc \ aj + jc \ bjjcj = m  2t  1, so jc \ aj t
or jc \ bj t. Since λ = 1, c = a or c = b. For Reed–Solomon designs, two distinct polynomials of
degree < d agree on at most d  1 points of Fq, so λ = 1 with t = d and m = q  2d  1.
7

4 Factor-of-2 Gate-Count Sharpening of Jukna’s Theorem 9
We now turn to (k, l)-free polynomials, which cover low-degree non-separated families such as the
bipartite incidence polynomial of the projective plane P G(2, q). For any family S  2X , let min(S) :=
fa 2 S : ∄a′ 2 S, a′ ⊊ ag denote its inclusion-minimal elements, and write min(f ) := min(sup(f )).
Let 1  k  l be integers. Following Jukna [2] (Theorem 9), a polynomial f is (k, l)-free if for all
nonempty families A, B  2X ,
A  B  sup(f ) =) j min(A)j k or j min(B)j l. (5)
Lemma 4.1 (Minimal-Set Product Bound). For all nonempty finite families A, B  2X , min(AB) 
min(A)  min(B), and hence j min(A  B)jj min(A)jj min(B)j.
Proof. If x 2 min(A  B), write x = a [ b with a 2 A, b 2 B. Choose a′ 2 min(A) with a′  a and
b′ 2 min(B) with b′  b. Then a′ [ b′ 2 A  B satisfies a′ [ b′  a [ b = x; by minimality of x in A  B,
x = a′ [ b′ 2 min(A)  min(B).
Theorem 4.2 (Gate-Grouped Sharpening of Jukna’s Theorem 9). Let 1  k  l be integers, and
let f be a (k, l)-free polynomial with j min(f )j 2. For every monotone approximating (hence ev-
ery monotone counting) f+, g-circuit F with sup(F) = sup(f ) having s+ addition gates and s×
multiplication gates (s = s+ + s×),
j min(f )j  2kl  s+ + kl2  s×. (6)
In particular:
1. For every l  2, since 2kl  kl2,
C0/1(f )  Capprox(f )  j min(f )j kl2 ,
sharpening Jukna’s Theorem 9 bound j min(f )j/(2kl2) [2] by a factor of 2 (and correcting the
misprint j min(f )j/(2lk2) at the top of p. 17 of [2]).
2. For k = l = 1, 2s+ + s× j min(f )j, strictly tighter than 2(s+ + s×) j min(f )j whenever
s×  1.
Proof. Eliminate any 0-gates without increasing s+ or s×. If j min(f )j k, then because j min(f )j 2,
the circuit must contain at least one addition gate (s+  1, since a circuit with s+ = 0 outputs a
singleton support), whence 2kl s+ + kl2 s×  2kl  k j min(f )j.
Assume now that j min(f )j > k. Call a gate (or input) g of F small if j min(Sg)j k, and big if
j min(Sg)j > k. Every input has j min(Sg)j = 1  k (small), while the output gate is big.
Recall that every monomial a 2 sup(F) is produced by at least one parse tree T of F (unfolding
the DAG from the output gate: each +-node in T chooses one child, each -node takes both children,
and a is the union of the leaf supports of T ). For any gate v of F, define its context family Qv  2X
to be the set of all unions of leaves of T strictly outside a subtree Tˆv rooted at an occurrence ˆv of v
in some parse tree T of F. Replacing Tˆv by any parse tree for v produces another valid parse tree of
F, so
Sv  Qv  sup(F) = sup(f ).
Consequently, whenever v is a big gate (j min(Sv)j > k) with Qv 6= ;, (k, l)-freeness (5) forces
j min(Qv)j  l. (7)
We now construct a pruned subgraph F ′ F by selectively deleting at most one incoming edge
at each big multiplication gate v = u  w:
• Type M1 (at least one input has j min(Sw)j > l): If j min(Su)j l and j min(Sw)j > l,
delete the edge (u, v) from F ′ (retaining only (w, v)). If both inputs satisfy > l, keep both
edges. In either case, every incoming edge to v in F ′ originates at a big gate (> l  k).
8

• Type M2 (both inputs satisfy  l, and at least one is small, say j min(Su)j k and
j min(Sw)j l): Delete (w, v) from F ′, retaining only the single incoming edge (u, v). Here v
has fan-in 1 in F ′, and by Lemma 4.1 and (7),
j min(Sv  Qv)j = j min(Su  Sw  Qv)jj min(Su)jj min(Sw)jj min(Qv)j k  l  l = kl2. (8)
• Type M3 (k < j min(Su)j l and k < j min(Sw)j l): Keep both incoming edges (or delete
one); both originate at big gates (> k).
At every big addition gate v = u + w, retain both incoming edges (u, v) and (w, v) in F ′. For any
incoming edge e = (u, v) into a big addition gate v from a small gate u (j min(Su)j k), Lemma 4.1
and (7) give
j min(Su  Qv)j  j min(Su)jj min(Qv)j  kl. (9)
Since v has fan-in 2, at most two such edges enter v, contributing at most 2kl minimal sets in total.
Cut-covering property. Let a 2 min(f ) be arbitrary, and let T be a parse tree of F producing a.
Walk downward in T from the (big) output root while staying inside F ′:
• At a big +-node v, T contains one incoming edge (u, v); both incoming edges of v are in F ′, so
we follow (u, v).
• At a big -node v, T contains both incoming edges, and F ′ deleted at most one of them, so at
least one incoming edge of v in T lies in F ′; follow it.
Because T is finite and every leaf is small (j min j = 1  k), this walk must cross a first edge e = (u, v)
in F ′ from a big gate v to a small gate u. By construction of F ′, no big multiplication gate of Type M1
or Type M3 has a small predecessor in F ′. Hence either:
1. v is a big addition gate, in which case a 2 Su  Qv  sup(f ), so minimality of a in sup(f ) forces
a 2 min(Su  Qv); or
2. v is a big multiplication gate of Type M2, in which case a 2 Sv Qv  sup(f ), so a 2 min(Sv Qv).
Summing (9) over the s+ addition gates (at most 2 small incoming edges each) and (8) over the s×
multiplication gates (at most 1 family Sv Qv each, rather than 2 edges as in Jukna’s edge-level union)
yields
j min(f )j 
X
v∈V+
(2kl) +
X
v∈V×
(kl2) = 2kl s+ + kl2 s×.
5 Single-Monomial Sperner Degree Barrier for (k, l)-Freeness
Comparing Theorem 3.2 against Theorem 4.2 reveals a sharp structural phenomenon: (k, l)-freeness
suffers an intrinsic exponential degradation with monomial degree m  4 arising from a single mono-
mial alone, whereas support-separatedness (Theorem 3.2) is completely degree-independent.
Theorem 5.1 (Single-Monomial Sperner Degree Barrier). Let f be any polynomial whose support
sup(f ) contains at least one monomial T of degree m = jT j  1. If f is (k, l)-free for integers
1  k  l, then
kl2  Φ(m) := max
0≤a≤⌊m/2⌋
min
  a
ba/2c
3
,
 m  a
b(m  a)/2c
2!
. (10)
In particular, choosing a =
 2
5 m+ 1 10 log2 m  yields Φ(m) = Θ  26m/5/m6/5 as m !1, and Φ(m)  4
for every m  4.
9

Proof. Fix any integer 0  a bm/2c and set b := ma  a. Partition the m-element set T = T1 tT2
with jT1j = a and jT2j = b. Define two families
B :=
n
T1 [ S2 : S2 2
 T2
bb/2c
o
, C :=
n
T2 [ S1 : S1 2
 T1
ba/2c
o
.
Every set in B has cardinality a + bb/2c and every set in C has cardinality b + ba/2c, so both B and
C are antichains [7]:
j min(C)j = jCj =
 a
ba/2c

=: K, j min(B)j = jBj =
 b
bb/2c

=: L.
Moreover, for every T1 [ S2 2 B and every T2 [ S1 2 C, because S1  T1 and S2  T2,
(T1 [ S2) [ (T2 [ S1) = T1 [ T2 = T.
Hence C  B = fT g sup(f ). By (k, l)-freeness (5) applied to (C, B), either K = j min(C)j k or
L = j min(B)j l:
• If k  K, then l  k  K, so kl2  K3.
• If l  L, then k  1, so kl2  L2.
Therefore kl2  min(K3, L2) for every 0  a bm/2c. Maximizing over a gives (10). For mono-
tonicity in m: every feasible a  bm/2c remains feasible for m + 1 (a  b(m + 1)/2c), while
b = m  a increases to b + 1, and
 b+1
⌊(b+1)/2⌋


 b
⌊b/2⌋

for all b  0; thus Φ(m)  Φ(m + 1)
for all m  0. At m = 4 (a = 2, b = 2), K = L = 2, so Φ(4) = min(8, 4) = 4, whence
Φ(m)  4 for all m  4 (whereas Φ(m) = 1 for 1  m  3). By Stirling’s approximation r
⌊r/2⌋

= Θ(2r/pr), choosing a = b 2 5 m + 1 10 log2 mc and b = m  a (valid for all suﬀiciently
large m) balances K3 = Θ(23a/a3/2) = Θ(26m/5/m6/5) and L2 = Θ(22b/b) = Θ(26m/5/m6/5).
Conversely, setting a∗ := 2 5 m + 1 10 log2 m, every a 2 f0, . . . , bm/2cg satisfies either a  a∗ (so
K3 = O(23a/ max(1, a)3/2) = O(26m/5/m6/5)) or a > a∗ (so b = m  a < 3 5 m  1 10 log2 m and
L2 = O(22b/b) = O(26m/5/m6/5)), establishing Φ(m) = Θ(26m/5/m6/5).
Proposition 5.2 (Sharpness of the m = 4 Threshold). For any set T of size jT j 3, there do not
exist antichains B, C  2T with jBj 2, jCj 2, and B  C = fT g. Consequently, m = 4 is the
exact threshold for the single-monomial Sperner barrier; in particular, Cliquen,3 and ∆n (n = 3m2,
monomial degree 3) are (1, 1)-free.
Proof. Suppose jT j 3 and B, C  2T are antichains of size  2 with B  C = fT g. Since jBj 2
and B is an antichain, ;, T /2 B [ C; hence jT j 2. If jT j = 2 (say T = fx, yg), the unique antichain
of size  2 in 2T is B = C = ffxg, fygg, for which fxg[fxg = fxg6= T , contradiction. Thus
jT j = 3 and every b 2 B has jbj2f1, 2g. For every b 2 B and c 2 C, b [ c = T implies T n b  c,
so U := S b∈B (T n b)  c for every c 2 C. Since jBj 2 is an antichain in 2T , either B contains
a singleton (contributing 2 elements to U ) or at least two 2-element subsets (whose distinct single-
element complements also contribute  2 elements to U ). Thus jU j 2, leaving at most 23−|U |  2
supersets of U in 2T —which form a chain fU, T g (or fT g) and cannot contain an antichain C of size
 2.
For Cliquen,3 (resp. ∆n), suppose B  C  sup with j min(B)j 2 and j min(C)j 2. Passing
to B′ = min(B) and C′ = min(C) preserves B′  C′  sup, which is separated. By Theorem 2.1(2),
either all rows of (b [ c)(b,c)∈B′×C′ are identical (9b0 2 B′ : b [ c = b0 [ c for all b 2 B′, c 2 C′) or
symmetrically all columns are identical. In the identical-rows case, if jfb0 [ c : c 2 C′gj 2 (yielding
at least two distinct triangles T1 6= T2), then every b 2 B′ satisfies b  b [ c1 = T1 and b  b [ c2 = T2,
so b  T1 \ T2; because two distinct triangles in Cliquen,3 or ∆n share at most 1 edge (jT1 \ T2j 1),
2T1∩T2 contains no antichain of size  2, contradicting jB′j 2. Otherwise B′  C′ = fT g is a single
3-element triangle, which is impossible by the first part. The identical-columns case is identical by
symmetry.
10

Table 2: Quantitative separation on Clique20,r between the best possible (k, l)-freeness integer ceiling
d
20
r

/denome (Theorem 5.1 + Theorem 4.2) and our exact addition-gate bound (Theorem 3.2 /
Corollary 3.3). When the ratio is < 1, (k, l)-freeness yields only the trivial bound s  1.
r Deg. m =
(r
2
)
Opt. (a, m−a) Φ(m) floor Jukna Thm. 9 max Thm. 4.2 sharp max Thm. 3.2 exact C0/1,+
3 3 (0, 3) 1 570 570 1,139
4 6 (3, 3) 9 270 539 4,844
5 10 (4, 6) 216 36 72 15,503
6 15 (6, 9) 8,000 3 5 38,759
7 21 (9, 12) 853,776 < 1 (trivial) < 1 (trivial) 77,519
8 28 (12, 16) 165,636,900 < 1 (trivial) < 1 (trivial) 125,969
Clique size r on K20
log10(lower bound)
100
101
102
103
104
105
r = 3 r = 4 r = 5 r = 6 r = 7 r = 8
Ratio < 1
(trivial s ≥ 1)
Theorem 3.2 exact C0/1,+(Clique20,r ) =
(20
r
)
− 1
Best possible (k, l)-freeness bound (Theorem 5.1 ceiling)
Figure 2: Log-scale comparison on Clique20,r (r = 3, . . . , 8): the single-monomial Sperner degree
barrier Φ(
r
2

) = Θ

23r(r−1)/5/r12/5 drives the (k, l)-freeness ratio below 1 by r = 7, whereas Theo-
rem 3.2 yields the exact addition-gate complexity
20
r

 1.
Table 2 and Figure 2 illustrate the exponential separation on Clique20,r: already at r = 6 (m = 15),
any (k, l)-freeness bound is capped at  5 gates ( 3 under Jukna’s 2kl2) while Theorem 3.2 gives
the exact count 38,759; for r  7, the (k, l)-freeness ratio falls below 1, yielding only the trivial lower
bound s  1.
6 Machine-Checked Lean 4.36.0 Formalization and Exact Verifica-
tion
6.1 Standalone Lean 4.36.0 Formalization (Zero Custom Axioms)
To eliminate any possibility of hidden edge cases in DAG fan-out, polynomial expansion, or induction
indexing, we formalized the entire end-to-end proof of Theorems 2.1 and 3.2—together with the key
arithmetic and structural inequalities of Corollaries 3.4–3.5 and Theorems 4.2–5.1 (the parse-tree cut
proof of Theorem 4.2 and Stirling asymptotics of Theorem 5.1 are proved analytically in Sections 4–
5)—in a standalone, zero-dependency Lean 4.36.0 file src/lean/JuknaCountingSchnorr.lean, bun-
dled directly in the canonical AIRR archival record (ARR-2026-3ZFG265MHZ8E1RM5). The file compiles
cleanly under lean -DwarningAsError=true with exit code 0, zero sorry, and zero custom axioms
(the core collapse lemmas depend on no axioms at all, while the full DAG induction uses only Lean’s
standard axioms propext, Classical.choice, and Quot.sound, as reported by #print axioms in
Table 3).
Crucially, jukna_problem3_resolution proves the general DAG-circuit theorem over any bounded
11

Table 3: Lean 4.36.0 theorem inventory in JuknaCountingSchnorr.lean (-DwarningAsError=true,
exit 0).
Lean Theorem Identifier Mathematical Content Axiom Dependencies
separated_antichain Separated =⇒ antichain None (pure kernel)
higher_power_collapse Theorem 2.1(1) core step None (pure kernel)
separated_2x2_collapse 2 × 2 union-matrix dichotomy None (pure kernel)
strong_entrywise_rectangle_collapse Theorem 2.1(2) full dichotomy Standard (propext, choice, Quot)
unary_multiplication_reduction Theorem 3.2 Stage 1 on DAGs Standard
unary_circuit_add_bound Theorem 3.2 Stage 2 on unary DAGs Standard
jukna_problem3_resolution Full Theorem 3.2 on DAGs Standard
thm9_factor2_sharpening Theorem 4.2(1) (l ≥ 2) Standard (propext, Quot)
thm9_k1_l1_sharpening Theorem 4.2(2) (k = l = 1) Standard
delta_corollary3_sharpening Corollary 3.4 (2(m3−1) ≥ m3+6) Standard
design_separated_pigeonhole Corollary 3.5 pigeonhole step Standard
single_monomial_bipartite_collapse Theorem 5.1 core collapse None (pure kernel)
join-semilattice with decidable equality (instantiated on bitmask sets Nat with bitwise ||| and 0):
8 C : DAGCircuit α, CircuitWF C ! IsSeparated(evalOut C)
! setCard(evalOut C)  countAdd C + 1.
6.2 Deterministic Pure-Python Verification
The companion script src/python/verify_jukna_schnorr.py (Python standard library only, zero
floating-point arithmetic; tests/test_jukna_schnorr.py 3/3 pass, bundled in the archival record)
emits a SHA-256-sealed JSON certificate (data/jukna_schnorr_certs.json) with digest
5ace48c7a6974f316fb25de42df818da94f0737136a9216533a678fa78149713
independently checking:
1. Proposition 2.2 for n = 4, . . . , 10 (up to jBpowj = 256, jBantij = 70) and higher-power collapse
on STS(7) for j = 2, 3, 4;
2. Constructive execution of Stages 1 and 2 of Theorem 3.2 on five hand-crafted circuits (fac-
tored/squared Fano STS(7), multi-path fan-out with squaring and cubing, non-singleton 2  2
collapse, optimal Clique4,3 with s+ = 3, optimal ∆12 (m = 2) with s+ = 7) plus 100 randomized
adversarial DAGs containing collapsing and squaring gadgets;
3. Exhaustive separatedness checks for Cliquen,r (n  7, r 2f3, 4g), ∆3m2 (m 2f2, 3, 4g), STS(7),
STS(9) = AG(2, 3), and Reed–Solomon designs over F5 (d = 2, 3);
4. Theorem 4.2 across 1  k  l  20 and Theorem 5.1 across m 2f4, 5, 6, 8, 10, 12g and Table 2.
6.3 Scope, Limitations, and Open Questions
Our main lower bound (Theorem 3.2) applies to support-separated families under monotone counting
and approximating circuits (without Boolean absorption x+xy = x). As Figure 1 highlights, Boolean
absorption breaks entrywise rectangle collapse whenever off-diagonal products strictly contain target
monomials; characterizing the exact gap between Capprox + (f ) and monotone Boolean circuit size on
separated families (such as Cliquen,r vs. ∆n) remains a central open question. Likewise, generalizing
entrywise rectangle collapse from 1-separated families (1) to t-separated families (where a [ b contains
at most t additional members of A) is a natural direction for future work.
AI Assistance Disclosure. This manuscript, its standalone Lean 4.36.0 formalization, and its
deterministic Python verification suite were developed by Lluis Eriksson with Google Antigravity AI
assistance for proof structuring, Lean 4 formalization, and verification scripting. All mathematical
claims were independently audited and machine-verified.
12

References
[1] Mark Jerrum and Marc Snir. Some exact complexity results for straight-line computations over
semirings. Journal of the ACM, 29(3):874–897, 1982.
[2] Stasys Jukna. Lower bounds for monotone counting circuits, 2015. arXiv:1502.01865v1, revised
October 2, 2018; journal version in Discrete Applied Mathematics 213 (2016), 139–152.
[3] Stasys Jukna. Lower bounds for tropical circuits and dynamic programs. Theory of Computing
Systems, 57(1):160–194, 2015.
[4] Stasys Jukna. Lower bounds for monotone counting circuits. Discrete Applied Mathematics,
213:139–152, 2016.
[5] Claus-Peter Schnorr. A lower bound on the number of additions in monotone computations.
Theoretical Computer Science, 2(3):305–315, 1976.
[6] Eli Shamir and Marc Snir. On the depth complexity of formulas. Mathematical Systems Theory,
13(1):301–322, 1980.
[7] Emanuel Sperner. Ein satz über untermengen einer endlichen menge. Mathematische Zeitschrift,
27(1):544–548, 1928.
[8] Leslie G. Valiant. Negation can be exponentially powerful. Theoretical Computer Science,
12(3):303–314, 1980.
13
