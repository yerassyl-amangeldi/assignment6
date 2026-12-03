# Runbook: AppDown

**Alert:** `AppDown` (severity `page`) — a `lab14-app` target has `up == 0` for 30 s, **or** there are no
`lab14-app` targets at all (`absent(up{job="lab14-app"})`).

## What it means
Prometheus cannot scrape the app: the container stopped, crashed, is not reachable on `lab14-app:8000`,
or was removed from the scrape config. The `absent()` part covers the case where the series does not
exist at all (otherwise nobody would be paged when everything is gone).

## Impact
Total outage of the service: no requests are served and no new metrics arrive. While this alert fires,
Alertmanager **inhibits** `HighErrorRate` and `HighLatencyP95` — the app being down is the only message needed.

## What to check (in this order)
1. **Target state:** Prometheus → Status → Target health, or `up{job="lab14-app"}`.
2. **Container state:** `docker compose ps` — is `lab14-app` `Exited` or restarting?
3. **Why did it stop?** `docker compose logs --tail 50 lab14-app` (JSON lines; look for a traceback).
4. **Reachable?** `curl -s http://localhost:8000/healthz` should return `{"status":"ok"}`.
5. **Config:** the scrape target in `monitoring/prometheus.yml` is `lab14-app:8000`; check nobody changed it,
   then `curl -X POST localhost:9090/-/reload`.

## How to fix
- Stopped by hand or crashed: `docker compose start lab14-app` (or `docker compose up -d lab14-app`).
- Bad image / crash loop: roll back to the previous image tag and `docker compose up -d`.
- After it is back, wait for the target to turn UP (~5 s) and for `[RESOLVED] AppDown` in the webhook output.

## Escalate
If the container does not start or keeps crashing after one restart and a rollback, escalate immediately
to the on-call engineer (this is a full outage); include the last 50 log lines and the output of `docker compose ps`.
