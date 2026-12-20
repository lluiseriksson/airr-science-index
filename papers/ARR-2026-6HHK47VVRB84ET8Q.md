# Resolution of Morotti's p-Vanishing Conjecture for p in {5,7} and All Residues n mod p <= 6, with Universal Frobenius-Rank-2 Obstructions for All Primes p >= 5

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6HHK47VVRB84ET8Q/](https://airr.science/papers/ARR-2026-6HHK47VVRB84ET8Q/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6HHK47VVRB84ET8Q/ARR-2026-6HHK47VVRB84ET8Q-v1.pdf](https://airr.science/papers/ARR-2026-6HHK47VVRB84ET8Q/ARR-2026-6HHK47VVRB84ET8Q-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6HHK47VVRB84ET8Q` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Group Theory, Representation Theory, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, symmetric groups, p-vanishing conjugacy classes, Morotti conjecture, character polynomials, Murnaghan-Nakayama rule, Frobenius rank 2, p-adic type, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.50/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266hhk47vvrb84et8q.v1](https://n2t.net/ark:/77985/a1arr20266hhk47vvrb84et8q.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution of Morotti's p-Vanishing Conjecture for p in {5,7} and All Residues n mod p <= 6, with Universal Frobenius-Rank-2 Obstructions for All Primes p >= 5. AIRR.SCIENCE, ARR-2026-6HHK47VVRB84ET8Q (v1). https://airr.science/papers/ARR-2026-6HHK47VVRB84ET8Q/

```bibtex
@article{arr_2026_6hhk47vvrb84et8q,
  author  = {Lluis Eriksson},
  title   = {{Resolution of Morotti's p-Vanishing Conjecture for p in {5,7} and All Residues n mod p <= 6, with Universal Frobenius-Rank-2 Obstructions for All Primes p >= 5}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6HHK47VVRB84ET8Q (v1)},
  url     = {https://airr.science/papers/ARR-2026-6HHK47VVRB84ET8Q/},
}
```

## Abstract

A conjugacy class of the symmetric group S_n labeled by a partition mu = (c_1,...,c_h) of n is called p-vanishing (for a prime p) if every irreducible character chi^alpha of S_n with p | deg(chi^alpha) vanishes on mu. Answering a question posed by Navarro to Olsson in December 2010, Morotti (J. Algebra 450 (2016), 349 to 383; arXiv:1409.8108v2) classified all 2-vanishing and 3-vanishing partitions, proved that every partition of p-adic type is p-vanishing (Corollary 1.5), and conjectured that for every prime p >= 5 a partition is p-vanishing if and only if it is of p-adic type (Conjecture 1.7), proving this equivalent to sum_{c_i < a_0} c_i <= a_0 where a_0 = n mod p (Conjecture 1.8, Theorem 1.9). We prove three unconditional results: (1) for every prime p >= 5, every n = d_1 p + a_0 with d_1 >= 0 and 0 <= a_0 <= min(6, p-1), and every p-vanishing partition mu of n, we have sum_{c_i < a_0} c_i <= a_0 (Theorem 1.2); (2) combining this with Morotti's Theorem 1.9, we unconditionally resolve Conjectures 1.7 and 1.8 for p = 5 and p = 7 across all n >= 0 (Theorem 1.3); and (3) for all primes p >= 5 and all residues a_0 in {0,...,p-1}, we establish universal structural obstructions (Theorem 1.1): Z[[t^p]]-invariance for H_mu(t) and the extended near-hook series F_mu(t), an exact shifted-beta p-weight criterion, an exact Frobenius-rank-2 generating function in Z[z,z^{-1}][[t,u]], the smallest-part bound c_h <= floor(a_0/2), the odd-residue multiplicity-1 bound m_1(mu) <= a_0, and the Giambelli rectangle evaluation chi^{(n-2s,2^s)}(mu) = m_s(m_s - 2) + m_{s+1}. Conjectures 1.7 and 1.8 for p >= 11 and a_0 >= 7 remain open. Verified by exact zero-float Python (AST 0,0,0), 50-digit mpmath corroboration, pytest -W error (12 tests), TeX parity checks, and 35 audited Pure-Init Lean 4.36.0 declarations (zero sorry, zero native_decide, leanchecker --fresh).

## Full Text

AIRR.SCIENCE · ARR-2026-6HHK47VVRB84ET8Q v1 [Mathematics] 19 Dec 2026

Resolution of Morotti’s p-Vanishing Conjecture for p ∈ {5, 7} and
All Residues n mod p ≤ 6, with Universal Frobenius-Rank-2
Obstructions for All Primes p ≥ 5
Lluis Eriksson
December 2026

Abstract
A conjugacy class of the symmetric group Sn labeled by a partition µ = (c1 , . . . , ch ) ⊢ n
is called p-vanishing (for a prime p) if every irreducible character χα of Sn with p | deg(χα )
vanishes on µ. Answering a question posed by Navarro to Olsson in December 2010, Morotti (J.
Algebra 450 (2016), 349 to 383; arXiv:1409.8108v2) classified all 2-vanishing and 3-vanishing
partitions, proved that every partition of p-adic type is p-vanishing (Corollary 1.5, building
on her 2015 paper), and conjectured that for every prime p ≥ 5 a partition is p-vanishing
if
Pand only if it is of p-adic type (Conjecture 1.7), proving this equivalent to the inequality
i:ci <a0 ci ≤ a0 where a0 = n mod p (Conjecture 1.8, Theorem 1.9).
In this paper we establish three unconditional results. First, for every prime p ≥ 5, every
n = d1P
p + a0 with d1 ≥ 0 and 0 ≤ a0 ≤ min(6, p − 1), and every p-vanishing partition µ ⊢ n, we
prove i:ci <a0 ci ≤ a0 (Theorem 1.2). Second, combining this with Morotti’s Theorem 1.9, we
unconditionally resolve Morotti’s Conjectures 1.7 and 1.8 for p = 5 and p = 7 across all integers
n ≥ 0: a partition of n is 5-vanishing (resp. 7-vanishing) if and only if it is of 5-adic (resp. 7-adic)
type (Theorem 1.3). Third, for all primes p ≥ 5 and all residues a0 ∈ {0, . . . , p − 1}, we prove
universal structural obstructions (Theorem 1.1): Z[[tp ]]-invariance for the hook formal series
Hµ (t) and the extended near-hook series Fµ (t) = (1 − t)Hµ (t) + m1 (µ)tHµ′ (t) in Z[[t]]; an exact
shifted-beta p-weight criterion wp (d1 p + c, γ) = d1 − 1 ⇐⇒ c ∈ {γi − i : i ≥ 1}; an exact threevariable generating function in Z[z, z −1 ][[t, u]] for all Frobenius-rank-2 characters; the smallestpart bound ch ≤ ⌊a0 /2⌋ for any counterexample to Conjecture 1.8; the multiplicity-1 bound
m1 (µ) ≤ a0 for all odd residues 1 ≤ a0 ≤ p−2 (with m2 (µ) = · · · = m(a0 +1)/2 (µ) = 0 at equality
s
when a0 ≥ 3); and the closed-form Giambelli evaluation χ(n−2s,2 ) (µ) = ms (ms − 2) + ms+1
whenever s ≥ 2, 2s ≤ a0 , d1 ≥ 1, and m1 = · · · = ms−1 = 0.
Conjectures 1.7 and 1.8 for primes p ≥ 11 and residues a0 ≥ 7 remain open. All analytical
proofs (character-theoretic reductions, skew Jacobi-Trudi expansions, generating functions,
polynomial eliminations, and explicit binomial identities in Appendix A) are presented in full
so they may be checked independently of external files; in addition, reproducible MIT-licensed
verification artifacts are hosted at
https://github.com/lluiseriksson/morotti-p-vanishing-symmetric.
We separate clearly: (a) analytical proofs (Sections 2 to 4 and Appendix A, invoking Morotti’s
Theorem 1.9 for the equivalence of Conjectures 1.7 and 1.8); (b) exact symbolic, MurnaghanNakayama, and finite-case scripts in Python (verify zero float.py, pytest -W error with
12 tests) plus 50-digit mpmath numerical corroboration (hp check.py); and (c) 35 audited
Pure-Init Lean 4.36.0 declarations certifying elementary integer, binomial, polynomial, and
finite-enumeration lemmas (within {propext, Classical.choice, Quot.sound}, zero sorry,
zero native decide).

1

Introduction

Let p be a prime and let n ≥ 0 be an integer with base-p expansion
n = ak pk + ak−1 pk−1 + · · · + a1 p + a0 ,
1

0 ≤ ai ≤ p − 1.


For each t ≥ 0, write n = dt pt + et with dt = ⌊n/pt ⌋ and 0 ≤ et < pt ; in particular d1 = ⌊n/p⌋ and
e1 = a0 . A partition µ = (c1 , . . . , ch ) ⊢ n (written in weakly decreasing order c1 ≥ · · · ≥ ch ≥ 1;
for n = 0, µ = ∅ is the empty partition) is p-vanishing if χα (µ) = 0 for every irreducible character
χα of Sn whose degree is divisible by p (a p-singular character). It is of p-adic type if
X
cj = ai pi
for every 0 ≤ i ≤ k.
j: pi |cj
pi+1 ∤cj

P
The small-part condition ci <a0 ci ≤ a0 first appeared in Morotti’s 2011 master’s thesis [5], which
proved that every partition of p-adic type is p-vanishing (Theorem 59), stated the structural
inequality (Conjecture 76) and small-part condition (Condition 77, with the ensuing text establishing residues a0 ∈ {0, 1, 2}), classified p = 2, 3 (Theorem 79), and proved the conditional
classification for p ≥ 5 (Theorem 80, yielding the classification whenever every base-p digit lies in
{0, 1, 2}). Building on Macdonald’s criterion [2], Malle, Navarro, and Olsson [4] (Theorem 4.1),
and her own study of p-singular vanishing classes [6], Morotti [7] proved that every partition of
p-adic type is p-vanishing (Corollary 1.5 of [7]). For p = 2 and p = 3, sporadic non-p-adic-type
p-vanishing partitions arise from e3 < 8 (for p = 2) and e2 < 9 (for p = 3), and Morotti completely
classified them (Theorem 1.6 of [7]). For p ≥ 5, she proposed the following conjectures (numbered
Conjecture 1.7 and Conjecture 1.8 in arXiv:1409.8108v2):
 Conjecture 1.7 ([7]). If p ≥ 5, then a partition µ ⊢ n is p-vanishing if and only if µ is of
p-adic type.
 Conjecture 1.8 ([7]). Let p ≥ 5. For every n ≥ 0 and every p-vanishing partition
(c1 , . . . , ch ) ⊢ n, we have
X
ci ≤ a0 .
i: ci <a0

Morotti proved in Theorem 1.9 of [7] that, for any fixed prime p ≥ 5, Conjecture 1.8 for all n ≥ 0
implies Conjecture 1.7 for all n ≥ 0 (and the converse is immediate). The classical characterpolynomial machinery underlying our finite-residue eliminations goes back to Macdonald [3]
(Chapter I, §7, Example 14(b), formula (5), pp. 123 to 124) and Garsia and Goupil [1].

1.1

Main Results and Explicit Scope

Let mk (µ) = #{i : ci = k} denote the multiplicity of the part k in µ. We write α = (α1 , . . . , αℓ ) ⊢ n
for partitions indexing irreducible characters χα of Sn , and wr (α) for the r-weight of α, defined as
the number of r-hooks removed successively from [α] until the r-core α(r) is reached (equivalently,
the number of boxes of [α] whose hook length is divisible by r; see [6]).
Theorem 1.1 (Universal Structural Obstructions). Let p ≥ 5 be prime, let n = d1 p + a0 with
d1 ≥ 1 and 0 ≤ a0 ≤ p − 1, and let µ = (c1 , . . . , ch ) ⊢ n be a partition.
1. (Z[[tp ]]-invariance for hook and extended near-hook series.) For any partition
ν = (v1 , . . . , vm ) (including ν = ∅), define the formal power series
m

X
1 Y
Hν (t) =
(1 − tvi ) =
hr (ν) tr ∈ Z[[t]],
1−t
i=1

r≥0

r

so that H∅ (t) = (1 − t)−1 and χ(|ν|−r,1 ) (ν) = (−1)r hr (ν) for every nonempty ν and
0 ≤ r ≤ |ν| − 1. Set µ′ = µ \ {1} if m1 (µ) ≥ 1, and define the extended near-hook series
Fµ (t) = (1 − t)Hµ (t) + m1 (µ) t Hµ′ (t) ∈ Z[[t]]
2


b−2

(taking the second term to be 0 when m1 (µ) = 0), so that [tb ]Fµ (t) = (−1)b−1 χ(n−b,2,1 ) (µ)
for every 2 ≤ b ≤ n − 2. Write µ = µ0 ⊔ µ̸=0 , where µ0Qconsists of all parts divisible by p
and µ̸=0 of all parts not divisible by p, and set Q(tp ) = c∈µ0 (1 − tc ) ∈ 1 + tp Z[[tp ]]. Then
in Z[[t]],
Hµ (t) = Q(tp ) Hµ̸=0 (t),
Fµ (t) = Q(tp ) Fµ̸=0 (t).
In particular, let G ∈ {H, F } and fix a residue class u ∈ {0, . . . , p − 1}. If r0 ≥ 0 is the
smallest index with r0 ≡ u (mod p) and [tr0 ]Gµ̸=0 (t) ̸= 0, then [tr0 ]Gµ (t) = [tr0 ]Gµ̸=0 (t) ̸= 0.
Consequently, whenever r0 lies in the character-encoding range (0 ≤ r0 ≤ n − 1 for H, or
r
r −2
2 ≤ r0 ≤ n − 2 for F ), the corresponding character χ(n−r0 ,1 0 ) (µ) (resp. χ(n−r0 ,2,1 0 ) (µ))
is nonzero.
2. (Shifted-beta p-weight criterion.) Let 0 ≤ c < a0 and γ ⊢ a0 − c, and set α =
(d1 p + c, γ) ⊢ n (a valid partition since γ1 ≤ a0 < p ≤ d1 p + c). Then
wp (d1 p + c, γ) = d1 − 1 ⇐⇒ c ∈ {γi − i : i ≥ 1},
where we pad γi = 0 for i > ℓ(γ). Whenever this holds, p | deg(χα ) by Corollary 2.6 of [7].
3. (Frobenius-rank-2 generating
function.) In the formal
power series ring Z[z, z −1 ][[t, u]]
P
P
(expanding (1 − u/z)−1 = j≥0 uj z −j and (1 − t)−1 = i≥0 ti ), define
h

Kµ (t, u, z) =

Y

1
1 − tci + z ci − uci .
(1 − t)(1 − u/z)
i=1

For every valid Frobenius-rank-2 partition α = (a, b, 2r , 1c ) ⊢ n with a ≥ b ≥ 2, r ≥ 0, and
c ≥ 0,

r c
(−1)c+1 χ(a,b,2 ,1 ) (µ) = [tr+c+1 ur z b−1 ] Kµ (t, u, z) − Kµ (u, t, z) ,
where
h

Kµ (t, u, z) − Kµ (u, t, z) =

Y

z(z − 1)(t − u)
1 + z ci − tci − uci
(1 − t)(1 − u)(z − t)(z − u)
i=1

in Z[z, z −1 ][[t, u]] (with (z − t)−1 = z

P
−1

i −i and (z − u)−1 = z −1
i≥0 t z

4. (Smallest-part bound.) If µ is p-vanishing with

P

j −j
j≥0 u z ).

P

ci <a0 ci > a0 , then ch ≤ ⌊a0 /2⌋.

5. (Odd-residue m1 bound.) If µ is p-vanishing and a0 = 2k − 1 is odd (1 ≤ a0 ≤ p − 2,
k ≥ 1), then m1 (µ) ≤ a0 . Moreover, if k ≥ 2 (i.e. a0 ≥ 3) and m1 (µ) = a0 , then
m2 (µ) = · · · = mk (µ) = 0.
6. (Giambelli rectangle evaluation.) If s ≥ 2, 2s ≤ a0 , and m1 (µ) = · · · = ms−1 (µ) = 0,
then (n − 2s, 2s ) is a valid partition of n (since n − 2s ≥ d1 p ≥ 5 > 2) and
s

χ(n−2s,2 ) (µ) = ms (ms − 2) + ms+1 .
In particular, if µ is p-vanishing with a0 = 2s and m1 (µ) = · · · = ms−1 (µ) = 0, then
ms (µ) ≤ 2.
Theorem 1.2 (All Primes p ≥ 5, Residues a0 ≤ 6). Let p ≥ 5 be prime, let n = d1 p + a0 with
d1 ≥ 0 and 0 ≤ a0 ≤ min(6, p − 1), and let µ = (c1 , . . . , ch ) ⊢ n be a p-vanishing partition. Then
X
ci ≤ a0 .
i: ci <a0

3


Theorem 1.3 (Complete Resolution for p = 5 and p = 7). For p ∈ {5, 7} and every integer n ≥ 0,
a partition µ ⊢ n is p-vanishing if and only if µ is of p-adic type. Thus Conjectures 1.7 and 1.8 of
Morotti [7] hold unconditionally for p = 5 and p = 7.
Remark 1.4 (Open Scope and Verification Architecture). Conjectures 1.7 and 1.8 of [7] remain
open, to the author’s knowledge, for primes p ≥ 11 and residues a0 ≥ 7 (note that our proof yields
the classification for any prime p ≥ 5 and any n all of whose base-p digits are at most 6, which
covers all n ≥ 0 when p ∈ {5, 7}). For p ≥ 11, Theorem 1.2 establishes Conjecture 1.8 at residues
n mod p ≤ 6; deriving Conjecture 1.7 via Morotti’s Theorem 1.9 [7] requires Conjecture 1.8
for all residues a0 ∈ {0, . . . , p − 1} (hence also a0 ≥ 7). All proofs in Sections 2 to 4 and
Appendix A are self-contained modulo [7] and standard symmetric-function theory. A blind
referee reviewing this manuscript alone does not execute external repository files; we therefore
document all accompanying artifacts (Python scripts, unit tests, parity checker, checksums, and
the 35 Lean 4.36.0 declarations) strictly as supplementary verification layers in Appendix A.

2

Preliminaries and Universal Obstructions (Theorem 1.1)

We recall two foundational facts from [7] and [2]. First, by Macdonald’s theorem [2] (see
Corollary 2.6 of [7]), if wpt (α) ̸= dt for some t ≥ 1, then p | deg(χα ). Since wp (α) ≤ d1 always
holds, the condition wp (α) < d1 suffices for χα to be p-singular. Second, if Λ denotes the
ring of symmetric functions with Hall inner product ⟨sα , sβ ⟩ = δαβ and ⟨pµ , pν ⟩ = zµ δµν , then
χα (µ) = ⟨sα , pµ ⟩ for every α, µ ⊢ n (and for any skew shape α/β, χα/β (τ ) = ⟨sα/β , pτ ⟩).
Lemma 2.1 (Hook and Near-Hook Character Polynomials). For any partition ν = (v1 , . . . , vm )
(including ν = ∅), define the formal power series
m

Hν (t) =

X
1 Y
(1 − tvi ) =
hr (ν) tr ∈ Z[[t]],
1−t
i=1

r≥0

with the empty-product convention H∅ (t) = (1 − t)−1 .
r

1. For every nonempty partition µ ⊢ n (n ≥ 1) and every 0 ≤ r ≤ n − 1, we have χ(n−r,1 ) (µ) =
(−1)r hr (µ).
2. For every µ ⊢ n (n ≥ 4) and every 2 ≤ b ≤ n − 2, let µ′ = µ \ {1} if m1 (µ) ≥ 1 (and
interpret hb−1 (µ′ ) = 0 when m1 (µ) = 0). Then
b−2 )

(−1)b−1 χ(n−b,2,1

(µ) = m1 (µ) hb−1 (µ′ ) − hb−1 (µ) + hb (µ).

3. For any prime p and n = d1 p + a0 with d1 ≥ 1 and 2 ≤ a0 ≤ p − 1:
r

 p | deg(χ(n−r,1 ) ) whenever
0 ≤ r ≤ n − 1 and r mod p ∈ {a0 , . . . , p − 1} (by Lucas’s

theorem applied to n−1
);
r
 writing b = qp + r with 0 ≤ r < p and 2 ≤ b ≤ n − 2, if r ∈ {a0 − 1} ∪ {a0 + 1, . . . , p − 1},
then
(
d1 − 2 if a0 = 2 and r = 1,
b−2
wp (n − b, 2, 1 ) =
d1 − 1 otherwise.
b−2 )

In every such case wp (n − b, 2, 1b−2 ) < d1 , so p | deg(χ(n−b,2,1

).

Proof. (1) Removing a rim hook of length c from a hook (n − r, 1r ) either shortens the arm by c
(sign +1, preserving r) or shortens the leg by c (signP
(−1)c−1 , decreasing r by c); theQ
final hook of
h
r
r χ(n−r,1r ) (µ)tr ≡ 1
ci
length ch contributes (−1) . Inducting on h gives n−1
(−1)
r=0
i=1 (1 − t )
1−t
(mod tn ) for every nonempty µ ⊢ n.
4


(2) By Pieri’s rule, for 2 ≤ b ≤ n − 2,
s(n−b,1b−1 ) s(1) = s(n−b+1,1b−1 ) + s(n−b,2,1b−2 ) + s(n−b,1b ) .
Taking the Hall inner product with pµ and noting ⟨f ·p1 , pµ ⟩ = m1 (µ)⟨f, pµ\{1} ⟩ (zero if m1 (µ) = 0)
yields
b−2
b−1
b−1
b
χ(n−b,2,1 ) (µ) = m1 (µ)χ(n−b,1 ) (µ′ ) − χ(n−b+1,1 ) (µ) − χ(n−b,1 ) (µ).
Since b ≤ n − 2, we have n − 1 ≥ b + 1 ≥ 3, so when m1 (µ) ≥ 1 the partition µ′ ⊢ n − 1 is
nonempty and 0 ≤ b − 1 ≤ (n − 1) − 1. Applying (1) to all three terms and multiplying by (−1)b−1
gives the stated formula.

r
(3) For hooks, deg(χ(n−r,1 ) ) = n−1
r , and since (n − 1) mod p = a0 − 1, Lucas’s theorem

implies p | n−1
whenever r mod p ≥ a0 . For the near-hook α = (n − b, 2, 1b−2 ), the hook lengths
r
are {n − 1, n − b, n − b − 2, . . . , 1} in row 1, {b, 1} in row 2, and {b − 2, . . . , 1} in column 1 below
row 2. Write b = qp + r with 0 ≤ r < p.
 The row-1 tail {1, . . . , n−b−2} has length (d1 −q)p+(a0 −2−r), so it contains ⌊(n−b−2)/p⌋
multiples of p. The lower column {1, . . . , b − 2} has length qp + (r − 2), so it contains
⌊(b − 2)/p⌋ multiples of p.
 If r = a0 − 1 (so 1 ≤ r ≤ p − 2), then n − b − 1 = (d1 − q)p is absent from row 1, while
n − b = (d1 − q)p + 1, b = qp + a0 − 1, and n − 1 = d1 p + a0 − 1 are not divisible by p.
The row-1 tail has length (d1 − q)p − 1, contributing d1 − q − 1 multiples of p. The lower
column contributes ⌊(qp + r − 2)/p⌋, which equals q − 1 if r = 1 (i.e. a0 = 2; for example,
p = 5, n = 12, b = 6 gives (6, 2, 14 ) of 5-weight 0 and degree 2100) and equals q if r ≥ 2 (i.e.
a0 ≥ 3). Hence wp (α) = d1 − 2 when (a0 , r) = (2, 1), and wp (α) = d1 − 1 otherwise.
 If a0 + 1 ≤ r ≤ p − 1, then r ≥ 3 (since a0 ≥ 2), so the lower column contributes exactly q
multiples of p. Meanwhile n−b−2 = (d1 −q−1)p+(p+a0 −2−r) with 0 ≤ p+a0 −2−r ≤ p−3,
contributing d1 − q − 1 multiples of p. None of n − b = (d1 − q − 1)p + (p + a0 − r), b, or
n − 1 is divisible by p. Thus wp (α) = (d1 − q − 1) + q = d1 − 1.

In all cases wp (α) ≤ d1 − 1 < d1 , so p | deg(χα ) by Corollary 2.6 of [7].
Lemma 2.2 (Skew Jacobi-Trudi Independence of Large Parts). Let γ = (γ1 , . . . , γℓ ) ⊢ b with
b ≥ 1 and let n ≥ b + γ1 . For every partition µ ⊢ n, the character value χ(n−b,γ) (µ) depends only
on the multiplicities (m1 (µ), . . . , mb (µ)) of parts of size at most b. More precisely, expanding the
Jacobi-Trudi determinant of s(n−b,γ) along its first row yields
ℓ
X
s(n−b,γ) =
(−1)j hn−b+j sγ/(1j ) ,
j=0

where sγ/(1j ) is the skew Schur function of shape γ/(1j ) (understood as 0 if (1j ) ̸⊆ γ), and taking
the Hall inner product with pµ gives
χ

(n−b,γ)

ℓ
X
X
Y mi (µ)
j
γ/(1j )
(µ) =
(−1)
χ
(τ )
,
mi (τ )
j=0

τ ⊢b−j

where the inner sum runs over all partitions τ ⊢ b − j (with

i≥1
m
r


= 0 if r > m, and χ∅ (∅) = 1).

Proof. The Jacobi-Trudi matrix M of (n − b, γ1 , . . . , γℓ ) has first row (hn−b , hn−b+1 , . . . , hn−b+ℓ )
and entries Mr+1,c+1 = hγr −r+c for 1 ≤ r ≤ ℓ and 0 ≤ c ≤ ℓ (with h0 = 1 and hm = 0 for m < 0).
Deleting row 1 and column j + 1 yields the ℓ × ℓ matrix whose (r, s)-entry (for 1 ≤ r, s ≤ ℓ) is
hγr −r+s−1 if s ≤ j and hγr −r+s if s > j. Setting β = (1j , 0ℓ−j ), we have βs = 1 for s ≤ j and
5


βs = 0 for s > j, so this (r, s)-entry equals hγr −βs −r+s . Thus the (1, j + 1)-minor is precisely the
skew Jacobi-Trudi determinant sγ/(1j ) (which vanishes if j > ℓ(γ), and in general need not be a
single ordinary Schur function; for example, s(2,1)/(1) = s(2) + s(1,1) ). P
For any 0 ≤ k ≤ n and any g ∈ Λn−k , the coproduct ∆(pµ ) = I⊔J=[h] pµI ⊗ pµJ and the
identity ⟨hk , pν ⟩ = 1 for every ν ⊢ k give
X
X
Y mi (µ)
⟨hk g, pµ ⟩ =
⟨g, pµI ⟩ =
⟨g, pτ ⟩
,
mi (τ )
τ ⊢n−k

I⊆[h]
|µI |=n−k

i≥1

since the number of index subsets I ⊆ [h] whose corresponding sub-partition µI equals τ is
Q
mi (µ)
i≥1 mi (τ ) . Setting k = n − b + j and g = sγ/(1j ) ∈ Λb−j yields the stated formula. Every
τ ⊢ b − j has all parts at most b − j ≤ b, so no multiplicity mi (µ) with i > b appears.
Q
Proof of Theorem 1.1. (1) Because Q(tp ) = c∈µ0 (1 − tc ) ∈ 1 + tp Z[[tp ]] contains only powers of
tp and has constant term 1, the identity Hµ (t) = Q(tp )Hµ̸=0 (t) holds in Z[[t]] directly from the
product definition (including when µ̸=0 = ∅, since H∅ (t) = (1 − t)−1 ). Because 1 ∈
/ µ0 , we have
m1 (µ) = m1 (µ̸=0 ), and when m1 (µ) ≥ 1 we also have µ′ = µ0 ⊔ µ′̸=0 , hence Hµ′ (t) = Q(tp )Hµ′̸=0 (t)
in Z[[t]]. Therefore
Fµ (t) = (1 − t)Hµ (t) + m1 (µ) t Hµ′ (t) = Q(tp ) Fµ̸=0 (t)
holds as an exact identity in Z[[t]] (with the second term 0 when m1 (µ) = 0); here invariance refers
to the minimal nonzero index (and vanishing) within each residue class modulo p, not to equality
b−2
of the full series. By Lemma 2.1(2), [tb ]Fµ (t)
= (−1)b−1 χ(n−b,2,1 ) (µ) for every 2 ≤ b ≤ n − 2.
P
For either G ∈ {H, F }, write Q(tp ) = 1 + k≥1 qk tkp . If r0 ≡ u (mod p) is the smallest index
with [tr0 ]Gµ̸=0 (t) ̸= 0, then every term [tr0 −kp ]Gµ̸=0 (t) with k ≥ 1 vanishes by minimality (as
r0 − kp ≡ u (mod p) and r0 − kp < r0 ), so [tr0 ]Gµ (t) = [tr0 ]Gµ̸=0 (t) ̸= 0.
(2) Let α = (d1 p + c, γ) with 0 ≤ c < a0 < p, d1 ≥ 1, and γ ⊢ a0 − c. Then γ1 ≤
a0 − c ≤ a0 < p ≤ d1 p + c, so α is a valid partition. In rows i ≥ 2, every hook length
is at most hα2,1 = γ1 + ℓ(γ) − 1 ≤ |γ| = a0 − c < p, so no box in rows i ≥ 2 has hook
length divisible by p. In row 1, for j > γ1 the hook lengths are 1, 2, . . . , d1 p + c − γ1 ; since
c − γ1 ∈ {−(a0 − c), . . . , a0 − 1} ⊆ (−p, p), the number of multiples of p among these boxes is
d1 − 1 if c < γ1 and d1 if c ≥ γ1 . For 1 ≤ j ≤ γ1 , the hook length is
hα1,j = d1 p + c + γj′ − j + 1,
where c + γj′ − j + 1 lies strictly between −p and p (its maximum at j = 1 is c + γ1′ ≤ c + (a0 − c) =
a0 < p, and its minimum at j = γ1 is c + γγ′ 1 − γ1 + 1 > c − (a0 − c) > −p). Thus p | hα1,j if and
only if c + γj′ − j + 1 = 0, i.e., j − 1 − γj′ = c (the elementary divisibility observation is recorded
in Lean as shifted beta unique mult). By the boundary-path bijection of γ (cf. Macdonald [3],
Chapter I, (1.7)), the sets {γi − i : i ≥ 1} and {j − 1 − γj′ : j ≥ 1} partition Z.
 If c ≥ γ1 , no j ∈ {1, . . . , γ1 } satisfies j − 1 − γj′ = c, so wp (α) = d1 ; simultaneously
c > γ1 − 1 = maxi (γi − i), so c ∈
/ {γi − i : i ≥ 1}.
 If c < γ1 , the tail {1, . . . , d1 p+c−γ1 } contributes d1 −1 multiples of p. For any j > γ1 , γj′ = 0
gives j −1−γj′ = j −1 ≥ γ1 > c. Hence c ∈ {j −1−γj′ : 1 ≤ j ≤ γ1 } ⇐⇒ c ∈
/ {γi −i : i ≥ 1}.

Thus wp (α) = d1 − 1 ⇐⇒ c ∈ {γi − i : i ≥ 1}, and wp (α) = d1 otherwise.
(3) In Frobenius notation, α = (a, b, 2r , 1c ) = (a − 1, b − 2 | r + c + 1, r) has Frobenius rank 2
(since a ≥ b ≥ 2). By Giambelli’s formula,
s(a,b,2r ,1c ) = s(a,1r+c+1 ) s(b−1,1r ) − s(a,1r ) s(b−1,1r+c+1 ) .
6


P
Work in Z[z, z −1 ][[t, u]], expanding (1 − u/z)−1 = k≥0 uk z −k . For any non-negative integers
j, k, m with
P j ≤ n − m − 1 and k ≤ m − 1, taking the Hall inner product with pµ and using
∆(pµ ) = I⊔J=[h] pµI ⊗ pµJ together with Lemma 2.1(1) yields
(−1)j+k ⟨s(n−m−j,1j ) s(m−k,1k ) , pµ ⟩ = [tj uk z m ]

h
Y

1
(1 − tci ) + z ci (1 − uci ) .
(1 − t)(1 − u)
i=1

Substituting u 7→ u/z shifts the exponent of z to m − k and produces Kµ (t, u, z) ∈ Z[z, z −1 ][[t, u]],
giving
(−1)j+k ⟨s(n−m−j,1j ) s(m−k,1k ) , pµ ⟩ = [tj uk z m−k ] Kµ (t, u, z).
For the two Giambelli terms, (j, k, m − k) equals (r + c + 1, r, b − 1) and (r, r + c + 1, b − 1) (since
m = b−1+r in the first term and m = b+r +c in the second), both having j +k = 2r +c+1 ≡ c+1
(mod 2). Hence

r c
(−1)c+1 χ(a,b,2 ,1 ) (µ) = [tr+c+1 ur z b−1 ] Kµ (t, u, z) − Kµ (u, t, z) .
Factoring out the (t, u)-symmetric product

Qh

i=1 (1 + z

ci − tci − uci ) and simplifying


z (1 − u)(z − t) − (1 − t)(z − u)
1
1
−
=
(1 − t)(1 − u/z) (1 − u)(1 − t/z)
(1 − t)(1 − u)(z − t)(z − u)
z(z − 1)(t − u)
=
(1 − t)(1 − u)(z − t)(z − u)
in Z[z, z −1 ][[t, u]] (note that (z − t)−1 = z −1 (1 − t/z)−1 ∈ Z[z −1 ][[t]] and (z − u)−1 = z −1 (1 −
u/z)−1 ∈ Z[z −1 ][[u]]) completes the proof of (3).
P
(4) Suppose for contradiction that ch > ⌊a0 /2⌋, i.e.,Pch > a0 /2. Since ci <a0 ci > a0 , there
0
are at least two parts strictly between a0 /2 and a0 , so ak=⌊a
mk ≥ 2. No two parts of µ
0 /2⌋+1
can sum to at most a0 , so
h
Y
(1 − tci ) ≡ 1 −
i=1

a0
X

mk tk

(mod ta0 +1 ).

k=⌊a0 /2⌋+1

P 0
Dividing by 1 − t yields ha0 (µ) = 1 − ak=⌊a
mk ≤ 1 − 2 = −1 < 0, contradicting
0 /2⌋+1
a
0
Lemma 2.1(1),(3) for the p-singular hook (n − a0 , 1 ).
(5) If a0 = 1 (k = 1), then d1 ≥ 1 gives n = d1 p + 1, so the standard character χ(n−1,1)
has degree n − 1 = d1 p (divisible by p) and value m1 (µ) − 1; hence χ(n−1,1) (µ) = 0 forces
m1 (µ) = 1 = a0 . (The second clause is vacuous for k = 1.)
Now let a0 = 2k − 1 with k ≥ 2 and a0 ≤ p − 2, and consider α = (n − k, k) = (d1 p + k − 1, k).
Applying (2) with c = k − 1 and γ = (k) ⊢ k, we have γ1 − 1 = k − 1 = c, so wp (α) = d1 − 1 < d1
and χα (µ) = 0. By the two-variable Frobenius formula,
!
 

h
k 
X
Y
Y
mr
m1
m1
(n−k,k)
k
ci
χ
(µ) = [t ] (1 − t) (1 + t ) =
−
,
sr
k−S
k−S−1
i=1

s2 ,...,sk ≥0
P
S= kr=2 rsr ≤k

r=2


m1
m1
1
with m
=
0.
For
j
=
0,
−
identity
−1 = 1 > 0. For 1 ≤ j ≤ k, the absorption
 −1
 0

m1
m1
j mj1 = (m1 − j + 1) j−1
(Lean: odd a0 binom step pos) implies mj1 > j−1
whenever
2j ≤ m1 . If m1 ≥ 2k = a0 + 1, every term is non-negative and the term S = 0 is strictly
 positive,
m1
contradicting χ(n−k,k) (µ) = 0. Thus m1 ≤ a0 . If m1 = 2k − 1 = a0 , then mk1 − k−1
= 0, while


m1
m1
for every 1 ≤ S ≤ k we have j = k − S ≤ k − 1, so 2j ≤ 2k − 2 < m1 and j − j−1 > 0. Hence
χ(n−k,k) (µ) = 0 forces mr = 0 for every 2 ≤ r ≤ k.
7


(6) Let s ≥ 2, 2s ≤ a0 , d1 ≥ 1, and m1 (µ) = · · · = ms−1 (µ) = 0. Since n − 2s ≥ d1 p ≥ p ≥
5 > 2, (n − 2s, 2s ) is a valid partition of n with Frobenius coordinates (n − 2s − 1, 0 | s, s − 1). By
Giambelli’s formula,
s(n−2s,2s ) = s(n−2s,1s ) es − s(n−2s,1s−1 ) es+1 .
Q
Because ⟨er , pν ⟩ = c∈ν (−1)c−1 for every ν ⊢ r, and m1 = · · · = ms−1 = 0, the only sub-partitions
τ ⊆ µ of size s (resp. s + 1) are the singletons (s) (resp. (s + 1)), occurring with multiplicity ms
(resp. ms+1 ). Therefore
s

s

s−1 )

χ(n−2s,2 ) (µ) = (−1)s−1 ms χ(n−2s,1 ) (µ \ {s}) − (−1)s ms+1 χ(n−2s,1

(µ \ {s + 1}),

with the first (resp. second) term interpreted as 0 when ms = 0 (resp. ms+1 = 0). By Lemma 2.1(1),
s
s−1
χ(n−2s,1 ) (µ \ {s}) = (−1)s hs (µ \ {s}) = (−1)s (2 − ms ) whenever ms ≥ 1, and χ(n−2s,1 ) (µ \
{s + 1}) = (−1)s−1 hs−1 (µ \ {s + 1}) = (−1)s−1 whenever ms+1 ≥ 1. Substituting gives
s

χ(n−2s,2 ) (µ) = −ms (2 − ms ) + ms+1 = ms (ms − 2) + ms+1 .
When a0 = 2s and µ is p-vanishing, we have n − 2s = d1 p, and Theorem 1.1(2) applies with c = 0
s
and γ = (2s ) (since γ2 − 2 = 0), giving wp (d1 p, 2s ) = d1 − 1 < d1 and hence χ(d1 p,2 ) (µ) = 0. If
ms ≥ 3, then ms (ms − 2) + ms+1 ≥ 3 > 0 (Lean: frob2 rect pos), contradiction.

3

Resolution of Conjecture 1.8 for a0 ≤ 6 (Proof of Theorem 1.2)

Fix a prime p ≥ 5 and an integer n = d1 p+a0 with 0 ≤ a0 ≤ min(6, p−1). Let µ = (c1 , . . . , ch ) ⊢ n
be a p-vanishing partition, write mk = mk (µ), and suppose for contradiction that
X
i: ci <a0

ci =

aX
0 −1

k mk > a0 .

(1)

k=1

Since the sum is at most n, this forces d1 ≥ 1 (hence n ≥ p + a0 ). For a0 ∈ {0, 1}, no positive
integer satisfies ci < a0 , so the sum is 0 ≤ a0 , an immediate contradiction. We therefore treat
a0 = 2, 3, 4, 5, 6 in turn. (All character polynomials used below follow from Lemma 2.2; the larger
polynomials for p = 5, a0 = 4 and a0 = 6 are printed verbatim in Appendix A.)

3.1

The Case a0 = 2 (All p ≥ 5)

Inequality (1) gives m1 ≥ 3. Since p ≥ 5 and d1 ≥ 1, we have n ≥ 7, and Lemma 2.1(3) yields
p-singular characters for (n − 2, 12 ), (n − 3, 13 ), and (n − 3, 2, 1) (as 3 ∈ {a0 + 1, . . . , p − 1}, where
wp (n − 3, 2, 1) = d1 − 1). Thus h2 (µ) = h3 (µ) = 0, and Lemma 2.1(2) at b = 3 gives
0 = m1 h2 (µ′ ) − h2 (µ) + h3 (µ) = m1 h2 (µ′ ),
where µ′ = µ \ {1}. Since m1 ≥ 3, we get h2 (µ′ ) = 0. From Hµ (t) = (1 − t)Hµ′ (t), Q
we obtain
0 = h2 (µ) = h2 (µ′ ) − h1 (µ′ ) = −h1 (µ′ ), so h1 (µ′ ) = 0. However, Hµ′ (t) = (1 − t)m1 −2 ci ≥2 (1 −
tci ) = 1 − (m1 − 2)t + O(t2 ), so h1 (µ′ ) = −(m1 − 2) ≤ −1 < 0 (Lean: a2 impossible), a
contradiction.

3.2

The Case a0 = 3 (All p ≥ 5)

Here n ≥ 8 and m1 + 2m2 > 3. By Lemma 2.1(3), the hooks (n − 3, 13 ) and (n − 4, 14 ) and the
near-hooks (n − 4, 2, 12 ) (since 4 ∈ {a0 + 1, . . . , p − 1}) and (n − 2, 2) (since 2 = a0 − 1) are all
p-singular, giving h3 (µ) = h4 (µ) = 0 and two near-hook equations.

8


 If m1 = 0, then 2m2 > 3 forces m2 ≥ 2. Expanding
Y
(1 − tci ) = 1 + t − (m2 − 1)t2 − (m2 − 1)t3 − m3 t3 + O(t4 )
Hµ (t) = (1 + t)(1 − t2 )m2 −1
ci ≥3

gives h3 (µ) = −(m2 − 1) − m3 ≤ −1 < 0 (Lean: a3 m1 zero), contradicting h3 (µ) = 0.
 If m1 ≥ 1, then near-hook b = 4 gives m1 h3 (µ′ ) = m1 h3 (µ′ ) − h3 (µ) + h4 (µ) = 0, so
h3 (µ′ ) = 0. From 0 = h3 (µ) = h3 (µ′ ) − h2 (µ′ ), we get h2 (µ′ ) = 0.

– If m1 ∈ {1, 2, 3}, then m1 + 2m2 > 3 forces m2 ≥ 2 when m1 = 1, and m2 ≥ 1 when
m1 ∈ {2, 3}. Computing h2 (µ′ ) = [t2 ](1 − t)m1 −2 (1 − t2 )m2 gives 1 − m2 ≤ −1 (for
m1 = 1) and −m2 ≤ −1 (for m1 ∈ {2, 3}), contradicting h2 (µ′ ) = 0.
– If m1 ≥ 4, then h1 (µ′ ) = −(m1 − 2), h1 (µ) = −(m1 − 1), and h2 (µ) = h2 (µ′ ) − h1 (µ′ ) =
m1 − 2. Near-hook b = 2 gives
0 = m1 h1 (µ′ ) − h1 (µ) + h2 (µ)
= −m1 (m1 − 2) + (m1 − 1) + (m1 − 2) = −(m1 − 1)(m1 − 3) < 0
(Lean: a3 m1 ge4), a contradiction.

3.3

The Case a0 = 4 (All p ≥ 5)

Here n ≥ 9 and m1 + 2m2 + 3m3 > 4. By Theorem 1.1(2), the three partitions (n − 3, 2, 1)
(c = 1), (n − 4, 2, 2) (c = 0), and (n − 4, 14 ) (c = 0) all have wp = d1 − 1 < d1 and are valid since
n − 4 ≥ 5 ≥ 2. Therefore their characters vanish on µ:
χ(n−3,2,1) (µ) = m1 h2 (µ′ ) − h2 (µ) + h3 (µ) = 0,
 
 
 
m1
m1
m1
(n−4,2,2)
χ
(µ) = m2 (m2 − 2) − (m1 − 1)m3 +
−2
+2
= 0,
2
3
4
4

χ(n−4,1 ) (µ) = h4 (µ) = 0.

(2)
(3)
(4)

Equation (3) follows from Lemma 2.2: s(n−4,2,2) = hn−4 s(2,2) − hn−3 s(2,1) + hn−2 s(1,1) (here Pieri’s
rule identifies each skew Schur function with a single ordinary Schur function: s(2,2)/(1) = s(2,1) and
s(2,2)/(1,1) = s(1,1) , with χ(2,2) ((4), (3, 1), (2, 2), (2, 1, 1), (14 )) = (0, −1, 2, 0, 2), χ(2,1) ((3), (2, 1), (13 )) =
(−1, 0, 2), and χ(1,1) ((2), (12 )) = (−1, 1)).
From (2), m3 is uniquely determined by m1 (independent of m2 ):
 m1 = 0: (2) gives −m3 = 0, so m3 = 0. Then 2m2 > 4 forces m2 ≥ 3, and (3) yields
m2 (m2 − 2) ≥ 3 > 0 (Lean: a4 m1 eq 0), contradiction.
 m1 = 1: (2) gives 1 − m3 = 0, so m3 = 1. Then 1 + 2m2 + 3 > 4 forces m2 ≥ 1, and (3) gives
m2 (m2 − 2) = 0, forcing m2 = 2 (Lean: a4 m1 eq 1 unique). Equation (4) then uniquely
gives m4 = 1. Thus (m1 , m2 , m3 , m4 ) = (1, 2, 1, 1).

– If p ≥ 7, then 5 ∈ {a0 + 1, . . . , p − 1}, so (n − 5, 15 ) and (n − 5, 2, 13 ) are p-singular
(Lemma 2.1(3)). Hence h5 (µ) = 0 and m1 h4 (µ′ ) − h4 (µ) + h5 (µ) = h4 (µ′ ) = 0. Yet for
(m1 , m2 , m3 , m4 ) = (1, 2, 1, 1),
Hµ′ (t) =

(1 − t4 )(1 − t3 )(1 − t2 )2 Y
(1 − tci ) = 1 + t − t2 − 2t3 − 2t4 + O(t5 ),
1−t
ci ≥5

so h4 (µ′ ) = −2 ̸= 0, contradiction.

9


– If p = 5, note that 1 + 2(2) + 3(1) + 4(1) = 12 ≡ 2 (mod 5), and every remaining part
of µ is at least 5. To reach n ≡ 4 (mod 5), the remaining parts must sum to at least 7,
so n ≥ 19 (d1 ≥ 3). Hence n − 7 ≥ 12 ≥ 4, and all five partitions
(n − 6, 4, 12 ),

(n − 6, 3, 13 ),

(n − 7, 4, 13 ),

(n − 7, 3, 2, 12 ),

(n − 7, 3, 14 )

are valid partitions of n with 5-weight strictly less than d1 (their 5-weights are d1 −
2, d1 − 1, d1 − 1, d1 − 2, d1 − 2, respectively: at d1 = 3 the partitions (13, 4, 12 ), (13, 3, 13 ),
(12, 4, 13 ), (12, 3, 2, 12 ), and (12, 3, 14 ) have 5-weights 1, 2, 2, 1, 1, and adding 5 to the
first row increases each old first-row hook length by 5, leaves every lower-row hook
length unchanged, and creates five new first-row boxes of hook lengths 1, 2, 3, 4, 5, so
w5 increases by exactly 1). By Pieri’s rule,
s(n−7,3,13 ) s(1) = s(n−6,3,13 ) + s(n−7,4,13 ) + s(n−7,3,2,12 ) + s(n−7,3,14 ) .
2

Taking the Hall inner product with pµ and adding χ(n−6,4,1 ) (µ) gives
2

3

0 = χ(n−6,4,1 ) (µ) + χ(n−7,3,1 ) (µ \ {1}).
By the explicit binomial formulas for e411 and e3111 derived from Lemma 2.2 in
Appendix A, substituting (m1 , m2 , m3 , m4 ) = (1, 2, 1, 1) for µ and (0, 2, 1, 1) for µ \ {1}
yields
2
3
χ(n−6,4,1 ) (µ) = m6 ,
χ(n−7,3,1 ) (µ \ {1}) = −2 − m6 .
Hence their sum is identically m6 + (−2 − m6 ) = −2 ̸= 0 for all m5 , m6 ≥ 0 (Lean:
a4 p5 pieri sum ne zero), contradiction.
 m1 = 2: (2) gives m3 = 0, so 2 + 2m2 > 4 forces m2 ≥ 2, and (3) yields (m2 − 1)2 ≥ 1 > 0
(Lean: a4 m1 eq 2), contradiction.
 m1 = 3: (2) gives m3 = −1 < 0, contradiction.
 m1 = 4: (2) gives m3 = 0, so 4 + 2m2 > 4 forces m2 ≥ 1, and (3) yields m2 (m2 − 2) = 0,
forcing m2 = 2. Then (4) gives m4 = −5 < 0 (Lean: a4 m1 eq 4 m4 neg), contradiction.
 m1 ≥ 5: (2) gives 3m3 = m1 (m1 − 2)(m1 − 4). Substituting into (3) yields

4(m2 − 1)2 = m41 − 6m31 + 9m21 − 4m1 + 4 =: D4 (m1 ).
However, for all m1 ≥ 5,
(m21 −3m1 )2 −D4 (m1 ) = 4m1 −4 > 0,

D4 (m1 )−(m21 −3m1 −1)2 = 2m1 (m1 −5)+3 > 0.

Thus D4 (m1 ) lies strictly between two consecutive squares and cannot equal 4(m2 − 1)2
(Lean: a4 no square ge5), contradiction.

3.4

The Case a0 = 5 (All p ≥ 7)

Here p ≥ 7, n ≥ 12, and m1 + 2m2 + 3m3 + 4m4 > 5. By Theorem 1.1(2), the partitions (n − 3, 3)
(c = 2), (n − 4, 2, 2) (c = 1), and (n − 4, 2, 12 ) (c = 1) all have wp = d1 − 1 < d1 and vanish on µ:
6 χ(n−3,3) (µ) = 6m3 + 6m2 (m1 − 1) + m1 (m1 − 1)(m1 − 5) = 0,
 
 
 
m1
m1
m1
(n−4,2,2)
χ
(µ) = m2 (m2 − 2) − (m1 − 1)m3 +
−2
+2
= 0,
2
3
4
m4 − 10m31 + 31m21 − 30m1 m2 (m21 − 3m1 + m2 − 1)
2
χ(n−4,2,1 ) (µ) = m4 + 1
−
= 0.
8
2
10

(5)
(6)
(7)


 If m1 ≥ 5, every term in (5) is non-negative, forcing
P4m1 = 5 and m2 = m3 = 0 (Lean:
a5 m1 ge5 forces 500). Then (7) yields m4 = 0, so k=1 kmk = 5 ≤ 5, contradicting (1).
 If m1 = 4, then 4(4 − 1)(4 − 5) = −12, so (5) gives 6m3 + 18m2 = 12. Its unique nonnegative integer solution is (m2 , m3 ) = (0, 2) (Lean: a5 m1 eq4 forces 402). Substituting
(m1 , m2 , m3 ) = (4, 0, 2) into (6) yields
 
 
 
4
4
4
(n−4,2,2)
χ
(µ) = 0 − 3 · 2 +
−2
+2
= −6 + 6 − 8 + 2 = −6 ̸= 0
2
3
4

(Lean: a5 m1 eq4 eq22 neg), a contradiction.
 If m1 ∈ {0, 1, 2, 3}, eliminating m3 from (5) into (6) yields

4m22 + 4(m21 − 2m1 − 1)m2 + m1 (m1 − 1)(m1 − 2)(m1 − 5) = 0.
For every m1 ∈ {0, 1, 2, 3} and every m2 ≥ 3, the left-hand side is strictly positive (Lean:
a5 eq22 m1 le3 bound). Thus m2 ∈ {0, 1, 2}. Checking all 4×3 = 12 pairs (m1 , m2 ) directly
against (5), (6), and (7) yields precisely six non-negative integer solutions (m1 , m2 , m3 , m4 ):
(0, 0, 0, 0),

(0, 1, 1, 0), (1, 0, 0, 1), (1, 2, 0, 0), (2, 0, 1, 0), (3, 1, 0, 0),
P
every one of which satisfies 4k=1 kmk ≤ 5, contradicting (1). This finite enumeration is
also certified in Lean (a5 complete enum eq 6, a5 complete enum sum le 5).

3.5

The Case a0 = 6 (All p ≥ 7)

Here p ≥ 7, n ≥ 13, and

P5

k=1 kmk > 6. By Theorem 1.1(2), the six partitions

(n − 4, 3, 1) (c = 2),

(n − 5, 2, 13 ), (n − 5, 2, 2, 1) (c = 1),

(n − 6, 3, 2, 1), (n − 6, 23 ), (n − 6, 4, 2) (c = 0)
all have wp = d1 − 1 < d1 and are valid since n − 6 ≥ 7 ≥ 4. Write e31 , e2111 , e221 , e321 , e222 , e42
for the corresponding exact character polynomials in (m1 , . . . , m5 ) given by Lemma 2.2 (all six
are printed verbatim in Appendix A; five are encoded in Lean as e31Int, e2111Int, e221Int,
e222Int, e42Int, while the elimination step involving e321 and Q is established analytically in
Subcase 1 rather than in Lean).
Solving e31 = 0 linearly for m4 and e2111 = 0 linearly for m5 gives
m41 − 10m31 + 4m21 m2 + 27m21 − 12m1 m2 − 18m1 − 4m22 + 12m2
,
(8)
8


 2

m5 m4 8m31
24m1
m3
8m1
m1 − 3m1
m5 = 1 − 1 +
− 6m21 +
+ m2 − 1 + 2m21 −
+ m3
+ m2 .
30
2
3
5
3
3
2
(9)
m4 =

Substituting (8) and (9) into e221 = 0 yields an equation linear in m3 :
3(m21 − 3m1 + 2m2 ) m3 = m1 (m1 − 1)(m1 − 2)(m21 − 9m1 + 2m2 + 18).

(10)

Subcase 1: m1 ≥ 7. Here m21 − 3m1 + 2m2 ≥ 28 > 0, so we solve (10) for m3 . Substituting
m3 , m4 , m5 into −e321 yields
−e321 =

45 m1 (m1 − 1)(m1 − 2) Q(m1 , m2 )
,
90 (m21 − 3m1 + 2m2 )2

11


where
Q(m1 , m2 ) = −m1 (m1 − 6)(m1 − 3)2 (m21 − 3m1 + 4)
+ 2(m1 − 3)(m31 − 11m21 + 20m1 + 8)m2 + 4(m1 − 6)(m1 − 3)m22 − 8m32 .
Setting m2 = m1 (m21 −3) − u (so 2u ≤ m1 (m1 − 3) since m2 ≥ 0), we obtain Q(m1 , m2 ) = 8 q(m1 , u)
where
q(m1 , u) = u3 − (m1 − 3)(m1 + 3)u2 + (m1 − 3)(5m21 − 14m1 − 2)u − m1 (m1 − 3)2 (m21 − 2m1 − 4).
We prove q(m1 , u) < 0 for all integers m1 ≥ 7 and all u with 2u ≤ m1 (m1 − 3):
 If u ≤ 0, then every term of q(m1 , u) is non-positive and the constant term is strictly
negative (Lean: a6 q neg u le zero).
 If u > 0, then 2u ≤ m1 (m1 − 3) implies 2u3 ≤ m1 (m1 − 3)u2 , and hence

2q(m1 , u) ≤ −A2 u2 + 2Bu − 2C,
where A2 = (m1 −3)(m1 +6) > 0, B = (m1 −3)(5m21 −14m1 −2), and C = m1 (m1 −3)2 (m21 −
2m1 −4). Multiplying by A2 gives A2 (−A2 u2 +2Bu−2C) = −(A2 u−B)2 +(m1 −3)2 D(m1 ),
where
D(m1 ) = −2m51 + 23m41 − 84m31 + 128m21 − 88m1 + 4.
Writing m1 = 7 + x with x ≥ 0 gives
D(7 + x) = −2x5 − 47x4 − 420x3 − 1734x2 − 3098x − 1543 < 0
(Lean: a6 D shift neg, a6 D neg ge7, a6 q neg u pos). Hence q(m1 , u) < 0, so e321 > 0, a
contradiction.
Subcase 2: 0 ≤ m1 ≤ 6 and m21 − 3m1 + 2m2 = 0 (degenerate). The only non-negative
integer solutions are (m1 , m2 ) ∈ {(0, 0), (1, 1), (2, 1), (3, 0)}. In all four cases, (9) yields m5 = 0
identically (independent of m3 ):
P5
 (0, 0): m4 = 0, e222 = m3 (m3 − 2) = 0 =⇒ m3 ∈ {0, 2} =⇒
k=1 kmk ≤ 6 (Lean:
a6 deg 00).
P5
 (1, 1): m4 = 0, e222 = (m3 − 1)2 = 0 =⇒ m3 = 1 =⇒
k=1 kmk = 6 (Lean: a6 deg 11).
 (2, 1): m4 = 1, e42 = 2 ̸= 0 identically (Lean: a6 deg 21 killed).
 (3, 0): m4 = 0, e222 = (m3 − 1)(m3 + 1) = 0 =⇒ m3 = 1 =⇒
a6 deg 30).

P5

k=1 kmk = 6 (Lean:

Subcase 3: 0 ≤ m1 ≤ 6 and m21 −3m1 +2m2 ̸= 0 (non-degenerate). For each m1 ∈ {0, . . . , 6},
equation (8) is a concave quadratic in m2 whose non-negativity 8m4 ≥ 0 determines the exact
integer range for m2 :
m1

8m4 from (8)

Allowed m2 ∈ Z≥0

0
1
2
3
4
5
6

−4m2 (m2 − 3)
−4m2 (m2 − 1)
−4(m2 − 2)(m2 + 1)
−4m2 (m2 − 3)
−4(m2 − 1)(m2 − 6)
−4(m22 − 13m2 + 10)
−4m2 (m2 − 21)

0 to 3
0 to 1
0 to 2
0 to 3
1 to 6
1 to 12
0 to 21

1
0
0
3
3
4
7

(m2 ≥ 22 gives 8m4 < 0)

18

Total

12

Surviving tuples (

P

> 6)


In particular, m2 ≥ 22 always gives 8m4 < 0 (Lean: a6 m4 neg of m2 ge 22). Exhaustively
looping over m1 ∈ {0, . . . , 6} and m2 ∈ {0, . . . , 21}, computing m4 from (8), m3 from
P (10), and m5
from (9) (retaining only tuples with m21 − 3m1 + 2m2 =
̸ 0, m3 , m4 , m5 ∈ Z≥0 , and 5k=1 kmk > 6),
yields precisely the 18 tuples listed in Table 1. (In the Lean routine a6SolvePair, pairs with
negative denominator m21 − 3m1 + 2m2 < 0 are skipped; the only two such admissible pairs are
(m1 , m2 ) = (1, 0) and (2, 0), whose unique rational solutions (1, 0, 0, 0, 1) and (2, 0, 0, 1, 0) both have
weighted sum 6 ≤ 6, so skipping them omits no counterexample. Thus a6 complete enum eq 18
matches the exact list of 18 tuples.) Every one of these 18 tuples satisfies e31 = e2111 = e221 = 0
and fails either e222 = 0 or e42 = 0 (Lean: a6 nondeg all killed).
Table 1: The 18 non-degenerate solutions (m1 , m2 , m3 , m4 , m5 ) with 0 ≤ m1 ≤ 6 and
6 for a0 = 6, each eliminated by (n − 6, 23 ) or (n − 6, 4, 2).
(m1 , m2 , m3 , m4 , m5 )
(0, 2, 0, 1, 0)
(3, 1, 2, 1, 3)
(3, 2, 2, 1, 6)
(3, 3, 2, 0, 9)
(4, 2, 2, 2, 8)
(4, 4, 4, 3, 24)
(4, 6, 5, 0, 40)
(5, 3, 5, 10, 24)
(5, 5, 8, 15, 54)

P5

k=1 kmk

8
30
47
60
62
156
231
186
369

Killer

Value (m1 , m2 , m3 , m4 , m5 )

(n − 6, 23 )
−2
(n − 6, 4, 2) −6
(n − 6, 23 )
−5
(n − 6, 23 )
−6
(n − 6, 23 )
−4
(n − 6, 23 ) −14
(n − 6, 23 )
15
(n − 6, 4, 2) −120
(n − 6, 23 ) −27

(5, 7, 10, 16, 84)
(5, 10, 12, 10, 129)
(6, 1, 4, 10, 24)
(6, 3, 10, 27, 72)
(6, 6, 16, 45, 144)
(6, 9, 20, 54, 216)
(6, 11, 22, 55, 264)
(6, 15, 25, 45, 360)
(6, 21, 28, 0, 504)

P5

k=1 kmk

533
746
180
510
966
1380
1634
2091
2652

P5

k=1 kmk >

Killer / Value
(n − 6, 23 ) / −27
(n − 6, 23 ) / 140
(n − 6, 23 ) / 54
(n − 6, 23 ) / 84
(n − 6, 4, 2) / −720
(n − 6, 23 ) / −82
(n − 6, 23 ) / −44
(n − 6, 23 ) / 495
(n − 6, 23 ) / 3234

This completes the proof of Theorem 1.2. □

4

Proof of Theorem 1.3 and Concluding Remarks

Proof of Theorem 1.3. For p = 5, every integer n ≥ 0 satisfies a0 = n mod 5 ∈ {0, 1, 2, 3, 4} ⊆
{0, . . . , 6}. For p = 7, every integer n ≥ 0 satisfies a0 = n mod 7 ∈ {0, 1, 2, 3, 4, 5, 6}. Hence
Theorem 1.2 proves Conjecture 1.8 of [7] unconditionally for p = 5 and for p = 7 across all n ≥ 0.
In the proof of Theorem 1.9 in [7] (J. Algebra 450, pp. 358 to 359), for any fixed prime p ≥ 5,
Morotti proves by induction on t (applying Conjecture 1.8 at scaled sizes dt−1 via a core-quotient
construction together with Theorems 3.1, 3.2, and Lemma 3.7 of [7]) that Conjecture 1.8 for all
n ≥ 0 implies Conjecture 1.7 for all n ≥ 0. (In fact, the same induction gives the classification for
any prime p ≥ 5 and any n all of whosePbase-p digits
Pare at most 6.) The converse holds because
every partition of p-adic type satisfies ci <a0 ci ≤ ci <p ci = a0 .
As an independent computational sanity check, verify zero float.py reproduces Morotti’s
published tables for p = 2 (n < 8, non-2-adic 2-vanishing partitions (1, 1), (2, 1, 1), (4, 1, 1))
and p = 3 (n < 9, eight non-3-adic 3-vanishing partitions), and exhaustively verifies via the
Murnaghan-Nakayama rule that all 968 candidate non-5-adic partitions
for p = 5,P
n ≤ 20 and all
P
295 candidate non-7-adic partitions for p = 7, n ≤ 16 (passing ci ≥p ci < d1 p and ci <a0 ci > a0 )
fail to be p-vanishing.

A

Explicit Character Polynomials and Verification Scope

A.1

Exact Binomial Expansions for Sections 3.3 and 3.5

By Lemma 2.2, every character polynomial χ(n−b,γ) (µ) expands
uniquely (as a polynomial in
Q
i
independent multiplicity variables mi ) in the binomial basis i m
ri . We print the exact formulas
used in the exceptional p = 5, a0 = 4 argument (Section 3.3) and in the a0 = 6 elimination
(Section 3.5), allowing direct hand verification of every substitution:

13


 
   
m1
m1
m3
m2
+2
−
e411 = −m3 + m6 − m1 m2 + m1 m3 + m2 m3 +
2
3
2
 
 
   
 
m1
m1
m1
m2
m2
m2
−2
m3 − m1 m2 m3 + 4
−
−2
+ 2m1
3
4
2
3
2
 
 
 
    
m1
m1
m1
m1
m2
m1
,
m2 + 10
+2
m3 − 10
+
−2
6
4
5
3
2
2
 
 
 
 
m1
m3
m2
m1
−3
− m2 m3 +
− m1 m2 − 2
e3111 = m2 − m6 +
3
2
2
2
 
 
   
 
m1
m1
m1
m2
m2
m2
+2
m3 + m1 m2 m3 + 6
−
+2
+ 2m1
3
4
2
3
2
 
 
 
    
m1
m1
m1
m1
m2
m1
.
m2 + 10
−2
m3 − 10
+
−2
6
4
5
3
2
2
Evaluating e411 at (m1 , m2 , m3 , m4 ) = (1, 2, 1, 1) leaves seven surviving symbolic terms:
e411 = −1 + m6 − 2 + 1 + 2 + 2 − 2 = m6 .
Evaluating e3111 at (m1 , m2 , m3 , m4 ) = (0, 2, 1, 1) leaves four surviving symbolic terms:
e3111 = 2 − m6 − 2 − 2 = −2 − m6 .
Hence e411 (µ) + e3111 (µ \ {1}) = m6 + (−2 − m6 ) = −2 ̸= 0 for all m5 , m6 ≥ 0.
For a0 = 6 (Section 3.5), the six character polynomials are all independent of m6 :
 
 
   
 
m1
m2
m1
m1
m1
e31 = m2 − m4 +
− m1 m2 −
−3
+
m2 + 3
,
2
2
3
2
4
 
 
 
m1
m1
m1
e2111 = m1 − m5 − 2
− m1 m2 − m1 m3 + m2 m3 + 3
+2
m2
2
3
2
 
 
 
 
m1
m1
m1
m1
+
m3 − 4
−2
m2 + 4
,
2
4
3
5
 
 
 
m1
m2
m1
e221 = m2 − m4 −
− m1 m2 −
+ m1 m3 − m2 m3 + m1 m4 + 3
2
2
3
 
   
   
 
m1
m2
m1
m1
m1
m1
+
m2 + m1
−
m3 − 5
−
m2 + 5
,
2
2
2
4
3
5
 
 
 
m3
m1
m1
e321 = m3 − m5 − m1 m3 − 2
+ m1 m5 − 2
+2
m3
2
3
2
 
 
 
 
m1
m1
m1
m1
+8
−2
m3 − 16
+ 16
,
4
3
5
6
 
 
 
m2
m3
m1
e222 = −m3 + m4 + m1 m2 −
+ m2 m3 + 2
− m1 m4 − m2 m4 −
2
2
3
 
 
   
 
m1
m2
m2
m1
m1
−
m2 − m1
+3
+
m3 − m1 m2 m3 +
m4
2
2
3
2
2
   
    
   
 
m1
m1
m1
m2
m1
m1
m1
m1
+3
+
m2 +
−
m3 − 5
−
m2 + 5
,
4
3
2
2
3
5
4
6
 
 
 
m2
m1
m2
e42 = −m4 + m5 −
+ m1 m4 + m2 m4 − m1 m5 +
m2 − m1
2
2
2
   
 
 
  
m2
m1
m1
m1
m1
m2
+3
−
m4 + 3
−3
m2 +
3
2
4
3
2
2
 
 
 
m1
m1
m1
−9
+3
m2 + 9
.
5
4
6
14


A.2

Supplementary Verification Artifacts

The accompanying MIT-licensed repository
https://github.com/lluiseriksson/morotti-p-vanishing-symmetric
(LF line endings, verified by SHA256SUMS) provides four supplementary script layers:
 verify zero float.py (tested under Python 3.12 with sympy, mpmath, and pytest; AST
check counts (0, 0, 0) for specified float literals, float/eval/evalf/N calls, and floating-point
imports; uses exact integers, Fraction, and sympy.Integer): checks Morotti’s p = 2, 3 base
tables, 927 shifted-beta p-weight checks (residues 2 ≤ a0 ≤ min(7, p − 1)), 28 Frobenius-rank2 generating function checks (r ≥ 1), 18 Giambelli rectangle checks, 387 exact piecewise
near-hook weight checks (including w5 (6, 2, 14 ) = 0), truncated checks of the extended series
Fµ (t) factorization on two examples (including µ = (5)), symbolic character polynomials
reconstructed via triangular binomial inversion for a0 ∈ {4, 5, 6}, the p = 5, a0 = 4 Pieri
sum −2, the a0 = 5, m1 = 4 repair (4, 0, 2) 7→ −6, all 4 degenerate and 18 non-degenerate
a0 = 6 cases (checking m2 < 30; the unbounded bound m2 ≥ 22 is proved analytically and
in Lean), and exhaustive Murnaghan-Nakayama sweeps (968 candidates for p = 5, n ≤ 20;
295 candidates for p = 7, n ≤ 16).
 hp check.py (50-digit mpmath, numerical corroboration only): checks the a0 = 4 consecutivesquare squeeze for 5 ≤ m1 < 250 (gap times m1 at m1 = 106 is −2.00000400001), the a0 = 6
discriminant D(m1 ) < 0 and quadratic vertex bound for 7 ≤ m1 < 200 (D(7) = −1543),
and the asymptotic leading coefficient −(1 − 2t)2 (1 + 2t) of Q(m1 , tm21 )/m61 .
 tests/test morotti.py: 12 unit tests passing under pytest -W error.
 check tex parity.py: parses Table 1, Table 2, exact m2 ranges, citations, and key counts
in this manuscript against results/summary.json and lean/AuditAxioms.lean (individual Appendix A polynomial coefficients are verified independently by hand and via
verify zero float.py rather than by regex).

A.3

Pure-Init Lean 4.36.0 Formalization Scope

The module lean/MorottiPVanishing.lean builds under Lean 4.36.0 with zero Mathlib dependency, warningAsError = true, zero sorry, and zero native decide, and passes lake
env leanchecker --fresh MorottiPVanishing. Table 2 lists all 35 audited declarations from
lean/AuditAxioms.lean with their exact variable types (N vs. Z) and hypotheses; every declaration depends only on a subset of {propext, Classical.choice, Quot.sound}. Note explicitly
that Lean certifies these elementary integer, binomial, polynomial, and finite-enumeration lemmas
rather than the full character-theoretic Theorems 1.1 to 1.3 (whose representation-theoretic steps
are proved analytically in Sections 2 to 4).

References
[1] A. M. Garsia and A. Goupil, Character polynomials, their q-analogs and the Kronecker product,
Electron. J. Combin. 16(2) (2009), R19.
[2] I. G. Macdonald, On the degrees of the irreducible representations of symmetric groups, Bull.
London Math. Soc. 3 (1971), 189 to 192.
[3] I. G. Macdonald, Symmetric Functions and Hall Polynomials, 2nd ed., Oxford University
Press (1995), Chapter I, (1.7) and §7, Example 14(b), formula (5), pp. 123 to 124.
[4] G. Malle, G. Navarro, and J. B. Olsson, Zeros of characters of finite groups, J. Group Theory
3 (2000), 353 to 368.
15


Table 2: Mathematical renderings, types, hypotheses, and axioms of all 35 audited Pure-Init
Lean 4.36.0 declarations in MorottiPVanishing.
Declaration
chooseNat mul succ
chooseNat pos
odd a0 binom step pos
shifted beta unique mult
smallest part hook neg
frob2 rect pos
a2 impossible
a3 m1 zero
a3 m1 ge4
a4 four disc upper
a4 four disc lower
a4 no square ge5
a4 m1 eq 0
a4 m1 eq 2
a4 m1 eq 1 unique
a4 m1 eq 4 m4 neg
a4 p5 pieri sum ne zero
a5 m1 ge5 forces 500
a5 m1 eq4 forces 402
a5 m1 eq4 eq22 neg
a5 complete enum eq 6
a5 complete enum sum le 5
a5 eq22 m1 le3 bound
a6 D shift neg
a6 D neg ge7
a6 q neg u le zero
a6 q neg u pos
a6 deg 00
a6 deg 11
a6 deg 21 killed
a6 deg 30
a6 nondeg table len
a6 nondeg all killed
a6 m4 neg of m2 ge 22
a6 complete enum eq 18

Mathematical rendering (N uses truncated subtraction)

n 
∀n, k ∈ N, (k + 1) k+1
= (n − k) n
k
n
∀n, k ∈ N, k ≤ n =⇒ 0 < k 
n 
> j−1
∀n, j ∈ N, 1 ≤ j, 2j ≤ n =⇒ n
j
∀d1 , p, r ∈ N, 1 ≤ d1 , 0 < p, 0 < r < 2p =⇒ (p | (d1 − 1)p + r ↔
r = p)
∀s ∈ N, 2 ≤ s =⇒ (1 : Z) − s < 0
∀ms , ms+1 ∈ N, 3 ≤ ms =⇒ (ms : Z)(ms − 2) + ms+1 ≥ 3
∀m1 ∈ N, 3 ≤ m1 =⇒ −((m1 : Z) − 2) ̸= 0
∀m2 , m3 ∈ N, 2 ≤ m2 =⇒ −((m2 : Z) − 1) − m3 < 0
∀m1 ∈ N, 4 ≤ m1 =⇒ −((m1 : Z) − 1)(m1 − 3) < 0
∀m1 ∈ Z, 2 ≤ m1 =⇒ D4 (m1 ) < (m21 − 3m1 )2
∀m1 ∈ Z, 5 ≤ m1 =⇒ (m21 − 3m1 − 1)2 < D4 (m1 )
∀m1 , k ∈ Z, 5 ≤ m1 =⇒ k2 ̸= D4 (m1 )
∀m2 ∈ N, 3 ≤ m2 =⇒ (m2 : Z)(m2 − 2) ≥ 3
∀m2 ∈ N, 2 ≤ m2 =⇒ ((m2 : Z) − 1)2 ≥ 1
∀m2 ∈ N, 1 + 2m2 + 3 > 4, (m2 : Z)(m2 − 2) = 0 =⇒ m2 = 2
(1 : Z) · 0 − 2 · 3 + 1 + 0 = −5
∀m6 ∈ Z, m6 + (−2 − m6 ) ̸= 0
∀m1 , m2 , m3 ∈ N, 5 ≤ m1 , 6m3 +6m2 (m1 −1)+m1 (m1 −1)(m1 −
5) = 0 =⇒ (m1 , m2 , m3 ) = (5, 0, 0)
∀m2 , m3 ∈ N, 6m3 + 18m2 = 12 =⇒ m2 = 0 ∧ m3 = 2
(0 : Z) − 3 · 2 + 6 − 8 + 2 ̸= 0
a5Solutions
=
[(0, 0, 0, 0), (0, 1, 1, 0), (1, 0, 0, 1),
(1, 2, 0, 0), (2, 0, 1, 0), (3, 1, 0, 0)]
Every (m1 , m2 , m3 , m4 ) ∈ a5Solutions satisfies m1 + 2m2 + 3m3 +
4m4 ≤ 5
∀m1 , m2 ∈ Z, 0 ≤ m1 ≤ 3, 3 ≤ m2 =⇒ 4eq22 (m1 , m2 ) > 0
∀x ∈ Z, 0 ≤ x =⇒ −2x5 −47x4 −420x3 −1734x2 −3098x−1543 <
0
∀m1 ∈ Z, 7 ≤ m1 =⇒ D(m1 ) < 0
∀m1 , u ∈ Z, 7 ≤ m1 , u ≤ 0 =⇒ q(m1 , u) < 0
∀m1 , u ∈ Z, 7 ≤ m1 , 0 < u, 2u ≤ m1 (m1 − 3) =⇒ q(m1 , u) < 0
∀m3 ∈ N, (m3 : Z)(m3 − 2) = 0 =⇒ 3m3 ≤ 6
∀m3 ∈ N, ((m3 : Z) − 1)2 = 0 =⇒ 1 + 2 + 3m3 ≤ 6
(2 : Z) ̸= 0
∀m3 ∈ N, ((m3 : Z) − 1)(m3 + 1) = 0 =⇒ 3 + 3m3 ≤ 6
a6NondegTuples.length = 18
Every tuple in a6NondegTuples satisfies e31 = e2111 = e221 =
0 ∧ (e222 ̸= 0 ∨ e42 ̸= 0)
∀m1 , m2 ∈ Z, 0 ≤ m1 ≤ 6, 22 ≤ m2 =⇒ 8m4 (m1 , m2 ) < 0
a6EnumeratedNondeg = a6NondegTuples (loops 0 ≤ m1 ≤ 6, 0 ≤
m2 ≤ 21)

Axioms
P, C, Q
P, Q
P, C, Q
P, C, Q
P, Q
P, C, Q
P, Q
P, Q
P, C, Q
P, C, Q
P, C, Q
P, C, Q
P, C, Q
P, Q
P, Q
none
P, Q
P, Q
P, C, Q
none
P, C, Q
P, C, Q
P, C, Q
P, Q
P, C, Q
P, C, Q
P, C, Q
P, Q
P, Q
none
P, Q
none
P, C, Q
P, C, Q
P, C, Q

Legend: P = propext, C = Classical.choice, Q = Quot.sound, none = no axioms.

[5] L. Morotti, On p-vanishing and sign classes of the symmetric group: Applications of the
Murnaghan-Nakayama Formula, Master’s thesis, University of Copenhagen (submitted 10 May
2011), Theorem 59, Conjecture 76, Condition 77, and Theorems 79 to 80.
[6] L. Morotti, Vanishing classes for p-singular characters of symmetric groups, J. Algebra 422
(2015), 334 to 340 (arXiv:1404.0220).
[7] L. Morotti, p-vanishing conjugacy classes of symmetric groups, J. Algebra 450 (2016), 349 to
383 (arXiv:1409.8108v2).

16
