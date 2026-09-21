# Glossary

🌐 **English** · [한국어](Glossary-KO)

Terms as this project uses them. Where a word has a more general meaning elsewhere, the project-specific sense is given.

## Detection

**Candidate.** A detector's private proposal: a type, confidence, specificity, and range. It never carries the matched text. Candidates become findings only after validation and [overlap resolution](Overlap-Resolution).

**Finding.** A public result: `id`, `type`, `detector`, `confidence`, `action`, `obfuscation`, `start`, `end`. It never includes the matched value.

**Detector.** A unit of detection logic with a stable ID such as `github-token` or `generic-token`. One detector may emit several finding **types**. For example, `github-token` emits six.

**Finding type.** The classification on a finding, such as `github_fine_grained_personal_access_token` or `contextual_secret`. The default policy keys on it.

**Credential family.** The unit support is claimed for: one provider's one kind of credential, for example "Slack bot token". Families come from the benchmark taxonomy, not from detector IDs (see [Evidence tiers](Evidence-Tiers-and-Family-Qualification#the-family-as-the-unit)).

**Specificity.** The evidence class behind a candidate. From weakest to strongest: `entropy`, `contextual`, `structural`, `provider`, `private-key` (see [Detection model](Detection-Model#evidence-classes-specificity)).

**Confidence.** `low`, `medium`, or `high`: how strongly the detector believes the match is a credential.

**Contextual detection.** Detecting a value because of the name it is assigned to (`api_key=…`), not its own shape. Done by `generic-token`.

**High-signal name / ambiguous name.** Credential-like assignment names. High-signal names (`password`, `api_key`, `secret`, …) are enough on their own. Ambiguous names (`auth`, `credential`, …) also need a long, high-entropy value. The bare name `token` is ignored.

**Grammar / grammar freeze.** A provider format's exact prefix, alphabet, and length. A freeze is a decision record that pins it, so later changes are deliberate.

**Exclusion.** A non-secret shape a detector deliberately ignores, such as `${VAR}` or `op://…`. It must match the whole reference grammar, never just a prefix.

**Obfuscation.** `invisible-characters` when zero-width or format characters were removed from inside a match before detection; otherwise `none`.

**Scan copy.** The internal copy of the input, with invisible characters removed, that detectors actually read. Ranges are translated back to the original.

**Detector profile.** Which built-in detectors run. `full` is the default. `common` is structural and contextual only, smaller and faster, and does not detect bare provider tokens.

**Pack.** An internal group of detectors (`common`, `provider`) that profiles are built from.

## Policy and output

**Action.** What happens to a finding: `block`, `redact`, `warn`, or `allow` (see [Policy and actions](Policy-and-Actions)).

**Resolved action.** The action the *default* policy would assign. It is used as the first ranking key in overlap resolution, regardless of the caller's policy.

**Always-redact type.** A finding type the default policy redacts at any confidence (`ALWAYS_REDACT_TYPES`).

**Confidence-gated type.** A provider type redacted only at `high` confidence because its format is weak on its own. Examples: Twilio, Datadog, and New Relic license keys.

**Placeholder.** The replacement text for a redacted range, for example `<SECRET_1>` or `<GITHUB_TOKEN_1>`. It is a label, not an encoding, and cannot be reversed.

**Range unit.** What offsets count. UTF-16 code units in JavaScript, code points in Python, UTF-8 bytes in Rust and the CLI (see [Offsets and Unicode](Offsets-and-Unicode)).

**Fail closed.** On any failure, return a fixed error and nothing else. Never partial output, never the input.

## Streaming

**Incremental session / sanitizer.** A stateful scanner for text that arrives in pieces. It retains possibly-unfinished credentials until they are provably safe to emit.

**Retained plaintext.** Text a session is holding because it might still be part of a credential. It is dropped on any failure.

**Partition invariance.** The guarantee that output is identical however the input is split into chunks.

## Evaluation

**Conformance corpus.** The language-neutral fixture set every surface must pass exactly (see [Conformance contract](Conformance-Contract)).

**Fixture tier (conformance).** `canonical`, `contextual`, `negative`, `malformed`, `adversarial`, or `regression`.

**Qualification.** Running the conformance corpus against the *built artifacts*, such as `.node` files, WebAssembly, wheels, and binaries, before publishing.

**Evidence tier (T0–T3).** How well an expected result is grounded:

- T1: provider-documented
- T2: tool-corroborated
- T3: project policy
- T0: pending

**Support status.** `stable`, `provisional`, `pending`, or `unsupported` for a credential family, computed from evidence (see [Supported credentials](Supported-Credentials)).

**Support matrix.** The generated per-family status table. It is produced in the benchmarks repository and pinned into the core.

**Negative twin.** A non-secret that differs from a positive fixture in exactly one structural property. It tests whether a detector can tell them apart.

**Twin discrimination.** The share of twin pairs where the positive is caught and the twin is left alone.

**Benign lookalike / benign control.** A value that resembles a secret but is not one: a public ID, placeholder, example, or prose.

**Unprobeable.** A family whose provider documents nothing mutable, so no negative twin can be authored. It is recorded with a reason and a date.

**Metamorphic test.** Changing context around a value (quoting, container, line ending) in a way that should not change the result.

**Mutation test.** Deterministically altering a value (alphabet, length, separator) to check that the grammar is enforced.

**Differential evaluation.** Running identical inputs through several scanners to surface disagreements. Disagreements are review input, never ground truth.

**Holdout.** Evaluation cases that ordinary development commands cannot read, kept apart to avoid tuning to the test.

**Leaked span rate / false alarm rate / collateral ratio.** The benchmark headline metrics (see [Benchmarks](Benchmarks#how-results-are-scored)).

**Envelope.** The widest acceptable redaction around a secret, such as a whole connection URI. Redaction beyond it counts as collateral.

**Known-gap record.** A benchmark-discovered defect tracked through `observed → reviewed → promoted → fixed → verified` (see [Finding promotion lifecycle](Finding-Promotion-Lifecycle)).

**Promotion.** Turning a reviewed benchmark finding into a minimal synthetic regression fixture and issue in the product repository.

**Drift gate.** The release check that fails if a family lost `stable` since the previous release, unless the loss is explicitly acknowledged.

## Project

**Lockstep release.** All packages share one version, source revision, and tag.

**RC branch.** `rc/<version>`: the stabilization branch a release is published from.

**Release manifest.** The durable record every release run writes: source revision, corpus identity, artifact digests, and registry state.

**Reconcile Release.** The separately authorized workflow that completes a partially failed release without republishing.

**Decision record (ADR).** A document recording an accepted design choice, its evidence, and its tradeoffs (see [Decision log](Decision-Log)).

**Synthetic value.** An obviously fake credential-shaped string, for example `SYNTHETIC_REVOKED_CONTEXT_VALUE`. These are the only kind allowed in fixtures, docs, and issues.
