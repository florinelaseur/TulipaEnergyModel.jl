# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Primary reference

This repository's AI-agent guidance lives in [AGENTS.md](AGENTS.md), not here — read it before making changes. It covers architecture, source layout, performance anti-patterns, code conventions, docstring requirements, commit/PR conventions, data-migration workflow, and full test commands (TestItemRunner tags, filters, Julia MCP usage).

## Quick orientation

- Julia package modeling electric energy systems: DuckDB for data, JuMP for optimization, HiGHS as default solver. Part of the Tulipa ecosystem (TulipaIO, TulipaBuilder, TulipaClustering).
- Entry point: `run_scenario(connection)`; or the `EnergyProblem` struct pipeline (`create_model!` → `solve_model!` → `save_solution!`). See "Pipeline Flow" in AGENTS.md.
- Tests use `@testitem`/TestItemRunner, **not** `@testset`. Never run the full suite unless explicitly asked — filter by file/tag/name (see AGENTS.md "Testing Strategy"). Prefer Julia MCP (`julia_eval` + `@run_package_tests`) over the CLI when available.
- Always run Julia with an explicit `--project=<env>` — never bare `julia`.

## Note on this working directory

This repo is opened here as an additional working directory alongside `Experiments_CVaR` (a sibling folder used for running experiments against this package) and `Nextcloud/ExperimentData` (experiment outputs, not a git repo). Changes to modeling logic belong here; experiment scripts and run configs belong in `Experiments_CVaR`.
