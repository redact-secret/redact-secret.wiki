# Trust model

🌐 **English** · [한국어](Trust-Model-KO)

Redact Secret is one control at one boundary. This page covers which boundary that is, who the library trusts, and what stays the application's job.

## Two paths for credentials

The architecture separates intentional credential handling from ordinary text:

```mermaid
flowchart LR
    subgraph intentional["Intentional credential path"]
        direction LR
        U1["User"] --> CM["Credential manager"] --> V[("Secret vault")] --> PG["Provider gateway"] --> PR["Provider"]
    end

    subgraph untrusted["Untrusted text path"]
        direction LR
        SRC["User, tool,<br/>MCP, log"] --> RSX{{"Redact Secret"}} --> ST["Sanitized text"] --> DST[("Conversation, context,<br/>storage, model")]
    end
```

A vault is supposed to hold secrets. Conversation history, model context, knowledge stores, logs, telemetry, and diagnostics are not. Redact Secret sits on the second path and catches credentials that ended up there by accident: pasted into a chat, echoed by a tool, or printed in a stack trace. It does not replace the first path.

## Client scanning is preventive UX

Scanning in the browser or a desktop client lets the application warn the user, or redact the value, before plaintext leaves the device. That is useful: the best leak is the one that never reaches the network.

It is not enforcement. The server cannot tell whether a request came from an up-to-date client that scanned, an old client, a modified client, a CLI, an SDK, an MCP integration, or an agent calling the API directly.

## Server scanning is the enforcement boundary

```mermaid
flowchart LR
    subgraph client["Client: preventive UX"]
        IN["User input"] --> CS["scanAndRedact<br/>browser policy"]
        CS -. "findings" .-> UX["Warn the user"]
    end

    OTHER["CLI, SDK, agent,<br/>old or modified client"] --> REQ
    CS --> REQ[/"Request"/]

    subgraph server["Server: enforcement boundary"]
        REQ --> SS["scanAndRedact<br/>server policy"] --> E{"Any block?"}
        E -- yes --> REJ["Reject"]
        E -- no --> SINK["Log, store,<br/>model context"]
    end
```

The server must scan again, even when the client already did. It should do so **before** any of these:

- logging the request or tool body
- persisting it
- adding it to conversation or model context
- invoking a model or tool with it

Logging the raw body "for debugging" before the scan defeats the whole design. The [README](https://github.com/redact-secret/redact-secret/blob/main/README.md#browser-and-server-boundaries) shows the two-scan pattern in code.

Browser and server usually want different policies over the same findings. For example, the browser may `warn` on a medium-confidence assignment while the server `redact`s it. That is why policy is separate from detection (see [Design principles](Design-Principles#detection-is-separate-from-policy)).

## `block` is a verdict, not an action

When a finding's action is `block` (the default for private keys), the library reports it and replaces the range if you asked for redacted text. It does not reject the request, throw, or stop your handler. The application reads `finding.action === "block"` and decides what blocking means: rejecting the request, dropping the message, or quarantining the record.

## Who the library trusts

| Component | Trust level | What it can see |
|---|---|---|
| Input text | Untrusted | — |
| Custom detectors | Trusted in-process code | Plaintext. They must not expose it through candidates, logs, or errors. |
| Custom policies and placeholder formatters | Trusted in-process code | Immutable finding metadata only. They can still reach anything the application captured in a closure. |
| Findings passed directly to `redact` | Trusted caller assertion | The library validates ranges, ordering, overlap, and placeholder safety. It does not rerun detection or check that the actions match your server policy. |

Two rules follow from this table:

- Load only reviewed extensions, and never construct detectors, policies, or formatters from request content.
- Fixed library errors do not sandbox a malicious extension.

## What the application still owns

The library's own bounds (64 MiB and 50,000 findings by default as of `0.1.0-beta.5`) are a backstop, not capacity planning. An authoritative server should still:

- bound transport bytes and decoded input length before scanning
- bound accepted findings, sanitized output size, concurrent synchronous scans, and memory
- set explicit limits for incremental sessions and bound accumulated safe output
- reject oversized work without logging the raw body

> [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md#authoritative-server-limits) still says whole-input scanning has no built-in limit. That predates beta.5. The README and ARCHITECTURE.md describe the current default bounds.

## What an empty result means

An empty result means no finding under the current detector profile and version. It does not certify the text is secret-free. Unsupported formats, encoded values, and deliberately excluded shapes all produce no finding. See [Non-goals and limitations](Non-Goals-and-Limitations).

## Sources

- [ARCHITECTURE.md: Security boundaries](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#security-boundaries)
- [SECURITY.md: Security model, Extension and caller trust](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md)
- [README: Browser and server boundaries](https://github.com/redact-secret/redact-secret/blob/main/README.md#browser-and-server-boundaries)
- [Safe integration guide](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/safe-integration.md)
