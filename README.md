# Open-Weight IT Helpdesk Assistant

A production-focused IT helpdesk assistant built with an open-weight language
model, retrieval-augmented generation, controlled response validation, and
human escalation.

> [!WARNING]
> This project is under active development and is not production-ready.
> Features described as planned have not yet passed the production gates in
> [`plan.md`](plan.md).

## Product scope

The assistant will:

- Answer questions using approved IT support documentation.
- Include citations for policy and procedural claims.
- Provide structured troubleshooting steps.
- Refuse requests outside its approved scope.
- Escalate requests when evidence is missing, conflicting, restricted, or unsafe.
- Support authenticated and authorized users.
- Produce operational metrics and auditable events.
- Version the model, adapter, data, prompts, retrieval index, and application.

## Non-goals

This project will not:

- Train a foundation model from scratch.
- Act as an unrestricted general-purpose assistant.
- Execute shell commands or infrastructure changes autonomously.
- Learn automatically from unreviewed user conversations.
- Use notebooks or Kaggle as the production runtime.
- Store credentials, private data, or model weights in Git.

## Planned architecture

```text
Authenticated client
        |
        v
    FastAPI API
        |
        +--> Request validation and authorization
        |
        +--> Permission-aware document retrieval
        |          |
        |          v
        |     PostgreSQL + pgvector
        |
        +--> Controlled prompt construction
        |
        +--> Versioned model server
        |
        +--> Response and citation validation
        |
        +--> Refusal or human escalation
        |
        v
Structured logs, metrics, traces, and audit events
```

## Repo Strurcture

configs/ Versioned application and model configuration
data/ Data documentation and safe sample data
docker/ Production container definitions
docs/ Architecture and operational documentation
notebooks/ Thin hosted-training entry points only
scripts/ Command-line entry points
src/helpdesk_llm/ Tested production package
tests/unit/ Isolated unit tests
tests/integration/ Component integration tests
plan.md Production architecture and delivery plan
todo.md Ordered production-readiness checklist
pyproject.toml Python project and tooling configuration
uv.lock Locked dependency versions
