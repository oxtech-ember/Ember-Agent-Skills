# SDK copies and shared workspaces

Use the SDK's [qualified copy procedure](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/distribution.md#qualify-relocation-and-host-platforms) for a new path.
Use a current, newly prepared SDK with the shared layout.
After copying, run `bin/ember-sdk installed` once at the new path.
Then use that prefix's own `bin/ember-sdk`.

The signed Darwin bootstrap uses the same layout and defaults to `/opt/emberbsd`.
The SDK copy procedure does not promise relocation of older releases, including Darwin 0.27.
Keep an older release at its current path or install a fresh current bootstrap.
Do not move package databases while SDK processes use them.

Keep project sources outside the SDK prefix.
The selected SDK shares its Ports export and build data under `var/cache`.
Set `EMBERBSD_CACHE_ROOT` to select another volume.
Give each project and target a separate work directory.
Share compatible output by its [input key](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/input-keys.md).
Moving the workspace or editing makefile comments preserves the key.
Host LLVM binaries, ABI, target and effective build configuration remain key inputs.
