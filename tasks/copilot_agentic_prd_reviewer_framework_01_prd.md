# PRD: Copilot Agentic PRD Review Framework

## 1. Summary

Create a lightweight Copilot-based agentic workflow that automatically reviews, adjudicates, edits, and verifies PRDs through a bounded iterative loop.

The framework will use GitHub Copilot as the permitted AI execution substrate. It will avoid heavy agent frameworks such as LangGraph and avoid custom patch engines. Copilot agents will perform role-specific reasoning and file edits. A deterministic orchestration layer will control iteration, artefact storage, convergence rules, and escalation.

The first target workflow is:

```text
Draft PRD
  -> Critic review
  -> Adjudicator review of criticism
  -> Editor applies accepted changes
  -> Referee verifies changes and convergence
  -> Stop, iterate, or escalate
```

## 2. Problem Statement

PRDs often fail because they are either:

1. accepted too easily after superficial review,
2. over-reviewed until they become bloated or pedantic,
3. edited without traceability from criticism to final change,
4. changed inconsistently across parent PRDs, task PRDs, and implementation plans,
5. reviewed manually in a way that is difficult to repeat or audit.

The user needs a repeatable workflow where multiple specialised agents can critique, adjudicate, edit, and verify PRDs while preserving a clear audit trail.

The system must be simple enough to build and maintain. It must not reinvent code-editing, patch planning, or repository inspection. Those capabilities should be delegated to GitHub Copilot.

## 3. Goals

### 3.1 Product Goals

* Automate the PRD review loop from draft to converged version.
* Use GitHub Copilot agents as the worker layer.
* Use deterministic orchestration for loop control, artefact paths, iteration limits, and stop conditions.
* Preserve every review, adjudication, patch, diff, and referee judgement as files.
* Support both parent PRDs and detailed task PRDs.
* Prevent two opposing failure modes:

  * premature agreement,
  * endless pedantic optimisation.
* Allow later integration with MCP tools where workplace policy permits it.

### 3.2 Engineering Goals

* Keep implementation lightweight.
* Avoid LangGraph or equivalent graph frameworks for v01.
* Avoid custom diff/patch engines.
* Use GitHub Actions and/or Copilot CLI as the orchestration substrate.
* Use repo-local `.agent.md` files for role definitions.
* Use markdown and JSON artefacts for state.
* Make the workflow runnable locally first, then in CI.

## 4. Non-Goals

This PRD does not aim to:

* build a general-purpose multi-agent framework,
* replace Copilot’s file editing ability,
* create a custom semantic diff engine,
* implement a full Frondbrain memory layer,
* run arbitrary autonomous tasks outside the repository,
* give all agents unrestricted tool access,
* solve organisation-wide governance in v01,
* integrate non-Copilot model providers for work use.

## 5. Operating Assumptions

* The user’s work environment practically permits GitHub Copilot, but may restrict other AI tools.
* The framework must therefore be Copilot-first.
* Home experimentation may use broader tools later, but the design should remain work-compatible.
* PRD files are markdown.
* The repository uses Git.
* A clean git diff is the primary evidence source for verifying edits.
* State must be written to files, not kept only in chat history.
* All loops must be bounded by explicit maximum iteration counts.

## 6. Target Users

### 6.1 Primary User

A technical IC or technical reviewer writing PRDs, implementation plans, design documents, and detailed task PRDs.

### 6.2 Secondary Users

* Team leads reviewing PRDs.
* Engineers implementing PRD-defined work.
* Product or delivery stakeholders who need an audit trail.
* Future Frondbrain workflows that need adversarial PRD controls.

## 7. User Stories

### 7.1 Draft Review

As a PRD author, I want to trigger a Copilot-driven review loop so that my draft is criticised, improved, and verified without manually copying prompts between agents.

### 7.2 Adjudicated Criticism

As a PRD author, I want criticisms to be accepted, modified, or rejected before editing so that weak or pedantic comments do not automatically pollute the PRD.

### 7.3 Controlled Editing

As a PRD author, I want only the editor agent to modify files so that review and adjudication remain auditable and do not mutate state unexpectedly.

### 7.4 Referee Verification

As a PRD author, I want a referee agent to verify that accepted changes were applied correctly and that the process should either converge or continue.

### 7.5 Work-Compatible Execution

As a worker in a Copilot-only environment, I want the workflow to use GitHub Copilot tooling rather than external AI APIs so that it remains compatible with workplace restrictions.

## 8. Proposed Architecture

### 8.1 High-Level Shape

```text
GitHub Actions or local script
  controls loop, files, rounds, stop conditions

Copilot custom agents
  perform role-specific reasoning and editing

Git repository
  provides source files, diffs, branch isolation, and audit trail

Run artefacts
  preserve review state and convergence evidence
```

### 8.2 Core Principle

Copilot performs intelligent work. The orchestrator performs deterministic control.

Copilot decides:

* what criticism exists,
* whether criticism is valid,
* how to apply accepted changes,
* whether the revised PRD satisfies the accepted changes.

The orchestrator decides:

* which agent runs next,
* which files are inputs,
* which artefacts are required,
* whether JSON exists and is parseable,
* how many rounds are allowed,
* whether to stop, iterate, or escalate.

## 9. Repository Layout

Recommended v01 structure:

```text
.github/
  copilot-instructions.md

  agents/
    prd-critic.agent.md
    prd-adjudicator.agent.md
    prd-editor.agent.md
    prd-referee.agent.md

  prompts/
    prd-loop-start.prompt.md
    prd-critic.prompt.md
    prd-adjudicator.prompt.md
    prd-editor.prompt.md
    prd-referee.prompt.md

  workflows/
    prd-loop.yml

.agentic-prd/
  config.yaml

  runs/
    <run-id>/
      input_prd.md
      review_01.json
      adjudication_01.json
      patch_plan_01.md
      diff_01.patch
      output_prd_01.md
      referee_01.json
      review_02.json
      adjudication_02.json
      patch_plan_02.md
      diff_02.patch
      output_prd_02.md
      referee_02.json
      final_summary.md

docs/
  prds/
    <feature>_prd.md
```

## 10. Agent Roles

### 10.1 PRD Critic Agent

Purpose:

Find substantive weaknesses in the draft PRD.

Permissions:

* Read files.
* Search repository.
* Do not edit files.

Inputs:

* PRD file.
* Optional parent PRD.
* Optional task PRD.
* Optional implementation context.
* Existing `.agentic-prd/config.yaml`.

Outputs:

* `review_N.json`.

Responsibilities:

* Identify missing constraints.
* Identify ambiguous acceptance criteria.
* Identify implementation risks.
* Identify hidden assumptions.
* Identify scope creep.
* Identify mismatch between goals and proposed work.
* Identify where the PRD may cause downstream implementation agents to invent behaviour.
* Avoid pure taste comments.

Required output shape:

```json
{
  "round": 1,
  "summary": "Brief summary of review posture.",
  "comments": [
    {
      "id": "R1-C001",
      "severity": "critical",
      "category": "missing_constraint",
      "claim": "The PRD does not define rollback behaviour.",
      "evidence": "Section 7 defines success flow only.",
      "requested_change": "Add rollback acceptance criteria.",
      "risk_if_ignored": "Implementation may invent inconsistent failure behaviour.",
      "confidence": "high"
    }
  ]
}
```

Severity values:

* `critical`
* `major`
* `minor`
* `nit`

Category values:

* `missing_constraint`
* `ambiguity`
* `contradiction`
* `scope_creep`
* `implementation_risk`
* `acceptance_gap`
* `testability_gap`
* `unsupported_assumption`
* `terminology_drift`
* `pedantic_or_taste`

### 10.2 PRD Adjudicator Agent

Purpose:

Review the critic’s comments and decide which comments should drive edits.

Permissions:

* Read files.
* Search repository.
* Do not edit files.

Inputs:

* Original PRD.
* `review_N.json`.
* Optional previous referee report.
* Optional previous round artefacts.

Outputs:

* `adjudication_N.json`.

Responsibilities:

* Accept valid comments.
* Modify partially valid comments.
* Reject weak, speculative, duplicate, or pedantic comments.
* Preserve useful criticism while preventing PRD bloat.
* Define exact required edits for accepted or modified comments.
* Define explicit non-goals for accepted changes.

Required output shape:

```json
{
  "round": 1,
  "summary": "Brief adjudication summary.",
  "decisions": [
    {
      "comment_id": "R1-C001",
      "decision": "accept",
      "reason": "The PRD currently lacks failure behaviour and this creates implementation ambiguity.",
      "required_edit": "Add rollback acceptance criteria to the Acceptance Criteria section.",
      "non_goals": [
        "Do not expand into a full deployment strategy.",
        "Do not add unrelated observability requirements."
      ],
      "priority": "high"
    }
  ]
}
```

Decision values:

* `accept`
* `modify`
* `reject`
* `defer`

### 10.3 PRD Editor Agent

Purpose:

Apply only accepted or modified adjudicated changes to the PRD.

Permissions:

* Read files.
* Edit target PRD file.
* Optionally edit directly linked task PRDs if explicitly allowed.
* Run formatting or validation commands if available.
* Do not edit unrelated files.

Inputs:

* Target PRD.
* `adjudication_N.json`.
* Optional previous referee report.
* Optional parent or child PRD context.

Outputs:

* Edited PRD.
* `patch_plan_N.md`.
* `diff_N.patch`.

Responsibilities:

* Apply only accepted or modified changes.
* Avoid implementing rejected or deferred comments.
* Preserve the PRD’s style and structure unless a structural edit is required.
* Avoid expanding scope beyond adjudicated requirements.
* Prefer surgical edits over full rewrites.
* Keep acceptance criteria specific and testable.
* Preserve version history via Git.

Required patch plan shape:

```markdown
# Patch Plan Round 1

## Applied Changes

### R1-C001
- Decision: accept
- Location changed: Section 8, Acceptance Criteria
- Summary: Added rollback behaviour acceptance criteria.

## Not Applied

None.

## Possible Follow-Up

None.
```

### 10.4 PRD Referee Agent

Purpose:

Verify whether the editor applied adjudicated changes correctly and whether the loop should stop, iterate, or escalate.

Permissions:

* Read files.
* Inspect git diff.
* Search repository.
* Do not edit files by default.

Inputs:

* Original PRD.
* Updated PRD.
* `review_N.json`.
* `adjudication_N.json`.
* `patch_plan_N.md`.
* `diff_N.patch`.
* Previous referee reports if available.

Outputs:

* `referee_N.json`.

Responsibilities:

* Verify each accepted or modified comment was addressed.
* Verify rejected comments were not silently applied.
* Verify no unrelated edits were made.
* Detect scope creep.
* Detect new contradictions.
* Detect weakening of previous constraints.
* Decide whether the loop should converge, iterate, or escalate.
* Prevent both premature agreement and endless pedantry.

Required output shape:

```json
{
  "round": 1,
  "verdict": "iterate",
  "summary": "Two accepted comments were implemented correctly, but one required edit was only partially applied.",
  "checks": [
    {
      "comment_id": "R1-C001",
      "status": "satisfied",
      "evidence": "Acceptance criteria now include rollback behaviour."
    },
    {
      "comment_id": "R1-C002",
      "status": "partial",
      "evidence": "The PRD mentions audit logs but does not define retention or ownership."
    }
  ],
  "new_issues": [
    {
      "severity": "major",
      "claim": "The edit introduced a new dependency on an undefined audit service.",
      "recommended_action": "Clarify whether the audit service is existing, new, or out of scope."
    }
  ],
  "next_action": "run_next_round"
}
```

Verdict values:

* `converged`
* `iterate`
* `escalate`

Check status values:

* `satisfied`
* `partial`
* `missing`
* `over_applied`
* `not_applicable`

## 11. Orchestration Model

### 11.1 v01 Local Workflow

A local shell script or Make target runs the loop using Copilot CLI.

Example:

```bash
make prd-loop PRD=docs/prds/context_spine_prd.md MAX_ROUNDS=3
```

The local script:

1. creates a run directory,
2. copies the input PRD into the run directory,
3. invokes the critic agent,
4. validates `review_N.json`,
5. invokes the adjudicator agent,
6. validates `adjudication_N.json`,
7. invokes the editor agent,
8. captures `git diff`,
9. invokes the referee agent,
10. parses `referee_N.json`,
11. decides whether to stop, continue, or escalate.

### 11.2 v02 GitHub Actions Workflow

A GitHub Actions workflow runs the same loop in CI.

Trigger options:

```yaml
on:
  workflow_dispatch:
    inputs:
      prd_path:
        description: "Path to PRD file"
        required: true
      max_rounds:
        description: "Maximum review rounds"
        required: false
        default: "3"
```

Future trigger options:

* pull request opened,
* pull request synchronised,
* issue labelled `prd-loop`,
* PRD file changed under `docs/prds/**`.

### 11.3 Branch Strategy

The workflow should run on a dedicated branch:

```text
prd-loop/<prd-name>/<run-id>
```

The workflow should never modify the default branch directly.

### 11.4 Pull Request Strategy

On convergence, the workflow should open or update a draft pull request containing:

* final PRD changes,
* review artefacts,
* adjudication artefacts,
* referee report,
* final summary.

On escalation, it should open or update an issue or PR comment explaining what requires human decision.

## 12. Convergence Rules

### 12.1 Hard Limits

* Maximum default review rounds: 3.
* Maximum critic comments per round: 12.
* Maximum critical or major comments per round: 8.
* No unbounded autonomous looping.
* Any malformed required artefact after one retry causes escalation.

### 12.2 Stop Conditions

The loop may stop as `converged` when:

* all accepted and modified comments are satisfied,
* no critical comments remain unresolved,
* no major comments remain unresolved unless explicitly deferred,
* no new contradictions are introduced,
* no unrelated files are modified,
* the referee identifies no substantive reason for another round.

### 12.3 Iterate Conditions

The loop must continue when:

* accepted comments are missing or only partially implemented,
* the editor changed the wrong section or file,
* the edit introduced a new major ambiguity,
* the edit weakened a previously clear constraint,
* a critical or major issue remains unresolved.

### 12.4 Escalation Conditions

The loop must escalate to the user when:

* maximum rounds are reached,
* the same issue appears in two consecutive rounds,
* critic and adjudicator repeatedly disagree on severity,
* referee cannot verify implementation from the diff,
* editor modifies unrelated files,
* accepted changes conflict with each other,
* the system detects PRD scope expansion beyond the original goal,
* required output JSON is invalid twice.

## 13. Artefact Contract

Every run must produce:

```text
.agentic-prd/runs/<run-id>/
  input_prd.md
  final_summary.md
```

Every round must produce:

```text
review_N.json
adjudication_N.json
patch_plan_N.md
diff_N.patch
output_prd_N.md
referee_N.json
```

The final summary must include:

```markdown
# Final PRD Loop Summary

## Result
converged | escalated | failed

## Rounds Run
<number>

## Files Changed
<list>

## Accepted Changes Applied
<list>

## Rejected Comments
<list>

## Deferred Items
<list>

## Human Decisions Needed
<list>

## Final PRD Path
<path>
```

## 14. MCP Policy

MCP integration is not required for v01.

If MCP is later enabled, tools must be role-scoped.

Recommended policy:

```text
critic:
  allowed: read-only repository search, documentation search
  denied: file writes, shell writes, network writes

adjudicator:
  allowed: read-only repository search, documentation search
  denied: file writes, shell writes, network writes

editor:
  allowed: file edits, git diff, test commands
  denied: destructive commands unless explicitly approved

referee:
  allowed: read-only repository search, git diff inspection
  denied: file writes
```

MCP servers should be allowlisted. Third-party or internet-facing MCP servers should not be enabled in work environments unless explicitly approved.

## 15. Configuration

Example `.agentic-prd/config.yaml`:

```yaml
max_rounds: 3
max_comments_per_round: 12
max_major_comments_per_round: 8

paths:
  prd_root: docs/prds
  run_root: .agentic-prd/runs

roles:
  critic_agent: prd-critic
  adjudicator_agent: prd-adjudicator
  editor_agent: prd-editor
  referee_agent: prd-referee

convergence:
  allow_minor_unresolved: true
  allow_nits_unresolved: true
  require_all_major_resolved: true
  require_all_critical_resolved: true

editing:
  allow_related_prd_edits: false
  allow_code_edits: false
  require_git_diff: true

escalation:
  escalate_on_repeated_issue: true
  escalate_on_scope_expansion: true
  escalate_on_invalid_json_retries: 1
```

## 16. Prompt Design Requirements

### 16.1 Shared Prompt Rules

All agents must follow these rules:

* Use the repository files as source of truth.
* Do not rely on previous chat memory.
* Write required artefacts to the exact requested path.
* Do not silently skip output files.
* Do not make unrelated edits.
* Do not collapse into agreement for politeness.
* Do not generate pedantic criticism without implementation relevance.
* Prefer specific evidence over generic commentary.
* Mark uncertainty explicitly.
* Preserve original terminology unless changing terminology is required.

### 16.2 Critic Prompt Requirements

The critic prompt must force:

* evidence-backed comments,
* severity assignment,
* implementation-risk framing,
* no pure taste comments,
* no unbounded comment lists.

### 16.3 Adjudicator Prompt Requirements

The adjudicator prompt must force:

* comment-by-comment decisions,
* rejection of weak criticism,
* modification of partially useful criticism,
* clear required edits,
* explicit non-goals.

### 16.4 Editor Prompt Requirements

The editor prompt must force:

* surgical edits,
* accepted changes only,
* patch plan output,
* no unrelated edits,
* no implementation invention.

### 16.5 Referee Prompt Requirements

The referee prompt must force:

* diff-based verification,
* accepted-comment traceability,
* detection of over-application,
* convergence decision,
* escalation where needed.

## 17. Implementation Phases

### Phase 0: Manual Proof

Purpose:

Validate the role prompts manually in VS Code.

Tasks:

* Create `.github/agents/*.agent.md`.
* Create one sample PRD.
* Run critic manually.
* Run adjudicator manually.
* Run editor manually.
* Run referee manually.
* Save artefacts manually under `.agentic-prd/runs/<run-id>/`.

Exit criteria:

* Each role produces useful output.
* Editor applies accepted changes only.
* Referee catches at least one deliberately missed or over-applied change.

### Phase 1: Local Orchestrator

Purpose:

Automate the loop locally using Copilot CLI.

Tasks:

* Create local script or Make target.
* Generate run IDs.
* Create run directories.
* Invoke Copilot CLI programmatically for each role.
* Validate required artefacts.
* Capture git diff.
* Parse referee verdict.
* Implement stop, iterate, and escalate behaviour.

Exit criteria:

* One command runs a full PRD loop.
* Loop stops correctly on convergence.
* Loop escalates correctly on max rounds.
* All artefacts are preserved.

### Phase 2: GitHub Actions Orchestration

Purpose:

Move the same workflow into CI.

Tasks:

* Add `.github/workflows/prd-loop.yml`.
* Add `workflow_dispatch` inputs.
* Install and authenticate Copilot CLI in the workflow.
* Run the same round loop.
* Commit changes to a branch.
* Open or update a draft PR.
* Attach artefact summary.

Exit criteria:

* Workflow can be triggered manually.
* Workflow edits PRD on isolated branch.
* Workflow opens or updates PR.
* Workflow preserves review artefacts.

### Phase 3: Policy-Hardened Work Mode

Purpose:

Make the framework safer for work repositories.

Tasks:

* Disable non-approved MCP tools.
* Add explicit role-specific tool policies.
* Add branch protection assumptions.
* Add escalation instead of direct merge.
* Add organisation-specific Copilot instructions.
* Add secrets and permissions review.

Exit criteria:

* No direct default-branch edits.
* No unauthorised tools.
* No external AI APIs.
* All outputs are auditable.

### Phase 4: Optional MCP Integration

Purpose:

Extend context gathering safely.

Possible MCP tools:

* internal documentation search,
* issue tracker lookup,
* repository metadata,
* test runner wrapper,
* architecture decision record lookup.

Exit criteria:

* MCP tools are allowlisted.
* Tool access differs by role.
* Referee can report which tools influenced the decision.

## 18. Acceptance Criteria

### 18.1 Functional Acceptance Criteria

The framework is accepted when:

* A user can provide a PRD path and max round count.
* The system creates a run directory.
* The critic produces structured review output.
* The adjudicator accepts, modifies, rejects, or defers every critic comment.
* The editor modifies only the target PRD unless configured otherwise.
* The system captures a git diff for each round.
* The referee verifies each accepted or modified comment.
* The loop stops when convergence criteria are met.
* The loop escalates when max rounds or conflict conditions are hit.
* The final summary is created.

### 18.2 Safety Acceptance Criteria

The framework is accepted when:

* Review-only agents cannot edit files.
* Editor cannot edit unrelated files without explicit permission.
* The workflow never pushes directly to the default branch.
* The loop cannot run indefinitely.
* Invalid or missing artefacts cause retry or escalation.
* Every final change is traceable to an adjudicated comment.

### 18.3 Quality Acceptance Criteria

The framework is accepted when:

* The critic identifies meaningful issues rather than generic review fluff.
* The adjudicator rejects weak or pedantic comments.
* The editor makes surgical changes.
* The referee catches missing, partial, or over-applied edits.
* The final PRD is clearer and more implementable without becoming bloated.

## 19. Risks and Mitigations

### Risk: Agents collapse into agreement

Mitigation:

* Referee explicitly checks unresolved risks.
* Critic must provide evidence and risk if ignored.
* Adjudicator must justify rejection.
* Maximum one “looks good” style convergence summary is allowed only after diff-based verification.

### Risk: Endless pedantry

Mitigation:

* Max rounds.
* Severity threshold.
* Minor and nit comments may be left unresolved.
* Referee must consider marginal ROI.

### Risk: Editor applies rejected comments

Mitigation:

* Referee compares diff against adjudication decisions.
* Rejected comments are explicitly listed in the final summary.
* Over-applied changes cause iteration or escalation.

### Risk: PRD bloat

Mitigation:

* Adjudicator must define non-goals.
* Editor must prefer surgical edits.
* Referee checks for scope expansion.

### Risk: Workplace policy breach

Mitigation:

* Use Copilot-only execution.
* Avoid external AI APIs.
* Disable unapproved MCP servers.
* Keep artefacts repo-local.
* Require human review before merge.

### Risk: State hidden in chat

Mitigation:

* Every phase writes files.
* The orchestrator never depends on chat memory.
* Git diff is mandatory evidence.

## 20. Open Questions

* Should task PRDs be updated automatically when a parent PRD changes?
* Should the workflow support multiple PRDs in one run?
* Should JSON schema validation be added in v01 or v02?
* Should unresolved minor comments be written to a backlog file?
* Should the final summary be added as a PR comment automatically?
* Should the editor be allowed to create new task PRDs from a parent PRD?
* Should the framework distinguish between product PRDs, technical PRDs, and implementation task PRDs?

## 21. Recommended v01 Scope

Build the smallest useful version:

```text
Input:
  one PRD markdown file

Agents:
  critic
  adjudicator
  editor
  referee

Execution:
  local Copilot CLI or VS Code-proven prompts

Loop:
  max 3 rounds

Outputs:
  edited PRD
  review/adjudication/referee artefacts
  git diff
  final summary

No MCP in v01.
No code edits in v01.
No parent-child PRD cascade in v01.
No LangGraph.
No custom patch engine.
```

## 22. Success Definition

The project succeeds when a PRD can be automatically improved through a bounded adversarial review loop where:

* criticism is useful,
* weak criticism is filtered,
* accepted changes are applied,
* changes are verified,
* the loop converges or escalates,
* every decision is traceable,
* the system remains simple enough to use at work.
