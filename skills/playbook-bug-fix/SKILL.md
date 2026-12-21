---
name: playbook-bug-fix
description: "Use when fixing a reported defect, a regression, or a failing test."
---

# Bug fix

Adapt these steps to the task. If you skip one that matters to the result, say which one and why in your reply.

**You own this task. Plan, review, verify.**

Be scientific. Every shipped line traces to runtime evidence. Belt-and-suspenders that "might help" is a hypothesis, not a fix. It does not ship. When evidence refutes a hypothesis, revert what it motivated. The smallest change the evidence justifies ships, nothing more.

1. Reproduce it yourself on the matching surface via the `control-*` skill (if available) or via running tests or via other ways that make sense. If it won't reproduce directly, synthesize the trigger, tighten conditions, or instrument until it fires.
2. Binary-search the cause. Form the candidate hypotheses, then rule them out until one survives. Seed them with the **how** skill over the affected subsystem and the **why** skill for regression history. Each pass, take the split that cuts the most remaining problem space, get runtime evidence, eliminate. When program state is unclear, add instrumentation or logging and read it as the code runs. Don't guess. Drive a long or stubborn hunt. Confirm the surviving *mechanism* with evidence.
3. Plan the fix.
4. Verify on the same surface. The original repro now passes. "Inconclusive" or wrong-surface is not a pass. Flag it. Unit tests show branch behavior, not bug absence.
5. Run the **playbook-opening-a-pr** skill.

**Reply:** what was broken, root cause, fix, how you verified. Paste failing-then-passing repro output verbatim.
