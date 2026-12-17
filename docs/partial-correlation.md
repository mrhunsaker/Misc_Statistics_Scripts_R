# Partial correlation utility

The repository currently contains a reusable partial-correlation implementation in `pcor.r`. Its main public function is `pcor.test()`, which estimates the association between two variables while controlling for one or more covariates.

## Function signature

```r
pcor.test(x, y, z, use = "mat", method = "p", na.rm = TRUE)
```

| Argument | Meaning |
|---|---|
| `x`, `y` | Numeric vectors for the two variables whose partial association is being estimated. |
| `z` | One control vector or a data frame/matrix of control variables. |
| `use` | Calculation approach: `"mat"` (variance-covariance matrix; default) or `"rec"` (recursive formula). |
| `method` | Correlation type: `"p"` Pearson, `"s"` Spearman, or `"k"` Kendall. |
| `na.rm` | Missing-data handling. When true, rows missing in any of x, y, or z are removed together before estimation. |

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

The function returns a one-row data frame with the partial-correlation estimate, p-value, test statistic, sample size, number of control variables, correlation method, and calculation method.

## Interpretation

The estimate describes the association between `x` and `y` after accounting for the linear/statistical contribution of the variables in `z` under the selected correlation approach. It is not a causal effect. Choose Pearson, Spearman, or Kendall based on the measurement scale and analysis plan, and inspect assumptions before interpreting the p-value.

## Missing values and numerical constraints

With `na.rm = TRUE`, listwise deletion is applied across the combined variables. This changes the effective sample size and can introduce bias when missingness is not ignorable. The matrix implementation also checks whether the control-variable covariance structure is suitable for inversion; collinear or redundant controls can make the calculation unstable or undefined.

This repository is a miscellaneous script collection, not an R package. Load the file explicitly with `source("pcor.r")`. Review the function source before applying it to a production analysis.

[View pcor.r](https://github.com/mrhunsaker/Misc_Statistics_Scripts_R/blob/master/pcor.r)