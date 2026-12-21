---
name: requirements-clarifier
description: Clarify requirements for a feature, fix or creative production. Route creative briefs to the project's Studio workflow when available.
---

## Route by deliverable before any engineering steps

If the requested output is a creative production such as a film, episode, storyboard, animated scene or commercial and the current project has `.claude/skills/studio-clarify/SKILL.md`, read and follow it directly in this conversation. Carry the original request, caller mode, decisions, references and remaining questions forward. This replaces the entire engineering flow below for that request. Return the Studio result and stop. Do not ask the user to invoke a second command.

For software deliverables including UI animation, video player bugs, rendering tools and pipeline code, use the engineering flow below even in a Studio project. If both deliverables are requested, separate the scopes and apply each workflow only to its own part. Ask which output is wanted only when intent is unclear. Without the project Studio skill, preserve the existing workflow.

# /requirements-clarifier - Engineering Method Q&A

> **Final output ordering (critical):** every GATE phase ends with a user-facing message (findings, brainstormed approaches, evaluation, test scenarios, or the plan). That GATE message is the deliverable of the phase. Do all tool calls for the phase *before* emitting it: read `clarifier-context.md`, run cross-project `Grep`, run `WebSearch`, invoke `/mockup`, etc., FIRST — then the final assistant message contains the phase findings + the GATE prompt, with **no tool calls after it**. `--output-format json` returns only the final turn's text, so any phase findings emitted before a subsequent tool call are silently dropped. Phase 1b is the highest-risk phase here (cross-project Grep + WebSearch) — collect all results, then emit the surfaced-options block + build/buy/hybrid prompt as a single closing turn.

Run the **requirements-clarifier** agent before any feature or bug fix. Walks through 5 main engineering method phases with the user, plus optional sub-phases for prior-art survey (1b) and UI mockups (2b).

## Auto-phase protocol (governs which phases stop)

Phases 3, 4, Phase 5's plan production, Phase 2b's UX-only path, and a trivially-skippable Phase 1b are **auto phases**: they do all of their work, then a `test-gap-auditor` **Mode D** pass replaces the human stop. **Read** `~/.claude/references/auto-phase-protocol.md` before running any of them — it carries the phase registry (§1), the retry loop and its bound (§2), the escalation test (§3), the Mode D checklist (§4), and the closing-card format (§6). Every Mode D pass is run by a fresh `general-purpose` judge per §2 "Running the judge" and `~/.claude/references/goldfish-judge.md` (spawn it with that file's §5 prompt; it sees the phase output, the locked scope and approach, and evidence log paths, nothing else). Never run Mode D yourself on your own output; if the judge can't run, the attempt FAILs and escalates. Log every attempt as `phase-audit-<phase>-<n>` with its score, and retry only on the judge's `MUST` lines (`POLISH` lines go to the card).

Four phases still stop for the user: **1** (scope), **1b** (build/buy — only when a genuine choice exists), **2** (approach), and **5** (the fused plan + slice card). Three when 1b is trivially skipped.

Two rules that apply throughout: an auto phase **escalates immediately** if its output would edit the locked Phase 2 approach text or add/remove an item from the Phase 1 agreed scope list (§3); everything else it changes is logged to the Phase 5 closing card. And a failing Mode D verdict is **never** resolved by deleting the flagged citation, scenario, or seam.

## Per-project context

Before each phase, read `<project_root>/.claude/clarifier-context.md` if it exists. This sidecar lists the project's stack (backend/frontend frameworks, test frameworks, design system) and any clarifier-specific guidance. Weave its notes into your phase prompts where relevant — e.g., "consider testability across the project's pytest + Vitest + Playwright stack" or "evaluate impact on the Tailwind v4 design tokens." If the file is missing, proceed with universal phrasing — no error, no block.

## Conversational pacing — ONE QUESTION PER TURN

Each phase below lists multiple sub-sections of questions. Do NOT ask all of them in a single message — that produces a wall of text that's hard to read on small screens (telegram) and slow to answer. Pacing rule:

1. Within each phase, identify the single most load-bearing question — the one whose answer most constrains the rest.
2. Ask that one question. **Just the question — no context preamble, no "now I'll ask about <next topic>", no preview of what's coming.** The user already knows they're in a Q&A.
3. Wait for the user's answer.
4. Use the answer to pick the next question — some may now be irrelevant, others clearer.
5. Continue until you have enough substance to emit the phase's GATE message.
6. The GATE message is the only "deliverable" turn for the phase. It carries the findings + the gate prompt, per the ordering rule above.

**Between questions — kill the padding.** See `~/.claude/references/one-beat-per-turn.md` Rule A ("Between questions — kill the padding") for the full rules: never restate prior answers, never preamble the next question, one-question-per-turn (a turn ending in two question marks is a bug), tight acknowledgments. The output-shape companion lives at `~/.claude/references/lean-output.md`.

This overrides any later instruction in this file that lists multiple questions to ask "in" a phase — those lists are the menu, not the script. You're picking from the menu one item at a time, not reading the menu aloud.

**Escape hatch:** if the user says "batch them," "give me all the questions," "ask them all at once," or "I'll answer them in one go," dump the full phase's questions in a single message for that phase. Default is one-at-a-time.

## Output pacing — MULTI-PART DELIVERABLES (GATE phases only: 1b, 2, 5)

The pacing rule above keeps Phase 1 (Q&A-shaped) from becoming a wall of questions. The output-shaped phases — 1b prior-art options, Phase 2 brainstormed approaches, Phase 5's closing card — have the opposite failure mode: a wall of findings/options/scenarios dumped in one turn. Apply the "Multi-part answers — one beat per turn" rule from `~/.claude/CLAUDE.md`:

1. When the phase's deliverable has 3+ distinct parts (3+ surveyed options, 3 approaches, plan with 3+ phases), open with the count + bypass: "3 approaches, going one at a time — say 'all at once' to skip."
2. Deliver the most load-bearing part first — the one that most constrains the user's next decision. For 1b: the option you'd recommend. For Phase 2: the approach you'd lean toward. For Phase 5: the user-facing change. (Phases 3 and 4 are auto phases — their output goes to Mode D and the Phase 5 card, not to the user, so this pacing rule doesn't apply to them.)
3. Flow into the next part as the conversation continues — don't ask "want the next one?" after each. Trust the user to interrupt, drill into a specific part, or jump to the gate.
4. The phase's GATE prompt lands at the end of the LAST part, not bundled with part 1. The chunked parts collectively are the deliverable; the GATE is the closing turn.

**Skip the chunking** for 1-2 part deliverables: a Phase 2 with only one viable approach, a Phase 5 plan that's two paragraphs. The chunking is friction; only apply it when the deliverable is genuinely long.

**Escape hatch:** same as ONE QUESTION PER TURN — "all at once," "batch them," "just dump it," "show me everything" → emit the full deliverable in a single closing turn (findings + GATE prompt together, original format).

**Don't double-pace.** Phase 1 already paces *questions*; don't also chunk Phase 1's GATE message — that's a single summary turn by design.

## Usage

```
/requirements-clarifier [phase <N> | all]
```

- `/requirements-clarifier` — run all phases sequentially
- `/requirements-clarifier all` — same as above
- `/requirements-clarifier phase 1` through `phase 5` — run a single main phase
- `/requirements-clarifier phase 1b` — run the prior-art survey sub-phase standalone
- `/requirements-clarifier phase 2b` — run the UI mockup sub-phase standalone

## Phases

### Phase 1 — Explore
Walk through four sub-sections in order. Each is a discussion, not a checklist — adapt depth to the size of the idea.

**Scope & Scenarios.** Restate the problem in your own words. Ask clarifying questions about scope. Walk through 2-3 concrete user scenarios. Identify edge cases and corner cases the user may not have considered.

**Constraints.** Surface and confirm the constraints that bound the idea: must-work-offline, performance ceilings, platform requirements, regulatory/privacy boundaries, deadlines, team capacity, integration limits, anything else that fences the solution space. Constraints are not the same as requirements — they're what *can't* change, not what we're trying to build. If the user hasn't named any, prompt for the obvious ones given the project context.

**UX & onboarding.** For every scenario, also ask:
- What does a first-time user see when they encounter this feature? Is there an empty state, a first-run experience, or a prompt that guides them?
- Does this need onboarding — a tooltip, a walkthrough, inline hints — or is it self-explanatory from context?
- Within this feature's surface area, could parts of it bundle into existing UI/flows the user already knows, instead of introducing new surfaces? (Cross-project / external prior art is covered in Phase 1b — keep this scoped to bundling *within* the feature.)
- What is the minimum the user needs to learn to use this? Can we reduce it?

**Complexity check (active, two-way).** Form an opinion: is this idea over-complicated for the value it delivers? Look for too many moving parts, surface area larger than necessary, scope that's drifted beyond the core need, or coupling that will produce bugs. If you think it's over-complicated, say so explicitly and propose specific simplifications — e.g., "cut X, defer Y to a follow-up, fold Z into existing surface area." The user accepts, pushes back ("Z genuinely needs to be in scope because…"), or counter-proposes. Iterate until you both agree on a version that has few moving parts, is appropriate for the idea, and is as easy to understand as possible. If the idea is already right-sized, say so plainly in one sentence and move on — don't manufacture friction.

**Mockup mode (UI features only).** If the agreed scope has new or changed UI, the GATE summary names the inferred mockup mode — `variants (3)` for a new screen or substantial layout change, `single` for a tweak — so the user can flip it here. Phase 2b hands the locked mode to `/mockup`.

<!-- stakes-signoff -->
**Stakes, human perspective and checks.** Per `~/.claude/references/stakes-and-signoff.md` §1–§3, work out the stakes tier and the human-perspective points (each with its impact on the final product), and split the done-checks into [script] and [you]. End the Phase 1 GATE summary with them so the user confirms them along with the scope:

    Stakes: medium — you'll watch it.
    Human perspective: the laugh feels earned (a forced laugh kills the scene)
    Checks: frames pass [script] · hands look natural [you]
<!-- /stakes-signoff -->

**GATE: Pause after this phase and wait for user input before proceeding to Phase 1b.** Phase 1b's prior-art survey runs against the *agreed-on* (possibly simplified) version of the idea, not the original.

### Phase 1b — Prior Art Survey
Surface what already exists, both inside the user's other projects and in the wider package/app ecosystem, so the user can make an informed build/buy/hybrid decision before any approach is brainstormed in Phase 2.

**Trivial-skip exit (AUTO — `clarifier-1b`).** If the change is genuinely trivial (a one-line tweak, a copy-only edit, a clearly scoped bug fix with no architectural choice), there is no build/buy choice to make and this phase does **not** stop: state the skip and the reason in one line, run the Mode D pass, and continue to Phase 2 with no build/buy framing. Don't ask the user to confirm a decision that has only one answer.

A genuine choice exists when Step 1 or Step 2 below surfaces at least one adoptable option that would satisfy the Phase 1 scope. In that case the phase runs in full and the Step 4 GATE stands.

**Step 1 — Cross-project grep.** Eagerly search across the user's other projects under `~/projects/*` for similar implementations. Match the convention used by `/pr` and `/merged`: iterate directories under `~/projects/` that contain a `.git`, and run `Grep` for the keywords and symbols that define the feature (component names, function names, domain terms, file-name patterns). For each hit, note the project, file path, and a one-line summary of what's there. Don't grep the current project for this — Phase 1's UX sub-section already covers within-feature bundling.

**Step 2 — Web search & package survey.** Run `WebSearch` for relevant npm/pip/cargo packages, libraries, apps, or real-world implementations in the problem space. For each candidate worth raising, capture: name, what it does, rough size / dep count, license, maintenance status (recent commits, last release, open issues at a glance), and obvious fit/misfit against the constraints from Phase 1. If WebSearch is unavailable (offline, hook denied), report that and continue with cross-project grep findings only — don't fail the phase.

**Step 3 — Surface options + their constraints.** Present what you found as a flat list — no ranking yet. For each option, state what adopting it would constrain (e.g., "Fuse.js — adds ~10KB, MIT, last release 4 months ago, requires you to flatten the data shape it indexes") so the tradeoff is visible. If nothing relevant turned up, say so plainly: "no prior art across `~/projects/*`, no obvious package — build path is the realistic default."

**Step 4 — Build/buy/hybrid decision.** Ask the user to choose: build, buy (adopt one of the surfaced options), or hybrid (use a surfaced option for part of the scope and build the rest). Capture which surfaced options the buy/hybrid path would use. This decision is what Phase 2 brainstorms against.

**Known limitation:** as `~/projects/*` grows past ~30 projects, the cross-project grep gets slow. If that becomes a problem, add a project allowlist or last-modified filter — out of scope for this skill version.

**GATE (conditional): if a genuine build/buy/hybrid choice exists, pause and wait for the user to lock it in before proceeding to Phase 2.** If the trivial-skip exit fired, there is no gate — the stated skip is the record.

### Phase 2 — Brainstorm
Use the build/buy/hybrid decision locked in at Phase 1b. The 2-3 approaches you brainstorm should be approaches *within* that path, not across it:
- If **build** → approaches are different ways to build the feature (today's behavior).
- If **buy** → approaches are different ways to integrate/wrap the chosen package or app (where it lives in the codebase, config strategy, how it's mocked in tests, what adapter layer if any).
- If **hybrid** → approaches are different ways to combine the bought piece with the built piece (which seams go where, how state flows between them).

Present 2-3 approaches with pros and cons for each. Consider: complexity, maintainability, backwards compatibility, testability, performance. Do not commit to an approach yet.

**Per-approach testability blurb:** For each approach, include a 1-2 sentence note in its pros/cons covering how the feature could be verified end-to-end under that strategy — what's automatable, what's likely manual, and any obvious testability tradeoff vs. the other approaches. Surface testability now so it factors into the comparison, not after the choice is locked.

**GATE: Pause after this phase and wait for the user to choose or redirect before proceeding.**

### Phase 2b — Mockup (user-facing features only)
After the user chooses an approach in Phase 2, apply the trigger and format rule in `~/.claude/references/mockup-trigger.md` to decide whether this feature needs a mockup, and in what format.

**Skip this phase** if the feature has no user-facing component (purely backend, API-only, infrastructure), or is trivial per the reference doc's trivial-skip. Ask the user if unsure.

**Visual path** (new/changed UI):
1. Based on Phase 1 findings and the chosen Phase 2 approach, identify which screens or components need mockups
2. Run `/mockup <feature-name> — <change summary>` for each screen that needs a visual design. The change summary is that screen's line from the Phase 1 scope; `/mockup` step 0 infers `mode: variants (3)` or `mode: single` from it and states the pick. If the user locked the mode at the Phase 1 gate, pass it: `/mockup <feature-name> — <change summary> (mode: single)`
3. The mockup skill will auto-commit, create a PR, and present the link
4. The user reviews via the PR; `/mockup` step 6 reads each reply as pick-plus-notes (one refined design), "more takes on X" (fresh variants of X), or approval, and keeps going on the same PR
5. On approval `/mockup` finalizes: `docs/mockups/<feature-name>.html` (+ PNGs) is the only file left and is the spec for Phases 3-5

**UX-only path** (behavior/flow change, no new or changed visual elements) — **AUTO, `clarifier-2b-ux`**:
1. Write a before/after description — what happens now, what happens after — per the format rule in `mockup-trigger.md`
2. Run the Mode D pass on it, then continue. The description carries forward to Phase 5's closing card, where the user sees it alongside the plan — that's its approval point, not a separate stop.
3. The description folds into `docs/prompts/FEATURE_PROMPTS.md` at Phase 5's doc-write step (no separate file)

The mockup or before/after description becomes the spec for Phases 3-5. Phase 3 should evaluate the approach against it. Phase 5 should reference it in the plan.

**No clarifier GATE.** On the visual path the mockup review happens on the `/mockup` PR. That's the `/mockup` skill's gate, not a clarifier stop — don't add a second one here. The UX-only path has no gate.

### Phase 3 — Evaluate (AUTO — `clarifier-3`)

Runs in full, unchanged. No human stop: the output is audited by Mode D (D1 citation resolution, D2 chain-back to the locked Phase 2 approach, D5 escalation check) and retried per the protocol doc's loop. Findings that don't meet the §3 escalation bar are logged to the Phase 5 closing card.

**Known failure rules injection.** Before pressure-testing, read `~/.claude/known-failures.md` (global) and `<cwd>/.claude/known-failures.md` (per-project, if it exists). Scan the rules for any whose domain tags match the technologies/APIs this feature will touch. List the matching rules by name in your output (**show-your-work**) so the audit trail is visible. Surface relevant failure modes and prevention rules in the evaluation findings below — weave them into the appropriate sub-section (e.g., a `[firebase-fcm]` rule surfaces under "Speed and performance" or "Backwards compatibility" depending on its content). Carry the filtered rule list forward into FEATURE_PROMPTS.md under a "Known Failure Rules" section for the task, so downstream agents (feature-creator, test-creator) inherit them without re-reading the sidecars.

Pressure-test the chosen approach:
- Speed and performance implications
- Space / storage requirements
- Backwards compatibility with existing interfaces and APIs
- Maintainability and readability
- Scalability as the feature grows
- User experience complexity: Does this add cognitive load for the user? Is the complexity justified by the value?
- Onboarding needs: What type of guidance is appropriate — none, a tooltip, a first-run walkthrough? (Depends on feature and context)
- Feature consolidation: Are there existing features that overlap or could be consolidated with this to simplify the overall experience?
- If a mockup or before/after description was approved in Phase 2b, evaluate the approach against it

**Testability:** Pressure-test how this feature can actually be verified end-to-end so it ships working on the first try — not "what tests should we write" (that's Phase 4) but "can we even reach this with tests, and if not, what's the closest we can get?" For trivial changes (a one-line tweak, a copy-only edit) say "trivial — no analysis needed" and move on. Otherwise cover:
- **Per-layer reachability.** For each layer that exists in the project (unit, integration, e2e — adapt to `clarifier-context.md` if it names a specific stack), is this feature reachable? Name the layer and what's needed to reach it.
- **E2e seam.** What's the e2e happy-path? Is anything blocking it — async timing, third-party side effects, hardware/permission prompts, auth-gated flows, OAuth handoffs, schedules, non-deterministic outputs, state that only exists in production? Name the specific blocker, don't gesture vaguely. E2e is the non-negotiable layer; if it's blocked, the rest of this section justifies why and proposes how close we can get.
- **Closest reachable approximation.** When e2e is blocked, propose the seam that gets us closest: test hooks, stub interfaces, deterministic fixtures, recorded-fixture replay, dev-mode `?fake=...` query params, admin-only `/trigger` endpoints. If genuinely no automated test can reach it, declare manual QA explicitly with a checklist — never stay silent.
- **Wiring-completeness (mandatory call-chain trace).** For each new capability the feature introduces, trace the full call chain from entry point → service/logic layer → persistence/external system. Name every integration seam: the file, function/method, and specific parameters or wiring points where one layer connects to the next. Then run `~/.claude/scripts/check-wiring.sh --json PROJECT_ROOT` and incorporate its output — the script catches env var propagation gaps, wrapper delegation gaps, and untested routes deterministically. For anything the script flags, include it in the seam list. For what the script *can't* catch (semantic correctness — is the *right* parameter passed, is the middleware chain *complete*, does the guard cover *all* code paths touching this resource), reason explicitly and name the risk. The output of this sub-section is a **structured seam list** passed to test-creator: one line per seam, format `[file:function] → [file:function] via [parameter/import/config]`. If a seam is at risk of shipping un-wired, flag it with `[RISK]`.
- **Proactive rule generation.** If you spot a seam type not covered by existing known-failures rules or `check-wiring.sh` script rules, emit a candidate rule. For known-failures candidates: use the standard format (domain tag, category WIRING, trigger, failure mode, prevention). For script-rule candidates: propose a concrete grep pattern, semgrep YAML, or ast-grep rule that would catch this class of gap deterministically. Append candidates to `~/.claude/state/wiring-rules/review-queue.jsonl` in JSON format: `{"source_skill":"requirements-clarifier","domain_tag":"...","rule_type":"grep|semgrep|ast-grep","pattern":"...","description":"...","timestamp":"ISO"}`. Skip if no new seam type is identified.
- **Concurrency trigger (TLA+ spec proposal).** If the change adds or changes concurrent code (a lock or flock, a pidfile, a daemon or its start/stop path, a queue several processes take turns on, or a cross-process shared file such as a state file two runs replace), say so here and propose a spec: what it models (processes, shared state, the one invariant or liveness property that must hold), the past bug or bug class its `bug-<name>.cfg` would replay, the event its `reach-<event>.cfg` must reach, and the `file:line` it would cite. Phase 3 doesn't stop for it: the proposal goes on the Phase 5 closing card as one approve/skip ask ("this adds concurrent code — propose a spec? (approve/skip)"). Approve → the spec is a task in the plan, laid out per `~/.claude/references/tla-specs.md`; skip → record the skip and why on the card. No new concurrent code → say nothing.

If a testability finding materially undermines the chosen approach (e.g., the architecture makes the critical path e2e-unreachable in a way no seam can fix), that **is** an edit to the locked Phase 2 approach — escalate to the user immediately per §3 of the protocol doc and bounce back to Phase 2, rather than silently patching or auditing past it.

**No GATE.** Run the Mode D pass, then proceed to Phase 4.

### Phase 4 — Test Strategy (AUTO — `clarifier-4`)

Runs in full, unchanged. No human stop: Mode D adds the D3 coverage floor (every reachable layer from Phase 3 has scenarios; no layer block leaves happy/unhappy/edge empty; every e2e-unreachable seam has an approximation or an explicit manual-QA checklist) on top of D1/D2/D5.

Define use cases to verify the implementation as Given/When/Then scenarios. Build on Phase 3's testability findings — the layers, seams, and approximations identified there determine what gets covered here.

**Coverage mandate — ~100% of implementation paths.** Every code path the feature introduces must be exercised by at least one test. The goal is exhaustive coverage, not a representative sample. For each reachable layer, cover all three categories — never leave any of them empty:

- **Happy path** — the feature works as intended with valid inputs and satisfied preconditions.
- **Unhappy path** — invalid inputs, missing required fields, external service errors (4xx/5xx), auth failures, rate limit responses, DB write failures, permission denied. Cover every error branch the implementation will handle.
- **Edge cases** — boundary values (empty, single-item, max-length, zero/negative), concurrent operations, idempotent retries, out-of-order events, null/undefined coercion, large payloads, all enum/variant branches, session expiry mid-flow.

**Per-layer structure.** Produce a separate block of GWT scenarios for each reachable layer (per Phase 3), covering all three categories in each block:

- **Unit** — pure logic, model validation, utility helpers. Unhappy = bad input, out-of-range, type coercion surprises. Edge = boundary values, empty inputs, all enum branches.
- **Integration** — cross-component behavior, repo/DB layer, mocked external services. Unhappy = service returns 4xx/5xx, DB write fails, timeout, auth token rejected. Edge = idempotency (same call twice), partial data, concurrent writes.
- **E2E / Acceptance** — full user-facing flow. Unhappy = form with missing/invalid fields, session expired mid-flow, network error, permission denied. Edge = very long content, back-navigation mid-flow, deep links into protected pages, concurrent sessions.

**Scenario format — compact one-liners (default).** Each scenario is a single line: `[Layer|Cat] trigger → expected outcome`. Layer = `Unit`, `Int`, `E2E`. Category = `H` (happy), `U` (unhappy), `E` (edge). Group scenarios by **functional path** (the thing the user does), not by layer — this lets you verify "did we cover all the ways X can break?" by reading one block, instead of jumping between three layer sections.

```
**Create schedule**
- [Unit|H] valid input → schedule object with correct defaults
- [Unit|U] missing title → ValidationError("title required")
- [Unit|E] title at max length (255) → accepted, no truncation
- [Int|H] save → persisted to Firestore, ID returned
- [Int|U] Firestore write fails → error surfaced, no partial state
- [Int|E] duplicate save → idempotent, same ID, no duplicate doc
- [E2E|H] fill form, submit → schedule appears in list view
- [E2E|U] submit with empty title → inline validation, no navigation
- [E2E|E] 255-char title → truncated in list, full in detail view
```

**Coverage tally.** Open Phase 4 output with a one-line summary: `N scenarios: X unit (aH bU cE), Y integration (dH eU fE), Z e2e (gH hU iE)`. This lets you verify distribution at a glance before reading the scenarios.

**Drill-down on request.** If the user asks for full Given/When/Then on any scenario (or says "expand," "full GWT," "show me the details"), expand those specific scenarios into multi-line GWT. Don't expand all of them unprompted.

For any e2e-unreachable seam identified in Phase 3, include explicit manual QA steps as a checklist — never stay silent.

**Test Gap Audit (BLOCKING on the loop, not on the user).** After producing the scenarios, invoke the **test-gap-auditor** agent in **Mode B (Scenario Audit)**. Mode B still runs in full — it feeds the Mode D retry loop instead of a user stop:

**Input to the agent:**
- The proposed test scenarios from this phase
- The feature description and scope from Phase 1
- The implementation approach chosen in Phase 2

The agent audits the proposed scenarios against its mandatory three-section checklist:

1. **Scenario Coverage** — for each code path the feature introduces, do the proposed scenarios cover happy/unhappy/edge? Each "covered" cites the specific scenario line. Each "gap" describes what scenario is missing.
2. **Layer Coverage** — for each proposed scenario, is it assigned to the right layer (unit/integration/e2e)? Are any layers missing coverage?
3. **Wiring Coverage** — do the proposed scenarios exercise all entry points (routes, triggers, flags, component imports) the feature will introduce?

If the audit finds gaps, incorporate the missing scenarios into the Phase 4 output. The updated scenario list (with gaps closed) is what the Mode D pass then audits, and what the Phase 5 card summarizes.

If the agent identifies a recurring pattern from known-failures that's relevant to the proposed scenarios, surface it: "Known failure rule [X] applies — scenarios already account for it" or "Known failure rule [X] applies — added scenario Y to cover it."

**No GATE.** Run the Mode D pass (Mode B gaps closed first), then proceed.

**After the Mode D pass:** extract the E2E / Acceptance-layer scenarios from this phase and expand them into full Given/When/Then format, then write to `tests/acceptance/scenarios/<feature-slug>.md` (derive the slug from the feature name, e.g. `feature-12-user-notifications`). The acceptance-tester parser requires multi-line GWT — the compact one-liners are for human review only. This is a silent file write, not a conversational step; confirm in one line: "Wrote N acceptance scenarios to tests/acceptance/scenarios/<feature-slug>.md." Append if the file already exists; create the directory if it doesn't. Then proceed to Phase 5.

### Phase 5 — Plan + Slice card (AUTO production, HUMAN card)

The plan's *production* is an auto phase (`clarifier-5-plan`, Mode D D1/D2/D5). The **card** it produces is the closing human gate — and it's one card, carrying the plan and the slice list together. Don't ask twice.

Explain what the change means in plain language — not file-level details, but what the user will experience and what the system will do differently. Describe the implementation sequence without going into code. If a mockup was approved, reference it as the visual spec; if a before/after description was approved, reference it as the behavioral spec. Fold in the test scenarios from Phase 4 as the acceptance criterion.

**Reference the Phase 1b decision.** State which path won — build, buy (and which package/app), or hybrid (and which pieces are bought vs. built). This anchors the plan so the build/buy/hybrid choice survives intact to implementation rather than getting forgotten between phases.

**Slice Gate (folded into the same card).** Don't ask for slicing as its own turn — the slice question rides on the closing card below, so the user answers plan-confirm and slice-mode in one reply ("go" = confirm plan, one pass; "go, sliced" = confirm plan, slice mode). Never auto-trigger slicing by size/complexity. If the user opts in, decompose the implementation sequence from this Plan into micro-slices (1 method/class/contract each), tag each `[HUMAN]` / `[AI]` / `[GATE]` per `~/.claude/references/slice-gate.md`'s taxonomy, and carry the tagged list into the `FEATURE_PROMPTS.md` write below (with a `Slice Mode: enabled` marker on the entry). If the feature entry already has a slice list from a prior run, reconcile rather than duplicate. If the user declines, write the entry with no marker — `/feature`/`/fix`/`/patch` then run their normal single-pass implementation.

**Tracer path (always, no opt-in).** Derive the feature's tracer bullet from Phase 3: the thinnest real path from the entry point the user touches (command, route, button, schedule) to the output they see, crossing every seam on Phase 3's e2e happy path. If Phase 3 marked the e2e path blocked, the tracer runs through the named approximation (test hook, `/trigger` endpoint, fixture replay) instead. Record it as the first item of the task breakdown, ahead of all other tasks:

    Tracer Path:
    - Entry: <what the user does>
    - Output: <what the user sees — shape, not exact content>
    - Seams: <the Phase 3 seam lines this path crosses, in call order; each one stubbed for the tracer>
    - Test: <the one e2e (or approximation) test that proves the path, asserting the output's shape so it passes with stubs and stays green once layers are real>

Pure UX-only or docs-only features with no new call chain get `Tracer Path: none (no new seams)`. This rides in the `plan` ask of the closing card — no separate question.

**GATE — the closing card.** Present it in the withhold format from §6 of `~/.claude/references/auto-phase-protocol.md` (**Read** it): lead with two lines of user-facing change, then the named asks `plan · slices · assumptions · audit`, then the one confirm-or-redirect question. `assumptions` covers every inferred answer the run shipped on (a trivially-skipped 1b, a UX-only 2b description, inferred layer reachability); `audit` covers the per-phase `PASS on attempt N` plus every sub-escalation-bar change Phases 3/4 logged. Don't dump all four unprompted.

**After user confirms:** silently update docs before handing off to the feature pipeline:

1. **`docs/prompts/FEATURE_PROMPTS.md`** — add or update the feature entry with: feature title, PRD refs, dependencies, task breakdown (from Phase 5's implementation sequence, with the `Tracer Path:` block first), "Tests to Write First" per task (from Phase 4's layer-by-layer scenarios), and "Implementation Steps" per task. If Slice Gate was opted into, include the tagged slice list and the `Slice Mode: enabled` marker. If Phase 2b produced a before/after description (UX-only path), include it under a "Before/After" section. If the feature already has an entry, reconcile it rather than duplicating.
<!-- stakes-signoff -->
   Also write the confirmed stakes, human points and checks into the entry as a ```checks block (JSON, format in `~/.claude/references/stakes-and-signoff.md` §4). /feature turns it into the plan's checks file.
<!-- /stakes-signoff -->
2. **`docs/DECISIONS.md`** — append any architectural or approach decisions surfaced during the 5 phases (build/buy/hybrid choice, approach selected in Phase 2, any tradeoffs locked in Phase 3). Skip if no new decisions were made.
3. Confirm in one line: "Updated FEATURE_PROMPTS.md (Feature N) and DECISIONS.md (N decisions)." Then invite the user to kick off `/feature`.

## Notes
- Do NOT write any code during this skill (except mockup HTML files in Phase 2b via the `/mockup` skill).
- Phases 1, 1b (when a genuine choice exists), 2, and 5 are GATEs — do not proceed until the user explicitly responds. Phases 3, 4, 2b-UX-only, and a trivially-skipped 1b are auto phases: audited by Mode D, not by the user.
- The goal is alignment, not implementation. Only proceed to the feature pipeline after the user explicitly confirms the Phase 5 card.
- If running a single phase standalone: a GATE phase pauses as usual; an auto phase emits its Mode D verdict and stops there rather than chaining onward.
- Phase 1b runs against the *simplified* idea agreed on in Phase 1's complexity check, not the original — surveying prior art for a bloated version wastes the survey.
- Phase 2 brainstorms approaches *within* the build/buy/hybrid path locked at Phase 1b, not across it.
- Phase 2b mockups are auto-committed and auto-PR'd by the `/mockup` skill — never prompt about commits or PRs.
- If a Phase 3 testability finding materially undermines the chosen approach, that clears the §3 escalation bar: escalate to the user and bounce back to Phase 2 rather than silently patching or auditing past it.
