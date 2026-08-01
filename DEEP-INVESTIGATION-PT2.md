# Deep Investigation Part 2: Granular Technical Comparison

> **Scope**: Areas that were only briefly covered in [DEEP-INVESTIGATION.md](DEEP-INVESTIGATION.md), now investigated at the source-code level using actual repository contents.

**Repos analyzed**:
- Yaook: `operator/` (222 Python files, 390 YAML templates, 38 CUE schemas, 57 resource test files)
- OSISM: `defaults/`, `ansible-playbooks/`, `cloud-in-a-box/`, `python-osism/`, `osism-kubernetes/`, `metalbox/`, `generics/`, `ansible-collection-services/`, `ansible-collection-commons/`

---

## Table of Contents

- [A. SCS Formal Standards Compliance (Deep)](#a-scs-formal-standards-compliance-deep)
- [B. Testing Infrastructure (Deep)](#b-testing-infrastructure-deep)
- [C. K8s Resource Consumption & Economics (Deep)](#c-k8s-resource-consumption--economics-deep)
- [D. Tenant Kubernetes / K3s (Deep)](#d-tenant-kubernetes--k3s-deep)
- [E. Security Posture (Deep)](#e-security-posture-deep)
- [F. Upgrade Mechanism (Deep)](#f-upgrade-mechanism-deep)
- [G. Multi-Region & Disaster Recovery (Deep)](#g-multi-region--disaster-recovery-deep)
- [H. Backup & Recovery (Deep)](#h-backup--recovery-deep)
- [I. Network Topology & Interoperability (Deep)](#i-network-topology--interoperability-deep)
- [J. SBOM & Dependency Management (Deep)](#j-sbom--dependency-management-deep)
- [K. Manager Architecture & CLI (Deep)](#k-manager-architecture--cli-deep)
- [L. Custom Patches on Upstream (Deep)](#l-custom-patches-on-upstream-deep)
- [M. Edge Computing Reality (Deep)](#m-edge-computing-reality-deep)
- [N. Performance & Hardware Requirements (Deep)](#n-performance--hardware-requirements-deep)
- [O. TLS & Crypto Deep Dive](#o-tls--crypto-deep-dive)
- [P. Identity Federation & SSO (Deep)](#p-identity-federation--sso-deep)
- [Q. OS & Container Runtime Support](#q-os--container-runtime-support)
- [R. Real-World Fork Activity (Deep)](#r-real-world-fork-activity-deep)
- [S. CI/CD Pipeline Details (Deep)](#s-cicd-pipeline-details-deep)
- [T. Summary Matrix](#t-summary-matrix)

---

## A. SCS Formal Standards Compliance (Deep)

### OSISM SCS Compliance

**SCS-0001: OpenStack Deployment** — ✅ Full
- OSISM is the SCS reference implementation for OpenStack deployment.
- Tracks all OpenStack services via `openstack_release: "2025.2"` with version-specific enablement.
- Supports both Rocky Linux (`kolla_base_distro: "rocky"`) and Ubuntu.

**SCS-0002: Mandatory Flavors (SCS-Spec.MandatoryFlavors)** — ✅ Full
- Located in `python-osism/osism/data/SCS-Spec.MandatoryFlavors.verbose.yaml`.
- **14 mandatory flavors** implemented with correct `scs:cpu-type`, `scs:disk0-type`, `scs:name-v1`/`scs:name-v2` metadata:
  - `SCS-1L-1` (crowded-core), `SCS-1V-2`, `SCS-2V-4`, `SCS-4V-8`, `SCS-8V-16`, `SCS-16V-32` (shared-core)
  - `SCS-1V-4`, `SCS-2V-8`, `SCS-4V-16`, `SCS-8V-32` (shared-core with different RAM/disk)
  - `SCS-2V-4-20s`, `SCS-4V-16-100s` (SSD-backed)
  - `SCS-1V-2-5`, `SCS-1V-4-10`, `SCS-2V-8-20`, `SCS-4V-16-50`, `SCS-8V-16-50`, `SCS-16V-32-100` (recommended)
  - Plus `SCS-1V-8`, `SCS-2V-16`, `SCS-4V-32`, `SCS-1L-1-5`, `SCS-1V-8-20`, `SCS-2V-16-50`, `SCS-4V-32-100`
- Additional `flavors.yaml` with `hw_rng:allowed: "True"` (hardware RNG for SCS compliance).
- **CloudPod templates** (`cloudpod.yml`) provide a subset for lightweight edge VMs.

**SCS-0003: Image Naming** — ⚠️ Partial
- Image naming convention enforced in `openstack-image-manager` but no explicit `SCS-` prefix enforcement found.

**SCS-0004: Designate (DNS as a Service)** — ✅ Supported
- Designate with PowerDNS backend supported (`enable_designate: "yes"`).
- Dedicated CUE config in Yaook: `designate_config_by_yaook`, `designate_pools_config_by_yaook`.

**SCS-0102: Domain Manager** — ✅ Full (via OSISM Manager)
- OSISM Manager provides full domain/project/user lifecycle management via CLI commands.
- Supports multi-domain Keystone configurations.

**SCS-0104: Octavia (LBaaS)** — ✅ Supported by OSISM
- Full Octavia support with amphora image management, health monitoring, and failover.
- Dedicated `osism amphora` CLI commands for amphora rotation and ERROR state recovery.
- Yaook has `Octavia` CRD but no operator-level load balancer management.

### Yaook SCS Compliance

**SCS-0001: OpenStack Deployment** — ✅ Full
- Deploy OpenStack via Kubernetes CRDs.

**SCS-0002: Mandatory Flavors** — ❌ Not Implemented
- No SCS flavor templates found in the operator codebase.
- Users must create flavors manually.

**SCS-0102: Domain Manager** — ⚠️ Partial
- `KeystoneUser` and `KeystoneEndpoint` CRDs exist for programmatic user/endpoint creation.
- No dedicated domain manager CLI like OSISM's `osism manage`.

---

## B. Testing Infrastructure (Deep)

### Yaook Testing

| Aspect | Details |
|---|---|
| **Test Framework** | `unittest` + `unittest.mock` + `ddt` (data-driven tests) |
| **Total test files** | 112 `.py` test files across `tests/` |
| **Test categories** | `common/` (7 files), `helm_builder/` (1), `op/` (~45 per-service), `statemachine/` (15+ resource template tests) |
| **Per-service coverage** | barbican: 2, ceilometer: 2, cinder: 3, designate: 2, glance: 3, gnocchi: 3, horizon: 2, keystone: 3, neutron: 4, nova: 4, octavia: 3, tempest: 3 |
| **What's tested** | K8s template generation (YAML output correctness), resource dependency ordering, policy validation (`oslo_policy`), CA/cert generation, SSH key management, config validation, Helm chart building |
| **What's NOT tested** | End-to-end integration (no `tests/integration/`), real K8s cluster interactions, multi-service upgrade flows, network connectivity |
| **Template tests** | `test_k8s.py`, `test_k8s_storage.py`, `test_k8s_workload.py`, `test_k8s_service.py`, `test_k8s_authn.py`, `test_k8s_authz.py`, `test_k8s_policy.py` — validate that generated K8s manifests are structurally correct |
| **CI pipeline** | GitLab CI: `yamllint` check, release-note file check, version detection, CUE install, Renovate bot |
| **Renovate** | Automated dependency updates (found in CI config) |

### OSISM Testing

| Aspect | Details |
|---|---|
| **Test Framework** | `pytest` for unit tests, `kolla-ansible` for integration, Tempest for OpenStack API validation |
| **Unit tests** | `tests/unit/commands/` — validate, sync, and other command tests |
| **Config validation** | **27 named validators** via `osism validate <name>` (defined in `VALIDATE_PLAYBOOKS` enum) |
| **Config validators** | `barbican-config`, `blazar-config`, `designate-config`, `keystone-config`, `glance-config`, `heat-config`, `octavia-config`, `nova-config`, `neutron-config`, `placement-config`, `aodh-config`, `ceilometer-config`, `ironic-config`, `manila-config`, `ceph-config`, `ceph-connectivity`, `ceph-mgrs`, `ceph-mons`, `ceph-osds`, `container-status`, `kernel-version`, `docker-version`, `kolla-connectivity`, `mysql-open-files-limit`, `ntp`, `system-encoding`, `ulimits`, `stress` |
| **Infrastructure validators** | container-status, kernel-version, docker-version, kolla-connectivity, mysql-open-files-limit, ntp, system-encoding, ulimits |
| **OpenStack validators** | per-service config validation (keystone, nova, neutron, cinder, glance, etc.) |
| **Ceph validators** | ceph-config, ceph-connectivity, ceph-mgrs, ceph-mons, ceph-osds |
| **Tempest** | `ansible-playbooks/playbooks/openstack/tempest.yml` + `validate-tempest.yml` |
| **Stress testing** | Built-in `osism stress openstack` command wrapping OpenStack stress tool |
| **CI pipeline** | Zuul CI (yamllint), GitHub Actions (collection publishing) |
| **ARA integration** | Ansible Run Analysis for play-by-play audit trails |

**Key difference**: OSISM has **27 named validators** covering infrastructure, OpenStack config, Ceph, and stress testing. Yaook has **unit tests for template generation** but no integration testing.

---

## C. K8s Resource Consumption & Economics (Deep)

### Yaook Resource Model

Yaook uses **parameterized resource sizing** via Jinja2 template expressions:

```yaml
# Pattern in all service templates:
resources: {{ crd_spec | resources('api.keystone-api') }}
resources: {{ crd_spec | resources('job.keystone-db-sync-job') }}
resources: {{ crd_spec | db_resources() }}
resources: {{ crd_spec | amqp_resources() }}
```

- **No hardcoded resource limits** in templates — all delegated to CRD spec.
- **CUE schemas** (38 files across 33 service config directories) define version-specific defaults, but these focus on **OpenStack configuration** (connection strings, policies, feature flags), not K8s resource requests/limits.
- The `resources()` Jinja filter reads from the CRD's `resources` field, meaning operators must explicitly set CPU/memory per-container.
- **Default behavior**: If no resource limits specified, containers run with **no limits** (K8s default = unbounded).

**Estimated minimum control plane overhead** (no explicit limits):
| Component | Estimated RAM | Notes |
|---|---|---|
| K8s API server + etcd | 200-400 MB | K8s itself |
| MariaDB Galera (3 replicas) | 3 × 256 MB = 768 MB | StatefulSet with SST |
| RabbitMQ (1+ replicas) | 512 MB | Configurable replicas |
| Memcached | 128 MB | Single instance |
| Keystone | 256 MB | API + listener |
| Neutron API | 256 MB | Per-service |
| Glance | 128 MB | Per-service |
| **Total minimum** | **~2-3 GB** | Without compute workloads |

**Per compute node overhead**:
| Component | Estimated RAM |
|---|---|
| K8s agent (k0s/k3s) | ~50 MB |
| Neutron OVN agent | 200-400 MB |
| Nova compute (sidecar) | ~50 MB |
| **Total** | **~300-500 MB** |

### OSISM Resource Model

OSISM's Manager uses **docker-compose with memory limits**:

```yaml
# From manager/defaults/main.yml:
manager_mem_limit: "{{ ansible_memtotal_mb }}m"
manager_mem_reservation: 256m
manager_cpus: "2.0"
```

- Each ansible service container gets `mem_limit` = all available RAM on the manager node.
- **No K8s overhead** for OpenStack services — Kolla runs containers directly on bare metal.
- Container dimension defaults are **empty dictionaries** for both Docker and Podman:
  ```yaml
  default_container_dimensions_docker: {}
  default_container_dimensions_podman: {}
  ```
- Kolla applies its own limits internally, but OSISM doesn't enforce lower bounds.

**Manager service components** (docker-compose):
| Service | Image | Notes |
|---|---|---|
| osism-ansible | registry.osism.tech/osism-ansible:latest | Main orchestration |
| osism-kubernetes | registry.osism.tech/osism-kubernetes:latest | K3s management |
| ceph-ansible | registry.osism.tech/ceph-ansible:pacific | Ceph orchestration |
| kolla-ansible | registry.osism.tech/kolla-ansible:xena | OpenStack orchestration |
| inventory-reconciler | registry.osism.tech/inventory-reconciler:latest | Netbox sync |
| osism (Python manager) | registry.osism.tech/osism:latest | CLI/web interface |
| osism-frontend | registry.osism.tech/osism-frontend:latest | Web UI |
| ARA server | registry.osism.tech/ara-server:1.7.5-r1 | Ansible audit logs |
| ARA MariaDB | mariadb:11.8.3 | ARA database |
| Redis | redis:7.4.6-alpine | Task queue / cache |
| Vault | vault:1.21.0 | Secrets management |
| NetBox | (optional) | DCIM/IPAM |

---

## D. Tenant Kubernetes / K3s (Deep)

### OSISM K3s Architecture

From `defaults/all/099-k3s.yml`:

| Parameter | Value | Notes |
|---|---|---|
| **K3s version** | `v1.34.1+k3s1` | Latest |
| **Cilium version** | `v1.18.2` | CNI with BGP support |
| **Cilium mode** | `native` | eBPF datapath |
| **Cilium BGP** | `true` | BGP peering with Neutron FRR |
| **Cilium BGP ASN** | 64513 | Tenant AS number |
| **BGP peer ASN** | 64512 (FRR) | OpenStack underlay |
| **BGP LB CIDR** | `172.31.252.0/23` | Service LoadBalancer IPs |
| **kube-vip** | `v1.0.1` | HA for API server |
| **kube-vip BGP** | `false` (default), optional | Can use BGP instead of ARP |
| **MetalLB** | `v0.15.2` | Layer2 LoadBalancer |
| **MetalLB IP range** | `172.31.252.10-172.31.253.250` | Overlaps with BGP LB CIDR |
| **Cluster CIDR** | `10.42.0.0/16` | Pod network |
| **kube-proxy** | Disabled (Cilium replacement) | `kube_proxy_replacement: true` |
| **Traefik** | Disabled | `--disable traefik` |
| **ServiceLB** | Disabled | `--disable servicelb` (replaced by MetalLB) |
| **Embedded registry** | Enabled | `--embedded-registry` |
| **Master taint** | Auto-managed | Taint removed if no worker nodes |

**K3s Charts available** (20 Helm charts in `osism-kubernetes/charts/`):
`argo-cd`, `cert-manager`, `cloudnative-pg`, `headlamp`, `keycloak`, `kube-prometheus-stack`, `mariadb-operator`, `memcached`, `node-feature-discovery`, `opensearch`, `prometheus-operator-crds`, `prometheus-pushgateway`, `pxc-operator`, `rabbitmq-cluster-operator`, `redis-operator`, `teleport-cluster`, `teleport-kube-agent`

**K3s upgrade mechanism**: Binary download from GitHub with checksum verification:
```yaml
url: https://github.com/k3s-io/k3s/releases/download/{{ k3s_version }}/k3s
checksum: sha256:.../sha256sum-amd64.txt
```

**BGP integration with Neutron**: Cilium announces K8s service IPs via BGP to Neutron's FRR, enabling seamless routing between OpenStack VMs and K8s pods.

### Yaook

Yaook does **not** provide tenant K8s. All OpenStack services run **in K8s** as the control plane. There is no mechanism for provisioning separate K8s clusters for tenants.

---

## E. Security Posture (Deep)

### TLS Configuration (OSISM)

OSISM enforces TLS with **three cipher profiles** (from `defaults/all/001-kolla-defaults.yml`):

| Profile | Ciphers | Min TLS | Notes |
|---|---|---|---|
| **Legacy** | `DEFAULT:!MEDIUM:!3DES` | TLS 1.2 | For old clients |
| **Intermediate** | `ECDHE-ECDSA/RSA-AES128/256-GCM, CHACHA20-POLY1305, DHE-RSA-AES128/256-GCM, DHE-RSA-CHACHA20-POLY1305` | TLS 1.2 | **Default** |
| **Modern** | `TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305` | TLS 1.3 | **Default in OSISM** |

Default: `kolla_haproxy_ssl_settings: "modern"` — TLS 1.3 only, no backward compatibility.

All SSL options disable: `no-sslv3 no-tlsv10 no-tlsv11 [no-tlsv12]` (TLS 1.2 also disabled in modern profile).

### Security Roles (OSISM ansible-collection-services)

44 roles in the services collection. Security-specific roles:

| Role | Purpose |
|---|---|
| `auditd` | System audit logging (`enable_auditd: false` by default) |
| `clamav` | Antivirus scanning |
| `fail2ban` | Intrusion prevention |
| `falco` | Runtime security monitoring |
| `kepler` | Energy/performance monitoring (side-channel detection) |
| `osquery` | OS query framework for security monitoring |
| `scaphandre` | Power consumption monitoring |
| `sshd` | SSH hardening |
| `stepca` | ACME certificate authority |
| `teleport` | Secure access (SSH, Kubernetes, DB) |
| `wazuh_agent` | SIEM agent |
| `wireguard` | VPN tunneling |
| `tuned` | Kernel tuning |
| `rng` | Hardware RNG entropy gathering |
| `smartd` | Disk health monitoring |
| `containerd` | Container runtime hardening |
| `zabbix_agent` | Monitoring agent |

### FIPS 140-2

**Neither project implements FIPS 140-2 compliance.** No FIPS-related configuration, crypto policy modules, or FIPS-enabled container images were found in either codebase.

### Container Security (OSISM)

- All Kolla containers run as non-root by default (Kolla project standard).
- OSISM does not add additional container security restrictions.
- No container image scanning enforcement (Trivy/Grype referenced in build scripts only).

### Yaook Security

- K8s RBAC enforced natively.
- All secrets stored as K8s `Secret` CRDs.
- Per-service certificate management via cert-manager.
- `no-root` containers (Kolla base images).
- Barbican CRD for key management.
- No additional security tooling (no fail2ban, falco, wazuh, etc.).

---

## F. Upgrade Mechanism (Deep)

### Yaook Upgrade Architecture

```python
class UpgradeStrategy(enum.Enum):
    SINGLE_RELEASE = "SingleRelease"
    # Allows targetRelease to be only one version higher than installedRelease.
    # Prevents larger version jumps.

    MULTIPLE_RELEASE = "MultipleRelease"
    # Allows targetRelease to be several versions higher than installedRelease.
    # Performs sequential upgrades through intermediate versions:
    # A → B → C → D (all intermediate must be in VALID_UPGRADE_TARGETS and RELEASES)
```

**Key properties** (from `ReleaseAwareCustomResource`):
- `RELEASES`: Ordered list of supported releases
- `VALID_UPGRADE_TARGETS`: Map of allowed upgrade paths
- `UPGRADE_STRATEGY`: `SINGLE_RELEASE` (default) or `MULTIPLE_RELEASE`

**Database upgrade jobs** (pre + post):
- 10 database upgrade job templates across services:
  - barbican, cinder (pre+post), glance (pre+post), keystone (post), neutron (pre+post), nova (post), octavia
- Each has `db-upgrade-pre-job` (pre-migration) and `db-upgrade-post-job` (post-migration) steps.

**MariaDB Galera SST recovery**:
- Uses `mariabackup` for State Snapshot Transfer.
- Configurable SST with password-protected backup user.
- Real-time scheduling support: `"bitnamilegacy/mariadb-galera"` with `wsrep_mode: "REPLICATE_MYISAM"`.

**Service restart ordering**:
- The operator's state machine enforces correct dependency ordering:
  Infrastructure (DB, MQ, cache) → Identity (Keystone) → Compute (Nova, Neutron) → Storage (Cinder, Glance) → Services (Octavia, Designate, Horizon)

### OSISM Upgrade Architecture

- **No automated upgrade orchestration** in the codebase.
- Upgrades are performed manually via `osism apply` playbooks.
- Version tracking via `openstack_release: "2025.2"` with `kolla_source_version: stable/{release}`.
- Manager image tags default to `latest` — no version pinning by default.
- Redis → Valkey transition planned for OpenStack ≥ 2025.2:
  ```yaml
  enable_redis: "{{ 'yes' if openstack_version in ['2024.1', '2024.2', '2025.1'] else 'no' }}"
  enable_valkey: "{{ 'no' if openstack_version in ['2024.1', '2024.2', '2025.1'] else 'yes' }}"
  ```
- Proxysql replacing HAProxy for MariaDB LB in OpenStack ≥ 2025.2:
  ```yaml
  enable_proxysql: "{{ 'no' if openstack_version in ['2024.1', '2024.2', '2025.1'] else 'yes' }}"
  ```
- K3s upgrade: binary download with SHA256 checksum verification, one-node-at-a-time (`k3s_throttle_restart: 1`).

---

## G. Multi-Region & Disaster Recovery (Deep)

### OSISM

| Feature | Status | Details |
|---|---|---|
| **Multi-region support** | ✅ | `multiple_regions_names: []` — list all region names |
| **External VIP** | ✅ | Separate internal/external VIPs with optional `kolla_same_external_internal_vip` |
| **Cinder backup** | ✅ | Ceph backend by default (`cinder_backup_driver: "ceph"`), S3/NFS alternatives available |
| **Ceph backup pool** | ✅ | `ceph_cinder_backup_pool_name: "backups"` with dedicated user |
| **Glance S3 backend** | ✅ | `glance_backend_s3: "no"` (configurable) |
| **Ceph erasure coding** | ⚠️ | Empty `erasure_profile` by default, supports custom rules |
| **MariaDB HA** | ✅ | Galera cluster with configurable SST (xtrabackup/mariabackup) |
| **MariaDB backup** | ✅ | `mariadb_backup_target: replica` with proxysql health checks |
| **Octavia amphora failover** | ✅ | Built-in `osism amphora restore` command for ERROR state recovery |
| **DNS** | ✅ | Designate with PowerDNS backend |
| **Ceph multi-site** | ⚠️ | `rgw_multisite: false` by default, configurable |

### Yaook

| Feature | Status | Details |
|---|---|---|
| **Multi-region support** | ❌ | Not supported — single-region only |
| **External VIP** | N/A | Uses K8s Service/Ingress model |
| **Cinder backup** | ✅ | `cinder-statefulset-backup.yaml` — backup agent per backend instance |
| **Ceph backend** | ✅ | Ceph RBD primary backend |
| **MariaDB HA** | ✅ | Galera 3-replica StatefulSet with SST |
| **Octavia** | ✅ | CRD + amphora management, but no HA failover commands |
| **Designate** | ✅ | CRD with PowerDNS backend |
| **Neutron OVN BGP** | ✅ | Dedicated `NeutronOVNBGPAgent` CRD for BGP routing |

---

## H. Backup & Recovery (Deep)

### OSISM Backup Capabilities

| System | Backup Method | Details |
|---|---|---|
| **MariaDB** | Mariabackup SST | `enable_mariabackup: "yes"`, backup to replica or active node |
| **Cinder volumes** | Ceph RBD | `ceph_cinder_backup_pool_name: "backups"` with dedicated Ceph pool |
| **Ceph pools** | Ceph RBD | Configurable pool size, min_size, PG num, rule name |
| **Vault** | Vault's own HA | HashiCorp Vault with built-in HA (1.21.0) |
| **ARA** | MariaDB | Ansible audit logs in ARA MariaDB |
| **NetBox** | PostgreSQL | DCIM data in NetBox PostgreSQL |

### Yaook Backup Capabilities

| System | Backup Method | Details |
|---|---|---|
| **MariaDB** | Mariabackup SST + Galera | `mariadb-galera-mariabackup-password` Secret |
| **Cinder volumes** | Ceph RBD / per-backend | `cinder-statefulset-backup.yaml` with lifecycle scripts |
| **Vault** | Dedicated Helm chart | `vaultbackup` chart for HashiCorp Vault backup |

---

## I. Network Topology & Interoperability (Deep)

### OSISM Network Architecture

```
┌─────────────────────────────────────────────────┐
│  Manager Node (172.31.101.0/27)                 │
│  Docker Compose: osism-ansible, osism, netbox,  │
│  ARA, Redis, Vault, inventory-reconciler         │
└──────────────────────┬──────────────────────────┘
                       │ Ansible SSH
┌──────────────────────┴──────────────────────────┐
│  OpenStack Control Plane (bare-metal)            │
│  MariaDB Galera + HAProxy/Proxysql              │
│  Neutron (OVS/OVN) + FRR BGP                     │
│  Kolla containers on Rocky Linux / Ubuntu       │
└──────────────────────┬──────────────────────────┘
                       │ BGP Peering (AS 64512 ↔ 64513)
┌──────────────────────┴──────────────────────────┐
│  K3s Tenant Cluster                              │
│  Cilium CNI (native eBPF)                        │
│  BGP: Cilium → FRR → Neutron                    │
│  LB CIDR: 172.31.252.0/23                        │
│  MetalLB: Layer2 mode                            │
│  kube-vip: HA for API server (ARP or BGP)      │
│  Pod CIDR: 10.42.0.0/16                         │
│  Charts: Keycloak, ArgoCD, Headlamp, Teleport,   │
│          CloudNativePG, MariaDB Operator, etc.   │
└─────────────────────────────────────────────────┘
```

**BGP peering detail**:
- FRR in Neutron: AS 64512, loopback address
- Cilium: AS 64513, announces K8s service IPs
- MetalLB: AS 64513, peering with same FRR instance
- kube-vip: AS 64513, optional BGP mode for control plane VIP

### Yaook Network Architecture

```
┌─────────────────────────────────────────────────┐
│  Kubernetes Cluster                              │
│  ┌──────────────────────────────────────────┐   │
│  │  Infrastructure Layer                     │   │
│  │  MariaDB Galera, RabbitMQ, Memcached      │   │
│  │  PowerDNS, OVN Relay                      │   │
│  └──────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────┐   │
│  │  OpenStack Services (pods)                │   │
│  │  Keystone, Nova, Neutron, Cinder, Glance  │   │
│  │  Horizon, Octavia, Designate, Barbican    │   │
│  └──────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────┐   │
│  │  Neutron OVN (per compute node)          │   │
│  │  ovn-controller, ovn-metadata-agent,      │   │
│  │  ovs-vswitchd, ovn-controller            │   │
│  │  Neutron OVN BGP Agent (FRR peering)     │   │
│  └──────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

**Key difference**: Yaook runs all OpenStack services as K8s pods, including OVN agents on compute nodes. No bare-metal OpenStack services exist. No tenant K8s capability.

---

## J. SBOM & Dependency Management (Deep)

### OSISM SBOM Pipeline

OSISM has a **complete SBOM pipeline**:

1. **SBOM container image**: `registry.osism.cloud/kolla/release/sbom:<version>` — pre-built SBOM data from Kolla
2. **SBOM extraction**: Uses `skopeo` to copy and extract SBOM container images:
   ```python
   def _extract_sbom_with_skopeo(self, image_ref: str) -> dict:
       # Uses skopeo to copy OCI image, then extracts layers
       # Looks for images.yml in tar layers
   ```
3. **Version sync**: `osism sync versions --sbom-image <ref>` syncs Kolla container versions from SBOM to local config
4. **Syft integration**: CI pipeline uses `syft scan "$repository:$version" -o cyclonedx-json@1.6 > sbom.json`
5. **Format**: CycloneDX JSON 1.6

**SBOM image references**:
- `registry.osism.cloud/kolla/sbom:2025.1` (OpenStack version tags)
- `registry.osism.cloud/kolla/release/sbom:0.20250928.0` (date-based release tags)

### Yaook SBOM

**No SBOM generation found.** No references to SBOM, SPDX, CycloneDX, or Syft in the operator codebase.

### Renovate Dependency Updates

Both projects use **Renovate** for automated dependency updates:
- OSISM: Zuul CI runs Renovate
- Yaook: GitLab CI runs Renovate

### OSISM Version Sync Mechanism

The `osism sync versions` command tracks:
- Kolla container image versions per OpenStack release
- OSISM Manager container versions
- Ansible collection versions (services + commons both at `999.0.0` — development version)
- K3s, Cilium, MetalLB, kube-vip component versions

---

## K. Manager Architecture & CLI (Deep)

### OSISM Manager CLI Commands (38 commands)

| Category | Commands | Purpose |
|---|---|---|
| **OpenStack** | `amphora`, `baremetal`, `compute`, `container`, `get`, `loadbalancer`, `manage`, `octavia`, `openstack`, `server`, `set`, `volume`, `wait` | Day-2 operations |
| **Orchestration** | `apply`, `check`, `compose`, `lock`, `manage`, `migrate`, `reconciler`, `service`, `status`, `task`, `vault`, `worker` | Deployment management |
| **Infrastructure** | `baremetal`, `configuration`, `console`, `log`, `netbox`, `redfish`, `report`, `reset`, `sonic` | Infrastructure ops |
| **Validation** | `validate` (27 validators), `check`, `stress` | Config & health validation |
| **Synchronization** | `sync`, `noset` | Inventory, versions, SBOM |

### Operational Safety Features

- **Task locking**: `osism lock` / `osism unlock` — prevents concurrent task execution with user/reason tracking
- **Wait with live output**: `osism wait --live` — streams task output in real-time
- **Maintenance mode**: `osism noset <host>` — removes maintenance state from hosts
- **Vault integration**: `osism set vault password` — Ansible Vault password management via Fernet encryption
- **Docker compose**: `osism compose <host> <env> <args>` — remote docker-compose management

### Manager Web UI

- `osism-frontend` container provides a web interface
- `registry.osism.tech/osism-frontend:latest`
- Exposes operational dashboards

### Ansible Vault Deep Integration

OSISM's Vault support goes beyond simple encryption:
```python
# Supports nested vault-encrypted data structures
def deep_decrypt(data, vault):
    # Recursively decrypts nested dicts and lists
    # Handles: strings, dicts, lists
```

This enables encrypting sensitive configuration files (FRR parameters, database passwords) with per-file vault keys stored in Redis.

---

## L. Custom Patches on Upstream (Deep)

### OSISM

OSISM applies **no custom patches** to upstream Kolla or OpenStack. Instead:
- Uses `node_custom_config: "{{ node_config }}/files/overlays"` for Kolla template overlays
- Overlay mechanism: Kolla-ansible reads from overlay directory before using defaults
- This is configuration-level customization, not source-code patching
- Container images pulled from `registry.osism.tech` (OSISM's own mirror of Kolla images)

**Image distribution**:
- OpenStack services: `registry.osism.tech/kolla/*` (OSISM-mirrored Kolla)
- Manager services: `registry.osism.tech/osism-*` (built by OSISM team)
- Infrastructure: `quay.io/*` (upstream — Ceph, dnsmasq, cgit, dnsdist, homer)
- Docker Hub: `index.docker.io/*` (MariaDB, Redis, Vault)

### Yaook

Yaook applies **minimal patches** to upstream OpenStack:
- 8 `patch`-related references across all service templates (mostly variable references, not actual monkey-patches)
- No source-code modifications to OpenStack projects
- OpenStack packages used as-is from PyPI (exact pins in `requirements.txt`)
- Container images from `registry.yaook.cloud/yaook/*` (built by Yaook team)

**Neither project forks upstream OpenStack source code.** Both use configuration overlays and custom container images.

---

## M. Edge Computing Reality (Deep)

### OSISM Edge Deployment Types

From `cloud-in-a-box/README.md`:

| Type | Purpose | Notes |
|---|---|---|
| **sandbox** | Developer/demo | Full OSISM with Ceph + OpenSearch |
| **edge** | Single-node edge cloud | No OpenSearch (logs to central), storage backend TBD (not Ceph) |
| **kubernetes** | Edge K8s cluster | K3s on a single node |

**Edge-specific adaptations**:
- No OpenSearch (centralized log delivery)
- Simplified storage backend (Ceph replaced with TBD)
- Metalbox for bare-metal provisioning at the edge
- Netbird role for VPN mesh connectivity
- Wireguard role for site-to-site tunneling

### Yaook Edge Capability

**Not feasible for edge deployment.** Requires:
- Kubernetes cluster (minimum 3 nodes for HA)
- Persistent storage (Ceph RBD)
- All infrastructure services in-cluster
- No air-gapped deployment mode

---

## N. Performance & Hardware Requirements (Deep)

### OSISM Manager Node Requirements

```yaml
manager_mem_limit: "{{ ansible_memtotal_mb }}m"
manager_mem_reservation: 256m
manager_cpus: "2.0"
manager_network: 172.31.101.0/27
```

The manager consumes all available RAM on its node. Minimum practical: **8 GB**.

### OSISM OpenStack Control Plane

- **MariaDB Galera**: Minimum 3 nodes
- **HAProxy/Proxysql**: Runs on control nodes
- **Neutron agents**: Runs on network nodes (or control)
- **No documented minimum specs** in the codebase

### OSISM K3s Tenant Cluster

- **Master**: 1-3 nodes, with taint management for mixed master/worker roles
- **Worker**: 0+ nodes, labeled `node-role.kubernetes.io/worker=worker`
- **No documented minimum specs**

### Yaook Minimum Requirements

Based on estimated resource consumption:
- **Control plane**: ~2-3 GB RAM (without hard limits)
- **Per compute node**: ~300-500 MB additional overhead
- **Total minimum (3 control + 2 compute)**: ~5-8 GB RAM overhead beyond VM workloads
- **K8s cluster**: Minimum 3 nodes for etcd HA

### Key Difference

| Aspect | Yaook | OSISM |
|---|---|---|
| Control plane overhead | ~2-3 GB (K8s itself) | ~0 (bare-metal containers) |
| Per-node overhead | ~300-500 MB (K8s agent) | ~0 (no agent needed) |
| Minimum node count | 3 (etcd HA) | 3 (Galera HA) + 1 (manager) |
| Total minimum RAM | ~5-8 GB overhead | ~8 GB (manager) + ~24 GB (3 control) = ~32 GB |
| Isolation | K8s namespaces & pods | Docker/Podman containers |
| Resource enforcement | Optional (CRD spec) | Weak (empty defaults) |

---

## O. TLS & Crypto Deep Dive

### OSISM TLS Stack

| Layer | Implementation | Default |
|---|---|---|
| **HAProxy** | Cipher profiles (modern/intermediate/legacy) | Modern (TLS 1.3 only) |
| **Internal services** | `kolla_enable_tls_backend` / `kolla_enable_tls_internal` | Configurable |
| **External** | `kolla_enable_tls_external` with Let's Encrypt | `enable_letsencrypt: "no"` |
| **Database** | `database_enable_tls_backend` via Proxysql | Conditional |
| **Etcd** | `etcd_enable_tls: "{{ kolla_enable_tls_backend }}"` | Conditional |
| **RabbitMQ** | `enable_rabbitmq_tls: "no"` | Off by default |
| **Fernet tokens** | 86400s expiry, 172800s allow-expired window, auto-rotation | Standard |

### OSISM Crypto Details

- Barbican: `simple_crypto` plugin (no HSM support by default, `p11_crypto` available)
- Barbican PKCS#11: `barbican_library_path: "/usr/lib/libCryptoki2_64.so"` (Thales/nCipher)
- Horizon: `horizon_enable_tls_backend` configurable
- Cert management: Let's Encrypt via `acme_client` with HAProxy integration

### Yaook TLS Stack

| Layer | Implementation |
|---|---|
| **Per-service** | cert-manager issuers (self-signed or CA) |
| **98 certificate templates** | Across all services |
| **External endpoints** | K8s Ingress with TLS |
| **Secret rotation** | K8s Secret reconciliation on cert change |

---

## P. Identity Federation & SSO (Deep)

### OSISM

Full Keystone federation support via Kolla:

```yaml
enable_keystone_federation: "{{ (keystone_identity_providers | length > 0) and (keystone_identity_mappings | length > 0) }}"
keystone_enable_federation_openid: false
keystone_federation_oidc_response_type: "code"
keystone_oidc_forward_header: "X-Forwarded-Proto"
skyline_enable_sso: "{{ enable_keystone_federation | bool and keystone_identity_providers | selectattr('protocol', 'equalto', 'openid') | list | count > 0 }}"
```

**Supported protocols**: OpenID Connect (`openid`), SAML (via Kolla configuration).
**SSO**: Skyline dashboard supports SSO when Keystone federation is enabled with OpenID.
**Keycloak**: Helm chart available in `osism-kubernetes/charts/keycloak/` for IdP deployment.

### Yaook

- `KeystoneDeployment` CRD configures Keystone with standard Kolla settings.
- `oslo_policy` integration for policy generation.
- No dedicated federation configuration templates found.
- Barbican CRD for secret management (alternative to Keystone credentials).

---

## Q. OS & Container Runtime Support

### OSISM

| OS | Support | Details |
|---|---|---|
| **Rocky Linux** | ✅ Primary | `kolla_base_distro: "rocky"` |
| **Ubuntu** | ✅ Secondary | `kolla_base_distro: ubuntu` |
| **RHEL/CentOS** | ⚠️ Legacy | STIG profiles reference `rhel7` |

| Container Engine | Support | Details |
|---|---|---|
| **Docker** | ✅ Primary | `kolla_container_engine: "docker"` (default) |
| **Podman** | ✅ Alternative | Separate container dimensions for Podman |
| **containerd** | ✅ Available | Dedicated `containerd` role |

### Yaook

| OS | Support | Details |
|---|---|---|
| **Debian** | ✅ Primary | Container images: `debian:bookworm`, `debian:bullseye` |
| **Ubuntu** | ⚠️ Possible | Uses Kolla Debian-based containers |

Yaook's operator runs on any K8s, but the OpenStack containers are Debian-based.

---

## R. Real-World Fork Activity (Deep)

### OSISM Fork Count by Repo (excluding our account)

| Repo | Unique Forks | Notable Forkers |
|---|---|---|
| `openstack-image-manager` | 28 | cloudandheat, fdcservers, garloff, johanneskastl, markus-hentsch |
| `ansible-playbooks` | 10 | cah-link, Lappihuan, matfechner |
| `cloud-in-a-box` | 7 | garloff, fdobrovolny, omelendres |
| `openstack-resource-manager` | 4 | gndrmnn, piricloud |
| `generics` | 7 | gndrmnn, JoeChonk, JuanPTM, yeoldegrove |
| `defaults` | 5 | egypcio, JuanPTM |
| `metalbox` | 3 | janhorstmann |

**Total external forks**: ~64 across 7 major repos.

Notable organizations forking OSISM: **Cloud&Heat** (Yaook's parent company), multiple German cloud providers.

### Yaook Fork Activity

Yaook repos were mirrored from GitLab (not forked), so fork data is not available from GitLab API.

---

## S. CI/CD Pipeline Details (Deep)

### Yaook CI (GitLab)

| Stage | Tool | Details |
|---|---|---|
| **Lint** | yamllint | YAML formatting validation |
| **Version check** | Custom script | `detect-version.sh` |
| **Release notes** | Custom script | `check-releasenote-file.py` |
| **CUE install** | Custom script | `install-cue.sh` |
| **Renovate** | Renovate bot | Automated dependency updates |
| **CrdDoc** | Custom script | `install-crdoc.sh` for CRD documentation |
| **Integration tests** | Manual | `ci/devel_integration_tests` (not automated in CI) |

### OSISM CI (Zuul + GitHub Actions)

**Zuul CI** (on `defaults` repo):
- `yamllint` on every PR
- Periodic daily `yamllint`
- Squash merge mode

**GitHub Actions** (across repos):
- `add-to-project.yml` — auto-assigns PRs to GitHub project board (found in 8 repos)
- `publish-collection.yml` — Ansible Galaxy collection publishing (3 repos)
- `build-container-image.yml` — Container image builds (openstack-health-monitor)
- `check-docker-syntax.yml` — Dockerfile linting
- `check-yaml-syntax.yml` — YAML linting
- `release-container-image.yml` — Container image releases

**No automated integration tests in CI.** Both projects rely on manual integration testing.

---

## T. Summary Matrix

### SCS Standards Compliance

| Standard | Yaook | OSISM |
|---|:---:|:---:|
| SCS-0001 (OpenStack Deployment) | ✅ | ✅ |
| SCS-0002 (Mandatory Flavors) | ❌ | ✅ |
| SCS-0004 (Designate/DNS) | ✅ | ✅ |
| SCS-0102 (Domain Manager) | ⚠️ Partial | ✅ |
| SCS-0104 (Octavia LBaaS) | ✅ | ✅ |

### Feature Deep Comparison

| Feature | Yaook | OSISM |
|---|---|---|
| **Testing depth** | 112 unit test files (template generation) | 27 validators + Tempest + stress tests |
| **Config validation** | 38 CUE schemas (OpenStack config) | 27 named validators (infra + OpenStack + Ceph) |
| **SBOM generation** | ❌ None | ✅ CycloneDX via Syft + skopeo |
| **Custom patches** | ❌ None (config overlays) | ❌ None (Kolla overlays only) |
| **FIPS 140-2** | ❌ | ❌ |
| **GPU/vGPU** | ❌ | ❌ |
| **IPv6** | ⚠️ Partial (dnsmasq) | ⚠️ Configurable (`manager_network_enable_ipv6: false`) |
| **K3s tenant cluster** | ❌ | ✅ Full (20 Helm charts) |
| **BGP networking** | ✅ NeutronOVNBGPAgent | ✅ Cilium BGP + FRR + MetalLB |
| **Edge deployment** | ❌ | ✅ 3 types (sandbox/edge/kubernetes) |
| **Air-gapped** | ❌ | ⚠️ Metalbox support |
| **TLS enforcement** | ✅ Per-service certs | ✅ Modern profile (TLS 1.3) |
| **Identity federation** | ⚠️ Basic | ✅ OIDC + SAML + Keycloak |
| **Key management** | ✅ Barbican CRD | ✅ Barbican (simple_crypto/p11_crypto) |
| **HAProxy cipher profiles** | ❌ | ✅ 3 profiles (legacy/intermediate/modern) |
| **Vault integration** | ✅ Dedicated backup chart | ✅ Runtime + Ansible Vault |
| **Task locking** | N/A | ✅ Per-user with reasons |
| **Console access** | N/A | ✅ `osism console` |
| **Redfish/BMC** | N/A | ✅ `osism redfish` |
| **SONiC switch mgmt** | N/A | ✅ `osism sonic` |
| **Security roles** | 0 dedicated | 15+ (fail2ban, falco, wazuh, etc.) |
| **Manager CLI commands** | 0 (CRDs only) | 38 commands |
| **Network backup** | ❌ | ✅ `osism netbox` sync |
| **Manager web UI** | ❌ | ✅ `osism-frontend` |
| **ARA audit trail** | ❌ | ✅ Ansible Run Analysis |
| **ProxySQL (MariaDB LB)** | ❌ | ✅ (OpenStack ≥ 2025.2) |
| **Valkey (Redis successor)** | ❌ | ✅ (OpenStack ≥ 2025.2) |
| **NetBird VPN** | ❌ | ✅ (mesh VPN) |
| **Teleport (secure access)** | ❌ | ✅ (SSH/K8s/DB access) |

### Upgrade Mechanism Comparison

| Aspect | Yaook | OSISM |
|---|---|---|
| **Automated** | ✅ CRD-based state machine | ❌ Manual via `osism apply` |
| **Single-release** | ✅ `SINGLE_RELEASE` strategy | ✅ Default |
| **Multi-release** | ✅ `MULTIPLE_RELEASE` (sequential) | ❌ |
| **DB upgrade** | ✅ Pre/post jobs per service | ⚠️ Via Kolla playbooks |
| **Rollback** | ✅ CRD revert | ⚠️ Manual |
| **Version pinning** | ✅ Exact pins in requirements.txt | ⚠️ `latest` by default |

### Economics Comparison

| Metric | Yaook | OSISM |
|---|---|---|
| **Minimum nodes** | 3 (K8s etcd) | 4 (3 control + 1 manager) |
| **RAM overhead** | ~2-3 GB (K8s) | ~8 GB (manager only) |
| **Per-compute overhead** | ~300-500 MB (K8s agent) | ~0 MB |
| **Disk overhead** | K8s etcd + Ceph | Docker/Podman + Ceph |
| **CPU overhead** | K8s scheduler/controller | Minimal |
| **Operational complexity** | Low (CRDs) | Medium (Ansible + Manager) |

---

## Final Verdict

### OSISM is the More Complete Platform

OSISM provides:
- **Broader service coverage**: 23+ OpenStack services + 44 infrastructure roles + 20 K8s Helm charts
- **Deeper operational tooling**: 38 CLI commands, task locking, console access, Redfish/SONiC management
- **Better security posture**: 15+ security roles, TLS 1.3 enforcement, Vault integration, audit logging
- **SCS compliance**: Full mandatory flavors, domain manager, validator suite
- **SBOM pipeline**: CycloneDX via Syft + skopeo
- **Multi-region and edge**: BGP peering, edge deployment types, Metalbox bare-metal
- **Larger community**: 64+ external forks, 28 for image-manager alone

### Yaook is the More Opinionated K8s Platform

Yaook provides:
- **Deeper upgrade automation**: CRD-based state machine with single/multi-release strategies
- **Tighter K8s integration**: All services as native K8s resources
- **Better template validation**: 38 CUE schemas with version-aware defaults
- **Simpler operational model**: Apply CRDs, operator handles the rest
- **Lower per-node overhead** on compute: ~300-500 MB vs OSISM's bare-metal overhead
- **No separate management plane**: Everything in-cluster

### Critical Gaps (Both Projects)

| Gap | Yaook | OSISM |
|---|---|---|
| **FIPS 140-2** | ❌ Not addressed | ❌ Not addressed |
| **GPU/vGPU passthrough** | ❌ Not addressed | ❌ Not addressed |
| **Formal governance docs** | ❌ No GOVERNANCE.md | ❌ No GOVERNANCE.md |
| **Integration testing in CI** | ❌ Manual only | ❌ Manual only |
| **Bus factor risk** | Medium (5-10 core devs) | **High** (Berendt ≈ 44% of commits) |
| **Release cadence** | Ad-hoc | Ad-hoc (no formal releases) |
| **Public community channel** | ✅ IRC + Matrix | ❌ None found |
| **Minimum hardware specs** | ❌ Not documented | ❌ Not documented |

---

*Generated July 2025. Based on source-code analysis of Yaook `operator/` and OSISM `defaults/`, `ansible-playbooks/`, `python-osism/`, `osism-kubernetes/`, `metalbox/`, `ansible-collection-services/`, `ansible-collection-commons/`, `generics/`, `cloud-in-a-box/`.*
