# secret-scan features

`secret-scan` is a deterministic, runtime-neutral JavaScript/TypeScript library for detecting and redacting likely credentials before untrusted text crosses a trust boundary.

## Features

- [Known-format credential detection](Known-Format-Detection) — **current**
- [Contextual credential detection](Contextual-Credential-Detection) — **current**
- [Deterministic scanning and detector extensions](Deterministic-Scanning-and-Detector-Extensions) — **current**
- [Policy controls](Policy-Controls) — **current**
- [Safe redaction](Safe-Redaction) — **current**
- [Browser and Node runtime support](Browser-and-Node-Runtime-Support) — **current** in the repository; the package is still pre-release

## How the features fit together

Built-in and consumer-supplied detectors emit candidates. The detector pipeline validates them, resolves overlaps, and produces safe metadata. Policy assigns an action to each finding, and redaction replaces findings marked `redact` or `block`. The same side-effect-free core runs in browser and server environments, but server-side scanning remains the authoritative enforcement boundary.

See the [processing pipeline](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#processing-pipeline) and [client/server model](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#clientserver-model) for the authoritative system view.
