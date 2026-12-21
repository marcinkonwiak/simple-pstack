---
name: playbook-feature
description: "Use when adding or changing behavior: a new feature, component, endpoint, option, or flow."
---

# Feature

Good feature work has these qualities. How you get there depends on the task.

- **You understand the code you touch.** Know how the affected subsystem works and who depends on it before you change it.
- **The design comes before the code.** For anything beyond a small change, settle the types, signatures, and module boundaries first, and check them against **playbook-design-red-flags**. When the right shape is not obvious, compare options per **principle-exhaust-the-design-space**. If the implementation proves the design wrong, redesign instead of patching around it.
- **The change is surgical.** An improvement to a shared primitive reaches every consumer.
- **It is verified where the user will meet it.** Run the feature on the matching surface, per **principle-prove-it-works**. An inconclusive check, or a check on the wrong surface, is not a pass. Say so.
- **Large work lands in small units**, each verified before the next, per **principle-sequence-verifiable-units**.

**Reply:** what you built, what you chose and why, how you verified it, and open decisions.
