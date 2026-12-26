# Awesome-Financial-Audit-Compliance

# Top Financial Audit & Compliance Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Immutable Double-Entry Audit Trails, Financial Close & Account Reconciliation, SOX / ISO 27001 / SOC 2 Control Testing, Cryptographic Ledger Verification, Tax/Invoice Compliance & WORM Archiving*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial Audit & Compliance**. These platforms, immutable accounting ledgers, close-management checklists, and compliance-as-code engines safeguard financial integrity—providing tamper-evident journal audit logs, automated balance sheet reconciliation, Segregation of Duties (SoD) enforcement, SOX/SOC 2 control testing, and audit-ready financial disclosures.

**Examples** include Sage Audit Trail (Sage Intacct & X3), BlackLine, FloQast, Trintech (Cadency / Adra), AuditBoard, Workiva, Vanta, Drata, Xero History & Notes (Audit Trail), and Intuit QuickBooks Audit Log (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, strictly auditable double-entry accounting & cryptographic ledgers (ERPNext, Odoo Community, LedgerSMB, hledger, Beancount, TigerBeetle, Formance Ledger, ImmuDB), internal audit & SOX/SOC 2 GRC platforms (CISO Assistant, Eramba, Prowler, Steampipe/Powerpipe), financial close & reconciliation workbenches (Grist, NocoDB, Paperless-ngx), and WORM compliance storage (MinIO Object Lock) — ideal for financial controllers, internal auditors, SOX compliance leads, chartered accountants, and FinTech architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Sage Audit Trail (Sage Intacct & Sage X3)](https://sage.com)**  
  Built-in enterprise financial audit logging and change-history engine tracking every journal entry creation, modification, approval, and user session across Sage accounting and ERP suites.

- **[BlackLine](https://blackline.com)**  
  Market-leading financial close and account reconciliation SaaS automating high-volume transaction matching, balance sheet substantiation, journal entry controls, and audit binder preparation.

- **[FloQast](https://floqast.com)**  
  Accounting workflow and close management platform built by former auditors uniting month-end close checklists, automated account reconciliations, Flux variance analysis, and SOX compliance controls.

- **[Trintech (Cadency & Adra)](https://trintech.com)**  
  Enterprise Record-to-Report (R2R) and financial close automation suite offering high-volume bank/ERP reconciliation, journal entry governance, and audit-trail compliance.

- **[AuditBoard](https://auditboard.com)**  
  Cloud-native audit, risk, and SOX compliance management platform streamlining internal audit workpapers, automated control testing, Segregation of Duties (SoD), and issue remediation.

- **[Workiva](https://workiva.com)**  
  Connected financial reporting, SOX compliance, and ESG disclosure platform linking live ERP numbers directly into SEC/XBRL filings and auditable board reports.

- **[Vanta](https://vanta.com)**  
  Automated trust and compliance management platform continuously monitoring cloud, identity, and financial access controls for SOC 2, ISO 27001, PCI-DSS, and SOX readiness.

- **[Drata](https://drata.com)**  
  Continuous security and compliance automation platform collecting real-time control evidence across cloud infrastructure, HRIS, and code repositories to keep organizations audit-ready year-round.

- **[Xero History & Notes (Audit Trail & Assurance Dashboard)](https://xero.com)**  
  Cloud accounting audit log and assurance suite recording user-level invoice edits, bank reconciliation changes, user login history, and advisor access trails.

- **[Intuit QuickBooks Audit Log](https://intuit.com)**  
  Immutable activity log built into QuickBooks Online and Enterprise tracking every transaction creation, edit, deletion, reconciliation, and user permission change with before-and-after diffs.

## Open-Source GitHub Projects

- **[ERPNext (`frappe/erpnext` - Immutable Ledger & Version Audit Trail)](https://github.com)**  
  Flagship open-source enterprise ERP enforcing immutable double-entry General Ledger postings (requiring reverse/credit-note entries rather than silent deletes), document version diffs, period-closing vouchers, and regional tax/e-invoicing compliance.

- **[Odoo Community Edition (`odoo/odoo` - Double-Entry Accounting & Inalterability)](https://github.com)**  
  Modular open-source business suite featuring cryptographic hash-chained journal entries (French/EU anti-fraud accounting compliance), chatter field-level audit logs, bank reconciliation, and role-based approval locks.

- **[LedgerSMB (`ledgersmb/LedgerSMB`)](https://github.com)**  
  Mature, strictly auditable open-source double-entry accounting and ERP system backed by PostgreSQL enforcing separation of duties, immutable posted transactions, and full database-level audit trails.

- **[ImmuDB (`codenotary/immudb`)](https://github.com)**  
  Lightweight, high-speed open-source immutable database written in Go providing cryptographic Merkle-tree verification—ensuring financial audit logs and ledger records can never be silently altered or deleted.

- **[TigerBeetle (`tigerbeetle/tigerbeetle`) & Formance Ledger (`formancehq/ledger`)](https://github.com)**  
  Mission-critical, strictly serializable open-source double-entry accounting databases engineered in Zig and Go providing append-only, immutable financial transaction journals with deterministic auditability.

- **[hledger (`simonmichael/hledger`) & Beancount (`beancount/beancount`)](https://github.com)**  
  Auditable, Git-versioned open-source Plain Text Accounting systems enabling accountants and auditors to inspect full commit history (`git blame` / `git diff`), run balance assertions, and generate GAAP/IFRS reports.

- **[CISO Assistant (`intuitem/ciso-assistant-community`) & Eramba (`eramba/eramba`)](https://github.com)**  
  Leading open-source Governance, Risk, and Compliance (GRC) platforms (AuditBoard/Vanta/Drata alternatives) managing SOX, ISO 27001, SOC 2, and PCI-DSS control catalogs, evidence collection, and internal audit workflows.

- **[Prowler (`prowler-cloud/prowler`) & Powerpipe + Steampipe (`turbot/powerpipe`)](https://github.com)**  
  Comprehensive open-source continuous compliance scanners automatically collecting point-in-time cryptographic evidence across AWS, Azure, GCP, GitHub, and Okta for SOC 2, PCI-DSS, and ITGC audits.

- **[Akaunting (`akaunting/akaunting`) & Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com)**  
  Modern, self-hosted open-source double-entry accounting platforms featuring activity logs, bank reconciliation workflows, tax-rate tracking, and role-based user permissions.

- **[Actual Budget (`actualbudget/actual`) & Firefly III (`firefly-iii/firefly-iii`)](https://github.com)**  
  Self-hosted open-source financial ledger and reconciliation engines featuring rule-based transaction matching, multi-account statement reconciliation, and complete transaction histories.

- **[Grist (`gristlabs/grist-core`) & NocoDB (`nocodb/nocodb`)](https://github.com)**  
  Modern open-source relational spreadsheet-database hybrids (BlackLine/FloQast close-checklist alternatives) offering cell-level revision history, Python/Excel reconciliation formulas, and granular ACLs.

- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com)**  
  Self-hosted open-source document management system with Tesseract OCR, SHA-256 file checksums, and immutable archive serial numbers (ASNs)—ideal for storing audit-ready invoices, bank statements, and tax vouchers.

- **[MinIO (`minio/minio` - S3 Object Lock WORM Compliance)](https://github.com)**  
  High-performance, Kubernetes-native open-source S3-compatible object storage supporting SEC Rule 17a-4(f), FINRA, and CFTC compliant **Write-Once-Read-Many (WORM)** Object Lock immutability for statutory financial records.

- **[pgAudit (`pgaudit/pgaudit`)](https://github.com)**  
  Industry-standard open-source PostgreSQL extension providing detailed session and object-level audit logging (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `DDL`) required for SOX, PCI-DSS, and financial database compliance.

- **[Open Policy Agent (`open-policy-agent/opa`) & Keycloak (`keycloak/keycloak`)](https://github.com)**  
  CNCF open-source policy-as-code and Identity Provider engines enforcing strict **Segregation of Duties (SoD)** so users who create vendors or journal entries cannot approve or disburse payments.

- **[dbt Core (`dbt-labs/dbt-core`) & Great Expectations (`great-expectations/great_expectations`)](https://github.com)**  
  Standard open-source SQL transformation and automated data-quality testing frameworks codifying financial reconciliation assertions (`SUM(debits) == SUM(credits)`), lineage, and audit documentation in Git.

- **[Arelle (`Arelle/Arelle`)](https://github.com)**  
  Leading open-source XBRL and iXBRL validation engine written in Python (Workiva filing alternative) used by regulators and enterprises to validate SEC, ESEF, and statutory financial disclosures.
