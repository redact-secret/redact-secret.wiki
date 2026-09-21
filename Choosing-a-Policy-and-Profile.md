# Choosing a policy and profile

🌐 **English** · [한국어](Choosing-a-Policy-and-Profile-KO)

You make two choices when you integrate:

- The **policy** decides what happens to each finding.
- The **detector profile** decides which detectors run.

Neither changes what the other does.

## Policy

### Start from the default

The default policy is a reasonable general setting:

| Finding | Default action |
|---|---|
| Private key | `block` |
| Provider tokens, `Bearer`/`Basic`/`Token` credentials, JWTs, connection-string passwords, OTP seeds | `redact` at any confidence |
| Contextual assignments and confidence-gated provider types (Twilio, Datadog, New Relic license key) | `redact` at `high`, `warn` at `medium` or `low` |

Its main property is that it **does not rewrite text on weak evidence**. Something like `password: followed by the token` in documentation prose is warned about, not replaced. See [Policy and actions](Policy-and-Actions#default-policy).

### When to change it

| Situation | Suggested policy | Why |
|---|---|---|
| **Logs, traces, telemetry** | Redact everything detected (`() => "redact"`), keep `block` for private keys if you want to count them | A false positive costs a placeholder in a log line. A miss costs a leaked secret in a system many people read. |
| **Model and tool context** | Redact everything detected, and block private keys | Model context is copied, cached, and echoed. Err toward removal. |
| **Persistent user content** (chat history, tickets) | Default policy plus user confirmation on `warn` | Rewriting what users wrote is visible and annoying. Let them resolve medium-confidence cases. |
| **Browser pre-submit check** | Default, or even gentler (`warn` on everything, so the user decides) | It is UX. The server enforces. |
| **Server enforcement** | Stricter than the browser | This is the boundary that counts. |
| **CI / pre-commit** | CLI check mode (any finding → exit 1) | Human review is cheap at commit time. |
| **High-assurance intake** | Block any provider or private-key finding, redact the rest | Reject instead of silently sanitizing. |

A redact-everything policy in each language:

```ts
const redactAll: SecretPolicy = {
  evaluate: (f) => (f.type === "private_key" ? "block" : "redact"),
};
```

```python
def redact_all(finding, context):
    return "block" if finding.type == "private_key" else "redact"
```

### What a policy cannot do

- **It cannot add detection.** `redact` on everything still covers only what the detectors found.
- **It cannot see the value.** Decide by `type`, `detector`, `confidence`, and position only.
- **It cannot change which overlapping candidate wins.** That is fixed before the policy runs.
- **Incremental sessions** do not know the total finding count, so a policy that depends on `findingCount` works only on whole-input calls.

## Detector profile

| | `full` (default) | `common` (opt-in) |
|---|---|---|
| Detectors | All built-ins | Structural and contextual only: private keys, JWT, `Bearer`, connection URIs, `otpauth://`, named assignments |
| Bare provider token (`ghp_…` alone on a line) | Detected, `redact` | **Not detected** |
| Provider token inside `Bearer` or `api_key=` | Provider type, usually `redact` | Reported by the structural or contextual detector; may be `warn` instead of `redact` |
| New false positives vs. `full` | — | None |
| Size / speed (browser) | Baseline | About 16% smaller, 3–6× faster |
| Available in | JavaScript, Python, Rust, CLI | JavaScript (`@redact-secret/core/common`), Rust (`with_common_built_in`) |

### Use `full` when

- you are on the server or any enforcement path, which should always use `full`
- you process logs, tool output, or model context, where bare tokens are common
- you are not sure

### Consider `common` when

- the scan is **preventive only**, such as a browser pre-submit check or a small agent process, **and** a full scan happens later on the server
- bundle size or latency in the browser matters more than catching bare tokens up front

Switching is only an import change in JavaScript:

```ts
import { initialize, scanAndRedact, PROFILE } from "@redact-secret/core/common";
await initialize();
PROFILE; // "common"
```

Mixing a `full` artifact with the `common` entry point, or the other way round, fails `initialize()` with `INITIALIZATION_FAILED`. It never silently runs the wrong detector set.

## Placeholders

| Formatter | Output | Choose when |
|---|---|---|
| Default | `<SECRET_1>` | Readers do not need to know what kind of secret was there |
| Typed | `<GITHUB_TOKEN_1>` | Humans or models downstream benefit from knowing the type, e.g. "the user pasted a GitHub token" |
| Custom | Your own label, up to 256 bytes | You need a house format. Keep it unrelated to the input. |

## Sources

- [JavaScript guide: Detector profiles](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/javascript.md#detector-profiles), [Rust guide: Detector profiles](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/rust.md#detector-profiles)
- [README: Opt-in detector profiles](https://github.com/redact-secret/redact-secret/blob/main/README.md#opt-in-detector-profiles)
- [Safe integration guide](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/safe-integration.md)
