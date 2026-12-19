# stock-signals

A personal, fully automated **buy/sell signal scanner** for US stocks, ETFs, indices and a few macro series (about 90 symbols). Every morning it downloads fresh prices, calculates three technical indicators on both **weekly** and **daily** charts, applies a fixed set of buy and sell rules, and publishes a plain-text report. A daily Claude task then reads the report and sends you a summary of the changes and current lists.

> Technical-analysis output only. This is not investment advice, and the rules have not been back-tested.

## How it works

```
Claude scheduled task (08:30 Malaysia time) starts the workflow
        |
        v
GitHub Actions workflow (runs the scan, about 30 seconds)
        |
        v
signals.py  --> downloads daily prices (Yahoo Finance; SOFR from FRED)
            --> builds weekly bars from the daily data
            --> calculates SKDJ, MACD and RSI
            --> applies the buy / sell rules
            --> writes the report
        |
        v
latest.txt / latest.csv  (committed back to this repository)
        |
        v
The same Claude task waits for the run to finish, reads latest.txt,
compares it with the previous report, and sends the daily summary.
A second Claude task sends a weekly summary every Saturday morning.
```

1. **Triggers:** `.github/workflows/daily-signals.yml` can be started two ways. (a) The daily Claude task starts it at 08:30 Malaysia time through the GitHub API (`workflow_dispatch`), which starts within seconds. (b) You can start it by hand from the **Actions** tab (*Run workflow*). Both start the scan immediately. The workflow has no schedule of its own, because GitHub's scheduler can start jobs hours late.
2. **Data:** daily prices for the last 5 years from Yahoo Finance (`yfinance`). Only *completed* daily bars are used. Weekly bars (weeks ending Friday) are built from the daily data, so the current week is an in-progress candle based on the latest completed day.
3. **Report:** the newest result is always `latest.txt` (human-readable) and `latest.csv` (every indicator value). Dated copies are kept in `signal_reports/`.

## The indicators

| Indicator | Setting | Used on |
|---|---|---|
| **SKDJ** (slow KDJ) | N = 9, M = 3 | weekly and daily |
| **MACD** | fast 5, slow 15, signal 5 | weekly |
| **RSI** | 14 periods, plus a 14-period moving average of the RSI ("RSI MA") | weekly |

SKDJ follows the common Chinese charting-software definition:

```
RSV = EMA( (Close - lowest Low of N) / (highest High of N - lowest Low of N) * 100 , M )
K   = EMA(RSV, M)      -> "fast line"
D   = MA(K, M)         -> "slow line"
```

## The rules

**BUY** - either rule is enough (the rule is shown under each symbol):

1. **Buy-1** (the original BUY rule) - all five must be true:
   1. Weekly SKDJ: K above D
   2. Weekly MACD histogram rising (this week higher than last week)
   3. Weekly MACD line above zero **and** above its signal line
   4. Weekly RSI below 70
   5. Daily SKDJ: K above D
2. **Buy-2** (oversold bounce) - daily SKDJ **K crosses up through D** (the previous day K was at or below D, the latest day K is above D) **while K is at or below 25**. The weekly conditions are not required.

A symbol that meets both rules is labelled "Buy-1 + Buy-2".

**SELL** - either rule is enough:

1. **Sell-1:** weekly RSI MA above the weekly RSI, **and** weekly MACD histogram falling, **and** daily SKDJ D above K
2. **Sell-2:** daily SKDJ K reaches 75 or higher

## Reading the report

| Section | Meaning |
|---|---|
| **BUY** | Buy-1 (all five conditions) and/or Buy-2 (daily SKDJ K crosses up through D at K <= 25); the rule is shown under each symbol |
| **SELL** | At least one sell rule is met (the rule is shown under each symbol) |
| **CONFLICT** | A buy rule (Buy-1 or Buy-2) and a sell rule are both true; both rules are shown; review manually |
| **NEAR-BUY** | Four of the five **Buy-1** conditions are met (and Buy-2 is not triggered); the missing one is shown |
| **NO USABLE DATA** | Symbol returned nothing, or has fewer than 60 weeks of history |

Each line shows the latest close, the data date, weekly and daily SKDJ K/D values, and the weekly RSI.

## Automation

| What | When (Malaysia time) | What it does |
|---|---|---|
| **Daily Claude task** ("Daily stock signals from GitHub") | every day, 08:30 | Starts the workflow, waits for it to finish (up to 10 minutes), reads `latest.txt`, compares it with the previous dated report and sends: changes, full BUY list (with Buy-1 / Buy-2 rule) and NEAR-BUY list, SELL count by rule, symbols without data and the data date. It does not include company news. It marks the report STALE and says why if the run failed or did not finish. |
| **Weekly Claude task** ("Weekly stock signal summary") | every Saturday, about 09:00 | Read-only. Compares the newest report (Friday's US close) with the report from a week earlier and lists new and dropped BUY (by rule: Buy-1 or Buy-2), SELL (by rule) and NEAR-BUY symbols, plus symbols that entered and left a list during the week. |

The workflow has no schedule of its own: GitHub's scheduler can start jobs hours late, which is why the Claude task starts it. If the Claude task cannot start a run, its message says the report is STALE and gives the cause; you can then start the workflow by hand from the **Actions** tab.

## Files

| File | Purpose |
|---|---|
| `signals.py` | The scanner: settings, watchlist, indicators, rules, report |
| `.github/workflows/daily-signals.yml` | GitHub Actions workflow that runs the scanner when it is started |
| `latest.txt`, `latest.csv` | Newest report and all indicator values |
| `signal_reports/` | Dated copies of every report |

## Customising

All settings are at the top of `signals.py`:

- **Watchlist:** edit `WATCHLIST` (TradingView-style names such as `NASDAQ:NVDA`). Names that differ on Yahoo Finance are mapped in `OVERRIDES` (for example `SP:SPX` becomes `^GSPC`, `TVC:GOLD` becomes `GC=F`).
- **Indicator settings:** `SKDJ_N`, `SKDJ_M`, `MACD_FAST`, `MACD_SLOW`, `MACD_SIG`, `RSI_LEN`, `RSI_MA_LEN`.
- **Rule thresholds:** `RSI_BUY_MAX` (70), `BUY2_LEVEL` (25), `SELL2_LEVEL` (75) and `SELL2_LINE` (`"K"` for the fast line or `"D"` for the slow line).

Edit the file, commit it, and the next run uses the new settings.

## Running it yourself

```
pip install yfinance pandas numpy
python signals.py                       # whole watchlist
python signals.py --symbols NVDA,AAPL   # quick test
```

## Things to know

- **Run time matters.** The scan must run after 00:00 UTC (08:00 Malaysia time) so the previous US session counts as a completed bar. A run started earlier shows data that is a day old. The Claude task starts it at 08:30 Malaysia time.
- **Weekends and Mondays:** there is no new US session, so Sunday and Monday morning reports repeat Friday's data.
- **Buy-2 is a daily-bar signal.** It fires on the first completed daily bar where K moves above D with K at or below 25, so it needs no weekly confirmation and can appear while the weekly trend is still down. It is shown in the BUY section for that day only; the next day K is usually already above D, so it drops off unless it crosses again. Assumptions: "at 25" is read as K at or below 25 on the crossing day, and the cross uses the daily chart. Both can be changed in the settings (`BUY2_LEVEL`) or the rule code.
- **Sell-2 fires often.** In a strong uptrend, daily K stays above 75 for long stretches, so strong stocks can show SELL. Treat it as an overbought warning.
- **Data source:** Yahoo Finance via `yfinance` is free but unofficial; occasional gaps or outages can happen. SOFR comes from FRED as a single daily value, so its SKDJ is approximate.
- **GitHub schedules can run late**, sometimes by hours (the first scheduled run here started about 6 hours late), so the workflow has no schedule of its own. Runs started through the API start within seconds, which is why the Claude task triggers the workflow.
- **Same-day re-runs:** starting the workflow again on the same day overwrites that day's dated report with fresh data and commits it.
- **Short-history symbols** (recent listings) are skipped until they have 60 weeks of data.
- **Assumptions:** "SKDJ reaches 75" uses the K line, and the RSI MA is a 14-period simple moving average. Both can be changed in the settings above.
