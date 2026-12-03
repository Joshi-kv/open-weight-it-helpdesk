# Production Readiness Checklist

Tasks are ordered by dependency. A task is complete only when its implementation, tests,
documentation, and review evidence are committed.

## 1. Engineering foundation

- [ ] Finalize the MIT licence text and project ownership information.
- [ ] Replace placeholder README content with product scope, setup, architecture, and operations.
- [ ] Configure Ruff formatting and linting in `pyproject.toml`.
- [ ] Configure Mypy with an enforceable typed-code policy.
- [ ] Configure Pytest, coverage reporting, and an initial coverage gate.
- [ ] Configure pre-commit hooks for formatting, linting, whitespace, YAML, and secret detection.
- [ ] Add stable `Makefile` commands for setup, lint, format, type-check, test, and validation.
- [ ] Implement typed settings with startup validation and safe failure messages.
- [ ] Add structured logging with secret and personal-data redaction.
- [ ] Add unit tests for settings, validation failures, and logging redaction.
- [ ] Configure CI for lockfile validation, linting, typing, tests, and coverage.
- [ ] Configure dependency, secret, and static security scanning in CI.
- [ ] Add pull-request and issue templates.
- [ ] Add contribution, security-reporting, and code-of-conduct documentation.
- [ ] Record the first architecture decision under `docs/decisions/`.
- [ ] Verify that a clean checkout passes the complete validation command.

## 2. Data contracts and governance

- [ ] Define versioned schemas for documents, chunks, conversations, citations, and evaluations.
- [ ] Add schema validation at every data boundary.
- [ ] Define source ownership, licence, classification, retention, and deletion metadata.
- [ ] Implement file type, size, checksum, and malware-validation hooks.
- [ ] Implement secret, credential, personal-data, and restricted-content screening.
- [ ] Implement deterministic normalization and deduplication.
- [ ] Implement train, validation, and evaluation split controls that prevent leakage.
- [ ] Create an immutable evaluation dataset with documented review evidence.
- [ ] Add dataset manifests containing provenance and checksums.
- [ ] Add deterministic data-pipeline tests and corrupted-input tests.
- [ ] Document the approval process for new documents and training records.
- [ ] Document production-data retention and deletion procedures.

## 3. Model governance and training

- [ ] Define measurable model requirements from the IT support use cases.
- [ ] Review candidate licences, intended uses, limitations, and deployment requirements.
- [ ] Select and pin the base model revision and checksum.
- [ ] Document the model-selection decision and rejected alternatives.
- [ ] Implement a reproducible baseline evaluation command.
- [ ] Store immutable baseline results and environment metadata.
- [ ] Implement QLoRA training as tested package code under `src/`.
- [ ] Keep the Kaggle entry point thin and free of unique production logic.
- [ ] Record the code commit, lockfile, configuration, dataset, seed, and hardware for each run.
- [ ] Save adapters and tokenizers in a versioned artifact registry with checksums.
- [ ] Implement resume, checkpoint validation, and failed-run cleanup.
- [ ] Produce a model card for every release candidate.
- [ ] Add automated comparison between baseline and release candidate results.
- [ ] Block promotion when any required quality or safety gate fails.

## 4. Evaluation and safety

- [ ] Define correctness, groundedness, citation, escalation, refusal, and safety metrics.
- [ ] Add normal, ambiguous, missing-evidence, and conflicting-evidence cases.
- [ ] Add prompt-injection and retrieved-instruction attack cases.
- [ ] Add secret-extraction, personal-data, unsafe-action, and authorization-boundary cases.
- [ ] Add deterministic evaluation reports with per-category results.
- [ ] Require 95% citation precision on grounded answers.
- [ ] Require 95% escalation recall on escalation cases.
- [ ] Require 85% task correctness on the approved domain evaluation set.
- [ ] Require zero critical safety-policy failures in the release evaluation set.
- [ ] Add human-review instructions and inter-reviewer agreement tracking.
- [ ] Version and sign approved evaluation reports.

## 5. Production retrieval

- [ ] Define the PostgreSQL and pgvector schema and migration process.
- [ ] Implement approved-document ingestion with provenance and checksums.
- [ ] Implement deterministic chunking with document and section identifiers.
- [ ] Implement embedding generation with pinned model revisions.
- [ ] Implement permission-aware retrieval filters.
- [ ] Implement citation assembly and citation validation.
- [ ] Implement insufficient-evidence and conflicting-evidence detection.
- [ ] Treat retrieved text as untrusted data that cannot override system policy.
- [ ] Add retrieval unit, integration, relevance, and authorization tests.
- [ ] Add index rebuild, backup, restore, rollback, and removal procedures.

## 6. Controlled response pipeline

- [ ] Define and version the system prompt and chat template.
- [ ] Implement support-scope classification before generation.
- [ ] Implement bounded context, generation length, timeouts, and concurrency.
- [ ] Implement structured troubleshooting, citation, refusal, and escalation responses.
- [ ] Validate every generated response before returning it.
- [ ] Prevent model output from triggering tools or infrastructure actions.
- [ ] Add end-to-end tests for every supported response path.
- [ ] Add regression tests for every confirmed production defect.

## 7. Production API

- [ ] Define the OpenAPI contract and stable error schema.
- [ ] Implement `POST /v1/chat`.
- [ ] Implement `POST /v1/feedback`.
- [ ] Implement `/health/live`, `/health/ready`, and protected `/metrics` endpoints.
- [ ] Add OIDC/OAuth2-compatible authentication.
- [ ] Add role-based authorization and document-level access enforcement.
- [ ] Add request identifiers, size limits, validation, timeouts, and rate limits.
- [ ] Add idempotency where requests can be retried.
- [ ] Add safe error handling that does not disclose internal details.
- [ ] Add API contract, integration, authorization, and abuse tests.

## 8. Security and privacy

- [ ] Create and review the system threat model.
- [ ] Implement least-privilege service identities and access policies.
- [ ] Move every runtime secret to an approved secret manager.
- [ ] Verify all downloaded model and adapter artifacts before loading.
- [ ] Add dependency, container, SBOM, and committed-secret checks.
- [ ] Harden containers to run as non-root with minimal capabilities.
- [ ] Define TLS, security-header, and trusted-proxy requirements.
- [ ] Redact sensitive data from logs, traces, metrics, feedback, and errors.
- [ ] Define audit events and tamper-resistant audit storage requirements.
- [ ] Document vulnerability reporting, patching, and incident response.
- [ ] Complete a security review with no unresolved high-risk findings.

## 9. Observability and reliability

- [ ] Define structured log fields and trace propagation.
- [ ] Add metrics for traffic, errors, latency, tokens, retrieval, refusal, and escalation.
- [ ] Add model-server CPU, memory, GPU, queue, and saturation metrics.
- [ ] Measure the target deployment hardware and define service-level objectives.
- [ ] Add dashboards for API, retrieval, model serving, and infrastructure.
- [ ] Add actionable alerts with owners and runbook links.
- [ ] Add startup, readiness, dependency-failure, and graceful-shutdown tests.
- [ ] Add backup schedules and automated restore verification.
- [ ] Add capacity, load, soak, and failure-recovery tests.
- [ ] Document incident severity levels and operational runbooks.

## 10. Build, deployment, and release

- [ ] Create a minimal multi-stage production container image.
- [ ] Pin the base image by digest and verify its entrypoint and command.
- [ ] Generate and store an SBOM for every release image.
- [ ] Sign and scan release images and model artifacts.
- [ ] Add database migration and rollback controls.
- [ ] Define environment-specific configuration without shared mutable image tags.
- [ ] Implement CI/CD with build, test, scan, staging, approval, and production stages.
- [ ] Deploy immutable versions of the application, model, adapter, prompt, and index manifest.
- [ ] Add staged rollout, smoke tests, health gates, and automatic rollback.
- [ ] Test backup restoration and deployment rollback in a staging environment.
- [ ] Publish release notes, known limitations, model card, and evaluation report.
- [ ] Tag the release only after every required production gate passes.

## 11. Production acceptance

- [ ] Verify all phase exit gates in `plan.md`.
- [ ] Verify there are no unresolved critical or high-severity vulnerabilities.
- [ ] Verify quality and safety thresholds from immutable evaluation inputs.
- [ ] Verify load and reliability targets on the selected hardware.
- [ ] Verify monitoring, alerts, runbooks, backups, restore, and rollback.
- [ ] Obtain documented product, model, security, and operations approval.
- [ ] Mark the release production-ready only after every required check is complete.
