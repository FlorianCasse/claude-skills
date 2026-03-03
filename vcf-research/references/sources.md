# VCF Research — Source Catalog

## Table of Contents
1. [Official Broadcom Documentation](#official-broadcom-documentation)
2. [Trusted Community Blogs](#trusted-community-blogs)
3. [VMware Official Blog](#vmware-official-blog)
4. [Search Query Templates](#search-query-templates)

---

## Official Broadcom Documentation

Base URL: `https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-0.html`

### Key Documentation Sections

| Section | URL Path (appended to base) | Covers |
|---|---|---|
| Release Notes | `/release-notes.html` | What's new, BOM, known issues, CVE fixes |
| Product Overview | `/vcf-overview.html` | Architecture, Fleet concept, capabilities |
| Design | `/design.html` | Design guide, decision trees, architectural options |
| Planning | `/planning.html` | Sizing, prerequisites, external services, BOM |
| Deploy / Converge / Upgrade | `/vcf-deploy-converge-upgrade.html` | Installation, brownfield converge, upgrade paths |
| VCF Operations (Fleet Mgmt) | `/vcf-operations.html` | Lifecycle, fleet management, binary downloads |
| VCF Admin (Identity, Certs) | `/vcf-admin.html` | SSO, Identity Broker, certificates, passwords |
| Infrastructure Operations | `/infrastructure-operations.html` | Monitoring, observability, log analytics, network ops |
| vSphere | `/vsphere.html` | vCenter, ESXi, DRS, HA, vMotion |
| vSAN | `/vsan.html` | vSAN ESA, stretched clusters, storage policies |
| NSX | `/advanced-network-management.html` | NSX networking, VPC, security, load balancing |
| VKS | (within vSphere/Kubernetes sections) | Supervisor, TKG, container workloads |
| VCF Automation | (separate section) | VCFA, organizations, self-service |
| VMware Live Recovery | (separate section) | DR, replication, vSAN Data Protection |

### Other Useful Broadcom Resources

- **Broadcom Compatibility Guide (BCG)**: `https://www.vmware.com/resources/compatibility/search.php`
- **Knowledge Base articles**: `https://kb.vmware.com/`
- **VCF API Reference**: `https://developer.broadcom.com/xapis/vmware-cloud-foundation-api/`

---

## Trusted Community Blogs

### Frank Denneman
- **URL**: `https://frankdenneman.nl`
- **Role**: Distinguished Engineer & Chief Technologist for AI at Broadcom (VCF Division)
- **Expertise**: AI infrastructure, GPU/vGPU placement, NUMA architecture, DRS resource management, vSphere host resources deep dive
- **VCF 9 focus**: Private AI Foundation with NVIDIA, vGPU modes, DRS GPU placement decisions, Assignable Hardware, NUMA-aware design
- **Search pattern**: `site:frankdenneman.nl [topic]`
- **Notable series**: "Architecting AI Infrastructure" (multi-part, covers vGPU profiles, placement policies, cluster capacity planning)

### Duncan Epping (Yellow-Bricks)
- **URL**: `https://www.yellow-bricks.com`
- **Role**: Chief Technologist & Distinguished Engineering Architect at Broadcom
- **Expertise**: vSAN deep dives, vSphere clustering, stretched clusters, data protection, storage architecture
- **VCF 9 focus**: vSAN 9 ESA global deduplication, vSAN stretched cluster improvements (Site Maintenance, Site Takeover), VCF Native S3 Object Storage, vSAN on FC, Cyber Recovery
- **Podcast**: "Unexplored Territory" — episodes with Pete Koehler (vSAN), William Lam (lab), Frank Denneman (AI/ML)
- **Search pattern**: `site:yellow-bricks.com [topic]`
- **Co-author**: vSAN Deep Dive book series, vSphere Clustering Deep Dive

### William Lam
- **URL**: `https://williamlam.com`
- **Role**: Distinguished Platform Engineering Architect at Broadcom (VCF Division)
- **Expertise**: VCF deployment automation, lab setup, PowerCLI/PowerShell scripting, nested environments, hardware compatibility for labs, VCF APIs, offline depot, VKS
- **VCF 9 focus**: Minimal VCF 9 lab setup (Minisforum MS-A2), hardware BOM for labs, VCF 9 installer, offline depot configuration, VCF Operations deployment automation, VCFA configuration, VKS setup
- **GitHub**: Automation scripts and lab tooling
- **Search pattern**: `site:williamlam.com VCF 9 [topic]` or `site:williamlam.com [topic]`
- **Key resource**: "Ultimate Lab Resource for VCF 9.0" — comprehensive bookmark page

---

## VMware Official Blog

- **URL**: `https://blogs.vmware.com/cloud-foundation/`
- **Covers**: Official announcements, feature spotlights, best practices from VMware product teams
- **Search pattern**: `site:blogs.vmware.com cloud-foundation [topic]`
- **Also check**: `https://core.vmware.com/blog` for technical deep-dives

---

## Search Query Templates

Use these templates with `web_search`. Replace `[TOPIC]` with the specific subject.

### Tier 1 — Official Documentation
```
techdocs.broadcom.com VCF 9 [TOPIC]
```

### Tier 2 — Trusted Blogs
```
site:frankdenneman.nl [TOPIC]
site:yellow-bricks.com [TOPIC]
site:williamlam.com [TOPIC]
```

### Tier 3 — VMware Blog
```
site:blogs.vmware.com cloud-foundation [TOPIC]
```

### Tier 4 — Broad Search (fallback)
```
VCF 9 [TOPIC] vmware broadcom 2025
```

### Tips for Effective Queries
- Keep queries to 3-5 words max for best results
- For vSAN topics, include "vSAN 9" or "vSAN ESA" specifically
- For NSX topics, include "NSX 9" or "NSX VPC"
- For VCFA, search for "VCF Automation" (not "vRA" or "Aria Automation")
- For migration topics, try both "converge" and "upgrade" as VCF 9 uses both terms
- For deprecated features, search for the feature name + "VCF 9 deprecated" or "replacement"
- William Lam often uses specific product names in his titles — searching for the exact component name works well
