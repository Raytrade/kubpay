# KubPay Production Readiness Audit

**Repository:** Raytrade/kubpay  
**Reviewed branch:** main  
**Review date:** 2026-12-19  
**Scope:** Static review of the Go API, SQL migration, deployment configuration, runbook, and available unit tests. This is not a penetration test, live integration test, or regulatory certification.

## Executive assessment

KubPay has a working backend foundation: Go/Gin API, PostgreSQL persistence, bcrypt/JWT authentication, Paystack bank resolution and payout integration, webhook signature verification, idempotency storage, Docker packaging, Railway configuration, and focused unit tests.

It is not yet production-certified. The current repository is backend-only in the files inspected; a customer web app and operations/admin dashboard were not found. The financial core needs stronger accounting invariants and payout recovery semantics before live funds are enabled.

## Findings

### Critical — Mutable wallet balances are not a complete accounting ledger

The `wallets` table stores mutable `available_kobo` and `reserved_kobo` values. `ledger_entries` records selected payout events but is not a complete double-entry journal. This makes the journal insufficient as the authoritative source for financial balances and audit reconstruction.

**Remediation:** introduce immutable journal transactions and debit/credit postings; enforce balanced postings in one database transaction; make available/reserved balances derived from posted account movements or maintain them only as transactionally updated, independently reconciled projections. Add unique posting keys and immutable correction/reversal entries. Never edit historical postings.

### Critical — Payout UNKNOWN/failure recovery can release funds prematurely

The payout executor marks transport/response ambiguity as `UNKNOWN`. The webhook failure path treats non-terminal states, including `UNKNOWN`, as releasable reservations. A transfer may have been accepted by the provider even if the API response was lost.

**Remediation:** do not release funds for ambiguous outcomes. Query provider status by the stable transfer reference and reconcile before changing the reservation. Implement an explicit state machine with guarded transitions and a durable retry/reconciliation worker. A definitive provider failure may release the reservation exactly once.

### Critical — Webhook event recording and financial processing are separate transactions

The webhook handler inserts the event row, then processes the financial transition separately. If processing fails, the event row remains recorded. The handler currently attempts processing again on delivery, but it does not have a durable pending/processed/failed inbox state or an atomic event-to-posting transaction.

**Remediation:** persist verified events as an inbox with processing state; atomically claim events and commit state transition plus journal postings; retry failures safely. Verify provider reference, amount, currency, and expected payout state. Add tests for duplicate, reordered, delayed, and conflicting events.

### High — Registration can create a user without a wallet

User insertion and wallet insertion are separate database operations.

**Remediation:** create both within one SQL transaction, enforce uniqueness and rollback on either failure.

### High — Idempotency keys are not bound to request payloads

A repeated key returns the original response without verifying that the new request has the same canonical payload.

**Remediation:** store a cryptographic request hash with the idempotency key. Return the original response only for a matching hash; reject key reuse with a different payload. Define retention and concurrent-request behavior.

### High — Daily payout limit and provider execution need durable controls

The payout execution is launched in an in-process goroutine after the request/approval commits. A process restart can strand a payout in PROCESSING. Daily limits should also be explicitly defined for the business timezone and reconciled against terminal outcomes.

**Remediation:** use a durable outbox/job queue, worker leases, retry policy, dead-letter handling, and reconciliation. Make external provider calls idempotent using stable references. Define daily limit timezone and reservation policy.

### High — Authorization and account security need hardening

JWT role claims can become stale after role changes. The code review did not establish account lockout/rate limiting, token revocation, MFA for privileged users, or strong secret validation.

**Remediation:** check current account status/role for privileged actions, add token/session revocation, login and registration throttles, MFA for administrators, password reset controls, and minimum secret entropy validation. Keep founder/admin provisioning out of public registration.

### High — Administrative financial actions need stronger audit controls

Payout approval/rejection should record the authenticated administrator, reason, timestamp, previous state, and resulting state. Approval and rejection need explicit guarded transitions and separation-of-duties policy where appropriate.

**Remediation:** append-only audit events for all privileged and financial state changes; prevent self-approval where required; require step-up authentication for sensitive operations.

### Medium — API input and operational controls

Add request body limits, strict validation for account and bank identifiers, pagination, consistent error contracts, request correlation IDs, structured logs with sensitive data redaction, timeouts, and rate limits. Avoid logging account credentials, tokens, or provider secrets.

### Medium — Deployment documentation is inconsistent

The Docker entrypoint applies the migration at startup, while the deployment runbook says migrations are not automatically executed. This needs one authoritative migration strategy, with controlled migration execution and rollback planning.

### Missing — Customer and operations interfaces

The inspected repository has no identifiable customer-facing frontend or administrative web console. A separate web application is needed for onboarding, wallet overview, funding, transfers, transaction history, support, and operational review.

## Recommended delivery sequence

1. **Financial safety:** double-entry journal, atomic wallet operations, payout state machine, webhook inbox, reconciliation, idempotency payload binding.
2. **Security:** authentication hardening, authorization, admin MFA, rate limits, audit trails, secret management, dependency and container scanning.
3. **API/product completeness:** funding/deposit flows, transaction pagination, notifications, customer profile/KYC states, support and dispute workflows.
4. **Web application:** responsive customer dashboard and role-protected operations console, integrated with documented API contracts.
5. **Quality and deployment:** unit/integration/contract tests, PostgreSQL concurrency tests, Paystack sandbox tests, CI gates, migrations, backups, monitoring and incident runbooks.
6. **Controlled launch:** sandbox sign-off, reconciliation evidence, operational procedures, legal/compliance review, partner approvals, then limited production pilot.

## Launch gates

Do not enable live payouts until the ledger invariants, ambiguous transfer reconciliation, webhook replay/order tests, authorization tests, provider sandbox tests, database backup/restore, alerting, and operational sign-off have passed.

This audit is based on static source inspection. No claim is made that the application was built, deployed, penetration-tested, or connected to a live Paystack account during this review.
