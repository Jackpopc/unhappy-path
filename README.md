# Unhappy Path

> Verify the states users meet when the happy path ends.

**English** · [简体中文](README.zh-CN.md) · [Skill instructions](SKILL.md) · [MIT](LICENSE)

A polished screen can still lose a draft, submit twice, or display stale results. Unhappy Path turns failure handling into a concrete state-and-transition matrix, then checks actual interaction and recovery when execution is available.

## When to use

- Forms need timeout, retry, and input-preservation checks.
- Search and async actions may race or display stale responses.
- A release needs targeted failure-state verification.

## Install

```sh
npx skills add Jackpopc/unhappy-path
```

Alternatively, clone this repository into a skills directory supported by your agent. The repository root is the skill folder. Discovery and invocation depend on the host; no hooks, background services, telemetry, or bundled model access are installed.

## Quick start

In a host supporting explicit skill invocation:

```text
$unhappy-path
The form works on the happy path. Check timeout, double submit, expired login, and whether input survives a retry.
```

Provide the minimum relevant artifacts, using synthetic or redacted data where possible. The workflow follows the user's language and the capabilities actually available in the host. Use the host's equivalent invocation if dollar-prefixed skills are unsupported.

## How it works

| Stage | Action |
|---|---|
| Map | Choose the user task and establish its state/recovery contract. |
| Inject | Introduce one scoped failure in an authorized test environment. |
| Observe | Perform the interaction and inspect UI plus network/test evidence. |
| Recover | Restore conditions and verify the retry and normal flow. |

## Example outcome

Saving a catalog item returns an injected 503. The audit verifies that loading ends, the draft remains, an accessible error appears, and a later retry succeeds.

```text
Draft → Save → 503
Expected: draft retained; actionable error; loading resolved
Recovery: restore route → Retry → saved state
Backend idempotency: requires separate persistence evidence
```

This is an illustrative synthetic outcome, not an observed customer result or a model-performance claim.

## Deliverables

| Artifact | Contents |
|---|---|
| Scenario matrix | Initial state, fault, action, expectation, and recovery. |
| Executed findings | Reproduction steps and browser/test observations. |
| Verification | Retested failure path and normal flow when a fix is made. |

## Requirements and boundaries

Executed audits need an accessible test application and browser automation or a test runner. Playwright is one supported approach, not a bundled dependency. Without execution, the output is labelled static review.

Requires an accessible application and a browser or test runner for executed findings. A static review is labelled as such.

A screenshot proves a moment, not a transition. A disabled button or request count does not prove backend idempotency. Fault handlers must be scoped and cleaned up; live purchases and messages need their own authorization.

## Verification and evaluation

[evals/cases.json](evals/cases.json) provides six synthetic trigger and behavior cases with observable acceptance criteria. Evaluate them in fresh sessions against a no-skill baseline using the same model and tools. Record actual outcomes separately from expected checks. Cross-model behavioral evaluation has not been claimed.

[Browser testing guide](references/browser-testing.md) · [Synthetic state matrix](examples/state-matrix.md)

## Privacy and authorization

Share only what the task requires. Redact credentials, personal identifiers, private hosts, local absolute paths, and sensitive screenshots or logs. Keep raw traces and generated reports out of public version control. Existing task authorization is preserved; the skill does not grant permission for unrelated external actions.

All examples in this repository are synthetic. Optional Python helpers use the standard library and do not make network requests.

## Contributing

Include a minimal redacted reproduction, expected versus observed behavior, and relevant host/tool versions. For instruction changes, update both READMEs and the affected evaluation cases. Avoid adding universal rules from a single unexplained failure.

Related: [break-my-tests](https://github.com/Jackpopc/break-my-tests) · [architecture-craft](https://github.com/Jackpopc/architecture-craft).

## License and attribution

Original instructions, examples, and helper code by [Jackpopc](https://github.com/Jackpopc), licensed under [MIT](LICENSE). Referenced methods, standards, tools, and trademarks retain their respective rights. No affiliation, endorsement, or certification is implied.
