# Awesome-Data-Security-Compliance

## Top Data Security & Compliance Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Cloud & Data Security Posture Management (DSPM/CSPM), Continuous Compliance Automation (SOC 2 / ISO 27001 / GDPR / DPDP / HIPAA), Fine-Grained Data Access Control, PII Discovery & Zero-Trust Data Proxies*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Security & Compliance**. These tools continuously audit cloud and data warehouse configurations against regulatory frameworks (SOC 2, ISO 27001, HIPAA, PCI-DSS, GDPR, India's DPDP Act), discover and classify sensitive PII/PHI datasets, enforce attribute-based data masking and row-level access controls, and monitor database and AI prompt activity for exfiltration or policy violations.



**Examples** include Databricks Security and Compliance Center, Vanta, Drata, Immuta, Privacera, Wiz, BigID, OneTrust, Cyral, and Nightfall AI (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for Cloud & Data Security Posture Management (`Prowler`, `Cloud Custodian`, `Steampipe / Powerpipe`, `OpenSCAP`), open-source GRC & continuous compliance platforms (`CISO Assistant`, `Eramba`), fine-grained data authorization & lakehouse governance (`Apache Ranger`, `Open Policy Agent (OPA)`, `Unity Catalog OSS`, `OpenFGA`), and PII discovery, DLP & zero-trust database proxies (`Microsoft Presidio`, `LLM Guard`, `Teleport`, `OpenBao`) — ideal for security architects, compliance engineers, DPOs, and data platform teams building sovereign security and compliance stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[Prowler](https://github.com)**  

  Leading open-source Cloud Security Posture Management (CSPM) tool auditing AWS, Azure, GCP, and Kubernetes against CIS, NIST, ISO 27001, PCI-DSS, HIPAA, SOC 2, and GDPR benchmarks.



- **[CISO Assistant (Intuitem)](https://github.com)**  

  Modern open-source Governance, Risk, and Compliance (GRC) platform (open-source Vanta/Drata compliance hub) managing ISO 27001, SOC 2, NIST CSF, GDPR, and DPDP audits.



- **[Cloud Custodian](https://github.com)**  

  CNCF-incubating rules engine for cloud security and governance using declarative YAML policies to detect and auto-remediate unencrypted databases, public buckets, and compliance drift.



- **[Steampipe & Powerpipe (Turbot)](https://github.com)**  

  Open-source compliance-as-code dashboards and SQL query engine auditing AWS, Azure, GCP, Kubernetes, Snowflake, and GitHub against 50+ regulatory compliance benchmarks.



- **[Apache Ranger](https://github.com)**  

  Industry-standard open-source data security framework providing tag-based access control, row-level filtering, dynamic column masking, and centralized audit logs across lakehouses.



- **[Open Policy Agent (OPA)](https://github.com)**  

  CNCF-graduated general-purpose policy engine enabling declarative, policy-as-code authorization (`Rego`) across data APIs, Trino, Kubernetes, and microservices.



- **[Microsoft Presidio](https://github.com)**  

  Context-aware open-source PII detection and anonymization SDK identifying, redacting, hashing, or masking sensitive entities across structured tables, free text, and images.



- **[Unity Catalog (Open Source)](https://github.com)**  

  Open, multi-modal catalog for data and AI governing tabular datasets (Delta Lake, Apache Iceberg), unstructured volumes, and AI functions with unified access APIs.



- **[Teleport](https://github.com)**  

  Open-source identity-aware access proxy providing Zero Trust, short-lived certificate access, MFA, and full SQL query/session recording for PostgreSQL, MySQL, MongoDB, and Kubernetes.



- **[OpenBao](https://github.com)** & **[HashiCorp Vault](https://github.com)**  

  Open-source secrets management, encryption-as-a-service, and dynamic short-lived database credential engines with hardware KMS auto-unseal and audit logging.



- **[Fides (Ethyca)](https://github.com)**  

  Open-source privacy engineering platform enabling developers to declare privacy taxonomies as code and automate GDPR/CCPA/DPDP Right-to-Erasure, consent, and DSAR workflows.



- **[LLM Guard (Protect AI)](https://github.com)**  

  Open-source security toolkit for LLM pipelines featuring real-time PII/secret DLP detection, vault-backed deanonymization, and prompt-injection protection.



- **[Eramba (Community Edition)](https://github.com)**  

  Comprehensive open-source GRC platform managing compliance mappings, risk registers, security policies, third-party vendor audits, and internal controls.



- **[Wazuh](https://github.com)**  

  Unified open-source XDR and SIEM platform offering File Integrity Monitoring (FIM), configuration assessment (SCA), vulnerability detection, and PCI-DSS/HIPAA/GDPR log auditing.



- **[Piicatcher (Tokern)](https://github.com)**  

  Open-source sensitive data discovery scanner inspecting relational databases and cloud warehouses to catalog PII/PHI columns automatically.



- **[PostgreSQL Anonymizer (`postgresql_anonymizer`)](https://gitlab.com)** & **[Greenmask](https://github.com)**  

  Open-source PostgreSQL masking and anonymization tools enforcing dynamic column masking and referentially intact anonymized staging exports.



- **[OpenFGA](https://github.com)** & **[Cerbos](https://github.com)**  

  Cloud-native open-source authorization engines for fine-grained Relationship-Based (ReBAC) and Attribute-Based (ABAC) access control over sensitive datasets.



- **[Gitleaks](https://github.com)** & **[TruffleHog](https://github.com)**  

  High-speed open-source secret scanners detecting leaked database passwords, cloud keys, and API tokens across Git repositories, S3 buckets, and CI pipelines.



### Additional Strong Open-Source Options



- **[pgAudit](https://github.com)** for detailed PostgreSQL session and object-level audit logging required by HIPAA, SOC 2, and financial regulations.

- **[Trivy](https://github.com)** for scanning container images, Kubernetes manifests, and Infrastructure-as-Code templates for security misconfigurations and secrets.

- **[OpenSCAP](https://github.com)** for automated OS-level security baseline and compliance verification (CIS, STIG, PCI-DSS) on self-hosted database nodes.

- **[DataHub](https://github.com)** and **[OpenMetadata](https://github.com)** for propagating PII sensitivity classifications, data contracts, and ownership governance across data estates.

- Many community **OpenTofu / Terraform Security Guardrail Modules** enforcing encryption-at-rest, TLS-only connections, and private VPC endpoints across cloud data services.
