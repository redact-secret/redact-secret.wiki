# Tradeoff philosophy

🌐 **English** · [한국어](Tradeoff-Philosophy-KO)

Every detector sits between two failures. A **false positive** rewrites or flags text that was not a secret. A **false negative** lets a real secret through. No detector avoids both, so the project's rule is to choose one deliberately and write the choice down.

## The rule

Any behavior change must come with a deterministic regression in the [conformance corpus](Conformance-Contract) and an explicit statement of its false-positive and false-negative tradeoff. Grammar and exclusion changes are usually also recorded in a [decision record](Decision-Log). The rule is in [AGENTS.md](https://github.com/redact-secret/redact-secret/blob/main/AGENTS.md) and [CONTRIBUTION.md](https://github.com/redact-secret/redact-secret/blob/main/CONTRIBUTION.md).

## How tradeoffs are weighed

**1. Action severity matters as much as the count.** A false positive at `warn` changes nothing in the output, because `warn` never rewrites text. A false positive at `redact` corrupts someone's log line or config. A false negative on a real credential leaks it. So the project accepts a `warn`-level false positive more readily than a `redact`-level one, and accepts either more readily than a leak of a credential it could have caught.

**2. Prefer a structural signal to a threshold.** When two populations can be separated by shape, such as a prefix, a length, a delimiter, or a reference grammar, the fix uses that shape. When they cannot, moving an entropy or length threshold only trades one failure for the other, so the project leaves the threshold alone and documents the limit.

**3. Exclude by whole grammar, not by prefix.** A non-secret exclusion matches the full reference shape, never just its opening characters. For example, `op://` alone is not enough; the value must be `op://<vault>/<item>/<field>`. A bare prefix allowlist would let an attacker or an accident hide a real value behind a familiar prefix.

**4. Measure before you widen.** New scope, such as decoding base64, is added only after its false-positive cost has been measured on a corpus. "Competitor X does it" is input to review, never a reason on its own (see [Evaluation philosophy](Evaluation-Philosophy)).

**5. Record the losses too.** When a precision fix removes findings that some test used to expect, the cases are kept and re-labelled with the reason, not deleted.

## Worked examples

### Precision wins: non-secret references

Configuration often names where a secret lives rather than containing it. Examples include `${API_KEY}`, `{{ secrets.TOKEN }}`, `%DB_PASSWORD%`, SQL bind parameters, `op://…`, `arn:aws:secretsmanager:…`, and `@Microsoft.KeyVault(…)`.

None of these can authenticate anything. Flagging them was pure false positive, found by the daily false-positive evaluator. Each is now excluded by its own full grammar.

Decisions: [template references](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md), [secret-manager references](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md), [Windows env and SQL bind parameters](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md), [interpolation and command substitution](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md).

### Precision fix that also fixed recall: assignments stop at the line

A contextual assignment such as `password:` used to take its value from the next line when the current line was empty. That caused false positives on Kubernetes `secret:` blocks, OpenAPI schemas, and `Password:` prompts in terminal transcripts.

Stopping the value at the line terminator fixed those false positives. It also fixed a miss: the over-eager skip had been consuming the next line's own `password:` key. Decision: [contextual assignment stops at the line](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md).

### Recall wins: `password=` in prose

README prose like `secret: something` or `password= followed by…` is reported as a medium-confidence `warn`. That is a false positive.

It is kept anyway, because a real weak credential such as `password=hunter2xyz` has exactly the same shape: short, low-entropy, and unquoted. No length or entropy threshold separates them. Raising the bar to drop the prose also drops the credential. Since `warn` never rewrites text, the false positive costs little and the miss would cost a leak.

The decision is pinned by a test so it cannot drift silently. Decision: [warn unconditionally on high-signal contextual names](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-warn-unconditionally-on-high-signal-contextual-names.md).

### Deferred rather than decided: encoded input

A base64-encoded service-account key in a CI variable is missed today, while the same JSON in plaintext is caught. The team considered two options:

- **Detect but do not redact.** This leaves a secret recoverable in one decode step, which is detection theater for a redaction tool.
- **Redact the whole encoded block.** This has an unmeasured false-positive cost.

Neither was acceptable yet, so decoding stays out of scope, with six explicit questions as the bar for reopening it. Decision: [defer encoded-input decoding](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-defer-encoded-input-decoding.md).

### Consumer-chosen tradeoff: the `common` profile

The opt-in `common` profile drops provider-specific detectors. It adds no false positive and is about 16% smaller and 3–6× faster in the browser.

The cost is recall. A bare provider token with no `Bearer` header or named assignment is not detected, and a provider token caught by context may be reported as `warn` instead of `redact`. The library ships both profiles and states the difference, and the consumer picks. See the [README](https://github.com/redact-secret/redact-secret/blob/main/README.md#opt-in-detector-profiles).

## Grammar freezes

For provider tokens, the tradeoff is settled once per family by a **grammar freeze**. A decision record pins the exact prefix, alphabet, and length from provider documentation, together with positive, negative twin, and boundary fixtures.

After a freeze, a change to that grammar is a deliberate, reviewed event rather than a drive-by regex tweak. Examples: [OpenAI](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md), [Docker PAT/OAT](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md), [seven provider families](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md).

## Releases are gated on both directions

A release candidate has to show a precision gain without a recall loss. The beta.5 gate showed three things:

- Twin discrimination improved from 32/56 to 56/56.
- Every required T1/T2 positive was still redacted, with zero leaked spans.
- No existing negative started flagging.

Every intended behavior change was listed. The gate did not publish a single accuracy score. Decision: [gate beta.5 on precision gains and positive preservation](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-18-gate-beta5-on-precision-gains-and-positive-preservation.md).
