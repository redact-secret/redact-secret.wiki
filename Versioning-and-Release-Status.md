# Versioning and release status

🌐 **English** · [한국어](Versioning-and-Release-Status-KO)

Redact Secret is in **public beta**. Every package is at `0.1.0-beta.N`, and no stable release exists yet. This page explains how versions work, what has shipped, and what it will take to reach `0.1.0` stable.

For the authoritative record of each published version, see [release status](https://github.com/redact-secret/redact-secret/blob/main/docs/releases/status.md).

## One version for everything

All product packages share **one SemVer version**, **one source revision**, and **one `v{version}` tag**:

| Registry | Packages |
|---|---|
| npm | `@redact-secret/core`, `@redact-secret/wasm`, eight `@redact-secret/node-<platform>` addons |
| crates.io | `redact-secret`, `redact-secret-cli` |
| PyPI | `redact-secret`: eight abi3 wheels and one sdist |

Python spells the same version in PEP 440 form, so `0.1.0-beta.5` becomes `0.1.0b5`.

Lockstep versioning means a detection fix reaches every language at the same moment. It also means "beta.5 on npm" and "beta.5 on PyPI" always behave identically. That is what the [conformance contract](Conformance-Contract) checks.

Publishing one artifact does not mean the product is released. A version counts as released only when every artifact is published and the tag is created.

### Adapters version separately

The [adapter packages](Integrations) have their own versions. They move when their hosts (pino, OpenTelemetry) move, not when the core does. Each declares a compatible core range, for example `@redact-secret/core ^0.1.0-beta.4`. They stay below 1.0 while the core is below 1.0.

## Published versions

| Version | Date | Highlights |
|---|---|---|
| `0.1.0-beta.1` | 2026-09-11 | First public artifact set across npm, crates.io, and PyPI. Rust core replaces the TypeScript implementation. |
| `0.1.0-beta.2` | 2026-09-13 | Invalid incremental input becomes terminal; executable browser/server safe-integration examples |
| `0.1.0-beta.3` | 2026-09-16 | SendGrid detector; interpolation and command-substitution references no longer flagged |
| `0.1.0-beta.4` | 2026-09-17 | Detectors for ten more providers (New Relic, Sentry, Grafana, Datadog, Twilio, Telegram, Discord, Atlassian, Notion, Google); pino and Python logging example fixes |
| `0.1.0-beta.5` | 2026-09-20 | Default whole-input limits (breaking), seven precision fixes, `common` profile, Node WebAssembly fallback, musl addons, Cloudflare Workers |

Full notes: [CHANGELOG.md](https://github.com/redact-secret/redact-secret/blob/main/CHANGELOG.md). Unreleased work on `main` includes the Pulumi detector, the generated support matrix, and the evidence-arrival checklist for new detectors.

### npm dist-tags

| Tag | Points at |
|---|---|
| `beta` | `0.1.0-beta.5` |
| `latest` | `0.1.0-beta.1` (not updated) |

So a bare `npm install @redact-secret/core` gets beta.1. Pin the version, or use `@beta`.

### GitHub Releases

Only beta.1 has a GitHub Release page. Later versions are fully published to the registries and tagged, with durable release records in the repository. Their release pages were not created. A registry publication, a tag, and a GitHub Release page are separate facts.

## Compatibility during beta

- **The public API and behavior can change between betas.** Beta.5, for example, added default input limits that fail calls that used to succeed. Breaking changes are listed under "Breaking and compatibility changes" in the changelog.
- **Detection changes every release.** Precision fixes remove findings, and new detectors add them. Pin exact versions in lockfiles, and read the changelog's "Changed detection" and "Reduced false positives" sections before upgrading.
- **Security fixes target the latest beta only.** Upgrading is the fix. No backports and no response-time commitments are made.

## How a release happens

```mermaid
flowchart LR
    MAIN["Reviewed main"] --> RC["rc/VERSION branch"]
    RC --> Q["Artifact qualification<br/>+ SAST + drift gate"]
    Q --> A{"Explicit human<br/>approval"}
    A -- yes --> REL["Release workflow<br/>publishes everything"]
    REL -- success --> TAG["Annotated vVERSION tag<br/>+ release manifest"]
    REL -- partial failure --> REC["Reconcile Release<br/>dry run, then fill gaps"]
    REC --> TAG
    TAG --> BACK["Merge release changes<br/>back to main"]
```

- **Release authority is human.** A green build or a closed issue is not approval. Choosing a version, tagging, and publishing all require explicit approval after tests, API review, and changelog review.
- **Build once, qualify the exact artifact, publish the exact artifact.** Qualification runs the conformance corpus against the artifacts that will be published.
- **Every run leaves a durable release manifest**, including failed runs: source revision, corpus identity, artifact digests, and registry state.
- **Recovery is a separate, authorized workflow.** Re-running `Release` after a partial failure would collide with packages that already published. `Reconcile Release` publishes only what is missing, and verifies what already exists by hash.

The full procedure is in the [release runbook](https://github.com/redact-secret/redact-secret/blob/main/docs/releasing.md).

## The road to `0.1.0` stable

The [v0.1.0 release-readiness checklist](https://github.com/redact-secret/redact-secret/blob/main/docs/releases/release-readiness-v0.1.0.md) states six checkable release-engineering criteria. As of beta.5:

| # | Criterion | Status |
|---|---|---|
| 1 | Built, qualified, and published digests are identical for every artifact | Fixed in code; not yet proven on a live release |
| 2 | Artifact identity is provable from the manifest | Fixed in code; not yet proven live |
| 3 | Registry verification gives no false negatives | Fixed in code; not yet proven live |
| 4 | A release completes without a recovery run | **Not met.** Beta.5 needed recovery. |
| 5 | The recovery path has been exercised deliberately | **Not met** |
| 6 | Every release run, including failed runs, writes a durable manifest | Fixed in code; not yet proven live |

The checklist covers release engineering only. Detection maturity is tracked separately through the [support matrix](Supported-Credentials), where the first three families reached `stable` in the benchmarks repository on 2026-09-21. Neither the checklist nor this page approves a release.

## Sources

- [Release status](https://github.com/redact-secret/redact-secret/blob/main/docs/releases/status.md), [release runbook](https://github.com/redact-secret/redact-secret/blob/main/docs/releasing.md), [CHANGELOG.md](https://github.com/redact-secret/redact-secret/blob/main/CHANGELOG.md)
- [v0.1.0 release-readiness checklist](https://github.com/redact-secret/redact-secret/blob/main/docs/releases/release-readiness-v0.1.0.md), [beta.5 retrospective](https://github.com/redact-secret/redact-secret/blob/2816897f96c405c3eb8c87a0c70eba5df273c121/docs/audits/beta5-release-retrospective.md)
- [SECURITY.md: Supported versions](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md#supported-versions)
- Decision: [Release bindings in lockstep](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-release-bindings-in-lockstep.md)
