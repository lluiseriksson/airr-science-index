# Vertex-Count-Free Simplicial and Hermitian Brouwer Inequalities: Exact Dimension Thresholds, Quadratic Sharpness on Cones, and Universal Coboundary Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3WB7A9JV2K8BWBY5/](https://airr.science/papers/ARR-2026-3WB7A9JV2K8BWBY5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3WB7A9JV2K8BWBY5/ARR-2026-3WB7A9JV2K8BWBY5-v1.pdf](https://airr.science/papers/ARR-2026-3WB7A9JV2K8BWBY5/ARR-2026-3WB7A9JV2K8BWBY5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3WB7A9JV2K8BWBY5` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Brouwer Laplacian conjecture, simplicial complex up-Laplacian, Hermitian coboundary operator, Ky Fan inequality, dual suspension identity, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.10/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24731546](https://doi.org/10.5281/zenodo.24731546) · **ARK:** [ark:/77985/a1arr20263wb7a9jv2k8bwby5.v1](https://n2t.net/ark:/77985/a1arr20263wb7a9jv2k8bwby5.v1)

## How to Cite

> Lluis Eriksson (2026). Vertex-Count-Free Simplicial and Hermitian Brouwer Inequalities: Exact Dimension Thresholds, Quadratic Sharpness on Cones, and Universal Coboundary Bounds. AIRR.SCIENCE, ARR-2026-3WB7A9JV2K8BWBY5 (v1). https://airr.science/papers/ARR-2026-3WB7A9JV2K8BWBY5/ https://doi.org/10.5281/zenodo.24731546

```bibtex
@article{arr_2026_3wb7a9jv2k8bwby5,
  author  = {Lluis Eriksson},
  title   = {{Vertex-Count-Free Simplicial and Hermitian Brouwer Inequalities: Exact Dimension Thresholds, Quadratic Sharpness on Cones, and Universal Coboundary Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3WB7A9JV2K8BWBY5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-3WB7A9JV2K8BWBY5/},
  doi     = {10.5281/zenodo.24731546},
}
```

## Abstract

Brouwer's Laplacian conjecture for simple graphs (recently proved by Kothari and Tudose, 2026) was extended to r-dimensional simplicial complexes by Zhang, Song, and Fan (2026, arXiv:2607.20910), yielding sum_{i=1}^k lambda_{r-1,i}(K) <= ((r+1)/2) f_r(K) + (f_{r-2}(K)/r) C(k+1, 2), whose excess grows linearly in the lower-face count f_{r-2}(K). We prove four self-contained, unconditional theorems eliminating all dependence on f_{r-2}(K) for every r >= 2 while extending simultaneously to arbitrary unit-modulus Hermitian (magnetic/signed) coboundary operators delta_phi: (1) Master Vertex-Free Inequality and Facet Degree-Sum Lemma (Theorem 1.1): sum_{i=1}^k d_(i) <= f_r + C(k,2) and exact Frobenius invariance ||A_{r-1}^up(K, phi)||_F^2 = r(r+1) f_r yield sum_{i=1}^k lambda_{r-1,i}(K,phi) <= min((r+1)f_r, f_r + C(k,2) + sqrt(r(r+1) f_r k)) for all r >= 1, plus exact k=1 spectral radius lambda_{r-1,1}(K,phi) <= f_r + r (sharp on r-books); (2) Complete Elimination of f_{r-2}(K) and Exact Thresholds (Theorem 1.2): for all r >= 2, sum_{i=1}^k lambda_{r-1,i}(K,phi) <= ((r+1)/2) f_r + E_r(k) with exact dimension threshold k_*(r) = 1 + 2r(r+1)/(r-1)^2 (k_*(2)=13, k_*(3)=7) and E_r(k) ~ ((r+1)/(4r)) k^2, cutting Zhang-Song-Fan's excess by Theta(f_{r-2}(K)) (53.7x universal / 61.1x direct on v_0*K_100; 86.9x universal / 3071.7x direct on Delta_19^(3)); (3) Dual Suspension Identity M_r(Delta_{s-1}*H) = s*I + M_{r-s}(H) (Theorem 1.3): cones v_0*K_{k+1} achieve exact excess (1/4)k^2 + (5/4)k pinning the r=2 quadratic constant in [1/4, 3/8], while generalized cones v_0*Delta_{m-1}^(r-1) achieve Theta_r(k^{1+1/(r-1)}), beating Delta_{n-1}^(r) for every r >= 2; (4) Constructive Lean 4.36.0 core (278 lines, 13 theorems, 0 Classical.choice, 0 sorry) and AST-audited zero-float Sturm certification across all 1,023 nonempty 2-complexes on n=5 (8,960 (K,k) pairs) and Z[i] Hermitian magnetic-flux 2-complexes (Theorem 1.4).

## Full Text

Vertex-Count-Free Simplicial and Hermitian Brouwer Inequalities: Exact Dimension Thresholds, Quadratic Sharpness on Cones, and Universal Coboundary Bounds
AIRR Record: ARR-2026-3WB7A9JV2K8BWBY5 (v1)
Author: Lluis Eriksson <editor@airr.science>

Brouwer's Laplacian conjecture for simple graphs (recently proved by Kothari and Tudose, 2026) was extended to r-dimensional simplicial complexes by Zhang, Song, and Fan (2026, arXiv:2607.20910), yielding sum_{i=1}^k lambda_{r-1,i}(K) <= ((r+1)/2) f_r(K) + (f_{r-2}(K)/r) C(k+1, 2), whose excess grows linearly in the lower-face count f_{r-2}(K). We prove four self-contained, unconditional theorems eliminating all dependence on f_{r-2}(K) for every r >= 2 while extending simultaneously to arbitrary unit-modulus Hermitian (magnetic/signed) coboundary operators delta_phi: (1) Master Vertex-Free Inequality and Facet Degree-Sum Lemma (Theorem 1.1): sum_{i=1}^k d_(i) <= f_r + C(k,2) and exact Frobenius invariance ||A_{r-1}^up(K, phi)||_F^2 = r(r+1) f_r yield sum_{i=1}^k lambda_{r-1,i}(K,phi) <= min((r+1)f_r, f_r + C(k,2) + sqrt(r(r+1) f_r k)) for all r >= 1, plus exact k=1 spectral radius lambda_{r-1,1}(K,phi) <= f_r + r (sharp on r-books); (2) Complete Elimination of f_{r-2}(K) and Exact Thresholds (Theorem 1.2): for all r >= 2, sum_{i=1}^k lambda_{r-1,i}(K,phi) <= ((r+1)/2) f_r + E_r(k) with exact dimension threshold k_*(r) = 1 + 2r(r+1)/(r-1)^2 (k_*(2)=13, k_*(3)=7) and E_r(k) ~ ((r+1)/(4r)) k^2, cutting Zhang-Song-Fan's excess by Theta(f_{r-2}(K)) (53.7x universal / 61.1x direct on v_0*K_100; 86.9x universal / 3071.7x direct on Delta_19^(3)); (3) Dual Suspension Identity M_r(Delta_{s-1}*H) = s*I + M_{r-s}(H) (Theorem 1.3): cones v_0*K_{k+1} achieve exact excess (1/4)k^2 + (5/4)k pinning the r=2 quadratic constant in [1/4, 3/8], while generalized cones v_0*Delta_{m-1}^(r-1) achieve Theta_r(k^{1+1/(r-1)}), beating Delta_{n-1}^(r) for every r >= 2; (4) Constructive Lean 4.36.0 core (278 lines, 13 theorems, 0 Classical.choice, 0 sorry) and AST-audited zero-float Sturm certification across all 1,023 nonempty 2-complexes on n=5 (8,960 (K,k) pairs) and Z[i] Hermitian magnetic-flux 2-complexes (Theorem 1.4).
