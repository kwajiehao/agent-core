# Verification

Use the consuming repository's commands and environment. Choose checks by the
changed behavior and risk. A routine documentation or config edit does not need
a new test or verification helper solely to complete a workflow.

## Behavior evidence

Exercise the actual implementation and derive expected results independently
from the requirement, a known fixture or a trusted reference. Identify a plausible
defect each new test would catch. For a bug, demonstrate the original failure and
correction when practical; a test that also passes the defective implementation
does not establish the fix.

Mocks may isolate dependencies, but must not replace the behavior being claimed.
Observe promised output and durable effects through the real caller boundary
where feasible. Name boundaries that a substitute omits. Reuse existing fixtures
when suitable, keep generated data disposable, and retain useful failure output.

Add a smoke or integration check when unit tests leave a consequential gap.
Existing project drivers come first. If a new helper is warranted, consult
[verification profiles](skills/agent-docs-loop/references/verification-profiles.md).
Setup failure is incomplete verification, not a successful skip.

## Prepared runs

Map each observable acceptance condition to the declared test or smoke command
that checks it. A compile/type check supports a build/type claim, not runtime
behavior or design quality. Keep necessity, simplicity and requirement coverage
in the task/review prose; do not attach them to an unrelated green command.

The runner executes final declared checks once. Earlier focused tests support
development; rerun broad checks only after changes or unresolved evidence warrant
it. Keep generated output in owned or documented ignored locations so checks do
not mutate the source being verified.

Verification status covers command outcomes, scope and artifact checks. It does
not establish that the task chose the right requirements or that a reviewer was
independent. Report those judgments and any unexecuted operational checks
separately. Source/task changes invalidate affected evidence.

## Workflow changes

For substantial workflow changes, use realistic requests in isolated fixtures.
Inspect actual actions and artifacts, including cases needing no runner or new
implementation. Existing runner tests validate mechanics, not agent judgment.
Use matched behavioral trials before claiming efficiency or quality gains; the
sibling agent-skills evaluation tooling is optional.

Never retain secrets in fixtures or run artifacts, or commit copyrighted material
solely for a test. Preserve pre-existing outputs and clean up only owned resources.
