# Coding Principles

## Necessity and implementation shape

Trace the current caller path before changing it. State the concrete missing
behavior and why the existing interface cannot provide it. For a bug, explain
the responsible mechanism; a shorter patch that only hides the symptom is not a
sound simplification.

Prefer the existing owner, contract and helpers. A new flag, config, abstraction
or shared package needs a concrete caller benefit. Extract shared behavior with
its actual consumers; possible future reuse alone is insufficient. Preserve
public compatibility required by the product and avoid scaffolding whose only
purpose is a task or PR boundary.

For consequential changes, trace one realistic operation across the affected
components, including relevant permissions, state changes, concurrency and
failure handling. Compare alternatives where a boundary is uncertain. Routine
changes can keep the established shape without a design exercise.

Before review, remove speculative generality, duplicate interfaces and dead code.
Do not narrow the user's required behavior to make the diff look simpler.
Review necessity and operational fit separately from whether tests pass.

## Types and boundaries

Declare argument and return types on new or changed functions. Use the known
domain shape rather than bare containers, stringly typed states or untyped
escape hatches. Parse external data at I/O boundaries, narrow opaque third-party
values locally, and pass typed structures inward.

Production names, errors and constants describe the domain, not the task or PR
that introduced them. Repository conventions own file placement, entry points,
imports and test layout; read the guidance relevant to the changed paths.
