# Runbook: HighErrorRate

**Alert:** `HighErrorRate` (severity `page`) — the 5xx ratio of `lab14-app` is above 2 % for 1 minute,
while the app serves more than 0.5 requests/s.

## What it means
A noticeable share of requests ends with HTTP 5xx. In this lab the cause is `/api/orders` answering
`503 database timeout` (fault switch `ERROR_RATE` / `POST /chaos`).

## Impact
Users of `/api/orders` get errors on roughly that share of their requests (10 % in the drill). Other
routes are not affected. Orders cannot be read reliably, so this is a page, not a ticket.

## What to check (in this order)
1. **Is it still happening?** Grafana → "lab14 — RED" → "Errors — 5xx ratio", or in Prometheus:
   `job:http_errors:ratio_rate1m{job="lab14-app"}`
2. **Which route and status?**
   `sum by (route, status) (rate(http_requests_total{job="lab14-app", status=~"5.."}[1m]))`
3. **Is the app up at all?** `up{job="lab14-app"}` — if it is 0, follow `app-down.md` instead (AppDown inhibits this alert).
4. **Find the failing requests in the logs** (Grafana → Explore → Loki):
   `{service="lab14-app"} | json | status >= 500`
   Count by status: `sum by (status) (count_over_time({service="lab14-app"} | json [5m]))`
5. **Follow one request:** copy a `request_id` from a 503 line and search `{service="lab14-app"} |= "<request_id>"` —
   you get the error line (`database timeout`) and the request summary line.
6. **What changed?** `docker compose logs lab14-app | grep "chaos changed"`, and `git log` for the last config/app change.

## How to fix
- If a fault switch or a bad config was the cause, revert it:
  `curl -s -X POST "http://localhost:8000/chaos?error_rate=0"` (or roll back the release / environment variable).
- If the real dependency (database) is failing, fix or restart it, then watch the ratio fall.
- The alert resolves on its own about 1–2 minutes after the ratio drops below 2 %; a `[RESOLVED]` message follows.

## Escalate
If the ratio is still above 2 % 15 minutes after the fix attempt, or the errors are not from `/api/orders`,
escalate to the on-call backend engineer and the course instructor/team lead; attach the Grafana panel and one `request_id`.
