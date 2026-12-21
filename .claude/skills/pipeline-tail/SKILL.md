# /pipeline-tail — Auto-PR Pipeline Tail

> **Pipeline announcements — inherited.** This skill runs as a continuation of a parent pipeline (`/feature`, `/fix`, `/patch`). It inherits the parent's pipeline-id and display name. The parent calls `begin`; this skill calls `end`. Announce `start`/`done`/`fail`/`skip` around each non-interactive step below using the inherited pipeline-id. **Final output ordering (critical):** call `end` *before* emitting your final user-facing response. Your last message must be the deliverable itself (GATES log + PR link) with **no tool calls after it**.

> **Not user-invocable.** This skill is invoked by parent skills (`/feature`, `/fix`, `/patch`) at the end of their pipelines. It is not meant to be called directly by the user.

Shared tail sequence that runs after implementation is complete. Handles: quality gates with auto-fix retries, doc-updater, memory-review, commit, push, PR creation, and final GATES summary output.

## Caller-ships mode (`PIPELINE_TAIL_SHIP=caller`)

Check once at the start: `echo "${PIPELINE_TAIL_SHIP:-}"`. If it prints `caller`, whatever started this run pushes the branch and opens the PR itself, and this run may not. Everything else runs as written (checkpoint, every gate with its retries, doc sync, memory review, the commit), with three changes:

- **Step 4:** commit only. Skip the push: `pipeline-step.sh skip <pipeline-id> "Push" "caller ships"`.
- **Step 5:** skip it: `pipeline-step.sh skip <pipeline-id> "Create PR" "caller ships"`.
- **Step 6:** the final message is the PR description the caller will use (the Step 5 body: the ⚠️ failures block if any, Summary, Changes, Gates), with no `PR:` line.

The run is unattended: F2 below takes its unattended path. Anything a step would hold for the user's approval follows the caller's instructions for deferred approvals; never block waiting.

## Input Contract

The parent skill must provide:
- **pipeline-id** — the pipeline-step.sh ID in use (e.g., `feature-sprint`, `bug-fix`, `patch`)
- **display-name** — human-readable pipeline name (e.g., `Feature Sprint`, `Bug Fix`, `Patch`)
- **skill-type** — one of `feature`, `fix`, `patch` (used for GATES log labeling)
- **checks: required** — optional. <!-- stakes-signoff -->Present when the parent created a plan checks file. Step 6 then gates with `--require`. Runs started before the stakes change never pass it, so they get plain `gate`.<!-- /stakes-signoff -->

The parent skill is responsible for:
- Creating the branch (if on main) before any implementation work
- Running implementation steps (test-creator, feature-creator / fix code / patch code)
- Calling `pipeline-step.sh begin` at pipeline start

The parent skill must NOT:
- Call `pipeline-step.sh end` — the tail skill owns that
- Emit a GATES completion log — the tail skill owns that
- Commit, push, or create PRs — the tail skill owns that

## Steps

### 0. Resume check + checkpoint protocol (survivability)

The gate sequence below can span more than one openclaw `/claude` turn — a long or
backgrounded step (acceptance-tester, a full test-runner suite, the deploy upload)
can outlive the turn that started it. When that turn emits its final text the
gateway kills its process group, so an un-detached step dies silently and the run
never resumes. This protocol makes the sequence **survivable and resumable**.

Two rules, applied throughout Steps 1-6:

- **Hold the turn — never detach a gate to resume it later.** Any gate step
  expected to run longer than ~2 min MUST be run **blocking, in the same turn**,
  streamed via the `Monitor` tool under `~/.claude/scripts/longrun-tick.sh` (per
  CLAUDE.md § "Long-running commands"). Under openclaw `/claude` (`claude -p`) there
  is no agent loop after the final turn, so a gate launched detached (fire-and-forget
  background process + end the turn) has nothing to re-invoke it and the pipeline
  stalls forever. The plugin's 600s limit is an **idle** (no-output) timeout, not
  wall-clock — longrun-tick's 60s `[TICK]` keeps output flowing so a foreground gate
  safely holds the turn for an hour+. longrun-tick's `setsid` self-detach is
  belt-and-suspenders against an *unexpected* turn death (so the log/DONE survive for
  the checkpoint to resume from) — it is NOT license to end the turn on purpose.
  Never start a suite or upload as a detached background job and emit a final turn
  expecting resumption — that's the silent-stall path.
- **Checkpoint every gate.** State is tracked by
  `~/.claude/scripts/pipeline-checkpoint.sh`, keyed on the **git branch** (stable
  across turns — the session id is not; in openclaw it collapses to `pid-$PPID`,
  which changes every turn).

At the very start of this skill:

1. `pipeline-checkpoint.sh state <pipeline-id> $(pwd)` — if it prints `none`, this
   is a fresh run: call `pipeline-checkpoint.sh begin <pipeline-id> $(pwd)` and
   proceed from gate 1. If it prints a checkpoint, this is a **resume**: skip every
   gate already in `gates_passed`, and re-enter at `current` (re-check its result if
   `current_status` was `running`) or the first gate not yet passed.

During the gate sequence:

- Before a long (in-turn, blocking) step: `pipeline-checkpoint.sh pending <pipeline-id> <gate> $(pwd)`.
- On a gate passing: `pipeline-checkpoint.sh pass <pipeline-id> <gate> $(pwd)`.
- On a gate failing (after retries): `pipeline-checkpoint.sh fail <pipeline-id> <gate> $(pwd)`.
- Skip-guard: before running any gate, `pipeline-checkpoint.sh passed <pipeline-id> <gate> $(pwd)` (exit 0 = already passed, skip it).

Cleanup: on terminal `end` (Step 6 or the failure path), call
`pipeline-checkpoint.sh clear <pipeline-id> $(pwd)` — the checkpoint has done its
job and must not linger. Orphaned checkpoints (turn died mid-run, never resumed)
are reaped by cron at ~48h.

### 1. Run quality gates (auto-fix with retry)

Run gates in this order. Each gate gets up to `PHASE_AUDIT_RETRY_BOUND` retries on failure. On failure: auto-fix the issue, then re-run that specific gate. If a gate exhausts its retries, **STOP the entire pipeline** — do not commit, push, or create a PR. Report the persistent failure and leave the branch as-is.

> **Retry bound.** `PHASE_AUDIT_RETRY_BOUND` is declared once, in `~/.claude/references/auto-phase-protocol.md` §2. **Read** that file to resolve the value; do not restate the number here or anywhere else (`[constants-duplication]`). Its exhaustion semantics — escalate with the full attempt history rather than bare-fail, never "fix" by deleting the flagged item — apply to these gates too.

**Phase A-0 — Deterministic wiring gate (pre-analysis):**
Run `~/.claude/scripts/check-wiring.sh --json PROJECT_ROOT` before launching the parallel agents. Pass its JSON output to **pattern-enforcer** as invocation context so it can escalate findings to semantic verification. If the script exits 2 (tool failure), log a warning and continue — don't block on tooling issues.
A NEW `tla:<spec>:<cfg>:<Name>` finding is a TLC counterexample with a trace path: test-creator turns it into a failing regression test (`### TLC Counterexample Tests`) before the fix; violations in that spec's `known.json` are report-only. Before the PR body (Step 5), run `~/.claude/scripts/tla/tlc-check.sh --changed-specs PROJECT_ROOT` for the **spec changed — review** section.

**Phase A — Parallel static analysis (all read-only):**
- **pattern-enforcer** — run as a fresh `general-purpose` subagent, never by the session that wrote the diff: its prompt is the `~/.claude/references/goldfish-judge.md` §5 template with the checklist spec `~/.claude/agents/pattern-enforcer.md` + `.claude/patterns.md`, the `check-wiring.sh` JSON as evidence, and the artifact `git diff <base>...HEAD`. Checks codebase conventions + consumes `check-wiring.sh` output for semantic escalation. BLOCKING on VIOLATIONS, a `MUST` line, or `SCORE` below `GOLDFISH_PASS_SCORE` (auto-fix only the `MUST` lines; `POLISH` lines go in the PR body) (apply the tree guard and judge-unavailable rules from `auto-phase-protocol.md` §2). Do its writes for it: append any `RULE-CANDIDATE:` lines from its `OPEN:` block to `~/.claude/state/wiring-rules/review-queue.jsonl`, and run `~/.claude/scripts/log-rule-hit.sh <family> <entry-slug> pattern-enforcer` for each `RULE-HIT:` line. For each `OPTOUT-CLASS: <repo> <branch> <file> <fn> impure|skip` line, append one JSON line `{"ts":"<ISO UTC>","repo":…,"branch":…,"file":…,"fn":…,"event":"optout-impure"|"optout-skip"}` to `~/.claude/state/wiring-rules/property-coverage.jsonl` (one `>>` append per line, never a rewrite of the file); `scripts/property-coverage/report.sh` reads it. A `VERDICT: REFUSED` (no `.claude/patterns.md`) blocks as before.
- **security-reviewer** — static security analysis. BLOCKING: CRITICAL, HIGH and MEDIUM findings block and get auto-fixed, at most `PHASE_AUDIT_RETRY_BOUND` rounds (DEC-287). LOW is never a gate failure, is not fixed in the loop, and goes in the PR body under `## Security notes`, with any MEDIUM still open after the last round. The reviewer reruns only after a CRITICAL, HIGH or MEDIUM fix, and never on a gate that already passed. Levels are the ones in `.claude/agents/security-reviewer.md` (a fresh reviewer always finds new LOWs, so rerunning for them never converges, DEC-271). Chini's own review blocks the PR card's Merge on an open MEDIUM-or-higher finding until it's fixed or the owner waives it.
- **test-gap-auditor** — audits test coverage for blind spots (Mode C: Implementation Audit). Runs the mandatory three-section checklist (scenario coverage, layer coverage, wiring coverage) against the implementation diff and test files. BLOCKING on GAP findings — gaps trigger the auto-fix retry loop (write missing tests, re-run auditor). NOT user-blocking — the pipeline self-heals.
- **monitoring-spec-validator** — validates monitoring_spec.md. Reports DEFERRED if no spec exists.
- **frontend-design-reviewer** — CONDITIONAL: only if `~/.claude/scripts/needs-design-review.sh` exits 0. BLOCKING: only CRITICAL and HIGH findings block and get auto-fixed, at most `PHASE_AUDIT_RETRY_BOUND` rounds. MEDIUM and LOW are never a gate failure, are not fixed in the loop, and go in the PR body under `## Design notes`. The reviewer reruns only after a CRITICAL or HIGH fix, and never on a gate that already passed. On a CRITICAL / WARNING / INFO scale, WARNING and INFO count as MEDIUM and LOW. If exit 2 (no `ui-paths.txt`), report SKIPPED.

**Phase B — Sequential test gates (with shared test environment):**

Before running any Phase B gate, start the test environment deterministically:
- **Test Environment Setup** — run `~/.claude/scripts/acceptance-infra.sh start $(pwd)` via Bash (not an LLM agent). This starts emulators/dev servers per the project's `.claude/acceptance-config.md` Pre-Run Setup block, with retry logic and the cross-project lock. If the project has no `acceptance-config.md`, skip this sub-step (test-runner manages its own Pre-Test Setup via `test-commands.md`). Announce via `pipeline-step.sh start/done/fail`.
- If setup fails after retries, BLOCK the pipeline — do not proceed to test gates.

Then run the gates sequentially. For the two long gates below (a full test-runner
suite and acceptance-tester), mark the checkpoint `pending` before starting and run
the underlying suite command under `~/.claude/scripts/longrun-tick.sh` (per Step 0)
so it survives the turn ending and reports DONE independently. Mark `pass`/`fail`
on the checkpoint when the verdict lands:
- **test-runner** — full test suite across all layers of the change's scope. BLOCKING. Emulators are already running; test-runner's Pre-Test Setup should verify (check) but not re-start.
  - **Layers by scope.** When `.claude/test-commands.md` has a `## Scopes` section and the repo has `scripts/test-scope.mjs`, pick the layers from the real diff: `node scripts/test-scope.mjs layers` (base `origin/main`; a `--base` only adds paths, it never narrows the scope). Hand test-runner only the layers it prints, in place of every `## Layers` layer, and name the rest as skipped in the GATES line (e.g. `test-runner ✓ (web scope: web, web-e2e, web-e2e-emulator; skipped unit, e2e, acceptance, real-claude)`). A `full` scope is every layer, as before. If the baseline's `scope` is smaller than the diff's (the change grew past `apps/web/`), the extra layers have no baseline, so any failure in them goes to the lead as new, never as pre-existing. With no `## Scopes` section, run every layer.
  - **Skip a composite whose parts already passed.** Before a composite layer from `## Scopes` (KaeMe's `all` = `test:all` = `unit` `slow` `e2e` `acceptance`), run `node scripts/test-scope.mjs skip-composite all --key "$(~/.claude/scripts/test-result-cache.sh key)" --passed "<layers that passed in this attempt, on this same key>"`. Exit 0 means each part already passed on this tree (this attempt, or a saved green receipt): skip it and say so in the GATES line. Exit 1 prints what has no green result: run it. Never count a layer that passed before an auto-fix changed the key.
  - **Save results for reuse.** Right before test-runner's final attempt, compute `KEY=$(~/.claude/scripts/test-result-cache.sh key)`. When it passes, recompute the key. If it's unchanged, save every layer that ran to completion (a scope-skipped layer didn't run and is never saved; a composite skipped by `skip-composite` isn't saved either): `~/.claude/scripts/test-result-cache.sh save "$KEY" "<layer>" --failing-json '<its PRE-EXISTING failures as a JSON array, [] when green>'` (exit 3 = never reusable, skip it). Write each failing test as `<file path from the repo root> > <full test title, describe blocks included>`, the same format the baseline uses. If the key changed mid-run (an auto-fix landed), save nothing. After a rebased squash merge, main gets this same key, so the next baseline reuses these results.
- **acceptance-tester** — invoke as a full-tool agent (`subagent_type: claude`). BLOCKING if scenarios can't reach `Then` clause. Reports DEFERRED only if sidecar was auto-scaffolded (missing `.claude/acceptance-config.md`). Reports SKIPPED if `.claude/no-acceptance` present. Emulators are already running; Pre-Run Setup checks should find state = `ours` and reuse.
- **Graduation** — a Bash step, not an LLM agent (DEC-352/353/353). Runs right after acceptance-tester has stamped the registry and **while acceptance infra is still up** (the generator's browser drives the same Vite dev server on :5173; teardown below must not run first). Announce `pipeline-step.sh start <pipeline-id> "Graduation"`, then run as a blocking Bash call in this turn (max tool timeout; never detached):
  `node ~/.claude/scripts/scenario-graduation/graduate-scenarios.js --repo "$(pwd)" --pipeline-id <pipeline-id> --generator agent`
  The script selects the batch of qualified rows, spawns `playwright-test-generator` per scenario (its MCP server runs against `acceptance-config.md § Graduation` `generator_config` — `playwright.graduation.config.ts`, which the repo's human-facing `.mcp.json` mirrors — so Playwright's `webServer`/`globalSetup` never start), proves each spec is collected, reconciles shadow agreement, and retires specs that agreed `shadow_agree_threshold` times. Its final stdout line is the done-note, printed as `done-note: <text>`; the line before it is `gates: <fragment>`. Strip the `done-note: ` prefix — `<text>` is what goes to `--note` and what the `skipped:` check below reads — and put `<fragment>` (e.g. `graduation ✓ (12 shadowed, 3 retired, 1 disagreed)`) in the GATES line as-is. Pass `<text>` through verbatim, do not rewrite it:
  - exit 0 → `pipeline-step.sh done <pipeline-id> "Graduation" --note "<text>"` (e.g. `12 shadowed: <ids>; 3 retired: <ids>; 1 disagreed: <id> — …`). When `<text>` starts with `skipped:` (e.g. `skipped: graduation not enabled` — the project's `acceptance-config.md § Graduation` has no `shadow_dir`), use `pipeline-step.sh skip <pipeline-id> "Graduation" "<text>"` instead.
  - exit 3 → `pipeline-step.sh skip <pipeline-id> "Graduation" "generator unavailable"` — the subagent did not expose the `mcp__playwright-test__*` tools, so nothing was written (DEC-355).
  - any other non-zero → `pipeline-step.sh fail <pipeline-id> "Graduation" "<last stderr line>"`, then **continue to teardown**. This step is **non-blocking**: a shadow disagreement, a generator error, or a collection miss never fails the feature — the ephemeral scenarios still guard coverage, and the script only touches registry rows on the paths it completed. Record it in the GATES line as `graduation ✗ (<reason>)`. Do not retry; the next pipeline re-queues whatever was left unshadowed.

After Phase B completes (success or failure):
- **Test Environment Teardown** — run `~/.claude/scripts/acceptance-infra.sh stop $(pwd)` via Bash. Always runs (success or failure). Announce via `pipeline-step.sh start/done`. Do NOT skip on failure — cleanup must happen.

**Auto-fix retry loop:** security-reviewer "reports failure" with a CRITICAL, HIGH or MEDIUM finding (DEC-287); frontend-design-reviewer only with a CRITICAL or HIGH one. A security gate that reported only LOW findings, or a design gate with only MEDIUM or LOW, passed and never enters this loop; those findings go to the PR body (`## Security notes` / `## Design notes`).
```
for each gate that reported failure:
  attempt = 0
  while attempt < PHASE_AUDIT_RETRY_BOUND:
    auto-fix the reported issues (subject to Auto-Fix Constraints below)
    re-run the gate
    if gate passes: break
    attempt += 1
  if attempt == PHASE_AUDIT_RETRY_BOUND:
    if gate is test-runner or acceptance-tester:
      gate = "⚠️ needs lead review" — continue to Step 2 (see below)
    else:
      STOP — report "gate <name> failed after <bound> retries: <persistent issues>"
      do NOT proceed to Step 2
```

**Test failures go to a lead, not to STOP.** When test-runner (or acceptance-tester, whose red scenarios go in as UNCLASSIFIED, layer `acceptance-tester`) is still red after its retries, don't stop and don't decide what the failures mean: follow test-runner's "New failures need a lead" rule (`~/.claude/agents/test-runner.md`). Mark the gate `⚠️ needs lead review` (never ✓), keep going through the remaining steps and the commit, and put `classify-failures.mjs`'s block at the very top of the PR description and the final report. The PR still opens.

Gate retry counts are **independent** — each gate tracks its own retry count. If auto-fixing one gate introduces a failure in another gate, that other gate gets its own full budget.

### F2 — Mode-aware verification loopback (Phase B test gates only)

The auto-fix loop above is the **unattended** behavior. For the Phase B gates (test-runner, acceptance-tester) ONLY, it is mode-aware (see `docs/DECISIONS.md` F2). Phase A gates stay autonomous.

**Detect mode.** *Unattended* if this run was spawned by `pipeline-resume-trigger.sh` / is detached / non-interactive (no live user turn available); *attended* otherwise. **When unsure, treat as unattended** — never block the auto-PR path waiting for a human who isn't there.

**Unattended → autonomous:** run the auto-fix retry loop above under the Auto-Fix Constraints, `PHASE_AUDIT_RETRY_BOUND` retries → `⚠️ needs lead review` and continue (Step 1, "Test failures go to a lead").

**Attended → propose-and-gate:** per failing Phase B gate, up to `PHASE_AUDIT_RETRY_BOUND` propose→approve→rerun cycles, with loop state in the pipeline checkpoint (shared with F1) under `f2_attempt`, `f2_pending`, `f2_awaiting_approval`, `f2_rejected`, `f2_ineffective`:

1. **Retry filter (acceptance only):** re-run the gate once before proposing. Passes on retry → list it under "Passed on retry" (`retries: 1`, with the first run's error line), continue, no proposal. Never call it flaky.
2. **Diagnose + propose:** invoke **fix-advocate** on the reproducible failure. Its proposal MUST be labelled **assertion-change** vs **code-change** ([test-maintenance]) and MUST respect the Auto-Fix Constraints below (an assertion-weakening "fix" is surfaced for approval, never silently applied).
3. **No-identical-retry:** hash the proposal's (target + approach summary); if it matches `f2_rejected` or `f2_ineffective`, discard and ask fix-advocate for a different angle. Set `f2_pending` = hash, `f2_awaiting_approval` = true.
4. **Human gate ([confirm-gate], MANDATORY):** present the proposal and WAIT for a genuine user approval turn. The `approved` transition may ONLY be driven by an actual user message — NEVER by the agent setting a flag itself. On reject → append hash to `f2_rejected`, return to step 2. On approve → clear `f2_awaiting_approval`.
5. **Apply + rerun:** apply, re-run the gate under `longrun-tick` + `~/.claude/scripts/longrun-wait.sh <log> '\[DONE rc=' <max-min>`. Green → continue. Red → append hash to `f2_ineffective`, `f2_attempt++`, loop.
6. **Cap → escalate-with-history:** after the bound is reached and it's still red, STOP and report the diagnoses tried + what each changed + why each rerun failed (retain the checkpoint). Not a bare hard-fail — the history is the deliverable.

**Resume mid-approval (F1↔F2 seam):** if the run dies while `f2_awaiting_approval` is true, F1 auto-resume re-reads the checkpoint and re-presents the SAME `f2_pending` proposal — never a fresh diagnosis, never a dropped fix.

**Escapes:** fix-advocate can't diagnose, or user says stop → hard-fail as before. Review passes (pattern-enforcer, security, design) stay one-shot advisory — never looped.

### Auto-Fix Constraints (MANDATORY — applies to all retry attempts)

When auto-fixing test-runner failures, you MUST follow these rules based on the failure classification from test-runner's output:

**By classification:**
- **REGRESSION** failures (tests that were passing before our changes): fix the APPLICATION CODE to make the test pass. The test caught a real bug in our changes. Do NOT modify the test.
- **UNCLASSIFIED** failures (a new test from test-creator, or no baseline covering the layer): fix the APPLICATION CODE to satisfy the test, not the test.
- **KNOWN** failures from a committed accepted-failure list (e.g. a red-by-default real-claude layer) are left alone: listed, not fixed, not blocking. KNOWN failures from the *branch* baseline should never appear under the main-must-be-green rule (see `/feature` Step 0d, `/fix` Step 0b, `/patch` Step 0b — the baseline snapshot hard-blocks if any layer is red). If one ever surfaces, it means the baseline block was bypassed or the baseline file is stale/corrupt. Treat as REGRESSION and fix the application code, but first surface a note to the user: "KNOWN failures appeared despite green-baseline enforcement — baseline artifact may be stale, or a manual bypass occurred. Investigate `.claude/state/test-baseline-<branch>.json`."

**Hard rules (never violate):**
- **NEVER** add `.skip()`, `.todo()`, `xit()`, `xdescribe()`, `@pytest.mark.skip`, `@unittest.skip`, or any test-skipping annotation as an auto-fix.
- **NEVER** weaken, loosen, or delete a test assertion to make it pass. If `expect(x).toBe(5)` fails because `x` is `3`, the fix is making the code produce `5`, not changing the assertion to `toBe(3)`.
- **NEVER** delete a test file or test case as an auto-fix.
- **NEVER** wrap a failing assertion in a try/catch that swallows the error.
- **IF a test is genuinely wrong** (bad assertion logic, not a code bug — e.g., the test asserts a wrong HTTP status code that was never correct): you MAY fix the test, but MUST include a one-line comment explaining why the test was wrong (e.g., `// was asserting 201 but this endpoint returns 200 per the route definition`). This is the ONLY permitted test modification, and it requires the comment.

**Diagnosis before fix:** Before writing any auto-fix code, classify the failure:
1. Read the failing test's assertion and the code it tests.
2. Determine: is the test correct and the code wrong? Or is the test wrong?
3. In >95% of cases, the test is correct and the code is wrong. Default to fixing application code.
4. If you believe the test is wrong, state your reasoning in a one-line note before modifying it.

After all gates in Phase A pass, proceed to Phase B. After all gates pass, proceed to Step 1b.

### 1b. Acceptance spec regeneration (conditional — skip silently where unsupported)

**Guard first.** Run this step ONLY if the project has a staleness check, in one of
two forms:

- **Date-grounded** (Insem): a `scripts/check-spec-grounding.js` AND a
  `.claude/.acceptance-cache/` directory. Any source change makes every spec stale.
- **Compile-based** (Jumabom): a `## Staleness` section in
  `.claude/acceptance-config.md` with a `check_command`. A spec is stale only when it
  no longer type-checks against current source; the command exits 0 (none stale),
  1 (stale specs listed one per line with their first compiler error), or 2 (the
  check itself couldn't run — record in the GATES log, non-blocking). Only the listed
  specs are regenerated.

If neither is present the project doesn't generate specs, and this step is a silent
no-op — do not announce it, do not warn. Most projects are in that state.

**Why here and not at deploy time.** The acceptance cache key includes a fingerprint
of the watched source (Insem DEC-314), so *any* change under the watched paths
invalidates *every* cached spec. Staleness is therefore not an exceptional
condition — it is the normal state after every feature. Regenerating at deploy time
means paying a multi-hour LLM job on every deploy, discovered at the worst possible
moment: when you are trying to ship. Regenerating here, in the session that made the
source change, keeps `main` always-deployable and leaves the deploy gate as the cheap
assertion it should be.

This was learned the hard way on 2026-09-09: a staging deploy of a merged, fully
gated PR was blocked at the acceptance gate because all 166 specs were grounded
against the previous commit's fingerprint, with zero cache reuse.

**Procedure:**

1. Check staleness: `node scripts/check-spec-grounding.js` (date-grounded) or the
   `check_command` (compile-based). If it reports 0 stale, note "acceptance specs
   current" and continue to Step 2.
2. If stale, regenerate per the project's `.claude/acceptance-config.md` — the whole
   set against the current fingerprint (date-grounded), or only the listed specs from
   their scenario files (compile-based) — then re-run the check (must exit 0) and the
   suite. Wrap in a **blocking** Bash
   call with `~/.claude/scripts/longrun-tick.sh -i 60 --no-ping -l /tmp/acceptance-regen.log -- <cmd>`.
   Never launch it detached — see the hold-the-turn rule in Step 0.
3. **Triage failures before treating any as a regression.** A spec that fails after
   a UI change is far more often a spec written against the OLD interaction than a
   product defect. The 2026-09-09 incident had five specs calling `.selectOption()`
   on a control that had become a `<button>`; shipping them untriaged would have
   manufactured five phantom regressions. Classify each failure as
   stale-spec-vs-real-defect before fixing anything, and state the classification.
4. Real defects go through the Step 1 auto-fix loop (same retry bound, same
   Auto-Fix Constraints).
5. Stamp the registry only for scenarios that actually executed. Do not stamp a
   narrowed run as if it were a full one — the coverage gate exists to catch exactly
   that.

BLOCKING on real defects. Non-blocking if regeneration cannot complete for an
infrastructure reason — record it in the GATES log and let the deploy gate be the
backstop, since that is what it is for.

### 2. Doc sync

Run the **doc-updater** agent — performs all 7 doc-sync phases:
1. Writes `TESTING_<FEATURE_NAME>.md` in `docs/prompts/`
2. Updates `FEATURE_PROMPTS.md` (checkboxes + completion notes)
3. Appends to `docs/DECISIONS.md` (if new decisions)
4. Updates agent memory (`.claude/agent-memory/`)
5. Updates PRD to reflect what was built
6. Updates `README.md` (new routes, endpoints, features)
7. Flags items needing human attention

BLOCKING — if doc-updater fails, apply the same auto-fix loop and retry bound.

### 3. Memory review

Run **memory-review** to audit memory health based on the work done in this pipeline run. Auto-implement all recommendations:
- **Create** new memory files as recommended
- **Update** existing memory files with new information
- **Delete** stale or outdated memory entries
- **Update MEMORY.md index** to reflect changes

Record what actions were taken for the GATES log (e.g., "created feedback_auto_pr.md, updated project_pipeline_tail.md").

This step is non-blocking — if memory-review has no recommendations, note "no memory changes" in the log and continue.

### 4. Commit + push

(Caller-ships mode: items 1-2 only; see "Caller-ships mode" above.)

1. Stage all changed files: `git add` the specific files changed during this pipeline run (implementation files, test files, doc files, memory files). Do not use `git add -A`.
2. Commit with a descriptive message summarizing the work. Include `Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>`.
3. Push the branch: `git push -u origin <branch-name>`.

### 5. Create PR

(Caller-ships mode: skipped; the Step 4 commit is the hand-off.)

1. Detect base branch (`main` or `master`).
2. Check for existing PR on this branch — if one exists, return its URL instead of creating a duplicate.
3. Generate PR title from branch name + commit themes (same logic as `/pr` skill).
4. Generate PR body:

```
<classify-failures.mjs block, first, when test-runner or acceptance-tester is ⚠️ needs lead review: "## ⚠️ New test failures: needs a lead", Passed on retry, Known failures>

## Summary
- <bullet points from commits and implementation context>

## Changes
<diff stat summary>

## Gates
<GATES completion log — same format as Step 6 output>

## Security notes
<security-reviewer LOW findings, and any MEDIUM still open after the last fix round (it blocks the Merge until fixed or waived), one line each with file:line; describe, don't quote values from the code or logs (no secret or chat id in a PR body); omit the section when there are none>

## Design notes
<frontend-design-reviewer MEDIUM and LOW findings, one line each with file:line, described without quoting values; omit when none or the gate was SKIPPED>

## spec changed — review
<one line per `tla-spec-changed:<spec>` line from `~/.claude/scripts/tla/tlc-check.sh --changed-specs PROJECT_ROOT`, with the diff command it prints: a TLA+ spec, cfg, expect.json or known.json edited on this branch, so a reviewer checks it wasn't weakened to match the code; omit when it prints nothing>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

5. Create PR: `gh pr create --title "<title>" --body "<body>" --base <base-branch>`. `<base-branch>` is the parent PR's head when this branch was cut on a stack, else the base branch: resolve it from git per `~/.claude/references/stacked-branch.md` § "PR base" (the newest open PR of yours whose head is an ancestor of HEAD), then link the new PR into that stack with `gh stack link <parent number> <new number>` when `gh stack --version` works; say so in one line if it doesn't.
6. Capture the PR URL.

### 6. Final output

<!-- stakes-signoff -->
> 📋 **Plan checks (before the single-report gate).** Rules: `~/.claude/references/stakes-and-signoff.md`.
> 1. **human-points judge:** unless `plan-checks.sh status` shows every `human score:` line as `(current)`, spawn one fresh goldfish judge (`goldfish-judge.md` §5) on the result with the rubric from `plan-checks.sh status --human`. Ask it to add one `POINT <name>: SCORE N` line per point. Save the verdict to a file and record each point: `plan-checks.sh record human:<point> --score N --verdict <file>`.
> 2. `~/.claude/scripts/plan-checks.sh gate --require` when the hand-off says `checks: required`, otherwise plain `plan-checks.sh gate`. Keep its output for the report.
> 3. Then run the finish-once step below. In the report, gate exit 1 means "PR open, blocked: <check>". Print gate's lines, never "done", and end with `pipeline-step.sh end <pipeline-id> --status fail --note "blocked: <check>"`. The failure path's "Do NOT commit, push, or create a PR on failure." doesn't apply, because the PR already exists. A "revise" line names the next step ("run /fix or /grind on <point>"). Exit 10 means the report says "awaiting your sign-off" and the run ends `--status ok`. Exit 0 means done, with any owed sign-off lines. Every owed line carries its human score and `[ref …]`. In caller-ships mode, put gate's blocked or owed lines at the top of the returned PR description.
<!-- /stakes-signoff -->

> 🔒 **Single-report gate (BLOCKING, first thing in Step 6 after the plan checks above).** Run `~/.claude/scripts/pipeline-checkpoint.sh finish-once <pipeline-id> $(pwd)` — an atomic CAS that ensures the final GATES + PR-link message is emitted **exactly once** even if two turns resumed the same branch+pipeline checkpoint (the resume double-report bug). **exit 0** → you own the report; proceed. **exit 1** → a concurrent/earlier resume already reported; skip the `clear`/`end`/GATES message entirely and produce **no final assistant message** (stay silent), then stop.

> ⚠️ **Call `pipeline-checkpoint.sh clear <pipeline-id> $(pwd)` then `pipeline-step.sh end <pipeline-id> --status ok --no-telegram` before writing any text.** The checkpoint is cleared on terminal success; the end-before-deliverable rule means the reply must be the final turn with no tool calls after it. **`--no-telegram` is deliberate on the success path:** the GATES + PR-link message below is the single completion message telegram sees — the `end` ping would otherwise be a near-duplicate. stdout + the jsonl audit event still fire. (The failure-path `end` below omits `--no-telegram` and stays loud.)

Emit the GATES completion log + PR link as the final message (caller-ships mode: the PR description instead, see above):

```
GATES: pattern-enforcer ✓ | security-reviewer ✓ | test-gap-auditor ✓ |
       monitoring-spec-validator ✓/DEFERRED | frontend-design-reviewer ✓/SKIPPED |
       test-runner ✓/⚠️ needs lead review | acceptance-tester ✓/⚠️ needs lead review/DEFERRED/SKIPPED |
       graduation ✓ (N shadowed, M retired, K disagreed)/skipped/✗ (<reason>) |
       acceptance-regen ✓/current/N-A | doc-updater ✓ |
       memory-review ✓ (<N> actions)

Memory: <created X, updated Y, deleted Z — or "no changes">

PR: <URL>
```

If any gate required retries, note it: `pattern-enforcer ✓ (2 retries)`.

### Failure path

If any gate exhausts its retries:

1. Call `pipeline-checkpoint.sh clear <pipeline-id> $(pwd)`, then `pipeline-step.sh end <pipeline-id> --status fail --note "<gate> failed after <bound> retries"`.
2. Emit a failure report as the final message:

```
PIPELINE FAILED — <gate-name> could not be fixed after <bound> retries.

Persistent issues:
- <issue 1>
- <issue 2>

Branch <branch-name> has uncommitted auto-fix attempts. Gates that passed:
  pattern-enforcer ✓ | security-reviewer ✓ | test-runner ❌ (retries exhausted)
```

Do NOT commit, push, or create a PR on failure.

## Notes
- This skill is composition-only — parent skills invoke it, users don't.
- The parent skill owns branch creation and `pipeline-step.sh begin`. This skill owns `pipeline-step.sh end`.
- Gate retry counts are per-gate, not total. Each gate gets `PHASE_AUDIT_RETRY_BOUND` independent retries (declared in `~/.claude/references/auto-phase-protocol.md` §2 — **Read** it for the value).
- Auto-fix means: read the gate's failure report, apply code/doc changes to resolve the issues, then re-run the gate.
- The final message (GATES log + PR link) must be the last assistant turn with no tool calls after it.
