# MPRE-10 QA Summary

## Scope & Architecture Impact

- Requested behavior: make `underwriting.approved` webhook handling idempotent by `application_id` + `event_id`, so concurrent/retried deliveries do not provision multiple gateway MIDs or send duplicate welcome emails.
- No production files or tests were changed. This repository is Hoppscotch; searches found no merchant-underwriting webhook, `application_id`/`event_id` handling, MID provisioning, or gateway merchant records. The backend's onboarding module concerns self-hosted infrastructure configuration, not merchant onboarding.
- Repository guidance limits code changes to `packages/hoppscotch-common` and `packages/hoppscotch-selfhost-web`. Implementing this server-side provisioning behavior here would both have no relevant integration point and violate that scope.
- This artifact records the mismatch and implementation/QA handoff. No public interfaces or types changed. The issue should be routed to the repository containing the underwriting webhook consumer before implementation.

## Guardrail & Security Check

- No application code, tests, dependencies, or credentials were added or modified. The artifact contains no secrets or customer data.
- No unrelated Hoppscotch behavior was changed. UI and design tokens are not applicable because this is a backend webhook issue.
- A correct implementation should use a shared durable idempotency store with an atomic unique claim for `(application_id, event_id)`. MID creation and welcome-email dispatch should be coordinated transactionally or through an outbox so a crash/retry cannot produce only one of those side effects twice.

## Verification & Test Execution

- Repository searches executed:
  - `rg` for `underwriting|application_id|event_id|merchant|MID|applicationId|eventId` in `packages/hoppscotch-common` and `packages/hoppscotch-selfhost-web`: no matching implementation.
  - `rg` for `webhook|Webhook` in `packages/hoppscotch-backend/src`: no matching webhook implementation.
  - A broader repository search found only unrelated credential-redaction references to the word `idempotency`; no merchant or underwriting flow was found.
- No package tests, type checks, or builds were run: there is no relevant implementation in this repository to test, and changing unrelated packages would not validate MPRE-10.
- Suggested coverage for the owning service:
  - Unit tests for first delivery, exact duplicate `(application_id, event_id)`, same event ID on a different application, and different event IDs on the same application.
  - Concurrent integration tests against the actual shared idempotency store with separate consumer instances/processes; assert exactly one MID and one welcome-email outbox event and successful duplicate acknowledgments.
  - Retry after the observed >3-second processing latency and within the CRM's 5-second retry window; also cover a still-running request past any lock lease, stale/in-progress claim recovery, and retry after a transient failure.
  - Verify declined/unauthorized or invalid approval events cannot provision a MID or send a welcome email. Do not treat a distinct approved event/application as a duplicate solely because the EIN matches unless an explicit business rule requires it.
  - Verify idempotency-store failure returns a retryable failure rather than falsely acknowledging work, so onboarding is not silently dropped; verify repeated delivery after successful processing returns the contractually required `200 OK`.

## 1-Pass Readiness & Risk Assessment

- Implementation is **blocked pending the correct repository/service**. This Hoppscotch checkout cannot satisfy the acceptance criteria without adding an unrelated merchant-provisioning system.
- Human engineering should confirm the owning webhook consumer, its shared datastore and transaction/outbox mechanism, the idempotency-record retention policy, and whether duplicate in-progress requests can safely receive `200 OK` immediately under the CRM contract.
- QA should verify the concurrent duplicate and retry scenarios against multiple consumer instances, including exactly-once MID creation and welcome-email scheduling. Product/underwriting review should confirm decline behavior and the policy for distinct applications sharing an EIN.
- No staging or E2E checks were possible here. Manual validation remains necessary in the owning service's underwriting sandbox with induced latency and CRM retries.
