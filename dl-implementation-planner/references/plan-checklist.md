# Deep Learning Planning Checklist

This file supports `dl-implementation-planner`.

Use it to verify that the implementation plan is concrete, dependency-ordered, and safe to execute.

---

## 1. Preconditions

Before planning, confirm the handoff provides:

- implementation target
- confirmed facts
- implementation contract
- validation target
- key constraints
- experiment vs permanent-feature status

If any of these are missing and the gap is foundational, route back to interview mode.

---

## 2. Scope Check

The plan must clearly state:

- what changes
- what stays unchanged
- whether the change affects:
  - data
  - model
  - loss
  - train loop
  - inference
  - evaluation
  - logging / visualization
  - configs
  - checkpoints

Scope creep warning signs:
- multiple independent research ideas bundled together
- baseline path not preserved
- deployment and experimentation mixed together
- evaluation changes mixed with model changes without isolation

---

## 3. Milestone Quality Check

Every milestone should be:

- dependency-ordered
- small enough for one focused implementation loop
- testable
- concrete
- resumable

Bad milestone examples:
- "Investigate more"
- "Implement the whole method"
- "Improve model performance"

Good milestone examples:
- add config flag and interface plumbing for optional pose-conditioned branch
- expose pose tensor in dataset batch dict with masking and shape assertions
- integrate auxiliary loss with target generation and one-batch sanity check
- add eval-time switch preserving baseline path

---

## 4. Validation-First Check

Every milestone should define the earliest meaningful validation.

Prefer:
- import sanity
- config parse
- one-batch dataloader check
- shape / dtype assertions
- one forward pass
- one backward pass
- one-step loss sanity
- smoke evaluation
- visualization sanity
- checkpoint load test

Do not defer all validation to a full training run.

Full training is expensive and too late to catch wiring mistakes.

---

## 5. Baseline Protection Check

If the task involves experiments or ablations, confirm:

- current baseline path remains runnable
- changed variable is isolated as much as possible
- config flags or switches are planned where needed
- baseline-compatible evaluation is preserved
- comparison protocol is noted

Warning signs:
- multiple silent defaults change at once
- old path becomes inaccessible
- evaluation script changes together with model behavior without control

---

## 6. Data / Supervision Check

If the plan includes new losses, modalities, or targets, verify that the plan names:

- source of supervision
- target-generation location
- masking rules
- missing-data behavior
- shape and normalization conventions
- split coverage assumptions

If these are absent, the plan is too vague.

---

## 7. Train / Inference Separation Check

The plan must state:

- which parts are train-only
- which parts affect inference
- whether privileged information is train-only
- whether runtime latency or memory is affected
- whether deployed inference path must remain unchanged

---

## 8. Experiment vs Implementation Completion Check

The plan should separate:

- implementation complete
- sanity validated
- experiment run
- experiment judged useful

Do not define "done" only as "metric improved."
A feature can be correctly implemented before it proves benefit.

---

## 9. Constraint Check

Confirm the plan accounts for relevant hard constraints:

- GPU / VRAM
- training time
- dependency limits
- mixed precision
- DDP / FSDP
- checkpoint compatibility
- config compatibility
- cluster or environment limitations

If constraints materially affect design, they must appear in the milestones or risk section.

---

## 10. Execution Readiness Check

A plan is ready only if:

- the first milestone can be started immediately
- the first milestone has a concrete done definition
- the first milestone has at least one validation check
- stop conditions are named
- assumptions are explicit
- another run could resume from the plan alone

If not, tighten the plan before handing off to execution.