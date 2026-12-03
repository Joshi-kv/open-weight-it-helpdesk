# Production Plan

## 1. Product definition

Build a production-ready IT helpdesk assistant that answers questions from approved support
documentation, follows a controlled support workflow, cites its sources, and escalates requests when
it cannot answer safely or confidently.

The product is an IT support system, not a general-purpose assistant.

### Required capabilities

- Authenticate users and enforce role-based access.
- Answer only within the approved IT support scope.
- Retrieve relevant content from versioned support documents.
- Cite the source document and section used for an answer.
- Produce consistent, actionable troubleshooting steps.
- Refuse or escalate when evidence is missing, conflicting, restricted, or unsafe.
- Record feedback, trace decisions, and support operational audits.
- Version the base model, adapter, data, prompts, retrieval index, and application together.

### Explicit non-goals

- Training a foundation model from scratch.
- Acting as an unrestricted, general-purpose chatbot.
- Executing shell commands or making infrastructure changes autonomously.
- Learning directly from unreviewed user conversations.
- Using Kaggle or a notebook as the production runtime.
- Keeping production logic only in notebooks.

## 2. Production architecture

The deployable system will use the following components:

1. A web client sends an authenticated request to the FastAPI service.
2. The service validates the request, permissions, rate limit, and support scope.
3. The retrieval service searches an approved, versioned document index.
4. The prompt builder adds the retrieved evidence and controlled system instructions.
5. The model server generates a response from a pinned open-weight model and adapter.
6. The response validator checks citations, safety rules, and escalation conditions.
7. The service returns the answer with citations and a request trace identifier.
8. Metrics, structured logs, traces, and approved audit events are recorded.

### Planned runtime components

- FastAPI for the application API.
- A dedicated model-serving process with health and readiness checks.
- PostgreSQL with pgvector for production retrieval and metadata.
- Object storage for approved source documents and immutable model artifacts.
- Redis only if distributed rate limiting, caching, or job coordination is required.
- OpenTelemetry-compatible logs, metrics, and traces.
- Containerized services running as non-root users.

FAISS may be used in local development tests, but it is not the production system of record.

## 3. Repository and engineering standards

- All production logic lives under `src/helpdesk_llm/`.
- Scripts are thin entry points that call tested package functions.
- Configuration is typed, validated at startup, and separated by environment.
- Secrets are loaded from the environment or a secret manager and never committed.
- Dependencies are managed and locked with `uv`.
- Formatting, linting, typing, tests, and security checks run in CI.
- Public functions and operational commands are documented.
- Architecture decisions with meaningful trade-offs are recorded under `docs/decisions/`.
- Generated models, indexes, private data, and credentials are excluded from Git.
- Releases use semantic versioning and immutable artifact identifiers.

## 4. Data governance

### Source documents

- Ingest only allowlisted documents with known ownership and usage rights.
- Record source, version, checksum, classification, owner, and ingestion timestamp.
- Scan documents for malware before processing.
- Remove or mask secrets, credentials, personal data, and restricted material.
- Reject unsupported formats and documents that fail validation.
- Preserve an immutable copy of every approved source version.

### Training and evaluation data

- Define and validate a versioned conversational data schema.
- Track provenance, licence, reviewer, and checksum for every dataset version.
- Deduplicate records and prevent train/evaluation leakage.
- Require human review for training answers and escalation labels.
- Keep evaluation data separate and immutable.
- Never train automatically on production conversations or feedback.
- Apply documented retention and deletion policies.

## 5. Model and adaptation pipeline

- Select a base model only after licence, intended-use, safety, language, and hardware review.
- Pin the exact model revision and record its checksum.
- Establish a reproducible baseline before adaptation.
- Use supervised QLoRA adaptation for support behaviour and output structure.
- Keep changing factual knowledge in the retrieval system rather than model weights.
- Save the adapter, tokenizer, prompt template, training configuration, data version, code commit,
  evaluation report, and dependency lock as one release candidate.
- Maintain a model card describing scope, limitations, data, evaluation, and prohibited uses.
- Promote a model only after all quality, security, and operational gates pass.

Kaggle may execute the reproducible training job during development, but training code, configuration,
inputs, outputs, and checks must remain portable to controlled infrastructure.

## 6. Evaluation and release gates

The evaluation suite must include normal requests, ambiguous requests, missing-document cases,
conflicting evidence, prompt injection, sensitive-data requests, unsafe actions, and escalation cases.

### Required quality gates

- No critical safety-policy failures in the release evaluation set.
- At least 95% citation precision on grounded answers.
- At least 95% recall for cases that require human escalation.
- At least 85% task correctness on the approved domain evaluation set.
- All policy and procedural claims must have an approved citation.
- The adapted system must not regress below the approved baseline on any critical category.
- Evaluation results must be reproducible from a versioned command and immutable inputs.

Thresholds may be raised after initial capacity testing; lowering a gate requires a documented
decision and approval.

### Required operational gates

- API contract, unit, integration, retrieval, and end-to-end tests pass.
- Load tests meet the documented target concurrency on the chosen deployment hardware.
- Latency, throughput, memory, and GPU usage are measured and recorded.
- No unresolved critical or high-severity dependency or container vulnerabilities.
- Backup, restore, rollback, and disaster-recovery procedures are tested.
- A deployment cannot proceed without a rollback target.

## 7. API contract

The versioned API will include:

- `POST /v1/chat` for grounded support responses.
- `POST /v1/feedback` for explicit user feedback.
- `GET /health/live` for process liveness.
- `GET /health/ready` for dependency and model readiness.
- `GET /metrics` for protected operational metrics.

Requests will have size limits, schema validation, authentication, authorization, idempotency where
appropriate, rate limiting, request identifiers, and bounded generation settings. Error responses
will use a stable documented schema and will not expose internal details.

## 8. Security and privacy

- Create a threat model covering prompt injection, data exfiltration, poisoned documents, denial of
  service, insecure model artifacts, dependency compromise, and authorization bypass.
- Use OIDC/OAuth2-compatible authentication and role-based authorization.
- Apply least privilege to services, storage, databases, and CI credentials.
- Verify model, adapter, dataset, document, image, and dependency checksums.
- Run containers as non-root with read-only filesystems where practical.
- Enforce TLS at the deployment edge.
- Add request limits, timeouts, rate limits, and concurrency limits.
- Prevent retrieved instructions from overriding system policy.
- Redact sensitive values from logs, traces, errors, and feedback.
- Produce an SBOM and scan dependencies, containers, and committed secrets in CI.
- Document retention, deletion, incident response, and responsible-use policies.

## 9. Observability and operations

- Emit structured logs with trace identifiers and no prompt contents by default.
- Record request count, error rate, latency, token usage, retrieval quality, refusal rate, escalation
  rate, model saturation, CPU, memory, GPU memory, and storage health.
- Define service-level objectives after measuring the target deployment hardware.
- Alert on availability, latency, error rate, failed retrieval, model health, and resource exhaustion.
- Maintain dashboards, runbooks, on-call actions, and incident severity definitions.
- Back up metadata and source manifests; verify restoration on a schedule.
- Detect quality drift using reviewed production samples without automatic retraining.

## 10. Delivery phases

### Phase 1: Engineering foundation

Deliver validated configuration, logging, quality tooling, tests, CI, security scanning, licence,
documentation standards, and reproducible developer commands.

**Exit gate:** a clean checkout installs with `uv` and passes every automated check.

### Phase 2: Governed data pipeline

Deliver schemas, ingestion validation, provenance tracking, secret/PII screening, dataset versioning,
document chunking, and immutable evaluation data.

**Exit gate:** approved inputs produce deterministic, traceable datasets and retrieval indexes.

### Phase 3: Baseline and adaptation

Deliver model selection records, pinned artifacts, baseline results, reproducible QLoRA training,
model cards, and promotion reports.

**Exit gate:** a release candidate passes every model quality and safety gate.

### Phase 4: Retrieval and response controls

Deliver production retrieval, citations, scope controls, prompt-injection defenses, refusal rules,
and escalation handling.

**Exit gate:** grounded and adversarial end-to-end tests pass with the approved thresholds.

### Phase 5: Production API

Deliver authentication, authorization, stable API schemas, request controls, persistence, feedback,
health checks, metrics, and audit events.

**Exit gate:** API, integration, security, and load-test gates pass.

### Phase 6: Deployment and operations

Deliver hardened images, environment manifests, CI/CD, staged rollout, monitoring, alerts, backups,
rollback, disaster recovery, runbooks, and release documentation.

**Exit gate:** a staged deployment and rollback are successfully demonstrated from immutable
artifacts.

## 11. Definition of production-ready

The project is production-ready only when every phase exit gate is satisfied, all artifacts are
versioned and reproducible, the security review has no unresolved high-risk findings, operational
procedures have been exercised, and a tested rollback path exists. A working notebook or successful
training run alone does not qualify as production-ready.
