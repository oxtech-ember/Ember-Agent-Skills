# Recipe checks

Set `ports` to the owning checkout.
Inspect its pinned package sources before writing another recipe.

```sh
git -C "$ports" submodule status
rg --files "$ports/pkgsrc" "$ports/profiles" "$ports/probes" | rg '(README\.md|Makefile|distinfo|sources\.tsv|build\.sh|test.*\.sh)$'
rg -n "$dependency" "$ports/pkgsrc" "$ports/profiles" "$ports/probes"
```

Select current stable upstream or a justified supported LTS release.
Record the release date, source revision, original URL, SHA256, and patch authorship.
Verify archives before extraction.
Investigate changed hashes instead of replacing expected values without evidence.
Preserve licenses and required private-fork backends.
Use ordinary pkgsrc recipes, staging, and package tools.

Let `cross-bulk.sh` share the CPUs through its one [jobserver](https://github.com/oxtech-ember/EmberBSD-Ports/blob/main/profiles/common-build-tools/cross/docs/bulk-build.md).
Set `MAKE_JOBS_SAFE=no` or a `MAKE_JOBS.<PKGPATH>` cap only for a measured recipe fault.
Coordinate access to a shared build host.
Use new outputs after compiler or configuration changes.
Keep actual exit statuses.
A failed build, skipped test, or success stub establishes no pass.

For ordinary iterations, rebuild only the affected stage and reuse results with matching input keys.
Prepare dependencies or rebuild the graph only when their inputs change.
Run target checks when the changed behavior needs target execution.
Complete package lifecycle and affected consumer checks when changes alter package contents,
dependency behavior, ABI, or release inputs. Keep release acceptance separate from local iteration.

| Change | Required evidence |
| --- | --- |
| Compiler | Atomics, threads, TLS, DSO exceptions, loaded runtime |
| Ruby | Package tests and a loaded native extension |
| Go | Module tests and required cgo paths |
| TinyGo | Actual Wasm/WASI execution or MCU compilation |
| Package | Build, tests, staged install, remove, reinstall |
| Library | Installed consumers, expected result, invalid input, lifecycle |
| Media | Selected backend, frames, timestamps, state, EOF, damaged input |

MCU compilation does not prove flashing or device execution.
Keep device writes within the requested scope.

## Source and memory analysis

Apply the [source and memory analysis rules](https://github.com/oxtech-ember/EmberBSD/blob/main/CONTRIBUTING.md#source-and-memory-analysis).
Keep reusable fixes and regression checks in Ports.

## One package stack

Use shared objects, packages, and the current sysroot for the selected target ABI.
Keep incompatible ABIs separate.
Make builds work on case-insensitive file systems.
Fix a recipe that fails only on such a file system.
Use the same Mesa, Plasma, and other package recipes across boards of each target ABI.
Select only the runtime packages that the device needs.
Split large toolchains into runtime and development packages.
Keep compiler, linker, and test-tool dependencies in development packages only.
Rebuild in a clean work directory after a version or file-list change.
Check that each `PROVIDES` entry names a file in the package's `+CONTENTS`.
Replace stale sysroot packages through the accepted replacement sysroot.
Build a replacement sysroot next to the old one; replace the old one after acceptance.
Rebuild ABI consumers in the same change.
