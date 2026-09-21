# Non-goals and limitations

🌐 **English** · [한국어](Non-Goals-and-Limitations-KO)

This page covers what Redact Secret does not do, either by design or because of how it works. Read it before relying on the library for a security decision.

## Non-goals

These are out of scope by design. Other tools may wrap or follow Redact Secret to provide them, but they must not weaken the deterministic core or add a second detector.

| Not provided | Why |
|---|---|
| **Live credential validation** (calling the provider to check a key works) | The core does no network I/O, so the same input always gives the same answer. A finding means "looks like a credential", not "is live". |
| **Credential storage, management, or rotation** | That is a vault's job. Redact Secret guards the text path, not the credential path (see [Trust model](Trust-Model)). |
| **Complete data-loss prevention** | It detects credentials only. It has no PII detection, prompt-injection analysis, or organization data policy. |
| **Repository-history scanning** | The CLI scans text and files you give it. It does not walk directories or git history. Use a repository scanner for that. |
| **UI components, web-framework middleware, model or tool invocation** | The core has no host I/O. Integrations live in [adapters and examples](Integrations). |
| **Enforcing `block`** | The library reports `block`, and the application decides what blocking means. |
| **Go binding, C ABI, or a non-Rust fallback detector** | One implementation, one conformance contract (see [Design principles](Design-Principles#one-implementation)). |

## Limitations of the detection approach

### Precision-first means some real secrets are missed

Detection relies on structure: prefixes, lengths, alphabets, URI schemes, and named assignments. As a result, it can miss:

- **truncated or unusually short** credentials, including short development keys
- **new or variant formats** a provider introduced after its grammar was frozen
- **unsupported families**, listed with reasons in the [support matrix](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md#unsupported). Examples: AWS secret access keys, which have no stable prefix, and Stripe webhook secrets.
- **random-looking values with no context.** Entropy is only a supporting signal, and the bare name `token` is ignored.

### Input is not decoded or folded

Detection runs on the text as written, after removing invisible characters. It does not:

- decode base64, base64url, percent-encoding, backslash escapes, or hex. A base64-encoded service-account key is missed while the same JSON in plaintext is caught. [Deferred with reasons](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-defer-encoded-input-decoding.md).
- match confusable or homoglyph characters (UTS #39)
- fold unusual whitespace such as no-break or ideographic spaces
- decode Unicode Tags-block characters back to ASCII. It removes them instead.

Decoding would change both the lexical meaning and the original coordinates that redaction depends on. Each exclusion is tracked for possible future work.

### Some false positives are accepted

- Synthetic text that imitates a supported format still matches. Detection cannot tell a real credential from a convincing fake.
- A harmless value assigned to a credential-like name can be flagged. For example, README prose such as `password= followed by…` gets a medium-confidence `warn`. This is kept on purpose because a weak real password has the same shape. See [Tradeoff philosophy](Tradeoff-Philosophy#recall-wins-password-in-prose).

### An empty result is not a clean bill of health

No findings means no supported pattern matched, under this version and detector profile. It does not certify that the text is secret-free.

## Operational limitations

- **Default bounds:** whole-input calls fail closed above 64 MiB of input or 50,000 findings. Raise them explicitly if you need more. The library bound is a backstop; servers must still bound transport, output, concurrency, and memory.
- **`warn` and `allow` leave text unchanged.** Redacted output only removes `redact` and `block` spans. Successful redaction does not mean every detected range was removed.
- **Client scanning is not enforcement.** Anyone can bypass a client. The server must rescan.
- **Custom extensions are trusted code.** A custom detector sees plaintext. The library cannot stop a malicious extension from leaking it.
- **CLI edge cases:** a failed stdin run can leave a partial sanitized prefix on stdout. A single very long line may pass as a file but fail on stdin because of streaming limits.
- **Pre-release:** every package is `0.1.0` beta. The public API can still change between betas, and only three credential families have reached `stable` evidence so far. Those three are not yet reflected in the core's pinned matrix (see [Supported credentials](Supported-Credentials#why-stable-is-rare)).

## Sources

- [ARCHITECTURE.md: Deliberate exclusions](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#deliberate-exclusions)
- [Detection reference: False positives and false negatives](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/detection.md#false-positives-and-false-negatives)
- [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md)
- Decisions: [Normalize invisible characters before detection](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-normalize-invisible-characters-before-detection.md), [Defer encoded-input decoding](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-defer-encoded-input-decoding.md)
