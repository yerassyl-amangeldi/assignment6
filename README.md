# lab14-observability

Practice 14 (DevOps): a small Flask app made observable and monitored with Docker Compose (Track B).

- `app/` — Flask service with RED metrics (`http_requests_total`, `http_request_duration_seconds`), JSON logs with a `request_id`, and a fault switch (`ERROR_RATE`, `SLOW_MS`, `POST /chaos`)
- `monitoring/` — Prometheus (scrape config, recording rules, alert rules), Alertmanager (webhook receiver, inhibition), Loki, Grafana Alloy, Grafana provisioning
- `dashboards/lab14.json` — the RED dashboard as code (provisioned into Grafana)
- `runbooks/` — one runbook per alert
- `screenshots/` — evidence for the report

## Run

```bash
echo "GRAFANA_PASSWORD=$(openssl rand -hex 12)" > .env   # not committed
docker compose up -d --build
docker compose ps
```

Prometheus http://localhost:9090 · Alertmanager http://localhost:9093 · Grafana http://localhost:3000 (admin / password from `.env`) · Loki http://localhost:3100

Break it on purpose:

```bash
curl -s -X POST "localhost:8000/chaos?error_rate=0.1"   # 10 % of /api/orders fail with 503
curl -s -X POST "localhost:8000/chaos?slow_ms=600"      # extra latency
docker compose logs -f webhook                          # alert notifications
```

Clean up: `docker compose down -v`
