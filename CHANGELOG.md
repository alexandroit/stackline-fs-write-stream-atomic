# Changelog

## [1.0.5] - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 9).

## [1.0.2] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


## 1.0.1 - 2026-08-30

- Replace the stale direct `graceful-fs@4.2.11` edge with the exact
  `graceful-fs@npm:@stackline/graceful-fs@1.0.0` compatibility alias.
- Preserve the historical internal import key while using the maintained,
  dependency-free Stackline provider.
- Add separate direct scoped and historical-key closure gates covering npm
  warnings, complete trees, production audits, installed identity, runtime
  loading, license inventory and the CycloneDX edge.

## 1.0.0 - 2026-08-28

- Preserve the callable/newable CommonJS Writable contract of
  `fs-write-stream-atomic@1.0.10`.
- Preserve adjacent replacement, chown/mode/options, complete-winner
  concurrency, and successful finish/close timing.
- Add exclusive randomized temporary names with worker-thread identity.
- Clean temporary files on explicit destroy and forwarded stream errors.
- Retain Windows rename EPERM same-content handling.
- Add ESM, first-party TypeScript declarations, packed alias consumers, and a
  current cross-platform verification matrix.
- Reduce the production graph to exact `graceful-fs@4.2.11`.
