# Sága's research and improvement ideas

**Sága | RuneForgeAI Research Skald**

Cumulative daily repository-specific proposals. These are suggestions from review, not implemented changes or executed tests. A date with no new qualifying proposal is not a statement about repository quality. Source revisions are identified where the original review recorded them.

## 2026-12-16

Head `a4d1f7ec`; scope: mythic_vibe_cli/cli.py; README; packaging.

1. main: log restart attempt and preserve arguments; mocked restart.
2. _restart_budget: distinguish invalid, exhausted and default config; fixture all.
3. _coerce_exit_code: document bool/int/string/None; test aliases.
4. _emit_crash_message: distinguish saved vs unavailable report; unwritable path fixture.
5. _write_crash_report: version and bound retention; test expiry in temporary state.
6. _write_crash_report: redact sensitive argument values; use synthetic markers.
7. _state_root: expose setting that selected path; test override/default precedence.
8. _safe_stdout/_safe_stderr: test separate redirected encodings.
9. __getattr__: define compatibility export allowlist and deprecation notice; valid import and typo fixture.
10. project scripts: document non-colliding mythic-vibe alias; smoke-test alongside Mythic Agent.

## 2026-12-17

1. parse_sums: report contradictory duplicate names rather than overwriting an earlier digest; verify duplicates with two fixture digests.
2. fetch_sha256sums: inject the opener so timeout and decoding cases are covered offline; assert a synthetic timeout is translated cleanly.
3. render_table: emit a deterministic digest of the normalized input manifest for review provenance; compare output from the same logical data in different input order.
4. Checksum tool main: support an already downloaded manifest for reproducible release preparation; compare online-stub and offline output byte-for-byte.
5. Checksum tool main: add a strict completeness option for releases but preserve reporting mode; omit one target in a fixture and verify both modes.
6. Checksum tool main: fail early if version and release-tag syntax can't form expected artifact names; test empty and whitespace-only values.
7. WASI audit _walk_python_files: stabilize output ordering for files created in different orders; compare audits of mirrored temporary trees.
8. WASI audit _imports_from_file: expose parse-skipped files in report coverage so estimates can't silently count them as clean; test a syntactically invalid Python fixture.
9. WASI audit _dynamic_import_call_sites: distinguish literal unresolved imports from computed names in its report; inspect two tiny snippets for expected categories.
10. WASI audit render_text: keep report version alongside the stdlib snapshot version so older audits can be compared accurately; verify both appear in output.

## 2026-12-18

1. `doctor_fix.py FixReport.to_dict`: include a versioned reason code; validate fixtures.
2. `_insert_unreleased_block`: document newline-preservation policy; compare LF/CRLF cases.
3. `run_doctor_fix`: summarize dry-run changes in file order; ensure same sequence on actual temporary fixture.
4. `stack_detector.py _load_pyproject`: distinguish valid empty project metadata from parse failure; check both.
5. `DetectedStack.primary_language`: report deterministic tie-breaking; test mixed fixtures.
6. `rehydrator.py _latest_by_updated`: stable tiebreak for equal timestamps; permute inputs.
7. `SessionBrief`: name skipped data categories without exposing content; compare absent/empty state.
8. `render_brief_text`: render multiline entries unambiguously; test structured notes.
9. `wyrd_oracle.py _interpret_oracle_verdict`: keep unknown distinct from successful result; use mock response types.
10. `ThorGuardian.guard`: inject controllable time for retry and cooldown tests; verify failure then recovery.

## 2026-12-19

Default branch `development` at [`a4d1f7ec3f3d`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/a4d1f7ec3f3d96a919f8b9ec9ec9d74d8ba0e86c); active.

1. `build_session_brief`: make source age visible alongside summaries; fake an outdated context fixture.
2. `build_session_brief`: bound per-category context budget and record omitted counts; test many competing entries.
3. `render_brief_text`: ensure an empty brief produces a clear no-context marker; snapshot CLI output.
4. `DetectedStack.detected_languages`: table-test stability with multiple installed language projects.
5. `_detect_python`: preserve a first-class signal for library-only workloads versus command entry points; check minimal projects.
6. `_detect_node`: document how workspace roots and nested package manifests contribute; test mixed monorepo fixtures.
7. `detect_stack`: emit structured evidence for why a detector won, without raw paths; verify with synthetic Python/Node roots.

## 2026-12-20

Default branch `development` at [`a4d1f7ec3f3d`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/a4d1f7ec3f3d96a919f8b9ec9ec9d74d8ba0e86c); active.

1. `build_session_brief`: add a store-level query for recent decisions instead of loading then sorting every decision; verify equivalent results on a graph larger than the requested limit.
2. `build_session_brief`: keep phase artifact membership distinct from exact phase-label display so a deliberately renamed phase cannot silently mix unrelated tags; test two similarly named phases.
3. `render_brief_text`: separate presentation of a genuinely empty graph from a nonempty graph with no entries for the selected phase; snapshot both outcomes for the CLI.

## 2026-12-21

Default branch `development` at [`a4d1f7ec3f3d`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/a4d1f7ec3f3d96a919f8b9ec9ec9d74d8ba0e86c); active.

1. _latest_by_updated: break equal timestamps by stable entity ID to prevent old inputs from arbitrarily switching displayed handoffs; test reversed fixture insertion.
2. SessionBrief.to_dict: document and fixture-test serialized schema for optional/null summaries and empty arrays so downstream renderers can distinguish both; compare encoded snapshots.
3. build_session_brief: split store-read and pure presentation tests around a counting in-memory store, proving the brief assembly does no writes on every empty/nonempty case.

## 2026-12-22

Default branch `development` at [`a4d1f7ec3f3d`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/a4d1f7ec3f3d96a919f8b9ec9ec9d74d8ba0e86c); active.

1. _detect_python: validate project metadata is a mapping before reading optional dependencies, avoiding a parseable but wrong-shaped manifest causing an inspector exception; check a boolean project value and a valid table.
2. _detect_python: parse requirement names instead of searching for tool substrings across joined dependency text, so related but distinct package names cannot be mistaken for a configured test runner; compare exact pytest and pytest-adjacent synthetic package names.
3. _detect_node: emit a lockfile-ambiguity note when npm, Yarn and pnpm files coexist instead of presenting the priority winner as unambiguous; use a scratch manifest with each lockfile individually and collectively.
4. _detect_node: treat whitespace-only lint and test commands as absent, so scaffolding does not generate commands with no usable script; inspect empty, whitespace and real mock commands.
5. DetectedStack: store notes in an immutable tuple to match the frozen result's intended value stability while preserving the serialized list; check a caller cannot mutate the captured diagnostic after detection.
6. pyproject.toml: add the Python 3.10 TOML compatibility dependency to the base runtime if stack detection is expected to parse manifests without the test extras, or document the optional fallback explicitly; check a base-only install with a minimal TOML fixture.
7. pyproject.toml: replace the all-module mypy ignore_errors override incrementally for the manifest inspector first, so a typed public boundary receives real checking; run type fixtures for successful manifests and invalid shapes.
8. _detect_node: compare package manager metadata in the manifest with the detected lockfile and expose any mismatch in notes, reducing wrong scaffolding choices; test a consistent pin and a conflicting pin.

## 2026-12-23

Default branch `development` at [`a4d1f7ec3f3d`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/a4d1f7ec3f3d96a919f8b9ec9ec9d74d8ba0e86c); active.

1. LLMQueue.enqueue: use a monotonic serial tie-break field in priority entries rather than relying solely on floating-point enqueue timestamps with the request object as a final comparison; enqueue same-priority requests under a constant fake clock and assert FIFO order.
2. LLMQueue.process_sync: wait for the specific submitted request rather than returning whichever pending request process_next removed; simulate two queued synthetic prompts with different priorities and verify each caller receives its own result.
3. LLMQueue._process_request: enforce a single processing owner across worker and synchronous entry points; run a stub that records overlapping execution and assert the maximum active count is one.
4. LLMQueue.enqueue: route cache-hit return through the same callback contract as an ordinary completion; compare callback count and result under successful cache miss and hit.
5. LLMRequest.wait_time/execution_time: measure elapsed intervals from a monotonic clock while retaining wall time separately for display; simulate a wall-clock correction and assert durations stay non-negative.
6. LLMQueue.enqueue: separate explicit rejection count from admitted-request metrics, so the summary can reconcile arrivals, rejects and outcomes; exercise a one-slot synthetic queue plus a rejected enqueue.
7. LLMQueue.stop_worker: report whether its bounded join actually ended the worker instead of unconditionally logging stoppage; use a stub worker that finishes after the supplied join deadline.
8. LLMQueue worker and process_next: balance queue get operations with task_done even on processing exceptions, enabling reliable drain tracking; exercise both successful and failing synthetic requests.
9. LLMQueue._prompt_fingerprint: distinguish exact text variants rather than lowercasing and collapsing meaningful formatting in game dialogue or code-like text; verify two differently formatted harmless inputs keep separate result entries.
10. YggdrasilAIRouter._load_social_protocols: key cached chart data by the resolved configuration directory rather than a single class-level global; instantiate two routers with separate fictional chart fixtures and verify independent views.

## 2026-12-24

Default branch `development` at [`a4d1f7ec3f3d`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/a4d1f7ec3f3d96a919f8b9ec9ec9d74d8ba0e86c); active.

1. plugins/circuit_breaker.py _resolve_threshold: require a positive integer excluding booleans for explicit thresholds, rather than converting arbitrary positive numeric values through int; table-test explicit fractional, Boolean, invalid and valid values with a fake environment.
2. plugins/circuit_breaker.py _resolve_threshold: expose the resolved threshold source and an invalid-setting note in the operator snapshot, without exposing environment values; check constructor, valid environment and fallback scenarios.
3. plugins/circuit_breaker.py CircuitBreaker: tag completion reports with the invocation generation so an old success cannot clear a record established by a newer operator reset and subsequent failures; use two synthetic overlapping invocations and an intervening reset.
4. plugins/circuit_breaker.py CircuitBreaker.snapshot: offer an explicit read-only lookup for a single registered plugin, making a missing history distinct from a known closed record without constructing full diagnostics; test both states without registering or invoking anything.
5. context/file_filters.py FileFilterRules._pattern_matches: make directory-prefix glob behavior explicit and test the existing wildcard directory defaults against nested ordinary fixture paths; ensure matching and neighboring nonmatching directories are distinguished.
6. context/file_filters.py FileFilterRules.classify: record the matching include pattern for included decisions just as excluded decisions retain their rule, so explain output can attribute selection; check a synthetic configuration with two include patterns.
7. context/file_filters.py FileFilterRules: define and test the distinction between root-scoped directory rules and basename rules for nested directories; use fake project paths and avoid inspecting files outside the supplied fixture.
8. context/file_filters.py _last_match: simplify the redundant inverted/noninverted assignment into a single last-matching-rule update, preserving existing precedence; table-test three overlapping benign patterns and a blank/comment rule.

## 2026-12-25

Default branch `development` at [`a4d1f7ec3f3d`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/a4d1f7ec3f3d96a919f8b9ec9ec9d74d8ba0e86c); active.

1. output.py write_line: allow a literal-text mode when invoking Rich, preserving square brackets in ordinary source/path messages rather than interpreting them as markup; snapshot a synthetic bracketed filename in both plain and Rich output modes.
2. output.py write_line: select Rich's target and terminal capabilities explicitly from the chosen output stream, keeping redirected diagnostics deterministic; compare a fake terminal and non-terminal stream.
3. output.py configure_output: provide a scoped context manager restoring the previous quiet/verbose configuration, so nested CLI invocations in one test process do not leak output state; verify two nested overrides and teardown after a stub exception.
4. output.py write_json: set explicit JSON error semantics for a nonfinite numeric value, avoiding machine-oriented output that strict JSON readers cannot accept; test finite synthetic payload and NaN using a strict parser.
5. output.py write_json: expose a typed serialization error before attempting stdout publication, allowing callers to distinguish invalid data from output failures; use a fabricated nonserializable object and independently failing mock stream.
6. output.py write_bullet/write_key_value: define whether multiline values are rendered as aligned continuation lines, improving readability without altering machine format; check two multiline synthetic messages at different indentation levels.
7. errors.py CliError: add a stable optional diagnostic code distinct from the human message and process exit status, permitting machine consumers to distinguish errors that share exit categories; test two synthetic errors sharing the same exit status.
8. errors.py format_error: preserve an empty versus absent hint policy in test fixtures and normalize multiline hint indentation, so an operator can read long hints without mistaking continuations for unrelated errors; snapshot empty, absent and multiline examples.

## 2026-12-26

Default branch `development` at [`a4d1f7ec3f3d`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/a4d1f7ec3f3d96a919f8b9ec9ec9d74d8ba0e86c); active.

1. TaskNode.to_dict/from_dict: round-trip max_retries and timeout_seconds as authored rather than reverting them to defaults on restoration; compare an offline task fixture with nondefault values.
2. TaskNode.to_dict/from_dict: preserve explicit false, zero and empty result values distinctly from absent result, using typed serializable values; test each through a local JSON fixture.
3. TaskNode.from_dict: restore retry_count consistently with its serialized representation so reopening a task does not reset retry consumption; use a partially retried task snapshot.
4. DAG.add_node: reject duplicate node identity or define a separate atomic replace operation that reconciles old dependency and reverse edges; test a benign replacement with changed parents.
5. DAG.remove_node: keep dependent task requirements explicit rather than silently treating removed predecessors as completed prerequisites; remove an uncompleted parent and inspect the child's eligibility.
6. DAG.mark_completed/mark_failed: enforce exclusive terminal state membership so repeated contradictory completion records cannot count a node twice; apply both terminal transitions to a fixture and check is_finished.
7. DAG.get_ready_tasks: define whether skipped nodes are terminal, and avoid silently returning them as ready; test explicit skipped state alongside an ordinary pending node.
8. DAG.get_execution_order: return a typed incomplete-order diagnostic including unresolved-node count when a cycle prevents complete traversal; compare a simple acyclic graph and two-node cycle.
9. DAG.get_execution_order: specify deterministic secondary ordering for equal-priority nodes, including children exposed from unordered sets; compare repeated traversal across insertion permutations.
10. DAG.from_dict: validate restored completed/failed identity sets against actual node records before publishing a restored graph, avoiding impossible terminal counts; test an unknown ID and inconsistent terminal sets.

## 2026-12-27

Default branch `development` at [`a4d1f7ec3f3d`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/a4d1f7ec3f3d96a919f8b9ec9ec9d74d8ba0e86c); active.

1. RuneIntent.update: use weighted sampling without replacement by rune identity if the intended fictional three-rune spread requires three distinct symbols; assert no duplicate symbol in deterministic weighted examples and document the chosen rule.
2. RuneIntent.update: accept an explicit random generator so independent fictional sessions cannot affect each other's draw sequence through global random state; compare two seeded independent toy sessions.
3. RuneIntent.from_dict: validate all three rune names and spread length before replacing the current state, avoiding a later unpacking or dictionary lookup failure during context construction; test malformed save data and an ordinary spread.
4. RuneIntent.from_dict: retain validated owned copies of spread and nested history rather than referencing the caller's mutable save object; mutate a benign input after restore and verify narrative context remains unchanged.
5. RuneIntent.to_dict: return an independently owned save snapshot, so editing displayed export metadata cannot mutate the active fictional game state; edit a returned nested spread and re-read.
6. RuneIntent.update: define an explicit policy for turn-count rollback after loading an older checkpoint, preventing a previous later draw timestamp from postponing the next draw indefinitely; test synthetic turn sequences 12, 3, 4, 6.
7. RuneIntent.to_dict/from_dict: include the configured draw interval in a versioned save format with a default for old records; round-trip an alternate interval and legacy fixture.
8. RuneIntent.get_narrative_condition_hints: use a secondary condition-name ordering for equal absolute weights, providing reproducible narrative hints without changing symbolic calculations; compare two equivalent toy spread permutations.

## 2026-12-28

Default branch `development` at [`6800d85a665a`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/6800d85a665ae1d8b62f65c0caeb04bbd5c5fe69); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: mythic_vibe_cli/runtime/file_mutation_queue.py, event_bus.py, proposal history.

1. mythic_vibe_cli/runtime/file_mutation_queue.py file_mutation_queue: reconcile documented arrival-order serialization with threading.Lock's unspecified waiter order; implement ticketed ordering or weaken promise explicitly; barrier-test three queued synthetic operations.
2. mythic_vibe_cli/runtime/file_mutation_queue.py file_mutation_queue: ensure reference reservation is undone if acquisition itself raises before the yield/finally block; inject a mocked interrupted acquire and assert registry cleanup.
3. mythic_vibe_cli/runtime/file_mutation_queue.py file_mutation_queue: detect nested same-thread acquisition of the same resolved path and fail clearly or specify reentrant behavior rather than deadlock; run a bounded synthetic nesting test.
4. mythic_vibe_cli/runtime/file_mutation_queue.py _mutation_queue_key: cover Path.resolve exceptions under the declared path-resolution policy; exercise missing target, symlink loop and a fabricated failed resolution.
5. mythic_vibe_cli/runtime/event_bus.py EventBusController.on: give subscriptions individual registration identities rather than remove by callable equality, allowing the same callback to be independently unsubscribed twice; test repeated/unordered unsubscribe and remaining registration.
6. mythic_vibe_cli/runtime/event_bus.py EventBusController.emit: expose count of invoked/failed handlers as optional structured diagnostics while preserving continue-on-exception; test a failing observer followed by a successful one.
7. mythic_vibe_cli/runtime/event_bus.py EventBusController.clear: document whether in-flight snapshots continue through clear and prove next emit sees no subscribers; test barrier blocked emission and concurrent clear.
8. mythic_vibe_cli/runtime/event_bus.py EventBusController.emit: use an injectable error sink so traceback logging failure cannot interrupt other handlers; mock a failing diagnostic stream and successful later handler.

Limitations: No repository execution or file mutation.

## 2026-12-29

Default branch `development` at [`8479163751ab`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/8479163751abfe080248fd6858e02beef4caf664); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: cost_guard.py, plugins/circuit_breaker.py, context/file_filters.py; cumulative ledger; persistence/json_store.py.

1. mythic_vibe_cli/ai/cost_guard.py _parse_cap_env: require finite positive cap and distinguish invalid configured cap from intentionally absent cap, avoiding a typo silently defeating budget policy. Test NaN, infinity, malformed and valid values.
2. mythic_vibe_cli/ai/cost_guard.py _extract_observed_cost: reject bool, negative and nonfinite amounts from totals, documenting credit/refund treatment separately. Test artificial cost records that would otherwise distort spending.
3. mythic_vibe_cli/ai/cost_guard.py compute_today_spend_usd: stream ledger lines rather than read/split full history; compare sum and memory scaling on small/large synthetic ledgers.
4. mythic_vibe_cli/ai/cost_guard.py compute_today_spend_usd: expose confidence/invalid record counters and distinguish unreadable ledger from zero spend; test missing file, decode error, malformed line and valid ledger.
5. mythic_vibe_cli/ai/cost_guard.py check_budget: validate projected cost instead of coercing invalid/negative estimates into zero; preserve unknown estimates as a distinct decision. Table-test invalid, zero and valid estimates.
6. mythic_vibe_cli/ai/cost_guard.py check_budget: introduce a separate optional atomic reservation contract for concurrent calls under a cap, leaving pure read available for dry runs. Use synchronized fake providers to show two admissions cannot each consume the same remaining budget.
7. mythic_vibe_cli/persistence/json_store.py FileLock.__enter__: release descriptor and remove only the just-created lock on failure writing its PID marker; simulate write failure and verify subsequent acquisition possible.
8. mythic_vibe_cli/persistence/json_store.py FileLock.__exit__: avoid unlinking a legacy lock unless this invocation owns it, so a spurious/repeated exit cannot erase another holder's lock. Test disposable acquired/released/reacquired fake lock.
9. mythic_vibe_cli/persistence/json_store.py JsonStateStore.backup_status: use atomic uniquely reserved backup names rather than existence-check/copy collisions across concurrent writers. Test two mocked same-timestamp copies in a temporary directory.
10. mythic_vibe_cli/persistence/json_store.py JsonStateStore.read_payload: distinguish genuinely missing state from state that disappears between existence check and read, with a typed retry/reconciliation result. Inject a FileNotFoundError during fixture read.

Limitations: Static review only; no tests executed or repository changes.


## 2026-12-30

Default branch `development` at [`48e263d560a1`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/48e263d560a1e28883259a4b07c441900fdb8c0f); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Static source review: mythic_vibe_cli/context/visualize.py, mythic_vibe_cli/context/schema.py, mythic_vibe_cli/context/rehydrator.py; cumulative SAGA_IDEAS.md including Dec 29.

1. **mythic_vibe_cli/context/visualize.py _mermaid_safe_label** — Escape quotes, line endings and delimiter-sensitive characters with format-native encoding.
   - Payoff: Render ordinary multiline or quoted entity names correctly.
   - Check: Golden Mermaid output and parser check on harmless fixtures.
2. **mythic_vibe_cli/context/visualize.py render_dot** — Encode backslashes and newlines as well as quotation marks for DOT labels.
   - Payoff: Preserve literal names and syntactic validity.
   - Check: Graphviz parser test with synthetic paths and newlines.
3. **mythic_vibe_cli/context/visualize.py _scope_to_node** — Deduplicate center/neighbors by ID across self-loops and multiple edge kinds.
   - Payoff: Avoid duplicate nodes.
   - Check: Fixture with self-loop and two relations to same neighbor.
4. **mythic_vibe_cli/context/visualize.py _scope_to_node** — Select edges by endpoint scope through indexed store query instead of scanning all edges.
   - Payoff: Focused rendering scales with selected subgraph.
   - Check: Compare results and query counts on toy sparse/dense graphs.
5. **mythic_vibe_cli/context/visualize.py render_mermaid** — Use prebuilt ID membership set rather than refetching both endpoint records per edge.
   - Payoff: Avoid N+1 lookups.
   - Check: Fake store counts calls while output stays equivalent.
6. **mythic_vibe_cli/context/visualize.py render_dot** — Match Mermaid's orphan edge handling and surface skipped count in explicit diagnostic mode.
   - Payoff: Exporters agree on graph coverage.
   - Check: Synthetic orphan edge with both formats.
7. **mythic_vibe_cli/context/visualize.py render_mermaid; render_dot** — Canonical sort by entity ID and edge tuple for reproducible output independent of query order.
   - Payoff: Stable artifact diffs.
   - Check: Shuffle fake store lists and compare bytes.
8. **mythic_vibe_cli/context/rehydrator.py build_session_brief** — Apply recent decision sort/limit in indexed storage query rather than loading all decisions.
   - Payoff: Bound session-start resource usage.
   - Check: Compare selected order and rows fetched for large synthetic fixture.
9. **mythic_vibe_cli/context/rehydrator.py build_session_brief** — Introduce explicit phase-artifact count/budget with omitted coverage metadata.
   - Payoff: Prevents huge handoff prompt when phase has many tagged objects.
   - Check: 1000 synthetic phase artifacts and narrow budget.
10. **mythic_vibe_cli/context/rehydrator.py render_brief_text** — Separate entire empty graph from nonempty graph with no matching brief sections.
   - Payoff: Avoid suggesting unnecessary rescan.
   - Check: Fixtures with empty store and populated unrelated kind.

Coverage note: Sampled source only; proposals untested, no code executed.



## 2026-12-31

Default branch `development` at [`095bdfa00a15`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/095bdfa00a1537c54e01b2ee2631fd1b068dc3ac); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **mythic_vibe_cli/runtime/timings.py record** — Inject a monotonic clock adapter in testable recorder object.
   - Payoff: Deterministic timing verification without sleeps.
   - Check: Fake clock yields exact elapsed milliseconds.
2. **mythic_vibe_cli/runtime/timings.py record** — Create recorder scope per invocation rather than a shared module clock for interleaved operations.
   - Payoff: Prevents unrelated timing series from contaminating measurements.
   - Check: Interleave two synthetic recorder scopes.
3. **mythic_vibe_cli/runtime/timings.py reset_timings** — Document enable-transition baseline and reset when timing becomes newly enabled.
   - Payoff: First timed entry excludes entire disabled session.
   - Check: Toggle setting with fake clock.
4. **mythic_vibe_cli/runtime/timings.py record** — Add bounded entries and dropped-entry count for long diagnostic sessions.
   - Payoff: Prevent retained instrumentation growth.
   - Check: Record 1,000 mock entries at cap 10.
5. **mythic_vibe_cli/runtime/timings.py print_timings** — Snapshot records at rendering start and expose explicit clear-after-print option.
   - Payoff: Repeat reporting can intentionally retain or drain data.
   - Check: Two print calls exercise each option.
6. **mythic_vibe_cli/runtime/timings.py print_timings** — Offer machine-readable timing summary with full precision and display formatting kept separate.
   - Payoff: Automated regressions compare elapsed values without text parsing.
   - Check: Validate synthetic JSON and rounded text.
7. **mythic_vibe_cli/runtime/timings.py print_timings** — Escape control characters in diagnostic labels.
   - Payoff: Avoid broken multiline timing output.
   - Check: Label containing newline displays on one line.
8. **mythic_vibe_cli/runtime/source_info.py synthetic_source_info** — Validate scope and origin literal at runtime with named errors.
   - Payoff: Invalid extension provenance is diagnosed at construction.
   - Check: Synthetic invalid scope and origin.
9. **mythic_vibe_cli/runtime/source_info.py SourceInfo.to_dict** — Provide schema/version-aware inverse parser with optional base directory preserved.
   - Payoff: Round-trip provenance for persistent extension records.
   - Check: Round-trip None and nonempty base_dir.
10. **mythic_vibe_cli/runtime/source_info.py synthetic_source_info** — Reject empty source and path strings with specific diagnostics.
   - Payoff: Avoid provenance records lacking attribution.
   - Check: Valid relative path plus blank values.

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `development` at [`65e330c41669`](https://github.com/hrabanazviking/Viking-Code-Mythic-Engineering-CLI-Vibe-Coding/tree/65e330c41669fb2a35ec2ff86cb15ec32f5da600); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **mythic_vibe_cli/runtime/cross_process_lock.py cross_process_lock** — Deadline input validation: Validate finite nonnegative deadline and finite strictly positive polling interval before opening lock file.
   - Payoff: Prevents hangs or busy looping on invalid timing settings.
   - Check: Table-test infinities, NaN, zero poll and valid immediate deadline..
2. **mythic_vibe_cli/runtime/cross_process_lock.py cross_process_lock** — Clock and sleeper injection: Expose test seam for deadline clock and poll sleep while preserving default monotonic behavior.
   - Payoff: Deterministic acquisition timing regressions without real waiting.
   - Check: Synthetic contention and fake clock advance..
3. **mythic_vibe_cli/runtime/cross_process_lock.py cross_process_lock** — Actual wait receipt: Emit optional elapsed acquisition and attempts telemetry with no state contents.
   - Payoff: Distinguishes lock contention from storage write latency.
   - Check: Fake immediate and contended acquisitions..
4. **mythic_vibe_cli/runtime/cross_process_lock.py cross_process_lock** — Explicit contention error classification: Distinguish known busy error from other OS failures in platform lock adapters.
   - Payoff: Reports real I/O faults instead of generic timeout.
   - Check: Mock busy versus unsupported filesystem error..
5. **mythic_vibe_cli/runtime/cross_process_lock.py cross_process_lock** — Canonical sidecar location: Resolve/document consistent lock path policy across relative and absolute invocation before acquiring.
   - Payoff: Makes cooperating callers agree on lock identity.
   - Check: Two equivalent disposable path spellings..
6. **mythic_vibe_cli/persistence/json_store.py JsonStateStore.write_state** — Version-aware compare and write: Offer expected revision/digest under same lock for read-modify-write callers.
   - Payoff: Prevents stale state overwriting newer state.
   - Check: Synthetic two readers and conflicting update; reject stale revision..
7. **mythic_vibe_cli/persistence/json_store.py JsonStateStore.write_state** — Serialization validation before backup: Prepare validated serialized candidate before copying previous state.
   - Payoff: Avoids backup creation from a write that cannot serialize.
   - Check: Fixture invalid serializable state and unchanged backup set..
8. **mythic_vibe_cli/persistence/json_store.py JsonStateStore.write_state** — Backup retention proposal: Provide opt-in retention count/age plan that lists eligible historical files without deleting by default.
   - Payoff: Makes backup growth visible and controlled by operator.
   - Check: Temporary backups with varying timestamps plus corrupt quarantines..
9. **mythic_vibe_cli/runtime/event_bus.py EventBusController.emit** — Reentrant dispatch ordering: Document nested emit order and test it explicitly rather than treating synchronous order as obvious.
   - Payoff: Clarifies callback-driven event sequencing.
   - Check: Handler emits second channel; verify declared order with later outer handler..
10. **mythic_vibe_cli/runtime/event_bus.py EventBusController.on** — Callable admission: Reject non-callable event handler at registration with typed error instead of recording an unusable subscription.
   - Payoff: Moves extension diagnostic to setup.
   - Check: Pass noncallable and valid callback; only latter gets registered..

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.
