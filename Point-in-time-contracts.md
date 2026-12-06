# Point-in-time contracts

The rules that separate the time a fact describes from the time the strategy could know it, where each is implemented, and the test that checks it. "Checked on data" means the test reads the engine build `panel/_build/run1/work.duckdb` (read-only) or the current master release, and is skipped on a machine that does not hold them. Last run: 2026-10-25, all passing (see [TESTING.md](https://github.com/CustomBooch/quant-equity-system/wiki/Home)).

## 1. Knowledge dates

Every source becomes a table of `(key, knowledge_date, values)`. A feature for decision month M uses the latest record with `knowledge_date` **strictly before** the first day of M, and only inside the family's admissibility window; outside it every column of the family is empty (`panel/features/asof.py::_asof`, windows in `ADMISSIBLE` and `panel/features/registry.py::KD_WINDOW`).

| Source (table) | Fact dated by | Knowledge date | Registry status | Implemented in |
| --- | --- | --- | --- | --- |
| Compustat quarterly (`fund_pit`) | fiscal quarter end `datadate`, report date `rdq` | `rdq + 1`; trailing inputs only from quarters reported on or before the current `rdq` | `TIMING_VERIFIED_VALUES_CURRENT_VINTAGE` | `panel/pit/fundamentals.py` |
| Compustat annual (`funda_pit`) | `datadate` | `datadate + 183` (rule, not an observed filing date) | `CONSERVATIVE_LAG` | same |
| I/B/E/S consensus (`ibes_cons_pit`) | `statpers` | `statpers + 3` | `PIT_VERIFIED` | `panel/pit/ibes.py` |
| I/B/E/S surprises (`ibes_surp_pit`) | announcement `anndats_act` | `anndats_act + 1` | `PIT_VERIFIED` | same |
| 13F ownership (`io_pit`) | filing date `fdate` | `fdate + 60` (rule) | `CONSERVATIVE_LAG` | `panel/pit/ownership.py` |
| MSCI ESG (`esg_pit`) | `rating_date` | `rating_date + 30` (rule) | `CONSERVATIVE_LAG` | `panel/pit/esg.py` |
| Form 4 (`insider_tx`), EDGAR (`edgar_events`) | `filing_date` | `filing_date + 1` | `PIT_VERIFIED` | `panel/pit/insider.py`, `edgar.py` |
| FISD ratings (`credit_ratings`) | `rating_date` | `rating_date + 1` | `PIT_VERIFIED` | `panel/pit/credit.py` |
| Fails to deliver (`ftd_monthly`) | month `fmonth` | month end + 30 (rule) | `CONSERVATIVE_LAG` | `panel/pit/ftd.py` |
| Treasury, VIX | trading `date` | `date + 1` | `MARKET_DATA` | `panel/pit/macro.py` |
| ALFRED macro (`alfred_obs`) | `observation_date` | `vintage_date` (real-time vintages) | `REALTIME_VINTAGE` | same |
| CRSP prices | trade date | data through the last trading day of M-1 | `MARKET_DATA` | `panel/features/price.py` |

Tests: `panel/validation/tests/test_pit_contracts.py::test_declared_knowledge_lag_holds_on_every_row` (every row of every table above has exactly the declared lag; checked on data), `test_fails_to_deliver_known_30_days_after_the_month_end`, `test_fundamentals_are_never_known_before_the_period_ends`, `test_macro_vintages_never_precede_the_observation`, `test_panel_knowledge_dates_are_before_the_decision_month_and_inside_the_window` (all 16 `kd_*` columns of the panel), `test_asof_uses_the_latest_record_known_strictly_before_the_month` (synthetic: a record dated on the month start is not yet known; an old record outside the window empties the family). Existing: `test_required.py::test_12_pit_leakage`, `test_13_knowledge_date_monotonicity`, `test_14/15` (no forward or backward fill), and the planted faults in `test_planted.py`.

## 2. Restatements: a limitation, not a control

Compustat as held is the **current vintage**. The report date makes the *timing* point in time, but the *values* are the latest restated figures; the source keeps one record per (firm, fiscal period), so the original figures are not available. I/B/E/S and CRSP are also as delivered. Only the macro series use real vintages.

Tests that keep this visible: `test_compustat_features_never_claim_point_in_time_values` (no Compustat feature may carry a point-in-time status; all 20 quarterly features carry `TIMING_VERIFIED_VALUES_CURRENT_VINTAGE`) and `test_compustat_holds_one_record_per_firm_period` (on data; fails if vintages are ever added, which must then update this section). The fix is a vintage source (Compustat Snapshot through WRDS, or as-reported data from another vendor), compared with the current inputs before any use.

## 3. Labels, walk-forward splits, embargo and purging

* Labels: `fwd_ret_h` at decision month M compounds months M to M+h-1 (`panel/targets/forward.py`); a label with a missing month is empty and flagged `fwd_incomplete_h`; after a delisting the remaining months earn zero and `fwd_delist_h` is set. Targets read only the spine, the security state and market returns. Tests: `test_forward_labels_end_where_declared_and_are_empty_when_incomplete` (on data), `test_required.py::test_08_delisting_handling`, `test_09_target_isolation_static`.
* Frozen C3 engine (`lab/run.py::run`, frozen): annual January refit, expanding window, embargo = target horizon. Test `tests/contracts/test_walkforward_contracts.py::test_frozen_engine_folds_embargo_the_target_horizon` runs the unchanged fold loop on a synthetic frame for the 1-, 3-, 6- and 12-month and industry-relative targets and checks, for every test year 2006-2025, that every training label window closes before the test year starts (purging) and that the last training month is more than h months before it. A mutation that removes the embargo makes it fail.
* Live the model fit (`src/quant/models/definition.py`): trains on every labelled row; labels whose window ends after `LABEL_CUTOFF` (2025-09) are set missing (`definition.label`), and the training frame stops at that month, so 2026 outcomes cannot enter a fit. Test: `test_live_labels_are_sealed_after_the_research_cutoff`; the model definition's own tests proves the label and the training frame equal the registered research recipe (`lab/core/tune_train.py::target`, `lab/core/feat_train.py::load`). The research cutoffs themselves (discovery 2025-09-30, V0 training before 2025-07, holdout from 2023-01, C3 target 3m with 3-month embargo) are pinned by `test_research_cutoffs_are_unchanged`.
* Master releases seal 2026 outcomes (gate `forward_returns_sealed`); checked independently on the current release by `src/quant/features/ciqfill/tests/test_bridge_contracts.py::test_outcomes_are_sealed_from_2026`.

## 4. Identifiers, delistings and the universe

* CUSIP to PERMNO mapping is dated (`panel/identifiers/history.py::map_cusip8`): a date inside a CUSIP interval wins over one within the 31-day gap after an interval; two PERMNOs at the same rank make the row ambiguous, and it is excluded and logged, never guessed. Test: `test_cusip_mapping_excludes_ambiguous_matches_and_logs_them` (synthetic). Existing: `test_required.py::test_04_identifier_integrity`, `test_planted.py::test_a_gvkey_link_that_starts_after_the_month_is_detected`.
* The universe for month M is decided from the security state of M-1 only (`panel/universe/flags.py`). Existing: `test_required.py::test_11_universe_isolation`, `test_planted.py::test_universe_flags_computed_from_the_predicted_month_are_detected`.
* Bridge months: stocks listed after 2026-06 have no PERMNO and cannot enter (open owner decision, `the wiki page Home` section 1).

## 5. Bridge months 2026-07 to 2026-10

Different sources from the engine months (Capital IQ, Yahoo, SEC, Compustat to 2026-10-09). `src/quant/features/ciqfill/tests/test_bridge_contracts.py` checks on the current release: the bridge flag marks exactly those four months; every the model input stays within 10 points of its June coverage (the score rail of amendment A4); July, September and October keep at least 98% of the previous month's investable stocks. **August keeps 93.6%** (audit finding 1, open): recorded as a strict expected failure, which turns into a failure when a fixed release is promoted.

## Not covered

Observed availability for the rule-based lags (13F, ESG, fails to deliver, annual Compustat) is not measured, only the declared rule. Delisting returns are taken as CRSP delivers them; their completeness is flagged, not imputed. The raw-file immutability test (`test_required.py::test_03`) is skipped on this machine because the raw CRSP file is archived (`data/archive_raw_frozen`); the git half of that test is run separately by `tests/contracts/test_protected_assets.py`.
