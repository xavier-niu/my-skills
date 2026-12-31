---
name: grafana
description: Connect to the configured Grafana instance to find dashboards or inspect panels via the HTTP API.
---

Set `GRAFANA_DOMAIN` to a trusted hostname without a scheme, port, or path.
When unset or empty, it defaults to `grafana.inxw.net` (requires access to devhome).
Use the same HTTPS origin for all requests. Only send the token to the configured host.

If `GRAFANA_SERVICE_ACCOUNT_TOKEN` is unset or empty, warn the user before
retrying in an interactive Bash shell (`bash -ic`) to load `~/.bashrc`.
If it is still unset or empty, stop and ask the user to export it locally.
Never print the token or enable shell tracing.

List dashboards with the token passed through stdin. Use the returned UID
with `GET /api/dashboards/uid/<uid>` to inspect a dashboard.

```bash
set +x
domain=${GRAFANA_DOMAIN:-grafana.inxw.net}
label='[a-zA-Z0-9]([a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?'
if [[ ! $domain =~ ^$label([.]$label)*$ || ${#domain} -gt 253 ]]; then
  echo 'Invalid GRAFANA_DOMAIN. Expected a hostname only.' >&2
  exit 1
fi
base_url="https://$domain"
: "${GRAFANA_SERVICE_ACCOUNT_TOKEN:?Warning: GRAFANA_SERVICE_ACCOUNT_TOKEN is unset or empty}"
printf 'Authorization: Bearer %s\n' "$GRAFANA_SERVICE_ACCOUNT_TOKEN" |
  curl -q -fsS -H @- "$base_url/api/search?type=dash-db"
```
