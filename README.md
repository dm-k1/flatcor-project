# flatcor-project

Objective Bayes factors and estimation for linear regression, with default
priors that extend Jeffreys' flat correlation to several predictors.

With one predictor, the natural objective prior is flat on the correlation.
With several, not everything can stay flat at once, so a default prior has to
choose what it keeps flat as predictors are added. This project compares four:

- **independent flat partial r**: each partial correlation, on its own
- **joint flat partial r**: every valid correlation matrix equally likely
- **flat R**: the multiple correlation
- **flat R-squared**: the explained variance

| Repository | What it holds |
|---|---|
| [**flatcor**](https://github.com/dm-k1/flatcor) | the R package |
| [**flatcor-simulation-studies**](https://github.com/dm-k1/flatcor-simulation-studies) | the simulation studies that test it |

A paper is in preparation.

Both repositories are included here as git submodules:

```bash
git clone --recurse-submodules https://github.com/dm-k1/flatcor-project
```

## Citing and license

Cite this work with the entry in [`CITATION.cff`](CITATION.cff). MIT license,
see [`LICENSE.md`](LICENSE.md).

D.M. Kloppenburg, University of Amsterdam.
