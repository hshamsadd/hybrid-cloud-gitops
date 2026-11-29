# Observability & security GitOps redesign (proposed, NOT live validated)

This review is based on the uploaded `gitops/` repository snapshot, not a live Kubernetes API. Do **not** blindly enable all Argo CD applications together. The proposed tree keeps all new observability applications **commented out except namespaces** in `bootstrap/environments/kustomization.yaml` by default.

## Target experience

- One self-hosted Grafana portal: node/namespace/workload overview; actively failing pods, Jobs, PVCs, container restarts, CNPG and GitOps health; actionable alerts; connectivity; incident timelines; Logs Drilldown with click-driven namespace/pod/container exploration.
- Prometheus stores metrics, Grafana presents them; Loki stores logs; Alloy runs on each node for CRI pod logs; one additional Alloy instance watches Kubernetes Events.
- Namespace separation: `monitoring` (Grafana, Prometheus, exporters), `logging` (Loki + Alloy), `security` (Falco, and separate SIEM integrations later). **Pod Security admission is privileged on these namespaces** because node-exporter/Alloy/Falco require host-level mounts or kernel access; compensate with restrictive GitOps permissions, admission policy, and workload-specific security contexts. Do not treat an entire namespace as hardened just because components have reasonable security contexts.
- Grafana Open Source can use Logs Drilldown, but the screenshots are **examples** (Grafana Cloud/other setups) and exact Cloud UX is not guaranteed. Grafana OSS is explicitly pinned to 13.2.4 for current Logs Drilldown compatibility; Loki must be >=3.2 with pattern ingestion, structured metadata, and volume enabled. Validate the plugin is installed/enabled with the selected Helm chart release.
- The baseline adds one dashboard ConfigMap holding six dashboards. It does **not** yet provide completed, validated CNPG/Barman backup reporting, Longhorn internal replica health, RustFS backup success, Vault audit trails or comprehensive Wazuh SIEM telemetry. Treat those as necessary future implementation work, not as complete.

## Audit of uploaded manifests

1. `bootstrap/environments/kustomization.yaml` has monitoring and logging commented out. Therefore those child Argo CD Applications aren't currently reconciled by that tree.
2. `bootstrap/environments/logging.yaml` uses deprecated `loki-stack` 2.10.2 and Promtail, and deploys logs into `monitoring`.
3. The original `apps/environments/monitoring/loki-values.yaml` bundles Promtail and uses `local-path`.
4. `apps/environments/monitoring/kube-prometheus-stack-values.yaml` uses `local-path` for all stateful monitoring PVCs; replaced with `longhorn-ha`.
5. `apps/environments/monitoring/kustomization.yaml` was not referenced by the Helm Application, so dashboard, exporter, PrometheusRule and Vault Secret CRs were NOT ensured to be applied.
6. Original `routes-monitoring.yaml` is not included from the infrastructure HTTPRoutes Kustomization and points from `networking` to a service in `monitoring` without ReferenceGrant; the replacement route lives in `monitoring` and points to same-namespace Grafana while attaching to the existing Gateway in `networking`, whose `allowedRoutes.namespaces.from: All` already permits it.
7. Old `health-dashboard.yaml` references a dev PostgreSQL datasource while the development environment is disabled. Preserved but excluded from deployment.
8. The production data tier uses Barman Cloud plugin + ObjectStore and an OCI->RustFS copy DR process. Backup freshness metrics cannot be guessed from deprecated in-core CNPG metrics for this configuration.
9. The cluster is mixed amd64/arm64, has tainted control planes, and limited worker resources; Alloy must run on every eligible Linux node, tolerate control-plane taints, and have multi-architecture images.

## Safety & rollout stages

**Before beginning**

- Confirm `longhorn-ha` is healthy and its 3 replicas fit the eligible failure domains and space headroom. `longhorn-ha` has a `Retain` reclaim policy: establish PV/PVC cleanup and backups before migration.
- In Argo CD UI identify whether there are existing (possibly manually installed) `monitoring` / `logging` Applications, existing PVCs, Loki data, Grafana users, and alert history. The repository's commented lines do not prove these are absent. Never let Argo pruning silently remove existing PVCs or data.
- Check DNS `grafana.home`, Gateway and cert; note Grafana access must be authenticated and not made publicly accessible unauthenticated.
- Because this cluster uses Flannel, independently verify that NetworkPolicy enforcement is actually provided by a compatible policy engine; Flannel alone is not a policy enforcement mechanism. A NetworkPolicy YAML that is accepted by Kubernetes may be ineffective. Do not assume the proposed Longhorn metrics allow-list protects its API until enforcement is verified.
- Verify the existing Vault paths, auth role `kubernetes-monitoring`, Kubernetes service account, SMTP settings, and secrets `grafana-admin-credentials-vault`, `alertmanager-email-credentials-vault`. Old files are preserved and staged into a separate prerequisites app; failing Vault auth will block Grafana.
- Render **every** pinned chart offline/CI before Git merge. Charts have not been rendered in this environment. Review chart version availability and compatibility. Commands:

```sh
helm template monitoring kube-prometheus-stack --repo https://prometheus-community.github.io/helm-charts --version 87.18.0 --namespace monitoring -f gitops/apps/environments/monitoring/kube-prometheus-stack-values.yaml > /tmp/monitoring-rendered.yaml
helm template logging loki --repo https://grafana-community.github.io/helm-charts --version 18.3.0 --namespace logging -f gitops/apps/environments/logging/loki-values.yaml > /tmp/loki-rendered.yaml
helm template alloy alloy --repo https://grafana.github.io/helm-charts --version 1.13.1 --namespace logging -f gitops/apps/environments/logging/alloy-values.yaml > /tmp/alloy-rendered.yaml
helm template alloy-events alloy --repo https://grafana.github.io/helm-charts --version 1.13.1 --namespace logging -f gitops/apps/environments/logging/alloy-events-values.yaml > /tmp/alloy-events-rendered.yaml
```

**Stage 0:** The proposed tree enables only `observability-namespaces.yaml` in `bootstrap/environments/kustomization.yaml`. Sync, confirm namespaces created and no existing namespace ownership conflict.

**Stage 1:** Uncomment `monitoring-secrets.yaml`. Check VaultStaticSecret `Ready=True`, secret keys and Alertmanager email secret. Reconcile any Vault auth role/policy mismatch; **do not push passwords into Git**.

**Stage 2:** Uncomment `monitoring.yaml`, after Longhorn and secrets are ready. Grafana should load upstream kube-prometheus-stack dashboards automatically. Check datasource UID; customize the dashboard ConfigMap if the Prometheus UID is not `prometheus`.

**Stage 3:** Uncomment `logging.yaml`. Deploy Loki with monolithic filesystem mode on a Longhorn HA PVC. Its file system retention is 7 days; verify actual compactor retention; capacity budget ~20Gi logical / 60Gi raw Longhorn replica allocation, plus overhead.

**Stage 4:** Uncomment `alloy.yaml` and `alloy-events.yaml`. Ensure one DaemonSet pod per Linux node, only node-local CRI logs from `/var/log/pods`, and a single Event watcher (prevent duplicate event ingestion). Grafana Loki URL is `http://loki-gateway.logging.svc.cluster.local`. Confirm `service_name`, `namespace`, `pod`, `container` labels and Logs Drilldown functionality in pinned Grafana OSS 13.2.4. If plugin is not bundled, follow the official signed plugin installation procedure and install the matching version explicitly.

**Stage 5:** Uncomment `monitoring-resources.yaml`. This installs Blackbox probes, incident and platform rules, Argo CD/Longhorn ServiceMonitors, CNPG PodMonitor, a local Grafana HTTPRoute and a ConfigMap of six Grafana dashboards. Verify CRDs exist *before* the resource app reconciles. In Prometheus Targets check job selectors, `probe_success`, CNPG exporter, ArgoCD exporter, and alerts.

**Stage 5b (Longhorn metrics):** The included Longhorn v1.12.1 ServiceMonitor discovers the `longhorn-manager` service on the `manager` port. Its default internal NetworkPolicy may block TCP/9500. After confirming Prometheus pod labels in-cluster, uncomment `longhorn-metrics-access.yaml` for the **scoped additive policy**, verify Prometheus Targets are UP and test `longhorn_volume_robustness`. Do not allow all pods in the monitoring namespace to access the Longhorn manager API.

**Stage 6 (security opt-in):** Before uncommenting `falco.yaml`, test eBPF runtime driver on every node kernel (including ARM64), grant required privileged access only to `security`, verify DaemonSet resource usage and observability. Falcosidekick forwards Falco events to Loki; this is **runtime detection**, not a complete SIEM. Set up an actual Wazuh Manager, Indexer and Dashboard with endpoint agents on Kubernetes nodes and Proxmox/VM hosts when resource sizing, policy, data retention, and security of the host agents is worked out.

## Core acceptance tests (must pass before calling it done)

1. Grafana web URL shows a cluster overview and every expected node; dashboard uses actual Prometheus data, no fabricated values.
2. Grafana Alert Rules shows firing/pending/resolved history and configured contact-point routing; send a controlled test alert and validate a delivered/resolved email.
3. Cause an intentional test application to CrashLoopBackOff: the Triage dashboard lists pod+namespace, alert fires, Logs Drilldown shows log lines, and the user can navigate without running queries.
4. Create a deliberately failing test Job: failure visible in Grafana; corresponding Kubernetes Events and pod logs present; alert not blocked by its `for` duration.
5. Blackbox probes check HTTP external, DNS through CoreDNS and Kubernetes API TCP. Disconnect a controlled target and verify `probe_success=0` and notifications.
6. Simulate or observe a failed Grafana-to-Loki connection and a missing Alloy instance; alert on telemetry pipeline failures, not just workloads (add dedicated synthetic heartbeat/ingestion monitoring after instrumenting backend).
7. Validate CNPG PodMonitor metrics, database primary/replicas; validate Barman plugin backup and DR scheduled copy **from actual CR/Job state** before adding backup-freshness alerts. Do not rely on deprecated native metrics with Barman plugin.
8. Verify Longhorn volume faults, rebuild backlog and disk capacity using the Longhorn official ServiceMonitor and dashboards after confirming service labels/ports. PVC usage is not Longhorn replica health.
9. Validate SIEM separately: Falco rule hit, alert receipt, Wazuh agent last-seen, host auth/audit events, retention and investigation workflow. Falco+Loki alone fails the comprehensive SIEM criterion.
10. Browser-only navigation: verify Grafana dashboards, drilldown, recent logs, alert history, and links for failures; `kubectl` reserved for deep root cause and repairs.

See [OBSERVABILITY-SIEM-PHASE.md](OBSERVABILITY-SIEM-PHASE.md) for the dedicated security platform architecture and acceptance criteria.

## Important limitations / further work

- Loki monolithic on Longhorn provides **storage replication, not Loki HA**. For higher uptime, design object storage (dedicated RustFS bucket separate from CNPG DR) and a supported multi-replica topology. Do not assume Loki data itself is backed up or recoverable yet.
- Alloy pods + Events provide operational visibility but do not collect full journald, Kubernetes API audit logs, Vault audit files, host SSH/auth activity, or cloud audit events automatically. These are **SIEM requirements** and need separate pipelines/agents.
- The PrometheusRule `kube_job_status_failed` covers Jobs only; CNPG ScheduledBackup / Barman plugin can fail without a Kubernetes Job named as expected. Build backup instrumentation after confirming running CRs.
- The `local-path` to Longhorn change on an existing PVC is not an in-place StorageClass migration. Migration requires snapshots/backups/restore and careful ArgoCD operations to avoid accidental data loss.
- Blackbox external Google/GitHub probes detect **path from exporter pod**, not every node's internet access. Per-node path testing requires per-node agents/targets.
- The configured email contact point should be tested; do not assume the SMTP password and Vault policy are still valid.
- Current `security` Pod Security Admission allows privileged workloads. Do not host unrelated applications there and restrict who may deploy to that namespace.
- The chart source for Loki moved to Grafana Community. Loki chart v18.3.0 and Alloy chart v1.13.1 have been researched as available; these manifests were YAML parsed, but Helm/kubectl tools and cluster access were unavailable in this environment.
