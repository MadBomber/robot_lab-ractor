## [Unreleased]

### Fixed
- `RactorNetworkScheduler`: a dependent task now receives its own dependencies' results as its message instead of whichever result happened to complete last. One dependency passes that result through unchanged; several are combined as `[name]` + result blocks in `depends_on` order, separated by a blank line (`RactorNetworkScheduler.message_for`).
- `sig/robot_lab/ractor.rbs` now declares `RobotLab::RactorPool::VERSION` instead of a `RobotLab::Ractor` module that must never exist.
- Example 02's live run is now opt-in via `RACTOR_LIVE=1` (it uses the local LM Studio provider; the old `ANTHROPIC_API_KEY` gate was wrong). Example usage headers use the real file names.

### Changed
- `RactorNetworkScheduler#memory` reader added. The `memory:` argument is retained but, as before, not shared with workers; comments and docs now say so.
- Requires `robot_lab` 0.6.3 or newer (adds the `RobotLab::Delegate` tool and binds each tool in a robot's `local_tools` to that robot on every run).
- Docs and code comments corrected to match the code: `RobotLab::Tool` / `parameter` DSL, `RobotLab::Network.new(parallel_mode: :ractor)`, global pool sizing, and the current limitation that robots cannot be constructed inside a worker Ractor.

### Removed
- `examples/xyzzy.rb` — unused; example 03 loads the Ractor-safe `Xyzzy` from the `robot_lab` checkout.

## [0.6.1] - 2026-11-19

### Changed

- **Minimum Ruby raised to 4.0.9.** `required_ruby_version` is now `>= 4.0.9` (was `>= 3.2.0`), and a `.ruby-version` file pins development to 4.0.9.
- **Requires `robot_lab ~> 0.6`** (was `~> 0.3.0`). Verified against robot_lab 0.6.1 and ruby_llm 2.2.3; no code changes were needed.

## [0.2.8] - 2026-09-09

Released in lockstep with `robot_lab` core v0.2.8: this gem now resolves the released core gem from RubyGems instead of the local sibling checkout (local-path development remains available via `BUNDLE_GEMFILE=Gemfile.local`). Also in this release: 5 reek false positives annotated inline, reek added to the development bundle, and gem lifecycle tasks moved to asgard.

### Added
- `.loki` Asgard task file: `test`, `rubocop`, `rubocop_fix`, `flog`, `flay`, `quality`, `build`, `install`, `release`, and `console` tasks via the Asgard task runner
- `flay_check` Rake task: structural code duplication gate (mass threshold 50); integrated into the `quality` Rake task
- `flay` and `minitest-reporters` gems added to development dependencies
- `test_output.txt`, `flay_output.txt`, `flog_output.txt`, and `rubocop_output.txt` added to `.gitignore`

### Changed
- `test/test_helper.rb`: test output redirected to `test_output.txt` via `$stdout` reassignment; `TerminalSummaryReporter` prints a single PASS/FAIL summary line to the terminal
- `Rakefile`: `rubocop` and `rubocop_fix` tasks removed (now owned by Asgard); `flay_check` integrated into the `quality` gate

## [0.2.1] - 2026-05-19

### Added
- `RactorWorkerPool` — shared pool of Ractor workers; tools marked `ractor_safe true` are automatically routed through it instead of running inline
- `RactorNetworkScheduler` — DAG-aware parallel execution of robot networks using Ractors; activated via `parallel_mode: :ractor` on a network
- `RactorBoundary` — `freeze_deep` utility for making values Ractor-shareable; raises `RactorBoundaryError` for values that cannot cross Ractor boundaries
- `RactorMemoryProxy` — thread-safe proxy exposing `RobotLab::Memory` to Ractor workers via `Ractor::Wrapper`
- `RactorJob` — Ractor-shareable frozen job value object used internally by the pool and scheduler
- `ractor_safe` class-level DSL for `RubyLLM::Tool` / `RobotLab::Tool` subclasses; inherited by subclasses
- `RobotLab.ractor_pool` / `.shutdown_ractor_pool` — process-level pool lifecycle methods added to the `RobotLab` module
- Ractor Parallelism guide (`docs/guides/ractor-parallelism.md`) covering both CPU-bound tools and parallel network pipelines

### Changed
- Version synchronized with robot_lab core 0.2.1

## [0.1.0] - 2026-05-07

- Initial release
