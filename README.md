# OSISM vs Yaook — In-Depth Comparison

Both are European OpenStack distributions targeting the [Sovereign Cloud Stack (SCS)](https://www.sovereigncloudstack.org), but they take fundamentally different architectural approaches to deploying and managing OpenStack.

| | [**Yaook**](https://gitlab.com/yaook) | [**OSISM**](https://github.com/osism) |
|---|---|---|
| **Website** | [yaook.cloud](https://yaook.cloud) | [osism.tech](https://osism.tech) |
| **Source** | [gitlab.com/yaook](https://gitlab.com/yaook) | [github.com/osism](https://github.com/osism) |
| **License** | Apache 2.0 | Apache 2.0 |
| **Mirrors/Forks** | `yaook-*` repos (this account) | Forked repos (this account) |

---

## Quick Summary

| Dimension | **Yaook** | **OSISM** |
|---|---|---|
| Paradigm | OpenStack **IN** Kubernetes | OpenStack **ALONGSIDE** Kubernetes |
| Service Coverage | ~12 core services (CRDs) | ~25 services (Ansible-driven) |
| Operational Tooling | `kubectl` + `yaookctl` | Web UI + Manager CLI (38 commands) |
| Monitoring | K8s standard stack | 15+ tools (Prometheus, Zabbix, Falco, Wazuh…) |
| Bare Metal | Metal Controller + Netbox | Metalbox (air-gapped) + Ironic + SONIC |
| Release Process | Rolling (date-based) | Ad-hoc (no formal releases) |
| Config Validation | **CUE** (38 schemas) | **CUE** (adopted from Yaook!) |
| Testing | 112 unit test files | 27 validators + Tempest + stress |
| Security | K8s RBAC + cert-manager | 15+ security roles (fail2ban, falco, wazuh…) |

### Choose **Yaook** if you want K8s-native OpenStack with declarative CRD management and automated upgrades.

### Choose **OSISM** if you want maximum service breadth, security hardening, and a full operational suite.

---

## Repository Contents

| File | Description |
|---|---|
| [`CONTRIBUTOR-ECOSYSTEM.md`](./CONTRIBUTOR-ECOSYSTEM.md) | Contributor analysis: 95 Yaook vs 63 OSISM contributors, org affiliations, cross-project overlap, bus factor assessment |
| [`DEEP-INVESTIGATION.md`](./DEEP-INVESTIGATION.md) | Security, upgrades, testing, SCS compliance, adoption, performance, governance, interoperability (14 areas) |
| [`DEEP-INVESTIGATION-PT2.md`](./DEEP-INVESTIGATION-PT2.md) | Granular source-code analysis: SCS standards, testing infrastructure, K8s resources, K3s tenants, SBOM pipeline, Manager CLI, TLS/crypto, edge computing, summary matrix (20 sections) |

---

## Related Repositories

### Yaook Mirrors (74 repos)
- **Top-level**: `yaook-operator`, `yaook-meta`, `yaook-metal-controller`, `yaook-yaookctl`
- **Images**: `yaook-images-*` (51 repos)
- **Bare Metal**: `yaook-bare-metal-*` (4 repos)
- **Incubator**: `yaook-incubator-*` (7 repos)

### OSISM Forks (72 repos)
- **Core**: `ansible-playbooks`, `defaults`, `python-osism`, `container-images`
- **Managers**: `openstack-image-manager`, `openstack-resource-manager`, `netbox-manager`
- **Infrastructure**: `metalbox`, `rookify`, `osism-kubernetes`, `terraform-base`
- **Release**: `release` (version tracking, SBOMs)

---

*Generated: July 2025. Based on source-code analysis of cloned repositories.*
