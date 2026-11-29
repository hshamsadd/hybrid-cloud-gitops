# Observability overlay file inventory

This is a proposed gitops tree. Files changed versus the uploaded archive:

- **added** `gitops/apps/environments/logging/alloy-events-values.yaml`
- **added** `gitops/apps/environments/logging/alloy-values.yaml`
- **added** `gitops/apps/environments/logging/loki-values.yaml`
- **modified** `gitops/apps/environments/monitoring/kube-prometheus-stack-values.yaml`
- **modified** `gitops/apps/environments/monitoring/kustomization.yaml`
- **removed (obsolete loki-stack/promtail values)** `gitops/apps/environments/monitoring/loki-values.yaml`
- **added** `gitops/apps/environments/monitoring/prereqs/kustomization.yaml`
- **added** `gitops/apps/environments/monitoring/prereqs/vault-auth.yaml`
- **added** `gitops/apps/environments/monitoring/prereqs/vault-serviceaccount.yaml`
- **added** `gitops/apps/environments/monitoring/prereqs/vault-static-secret-alertmanager-email.yaml`
- **added** `gitops/apps/environments/monitoring/prereqs/vault-static-secret-grafana-admin.yaml`
- **added** `gitops/apps/environments/monitoring/resources/blackbox-exporter.yaml`
- **added** `gitops/apps/environments/monitoring/resources/dashboards-configmap.yaml`
- **added** `gitops/apps/environments/monitoring/resources/grafana-route.yaml`
- **added** `gitops/apps/environments/monitoring/resources/kustomization.yaml`
- **added** `gitops/apps/environments/monitoring/resources/operational-rules.yaml`
- **added** `gitops/apps/environments/monitoring/resources/platform-monitors.yaml`
- **added** `gitops/apps/environments/observability/longhorn-metrics-access/kustomization.yaml`
- **added** `gitops/apps/environments/observability/longhorn-metrics-access/networkpolicy.yaml`
- **added** `gitops/apps/environments/observability/namespaces/kustomization.yaml`
- **added** `gitops/apps/environments/observability/namespaces/namespaces.yaml`
- **added** `gitops/apps/environments/security/falco-values.yaml`
- **added** `gitops/bootstrap/environments/alloy-events.yaml`
- **added** `gitops/bootstrap/environments/alloy.yaml`
- **added** `gitops/bootstrap/environments/falco.yaml`
- **modified** `gitops/bootstrap/environments/kustomization.yaml`
- **modified** `gitops/bootstrap/environments/logging.yaml`
- **added** `gitops/bootstrap/environments/longhorn-metrics-access.yaml`
- **added** `gitops/bootstrap/environments/monitoring-resources.yaml`
- **added** `gitops/bootstrap/environments/monitoring-secrets.yaml`
- **modified** `gitops/bootstrap/environments/monitoring.yaml`
- **added** `gitops/bootstrap/environments/observability-namespaces.yaml`
- **added** `gitops/docs/OBSERVABILITY-ROLLOUT.md`
- **added** `gitops/docs/OBSERVABILITY-SIEM-PHASE.md`
- **modified** `gitops/infrastructure/networking/httproutes/routes-monitoring.yaml`

See [OBSERVABILITY-ROLLOUT.md](OBSERVABILITY-ROLLOUT.md) before activating any application.
