# Objective-bayes: what a default prior should keep flat

The argument behind [flatcor](https://github.com/dm-k1/flatcor), an R package
for objective Bayes factors and estimation in linear regression, and the
paper that makes it: why a choice of default prior is needed, what the four
candidate priors are, how they relate to the priors already in use, and which
to recommend.

> Define what's possible, not what you expect.

When a default Bayes factor tests one regression coefficient, the answer can
depend on how many other predictors are in the model. Whether it does depends
on what the default prior keeps flat as predictors are added.

With one predictor the answer is easy: a flat prior on the correlation. With
more, draw correlation matrices with every valid matrix equally likely and
watch what the number of predictors $k$ does. One quantity stays flat by
itself, the **partial correlation** of the outcome with each predictor; the
marginal correlation narrows, and the explained variance $R^2$ grows
([`docs/1_why_a_choice.md`](https://github.com/dm-k1/flatcor-paper/blob/main/docs/1_why_a_choice.md)):

![What adding predictors does to random correlation matrices](https://raw.githubusercontent.com/dm-k1/flatcor-paper/main/docs/figures/motivation_what_k_does.png)

That leaves four candidate default priors. Three form one family with
$R^2 \sim$ Beta($a$, 1), each flat on one quantity for every $k$: **joint flat
partial r** (what random matrices give; $a = k/2$), **flat R** and **flat R-squared**
(the total held fixed, so each partial correlation narrows as $k$ grows). The
fourth is **independent flat partial r**.

## Three repositories, and where each stands

| Repository | What it holds | Status |
|---|---|---|
| [**flatcor**](https://github.com/dm-k1/flatcor) | the R package | version 2, usable |
| [**flatcor-simulation-studies**](https://github.com/dm-k1/flatcor-simulation-studies) | project 1, the validation: six studies of whether each prior works correctly within the Bayesian framework | full run done for three priors; independent flat partial r waits for the next one |
| | project 2, the prior comparison: how the priors differ in the decisions they lead to | first stage built, not run yet |
| [**flatcor-paper**](https://github.com/dm-k1/flatcor-paper) | the argument for the priors, their derivations, and how they relate to priors already in use | argument and derivations written; the paper itself not started |

New here? Start with
[why a choice of prior is needed](https://github.com/dm-k1/flatcor-paper/blob/main/docs/1_why_a_choice.md),
or with the [package](https://github.com/dm-k1/flatcor) if you want to use it.

## Open questions

- **The empirical question between the priors:** how explained variance grows
  with the number of predictors in published regressions. Joint flat partial r
  predicts a median $R^2$ of .76 with 5 predictors; flat R predicts .25 and
  flat R-squared .50 at any size.
- **How the priors behave in use** (project 2 of the simulation studies): how often the test of a
  term finds an effect, confirms a null or stays undecided as $k$ and $n$
  change, and how well the estimates do.
- **Benchmarks in variable selection** against the robust, hyper-g/n and
  intrinsic priors (BAS package), and a reanalysis of real data.

## Working with this repository

Each part is its own repository, included here as a git submodule pinned to one
commit. Clone everything at once with:

```bash
git clone --recurse-submodules https://github.com/dm-k1/Objective-bayes
```

`git submodule update --remote` moves the parts to their latest `main`.

## Citing and license

Cite this work with the entry in [`CITATION.cff`](CITATION.cff) (GitHub: "Cite
this repository"). MIT license, see [`LICENSE.md`](LICENSE.md).

## Author

D.M. Kloppenburg, University of Amsterdam.
