# devops

Self-hosted devops setup on one VPS: Grafana, Loki, Jenkins, Postgres image, nginx.

## Layout

| Folder | On the server |
|---|---|
| `observability/` | `/opt/observability` (Loki + Grafana) |
| `observability/grafana/dashboards/` | Grafana dashboards (JSON) |
| `observability/grafana/provisioning/` | Datasources, alert rules, contact points, notification policy |
| `jenkins/` | `/opt/jenkins` (without `jenkins_home`) |
| `postgres/` | `/opt/postgres` (image only, no data or certs) |
| `nginx/sites/` | `/etc/nginx/sites-enabled/` |

## Setup

- Copy `observability/.env.example` to `observability/.env` and fill it in. Grafana reads the `$VAR` values from it.
- In `nginx/sites/`, replace `example.com` with your domain and `SERVER_IP` with the server's public IP.
- No secrets are kept in git.

## Deploy observability

```sh
rsync -av observability/ root@<server>:/opt/observability/
ssh root@<server> 'cd /opt/observability && docker compose up -d'
```

## Update dashboards

Edit in the Grafana UI, then save the JSON into `observability/grafana/dashboards/`:

```sh
curl -s -u admin:$GF_SECURITY_ADMIN_PASSWORD https://grafana.example.com/api/dashboards/uid/<uid> | jq '.dashboard | del(.id, .version)'
```

## Notes

- Loki logs are expected with labels `service="backend"` and `environment` = `dev` | `staging` | `prod`.
- Provisioned alert rules and contact points are read-only in the Grafana UI. Change them here.
- `$` in provisioning files means an env var. Write `$$` for a literal `$` (see the alert rule math expression).
- The Valkey datasource uses `tlsAuth: true`. Check if it needs a client cert.
