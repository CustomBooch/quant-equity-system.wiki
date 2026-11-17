# Architecture

## Two roots

```text
src/quant/    all the code, in layers (below)
record/       data and records written at run time (git-ignored): data/sources/<name>/<date>/, master releases, scores, plans, the audit log
```

`quant.core.paths` names both: `CHECKOUT` and `RECORD`. `REPO` is `RECORD`, and joining a name that is not a record folder (`src`, `docs`) gives
the checkout's, so `REPO / "data/master/..."` and `REPO / "docs/..."` both resolve.

## Layers

```text
core (0) <- data (1) <- features (2) <- models (3) <- portfolio (4) <- execution (5) <- ops (6)
```

A module of layer N imports only layers 0..N (`tools/check_layout.py`). The production commands, from scoring to the engine, load only production
modules (`tools/check_imports.py`, `ROOTS` and `ALLOWED`).

## Data flow

1. **Sources.** Each dataset is a plugin (`quant.data.sources.plugins`): a `Dataset` declaration and a `fetch`. `quant data pull` conforms the rows,
   refuses any row known before the date it describes or after today, and stores the pull with a manifest (rows, date range, sha256).
2. **Features.** `quant.features.sources.monthly_asof` gives each stock, for decision month M, its newest value usable by the last day of M - 1.
3. **Release.** Features are assembled into a release directory (`contracts/RELEASE_V1.md`): every file hashed, validation gates recorded. The
   pointer (`record/panel/MASTER_CURRENT.json`) names the current release; promotion and rollback are commands.
4. **Scores.** `quant.models.scores` verifies the release, checks each model input's coverage, applies the model definition and writes the scores.
5. **Book.** `quant.portfolio.targets` turns scores into a target book under the parameters in `quant.portfolio.model`.
6. **Orders.** `quant.portfolio.plan` writes a tranche plan (hash-identified). `quant.execution.preflight` checks freshness and reachability.
   `quant.execution.engine send` refuses unless preflight says GO, an owner token file for that plan hash exists, the Rust pre-trade check passes and
   the plan was never sent before; every step is appended to a hash-chained audit log. `reconcile` compares fills with the plan.

## Controls on the order path

| Control | Where |
| --- | --- |
| Owner token per plan hash (no code writes tokens) | `quant.execution.engine` |
| No resend of a plan; lock against two senders | `quant.execution.engine`, `quant.execution.audit` |
| Order cap, short cap, gross cap, buy limit, whole-share shorts | `quant.execution.engine`, `rust_core` (fail closed) |
| Audit log chain verified before and after each batch | `quant.execution.audit`, `quant engine verify-audit` |
| Tranche ledger: the next plan of a tranche needs a clean reconciliation | `quant.execution.ledger` |
