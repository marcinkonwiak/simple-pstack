---
name: playbook-refactoring
description: "Use when changing code structure without changing behavior: rename, extract, inline, dedupe, move."
---

# Refactoring

The structure changes. The behavior does not. If the cleanup reveals a missing feature or a real bug, split it out.

**Pin the behavior first.** Before any structure moves, have a test, snapshot, or equivalence check that captures what the code does now. This order matters, because you cannot capture the old behavior after you change it. Type check and lint are not a pin.

Good refactoring has these qualities:

- **It aims at a named shape.** Know what the structure should be if you built it today, per **principle-redesign-from-first-principles** and **principle-model-the-domain**. Code that is already clear and local stays as it is.
- **It removes more than it adds.** The result has fewer branches, wrappers, or invalid states, per **principle-subtract-before-you-add** and **principle-laziness-protocol**.
- **It leaves one path.** Migrate every caller and delete the old API in the same change, per **principle-migrate-callers-then-delete-legacy-apis**. Check renames in strings and prose too, because tools miss them there.
- **The pin stays green throughout**, and the behavior is proven unchanged on the real artifact, per **principle-prove-it-works**. For a larger reshape, compare old and new outputs.
- **The code is easier to read afterwards**, per **principle-minimize-reader-load**. If it is not, revert it.

**Reply:** what structure changed, what you pinned it against, the proof that behavior is unchanged, and what you reverted.
