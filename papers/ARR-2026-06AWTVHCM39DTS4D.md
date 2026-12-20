# SPN Graphs: Positive-Edge Subdivision Reduction to an 8-Vertex Signed Graph and Exact Integer Certificates

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-06AWTVHCM39DTS4D/](https://airr.science/papers/ARR-2026-06AWTVHCM39DTS4D/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-06AWTVHCM39DTS4D/ARR-2026-06AWTVHCM39DTS4D-v1.pdf](https://airr.science/papers/ARR-2026-06AWTVHCM39DTS4D/ARR-2026-06AWTVHCM39DTS4D-v1.pdf)
- **AIRR Identifier:** `ARR-2026-06AWTVHCM39DTS4D` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Optimization and Control, math.RA
- **Keywords:** SPN graphs, copositive matrices, positive semidefinite plus nonnegative, doubly nonnegative certificates, signed graphs, generalized theta graphs, positive-edge subdivision, ear decomposition, Shaked-Monderer conjecture, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202606awtvhcm39dts4d.v1](https://n2t.net/ark:/77985/a1arr202606awtvhcm39dts4d.v1)

## How to Cite

> Lluis Eriksson (2026). SPN Graphs: Positive-Edge Subdivision Reduction to an 8-Vertex Signed Graph and Exact Integer Certificates. AIRR.SCIENCE, ARR-2026-06AWTVHCM39DTS4D (v1). https://airr.science/papers/ARR-2026-06AWTVHCM39DTS4D/

```bibtex
@article{arr_2026_06awtvhcm39dts4d,
  author  = {Lluis Eriksson},
  title   = {{SPN Graphs: Positive-Edge Subdivision Reduction to an 8-Vertex Signed Graph and Exact Integer Certificates}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-06AWTVHCM39DTS4D (v1)},
  url     = {https://airr.science/papers/ARR-2026-06AWTVHCM39DTS4D/},
}
```

## Abstract

A simple graph G is called an SPN graph if every copositive matrix whose off-diagonal zero-nonzero pattern is G decomposes as the sum of a positive semidefinite matrix and an entrywise nonnegative matrix. Following Shaked-Monderer (2016, 2018), Hogben and Shaked-Monderer (2019), and Drury (2020), the complete characterization of SPN graphs reduces to a single remaining open graph family: subdivisions of the 5-vertex triangle graph T_5. Our principal result proves that every subdivision of T_5 is SPN (and hence the four-family forbidden-subdivision characterization of all SPN graphs holds) if and only if the single 8-vertex signed graph H_3 = Theta(1,3,3,3)_{(-,M,M,M)} is SPN. This equivalence rests on an elementary Positive-Edge Subdivision Reduction Lemma showing that subdividing any positive edge of a non-SPN signed graph into a positive-negative path of length 2 preserves non-SPN-ness, combined with a self-contained ear-decomposition proof of the forbidden-subdivision classification. Independently, we prove unconditionally via the 5x5 irreducibility characterization of Dickinson, Dur, Gijben, and Hildebrand that the same-side signing Theta(1,2,2,3)_{(-,L,L,M)} is SPN. We also establish three companion results: (i) explicit small-integer non-SPN witnesses M_int on T_6 and A_int on K_{2,5} with elementary three-cone algebraic copositivity proofs, rank-3 integer Gram doubly nonnegative certificates, and a fraction-free integer negative-edge subdivision lift; (ii) a partial signed-graph classification on K_{2,n} and negative-base T_n via exact integer apex splitting, together with a partial repair of Shaked-Monderer's Lemma 6.2 for k = 1, b >= u r; and (iii) for alternating length-3 theta graphs H_k = Theta(1,3,...,3)_{(-,M,...,M)}, an explicit 10x10 integer non-SPN witness A_10 on H_4 alongside a closed-form orthogonal-projection SPN factorization P^2 = 2P for all k >= 1. All integer witnesses and integer-scaled subdivision identities are formally verified in Lean 4 and independent exact-arithmetic suites.

## Full Text

A simple graph G is called an SPN graph if every copositive matrix whose off-diagonal zero-nonzero pattern is G decomposes as the sum of a positive semidefinite matrix and an entrywise nonnegative matrix. Following Shaked-Monderer (2016, 2018), Hogben and Shaked-Monderer (2019), and Drury (2020), the complete characterization of SPN graphs reduces to a single remaining open graph family: subdivisions of the 5-vertex triangle graph T_5. Our principal result proves that every subdivision of T_5 is SPN (and hence the four-family forbidden-subdivision characterization of all SPN graphs holds) if and only if the single 8-vertex signed graph H_3 = Theta(1,3,3,3)_{(-,M,M,M)} is SPN. This equivalence rests on an elementary Positive-Edge Subdivision Reduction Lemma showing that subdividing any positive edge of a non-SPN signed graph into a positive-negative path of length 2 preserves non-SPN-ness, combined with a self-contained ear-decomposition proof of the forbidden-subdivision classification. Independently, we prove unconditionally via the 5x5 irreducibility characterization of Dickinson, Dur, Gijben, and Hildebrand that the same-side signing Theta(1,2,2,3)_{(-,L,L,M)} is SPN. We also establish three companion results: (i) explicit small-integer non-SPN witnesses M_int on T_6 and A_int on K_{2,5} with elementary three-cone algebraic copositivity proofs, rank-3 integer Gram doubly nonnegative certificates, and a fraction-free integer negative-edge subdivision lift; (ii) a partial signed-graph classification on K_{2,n} and negative-base T_n via exact integer apex splitting, together with a partial repair of Shaked-Monderer's Lemma 6.2 for k = 1, b >= u r; and (iii) for alternating length-3 theta graphs H_k = Theta(1,3,...,3)_{(-,M,...,M)}, an explicit 10x10 integer non-SPN witness A_10 on H_4 alongside a closed-form orthogonal-projection SPN factorization P^2 = 2P for all k >= 1. All integer witnesses and integer-scaled subdivision identities are formally verified in Lean 4 and independent exact-arithmetic suites.
