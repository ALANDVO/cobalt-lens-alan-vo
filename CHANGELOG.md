# Changelog

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.1 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Fixed
- SQL DDL parser now captures foreign-key referential actions (`ON UPDATE` / `ON DELETE`: CASCADE, RESTRICT, SET NULL, SET DEFAULT, NO ACTION); previously always empty.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.1 — 2026-11-05

### Fixed
- Test database initialization: `init_db()` now called in test client fixture (`backend/tests/test_graph_api.py`)
- All 30 backend tests pass (12 parser + 18 graph API)
- Frontend builds successfully
- Updated `run_tests.sh` to run full test suite

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.0.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-10-20

### Added
- Multi-language AST parser using tree-sitter (Python, JavaScript, TypeScript)
- Graph extraction: imports, function calls, class inheritance, interface implementation, containment
- SQLite-backed persistent graph storage with WAL mode and indexes
- FastAPI REST API with parse jobs, paginated queries, filtering
- Graph export to JSON, GraphML, DOT formats
- React + TypeScript + Vite frontend with Cytoscape.js visualization
- Interactive graph exploration: search, filter by type, node detail panel
- Comprehensive test suite (30 backend tests, frontend typecheck/build)
- Docker Compose with backend, frontend services

### Changed
- Upgraded tree-sitter from 0.23.2 to 0.26.0 for language ABI v15 compatibility

### Fixed
- Large file parsing test: fixed recursion depth issue by testing size-limit skip behavior

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)

## 1.8.1 — work-in-progress checkpoint

### Fixed
- SQL DDL parser: `FOREIGN KEY ... REFERENCES` clauses no longer parsed as column definitions; foreign key relationships now correctly extracted
