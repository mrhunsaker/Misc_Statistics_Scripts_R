# Partial correlation utility

The repository currently contains one reusable statistical script, `pcor.r`. Its main wrapper, `pcor.test()`, estimates the association between two variables while controlling for one or more covariates.

## Function signature

```r
pcor.test(x, y, z, use = "mat", method = "p", na.rm = TRUE)
```

| Argument | Meaning |
|---|---|
| `x`, `y` | Numeric vectors for the two variables whose partial association is estimated. |
| `z` | One control vector or a data frame/matrix of control variables. |
| `use` | Calculation approach: `"mat"` (variance-covariance matrix; default) or `"rec"` (recursive formula). |
| `method` | Correlation type: `"p"` Pearson, `"s"` Spearman, or `"k"` Kendall. |
| `na.rm` | If true, remove rows missing in any variable before calculating. If false, the lower-level correlations/covariances can use different pairwise-complete subsets. |

## Example

```r
source("pcor.r")

set.seed(42)
x <- rnorm(100)
z <- rnorm(100)
y <- 0.5 * x + 0.8 * z + rnorm(100)

pcor.test(x, y, z)
pcor.test(x, y, z, use = "rec", method = "s")
```

The function returns a one-row data frame with `estimate`, `p.value`, `statistic`, `n`, `gn` (number of control variables), `Method`, and `Use`.

## Interpretation

The estimate describes the association between `x` and `y` after accounting for the contribution of variables in `z), under the selected correlation approach. It is not a causal effect. Select Pearson, Spearman, or Kendall based on the measurement scale and analysis plan, and inspect assumptions before interpreting the estimate.

## Implementation-specific statistical cautions

The script calculates its reported p-value using a normal-tail approximation (`pnorm()`) applied to a transformed statistic. It does not use the conventional Student t reference distribution for the Pearson partial-correlation test. Treat the p-value as an implementation-specific approximation and validate it against a trusted statistical package or reference calculation before using it for confirmatory inference.

The `na.rm = FALSE` path deserves particular care: the matrix routine computes some covariance components from pairwise-complete subsets, while the reported `n` is still calculated using complete cases across all variables. With missing data, the estimate and reported sample size can therefore refer to different effective subsets. Prefer complete-case input for validation, or explicitly assess missingness and compare with a method whose missing-data model matches the analysis.

The matrix calculation requires an invertible control-variable covariance matrix. Redundant or collinear controls can make `solve(Szz)` fail or produce unstable estimates. The recursive method can also become numerically unstable when intermediate correlations approach ±1. Check vector lengths, finite values, control-variable redundancy, and the effective sample size relative to the number of controls.

## Reproducible use

This repository is a script collection, not an R package. Load the file explicitly with `source("pcor.r")`. Record the R version, input-variable definitions, control variables, missing-data handling, `use`, and `method`. Review the function source before applying it to a production analysis.

[View pcor.r](https://github.com/mrhunsaker/Misc_Statistics_Scripts_R/blob/master/pcor.r)
