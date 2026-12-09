# Update Ports with a coding agent

Use the [Ports update procedure](https://github.com/oxtech-ember/EmberBSD-Ports/blob/main/docs/update-ports.md).
Use the [SDK planner](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/ports-plan.md) for graph and result contracts.
Apply the [shared dependency and contribution rules](shared-dependencies.md).
The development environment coordinates the work.
These Python tools do not call an LLM or replace pkgsrc.

1. Identify the requested package set and target ABI.
2. Save the baseline graph before changing recipes.
3. Check current releases across direct, transitive, and build dependencies before adapting their shared recipes.
4. Export evaluated candidate metadata with the Ports collector.
5. Compare locks with the SDK planner.
6. Run existing producers for ready nodes with the selected shared toolchain.
7. Record explicit outcomes, logs, and output hashes.
8. Inspect failures and repair the responsible shared recipe or consumer.
9. Change the package revision only when the installed files change for that role and architecture.
10. Review and test each repair before publication.
11. Export changed inputs and make a new plan after each repair.
12. Continue until the requested closure has the required evidence.
13. Submit tested shared repairs through the authorized contribution channel.

Follow the [package revision rules](https://github.com/oxtech-ember/EmberBSD-Ports/blob/main/README.md#package-revisions).
A revision change makes every build host build the package again.
Use a conditional revision for a change to one role or one architecture.
Keep the revision for test, documentation, license-text and alignment changes.
Keep consumer revisions when the provider ABI is unchanged.
For an external rebuild reason, add a comment on the revision line: the comment makes the package compile again.
A comment in a shared makefile rebuilds nothing; its assignments and conditionals are inputs.
A library update that keeps its interface rebuilds only that library.
A new version of a package with an executable, such as `moc`, rebuilds its consumers.
A required file is met when it exists.
A required `lib*.so.MAJOR.MINOR` is also met by a `lib*.so.MAJOR` link to an equal or newer minor.
The [reuse key](https://github.com/oxtech-ember/EmberBSD-Ports/blob/main/profiles/common-build-tools/cross/README.md#reuse-key) lists every input.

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
