# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Automated Software Docs Publishing (`.github/workflows/ci.yml`)**:
  - Wired `docs` job calling `tty-pt/ci/.github/workflows/docs.yml@main` to publish package documentation on release tags (`cfa522b`).

## [1.1.0] - 2026-12-02

### Added
- **Client-Side Pagination in `<HyleTable>` (`npm/dist/index.js`, `npm/dist/index.d.ts`, `npm/tests/hyle-react.test.mjs`)**:
  - Added optional `page` and `perPage` props to `HyleTableProps` / `<HyleTable>` so unsliced datasets are sorted first and then sliced to the clamped page window (`d177652`).

### Changed
- **Standardized Package Metadata (`npm/package.json`, `npm/LICENSE`, `npm/README.md`)**:
  - Standardized author (`Paulo Quirino <quirinpa@gmail.com>`), `BSD-2-Clause` license, and npm `README.md` (`98007c5`).

## [1.0.0] - 2026-11-16

### Added
- **Unopinionated React 19 Components (`@tty-pt/hyle-react`)**:
  - `<HyleTable>`: Semantic table component mirroring `libhyle-bud` with sortable headers, auto-derived schema columns, `columnOverrides`, and custom cell projections.
  - `<HylePagination>`: Page stepper, per-page selector, and bounds calculations.
  - `<HyleFilterBar>`: Search input, filter tags, and clear actions.
  - `<HyleForm>`, `<HyleField>`, `<HyleInput>`: Schema-driven declarative form primitives.
- **Substrate Cache & Hooks**:
  - `useHyleDataset`: React 19 native hook utilizing `useSyncExternalStore` connected directly to `@tty-pt/hyle-source`'s in-memory substrate cache with optimistic updates and SSR `initialData` support.
  - `useHyleTable`: Table state management hook for canonical query serialization and sort state toggling.
- **TypeScript First & CI Packaging**:
  - Full TypeScript declarations in `dist/index.d.ts`, `@tty-pt/hyle` `^1.7.3` (`>=1.7.3`) dependency alignment, and npm release workflow via `tty-pt/ci`'s reusable `npm.yml`.
