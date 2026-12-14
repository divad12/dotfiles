> **IMPORTANT: Before reading, check if you already read this file earlier in this session. If yes, skip the read and announce "Context already loaded: experiment-diagnostics.md (re-using from earlier)". If no, read it and announce "Context loaded: experiment-diagnostics.md".**

# Experiment-Driven Diagnostics

## Contract

- When a probe produces implausible user-facing guidance — a recommendation that
  could not be correct given the input — pause the experiment queue and treat it
  as a product bug, not a data point.
- Fix before promoting: before updating curated docs with a probe artifact, write
  a behavior test that captures the bad output, fix the shared diagnostic source,
  and rerun the canonical probe to confirm the correction. Record both the
  discovered defect and the corrected artifact path.
- Experiment artifacts are validation fixtures, not just observations. A
  published artifact that preserves known-bad guidance becomes misleading evidence
  in future sessions.
- After fixing a diagnostic defect, regenerate the canonical artifact so the
  durable record reflects corrected behavior.
- Keep an experiment queue ordered by priority; when a defect interrupts the
  queue, resume from the interrupted position after the fix and re-run is
  complete.

## Verification

- After each probe that produces implausible guidance: write a failing test, fix
  the source, verify the test passes, then rerun the probe.
- Before adding an artifact to a curated evidence set: confirm it was generated
  from the corrected source, not the pre-fix run.

## Notes

- "Implausible guidance" means a recommendation that could not be correct given
  the input — e.g., "increase max walk to 80 minutes" for a short-radius event,
  or a recommendation that contradicts a documented constraint.
- The same principle applies to any shared diagnostic text or recommendation
  logic that surfaces to users, not only tuning probe artifacts.
