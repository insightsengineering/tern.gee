# Fisher Scoring Algorithm for GEE Models

Fisher Scoring Algorithm for GEE Models

## Usage

``` r
geelm_fit(x, y, id, offset, family, weights, control, corstr)
```

## Arguments

- x:

  (`matrix`)\
  design matrix, sorted by cluster and time.

- y:

  (`numeric`)\
  response.

- id:

  (`vector`)\
  cluster identifiers.

- offset:

  (`numeric`)\
  offset.

- family:

  (`family`)\
  family object.

- weights:

  (`numeric`)\
  observation weights.

- control:

  (`list`)\
  see
  [`geelm_control()`](https://insightsengineering.github.io/tern.gee/reference/geelm_control.md).

- corstr:

  (`string`)\
  correlation structure, see
  [`geelm()`](https://insightsengineering.github.io/tern.gee/reference/geelm.md).

## Value

A list with the estimation results.
