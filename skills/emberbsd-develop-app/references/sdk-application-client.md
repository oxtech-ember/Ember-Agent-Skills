# SDK application client

Read the [SDK application workflow](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/applications.md#use-the-published-client).
It defines the published client and the current application commands.

Darwin arm64 client 0.30 includes `app` and refreshes locked Cargo or Go dependencies in an existing `vendor/` directory.
Client 0.27 can run signed `fetch-artifact --artifact bootstrap-darwin-arm64-client` when current lists it.
Use the SDK's [signed artifact download procedure](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/sdk-client-install.md#download-one-release-artifact).
Do not clone SDK sources or claim publication before signed current lists the artifact.

Run `app deps` once to prepare dependencies. CMake and Meson always use SDK ccache.
Run `app vendor` for locked Cargo or Go dependencies.
Client 0.30 keeps one previous tree in `.ember-build/vendor.previous` during refresh.
Keep local edits under version control before another refresh.
Client 0.29 cannot source-install through the current Ports controller.
Update it with the signed standalone client or install a fresh bootstrap in a new empty prefix.
Follow the SDK [application workflow](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/applications.md#use-the-published-client).
Then reuse local build state for offline iteration.

`app run` executes the program on the selected device.
Interactive debugging is outside the SDK scope. The SDK has no `app debug` command.
Use `app symbolize` to resolve device addresses against the matching local debug build.
See the SDK [client index](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/sdk-client.md#topics) for package and client procedures.
