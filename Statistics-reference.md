# lab.stats

Python's reference implementation (legacy conventions; no new features, see [the wiki page Home](https://github.com/CustomBooch/quant-equity-system/wiki/Home)). One canonical implementation of the Newey-West t and the two block bootstraps. **New code imports from `lab.stats`.**

```
python -m pytest lab/stats/tests -p no:cacheprovider      # 29 tests
```

## Existing definitions (left untouched)

| Definition | Status | Equivalent here |
|---|---|---|
| `lab/run.py: nw_t` (6 lags; imported by about 30 modules) | hash-frozen in `lab/prospective/frozen/FREEZE.json`, do not edit | `nw_t` (exact) |
| `lab/prospective/a1.py: nw_t_matrix` | hash-frozen in `A1_FREEZE.json` | `nw_t_matrix` (exact) |
| `legacy_research/signal_batch_02/e6_returns.py: nw_t` (3 lags, tuple) | finished study | `nw_mean_t` (exact) |
| `legacy_research/signal_mining/code/metrics.py: nw_t` (6 lags, tuple) | finished study | `nw_mean_t` (exact) |
| `lab/n3a/evaluate.py: hac` (statsmodels) | finished study | `hac_mean_ols`; statsmodels agrees with `nw_t` to 1e-9 |
| Moving block: `lab/c5/common.py`, `lab/divgics/common.py`, `rank_signals.core.metrics` (paired Sharpe) | already run | `moving_block_draws`, `moving_block_ci` (exact, same seed) |
| Stationary: `lab/discovery/common.py`, `lab/portfolio/robust.py` | already run | `stationary_draws`, `stationary_ci` (exact, same seed) |

Editing a frozen file changes its hash and breaks the registered freeze, and editing a module that produced recorded results risks silent drift, so the old copies stay. Where a result must be re-derived, the equivalence tests show the new code gives the same number.

## Conventions that differ between copies

* Lags: 6 in `lab/run.py` and signal_mining, 3 in the e6 study. `nw_t(x, lags=...)` takes it explicitly; the default is 6.
* The tuple versions cap lags at n - 1; `lab/run.py` does not. They differ only when lags >= n, which the 12-observation minimum rules out.
* No small-sample correction, normal p-values. On short samples (the forward test) this is liberal; a fixed-b or bootstrap p-value is the remedy.
* Independent checks: statsmodels HAC (exact agreement) and `arch` bootstraps (agreement within Monte-Carlo noise, since they draw differently).
