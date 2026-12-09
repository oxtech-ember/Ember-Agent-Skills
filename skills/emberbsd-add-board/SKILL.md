---
name: emberbsd-add-board
description: Use when adding an EmberBSD board or checking its kernel, boot, device-tree, and physical hardware support.
---

# Add a board

Read `README.ember.md` and `ember/development/adding-a-board.md` in the OS repository.
Read [board evidence](references/board-evidence.md), including its DevBoards route for hardware profiles and current support.
Select tools by the [SDK tool selection policy](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/tool-selection.md).
For driver changes, follow the local ownership rules in board evidence; `emberbsd-contribute` provides additional design guidance.

Goal: the general-purpose kernel runs the board through passive driver attachments, DTS or ACPI, and boot selection.

Done when:

- common regressions and the available device checks pass;
- the canonical DevBoards profile states the support and its limits;
- source, build, VM, and physical results are recorded separately.

Record the exact board model, revision, firmware, and boot path first.
Compare the closest platform with vendor wiring and interface documents.

Do not add a board kernel configuration.
A shared SoC does not prove peripheral support.
A DTS alone does not add an installed DTB or loader entry.
When the platform has no fork support, run a first port.
Search upstream NetBSD, mainline Linux device trees, and community ports for prior art.
Treat GPL code as documentation only.
Record the boot chain, its image contract, and the console path before kernel code.
Continue source and build work when physical access is absent.
State the missing hardware checks.

Use `emberbsd-build-kernel` for kernel builds.
Use `emberbsd-contribute` for an authorized shared submission.
Read the owning public procedure if either skill is absent.
Keep flashing and reboot within the requested device scope.
