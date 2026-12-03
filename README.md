# Awesome-Attack-Surface-Security-Center

# Awesome Attack Surface & Security Center [![Awesome](https://awesome.re)](https://awesome.re)

Top Attack Surface Security Center (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source attack surface management (EASM / CAASM) & security center software, automated asset discovery & subdomain enumeration suites, vulnerability & exposure scanners (Tenable / Rapid7 alternatives), Cloud Security Posture Management (Wiz / Prisma Cloud / Defender alternatives), network & port reconnaissance engines, and commercial SaaS attack surface platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [External Attack Surface Management (EASM) & Asset Discovery Suites](#external-attack-surface-management-easm--asset-discovery-suites)
  - [Subdomain Enumeration, DNS Reconnaissance & Web Probing](#subdomain-enumeration-dns-reconnaissance--web-probing)
  - [Vulnerability & Exposure Scanners (Tenable / Rapid7 Alternatives)](#vulnerability--exposure-scanners-tenable--rapid7-alternatives)
  - [Cloud Security Posture Management (CSPM) & Cloud Attack Surface (Wiz / Prisma Cloud Alternatives)](#cloud-security-posture-management-cspm--cloud-attack-surface-wiz--prisma-cloud-alternatives)
  - [Cyber Asset Attack Surface Management (CAASM), CMDB & Exposure Consoles](#cyber-asset-attack-surface-management-caasm-cmdb--exposure-consoles)
  - [Network Scanning, Fingerprinting & OSINT Threat Intelligence](#network-scanning-fingerprinting--osint-threat-intelligence)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### External Attack Surface Management (EASM) & Asset Discovery Suites

* [OWASP Amass](https://owasp.org) - Industry-standard open-source in-depth attack surface mapping and external asset discovery engine performing DNS enumeration, ASN mapping, and network graph visualization. ([Source Code](https://github.com))
* [reNgine](https://rengine.wiki) - Automated, configurable open-source reconnaissance and external attack surface management web framework chaining subdomain discovery, port scanning, and vulnerability checks. ([Source Code](https://github.com))
* [Sn1per (Community Edition)](https://github.com) - Automated attack surface management and penetration testing framework combining recon, port scanning, and vulnerability discovery.
* [ReconFTW](https://github.com) - Automated open-source bash/Python recon framework that orchestrates 30+ security tools to map external attack surfaces comprehensively.
* [SpiderFoot](https://spiderfoot.net) - Open-source OSINT and attack surface intelligence automation tool integrating 200+ data sources for domains, IPs, leaks, and threat feeds. ([Source Code](https://github.com))
* [ASM (Attack Surface Management by ProjectDiscovery / Shrewdeye)](https://github.com) - Community-driven open-source attack surface monitoring pipelines built around ProjectDiscovery's modular CLI ecosystem.

### Subdomain Enumeration, DNS Reconnaissance & Web Probing

* [Subfinder (ProjectDiscovery)](https://projectdiscovery.io) - Fast, passive subdomain discovery tool returning valid subdomains using dozens of passive online intelligence sources. ([Source Code](https://github.com))
* [httpx (ProjectDiscovery)](https://projectdiscovery.io) - Fast and multi-purpose HTTP toolkit allowing security teams to probe live web assets, tech stacks, TLS certificates, and status codes at scale. ([Source Code](https://github.com))
* [Katana (ProjectDiscovery)](https://projectdiscovery.io) - Next-generation open-source crawling and spidering framework for mapping web application endpoints, JS files, and forms. ([Source Code](https://github.com))
* [dnsx (ProjectDiscovery)](https://projectdiscovery.io) - Fast and multi-purpose DNS toolkit designed for running bulk DNS queries, wildcard filtering, and DNS record enumeration. ([Source Code](https://github.com))
* [Assetfinder](https://github.com) - Lightweight open-source Go utility for quickly finding domains and subdomains potentially related to a given organization.

### Vulnerability & Exposure Scanners (Tenable / Rapid7 Alternatives)

* [Nuclei (ProjectDiscovery)](https://projectdiscovery.io) - Fast, customizable open-source vulnerability scanner powered by YAML templates for detecting exposed panels, CVEs, misconfigurations, and cloud leaks across attack surfaces. ([Source Code](https://github.com))
* [OpenVAS (Greenbone Community Edition)](https://openvas.org) - Full-featured open-source network and infrastructure vulnerability scanner (Tenable Nessus / Rapid7 InsightVM alternative) backed by daily CVE feeds. ([Source Code](https://github.com))
* [Tsunami Security Scanner (Google)](https://github.com) - Extensible open-source general-purpose network security scanner engineered by Google for high-confidence vulnerability detection across large networks.
* [Trivy (Aqua Security)](https://trivy.dev) - Comprehensive open-source security scanner for container images, Kubernetes clusters, Git repositories, SBOMs, and cloud IaC misconfigurations. ([Source Code](https://github.com))

### Cloud Security Posture Management (CSPM) & Cloud Attack Surface (Wiz / Prisma Cloud Alternatives)

* [Prowler](https://prowler.com) - Leading open-source Cloud Security Posture Management (CSPM) platform performing hundreds of security assessments, exposure checks, and compliance audits across AWS, Azure, GCP, and Kubernetes. ([Source Code](https://github.com))
* [CloudSploit (Aqua Security)](https://github.com) - Open-source cloud security configuration monitoring engine scanning AWS, Azure, GCP, Oracle Cloud, and GitHub accounts for exposed buckets and IAM risks.
* [CloudMapper](https://github.com) - Open-source tool developed by Duo Security for analyzing AWS environments, auditing security posture, and generating interactive network topology diagrams.
* [Kubescape (ARMO)](https://kubescape.io) - CNCF open-source Kubernetes security platform offering multi-cloud KSPM, RBAC attack-path visualization, and image vulnerability scanning. ([Source Code](https://github.com))
* [Steampipe & Powerpipe](https://powerpipe.io) - Open-source security and compliance dashboarding engines using SQL to query and audit AWS, GCP, Azure, Cloudflare, and GitHub attack surfaces in real time. ([Source Code](https://github.com))

### Cyber Asset Attack Surface Management (CAASM), CMDB & Exposure Consoles

* [OWASP DefectDojo](https://defectdojo.org) - Leading open-source Application Security Posture Management (ASPM) and vulnerability orchestration console aggregating findings across attack surface and code scanners. ([Source Code](https://github.com))
* [Wazuh](https://wazuh.com) - Unified open-source XDR and SIEM platform providing continuous asset inventory, vulnerability detection, file integrity monitoring, and endpoint posture assessment. ([Source Code](https://github.com))
* [NetBox](https://netboxlabs.com) - Premier open-source IP Address Management (IPAM) and Data Center Infrastructure Management (DCIM) source-of-truth for internal network assets. ([Source Code](https://github.com))
* [Cartography (Lyft / CNCF)](https://github.com) - Open-source Python tool that consolidates infrastructure assets and their relationships into a Neo4j graph database for attack-path analysis.

### Network Scanning, Fingerprinting & OSINT Threat Intelligence

* [Nmap](https://nmap.org) - Industry-standard open-source utility for network discovery, port scanning, OS fingerprinting, and security auditing. ([Source Code](https://github.com))
* [Naabu (ProjectDiscovery)](https://projectdiscovery.io) - Fast port scanner written in Go designed to enumerate valid ports on hosts quickly and reliably with SYN/CONNECT scans. ([Source Code](https://github.com))
* [Masscan](https://github.com) - Ultra-fast TCP port scanner capable of scanning large IP ranges asynchronously at millions of packets per second.
* [Wappalyzer / Webanalyze](https://github.com) - Open-source technology profiler for fingerprinting web frameworks, CMSs, CDNs, and server software across external assets.

---

## SaaS / Hosted Platforms

* [Cloudflare Security Center](https://cloudflare.com) - Integrated attack surface management and security insights dashboard identifying exposed infrastructure, shadow IT, SSL/TLS risks, and vulnerable DNS records.
* [Wiz](https://wiz.io) - Cloud-Native Application Protection Platform (CNAPP) providing agentless cloud attack surface visibility, toxic-combination attack-path analysis, CSPM, and CWPP.
* [CrowdStrike Falcon Surface & Falcon Exposure Management](https://crowdstrike.com) - AI-native external attack surface management (EASM) and XDR platform continuously discovering internet-facing assets, exposures, and endpoint risks.
* [UpGuard (BreachSight & VendorRisk)](https://upguard.com) - Attack surface management and third-party vendor risk platform providing continuous external security ratings, data leak detection, and posture monitoring.
