# R

R evaluates; Python ingests and builds. R reads only verified releases and writes only to `r/outputs/`.

| File | Holds |
| --- | --- |
| `R/release.R` | `verify_release(dir)`: the release contract (`contracts/RELEASE_V1.md`) in R, the same rules as `quant.core.release` and `rust_core verify-release`: schema, every listed file present with its size and SHA-256, nothing unlisted |
| `R/io.R` | reading a table from a verified release; writing results as JSON |
| `R/stats.R` | Newey-West t (Bartlett kernel, no prewhitening) and block-bootstrap intervals, written from the `sandwich` and `boot` documentation, not ported from Python; the tests compare the two |
| `R/metrics.R` | evaluation of monthly series and books: annualised mean, Sharpe, drawdown, Newey-West t |
| `R/paper_rules.R` | pass rules for a paper-trading record: reject rate, reconciliation delay, slippage, tracking against the model |

```bash
cd r
Rscript -e "renv::restore()"
Rscript -e "testthat::test_dir('tests/testthat')"
```

The package versions are pinned in `r/renv.lock`; CI restores them and runs the tests.
