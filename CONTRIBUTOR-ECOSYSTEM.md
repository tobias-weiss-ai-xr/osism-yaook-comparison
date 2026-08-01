# Contributor Ecosystem Analysis: Yaook vs OSISM

## Executive Summary

| Metric | **Yaook** | **OSISM** |
|---|---|---|
| **Core Contributors (top 10)** | 9 people (excluding bots) | 6 people (excluding bots) |
| **Total Unique Contributors** | ~95 (across all repos) | ~63 (across all repos) |
| **Bot/Automation Commits** | 542 (25.5%) | 5,431 (41.7%) |
| **Top Contributor** | Stefan Hoffmann (313 commits) | Christian Berendt (5,799 commits) |
| **Contributing Orgs** | 7 identified | 12+ identified |
| **Primary Company** | Cloud&Heat (811 commits, 38.2%) | B1 Systems / Christian Berendt (5,799 commits) |
| **Activity Status** | Active (daily commits, July 2026) | Active (daily commits, August 2026) |
| **stars (flagship repo)** | 26 (operator) | 18 (cloud-in-a-box) |
| **forks (flagship repo)** | 26 (operator) | 9 (ansible-playbooks) |

---

## 1. Yaook Contributors

### Top Contributors

| # | Contributor | Commits | Email / Affiliation |
|---|---|---|---|
| 1 | **Stefan Hoffmann** | 313 | stefan.hoffmann@**cloudandheat.com** |
| 2 | **Jonas Schäfer** | 282 | jonas.schaefer@**cloudandheat.com** |
| 3 | **Felix Huettner** | 210 | felix.huettner@mail.**schwarz** |
| 4 | **Patrick Bartels** | 58 | p.bartels@**syseleven.de** |
| 5 | **Robert Franzke** | 56 | robert.franzke@mail.**schwarz** |
| 6 | **Max Lamprecht** | 54 | max.lamprecht@digits.**schwarz** |
| 7 | **Jan Klippel** | 40 | jan.klippel@**uhurutec.com** |
| 8 | **Konrad Gube** | 37 | konrad.gube@**cloudandheat.com** |
| 9 | **Max Harmathy** | 30 | max.harmathy@**uhurutec.com** |
| 10 | **Sebastian Riese** | 26 | sebastian.riese@**cloudandheat.com** |

### Contributing Organizations (by commit volume)

| Organization | Commits | % of Total | Key Contributors |
|---|---|---|---|
| **Cloud&Heat** (cloudandheat.com) | 811 | **38.2%** | Hoffmann, Schäfer, Gube, Riese, Schüttig, Brandt, Morgenstern, Gräb, Fischer, Borchmann, Ruckel, Springer |
| **Schwarz Digital** (mail.schwarz, digits.schwarz) | 352 | **16.6%** | Huettner, Franzke, Lamprecht, Beisiegel, Moebius, Korezkij, Seiffert, Petry, Beglau, Heckmann |
| **STACKIT** (stackit.cloud) | 77 | **3.6%** | Korezkij, Dörheim, Pfleger, Haq, Hild |
| **UhuruTec** (uhurutec.com) | 66 | **3.1%** | Klippel, Harmathy, Schöchlin, Schrogl, Haag |
| **sysEleven** (syseleven.de) | 52 | **2.5%** | Bartels, Bensalah |
| **dnation** (dnation.cloud) | 11 | **0.5%** | Hros, Gubricky |
| **Independent / Other** | 190+ | **8.9%** | Kunkel, Anker, Gerber, etc. |
| **Renovate Bot** (yaook.cloud) | 542 | **25.5%** | Automated dependency updates |

### Commit Activity (Recent)

| Repo | Last Commit | Last Author |
|---|---|---|
| yaook/operator | 2026-07-31 | Stefan Hoffmann |
| yaook/meta | 2026-07-30 | Max Harmathy |
| yaook/images/cinder | 2026-07-20 | Stefan Hoffmann |
| yaook/metal-controller | 2026-07-29 | Samuel Kunkel |
| yaook/standalone-ironic | Active | Multiple |

### Contributor Profile

- **Deep technical expertise** — contributors write operator code, CUE schemas, Python statemachines, Kubernetes CRDs
- **Small, focused team** — core is ~5 people from Cloud&Heat
- **Customer-driven development** — Schwarz Digital (STACKIT) is the primary paying customer driving feature development
- **Multi-org collaboration** — 7+ companies contributing, showing broad industry adoption within German cloud ecosystem
- **Academic connections** — TUM alumni (alumni.tum.de)

---

## 2. OSISM Contributors

### Top Contributors

| # | Contributor (GitHub) | Commits | Company / Affiliation |
|---|---|---|---|
| 1 | **Christian Berendt** (berendt) | 5,799 | Independent / B1 Systems |
| 2 | **Ramona Beermann** (ra-beer) | 310 | — |
| 3 | **Kurt Garloff** (garloff) | 305 | SCS |
| 4 | **ideaship** | 235 | — |
| 5 | **Jan Horstmann** (janhorstmann) | 147 | — |
| 6 | **gndrmnn** | 132 | — |
| 7 | **Jens Harbott** (osfrickler) | 122 | OSISM GmbH |
| 8 | **Tobias Wolf** (NotTheEvilOne) | 98 | — |
| 9 | **lindenb1** | 59 | — |
| 10 | **sbstnnmnn** | 43 | — |

### Contributing Organizations (by commit volume)

| Organization | Key Contributors | Evidence |
|---|---|---|
| **Christian Berendt** (solo/contractor) | berendt (5,799 commits) | Dominant contributor, likely founding developer |
| **B1 Systems** (b1-systems.de) | Brüggemann (brueggemann), Waldt (yeoldegrove), Meißner (heptalium), Oakey (oakey-b1), Rabel (DavidRabel-b1), b1-lender | Major services company, SCS partner |
| **Cloud&Heat** (cloudandheat.com) | Hentsch (markus-hentsch), Morgenstern (martinmo) | Cross-project contributors (also in Yaook!) |
| **UhuruTec** (uhurutec.com) | Schöchlin (scoopex) | Cross-project contributor (also in Yaook!) |
| **SAP** | Ralf Heiringhoff (frosty-geek) | Enterprise contributor |
| **Red Hat** | Sven (artificial-intelligence) | Upstream contributor |
| **inovex** | Simon Hensel (sihensel) | IT services company |
| **Wavecon** | Mathias Fechner (matfechner) | Hosting company |
| **Univention** | Arvid Requate (reqa) | Identity management company |
| **PlusServer** | Christian Stelter (costelter) | Hosting company |
| **ScaleUp Technologies** | Freerk-Ole Zakfeld (fzakfeld) | — |

### Commit Activity (Recent)

| Repo | Last Push | Status |
|---|---|---|
| ansible-collection-services | 2026-08-01 | Active |
| osism-kubernetes | 2026-08-01 | Active |
| release | 2026-08-01 | Active |
| netbox-manager | 2026-08-01 | Active |
| ansible-playbooks | 2026-07-21 | Active |
| python-osism | 2026-08-01 | Active |
| cloud-in-a-box | 2026-07-30 | Active |
| container-images | 2026-07-30 | Active |
| rookify | 2025-04-25 | Stale (early development) |
| openstack-health-monitor | 2024-11-22 | Stale (being replaced by SCS monitor) |

### Bot/Automation Profile

| Bot | Commits | Purpose |
|---|---|---|
| renovate[bot] | 5,279 | Dependency updates |
| github-actions[bot] | 152 | CI automation |
| dependabot[bot] | 15 | Security updates |

---

## 3. Cross-Project Overlap

Contributors who appear in **both** Yaook and OSISM:

| Contributor | Yaook Affiliation | OSISM Affiliation | Domain |
|---|---|---|---|
| **Martin Morgenstern** (martinmo) | cloudandheat.com | cloudandheat.com | Direct company overlap |
| **Markus Hentsch** (markus-hentsch) | cloudandheat.com | cloudandheat.com | Direct company overlap |
| **Marc Schöchlin** (scoopex) | uhurutec.com | uhurutec.com | Direct company overlap |
| **Max Harmathy** (uhurutec) | uhurutec.com | — | Same company as OSISM contributor |

This is significant: **Cloud&Heat and UhuruTec** bridge both ecosystems, suggesting knowledge transfer between the projects.

---

## 4. Community Comparison

### Development Model

| Aspect | **Yaook** | **OSISM** |
|---|---|---|
| **Governance** | Appears company-driven (Cloud&Heat + Schwarz) | Appears individual-driven (Berendt is dominant) |
| **Bus Factor** | Medium (~5 core developers at Cloud&Heat) | **Low** (1 person = 44% of commits) |
| **Contributor Diversity** | 7+ companies | 12+ companies but 1 person dominant |
| **Corporate Backing** | Schwarz Digital (STACKIT) as primary customer | B1 Systems as primary partner, SCS ecosystem |
| **Upstream Integration** | Custom CUE validation adopted by OSISM | Uses Kolla-Ansible upstream, Zuul CI |
| **Bot Dependency** | 25.5% bot commits | **41.7%** bot commits (even higher!) |

### Open Source Health Indicators

| Indicator | **Yaook** | **OSISM** |
|---|---|---|
| **stars (flagship)** | 26 (operator) | 18 (cloud-in-a-box) |
| **forks (flagship)** | 26 (operator) | 9 (ansible-playbooks) |
| **Contributor Growth** | Stable (consistent core + customer devs) | Stable (slow growth beyond core) |
| **Commit Frequency** | Multiple daily | Multiple daily |
| **Issue/PR Activity** | GitLab-based (not public) | GitHub-based (public) |
| **Release Cadence** | Rolling (no formal releases) | Formal semantic versioning (v1.0 → v10.0) |
| **Documentation** | mdBook-based (incubator) | docs.osism.tech (comprehensive) |
| **Sovereign Cloud Stack** | SCS project member | SCS reference implementation |

### Risk Assessment

| Risk | **Yaook** | **OSISM** |
|---|---|---|
| **Single-person dependency** | Medium (Cloud&Heat core team) | **High** (Berendt = 44% of commits) |
| **Company risk** | Medium (Schwarz Digital dependency) | Low (diverse contractor base) |
| **Sustainability** | Good (customer-funded development) | Moderate (SCS/B1 Systems funded) |
| **Knowledge concentration** | High (CUE + operator expertise is niche) | Medium (Ansible is widely known) |
| **Recruitment pool** | Small (Kubernetes operators are niche) | Large (Ansible skills are common) |

---

## 5. Organizational Network

### Yaook Ecosystem

```
                    Schwarz Digital (STACKIT)
                    /         |         \
                   v          v          v
              Operator    Images      Metal Controller
                   \          |          /
                    v         v         v
                    Cloud&Heat Technologies (Core)
                   /    |    \          |
                  v     v     v         v
            Hoffmann  Schäfer  Gube    Riese
              Klippel  Harmathy  (UhuruTec)
              Bartels          (sysEleven)
              (Schwarz contractors)
```

### OSISM Ecosystem

```
                    Sovereign Cloud Stack (SCS)
                         |
            +------------+------------+
            |            |            |
            v            v            v
        B1 Systems    Berendt     Cloud&Heat
      (Brüggemann,  (5,799      (Hentsch,
       Waldt,       commits)    Morgenstern)
       Meißner)
            |
            +---> SCS Partners ---> Wavecon, PlusServer,
                  inovex, Univention
                  Red Hat, SAP
```

---

## 6. Key Findings

1. **Yaook is company-driven**, with Cloud&Heat as the engineering core and Schwarz Digital as the primary customer/investor. The project has depth in a small number of highly skilled contributors.

2. **OSISM is individual-driven**, with Christian Berendt as the overwhelming dominant contributor (44% of all commits). This is a significant bus factor risk, though the contributor base is broader.

3. **Both projects share contributors** through Cloud&Heat and UhuruTec, creating a cross-pollination channel that benefits both ecosystems (e.g., OSISM adopting Yaook's CUE validation).

4. **Yaook has higher stars/forks** on its flagship repo (operator), suggesting more organic interest despite fewer total contributors.

5. **OSISM has more contributing organizations** (12+ vs 7+), but the contributions are more evenly distributed among many small contributors rather than concentrated in a core team.

6. **Both are heavily bot-automated** — OSISM even more so (41.7% vs 25.5%), reflecting sophisticated dependency management via Renovate.

7. **The Sovereign Cloud Stack acts as the umbrella**, connecting both projects to a broader European cloud sovereignty initiative, which helps sustain development through government/enterprise funding.

---

*Generated: July 2025. Based on GitLab API (yaook) and GitHub API (osism) contributor data.*
