## Deep Learning Change Workflow

For any non-trivial deep learning project change, use this workflow:

1. First use `dl-project-interviewer` to clarify the real implementation target.
2. Do not start planning or coding until the interview handoff is strong enough to define:
   - objective
   - affected pipeline stage
   - data / supervision reality
   - input / output contract
   - training / inference semantics
   - validation target
   - key constraints
3. Then use `dl-implementation-planner` to turn the handoff into dependency-ordered milestones and validation steps.
4. Only after those two steps should execution begin.

If foundational ambiguity remains, continue interviewing instead of planning or coding.