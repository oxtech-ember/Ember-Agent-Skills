# Submission checks

Apply the [SDK tool selection policy](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/tool-selection.md) to build evidence.
Reject implicit system tools, including native host compilers.
Keep analysis and diagnostic fuzz evidence separate from ordinary production builds.
Replay fuzz inputs with the selected production compiler and runtime.

Read current upstream instructions before choosing a channel.
A GitHub mirror can accept only mailing-list patches or problem reports.
Use a topic branch and a fork when upstream branch access is absent.
Inspect remotes without exposing embedded credentials.
Preserve unrelated changes, authorship, licenses, and private material.
Keep shared dependency fixes in Ports, separate from private application behavior.
Check existing PRs before preparing a duplicate repair.
Submit through an authorized fork or topic branch after the required checks.
Without publication permission, present the ready patch and evidence before requesting it.
Respect a refusal without claiming the repair is publicly available.

A port needs build, installed-consumer, and runtime evidence.
A package claim also needs install, remove, and reinstall checks.
Documentation needs command and link checks.
Record unavailable validation separately from failures.
Use drafts only when the target permits them.

Lead the description with the problem and resulting behavior.
Use the repository template.
Include tested revision, platform, tools, commands, results, limits, and provenance.
Address reviews in the same contribution.
Report prepared, submitted, reviewed, merged, or released state accurately.
Verify the normal build from clean source revisions without hidden files or manual patching.
Reuse evidence when the submitted revision has the tested [input key](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/input-keys.md).

Keep EmberBSD integration in the project change.
Prepare a minimal upstream patch against upstream's accepted base.
Test that patch separately.
Cross-link authorized submissions.
Use an authorized issue for a reproduced bug without a fix.

Read current [pkgsrc submission rules](https://www.netbsd.org/docs/pkgsrc/submit.html).
Read the [NetBSD AI policy](https://www.netbsd.org/developers/commit-guidelines.html) before submission.
It requires prior written core approval to commit LLM-generated code.
Recheck that rule, because the policy can change.
Disclose assistance.
Tests do not replace the accepting project's approval.

## Source and memory analysis

Apply the [source and memory analysis rules](https://github.com/oxtech-ember/EmberBSD/blob/main/CONTRIBUTING.md#source-and-memory-analysis).
For documentation-only changes, check the text, commands, and links.
