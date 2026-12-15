# Update Ports with a coding agent

Start with the [Ports update procedure](https://github.com/oxtech-ember/EmberBSD-Ports/blob/main/docs/update-ports.md).
Apply the [shared dependency and contribution rules](shared-dependencies.md).

## Change a package

1. Select the affected roots, target and ABI. Keep host tools and target packages in separate graph nodes.
2. Check current releases and consumers before changing a shared recipe or provider.
3. Reuse the [shared export](https://github.com/oxtech-ember/EmberBSD-Ports/blob/main/docs/pkgsrc-export.md)
   and the existing build state. Refresh the affected stage when its inputs change.
4. Run the [SDK selection](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/package-selection.md)
   with the selected toolchain. Check the changed behavior and its affected consumers.

Use the [package revision rules](https://github.com/oxtech-ember/EmberBSD-Ports/blob/main/docs/update-ports/package-revisions.md)
when installed output changes. Check provider ABI changes with `scripts/compare-built-providers.py`.
Before you push a revision change, run `scripts/check-cross-revisions.py pkgsrc --base origin/main`.
Other hosts can reuse a matching signed archive.

## Compare a complete update

For a coordinated profile update, follow the [daily wave](https://github.com/oxtech-ember/EmberBSD-Ports/blob/main/docs/update-ports/daily-wave.md).
When the task requires a graph comparison, preserve the baseline before editing.
Export evaluated metadata with the Ports collector. Compare locks with the
[SDK planner](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/ports-plan.md).
Replan changed inputs. Keep the outcome, log and output hash for each completed node.
Preserve failure evidence. Reuse existing verification for a matching
[input key](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/input-keys.md).

## Report and publish

Record producer failures even when an older output exists.
Distinguish built artifacts, installation, application behavior and device checks.
Publish tested shared repairs through the authorized contribution channel.
Report any unsubmitted repair when publication is outside the task.

For a release, follow the [SDK release procedure](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/release-tags.md).
Prepare the source `EMBER_VERSION` and source manifest before building.
Finalize tags only after successful builds and the release checks.
Tag creation and publication need a direct request from the user.
Tag the source version and output that passed the release checks together.
