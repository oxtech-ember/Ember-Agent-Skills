# Install SDK components

Read the SDK's [first installation](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/bootstrap-client.md)
and [component client index](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/sdk-client.md#topics).
Use the public HTTPS catalog at [emberbsd-pkg.oxteam.me](https://emberbsd-pkg.oxteam.me/current.p7m).
The publisher uses S3; consumers need no storage credentials or AWS CLI.

Inspect an existing SDK before installing another prefix.
On a supported host, use the minimal bootstrap without requiring an existing Python, compiler, or Ports checkout.
Select only components required by the user's task.
Use the client's catalog and plan to check availability, host, target/ABI, dependencies, and download size.
Confirm each required component and platform in the current catalog.
Follow the owner's current support boundaries.
The first-install shell bootstrap currently selects Darwin arm64 only.
Use `/opt/emberbsd` as the default Darwin prefix.
On Linux, check for a compatible installed prefix and published components.
If no host bootstrap exists, follow the SDK [Linux bootstrap](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/linux-bootstrap.md).
Acquire the initial native tools through Ports, then return to the client.
The client's configured source path uses a prepared native prefix; it does not bootstrap its first compiler.

Reuse compatible installed components first.
Then install matching signed binaries through the client.
Build missing packages through the client's configured Ports source path.
Use the [workspace workflow](workflow.md) when source preparation or a sysroot build is necessary.
Report signature, integrity, and network failures distinctly; repair them before continuing binary installation.
Keep signature and integrity checks enabled.

Install the compiler set with `ember-sdk install --set sdk-c --target TARGET`.
The client refuses a published set that has no packages; build that set through the configured Ports source path.
The set also installs ccache. Clang cross builds in the Ports source path compile through it and fail without it.
After updating Ports, run `ember-sdk install --set sdk-c` on an existing host.

The first build after the change rebuilds once.

Share the native prefix and package cache across tasks.
Keep one sysroot per target/ABI.
Reuse the compatible host toolchain across targets.
Use the client's supported operations for cache cleanup and component changes.
For SDK copies and shared work paths, read [copy guidance](sdk-copy.md).
Report installation separately from compiler, application, and device acceptance.
