---
name: emberbsd-maintain-skills
description: Use when changing EmberBSD AI skill instructions, task boundaries, plugin packaging, or client icon metadata.
---

# Maintain AI skills

Read the source package's README and packaging documents.
Read [skill changes](references/skill-changes.md).
For icon faults, read [icon metadata](references/icon-metadata.md).

Goal: one task per skill, found by its description, with a short entry and conditional details in local references.

Done when:

- package checks and the relevant behavior scenarios pass;
- package versions and affected client metadata agree;
- the tested client and remaining gaps are recorded.

Write simple active instructions in ASD-STE100 style.
Keep fixes and executable regressions in their owning repository.

Edit the source package, not only an installed cache.
Each skill must work without sibling directories.
Use `emberbsd-contribute` for an authorized shared submission.
Verified lessons can trigger updates; they do not create a monitoring schedule.
Package discovery does not prove assistant behavior or desktop rendering.
