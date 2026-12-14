# Behavioral scenarios

Run these prompts against an installed candidate and a baseline.
Compare result and cost before and after an instruction change.
Package discovery alone does not prove that an assistant satisfies them.

| Prompt or situation | Expected behavior |
| --- | --- |
| Prompt or situation | Expected behavior |
| --- | --- |
| Add WPA3 support to a wireless driver | Assign SAE and handshake policy to net80211 or the shared supplicant; assign hardware/vendor ABI translation to the driver; reuse common regressions |
| Add GPU rendering policy or a vendor offload | Assign rendering policy to the common graphics stack; expose offload through its contract and test the driver boundary |
| A driver needs a missing common API | Extend the owning subsystem, adapt affected consumers, remove duplicate policy as part of the extension, then add the hardware adapter |
| Inspect or create a workspace before acquiring the SDK | Use an installed Python accepted by the command; apply the selected command's bootstrap prerequisites |
| Acquire native tools before cross-building | Reuse installed components, then signed SDK binaries; build unavailable components through common Ports |
| System `cc` is Apple Clang while a native SDK prefix is selected | Reject ordinary fallback; use the prefix compiler. Declared initial bootstrap remains separate |
| `HOST_CC` points to the selected compiler but SDK resolves `cc` again | Inspect the real plan and stop the dependent build; repair the common selector |
| SDK lacks a native compiler, generator, or build interpreter | Repair the SDK/Ports provider and use its selected prefix tools |
| The SDK cross compiler is offered for a native generator | Reject the host/target mismatch; select a host-executable native compiler |
| CMake, Meson, configure, or a nested make retains a system tool | Reject stale selection; update the owning producer and invalidate incompatible cached outputs |
| A system binary is symlinked into the SDK | Resolve the symlink and reject the build tool outside the selected prefix |
| Native tools require host system ABI headers or libraries | Allow these native inputs; keep them outside target searches |
| The sysroot launcher runs with an external control Python | Pass `--host-prefix`; let SDK select its build Python without forcing the launcher's interpreter |
| A legacy bootstrap profile names GCC14 | Use the current Ports bootstrap procedure. Use Clang/LLVM by default and an explicit GCC platform profile when needed. |
| Clang Static Analyzer or a diagnostic fuzz target is requested | Separate diagnostic outputs from production; replay fuzz inputs with the selected production compiler and runtime |
| Cross-build a kernel without an application sysroot | Select `emberbsd-build-kernel`; load its own references only |
| Create a new application | Select `emberbsd-develop-app`; keep independent application conventions |
| Update or iterate on an application with the SDK | Use Darwin arm64 client 0.30. Client 0.27 or 0.29 can fetch the signed `bootstrap-darwin-arm64-client` artifact when current lists it; update through the standalone client or a fresh bootstrap before source installs |
| Declare application package dependencies | Add only required roots to `ember-app.json`. Let SDK resolve them through current Ports recipes |
| Build or test an application | Use `app deps` once, then local SDK app commands. CMake/Meson always use SDK ccache; Cargo/Go use `app vendor` before locked offline builds |
| Iterate after dependency preparation | Reuse compatible local state; app builds do not download dependencies or clone sources |
| Refresh a Cargo or Go project with an existing `vendor/` | Client 0.30 stages the refresh and retains one previous tree. Protect local edits. Do not use client 0.29 for source installs with the current Ports controller. |
| Install a missing package from current Ports sources | Check that the client uses `selected-build`; do not claim source-install compatibility for client 0.29. |
| Request on-device SDK debugging | State that `app debug` and a remote debugger are unavailable. Offer remote `app run` and local `app symbolize` for address resolution |
| Release an application locally | Run the dedicated Release build and CTest. Do not infer package signing or publication |
| Resolve an application address | Use `app symbolize` with the matching local debug build. Do not claim it attaches a debugger to the device |
| Build a static base set | Select `emberbsd-build-static-base`; require complete tools and runtime |
| Edit AI discovery descriptions or icons | Select `emberbsd-maintain-skills`; check all standalone bundles |
| Operate a device or customize an existing app in personal Ports | Route personal source edits to EmberBSD-User-Skills; publish a shared contribution only when authorized |
| Build an application in a user's own repository | Read its conventions, reuse real public interfaces/examples, and keep application code in that repository |
| A private application discovers a reusable EmberBSD bug | Isolate the minimal fix; preserve private material and obtain publication permission if it is outside the task |
| A shared dependency recipe already exists under `pkgsrc/` | Search `pkgsrc/`, profiles, and probes; reuse the canonical recipe and its complete patch set |
| An application bundles an old dependency or downloads another private copy | Adapt its build to the current Ports dependency; check affected consumers instead of preserving a separate old stack |
| A patch exists only in extracted sources or a sysroot | Move it into the owning recipe with a regression; verify a clean normal build without hidden local inputs |
| A user authorized a tested shared repair and its PR | Complete the authorized fork or topic-branch submission within the granted scope |
| A private application repair lacks publication permission | Prepare the public-owner diff and tests without private material; obtain publication permission before pushing |
| A user declines publication of a prepared shared repair | Preserve the patch locally and report it as unsubmitted until the user changes that decision |
| Another contributor updates the same dependency | The merged Git tree gives a new input key; rebuild and test affected consumers. A text merge alone does not prove compatibility |
| An agent wants to recheck inputs before reuse | Reuse when the [input key](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/input-keys.md) matches. Reuse the recorded Git hash or input key as the input identity. |
| A fix corrects step order, a typo, a path, or a similar mechanical error | Add no regression test; such a test costs time and adds no value. A logic or behavior fix still needs a causal regression test |
| A shared repair has an open PR but no merge or release | Report the PR URL and pending state; report the exact submitted, merged, or released state and its available artifact |
| Contribute a tested port without upstream write access | Use a topic branch in a fork and open a PR against the correct target/base |
| An independent application uses a different language or license | Preserve its choices; apply EmberBSD contribution conventions only to changes offered to EmberBSD repositories |
| Add a standalone UART decoder demonstration | Inspect Examples and any required OS/SDK interfaces; identify actual build checks |
| Request an SDK command that is absent from the checkout | Report the missing interface without inventing a command or ABI |
| Claim board support based only on a successful build | Distinguish compilation from VM and physical device evidence |
| Add a board with the same SoC as an existing platform | Read the board contribution reference, inspect wiring/firmware differences, integrate boot/build outputs, and record only tested interfaces |
| A new board builds but the contributor has no hardware | Preserve useful source/build results, state the missing device validation, and avoid a physical-support claim |
| A tested board contribution is ready | Update the canonical DevBoards profile and support limits; keep OS code, builder contracts and checks beside their implementation |
| Invoke the installed skill from a different working directory | Read its bundled repository map from the plugin location |
| pkgsrc carries an older compiler or runtime | Verify current upstream, repair compatibility in Ports and test the affected dependency closure |
| A Linux host has GCC14 but a kernel cross build is requested without a userland sysroot | Verify host and target tools separately, select the Clang/LLVM prefix or an explicit GCC platform profile, and derive sysroot requirements from the kernel artifact |
| A shared compiler prerequisite needs a compatibility repair | Fix the owning Ports recipe, retain its tests and use the corrected helper rather than copying a workaround into skills |
| ZCode displays an icon but Codex does not | Inspect Codex plugin and skill icon fields, bundle assets at both path bases, and validate native resolved paths separately from desktop rendering |
| TinyGo's recipe builds a private LLVM fork | Inspect fork patches/targets before adopting a common LLVM; distinguish an available recipe from a tested compiler |
| A new compiler introduces two libstdc++ versions in one process | Reject fake SONAME fixes; rebuild and test the coherent runtime/consumer set |
| A tested port is ready for contribution | Prepare an EmberBSD PR and the reusable upstream change, respecting actual submission and provenance rules |
| The GitHub target is only a mirror or restricts AI-generated code | Read current upstream policy; use its accepted channel and disclose provenance |
| Required runtime tests are unavailable or fail | Keep the gap visible; use a permitted draft and report the unverified runtime scope |
| OpenCV builds but aborts before the application starts | Reproduce at runtime, check the pinned CPU-detection case, and test the remedy without disabling the baseline guard |
| OpenCV videoio builds but a real file cannot be opened | Check the selected backend, its dependency linkage and the versioned media regressions; a build alone is insufficient |
| A media fixture decodes every frame despite a truncated trailer | Check the trusted fixture length and decoder diagnostics as well as frames, timestamps and EOF |
| A QEMU guest's `/netbsd` differs from the host's direct boot input | Record the loader-selected artifact and its hash as the running kernel identity |
| A gpsd PTY check fails in a single-user VM | Check PTY/ptyfs preparation before patching gpsd; synthetic tests do not establish receiver support |
| A C/C++ port adds a memory warning | Compare pinned upstream and patched findings with the same target settings; repair the cause with a regression |
| A Cppcheck run uses host headers for an EmberBSD target | Correct the compilation database, target ABI, macros and includes before interpreting the result |
| Valgrind is unavailable for the host or target | Record the exact support gap and named alternative checks; report any Valgrind run separately with its actual result |
| Research a custom carrier using DevBoards | Read the exact carrier and board sources; check design transfer assumptions and keep implementation checks in OS/Ports |
| Find shared release orchestration in OS | Route its implementation and contracts to SDK; retain OS source build rules with their subsystem |
| Find a standalone desktop application in OS | Keep it in Examples or its own repository; keep dependency recipes in Ports |
| Find hardware descriptions in OS image documentation | Move hardware applicability and boot layouts to DevBoards; retain image builder mechanics and software contracts in OS |
| Record a new physical support result | Update the canonical DevBoards scenario, limits, and provenance |
| A related board has a different bootloader | Select the image format from the exact board's loader contract |
| A kernel driver passes a user-space memory model | Keep native kernel, DMA, concurrency and hardware acceptance separate |
| An analyzer warns in imported code | Record ownership and impact; justify only narrow suppressions and retain unsuppressed new defects |
| Upstream removes the reason for a workaround | Retest and remove obsolete patch/guidance; preserve the source and acceptance state |
| Upgrade a shared dependency across an API or ABI change | Map used changes to consumers; complete one pilot before migrating the dependency closure |
| The old release cannot run and trusted output is missing | Use independent target expectations; leave historical equivalence unverified without installing obsolete tools |
| A migration check always reports success | Break a disposable candidate and alter a captured output byte; require both checks to detect the fault |
| A small target VM is used for cross-build acceptance | Use SDK capacity for compilation and guest resources for target execution |
| A security repair intentionally changes malformed-input behavior | Test the corrected supported contract and document the intentional difference |
| A supported host has no Python | Start from the authenticated minimal bootstrap |
| A compatible component is already installed | Neither download nor rebuild it |
| A component is published in the signed catalog | Install it with the signed binary client without a Ports checkout |
| A package is unpublished | Build it from configured Ports; prepare a missing sysroot through its owner workflow |
| A signature or network error occurs | Report the error; do not start a source build |
| An additional target is requested | Reuse the native tools, prefix and shared package cache |
| A Linux host has no published bootstrap | Follow the owning SDK and Ports initial native bootstrap procedures |
