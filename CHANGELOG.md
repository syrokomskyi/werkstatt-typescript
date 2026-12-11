# Changelog

All notable changes to `@warpgogol/forge-typescript` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.9] — 2026-12-11

### Fixed

- Completed the publication identity migration to `syrokomskyi/forge-typescript`: extraction destination/remote, package repository metadata, description, license, and packaged operator documentation now consistently name the Forge plugin identity. The GitHub mirror rename is operator-controlled migration evidence and preserves the existing history and `NPM_TOKEN` secret.
- Compass contract metadata was completed on the ported command modules; no validator behavior change.

## [1.0.8] — 2026-12-09

### Fixed

- The peer dependency range now explicitly accepts Forge 11 alongside Forge 10, matching the business control-plane runtime activation line.
- `ts.tsconfig.validate` now recognizes the valid modern TypeScript pairing `module: preserve` with `moduleResolution: Bundler` instead of reporting a false TS-001 inconsistency.

## [1.0.7] — 2026-12-09

### Fixed

- The `typescript` profile now declares its lifecycle artifact validation/production commands through managed-product semantic command bindings, allowing central Forge lifecycle commands to resolve them from the target product instead of requiring product-local runtime authority.

## [1.0.6] — 2026-12-07

### Fixed

- Actually ship the manifest-version synchronization promised by 1.0.5: `forge.plugin.yaml` now moves to 1.0.6 with `package.json`. The 1.0.5 artifact was cut through the stale `forge-stable` 10.13.3 binary, which predates the sync implementation, so it still carried manifest version 1.0.4.

## [1.0.5] — 2026-12-06

### Fixed

- `forge.plugin.yaml` now truthfully reports the artifact version being published; previous manifests lagged the package release line.

## [1.0.4] — 2026-12-02

### Added

- **The `typescript` stack profile ships inside the plugin** (RFC-0026) — `forge create --profile forge-typescript/typescript` scaffolds the strict TypeScript monorepo workbench shape (pnpm workspace, TS-6 pin, integration/commit gates as hook support scripts, forge.yaml declaring the plugin). The profile migrates out of the forge core artifact per DNA-16: stack knowledge is owned by its stack plugin.

## [1.0.3] — 2026-12-01

### Fixed

- Package exports drop the dead scaffold entries and publish the real module surface.
