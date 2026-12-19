# Changelog

## [0.1.2] - 2026-12-19

### Changed

- Migrate toolchain to Bun 1.5.0 (`bunfig.toml`, `bun check`, `bun lint`, `bun fmt`, `bun test`, and `bun build --no-bundle --dts`), removing Biome, Vitest, TypeScript, and `tsconfig.build.json` (`21f659d`).
- Update `tsconfig.json` and test suites (`tests/*.test.ts`) to use `bun:test` and `@types/bun` `1.5.0` (`21f659d`).
- Bump pinned `nocoo/base-ci` GitHub Actions to `v2026.28` (`75d55d94f2e5`) and switch slots to `bun-check`, `bun-lint-fmt`, and `bun-test` (`21f659d`).
- Update `.githooks/pre-commit`, `AGENTS.md`, `README.md`, and `docs/README.en.md` for Bun 1.5.0 commands and quality gates (`21f659d`).
