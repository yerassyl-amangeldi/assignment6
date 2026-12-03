# Runbook: HighLatencyP95

**Alert:** `HighLatencyP95` (severity `ticket`) — p95 request latency of `lab14-app`
(`job:http_request_duration_seconds:p95_1m`) is above 0.5 s for 1 minute.

## What it means
5 % of requests take longer than half a second. In the lab this is the `SLOW_MS` fault switch on `/api/orders`.

## Impact
The service answers, but slowly. Users notice sluggishness; no data is lost. That is why it is a ticket, not a page.

## What to check
1. Which route? `histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="lab14-app"}[1m])))`
   (the "p95 by route" panel on the dashboard).
2. Slow requests in the logs: `{service="lab14-app"} | json | duration_ms > 500 | line_format "{{.duration_ms}}ms {{.path}} {{.request_id}}"`
3. Did the load change? `sum by (route) (rate(http_requests_total{job="lab14-app"}[1m]))`
4. Recent change: `docker compose logs lab14-app | grep "chaos changed"`.

## How to fix
Revert the slow switch/config (`curl -s -X POST "http://localhost:8000/chaos?slow_ms=0"`), or scale / fix the slow dependency.

## Escalate
If p95 stays above 0.5 s for an hour after the fix, open a ticket for the backend team with the dashboard link.
