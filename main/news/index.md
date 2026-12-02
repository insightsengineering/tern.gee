# Changelog

## tern.gee 0.1.6.9001

- Removed the dependency on `geeasy`. The GEE fitting engine needed by
  [`fit_gee()`](https://insightsengineering.github.io/tern.gee/reference/fit_gee.md)
  (adapted from `geeasy` and `geeM`) is now part of `tern.gee`, with
  `Matrix` as a new dependency.
- Changed the package license to GPL-3, as required by the adapted
  `geeasy` / `geeM` code.
- Fixed [`summary()`](https://rdrr.io/r/base/summary.html) failing on
  [`fit_gee()`](https://insightsengineering.github.io/tern.gee/reference/fit_gee.md)
  results when the data contain missing values (an issue inherited from
  `geeasy`). \# Up version `rtables` package version to 0.6.17.

## tern.gee 0.1.5

CRAN release: 2024-08-23

- Up version `emmeans` package version to 1.10.4.

## tern.gee 0.1.4

CRAN release: 2024-06-12

- Change package maintainer to Joe Zhu.

## tern.gee 0.1.3

CRAN release: 2023-12-12

- Added badges to README.
- Minor updates including package description.

## tern.gee 0.1.0

- First release.
- Updated pkgdown site, introduction vignette, and README, added unit
  tests.
- Added examples for `fit_gee`, `lsmeans`, `s_lsmeans_logistic`,
  `summarize_gee_logistic`.
