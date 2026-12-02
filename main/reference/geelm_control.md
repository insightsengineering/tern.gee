# Control Settings for GEE Estimation

Settings for controlling technical details of the GEE fitting in
[`geelm()`](https://insightsengineering.github.io/tern.gee/reference/geelm.md).

## Usage

``` r
geelm_control(
  init.beta = NULL,
  init.phi = 1,
  tol = 1e-05,
  maxit = 20,
  scale.fix = FALSE,
  useP = TRUE,
  std.err = "san.se"
)
```

## Arguments

- init.beta:

  (`numeric` or `NULL`)\
  initial values for the mean structure parameters. If `NULL`, these are
  obtained from a GLM fit.

- init.phi:

  (`number`)\
  initial value of the dispersion parameter.

- tol:

  (`number`)\
  tolerance for asserting convergence.

- maxit:

  (`count`)\
  maximum number of iterations.

- scale.fix:

  (`flag`)\
  whether the dispersion parameter should be fixed at `init.phi`.

- useP:

  (`flag`)\
  whether to use the n-p correction for the dispersion and correlation
  estimates.

- std.err:

  (`string`)\
  standard error estimation method, either `"san.se"` (sandwich) or
  `"naive"`.

## Value

A list of values used for controlling model fitting.
