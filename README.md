# Red Team Atlas

Curated open-source scripts, command-line utilities and supporting references for authorized red teaming, penetration testing, bug bounty research and adversary emulation.

**66 resources** · Updated 22 December 2026 · [Changelog](CHANGELOG.md) · [Legacy Bug Bounty Hub guides](SUMMARY.md) · [DFIR Atlas](https://github.com/Worldsleaks/DFIR-Atlas)

Links point to original project repositories (or an explicitly identified official mirror). Licenses are summarized from repository metadata or license files; consult the upstream terms. Repository verification is not a safety, maintenance or execution guarantee. Use resources only within explicit authorization, documented scope and isolated labs where appropriate.

## Asset discovery & attack surface mapping

- [Amass](<https://github.com/owasp-amass/amass>) *(Apache-2.0)* — Asset discovery and attack surface mapping.
- [dnsx](<https://github.com/projectdiscovery/dnsx>) *(MIT)* — DNS resolution and validation for target inventories.
- [httprobe](<https://github.com/tomnomnom/httprobe>) *(MIT)* — Checks whether supplied domains expose HTTP(S) services.
- [httpx](<https://github.com/projectdiscovery/httpx>) *(MIT)* — HTTP service probing and metadata collection.
- [Katana](<https://github.com/projectdiscovery/katana>) *(MIT)* — Web crawler for discovering application endpoints in scope.
- [Subfinder](<https://github.com/projectdiscovery/subfinder>) *(MIT)* — Passive subdomain enumeration for scoped domains.
- [tlsx](<https://github.com/projectdiscovery/tlsx>) *(MIT)* — TLS metadata collection for scoped host inventories.

## Web applications & APIs

- [Arjun](<https://github.com/s0md3v/Arjun>) *(AGPL-3.0)* — HTTP parameter discovery for authorized application assessments.
- [dirsearch](<https://github.com/maurosoria/dirsearch>) *(GPL-2.0)* — Web content discovery for scoped applications.
- [ffuf](<https://github.com/ffuf/ffuf>) *(MIT)* — HTTP input and content discovery fuzzer for test environments.
- [Nuclei](<https://github.com/projectdiscovery/nuclei>) *(MIT)* — Template-driven security checks for scoped assets.
- [ZAP](<https://github.com/zaproxy/zaproxy>) *(Apache-2.0)* — Intercepting proxy and web application security testing framework.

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
- [csvkit](<https://github.com/wireservice/csvkit>) *(MIT)* — CSV inspection, conversion and analysis for assessment exports.
- [DefectDojo](<https://github.com/DefectDojo/django-DefectDojo>) *(BSD-3-Clause)* — Open-source vulnerability management and finding deduplication.
- [Dradis CE](<https://github.com/dradis/dradis-ce>) *(GPL-2.0)* — Collaborative security assessment reporting and evidence organization.
- [fd](<https://github.com/sharkdp/fd>) *(Apache-2.0)* — Fast local file discovery for organizing assessment evidence.
- [jq](<https://github.com/jqlang/jq>) *(MIT)* — Command-line JSON filtering and transformation for assessment data.
- [PwnDoc](<https://github.com/pwndoc/pwndoc>) *(MIT)* — Collaborative penetration test reporting.
- [ripgrep](<https://github.com/BurntSushi/ripgrep>) *(Unlicense)* — Fast local text search across authorized source code and evidence.
- [unfurl](<https://github.com/tomnomnom/unfurl>) *(MIT)* — Extracts URL components for organizing application testing inventories.
