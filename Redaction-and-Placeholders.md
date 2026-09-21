# Redaction and placeholders

🌐 **English** · [한국어](Redaction-and-Placeholders-KO)

Redaction replaces each `redact` and `block` finding with a placeholder in one ordered pass. `warn` and `allow` ranges stay as they were.

```text
API_KEY=SYNTHETIC_REVOKED_CONTEXT_VALUE   ->   API_KEY=<SECRET_1>
```

## Placeholders

| Formatter | Output | Available as |
|---|---|---|
| Default | `<SECRET_1>`, `<SECRET_2>`, … | Used when no formatter is given |
| Typed | `<GITHUB_TOKEN_1>`, `<CONTEXTUAL_SECRET_1>`, … (type name upper-cased) | `typedPlaceholderFormatter` (JS), `typed_placeholder_formatter` (Python, Rust) |
| Custom | Anything that passes validation | A function of `(finding, { placeholderIndex })` |

`N` is one-based and counts **only replaced findings**. A `warn` finding between two redactions does not consume a number. Incremental sessions keep numbering continuous across chunks.

Placeholders are labels, not an encoding. They cannot be reversed to recover the removed text. Typed labels reveal the credential type, and default labels do not. Pick based on whether downstream readers, such as a model or a log reviewer, should know what kind of secret was there.

### Placeholder validation

The core rejects a formatter's output, with `INVALID_PLACEHOLDER`, if it is:

- empty
- longer than **256 UTF-8 bytes**
- reproducing any replaced range. A formatter cannot write the secret back into the output, even by accident.

A formatter that throws fails the call with `PLACEHOLDER_FAILURE`. Like policies, formatters get safe metadata only and are trusted in-process code.

## Offsets after redaction

Finding ranges always refer to the **original input**, not the redacted text. After redaction the text has a different length, so do not use a finding's `start` and `end` on `result.text`.

## Redacting caller-supplied findings

`redact(input, findings)` applies findings you already have. For example, you might keep `scan` results and redact later. It:

- accepts findings in any order and sorts them
- rejects overlapping, out-of-bounds, or off-character-boundary ranges (`INVALID_FINDINGS`)
- does **not** rerun detection or verify the findings came from this input

Pass the same original input you scanned. Validation cannot tell if a finding belongs to a different string of compatible length.

> Known gap: the bindings currently interpret caller-supplied offsets slightly differently. See [Known gaps](Known-Gaps#quality-and-evidence-backlogs).

## What redaction does not guarantee

- **Everything detected is removed only under a policy that redacts everything.** Under the default policy, `warn` findings stay in the text. The CLI's `--redact` mode behaves the same way.
- **Partial secrets are not guessed.** Only the finding's range is replaced. If a credential is split across a line break and only half matches a grammar, the other half remains.

## Sources

- [ARCHITECTURE.md: Detection and policy separation](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#detection-and-policy-separation)
- [API concepts: Overlap and replacement](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/api-contract.md#overlap-and-replacement)
- Source: [`redact.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/redact.rs)
