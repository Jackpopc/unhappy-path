---
name: unhappy-path
description: Test web application failure states and recovery transitions, including timeout, expired access, duplicate actions, and stale responses, using executable browser evidence when available.
license: MIT
---

# Unhappy Path

Exercise what happens when a user action fails, is interrupted, or is repeated. Match the user's language. Preserve the intended product flow and verify recovery, not just the appearance of an error message.

## Select the surface

Identify the application/test environment, primary user task, relevant route/API, and existing browser/test runner. Inspect code and tests before asking about facts already present.

Use existing authorized local or test environments. Do not create real purchases, send real messages, delete real user data, or inject faults into production as a side effect of a UI audit.

If no browser or executable application is available, label the work **static review** and list proposed scenarios separately from observed defects.

## Build a state/transition matrix

For the chosen flow record:
- Initial state and the action that triggers a transition.
- Fault or interruption and how it will be injected.
- Expected visible state, preserved data, and accessible feedback.
- Recovery action and expected eventual state.
- Evidence needed to distinguish a UI defect from test setup or backend behavior.

Choose relevant scenarios rather than applying every fault to every screen:
- Slow response, timeout, offline, server rejection, or partial response.
- Empty data and unusually long content.
- Login expiration or permission refusal.
- Double click, retry, reload, back navigation, or a stale response arriving after a newer one.

Do not infer server-side idempotency from a disabled button. A browser request count is not proof of the number of committed transactions.

Read [references/browser-testing.md](references/browser-testing.md) for fault-injection and evidence practices.

## Execute and observe

Establish the normal flow first. Inject one controlled fault, perform the actual user interaction, and inspect visible UI, network/test observations, and recovery.

Use semantic locators and condition-based waits. Set fault handlers before triggering the request; scope them to the target endpoint. Remove handlers and restore the environment in a finally/cleanup step.

For suspected races, control response ordering. For retries, verify that entered information survives and loading/error state resolves. For access failures, check that the user receives an actionable path without exposing sensitive content.

A screenshot shows a moment, not a successful transition. Capture steps and assertions or a trace sufficient to replay the issue. Redact tokens, personal data, private hosts, and sensitive screenshots before sharing.

## Correct when within scope

For a requested fix, change the smallest behavior that breaks the task or recovery contract. Repeat the failing scenario after the fix and check the normal flow. Do not redesign unrelated screens during a reliability audit.

## Deliver

Include the tested environment, concise state matrix, executed versus proposed scenarios, findings with reproduction/evidence, and verification. Use severity based on user impact and recoverability. State untested backend guarantees and unavailable conditions.
