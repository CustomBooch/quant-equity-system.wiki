# quant-equity-system wiki

A point-in-time US equity research and paper-trading framework. The repository README has the quick start; these pages hold the detail.

| Page | What it covers |
| --- | --- |
| [[Architecture]] | The two roots, the layers and the import rule, the data flow from source to broker, the controls on the order path |
| [[Adding a dataset\|Adding-a-dataset]] | A new data source as a plugin: declare it, pull, check, join monthly without look-ahead |
| [[Point-in-time contracts\|Point-in-time-contracts]] | The rules that keep every feature free of look-ahead, and the tests that hold them |
| [[Rust core\|Rust-core]] | The Rust order planner, pre-trade checks, release verification and kernels |
| [[R]] | The R side: the release verifier, statistics, evaluation metrics, paper-trading pass rules |
| [[Statistics reference\|Statistics-reference]] | The statistics module: Newey-West, bootstraps, Holm, ranks, the deflated Sharpe ratio |

## Releases

A release is a folder of data with a manifest that lists every file, its size and its SHA-256. Before any code reads a release, it checks the folder
against the manifest and refuses it if a file is missing, changed or unlisted. That check exists in Python (`quant.core.release`), Rust
(`rust_core verify-release`) and R (`r/R/release.R`), and all three follow one specification, which stays in the repository rather than the wiki:
[`contracts/RELEASE_V1.md`](https://github.com/CustomBooch/quant-equity-system/blob/main/contracts/RELEASE_V1.md).
