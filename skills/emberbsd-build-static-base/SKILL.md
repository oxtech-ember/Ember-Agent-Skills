---
name: emberbsd-build-static-base
description: Use when building or checking a statically linked EmberBSD base set for an appliance or recovery image.
---

# Build a static base set

Read `README.ember.md` and `ember/tools/docs/aarch64-base-update.md` in the OS repository.
Read [static build inputs](references/static-inputs.md).
Read [archive checks](references/archive-checks.md).
Select tools by the [SDK tool selection policy](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/tool-selection.md).

Goal: a static base set built with complete host tools and a complete target compiler and runtime.

Done when the archive and candidate binaries pass their checks before deployment.

Keep static objects and the destination in separate directories.
Apply the owning reduced base profile and static link settings.
Fix missing generation dependencies in OS make rules.

Kernel compiler frontends alone cannot build a complete static base runtime.
Keep normal file checks and `INSTALLSETS=base`.
Diagnose compiler crashes and select recovery from the findings; use retries only as part of that diagnosis or recovery.
Use the owning recovery procedure for an authorized deployment.
Record measured boot results instead of assuming a speed improvement.
Keep build evidence and physical acceptance separate.
