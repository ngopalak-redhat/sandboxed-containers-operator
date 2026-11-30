# Enhancement Proposals

This directory holds lightweight design documents ("enhancements") for
non-routine work in the OpenShift sandboxed containers team. They are
inspired by the [Kubernetes KEP](https://github.com/kubernetes/enhancements)
and [OpenShift enhancement](https://github.com/openshift/enhancements)
processes, but deliberately smaller: a short document that is reviewed
asynchronously in a pull request while it is still being written.

The goal is to make technical feasibility and design decisions reviewable
*before* and *alongside* implementation, instead of discovering them during
code review or in the middle of a release.

## When to write an enhancement

Write one when the work is **non-routine**, for example when it involves:

- a new feature, or a significant behavior change to an existing one
- a change to the `KataConfig` API (new fields, defaults, webhooks, finalizers)
- work that spans components (operator, kata runtime, Trustee, peer pods,
  agent sandbox, monitoring) or another team
- ingesting or depending on upstream work where the design is largely decided
  upstream
- an investment in technical debt or software quality (performance, overhead,
  debuggability, supportability)
- anything where you would otherwise write a Google Doc and paste the link in Slack

Do **not** write one for bug fixes, dependency bumps, CI maintenance, or other
small changes - use the normal PR flow.

## Process

1. **Create the Jira item first.** Every enhancement tracks a Feature or Epic in
   the [KATA project](https://redhat.atlassian.net/jira/software/c/projects/KATA/summary).
   Jira stays the tracker of record for status, schedule, and assignment; the
   enhancement is the design of record.
2. **Copy [TEMPLATE.md](./TEMPLATE.md)** to
   `docs/enhancements/<target-release>/<short-kebab-case-title>.md`
   (for example `docs/enhancements/1.15/fips-mode-support.md`).
3. **Open a pull request early**, as a draft. Fill in the front matter and the
   Summary/Motivation sections first; the remaining sections can be `TBD`
   while discussion happens.
4. **Review iteratively in the PR.** Reviewers comment inline; the author
   resolves comments and updates the document in the same PR. There is no
   separate review meeting requirement - the review happens asynchronously.
   Bring it to a refinement call only if it needs broader discussion.
5. **Flip `status` to `implementable` and merge** once the design is agreed
   and the document has the required approvals (see
   [CONTRIBUTING.md](../CONTRIBUTING.md#code-review): two approvals from
   approvers in [OWNERS](../../OWNERS)).
6. **Link the merged document** from the Jira item and from the implementation
   PRs (`docs:` / `feat:` commits can reference it).
7. **Keep it current.** If implementation changes the design, update the
   document in the same PR series. A stale enhancement is worse than none.

## Status lifecycle

| Status         | Meaning                                                              |
|----------------|----------------------------------------------------------------------|
| `provisional`  | Being written and reviewed in an open PR; not yet agreed             |
| `implementable`| Reviewed and approved; implementation can start                       |
| `implemented`  | Shipped in a release; kept for historical context                     |
| `deferred`     | Agreed in principle but not scheduled; revisit in a later release     |
| `withdrawn`    | Abandoned or superseded; the reason must be recorded in the document  |

## Working with upstream-dominated areas

Some of our work is owned elsewhere: the kata runtime and most of the
virtualization stack upstream, Trustee and the CPU-vendor contributions, and
the agent sandbox agenda. For those, an enhancement is **not** a replacement
for the upstream design process. It records:

- what we are ingesting, and from which upstream version/design
- what we change ourselves, and why we deviate from upstream
- what we will *not* change, and what that means for our users and support

## Release ordering

The kata RPMs release before the operator. An enhancement that depends on RPM
content must state the target RPM version, how the operator gates on it, and
what happens under version skew - see the "RPM and operator release ordering"
section of the [template](./TEMPLATE.md#rpm-and-operator-release-ordering).
This is also the constraint that decides when implementation can start: the
operator work may be written earlier, but it cannot ship before the RPM does.

## Index

Add a row here when an enhancement merges.

| Release | Enhancement | Status | Jira |
|---------|-------------|--------|------|
| -       | -           | -      | -    |
