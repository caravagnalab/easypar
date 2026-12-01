# Vignette for easypar

The `easypar` R package allows you to:

- run R functions in a parallel fashion in a trivial way.
- easily switch between parallel and serial executions of the same calls
  (at runtime).
- save results of paralle computation as far as they are produced (i.e.,
  cache).

`easypar` can help if you have to run several different independent
computations (for instance bootstrap estimates or multiple
local-optimisations) and you want these to be parallel on multi-core
architectures. `easypar` interfaces to `doParallel` in order to make
this task easier to code, and to debug.

The idea is to exploit a code template and switch easily between
parallel and sequential runs of a function. The code skeleton looks like
this

``` r
if(parallel)
{
   R = foreach(i = 1:N) %dopar% { ....fun....  }
}
else
{
   for(i in 1:N) { ....fun... }
}
```

where `f` is the actual computation.

I want to use `parallel = FALSE` when I have to debug `f`, and
eventually, I want to use `parallel = TRUE` to speed up computations.
Parallel execution are hard to debug: inside `%dopar%`, tasks run in
different memory spaces, and thus outputs (i.e., `print` etc) are
asynchronous.

This piece of code is at the base of `easypar`, whose functioning is
shown with some examples.

## Examples

Consider a dummy function `f` that sleeps for some random time and then
print the output.

``` r

f = function(x) 
{
  clock = 2 * runif(1)
  
  print(paste("Before sleep", x, " - siesta for ", clock))
  
  Sys.sleep(clock)
  
  print(paste("After sleep", x))
  
  return(x)
}
```

`f` runs as

``` r

f(3)
```

    ## [1] "Before sleep 3  - siesta for  0.16150027513504"
    ## [1] "After sleep 3"

    ## [1] 3

**Input(s).** We want to run `f` on 4 inputs (random univariate
numbers). We store them in a list where each position is a full set of
parameters that we want to pass to each calls to `f` (list of lists),
named according to the actual parameter names.

``` r

inputs = lapply(runif(4), list)
print(inputs)
```

    ## [[1]]
    ## [[1]][[1]]
    ## [1] 0.834333
    ## 
    ## 
    ## [[2]]
    ## [[2]][[1]]
    ## [1] 0.6007609
    ## 
    ## 
    ## [[3]]
    ## [[3]][[1]]
    ## [1] 0.1572084
    ## 
    ## 
    ## [[4]]
    ## [[4]][[1]]
    ## [1] 0.007399441

`easypar` provides a single function that takes as input `f`, its list
of inputs and some execution parameters for the type of execution
requested. The simplest call runs `f` in parallel, without seeing any
output and just receiving the return values in a list as follows

``` r

library(easypar)
```

    ## Warning: replacing previous import 'cli::num_ansi_colors' by
    ## 'crayon::num_ansi_colors' when loading 'easypar'

``` r

easypar::run(FUN = f, PARAMS = inputs, parallel = TRUE, outfile = NULL)
```

    ## $`1`
    ## [1] 0.834333
    ## 
    ## $`2`
    ## [1] 0.6007609
    ## 
    ## $`3`
    ## [1] 0.1572084
    ## 
    ## $`4`
    ## [1] 0.007399441

We can control the amount (0 to 1) of cores to use at maximum (which are
checked via `doPar`). Other combinations are also possible.

- make each thread dump to a shared `rds` file its result, implementing
  a cache which is usefull if one want to real-time analyze output
  results (with another process).

``` r

easypar::run(FUN = f, PARAMS = inputs, parallel = TRUE, outfile = NULL, cache = "My_task.rds")
```

    ## $`1`
    ## [1] 0.834333
    ## 
    ## $`2`
    ## [1] 0.6007609
    ## 
    ## $`3`
    ## [1] 0.1572084
    ## 
    ## $`4`
    ## [1] 0.007399441

``` r

# Check
cache = readRDS("My_task.rds")
print(cache)
```

    ## $`1`
    ## [1] 0.8403834
    ## 
    ## $`3`
    ## [1] 0.8789801
    ## 
    ## $`4`
    ## [1] 0.2348121
    ## 
    ## $`2`
    ## [1] 0.2028515
    ## 
    ## $`2`
    ## [1] 0.6007609
    ## 
    ## $`1`
    ## [1] 0.834333
    ## 
    ## $`4`
    ## [1] 0.007399441
    ## 
    ## $`3`
    ## [1] 0.1572084

- get outputs to screen (asynchronous per thread) with `outfile`

``` r

easypar::run(FUN = f, PARAMS = inputs, parallel = TRUE, outfile = '')
```

    ## $`1`
    ## [1] 0.834333
    ## 
    ## $`2`
    ## [1] 0.6007609
    ## 
    ## $`3`
    ## [1] 0.1572084
    ## 
    ## $`4`
    ## [1] 0.007399441

- sequentially every tasks in a `for`-loop fashion

``` r

easypar::run(FUN = f, PARAMS = inputs, parallel = FALSE, outfile = '')
```

    ## [1] "Before sleep 0.834333037259057  - siesta for  0.932786994613707"
    ## [1] "After sleep 0.834333037259057"
    ## [1] "Before sleep 0.600760886212811  - siesta for  0.995554777327925"
    ## [1] "After sleep 0.600760886212811"
    ## [1] "Before sleep 0.157208441523835  - siesta for  0.579534489195794"
    ## [1] "After sleep 0.157208441523835"
    ## [1] "Before sleep 0.0073994412086904  - siesta for  1.46576397400349"
    ## [1] "After sleep 0.0073994412086904"

    ## $`1`
    ## [1] 0.834333
    ## 
    ## $`2`
    ## [1] 0.6007609
    ## 
    ## $`3`
    ## [1] 0.1572084
    ## 
    ## $`4`
    ## [1] 0.007399441

## Runtime control of `easypar`

We can disable parallel executions easily.

We have a *global option* to force the execution to go serial, whatever
its source code default behaviour is (`parallel = TRUE` will not work).

When `f` is plugged in a tool and called as

``` r

easypar::run(FUN = f, PARAMS = inputs)
```

which has default `parallel = TRUE`, and you set the global option
`easypar.parallel`, `easypar` will run `f` sequentially.

``` r

options(easypar.parallel = FALSE)
easypar::run(FUN = f, PARAMS = inputs, parallel = TRUE)
```

    ## [easypar] 2026-12-01 21:58:49.577695 - Overriding parallel execution setup [TRUE] with global option : FALSE

    ## [1] "Before sleep 0.834333037259057  - siesta for  1.54504302237183"
    ## [1] "After sleep 0.834333037259057"
    ## [1] "Before sleep 0.600760886212811  - siesta for  1.74920132150874"
    ## [1] "After sleep 0.600760886212811"
    ## [1] "Before sleep 0.157208441523835  - siesta for  0.349881253670901"
    ## [1] "After sleep 0.157208441523835"
    ## [1] "Before sleep 0.0073994412086904  - siesta for  0.0684826653450727"
    ## [1] "After sleep 0.0073994412086904"

    ## $`1`
    ## [1] 0.834333
    ## 
    ## $`2`
    ## [1] 0.6007609
    ## 
    ## $`3`
    ## [1] 0.1572084
    ## 
    ## $`4`
    ## [1] 0.007399441

## Errors handling

``` r

# Hopefully r will crash at least once but not all calls
f = function(x) 
{
  if(runif(1) > .5) stop("Boom!!")
  
  "Ok"
}

# Restore parallel and run
options(easypar.parallel = TRUE)
runs = easypar::run(FUN = f, PARAMS = inputs, parallel = TRUE, outfile = NULL)
```

    ## [easypar] 2026-12-01 21:58:53.330216 - Overriding parallel execution setup [TRUE] with global option : TRUE

    ## [easypar] 1/4 computations returned errors and will be removed.

``` r

# inspect and filter function
numErrors(runs)
```

    ## [1] 0

``` r

runs
```

    ## $`1`
    ## [1] "Ok"
    ## 
    ## $`2`
    ## [1] "Ok"
    ## 
    ## $`3`
    ## [1] "Ok"

``` r

filterErrors(runs)
```

    ## $`1`
    ## [1] "Ok"
    ## 
    ## $`2`
    ## [1] "Ok"
    ## 
    ## $`3`
    ## [1] "Ok"
