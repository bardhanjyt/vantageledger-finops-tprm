# VantageLedger — Enterprise FinOps, Vendor Risk (TPRM) & Contract Intelligence Platform

![Cloud](https://img.shields.io/static/v1?label=Cloud&message=Google+Cloud&color=4285F4&style=flat-square)
![Role](https://img.shields.io/static/v1?label=Role&message=Principal+AI+Architect&color=0F5257&style=flat-square)
![Duration](https://img.shields.io/static/v1?label=Duration&message=8+Months+%28Jul+2023+-+Feb+2024%29&color=1e293b&style=flat-square)
![Team](https://img.shields.io/static/v1?label=Programme&message=14+Members+%7C+2+Teams&color=475569&style=flat-square)
![Scale](https://img.shields.io/static/v1?label=Benchmarks&message=1%2C500%2B+Enterprises+%7C+10%2C000%2B+Vendors&color=16a34a&style=flat-square)

> **Anonymization & Confidentiality Notice:** *VantageLedger* is an anonymized codename for a regulated BFSI financial-operations, third-party risk (TPRM), and contract-intelligence platform on Google Cloud. Platform benchmarks reflect verified capabilities across 1,500+ contributing enterprises and 10,000+ vendors; illustrative SQL snippets contain zero proprietary client code or confidential financial records.

---

## Executive Overview

Architected a multi-tenant **Google Cloud BFSI FinOps, TPRM, and contract-intelligence platform** unifying general-ledger/ERP feeds (**NetSuite, Workday, Coupa, Sage, Brex**), multi-cloud billing (**AWS, GCP**), and enterprise SSO seat telemetry (**Okta, Entra ID**) with a **k-anonymized institutional pricing-benchmark engine** covering **1,500+ contributing enterprises and 10,000+ technology/AI vendors**.

- **Full Architecture Monograph (10-Page PDF):** [`docs/VantageLedger_Principal_AI_Architect.pdf`](docs/VantageLedger_Principal_AI_Architect.pdf)
- **Companion Diagrams Index:** [`diagrams/README.md`](diagrams/README.md)

---

## Grounded Platform Capabilities & Outcomes

| Metric | Capability / Outcome | Architectural Driver |
|---|---|---|
| **Institutional Benchmark Network** | **1,500+ enterprises · 10,000+ vendors** | Mandatory Cloud DLP commercial redaction + BigQuery k-anonymity cohort guards |
| **Software & Vendor Overspend** | **20%–30% reduction** *(per-tenant audit)* | Automated SKU peer rate curves, overpay alerts & Okta/Entra ID dormant-seat reclamation |
| **Renewal-Obligation Visibility** | **100% visibility · zero surprise auto-renewals** | Zero-credential Document AI + Vertex AI clause extraction + atomic contract versioning + 30/60/90-day alerts |
| **ERP Onboarding Speed** | **~15-minute ERP onboarding** | Standardized read-only OAuth connector templates on Cloud Run + idempotent Pub/Sub/Dataflow |
| **Finance Team Efficiency** | **12+ hours/month reclaimed** *(per-tenant audit)* | Automated GL/ERP-to-contract-to-SSO reconciliation replacing manual spreadsheet close work |

---

## High-Level Architecture (Privacy-Preserving Benchmarks & DoA Control Plane)

```mermaid
flowchart TB
    subgraph Sources["Read-Only External Feeds (~15-Min Onboarding)"]
        ERP["ERP / GL (NetSuite · Workday · Coupa · Sage · Brex)"]
        BILL["Cloud Billing (AWS · GCP) & SSO (Okta · Entra ID)"]
        PDF["Untrusted Vendor MSAs, SOWs & Invoices"]
    end

    subgraph Ingest["Fault-Isolated Ingestion & Privacy Plane"]
        CONN["Cloud Run / GKE Connectors (Idempotent Cursors)"]
        BUS["Google Cloud Pub/Sub (Dedup Keys + DLQs) -> Dataflow (Apache Beam)"]
        DLP["Cloud DLP Commercial-Term Redaction"]
    end

    subgraph Extract["Zero-Credential Tiered Extraction Plane"]
        DOCAI["Deterministic Parsers -> Google Cloud Document AI"]
        VAI["Vertex AI Model Garden LLMs (Ambiguous MSA/SOW Clauses Only)<br/>+ Vertex AI Pipelines (KFP v2) & Model Registry"]
    end

    subgraph Core["Authoritative Data, Benchmarks & DoA Control Plane (VPC-SC)"]
        PG["Cloud SQL PostgreSQL (Multi-AZ, RLS, pgvector, CMEK)<br/>Atomic Contract Versioning & Canonical Ledger"]
        BQ["BigQuery K-Anonymized Benchmark Warehouse<br/>(HAVING COUNT(DISTINCT tenant_hash) >= k)"]
        OPA["FastAPI + OPA/Rego DoA & TPRM Policy Engine<br/>(Apigee Ingress + 30/60/90-Day Renewal Alerts)"]
        WORM["GCS Bucket Lock (SOC 2 / SOX WORM) + Binary Authorization + Cloud Audit Logs"]
    end

    ERP --> CONN --> BUS
    BILL --> CONN
    BUS --> PG
    BUS --> DLP --> BQ
    PDF --> DOCAI --> VAI --> PG
    PG --> OPA
    BQ --> OPA
    OPA -.-> WORM
```

---

## 3-Phase Delivery Timeline (Jul 2023 – Feb 2024)

1. **Phase 1 — Multi-Source GL/ERP Ingestion & Canonical Financial Ledger *(Jul – Sep 2023)*:** Fault-isolated ERP, corporate-card, cloud-billing, and SSO connectors on GKE / Cloud Run over Pub/Sub and Dataflow (Apache Beam), normalizing vendor masters, POs, invoices, and cost-center ownership into Cloud SQL PostgreSQL (RLS + CMEKs) and BigQuery.
2. **Phase 2 — Document AI Contract-Risk Hub & K-Anonymized Benchmark Warehouse *(Oct – Nov 2023)*:** Zero-credential Google Cloud Document AI + Vertex AI extraction pipelines capturing renewal windows, auto-renew traps, termination clauses, and SKU pricing from MSAs/SOWs, paired with Cloud DLP de-identification and BigQuery k-anonymity cohort guards.
3. **Phase 3 — DoA Approval Controls, TPRM Surveillance & Hardening *(Dec 2023 – Feb 2024)*:** OPA/Rego-governed procurement intake enforcing Finance budget thresholds & Legal/TPRM sign-off, 30/60/90-day renewal alerts, SSO license-reclamation & vendor-concentration checks, SOC 2 Type II / SOX WORM audit trails, and OpenTelemetry + Cloud Audit Logs observability.

---

## Key Architecture Decisions & Trade-Offs

- **Mandatory Cloud DLP + BigQuery K-Anonymity Cohort Guards:** Enforced hard data-plane suppression on small cohorts rather than risking any cross-tenant NDA or commercial pricing leakage.
- **Zero-Credential Document AI / Vertex AI Sandboxes:** Stripped all ERP and approval-mutation tokens from extraction workers to neutralize indirect prompt injection in untrusted vendor PDFs.
- **Tiered Deterministic-First Extraction Cascade:** Routed structured invoices/POs through deterministic parsers and Document AI, reserving Vertex AI LLMs strictly for ambiguous legal clauses.
- **Batch Ingestion vs. Interactive Query Isolation:** Decoupled idempotent Pub/Sub + Dataflow month-end bursts from interactive GKE/Cloud Run CFO and TPRM dashboards.

---

## Core Tech Stack

| Layer | Technologies |
|---|---|
| **AI & Document Intelligence** | Vertex AI (Model Garden, Pipelines / KFP SDK v2, Model Registry, Vector Search), Google Cloud Document AI |
| **Application, API & Policy** | Python, FastAPI, Apigee, OPA/Rego |
| **Ingestion, Data & Privacy** | Google Cloud Pub/Sub, Dataflow (Apache Beam), Cloud SQL PostgreSQL (RLS, `pgvector`), BigQuery, Cloud DLP |
| **Platform, Security & Audit** | GKE / Cloud Run, Docker, Terraform, VPC-SC, Cloud KMS (CMEK), Binary Authorization, Cloud Build, Artifact Registry, GCS Bucket Lock (WORM), OpenTelemetry, Cloud Trace, Cloud Audit Logs |

---

## Programme Leadership & Team Topology (14 Members, 2 Teams)

- **Role:** Principal AI Architect owning TOGAF ADM phases B–F, Zachman checks, C4 views, Google Cloud Architecture Framework reviews, and ADRs across two cross-functional teams.
- **Teams:** *GL/ERP Ingestion & Benchmark Data Platform · Document AI Extraction & DoA/TPRM Governance* (1 Principal AI Architect, 1 Tech Lead, 3 Data & ERP-Integration, 2 AI/ML & Document AI, 3 Backend, 2 Platform/GKE & Security, 1 QA/Eval, 1 Engineering Manager).

---

## Repository Structure

```text
vantageledger-finops-tprm/
├── README.md
├── LICENSE
├── SECURITY.md
├── .gitignore
├── .gitattributes
├── docs/
│   └── VantageLedger_Principal_AI_Architect.pdf
└── diagrams/
    └── README.md   # Companion architecture diagrams index (8 diagrams)
```

---

## Author

**Jyotirmoy Bardhan** — Principal AI Architect
