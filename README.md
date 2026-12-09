# Reliable Commerce Backend Engine

A personal engineering portfolio project exploring transactional outbox and asynchronous event delivery patterns for commerce backends.

## Current public scope

This repository contains a Python publisher component illustrating how database-backed outbox records can be selected and delivered to a Redis queue.

The published code includes:

- SQLAlchemy-based selection of eligible outbox records using row-level locking and `SKIP LOCKED`.
- Redis queue publishing with event identifiers.
- Retry scheduling and dead-letter state transitions following publishing failures.
- Logging and metrics instrumentation calls.

## Design objectives

The broader design explores how durable database records, asynchronous event delivery, retry mechanisms, and observability can support reliable order-processing workflows.

These are architectural objectives rather than guarantees of production behavior.

## Scope and limitations

The current public repository is a partial implementation. Database models, supporting modules, API handlers, workers, deployment configuration, and tests are not included.

This snapshot is not a standalone runnable backend. For example, a failure between Redis enqueue and database commit may result in duplicate event delivery.

The published code does not establish end-to-end reliability, unconditional data durability, exactly-once processing, or automatic recovery under every failure scenario.

Additional implementation and verification would be required before production adoption.
