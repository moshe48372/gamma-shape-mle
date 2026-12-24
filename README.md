# An explicit formula for the gamma shape parameter from the log-moment statistic

**Author:** Moshe Barak (Independent researcher) — ORCID [0009-0002-5772-2058](https://orcid.org/0009-0002-5772-2058)

**Preprint DOI:** [10.5281/zenodo.25609032](https://doi.org/10.5281/zenodo.25609032) (concept DOI for all versions: [10.5281/zenodo.25609031](https://doi.org/10.5281/zenodo.25609031))

**Zenodo record:** https://zenodo.org/records/25609032

**License:** CC BY 4.0 (Creative Commons Attribution 4.0 International)

**Keywords:** gamma distribution; maximum likelihood; shape parameter; digamma function; rational approximation; Choi-Wette; Thom estimator

## Abstract

For a gamma distribution with shape k > 0, maximum likelihood from a sample reduces to inverting s(k) = log k - psi(k), where psi is the digamma function and s = log(mean x) - mean(log x) >= 0 is the log-moment statistic. This equation has no closed-form solution; the standard explicit starting value (the Thom / Choi-Wette formula) is accurate to about 1.4%, after which Newton iteration on the digamma and trigamma functions is used. We give an explicit correction of that starting value, k_hat(s) = k_CW(s) exp(u^2 (1-u) [R(u) - log(1+s) S(u)]) with u = s/(1+s) and R, S ratios of degree-4 polynomials whose endpoint values are pinned to the exact small-s and large-s asymptotics. The maximum relative error over the whole range s > 0 is 1.6e-7 on a dense grid, with a grid-and-Lipschitz bound of 2e-7; this is about 90,000 times more accurate than the uncorrected starting value. One Newton step from k_hat reaches 6.8e-9 maximum relative error. The formula is explicit and differentiable, which is useful in automatic-differentiation and GPU pipelines where iterative digamma solvers are awkward.

## Files

- `gamma-shape-mle.pdf` — the preprint
- `gamma-shape-mle.zip` — accompanying archive (as deposited on Zenodo)
- `CITATION.cff` — citation metadata

## Citation

Barak, M. (2026). *An explicit formula for the gamma shape parameter from the log-moment statistic*. Zenodo. https://doi.org/10.5281/zenodo.25609032

## AI disclosure

This work was produced with substantial assistance from an AI system (Muse, by Meta), which carried out the literature search, fitting, verification, benchmarking, and drafting under the author's direction. The author is responsible for the final content.
