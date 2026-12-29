# Dependency register

OpenENTC Studio has **no runtime dependencies**: the browser app ships only its own code. The
packages below are development tools. Every entry is pinned to an exact version in
`package.json`/`package-lock.json` (lockfile integrity hashes) and is updated through Dependabot
pull requests reviewed like any other change (`CONTRIBUTING.md`).

| Package | Version | Licence (SPDX) | Purpose | Source and provenance | Security review |
|---|---|---|---|---|---|
| `typescript` | 5.9.3 | Apache-2.0 | `npm run typecheck`, `ui:check`, and the refactoring tools' syntax tree and type checker | npm registry; maintained by Microsoft (github.com/microsoft/TypeScript); integrity `sha512-jl1vZzPDinLr…` in the lockfile | No install scripts; no network or native access at run time |
| `playwright-core` | 1.64.1 | Apache-2.0 | browser journeys (`npm run test:e2e`) | npm registry; maintained by Microsoft (github.com/microsoft/playwright); integrity `sha512-BC4s8y6SEVA6…` in the lockfile | No install scripts. Browsers are **not** downloaded on `npm ci`; CI runs `npx playwright-core install --with-deps chromium` explicitly. Used only in tests, never shipped. |
| `axe-core` | 4.14.0 | MPL-2.0 | automated accessibility rules in `tests/e2e/accessibility.e2e.mjs` | npm registry; maintained by Deque Systems (github.com/dequelabs/axe-core); integrity `sha512-9WTZxEjsZ7b1…` in the lockfile | No dependencies and no install scripts. Injected into the test browser only, never shipped. MPL-2.0 applies to axe-core's own files; using it as an unmodified test tool places no obligation on OpenENTC's code. |

Desktop (Tauri) and Rust dependencies are listed in `apps/desktop/package.json`,
`apps/desktop/src-tauri/Cargo.toml` and the generated native SBOM (`npm run native:sbom`). The
licence audit is `npm run license:audit`.
