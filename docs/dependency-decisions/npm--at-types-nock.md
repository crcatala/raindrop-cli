---
package: "@types/nock"
ecosystem: npm
verdict: remove
decided: 2026-12-07
source_version: 11.1.0
license: MIT
replacement: nock's bundled type definitions (nock/types)
revisit: if nock stops shipping its own types
---

`@types/nock@11.1.0` is a deprecated stub: it contains no `.d.ts` files
(`"typings": null`) and only depends on `nock`, which is already a direct
devDependency and ships its own types. Nothing in the repo references the
stub (no imports, no tsconfig `types` entry, no scripts or config). Removing
it drops one package from the lockfile; typecheck, lint, tests and build are
unchanged. Revisit only if a future nock release stops bundling its types.
