# Policy and actions

🌐 **English** · [한국어](Policy-and-Actions-KO)

Detection says what a range looks like. **Policy** decides what to do about it. Every finding gets exactly one of four actions:

| Action | Text in `scanAndRedact` output | Meaning for the application |
|---|---|---|
| `block` | Replaced with a placeholder | Do not let this input proceed. The application must enforce this. |
| `redact` | Replaced with a placeholder | Safe to proceed with the sanitized text |
| `warn` | **Unchanged** | Surface to a user or reviewer; no rewrite |
| `allow` | **Unchanged** | Known and accepted; report only |

## Default policy

The built-in policy runs in Rust and depends only on the finding's type and confidence:

```mermaid
flowchart TD
    F["Finding<br/>type + confidence"] --> Q1{"type is<br/>private_key?"}
    Q1 -- yes --> BL(["block"])
    Q1 -- no --> Q2{"Always-redact type?<br/>provider tokens, bearer,<br/>JWT, connection string, OTP"}
    Q2 -- yes --> RD(["redact"])
    Q2 -- no --> Q3{"confidence<br/>is high?"}
    Q3 -- yes --> RD
    Q3 -- no --> WN(["warn"])
```

1. **`private_key` → `block`**, always.
2. **Known credential types → `redact`**, at any confidence. This covers the provider tokens, `bearer_token`, `authorization_credential`, `jwt`, `connection_string_password`, and `otpauth_secret`. The list is [`ALWAYS_REDACT_TYPES`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/policy.rs).
3. **Everything else → `redact` at `high` confidence, `warn` otherwise.** This mainly covers contextual findings (`contextual_secret`) and a few deliberately **confidence-gated** provider types: Twilio auth token and API key secret, Datadog API and application keys, and New Relic license key. Their formats are too weak alone to redact at medium confidence.

In practice:

- `api_key=<long random value>` is redacted.
- `password=hunter2xyz` gets a warning.
- A GitHub token is always redacted.

## Custom policies

A custom policy is a function over safe metadata. It never sees the input or the matched text.

```ts
// JavaScript
const serverPolicy: SecretPolicy = {
  evaluate(finding, context) {
    if (finding.type === "private_key") return "block";
    return finding.confidence === "low" ? "warn" : "redact";
  },
};
scanAndRedact(text, { policy: serverPolicy });
```

```python
# Python
def server_policy(finding, context):
    return "redact"

redact_secret.scan_and_redact(text, policy=server_policy)
```

Rust implements the `Policy` trait. Each call receives:

- **the finding:** `id`, `type`, `detector`, `confidence`, `obfuscation`, `start`, `end`
- **the context:** `findingIndex`, the zero-based position among findings, and `findingCount`, the total for the input. Incremental sessions omit `findingCount`, because the total isn't known yet.

The policy is called **exactly once per finding**, after overlap resolution. In incremental sessions, it is called once when a finding becomes final.

### What a policy can and cannot do

- It **can** make actions stricter or looser: redact every finding, block all provider tokens, or allow a type your system tolerates.
- It **cannot** add findings. A policy that returns `redact` for everything still redacts only what detectors found.
- It **cannot** change which candidate won an overlap. Overlap resolution uses the fixed default classification, so the same finding is selected under every policy (see [Overlap resolution](Overlap-Resolution#policy-does-not-affect-the-winner)).
- It **cannot** see plaintext, so it cannot judge liveness or content beyond the metadata.

### Failure

If a policy throws, the call fails with `POLICY_FAILURE`. If it returns something other than the four actions, the call fails with `INVALID_POLICY_ACTION`. Both use a fixed message and never forward the callback's own error text. There is no partial result. Stop downstream processing, and never fall back to the raw input.

## Browser and server policies

Because detection is identical everywhere, one input produces the same findings in the browser and on the server. Only the policy differs:

- **Browser:** often gentler. It warns the user, or redacts to keep plaintext on the device.
- **Server:** authoritative. It redacts or blocks before logging, storage, or model context.

See [Trust model](Trust-Model) and [Safe integration patterns](Safe-Integration-Patterns).

## Enforcing `block`

The library does not throw on `block`. Check the actions yourself:

```ts
const result = scanAndRedact(request.content, { policy: serverPolicy });
if (result.findings.some((f) => f.action === "block")) {
  throw new Error("Blocked sensitive input");
}
```

In the [adapters](Integrations#how-adapters-fail), a `block` finding replaces the **entire** logged value with `[REDACTED:BLOCKED]`, not just the span.

## Sources

- [ARCHITECTURE.md: Detection and policy separation](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#detection-and-policy-separation)
- Guides: [JavaScript](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/javascript.md), [Python](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/python.md), [Rust](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/rust.md), [Safe integration](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/safe-integration.md)
- Source: [`policy.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/policy.rs), [`types.ts`](https://github.com/redact-secret/redact-secret/blob/main/packages/javascript/src/types.ts)
