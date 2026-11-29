# Security monitoring / SIEM implementation plan (design phase)

**Not deployed by the baseline:** A dedicated SIEM must be scoped and resourced separately. Falco's runtime rules plus Loki are useful but do not replace a SIEM with endpoint security, file integrity monitoring, audit trails, agent status, threat intelligence, dashboards, and security alert triage.

## Proposed architecture

- Keep `monitoring` for uptime / operations, `logging` for general pod logs and Kubernetes Events, and `security` for lightweight Kubernetes runtime sensors (Falco).
- Deploy central Wazuh Manager + Indexer + Dashboard on a **separate VM or adequately provisioned dedicated nodes**, not on the tiny production application workers by default. The single-server official Wazuh quickstart resource guidance is approximately 4 vCPU, 8 GiB RAM and 50 GB storage for 1–25 agents with 90-day indexed history, but calculate from actual events/retention, index and snapshot strategy. Host security affects the control-plane too; do not use a single unbacked-up Wazuh host as an unattended production source of truth.
- Deploy Wazuh agents on supported Linux nodes (including control-plane VMs and Proxmox hypervisor hosts if supported), not only in application pods. Verify architecture/OS compatibility for each node before selecting agent deployment method.
- Send Falco detections to Loki first. For consolidated security investigation, integrate a tested Falco->Wazuh event path, without blindly allowing external unauthenticated syslog listeners or forwarding duplicates.
- Separately configure Kubernetes API audit logs (where control-plane config permits), Vault audit devices, kubelet/container runtime logs, and SSH/sudo authentication logs. Confirm collection at source, TLS/encryption in transit, parsing rules, role-based access, and retention.
- Provide a link in Grafana to the dedicated Wazuh Dashboard; it is a **second specialized investigation UI**, not something Grafana magically replaces. Grafana will remain the daily operations portal.

## Security use cases and success criteria

1. A blocked or unexpected privileged shell in a pod creates a Falco event, searchable in Loki by workload; alert to the configured receiver.
2. A failed/compromised SSH login or suspicious sudo execution on a node appears in Wazuh with source host, time, and severity.
3. Host file-integrity changes, agent disconnects and rule/config changes are searchable and alertable.
4. A Kubernetes API sensitive change (RBAC privilege escalation, new ClusterRoleBinding, Secret read spike where audit coverage allows) is in the audit stream, with a validation rule and test event.
5. Alert deduplication, severity mapping, test notifications, routing, access controls, backup/restore, TLS, and retention all verified.
6. Resource sizing and deployment placement do not compromise Longhorn/CNPG quorum and availability.

## Missing decisions that block a safe Wazuh deployment

- Total available spare RAM / CPU / storage on a suitable dedicated VM, real number of nodes / hypervisor hosts, supported Linux kernels, and capacity to preserve 30/90 days of security telemetry.
- Whether host audit logs can be collected from cloud/managed nodes and what audit-policy changes are acceptable.
- Public versus LAN/VPN-only access, SMTP or other notification integration, identity provider, and who gets SIEM admin permissions.
- Wazuh storage snapshots/backups and disaster-recovery destination (not the same shared CNPG bucket by assumption).

Only after confirming these should a separate Argo app or VM-management playbook and Wazuh version-pinned configuration be merged. Do not activate half-configured privileged agents.
