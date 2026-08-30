# Known-format credential detection

**State: current**

## What it does and why

The scanner recognizes credential families with distinctive structure so applications can catch high-confidence secrets before logging, persistence, model context, or tool invocation. Specific shapes provide stronger evidence than randomness alone and reduce unnecessary redaction of ordinary identifiers.

## How it works

Independent detectors emit a type, confidence, specificity, and original-input range. The shared [detector pipeline](Deterministic-Scanning-and-Detector-Extensions) validates those candidates and chooses one finding when formats overlap; for example, a JWT inside a Bearer header resolves to the JWT finding.

## Supported now

- Complete PEM-style private-key blocks.
- AWS access-key IDs with `AKIA` or `ASIA` prefixes.
- GitHub classic and fine-grained token shapes.
- Three-segment JWTs with encoded JSON-object-style header and payload prefixes.
- Bearer credentials.
- Recognized OpenAI and versioned Anthropic API-key shapes.

The detector-level Anthropic shape is recognized, but its `sk-` prefix also
matches the current broader OpenAI pattern. At the public pipeline boundary,
equal-specificity overlap and registry order therefore classify that span as
`openai_api_key`. The conformance corpus records this current behavior so a
future precedence change is deliberate rather than accidental.

The default policy blocks private-key findings and redacts the other known formats. Detection itself remains separate from that policy decision.

## Planned or considered

- **current:** The shared [detector conformance corpus](https://github.com/omiologic/secret-scan/blob/main/test/conformance/README.md) makes supported, excluded, boundary, overlap, and adversarial behavior explicit.
- **planned:** Evidence-based qualification of additional provider token families (work item `secret-scan-00009`) includes resolving ambiguous provider-family precedence.
- **unknown:** Which additional provider families will satisfy the documentation, precision, and maintenance criteria is intentionally unresolved until qualification.

## Boundaries and tradeoffs

Strict prefixes, lengths, token boundaries, and complete private-key delimiters favor precision. They can miss truncated values, short development credentials, legacy or new provider variants, and valid JWTs outside the accepted shape. A match indicates a likely credential, not that it is live: the core performs no provider validation or network access.

Findings expose classification and offsets, never the matched plaintext. Client scanning is preventive UX; security-sensitive consumers must scan again on the server.

## Evidence and references

- Source: [built-in detector registry](https://github.com/omiologic/secret-scan/blob/main/src/detectors/index.ts), [private key](https://github.com/omiologic/secret-scan/blob/main/src/detectors/private-key.ts), [AWS](https://github.com/omiologic/secret-scan/blob/main/src/detectors/aws.ts), [GitHub](https://github.com/omiologic/secret-scan/blob/main/src/detectors/github.ts), [JWT](https://github.com/omiologic/secret-scan/blob/main/src/detectors/jwt.ts), [Bearer](https://github.com/omiologic/secret-scan/blob/main/src/detectors/bearer-token.ts), [OpenAI](https://github.com/omiologic/secret-scan/blob/main/src/detectors/openai.ts), and [Anthropic](https://github.com/omiologic/secret-scan/blob/main/src/detectors/anthropic.ts)
- Tests: [conformance corpus](https://github.com/omiologic/secret-scan/blob/main/test/conformance/README.md), [conformance runner](https://github.com/omiologic/secret-scan/blob/main/test/conformance/conformance.test.ts), [positive and boundary coverage](https://github.com/omiologic/secret-scan/blob/main/test/detectors/known-formats.test.ts), [false positives](https://github.com/omiologic/secret-scan/blob/main/test/false-positives/known-formats.test.ts), and [regex safety](https://github.com/omiologic/secret-scan/blob/main/test/detectors/regex-safety.test.ts)
- Architecture: [known-format detectors](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#known-format-detectors), [conflict resolution](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#conflict-resolution), and [public result safety](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#public-result-safety)
- Completed work item: `secret-scan-00003`
