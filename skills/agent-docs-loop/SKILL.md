---
name: agent-docs-loop
description: Implement or resume work with Agent Core. Use for an Agent Core workflow request or agent-docs task; choose direct work for routine changes and prepared runs when durable verification is useful.
---

# Agent-Docs Loop

The coordinator owns design, authorization and completion. The runner executes
declared checks and binds evidence to a task and source snapshot.

## Choose the amount of workflow

For a narrow change with clear scope and an obvious check, work directly in the
owning checkout or a suitable worktree. Use relevant project checks and a concise
handoff; no task/run artifacts or extra agents are required. An explicit request
for a prepared run still takes precedence.

Use a prepared run when risk, multiple components or durable resumption justify
its evidence trail. Default to solo. Choose review when independent judgment
adds value, and delegated only when separate implementation ownership helps.
Respect the host's delegation policy. Do not invent work, tests or helpers merely
to fill runner fields. Assessment and explanation requests remain read-only.

## Establish the change

Read applicable instructions, local changes, relevant callers and existing checks.
Trace today's path and briefly state the concrete missing behavior and chosen
change. Justify new interfaces or shared machinery against the existing
alternative and actual consumers. For direct work, this can stay in the task
conversation; for a managed run, use the existing Task section.

For consequential changes, trace one realistic operation across affected
components, including relevant identity, permissions, state and failure handling.
Resolve facts from source or available tools. Ask only for unavailable meaning,
scope or authority; a clear authorized request needs no routine approval gate.

Use CODING.md and TESTING.md in the Agent Core checkout for implementation and
evidence choices. Consult the relevant [playbook](references/playbooks.md) only
when its specialized guidance is useful.

## Prepared runs

Locate the Agent Core checkout through known context or installed
`references/installation.json`. With its configured Python environment:

    uv --project <agent-core> run python <agent-core>/loop/run_task.py --repo-root <repo> --resume

Use an existing compatible environment if uv is unavailable; do not silently use
an interpreter missing the declared dependencies. README.md in that checkout
documents CLI and schema details.

A repository-only invocation recovers context. Explicit new work takes precedence
over unrelated unfinished runs. For `resume`, read the task, prompt, handoff and
verification and check freshness. For `completed_context`, reuse valid evidence.
For `intake_required`, establish the requested work. Surface warnings; legacy or
skipped records cannot establish current completion.

Create a task with allowed paths, relevant commands and observable acceptance
conditions using `--new-task`. Replace its Task placeholder before `--prepare-run`.
Map each acceptance condition to a command that observes it. Keep necessity,
simplicity and requirement coverage in task/review prose; an unrelated passing
command cannot establish those judgments. Create a project-native verifier only
for a consequential runtime gap; see [verification profiles](references/verification-profiles.md).

Retain user constraints and decisions in the task. Intentional contract changes
need a new prepared run; preserve earlier evidence as history. Do not discard user
steering on resume.

## Implement, review and verify

Work in verifiable units, using a failing regression before a fix when practical.
Keep shared source writes under one owner. Simplify the full final diff, challenge
each new interface and abstraction, and walk the actual operation across its
boundaries. Direct coordinator inspection is sufficient in solo mode.

In review/delegated mode, give the independent reviewer the full final delta,
problem, existing alternative and behavior evidence. Ask whether the machinery
is necessary, whether it fits the operational workflow, and what the checks
actually prove. Record findings and `Verdict: approve` only when satisfied in
`subagents/reviewer.md`; delegated mode also requires `subagents/maker.md`.
Seal using `--record-review --run-dir <run>`. The seal proves freshness, not
reviewer independence or design quality.

Run `--verify-only --run-dir <run>` for final declared checks. Avoid duplicating a
full suite immediately beforehand. Read command outcomes and gates, including
skips and limitations. Report passing status as declared checks passing;
requirement coverage and operational fit still need reasoned assessment.
Changed source, task or reviewer artifacts invalidate affected evidence.

## Handoff

Inspect the complete final diff and check description claims against it. Lead PR
text with the actual problem and resulting behavior, and inspect the rendered
description when available. Follow the user's existing Git and messaging policy.

For resumable work, update the existing handoff with decisions, failures, evidence,
next steps and owned resources. Validate live handles before resuming a service;
a timeout or interruption is incomplete execution. Preserve authorization and
the requested outcome when changing hypotheses.

Report the result, checks actually run, review judgments and remaining gaps.
Capture reusable lessons in the strongest practical place: a test, type, helper
or existing domain doc. Do not add global rules or new skill files for every
task-specific correction.
