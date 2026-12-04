# Golden Apple Research – Helm Charts

Helm-Charts für die Dienste von Golden Apple Research.

Repository: <https://github.com/Golden-Apple-Research/helmcharts>

## Enthaltene Charts

| Chart | Beschreibung | Version |
|---|---|---|
| [`flarum`](./flarum) | [Flarum](https://flarum.org)-Forum (PHP-FPM/Nginx) mit persistentem Storage und optionalem Ingress | 0.1.0 |
| [`codeapi`](./codeapi) | Vendor des [ClickHouse/code-interpreter](https://github.com/ClickHouse/code-interpreter)-Helm-Charts (LibreChat Code Interpreter); GAR-Patches siehe [`codeapi/VENDOR.md`](./codeapi/VENDOR.md) | 0.3.3 (Upstream v1.11.1) |

## Verwendung

```bash
git clone https://github.com/Golden-Apple-Research/helmcharts.git
cd helmcharts

helm upgrade --install flarum ./flarum \
  --namespace forum --create-namespace \
  --set image.repository=registry.example.com/flarum \
  --set image.tag=1.0.0 \
  --set flarum.url=https://forum.example.com
```

Vor dem ersten Deployment `image.repository`/`image.tag` auf ein erreichbares
OCI-Image setzen und die Werte in der `values.yaml` des Charts prüfen.

## Voraussetzungen

- Kubernetes 1.27+ und Helm 3+
- Zugriff auf die verwendeten OCI-Images
- ein StorageClass mit dynamischem Provisioning (oder vorhandene PVCs)
- für Ingress: ein installierter Ingress-Controller

## Charts prüfen

```bash
helm lint ./flarum
helm template flarum ./flarum
helm template flarum ./flarum -f flarum/ci/mariadb-values.yaml
```

## Dokumentation

Chart-spezifische Werte, Voraussetzungen und Beispiele stehen in der jeweiligen
Chart-README, z. B. [`flarum/README.md`](./flarum/README.md).
