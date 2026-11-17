# Adding a dataset

A new data source is one file in `src/quant/data/sources/plugins/` plus one row in `quant.core.licences`. The pull, the point-in-time checks, the store,
the manifest, the command line and the monthly join to the panel are shared code (`quant.data.sources`, `quant.features.sources`).

```text
fetch (your code)  ->  conform + validate  ->  record/data/sources/<name>/<pull date>/{data.parquet, MANIFEST.json}  ->  load(as_of)  ->  monthly_asof  ->  (permno, month, features)
```

## 1. Record the terms

Add a row to `SOURCES` in [src/quant/core/licences.py](https://github.com/CustomBooch/quant-equity-system/blob/main/src/quant/core/licences.py): the name your dataset will cite, what it may be used for
(`yes`, `no`, `unconfirmed`), whether it feeds production (it does not, until a registered specification adopts it), and where the terms are kept.
`quant data pull` refuses a dataset whose licence row is missing, and a contract test fails.

## 2. Declare the dataset and fetch it

```python
# src/quant/data/sources/plugins/acme_estimates.py
import pandas as pd

from quant.data.sources.base import DataSource, Dataset, PullRequest
from quant.data.sources.registry import register


@register
class AcmeEstimates(DataSource):
    dataset = Dataset(
        name="acme_estimates",                  # store folder and command-line name
        licence="Acme (research licence)",      # the row from step 1
        entity="ticker",                        # permno, ticker, cik, cusip, or market
        observed="fiscal_period_end",           # the date the value describes
        known="released_at",                    # the date it became public: the as-of join never uses a row before this
        columns={"eps_mean": "float64", "n_analysts": "int64"},
        lag_days=0,                             # set a defensible delay if `known` is not a real publication date
        description="Acme consensus EPS, one row per company and fiscal period",
    )

    def fetch(self, request: PullRequest) -> pd.DataFrame:
        ...                                     # call the API or read the file; return the key columns and every declared column
```

A file exported by hand (a library download, a vendor workbook) needs no `fetch`: subclass `FileSource` (`quant.data.sources.files`) and set
`path` and, if the headers differ, `rename`.

Keys come from the environment, never from the code: add the variable to `.env` with `dotenvx set NAME value` and run the pull under `dotenvx run --`.

## 3. Pull, check, inspect

```text
tools/py -m quant data list
dotenvx run -- tools/py -m quant data pull acme_estimates --start 2024-01-01 --entities AAPL,MSFT
tools/py -m quant data check acme_estimates --as-of 2026-11-01
tools/py -m quant data show acme_estimates
```

A pull is refused, and nothing is written, if a row is known before the date it describes or after today, if a key is missing or repeated, or if
the pull is empty. Each pull is kept beside the earlier ones; `load` reads the newest and checks it against the hash in its manifest.

## 4. Turn it into monthly features

```python
from quant.data.sources import registry, store
from quant.features.sources import monthly_asof

src = registry.get("acme_estimates")
rows = store.load(src)
feats = monthly_asof(rows, src.dataset, months, link=ticker_to_permno, max_age_days=200)     # (permno, month, acme_estimates_eps_mean, ...)
```

For decision month M the join uses each stock's newest value usable by the last day of M - 1, the same cut-off as every panel feature. A dataset
keyed by ticker, CIK or CUSIP needs `link`: rows `(id, permno, start, end)`.

## 5. Tests

Follow `src/quant/data/sources/tests/test_sources.py`: replace any HTTP call with a fake, check that `fetch` returns one row per entity and period with
the right dates, and that `validate` passes. The repository-wide tests already check that the declaration is sound and that its licence row exists.

## What this does not do

Joining features to the panel does not change the traded model. Testing a dataset as a model input is research, which during the forward-first pause
([FORWARD_FIRST.md](https://github.com/CustomBooch/quant-equity-system/wiki/Home)) needs the owner's recorded exception, and adopting it needs a registered specification.
