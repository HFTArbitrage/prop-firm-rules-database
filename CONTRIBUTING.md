# Contributing to the Open Prop Firm Rules Database

Thanks for helping keep this database accurate. Prop firms change rules
constantly — community contributions are what keep the data alive.

## The golden rule

**Every change must cite a source.** A source is the prop firm's own
official rule book, terms page, or FAQ. Third-party reviews, affiliate
sites, and forum posts are not acceptable sources.

## How to contribute

### Option A — Pull request (preferred)

1. Fork this repository.
2. Edit `data/prop-firms.csv`.
   - To **correct** a firm: change only the cells that changed.
   - To **add** a firm: append a new row with all 22 columns filled.
3. Update the `last_verified` cell for any row you touched to today's date
   (format: `YYYY-MM-DD`).
4. Open a pull request. In the PR description, include the **source URL**
   for every cell you changed.

### Option B — Google Sheet suggestion

If you do not use Git, open the
[Google Sheet](https://docs.google.com/spreadsheets/d/1ecftNyW0qe-bi4qlY80vcCo2PsIscXXNhR2rVbNwwZk/edit?usp=sharing),
switch to **Suggesting** mode, and edit cells. Maintainers review
suggestions weekly and merge approved ones into the canonical CSV.

## Data rules

- **Unknown values** → use `unclear`. Never guess.
- **Multi-program firms** → if a firm runs several programs with different
  rules, use `varies by program` and explain in the `notes` column.
- **Numbers** → copy them exactly as the firm publishes them.
- **New firms** must be publicly operating and must offer forex. Pure
  futures or pure stock prop firms are out of scope for v1.
- **Closed firms** → if a firm has shut down, open an issue rather than a
  silent deletion, so the closure can be recorded in the changelog.

## Column reference

| Column | Notes |
|---|---|
| `firm_name` | Trading name |
| `founded` | Year established |
| `jurisdiction` | Country of registration |
| `eval_type` | 1-step / 2-step / 3-step / instant / scaling |
| `account_sizes_usd` | Min–max in USD |
| `profit_target_pct` | Per phase |
| `daily_dd` | Include % / $, static or trailing, and reset time |
| `max_dd` | Include % / $, static or trailing |
| `min_trading_days` | Minimum active days per phase |
| `max_period_days` | Or `unlimited` |
| `news_rule` | Include the restriction window in minutes if any |
| `weekend_hold` | `yes` / `no` / `varies by program` |
| `ea_allowed` | `yes` / `no` / `unclear` |
| `copy_trading_allowed` | Be specific — own-master-only vs cross-trader |
| `hedging_allowed` | `yes` / `no` / `unclear` |
| `consistency_rule` | `no` or the % cap |
| `profit_split_pct` | Trader's share |
| `platforms` | Comma-separated |
| `payout_policy` | Frequency, minimum, method |
| `notes` | Edge cases, recent changes |
| `source_url` | Official firm page — required |
| `last_verified` | `YYYY-MM-DD` |

## Review process

Maintainers review pull requests and Sheet suggestions weekly. A change is
merged when the cited source supports it. We aim to respond within 7 days.

## Questions

Open a GitHub issue or email `support@hftforexcopier.com`.
