check this for traefik

⚠️ DEPRECATION WARNING: Gateway API CRDs will no longer be shipped with this chart in a future major version.
You will need to install them yourself before deploying Traefik v3.7:
  kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.5.1/standard-install.yaml
zshamsadd@debian:~$





<!-- # (

# echo '=== cp-0 ==='
# kubectl get node cp-0 -o jsonpath='PodCIDR={.spec.podCIDR}{"\n"}'
# sudo bash -c '
# echo -n "cni0="; ip -4 -o addr show cni0 2>/dev/null || echo absent
# echo -n "flannel="; grep "^FLANNEL_SUBNET=" /run/flannel/subnet.env 2>/dev/null || echo absent
# '

# echo
# echo '=== cp-3 ==='
# kubectl get node cp-3 -o jsonpath='PodCIDR={.spec.podCIDR}{"\n"}'
# ssh ubuntu@cloud-node-01 '
# sudo bash -c "
# echo -n \"cni0=\"; ip -4 -o addr show cni0 2>/dev/null || echo absent
# echo -n \"flannel=\"; grep \"^FLANNEL_SUBNET=\" /run/flannel/subnet.env 2>/dev/null || echo absent
# "
# '

# ) -->



 <!-- # REMOVE FROM central-postgres-ha THE BELOW AFTER CREATION OF THE CLUSTER, IT IS ONLY FOR THE PURPOSE #OF BOOTSTRAPPING THE DATABASE #
  # ... affinity
  # ... probes
  # ... replication slots
  # ... PDB
  # ... plugins
  # ... externalClusters
  #


  ################################################
  # KEEP THE BELOW #

  # apiVersion: postgresql.cnpg.io/v1
  # kind: Cluster
  # metadata:
  #   name: central-postgres-ha
  # spec:
  #   instances: 3

  #   primaryUpdateStrategy: supervised

  #   storage:
  #     size: 15Gi
  #     storageClass: longhorn-ha

  #   postgresql:
  #     parameters:
  #       synchronous_commit: "on"
  #       fsync: "on"
  #       full_page_writes: "on"

  #     synchronous:
  #       method: any
  #       number: 1
  #       dataDurability: required
  #       failoverQuorum: true

  #     syncReplicaElectionConstraint:
  #       enabled: true
  #       nodeLabelsAntiAffinity:
  #         - kubernetes.io/hostname -->



#Before pushing, verify the chart version available in the repo:
#helm repo add cnpg https://cloudnative-pg.github.io/charts --force-update
#helm repo update
#helm search repo cnpg/plugin-barman-cloud --versions | head -10
#Use the chart version corresponding to plugin 0.15.0. The current plugin itself is 0.15.0 and must be installed in the same namespace as CNPG; the chart requires cert-manager.



<!-- # echo "===== PHASE 0 — ENTERPRISE NODE CONTRACT ====="

# # ------------------------------------------------------------
# # FAILURE DOMAINS
# # ------------------------------------------------------------

# kubectl label node cp-0 \
#   node-restriction.kubernetes.io/failure-domain=rhel10 \
#   --overwrite

# kubectl label node cp-1 \
#   node-restriction.kubernetes.io/failure-domain=debian \
#   --overwrite

# kubectl label node cp-2 \
#   node-restriction.kubernetes.io/failure-domain=proxmox \
#   --overwrite

# kubectl label node cp-3 \
#   node-restriction.kubernetes.io/failure-domain=oci \
#   --overwrite

# kubectl label node cp-4 \
#   node-restriction.kubernetes.io/failure-domain=proxmox \
#   --overwrite

# kubectl label node worker-01 \
#   node-restriction.kubernetes.io/failure-domain=azure-01 \
#   --overwrite

# kubectl label node worker-02 \
#   node-restriction.kubernetes.io/failure-domain=azure-02 \
#   --overwrite


# # ------------------------------------------------------------
# # PLATFORM ELIGIBILITY
# #
# # cp-1/cp-3/cp-4 = preferred platform nodes
# # cp-2           = fallback platform node
# # cp-0/workers   = not part of the always-on platform pool
# # ------------------------------------------------------------

# kubectl label node cp-0 \
#   node-restriction.kubernetes.io/platform-eligible=false \
#   node-restriction.kubernetes.io/platform-primary=false \
#   --overwrite

# kubectl label node cp-1 \
#   node-restriction.kubernetes.io/platform-eligible=true \
#   node-restriction.kubernetes.io/platform-primary=true \
#   --overwrite

# kubectl label node cp-2 \
#   node-restriction.kubernetes.io/platform-eligible=true \
#   node-restriction.kubernetes.io/platform-primary=false \
#   --overwrite

# kubectl label node cp-3 \
#   node-restriction.kubernetes.io/platform-eligible=true \
#   node-restriction.kubernetes.io/platform-primary=true \
#   --overwrite

# kubectl label node cp-4 \
#   node-restriction.kubernetes.io/platform-eligible=true \
#   node-restriction.kubernetes.io/platform-primary=true \
#   --overwrite

# kubectl label node worker-01 \
#   node-restriction.kubernetes.io/platform-eligible=false \
#   node-restriction.kubernetes.io/platform-primary=false \
#   --overwrite

# kubectl label node worker-02 \
#   node-restriction.kubernetes.io/platform-eligible=false \
#   node-restriction.kubernetes.io/platform-primary=false \
#   --overwrite


# # ------------------------------------------------------------
# # PERSISTENT STORAGE ELIGIBILITY
# #
# # ONLY:
# #   cp-1 Debian
# #   cp-2 Proxmox
# #   cp-4 Proxmox
# # ------------------------------------------------------------

# kubectl label node cp-0 \
#   node-restriction.kubernetes.io/persistent-storage=false \
#   --overwrite

# kubectl label node cp-1 \
#   node-restriction.kubernetes.io/persistent-storage=true \
#   --overwrite

# kubectl label node cp-2 \
#   node-restriction.kubernetes.io/persistent-storage=true \
#   --overwrite

# kubectl label node cp-3 \
#   node-restriction.kubernetes.io/persistent-storage=false \
#   --overwrite

# kubectl label node cp-4 \
#   node-restriction.kubernetes.io/persistent-storage=true \
#   --overwrite

# kubectl label node worker-01 \
#   node-restriction.kubernetes.io/persistent-storage=false \
#   --overwrite

# kubectl label node worker-02 \
#   node-restriction.kubernetes.io/persistent-storage=false \
#   --overwrite


# # ------------------------------------------------------------
# # VAULT HOST
# # cp-1 is the actual Vault host
# # ------------------------------------------------------------

# kubectl label node cp-0 \
#   node-restriction.kubernetes.io/vault-host=false \
#   --overwrite

# kubectl label node cp-1 \
#   node-restriction.kubernetes.io/vault-host=true \
#   --overwrite

# kubectl label node cp-2 \
#   node-restriction.kubernetes.io/vault-host=false \
#   --overwrite

# kubectl label node cp-3 \
#   node-restriction.kubernetes.io/vault-host=false \
#   --overwrite

# kubectl label node cp-4 \
#   node-restriction.kubernetes.io/vault-host=false \
#   --overwrite

# kubectl label node worker-01 \
#   node-restriction.kubernetes.io/vault-host=false \
#   --overwrite

# kubectl label node worker-02 \
#   node-restriction.kubernetes.io/vault-host=false \
#   --overwrite


# # ------------------------------------------------------------
# # LAN METALLB ANNOUNCER
# #
# # cp-1 is currently confirmed for the 192.168.8.0/24 LAN.
# # We do NOT yet claim cp-3/OCI or cp-2/cp-4 are L2 members.
# # ------------------------------------------------------------

# kubectl label node cp-0 \
#   node-restriction.kubernetes.io/lan-lb-announcer=false \
#   --overwrite

# kubectl label node cp-1 \
#   node-restriction.kubernetes.io/lan-lb-announcer=true \
#   --overwrite

# kubectl label node cp-2 \
#   node-restriction.kubernetes.io/lan-lb-announcer=false \
#   --overwrite

# kubectl label node cp-3 \
#   node-restriction.kubernetes.io/lan-lb-announcer=false \
#   --overwrite

# kubectl label node cp-4 \
#   node-restriction.kubernetes.io/lan-lb-announcer=false \
#   --overwrite

# kubectl label node worker-01 \
#   node-restriction.kubernetes.io/lan-lb-announcer=false \
#   --overwrite

# kubectl label node worker-02 \
#   node-restriction.kubernetes.io/lan-lb-announcer=false \
#   --overwrite


# # ------------------------------------------------------------
# # CP-0 MUST NEVER BE AN EXTERNAL LOAD-BALANCER ANNOUNCER
# # ------------------------------------------------------------

# kubectl label node cp-0 \
#   node.kubernetes.io/exclude-from-external-load-balancers="" \
#   --overwrite

# (


# echo
# echo "===== ENTERPRISE NODE MATRIX ====="

# kubectl get nodes \
#   -L node-restriction.kubernetes.io/always-on \
#   -L node-restriction.kubernetes.io/failure-domain \
#   -L node-restriction.kubernetes.io/platform-eligible \
#   -L node-restriction.kubernetes.io/platform-primary \
#   -L node-restriction.kubernetes.io/persistent-storage \
#   -L node-restriction.kubernetes.io/vault-host \
#   -L node-restriction.kubernetes.io/lan-lb-announcer

#   )









#   kubectl label node cp-1 \
#   topology.kubernetes.io/zone=debian \
#   --overwrite

# kubectl label node cp-2 \
#   topology.kubernetes.io/zone=proxmox \
#   --overwrite

# kubectl label node cp-3 \
#   topology.kubernetes.io/zone=oci \
#   --overwrite

# kubectl label node cp-4 \
#   topology.kubernetes.io/zone=proxmox \
#   --overwrite

# I would also make the rest explicit:

# kubectl label node cp-0 \
#   topology.kubernetes.io/zone=rhel10 \
#   --overwrite

# kubectl label node worker-01 \
#   topology.kubernetes.io/zone=azure-01 \
#   --overwrite

# kubectl label node worker-02 \
#   topology.kubernetes.io/zone=azure-02 \
#   --overwrite

# Then verify:





# set -euo pipefail

# TF_DIR="/mnt/data/hybrid-cloud-gitops/terraform/environments/cloud/oci/object-storage-prod"


# (

# echo "===== TERRAFORM OUTPUTS ====="

# terraform -chdir="$TF_DIR" output bucket_name
# terraform -chdir="$TF_DIR" output bucket_id
# terraform -chdir="$TF_DIR" output namespace
# terraform -chdir="$TF_DIR" output s3_endpoint
# terraform -chdir="$TF_DIR" output backup_writer_user_id
# terraform -chdir="$TF_DIR" output backup_writer_group_id


# )


# Do not paste any secret key or private key.

# 2. Validate the actual OCI bucket

# (


# set -euo pipefail

# OCI_NS="axc00uy8zwuh"
# OCI_BUCKET="postgres-backups-dr"
# OCI_REGION="eu-amsterdam-1"

# echo "===== OCI BUCKET ====="

# oci os bucket get \
#   --namespace-name "$OCI_NS" \
#   --bucket-name "$OCI_BUCKET" \
#   --region "$OCI_REGION" \
#   --query 'data.{
#     name:name,
#     namespace:namespace,
#     compartmentId:compartment-id,
#     storageTier:storage-tier,
#     versioning:versioning,
#     objectEventsEnabled:object-events-enabled,
#     autoTiering:object-events-enabled,
#     createdBy:created-by
#   }'

# )

# The exact output fields may vary with CLI version, so don't worry if one optional field is absent.

# 3. Confirm the bucket contents are reachable
# oci os object list \
#   --namespace-name "$OCI_NS" \
#   --bucket-name "$OCI_BUCKET" \
#   --region "$OCI_REGION" \
#   --all \
#   --query 'data[].{
#     name:name,
#     size:size,
#     md5:md5,
#     timeCreated:"time-created"
#   }'

# This tells us whether the bucket already contains the historical PostgreSQL backup chain.

# 4. Inspect the Terraform/IAM implementation

# Run:

# echo "===== OBJECT-STORAGE PROD FILES ====="

# find terraform/environments/cloud/oci/object-storage-prod \
#   -maxdepth 3 \
#   -type f \
#   -print | sort

# echo
# echo "===== IAM / BUCKET REFERENCES ====="

# grep -RniE \
#   'postgres_backups_dr|postgres-backups-dr|postgres_dr_writer|postgres_dr_writers|policy|bucket|CustomerSecretKey|customer_secret' \
#   terraform/environments/cloud/oci/object-storage-prod




#   sudo mkdir -p /home/longhorn

# echo "===== $(hostname) ====="
# findmnt /home
# df -hT /home
# sudo ls -ld /home /home/longhorn


# kubectl label node cp-1 node.longhorn.io/create-default-disk=true --overwrite
# kubectl label node cp-2 node.longhorn.io/create-default-disk=true --overwrite
# kubectl label node cp-3 node.longhorn.io/create-default-disk=true --overwrite
# kubectl label node cp-4 node.longhorn.io/create-default-disk=true --overwrite -->





#Label the four permanent nodes:
#kubectl label node <CP-1-HOSTNAME> rustfs=true --overwrite
#kubectl label node <CP-2-HOSTNAME> rustfs=true --overwrite
#kubectl label node <CP-3-HOSTNAME> rustfs=true --overwrite
#kubectl label node <THIRD-PERMANENT-AMD64-HOSTNAME> rustfs=true --overwrite
#Again: never label CP-0.


<!-- #CNPG
#  │
#  ├── WAL ───────────► OCI Object Storage
#  └── base backups ──► OCI Object Storage
#
#Longhorn
#  │
#  └── recurring backups ─► OCI Object Storage
#
#RustFS
#  │
#  └── object-level backup ─► separate external target


# [ ] OCI S3 endpoint identified
# [ ] dedicated backup compartment identified
# [ ] Longhorn backup identity created
# [ ] Longhorn bucket created
# [ ] Longhorn credential tested
# [ ] cp-1 can reach OCI
# [ ] cp-2 can reach OCI
# [ ] cp-3 can reach OCI
# [ ] cp-4 can reach OCI
# [ ] dedicated storage disks validated
# [ ] Longhorn topology zones validated
# [ ] Longhorn 1.12.1 manifest corrected
# [ ] backup target configured before production PVCs exist


# Longhorn critical PVCs
#       │
#       └──► OCI bucket: longhorn-backups-dr

# CNPG PostgreSQL
#       │
#       └──► OCI bucket: postgres-backups-dr   ← already exists ✅

# RustFS object data
#       │
#       └──► independent external copy / backup target

# Then later:
#       │
#       └──► immutable/offline second copy


# I do not want one OCI bucket and one IAM credential shared by all three systems. Your existing Terraform already has a dedicated PostgreSQL DR writer identity/group, which is the right security boundary.
# OCI's S3-compatible API supports exactly the path-style endpoint you're using, and access requires an S3 Access Key/Secret Key pair with appropriate Object Storage IAM permissions.
# Also, your existing postgres-backups-dr mirror is currently MinIO → OCI. Once MinIO is removed, that CronJob cannot remain the production backup architecture. We will replace that with the new CNPG Barman Cloud object-store configuration and eliminate the circular dependency. Your old manifests confirm the current Barman target points at in-cluster MinIO



# One architectural change from your old configuration

# Your old setup had:

# CNPG
#   ↓
# MinIO PVC
#   ↓
# MinIO
#   ↓
# OCI mirror CronJob

# That means backup durability was partially coupled to the cluster's MinIO availability.

# We are replacing it with:

# CNPG
#   │
#   ├── WAL ──────────────► OCI postgres-backups-dr
#   │
#   └── base backups ────► OCI postgres-backups-dr

# CloudNativePG's current Barman Cloud Plugin supports WAL archiving and base backups directly against object storage, with PITR recovery support.

# That means the PostgreSQL backup path no longer requires RustFS to exist.

# And that is exactly what we want.

# Then we create the Longhorn backup bucket

# After postgres-backups-dr passes the writer test, we will add a separate Terraform-managed bucket:

# longhorn-backups-dr

# with a different writer identity.

# Then:

# Longhorn
#    │
#    └── recurring backup ──► OCI longhorn-backups-dr

# Longhorn explicitly recommends recurring backups for mission-critical volumes and prefers an object-store backup target for production.

# That gives us the first genuinely independent recovery path for Kubernetes persistent volumes. -->




<!-- # don't call Longhorn "production-ready" immediately after installation
# This is where our enterprise acceptance process matters.
# After syncing Longhorn, we need to prove all four storage nodes actually work:

# cp-1  /home/longhorn  schedulable
# cp-2  /home/longhorn  schedulable
# cp-3  /home/longhorn  schedulable
# cp-4  /home/longhorn  schedulable

# cp-0  no Longhorn data disk
# worker-01  no Longhorn data disk
# worker-02  no Longhorn data disk

# Then we prove:

# longhorn-ha
#   3 replicas
#   different nodes
#   preferably different failure domains

# longhorn-rustfs
#   1 replica per PVC
#   WFFC works
#   RustFS pod/node placement works

# Then we configure the external OCI S3 backup target for Longhorn.

# Then we actually restore a volume from that external target.

# Only after those tests do we promote the storage layer from: -->



  <!-- #valuesObject:
  # don't call Longhorn "production-ready" immediately after installation

  # This is where our enterprise acceptance process matters.

  # After syncing Longhorn, we need to prove all four storage nodes actually work:

  # cp-1  /home/longhorn  schedulable
  # cp-2  /home/longhorn  schedulable
  # cp-3  /home/longhorn  schedulable
  # cp-4  /home/longhorn  schedulable

  # cp-0  no Longhorn data disk
  # worker-01  no Longhorn data disk
  # worker-02  no Longhorn data disk

  # Then we prove:

  # longhorn-ha
  #   3 replicas
  #   different nodes
  #   preferably different failure domains

  # longhorn-rustfs
  #   1 replica per PVC
  #   WFFC works
  #   RustFS pod/node placement works

  # Then we configure the external OCI S3 backup target for Longhorn.

  # Then we actually restore a volume from that external target.

  # Only after those tests do we promote the storage layer from: -->



<!-- The ArgoCD Kustomization should render only the Argo CD configuration + Gateway route for this milestone.

This also leaves us a proper place later to add the full self-managed Argo CD installation/overlay. Argo CD's current documentation explicitly recommends a Kustomize-based application for self-management, with customization applied as patches on top of the Argo CD manifests.

One thing I would not do yet is delete your existing Argo platform patch files. We'll reuse them when we make the actual Argo CD installation itself GitOps-managed; for this first milestone, they simply should not be part of the argocd Kustomization until their base is present. -->


<!-- 
# apiVersion: argoproj.io/v1alpha1
# kind: Application
# metadata:
#   name: longhorn
#   namespace: argocd
#   annotations:
#     argocd.argoproj.io/sync-wave: "-10"

# spec:
#   project: default

#   sources:
#     repoURL: https://charts.longhorn.io/
#     chart: longhorn
#     targetRevision: v1.12.1
#     helm:
#       releaseName: longhorn
#       valueFiles:
#         - $values/gitops/infrastructure/storage/longhorn/values.yaml

#         - repoURL: https://github.com/hshamsadd/hybrid-cloud-gitops.git
#           targetRevision: main
#           ref: values

#   destination:
#     server: https://kubernetes.default.svc
#     namespace: longhorn-system

#   ignoreDifferences:
#     - group: apiextensions.k8s.io
#       kind: CustomResourceDefinition
#       jsonPointers:
#         - /spec/preserveUnknownFields

#   syncPolicy:
#     automated:
#       prune: true
#       selfHeal: true

#     syncOptions:
#       - CreateNamespace=true -->






(

echo '===== NODES ====='
kubectl get nodes -o wide

echo
echo '===== COREDNS PODS ====='
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide

echo
echo '===== COREDNS SERVICE ====='
kubectl -n kube-system get svc kube-dns -o wide

echo
echo '===== COREDNS ENDPOINTS ====='
kubectl -n kube-system get endpoints kube-dns -o wide

echo
echo '===== COREDNS ENDPOINTSLICES ====='
kubectl -n kube-system get endpointslice -l k8s-app=kube-dns -o wide

echo
echo '===== COREDNS LOGS ====='
kubectl -n kube-system logs -l k8s-app=kube-dns --tail=100 --prefix

echo
echo '===== KUBE-PROXY ====='
kubectl -n kube-system get pods -l k8s-app=kube-proxy -o wide

echo
echo '===== ARGO SERVICES ====='
kubectl -n argocd get svc -o wide | grep -E 'argocd-(repo-server|redis)'

echo
echo '===== ARGO REPO SERVERS ====='
kubectl -n argocd get pods -l app.kubernetes.io/name=argocd-repo-server -o wide

echo
echo '===== ARGO CONTROLLER ====='
kubectl -n argocd get pods -l app.kubernetes.io/name=argocd-application-controller -o wide

echo
echo '===== NETWORK POLICIES ====='
kubectl get networkpolicy -A

echo
echo '===== CORE DNS CONFIG ====='
kubectl -n kube-system get configmap coredns -o yaml

)




(

echo '===== CILIUM PODS ====='
kubectl get pods -A -o wide | grep -i cilium || true

echo
echo '===== CILIUM WORKLOADS ====='
kubectl get daemonsets,deployments,statefulsets -A | grep -i cilium || true

echo
echo '===== HELM ====='
helm list -A | grep -i cilium || true

echo
echo '===== CILIUM API RESOURCES ====='
kubectl api-resources | grep -i cilium || true

echo
echo '===== CILIUM CRDS ====='
kubectl get crd | grep -i cilium || true

echo
echo '===== CILIUM WEBHOOKS ====='
kubectl get validatingwebhookconfiguration,mutatingwebhookconfiguration \
  | grep -i cilium || true

echo
echo '===== CILIUM RBAC ====='
kubectl get clusterrole,clusterrolebinding -A 2>/dev/null \
  | grep -i cilium || true

)


(

echo '===== PROCESSES ====='
ps aux | grep -Ei '[c]ilium|[c]ilium-envoy' || true

echo
echo '===== SERVICES ====='
systemctl list-units --all --type=service | grep -i cilium || true

echo
echo '===== CNI CONFIG ====='
sudo find /etc/cni/net.d -maxdepth 1 -type f -print -exec sh -c '
  echo "--- $1"
  grep -i cilium "$1" || true
' _ {} \;

echo
echo '===== CNI BINARIES ====='
sudo ls -la /opt/cni/bin | grep -Ei 'cilium|hubble' || true

echo
echo '===== CILIUM LINKS ====='
ip -br link | grep -Ei 'cilium|lxc' || true

echo
echo '===== CILIUM ROUTES ====='
ip route | grep -Ei 'cilium|lxc' || true

echo
echo '===== IP TABLES ====='
sudo iptables-save | grep -Ei 'CILIUM|cilium' || true

echo
echo '===== NFTABLES ====='
sudo nft list ruleset 2>/dev/null | grep -Ei 'CILIUM|cilium' || true

echo
echo '===== BPF ====='
sudo bpftool net show 2>/dev/null | grep -Ei 'cilium|lxc' || true
sudo find /sys/fs/bpf -maxdepth 3 -iname '*cilium*' -print 2>/dev/null || true

echo
echo '===== CILIUM DIRECTORIES ====='
sudo find /var/run /var/lib /etc -maxdepth 3 \
  \( -iname '*cilium*' -o -iname 'cilium' \) \
  -print 2>/dev/null

)



(

echo '===== CILIUM LINKS ====='
ip -br link | grep -Ei 'cilium|lxc' || true

echo
echo '===== ALL TUNNEL/LINKS ====='
ip -br link | grep -Ei 'vxlan|geneve|flannel|cni' || true

echo
echo '===== ROUTES ====='
ip route

echo
echo '===== POLICY ROUTING ====='
ip rule show

echo
echo '===== CILIUM TABLES ====='
ip route show table all | grep -Ei 'cilium|lxc|10\.244' || true

echo
echo '===== TC QDISCS ====='
sudo tc qdisc show

echo
echo '===== TC CILIUM FILTERS ====='
for dev in $(ip -o link show | awk -F': ' '{print $2}' | cut -d@ -f1); do
    echo "--- $dev"
    sudo tc filter show dev "$dev" ingress 2>/dev/null | grep -Ei 'cilium|bpf' || true
    sudo tc filter show dev "$dev" egress 2>/dev/null | grep -Ei 'cilium|bpf' || true
done

echo
echo '===== BPF MOUNTS ====='
mount | grep /sys/fs/bpf || true

echo
echo '===== BPF CILIUM ====='
sudo find /sys/fs/bpf/cilium -maxdepth 4 -print 2>/dev/null | head -200

echo
echo '===== SYSCTLS ====='
sudo cat /etc/sysctl.d/99-zzz-override_cilium.conf 2>/dev/null || true

)


kubectl -n kube-system get pods -l component=etcd -o wide



(

echo '===== CILIUM LINKS ====='
ip -br link | grep -Ei 'cilium|lxc' || true

echo '===== CILIUM ROUTES ====='
ip route | grep -Ei 'cilium|lxc' || true

echo '===== CILIUM IPTABLES ====='
sudo iptables-save | grep -i cilium || true

echo '===== CILIUM NFT ====='
sudo nft list ruleset 2>/dev/null | grep -i cilium || true

echo '===== CILIUM BPF ====='
sudo find /sys/fs/bpf -maxdepth 4 -iname '*cilium*' -print 2>/dev/null

echo '===== CILIUM PROCESSES ====='
ps aux | grep -Ei '[c]ilium|[c]ilium-envoy' || true

echo '===== CILIUM CNI ====='
sudo find /etc/cni/net.d -maxdepth 1 -type f -print

echo '===== CILIUM IMAGES ====='
sudo ctr -n k8s.io images list | grep -i cilium || true

)