# `@warpgogol/forge-typescript` — Agent Guide

Forge first-party TypeScript plugin. This repository is the standalone published mirror; the upstream source of truth lives in the Forge product monorepo at `packages/forge-typescript`.

## Current shape

- `forge.plugin.yaml` declares the `forge-typescript` plugin, the `typescript` stack profile, and six compiled command modules under `dist/commands/`.
- `src/index.ts` is intentionally a scaffold export; it is not a Werkstatt plugin entry point.
- `src/commands/*.ts` are Forge SDK command ports. They receive a `PluginContext` and should use its workspace/process ports rather than raw ambient filesystem or process access.
- `profiles/typescript.yaml` is the stack-profile source shipped by the plugin.

## Rules

- Do not reintroduce Werkstatt-engine coupling or `werkstatt/plugin@1` assumptions; this package is being rewritten for the Forge plugin SDK.
- Keep commands small, typed, and deterministic. Preserve the TS-001..006 rule ids unless an explicit migration changes them.
- `tsconfig.json` is JSONC — parse it with comment/trailing-comma tolerance, never as strict JSON.
- Treat `module: "NodeNext"` with `moduleResolution: "NodeNext"` as a consistent coupled pair.
- Do not add dependencies unless the task requires them.

## Verification

```bash
pnpm run typecheck
pnpm run build
```

The current `lint` and `test` scripts are placeholders (`echo lint-pending` / `echo tests-pending`). Do not present them as meaningful verification until real lint/test coverage is restored.
