# Fit a GEE Model with the `geelm` Engine

Estimates mean structure parameters and their sandwich standard errors
for generalized linear models with correlated observations. The returned
object has class `geelm` and is compatible with the `geeglm` methods
from `geepack` (e.g. [`summary()`](https://rdrr.io/r/base/summary.html),
`QIC()`) as well as with `emmeans`.

## Usage

``` r
geelm(
  formula,
  id,
  waves,
  data,
  family,
  corstr = "exchangeable",
  Mv = 1,
  control = geelm_control()
)
```

## Arguments

- formula:

  (`formula`)\
  model formula, possibly including an offset.

- id:

  (`name`)\
  variable in `data` identifying the clusters. Required.

- waves:

  (`name`)\
  numeric variable in `data` giving the time ordering within clusters.
  Only the ordering is used. Required.

- data:

  (`data.frame`)\
  input data.

- family:

  (`family`)\
  error distribution and link function.

- corstr:

  (`string`)\
  correlation structure, one of `"independence"`, `"exchangeable"`,
  `"ar1"`, `"m-dependent"` or `"unstructured"`.

- Mv:

  (`count`)\
  order of the `"m-dependent"` structure.

- control:

  (`list`)\
  see
  [`geelm_control()`](https://insightsengineering.github.io/tern.gee/reference/geelm_control.md).

## Value

Object of class `geelm` (inheriting from `geeglm`, `gee`, `glm`, `lm`).
