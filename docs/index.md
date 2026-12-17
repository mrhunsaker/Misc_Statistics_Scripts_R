# Miscellaneous Statistics Scripts (R)

A small collection of R scripts for statistical analysis. Unlike an R package with one unified interface, this repository is a toolbox: individual scripts have their own inputs, dependencies, and assumptions.

[Browse scripts and project history](https://github.com/mrhunsaker/Misc_Statistics_Scripts_R)

## Current inventory

The current repository root contains one standalone script:

- `pcor.r` — partial-correlation estimation with one or more control variables. Its public wrapper is `pcor.test()`; see the [partial-correlation guide](partial-correlation.md).

This inventory is based on the current root tree. Update this page when additional scripts are added.

## Before running a script

1. Read the script's header comments and inspect its data-handling code.
2. Identify required packages and expected input types.
3. Work on a copy of the data and set file paths explicitly.
4. Run a small, known-answer example before analyzing a full dataset.
5. Inspect the returned estimates and diagnostics rather than relying only on a p-value.

## Reproducibility and statistical review

For each analysis, retain the script version, R version, package versions, input-data description, and parameters. Review missing-data handling, numerical stability, sample size, and method assumptions. A script's successful execution does not establish that its statistical method is appropriate.

The current `pcor.test()` implementation uses an asymptotic normal approximation for its reported p-value and has specific missing-data behavior; consult the method notes before interpreting inferential output.

## Extending the collection

When adding a script, include a header describing its purpose, expected inputs, required packages, outputs, and a minimal example. Keep reusable code separate from private or identifiable data. Add a corresponding documentation page and update the inventory above.

For a reproducibility issue, include the script filename, R version, package versions, example input structure, and error message.
