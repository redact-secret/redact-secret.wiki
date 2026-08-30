# Deterministic scanning and detector extensions

**State: current**

## What it does and why

`scan` runs built-in and consumer-supplied detectors through one deterministic pipeline, returning stable, non-overlapping findings. This gives every detector the same validation and safety boundary and makes repeated scans reproducible.

## How it works

An ordered registry runs built-ins first and appends detectors supplied through `ScanOptions`. Candidates are validated, prioritized by specificity and confidence, then by narrower range and stable registration/emission order. Accepted findings are sorted by original-input position and assigned deterministic IDs before policy evaluation.

## Supported now

- The exported `SecretDetector` contract and `DetectorRegistry`.
- Custom detectors through `scan` and `scanAndRedact` options.
- Stable overlap resolution, adjacent findings, original JavaScript string offsets, and immutable public findings.
- Fixed, input-free errors for invalid registration, detector failures, and malformed candidates.
- Public metadata containing classification, confidence, action, and ranges without candidate signals or matched plaintext.

## Planned or considered

- **current:** The reusable detector conformance corpus records supported, excluded, overlap, boundary, and adversarial behavior.
- **planned:** The next increment defines safe incremental semantics (work item `secret-scan-00010`), and then implements incremental scanning (work item `secret-scan-00011`).
- **unknown:** Internal candidate-resolution mechanics remain private until the algorithm stabilizes; the architecture does not commit to making them public.

## Boundaries and tradeoffs

A custom candidate without an explicit specificity uses the lowest tier and cannot displace stronger classified evidence. Understating specificity may lose a real overlap; overstating it may suppress a more accurate candidate. Custom detector logic may inspect input internally, so its implementer must preserve the no-plaintext-results, diagnostics, and errors boundary.

The library scans complete strings synchronously. It does not currently provide streaming or framework adapters, and detection does not enforce whether a finding is allowed, warned, redacted, or blocked.

## Evidence and references

- Source: [registry](https://github.com/omiologic/secret-scan/blob/main/src/registry.ts), [pipeline and scan API](https://github.com/omiologic/secret-scan/blob/main/src/scan.ts), and [extension types](https://github.com/omiologic/secret-scan/blob/main/src/types.ts)
- Tests: [candidate pipeline](https://github.com/omiologic/secret-scan/blob/main/test/integration/candidate-pipeline.test.ts) and [public type contracts](https://github.com/omiologic/secret-scan/blob/main/test/type-contracts.ts)
- Architecture: [processing pipeline](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#processing-pipeline), [detector model](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#detector-model), [conflict resolution](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#conflict-resolution), and [extension model](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#extension-model)
- Completed work items: `secret-scan-00001` and `secret-scan-00002`
