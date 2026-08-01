# OSISM vs Yaook — In-Depth Comparison

Both are European OpenStack distributions targeting the [Sovereign Cloud Stack (SCS)](https://www.sovereigncloudstack.org), but they take fundamentally different architectural approaches to deploying and managing OpenStack.

| | [**Yaook**](https://gitlab.com/yaook) | [**OSISM**](https://github.com/osism) |
|---|---|---|
| **Website** | [yaook.cloud](https://yaook.cloud) | [osism.tech](https://osism.tech) |
| **Source** | [gitlab.com/yaook](https://gitlab.com/yaook) | [github.com/osism](https://github.com/osism) |
| **License** | Apache 2.0 | Apache 2.0 |
| **Mirrors** | `yaook-*` repos (this account) | Forked repos (this account) |

---

> **Full comparison tables and contributor ecosystem analysis are in [`CONTRIBUTOR-ECOSYSTEM.md`](./CONTRIBUTOR-ECOSYSTEM.md).**

This repository contains an in-depth comparison of [Yaook](https://gitlab.com/yaook) and [OSISM](https://github.com/osism), two European OpenStack distributions targeting the Sovereign Cloud Stack (SCS).

The complete analysis covers:

1. **Core Philosophy** — K8s-native operators vs Ansible-driven deployment
2. **Architecture** — Operator pattern vs Manager + Kolla-Ansible
3. **OpenStack Services** — 26 services compared (12 Yaook vs 25 OSISM)
4. **Version Support** — Zed through 2025.2
5. **Infrastructure** — Ceph, databases, message queues
6. **Bare Metal** — Metal controller vs Metalbox + Ironic
7. **Kubernetes** — K8s as platform vs K8s as companion
8. **Config Validation** — CUE-based (cross-pollination!)
9. **Container Strategy** — Custom Dockerfiles vs Kolla upstream
10. **Monitoring** — K8s native vs 15+ tooling options
11. **Networking** — OVS/OVN/BGP comparison
12. **Operational Tools** — kubectl vs Manager Web UI + CLI
13. **CI/CD** — GitLab CI vs Zuul + Renovate
14. **Documentation** — mdBook vs docs.osism.tech
15. **Codebase Metrics** — 74 vs 72 repos, language breakdown
16. **Summary** — When to choose which
17. **Contributor Ecosystem** — Full analysis with org affiliations, commit patterns, cross-project overlap

## Quick Summary

| Dimension | **Yaook** | **OSISM** |
|---|---|---|
| Paradigm | OpenStack IN Kubernetes | OpenStack ALONGSIDE Kubernetes |
| Service Coverage | ~12 core services | ~25 services |
| Operational Tooling | kubectl + yaookctl | Web UI + Manager CLI + 8 managers |
| Monitoring | K8s standard stack | 15+ tools (Prometheus, Zabbix, Falco, Wazuh...) |
| Bare Metal | Metal Controller + Netbox | Metalbox (air-gapped) + Ceph + SONIC |
| Release Process | Rolling (date-based) | Semantic versioning (v1.0 → v10.0) |
| Validation | **CUE** (57 schemas) | **CUE** (adopted from Yaook!) |

### Choose **Yaook** if you want K8s-native OpenStack with declarative CRD management.

### Choose **OSISM** if you want maximum service breadth, bare-metal depth, and a full operational suite.

---

## Related Repositories

### Yaook Mirrors (74 repos)
- Top-level: `yaook-operator`, `yaook-meta`, `yaook-metal-controller`, `yaook-yaookctl`, etc.
- Images: `yaook-images-*` (51 repos)
- Bare Metal: `yaook-bare-metal-*` (4 repos)
- Incubator: `yaook-incubator-*` (7 repos)

### OSISM Forks (72 repos)
- Core: `ansible-playbooks`, `defaults`, `python-osism`, `container-images`
- Managers: `openstack-image-manager`, `openstack-resource-manager`, `netbox-manager`, etc.
- Infrastructure: `metalbox`, `rookify`, `osism-kubernetes`, `terraform-base`
- Release: `release` (semantic versioning, SBOMs)

---

*Generated: July 2025*

## Additional Analysis

- **[DEEP-INVESTIGATION.md](./DEEP-INVESTIGATION.md)** — Security, upgrades, testing, SCS compliance, adoption, performance, governance, interoperability, and more (14 areas)
- **[DEEP-INVESTIGATION-PT2.md](./DEEP-INVESTIGATION-PT2.md)** — Granular source-code analysis: SCS standards, testing infrastructure, K8s resource consumption, K3s tenant clusters, security deep dive, upgrade mechanisms, multi-region/DR, SBOM pipeline, Manager CLI architecture, custom patches, edge computing, TLS/crypto, identity federation, OS/runtime support, fork activity, CI/CD details, and comprehensive summary matrix (20 sections)
