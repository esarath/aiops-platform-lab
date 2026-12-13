# Logging Troubleshooting

- **Loki/Promtail stuck in ContainerCreating:** runtime issue, see `../cluster/docker-runtime-fix.md`.
- **No logs in Grafana:** check the datasource URL, see `loki-datasource.md`.
- **Promtail not shipping:** `kubectl -n logging logs ds/loki-promtail` and confirm the Loki push URL.
