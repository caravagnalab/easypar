# Return the number of tasks with errors

Return the number of tasks with errors

## Usage

``` r
numErrors(R)
```

## Arguments

- R:

  The list of outputs from `run`

## Value

The number of tasks with errors

## Examples

``` r
# Errors can be intercepted. Consider a function
# that can generate some error. The run will not plot and
# the computation will run anyway.

options(easypar.parallel = FALSE)

results = run(
  FUN = function(x) {
    if(runif(1) > .5) stop("Some error")
    x
  },
  PARAMS = lapply(1:5, list),
  silent = TRUE
)
#> [easypar] 2026-12-01 21:58:32.462095 - Overriding parallel execution setup [TRUE] with global option : FALSE
#> [easypar] 1/5 computations returned errors and will be removed.

# Getters that can return the number of errors

numErrors(results)
#> [1] 0
```
