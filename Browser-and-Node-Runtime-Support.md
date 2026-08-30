# Browser and Node runtime support

**State: current in the repository; pre-release package**

## What it does and why

The same side-effect-free core can scan text in modern browsers and Node.js services. This supports preventive client review and authoritative server enforcement without maintaining separate detection implementations.

## How it works

The package is TypeScript compiled to ES2022 ESM with one explicit root export. Runtime code uses JavaScript and Web Platform primitives and has no filesystem, DOM, storage, network, telemetry, secret-manager, or environment-dependent behavior.

## Supported now

- Node.js 20 or newer.
- Modern browsers capable of running the ES2022 output.
- One ESM package entry point with declarations and no CommonJS build.
- Browser bundling and Node import checks against that same entry point.
- Representative deterministic performance gates for 1 KB, 100 KB, and 1 MB ordinary inputs.

## Planned or considered

- **planned:** After the incremental core is proven, Node and Web stream adapters (work item `secret-scan-00012`) will provide isolated runtime integrations. Release still requires explicit approval, version selection, changelog review, public API review, and passing release checks.
- **proposed:** A Web Worker adapter remains an architectural possibility, not an implementation commitment.
- **proposed:** A broader Context Safety Gateway could compose this package with other controls, while keeping `secret-scan` independently focused.

## Boundaries and tradeoffs

The core does not provide UI, request middleware, streaming, framework wrappers, or a CommonJS build. Client-side scanning improves UX but can be bypassed, so it cannot replace server-side scanning. Server consumers must also avoid logging raw data before invoking the scanner.

The repository demonstrates package readiness, but no public version has been approved or released. The library is credential-focused and is not a vault, credential-liveness checker, PII scanner, prompt-injection detector, or complete DLP system.

## Evidence and references

- Package surface: [package.json](https://github.com/omiologic/secret-scan/blob/main/package.json) and [public exports](https://github.com/omiologic/secret-scan/blob/main/src/index.ts)
- Tests: [browser import](https://github.com/omiologic/secret-scan/blob/main/test/package-import.browser.test.ts), [Node import](https://github.com/omiologic/secret-scan/blob/main/test/package-import.node.test.ts), [performance](https://github.com/omiologic/secret-scan/blob/main/test/performance/scan-performance.test.ts), and [package contents](https://github.com/omiologic/secret-scan/blob/main/test/package-contents.test.ts)
- Architecture: [runtime constraints](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#runtime-constraints), [build strategy](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#build-strategy), [browser UX integration](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#browser-ux-integration), and [Future: Context Safety Gateway](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#future-context-safety-gateway)
- Completed readiness work item: `secret-scan-00006`
