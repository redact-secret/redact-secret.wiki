# Policy controls

**State: current**

## What it does and why

Policy maps each finalized detection to `allow`, `warn`, `redact`, or `block` without changing how detection works. Browser UX and authoritative server enforcement can therefore take different actions over identical findings.

## How it works

After overlap resolution, `scan` passes immutable, plaintext-free finding metadata and deterministic list position to the selected `SecretPolicy`. The returned action becomes part of the public finding. `scanAndRedact` evaluates each finding once and then applies redaction behavior.

## Supported now

- A default policy that blocks private-key findings.
- Default redaction for known providers, Bearer/JWT, authorization, connection credentials, and other high-confidence findings.
- Default warnings for other medium- and low-confidence findings.
- Consumer-supplied policies, including different browser and server policies.
- Sanitized failures when policy evaluation throws or returns an invalid action.

## Planned or considered

- **planned:** Incremental scanning semantics (work item `secret-scan-00010`) and their implementation (work item `secret-scan-00011`) will define and prove exactly-once policy evaluation for finalized streamed findings.
- **proposed:** Framework-specific wrappers may live outside the core after common abstractions stabilize; no implementation commitment exists.

## Boundaries and tradeoffs

The policy receives metadata, not input or matched plaintext, so it cannot evaluate credential liveness or content beyond classification, confidence, and ranges. A `block` action is a result for the consuming application to enforce; the library does not reject a request by itself. Redaction replaces `block` ranges when sanitized text is requested, while `warn` and `allow` ranges remain unchanged.

Client policy is not authoritative. Server applications must scan and enforce policy before unsafe logging, persistence, context construction, or model/tool invocation.

## Evidence and references

- Source: [default policy](https://github.com/omiologic/secret-scan/blob/main/src/policy.ts), [policy evaluation](https://github.com/omiologic/secret-scan/blob/main/src/scan.ts), and [policy types](https://github.com/omiologic/secret-scan/blob/main/src/types.ts)
- Tests: [default/custom policy, action, and failure behavior](https://github.com/omiologic/secret-scan/blob/main/test/integration/policy-redaction.test.ts)
- Architecture: [policy evaluation](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#policy-evaluation), [client/server model](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#clientserver-model), and [server integration](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#server-integration)
- Completed work item: `secret-scan-00005`
