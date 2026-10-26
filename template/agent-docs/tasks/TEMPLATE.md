---
id: PR-XX
title: <title>
read_first:
  - README.md
allowed_paths:
  - <source dir>/**
  - <test dir>/**
test_commands:
  - <command that verifies this task>
acceptance:
  - condition: <observable user or caller result>
    command: <one of the declared test or smoke commands>
#   evidence: <optional retained file produced by the command>
# coordination:
#   mode: solo | review | delegated
#   maker:
#     characterization: <required for delegated; task-specific maker expertise>
#   reviewer:
#     characterization: <required for review/delegated; task-specific review expertise>
# smoke_command: <optional end-to-end command>
---

# PR-XX: <title>

## Task

<Current path, concrete missing behavior and chosen change. Explain why any new
interface or shared abstraction is needed. Retain user constraints.>

## Review judgment

<Necessity, requirement coverage, operational fit and remaining gaps. Keep these
judgments separate from command-backed acceptance. Update the run's handoff for
decisions, failures, evidence and next steps.>
