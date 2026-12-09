---
name: emberbsd-contribute
description: Use when submitting an authorized shared EmberBSD fix, port, example, or documentation change.
---

# Submit a shared change

Read the target's contribution rules, license, and current AI policy.
Read [submission checks](references/submission-checks.md).
Read [design principles](references/design-principles.md) before you change shared code.
For GitHub, read [PR commands](references/github-pr.md).

Goal: the authorized change is in the accepting project's channel, and its URL and actual state are reported.

Done when the required checks pass on the proposed revision and the complete diff keeps source attribution.

Identify the owner, accepted base, and actual submission channel first.
Send shared dependency recipes and patches to Ports.
Push an authorized topic branch or fork branch, then create or update the contribution.

Apply the [regression test rule](https://github.com/oxtech-ember/EmberBSD/blob/main/CONTRIBUTING.md#regression-tests).

EmberBSD welcomes external contributors through pull requests.
Personal behavior changes do not require publication.
Separate reusable platform repairs from those changes.
If publication is authorized, complete submission instead of leaving the tested repair only in a local checkout.
If permission is missing, prepare a reviewable patch and its checks before asking.
Respect a refusal and report the patch as unsubmitted.
Reuse authorization within its granted scope.
Keep private material outside the submission.
Use upstream write or merge operations only within explicitly granted authority.
Preserve other contributors' branches and changes.
Merge only when authorized.
Use a permitted draft for missing required validation.
Keep failed tests visible.
