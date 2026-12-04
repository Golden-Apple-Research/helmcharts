# Vendoring: `codeapi`

## Herkunft

- Upstream: <https://github.com/ClickHouse/code-interpreter>
- Version: **v1.11.1** (Upstream-Chart `helm/codeapi`, Chart-Version `0.3.3`)
- Kopiert am: 2026-12-04
- Zweck: LibreChat Code Interpreter (Self-Hosting) im k3s-Cluster
  (`meta-project/k3s/codeapi/`), Deploy via Flux `GitRepository` → `helmcharts`.

## Lokale Änderungen (GAR-Patches)

Beim Re-Vendor von einer neuen Upstream-Version diese Patches erneut prüfen/anwenden:

1. **`Chart.yaml` — Dependencies entfernt.** Bitnami Redis/MinIO Subcharts sind
   raus (auskommentiert): das Deployment nutzt eine externe Valkey-Instanz
   (`k3s/cache/`) und externes S3/R2 statt MinIO. Ohne die Deps pullt der
   Flux-Source-Controller auch keine Bitnami-OCI-Artefakte von Docker Hub
   (Rate-Limit-Gefahr). `redis.enabled=false` / `minio.enabled=false` setzen!
2. **`templates/podmonitor.yaml` — `metrics.extraLabels`.** Alle 6 PodMonitors
   bekommen optionale Labels (`{{- with .Values.metrics.extraLabels }}`), damit
   ein kube-prometheus-stack-Prometheus sie über das `release`-Label
   selektieren kann.
3. **`templates/worker-sandbox-deployment.yaml` + `values.yaml` —
   `workerSandbox.socatIpv6Sidecar`.** Optionaler socat-Sidecar im
   sandbox-runner-Pod: lauscht IPv6 auf dem Sandbox-Port und forwardet zum
   IPv4-Loopback. Nötig, falls die libkrun-Port-Map host-seitig nur `0.0.0.0`
   bindet und der Cluster IPv6-only ist. Falls der Sidecar mit `EADDRINUSE`
   crashlooped, bindet libkrun bereits dual-stack → `enabled: false` setzen.

## Upstream-Doku

- Chart-README: `README.md` (vom Upstream kopiert; Build/Dev-Anleitungen dort
  beziehen sich auf Minikube/Compose, nicht auf unser Flux-Setup)
- LibreChat-Integration: <https://www.librechat.ai/docs/configuration/tools/code_interpreter>
