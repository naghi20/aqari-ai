# AQARI AI — Governed AWS Serverless LLMOps for Real Estate

An event-driven, serverless AWS LLMOps platform that modernizes legacy Joomla CMS real-estate workflows in Bahrain—transforming verified property records into SEO-ready listings and multi-channel social drafts under strict grounding guardrails and human-in-the-loop approval.

> **Core Governance Principle:** The LLM generates content strictly from validated, PII-stripped property fields. Automated grounding and forbidden-claim validators evaluate every draft (with a single stricter-prompt retry on failure) before routing passing drafts to an AWS Step Functions human-approval gate. Rejected drafts remain blocked and fully auditable in DynamoDB and CloudWatch.

---

## System Architecture — AWS Serverless & Step Functions Orchestration

```mermaid
flowchart LR
    A[API Gateway + Cognito Auth] --> B[Lambda: Pydantic Validation & PII Filter]
    B --> C[(DynamoDB: Draft State Store)]
    C --> D[AWS Step Functions Orchestrator]
    D --> E[Lambda: Build Verified AI Context]
    E --> F[Amazon Bedrock: Controlled Generation]
    F --> G[Lambda: Grounding & Forbidden-Claim Guardrails]
    G --> H[(DynamoDB: Update Audit Status)]
    H --> I{Step Functions: Human Approval Gate}
    I -->|Approved| J[Lambda: CMS & Social Export Hooks]
    I -->|Rejected| K[CloudWatch Logs: Immutable Audit Trail]
```

### AWS Component Responsibilities
* **Amazon API Gateway & Cognito:** Authenticated ingress endpoint validating administrator requests before draft ingestion.
* **AWS Lambda (Python 3.12):** Decoupled microservices handling Pydantic schema validation, PII stripping, context construction, compliance guardrails, and export hooks.
* **AWS Step Functions:** Coordinates multi-step state transitions, retry policies, and asynchronous human-approval callbacks.
* **Amazon Bedrock:** Executes controlled foundation model inference using strictly scoped, verified property context.
* **Amazon DynamoDB & S3:** Tracks transactional draft lifecycle states (`RECEIVED` → `VALIDATED` → `PENDING_APPROVAL` → `APPROVED`/`REJECTED`) while keeping original property media private in S3.
* **Amazon CloudWatch Logs:** Maintains an immutable audit ledger of generated drafts, guardrail flags, and reviewer overrides.

---

## LLMOps Guardrail & Retry Loop

```mermaid
flowchart TD
    A[Joomla Property Record] --> B[Extract & Validate Structured Fields]
    B --> C[Bedrock Generates Draft <br><i>Strictly from verified fields</i>]
    C --> D{Grounding + Forbidden-Claim Check}
    
    D -- Pass --> E[Pending Human Approval]
    D -- Fail 1x --> F[Regenerate with Stricter Prompt]
    F --> D
    D -- Fail 2x --> G[Escalate for Manual Review]

    E --> H{Reviewer Decision}
    H -- Approved --> I[Joomla Draft / Meta Social / Controlled RAG Index]
    H -- Rejected --> J[Blocked + Immutable Audit Record]
```

### Multi-Stage Guardrails & Publishing Flow
1. **Ingestion & PII Filtering:** Extracts structured property attributes from Joomla while stripping internal notes, landlord contacts, and exact street addresses before model invocation.
2. **Grounding & Forbidden-Claim Validation:** Verifies that generated claims map strictly to source fields and blocks unsubstantiated marketing statements.
3. **Bounded Retry Loop:** A first validation failure triggers one automated regeneration with an escalated system prompt; a second failure exits automation and flags the record for manual inspection.
4. **Controlled Downstream Export:** Only human-approved drafts unlock Joomla CMS draft packaging, Meta social scheduling, and controlled RAG retrieval indexing.

---

## Security & Data Privacy Controls

* **Zero Production Data in Git:** No Joomla database exports, customer PII, exact addresses, production property photos, API keys, or Terraform state files are committed to version control.
* **Private Media Storage:** Original property images remain restricted inside private Amazon S3 buckets.
* **Human Accountability:** AI output is treated strictly as an editable draft; external CMS and social publication is blocked without explicit reviewer approval.
* **Least-Privilege IAM:** AWS credentials and service permissions are enforced via scoped IAM execution roles and local AWS CLI profiles.

---

## Implementation Status & Roadmap

**Current Status:** Core domain schema, Pydantic validation layer, GitHub Actions CI (`ruff` linting + `pytest` suite), and Step Functions/Bedrock orchestration architecture implemented; AWS deployment and UI integration progressing in phases.

1. [x] Local property schema, PII filter, and Pydantic validation
2. [x] GitHub Actions CI pipeline (`ruff` + `pytest`)
3. [ ] AWS S3, DynamoDB, Lambda, and API Gateway MVP deployment via Terraform
4. [ ] Amazon Cognito administrator authentication
5. [ ] Amazon Bedrock listing-generation & guardrail enforcement
6. [ ] Step Functions human-approval workflow & private admin dashboard
7. [ ] Amazon Rekognition photo quality/compliance checks

---

## Repository Structure

```text
backend/                 Python 3.12 application source, validation logic, and unit tests
docs/                    Architecture, security, operations, and deployment documentation
infrastructure/          AWS deployment checklists and Terraform IaC configurations
sample-data/             Sanitized, schema-only sample property payloads
.github/workflows/       GitHub Actions CI workflows (Ruff + Pytest)
```

See [docs/data-privacy.md](docs/data-privacy.md) for the complete data-handling and privacy policy.

---

## Local Setup & Validation

### Prerequisites
* Python 3.12+
* Git & GNU Make
* AWS CLI configured locally (for cloud deployment)
* Terraform (for infrastructure provisioning)

### Install & Run Verification Suite
```bash
python3 -m venv .venv
source .venv/bin/activate
make install
make validate
```
