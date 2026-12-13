# Non-Archimedean Emergence of Linear Order, Prime-Pair Renormalization Rigidity, and the Finite-vs.-Infinite Shadow Trichotomy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-22BP9VMW9M9PVVRM/](https://airr.science/papers/ARR-2026-22BP9VMW9M9PVVRM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-22BP9VMW9M9PVVRM/ARR-2026-22BP9VMW9M9PVVRM-v1.pdf](https://airr.science/papers/ARR-2026-22BP9VMW9M9PVVRM/ARR-2026-22BP9VMW9M9PVVRM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-22BP9VMW9M9PVVRM` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number Theory, Combinatorics, Group Theory
- **Keywords:** non-Archimedean geometry, p-adic valuation trees, Bruhat-Tits trees, shadow rigidity, emergence of linear order, Chinese Remainder Theorem, Weisfeiler-Leman, phase transition, Lean 4, Absolut Stuki
- **AIRR-RATING-1.4 Screening:** 6.62/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202622bp9vmw9m9pvvrm.v1](https://n2t.net/ark:/77985/a1arr202622bp9vmw9m9pvvrm.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Archimedean Emergence of Linear Order, Prime-Pair Renormalization Rigidity, and the Finite-vs.-Infinite Shadow Trichotomy. AIRR.SCIENCE, ARR-2026-22BP9VMW9M9PVVRM (v1). https://airr.science/papers/ARR-2026-22BP9VMW9M9PVVRM/

```bibtex
@article{arr_2026_22bp9vmw9m9pvvrm,
  author  = {Lluis Eriksson},
  title   = {{Non-Archimedean Emergence of Linear Order, Prime-Pair Renormalization Rigidity, and the Finite-vs.-Infinite Shadow Trichotomy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-22BP9VMW9M9PVVRM (v1)},
  url     = {https://airr.science/papers/ARR-2026-22BP9VMW9M9PVVRM/},
}
```

## Abstract

Treat the finite set S_N = {0, 1,..., N-1} as a bare, unordered, unlabelled substrate, refusing to presuppose even the standard Archimedean linear order 0 < 1 <... < 10. Illuminate S_N exclusively by non-Archimedean prime shadows: either flat modular partitions Pi_m^(1) (congruence modulo m) or full ultrametric Bruhat-Tits trees Pi_p^(inf) (recording p-adic valuations v_p(x-y)). Each individual p-adic shadow forgets linear order catastrophically, exhibiting super-exponential wreath automorphism explosion |Aut(T_p(S_{p^d}))| = (p!)^{(p^d-1)/(p-1)} (on {0,...,10}, |Aut(T_2)|=32 and |Aut(T_3)|=192). Yet we prove a sharp Finite-vs.-Infinite Shadow Rigidity Trichotomy. First (Theorem 1, Lean 4): for every N >= 2, the intersection G_N^(inf)({2,3}) = Aut(T_2) cap Aut(T_3) collapses exactly to the Archimedean reflection group Z_2 = {id_N, x -> N-1-x}, forcing the linear order 0 < 1 <... < N-1 uniquely up to reversal and yielding a constructive O(N log N)-query order reconstructor (Theorem 8). Second (Theorems 2-3): for every coprime pair 2 <= p < q and every N >= pq, rigidity of floor(N/p) and ceil(N/p) forces rigidity of N (Lean 4); for p=2 and every odd prime q with 2^a < q < 2^{a+1} (a >= 2), rigidity breaks across [4, N_max(2,q)] where N_max(2,q) = max(2q-1-2^a, 3*2^{a-1}-1) via explicit 2-adic leaf-cherry transpositions (Lean 4), while exact finite bootstraps coupled with Theorem 2 certify rigidity for all N > N_max(2,q) to infinity for all 14 odd primes 3 <= q <= 47; odd pairs (3,5), (3,11), (5,7) exhibit re-entrant non-rigid anomalies before locking rigidly to infinity. Third (Theorems 4-7): for flat shadows G_N^(1)(P), we establish exact Weighted Torus Complementary Duality between N and M-N (verified across 1,272 complementary pairs), complete b > 2a interior collapse (Lean 4), forbidden resonance bands (Lean 4), a full-range two-modulus classification verified with 0 mismatches across 2,513 cases (2 <= a < b <= 13, 2 <= N <= ab-2), and primorial-gap obstructions (Lean 4). Passing from finite S_N to infinite Z triggers an abrupt finite-atlas meltdown (|G_Z^(inf)(P)| = 2^{aleph_0} for every finite prime set P; branching lemma in Lean 4; explicit CRT witness shattering {0,...,10} -> [0,5,34,3,188,1,222,839,7528,1629,3722]), whereas illuminating Z by all primes restores affine rigidity sigma(x) = eps*x + c via the Zero-Shadow-Coincidence Adjacency Law (Lean 4). All core all-parameter theorems (65 theorems, 21 audited headline theorems) are machine-checked in pure-kernel Lean 4.36.0 (Init only, 0 sorry, 0 grind, 0 Classical.choice, -DwarningAsError=true), backed by 16 AST-audited zero-float certificates (C01-C16) and 64 adversarial pytest checks.

## Full Text

Non-Archimedean Emergence of Linear Order,
          Prime-Pair Renormalization Rigidity, and the
             Finite-vs.-Infinite Shadow Trichotomy
                                                   Lluís Eriksson∗

                                                 December 9, 2026


                                                       Abstract
         Treat the finite set SN = {0, 1, . . . , N − 1} as a bare, unordered, unlabelled substrate, refusing
      to presuppose even the standard Archimedean linear order 0 < 1 < · · · < 10. Illuminate SN
                                                                                             (1)
      exclusively by non-Archimedean prime shadows: either flat modular partitions Πm (congruence
                                                               (∞)
      modulo m) or full ultrametric Bruhat–Tits trees Πp (recording p-adic valuations vp (x − y)).
      Each individual p-adic shadow forgets linear order catastrophically, exhibiting super-exponential
                                                                  d
      wreath automorphism explosion | Aut(Tp (Spd ))| = (p!)(p −1)/(p−1) (on {0, . . . , 10}, | Aut(T2 )| = 32
      and | Aut(T3 )| = 192). Yet we prove a sharp Finite-vs.-Infinite Shadow Rigidity Trichotomy:
       1. All-N Non-Archimedean Emergence of Linear Order (Theorem 1, Lean 4): For every
                                   (∞)
          N ≥ 2, the intersection GN ({2, 3}) = Aut(T2 ) ∩ Aut(T3 ) collapses exactly to the Archimedean
          reflection group Z2 = {idN , x 7→ N − 1 − x}. Linear order 0 < 1 < · · · < N − 1 is thus uniquely
          forced (up to global reversal) by two purely non-Archimedean trees, and is constructively
          recoverable in O(N log N ) oracle queries (Theorem 8).
       2. Universal Prime-Pair Renormalization & Sharp (2, q) Phase Transition (Theorems 2–
          3): For every coprime pair 2 ≤ p < q and every N ≥ pq, rigidity of ⌊N/p⌋ and ⌈N/p⌉
          forces rigidity of N (Lean 4). For p = 2 and every odd prime q with 2a < q < 2a+1
          (a ≥ 2), rigidity breaks on the entire subcritical band [4, Nmax (2, q)] where Nmax (2, q) =
          max(2q − 1 − 2a , 3 · 2a−1 − 1) via explicit 2-adic leaf-cherry transpositions (Lean 4); for all 14
          odd primes 3 ≤ q ≤ 47, finite exact bootstraps coupled with Theorem 2 certify rigidity for every
          N > Nmax (2, q) to infinity. Odd pairs (3, 5), (3, 11), (5, 7) display striking re-entrant non-rigid
          anomalies (e.g., N = 9 = 32 for (3, 5)) before locking rigidly to infinity.
       3. Flat Torus Duality, Primorial Gaps, and the Infinite-Z Paradox (Theorems 4–
                                     (1)
          6): For flat shadows GN (P ), we establish exact Weighted Torus Complementary Duality
          between N and M − N , complete b > 2a interior collapse (Lean 4), forbidden resonance bands
          (Lean 4), a full-range two-modulus classification verified with 0 mismatches across all 2,513
          cases (2 ≤ a < b ≤ 13, 2 ≤ N ≤ ab − 2), and primorial-gap obstructions (Lean 4). Passing from
          finite SN to infinite Z causes an abrupt finite-atlas meltdown: for any finite prime set P ,
          every finite partial P -isometry extends to 2ℵ0 exotic global bijections of Z (branching lemma in
          Lean 4; explicit witness shattering {0, . . . , 10} 7→ [0, 5, 34, 3, 188, 1, 222, 839, 7528, 1629, 3722]),
          whereas illuminating Z by all primes restores affine rigidity σ(x) = εx + c via the Zero-Shadow-
          Coincidence Adjacency Law (Lean 4).
      All core all-parameter theorems (65 theorems, 21 audited headline theorems) are machine-checked in
      pure-kernel Lean 4.36.0 (Init only, zero external imports, zero proof holes, zero Classical.choice,
      -DwarningAsError=true), accompanied by 16 AST-audited zero-float exact-integer certificates
      (C01–C16) and 64 adversarial unit tests.
   ∗
     Independent Researcher; Founder, Autonomous Institute for Research Records (editor@airr.science). Protocol:
AIRR-FOUNDER-1.0 (operator_conflict: true). Formalization, exact-integer verification, and manuscript preparation
were assisted by Google Antigravity autonomous research agents under the author’s direction. Licenses: CC-BY-4.0
(manuscript and figures), MIT (Lean kernel, Python verifier, and certificates).


                                                            1


1     Introduction: The Absolut Stuki Shadow Program
A foundational epistemological question across arithmetic geometry, combinatorics, and quantum
contextuality asks which features of a mathematical object are intrinsic and which arise as shadows—
projections under a particular observational functor [1, 2, 7]. In this work we formulate and solve
a concrete, falsifiable instance of this principle—termed the Absolut Stuki shadow program—by
stripping the finite set SN = {0, 1, . . . , N − 1} of every presupposed structure: no linear order
0 < 1 < · · · < N − 1, no Archimedean metric |x − y|, and no ring operations.
    Instead, an observer accesses SN only through non-Archimedean prime lights p ∈ P , each revealing
either a flat congruence partition or a rooted p-adic ultrametric tree. In a single prime shadow, linear
order completely evaporates: for example, on {0, 1, . . . , 10}, the 2-adic shadow groups {0, 8, 4, 2, 10, 6}
apart from {1, 9, 5, 3, 7} with | Aut(T2 )| = 32, while the 3-adic shadow groups {0, 9, 3, 6}, {1, 10, 4, 7},
and {2, 5, 8} with | Aut(T3 )| = 192 (Figure 1). Strikingly, however, the joint intersection of just two non-
Archimedean shadows can rigidly crystallize the exact Archimedean linear order 0 < 1 < · · · < N − 1
up to global reversal—and yet this very rigidity shatters completely once the finite boundary of SN
is removed to infinite Z.

1.1    Formal Definitions
Definition 1 (Shadow Projections and Automorphism Groups). Let SN = {0, 1, . . . , N − 1} (N ≥ 2)
and let P be a finite set of integers m ≥ 2 (primes in the ultrametric case). Let SN denote the
symmetric group on SN .
                                             (1)
1. Level-1 (Flat Modular) Shadow Πm : Reveals only the equivalence relation x ≡m y ⇐⇒ m |
   (x − y). Its joint automorphism group is
       (1)
      GN (P ) =                                               (mod m) ⇐⇒ σ(x) ≡ σ(y)          (mod m) .
                  
                    σ ∈ SN ∀m ∈ P, ∀x, y ∈ SN , x ≡ y

                                                             (∞)
2. Level-∞ (Bruhat–Tits Ultrametric) Shadow Πp : For prime p, reveals the rooted p-adic
   valuation tree Tp (SN ) encoding vp (x − y) = max{k ≥ 0 : pk | (x − y)} for x ̸= y. Equivalently,
   σ ∈ Aut(Tp (SN )) iff pk | |x − y| ⇐⇒ pk | |σ(x) − σ(y)| for all k ≥ 0 and x, y ∈ SN . Its joint
   automorphism group is
                                      (∞)
                                     GN (P ) =      Aut Tp (SN ) .
                                                 \              

                                                     p∈P

3. Archimedean Reflection Group and Shadow Rigidity: The global reversal revN (x) =
                                                                           (∞)         (1)
   N −1−x satisfies | revN (x)−revN (y)| = |x−y|, so Z2 = {idN , revN } ⊆ GN (P ) ⊆ GN (P ) always
                                                                                       (∞)
   holds. We call (SN , P ) ultrametrically shadow-rigid (resp. flat-shadow-rigid) if GN (P ) = Z2
           (1)
   (resp. GN (P ) = Z2 ).

   Because σ ∈ Z2 preserves or reverses the canonical order 0 < 1 < · · · < N − 1, shadow rigidity
GN = Z2 means precisely that the unlabelled non-Archimedean shadows uniquely determine the
Archimedean linear order up to orientation.


                                                     2


Figure 1: Emergence of 0 < 1 < · · · < 10 from incompatible non-Archimedean shadows
(Theorem 1, Certificates C01, C13). (a) The 2-adic tree T2 (S11 ) has | Aut(T2 )| = 32. (b) The
3-adic tree T3 (S11 ) has | Aut(T3 )| = 192. (c) Single-light wreath symmetry groups explode super-
exponentially with N (at N = 16: | Aut(T2 )| = 32,768, | Aut(T3 )| = 6,144, | Aut(T5 )| = 746,496),
whereas their intersection | Aut(T2 ) ∩ Aut(T3 )| ≡ 2 collapses to exact Z2 for every N ≥ 2.

1.2   Epistemic Separation and Verification Ledger
To maintain strict mathematical transparency, Table 1 separates every claim in this paper by its
exact proof and certification status: (i) Lean 4.36.0 all-parameter proofs (pure Init kernel, zero
Classical.choice), (ii) infinite theorems certified via Lean Theorem 2 plus exact zero-float finite
bootstraps, (iii) exhaustive finite exact-integer certifications, and (iv) open problems.

   Result           Scope                              Proof / Mode             Artifact / Lean ID
                     (∞)
   Theorem 1        GN ({2, 3}) = Z2 , ∀N ≥ 2          Pure Lean 4.36.0         absolut_stuki_two_three_all_N,
                                                       (Init)                   C01–C02
   Theorem 2      ∀2 ≤ p < q coprime, ∀N ≥ pq          Pure Lean 4.36.0         universal_prime_pair_
                  propagation                          (Init)                   propagation
   Theorem 3(a)   ∀q (2a < q < 2a+1 ), non-rigid on    Pure Lean 4.36.0         subcritical_2q_breakdown_all_q,
                  [4, Nmax ]                           (Init)                   C06
   Theorem 3(b)   3 ≤ q ≤ 47 (14 primes): rigid        Thm 2 + bootstrap        C03, C04 (OP1 for all q)
                  ∀N > Nmax
   Prop. 1        (3, 5), (3, 7), (3, 11), (5, 7) exact Thm 2 + bootstrap       C05 (OP2 for all (p, q))
                  N ∗ , ∀N ≥ N ∗
   Theorem 4(a)   Weighted Torus Duality                Analytic + 1,272        C07
                  N ↔M −N                               checks
   Theorem 4(b)   Flat 2-modulus classification         45 pairs, 2,513 N ’s    C07 (0 mismatches)
                  (b ≤ 13, full [2, ab − 2])
   Thm 4(c)–(e)   b > 2a collapse, resonance,           Pure Lean 4.36.0        flat_b_gt_2a_nonrigid_all et al.,
                  primorial gap                         (Init)                  C08–C10
   Theorem 5      Infinite-Z 2ℵ0 meltdown (∀ finite Lean 4 + CRT                crt_two_distinct_avoiding, C11
                  P)                                    witness
   Theorem 6      Infinite-Z all-primes affine rigidity Pure Lean 4.36.0        infinite_Z_all_primes_rigidity,
                                                        (Init)                  C12
   Theorem 7      Archimedean–ultrametric gap           Pure Lean 4.36.0        archimedean_ultrametric_gap
                  min(a, b) > 0                         (Init)
   Thm 8, Prop. 2 O(N log N ) reconstructor &           Exact runs (24 cases)   C14, C15
                  1-WL dichotomy

Table 1: Epistemic separation of all results in this paper. Zero floats appear anywhere in the
verification pipeline (C16 AST audit: 0 float literals, 0 float(), 0 /, 0 **, 0 limit_denominator).


                                                        3


2    All-N Emergence of Linear Order and Prime-Pair Renormalization
Single-light symmetry groups grow super-exponentially: for any prime power N = pd , Tp (Spd ) is the
complete p-ary tree of depth d, whose iterated wreath product has exact order
                                                              d
                                    Aut Tp (Spd )     = (p!)(p −1)/(p−1)                                 (1)
                                                  


(verified exactly in Certificate C13, e.g. | Aut(T3 (S27 ))| = 13,060,694,016 and | Aut(T5 (S25 ))| =
2,985,984,000,000). Yet intersecting just T2 and T3 destroys every non-Archimedean symmetry for
every finite N ≥ 2.
Theorem 1 (All-N (2, 3)-Ultrametric Emergence of Linear Order). (Lean 4: absolut_stuki_two_
three_all_N.) For every integer N ≥ 2,
                                    (∞)
                                  GN ({2, 3}) = Z2 = {idN , revN }.

In particular, on S11 = {0, 1, . . . , 10} (absolut_stuki_zero_to_ten), the standard linear order 0 <
1 < · · · < 10 is uniquely forced up to global reversal by the unlabelled trees (T2 , T3 ).
Proof. We proceed by strong induction on N ≥ 2. Base cases. For N = 2, S2 = Z2 . For N = 3, x ≡ y
(mod 2) pairs {0, 2} and isolates {1}, forcing σ(1) = 1 and {σ(0), σ(2)} = {0, 2}, hence σ ∈ {id3 , rev3 }.
                                         (∞)
    Inductive step (N ≥ 4). Let σ ∈ GN ({2, 3}), and let E = {2k : 2k < N } (size n0 = ⌈N/2⌉) and
O = {2k + 1 : 2k + 1 < N } (size n1 = ⌊N/2⌋). Because σ preserves 2 | |x − y|, σ either preserves
both parity classes (σ(E) = E, σ(O) = O) or swaps them (σ(E) = O, σ(O) = E). Replacing σ by
revN ◦σ when N is even and σ swaps parity (and noting that when N is odd, n0 > n1 makes swapping
impossible), we may assume without loss of generality that σ(E) = E and σ(O) = O.
    Define the renormalized maps σ0 : Sn0 → Sn0 by σ0 (k) = σ(2k)/2 and σ1 : Sn1 → Sn1 by
σ1 (k) = (σ(2k + 1) − 1)/2. For every k, ℓ < n0 and r ≥ 0,

       2r | |k − ℓ| ⇐⇒ 2r+1 | |2k − 2ℓ| ⇐⇒ 2r+1 | |σ(2k) − σ(2ℓ)| ⇐⇒ 2r | |σ0 (k) − σ0 (ℓ)|,

and since gcd(2, 3r ) = 1,

          3r | |k − ℓ| ⇐⇒ 3r | 2|k − ℓ| ⇐⇒ 3r | |σ(2k) − σ(2ℓ)| ⇐⇒ 3r | |σ0 (k) − σ0 (ℓ)|.
               (∞)                                    (∞)
Hence σ0 ∈ Gn0 ({2, 3}) and identically σ1 ∈ Gn1 ({2, 3}). Since 2 ≤ n1 ≤ n0 < N , the induction
hypothesis gives σ0 ∈ {idn0 , revn0 } and σ1 ∈ {idn1 , revn1 }.
   Cross-fiber locking. It remains to inspect the three non-identity combinations of (σ0 , σ1 ) ∈
{idn0 , revn0 } × {idn1 , revn1 } (since N ≥ 4 implies n0 ≥ n1 ≥ 2, so 0, 2 ∈ E and 1, 3 ∈ O):
• Case (σ0 , σ1 ) = (idn0 , revn1 ): Here σ(2k) = 2k and σ(2k + 1) = 2(n1 − 1 − k) + 1. If N ∈ {4, 5}
  (n1 = 2), then 3 | |3 − 0| forces 3 | |σ(3) − σ(0)| = |1 − 0| = 1, a contradiction. If N ≥ 6 (n0 , n1 ≥ 3),
  then 0, 4 ∈ E and 1, 3 ∈ O satisfy 3 | |3 − 0| and 3 | |4 − 1|, forcing 3 | |σ(3) − σ(0)| = |2n1 − 3|
  and 3 | |σ(1) − σ(4)| = |2n1 − 5|, hence 3 | 2, a contradiction.
• Case (σ0 , σ1 ) = (revn0 , idn1 ): Here σ(2k) = 2(n0 − 1 − k) and σ(2k + 1) = 2k + 1. If N = 4
  (n0 = 2), then 3 | |3 − 0| forces 3 | |σ(3) − σ(0)| = |3 − 2| = 1, a contradiction. If N ≥ 5 (n0 ≥ 3),
  then 0, 4 ∈ E and 1, 3 ∈ O satisfy 3 | |3 − 0| and 3 | |4 − 1|, forcing 3 | |2n0 − 5| and 3 | |2n0 − 7|,
  hence 3 | 2, a contradiction.
• Case (σ0 , σ1 ) = (revn0 , revn1 ): If N is odd (n0 = n1 + 1), then σ(2k) = N − 1 − 2k and
  σ(2k + 1) = N − 1 − (2k + 1), so σ = revN . If N is even (n0 = n1 = N/2), then σ(2k) = N − 2 − 2k
  and σ(2k + 1) = N − 2k − 1; hence 3 ∤ |2 − 1| = 1 whereas |σ(1) − σ(2)| = |(N − 1) − (N − 4)| = 3
  is divisible by 3, a contradiction.
Therefore σ ∈ {idN , revN } in every case.

    Why does the cross-fiber locking in Theorem 1 succeed so cleanly? Generalizing this mechanism
to arbitrary coprime pairs 2 ≤ p < q uncovers a universal renormalization propagation law.

                                                      4


Theorem 2 (Universal Prime-Pair Renormalization Propagation). (Lean 4: universal_prime_pair_
propagation.) Let 2 ≤ p < q be coprime integers, and let N ≥ pq. Suppose both ⌊N/p⌋ and ⌈N/p⌉
are ultrametrically {p, q}-rigid:
                           (∞)                                 (∞)
                         G⌊N/p⌋ ({p, q}) = Z2        and     G⌈N/p⌉ ({p, q}) = Z2 .
        (∞)
Then GN ({p, q}) = Z2 .
Proof Architecture (Constructive Sum-Invariant Zero-Shift). Partition SN into its p residue fibers
                                                                                             (∞)
Fr = {pk + r < N } (0 ≤ r < p), each of cardinality nr ∈ {⌊N/p⌋, ⌈N/p⌉}. Let σ ∈ GN ({p, q}).
Since σ preserves congruence modulo p, it induces a permutation π ∈ Sp of fiber indices (Fr 7→ Fπ(r) )
preserving fiber cardinalities (nπ(r) = nr ).
    Because gcd(p, q k ) = 1 for all k ≥ 0, rescaling each fiber Fr → Fπ(r) by k 7→ (σ(pk + r) − π(r))/p
defines a {p, q}-ultrametric isomorphism Snr → Snr . By hypothesis, each fiber map is affine:

                                               pk + π(r)            if εr = +1,
                                           (
                           σ(pk + r) =
                                               p(nr − 1 − k) + π(r) if εr = −1.

Now fix any two fibers r, s ∈ {0, . . . , p − 1}. Since N ≥ pq, every fiber has cardinality nr ≥ q ≥ 3.
Suppose for contradiction that εr = +1 and εs = −1. Choose y1 = s and y2 = s + p in Fs (valid since
ns ≥ q ≥ 3 > 1). By surjectivity of k 7→ pk + r mod q (coprime_surj_mod), there exist x1 , x2 ∈ Fr with
x1 ≡ y1 (mod q) and x2 ≡ y2 (mod q). Because σ preserves congruence modulo q, all four differences
x1 − y1 , x2 − y2 , σ(x1 ) − σ(y1 ), and σ(x2 ) − σ(y2 ) are divisible by q. Using σ(x2 ) − σ(x1 ) = x2 − x1
and σ(y2 ) − σ(y1 ) = −(y2 − y1 ) = −p, their alternating difference satisfies

                  (σ(x2 ) − σ(y2 )) − (σ(x1 ) − σ(y1 )) − (x2 − y2 ) − (x1 − y1 ) = 2p,
                                                                                  


whence q | 2p. Since gcd(p, q) = 1, this forces q | 2, contradicting q > p ≥ 2. Hence all fibers share a
common global sign ε ∈ {+1, −1}.
    Replacing σ by revN ◦σ if ε = −1 (which replaces π by the residue permutation π ′ (r) = (N − 1 −
π(r)) mod p), we obtain σ(x) = x + (π ′ (x mod p) − (x mod p)), i.e., a pure residue-dependent shift
δr = π ′ (r)−r ∈ (−p, p). Preservation of q | |x−y| across fibers Fr , Fs (which meet in a q-congruent pair
since nr , ns ≥ q) forces δr ≡ δs (mod q). Summing δr = π ′ (r) − r over all r ∈ {0, . . . , p − 1} yields the
exact bijection sum identity p−1 r=0 δr = 0 (fin_bij_sum_eq). Let M = maxr δr (exists_eq_finMaxInt).
                               P

Because 0 ≤ M < p < q and δr ≡ M (mod q) with δr > −p, every δr must lie in {M, M − q}; letting
c = |{r : δr = M −q}|, we have 0 = p−1  r=0 δr = pM −cq, so q | pM . Since gcd(p, q) = 1, this forces q | M ;
                                     P

because 0 ≤ M < p < q, we conclude M = 0 and consequently c = 0 (fiber_shift_zero_of_coprime).
Hence δr = 0 for every r, proving σ = idN (or revN before composition).

Corollary 1 (Finite Bootstrap to Infinity; Lean 4: finite_bootstrap_to_infinity). Let 2 ≤ p < q
                                 (∞)
be coprime and let N0 ≥ q. If GN ({p, q}) = Z2 holds for every N in the finite bootstrap window
                   (∞)
[N0 , pN0 ], then GN ({p, q}) = Z2 holds for all integers N ≥ N0 .
Proof. Immediate by strong induction on N ≥ N0 using Theorem 2: for N > pN0 ≥ pq, both
⌊N/p⌋ ≥ N0 and ⌈N/p⌉ ≤ N − 1 lie below N and above N0 .


3    The Sharp (2, q) Phase Transition and Odd-Pair Re-Entrant Anoma-
     lies
Unlike {2, 3}, which is rigid for all N ≥ 2, every pair {2, q} with odd prime q ≥ 5 undergoes a sharp
non-rigid-to-rigid phase transition at an explicit piecewise-linear threshold Nmax (2, q).
Theorem 3 (Sharp (2, q) Ultrametric Phase Transition). For every odd prime q ≥ 5, let a = ⌊log2 q⌋ ≥
2 (so 2a < q < 2a+1 ), and define

                             Nmax (2, q) = max 2q − 1 − 2a , 3 · 2a−1 − 1 .                               (2)
                                                                             


                                                       5


(a) Subcritical Breakdown for All q ≥ 5 (Lean 4: subcritical_2q_breakdown_all_q): For every
    q with 2a < q < 2a+1 (a ≥ 2) and every integer N ∈ [4, Nmax (2, q)], (SN , {2, q}) is not rigid:
                                                                                     (∞)
    there exists an explicit 2-adic leaf-cherry transposition τx,2k = (x x + 2k ) ∈ GN ({2, q}) \ Z2 .
(b) Supercritical Rigidity to Infinity for 3 ≤ q ≤ 47 (Certified via Theorem 2 + C03–
    C04): For every one of the 14 odd primes q ∈ {3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47}, exact
    verification on the bootstrap window [Nmax + 1, 2(Nmax + 1)] coupled with Corollary 1 certifies
      (∞)
    GN ({2, q}) = Z2 for all integers N > Nmax (2, q).
Proof of Part (a). Observe that swapping two elements x, y = x + 2k ∈ SN (k ≥ 1) defines a 2-adic
tree automorphism τ ∈ Aut(T2 (SN )) whenever {x, x + 2k } forms an isolated binary cherry at depth
k—i.e., x < 2k (no x − 2k ≥ 0) and x + 2k+1 ≥ N (no x + 2 · 2k < N ). Simultaneously, τ lies in
Aut(Tq (SN )) whenever both x and x + 2k are singletons in the modulo-q partition of SN (no other
element of SN is congruent to x or x + 2k modulo q), because swapping two q-singletons leaves all
q-adic valuation relations invariant! This singleton condition is equivalent to
             N − q ≤ x < x + 2k < q,               i.e., both x and x + 2k lie in [N − q, q − 1]
(formalized in swapPair_isShadowIso_2q). Moreover, since N ≥ 4, a single transposition τ fixes at
least N − 2 ≥ 2 points, whereas revN fixes at most 1 point, so τ ∈/ Z2 (swapPair_not_archimedean).
    Now choose k in two regimes to cover the entire interval [4, Nmax (2, q)]:
 • Lower band [4, 3 · 2a−1 − 1] (cover_lower_band_2q): When 4 ≤ N ≤ 2a , choose k ≥ 1 with 2k <
   N ≤ 2k+1 and set x = N −1−2k ; then x < 2k , x+2k = N −1 < 2a < q, x+2k+1 = N −1+2k ≥ N ,
   and since N ≤ 2a < q, all elements are q-singletons (N − q ≤ 0 ≤ x). When 2a < N ≤ 3 · 2a−1 − 1,
   take k = a − 1 and x = 2a−1 − 1: then x < 2a−1 , x + 2a = 3 · 2a−1 − 1 ≥ N , x + 2a−1 = 2a − 1 < q,
   and x = 2a−1 − 1 ≥ N − q holds because N ≤ 3 · 2a−1 − 1 ≤ q + 2a−1 − 1 (since 2a < q).
 • Upper branch (3 · 2a−1 − 1, 2q − 1 − 2a ]: Take k = a. If N ≤ q, set x = N − 1 − 2a (all elements
   are q-singletons, x < 2a , x + 2a+1 ≥ N ). If N > q, set x = q − 1 − 2a : then 0 ≤ x < 2a (since
   2a < q < 2a+1 ), x + 2a = q − 1 < q, x ≥ N − q ⇐⇒ N ≤ 2q − 1 − 2a , and x + 2a+1 = q − 1 + 2a ≥
   2q − 1 − 2a ≥ N .
Both conditions hold simultaneously on [4, max(2q − 1 − 2a , 3 · 2a−1 − 1)], completing the proof.

   Notice the remarkable branch crossover inside (2): when q < 54 · 2a (specifically q = 17, 19 in
a = 4, and q = 37 in a = 5), the second branch 3 · 2a−1 − 1 strictly overtakes 2q − 1 − 2a ! Table 2 and
Figure 2(a) confirm an exact 14/14 match across all odd primes 3 ≤ q ≤ 47.

             q   a 2q−1−2a     3·2a−1 −1    Nmax    Dominant Branch   Bootstrap      All N > Nmax
             3   1         3          2 none (3∗ ) rigid ∀N ≥ 2       [4, 8]      Certified (Thm 1)
             5   2         5          5         5 tie                 [6, 12]        Certified (C03)
             7   2         9          5         9 2q − 1 − 2a         [10, 20]       Certified (C03)
            11   3        13         11        13 2q − 1 − 2a         [14, 28]       Certified (C03)
            13   3        17         11        17 2q − 1 − 2a         [18, 36]       Certified (C03)
            17   4        17         23       23 3 · 2a−1 − 1         [24, 48]       Certified (C03)
            19   4        21         23       23 3 · 2a−1 − 1         [24, 48]       Certified (C03)
            23   4        29         23        29 2q − 1 − 2a         [30, 60]       Certified (C03)
            29   4        41         23        41 2q − 1 − 2a         [42, 84]       Certified (C03)
            31   4        45         23        45 2q − 1 − 2a         [46, 92]       Certified (C03)
            37   5        41         47       47 3 · 2a−1 − 1         [48, 96]       Certified (C04)
            41   5        49         47        49 2q − 1 − 2a         [50, 100]      Certified (C04)
            43   5        53         47        53 2q − 1 − 2a         [54, 108]      Certified (C04)
            47   5        61         47        61 2q − 1 − 2a         [62, 124]      Certified (C04)

Table 2: Exact (2, q) phase transition for all 14 odd primes 3 ≤ q ≤ 47 with a = ⌊log2 q⌋ (Certificates
C03–C04). Bold rows highlight the crossover where branch 3 · 2a−1 − 1 overtakes 2q − 1 − 2a . For
q = 3, the empty subcritical interval [4, 3] reflects Theorem 1.

                                                       6


Proposition 1 (Odd Prime Pairs and Re-Entrant Anomalies; Certified via Theorem 2 + C05). Unlike
(2, q), odd prime pairs (p, q) (3 ≤ p < q) exhibit re-entrant non-rigid islands above initial rigid intervals
before locking permanently to Z2 for all N ≥ N ∗ (p, q):
 • (3, 5): non-rigid precisely on {3, 4, 5, 6, 9} (re-entrant anomaly at N = 9 = 32 , ghost permutation
   (3, 1, 2, 0, 4, 8, 6, 7, 5)); rigid for all N ≥ 10 (bootstrap [10, 30]).
 • (3, 7): non-rigid precisely on {3, 4, . . . , 10}; rigid for all N ≥ 11 (bootstrap [11, 33]).
 • (3, 11): non-rigid precisely on {3, . . . , 14}∪{21, 22, 23} (rigid on [15, 20], then re-entrant breakdown
   on [21, 23]); rigid for all N ≥ 24 (bootstrap [24, 72]).
 • (5, 7): non-rigid precisely on {3, . . . , 10} ∪ {13, 14, 15, 20, 21, 22, 25} (three re-entrant islands!);
   rigid for all N ≥ 26 (bootstrap [26, 130]).


Figure 2: Ultrametric phase transitions and re-entrant anomalies (Theorem 3, Propo-
sition 1, Certificates C03–C05). (a) Exact phase diagram for (2, q), 3 ≤ q ≤ 47, showing the
Lean-proved subcritical ghost phase (red), certified bootstrap band (blue), infinite rigid phase via
Theorem 2 (green), and exact branch crossover at q = 17, 19, 37. (b) Non-rigid spectra for odd prime
pairs (3, 5), (3, 7), (3, 11), (5, 7), highlighting re-entrant anomalies (black boxes).


4    Flat Level-1 Shadows: Weighted Torus Duality and Primorial
     Gaps
What happens if the observer sees only flat congruence partitions x mod m (forgetting higher prime
powers p2 , p3 , . . . )? By the Chinese Remainder Theorem (CRT), for pairwise coprime moduli P =
{m1 , . . . , mr } with product M = ri=1 mi , SN (1 ≤ N ≤ M − 1) embeds as the diagonal window
                                      Q

                                                                                    r
               EN =      (x mod m1 , . . . , x mod mr ) : 0 ≤ x < N       ⊂ TP :=       (Z/mi Z).
                                                                                   Y

                                                                                    i=1

                                                                                                      (1)
Every coordinate-wise permutation ⃗π ∈ ri=1 Smi stabilizing EN induces an element of GN (P ),
                                              Q

giving a surjective homomorphism ΦN : G e (1) (P ) := StabQ              (1)
                                          N                 Smi (EN ) ↠ GN (P ) whose kernel consists
precisely of permutations of the empty residue classes (r ≥ N ) in each coordinate mi > N .
Theorem 4 (Flat-Shadow Structural Laws). Let P be pairwise coprime integers ≥ 2 with M =
                                                                                                        Q
                                                                                                            P.
                                                                   e (1) (P ) ∼
(a) Weighted Torus Complementary Duality: For every 1 ≤ N ≤ M − 1, G          =Ge (1) (P ),
                                                                     N            M −N
    and the exact induced shadow-group orders obey
                        (1)                           (1)
                      GN (P )         (m − N )! = GM −N (P )                m − (M − N ) !.                 (3)
                                 Y                                    Y                     

                                m∈P                               m∈P
                                m>N                              m>M −N


                                                      7


In particular, GN (P ) ∼
                    (1)       (1)
                           = GM −N (P ) faithfully whenever max(P ) − 1 ≤ N ≤ M − max(P ) + 1 (since
    0! = 1! = 1).
(b) Certified Full-Range Two-Modulus Classification (P = {a, b}, 2 ≤ a < b ≤ 13, gcd(a, b) =
    1, 2 ≤ N ≤ ab−2): Across all 45 coprime pairs 2 ≤ a < b ≤ 13 and the full window 2 ≤ N ≤ ab−2
                                                               (1)
    (2,513 exact instances, 0 mismatches in Certificate C07), GN ({a, b}) = Z2 holds if and only if:

    • for N < b: N = 2, or (a = 2 and N = 3);
    • for N = ab − b + 1 (where M − N = b − 1 has trivial factor 1! = 1): (a, b) = (2, 3), i.e. N = 4;
    • for N ≥ ab − b + 2: never (proved for all coprime 2 ≤ a < b via (3), since M − N ≤ b − 2
                                       (1)                   (1)
      yields (b − (M − N ))! ≥ 2 and |GM −N | ≥ 2, forcing |GN | ≥ 4);
    • for the faithful window b ≤ N ≤ ab − b: either (b = a + 1 and N ∈ {2a − 1, ab − 2a + 1}, the
      consecutive Hamiltonian-path exception), or (a < b < 2a, a + b − 1 ≤ N ≤ ab − a − b + 1, and
      b − a ≤ (N mod b) ≤ a).

    Scope note: Across all 45 coprime pairs 2 ≤ a < b ≤ 13, every one of the 2,513 cases in [2, ab − 2]
    is exhaustively verified with 0 mismatches in C07. For arbitrary coprime (a, b): non-rigidity in the
    upper boundary ab − b + 2 ≤ N ≤ ab − 2 is proved analytically via Part (a), while non-rigidity
    for b > 2a (N ≥ max(4, a + 1)) and in the resonance bands N ≥ b with (N mod b) ∈       / [b − a, a] is
    machine-checked in Lean 4 (Parts (c)–(d)); analytic general-b proofs for the remaining small/endcap
    non-rigid sub-regimes (3 ≤ N < b excluding (2, 3, 3), and the endcaps b ≤ N ≤ a + b − 2 and
    ab − a − b + 2 ≤ N ≤ ab − b with b − a ≤ (N mod b) ≤ a) and for interior-ribbon sufficiency at
    b > 13 remain open.
(c) Complete b > 2a Interior Collapse (Lean 4: flat_b_gt_2a_nonrigid_all): For every 2 ≤ a,
    b > 2a, and every N ≥ max(4, a + 1), swapping two equal-size modulo-b residue classes congruent
                                                (1)
    modulo a yields an explicit involution σ ∈ GN ({a, b}) \ Z2 .
(d) Forbidden Resonance Bands for a < b < 2a (Lean 4: flat_resonance_band_nonrigid): For
    every 2 ≤ a < b (b ≥ 4) and every N ≥ b with (N mod b) < b − a or (N mod b) > a, swapping two
                                                                                      (1)
    equal-size modulo-b classes congruent modulo a yields an explicit involution σ ∈ GN ({a, b}) \ Z2 .
(e) Primorial-Gap Obstruction (Lean 4: primorial_gap_obstruction): Let P0 be any finite
    list of moduli with product M0 = P0 ≥ 2, and let q > M0 (q ≥ 4). Then for every multiple
                                        Q

    N = mq (m ≥ 1), swapping residue classes 0 mod q and M0 mod q yields an explicit involution
           (1)
    σ ∈ Gmq (P0 ∪ {q}) \ Z2 , breaking flat rigidity!

Proof of Part (a). Every ⃗π ∈ ri=1 Smi acts bijectively on the full CRT torus TP , hence stabilizes
                                Q

EN if and only if it stabilizes its set complement ENc = T \ E . Moreover, the diagonal translation
                                                          P     N
τN (x) = (x + N ) mod M lies in i=1 Smi (acting as ri 7→ (ri + N ) mod mi on each factor) and
                                      Qr

maps EM −N bijectively onto EN     c . Conjugation by τ
                                                       N therefore gives an exact group isomorphism
   (1)  ∼    (1)                         ∼
GN (P ) = GM −N (P ). Since ker(ΦN ) = m∈P, m>N Sm−N , taking cardinalities yields (3).
 e         e                               Q

                                                               (1)      (1)
    Notice how Theorem 4(a) explains why naive duality |GN | = |GM −N | fails for N < max(P ) − 1:
                                                (1)                                 (1)
e.g. for P = {2, 5} (M = 10) and N = 3, G3 ({2, 5}) = Z2 (order 2) while G7 ({2, 5}) has order
4, because 5 > 3 introduces an invisible empty-class factor (5 − 3)! = 2! on the left-hand side
(2 · 2! = 4 · 1, verified across all 1,272 complementary pairs for 2 ≤ a < b ≤ 13 in C07). Meanwhile,
contrasting Theorem 4(e) with dense multi-prime sets, Certificate C09 verifies 0 non-rigid values
across the full faithful duality ranges [2, M − pmax + 1] (via Part (a) from exhaustive half-range
scans [2, M/2]) for the primorials {2, 3} (M = 6), {2, 3, 5} (M = 30), {2, 3, 5, 7} (M = 210) as well
as {2, 3, 5, 11} (M = 330) and {2, 3, 5, 13} (M = 390), whereas adding a gap prime q > M0 (e.g.
{2, 3, 7} at N = 7, 14, 21; {2, 3, 5, 31} at N = 31, 62, 93; {2, 3, 5, 7, 211} at N = 211, 422) or even
boundary missing-residue q = M0 − 1 ({2, 3, 5, 29} at N = 29, 30, 31) immediately admits exotic ghost
permutations (Certificate C10).


                                                      8


Figure 3: Flat two-modulus rigidity landscape and Weighted Torus Duality (Theorem 4,
Certificate C07). (a) Complete phase map across 2 ≤ a < b ≤ 13 (44 pairs with non-empty interior
[4, ab − 4] plotted; (2, 3) has empty interior [4, 2] and is verified rigid on {2, 3, 4}; 2,513 exact full-range
instances, 0 mismatches): sharp boundary b = 2a separates total interior collapse (red crosses,
Theorem 4(c)) from the periodic bipartite-ribbon regime a < b < 2a. (b) Periodic comb rigidity
barcodes on the faithful duality window [b, ab − b], visibly symmetric across N = M/2 (Theorem 4(a)).


5    The Finite-vs.-Infinite Trichotomy and Metric Obstruction
One might expect that if two primes {2, 3} already force Z2 rigidity on every finite interval SN =
{0, . . . , N − 1} (N ≥ 2), then passing to the infinite substrate Z should preserve affine rigidity.
Precisely the opposite happens: removing the finite boundary triggers a catastrophic uncountable
meltdown.
                                                                                                        (∞)
Theorem 5 (Infinite-Z Finite-Atlas Meltdown). Let P be any finite set of primes, and let GZ (P )
denote the group of all bijections σ : Z → Z preserving vp (σ(x) − σ(y)) = vp (x − y) for all p ∈ P and
x, y ∈ Z. Then:

(a) Constructive 2ℵ0 Branching Lemma (Lean 4: crt_two_distinct_avoiding): For every
    modulus M ≥ 1, residue r ∈ Z, and finite forbidden list B ⊂ Z, there exist two distinct integers
    y1 ̸= y2 satisfying yi ≡ r (mod M ) and yi ∈
                                               / B.
(b) Uncountable Non-Affine Extension: Every finite partial P -ultrametric isometry σ0 : D0 → R0
                                                               (∞)                      (∞)
    (|D0 | < ∞) extends to 2ℵ0 distinct global bijections σ ∈ GZ (P ). In particular, |GZ (P )| = 2ℵ0 ,
    and σ need not preserve Archimedean order, boundedness, or spacing.

Proof. We run a deterministic Cantor back-and-forth enumeration z0 , z1 , z2 , . . . of Z. At stage t, given
a finite partial P -isometry σt : Dt → Rt and a new input x ∈      / Dt , if Dt = ∅ we simply pick any two
distinct integers y1 ̸= y2 ∈ Z. Otherwise, for each p ∈ P let kp = maxu∈Dt vp (x − u) and pick a witness
up ∈ Dt achieving kp . To satisfy vp (y − σt (u)) = vp (x − u) for all u ∈ Dt , it suffices by the strong
ultrametric triangle inequality that y ≡ σt (up )+cp pkp (mod pkp +1 ), where cp ∈ {1, . . . , p−1} is chosen
so that y avoids the forbidden residue modulo pkp +1 of every u ∈ Dt attaining vp (x − u) = kp . Because
Dt lies in Z and σt is a P -isometry on Dt , the set {u ∈ Dt : vp (x−u) = kp } occupies at most p−1 of the
p sub-balls modulo pkp +1 inside the ball Bp (x, p−kp ) (since x itself occupies a distinct sub-ball!), leaving
at least one valid residue rp mod pkp +1 ! By CRT across the coprime moduli {pkp +1 }p∈P , there exists a
combined residue r mod M (M = p∈P pkp +1 ). Applying Part (a) (crt_two_distinct_avoiding) with
                                     Q

forbidden set B = Rt supplies two distinct valid images y1 =   ̸ y2 ∈ / Rt at every forward step, generating
a full infinite binary tree of 2 global bijections (interleaving backward steps for surjectivity).
                                ℵ 0


   Executing this constructive algorithm explicitly for P = {2, 3} with initial seed σ(0) = 0, σ(1) = 5
(Certificate C11) yields a computable bijection verified across [−50, 50] (189-point domain, 17,766


                                                       9


exact pairwise (v2 , v3 ) checks, 0 errors) that maps {0, 1, . . . , 10} to

          σ [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10] = [0, 5, 34, 3, 188, 1, 222, 839, 7528, 1629, 3722],
                                         


scrambling 8/55 pairs out of order and exploding up to 7528 while preserving every 2-adic and 3-adic
valuation identically (Figure 4(a)). Yet restoring the full prime spectrum P immediately snaps Z
back to rigid affine geometry—even using only flat Level-1 partitions!

Theorem 6 (Infinite-Z Complete-Prime Rigidity; Lean 4: infinite_Z_all_primes_rigidity). Let
σ : Z → Z be a bijection preserving x ≡ y (mod p) ⇐⇒ σ(x) ≡ σ(y) (mod p) for all primes p ∈ P.
Then there exist ε ∈ {+1, −1} and c ∈ Z such that σ(x) = εx + c for all x ∈ Z.

Proof. By fundamental arithmetic (nat_exists_prime_dvd and int_zero_coincidence_iff_unit), two
integers x, y ∈ Z are Archimedean neighbors if and only if they share zero flat prime shadows:

                              |x − y| = 1 ⇐⇒ x ̸= y ∧ ∀p ∈ P, p ∤ (x − y)

(verified independently on [−100, 100]2 in Certificate C12). Since σ is a bijection preserving prime
divisibility of differences, σ is a graph automorphism of the infinite path Cay(Z, {±1}). Setting
ε = σ(1) − σ(0) ∈ {±1} and c = σ(0), injectivity of σ forces σ(x + 1) − σ(x) = ε for all x ∈ Z, hence
σ(x) = εx + c.

   Finally, even when non-Archimedean shadows force the Archimedean linear order, no single metric
can be simultaneously Archimedean-additive and ultrametric:

Theorem 7 (Archimedean–Ultrametric Gap; Lean 4: archimedean_ultrametric_gap). For all positive
integers a, b ≥ 1, (a + b) − max(a, b) = min(a, b) > 0. Consequently, no metric d on a 3-point
chain x < y < z with d(x, y) > 0 and d(y, z) > 0 can simultaneously satisfy Archimedean addi-
tivity d(x, z) = d(x, y) + d(y, z) and the strong ultrametric inequality d(x, z) ≤ max(d(x, y), d(y, z))
(archimedean_ultrametric_obstruction).


6    Algorithmic Order Reconstruction and the 1-WL Dichotomy
Inverting the proof of Theorem 1 turns rigidity into an explicit sub-quadratic reconstruction algorithm
from unlabelled (v2 , v3 ) oracles.

Theorem 8 (Constructive O(N log N ) Order Reconstructor; Certificate C14). Given an opaque,
arbitrarily scrambled N -element set V and black-box oracles returning v2 (u, w) and v3 (u, w) for
queried pairs (u, w) ∈ V 2 , Algorithm 1 recovers the exact canonical linear order (v0 , v1 , . . . , vN −1 ) (up
to global reversal) using O(N log N ) oracle queries.

Algorithm 1 (Divide-and-Conquer 2-Adic Renormalization Reconstructor).

1. If |V | ≤ 2, return V . If |V | = 3, pick a pivot u0 ∈ V and query v2 (u0 , w) on the remaining
   2 elements (2 queries): if both equal 0, then u0 is the midpoint; otherwise the element with
   v2 (u0 , w) = 0 is the midpoint.
2. Pick a pivot u0 ∈ V and query v2 (u0 , w) for all w ∈ V \ {u0 } (N − 1 queries) to partition V into
   the two parity fibers F0 , F1 (with |F0 | ≥ |F1 |).
3. Recursively reconstruct the ordered lists A = (a0 , . . . , an0 −1 ) of F0 and B = (b0 , . . . , bn1 −1 ) of F1
   using shifted 2-adic valuations v2′ = v2 − 1 and unchanged v3 .
4. Test the 4 candidate relative alignments (A, B), (A, B rev ), (Arev , B), (Arev , B rev ) (interleaving
   a0 b0 a1 b1 . . . ) against O(1) cross-fiber v3 queries on the boundary probe indices {0, 1, 2, n − 2, n −
   1} ∩ [0, ni ) of each half. By the cross-fiber locking proof of Theorem 1 (which depends only on
   pairs inside {0, 1, 2, 3, 4} and their reversals at the upper end), exactly one alignment passes for
   even N (with F0 fixed first) and exactly one reversal pair passes for odd N .

                                                       10


The query count satisfies Q(N ) = Q(⌈N/2⌉) + Q(⌊N/2⌋) + N + O(1) = O(N log N ).

    Certificate C14 tests Algorithm 1 on 16 sizes N ∈ {2, . . . , 100} plus 8 adversarial scrambles
(reversals, cyclic shifts, coprime-stride shuffles): 100% exact recovery, requiring Q(11) = 65, Q(32) =
284, Q(64) = 656, and Q(100) = 1,084 queries (vs. 100        = 4,950 full pairwise queries; Figure 4(b)).
                                                           
                                                         2


Figure 4: The Finite-vs.-Infinite Paradox and O(N log N ) Reconstruction (Theorems 1,
5, 8; Certificates C11, C14). (a) On finite S11 , (T2 , T3 ) locks {0, . . . , 10} rigidly to σ(x) = x
                                                                          (∞)
(green); on infinite Z, an explicit computable CRT bijection in GZ ({2, 3}) shatters {0, . . . , 10} to
[0, 5, 34, 3, 188, 1, 222, 839, 7528, 1629, 3722] (red). (b) Exact query scaling Q(N ) of Algorithm 1 versus
2.2 N log2 N and quadratic N (N − 1)/2.

   Finally, we uncover a striking algorithmic complexity separation between ultrametric and flat
shadows under 1-dimensional Weisfeiler–Leman (1-WL) color refinement [3, 4]:

Proposition 2 (1-WL Collapse Dichotomy; Certificate C15).

1. Ultrametric Sufficiency: On (T2 , T3 ), 1-WL collapses {0, . . . , 10} to the exact Z2 orbits
   {{0, 10}, {1, 9}, {2, 8}, {3, 7}, {4, 6}, {5}} in Round 1, and stabilizes to exact Z2 orbits in ≤ 3
   rounds for all N ∈ [2, 60]. Across supercritical (T2 , Tq ) (q ∈ {5, 7, 11, 13, 17, 19, 23}, N ∈
   [Nmax + 1, 2Nmax + 3]), 1-WL reaches exact Z2 orbits in at most 9 rounds.
2. Flat 1-WL Non-Sufficiency: In sharp contrast, for the flat two-modulus bipartite incidence
   graph KN (a, b), 1-WL is strictly insufficient to certify rigidity: for each witness triple (a, b, N )
   among (5, 6, 14), (5, 7, 17), (5, 8, 19), (6, 7, 16), and (7, 8, 18), the true automorphism group is rigid
       (1)
   (|GN ({a, b})| = 2), yet 1-WL stalls permanently with a color class of size ≥ 4 (maximum orbit
   size 4).


7     Formal Verification Audit and Open Problems
7.1    Pure-Kernel Lean 4.36.0 and Zero-Float Exact-Q Audit
Every all-parameter theorem in this manuscript is formalized in the pure-kernel file AbsolutStuki.lean
(116,356 bytes), importing only Lean 4.36.0’s built-in Init (zero Mathlib or external dependencies),
with SHA-256 digest
               8e6d9a10de7cd4a6046e27081ed55d569033d157368114f335a851a92e536446
Compilation with lean -DwarningAsError=true on AbsolutStuki.lean exits with status 0 and zero
warnings across 65 proved theorems. All 21 audited headline theorems depend solely on the
constructive axioms [propext, Quot.sound]—zero Classical.choice, zero sorry, zero grind.
    All finite bootstraps, exact group-order duality checks, exotic Z-bijection witnesses, reconstruc-
tor benchmarks, and 1-WL checks are produced by verify_zero_float.py, which runs an AST

                                                    11


self-audit confirming zero floating-point literals, zero float() calls, zero true-division /, zero expo-
nentiation **, and zero limit_denominator calls (Certificate C16), outputting 16 SHA-256-hashed
canonical JSON certificates (C01–C16) and MANIFEST.json. All 64 independent adversarial tests in
tests/test_adversarial.py pass under pytest.

7.2    Four Sharp Open Problems
Open Problem 1 (Analytic Supercritical (2, q) Rigidity (OP1)). Prove analytically for all odd primes
             (∞)
q ≥ 5 that GN ({2, q}) = Z2 for every N in the bootstrap window [Nmax (2, q) + 1, 2(Nmax (2, q) + 1)].
By Theorem 2 (Lean 4) and Theorem 3(a) (Lean 4), this single finite window settles the exact (2, q)
phase transition for all primes q and all N ≥ 2.

Open Problem 2 (Closed-Form Odd-Pair Thresholds and Re-Entrant Spectra (OP2)). Determine
the exact arithmetic law governing the ultimate rigidity threshold N ∗ (p, q) and the re-entrant anomaly
sets (Proposition 1) for odd prime pairs 3 ≤ p < q. Do re-entrant anomalies occur for infinitely many
odd prime pairs, and are they governed by prime-power resonances N ≈ pk ?

Open Problem 3 (All-k Primorial Flat Rigidity (OP3)). For the k-th primorial prime set Pk =
                                                                               (1)
{2, 3, . . . , pk } with Mk = ki=1 pi , prove analytically for all k ≥ 2 that GN (Pk ) = Z2 throughout
                             Q

2 ≤ N ≤ Mk − pk + 1 (covering [2, pk − 2] and the faithful duality range [pk − 1, Mk − pk + 1]; verified
for k ∈ {2, 3, 4} in Certificate C09).

Open Problem 4 (Higher-Rank Bruhat–Tits Building Shadow Rigidity (OP4)). Replace the
rank-1 p-adic trees Tp (SN ) by higher-rank non-Archimedean Bruhat–Tits buildings B(PGLn (Qp ))
restricted to finite lattice boxes {0, . . . , N − 1}d . Under what prime pairs {p, q} does the intersection
Aut(Bp ) ∩ Aut(Bq ) collapse to the hyperoctahedral Archimedean symmetry group Bd ?


References
[1] A. Ostrowski, Über einige Lösungen der Funktionalgleichung φ(x)φ(y) = φ(xy), Acta Mathematica
    41 (1918), 271–284.

[2] F. Bruhat and J. Tits, Groupes réductifs sur un corps local: I. Données radicielles valuées, Publ.
    Math. IHÉS 41 (1972), 5–251.

[3] B. Weisfeiler and A. Leman, The reduction of a graph to canonical form and the algebra which
    appears therein, Nauchno-Technicheskaya Informatsiya 2(9) (1968), 12–16.

[4] L. Babai, Graph isomorphism in quasipolynomial time, Proc. 48th Annual ACM Symposium on
    Theory of Computing (STOC 2016), 684–697.

[5] R. Fraïssé, Sur l’extension aux relations de quelques propriétés des ordres, Ann. Sci. École Norm.
    Sup. 71 (1954), 363–388.

[6] S. Kochen and E. P. Specker, The problem of hidden variables in quantum mechanics, Journal of
    Mathematics and Mechanics 17 (1967), 59–87.

[7] S. Abramsky and A. Brandenburger, The sheaf-theoretic structure of non-locality and contextuality,
    New Journal of Physics 13 (2011), 113036.


                                                    12
