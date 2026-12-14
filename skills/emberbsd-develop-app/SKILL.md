---
name: emberbsd-develop-app
description: Use when creating or developing an EmberBSD application or public example in its own repository.
---

# Develop an application

Read the application's instructions and build files.
Keep its language, license, and publication scope.
Read [application checks](references/application-checks.md).
Select tools by the [SDK tool selection policy](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/tool-selection.md).
For CMake, Meson, Cargo, Go or Python applications, read the [SDK application workflow](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/applications.md#use-the-published-client).
Read [SDK client and debug limits](references/sdk-application-client.md).
Report cross-compiled tests separately from tests that ran.
Keep project-specific build and test instructions from the application repository.

Goal: a working application in its own repository that calls only verified EmberBSD interfaces.

Done when its build, tests, and smallest useful demonstration pass.
Record host results and target results separately.

Start from a matching public example. Reuse current Ports dependencies.
Verify each required interface in source or a released tool.
Check the [SDK client index](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/sdk-client.md#topics) for signed client and package procedures.

SDK provides workspace tools. Stable application contracts and Runtime remain separate work.
Call APIs confirmed in current implementation or released tools.
Ask for missing information only when it blocks the requested work.

Use `emberbsd-port-software` for a shared dependency repair.
Prepare reusable fixes in their owning repositories, separate from personal application changes.
Use `emberbsd-contribute` for an authorized shared submission.
Use `emberbsd-personal-ports` for retained personal patches to third-party software.
Keep a private application private.
