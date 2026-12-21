# /fix - Bug Fix with Diagnosis Gate

> **Pipeline announcements required.** This is a multi-step pipeline. Announce steps via `~/.claude/scripts/pipeline-step.sh` per the rule in `~/.claude/CLAUDE.md § "Pipeline step announcements"`. Use pipeline-id `bug-fix`, display name `Bug Fix`. Call `begin bug-fix "Bug Fix" --total <N>` at kickoff, `start`/`done`/`fail`/`skip` around each non-interactive step below. Skip interactive steps (user gates, clarification phases) — they self-announce. **`end` is delegated to `/pipeline-tail`** — do NOT call `end` yourself.

> **Pacing:** multi-part deliverables follow `~/.claude/references/one-beat-per-turn.md`.

<!-- LEAN_OUTPUT_SUMMARY_START -->
## Lean output rules (canonical summary — auto-synced from `~/.claude/references/lean-output.md`)

- **Compact one-liner format by default.** Each item is one line:
  `name — 1-sentence summary (constraints in parens)`. Drill-down only
  on explicit user request ("expand", "full details", "show me X").
- **Padding-killers.** Never restate prior answers. Never preamble the
  next item ("Now I'll cover…", "Moving on to…"). A turn ending in two
  question marks is a bug — pick the load-bearing question, let the
  answer tee up the next turn.
- **Load-bearing first.** For lists of 3+ items, deliver the most
  load-bearing one first — the option you'd recommend, the worst
  finding, the user-facing change. Don't bury the lede.
- **Coverage tally for long lists.** Open with `N items: X top, Y
  secondary, Z edge` so the user can scan distribution before reading.
- **Side-channel instrumentation.** Log rule applications to
  `~/.claude/state/rule-hits.jsonl` via
  `~/.claude/scripts/log-rule-hit.sh lean-output <rule>` — don't cite
  rules inline in user-facing replies.
- **Separate-response test (`separate-response-test`).** Before any
  diagnostic/decision/advisory reply, count parts that invite a
  separate response (options, findings, phases). ≥2 → ship the top one
  + offer `continue`, withhold the rest. A tally, caveat, analogy, or
  compact one-line list is NOT a separate part. Supersedes the abstract
  "one turn at a time"; exemplars in `references/voice-examples/`.
- **Deliverable-type traps (from the miss log).** A verdict, approval
  gate, or diagnosis does NOT earn 350 words (`earned-is-not-a-license`):
  compress to root-cause + fix/decision shape + the one ask. Lead with
  the load-bearing sentence, recap only if asked (`lead-not-recap`). A
  yes/no-ish or single-axis question gets the direct answer in sentence
  one plus at most one caveat (`binary-answer-first`). End on exactly
  one question (`one-ask-per-turn`).
<!-- LEAN_OUTPUT_SUMMARY_END -->

> **Rule consultation.** Before any user-facing deliverable (the Step 2c diagnosis card, known-failure rule in Step 5), read `~/.claude/references/lean-output.md` and `~/.claude/calibration.md`. Apply matching entries (where **Wrong pitch** matches your planned output shape) by formatting per the **Right approach**. Don't cite rules inline. Call `~/.claude/scripts/log-rule-hit.sh <family> <entry-slug> fix` for each rule applied, BEFORE the final assistant turn. **Compact-format for this skill:** diagnosis steps as `Step: 1-line finding (file:line if anchored)`; fix options as `Option X — 1-sentence behavior change (LoC + risk in parens)`; lead with the user-visible failure, not the file paths.

Fix a bug using the **fix-advocate** agent for mandatory diagnosis before any code is written.

## Usage

```
/fix <bug description>
```

A bug description is required. If none given, ask the user for one before proceeding.

## Steps

### Resume check (F1, checkpoint-enrolled — impl phase only)

Before anything else: `~/.claude/scripts/checkpoint.sh status <slug>` (slug derived from the bug / branch).
- `incomplete` (a diagnosis was persisted) → this is a **resume of the implementation phase**: read the checkpoint (`checkpoint.sh path <slug>`), reconcile against git (`git log` / `status` / `diff`) plus a test run, then **SKIP Steps 1–2** (expected-behavior + diagnosis are already done and approved) and continue the fix from the first unfinished `## Remaining` item. Trust git over the file.
- `none` / `complete` → fresh run; proceed normally. The checkpoint is created later (Step 2a), after the diagnosis is produced and audited — the diagnosis phase itself is NOT enrolled, so a death before that point restarts diagnosis fresh.

### 0. Auto-branch

Detect the current branch. If on the base branch (`main` or `master`):
1. Derive a slug from the bug description (e.g., `login-redirect-loop` → `fix/login-redirect-loop`).
2. Create the branch: `git checkout -b fix/<slug>` (or from `origin/<parent head>` when stacking, below).
3. Log: "Created branch fix/<slug>." (plus "stacking on #N" when it does).

**Stacked branches (`~/.claude/references/stacked-branch.md`):** before step 2, run that file's "Auto-branch" section. With one chain of open PRs of yours it says "stacking on #N (<title>), say 'standalone' to branch from main" and cuts from `origin/<parent head>` instead of the base branch, without waiting; it only stops to ask when two open chains exist. "standalone" → the base branch, as below.

If already on a non-base branch, stay on it and log: "Using existing branch <name>."

This must happen **before any implementation work** — all code changes must land on the fix branch, not on main.

**If you stash to switch branches here, pop it BY NAME, never bare `git stash pop`.** A bare pop takes `stash@{0}` — whatever is on top, which on a repo with a backlog is usually an unrelated older snapshot, and popping it conflicts files you never touched. Resolve your own entry first:

```bash
IDX=$(git stash list | grep -n "fix-branch-tmp" | head -1 | cut -d: -f1)
[ -n "$IDX" ] && git stash pop "stash@{$((IDX-1))}"
```

Then reap what is already redundant: `~/.claude/scripts/reap-stashes.sh --quiet $(pwd)`. It drops only stashes whose work is already on the base branch (empty, or every tracked file byte-identical to HEAD with no untracked files), reports the rest untouched, and archives everything to `refs/stash-archive/` first. Non-blocking, always exits 0. This skill's `fix-branch-tmp` and `auto-stashed by /fix` entries were part of the 33-stash backlog found across 6 repos on 2026-09-09.

### 0b. Test Baseline Snapshot

Capture the test suite state BEFORE any implementation begins, from saved receipts where they exist. The baseline lets test-runner classify failures later as KNOWN vs REGRESSION. New failures are reported per test-runner's "New failures need a lead" rule, never judged here; a layer with a wrapper script (e.g. KaeMe's `verify-real-claude.sh`) runs through it with `--foreground --quiet` when unattended, never the raw command.

1. If `.claude/test-commands.md` doesn't exist, skip this step (test-runner will classify all failures as UNCLASSIFIED); the main-must-be-green block below then does not apply.
2. `KEY=$(~/.claude/scripts/test-result-cache.sh key)` — the fingerprint of the tracked code, `test-commands.md`, the lockfiles and tool versions. Receipts live in one drawer per repo (`<main checkout>/.claude/state/test-results/`, shared by every worktree, never committed).
2a. **Pick the scope.** When `.claude/test-commands.md` has a `## Scopes` section and the repo has `scripts/test-scope.mjs`, the baseline covers only the layers the change's scope needs. The branch has no diff yet, so predict it: `SCOPE_ARGS=(--paths "<comma-separated paths the request names>")` when the request is plainly confined to one scope's prefixes (KaeMe's `web` scope: every path under `apps/web/` or `docs/`), else `SCOPE_ARGS=()`, which gives `full` (every layer, as before). `node scripts/test-scope.mjs scope "${SCOPE_ARGS[@]}"` prints the scope; say it in the step note. Doubt means `full`: a smaller scope only skips layers, and `/pipeline-tail` re-picks the scope from the real diff. With no `## Scopes` section, skip this sub-step and use the plain `test-result-cache.sh` commands below.
3. `~/.claude/scripts/test-result-cache.sh plan "$KEY"` (with a scope: `node scripts/test-scope.mjs plan "$KEY" "${SCOPE_ARGS[@]}"`, the same output filtered to the scope's layers) prints one `layer<TAB>command[<TAB>never-reusable]` line per layer with no receipt under this key. On a branch just cut from a green tip it prints nothing, or only never-reusable layers (real-API / real-claude / `## No Reuse`): every other layer is reused and no test runs. Any other line means the fingerprint changed since the last saved run (code, lockfile or tool version) — run only those layers.
4. For each printed line, run the command verbatim (it already carries its tmp/slot wrappers) as a **blocking Bash call in the same turn**, wrapped in `~/.claude/scripts/longrun-tick.sh -i 60 --no-ping -l /tmp/test-baseline-<layer>.log -- <command>`. After a completed run, `~/.claude/scripts/test-result-cache.sh record "$KEY" "<layer>" --failing-json '<failing test names as a JSON array>'`, each name as `<file path from the repo root> > <full test title, describe blocks included>` (e.g. `tests/auth.test.ts > sign-in > rejects a bad token`) so names from a saved run match names from a fresh one. Don't record a layer that crashed or failed on setup (port in use, emulator down): only a completed run is a result. `record` exits 4 while tracked files are modified — commit or stash first. **Do NOT stream a layer via the `Monitor` tool to "wait" for it** — `Monitor` returns immediately, so to wait on it you'd end the turn, which is exactly the detach that stalls under a print-mode CLI. NEVER launch the baseline as a detached background job and end the turn with a "waiting for results" message. See `~/.claude/CLAUDE.md` § "Long-running commands".
5. `~/.claude/scripts/test-result-cache.sh baseline "$KEY" "$(git branch --show-current)" --ran "<comma-separated layers you ran in step 4>"` (with a scope: `node scripts/test-scope.mjs baseline "$KEY" "$(git branch --show-current)" --ran "<...>" "${SCOPE_ARGS[@]}"`, which hands a `full` scope to the same command and, for a smaller scope, writes the same file from the scope's layers only, plus `scope` and `skipped_layers`) writes `.claude/state/test-baseline-<branch>.json` (`failing_by_layer`, `layers_run`, `reused_layers`, `key`, `branch`, `timestamp`). Exit 5 names a layer with no receipt — run and record it, then retry. That exit is the completeness proof: every layer under `## Layers` (or, with a scope, every layer of the scope) ends up in `layers_run`. A skipped layer is not a gap: `skipped_layers` names it, and it isn't run or recorded.

**BLOCKING — main-must-be-green rule.** If any layer in `failing_by_layer` is non-empty, STOP the pipeline immediately. Report failing tests grouped by layer and refuse to proceed. The baseline is captured on a freshly-cut branch, so failing tests here mean the base itself is red — starting new work on a red base hides regressions inside the "PRE-EXISTING permit" that pipeline-tail's Auto-Fix Constraints grant ([pipeline-tail.md § Auto-Fix Constraints](/home/kwaku/.claude/skills/pipeline-tail/SKILL.md#L71)). Fix the base first (revert the offending commit, or fix forward on a dedicated repair branch), then re-run `/fix`.

Exception: if `.claude/test-commands.md` is missing (step 1 above), the baseline step was skipped and this block does not apply — new/bootstrapping projects still proceed normally.

### Auto-phase protocol (governs which steps stop)

Steps 1, 2, and 2b are **auto phases**: they do all of their work, then a `test-gap-auditor` **Mode D** pass replaces the human stop. **Read** `~/.claude/references/auto-phase-protocol.md` before running them — §1 registers the phase names (`fix-diagnosis`, `fix-test-gap`), §2 holds the retry loop and bound, §3 the escalation test, §4 the Mode D checklist, §6 the card format. Every Mode D pass is run by a fresh `general-purpose` judge per §2 "Running the judge" and `~/.claude/references/goldfish-judge.md` (spawn it with that file's §5 prompt; it sees the phase output, the locked scope and approach, and evidence log paths, nothing else). Never run Mode D yourself on your own output; if the judge can't run, the attempt FAILs and escalates. Log every attempt as `phase-audit-<phase>-<n>` with its score, and retry only on the judge's `MUST` lines (`POLISH` lines go to the card).

`/fix` has **one** human gate: the diagnosis card (Step 2c). Everything before it runs unattended, and every answer inferred along the way ships as a stated assumption on that card.

### 1. Expected behavior (AUTO — inferred, with an escape hatch)

Before any code reading or diagnosis, establish what the user expects. Don't ask if you can tell:

1. **What did you expect to happen?** — infer from the bug report. "the login redirects in a loop" states the expectation (it shouldn't).
2. **How would you ideally want this to work?** — infer from the surrounding code's existing contract, not from taste.

Every inferred answer becomes a line under `assumptions` on the diagnosis card, phrased as what you assumed and what you inferred it from. An assumption the user disagrees with is corrected at the card; it does not need its own stop.

If the report reveals this isn't a bug but a missing feature or design gap, that's a scope change — flag it and stop: "This sounds like a feature request rather than a bug fix — consider running `/feature` instead."

**Escape hatch — the one case this becomes a real stop.** If the report is too vague to produce a `file:line`-anchored root cause *at all* (no symptom you can locate, no reproduction path, no affected surface), the card can't be written. Ask the single most load-bearing question and wait. The trigger is "I can't locate the failure," **not** "I had to guess" — a guess is covered by a stated assumption.

### 2. Run fix-advocate — diagnosis (AUTO — `fix-diagnosis`)

Invoke the **fix-advocate** agent and complete all 7 diagnosis steps. All seven still run in full — what changes is that the output goes to Mode D and then onto the card, not to the user as its own turn:

1. **Reproduce** — Trigger the bug for real and keep the evidence, per §1 of `~/.claude/references/repro-check.md` (**Read** it first). Identify the exact failure condition. The result (`reproduced: …` or `not reproduced: …`) goes on the card and is replayed in Step 4b.
2. **Locate** — Find the file(s) and line(s) where the bug originates.
3. **Root cause** — Explain what is actually happening and why, anchored against the user's expected behavior from Step 1.
4. **Impact** — Describe what is affected (data, UX, security, performance).
5. **Sibling sweep & robustness check** — Search for similar patterns across the codebase:
   - **Syntactic**: grep the current project for the same code pattern that caused the bug.
   - **Semantic**: grep for the same category of mistake (e.g., if root cause is a missing null check, search for other unchecked nulls in the same flow).
   - **Cross-project**: grep `~/projects/*` for the same pattern. Flag matches with risk notes — don't fix them. Note if any other project solved the same problem in a better way.
   - **Robustness**: regardless of sibling count, evaluate whether the proposed fix covers all paths that could expose the same class of failure through different routes.
   - If 5+ siblings exist in the current project, list the count with per-sibling risk assessment ("low: dead code path" vs "high: user-facing, same trigger as reported bug") and let the user decide whether to fix all now or defer some.
   - Current-project siblings: the proposed fix must cover all of them (unless the user explicitly defers at the 5+ threshold).
   - Cross-project matches: flagged with risk notes in the diagnosis output, not fixed.
6. **Propose fix** — Write a specific fix with rationale that covers the reported bug AND all current-project siblings identified in step 5. Describe the change without implementing it yet.
7. **Defend** — Explain why this fix is correct and won't cause regressions.

**No stop.** Run the Mode D pass (D1 citation resolution, D4 diagnosis integrity, D5 escalation check) and continue. Sibling findings, cross-project flags, and the robustness assessment are withheld behind the `similar` ask on the card — produced, not dumped.

### 2a. Checkpoint init — persist the approved diagnosis (F1)

Now that the diagnosis is approved, initialize the checkpoint so the **implementation phase** survives a context refresh with the agreed root cause intact (not re-diagnosed):

1. Derive the task slug (e.g. `fix-<short-symptom>`).
2. `~/.claude/scripts/checkpoint.sh init <slug> --goal "fix: <one-line symptom>"`, then `checkpoint.sh set <slug> branch "$(git branch --show-current)"` — the task slug is often not the literal branch name, so `/pr` and `/merged` need this explicit field to find the right checkpoint by branch rather than guessing from the filename.
3. Persist the diagnosis: `checkpoint.sh note <slug> "diagnosis (approved): root-cause=<...>; affected-paths=<...>; proposed-change=<...>; repro=<command or steps, or not reproduced: why>"`, then `checkpoint.sh progress <slug>`.

From here keep the checkpoint current eagerly and run `checkpoint.sh complete <slug>` on terminal success — same protocol as `/feature` Step 0 (note decisions, `progress` per item, keep `## Remaining` accurate). A mid-fix death auto-resumes from this persisted diagnosis + git reconciliation.

### 2b. Test Gap Analysis (AUTO — `fix-test-gap`)

Invoke the **test-gap-auditor** agent in **Mode A (Diagnosis)**. Mode A runs in full — its output feeds the card's `audit` ask and the Step 3 test list, not a separate user turn:

**Input to the agent:**
- The bug description from the user
- The fix-advocate diagnosis (root cause, affected paths, sibling sweep results)
- The existing test suite

The agent produces a mandatory three-section checklist answering "why didn't existing tests catch this bug?":

1. **Scenario Coverage** — for each code path involved, was there a happy/unhappy/edge test? Each "covered" cites `file:testName`. Each "gap" includes a Root Cause of Gap.
2. **Layer Coverage** — for each scenario, was it reachable at unit/integration/e2e? Same evidence format.
3. **Wiring Coverage** — are all entry points (routes, triggers, flags) exercised by a test? Same evidence format.

After the checklist, the agent assesses whether any gap root causes represent a **recurring pattern**. If so, it proposes a known-failure rule for user approval (same format as Step 5's known-failure capture).

**No stop.** Run the Mode D pass and continue to the card. Any known-failure rule the agent proposes is held for Step 5, where it gets its own approval — don't surface it twice.

### 2c. The diagnosis card (THE human gate)

<!-- stakes-signoff -->
**Stakes on the card.** Per `~/.claude/references/stakes-and-signoff.md` §1–§3, add a visible third lead line under the two §6 lines (a deliberate exception noted in auto-phase-protocol.md §6) with the stakes, the human-perspective points and the checks split into [script] and [you]:

    Stakes: low — internal tool, easy to undo. Human: the error says what to do next. Checks: test unit [script]

On approval ("go"): save the confirmed JSON as `checkpoint.sh note <slug> "checks (approved): <json>"`, then `echo '<json>' | ~/.claude/scripts/plan-checks.sh init --plan fix-<slug> --json -`. On a resume (see Resume check), if the note exists run `plan-checks.sh init --plan fix-<slug> --from-checkpoint <slug>`. If it doesn't, the card was never approved, so re-run Step 2b and re-show this card instead of skipping it.
<!-- /stakes-signoff -->

This is the single stop in `/fix`. Emit it in the withhold format from §6 of `~/.claude/references/auto-phase-protocol.md` (**Read** it first):

```
<root cause, one sentence, anchored to file:line>
<recommended fix, one sentence>

options · similar · assumptions · audit · repro
```

Then the one confirm question. Nothing else in this turn.

- `options` — alternative fixes from the Step 2 diagnosis, one line each. **Never re-diagnose** to answer this; fix-advocate already produced them.
- `similar` — the sibling sweep and cross-project flags from Step 2's step 5.
- `assumptions` — every inferred answer from Step 1, each with what it was inferred from.
- `audit` — `PASS on attempt N` per auto phase, plus the Mode A gap summary.
- `repro` — the Step 2 reproduction: the command or steps and what showed the bug, or `not reproduced` with why and the closest approximation.

If the user replies "go" (or equivalent), everything downstream runs unattended to the `/pipeline-tail` handoff.

### 3. Write failing tests (only after the card is approved, BLOCKING)

After the user approves the card, construct a `fix-spec` block from the fix-advocate diagnosis and invoke **test-creator** in Mode B:

```
fix-spec:
  root-cause: <from fix-advocate step 3>
  affected-paths: <from fix-advocate step 2 — files and functions, plus siblings from step 5>
  proposed-change: <from fix-advocate step 6>
  change-type: bug-fix
```

**STOP. Do not write any implementation code until test-creator confirms test files exist and are failing for the right reasons (assertion failures, not syntax errors or import errors).**

~100% coverage required at every reachable layer:
- **Unit** — pure logic, validation, model behavior. Happy path, unhappy (bad input, missing fields, error branches), edge (boundary values, empty inputs, all enum branches).
- **Integration** — cross-component behavior, DB/repo layer, mocked external services. Happy, unhappy (service 4xx/5xx, DB write fail, auth rejected), edge (idempotency, partial data, concurrent writes).
- **Acceptance** — full user-facing flow. Happy, unhappy (invalid inputs, session expiry, permission denied), edge (very long content, back-navigation, deep links).

Never leave any category empty for any layer.

**Acceptance scenario checkpoint (BLOCKING):** Before proceeding, verify that test-creator produced acceptance scenarios by checking test-creator's output summary for the `Acceptance scenarios:` line. If that line is absent, OR if running `grep -rl 'Given\|When\|Then' tests/acceptance/scenarios/*.md 2>/dev/null` returns empty, re-invoke test-creator with this explicit directive: "You exited without acceptance scenarios. Write Given/When/Then scenarios for this fix in `tests/acceptance/scenarios/<fix-slug>.md` per your Phase 4 section. This is BLOCKING." Do NOT proceed to implementation with only unit/integration tests. If the project has `.claude/no-acceptance`, skip this checkpoint.

### 3b. Wiring Gate

Run `~/.claude/scripts/check-wiring.sh --json PROJECT_ROOT` to capture the pre-fix wiring baseline. Note any pre-existing findings (don't block on them). After writing the fix in Step 4, re-run the script and verify no NEW wiring findings were introduced. If new findings appear, fix them before proceeding to Step 5.

**Wiring fix loop cap.** The fix-and-re-check loop stops after `PHASE_AUDIT_RETRY_BOUND` attempts (declared once in `~/.claude/references/auto-phase-protocol.md` §2: read it there, never restate it). At the bound, stop and report each finding still open plus what each attempt changed; don't delete or weaken the flagged item (a spec edited to match the code is listed for review below). A NEW `tla:<spec>:<cfg>:<Name>` finding is a TLC counterexample: hand its trace path to test-creator (`### TLC Counterexample Tests`) for a failing regression test before fixing the code. Violations held in that spec's `known.json` are pre-existing and report-only.

**Spec edits.** At report time (in `/pipeline-tail`'s PR body when this skill hands off to it), run `~/.claude/scripts/tla/tlc-check.sh --changed-specs PROJECT_ROOT` and list each `tla-spec-changed:<spec>` line under **spec changed — review** with the diff command it prints; nothing printed → leave the heading out. Layout and conventions: `~/.claude/references/tla-specs.md`.

### 4. Write fix code (only after tests are confirmed failing)

After test-creator confirms failing tests exist, implement the fix. Make the minimal change necessary — do not refactor, clean up, or improve surrounding code. The fix must cover all current-project siblings identified in Step 2.

**Slice Gate check:** if this task's `FEATURE_PROMPTS.md`/checkpoint entry has `Slice Mode: enabled`, implement the fix as the per-slice hard-gate loop defined in `~/.claude/references/slice-gate.md` instead of one single pass — implement and verify one tagged slice at a time, pausing at each `[GATE]` for explicit user confirmation, as silent sub-steps inside this step. Otherwise, proceed normally.

### 4b. Repro Check (bug replay, BLOCKING)

Replay the Step 2 reproduction against the fixed code, per §2 of `~/.claude/references/repro-check.md`: announce it as `Repro Check`, one retry back through fix-advocate if the bug is still there, and if it's still there after that, **stop before Step 5**: no `/pipeline-tail`, no PR, the stop card as the final reply. Not reproduced at diagnosis → `skip` with why.

### 5. Capture known-failure rule (semi-auto)

After the fix is implemented and tests pass, propose a known-failure rule from the root cause. This step feeds the project's failure knowledge base so future features don't repeat the same mistake.

1. **Draft the rule** from the fix-advocate diagnosis (Step 2). Use this template:
   ```
   ### [domain-tag] [CATEGORY] Short description
   - **Trigger**: when is this rule relevant (what technology/pattern/API)
   - **Failure mode**: what breaks and how
   - **Prevention**: what to do instead
   - **Projects hit**: <this project>
   ```
   - **Domain tag**: the technology area (e.g., `ios-pwa`, `firebase-fcm`, `flask-routing`, `react-state`). Pick the most specific tag that applies.
   - **Category**: one of WIRING, LOGIC, STATE, CONFIG, UI, PLATFORM, TYPE.
   - All three fields (trigger, failure mode, prevention) are required. If you can't fill one, the rule isn't precise enough — rewrite.

2. **Check for cross-project matches.** Before writing, grep `~/.claude/known-failures.md` (global) and `~/projects/*/.claude/known-failures.md` (other projects) for rules with matching domain tags or similar failure descriptions.
   - If a matching rule already exists globally → skip writing (it's already covered).
   - If a matching rule exists in another project's sidecar but not globally → propose promotion to global: "This pattern also hit [other project] — promoting to `~/.claude/known-failures.md`."
   - If no match → write to `<project>/.claude/known-failures.md` (per-project).

3. **Present the rule to the user** for approval. Show the rule and where it will be written (per-project or global). Wait for explicit approval before writing.

4. **On approval**, append the rule to the target sidecar file. If the file doesn't exist, create it with the standard header from `~/.claude/known-failures.md`.

If the user says "skip" or the fix is trivial (typo, copy change), skip this step.

### 6. Hand off to /pipeline-tail

After the fix is written and the known-failure rule is captured (or skipped), invoke the **`/pipeline-tail`** skill with:
- **pipeline-id:** `bug-fix`
- **display-name:** `Bug Fix`
- **skill-type:** `fix`
- **checks: required** (<!-- stakes-signoff --> the card created a checks file, so the tail gates with `--require`; see `~/.claude/references/stakes-and-signoff.md` <!-- /stakes-signoff -->)

The PR description carries the `## Repro` before/after from Step 4b. The tail skill handles: quality gates (with auto-fix retry, 3 per gate), doc-updater, memory-review, commit, push, PR creation, and final GATES summary + PR link output.

**Do NOT** call `pipeline-step.sh end`, emit a GATES log, commit, push, or create a PR yourself — the tail skill owns all of that. The one exception is the Repro Check stop, which never reaches the tail and ends the pipeline itself (`~/.claude/references/repro-check.md` §2.5).

## Notes
- Do NOT write any fix code before fix-advocate diagnosis (Step 2) is complete, its Mode D pass is green, AND the user approves the Step 2c card.
- Do NOT write fix code before test-creator confirms failing tests exist — this is a hard sequencing gate.
- Do NOT hand off to `/pipeline-tail` while the Step 4b replay still shows the bug.
- If the user says "just fix it", still run fix-advocate and still emit the Step 2c card — this is non-negotiable. Dropping the *stop* is what the auto-phase protocol does; dropping the *analysis* is not on the table.
- Keep the fix minimal. Resist the urge to clean up surrounding code.
- The fix must cover all current-project siblings identified in the sibling sweep, unless the user explicitly deferred some at the 5+ threshold.
