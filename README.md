# amazon-now-radar

Deal radars for Egypt: Amazon Now (Alexandria, Cairo, Giza) and Carrefour.
GitHub Actions runs the scans; cron-job.org dispatches them. No workflow has a
cron of its own — every `on:` is `workflow_dispatch`.

## Workflows

| Workflow | What it does | Dispatch cadence (cron-job.org, UTC) |
| --- | --- | --- |
| `radar.yml` | Amazon Now, Alexandria session | `0,20,40 * * * *` |
| `now-cairo.yml` | Amazon Now, Cairo session | `0,30 * * * *` |
| `now-nasr.yml` | Amazon Now, Giza session | `7,37 * * * *` |
| `carrefour.yml` | Carrefour offers | `0 * * * *` |

Each cron job POSTs to
`https://api.github.com/repos/Akheer55/amazon-now-radar/actions/workflows/<file>/dispatches`
with `{"ref":"main"}` and an `Authorization: Bearer <token>` header (repo +
workflow scope). Replacing the token means editing all four jobs.

## Scripts

- `now_runner.py` — one Amazon Now scan group; imports `amazon_now_bot.py`.
- `amazon_now_bot.py` — the bot itself (scraping, sending, area guard).
- `carrefour_radar.py` — Carrefour scan and report.
- `run_all_groups.py` — combined round summary for `radar.yml`.
- `tg_subs.py` — subscriber/channel store helper; exports send targets.
- `state_ckpt.py` — checkpoint helper used by `now_runner.py`.
- `sitecustomize.py` — records every Telegram send into `TG_RECEIPTS_OUT`.

## Sending rule

Round summaries go to the owner's DM only. Individual offers go to the
channel and to the owner's DM. The chat-id secrets carry both, and the summary
paths drop any id starting with `-100` (a channel).

## Secrets

`NOW_TELEGRAM_TOKEN`, `NOW_CHAT_ID`, `AMAZON_COOKIES`, `AMAZON_COOKIES_CAIRO`,
`AMAZON_COOKIES_GIZA`, `CARREFOUR_TELEGRAM_TOKEN`, `CARREFOUR_CHAT_ID`,
`CARREFOUR_OWNER_CHAT_ID`, `CHAT_ID`, `SUBS_TOKEN`.

## State

Sent-history is committed back by each run's save step:

- Alexandria: `sent_now.json`, `sent_now_<group>.json`
- Cairo: `addr2/sent_now_<group>.json`, `addr2/receipts_now_<group>.json`
- Giza: `addr3/sent_now_<group>.json`, `addr3/receipts_now_<group>.json`
- Carrefour: `sent_carrefour.json`

`addr3/abort_area.txt` exists only when the area guard fired.
