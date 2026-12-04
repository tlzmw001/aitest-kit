# Changelog

## Unreleased

## 0.7.2 - 2026-12-04

### Fixed

- Let the log platform determine request readiness without requiring the legacy `completion_supported` field on sources.
- Ignore `upper_offset` on partitioned snapshots while preserving single-partition bounds and snapshot integrity checks.

## 0.7.1 - 2026-12-03

### Added

- Validate multiple log sources for one business request, with batched readiness checks and versioned evidence snapshots across partitions.
- Configure cleanup concurrency, queue deadlines, and retry budgets for exact-ID cleanup requests.

### Fixed

- Enforce snapshot deadlines during parsing and keep blocking work off the polling loop.
- Allow interrupted runs to finish reporting when only cleanup is pending and the original credentials are unavailable.
- Preserve blocked child exit codes, unexecuted log sources, partition identifiers, and redaction in reports.
- Use UTF-8 explicitly in installed-wheel acceptance and its CLI subprocesses on Windows.

## 0.7.0 - 2026-11-19

### Added

- Added deferred log assertions in suite profiles, with per-request binding, paginated log snapshots, and response-derived expectations.
- Added separate case and log concurrency settings, optional pytest-xdist support, and durable run recovery.
- Added optional cleanup of log records by exact request ID, with idempotent retries and receipt tracking.
- Included single-request and multi-request examples, an upgrade regression from 0.6.0, and installed-wheel acceptance across Linux, macOS, and Windows.

### Changed

- CLI, JSON, Markdown, JUnit, and Console reports now include deferred log outcomes and cleanup status.
- Report publication retains completed legacy suite results and publishes complete snapshots for latest reports.

## 0.6.0 - 2026-10-17

### Removed

- Removed the embedded Pi Agent, model connections, approvals, request diagnostics, and persistent session UI from the Console. The `aitest agent` commands and `/api/agent/*` endpoints are no longer available.
- Removed the Pi Worker and Runtime installation seed from distributions. Console and CLI users no longer need Node.js or npm; frontend contributors still need the declared Node.js toolchain.

### Changed

- Kept the local Console, Monaco editor, test asset management, environment editing, and deterministic validation/codegen/run/report workflow. External Agents can use workspace skills, files, and CLI commands; dedicated structured-tool and MCP adapters are not implemented yet.
- Preserved existing workspace files, Agent configuration, user Runtime directories, and session history without automatic deletion or migration. Old Pi sessions cannot continue in this workbench; use v0.5.0 or the local `codex/archive-pi-agent-v0.5.0` preservation branch to read them.

### Fixed

- Inspect wheel and sdist manifests for removed Agent modules, Worker seeds, frontend chunks, and node_modules before installation or artifact upload. An absent Agent API alone no longer counts as proof of clean package contents.
- Removed obsolete Agent field-placement instructions from the configuration references, including the workspace initialization template.

## 0.5.0 - 2026-09-16

### Added

- Added a local Vue Console for opening or initializing workspaces, browsing test assets, and creating targets, modules, suites, and tasks.
- Added Monaco multi-tab source editing, Markdown preview, editor themes, validation, save-conflict handling, and suite-level deletion.
- Added Console controls for profile validation, codegen, freshness checks, test execution, structured reports, failure diagnostics, and authorized environment-file editing.
- Integrated the Pi Agent Runtime with BYOK model connections, workspace skills, native tools, inline approval cards, write/edit diffs, and explicitly confirmed full-trust sessions.
- Added locked user-level Runtime installation through `aitest agent setup` or the Console, plus persistent workspace-scoped session history and explicit continuation after restart.
- Added bounded request timing and retry diagnostics, with optional one-message OpenAI Responses stream diagnostics that exclude request/response bodies and credentials.

### Changed

- Included the compiled Console frontend and locked Pi Worker installation seed in Python distributions; ordinary Console users do not need a frontend build.
- Expanded the Chinese and English README with Console navigation, installation, Agent setup, permissions, history recovery, and troubleshooting instructions.
- Added browser regression coverage and clean-wheel installation CI for Linux, macOS, and Windows with Node.js 22.19 and 24.

### Fixed

- Preserved unsaved edits, save-conflict recovery, selected report updates, and execution polling through transient failures.
- Hardened session ownership, approval recovery, interrupted-run handling, and failed Worker cleanup without automatically replaying tools after restart.
- Required approval for recursive native search, preserved Runtime seed bytes on Windows, and resolved platform executable paths before spawning.
- Excluded Pi context-compaction calls from conversational request diagnostics to prevent false failures and incomplete request rows.

### Usage and boundaries

- Install `aitest-kit[server]` and start `aitest console --workspace <workspace> --port <port>` for the local interface. Agent use additionally requires Node.js 22.19.0+ and npm, Runtime installation, and a model connection.
- Sessions support multiple persistent histories but only one active Worker per Console. Approval and full-trust modes are not sandboxes; approved tools run with local process permissions.
- UI-entered API keys remain in Console process memory and must be supplied again after restarting or switching workspaces. Model calls may incur provider charges.

## 0.4.0 - 2026-08-12

### Added

- Added canonical Module Harness packages under `test_workspace/targets/{target}/modules/{module}/`, with contract validation for `module.yaml`, `profile.md`, `fixture.py`, `harness.py`, and the single public `setup_{module}` fixture.
- Added `doctor` checks for module package completeness, Harness naming, fixture return/yield contracts, extra public fixtures, case-ID dispatch warnings, and oversized module files.
- Added upgrade diagnostics that report legacy module/profile/fixture layouts as review-required blockers instead of guessing semantic migrations.

### Changed

- Replaced configurable fixture/object/factory injection with a registry-derived binding: `setup_{module} -> {Module}Harness -> harness`.
- Restricted module profiles to stable assertion rules and default variables; TC-ID-bound requests, variables, structured assertions, flows, and bodies now stay in suite profiles.
- Refactored the bundled coupon and discount targets into canonical module packages and regenerated all bundled pytest files.
- Updated scaffold, codegen, maintain, and emitter-build skills across Codex, Claude, agents, and initialized workspace templates.
- Changed promotion guidance from fixture/helper extraction to Module Harness capabilities for reusable module actions, resource ownership, cleanup, and complex assertions.

### Removed

- Removed legacy `fixture_dir`/`profile_dir`, flat `modules/{module}.yaml`, configurable profile fixture/object/setup fields, and workspace-level helper ownership from the active architecture.

### Migration

- Existing workspaces should run `aitest upgrade --workspace <path> --check`; safe template updates can be applied with `--apply`, while semantic module/Harness changes are reported as `BLOCKED` for review.

## 0.3.4 - 2026-06-14

### Added

- Added generated case identity context so generated tests and custom fixtures/helpers can access the current case metadata during execution.

### Changed

- Centralized codegen strategy resolution and resolved profile runtime loading so planner, emitter, promotion analysis, and profile validation share the same runtime view.
- Simplified default HTTP setup handling so default HTTP cases use the profile request binding directly instead of implicit setup fixture injection.

### Fixed

- Reused shared marker helpers for dry-run, generated manual markers, and no-base-request checks so skipped and manual case classification stays consistent with generation strategy.

## 0.3.3 - 2026-06-09

### Added

- Added `aitest run --capture` to write runtime request/response capture records to `capture.jsonl` under the current run directory.
- Added `aitest_kit.helpers.capture.capture_io()` so user fixtures and helpers can capture custom HTTP, gRPC, SDK, or other protocol data without framework-specific assumptions.
- Added optional `aitest_config/capture.yaml` settings for capture enablement, included fields, output file name, and string truncation.

### Changed

- Default HTTP generated tests now auto-capture request, response, and exceptions when run capture is enabled.
- Task, target, module, and all-suite aggregate runs share one capture file in the aggregate run directory instead of writing per-unit capture files.
- Documented that capture does not redact automatically; users should sanitize sensitive data in their own fixtures before calling `capture_io()`.

## 0.3.2 - 2026-06-09

### Fixed

- Removed the legacy `base_request_grpc` parser field so gRPC-labeled request bodies no longer create a separate default gRPC request path.
- Kept `基础请求体（gRPC）` as a compatible Markdown label when it contains valid JSON, routing it into the unified JSON request binding used by default HTTP and `case_flow` `request_ref`.
- Removed the planner diagnostic that blocked default request generation for cases whose scenario variables mention gRPC.
- Removed legacy text-format gRPC base request blocks from bundled coupon-system cases and suites.

### Changed

- Updated case-format docs, troubleshooting docs, bundled templates, and local agent skills to describe `default_http` plus explicit `case_flows` / `case_bodies` as the supported gRPC path.

## 0.3.1 - 2026-06-09

### Changed

- Removed the incomplete `default_grpc` codegen strategy. gRPC, SDK, and multi-endpoint cases now require explicit fixture/helper wiring through `case_flows` or `case_bodies`.
- Simplified the package fallback codegen config to a generic HTTP default instead of carrying coupon/recommend example semantics.
- Updated bundled workspace templates, local agent skills, and user docs to describe `default_http` as the only built-in default strategy.

### Fixed

- Parsed `基础请求体` and `基础请求体（JSON）` as default JSON request bodies while keeping `基础请求体（HTTP）` as a compatible alias.
- Refreshed coupon-system generated pytest files so freshness checks match the new HTTP-only default emitter output.

## 0.3.0 - 2026-06-08

### Added

- Added profile request binding through JSON Patch so suite profiles can express precise request changes, including dict replacement, list updates, removals, and profile-variable injection.
- Added structured assertions for JSONPath, list traversal, length checks, and field-in-set checks without falling back to raw Python bodies.
- Added richer codegen diagnostics through `--explain` and `--health-report`, including request bindings, review hints, structured assertion targets, and profile variable usage.
- Added helper modules for request binding and structured assertion rendering.
- Added calibration API map coverage for the built-in coupon system example.

### Changed

- Reworked coupon system suites to use structured `case_flows` and fixture/helper methods instead of `case_bodies`.
- Clarified the fixture/helper boundary: `case_flows` orchestrate generated variables and should not directly reference pytest fixture names such as `tmp_path` or `caplog`.
- Updated README, profile guide, troubleshooting guide, scaffold/codegen skills, and workspace template skills for the profile binding architecture.
- Updated the workspace template and skill references around request patches, profile variables, structured assertions, and case-flow boundaries.

### Fixed

- Strengthened profile validation for request bindings, structured assertions, manual/skipped handling, and case-flow semantics.
- Fixed generated coupon system pytest freshness after profile rewrites.

## 0.2.1 - 2026-05-31

### Changed

- Hard-converged profile locations so module profiles live under `test_workspace/targets/{target}/profiles/profile_{module}.md` and suite profiles follow their suite directory as `profile_{suite}_suite.md`.
- Simplified the packaged workspace skill template to a root `skills/` directory so users can copy skills into the agent integration they use.
- Refreshed README, getting-started, scaffold, codegen, emitter, and maintain guidance around target/module/suite selectors.

### Fixed

- Updated CI to validate the current `test_workspace/generated` layout and the root `skills/` template packaging path.
- Updated empty-workspace CI validation to use `aitest doctor` instead of requiring `codegen --all` before any target registry exists.

## 0.2.0 - 2026-05-30

### Added

- Added target/module/suite/task registry support for decoupled test workspaces.
- Added target-aware generated pytest layout and report buckets for target, module, suite, case, and task executions.
- Added registry maintenance CLI helpers for registering suites and creating task manifests.
- Added package-level helper modules and workspace config loading through the unified `aitest_config/aitest.yaml`.

### Changed

- Reworked codegen, run, report, doctor, and workspace template flows around target-aware suites.
- Replaced legacy split project config files with the unified `aitest.yaml` workspace configuration.
- Updated bundled Codex, Claude, and agents skills to use generic target/module parameters and project-neutral examples.
- Improved CLI help text so agents and users can discover the main workflow from `aitest --help` and command-level help.

## 0.1.6 - 2026-05-28

### Added

- Added the `test-maintain` skill as a maintenance router for test asset updates, including Codex, Claude, agents, and initialized workspace template copies.

### Changed

- Ignored local agent settings and local test backup directories so personal machine state does not pollute release diffs.

## 0.1.5 - 2026-05-28

### Added

- Added unique report run IDs with microsecond precision and a random suffix to prevent parallel `aitest run` executions from writing to the same report directory.
- Added `AITEST_ENV_FILE` loading for `aitest run`, injecting configured env-file values into the pytest subprocess while recording only variable names in reports.
- Added `require_env()` and `require_envs()` helpers so fixtures can report missing runtime inputs as `PRECONDITION_MISSING` instead of generic fixture failures.

### Changed

- Updated report output for env-file blocked runs and env-file metadata.
- Updated scaffold skills and workspace templates to generate fixture env checks through `require_env()`.

## 0.1.4 - 2026-05-27

### Changed

- Reworked the Chinese README into a 3-minute onboarding entry that covers installation, workspace initialization, core workflow, CLI commands, AI skills, codegen paths, and safety boundaries.
- Updated the English README to match the current workspace, suite profile, doctor, upgrade, and reporting workflows.
- Rewrote the packaged workspace README so newly initialized projects get clearer next steps for docs, knowledge, cases, fixture/profile, codegen, and reports.
- Refined the quickstart and migration guide to emphasize the real new-project workflow and clarify that `business.md`/`boundary.md` are organization conventions, not mandatory file names.

## 0.1.3 - 2026-05-26

### Added

- Added case-suite profile support so generated pytest can be organized by Markdown case files instead of only module-level profiles.
- Added workspace upgrade support through `.aitest/workspace.json` manifests and the `aitest upgrade` command.
- Added upgrade-aware workspace template metadata, including packaged skill reference files and case-suite directories.

### Changed

- Refactored codegen execution into module and suite runners to reduce CLI orchestration complexity.
- Strengthened profile validation, doctor checks, and scaffold/codegen skill guidance for new-project migrations.
- Split long skill files into focused `refs/` documents across Codex, Claude, agents, and workspace templates.

## 0.1.2 - 2026-05-20

### Added

- Added `aitest doctor` for lightweight workspace diagnostics, including profile validation and generated pytest freshness checks.
- Added open-source onboarding assets: issue templates, pull request template, contributing guide, English README, roadmap, and full `coupon_system` example guide.
- Added a formal migration guide and project code-reading guide, replacing older informal codegen teaching notes.
- Added project-learning skill notes and a P2 codegen target extension spec for future API/UI/E2E/Contract boundaries.

### Changed

- Renamed public project branding from `openTester` to `aitest-kit` across package metadata and documentation.
- Reworked README positioning and quickstart content for PyPI-first installation and new-project workspace usage.
- Updated CI generated-test collection dependencies to include server extras.

## 0.1.1 - 2026-05-10

### Added

- Added PyPI-ready package metadata, including README long description, MIT SPDX license, license file, classifiers, keywords, and project links.
- Added a full `discount_system` external-project migration acceptance record, covering init, knowledge build, test design, codegen, real pytest execution, and emitter-build smoke analysis.
- Added PyPI/TestPyPI release commands and irreversible-upload notes to the v0.1 release spec.

### Changed

- Updated install documentation to use the PyPI package path while keeping local wheel installation instructions for release validation.
- Clarified the `test-codegen` skill workflow so first-pass AI exploration must be fed back into fixture/profile/case_flow before final delivery.

## 0.1.0 - 2026-05-08

### Added

- Added the `aitest` CLI with `init`, `codegen`, `run`, and `report` commands.
- Added a single packaged project workspace template under `aitest_kit/templates/project_workspace/`.
- Added `aitest init --target <dir>` for creating a clean workspace for one target system.
- Added `--workspace <dir>` support so codegen, run, and report can operate outside the source repository.
- Added profile JSON Schema and semantic validation as a hard gate for normal codegen, `--check`, `--dump-ir`, `--explain`, and promotion analysis.
- Added Case IR dump/explain/check flows for understanding generated pytest output.
- Added structured execution reports through `aitest run` and `aitest report`.
- Added Quickstart, profile guide, troubleshooting guide, and new-project migration playbook.

### Supported In 0.1

- Local, file-based test workspaces.
- Markdown test cases as the source of generated pytest.
- Module-level `codegen_profile_{module}.md` files for request overrides, assertion rules, `case_flows`, and `case_bodies`.
- Generated pytest freshness checks before structured test execution.
- Local AI collaboration assets through `AGENTS.md`, `CLAUDE.md`, and `.codex/.claude/.agents` skills.

### Not Supported In 0.1

- Web UI.
- Fully automatic migration of a new target system.
- Automatic extraction of `case_flows` from verified pytest.
- Automatic application of promotion patches.
- Automatic modification of target-system business code.
- Guaranteed zero-configuration support for every language, protocol, or framework.

### Experimental

- Codegen health and promotion reports are intended for review and migration planning.
- `case_flows` are stable enough for generated tests, but their step vocabulary may still grow in later minor versions.
- Internal Python module APIs under `aitest_kit.codegen` may change; the public surface is the CLI, workspace layout, Markdown case format, and profile schema.

### Security And Privacy

- Do not commit `.env` files, service credentials, access tokens, or production data inside an AITest workspace.
- Generated reports may contain request IDs, response bodies, assertion messages, and service error details; treat `test_workspace/reports/` as test evidence that may require review before sharing.
- Keep secrets in environment variables or local secret managers. Fixtures should fail clearly when a required environment variable is missing.
- `aitest-kit` does not sanitize target-system responses automatically in v0.1.
