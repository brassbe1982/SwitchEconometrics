## Resubmission

SwitchEconometrics 1.0.1. This is a resubmission of a new package: version
1.0.0 was submitted on 23 November 2026 and reviewed by Leonie Gamer on 17
December 2026.

The review asked:

> Please always make sure to reset to user's options(), working directory
> or par() after you changed it in examples and vignettes and demos.
> -> inst/doc/classical-esr.R, etc.

What was changed:

- The three vignettes (`classical-esr`, `treatment-effects` and
  `simulation-validation`) set `options(width = 90)` in their set-up chunk.
  They now save the user's value with `old_options <- options(width = 90)`
  and restore it in a final chunk with `options(old_options)`.
- No example, vignette, test or package function changes the working
  directory or `par()`, and no other `options()` call exists in the
  package. When a function that draws random numbers is given a seed
  (`switch_bootstrap()`, the multistart perturbations of `switch_fit()`),
  it restores the user's random-number state on exit.

We also completed the help pages:

- six registered S3 methods without a help page are now documented
  (`print` and `format` for `switch_spec`, and `print` for `switch_test`,
  `se_distribution`, `switch_data` and `se_parmap`);
- the `\value` sections of `switch_fit()`/`esr()`, `switch_model()` and
  `switch_control()` describe the components of the returned objects;
- every page with a `print()` method states that it returns `x` invisibly.

Estimators, results and the user interface are unchanged from 1.0.0.

## Test environments

| Environment | Version | Result |
| --- | --- | --- |
| Local: Windows 11 Pro, R 4.6.2, `R CMD check --as-cran` | 1.0.1 | 0 errors, 0 warnings, 1 note (V8, below) |
| GitHub Actions: Windows, macOS and Ubuntu; R release, devel and oldrel-1 | 1.0.1 | 8 of 9 jobs pass (run 11, 18 Dec 2026); the macOS R-devel job did not run: GitHub assigned it no runner (capacity constraints) and cancelled it |
| win-builder R-release (R 4.6.2) and R-devel (r91109) | 1.0.1 | 0 errors, 0 warnings, 1 note each (below) |

## R CMD check results

0 errors | 0 warnings | 1 note

- **"New submission".**
- **"Possibly misspelled words in DESCRIPTION": Falco, Heckman, Lokshin,
  Sajaia, Veronesi, Yesuf.** These are the surnames of the authors of the
  cited methods: Di Falco, Veronesi and Yesuf (2011); Heckman (1979);
  Lokshin and Sajaia (2004).

Locally there is also "Skipping checking math rendering: package 'V8'
unavailable". V8 is not installed on the development machine.
win-builder, which has V8, checks the HTML manual without a note.

## Tests and examples

- Every example runs in under 1 second.
- The test suite takes under 1 minute on CRAN. Longer tests are skipped on
  CRAN with `skip_on_cran()`.
- The vignettes take about 20 seconds in total. Heavier results (the Monte
  Carlo study and the benchmarks) are precomputed and quoted in the text.

## Downstream dependencies

None (new package).
