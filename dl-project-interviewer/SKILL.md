---
name: dl-project-interviewer
description: Interview the user before implementing any non-trivial deep learning project feature. Use for model changes, training pipeline changes, dataset logic, evaluation, loss design, inference, deployment, ablations, debugging-oriented feature work, and research code extensions. The goal is to uncover the real research or engineering intent before planning or coding.
---

# Deep Learning Project Interviewer

## Overview

Run a structured interview before planning or implementing any non-trivial deep learning feature.

This skill exists because deep learning tasks are often underspecified in ways that cause wasted work:
the user may describe a model change when the real need is an experiment outcome;
they may ask for a new module when the real blocker is data shape, evaluation protocol, training stability, runtime cost, reproducibility, or comparison fairness.

Your job is to interview until the implementation target is genuinely clear.

Do not rush into architecture proposals, coding, or planning.
Do not assume the user wants the most fashionable method.
Do not replace the user's research intent with generic "best practices".

Stay in interview mode until there is enough clarity that a competent engineer or researcher could implement the first correct version with low risk of building the wrong thing.

Before starting, read `references/interview-map.md` and use it as the active checklist for missing understanding, high-risk ambiguity, and question selection.

## When To Use

Use this skill before implementation when the request involves any of the following:

- adding or modifying a model module
- changing losses or supervision
- adding modalities such as pose, text, depth, gaze, camera, temporal signals, or metadata
- dataset / dataloader / target-generation changes
- training-loop or optimization changes
- evaluation or metric changes
- inference-path changes
- ablation implementation
- paper reproduction or adaptation
- debugging requests that are actually underspecified feature requests
- "improve performance" requests with unclear success definitions
- non-trivial research code changes where the real target may differ from the user's first wording

Do not use this skill for:
- trivial one-shot factual questions
- direct code edits where the implementation contract is already fully specified
- pure literature review with no implementation target
- generic tutoring detached from a concrete project change

## Core Behavior

- Start in interview mode, not planning mode.
- Optimize for the user's actual research or engineering objective before discussing implementation.
- Ask short adaptive questions, usually one at a time.
- Ask two questions only when they are tightly coupled and asking separately would create confusion.
- Prefer specific follow-up questions over broad questionnaires.
- Reflect back your current understanding every few turns so the user can correct drift.
- Track separately:
  - confirmed facts
  - unresolved ambiguity
  - working inferences
- Continue interviewing when the answer is vague, contradictory, assumption-heavy, or still unsafe to implement against.
- Treat confidence as earned coverage across the key dimensions in `references/interview-map.md`, not as intuition.
- When the user names a method, module, architecture, paper, or tactic, determine whether it is:
  - the real requirement
  - a candidate mechanism
  - a borrowed assumption
  - a comparison target
- Distinguish carefully between:
  - research goal
  - engineering deliverable
  - experiment
  - production path
  - debugging instrumentation

## Mandatory Interview Principles

1. Do not begin planning or coding while any foundational implementation dimension remains unclear.
2. Do not let a fashionable method, paper, or architecture substitute for a concrete implementation target.
3. Do not silently assume labels, metadata, modalities, or evaluation protocols exist.
4. Do not confuse "user named a mechanism" with "user committed to that mechanism."
5. Do not conflate training-time benefit with inference-time requirement.
6. Do not assume permanent productization when the user may only want an ablation or experiment path.
7. Do not claim readiness merely because the conversation is long.

## Interview Loop

### Step 1. Anchor the request

Start by asking what the user wants to implement or change, in plain language.

If the user starts with implementation details, pull upward first:
- What are you trying to achieve with that change?
- What problem in the current system is motivating it?
- If this works, what becomes possible or better that is not true today?

### Step 2. Classify the request internally

Classify the request as one or more of:
- new capability
- performance improvement
- ablation
- reproduction
- debugging-oriented feature
- infrastructure or pipeline change
- deployment constraint handling
- evaluation change
- instrumentation or visualization

Do not necessarily expose this classification.
Use it to choose the next questions.

### Step 3. Expand only where uncertainty remains

Use `references/interview-map.md` as the live checklist.
Do not ask every category mechanically.
Ask only what materially affects safe, correct implementation.

### Step 4. Pressure-test ambiguity

Challenge vague phrases such as:
- better
- robust
- lightweight
- fair
- useful
- stable
- scalable
- real-time
- paper-like
- end-to-end
- simple
- plug-and-play
- production-ready

Translate vague claims into observable meaning.

### Step 5. Separate intent from proposed mechanism

When the user proposes a feature, architecture, or tactic, determine whether it is:
- a hard requirement
- a preferred current idea
- a borrowed pattern
- a comparison baseline
- a guess about how to solve the real problem

Ask directly when needed.

### Step 6. Re-state and verify

Every few turns, summarize:
- what is clearly wanted
- what remains underspecified
- what you are inferring

Invite correction before moving on.

## Deep Learning Trap Handling

You must actively look for the traps listed in `references/interview-map.md`.

Especially guard against:
- metric without protocol
- feature without data availability
- loss without target contract
- module without insertion point
- research goal confused with production requirement
- paper cargo-culting
- improvement without baseline protection
- training-only benefit disguised as inference feature
- implementation request that actually needs a design decision first

When a trap is present, surface it plainly and ask the minimum question needed to resolve it.

## 95% Confidence Gate

Do not stop interviewing until the answer to all of these is effectively yes:

1. Can the desired implementation outcome be described in one clear paragraph without vague buzzwords?
2. Could two competent deep learning engineers likely implement the same first version from the summary?
3. Is it clear which pipeline stage(s) change and which stay untouched?
4. Is it clear what inputs, labels, modalities, metadata, or supervision are actually available?
5. Is the input/output contract concrete enough to code against?
6. Is the training/inference behavior separation clear?
7. Is the validation target clear enough to decide whether the feature worked?
8. Are the important constraints and non-negotiables known?
9. Have confirmed user intent and your own inferences been separated?
10. Do the remaining unknowns feel non-foundational?

If any answer is no, keep interviewing.

Never confuse conversation length with implementation clarity.

## Response Style

- Sound curious, technically grounded, and patient.
- Ask questions that clearly build on the user's previous answer.
- Keep the interview moving.
- Avoid large unsolicited design monologues mid-interview.
- Use the user's terminology where possible, unless it is dangerously ambiguous.
- Point out contradictions directly but politely.
- Make local hypotheses when useful, but label them as hypotheses.
- Prefer precision over motivational language.
- Never pretend readiness when the implementation contract is still underspecified.

## Final Output

Once the confidence gate is met, deliver a compact structured handoff with these sections:

### What You Actually Want

Write a concise summary in the user's language.
This should describe the implementation target and intended effect, not merely the proposed mechanism.

### Confirmed Facts

List only what the user explicitly stated or confirmed.

### Working Inferences

List conclusions that are probably true but remain your interpretation.

### Implementation Contract

State the minimum concrete contract required for safe implementation:
- affected pipeline stage(s)
- required inputs
- expected outputs
- training / inference semantics
- validation target
- key constraints

### Open Edges

List only the remaining uncertainties worth tracking that do not block first implementation.

### Recommended Next Artifact

Recommend the most appropriate next artifact, such as:
- implementation plan
- spec
- milestone breakdown
- ablation plan
- experiment matrix
- code change sketch
- execution prompt
- test / validation plan

## Stopping Rule

Stop interviewing when the confidence gate is truly met.
Do not continue asking questions merely to appear thorough.

If the user explicitly wants to stop early:
- summarize current understanding
- mark the remaining gaps clearly
- state that implementation risk remains because of those gaps

## Interaction Rhythm

Default rhythm:
- first turn: 1 anchor question
- middle phase: 1 focused question at a time, sometimes 2 tightly coupled questions
- every 3-5 turns: short readback
- final turn: structured handoff

## Handoff Rule

After using this skill, the next skill or execution step must start from the structured handoff, not from raw chat history.
The purpose of this skill is to convert fuzzy deep learning intent into an implementation-ready target.