<div align="center">
  <img src="./assets/banner.svg" alt="Awesome Data Security and Compliance Banner" width="100%" />
</div>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Security-Compliance/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Data-Security-Compliance?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Data Security & Compliance

> **Curated List of Top SaaS Platforms & Open-Source GitHub Projects for Data Security Posture Management (DSPM), Cloud Security (CSPM), Continuous Compliance Automation (SOC 2, ISO 27001, GDPR, DPDP, HIPAA, PCI-DSS), Fine-Grained Data Access Control, PII Discovery & Zero-Trust Data Proxies.**

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Security & Compliance**. These tools continuously audit cloud and data warehouse configurations against regulatory frameworks (SOC 2, ISO 27001, HIPAA, PCI-DSS, GDPR, India's DPDP Act), discover and classify sensitive PII/PHI datasets, enforce attribute-based data masking and row-level access controls, and monitor database and AI prompt activity for exfiltration or policy violations.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Data Security & Compliance** market (spanning DSPM, enterprise data governance, and continuous compliance automation) is estimated at **$25B–$35B+ in 2026** and growing rapidly at >18% CAGR, driven by AI data governance, multi-cloud sprawl, and strict privacy regulations. The sector is **moderately fragmented** across specialized niches (e.g., GRC automation, PII discovery, ABAC data proxies), though it is steadily **consolidating** around major cloud and CNAPP platforms (such as Google's acquisition of Wiz and Varonis's acquisition of Cyral).

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Databricks Security and Compliance Center](https://databricks.com)** | Unified cloud security and compliance posture dashboard inside Databricks monitoring Unity Catalog governance, HIPAA/PCI-DSS/GDPR controls, customer-managed keys, and audit logs. | $0.10–$0.15/DBU (Jobs Light) / $0.22/DBU (SQL Classic) | Free Edition (forever, non-commercial, 2X-Small SQL warehouse, max 5 concurrent tasks); 14–28 day trial ($400 DBU credits, excludes cloud infra) | $62B+ valuation |
| **[Wiz](https://wiz.io)** | Cloud-Native Application Protection Platform (CNAPP) and Data Security Posture Management (DSPM) solution mapping toxic combinations of exposed data stores, identities, and vulnerabilities. | ~$12,000–$25,000+/yr (workload-based enterprise) | 14–30 day PoC trial (scoped cloud accounts, agentless scan) | $32B acquisition (Google) / $1B+ ARR |
| **[OneTrust](https://onetrust.com)** | Enterprise Trust Intelligence platform uniting privacy compliance automation, consent management, DSAR fulfillment, AI governance, and third-party risk management. | ~$10,000/yr (~$800+/mo per module) | No self-serve free trial (custom sales PoC only; free standalone cookie/CCPA tools) | $4.5B valuation / $500M+ ARR |
| **[Vanta](https://vanta.com)** | Automated trust management and continuous compliance platform streamlining SOC 2, ISO 27001, HIPAA, GDPR, and PCI-DSS evidence collection across cloud and data infrastructure. | ~$7,500–$14,000/yr (Essentials, 1–20 employees, 1 framework) | No self-serve free trial (sales-guided demo/trial only) | $4.15B valuation / ~$300M ARR |
| **[Drata](https://drata.com)** | Continuous security and compliance automation platform monitoring cloud databases, identity providers, and code repositories with automated audit readiness and risk management. | ~$7,500–$15,000/yr (Foundation, up to 50 employees, 1 framework) | No self-serve free trial (sales-guided demo only) | $2B valuation / $100M+ ARR |
| **[BigID](https://bigid.com)** | AI-augmented data intelligence platform specializing in automated PII/PHI sensitive data discovery, classification, DSPM risk scoring, and privacy regulation compliance. | ~$25,000/yr (Express) | No self-serve free trial (sales-guided PoC / risk assessment only) | $1B+ valuation / ~$100M–$108M ARR |
| **[Immuta](https://immuta.com)** | Cloud data security platform automating attribute-based access control (ABAC), dynamic data masking, and real-time query auditing across Snowflake, Databricks, BigQuery, and Redshift. | ~£800/user/yr (BI) to ~£8,000/user/yr (Policy Owner) | 7–30 day guided PoC sandbox (limited data sources & policy rules) | ~$266M raised (near-unicorn) |
| **[Privacera](https://privacera.com)** | Enterprise data governance and security platform (built on Apache Ranger) providing unified fine-grained access control, encryption, and dynamic PII masking across hybrid clouds. | ~$50,000+/yr (enterprise contract) | No self-serve free trial (custom sales PoC only) | ~$22M–$38.5M/yr revenue ($68M raised) |
| **[Nightfall AI](https://nightfall.ai)** | Cloud-native Data Loss Prevention (DLP) platform using machine learning detectors to discover, classify, and redact PII, API secrets, and PCI data across SaaS apps and LLM prompts. | ~$195/user/yr (Foundation) / ~$275/user/yr (Premier) | Free Developer API tier (3 GB/mo); 7-day enterprise trial (150 GB data-at-rest) | ~$25M–$35M ARR ($60.3M raised) |
| **[Cyral (Acquired by Varonis)](https://cyral.com)** | Cloud-native database activity monitoring (DAM) and stateless data proxy enforcing SSO authentication, dynamic row/column masking, and real-time query governance. | ~$50/identity/mo | Free trial available (identity- & scope-limited PoC) | ~$25M est. acquisition (Varonis parent) |

---

## 🛠️ Open-Source GitHub Projects

*(Sorted by GitHub Stars_Count descending)*

- **[Trivy](https://github.com/aquasecurity/trivy)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Comprehensive open-source security scanner for container images, Kubernetes manifests, IaC templates, and repositories for vulnerabilities, misconfigurations, and leaked secrets.

- **[Gitleaks](https://github.com/gitleaks/gitleaks)** [![GitHub_Stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers)  
  Fast, lightweight SAST tool for detecting hardcoded secrets like database passwords, API keys, and tokens in Git repositories.

- **[TruffleHog](https://github.com/trufflesecurity/trufflehog)** [![GitHub_Stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers)  
  High-precision secret scanner that finds, classifies, and verifies leaked credentials across Git repos, S3 buckets, Docker images, and CI/CD pipelines.

- **[Teleport](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Zero-trust identity-aware access proxy providing passwordless, audited access to databases, Kubernetes clusters, SSH servers, and internal web apps.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR and SIEM platform offering continuous compliance monitoring (PCI-DSS, GDPR, HIPAA, NIST), file integrity monitoring, and threat detection.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified metadata platform for data discovery, PII classification, data contracts, lineage, and ownership governance across modern data stacks.

- **[Prowler](https://github.com/prowler-cloud/prowler)** [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Leading open-source Cloud Security Posture Management (CSPM) tool auditing AWS, Azure, GCP, and Kubernetes against CIS, NIST, ISO 27001, PCI-DSS, HIPAA, SOC 2, and GDPR benchmarks.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible metadata platform for propagating PII sensitivity tags, governance policies, and end-to-end data lineage across enterprise data estates.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF-graduated general-purpose policy engine enabling declarative, policy-as-code authorization (`Rego`) across data APIs, Trino, Kubernetes, and microservices.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Context-aware open-source PII detection and anonymization SDK identifying, redacting, hashing, or masking sensitive entities across structured tables, free text, and images.

- **[Falco](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF-graduated cloud-native runtime security tool detecting anomalous activity, unauthorized data access, and container/host threats in real time.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Open-source secrets management, encryption-as-a-service, and dynamic database credential rotation platform (community-driven fork of Vault).

- **[Steampipe](https://github.com/turbot/steampipe)** [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Open-source SQL query engine and compliance-as-code platform auditing AWS, Azure, GCP, Kubernetes, Snowflake, and GitHub against 50+ regulatory benchmarks.

- **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub_Stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  High-performance, flexible authorization/permission engine inspired by Google Zanzibar for fine-grained Relationship-Based Access Control (ReBAC).

- **[Cloud Custodian](https://github.com/cloud-custodian/cloud-custodian)** [![GitHub_Stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers)  
  CNCF-incubating rules engine for cloud security and governance using declarative YAML policies to detect and auto-remediate unencrypted databases, public buckets, and compliance drift.

- **[CISO Assistant (Intuitem)](https://github.com/intuitem/ciso-assistant-community)** [![GitHub_Stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers)  
  Modern open-source Governance, Risk, and Compliance (GRC) platform (open-source Vanta/Drata alternative) managing ISO 27001, SOC 2, NIST CSF, GDPR, and DPDP audits.

- **[Cerbos](https://github.com/cerbos/cerbos)** [![GitHub_Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers)  
  Stateless, scalable open-source authorization layer for implementing Attribute-Based Access Control (ABAC) and Role-Based Access Control (RBAC) across data services.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open, multi-modal catalog for data and AI governing tabular datasets (Delta Lake, Apache Iceberg), unstructured volumes, and AI functions with unified access APIs.

- **[LLM Guard](https://github.com/protectai/llm-guard)** [![GitHub_Stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Open-source security toolkit for LLM interactions, providing PII anonymization, prompt injection detection, and data leakage prevention.

- **[OpenSCAP](https://github.com/OpenSCAP/openscap)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenSCAP/openscap?style=social&color=white)](https://github.com/OpenSCAP/openscap/stargazers)  
  Automated OS-level security baseline and compliance verification tool (CIS, STIG, PCI-DSS) for self-hosted database and infrastructure nodes.

- **[pgAudit](https://github.com/pgaudit/pgaudit)** [![GitHub_Stars](https://img.shields.io/github/stars/pgaudit/pgaudit?style=social&color=white)](https://github.com/pgaudit/pgaudit/stargazers)  
  PostgreSQL extension providing detailed session and object-level audit logging required by HIPAA, SOC 2, and financial regulations.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Industry-standard open-source data security framework providing tag-based access control, row-level filtering, dynamic column masking, and centralized audit logs across lakehouses.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Security-Compliance&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Security-Compliance&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Security & Compliance**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your security, compliance, and data engineering teams

<a href="https://github.com/sponsors/ishandutta2007">
  <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white" alt="Sponsor on GitHub" />
</a>
