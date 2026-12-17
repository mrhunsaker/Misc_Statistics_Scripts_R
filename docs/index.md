# Miscellaneous Statistics Scripts (R)

A collection of R scripts for statistical analysis. Unlike a single R package with one unified interface, this repository is a toolbox: individual scripts may address different tasks and may have different input requirements and dependencies.

[Browse scripts and project history](https://github.com/mrhunsaker/Misc_Statistics_Scripts_R)

## Before running a script

1. Browse the repository and select the script relevant to the analysis.
2. Read the script's header comments and inspect the data-loading section.
3. Identify required packages and input file formats.
4. Work on a copy of the data and set the working directory or file paths explicitly.
5. Run the script on a small test dataset before using it for a full analysis.

There is no single installation command or common input schema documented for the entire collection. Install packages required by the particular script, rather than assuming every script uses the same dependencies.

## Reproducible analysis

For each analysis, retain the script version, R version, package versions, input-data description, and any parameters or manual edits. Where a script writes output files, verify the destination path and avoid overwriting source data. Review statistical assumptions and output interpretation independently; a script's successful execution does not establish that a method is appropriate for a particular research question.

## Extending the collection

When adding a script, include a concise header describing its purpose, expected inputs, required packages, outputs, and a minimal example. Prefer explicit file paths or clearly documented working-directory assumptions. Keep data separate from reusable code unless the data are intentionally included as a small reproducible example.

For questions about a specific analysis, open an [issue](https://github.com/mrhunsaker/Misc_Statistics_Scripts_R/issues) and identify the script filename, R version, package versions, example input structure, and error message.

## Documented scripts

- [Partial correlation utility](partial-correlation.md) — `pcor.test()`, its arguments, output, and missing-data behavior.
- [Script collection](https://github.com/mrhunsaker/Misc_Statistics_Scripts_R)


## Documented scripts

- [Partial correlation utility](partial-correlation.md) — `pcor.test()`, its arguments, output, and missing-data behavior.
- [Script collection](https://github.com/mrhunsaker/Misc_Statistics_Scripts_R)
