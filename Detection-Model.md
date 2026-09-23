# Detection model

🌐 **English** · [한국어](Detection-Model-KO)

A detector looks at text and proposes **candidates**: "this range looks like credential type X, with this confidence and this kind of evidence." This page explains what counts as evidence and how confident each kind is.

What the detectors cover is listed in [Supported credentials](Supported-Credentials). This page is about how they decide.

## Evidence classes (specificity)

Every candidate carries a **specificity**, the class of evidence behind it. The classes are ordered from weakest to strongest:

| Specificity | Evidence | Examples |
|---|---|---|
| `entropy` | Randomness only. This is also the default for a candidate that declares no class, so an unclassified detector can never displace a classified one. | No built-in detector relies on this alone |
| `contextual` | A credential-like name with an assigned value | `api_key=…`, `"password": "…"`, `AWS_SECRET_ACCESS_KEY=…` |
| `structural` | Syntax that carries a credential by definition | `Authorization: Bearer …`, `Basic …`, `postgres://user:pass@host`, `otpauth://…`, a three-segment JWT |
| `provider` | An issuer-specific token format | `ghp_…`, `AKIA…`, `xoxb-…`, `sk-proj-…`, `dop_v1_…` |
| `private-key` | A complete PEM/OpenSSH private-key block | `-----BEGIN … PRIVATE KEY-----` … `-----END … PRIVATE KEY-----` |

Specificity is a key in [overlap resolution](Overlap-Resolution). When two candidates cover the same text and resolve to the same action, the more specific one wins. A GitHub token inside `Authorization: Bearer ghp_…` is therefore reported as a GitHub token, not a generic bearer credential.

## Confidence

Separately from specificity, each candidate has a **confidence**: `low`, `medium`, or `high`. It says how strongly the detector believes the match is a credential.

- **Provider and structural detectors** usually report `high`. Their grammar is strict enough that a match is strong evidence.
- **Contextual detection** varies. A long, high-entropy value assigned to a high-signal name is `high`. A short or low-entropy value assigned to the same name is `medium`.
- Some provider formats are **confidence-gated** because their grammar is weak on its own. Twilio, Datadog, and New Relic license keys are opaque hex strings recognized partly by a nearby vendor keyword. Those detectors report `medium` when the evidence is thin.

Confidence feeds the [default policy](Policy-and-Actions#default-policy). Most provider types redact at any confidence. Everything else redacts only at `high` and warns otherwise.

## Kinds of detectors

### Provider (known-format) detectors

These are grammar matchers built from each provider's documented or corroborated format: prefix, alphabet, exact or bounded length, and required token boundaries. Each family's grammar is **frozen** in a decision record once reviewed, so later changes are deliberate (see [Tradeoff philosophy](Tradeoff-Philosophy#grammar-freezes)).

Strict boundaries mean a token embedded in a longer word, or one that is truncated or too short, does not match. That favors precision over recall on purpose.

### Structural detectors

- **Private key:** requires the complete `BEGIN … END` block. A header alone or a truncated block is not a finding. The default action is `block`.
- **JWT:** three base64url segments whose header and payload decode to JSON-object prefixes.
- **Authorization:** `Bearer`, `Basic`, and `Token` credentials. Filler and placeholder values like `Bearer <token>` or `Bearer xxx` are excluded.
- **Connection strings:** PostgreSQL, MySQL, MariaDB, MongoDB, Redis, and AMQP URLs with an embedded password. Only the password portion is the finding.
- **OTP provisioning:** `otpauth://totp` and `otpauth://hotp` URIs with a base32 shared secret.

### Contextual detection

This is the `generic-token` detector. It finds a credential-like **name**, an assignment operator (`=`, `:`, and their JSON/YAML/env spellings), and a **value** on the same line.

- **High-signal names** (`api_key`, `secret`, `password`, `client_secret`, `access_token`, `aws_secret_access_key`, …) are enough on their own once the value is at least 8 characters.
- **Ambiguous names** (`auth`, `auth_token`, `credential`, `signing_key`, …) need a value of at least 16 characters that also clears an entropy threshold. Even then they report only `medium`, so the default action is `warn`.
- The bare name **`token`** is ignored. It is far too common in ordinary code.
- The value must be 8 to 4,096 characters. Longer values are left to more specific detectors.
- The value never crosses a line terminator. A key with nothing after it on its line does not steal the next line.
- **Non-secret references are excluded by full grammar:** `${VAR}`, `$(cmd)`, `%VAR%`, `{{ template }}`, `<placeholder>`, SQL bind parameters, filesystem paths, unquoted or closed-call code expressions, and secret-manager references (`op://…`, `arn:aws:secretsmanager:…`, `@Microsoft.KeyVault(…)`, `vault:…#…`, and others).

Contextual detection is the broadest detector. It is also the one that produces the accepted false positives described in [Tradeoff philosophy](Tradeoff-Philosophy#recall-wins-password-in-prose).

### Entropy

Shannon entropy of the value is used in contextual detection in two ways. For high-signal names, it decides between `high` and `medium`. For ambiguous names, it decides whether there is a finding at all. It never creates a finding without a name or structure around the value. Random-looking text with no structure or context is not reported.

## Invisible-character normalization

Before any detector runs, the core removes every code point in `Default_Ignorable_Code_Point ∪ Cf` into a scan copy. The set is derived from a pinned Unicode version, not hand-curated. It covers:

- zero-width spaces and joiners
- Trojan Source bidi controls
- Unicode Tags (used for ASCII smuggling)
- variation selectors
- Hangul fillers

Detectors match the scan copy. The finding's range is translated back so it covers the original text, including any hidden characters inside the match, and the finding reports `obfuscation: "invisible-characters"`. Redaction therefore removes the hidden characters along with the credential.

The core does **not** case-fold, apply NFKC, fold homoglyphs, fold whitespace, or decode base64, percent-encoding, or escapes. See [Non-goals and limitations](Non-Goals-and-Limitations#input-is-not-decoded-or-folded).

## The candidate contract

A detector's candidate carries a type name, confidence, specificity, and a range in the scan copy. It never carries the matched text. The pipeline rejects the entire call (`INVALID_CANDIDATE`) if a candidate:

- has a malformed type name
- has a range that is empty, out of bounds, or off a character boundary
- has matched text equal to its own type name or detector ID. This guard stops a detector from smuggling plaintext out through its metadata.

## Sources

- [ARCHITECTURE.md: Canonical processing pipeline](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#canonical-processing-pipeline)
- [Detection coverage and limits](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/detection.md)
- Source: [`types.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/types.rs) (`Confidence`, `Specificity`, `Candidate`), [`detectors/`](https://github.com/redact-secret/redact-secret/tree/main/crates/secret-scan-core/src/detectors), [`generic_token.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/detectors/generic_token.rs)
- Decisions: [Normalize invisible characters before detection](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-normalize-invisible-characters-before-detection.md), [Contextual assignment stops at the line](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md), [Exclude filler and placeholder bearer values](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md), [Exclude secret-manager references](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md)
