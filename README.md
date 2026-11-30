# Stock Watchlist

A simple stock watchlist manager: a small Flask web app (English UI) that
stores data in `watchlist.json`, plus a standalone cron script that refreshes
market data after the close using `yfinance`.

## Files

| File | Purpose |
|---|---|
| `app.py` | Flask web app (add / update / delete stocks) |
| `templates/index.html` | English UI |
| `storage.py` | Shared JSON-file storage (cross-process lock + atomic writes) |
| `update_prices.py` | After-close cron script (yfinance) |
| `watchlist.json` | The data file (one JSON array, one object per stock) |

Each stock record contains: `code`, `name`, `price`, `buy_price`,
`position`, `ma5`, `ma20`, `renko`, `trend`, `signal`, `notes`.

## Run the web app

```bash
cd /media/viva/agent/dsh/deepro/watchlist
yf_env/bin/python app.py
# then open http://127.0.0.1:5000
```

* **Add** a stock: only Code, Name, Buy Price, Position are entered.
* **Edit** a stock: only Name, Trend, Signal, Notes are editable
  (click **Edit** on a row).
* **Delete** a stock: click **Delete** on a row.
* **Update** (top-right button): runs `update_prices.py` on demand — the
  same code path as the cron script, with `--force` (a manual click bypasses
  the market-hours check). The button shows *Updating…* while the script runs
  and the page reloads automatically when it finishes; if any ticker fails,
  the script output is shown in an alert.

Market fields (`price`, `ma5`, `ma20`, `renko`, `trend`, `signal`) are not
edited manually in the app — they are maintained by the cron script / the
Update button.

## Cron script (after-close update)

`update_prices.py` reads `watchlist.json` and, for every stock, fetches
1 year of daily bars via `yfinance`, then sets:

* `price`  — last close
* `ma5`    — average of the last 5 closes
* `ma20`   — average of the last 20 closes
* `renko`  — Renko sequence label of the last 3 segments, e.g. `4D6U8D`
             (U = up brick, D = down brick). Built with mplfinance Renko
             using `brick_size='atr'`, `atr_length=14` (same settings as
             `yfrk_db.py`), run-length encoded, keeping the last 3 segments.
             The last letter is the current direction (…D = down, …U = up).
* `trend`  — `Up` / `Down` / `Flat` (MA5 vs MA20)
* `signal` — `Buy` / `Sell` / `Hold` (price vs MA5, MA5 vs MA20)

User-edited fields (name, buy price, position, notes) are preserved.
If the US market is still open (09:30–16:00 ET, Mon–Fri) the script skips;
use `--force` to override.

Run it manually:

```bash
cd /media/viva/agent/dsh/deepro/watchlist
yf_env/bin/python update_prices.py            # normal run
yf_env/bin/python update_prices.py --force    # ignore market-hours check
```

Install in crontab (Mon–Fri 16:30 US/Eastern, i.e. after the close):

```cron
30 16 * * 1-5 cd /media/viva/agent/dsh/deepro/watchlist && /media/viva/agent/dsh/deepro/watchlist/yf_env/bin/python /media/viva/agent/dsh/deepro/watchlist/update_prices.py >> /media/viva/agent/dsh/deepro/watchlist/update_prices.log 2>&1
```

(If the server's timezone is not US/Eastern, set `CRON_TZ=America/New_York`
above the line, or adjust the minute/hour fields accordingly.)

## Data format

`watchlist.json`:

```json
[
  {
    "code": "AAPL",
    "name": "Apple Inc.",
    "price": 347.42,
    "buy_price": 180.5,
    "position": 100,
    "ma5": 344.41,
    "ma20": 338.89,
    "renko": "4D6U8D",
    "trend": "Up",
    "signal": "Buy",
    "notes": "long-term holding"
  }
]
```

Writes are atomic (temp file + rename) and serialized with an exclusive
file lock (`watchlist.json.lock`), so the web app and the cron script can
run at the same time without corrupting the data.
