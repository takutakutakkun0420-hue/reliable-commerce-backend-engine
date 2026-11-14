# Reliable Commerce Backend Engine

> A production-grade backend that guarantees no data loss and automatic recovery under system failure.

---

## What this system guarantees

* **No data loss under Redis failure**
  Orders are committed in PostgreSQL with a **transactional outbox**.
  Even if Redis is unavailable, no data is dropped — events are retried or safely moved to a terminal state.

* **Automatic recovery from partial failure**
  When Redis or workers recover, the system **automatically resumes processing** without manual intervention.

* **Idempotent request handling**
  All writes require an **Idempotency-Key**.

  * Same key + same payload → same response
  * Same key + different payload → **409 Conflict**

* **Observable by design**

  * Structured JSON logs (`structlog`)
  * Prometheus metrics (`/metrics`)
  * Health checks (`/healthz`, `/readyz`)

---

## Why this matters

This system is built for environments where **failure is inevitable**.

It guarantees:

* No lost orders
* No duplicate processing
* No silent failure
* Deterministic recovery behavior

This is critical for:

* **E-commerce platforms**
* **Payment systems**
* **Financial pipelines**
* **Event-driven architectures**

---

## Target Use Cases

This system can be directly used in:

* E-commerce order processing systems
* Payment and transaction pipelines
* Event-driven microservices
* Systems migrating from unreliable queue-based architectures

Ideal for:

* SaaS startups handling async workflows
* Fintech platforms requiring strict consistency
* Teams experiencing message loss or duplicate processing

---

## Architecture

```text
Client → API → DB (transaction)
                ↓
            Outbox
                ↓
         Publisher → Redis
                ↓
             Worker
                ↓
        External Systems
                ↓
               DB
