# VantageLedger — Companion Architecture Diagrams
## Principal AI Architecture Case Study
### Detailed Diagram Explanations

These diagrams accompany the VantageLedger monograph and follow the dense, color-coded, icon-rich enterprise architecture standard. Each includes a bottom LEGEND row. All mechanisms and platform benchmarks are drawn from the monograph (Jul 2023 – Feb 2024, 14-member programme, 1,500+ enterprises, 10,000+ vendors). Client-specific audited savings are labeled To be validated where applicable.

---

## 01. Enterprise System Context & 5-Tier Platform Topology (C4 Level 1–2)
**Maps to Chapters 2 & 5**

Establishes the system boundary and internal platform shape of VantageLedger as a multi-tenant Google Cloud BFSI FinOps, TPRM, and contract-intelligence platform.

**External Sources**:
- GL/ERP: NetSuite, Workday, Coupa, Sage, Brex
- Multi-cloud billing: AWS, GCP
- Identity: Okta, Entra ID

**5 Tiers**:
- T1 Edge & Connector Plane: Apigee, read-only ERP/billing/SSO connectors on Cloud Run / GKE, Pub/Sub + DLQs
- T2 Streaming & Normalization: Dataflow (Apache Beam), vendor-entity resolution, Cloud DLP de-identification
- T3 Document & AI Extraction: Zero-credential Document AI + Vertex AI Model Garden, deterministic schema validators
- T4 Policy & Application Plane: FastAPI on GKE, OPA/Rego DoA policy engine, 30/60/90-day renewal & TPRM alert schedulers
- T5 Authoritative Data & Audit: Cloud SQL PostgreSQL (RLS, pgvector, CMEK), BigQuery benchmark warehouse, GCS Bucket Lock (WORM)

**Cross-cutting Planes**: Security/Governance and MLOps/Observability.

**Legend** distinguishes primary financial flow, contract intake, and governance attestation. Confirmed platform scale: 1,500+ enterprises, 10,000+ vendors.

---

## 02. Google Cloud Perimeter, VPC-SC & Supply-Chain Architecture
**Maps to Chapters 5.2 & 10**

Details the zero-trust perimeter and attested deployment path.

**Components**:
- Apigee ingress into VPC Service Controls (VPC-SC) perimeters
- Multi-AZ GKE and serverless Cloud Run compute pools
- Cloud Build → Artifact Registry → Binary Authorization cryptographic deploy attestation
- Per-tenant Cloud KMS CMEKs
- Cloud SQL PostgreSQL with RLS
- Cloud Storage Bucket Lock (WORM) for SOX/SOC 2 Type II evidence

**Legend** maps VPC-SC boundaries, supply-chain attestation, and encryption controls.

---

## 03. Contract Ingestion, Tiered Extraction & DoA Renewal Sequence
**Maps to Chapters 6 & 9**

Traces an uploaded MSA/SOW through the governed extraction and approval path.

**Sequence**:
1. Document lands in per-tenant CMEK-encrypted Cloud Storage (WORM)
2. Zero-credential extraction cascade: deterministic parsers → Google Cloud Document AI → Vertex AI Model Garden LLMs (ambiguous legal clauses only)
3. Atomic contract-version commit in Cloud SQL PostgreSQL (RLS, optimistic locking)
4. OPA/Rego DoA evaluation (Finance budget thresholds, Legal/TPRM sign-off, vendor-concentration)
5. 30/60/90-day renewal alerting

**Legend** distinguishes extraction cascade stages, DoA policy gate, and renewal notification path.

---

## 04. Cloud DLP Redaction & BigQuery K-Anonymity Privacy Pipeline
**Maps to Chapters 1.2, 7 & 10**

Enforces privacy-by-construction for cross-tenant pricing benchmarks.

**Pipeline**:
- Tenant-scoped SKU pricing flows through Dataflow (Apache Beam)
- Cloud DLP commercial-term redaction strips tenant names, account IDs, and bespoke notes
- BigQuery k-anonymity cohort gate: peer rate curves published only when COUNT(DISTINCT anonymized_tenant_hash) >= k
- Small cohorts are deterministically suppressed

**Confirmed invariant**: Zero cross-tenant NDA or rate leakage across 1,500+ enterprises and 10,000+ vendors.

**Legend** maps redaction, k-anonymity suppression, and safe benchmark publication.

---

## 05. Idempotent Cursor-Based ERP/SSO Ingestion & Pool-Isolation Topology
**Maps to Chapters 4.1 & 11**

Protects interactive SLAs from month-end batch bursts while guaranteeing exactly-once ledger semantics.

**Components**:
- Read-only OAuth connectors (~15-minute onboarding) for NetSuite, Workday, Coupa, Sage, Brex, AWS/GCP billing, Okta/Entra ID
- Deterministic cursor checkpointing with (tenant_id, source_system, external_record_id) deduplication keys
- Pub/Sub dead-letter queues (DLQs) and bounded exponential backoff
- Strict compute isolation between overnight month-end batch Dataflow pools and interactive GKE/Cloud Run CFO/TPRM query pools

**Legend** distinguishes connectors, idempotency controls, and pool isolation.

---

## 06. Atomic Contract-Version State Machine & Audit Lineage
**Maps to Chapters 7 & 11**

Guarantees consistent, auditable renewal obligation state.

**States**:
- INGESTED → EXTRACTED → PENDING_DOA → ACTIVE → SUPERSEDED
- PostgreSQL RLS optimistic version locking
- Atomic binding of raw PDF SHA-256 hashes, extracted JSON manifests, OPA DoA decisions, and approver IDs into immutable Cloud Storage Bucket Lock (WORM) records

**Legend** color-codes states and audit lineage binding.

---

## 07. Vertex AI Pipelines (KFP SDK v2), Golden Suites & Adversarial CI Gate
**Maps to Chapter 8**

Code-enforced evaluation and promotion discipline.

**Components**:
- Finance- and Legal-adjudicated golden contract/SKU test suites
- Offline adversarial & prompt-injection replay harnesses on poisoned vendor PDFs
- Vendor-entity resolution precision/recall regression checks
- Vertex AI Pipelines (KFP SDK v2) and Vertex AI Model Registry promotion/rollback gates

**Legend** distinguishes golden-set validation, adversarial gates, and Model Registry controls.

---

## 08. Zero-Credential Extraction Sandbox & OWASP LLM Defense-in-Depth Boundary
**Maps to Chapter 10**

Separates untrusted third-party documents from authoritative systems.

**Trust Boundary**:
- Untrusted vendor PDFs (MSAs, SOWs, invoices) processed inside zero-credential Document AI / Vertex AI workers (zero ERP, payment, or approval write credentials)
- Deterministic schema validation before any state promotion
- Read-only external connectors
- Deterministic OPA/Rego DoA gates (Finance budget, Legal/TPRM, vendor-concentration)
- Cloud Storage Bucket Lock WORM audit

**Legend** maps sandbox isolation, policy authority, and audit boundary.

---

*All diagrams are grounded exclusively in the VantageLedger monograph. Client-specific audited savings (20%–30% overspend reduction, 12+ hours/month reclaimed) are labeled To be validated per tenant audit.*
