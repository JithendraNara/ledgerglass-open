# Changelog

## Unreleased

- Patch the dependency audit gate after advisories published on 2026-12-22 flagged the SVG selector chain. Override `css-select` to 7.0.0, which resolves the transitive `domutils` to 4.1.2 past the high-severity `removeSubsets()` CPU and `getFeed()` media-amplification advisories, and override `css-what` to 8.1.0 so `svgo` no longer carries a vulnerable copy. Raise `@hono/node-server`, `hono`, `fast-uri`, `ip-address`, and `semver` to their patched releases, and move `astro` to 7.4.5 and `vitest` to 4.1.12. `npm audit` now reports no vulnerabilities for this repository.
- Move `@modelcontextprotocol/sdk` to 1.31.0, `@modelcontextprotocol/server` to 2.2.0, and override `@modelcontextprotocol/client` to 2.2.0 for GHSA-6qxp-vccf-f47h (an OAuth-client credential-forwarding advisory) and to collapse `@modelcontextprotocol/core` to a single 2.2.0 copy. `agents` pins the 2.0.0 / 1.30.0 versions in its peer dependencies, so the overrides apply the 2.2.0 / 1.31.0 versions to its copy as well. This repository serves MCP and does not use the SDK OAuth client.
- Update the transitive `proxy-addr` (critical IP-spoofing advisory), `source-map-js`, `smol-toml`, and `http-cache-semantics` packages, and move Wrangler to 4.149 with matching Workers types so Miniflare picks up `sharp` 0.35.5. These restore the high-severity audit gate that blocked the generated bundle sync.
- Pin transitive `fast-uri`, `devalue`, and `undici` to patched releases so the high-severity audit gate passes: authority-injection and host-confusion fixes in `fast-uri`, memory-serialization and quadratic-expansion fixes in `devalue`, and WebSocket subprotocol and TLS certificate-validation fixes in `undici`. The `undici` override is scoped to the vulnerable 7.x line so Astro's undici 8 is untouched.
- Update transitive `ip-address` to 10.7.3 within its existing `^10.2.0` range for corrected IPv6 link-local and subnet classification. The package is not reachable from this repository's import graph, so this is a lockfile-only hygiene bump rather than a reachable-exposure fix.
- Update Astro, Wrangler, Vitest, and their transitive dependencies to patched releases for image-processing, file-read, path-traversal, resource-consumption, and SVG-sanitization advisories.
- Update the transitive `fast-uri` and `qs` packages to patched releases for their host-confusion, SSRF, and denial-of-service advisories.
- Recast the repository as the public Ledgerglass reference implementation and reusable core, with a generated capability registry, dated research record, six privacy-safe contract cases, and a human-written builder-journal README.
- Add reusable integer-money, currency, statement-reconciliation, pending-lifecycle, and cashflow contracts with synthetic regression tests.
- Add an Astro static site with personal build history, evidence tour, interactive synthetic case studies, trust model, capability matrix, research journal, and Cloudflare static-assets configuration.
- Add a portable placeholder-only Agent Plugin template and independent validation for bundle hashes, privacy boundaries, skill metadata, and generated-marketing language.
- Publish the journal as a separate static-assets Worker with Git-based production and preview builds, canonical page URLs, and no runtime access to the private system.
- Raise muted editorial text contrast to meet the site's WCAG AA accessibility gate.
- Establish the public repository and static Worker as Ledgerglass Open, replace weak demo terminology with contract evidence and case studies, and enforce that positioning in the publication validator.

- Establish the public product surface as Ledgerglass Open and clarify its independent relationship to SimpleFIN.
- Replace the custom GitHub OAuth and dynamic-registration stack with bearer-protected origin access behind Cloudflare MCP Portal.
- Adopt stateless MCP transport, prompts, discovery cache hints, and strict host/origin allowlists.
- Fix inclusive sync end dates, preserve claimed Access URLs, add bounded upstream reads, sanitize source errors, and use five-day overlap with bounded backfill windows.
- Preserve duplicate id-less provider rows with opaque, ordinal fallback identities.
- Separate balance and cashflow results by currency instead of combining unlike units.
- Remove private-deployment merchant/card assumptions from generic categorization rules.
- Update Cloudflare, MCP, Agents, Wrangler, and test dependencies; resolve the dependency audit findings.
- Add regression tests, migration replay, public-repository privacy scanning, read-only CI, and Worker dry-run validation.
- Use current Node 24-based GitHub Actions runners without deprecation warnings.
