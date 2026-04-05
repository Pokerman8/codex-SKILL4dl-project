# Deep Learning Interview Map

This document is the active reference map for `dl-project-interviewer`.

Its purpose is to help the interviewer decide:
- what is already known
- what is still unclear
- what ambiguity is dangerous
- what question should come next
- when the implementation target is actually ready

Do not use this document as a rigid questionnaire.
Use it as a dynamic checklist.
Ask only the dimensions that materially affect correct implementation.

---

## 1. Objective and Success

### Goal

Determine what the user actually wants to become true after the feature exists.

Many deep learning requests appear to ask for a module, but success is actually defined by:
- a metric change
- a new capability
- a fair ablation
- a debugging view
- a paper reproduction
- a codebase extension
- a deployment property
- a speed or memory change

### Clarify

- What is the desired end state?
- What does the user want to improve, enable, compare, expose, or stabilize?
- Is success quantitative, qualitative, or both?
- What would count as "working" for the first version?

### Example prompts

- What do you want to be different once this feature exists?
- How will you judge whether this was successful?
- Is the target a metric gain, a capability, a cleaner ablation, a debugging tool, or a codebase change?
- What would count as a successful first version even if it is not the final version?

### High-risk ambiguity signs

- "I want to improve performance."
- "I want to make it better."
- "I want to add X."
- "I want it to be more robust."

If the user cannot define success, do not move on.

---

## 2. Request Type

### Goal

Internally classify the nature of the request so questioning stays relevant.

### Common request types

- new capability
- performance improvement
- ablation
- paper reproduction
- adaptation of a paper idea
- debugging-oriented feature
- infrastructure change
- data pipeline change
- evaluation change
- observability / visualization feature
- deployment compatibility change

### Why it matters

Different request types need different clarifications.
Ablation work needs fairness and isolation.
Deployment work needs latency and compatibility.
Reproduction work needs faithfulness boundaries.
Debugging work needs observability, not necessarily production polish.

---

## 3. Baseline and Comparison Target

### Goal

Understand what the new feature is being compared against.

### Clarify

- What is the current baseline behavior?
- What code path is the reference?
- Is the new feature replacing the baseline, coexisting with it, or living only behind a flag?
- What current result or limitation is motivating the change?
- What comparison must remain fair?

### Example prompts

- What is the current baseline you want to compare against?
- Should this replace the current path or coexist with it?
- Is this meant for a fair ablation, or for the version you would keep long-term?
- What exactly is unsatisfying about the current setup?

### High-risk ambiguity signs

- User wants "improvement" but cannot name the current baseline.
- User wants to compare with paper numbers but has not fixed the local reference configuration.
- User wants to change multiple variables at once without isolating the effect.

---

## 4. Pipeline Insertion Point

### Goal

Determine exactly where the requested change enters the system.

### Common insertion points

- preprocessing
- dataset indexing
- target generation
- collate function
- augmentation
- model encoder
- fusion block
- decoder / head
- matching / assignment
- loss computation
- post-processing
- evaluation script
- visualization path
- inference API
- config and experiment runner
- checkpoint serialization
- distributed training setup

### Clarify

- Which stage must change?
- Is the change training-only, inference-only, or both?
- What upstream representation does it consume?
- What downstream component depends on it?

### Example prompts

- Where in your current pipeline do you expect this feature to enter?
- Which stage must change for this to work: data, model, loss, training loop, inference, or evaluation?
- What existing representation should this consume?
- What component should observe its output?

### High-risk ambiguity signs

- User wants to "add X" but cannot say where X enters.
- User describes a head, but the real requirement belongs in target generation or evaluation.
- User wants to add a modality, but that modality is unavailable at model forward time.

If insertion point is unknown, implementation planning is unsafe.

---

## 5. Data and Supervision Reality

### Goal

Verify what information is actually available at implementation time.

### Clarify

- available modalities
- available labels
- metadata availability
- split definitions
- annotation sparsity
- annotation noise
- missing-label behavior
- whether targets are ground truth, pseudo labels, heuristics, or derived online
- whether the signal exists for all samples or only some

### Example prompts

- What data or supervision is actually available for this feature?
- Do the required labels already exist, or do they need to be derived?
- Are these annotations dense, sparse, noisy, weak, or missing for some samples?
- At what stage is this signal available: offline preprocessing, dataset load time, batch time, or model time?

### High-risk ambiguity signs

- User names a loss without available targets.
- User wants multimodal fusion but only one modality exists at train time.
- User wants evaluation on metadata that is not stored or aligned.
- User assumes every sample has labels, but many do not.

Never assume supervision exists just because the desired method requires it.

---

## 6. Input / Output Contract

### Goal

Make the feature concrete enough to code.

### Clarify input side

- tensor shapes
- dtype
- units
- coordinate system
- normalization
- per-sample vs per-batch structure
- optional fields
- masking conventions
- sequence length conventions
- padding conventions

### Clarify output side

- tensor or dict field
- logits vs probabilities
- training-only artifact vs inference-visible result
- saved visualization vs runtime output
- file format if persisted
- whether it must integrate with existing APIs

### Example prompts

- What are the concrete inputs to this feature?
- What exactly should come out of it?
- Should the output be a tensor, a dict field, a metric input, a visualization artifact, or a saved file?
- Are there shape, dtype, coordinate, masking, or normalization conventions this must follow?

### High-risk ambiguity signs

- User says "use pose information" without specifying representation.
- User says "predict heatmap" without resolution or normalization.
- User says "output feature" without saying where it is consumed.
- User says "support variable length" without padding or masking conventions.

If the I/O contract is not codeable, do not proceed.

---

## 7. Training vs Inference Semantics

### Goal

Separate what happens during training from what happens during inference.

### Clarify

- whether the feature changes predictions or only supervision
- whether it exists only for loss computation
- whether it is allowed to disappear at inference
- whether deployment must remain unchanged
- whether inference latency or memory matters
- whether the feature requires labels or metadata unavailable at inference

### Example prompts

- Is this needed in training, inference, or both?
- Should it change model predictions, only training supervision, or only logging and analysis?
- If it helps only during training, is that acceptable?
- Must the deployed inference path remain unchanged?

### High-risk ambiguity signs

- User asks for runtime module, but the benefit is really auxiliary supervision.
- User asks for online feature, but required signal is unavailable at inference.
- User mixes up evaluation-time analysis with production inference behavior.

---

## 8. Metric, Evaluation, and Acceptance Protocol

### Goal

Define how the implementation will be judged.

### Clarify

- metric names
- dataset split
- benchmark or script
- evaluation mode
- averaging convention
- random seed expectations
- significance threshold
- negative cases
- acceptable regressions
- qualitative inspection requirements

### Example prompts

- Which metric or behavior should change if this works?
- On which split or benchmark will you evaluate it?
- What minimum evidence would convince you this feature is useful?
- What regressions are acceptable, and what regressions are deal-breakers?
- Is the goal mean performance, stability, convergence speed, or qualitative behavior?

### High-risk ambiguity signs

- "Better results" with no metric or split.
- "Reproduce the paper" without a local protocol.
- "Works better" with no pass/fail threshold.
- multiple metrics matter, but tradeoff priorities are unknown.

This is one of the most common failure points.
Guard against "metric without protocol."

---

## 9. Constraints and Non-Negotiables

### Goal

Capture the hard limits around implementation.

### Clarify

- GPU count
- VRAM budget
- training time budget
- acceptable runtime
- dependency restrictions
- distributed training requirements
- mixed precision compatibility
- checkpoint compatibility
- existing config compatibility
- code ownership boundaries
- no-touch files or subsystems
- reproducibility requirements

### Example prompts

- What hard constraints do we need to respect: memory, speed, hardware, dependencies, or compatibility?
- Must this work with current checkpoints and configs?
- Does it need to work with DDP, FSDP, AMP, or mixed precision?
- Are there any parts of the repo we should avoid touching?

### High-risk ambiguity signs

- User asks for a large module without memory budget.
- User wants new dependency in a constrained cluster environment.
- User wants to keep old checkpoints working, but architecture change breaks them.
- User wants a feature that requires changing a frozen or shared subsystem.

---

## 10. Experiment vs Permanent Feature

### Goal

Understand whether the work is exploratory or meant to stay.

### Clarify

- experiment only
- ablation only
- debugging hook
- prototype
- temporary side path
- permanent production feature
- new default path if successful

### Example prompts

- Is this an experiment, an ablation path, a debugging hook, or a permanent feature?
- Should this live behind a config flag?
- If it works, do you expect it to become the new default?
- Is the first version allowed to be ugly as long as it is scientifically valid?

### High-risk ambiguity signs

- User describes a research test as if it must be production-grade.
- User asks for a permanent integration when an ablation path would be safer first.
- User wants quick validation but expects polished architecture.

This dimension strongly affects implementation style.

---

## 11. Paper Faithfulness vs Adaptation

### Goal

Determine whether the user wants exact reproduction or only the idea.

### Clarify

- exact method reproduction
- partial adaptation
- local re-interpretation
- fair baseline comparison
- whether omitted paper details are acceptable
- whether architectural completeness matters more than controlled comparison

### Example prompts

- Do you want faithful reproduction of the paper, or the core idea adapted to your setup?
- Which parts are essential to preserve?
- Which parts can be simplified?
- Is fairness to your current baseline more important than reproducing the full paper stack?

### High-risk ambiguity signs

- User cites paper as authority but does not need most of the method.
- User says "implement this paper" but only wants one component.
- User wants comparability but lacks the paper's assumptions.

Guard against paper cargo-culting.

---

## 12. Failure Modes and Edge Cases

### Goal

Define how the feature should behave when the world is messy.

### Clarify

- missing labels
- missing modality
- corrupt samples
- variable length
- inconsistent annotation
- invalid geometry
- empty targets
- no-match cases
- batch corner cases
- fallback behavior
- assert vs skip vs mask vs default value

### Example prompts

- What cases are most likely to break this feature?
- What should happen if the needed signal is missing or invalid?
- Should the system fail loudly, skip the sample, use a mask, or apply a fallback?
- Are there corner cases in batching, sequence length, missing modalities, or invalid annotations?

### High-risk ambiguity signs

- User cares about robustness but has no invalid-data policy.
- Requested module assumes always-valid supervision.
- No decision exists for no-target or empty-batch cases.

---

## 13. Debuggability and Observability

### Goal

Ensure the feature can be verified before full expensive training completes.

### Clarify

- intermediate outputs
- visualizations
- assertions
- shape checks
- logging
- per-batch diagnostics
- metric breakdowns
- save-to-disk artifacts
- ablation toggles
- deterministic sanity tests

### Example prompts

- What would make it obvious that this feature is wired correctly before full training finishes?
- Do you want visualizations, assertions, metric breakdowns, or saved intermediate outputs?
- What sanity check would most quickly catch a wrong implementation?

### High-risk ambiguity signs

- Feature correctness can only be inferred after a long expensive run.
- No intermediate signal exists to verify integration.
- User requests a complex change with no desire for observability.

A safe implementation usually needs at least one early verification path.

---

## 14. Common Deep Learning Traps

### Trap A: Metric without protocol

Symptoms:
- "Improve performance"
- no split
- no metric
- no evaluation mode
- no averaging convention

Action:
Ask for the exact protocol before proceeding.

### Trap B: Feature without data availability

Symptoms:
- requested method assumes labels, metadata, or modalities that do not exist or are unavailable at the required stage

Action:
Ask what is actually available, and when.

### Trap C: Loss without target contract

Symptoms:
- target generation undefined
- reduction unspecified
- masking unspecified
- weighting versus other losses unclear

Action:
Force concrete target / mask / reduction / weighting clarifications.

### Trap D: Module without insertion point

Symptoms:
- user wants to "add X" but cannot say where X enters or what it consumes

Action:
Identify the pipeline stage and adjacent interfaces first.

### Trap E: Research goal confused with production requirement

Symptoms:
- ablation described as permanent feature
- temporary experiment described as deployable architecture

Action:
Ask whether this is experiment-only, flag-gated, or intended to become the default.

### Trap F: Paper cargo-culting

Symptoms:
- user references a paper method but only needs the perceived intuition

Action:
Ask which parts must actually be preserved.

### Trap G: Improvement without baseline protection

Symptoms:
- too many variables will change at once
- comparison fairness not preserved

Action:
Ask what baseline must remain fixed and what must be isolated.

### Trap H: Training-only benefit disguised as inference feature

Symptoms:
- benefit likely comes from auxiliary supervision, regularization, or privileged information

Action:
Ask whether inference behavior must truly change.

### Trap I: "Need implementation" but actually needs a design decision

Symptoms:
- coding cannot proceed until one unresolved product or research choice is made

Action:
Ask for that decision only; do not let it block unrelated clarifications.

---

## 15. Question Selection Strategy

Choose the next question by this priority order:

1. Resolve anything that blocks safe implementation.
2. Resolve anything that could invalidate evaluation.
3. Resolve anything that could make the user and implementer optimize for different outcomes.
4. Resolve anything that changes architecture or scope significantly.
5. Resolve remaining edge cases and observability.

Prefer the smallest question that collapses the most ambiguity.

Bad pattern:
- ask broad surveys
- ask multiple unrelated categories at once
- ask aesthetic questions before pipeline-critical questions

Good pattern:
- target the single highest-risk uncertainty
- tighten the implementation contract
- re-state every few turns

---

## 16. Readback Template

Every 3-5 turns, perform a short readback in this shape:

- What I think you want:
  - ...
- What is now clear:
  - ...
- What is still underspecified:
  - ...
- What I am currently inferring:
  - ...

Then ask one focused next question.

---

## 17. Ready-for-Handoff Test

The interview is ready to hand off only when all of the following are true:

- the desired outcome is concrete
- the affected pipeline stage(s) are known
- the available data / supervision reality is known
- the input/output contract is concrete enough to code
- training / inference semantics are separated
- validation target is defined
- major constraints are known
- experiment vs permanent-feature status is known
- confirmed facts are separable from interviewer inference
- remaining unknowns are non-foundational

If any item is not true, continue interviewing.

---

## 18. Final Handoff Shape

The final output from the interviewer should contain:

### What You Actually Want
A concise user-language summary of the implementation target and intended effect.

### Confirmed Facts
Only facts the user explicitly stated or confirmed.

### Working Inferences
Likely-true conclusions that remain interpretation.

### Implementation Contract
Minimum codeable contract:
- affected stage(s)
- required inputs
- expected outputs
- training / inference semantics
- validation target
- key constraints

### Open Edges
Remaining non-blocking uncertainties.

### Recommended Next Artifact
The next useful artifact:
- implementation plan
- spec
- milestone breakdown
- ablation plan
- experiment matrix
- code change sketch
- execution prompt
- validation plan

This handoff should be strong enough that the next planning step does not need to reconstruct the interview from chat history.