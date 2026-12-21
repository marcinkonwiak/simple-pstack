---
name: playbook-bug-fix
description: "Use when fixing a reported defect, a regression, or a failing test."
---

# Bug fix

A good fix has these qualities. How you get there depends on the bug.

- **The bug is reproduced before it is fixed**, on the surface where it was reported. If it does not reproduce directly, synthesize the trigger or add instrumentation. If you still can't reproduce it, say so.
- **The cause is confirmed with runtime evidence, not guessed.** Rule out the other hypotheses, and fix the cause where it starts, per **principle-fix-root-causes**.
- **The change is the smallest one the evidence supports.** Code that only "might help" does not ship. When evidence refutes a hypothesis, revert what it motivated.
- **The original reproduction now passes on the same surface**, per **principle-prove-it-works**. An inconclusive check, or a check on the wrong surface, is not a pass. Say so. Unit tests show branch behavior, not that the bug is gone.

**Reply:** what was broken, the root cause, the fix, and how you verified it, with the failing and then passing output.
