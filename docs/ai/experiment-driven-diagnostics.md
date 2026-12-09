> **IMPORTANT: Before reading, check if you already read this file earlier in this session. If yes, skip the read and announce "Context already loaded: experiment-driven-diagnostics.md (re-using from earlier)". If no, read it and announce "Context loaded: experiment-driven-diagnostics.md".**

# Experiment-Driven Diagnostics

## Contract

- Treat implausible guidance as a defect, not a data point. If a probe returns a recommendation that contradicts the stated objective, violates parameter bounds, or would worsen the metric being optimized, pause the experiment queue.
- Write a behavior test for the diagnostic or recommendation logic before continuing. The test should reproduce the implausible case and assert the correct guidance.
- Fix the shared diagnostic source, then rerun the canonical probe to regenerate the artifact before resuming the queue.
- Record the discovered product risk and the corrected artifact path in the experiment log before closing the loop.

## Notes

- Experiment artifacts are validation fixtures for product guidance, not just observation records. An artifact that preserves known-bad guidance can mislead future agents that treat accumulated evidence at face value.
- Implausible guidance indicators: extreme parameter values suggested as fixes, contradictions with stated user constraints, recommendations that invert the optimization direction.
- Do not update curated docs or promote an artifact until the corrected version exists. Promoting an artifact exposes known-bad guidance to downstream consumers.
