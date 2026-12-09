---
name: emberbsd-build-kernel
description: Use when preparing a target compiler or building an EmberBSD kernel without an application sysroot.
---

# Build an EmberBSD kernel

Read the OS and Ports build guides.
Read [compiler preparation](references/compiler-preparation.md).
Read [kernel checks](references/kernel-checks.md).
For driver changes, follow the local ownership rules in kernel checks; `emberbsd-contribute` provides additional design guidance.
To extend or modify a kernel, read the [kernel extension mechanisms](https://github.com/oxtech-ember/EmberBSD/blob/main/ember/development/kernel.md#extend-the-kernel).

Goal: a kernel for the requested target, built from a pinned source revision.

Done when the build succeeds and its logs, contracts, and artifacts match the target.

Acquire tools in this order: compatible installed tools, matching signed binaries, then the owning host bootstrap.
Select the compiler family, target, and prefix through the current OS interface.
Build a Clang kernel with an SDK build profile. For GCC, run the OS kernel builder.

Select tools by the [SDK tool selection policy](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/tool-selection.md).
Build missing native tools from common Ports recipes, then build the cross SDK with them.
Initial acquisition does not require a completed SDK.
Keep one general-purpose kernel for each functional task. Build a trial as a local configuration on top of it; do not keep it.
Kernel mode needs no application sysroot.
A kernel compiler supplies no complete target application runtime.
Repair shared compatibility in Ports or OS.
Record build evidence separately from boot and hardware evidence.
