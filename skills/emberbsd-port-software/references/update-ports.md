# Update Ports with a coding agent

Use the [Ports update procedure](https://github.com/oxtech-ember/EmberBSD-Ports/blob/main/docs/update-ports.md).
Use the [SDK planner](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/ports-plan.md) for graph and result contracts.
Apply the [shared dependency and contribution rules](shared-dependencies.md).
The development environment coordinates the work.
These Python tools do not call an LLM or replace pkgsrc.

Goal: the requested package closure builds from current shared recipes and has the required evidence.

Done when each node of the closure has an explicit outcome, log, and output hash.
Each repair has passed its checks and any required review.

Order matters only here:

- Save the baseline graph before you change recipes.
- Check current releases of direct, transitive, and build dependencies before you adapt their shared recipes.
- After each repair, export the changed inputs and make a new plan.
- Publish only tested shared repairs, through the authorized contribution channel.

Export evaluated candidate metadata with the Ports collector. Compare locks with the SDK planner.
Run existing producers for ready nodes with the selected shared toolchain.
Repair the responsible shared recipe or consumer for each failure.

Change a package revision only when its installed files change; a revision change rebuilds the package on every host.
Bump a consumer revision only for a removed provider SONAME; `scripts/compare-built-providers.py` reports it.
Run `scripts/check-cross-revisions.py pkgsrc --base origin/main` before you push a revision change.
The [Ports package revision rules](https://github.com/oxtech-ember/EmberBSD-Ports/blob/main/docs/update-ports/package-revisions.md) own the details and the reuse key.
Build upstream updates in the [daily wave](https://github.com/oxtech-ember/EmberBSD-Ports/blob/main/docs/update-ports.md#daily-upstream-wave), not one at a time.
A required file is met when it exists.
A required `lib*.so.MAJOR.MINOR` is also met by a `lib*.so.MAJOR` link to an equal or newer minor.

Keep host tools and target packages in separate graph nodes.
Use pkgsrc to evaluate dependencies and match versions.
Preserve baseline locks and failed results.
Reuse an artifact when its [input key](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/input-keys.md) matches; reuse its recorded verification.
Record producer failure as failure, even when an older output exists.
Repair failed behavior while preserving test strength and current shared dependencies.
Report artifact completion separately from installed behavior and hardware checks.
Report an unsubmitted repair explicitly when publication is not authorized.

For a release, follow the [SDK release procedure](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/release-tags.md).
Prepare the source `EMBER_VERSION` and source manifest before building.
Finalize tags only after successful builds and the release checks.
Tag creation and publication need a direct request from the user.
Tag the source version and output that passed the release checks together.
