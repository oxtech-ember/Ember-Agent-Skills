# Install SDK components

Read the SDK's [first installation](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/bootstrap-client.md)
and [component client index](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/sdk-client.md#topics).
Use the public HTTPS catalog at [emberbsd-pkg.oxteam.me](https://emberbsd-pkg.oxteam.me/current.p7m).
The publisher uses S3; consumers need no storage credentials or AWS CLI.

Inspect an existing SDK before installing another prefix.
On Darwin arm64, the signed bootstrap supplies Python and package tools.
It requires no compiler or Ports checkout.
Select only components required by the user's task.
Use the client's catalog and plan to check availability, host, target/ABI, dependencies, and download size.
Confirm each required component and platform in the current catalog.
Follow the owner's current support boundaries.
Use the prefix selected by the official bootstrap.
For a Linux host without a binary bootstrap, check the prerequisites in the [Linux bootstrap guide](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/linux-bootstrap.md).
The configured source provider uses a prepared native prefix. Prepare the first compiler separately.

Reuse compatible installed components first.
Then install matching signed binaries through the client.
Use the SDK [application workflow](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/applications.md#use-the-published-client) for application commands.

Build missing packages through the client's configured Ports source path.
Use the [workspace workflow](workflow.md) when source preparation or a sysroot build is necessary.
Report signature, integrity and network failures separately. Resolve them before installation.
Keep signature and integrity checks enabled.

Check the current signed catalog and plan before you select a compiler set.
Do not assume that the channel publishes `sdk-c` for the requested target.

Share the native prefix and package cache across tasks.
Keep one sysroot per target/ABI.
Reuse the compatible host toolchain across targets.
Use the client's supported operations for cache cleanup and component changes.
For SDK copies and shared work paths, read [copy guidance](sdk-copy.md).
Report installation separately from compiler, application, and device acceptance.
