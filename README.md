# GuestNode — Architecture & Engineering Case Study

GuestNode is a multi-tenant AI operations platform built for hospitality teams. It automates repetitive guest communication and internal operational triage without compromising tenant data isolation or reliability when upstream LLM APIs fail.

> **Note:** The full production codebase and prompts are kept private as commercial IP. I am happy to walk through the live application, database policies, and source code during technical interviews.

## The Operational Problem

Hospitality teams deal with fragmented requests across bookings, front-desk handovers, and maintenance issues. Standard AI prototypes break down quickly in live environments because:
- Multi-tenant data can leak across properties if isolation relies only on application-layer filters.
- Slow or malformed LLM responses block the user interface and disrupt floor operations.
- Prompt changes introduce silent regressions when there are no automated checks.

## Architecture Overview

    Client Request
      -> Next.js Edge Ingest (Immediate Ack)
      -> Async Background Worker
      -> LLM Call (Strict Timeout)
      -> Schema Validation (Pydantic / Zod)
           |-- Valid Output ----------> PostgreSQL (RLS)
           +-- Timeout / Invalid -----> Deterministic Fallback -> PostgreSQL (RLS)

## Key Engineering Decisions

- **Database-level tenant isolation (PostgreSQL RLS):** Tenant boundaries are enforced directly in PostgreSQL using Row-Level Security policies rather than trusting application-layer `WHERE` clauses alone.
- **Defensive LLM pipelines:** All model outputs are validated against strict schemas (Pydantic / Zod). If an upstream API times out, throttles, or returns malformed data, the request degrades gracefully to a deterministic fallback path instead of freezing the UI.
- **Decoupled request handling:** Long-running AI tasks are pushed off the critical request path so the frontend stays responsive under load.
- **Testing & observability:** Critical workflows and edge cases are covered by automated `pytest` suites and structured request logs for root-cause tracing.
- **Self-hosted infrastructure:** Deployed and hardened on bare-metal Ubuntu Linux with Docker, firewall rules, and bot protection.

## Core Tech Stack

- **Frontend / Edge:** TypeScript, Next.js, React
- **Backend & Validation:** Python, Node.js, Pydantic, Zod
- **Database & Security:** PostgreSQL, Supabase (Row-Level Security)
- **Testing & Infra:** pytest, Docker, Ubuntu Linux
