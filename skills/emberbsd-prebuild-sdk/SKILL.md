---
name: emberbsd-prebuild-sdk
description: Use when you install SDK components, prepare a Prebuild SDK workspace, or build an EmberBSD sysroot or development OS sets.
---

# Prepare a Prebuild SDK

Read [binary component installation](references/binary-components.md) first.
For source builds, read the [workspace workflow](references/workflow.md).
For development OS sets, read [build profiles](references/build-profile.md).
Read the selected SDK command's help before execution.

Goal: a working native prefix and, when the task needs one, a sysroot for the requested target ABI.

Done when the selected tools and sysroot pass their host and target checks.

Acquire in this order: compatible installed components, signed catalog binaries, then Ports or OS source builds.
For source work, inspect the workspace and the plan of the selected build.
Reuse objects only when their [input key](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/input-keys.md) matches.

Build only the target sysroot required for the task. Select only the requested targets and package groups.
Reuse a compatible native prefix and sysroot. Kernel-only work uses `emberbsd-build-kernel` and needs no application sysroot.
An empty workspace does not prove that its compiler or sysroot works.
SDK build logic and shared Python modules belong to EmberBSD-SDK.

Select tools by the [SDK tool selection policy](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/tool-selection.md). Use Git or the input key as the recorded input identity.
Keep native generators separate from target files. Report host and target checks separately.

Use `emberbsd-build-kernel` for kernel-only compiler work.
Use `emberbsd-port-software` for shared dependency recipes.
Use `emberbsd-develop-app` for application code.
