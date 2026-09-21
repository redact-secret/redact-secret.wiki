# Offsets and Unicode

🌐 **English** · [한국어](Offsets-and-Unicode-KO)

Every finding reports `start` and `end` into the **original input**. The core works in UTF-8 bytes. Each binding converts to the unit its host language uses to index strings, so slicing works natively.

## Range units per runtime

| Surface | Unit | `RANGE_UNIT` constant | Slice with |
|---|---|---|---|
| JavaScript (Node, browser, Workers) | UTF-16 code units | `utf16-code-units` | `text.slice(start, end)` |
| Python | Unicode code points | `unicode-code-points` | `text[start:end]` |
| Rust | UTF-8 bytes | `utf8-bytes` | `&text[start..end]` |
| CLI (`--json`) | UTF-8 bytes, per source file | `utf8-bytes` | byte offsets |

Ranges are half-open: `start` is included and `end` is excluded.

### The same span, different numbers

A `🔑` and a space before a finding shift its offsets differently on each runtime:

| Runtime | Shift |
|---|---|
| JavaScript | 3 (the emoji is 2 UTF-16 code units, plus the space) |
| Python | 2 (1 code point for the emoji, plus the space) |
| Rust / CLI | 5 (4 UTF-8 bytes for the emoji, plus the space) |

The **span** selected is identical everywhere. Only the numbers differ. So never copy numeric offsets between runtimes, for example from a Python service to a JavaScript client. Re-derive them against the same text in the destination runtime.

## Offsets always point at the original

- **After redaction:** offsets still refer to the input, not to `result.text`, whose length changed.
- **After invisible-character removal:** detection runs on a copy with zero-width and format characters removed, but offsets are translated back. A finding's range includes any hidden characters inside the match, and redaction removes them too. The finding reports `obfuscation: "invisible-characters"` (see [Detection model](Detection-Model#invisible-character-normalization)).
- **In incremental sessions:** offsets are absolute positions in the whole logical stream, not positions within a chunk.

Offsets are only meaningful inside the process that holds the plaintext. Slicing the input to show a user what was flagged puts plaintext back in your hands. That is a deliberate decision on your side (see [Design principles](Design-Principles#no-plaintext-leaves-the-library)).

## Unicode handling rules

- **Input must be valid text.** JavaScript rejects lone surrogates (`UNPAIRED_SURROGATE`). Byte-stream adapters decode strict UTF-8 and never insert replacement characters.
- **Multibyte characters across chunks:** stream adapters keep one stateful decoder, so a character split across byte chunks is reassembled rather than treated as a boundary.
- **Range boundaries:** every range, whether from a detector or a caller, must fall on a character boundary. Otherwise the call fails (`INVALID_CANDIDATE` or `INVALID_FINDINGS`).
- **No other normalization:** no case folding, NFKC, homoglyph folding, whitespace folding, or decoding (see [Non-goals and limitations](Non-Goals-and-Limitations#input-is-not-decoded-or-folded)).

## Limits are bytes, not characters

Input and session limits are enforced in UTF-8 bytes on every runtime, even where the JavaScript option names say `CodeUnits`. Non-ASCII text uses more bytes than characters, so measure with `TextEncoder` (JS) or `len(s.encode())` (Python) when choosing bounds.

## Sources

- [API concepts: Findings and coordinates](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/api-contract.md#findings-and-coordinates)
- [ARCHITECTURE.md: Runtime surfaces and range units](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#runtime-surfaces-and-range-units)
- Decision: [Normalize invisible characters before detection](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-normalize-invisible-characters-before-detection.md)
