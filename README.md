# Red Team Atlas

Curated open-source scripts, command-line utilities and supporting references for authorized red teaming, penetration testing, bug bounty research and adversary emulation.

**99 resources** · Updated 22 December 2026 · [Changelog](CHANGELOG.md) · [Legacy Bug Bounty Hub guides](SUMMARY.md) · [DFIR Atlas](https://github.com/Worldsleaks/DFIR-Atlas)

Links point to original project repositories (or an explicitly identified official mirror). Licenses are summarized from repository metadata or license files; consult the upstream terms. Repository verification is not a safety, maintenance or execution guarantee. Use resources only within explicit authorization, documented scope and isolated labs where appropriate. Bug bounty scope filters are aids, not authorization: verify current rules, exclusions and rate limits with the program owner.

## Asset discovery & attack surface mapping

- [Amass](<https://github.com/owasp-amass/amass>) *(Apache-2.0)* — Asset discovery and attack surface mapping.
- [asnmap](<https://github.com/projectdiscovery/asnmap>) *(MIT)* — Maps supplied ASNs, organizations, domains and IPs to network metadata; confirm ownership and scope independently.
- [dnsx](<https://github.com/projectdiscovery/dnsx>) *(MIT)* — DNS resolution and validation for target inventories.
- [Findomain](<https://github.com/Findomain/Findomain>) *(GPL-3.0)* — Cross-platform domain inventory from passive sources; certain sources require accounts.
- [gowitness](<https://github.com/sensepost/gowitness>) *(GPL-3.0)* — Captures website screenshots and metadata for authorized visual inventories.
- [hakrawler](<https://github.com/hakluke/hakrawler>) *(GPL-3.0)* — Small web crawler for authorized site mapping.
- [hakrevdns](<https://github.com/hakluke/hakrevdns>) *(MIT)* — Performs reverse DNS queries for supplied in-scope IP addresses.
- [httprobe](<https://github.com/tomnomnom/httprobe>) *(MIT)* — Checks whether supplied domains expose HTTP(S) services.
- [httpx](<https://github.com/projectdiscovery/httpx>) *(MIT)* — HTTP service probing and metadata collection.
- [Katana](<https://github.com/projectdiscovery/katana>) *(MIT)* — Web crawler for discovering application endpoints in scope.
- [puredns](<https://github.com/d3mondev/puredns>) *(GPL-3.0)* — Resolves supplied DNS names and filters wildcard or unreliable answers.
- [Subfinder](<https://github.com/projectdiscovery/subfinder>) *(MIT)* — Passive subdomain enumeration for scoped domains.
- [tlsx](<https://github.com/projectdiscovery/tlsx>) *(MIT)* — TLS metadata collection for scoped host inventories.

## Bug bounty scope & historical URL triage

- [gau](<https://github.com/lc/gau>) *(MIT)* — Collects known URLs from public archives and passive providers for scoped domains.
- [Hacker-Scoper](<https://github.com/ItsIgnacioPortal/Hacker-Scoper>) *(AGPL-3.0)* — Filters supplied domains and IPs against user-defined scope rules; confirm the program's current authoritative scope independently.
- [URLFinder](<https://github.com/projectdiscovery/urlfinder>) *(MIT)* — Passive URL discovery for scoped web assets.
- [uro](<https://github.com/s0md3v/uro>) *(Apache-2.0)* — Reduces noisy URL lists by identifying redundant path and parameter patterns.
- [waymore](<https://github.com/xnl-h4ck3r/waymore>) *(MIT)* — Collects historical URLs and archived responses for user-provided in-scope domains; some sources require accounts.

## Web applications & APIs

- [Arjun](<https://github.com/s0md3v/Arjun>) *(AGPL-3.0)* — HTTP parameter discovery for authorized application assessments.
- [dirsearch](<https://github.com/maurosoria/dirsearch>) *(GPL-2.0)* — Web content discovery for scoped applications.
- [ffuf](<https://github.com/ffuf/ffuf>) *(MIT)* — HTTP input and content discovery fuzzer for test environments.
- [Nuclei](<https://github.com/projectdiscovery/nuclei>) *(MIT)* — Template-driven security checks for scoped assets.
- [ZAP](<https://github.com/zaproxy/zaproxy>) *(Apache-2.0)* — Intercepting proxy and web application security testing framework.

## JavaScript & client-side review

- [Anastasis](<https://github.com/0xazanul/Anastasis>) *(MIT)* — Early-stage JavaScript and source-map analysis for authorized endpoint inventories; inspect and validate before use.
- [CSP Evaluator](<https://github.com/google/csp-evaluator>) *(Apache-2.0)* — Evaluates Content Security Policy definitions for common configuration weaknesses.
- [jsluice](<https://github.com/BishopFox/jsluice>) *(MIT)* — Local extraction of URLs and paths from JavaScript; last repository push May 2024.
- [subjs](<https://github.com/lc/subjs>) *(MIT)* — Extracts JavaScript resource URLs referenced by in-scope pages.
- [xnLinkFinder](<https://github.com/xnl-h4ck3r/xnLinkFinder>) *(MIT)* — Discovers referenced URLs and endpoints in authorized web content and local files.

## API & HTTP contract testing

- [curlconverter](<https://github.com/curlconverter/curlconverter>) *(MIT)* — Converts cURL requests into code for reproducible authorized test cases.
- [GraphQL Inspector](<https://github.com/graphql-hive/graphql-inspector>) *(MIT)* — Compares GraphQL schemas and validates documents against schema definitions.
- [InQL](<https://github.com/doyensec/inql>) *(Apache-2.0)* — Open-source Burp Suite extension for reviewing GraphQL schemas in authorized assessments.
- [jwt-cli](<https://github.com/mike-engel/jwt-cli>) *(MIT)* — Locally decodes and inspects JSON Web Tokens; use synthetic or explicitly authorized tokens.
- [Kiterunner](<https://github.com/assetnote/kiterunner>) *(AGPL-3.0)* — Schema-aware API content discovery for explicitly authorized test environments.
- [oasdiff](<https://github.com/oasdiff/oasdiff>) *(Apache-2.0)* — Compares OpenAPI descriptions and identifies API contract changes.
- [proxify](<https://github.com/projectdiscovery/proxify>) *(MIT)* — Captures HTTP proxy traffic for analysis in scoped assessments.
- [Schemathesis](<https://github.com/schemathesis/schemathesis>) *(MIT)* — Generates tests from OpenAPI and GraphQL schemas for controlled API validation.
- [Spectral](<https://github.com/stoplightio/spectral>) *(Apache-2.0)* — Lints OpenAPI and AsyncAPI documents using configurable rules.
- [WAFW00F](<https://github.com/EnableSecurity/wafw00f>) *(BSD-3-Clause)* — Identifies web application firewall technologies on authorized applications.
- [WhatWeb](<https://github.com/urbanadventurer/WhatWeb>) *(GPL-2.0)* — Identifies web technologies from HTTP observations for scoped inventory.
- [xh](<https://github.com/ducaale/xh>) *(MIT)* — Readable command-line HTTP client for reproducible requests and response inspection.

## Network, services & TLS

- [enum4linux-ng](<https://github.com/CiscoCXSecurity/enum4linux-ng>) *(GPL-3.0)* — SMB and Windows service configuration enumeration.
- [Naabu](<https://github.com/projectdiscovery/naabu>) *(MIT)* — Port discovery for explicitly scoped network assets.
- [sslscan](<https://github.com/rbsec/sslscan>) *(GPL-3.0)* — TLS protocol, cipher suite and certificate inspection.
- [testssl.sh](<https://github.com/drwetter/testssl.sh>) *(GPL-2.0)* — TLS configuration and certificate assessment.
- [tlsfuzzer](<https://github.com/tlsfuzzer/tlsfuzzer>) *(GPL-2.0)* — TLS implementation testing and protocol conformance checks in controlled environments.
- [Wireshark](<https://github.com/wireshark/wireshark>) *(GPL-2.0)* — Packet and protocol analysis; linked to the project's official GitHub mirror.

## Active Directory & identity

- [Adalanche](<https://github.com/lkarlslund/Adalanche>) *(AGPL-3.0)* — Directory relationship analysis and visualization for identity security reviews.
- [BloodHound CE](<https://github.com/SpecterOps/BloodHound>) *(Apache-2.0)* — Graph-based Active Directory and Entra ID relationship analysis for attack-path assessment.
- [Certipy](<https://github.com/ly4k/Certipy>) *(MIT)* — Active Directory Certificate Services configuration and security auditing in authorized environments.
- [ROADtools](<https://github.com/dirkjanm/ROADtools>) *(MIT)* — Entra ID data collection and directory analysis for authorized identity assessments.

## Cloud & IAM assessment

- [CloudFox](<https://github.com/BishopFox/cloudfox>) *(MIT)* — Cloud infrastructure situational awareness for authorized assessments.
- [Cloudsplaining](<https://github.com/salesforce/cloudsplaining>) *(BSD-3-Clause)* — AWS IAM policy review and least-privilege assessment.
- [CloudSploit](<https://github.com/aquasecurity/cloudsploit>) *(GPL-3.0)* — Cloud infrastructure configuration and security auditing.
- [Prowler](<https://github.com/prowler-cloud/prowler>) *(Apache-2.0)* — Cloud security posture and compliance assessment.
- [ScoutSuite](<https://github.com/nccgroup/ScoutSuite>) *(GPL-2.0)* — Multi-cloud security configuration auditing.

## Source code, secrets & dependencies

- [Bandit](<https://github.com/PyCQA/bandit>) *(Apache-2.0)* — Python static security analysis.
- [Checkov](<https://github.com/bridgecrewio/checkov>) *(Apache-2.0)* — Infrastructure-as-code configuration scanning.
- [Gitleaks](<https://github.com/gitleaks/gitleaks>) *(MIT)* — Detection of accidentally committed secrets in repositories.
- [gosec](<https://github.com/securego/gosec>) *(Apache-2.0)* — Static security checks for Go source code.
- [Grype](<https://github.com/anchore/grype>) *(Apache-2.0)* — Vulnerability scanning for container images and filesystems.
- [OpenSSF Scorecard](<https://github.com/ossf/scorecard>) *(Apache-2.0)* — Automated security-practice assessment for open-source projects.
- [OSV-Scanner](<https://github.com/google/osv-scanner>) *(Apache-2.0)* — Software dependency vulnerability scanning with OSV data.
- [OWASP dep-scan](<https://github.com/owasp-dep-scan/dep-scan>) *(MIT)* — Software composition and vulnerability analysis.
- [Semgrep CE](<https://github.com/semgrep/semgrep>) *(LGPL-2.1)* — Static application security analysis and code pattern matching.
- [Syft](<https://github.com/anchore/syft>) *(Apache-2.0)* — Software bill of materials generation.
- [Trivy](<https://github.com/aquasecurity/trivy>) *(Apache-2.0)* — Vulnerability, secret and configuration scanning for repositories and container images.
- [TruffleHog](<https://github.com/trufflesecurity/trufflehog>) *(AGPL-3.0)* — Detects exposed secrets in authorized code and data sources.

## Mobile application assessment

- [Apktool](<https://github.com/iBotPeaches/Apktool>) *(Apache-2.0)* — Android package resource decoding and inspection.
- [JADX](<https://github.com/skylot/jadx>) *(Apache-2.0)* — DEX and Android application decompilation for authorized review.
- [MobSF](<https://github.com/MobSF/Mobile-Security-Framework-MobSF>) *(GPL-3.0)* — Mobile application security assessment in controlled environments.

## Containers & Kubernetes

- [Docker Bench for Security](<https://github.com/docker/docker-bench-security>) *(Apache-2.0)* — Docker host configuration assessment against benchmark recommendations.
- [kind](<https://github.com/kubernetes-sigs/kind>) *(Apache-2.0)* — Local Kubernetes environments for reproducible security testing.
- [kube-bench](<https://github.com/aquasecurity/kube-bench>) *(Apache-2.0)* — Kubernetes configuration checks against CIS benchmarks.
- [Kubescape](<https://github.com/kubescape/kubescape>) *(Apache-2.0)* — Kubernetes security posture and workload configuration assessment.

## Adversary emulation & isolated labs

- [Apache CALDERA](<https://github.com/apache/caldera>) *(Apache-2.0)* — Adversary-emulation framework for controlled security validation in approved lab environments.
- [Atomic Red Team](<https://github.com/redcanaryco/atomic-red-team>) *(MIT)* — Small ATT&CK-mapped tests for authorized detection validation.
- [DVWA](<https://github.com/digininja/DVWA>) *(GPL-3.0)* — Deliberately vulnerable PHP/MySQL application for local practice.
- [GOAD](<https://github.com/Orange-Cyberdefense/GOAD>) *(GPL-3.0)* — Intentionally vulnerable Active Directory environment for controlled training.
- [OWASP crAPI](<https://github.com/OWASP/crAPI>) *(Apache-2.0)* — Intentionally vulnerable API application for lab-based testing.
- [OWASP Juice Shop](<https://github.com/juice-shop/juice-shop>) *(MIT)* — Deliberately vulnerable web application for isolated training.
- [WebGoat](<https://github.com/WebGoat/WebGoat>) *(GPL-2.0-or-later)* — Interactive vulnerable application lessons for web security.

## Methodology & assessment references

- [MITRE ATT&CK STIX data](<https://github.com/mitre-attack/attack-stix-data>) *(MITRE ATT&CK data license)* — Machine-readable ATT&CK knowledge base for mapping test coverage.
- [OWASP API Security Project](<https://github.com/OWASP/API-Security>) *(CC-BY-SA-4.0)* — OWASP API Security project resources and risk taxonomy.
- [OWASP ASVS](<https://github.com/OWASP/ASVS>) *(CC-BY-SA-4.0)* — Application Security Verification Standard for defining assessment criteria.
- [OWASP WSTG](<https://github.com/OWASP/wstg>) *(CC-BY-SA-4.0)* — OWASP web security testing methodology and test catalog.

## Reporting & workflow utilities

- [anew](<https://github.com/tomnomnom/anew>) *(MIT)* — Appends unique lines to a file, keeping assessment inventories deduplicated.
- [asciinema](<https://github.com/asciinema/asciinema>) *(GPL-3.0)* — Records terminal sessions as local text events for reproducible notes; remove secrets before sharing.
- [csvkit](<https://github.com/wireservice/csvkit>) *(MIT)* — CSV inspection, conversion and analysis for assessment exports.
- [DefectDojo](<https://github.com/DefectDojo/django-DefectDojo>) *(BSD-3-Clause)* — Open-source vulnerability management and finding deduplication.
- [Dradis CE](<https://github.com/dradis/dradis-ce>) *(GPL-2.0)* — Collaborative security assessment reporting and evidence organization.
- [fd](<https://github.com/sharkdp/fd>) *(Apache-2.0)* — Fast local file discovery for organizing assessment evidence.
- [gron](<https://github.com/tomnomnom/gron>) *(MIT)* — Converts JSON to discrete, searchable assignments for local inspection of exports.
- [jd](<https://github.com/josephburnett/jd>) *(MIT)* — Structural JSON and YAML diff for comparing captured API responses.
- [jid](<https://github.com/simeji/jid>) *(MIT)* — Interactive local JSON exploration for inspecting response exports.
- [jq](<https://github.com/jqlang/jq>) *(MIT)* — Command-line JSON filtering and transformation for assessment data.
- [PwnDoc](<https://github.com/pwndoc/pwndoc>) *(MIT)* — Collaborative penetration test reporting.
- [ripgrep](<https://github.com/BurntSushi/ripgrep>) *(Unlicense)* — Fast local text search across authorized source code and evidence.
- [unfurl](<https://github.com/tomnomnom/unfurl>) *(MIT)* — Extracts URL components for organizing application testing inventories.
- [yq](<https://github.com/mikefarah/yq>) *(MIT)* — Query and transform structured YAML and JSON assessment data locally.
