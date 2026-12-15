---
name: emberbsd-port-software
description: Use when adding, modernizing, or repairing shared EmberBSD Ports recipes, dependencies, compiler runtimes, or portability patches.
---

# Port and modernize shared software

Read the Ports README and owning profile.
Read [shared dependencies and contributions](references/shared-dependencies.md).
For shared protocol or subsystem changes, follow the local ownership rules in shared dependencies; `emberbsd-contribute` provides additional design guidance.
Read [recipe checks](references/recipe-checks.md).
For version or dependency migrations, read [modernization checks](references/modernization-checks.md).
For a Ports update request, read [agent-driven updates](references/update-ports.md).

Goal: a focused change to the shared recipe that builds and runs for the affected consumers.

Done when:

- for a repair, the real build or runtime path fails before the change and passes after it;
- the affected dependency closure and installed consumers pass, including package lifecycle operations;
- the diff is ready for review and authorized publication.

Repair the shared recipe first, then adapt its consumers. Do not patch a copy in a consumer.
Validate one pilot before you migrate many packages.

Select versionless `PKGPATH` roots through the shared Ports graph. Read [package scope](references/package-scope.md).

Cross-build on the host. Run target programs on a VM or board when needed.
Use the shared `cross-bulk.sh` [jobserver](https://github.com/oxtech-ember/EmberBSD-Ports/blob/main/profiles/common-build-tools/cross/docs/bulk-build.md) for parallelism.
Select tools by the [SDK tool selection policy](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/tool-selection.md). Repair missing tools in SDK or Ports.
For runtime failures, read [runtime checks](references/runtime-checks.md).
For known failures, read the matching [compatibility case](references/compatibility-cases.md).

Use `emberbsd-build-kernel` for kernel compiler preparation.
Use `emberbsd-personal-ports` for a personal application patch.
Use `emberbsd-contribute` or the [public contribution procedure](https://github.com/oxtech-ember/EmberBSD/blob/main/CONTRIBUTING.md) for authorized publication.
