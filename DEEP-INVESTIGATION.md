# Deep Investigation: Security, Upgrades, Testing, SCS Compliance, and More

## Table of Contents

- [1. Security & Compliance Hardening](#1-security--compliance-hardening)
- [2. Upgrade & Migration Paths](#2-upgrade--migration-paths)
- [3. Testing & Quality Assurance](#3-testing--quality-assurance)
- [4. Multi-Region / Disaster Recovery](#4-multi-region--disaster-recovery)
- [5. SCS (Sovereign Cloud Stack) Compliance](#5-scs-sovereign-cloud-stack-compliance)
- [6. Real-World Deployments & Adoption](#6-real-world-deployments--adoption)
- [7. Performance, Scale & Economics](#7-performance-scale--economics)
- [8. Issue Tracker Health](#8-issue-tracker-health)
- [9. Roadmap & Technical Debt](#9-roadmap--technical-debt)
- [10. Backup & Recovery](#10-backup--recovery)
- [11. Dependency Graph & Coupling](#11-dependency-graph--coupling)
- [12. Community Governance](#12-community-governance)
- [13. Interoperability](#13-interoperability)
- [14. Community Channels](#14-community-channels)

---

## 1. Security & Compliance Hardening

### Yaook Security Posture

| Feature | Implementation |
|---|---|
| **TLS Certificates** | 98 certificate-related YAML templates across all services. Each service generates its own certificate via K8s cert-manager or self-signed issuer |
| **Secrets Management** | K8s `Secret` CRDs for passwords, credentials. All handled natively in-cluster |
| **HashiCorp Vault** | Dedicated `vaultbackup` Helm chart for Vault backup operations. Not used for secrets storage directly |
| **Barbican (Key Management)** | Full Barbican CRD for encryption key lifecycle management |
| **OpenStack Policy** | Per-service `default_policies.yaml` files auto-generated via `generate_default_policies.py` (oslopolicy) |
| **RBAC** | K8s RBAC controls operator access; OpenStack policy via oslo.policy files |
| **Pod Security** | Services run with custom UIDs/GIDs (e.g., `CINDER_UID=304`, `keystone_uid=2500001`) — no root in containers |
| **Network Policies** | Standard K8s NetworkPolicy for inter-service communication |

### OSISM Security Posture

| Feature | Implementation |
|---|---|
| **TLS Everywhere** | `kolla_enable_tls_external: "yes"` enforced by default. SSL/TLS for RabbitMQ, MariaDB, HAProxy, Keystone endpoints |
| **Secrets Management** | Vault integration available; Netbox for secret storage |
| **Barbican** | Full Barbican deployment enabled |
| **Firewall** | Dedicated `firewall` role in ansible-collection-commons (iptables/nftables) |
| **Certificate Management** | `certificates` role with Debian/Red Hat family support. Let's Encrypt integration via HAProxy |
| **SSH Hardening** | Dedicated `sshd` service role with security configuration |
| **Audit Logging** | `auditd` role for kernel-level audit logging |
| **Kernel Hardening** | `sysctl` role, `limits` role, `kernel_modules` role |
| **Fail2ban** | `fail2ban` service role for intrusion detection |
| **ClamAV** | `clamav` service role for malware scanning |
| **Falco** | `falco` service role for runtime security monitoring |
| **Wazuh** | `wazuh_agent` service role for SIEM |
| **Lynis** | `lynis.yml` playbook for security auditing |
| **Trivy** | `trivy` role for container vulnerability scanning |
| **Ubuntu 22 CIS Benchmark** | `ubuntu22-cis.yml` playbook for CIS compliance |
| **OSQuery** | `osquery` service role for endpoint visibility |
| **Tobias Fischer** | `tobfisch` (UhuruTec) — contributor |
| **Rate Limiting** | |

---

## 6. Real-World Deployments & Adoption

### Adoption Signals

| Metric | **Yaook** | **OSISM** |
|---|---|---|
| **Stars (flagship)** | 26 (operator) | 18 (cloud-in-a-box) |
| **Forks (flagship)** | 26 (operator) | 9 (ansible-playbooks) |
| **Known Fork Owners** | — | OSISM GmbH (garloff), janhorstmann, B1 Systems (reqa), plechenko, fdobrovolny, egypcio, JuanPTM, Ferenc-, Lappihuan, cah-link |
| **GitLab Visibility** | Private (no issue/PR visibility) | Public (all repos visible) |
| **Open Issues** | 0 (or hidden) | 37 (python-osism), 0 (most repos) |

### Fork Analysis (OSISM)

Notable fork owners suggest real deployments:

| Fork Owner | Likely Affiliation | Forked Repo |
|---|---|---|
| **garloff** | SCS / Kurt Garloff (OSISM core contributor) | cloud-in-a-box |
| **janhorstmann** | OSISM contributor | metalbox |
| **chrisschwa** | — | metalbox |
| **plechenko** | — | cloud-in-a-box |
| **reqa** | Univention | ansible-playbooks |
| **egypcio** | FreeBSD/Tor contributor | defaults, cloud-in-a-box |
| **JuanPTM** | — | defaults, ansible-playbooks |
| **Lappihuan** | — | ansible-playbooks |
| **cah-link** | — | ansible-playbooks |

### Known Deployers

| Organization | Project | Evidence |
|---|---|---|
| **Schwarz Digital / STACKIT** | Yaook | Primary customer, multiple employees contributing |
| **Cloud&Heat Technologies** | Both | Core developer of Yaook; minor contributions to OSISM |
| **B1 Systems** | OSISM | Multiple employees contributing, SCS partner |
| **UhuruTec** | Both | Contributors to both projects |
| **SCS (Sovereign Cloud Stack)** | OSISM | OSISM is the reference implementation |
| **Univention** | OSISM | Minor contribution (reqa) |
| **SAP** | OSISM | Minor contribution (frosty-geek) |
| **Red Hat** | OSISM | Minor contribution (artificial-intelligence) |

---

## 7. Performance, Scale & Economics

### Yaook Resource Model

| Component | Scaling |
|---|---|
| **Nova Compute** | Runs as K8s workloads on worker nodes |
| **Keystone** | Single deployment in K8s (auto-scales via HPA) |
| **MariaDB/Galera** | StatefulSet in K8s, 3-replica cluster default |
| **RabbitMQ** | StatefulSet in K8s |
| **Cinder** | Multiple backends: RBD (Ceph), LVM, NFS — selected per CRD |
| **Compute Nodes** | Managed via `NovaComputeNode` CRD + `ConfigDaemonSet` (agent deployed via K8s) |
| **Bare Metal** | `InfraIronicDeployment` runs Ironic inside K8s |

**K8s Overhead:** Each OpenStack service runs as K8s pods, consuming ~10-20% more resources than bare-metal containers due to K8s API server overhead, etcd, and kube-proxy on each node.

### OSISM Resource Model

| Component | Scaling |
|---|---|
| **Manager Node** | Single VM/container running Flask + Celery + Netbox + MariaDB |
| **Control Nodes** | Bare-metal/VM with MariaDB, RabbitMQ, HAProxy |
| **Compute Nodes** | Bare-metal/VM with Nova compute, Neutron agents, Libvirt |
| **Network Nodes** | Bare-metal/VM with Neutron L3/DHCP agents, OVN, Neutron metadata |
| **Monitoring Nodes** | Bare-metal/VM with Prometheus, Grafana, Fluentd |
| **K3s Nodes** | Optional lightweight K8s (K3s) clusters on worker nodes |

**No K8s Overhead:** OpenStack services run directly on the OS, consuming all available resources for workloads.

### Minimum Deployment Sizes

| | **Yaook** | **OSISM** |
|---|---|---|
| **Minimum Nodes** | 3 K8s nodes (1 master + 2 workers) | 1 (cloud-in-a-box sandbox), 3+ (production) |
| **Manager Node** | N/A (uses K8s) | 1 VM/container |
| **Minimum RAM** | ~4GB per K8s worker + K8s overhead | ~8GB (manager), ~16GB (control) |
| **Edge/Single-Node** | Not supported | **cloud-in-a-box** sandbox/edge type |

---

## 8. Issue Tracker Health

| Metric | **Yaook** | **OSISM** |
|---|---|---|
| **Issue Tracker** | GitLab (mostly private) | GitHub (public) |
| **Open Issues** | 0 visible (likely private) | 37 (python-osism), 0 (most repos) |
| **Open MRs/PRs** | 0 visible (all private) | Public but low PR count |
| **Response Time** | Unknown (private) | Unknown (issues rarely used) |
| **Bug Reports** | IRC/Matrix channel | IRC/Matrix/docs |

**Observation:** Both projects have surprisingly few public issues, suggesting bugs are reported and triaged via chat channels rather than formal issue trackers. This is common for small teams but makes external health assessment difficult.

---

## 9. Roadmap & Technical Debt

### Yaook Roadmap Signals

- **Octavia support** is present in image repos but **no Octavia CRD** in the operator yet — this is a gap vs OSISM which has full Octavia
- **Designate** is present in image repos but **no Designate CRD** — another gap
- **Stand-alone Ironic** project exists but is separate from the operator — integration is in progress
- **Incubator projects** (SBOM generator, k8s-capi-provider, management-cluster, installation-guide) suggest active development on missing pieces
- **Meeting notes** (`meta/meetings/`) indicate regular planning meetings with iCal exports
- **Milestones** on GitLab group page (not publicly visible)

### OSISM Roadmap Signals

- **openstack-health-monitor** is effectively **deprecated** (last commit Nov 2024, "successor: scs-health-monitor")
- **rookify** (Ceph→Rook migration) is **stale** (last commit April 2025, "early development state")
- **openstack-resource-manager** is **stale** (last commit Dec 2025)
- Active development on: defaults, ansible-playbooks, python-osism, cloud-in-a-box, osism-kubernetes, container-images
- **Ansible 11.x + core 2.18** (cutting edge)
- **K3s 1.36** tracking (current)
- **Cilium 1.18** with BGP support
- **Valkey replacing Redis** in newer OpenStack releases

---

## 10. Backup & Recovery

| Feature | **Yaook** | **OSISM** |
|---|---|---|
| **MariaDB Backup** | Galera cluster handles replication | `enable_mariabackup: "yes"` with dedicated backup container |
| **Cinder Volume Backup** | `CinderBackup` CRD with configurable schedule, S3/RBD backends, max-degradation policy, backup-creator image | `enable_cinder_backup: "yes"` with Kolla cinder-backup |
| **Database Restore** | Galera SST (State Snapshot Transfer) | Mariabackup SST restore |
| **Config Backup** | K8s etcd handles state; CRDs are declarative | Netbox stores config; Kolla config directory |
| **Octavia Certificates** | Dedicated cert management | `copy-octavia-certificates.yml` playbook |

---

## 11. Dependency Graph & Coupling

### Yaook Dependencies

| Dependency | Purpose | Coupling Risk |
|---|---|---|
| **Kubernetes** | Platform (1.28+, 1.29+, 1.30+, 1.31+) | **High** — locked to K8s API |
| **CUE** | Config validation (57 schemas) | Medium — self-contained |
| **OpenStack Python SDKs** | Service management | **High** — pinned to specific versions (keystone==25.0.0, nova==32.1.0, etc.) |
| **kubernetes_asyncio** | K8s client library | Medium |
| **kiwisolver** | Constraint solver | Low |
| **Galera Cluster** | MariaDB HA | Low — templated by operator |
| **RabbitMQ** | Message queue | Low — templated by operator |

**Key risk:** Yaook pins exact OpenStack service versions in `operator/requirements.txt`. Upgrading requires coordinated operator + image updates.

### OSISM Dependencies

| Dependency | Purpose | Coupling Risk |
|---|---|---|
| **Kolla-Ansible** | OpenStack deployment | **High** — but Kolla is mature/stable upstream |
| **Ansible 11.x** | Configuration management | Medium — standard tool |
| **Python packages** | Manager (Celery, FastAPI, Flask) | Medium |
| **K3s** | Tenant Kubernetes | Low — optional |
| **Cilium** | CNI | Low — managed via Helm |
| **Netbox** | DCIM/IPAM | **Critical** — core dependency |
| **MariaDB** | Database for Manager + OpenStack | Critical |
| **Redis/Valkey** | Celery broker for Manager | Medium |

**Key risk:** Heavy dependency on Netbox as the single source of truth for infrastructure. If Netbox fails, the entire Manager is affected.

---

## 12. Community Governance

| Aspect | **Yaook** | **OSISM** |
|---|---|---|
| **License** | Apache 2.0 | Apache 2.0 |
| **CLA** | None | None |
| **CODEOWNERS** | None defined | None defined |
| **Merge Policy** | Likely requires 2+ approvals (private MRs) | Automated workflows (GitHub Actions: add-to-project) |
| **External Contributions** | Possible (7+ companies contributing) | Possible (12+ companies) |
| **Project Board** | Unknown (private milestones) | GitHub Projects (automated via Actions) |
| **Funding Model** | Customer-funded (Schwarz Digital) | SCS/B1 Systems funded + consulting |

---

## 13. Interoperability

### Can Yaook and OSISM coexist?

**Theoretically yes**, but with caveats:

| Scenario | Feasibility | Notes |
|---|---|---|
| **OSISM infra + Yaook workloads** | ✅ | OSISM deploys bare-metal OpenStack, Yaook could run as tenant K8s workloads |
| **OSISM K3s + Yaook operator** | ✅ | OSISM provisions K3s clusters, Yaook could run on them |
| **Shared Netbox** | ✅ | Both use Netbox; could share a single instance |
| **Migrate OSISM → Yaook** | ⚠️ | Would require re-provisioning all OpenStack services as K8s workloads. No migration tool exists |
| **Migrate Yaook → OSISM** | ⚠️ | Would require extracting services from K8s back to bare-metal containers. Very painful |
| **Shared bare-metal provisioning** | ❌ | Both use Ironic/Netbox but with incompatible provisioning workflows |

### OSISM → K8s (via Cilium BGP)

OSISM has a unique coexistence model:

```
OpenStack Control Plane (bare-metal via Kolla)
         |
         v
    Neutron / OVN / FRR
         |
         v
    Cilium BGP peering
         |
         v
    K3s Tenant Clusters (via osism-kubernetes)
```

This means OSISM can provide OpenStack AND Kubernetes from the same infrastructure, with BGP peering between Neutron and Cilium.

---

## 14. Community Channels

| Channel | **Yaook** | **OSISM** |
|---|---|---|
| **IRC** | **#yaook** on oftc.net (most active channel) | — |
| **Matrix** | `#yaook:matrix.org` (IRC bridge) | — |
| **Webchat** | OFTC Webchat for #yaook | — |
| **Mailing List** | **yaook.lists.alasca.cloud** (discussion) | — |
| **Announce List** | **announce.lists.alasca.cloud** (releases/security) | — |
| **Meeting Notes** | `meta/meetings/` (iCal/YAML) | — |
| **SovereignCloudStack** | Member of SCS project | **Reference implementation** of SCS |
| **Documentation** | mdBook install guide (incubator) | **docs.osism.tech** (comprehensive) |
| **Chat** | IRC/Matrix (active) | Unknown (no public channel visible) |

---

## Key Findings Summary

### Security Verdict

**OSISM is significantly more security-hardened** with 15+ security-focused Ansible roles (fail2ban, clamav, falco, wazuh, auditd, trivy, lynis, CIS benchmark, sshd hardening). Yaook relies on K8s-native security (RBAC, network policies, no-root containers) but lacks the broad security tooling stack.

### Upgrade Verdict

**Yaook has a more sophisticated upgrade mechanism** (`ReleaseAwareCustomResource` with single-release and multi-release upgrade strategies, automatic DB upgrade jobs). OSISM has release compatibility layers but no formal upgrade automation — it relies on Kolla's `kolla-ansible` upgrade process.

### Testing Verdict

**OSISM has better end-to-end testing** with Tempest validation, configuration validation (CUE), and a health monitor. Yaook has 112 test files (unit tests for statemachine/operator) but no visible integration tests.

### SCS Compliance

**OSISM is the SCS reference implementation.** Yaook is an SCS project member but OSISM is the official reference. OSISM's Cloud-in-a-Box is the standard deployment for SCS validation.

### Adoption Verdict

**OSISM has broader adoption** based on fork owners (including SCS core contributors like garloff). Yaook has more stars/forks on its operator repo but fewer public adopters visible.

### Interoperability

**OSISM's coexistence model (OpenStack + K3s via Cilium BGP) is unique and valuable.** Yaook's all-in-K8s approach is self-contained but creates vendor lock-in to Kubernetes.

---

*Generated: July 2025. Based on source code analysis of cloned repositories.*
