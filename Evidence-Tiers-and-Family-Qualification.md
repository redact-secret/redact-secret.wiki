# Evidence tiers and family qualification

🌐 **English** · [한국어](Evidence-Tiers-and-Family-Qualification-KO)

A detector existing is not the same as the project vouching for it. This page explains how much evidence stands behind each claim, and how a credential family earns the `stable` status in the [support matrix](Supported-Credentials).

## Evidence tiers

Every expected result, in both the benchmarks and the family contracts, carries a tier:

| Tier | Name | Requires | Example |
|---|---|---|---|
| **T1** | Provider-documented | A `providerSource`: the provider's own documentation, with an observed date and format version | GitHub's `ghp_` prefix scheme, AWS IAM identifier prefixes |
| **T2** | Tool-corroborated | No usable provider documentation, but at least one independent tool registration or a structural argument | OpenAI key shapes; malformed-by-construction negatives |
| **T3** | Project policy | This project's own redaction or masking decision | What counts as the redaction envelope; placeholder prose staying silent |
| **T0** | Pending | Nothing reviewed yet | Unscored |

A few rules keep the tiers honest:

- **Tool sources never make T1.** If Gitleaks and TruffleHog agree on a pattern, that is corroboration and stays T2. Only the provider's documentation makes a contract T1.
- **T1 means documented shape, not validity.** It says nothing about checksums, issuance, or whether a key is live.
- **Contracts carry dates.** Provider formats change, and a contract without an `observedAt` date will quietly go stale.
- **Tiers are never pooled.** Results are reported per tier, because a miss against a T1 contract and a disagreement with T3 policy are different problems.
- **Unknown fails closed into T0.** An unclassified fixture is pending, never assumed supported.

## The family as the unit

Support is claimed per **credential family**, not per detector. One detector can cover several families: `digitalocean-token` covers OAuth, personal, and refresh tokens. One provider can also have supported and unsupported families: Slack bot tokens are provisional, while Slack app-level tokens are unsupported. The benchmark taxonomy defines the families.

## The four statuses

A pure function (`classifyFamilySupport`) turns each family's evidence into a status. The same evidence always produces the same status, along with a reason for every missed floor.

| Status | Rule |
|---|---|
| `stable` | Meets **every** floor below |
| `provisional` | A detector exists, but at least one floor is missed |
| `pending` | The positive contract is T0, or no detector exists and no reason is recorded |
| `unsupported` | No detector exists **and** a reason is recorded. Never assigned without a reason. |

### Stable floors

| Criterion | Floor | Why |
|---|---|---|
| Positive contract | T1 with a provider source | Only provider documentation is ground truth to certify against |
| Negative twin pairs | ≥ 5 | The minimum sample showing the detector separates the credential from a near-identical non-secret |
| Twin failures | 0 | A twin failure is a recorded miss on exactly the distinction the project exists to make |
| Benign controls | ≥ 5 | The minimum sample showing it stays quiet on adjacent non-secret shapes |
| Benign false alarms | 0 | — |
| Metamorphic critical failures | 0 | Losing detection after a context change that should not matter (quoting, container, line ending) shows fragility |
| Unresolved critical mutation findings | 0 | A fixture-versus-detector disagreement nobody has reviewed. Sample size cannot substitute for review. |
| Unresolved differential disagreements | 0 | An unsettled disagreement with a peer scanner over the provider contract means the contract itself may be wrong |

Tier alone never grants `stable`: a T1 family with zero twin pairs is `provisional`. The floors live in reviewable data (`status-criteria.json`), and each carries its own rationale. Changing a number there is the only way a status moves.

The matrix pinned after beta.5 has no stable family. The benchmarks repository's own classification reached its first three on 2026-09-21: AWS access key IDs, JWT, and PEM private keys. See [Supported credentials](Supported-Credentials#why-stable-is-rare).

## The evaluation methods behind the evidence

The benchmark's Evaluation Engine runs six methods that produce the evidence behind the floors:

| Engine method | What it does | Stable floor it feeds |
|---|---|---|
| `twin` | Pairs each positive with a non-secret that differs in exactly one structural property: prefix, length, alphabet, boundary, or public-vs-secret prefix | Twin pairs and twin failures |
| `benign` | Runs public identifiers, placeholders, examples, prose, and malformed shapes | Benign controls and false alarms |
| `metamorphic` | Moves the same value into other containers, quoting styles, and line endings, where detection should not change | Metamorphic critical failures |
| `mutation` | Applies deterministic operators near reviewed fixtures, such as alphabet swaps and length changes | Unresolved critical mutations |
| `differential` | Runs the same inputs through every registered scanner and surfaces disagreements | Unresolved differential disagreements |
| `holdout` | Runs isolated cases that ordinary development commands cannot read | Independent check; checked-in cases are public controls only |

The [ten method definitions](https://github.com/redact-secret/redact-secret-benchmarks/tree/main/docs/evaluation-methods) describe the principles behind these, including canonical positives, boundary cases, and regression freezes.

## Grammar freezes: the product side

In the core repository, a family's detector grammar is fixed by a **grammar-freeze decision record**. It records the exact prefix, alphabet, and length, cites the provider or tool sources, states the false-positive and false-negative tradeoff, and adds positive, twin, and boundary fixtures to the [conformance corpus](Conformance-Contract).

A freeze does not make a family stable. It makes the detector's behavior a deliberate, reviewed contract that the benchmark evidence then measures. Row-level requirements are in [evidence-requirements.md](https://github.com/redact-secret/redact-secret/blob/main/docs/coverage/evidence-requirements.md).

## From evidence to documentation

```mermaid
flowchart LR
    subgraph bench["redact-secret-benchmarks"]
        EV["Engine evidence<br/>twin, benign, metamorphic,<br/>mutation, differential"] --> CL["classifyFamilySupport<br/>+ status-criteria.json"] --> SM["Generated<br/>support matrix"]
    end

    subgraph core["redact-secret"]
        PIN["benchmarks/support-matrix.json<br/>pinned at a benchmark commit"] --> DOCS["README +<br/>docs/support-matrix.md"]
        PIN --> DRIFT{"Release drift gate<br/>lost stable?"}
        DRIFT -- "yes, not acknowledged" --> BLK(["Qualification fails"])
        DRIFT -- no --> NOTES(["Release notes"])
    end

    SM -- pin --> PIN
```

The support matrix goes through four stages:

1. It is generated in the benchmarks repository from this evidence.
2. It is **pinned** into the core repo as `benchmarks/support-matrix.json`, at a specific benchmark commit.
3. It is **rendered** into the README and `docs/support-matrix.md`. CI fails if either drifts from the pinned file.
4. It is **checked at release** by the drift gate. A family losing `stable` since the last release blocks qualification unless explicitly acknowledged with a rationale.

Because the matrix is pinned, it can lag the code. See [Known gaps](Known-Gaps#matrix-lags-the-code).

## Sources

- Benchmarks: [support-status.md](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/support-status.md), [measurement-v4.md §2.6](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/measurement-v4.md), [taxonomy.md](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/taxonomy.md), [evaluation-engine.md](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/evaluation-engine.md)
- Core: [support matrix](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md), [drift gate](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix-drift.md), [evidence requirements](https://github.com/redact-secret/redact-secret/blob/main/docs/coverage/evidence-requirements.md)
- Decisions: [Project the support matrix into docs](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-21-gate-releases-on-support-matrix-drift.md), [Gate releases on support-matrix drift](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-21-gate-releases-on-support-matrix-drift.md)
