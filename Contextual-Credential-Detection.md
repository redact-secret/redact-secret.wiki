# Contextual credential detection

**State: current**

## What it does and why

The scanner detects likely credentials that lack a provider-specific shape by requiring credential-bearing names or syntax. This covers common configuration assignments, authorization headers, and passwords embedded in supported connection URLs without treating every random-looking string as a secret.

## How it works

The contextual detector normalizes selected key names, bounds value length, excludes common references and placeholders, and uses Shannon entropy only to adjust confidence. A separate structural detector selects only the original, undecoded password portion of a supported `user:password@host` URL. It validates percent escapes, bracketed IPv6 hosts, and numeric ports without transforming source offsets. The shared pipeline resolves any overlap in favor of more specific provider evidence.

## Supported now

- High-signal assignments such as `API_KEY=SYNTHETIC_REVOKED_FEATURE_VALUE`, including supported JSON-, YAML-, camelCase-, dotted-, and kebab-style names.
- Conservative handling of ambiguous names such as `credential` and `signing_key`.
- Basic and Token authorization header credentials.
- Encoded or unencoded password spans in PostgreSQL, MySQL, MariaDB, MongoDB, Redis, and AMQP URL variants, including valid bracketed IPv6 hosts and numeric ports.
- Deterministic entropy calculation over Unicode code points as a supporting exported helper.

## Planned or considered

- **current:** The shared [detector conformance corpus](https://github.com/omiologic/secret-scan/blob/main/test/conformance/README.md) records assignment, authorization, connection-string, exclusion, overlap, boundary, and adversarial behavior.
- **unknown:** The timing and scope of broader URI schemes or naming conventions remain undefined.

## Boundaries and tradeoffs

The generic name `token`, entropy-only text, environment/file references, placeholders, host-only URLs, malformed percent escapes or authorities, and unsupported URL schemes do not trigger findings. Connection scanning accepts only ASCII userinfo syntax and a fixed scheme allowlist, does not decode encoded placeholders, and abandons oversized authorities. These choices reduce false positives and bound work, but can miss non-ASCII, unusually long, nonstandard-host, or unsupported credentials; an encoded placeholder can still be classified because its bytes are intentionally not decoded. Entropy is not evidence of credential liveness.

Medium-confidence contextual findings default to `warn`, so their text is unchanged unless a consumer supplies a stricter policy. Findings and errors do not include the matched value.

## Evidence and references

- Source: [contextual assignments and authorization](https://github.com/omiologic/secret-scan/blob/main/src/detectors/generic-token.ts), [connection strings](https://github.com/omiologic/secret-scan/blob/main/src/detectors/connection-string.ts), and [entropy helper](https://github.com/omiologic/secret-scan/blob/main/src/entropy.ts)
- Tests: [conformance corpus](https://github.com/omiologic/secret-scan/blob/main/test/conformance/README.md), [conformance runner](https://github.com/omiologic/secret-scan/blob/main/test/conformance/conformance.test.ts), [contextual and boundary coverage](https://github.com/omiologic/secret-scan/blob/main/test/detectors/contextual.test.ts), [contextual false positives](https://github.com/omiologic/secret-scan/blob/main/test/false-positives/contextual.test.ts), and [entropy behavior](https://github.com/omiologic/secret-scan/blob/main/test/detectors/entropy.test.ts)
- Architecture: [structural detectors](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#structural-detectors), [context detectors](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#context-detectors), and [entropy heuristic](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#entropy-heuristic)
- Completed work item: `secret-scan-00004`
- Completed work item: `secret-scan-00008`
