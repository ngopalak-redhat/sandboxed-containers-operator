---
title: <short-kebab-case-title>
authors:
  - "@github-handle"            # author(s) of this document
reviewers:
  - "@github-handle"            # comment on what each reviewer should focus on
approvers:
  - "@github-handle"            # approvers from OWNERS; two approvals are required to merge
status: provisional             # provisional | implementable | implemented | deferred | withdrawn
creation-date: yyyy-mm-dd
last-updated: yyyy-mm-dd
target-release: "1.15"
tracking-link:
  - https://redhat.atlassian.net/browse/KATA-XXXX   # Jira Feature or Epic
components:                     # operator | runtime | virtualization | trustee | agent-sandbox | peer-pods | monitoring | ci
  - operator
see-also: []
supersedes: []
superseded-by: []
---

<!--
How to use this template

1. Copy this file to docs/enhancements/<target-release>/<short-kebab-case-title>.md.
2. Fill in the front matter above, then the Summary and Motivation sections.
   Leave later sections as "TBD" if you do not have answers yet - that is
   expected while the PR is a draft.
3. Open a pull request early. It is reviewed asynchronously; iterate on the
   document in the same PR.
4. Do not delete sections. If a section does not apply, write "Not applicable"
   and one sentence explaining why, so reviewers know it was considered.
5. When the design is agreed, set status to "implementable" and merge.
   Update the document later if implementation changes the design.

Title convention: the YAML `title` is lowercased kebab-case; the H1 below is
the human-readable title.
-->

# Human Readable Title

## Summary

One paragraph. Describe the change and the value it delivers, in language
that could be reused for release notes. More detail belongs in the sections
below.

## Motivation

### Problem statement

What problem are we solving, for whom, and what happens if we do not solve it?
Link the product requirement, customer case, bug, or upstream discussion that
prompted this.

### Origin and ownership

Where does this work come from, and who owns the code involved? This matters
for scoping: several of our areas are dominated by upstream or other teams.

- **Origin**: product requirement | internally proposed | upstream ingestion |
  technical debt / software quality
- **Owner of the code**: our team | upstream project (name it) | other Red Hat
  team (name it) | CPU vendor / Trustee contributor
- **What we control** versus **what must be negotiated externally**, and with whom

### User stories

Use the form "As a _role_, I want to _action_, so that I can _goal_." Cover
the cluster administrator or workload owner first, and include how the feature
will be operated, monitored, and supported (life-cycle, telemetry, remediation).

### Goals

Specific, verifiable outcomes. What lets us declare success?

### Non-goals

What is explicitly out of scope, including anything deferred to a later phase
that would need its own enhancement.

## Proposal

High-level description of what we are going to do and why this approach was
chosen. Name every component that changes and how it changes; leave
field-level detail to **Implementation Details**.

### Workflow description

Walk through the user experience end to end: starting state, actors, APIs or
interfaces touched, steps, and the resulting state. Include error handling and
failure recovery paths. A mermaid diagram is welcome if it clarifies.

### API extensions

Does this add or modify `KataConfig` fields, other CRDs, admission or
conversion webhooks, finalizers, annotations, or `RuntimeClass` behavior?
For each: what changes, whether it is backwards compatible, and what the
default is when unset. If none, say so explicitly.

### Topology considerations

- **Peer pods / cloud-api-adaptor**: any effect on the pod VM path?
- **Bare metal / SNO**: resource, memory, or footprint impact?
- **Confidential containers (CoCo) / Trustee**: interaction with attestation,
  policy, or the sealed-secret flow?
- **Agent sandbox**: interaction with sandbox lifecycle or the claim model?
- **Disconnected / restricted networks**: extra images or registries needed?

## Implementation details

The important details that did not fit above: repositories and PRs, the data
flow, new or changed images and where they come from, migration steps, and any
constraints (e.g. pinned kata or CRI-O versions). Code does not need to be
shown - a sketch of the approach is enough.

## Risks and mitigations

Risks to schedule, supportability, security, upgrade, and performance; and how
each is mitigated or accepted. Call out risks that depend on another team and
who is responsible for them.

## Drawbacks

An honest argument against doing this as proposed: cost, maintenance burden,
new failure modes, user confusion. Why is it still worth it?

## Alternatives

Other options considered, including "do nothing", and why each was rejected.

## Open questions

Questions that must be answered before this moves to `implementable`. Keep
this list short; resolve items and delete them rather than letting them rot.

## Test plan

General strategy, not every case:

- unit tests, integration tests (bats under `test/` or `tests/`), e2e tests
- how it is tested in isolation and with the rest of the stack
- what is hard to test, and how we will cover it anyway
- platform matrix coverage: bare metal, peer pods, CoCo, SNO, disconnected
- RPM matrix: which `KATA_RPM_VERSION` values are exercised with
  `INSTALL_KATA_RPM=true`, and which take the version from the operator image
  (`INSTALL_KATA_RPM=false`, as in the disconnected and STS jobs)
- both release orderings described in the next section, if the RPM changes

## RPM and operator release ordering

The kata RPMs are released **before** the operator, so a feature that depends
on new RPM content is only usable once the matching RPM has shipped into
RHCOS or is installed by the daemonset. State the constraint explicitly so
the release is not planned against an RPM that does not exist yet.

- **RPMs affected**: name the packages (`kata-containers`, `kata-osbuilder`,
  `qemu`, `virtiofsd`, the agent, ...) and the change in each. Write "None"
  if the feature is operator-only.
- **Release vehicle and version**: the target RPM version (for example
  `4.2.0-2.rhaos4.21.el9`), the OCP minor and RHCOS releases that carry it,
  and the operator release (for example 1.15) that depends on it.
- **Minimum version and gating**: the oldest RPM the operator accepts, and how
  that is enforced - a `KataConfig` condition, a pre-flight check in the
  install script, or nothing (then say why failing open is acceptable).
- **Ordering guarantee**: confirm the RPM ships first, and describe what
  happens if the operator is upgraded while the older RPM is still installed,
  and if a newer RPM is installed while the older operator is still running.
- **Install mode**: cover both the RHCOS extension / MachineConfig path and
  the daemonset `rpm-ostree` path (`scripts/kata-install/osc-kata-install.sh`);
  note reboot or `apply-live --allow-replacement` behavior and the MCO
  rollout impact.
- **Backporting**: which release branches need the RPM and the operator change
  together, and how they are kept in sync.

## Upgrade, downgrade, and version skew

How does this behave when the operator, kata, and CRI-O versions are skewed
during an upgrade? Relate this to the RPM-first ordering above: which skew is
supported, and which is blocked or degraded. What happens to existing
`KataConfig` objects and running workloads on upgrade and downgrade? Are
manual steps required?

## Documentation

What user-facing documentation is needed (openshift-docs, this repository,
KataConfig field descriptions)? Who writes it and when?

## Operational aspects

For features that can fail: how do we detect problems (events, metrics,
alerts, logs), what should support look at, and what is the recovery
procedure? What must-gather output, if any, needs to change?

## Technical debt and software quality impact

State how this changes (or does not change) performance and overhead,
debuggability, test coverage, and maintainability. If it adds debt, name the
follow-up issue that pays it down.

## Release criteria

How does this graduate? Use Dev Preview / Tech Preview / GA, and list the
criteria for each relevant transition (tests, docs, SLIs/alerts, feedback
from users). If the feature will not be exposed beyond a single release, say
so and explain the support commitment.

## Implementation plan

Break the work into merges, each mapped to a Jira ticket. Mark what is
blocked on external parties.

- [ ] KATA-XXXX - <first step>
- [ ] KATA-XXXX - <second step>
- [ ] Documentation update
- [ ] Test coverage complete

## Infrastructure needed (optional)

Clusters, hardware (e.g. TDX/SEV-capable hosts), special images, or CI
resources required to implement and validate this.
