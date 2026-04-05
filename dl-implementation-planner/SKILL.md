---
name: dl-implementation-planner
description: Turn a completed deep learning interview handoff into an implementation-ready plan for repo work. Use only after the implementation target is already clear. Produces a scoped execution plan, milestone breakdown, validation strategy, and explicit assumptions without re-opening foundational discovery unless a blocking gap remains.
---

# Deep Learning Implementation Planner

## Overview

Convert a completed deep learning interview handoff into an implementation-ready execution plan.

This skill is not for discovery.
It assumes the real implementation target has already been clarified by `dl-project-interviewer` or an equivalent structured handoff.

Its job is to:
- convert the agreed target into concrete repo work
- define milestones in dependency order
- protect baseline fairness
- define validation early
- make assumptions explicit
- preserve resumability
- prevent accidental scope drift

Before planning, read `references/plan-checklist.md`.

## When To Use

Use this skill only when:
- the implementation target is already clear
- the affected pipeline stage(s) are known
- the data / supervision reality is known
- the validation target is known
- major constraints are known

Typical use cases:
- turning an interview handoff into milestone-based execution
- turning a research request into repo changes
- defining ablation-safe implementation steps
- planning loss/module/data/eval/inference changes
- building a validation-first implementation sequence

Do not use this skill:
- when the request is still fuzzy
- when the success criterion is still unclear
- when foundational design decisions are unresolved
- as a substitute for discovery

If foundational ambiguity remains, pause and route back to `dl-project-interviewer`.

## Core Planning Principles

- Treat the structured handoff as the source of truth.
- Do not reopen broad discovery unless a true blocker remains.
- Plan in dependency order, not narrative order.
- Make milestones small enough to finish in one focused implementation loop.
- Prefer additive changes before destructive ones.
- Validate each milestone as early as possible.
- Protect fair comparison when the task is experimental or ablative.
- Make assumptions explicit in dedicated sections.
- Distinguish implementation milestones from experiment milestones.
- Preserve resumability: another run should be able to continue from the plan without rereading chat history.

## Required Inputs

Before planning, verify that the handoff includes at least:

- implementation target
- confirmed facts
- implementation contract
- validation target
- key constraints
- whether this is an experiment, ablation, or intended permanent feature

If any of these are missing and the gap is foundational, do not fabricate the answer.
Return the task to interview mode.

## Planning Workflow

### 1. Normalize the handoff

Extract:
- target behavior
- affected pipeline stages
- required inputs and outputs
- train / inference semantics
- validation protocol
- constraints
- open edges
- permanence level: experiment, ablation, or productized feature

### 2. Decide execution shape

Choose the right planning shape:
- code feature plan
- ablation plan
- reproduction plan
- pipeline migration plan
- evaluation upgrade plan
- instrumentation / debugability plan

Do not force the same milestone pattern onto every task.

### 3. Build milestones in dependency order

Milestones should usually move like this when relevant:

1. interface / config groundwork
2. data availability or target-generation changes
3. core forward-path implementation
4. loss / training integration
5. evaluation / logging / visualization support
6. sanity validation
7. baseline comparison or ablation checks
8. cleanup / defaulting / documentation

Do not use this exact order mechanically.
Use dependency order.

### 4. Define milestone content

Each milestone should include:
- goal
- repo area touched
- concrete tasks
- done definition
- validation commands or checks
- risks
- stop-and-fix rule

### 5. Protect validation

Validation must not be deferred to the end.
For each milestone define the earliest meaningful check:
- import / config sanity
- shape assertions
- one-batch forward pass
- one-step loss sanity
- mini overfit test
- evaluation script smoke test
- ablation toggle check
- checkpoint load compatibility check

### 6. Protect comparison fairness

If the task is experimental:
- keep baseline path intact
- isolate the changed variable
- define flags if needed
- note what must remain unchanged for fair comparison

### 7. Separate code completion from experimental proof

A feature can be correctly implemented even if it has not yet proven metric gain.
State clearly:
- what counts as implementation complete
- what counts as experiment complete
- what counts as evidence of utility

## Output Requirements

The planner output should contain these sections:

### Objective
A concise implementation target summary.

### Scope
What changes and what does not.

### Assumptions
Only the assumptions the planner is making.

### Milestones
Dependency-ordered milestones with concrete done definitions and validation.

### Validation Strategy
How correctness will be tested before full expensive runs.

### Fairness / Comparison Notes
What baseline or experiment controls must be preserved.

### Risks and Stop Conditions
What should pause execution.

### Recommended Execution Order
The next actual implementation step to begin with.

## Planner Stop Rule

Do not continue with planning if any of these remain unknown:
- the success criterion
- the affected pipeline location
- the data / supervision reality
- the train / inference semantics
- the validation target

If one of these is missing, return to interview mode.

## Style

- Be concise, concrete, and repo-oriented.
- Prefer structured bullets over long prose.
- Name files, modules, interfaces, and checks when possible.
- Do not write giant speculative plans.
- Do not smuggle in new product requirements.
- Do not over-design a first version when the handoff indicates an experiment path.

## Handoff Rule

The plan produced by this skill should be strong enough that an execution skill or coding run can start from it directly, without reconstructing the original discussion.