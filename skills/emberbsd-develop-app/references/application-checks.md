# Application checks

Set `app`, `examples`, `sdk`, and `runtime` to actual checkouts.
Inspect their tracked files and interface definitions.

```sh
git -C "$app" status --short
rg --files "$app" "$examples" | rg '(^|/)(README[^/]*|Makefile|CMakeLists\.txt|meson\.build|.*test[^/]*)$'
rg -n "$required_interface" "$sdk" "$runtime" "$examples"
```

For `rg`, status 1 means no match.
Status 2 means a failed search.
Check each exit status before the next dependent command.

Read the matching example's README and build definition.
Use its documented commands and dependencies.
An application change usually needs no OS rebuild.
Check the selected target's actual compiler and loaded runtime.
Record expected output and one useful failure case.
State which checks need unavailable hardware.
Store the test receipt beside the application.

Use public fixtures in shared examples.
Make device names and configuration parameters replaceable.
Preserve source attribution.
Route OS defects to [EmberBSD](https://github.com/oxtech-ember/EmberBSD).
Route dependency recipes to [Ports](https://github.com/oxtech-ember/EmberBSD-Ports).
Check direct, transitive, build, and test dependencies against current Ports recipes.
Include host tools using the [Ports update contract](https://github.com/oxtech-ember/EmberBSD-Ports/blob/main/docs/update-ports.md).
Reuse those recipes and patches instead of copying old libraries.
Adapt the application's build in its own repository.
Keep shared dependency repairs in the owning Ports recipe.
Prepare shared fixes and regressions separately from private application code.
Follow the [contribution procedure](https://github.com/oxtech-ember/EmberBSD/blob/main/CONTRIBUTING.md) to submit an authorized PR.
Without publication permission, present the prepared diff and checks before asking.
Respect a refusal and report the repair as local.
Keep standalone UI applications in their own repository or [Examples](https://github.com/oxtech-ember/EmberBSD-Examples).
Keep common build orchestration, sysroots, and release kits in SDK.
Keep application code and documentation in the owning application repository.

For SDK command availability, dependency preparation, offline iteration, and device-debug limits, read [SDK application client](sdk-application-client.md).

Verify [SDK](https://github.com/oxtech-ember/EmberBSD-SDK) and [Runtime](https://github.com/oxtech-ember/EmberBSD-Runtime) implementations before use.
Planned Wasm formats and hardware adapters supply no executable interface.
Project names do not establish an `ember` command or MCP server.
The AI plugin catalog and the proposed device application catalog serve different purposes.

## Source and memory analysis

Apply the [source and memory analysis rules](https://github.com/oxtech-ember/EmberBSD/blob/main/CONTRIBUTING.md#source-and-memory-analysis).

## Portable structure

Make optional features switchable through configuration.
Use one script or service with parameters for all devices.
Pass device differences as parameters to that shared implementation.
Move repeated logic into a shared module before you add new code.
Build on the development host; install only runtime files on the device.
