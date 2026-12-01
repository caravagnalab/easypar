# Filter out the tasks with errors.

Filter out the tasks with errors.

## Usage

``` r
filterErrors(R)
```

## Arguments

- R:

  The list of outputs from `run`

## Value

The list of tasks without errors

## Examples

``` r
# Errors can be intercepted. Consider a function
# that can generate some error. The run will not plot and
# the computation will run anyway.


results = run(
  FUN = function(x) {
    if(runif(1) > .5) stop("Some error")
    x
  },
  PARAMS = lapply(1:5, list),
  silent = TRUE
)

# Getter that can filter them out

filterErrors(results)
#> $`1`
#> [1] 1
#> 
#> $`2`
#> [1] 2
#> 
#> $`3`
#> [1] 3
#> 
#> $`4`
#> [1] 4
#> 
#> $`5`
#> [1] 5
#> 
```
