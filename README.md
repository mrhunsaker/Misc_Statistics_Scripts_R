Misc_Statistics_Scripts_R
=========================

Miscellany of statistics scripts for data analysis in the R statistical computing language

Automated validation
--------------------

The `.github/workflows/r-validation.yml` workflow parses the repository's R scripts on pushes and pull requests to `master`. This catches syntax errors but does not test statistical assumptions, numerical output, or interpretation. Add reproducible synthetic-data regression tests as each script gains a stable callable interface.
