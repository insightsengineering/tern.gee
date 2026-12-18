# tern.gee 0.1.6.9001

* Removed the dependency on `geeasy`. The GEE fitting engine needed by `fit_gee()` (adapted from
  `geeasy` and `geeM`) is now part of `tern.gee`, with `Matrix` as a new dependency (#87).
* Changed the package license to GPL-3, as required by the adapted `geeasy` / `geeM` code.
* Fixed `summary()` failing on `fit_gee()` results when the data contain missing values
  (an issue inherited from `geeasy`).
# Up version `rtables` package version to 0.6.17.

# tern.gee 0.1.5

* Up version `emmeans` package version to 1.10.4.

# tern.gee 0.1.4

* Change package maintainer to Joe Zhu.

# tern.gee 0.1.3

* Added badges to README.
* Minor updates including package description.

# tern.gee 0.1.0

* First release.
* Updated pkgdown site, introduction vignette, and README, added unit tests.
* Added examples for `fit_gee`, `lsmeans`, `s_lsmeans_logistic`, `summarize_gee_logistic`.
